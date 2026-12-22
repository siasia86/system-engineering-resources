# RDBMS 튜닝

데이터베이스 성능 최적화의 체계적 접근 방법입니다. 설계 → 쿼리 → 서버 설정 → 인프라 순서로 효과가 큰 계층부터 다룹니다.

## 목차

| 섹션                                                                                                     |
|----------------------------------------------------------------------------------------------------------|
| [1. 튜닝 계층](#1-튜닝-계층) / [2. 튜닝 순서](#2-튜닝-순서) / [3. 설계 튜닝](#3-설계-튜닝)               |
| [4. 쿼리 튜닝](#4-쿼리-튜닝) / [5. 서버 설정 튜닝](#5-서버-설정-튜닝) / [6. 인프라 튜닝](#6-인프라-튜닝) |
| [7. 튜닝 전후 측정](#7-튜닝-전후-측정) / [8. 안티패턴](#8-안티패턴)                                      |

---

## 1. 튜닝 계층

```
High Impact
  │
  │  ┌───────────────────────────────────────────┐
  │  │ 1. Design                                 │
  │  │    Normalization, Partition, Table Split  │
  │  ├───────────────────────────────────────────┤
  │  │ 2. SQL Query                              │
  │  │    Index, EXPLAIN, JOIN, Subquery         │
  │  ├───────────────────────────────────────────┤
  │  │ 3. Configuration                          │
  │  │    buffer pool, connections, log          │
  │  ├───────────────────────────────────────────┤
  │  │ 4. Infrastructure                         │
  │  │    SSD, Memory, CPU, Network              │
  │  └───────────────────────────────────────────┘
  v
Low Impact
```

| 계층      | 효과  | 비용                 | 빈도                      |
|-----------|-------|----------------------|---------------------------|
| 설계      | ★★★★★ | 높음 (스키마 변경)   | 초기 또는 대규모 리팩터링 |
| 쿼리      | ★★★★☆ | 낮음 (코드 수정)     | 매우 자주                 |
| 서버 설정 | ★★★☆☆ | 낮음 (재시작)        | 초기 + 주기적             |
| 인프라    | ★★☆☆☆ | 높음 (하드웨어 비용) | 마지막 수단               |

[⬆ 목차로 돌아가기](#목차)

---

## 2. 튜닝 순서

### 실무 흐름

```bash
# 1. 문제 식별: 어디가 느린가?
mysqladmin extended-status | grep -i 'slow\|threads\|connections'
mysql -e "SHOW GLOBAL STATUS LIKE 'Slow_queries';"

# 2. 슬로우 쿼리 분석: 왜 느린가?
mysqldumpslow -s t /var/log/mysql/slow.log | head -20

# 3. 실행 계획 확인
EXPLAIN ANALYZE SELECT ...;

# 4. 인덱스 추가/수정
CREATE INDEX ...;

# 5. 효과 측정
# 쿼리 실행 시간 비교 (전 vs 후)
```

### 튜닝 판단 기준

| 지표                 | 정상    | 주의     | 위험  |
|----------------------|---------|----------|-------|
| 쿼리 응답 시간       | < 100ms | 100ms~1s | > 1s  |
| 슬로우 쿼리 비율     | < 1%    | 1~5%     | > 5%  |
| Buffer Pool Hit Rate | > 99%   | 95~99%   | < 95% |
| Threads_running      | < 10    | 10~30    | > 30  |
| Lock Wait            | < 1s    | 1~5s     | > 5s  |

[⬆ 목차로 돌아가기](#목차)

---

## 3. 설계 튜닝

### 반정규화

| 상황                 | 정규화 (3NF)            | 반정규화                    |
|----------------------|-------------------------|-----------------------------|
| JOIN 3개 테이블 매번 | 데이터 무결성 ✅ , 느림 | 컬럼 복사로 JOIN 제거, 빠름 |
| 집계 쿼리 매번 COUNT | 정확함, 느림            | summary 테이블, 빠름        |

```sql
-- 정규화: 매번 JOIN
SELECT o.*, c.name FROM orders o JOIN customers c ON o.customer_id = c.id;

-- 반정규화: orders에 customer_name 복사
SELECT id, customer_name, amount FROM orders WHERE id = 123;
-- JOIN 제거 → 속도 향상, but 데이터 동기화 필요
```

### 파티셔닝

```sql
-- 날짜 기준 RANGE 파티션 (1억 행 → 월별 분할)
-- 날짜 범위 조건 프루닝: RANGE COLUMNS(열 직접 비교) 또는 YEAR()·TO_DAYS()·TO_SECONDS()·UNIX_TIMESTAMP() 식에서 지원
-- (YEAR()*100+MONTH() 같은 조합 식은 범위 프루닝 대상 아님)
-- 주의: 기존 테이블에 파티션을 거는 ALTER는 테이블 전체를 복사하며 그동안 쓰기가 막히므로 운영 테이블은 점검 시간이나 온라인 스키마 변경 도구로 진행
-- 제약: InnoDB 파티션 테이블은 외래 키를 지원하지 않고, PK·UNIQUE 키에 created_at이 포함돼야 함
ALTER TABLE orders PARTITION BY RANGE COLUMNS (created_at) (
    PARTITION p202601 VALUES LESS THAN ('2026-02-01'),
    PARTITION p202602 VALUES LESS THAN ('2026-03-01'),
    -- p202603 ~ p202606 같은 형식으로 월마다 추가 (생략)
    PARTITION p202607 VALUES LESS THAN ('2026-08-01'),
    PARTITION p_future VALUES LESS THAN (MAXVALUE)   -- 없으면 범위 밖 INSERT 오류
);

-- 효과: WHERE created_at >= '2026-07-01' → p202607, p_future만 스캔 (partition pruning)
```

### 테이블 분리

| 전략      | 방법                           | 효과                            |
|-----------|--------------------------------|---------------------------------|
| 수직 분리 | 자주 쓰는 컬럼 / 큰 TEXT 분리  | 행 크기 감소 → buffer pool 효율 |
| 수평 분리 | 날짜/ID 기준 테이블 분할       | 테이블 크기 제한                |
| 아카이브  | 오래된 데이터 별도 테이블 이동 | 활성 테이블 크기 유지           |

[⬆ 목차로 돌아가기](#목차)

---

## 4. 쿼리 튜닝

### EXPLAIN 확인

```sql
EXPLAIN
SELECT * FROM orders WHERE customer_id = 456 AND status = 'active';

-- 핵심 지표 (EXPLAIN ANALYZE는 TREE 형식으로 실제 시간·행 수를 표시):
-- type: ALL (풀스캔 → 나쁨) / ref (인덱스 → 좋음) / const (PK → 가장 좋음)
-- rows: 스캔 예상 행 수 (적을수록 좋음)
-- Extra: Using filesort (정렬 부하), Using temporary (임시 테이블)
```

### 인덱스 추가

```sql
-- 복합 인덱스 (WHERE + ORDER BY 커버)
CREATE INDEX idx_customer_status_date
ON orders(customer_id, status, created_at DESC);

-- 커버링 인덱스 (SELECT 컬럼까지 포함 → 테이블 접근 제거)
CREATE INDEX idx_cover
ON orders(customer_id, status, amount, created_at);
```

### 쿼리 리팩터링

| 느린 패턴                  | 빠른 패턴                                     |
|----------------------------|-----------------------------------------------|
| `SELECT *`                 | 필요 컬럼만 명시                              |
| `IN (SELECT ...)` 서브쿼리 | `JOIN`                                        |
| `OR` 조건                  | `UNION` (결과가 겹치지 않을 때만 `UNION ALL`) |
| `LIKE '%keyword%'`         | Full-Text Index                               |
| `ORDER BY RAND()`          | 사전 랜덤 ID 테이블                           |
| `COUNT(*)` 매번            | summary 테이블 캐시                           |

```sql
-- 느릴 수 있음: IN 서브쿼리 (비상관, 옵티마이저가 세미조인으로 바꾸지 못할 때)
SELECT * FROM orders
WHERE customer_id IN (SELECT id FROM customers WHERE grade = 'vip');

-- 빠름: JOIN
SELECT o.* FROM orders o
INNER JOIN customers c ON o.customer_id = c.id
WHERE c.grade = 'vip';
```

> 상세: [rdbms_explain.md](../rdbms/rdbms_explain.md), [rdbms_index.md](../rdbms/rdbms_index.md)

[⬆ 목차로 돌아가기](#목차)

---

## 5. 서버 설정 튜닝

> 상세: [rdbms_server_config.md](./rdbms_server_config.md)

### 핵심 파라미터

🟡 기본값은 MySQL 8.0 기준입니다. 8.4에서 바뀐 기본값은 [서버 설정](./rdbms_server_config.md#2-innodb)을 참고합니다.

| 파라미터                         | 기본값 | 권장                | 설명                         |
|----------------------------------|--------|---------------------|------------------------------|
| `innodb_buffer_pool_size`        | 128M   | 물리 메모리 70~80%  | 데이터+인덱스 캐시           |
| `innodb_redo_log_capacity`       | 100M   | 2~4G                | redo log 크기 (8.0.30+)      |
| `innodb_flush_log_at_trx_commit` | 1      | 1 (안전) / 2 (성능) | fsync 빈도                   |
| `max_connections`                | 151    | 실제 필요 + 여유    | 동시 접속 수                 |
| `innodb_io_capacity`             | 200    | SSD: 2000~4000      | I/O 처리량 힌트              |
| `innodb_read_io_threads`         | 4      | 8~16                | 읽기 I/O 스레드 수           |
| `innodb_write_io_threads`        | 4      | 8~16                | 쓰기 I/O 스레드 수           |
| `tmp_table_size`                 | 16M    | 64~256M             | 메모리 임시 테이블 크기      |
| `join_buffer_size`               | 256K   | 1~4M                | JOIN 버퍼 (인덱스 없는 JOIN) |
| `sort_buffer_size`               | 256K   | 1~2M                | 정렬 버퍼                    |

### Buffer Pool 크기 결정

```sql
-- 현재 사용량 확인
SELECT
    ROUND(@@innodb_buffer_pool_size / 1024 / 1024 / 1024, 1) AS pool_gb,
    ROUND(100 * (1 - (SELECT VARIABLE_VALUE FROM performance_schema.global_status
                      WHERE VARIABLE_NAME = 'Innodb_buffer_pool_reads') /
                     (SELECT VARIABLE_VALUE FROM performance_schema.global_status
                      WHERE VARIABLE_NAME = 'Innodb_buffer_pool_read_requests')), 2) AS hit_pct;

-- hit_pct < 99 → buffer pool 증가 검토
```

### 쓰기 성능 vs 안정성

| `innodb_flush_log_at_trx_commit` | 동작                             | 성능 | 안정성                                                         |
|----------------------------------|----------------------------------|------|----------------------------------------------------------------|
| 1                                | 매 커밋마다 fsync                | 느림 | ✅ (크래시 시 0 손실)                                          |
| 2                                | 매 커밋마다 write, 1초마다 fsync | 중간 | OS 크래시·정전 시 최대 약 1초 손실 (mysqld만 죽으면 손실 없음) |
| 0                                | 1초마다 write+fsync              | 빠름 | mysqld 크래시에도 최대 약 1초 손실                             |

[⬆ 목차로 돌아가기](#목차)

---

## 6. 인프라 튜닝

### 디스크 I/O

| 항목      | HDD      | SSD (SATA) | NVMe       |
|-----------|----------|------------|------------|
| 랜덤 IOPS | 150      | 50,000     | 500,000+   |
| 순차 읽기 | 150 MB/s | 500 MB/s   | 3,500 MB/s |
| DB 적합도 | ❌       | ✅         | ✅ ✅      |

### 메모리

```
원칙: 활성 데이터셋(working set)이 메모리에 들어가야 함

데이터 50GB + 인덱스 20GB = 70GB
→ buffer pool 70GB (물리 메모리의 80%)
→ 물리 메모리: 약 88GB (70GB / 0.8) 필요
```

### OS 튜닝 (Linux)

```ini
# /etc/sysctl.d/99-db.conf (줄 끝 주석은 값으로 읽히므로 주석은 별도 줄에 둡니다)
# swap 최소화 (DB는 swap 사용 금지)
vm.swappiness = 1
# dirty page 비율 제한
vm.dirty_ratio = 15
# background flush 시작점
vm.dirty_background_ratio = 5
# 연결 대기 큐
net.core.somaxconn = 4096
```

```bash
# 위 파일을 저장한 뒤 적용 (적용하지 않으면 재부팅 전까지 반영되지 않음)
sudo sysctl --system

# 아래는 sysctl 설정 파일에 넣지 않는 쉘 명령
# I/O 스케줄러 (SSD, 재부팅하면 원래 값). sda는 실제 장치 이름으로 바꿈
echo none | sudo tee /sys/block/sda/queue/scheduler

# 파일 디스크립터 (현재 쉘에만 적용. systemd 서비스는 unit의 LimitNOFILE로 설정)
ulimit -n 65535
```

[⬆ 목차로 돌아가기](#목차)

---

## 7. 튜닝 전후 측정

### 측정 방법

```sql
-- 쿼리 실행 시간 (SHOW PROFILES는 deprecated, Performance Schema 권장)
SET profiling = 1;
SELECT ...;
SHOW PROFILES;

-- performance_schema
SELECT * FROM performance_schema.events_statements_summary_by_digest
ORDER BY SUM_TIMER_WAIT DESC LIMIT 10;
```

### 보고서 형식

```
튜닝 대상: orders 테이블 조회 (customer_id 검색)
변경 내용: idx_customer_status 인덱스 추가
측정 환경: 500만 행, MySQL 8.0, 32GB RAM

| 지표           | Before  | After | 개선율 |
|----------------|---------|-------|--------|
| 실행 시간      | 2,340ms | 12ms  | 99.5%  |
| 스캔 행 수     | 5M      | 47    | 99.9%  |
| type (EXPLAIN) | ALL     | ref   | -      |
| 디스크 I/O     | 1,200   | 2     | 99.8%  |
```

[⬆ 목차로 돌아가기](#목차)

---

## 8. 안티패턴

| 안티패턴                | 문제                        | 올바른 방법                     |
|-------------------------|-----------------------------|---------------------------------|
| 인덱스 과다 (10개+)     | 쓰기 성능 저하, 디스크 낭비 | 실제 쿼리 패턴 기반 필요한 것만 |
| `SELECT *` 남용         | 불필요한 데이터 전송        | 필요 컬럼만 명시                |
| N+1 쿼리 (ORM)          | 1000행 → 1001번 쿼리        | JOIN 또는 IN으로 일괄 조회      |
| 큰 트랜잭션             | Lock 장시간 보유            | 배치 분할 (1000건씩 COMMIT)     |
| 튜닝 없이 하드웨어 증설 | 비용 낭비                   | 쿼리/인덱스 먼저 확인           |
| 운영 중 DDL             | 테이블 잠금                 | pt-online-schema-change 사용    |
| 일괄 DELETE 100만 행    | binlog 폭발 + Lock          | LIMIT 1000씩 반복 삭제          |

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- [rdbms_explain.md](../rdbms/rdbms_explain.md) — 실행 계획 분석
- [rdbms_index.md](../rdbms/rdbms_index.md) — 인덱스 설계
- [rdbms_partition.md](./rdbms_partition.md) — 파티셔닝
- [rdbms_lock.md](../rdbms/rdbms_lock.md) — 잠금/동시성
- [rdbms_slow_query.md](./rdbms_slow_query.md) — 슬로우 쿼리 분석
- [rdbms_server_config.md](./rdbms_server_config.md) — 서버 설정
- MySQL Documentation: [Partitioning Limitations Relating to Functions](https://dev.mysql.com/doc/refman/8.4/en/partitioning-limitations-functions.html) — ★★★☆☆
- MySQL Documentation: [EXPLAIN Statement](https://dev.mysql.com/doc/refman/8.4/en/explain.html) — ★★★☆☆
- MySQL Documentation: [Semijoin and Antijoin Transformations](https://dev.mysql.com/doc/refman/8.4/en/semijoins-antijoins.html) — ★★★☆☆
- MySQL Documentation: [SHOW PROFILES Statement](https://dev.mysql.com/doc/refman/8.4/en/show-profiles.html) — ★★★☆☆
- sysctl.conf(5) (`#`·`;`로 시작하는 줄만 주석): [man7.org sysctl.conf.5](https://man7.org/linux/man-pages/man5/sysctl.conf.5.html) — ★★★☆☆ (확인일 2026-11-16)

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
