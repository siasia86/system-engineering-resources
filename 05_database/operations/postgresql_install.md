# PostgreSQL 설치 가이드

## 목차

| 섹션                                                                                                                                                           |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [1. 개요](#1-개요) / [2. Ubuntu 설치](#2-ubuntu-설치) / [3. RHEL 계열 설치](#3-rhel-계열-설치)                                                                 |
| [4. 초기 보안 설정](#4-초기-보안-설정) / [5. 기본 설정 (postgresql.conf)](#5-기본-설정-postgresqlconf) / [6. 접속 제어 (pg_hba.conf)](#6-접속-제어-pg_hbaconf) |
| [7. 복제 설정](#7-복제-설정) / [8. 방화벽 설정](#8-방화벽-설정) / [9. 설치 검증](#9-설치-검증) / [10. 트러블슈팅](#10-트러블슈팅)                              |
| [11. 기본 사용법](#11-기본-사용법)                                                                                                                             |

---

## 1. 개요

### 시스템 요구사항

| 항목   | 최소          | 권장 (프로덕션)                          |
|--------|---------------|------------------------------------------|
| CPU    | 1 core        | 4 core 이상                              |
| RAM    | 1 GB          | 8 GB 이상                                |
| 디스크 | 5 GB          | SSD 100 GB 이상                          |
| OS     | Ubuntu 22.04+ | Ubuntu 24.04 / Rocky 9 / Alma 9 / RHEL 9 |
| 포트   | 5432/tcp      | 5432/tcp                                 |

### 버전 선택 기준

| 버전          | EOL     | 현재 마이너 | 권장 여부                     |
|---------------|---------|-------------|-------------------------------|
| PostgreSQL 14 | 2026-11 | 14.25       | 🔴 지원 종료, 업그레이드 필요 |
| PostgreSQL 15 | 2027-11 | 15.20       | ✅ 안정적                     |
| PostgreSQL 16 | 2028-11 | 16.16       | ✅ 안정적, 운영 권장          |
| PostgreSQL 17 | 2029-11 | 17.12       | ✅ 신규 구축 권장             |
| PostgreSQL 18 | 2030-11 | 18.7        | ✅ 신규 구축 권장             |
| PostgreSQL 19 | 2031-11 | 19.0        | 🟡 최신, 첫 마이너 후 검토    |

🟡 2026-12-21에 [Versioning Policy](https://www.postgresql.org/support/versioning/)에서 확인한 값입니다. PostgreSQL 14는 2026-11-12 14.25를 마지막으로 지원이 끝났습니다. PostgreSQL 19는 2026-11-19에 출시되었으며, 이 문서의 설치 예시는 18 기준입니다. 19는 확장·드라이버 호환을 확인한 뒤 도입합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 2. Ubuntu 설치

### Ubuntu 버전별 차이

| 항목                   | Ubuntu 22.04 (Jammy)            | Ubuntu 24.04 (Noble)                       |
|------------------------|---------------------------------|--------------------------------------------|
| 기본 저장소 PostgreSQL | 14.x                            | 16.x                                       |
| PGDG 최신 버전         | 18                              | 18                                         |
| DB 생성 로케일         | `LC_COLLATE 'en_US.UTF-8'` 가능 | `LOCALE 'C.UTF-8'` 권장 (locale 미설치 시) |
| 설정 파일 경로         | `/etc/postgresql/14/main/`      | `/etc/postgresql/16/main/`                 |
| 로그 경로              | `/var/log/postgresql/`          | `/var/log/postgresql/`                     |

🟡 PostgreSQL의 기본 locale provider는 `libc`입니다(initdb `--locale-provider` 기본값). ICU는 `LOCALE_PROVIDER 'icu'`로 지정할 때만 씁니다.
`LC_COLLATE 'en_US.UTF-8'` 방식은 해당 locale이 OS에 설치돼 있으면 동작하지만, 최소 설치 이미지처럼 locale이 없으면 오류가 발생할 수 있습니다. `LOCALE 'C.UTF-8'` 사용을 권장합니다.

#### ICU provider란

PostgreSQL에서 문자열을 **정렬(sort)하고 비교(compare)하는 엔진**을 "collation provider"라고 합니다. 두 가지 provider가 있습니다:

| provider    | 설명                                                      | 정렬 규칙 출처                 |
|-------------|-----------------------------------------------------------|--------------------------------|
| libc (기존) | OS의 glibc 라이브러리 사용                                | `/usr/lib/locale/` (OS locale) |
| ICU (신규)  | ICU(International Components for Unicode) 라이브러리 사용 | ICU 내장 데이터                |

**ICU를 고려하는 이유:**

```
libc 문제:
  - OS 업그레이드 시 glibc 버전 변경 → 정렬 순서 변경 가능
  - 같은 'en_US.UTF-8'이라도 OS·glibc 버전에 따라 정렬 결과가 다를 수 있음
  - 인덱스가 정렬 순서 기반 → 인덱스 손상 위험 (REINDEX 필요)

ICU 장점과 주의:
  - OS locale 설치 여부와 무관 (ICU 데이터 사용)
  - 동일 ICU 버전이면 어떤 OS에서든 동일 정렬 결과
  - 단, ICU는 외부 라이브러리 → ICU 버전이 바뀌면 정렬 결과도 바뀔 수 있음 (REINDEX 필요)
```

**실제 영향 (사용자 관점):**

```sql
-- libc provider (기존 방식)
CREATE DATABASE mydb
    ENCODING 'UTF8'
    LC_COLLATE 'en_US.UTF-8'    -- OS에 이 locale이 설치돼 있어야 함
    TEMPLATE template0;

-- ICU provider (신규 방식)
CREATE DATABASE mydb
    ENCODING 'UTF8'
    LOCALE_PROVIDER 'icu'
    ICU_LOCALE 'en-US'          -- OS locale 불필요, ICU 내장 데이터 사용
    TEMPLATE template0;

-- 간편 방식 (libc + C.UTF-8 — 대부분의 Linux에서 동작)
CREATE DATABASE mydb
    ENCODING 'UTF8'
    LOCALE 'C.UTF-8'            -- C.UTF-8은 OS가 제공해야 함 (C/POSIX는 항상 있음)
    TEMPLATE template0;
```

**정리:**

| 상황                             | 사용할 방식                                    |
|----------------------------------|------------------------------------------------|
| 새 프로젝트 (정렬 안정성 중요)   | `LOCALE_PROVIDER 'icu'` + `ICU_LOCALE 'en-US'` |
| 간단하게 (정렬 불필요/영문 위주) | `LOCALE 'C.UTF-8'` (가장 호환성 높음)          |
| 기존 DB 호환 유지                | `LC_COLLATE 'en_US.UTF-8'` + locale 설치 확인  |

🟡 PostgreSQL 17부터는 플랫폼에 의존하지 않는 `builtin` provider(`LOCALE_PROVIDER 'builtin'` + `BUILTIN_LOCALE 'C.UTF-8'`)도 쓸 수 있습니다. glibc·ICU 같은 외부 라이브러리를 쓰지 않지만, 정렬은 코드 포인트 값만 따르므로 언어별 정렬 규칙은 적용되지 않습니다.

### 2-1. 시스템 업데이트

```bash
sudo apt update && sudo apt upgrade -y
```

### 2-2. 설치 방법 A: APT (Ubuntu 기본 저장소)

Ubuntu 22.04 / 24.04 모두 동일하게 적용됩니다.

```bash
sudo apt install postgresql postgresql-contrib -y
sudo systemctl enable --now postgresql
```

🟡 Ubuntu 기본 저장소 버전은 최신이 아닐 수 있습니다. 특정 버전이 필요하면 방법 B를 사용합니다.

### 2-3. 설치 방법 B: PostgreSQL 공식 저장소 (PGDG)

Ubuntu 22.04 / 24.04 모두 동일하게 적용됩니다.

```bash
# 저장소 키 및 소스 추가
sudo apt install curl ca-certificates -y
sudo install -d /usr/share/postgresql-common/pgdg
sudo curl -o /usr/share/postgresql-common/pgdg/apt.postgresql.org.asc \
    --fail https://www.postgresql.org/media/keys/ACCC4CF8.asc

sudo sh -c 'echo "deb [signed-by=/usr/share/postgresql-common/pgdg/apt.postgresql.org.asc] \
    https://apt.postgresql.org/pub/repos/apt $(lsb_release -cs)-pgdg main" \
    > /etc/apt/sources.list.d/pgdg.list'

sudo apt update
sudo apt install postgresql-18 -y   # 또는 postgresql-17
sudo systemctl enable --now postgresql
```

### 2-4. DB 생성 로케일

```sql
-- Ubuntu 22.04: 아래 방식 모두 가능
CREATE DATABASE mydb
    ENCODING 'UTF8'
    LC_COLLATE 'en_US.UTF-8'
    LC_CTYPE 'en_US.UTF-8'
    TEMPLATE template0;

-- en_US.UTF-8 locale이 없는 환경 (최소 설치 이미지 등): C.UTF-8 사용
CREATE DATABASE mydb
    ENCODING 'UTF8'
    LOCALE 'C.UTF-8'
    TEMPLATE template0;
```

### 2-5. 설치 확인

```bash
psql --version
sudo systemctl status postgresql
```

[⬆ 목차로 돌아가기](#목차)

---

## 3. RHEL 계열 설치

Rocky Linux, AlmaLinux, RHEL, CentOS Stream에서 동일하게 적용됩니다.

### 배포판별 EL 버전 대응

| 배포판                       | EL 버전 | PGDG RPM 경로 키워드 |
|------------------------------|---------|----------------------|
| RHEL 8 / Rocky 8 / Alma 8    | EL-8    | `EL-8`               |
| RHEL 9 / Rocky 9 / Alma 9    | EL-9    | `EL-9`               |
| CentOS Stream 9              | EL-9    | `EL-9`               |
| RHEL 10 / Rocky 10 / Alma 10 | EL-10   | `EL-10`              |

### 3-1. 시스템 업데이트

```bash
sudo dnf update -y
```

### 3-2. PostgreSQL 공식 저장소 (PGDG)

```bash
# EL10 (Rocky 10 / Alma 10 / RHEL 10)
sudo dnf install -y https://download.postgresql.org/pub/repos/yum/reporpms/EL-10-x86_64/pgdg-redhat-repo-latest.noarch.rpm
```

```bash
# EL9 (Rocky 9 / Alma 9 / RHEL 9 / CentOS Stream 9)
sudo dnf install -y https://download.postgresql.org/pub/repos/yum/reporpms/EL-9-x86_64/pgdg-redhat-repo-latest.noarch.rpm
```

```bash
# EL8 (Rocky 8 / Alma 8 / RHEL 8)
sudo dnf install -y https://download.postgresql.org/pub/repos/yum/reporpms/EL-8-x86_64/pgdg-redhat-repo-latest.noarch.rpm
# EL8만: AppStream 내장 PostgreSQL 모듈 비활성화 (PGDG 공식 설치 스크립트 기준)
sudo dnf -qy module disable postgresql
```

서버의 EL 버전에 맞는 위 저장소 블록 하나만 실행한 뒤 설치합니다.

```bash
# PostgreSQL 18 설치
sudo dnf install -y postgresql18-server postgresql18-contrib  # 또는 17

# DB 클러스터 초기화
sudo /usr/pgsql-18/bin/postgresql-18-setup initdb  # 버전에 맞게

sudo systemctl enable --now postgresql-18
```

### 3-3. SELinux 설정

RHEL 계열은 SELinux가 기본 활성화되어 있습니다.

```bash
# SELinux 상태 확인
getenforce

# 기본 포트(5432) 사용 시 추가 설정 불필요
# 비표준 포트(예: 5433) 사용 시 (semanage가 없으면 sudo dnf install -y policycoreutils-python-utils)
sudo semanage port -a -t postgresql_port_t -p tcp 5433

# 데이터 디렉토리 변경 시 컨텍스트 설정
sudo semanage fcontext -a -t postgresql_db_t "/data/pgsql(/.*)?"
sudo restorecon -Rv /data/pgsql
```

### 3-4. 설치 확인

```bash
psql --version
sudo systemctl status postgresql-18
```

[⬆ 목차로 돌아가기](#목차)

---

## 4. 초기 보안 설정

### 4-1. postgres 계정으로 접속

PostgreSQL 설치 시 OS 계정 `postgres`와 DB 슈퍼유저 `postgres`가 자동 생성됩니다.

```bash
sudo -u postgres psql
```

### 4-2. postgres 슈퍼유저 패스워드 설정

```sql
ALTER USER postgres WITH ENCRYPTED PASSWORD '<PASSWORD>';
\q
```

🟡 SQL 문에 비밀번호를 직접 쓰면 psql 기록 파일(`~/.psql_history`)과, `log_statement` 설정에 따라 서버 로그에 평문으로 남을 수 있습니다. psql에서는 `\password postgres`로 입력하면 해시된 값만 서버로 전송됩니다.

### 4-3. 애플리케이션 전용 계정 및 DB 생성

```sql
-- DB 생성
-- LOCALE 'C.UTF-8' 권장 (OS에 en_US.UTF-8 locale이 없으면 LC_COLLATE 오류 가능)
CREATE DATABASE mydb
    ENCODING 'UTF8'
    LOCALE 'C.UTF-8'
    TEMPLATE template0;

-- 전용 계정 생성 (따옴표 없이 생성 시 소문자로 저장됨)
CREATE USER secureuser123 WITH ENCRYPTED PASSWORD '<PASSWORD>';

-- 권한 부여
GRANT CONNECT ON DATABASE mydb TO secureuser123;
\c mydb
GRANT USAGE ON SCHEMA public TO secureuser123;
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO secureuser123;
ALTER DEFAULT PRIVILEGES IN SCHEMA public
    GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO secureuser123;
-- SERIAL 열에 INSERT하려면 시퀀스 권한도 필요
GRANT USAGE, SELECT ON ALL SEQUENCES IN SCHEMA public TO secureuser123;
ALTER DEFAULT PRIVILEGES IN SCHEMA public
    GRANT USAGE, SELECT ON SEQUENCES TO secureuser123;
```

[⬆ 목차로 돌아가기](#목차)

---

## 5. 기본 설정 (postgresql.conf)

```bash
# Ubuntu (버전에 따라 경로 다름)
sudo vi /etc/postgresql/18/main/postgresql.conf

# RHEL 계열 (Rocky / Alma / RHEL)
sudo vi /var/lib/pgsql/18/data/postgresql.conf
```

```ini
# 연결
listen_addresses = '*'          # 원격 접속 허용 (기본: localhost)
port             = 5432
max_connections  = 200

# 메모리
shared_buffers          = 2GB   # RAM의 25% 권장
effective_cache_size    = 6GB   # RAM의 75% 권장
work_mem                = 64MB  # 정렬/해시 작업당 메모리 (쿼리 하나가 여러 배 사용, 연결 수와 곱해짐)
maintenance_work_mem    = 512MB # VACUUM, CREATE INDEX 등

# WAL / 내구성
wal_level               = replica       # 복제 사용 시 (기본: replica)
synchronous_commit      = on
checkpoint_completion_target = 0.9
wal_buffers             = 64MB

# 쿼리 최적화
random_page_cost        = 1.1   # SSD 사용 시 (HDD: 4.0)
effective_io_concurrency = 200  # SSD 사용 시

# 로그
logging_collector       = on
log_directory           = 'log'
log_filename            = 'postgresql-%Y-%m-%d.log'
log_min_duration_statement = 1000   # 1초 이상 쿼리 기록
log_line_prefix         = '%t [%p] %u@%d '

# 자동 VACUUM
autovacuum              = on
```

```bash
sudo systemctl restart postgresql      # Ubuntu
sudo systemctl restart postgresql-18   # RHEL 계열
```

[⬆ 목차로 돌아가기](#목차)

---

## 6. 접속 제어 (pg_hba.conf)

클라이언트 인증 방식을 제어하는 파일.

```bash
# Ubuntu
sudo vi /etc/postgresql/18/main/pg_hba.conf

# RHEL 계열 (Rocky / Alma / RHEL)
sudo vi /var/lib/pgsql/18/data/pg_hba.conf
```

```
# TYPE  DATABASE   USER           ADDRESS          METHOD
# 로컬 소켓 접속
local   all        postgres                        peer
local   all        all                             scram-sha-256

# 로컬 TCP 접속
host    all        all            127.0.0.1/32     scram-sha-256
host    all        all            ::1/128          scram-sha-256

# 애플리케이션 서버 접속 허용
host    mydb       secureuser123  10.0.1.0/24      scram-sha-256

# 복제 전용 계정
host    replication repl          10.0.1.0/24      scram-sha-256

# 원격 접속 전면 차단 (명시적)
# host  all        all            0.0.0.0/0        reject
```

🟡 `trust` 방식은 패스워드 없이 접속을 허용하므로 프로덕션에서 사용 금지.

```bash
# 설정 반영 (재시작 없이)
sudo -u postgres psql -c "SELECT pg_reload_conf();"
```

[⬆ 목차로 돌아가기](#목차)

---

## 7. 복제 설정

복제 상세 설정은 [rdbms_replication.md](./rdbms_replication.md) 참고.

### 복제 전용 계정 생성

```sql
CREATE USER repl WITH REPLICATION ENCRYPTED PASSWORD '<PASSWORD>';
```

### postgresql.conf (Primary)

```ini
wal_level           = replica
max_wal_senders     = 5
wal_keep_size       = 1GB
```

### Standby 초기화

```bash
# Standby에서 실행. 대상 디렉터리는 비어 있어야 하므로 기존 것은 이름을 바꿔 보존
# Ubuntu 기준. RHEL 계열은 서비스 postgresql-18, 데이터 디렉터리 /var/lib/pgsql/18/data
sudo systemctl stop postgresql
sudo -u postgres mv /var/lib/postgresql/18/main /var/lib/postgresql/18/main.bak

sudo -u postgres pg_basebackup \
    -h 10.0.1.10 \
    -U repl \
    -D /var/lib/postgresql/18/main \
    -P -Xs -R

sudo systemctl start postgresql
```

[⬆ 목차로 돌아가기](#목차)

---

## 8. 방화벽 설정

### Ubuntu (ufw)

```bash
sudo ufw allow from 10.0.1.0/24 to any port 5432
sudo ufw reload
sudo ufw status
```

### Rocky Linux (firewalld)

```bash
sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="10.0.1.0/24" port port="5432" protocol="tcp" accept'
sudo firewall-cmd --reload
sudo firewall-cmd --list-all
```

[⬆ 목차로 돌아가기](#목차)

---

## 9. 설치 검증

```bash
# 서비스 상태
sudo systemctl status postgresql      # Ubuntu
sudo systemctl status postgresql-18   # RHEL 계열 (버전에 맞게)

# 포트 리스닝 확인
ss -tlnp | grep 5432

# 접속 테스트
psql -h localhost -U secureuser123 -d mydb -c "SELECT version(), now();"

# 슬로우 쿼리 로그 확인
sudo tail -f /var/lib/postgresql/18/main/log/postgresql-$(date +%Y-%m-%d).log
```

```sql
-- 주요 설정 확인
SHOW shared_buffers;
SHOW max_connections;
SHOW wal_level;
SHOW listen_addresses;

-- 현재 접속 확인
SELECT client_addr, usename, datname, state
FROM pg_stat_activity
WHERE state IS NOT NULL;
```

[⬆ 목차로 돌아가기](#목차)

---

## 10. 트러블슈팅

| 증상                                              | 원인                             | 해결 방법                                           |
|---------------------------------------------------|----------------------------------|-----------------------------------------------------|
| `FATAL: role "user" does not exist`               | DB 계정 미생성                   | `CREATE USER` 실행                                  |
| `FATAL: password authentication failed`           | 패스워드 불일치 또는 pg_hba 설정 | pg_hba.conf 인증 방식 확인, 패스워드 재설정         |
| `could not connect to server: Connection refused` | 서비스 미실행 또는 포트 차단     | `systemctl status postgresql`, 방화벽 확인          |
| `FATAL: no pg_hba.conf entry for host`            | pg_hba.conf 허용 규칙 없음       | 해당 IP/계정 규칙 추가 후 `pg_reload_conf()`        |
| `FATAL: database "mydb" does not exist`           | DB 미생성                        | `CREATE DATABASE mydb;`                             |
| `out of shared memory`                            | lock 테이블 부족                 | `max_locks_per_transaction` 증가 후 재시작          |
| Rocky: `initdb` 미실행                            | 클러스터 초기화 누락             | `sudo /usr/pgsql-18/bin/postgresql-18-setup initdb` |

### 디버깅 명령

```bash
# 에러 로그 확인
# logging_collector = on (5절) 기준: data_directory 아래 log/
sudo sh -c 'tail -n 100 /var/lib/postgresql/18/main/log/postgresql-*.log'  # Ubuntu
sudo sh -c 'tail -n 100 /var/lib/pgsql/18/data/log/postgresql-*.log'       # RHEL 계열
# Ubuntu에서 logging_collector = off이면 /var/log/postgresql/postgresql-18-main.log

# 현재 Lock 대기 확인
sudo -u postgres psql -c "
SELECT pid, wait_event_type, wait_event, query
FROM pg_stat_activity
WHERE wait_event IS NOT NULL;"

# DB 크기 확인
sudo -u postgres psql -c "
SELECT datname, pg_size_pretty(pg_database_size(datname))
FROM pg_database ORDER BY pg_database_size(datname) DESC;"
```

[⬆ 목차로 돌아가기](#목차)

---

## 11. 기본 사용법

### 접속

```bash
# OS postgres 계정으로 접속 (peer 인증)
sudo -u postgres psql

# 특정 DB 접속
sudo -u postgres psql -d mydb

# 패스워드 인증 (TCP)
psql -h localhost -U secureuser123 -d mydb

# 원격 접속
psql -h 10.0.1.10 -U secureuser123 -d mydb
```

### psql 주요 메타 명령

| 명령어     | 설명                     |
|------------|--------------------------|
| `\l`       | DB 목록                  |
| `\c mydb`  | DB 전환                  |
| `\dt`      | 테이블 목록              |
| `\d users` | 테이블 구조              |
| `\du`      | 사용자 목록              |
| `\timing`  | 쿼리 실행 시간 표시 토글 |
| `\q`       | 종료                     |

### DB / 테이블 기본 조작

```sql
-- DB 생성 / 삭제 (DROP DATABASE는 되돌릴 수 없으므로 예시는 별도 이름 사용)
CREATE DATABASE testdb ENCODING 'UTF8' LOCALE 'C.UTF-8' TEMPLATE template0;
DROP DATABASE testdb;

-- 테이블 생성
CREATE TABLE users (
    id         SERIAL       PRIMARY KEY,
    username   VARCHAR(50)  NOT NULL,
    email      VARCHAR(100) NOT NULL UNIQUE,
    created_at TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);

-- CRUD
INSERT INTO users (username, email) VALUES ('alice', 'alice@example.com');
SELECT * FROM users WHERE id = 1;
UPDATE users SET email = 'new@example.com' WHERE id = 1;
DELETE FROM users WHERE id = 1;
```

### 사용자 관리

```sql
-- 계정 목록
\du

-- 권한 확인
\dp users

-- 패스워드 변경
ALTER USER secureuser123 WITH ENCRYPTED PASSWORD '<NEW_PASSWORD>';

-- 계정 삭제 (4-3처럼 권한을 준 계정은 그대로 DROP하면 의존 객체 오류)
-- DROP OWNED BY는 그 계정 소유 객체도 지우므로 소유 객체가 없는지 먼저 확인. 권한을 준 DB마다 실행
\c mydb
DROP OWNED BY secureuser123;
DROP USER secureuser123;
```

### 백업 / 복원

```bash
# 로컬 소켓은 peer 인증이라 OS postgres 계정으로 실행 (파일은 현재 사용자가 만들고 읽음)
# 단일 DB 백업 (plain SQL)
sudo -u postgres pg_dump mydb > mydb_$(date +%Y%m%d).sql

# 단일 DB 백업 (custom 형식, 압축)
sudo -u postgres pg_dump -Fc mydb > mydb_$(date +%Y%m%d).dump

# 전체 백업
sudo -u postgres pg_dumpall > all_$(date +%Y%m%d).sql

# 복원 (plain SQL)
sudo -u postgres psql -d mydb < mydb_20260504.sql

# 복원 (custom 형식)
sudo -u postgres pg_restore -d mydb < mydb_20260504.dump
```

### 서비스 관리

```bash
sudo systemctl status postgresql   # status 자리에 start·stop·restart

# 설정 반영 (재시작 없이)
sudo -u postgres psql -c "SELECT pg_reload_conf();"

# 현재 접속 세션 확인
sudo -u postgres psql -c "SELECT pid, usename, datname, state, query FROM pg_stat_activity WHERE state IS NOT NULL;"
```

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- PostgreSQL Documentation: [Installation](https://www.postgresql.org/docs/18/installation.html) — ★★★☆☆
- PostgreSQL Documentation: [Client Authentication](https://www.postgresql.org/docs/18/client-authentication.html) — ★★★☆☆
- PostgreSQL 18 Documentation: [Password Authentication](https://www.postgresql.org/docs/18/auth-password.html) (MD5 비밀번호 deprecated) — ★★★☆☆ (확인일 2026-11-16)
- PostgreSQL Documentation: [Server Configuration](https://www.postgresql.org/docs/18/runtime-config.html) — ★★★☆☆
- PostgreSQL: [Versioning Policy](https://www.postgresql.org/support/versioning/) (현재 마이너·지원 종료일) — ★★★☆☆
- PostgreSQL Documentation: [initdb](https://www.postgresql.org/docs/18/app-initdb.html) (`--locale-provider` 기본값 `libc`) — ★★★☆☆
- PostgreSQL Documentation: [Locale Support](https://www.postgresql.org/docs/18/locale.html) (libc·ICU·builtin provider) — ★★★☆☆
- PostgreSQL Documentation: [Lock Management](https://www.postgresql.org/docs/18/runtime-config-locks.html) (`max_locks_per_transaction`) — ★★★☆☆
- PostgreSQL: [Red Hat family Linux downloads](https://www.postgresql.org/download/linux/redhat/) (EL8만 모듈 비활성화) — ★★★☆☆
- PostgreSQL 17 Release Notes: [E.12. Release 17](https://www.postgresql.org/docs/17/release-17.html) (builtin collation provider 추가) — ★★★☆☆
- PostgreSQL Documentation: [CREATE DATABASE](https://www.postgresql.org/docs/18/sql-createdatabase.html) (`BUILTIN_LOCALE`) — ★★★☆☆
- [rdbms_replication.md](./rdbms_replication.md)

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-05-04

**마지막 업데이트**: 2026-12-22

© 2026 siasia86. Licensed under CC BY 4.0.
