# dbtrail 복구 가이드

시나리오별 복구 방법을 상세히 설명합니다. 행 단위 복구, CASCADE 복구, 테이블 재구성, Time-Travel 쿼리를 다룹니다.

## 목차

| 섹션                                                                                                                                  |
|---------------------------------------------------------------------------------------------------------------------------------------|
| [1. 복구 흐름](#1-복구-흐름) / [2. 행 단위 복구](#2-행-단위-복구) / [3. CASCADE 복구](#3-cascade-복구)                                |
| [4. 테이블 재구성](#4-테이블-재구성) / [5. Time-Travel SQL](#5-time-travel-sql) / [6. 검증](#6-검증) / [7. 시나리오별](#7-시나리오별) |

---

## 1. 복구 흐름

### 사고 대응 순서

🟡 이 문서의 명령은 인덱스 DB 접속 정보(`--index-dsn`, 필수)를 `BINTRAIL_INDEX_DSN` 환경 변수나 `.bintrail.env`로 준 상태를 전제로 합니다(`verify`는 이 값을 읽지 않으므로 `--index-dsn`을 직접 줍니다). `--since`·`--until`·`--at`의 시각은 UTC로 해석되므로 다른 시간대는 `2026-07-06T23:00:00+09:00`처럼 씁니다. `recover`·`recover-cascade`는 `--output 파일` 또는 `--dry-run`(화면 출력) 중 하나가 있어야 실행됩니다.

```
1. 사고 인지
   "DELETE FROM orders WHERE customer_id = 100 실행됨"

2. 갭 확인 (복구 가능 여부)
   bintrail status → Continuity: no gaps ✓

3. 삭제 범위 파악
   bintrail query --schema shop --table orders --event-type DELETE --since '2026-07-06 14:00'

4. 복구 SQL 생성
   bintrail recover --schema shop --table orders --pks 100,101,102 --output recover.sql

5. 검증 (recover.sql 내용 확인 + 인덱스·baseline 점검)
   bintrail verify --index-dsn "..." --baseline-dir /data/baselines --tables shop.orders

6. 적용 (복제본·스테이징에서 먼저 확인한 뒤)
   mysql -h prod < recover.sql
```

### 복구 가능 조건

| 조건                  | 확인 방법                                          |
|-----------------------|----------------------------------------------------|
| 스트리밍 갭 없음      | `bintrail status` → Continuity: no gaps            |
| 해당 시점 인덱싱 완료 | `bintrail status` → Last event 시각 확인           |
| binlog_row_image=FULL | `bintrail doctor --source-dsn "..."`               |
| 스키마 스냅샷 존재    | 인덱스 DB `schema_snapshots` (`bintrail snapshot`) |

**적용 전 주의**: 생성된 복구 SQL은 사고 시점의 값을 그대로 되돌립니다. 사고 이후 같은 행에 정상 변경이 있었다면 그 변경을 덮어쓰므로, 적용 전에 대상 행의 사고 이후 이력을 확인합니다. 운영 DB에는 바로 적용하지 말고 복제본·스테이징에서 먼저 실행해 결과를 비교하며, 운영 적용 시에는 트랜잭션으로 묶어 영향 행 수를 확인한 뒤 커밋합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 2. 행 단위 복구

### 삭제된 행 복구

```bash
# 특정 PK의 삭제 이벤트 확인
bintrail query --schema shop --table orders --pk 123 --event-type DELETE

# 복구 SQL 생성 (INSERT문)
bintrail recover --schema shop --table orders --pk 123 --dry-run
# 출력:
# INSERT INTO `shop`.`orders` (`id`, `customer_id`, `amount`, `status`, `created_at`)
# VALUES (123, 456, 50000, 'active', '2026-07-01 10:00:00');
```

### 변경된 행 롤백

```bash
# 변경 이력 확인
bintrail query --schema shop --table orders --pk 123 --event-type UPDATE

# 특정 시점 이후의 변경을 되돌려 그 이전 값으로 복원
bintrail recover --schema shop --table orders --pk 123 --since '2026-07-06 14:00' --dry-run
# 출력:
# UPDATE `shop`.`orders` SET `amount` = 50000, `status` = 'active'
# WHERE `id` = 123;
```

### 여러 행 일괄 복구

```bash
# PK 여러 개 지정 (--pks, 쉼표 구분)
bintrail recover --schema shop --table orders --pks 123,124,125,126 --dry-run

# 시간 범위 내 모든 DELETE 복구
bintrail recover --schema shop --table orders \
  --event-type DELETE \
  --since '2026-07-06 14:00' --until '2026-07-06 14:05' --dry-run
# 되돌릴 이벤트가 1,000건(--limit 기본값)을 넘으면 최근 것만 처리하고 경고하므로 --limit을 늘림

# 파일로 출력
bintrail recover --schema shop --table orders --pks 123,124,125 --output recover.sql
```

### 출력 형식

| 이벤트 타입 | 생성되는 SQL                                         |
|-------------|------------------------------------------------------|
| DELETE 복구 | `INSERT INTO ...` (삭제 전 데이터로 재삽입)          |
| UPDATE 롤백 | `UPDATE ... SET ... WHERE pk=...` (이전 값으로 변경) |
| INSERT 취소 | `DELETE FROM ... WHERE pk=...` (삽입 취소)           |

[⬆ 목차로 돌아가기](#목차)

---

## 3. CASCADE 복구

### 문제 상황

```sql
-- 부모 테이블 삭제
DELETE FROM customers WHERE id = 456;
-- → ON DELETE CASCADE로 자식 행도 삭제됨:
--   orders (customer_id=456): 5건 삭제
--   payments (order_id IN (...)): 12건 삭제
--   shipping (order_id IN (...)): 5건 삭제
```

MySQL 9.5 이하(8.0·8.4 LTS 포함)는 InnoDB가 CASCADE 삭제를 binlog **아래**에서 처리하므로, 일반적인 binlog 기반 도구로는 자식 행 복구가 불가합니다. dbtrail은 FK 관계를 추적하여 자식 행까지 재구성합니다.

MySQL 9.6부터는 FK 검사와 CASCADE를 SQL 계층에서 처리하며(`innodb_native_foreign_keys` 기본값 `FALSE`), row 기반 binlog에 자식 테이블 변경이 부모 이벤트보다 먼저 별도 row 이벤트로 기록됩니다. 서버 시작 옵션으로 `innodb_native_foreign_keys=ON`을 주면 이전처럼 InnoDB가 처리하므로 자식 행 변경이 binlog에 남지 않습니다. 기본값(`FALSE`)에서는 자식 행도 binlog에서 직접 읽을 수 있으므로, 사용하는 dbtrail 버전이 이 변화를 어떻게 처리하는지(중복 재구성 여부) 공식 문서에서 확인합니다.

### 복구 방법

```bash
bintrail recover-cascade --schema shop --table customers --pk 456 --dry-run

# 출력:
# -- Parent row:
# INSERT INTO `shop`.`customers` (id, name, email) VALUES (456, 'kim', 'kim@example.com');
#
# -- Child rows (orders):
# INSERT INTO `shop`.`orders` (id, customer_id, amount) VALUES (1001, 456, 50000);
# INSERT INTO `shop`.`orders` (id, customer_id, amount) VALUES (1002, 456, 30000);
# ...
#
# -- Grandchild rows (payments):
# INSERT INTO `shop`.`payments` (id, order_id, amount) VALUES (2001, 1001, 50000);
# ...
```

### ON DELETE SET NULL 복구

```sql
-- FK가 SET NULL인 경우:
--   orders.customer_id = NULL (으)로 변경됨
```

```bash
bintrail recover-cascade --schema shop --table customers --pk 456 --dry-run
# → SET NULL된 컬럼도 원래 값으로 복원하는 UPDATE 생성
# UPDATE `shop`.`orders` SET `customer_id` = 456 WHERE `id` = 1001 AND `customer_id` IS NULL;
```

### 주의사항

| 항목            | 설명                                          |
|-----------------|-----------------------------------------------|
| FK 관계 확인    | 스키마 스냅샷에 FK 정보 포함 필수             |
| 적용 순서       | 부모 → 자식 순서로 INSERT (FK 제약 위반 방지) |
| 자식 행 PK 충돌 | 이미 다른 데이터가 같은 PK를 사용 중이면 실패 |

[⬆ 목차로 돌아가기](#목차)

---

## 4. 테이블 재구성

### reconstruct (특정 시점 테이블 상태)

baseline(스냅샷) + 이후 변경 이벤트를 적용하여 특정 시점의 테이블 전체를 재구성합니다.

```bash
# 특정 시점의 테이블 전체 (mydumper 호환 덤프로 출력, --schema/--table 대신 --tables)
bintrail reconstruct --baseline-dir /data/baselines --tables shop.orders \
  --at '2026-07-06 14:00' --output-format mydumper --output /data/restore

# 특정 행만 (--pk-columns에 PK 컬럼 이름)
bintrail reconstruct --baseline-dir /data/baselines --schema shop --table orders \
  --pk 123 --pk-columns id --at '2026-07-06 14:00'
```

### 동작 원리

```
baseline (2026-07-05 02:00 스냅샷)
    │
    │ + INSERT events (07-05 02:00 ~ 07-06 14:00)
    │ + UPDATE events (변경 적용)
    │ - DELETE events (삭제 적용)
    │
    v
2026-07-06 14:00 시점의 테이블 상태
```

### baseline 관리

```bash
# baseline 생성 (현재 시점 스냅샷: mydumper 덤프 → Parquet 변환)
bintrail dump --source-dsn "..." --schemas shop --output /tmp/mydumper-output
bintrail baseline --input /tmp/mydumper-output --output /data/baselines

# baseline 목록
bintrail status --index-dsn "..." --baseline-dir /data/baselines

# baseline 위치(--baseline-dir·--baseline-s3)가 없으면 CLI reconstruct·content verify는 실행되지 않음
```

[⬆ 목차로 돌아가기](#목차)

---

## 5. Time-Travel SQL

ProxySQL을 경유하면 일반 SQL 문법으로 과거 시점 데이터를 조회할 수 있습니다.

### 구성

```
Application → ProxySQL (6033) ─┬─ normal SQL ───────────> MySQL (3306)
                               └─ AS OF / _flashback ───> bintrail shim (3308)
                                                              └─ index + archives
```

### 사용

```sql
-- 과거 시점 조회
SELECT * FROM orders WHERE id = 123 AS OF '2026-07-06 14:00:00';

-- 기간 내 한 행의 변경 이력 (_diff, AS OF는 JOIN 형태를 지원하지 않음)
SELECT * FROM _diff.orders BETWEEN '2026-07-01' AND '2026-07-06' WHERE id = 123;
```

### 제약

| 제약             | 설명                                 |
|------------------|--------------------------------------|
| 접속 경로        | ProxySQL, shim 직접, 콘솔 포트(3309) |
| 읽기 전용        | AS OF 쿼리는 SELECT만 가능           |
| 인덱싱 완료 필요 | 아직 인덱싱 안 된 시점은 조회 불가   |

[⬆ 목차로 돌아가기](#목차)

---

## 6. 검증

### verify (복구 무결성)

```bash
# 이전 baseline + 이벤트로 재구성한 결과가 마지막 baseline(DB를 읽은 시점)과 일치하는지 확인
bintrail verify --index-dsn "..." --baseline-dir /data/baselines --tables shop.orders
# ✓ 1,234,567 rows verified, 0 mismatches, 0 gaps

# 실제 원본 DB와 직접 비교 (live-source)
bintrail verify --source-dsn "..." --index-dsn "..." --baseline-dir /data/baselines --tables shop.orders
```

### 검증 대상

| 검증 항목   | 설명                        |
|-------------|-----------------------------|
| 행 수 일치  | reconstruct 결과 vs 실제 DB |
| 값 일치     | 모든 컬럼 값 비교           |
| 갭 없음     | 스트리밍 누락 구간 없음     |
| 스키마 일치 | 스냅샷 vs 현재 스키마       |

### status (실시간 상태)

```bash
bintrail status
# === Stream ===
#   Events indexed:  1523000
#   Last event:      2026-07-06 17:29:55
#   Last checkpoint: 2026-07-06 17:30:00
#   Continuity:      no gaps in the captured range (not a liveness check)
# (출력 일부)
```

[⬆ 목차로 돌아가기](#목차)

---

## 7. 시나리오별

### 시나리오 A: 실수로 WHERE 없이 UPDATE

```sql
-- 사고: 모든 주문 금액이 0으로 변경됨
UPDATE orders SET amount = 0;  -- WHERE 빠뜨림
```

```bash
# 1. 변경 범위 확인
bintrail query --schema shop --table orders --event-type UPDATE --since '2026-07-06 14:30' \
  --changed-column amount --limit 100000 --format json | jq length
# 50000 (query의 --limit 기본값은 100)

# 2. 복구 SQL 생성 (원래 amount로 되돌리기)
bintrail recover --schema shop --table orders --event-type UPDATE \
  --since '2026-07-06 14:30' --until '2026-07-06 14:31' \
  --limit 100000 --output recover_amount.sql
# --limit 기본값은 1000: 5만 건을 그대로 실행하면 최근 1,000건만 되돌림

# 3. 확인
grep -m5 '^UPDATE' recover_amount.sql
# UPDATE `shop`.`orders` SET `amount` = 50000 WHERE `id` = 1;
# UPDATE `shop`.`orders` SET `amount` = 30000 WHERE `id` = 2;

# 4. 적용 (1절 '적용 전 주의'대로 복제본·스테이징에서 결과를 확인한 뒤)
mysql -h prod shop < recover_amount.sql
```

### 시나리오 B: 특정 고객 데이터 삭제 (CASCADE)

```bash
# 1. 삭제된 부모 행 확인
bintrail query --schema shop --table customers --pk 456 --event-type DELETE

# 2. CASCADE 포함 전체 복구
bintrail recover-cascade --schema shop --table customers --pk 456 --output recover_customer.sql

# 3. FK 순서 확인 (부모 먼저)
grep -m3 '^INSERT' recover_customer.sql
# INSERT INTO customers ...  (부모)
# INSERT INTO orders ...     (자식)
# INSERT INTO payments ...   (손자)

# 4. 적용 (1절 '적용 전 주의'대로 복제본·스테이징에서 결과를 확인한 뒤)
mysql -h prod shop < recover_customer.sql
```

### 시나리오 C: "어제 이 시점에 이 데이터가 어땠어?"

```bash
# CLI
bintrail reconstruct --baseline-dir /data/baselines --schema shop --table orders --pk 123 --pk-columns id --at '2026-07-05 09:00'

# SQL (ProxySQL 경유)
mysql -h proxy -P 6033 shop -e "SELECT * FROM orders WHERE id=123 AS OF '2026-07-05 09:00'"
```

### 시나리오 D: "이 행을 누가 변경했어?"

```bash
# who-changed는 2026-07-16 dbtrail 코어에서 제거됨 (forensics.md 참고, 제거 전 동작 예시)
bintrail who-changed --schema shop --table orders --pk 123
# event_timestamp: 2026-07-06 14:32:11
# event_type: UPDATE
# user: admin@198.51.100.155
# program: python3
# confidence: corroborated (identity cache)
# query_text: UPDATE orders SET amount=0 WHERE id=123
```

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- [architecture.md](./architecture.md)
- dbtrail Query & Recovery: [github.com/dbtrail/dbtrail/blob/main/docs/query-and-recovery.md](https://github.com/dbtrail/dbtrail/blob/main/docs/query-and-recovery.md) — ★★★☆☆
- dbtrail Time-Travel SQL (6가지 구문, 접속 방법 3가지): [docs/time-travel-sql.md](https://github.com/dbtrail/dbtrail/blob/main/docs/time-travel-sql.md) — ★★★☆☆
- dbtrail Dump & Baseline: [docs/dump-and-baseline.md](https://github.com/dbtrail/dbtrail/blob/main/docs/dump-and-baseline.md) — ★★★☆☆
- dbtrail Verify: [docs/verify.md](https://github.com/dbtrail/dbtrail/blob/main/docs/verify.md) — ★★★☆☆

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-07-06

**마지막 업데이트**: 2026-12-22

© 2026 siasia86. Licensed under CC BY 4.0.
