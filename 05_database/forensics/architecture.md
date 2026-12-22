# dbtrail 아키텍처

dbtrail 내부 동작 원리, 데이터 흐름, 저장 구조를 상세히 설명합니다. 제품·저장소 이름은 dbtrail이고 명령줄 도구 이름은 `bintrail`입니다.

## 목차

| 섹션                                                                                         |
|----------------------------------------------------------------------------------------------|
| [1. 전체 흐름](#1-전체-흐름) / [2. 스트리밍](#2-스트리밍) / [3. 저장 구조](#3-저장-구조)     |
| [4. 인덱싱](#4-인덱싱) / [5. 스키마 스냅샷](#5-스키마-스냅샷) / [6. 용량 계획](#6-용량-계획) |

---

## 1. 전체 흐름

```
Source MySQL                   bintrail                    Index MySQL     
┌──────────────┐              ┌──────────────────┐        ┌───────────────┐
│ binlog_format│              │                  │        │ binlog_events │
│ = ROW        │─replication─>│ bintrail stream  │─batch─>│ (hourly       │
│ binlog_row   │  protocol    │                  │        │  partitions)  │
│ _image=FULL  │              │  schema snapshot │        └───────┬───────┘
└──────────────┘              │  gap detection   │                │        
                              └──────────────────┘                │ rotate 
                                                                  v        
                                                          ┌───────────────┐
                                                          │ Parquet       │
                                                          │ (local / S3)  │
                                                          └───────┬───────┘
                                                                  │        
               query/recover: Index MySQL + Parquet (DuckDB) <────┘        
```

`bintrail stream`은 이벤트를 Index MySQL에 쓰고, `bintrail rotate`가 보존 기간이 지난 시간 파티션을 Parquet로 보관(로컬, 선택적으로 S3)한 뒤 지웁니다. `query`·`recover`는 Index MySQL과 Parquet 보관본을 함께 읽습니다(Parquet는 DuckDB로 읽음).

### 동작 순서

1. `bintrail doctor` — MySQL 설정 점검 (binlog_format, binlog_row_image)
2. `bintrail stream` — 복제 프로토콜(`COM_BINLOG_DUMP`)로 binlog 이벤트 수신 → Index MySQL의 `binlog_events`에 기록 (binlog 파일을 직접 읽을 수 있으면 `bintrail index` 사용 가능)
3. `bintrail rotate --retain 7d --archive-dir ... [--archive-s3 ...]` — 오래된 시간 파티션을 Parquet로 쓰고 S3에 올린 뒤 파티션 삭제
4. 사용자가 query/recover/reconstruct 명령으로 데이터 조회·복구 (Index MySQL + Parquet 보관본 병합)

### 프로토콜 레벨

```
MySQL                           bintrail
  │                                │
  │<── COM_REGISTER_SLAVE ─────────│  (replica register)
  │                                │
  │<── COM_BINLOG_DUMP_GTID ───────│  (start streaming)
  │                                │
  │─── ROTATE_EVENT ──────────────>│
  │─── GTID_LOG_EVENT ────────────>│  (transaction ID, before the transaction)
  │─── TABLE_MAP_EVENT ───────────>│  (table ID mapping)
  │─── WRITE_ROWS_EVENT ──────────>│  (INSERT)
  │─── UPDATE_ROWS_EVENT ─────────>│  (UPDATE: before+after)
  │─── DELETE_ROWS_EVENT ─────────>│  (DELETE: before image)
  │─── XID_EVENT ─────────────────>│  (commit)
  │                                │
  │   (continuous stream, connection stays open)
```

[⬆ 목차로 돌아가기](#목차)

---

## 2. 스트리밍

### MySQL 사용자 권한

```sql
-- '%'는 모든 호스트를 허용하므로 실제로는 bintrail 서버 주소로 제한 (예: 'dbtrail'@'192.0.2.20')
CREATE USER 'dbtrail'@'%' IDENTIFIED BY '<PASSWORD>';
GRANT REPLICATION SLAVE, REPLICATION CLIENT, SELECT ON *.* TO 'dbtrail'@'%';
```

| 권한                 | 용도                                                       |
|----------------------|------------------------------------------------------------|
| `REPLICATION SLAVE`  | binlog 이벤트 스트림 수신 (`COM_BINLOG_DUMP`)              |
| `REPLICATION CLIENT` | 시작 위치 탐색 (`SHOW BINARY LOG STATUS`, `@@gtid_purged`) |
| `SELECT`             | information_schema에서 스키마 스냅샷 (컬럼 타입, PK, FK)   |

🟡 dbtrail은 소스 DB에 **쓰기를 하지 않으며 캡처(stream) 경로는 잠금도 걸지 않습니다.** 캡처에는 `RELOAD`, `LOCK TABLES`, `PROCESS` 권한이 불필요합니다. 단, 첫 전체 복사본(baseline, mydumper)에는 `RELOAD`·`BACKUP_ADMIN`·`PROCESS`·`SHOW VIEW`(RDS·Aurora 등 관리형은 `LOCK TABLES`·`SHOW VIEW`)가 필요하며 짧은 잠금이 걸립니다.

### 최소 권한 (스키마 제한)

```sql
GRANT REPLICATION SLAVE, REPLICATION CLIENT ON *.* TO 'dbtrail'@'%';
GRANT SELECT ON shop.* TO 'dbtrail'@'%';  -- 모니터링할 스키마만
```

### 갭 탐지

스트리밍 중단 후 재개 시 GTID 기반으로 누락 구간을 자동 감지합니다.

```bash
bintrail status
# stream: 2026-07-06 17:30:00 (lag: 2s, gaps: 0)
#                                         ^^^^
#                                         0이어야 복구 가능
```

갭이 발생하면 `bintrail status`에 경고가 표시되며, 해당 구간의 행 복구는 불가합니다.

### 관리형 DB (RDS, Cloud SQL)

| 플랫폼           | 추가 설정                                                                                            |
|------------------|------------------------------------------------------------------------------------------------------|
| Amazon RDS       | 자동 백업 활성화(꺼지면 binlog 없음), 파라미터 그룹에서 `binlog_format=ROW`, `binlog_row_image=FULL` |
| Amazon Aurora    | 클러스터 파라미터 그룹 동일                                                                          |
| Google Cloud SQL | `--enable-bin-log`(PITR) + `binlog_row_image=full` 플래그                                            |

복제 프로토콜로 접속하므로 binlog 파일 직접 접근이 불필요합니다. 관리형 DB에서도 동작합니다.

🟡 RDS for MySQL·Aurora MySQL은 binlog 보관 시간을 따로 늘리지 않으면 binlog를 빨리 지웁니다. 스트리밍이 멈춘 동안 binlog가 지워지면 갭이 되어 그 구간은 복구할 수 없으므로, `CALL mysql.rds_set_configuration('binlog retention hours', 24);`처럼 예상 중단 시간보다 길게 보관 시간을 설정합니다(늘린 만큼 스토리지 사용량 증가).

[⬆ 목차로 돌아가기](#목차)

---

## 3. 저장 구조

### Parquet 파일 구조

`bintrail rotate --archive-dir`가 쓰는 Hive 형식 경로입니다. `--archive-s3`를 함께 주면 같은 구조로 S3에 올립니다(Athena·Glue·DuckDB 호환).

```
<archive-dir or s3://bucket/prefix>/
└── bintrail_id=<uuid>/
    ├── event_date=2026-07-06/
    │   ├── event_hour=14/
    │   │   └── events.parquet
    │   └── event_hour=15/
    │       └── events.parquet
    └── ...
```

### 이벤트당 저장 데이터

| 필드            | 설명                                                  |
|-----------------|-------------------------------------------------------|
| event_id        | 고유 ID                                               |
| event_timestamp | 변경 시각                                             |
| event_type      | INSERT / UPDATE / DELETE                              |
| schema_name     | 데이터베이스 이름                                     |
| table_name      | 테이블 이름                                           |
| pk_values       | 기본키 값 (컬럼 순서대로 파이프 문자로 구분)          |
| pk_hash         | PK의 SHA-256 해시 (빠른 조회용)                       |
| row_before      | 변경 전 행 전체 (JSON)                                |
| row_after       | 변경 후 행 전체 (JSON)                                |
| changed_columns | 변경된 컬럼 목록 (UPDATE 시)                          |
| gtid            | 트랜잭션 GTID                                         |
| connection_id   | MySQL 연결 ID (Forensics용)                           |
| query_text      | 원본 SQL (선택, `binlog_rows_query_log_events=ON` 시) |

### 이벤트 타입별 저장

| 타입   | row_before  | row_after   | 비용                         |
|--------|-------------|-------------|------------------------------|
| INSERT | —           | 전체 이미지 | floor + 1 이미지             |
| DELETE | 전체 이미지 | —           | floor + 1 이미지             |
| UPDATE | 전체 이미지 | 전체 이미지 | floor + 2 이미지 (가장 비쌈) |

### Parquet vs 다른 포맷

| 포맷    | 압축률 | 컬럼 선택 읽기 | 스키마 내장 | 분석 도구 호환             |
|---------|--------|----------------|-------------|----------------------------|
| CSV     | 낮음   | ❌             | ❌          | 제한적                     |
| JSON    | 낮음   | ❌             | ❌          | 제한적                     |
| Avro    | 중간   | ❌ (행 기반)   | ✅          | 중간                       |
| Parquet | 높음   | ✅             | ✅          | ✅ (DuckDB, Athena, Spark) |

[⬆ 목차로 돌아가기](#목차)

---

## 4. 인덱싱

### Index MySQL 역할

`stream`·`index`는 이벤트를 Index MySQL(`--index-dsn`)의 `binlog_events` 테이블에 씁니다. 이 테이블은 `event_timestamp` 기준으로 시간별 RANGE 파티션이 나뉩니다.

PK 조회는 `pk_hash`(`SHA2(pk_values, 256)`)를 덮는 `idx_pk_hash (schema_name, table_name, pk_hash, event_timestamp)` 인덱스를 쓰고, 해시 충돌에 대비해 `pk_values`도 비교합니다. 그래서 `--pk`에는 `--schema`·`--table`을 함께 지정해야 합니다.

### 쿼리 경로

```
bintrail query --index-dsn "..." --schema shop --table orders --pk 123
    │
    ├── Index MySQL: idx_pk_hash lookup (recent partitions)
    └── Parquet archive: DuckDB scan (rotated partitions, from archive_state)
    │
    v
merge: dedupe by event_id (live row wins), sort by time, apply --limit
```

### Live + Archive 병합

최근 데이터는 Index MySQL에서, rotate로 지워진 오래된 데이터는 Parquet 보관본에서 읽어 자동 병합합니다.

- 보관 위치는 `archive_state` 테이블에서 자동으로 찾습니다. `--archive-dir`·`--archive-s3`를 주면 자동 탐색을 건너뛰며 이때 `--bintrail-id`가 필요합니다.
- `--no-archive`를 주면 Index MySQL 결과만 돌려줍니다.
- 같은 `event_id`가 겹치면 Index MySQL 행을 쓰고, 시간순 정렬 뒤 `--limit`를 한 번 적용합니다.
- S3 보관본은 기본적으로 파일을 디스크에 받아 DuckDB로 읽습니다(`--ultrafast`는 `httpfs`로 직접 읽어 메모리를 더 씀).

[⬆ 목차로 돌아가기](#목차)

---

## 5. 스키마 스냅샷

### 왜 필요한가

MySQL binlog는 행을 **위치 배열**(`[1, "Alice", 42]`)로 기록합니다. 컬럼 이름이 없습니다. 스키마 스냅샷이 있어야 "첫 번째 값은 id, 두 번째는 name"을 알 수 있습니다.

### 생성

```bash
bintrail snapshot --schemas shop
# → information_schema.COLUMNS + KEY_COLUMN_USAGE + REFERENTIAL_CONSTRAINTS 캡처
```

### DDL 변경 시 주의

| 상황                               | 동작                                          |
|------------------------------------|-----------------------------------------------|
| ALTER TABLE 후 컬럼 수 변경        | 해당 테이블 이벤트 skip + 경고                |
| 컬럼 이름 변경 (수 동일)           | 잘못된 이름으로 인덱싱 가능 (위험)            |
| `binlog_row_metadata=FULL` 설정 시 | TABLE_MAP에 컬럼 이름 포함 → 불일치 즉시 오류 |

🟡 `binlog_row_metadata=FULL` 설정을 권장합니다 (MySQL 8.0+):

```sql
SET PERSIST binlog_row_metadata = 'FULL';
```

RDS·Aurora에서는 `SET PERSIST` 대신 파라미터 그룹에서 설정합니다. 이렇게 하면 스키마 변경을 자동 감지하여 corrupt 데이터 인덱싱을 방지합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 6. 용량 계획

### 이벤트당 크기 (측정값, InnoDB)

| 소스 행 형태                       | INSERT/DELETE | UPDATE  |
|------------------------------------|---------------|---------|
| Narrow (4컬럼, 60B 이미지)         | ~0.85 KB      | ~1.0 KB |
| Typical OLTP (15컬럼, 380B 이미지) | ~1.2 KB       | ~1.6 KB |
| Wide (40컬럼, 1.5KB 텍스트 포함)   | ~3.8 KB       | ~8.7 KB |

### 용량 추정 공식

```
일일 저장량 = 일일 변경 이벤트 수 × 이벤트당 크기

예시: OLTP 서버, 일 500만 이벤트 (70% UPDATE, 20% INSERT, 10% DELETE)
  UPDATE: 3,500,000 × 1.6 KB = 5.6 GB
  INSERT: 1,000,000 × 1.2 KB = 1.2 GB
  DELETE:   500,000 × 1.2 KB = 0.6 GB
  합계: ~7.4 GB/일 → ~222 GB/월

Parquet+zstd 보관 후 (S3): 약 30~60배 축소 → ~4~7 GB/월
```

### 비용 요소

| 항목                  | 내용                                              |
|-----------------------|---------------------------------------------------|
| `query_text` 저장     | 모든 행 이벤트에 SQL 복사 → 대량 DML 시 비용 증가 |
| Wide 테이블           | 컬럼 40개 + 긴 TEXT → UPDATE당 8.7KB              |
| binlog_row_image=FULL | 모든 컬럼 포함 (MINIMAL 대비 크지만 필수)         |

### 용량 모니터링

```bash
bintrail doctor --index-dsn "..." --retain 30d
# 최근 24시간 파티션 통계로 일일 이벤트 수·이벤트당 크기를 재고 보존 기간 기준 크기를 예측
# 예측이 여유 공간을 넘으면 FAIL, 70%를 넘으면 WARN
```

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- [recovery_guide.md](./recovery_guide.md)
- dbtrail Streaming docs: [github.com/dbtrail/dbtrail/blob/main/docs/streaming.md](https://github.com/dbtrail/dbtrail/blob/main/docs/streaming.md) — ★★★☆☆
- dbtrail Capacity (Parquet 보관 30~60배 축소, `doctor --retain`): [docs/capacity.md](https://github.com/dbtrail/dbtrail/blob/main/docs/capacity.md) — ★★★☆☆
- dbtrail Indexing (`pk_values`·`binlog_events`): [docs/indexing.md](https://github.com/dbtrail/dbtrail/blob/main/docs/indexing.md) — ★★★☆☆
- dbtrail Rotation and status (`rotate --archive-dir`·`--archive-s3`, Hive 경로): [docs/rotation-and-status.md](https://github.com/dbtrail/dbtrail/blob/main/docs/rotation-and-status.md) — ★★★☆☆ (확인일 2026-11-16)
- dbtrail Query and recovery (live + archive 병합, DuckDB): [docs/query-and-recovery.md](https://github.com/dbtrail/dbtrail/blob/main/docs/query-and-recovery.md) — ★★★☆☆ (확인일 2026-11-16)
- MySQL GTID 수명 주기 (Gtid_log_event는 트랜잭션 앞): [GTID Life Cycle](https://dev.mysql.com/doc/refman/8.4/en/replication-gtids-lifecycle.html) — ★★★☆☆
- Cloud SQL 바이너리 로그 (PITR): [Configure point-in-time recovery](https://docs.cloud.google.com/sql/docs/mysql/backup-recovery/configure-pitr) — ★★★☆☆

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
