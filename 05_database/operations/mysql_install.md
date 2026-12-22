# MySQL 설치 가이드

## 목차

| 섹션                                                                                                                |
|---------------------------------------------------------------------------------------------------------------------|
| [1. 개요](#1-개요) / [2. Ubuntu 설치](#2-ubuntu-설치) / [3. RHEL 계열 설치](#3-rhel-계열-설치)                      |
| [4. 초기 보안 설정](#4-초기-보안-설정) / [5. 기본 설정 (my.cnf)](#5-기본-설정-mycnf) / [6. 복제 설정](#6-복제-설정) |
| [7. 방화벽 설정](#7-방화벽-설정) / [8. 설치 검증](#8-설치-검증) / [9. 트러블슈팅](#9-트러블슈팅)                    |
| [10. 기본 사용법](#10-기본-사용법)                                                                                  |

---

## 1. 개요

### 시스템 요구사항

| 항목   | 최소          | 권장 (프로덕션)                          |
|--------|---------------|------------------------------------------|
| CPU    | 1 core        | 4 core 이상                              |
| RAM    | 1 GB          | 8 GB 이상                                |
| 디스크 | 5 GB          | SSD 100 GB 이상                          |
| OS     | Ubuntu 22.04+ | Ubuntu 24.04 / Rocky 9 / Alma 9 / RHEL 9 |
| 포트   | 3306/tcp      | 3306/tcp                                 |

### 버전 선택 기준

| 버전            | 상태                     | 권장 여부                     |
|-----------------|--------------------------|-------------------------------|
| MySQL 8.0       | 지원 종료 (2026-04-30)   | ❌ 신규 구축 금지, 8.4로 전환 |
| MySQL 8.4       | LTS (2032-04 EOL)        | ✅ 신규 구축 권장             |
| MySQL 9.7       | LTS (2034-04 EOL)        | ✅ 신규 구축 가능             |
| MySQL 26.x 이후 | Innovation (연월 버전명) | 실험적 기능 평가용            |

9.7은 순번 버전명의 마지막 LTS이며, 이후 릴리스는 `26.7`(2026년 7월)처럼 연월 버전명을 씁니다. Innovation 릴리스는 다음 Innovation 릴리스가 나올 때까지만 지원됩니다(MySQL Releases 문서, 확인일 2026-12-21).

LTS는 Oracle Lifetime Support 정책에 따라 Premier 5년과 Extended 3년을 지원합니다. Oracle Lifetime Support 정책 문서(Technology 제품군)의 MySQL Database 항목은 8.0을 Extended 2026-04, 8.4를 Premier 2029-04·Extended 2032-04, 9.7을 GA 2026-04·Premier 2031-04·Extended 2034-04로 적습니다. 표의 EOL은 Extended Support 종료 월입니다(확인일 2026-12-21).

[⬆ 목차로 돌아가기](#목차)

---

## 2. Ubuntu 설치

### Ubuntu 버전별 차이

| 항목              | Ubuntu 22.04 (Jammy)                 | Ubuntu 24.04 (Noble)                 |
|-------------------|--------------------------------------|--------------------------------------|
| 기본 저장소 MySQL | 8.0.x                                | 8.0.x                                |
| root 인증 방식    | `auth_socket`                        | `auth_socket`                        |
| my.cnf 경로       | `/etc/mysql/mysql.conf.d/mysqld.cnf` | `/etc/mysql/mysql.conf.d/mysqld.cnf` |
| Python 기본       | 3.10                                 | 3.12                                 |

### 2-1. 시스템 업데이트

```bash
sudo apt update && sudo apt upgrade -y
```

### 2-2. 설치 방법 A: APT (Ubuntu 기본 저장소)

Ubuntu 22.04 / 24.04 모두 동일하게 적용됩니다.

```bash
sudo apt install mysql-server -y
sudo systemctl enable --now mysql
```

🟡 Ubuntu 22.04 / 24.04 기본 저장소의 MySQL은 8.0입니다(Oracle 지원은 2026-04-30 종료, 배포판 패키지 지원 기간은 배포판 수명 주기를 따름). 8.4가 필요하면 방법 B를 사용합니다.

### 2-3. 설치 방법 B: MySQL 공식 저장소

```bash
# MySQL APT 저장소 패키지 다운로드
wget https://dev.mysql.com/get/mysql-apt-config_0.8.40-1_all.deb
sudo dpkg -i mysql-apt-config_0.8.40-1_all.deb
# 대화형 메뉴에서 MySQL 8.4 선택 후 OK

sudo apt update
sudo apt install mysql-server -y
sudo systemctl enable --now mysql
```

### 2-4. Ubuntu 24.04 특이사항

Ubuntu 24.04는 `auth_socket` 플러그인이 기본값이므로 `sudo mysql -u root`로 접속합니다.
패스워드 인증이 필요하면 섹션 4-4 참고.

```bash
# Ubuntu 24.04: root 인증 방식 확인
sudo mysql -u root -e "SELECT user, host, plugin FROM mysql.user WHERE user='root';"
# plugin: auth_socket
```

### 2-5. 설치 확인

```bash
mysql --version
sudo systemctl status mysql
```

[⬆ 목차로 돌아가기](#목차)

---

## 3. RHEL 계열 설치

Rocky Linux, AlmaLinux, RHEL, CentOS Stream에서 동일하게 적용됩니다.

### 배포판별 EL 버전 대응

| 배포판                       | EL 버전 | 저장소 RPM 경로 키워드 |
|------------------------------|---------|------------------------|
| RHEL 8 / Rocky 8 / Alma 8    | el8     | `el8`                  |
| RHEL 9 / Rocky 9 / Alma 9    | el9     | `el9`                  |
| CentOS Stream 9              | el9     | `el9`                  |
| RHEL 10 / Rocky 10 / Alma 10 | el10    | `el10`                 |

### 3-1. 시스템 업데이트

```bash
sudo dnf update -y
```

### 3-2. 설치 방법 A: DNF (AppStream)

AppStream 저장소에 포함된 버전을 사용합니다. 최신 버전이 필요하면 방법 B를 사용합니다.

```bash
# 사용 가능한 MySQL 모듈 확인 (EL8 / EL9)
sudo dnf module list mysql

# EL8: mysql:8.0 모듈 (Oracle 지원은 2026-04-30 종료, 배포판 패키지 지원 기간은 배포판 수명 주기를 따름)
sudo dnf module enable mysql:8.0 -y
sudo dnf install mysql-server -y
```

```bash
# EL9: 기본 mysql-server 패키지가 8.0, 8.4는 mysql:8.4 모듈 스트림
sudo dnf module enable mysql:8.4 -y   # 8.4가 필요할 때
sudo dnf install mysql-server -y
```

```bash
# EL10: 모듈 없음, 8.4 패키지 이름으로 설치
sudo dnf install mysql8.4-server -y
```

서버의 EL 버전에 맞는 위 블록 하나만 실행한 뒤 서비스를 시작합니다.

```bash
sudo systemctl enable --now mysqld
```

### 3-3. 설치 방법 B: MySQL 공식 저장소

```bash
# EL10 (Rocky 10 / Alma 10 / RHEL 10)
sudo dnf install -y https://dev.mysql.com/get/mysql84-community-release-el10-3.noarch.rpm
```

```bash
# EL9 (Rocky 9 / Alma 9 / RHEL 9 / CentOS Stream 9)
sudo dnf install -y https://dev.mysql.com/get/mysql84-community-release-el9-4.noarch.rpm
```

```bash
# EL8 (Rocky 8 / Alma 8 / RHEL 8)
sudo dnf install -y https://dev.mysql.com/get/mysql84-community-release-el8-3.noarch.rpm
sudo dnf module disable mysql -y   # EL8만: 기본 mysql 모듈이 공식 저장소 패키지를 가림
```

서버의 EL 버전에 맞는 위 저장소 블록 하나만 실행한 뒤 설치합니다.

```bash
sudo dnf install mysql-community-server -y
sudo systemctl enable --now mysqld
```

### 3-4. 임시 root 패스워드 확인

MySQL 공식 저장소(방법 B)로 설치하면 최초 시작 때 임시 패스워드가 생성됩니다. AppStream(방법 A) 패키지는 root 패스워드가 빈 상태로 초기화되므로 이 절을 건너뛰고 4-1에서 새 패스워드를 정합니다.

```bash
sudo grep 'temporary password' /var/log/mysqld.log
# [Note] A temporary password is generated for root@localhost: XXXXXXXX
```

### 3-5. SELinux 설정

RHEL 계열은 SELinux가 기본 활성화되어 있습니다. 비표준 포트 사용 시 설정이 필요합니다.

```bash
# SELinux 상태 확인
getenforce

# 기본 포트(3306) 사용 시 추가 설정 불필요
# 비표준 포트(예: 3307) 사용 시 (semanage가 없으면 sudo dnf install -y policycoreutils-python-utils)
sudo semanage port -a -t mysqld_port_t -p tcp 3307

# MySQL 데이터 디렉토리 변경 시 컨텍스트 설정
sudo semanage fcontext -a -t mysqld_db_t "/data/mysql(/.*)?"
sudo restorecon -Rv /data/mysql
```

### 3-6. 설치 확인

```bash
mysql --version
sudo systemctl status mysqld
```

[⬆ 목차로 돌아가기](#목차)

---

## 4. 초기 보안 설정

### 4-1. mysql_secure_installation

```bash
sudo mysql_secure_installation
```

```
Securing the MySQL server deployment.

Enter password for user root:          # 임시 패스워드(공식 RPM) 또는 엔터(Ubuntu·AppStream)

New password: <PASSWORD>       # 새 root 패스워드 설정 (RPM 설치는 validate_password 기본 정책 적용)
Re-enter new password: <PASSWORD>

Remove anonymous users? [Y/n] Y
Disallow root login remotely? [Y/n] Y
Remove test database and access to it? [Y/n] Y
Reload privilege tables now? [Y/n] Y
```

### 4-2. root 접속 확인

```bash
# Ubuntu: auth_socket 플러그인 사용 (sudo 필요)
sudo mysql -u root

# Rocky / 패스워드 인증
mysql -u root -p
```

### 4-3. 애플리케이션 전용 계정 생성

```sql
-- DB 생성
CREATE DATABASE mydb CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

-- 전용 계정 생성 (로컬 접속)
CREATE USER 'Secureuser123'@'localhost' IDENTIFIED BY '<PASSWORD>';
GRANT ALL PRIVILEGES ON mydb.* TO 'Secureuser123'@'localhost';

-- 원격 접속 허용 (특정 IP 대역)
CREATE USER 'Secureuser123'@'10.0.1.%' IDENTIFIED BY '<PASSWORD>';
GRANT SELECT, INSERT, UPDATE, DELETE ON mydb.* TO 'Secureuser123'@'10.0.1.%';

FLUSH PRIVILEGES;
```

### 4-4. Ubuntu auth_socket → 패스워드 인증 전환 (선택)

```sql
-- root 계정 인증 방식 변경
ALTER USER 'root'@'localhost'
    IDENTIFIED WITH caching_sha2_password BY '<PASSWORD>';
FLUSH PRIVILEGES;
```

[⬆ 목차로 돌아가기](#목차)

---

## 5. 기본 설정 (my.cnf)

```bash
# Ubuntu
sudo vi /etc/mysql/mysql.conf.d/mysqld.cnf

# Rocky Linux
sudo vi /etc/my.cnf
```

```ini
[mysqld]
# 기본
server_id        = 1
bind-address     = 0.0.0.0          # 원격 접속 허용 시. Ubuntu 기본 저장소 설정은 127.0.0.1, MySQL 자체 기본값은 *(전체)라 로컬만 쓰면 127.0.0.1을 명시
port             = 3306
datadir          = /var/lib/mysql
# socket 경로는 배포판 패키지 기본값을 그대로 둡니다
# Ubuntu: /var/run/mysqld/mysqld.sock, Rocky(AppStream·MySQL 공식 RPM): /var/lib/mysql/mysql.sock
# socket         = /var/run/mysqld/mysqld.sock

# 문자셋
character-set-server  = utf8mb4
collation-server      = utf8mb4_unicode_ci

# InnoDB
innodb_buffer_pool_size    = 1G     # 전용 DB 서버는 RAM의 70~80%, 다른 서비스와 함께 쓰면 더 낮게
innodb_redo_log_capacity   = 512M   # innodb_log_file_size(폐기 예정) 대체
innodb_flush_log_at_trx_commit = 1  # 1: 완전 내구성 (프로덕션 권장)
innodb_flush_method        = O_DIRECT

# 연결
max_connections            = 200
wait_timeout               = 600
interactive_timeout        = 600

# 슬로우 쿼리 로그
slow_query_log             = 1
slow_query_log_file        = /var/log/mysql/slow.log
long_query_time            = 1

# Binary Log (복제 사용 시)
log_bin                    = /var/log/mysql/mysql-bin.log
binlog_format              = ROW    # 기본값, 변수 자체가 폐기 예정(deprecated)
binlog_expire_logs_seconds = 604800
```

```bash
# Rocky에서 MySQL 공식 RPM을 쓰면 /var/log/mysql이 없어 log_bin·slow log 때문에 기동 실패
sudo test -d /var/log/mysql || { sudo install -d -o mysql -g mysql -m 750 /var/log/mysql; sudo restorecon -Rv /var/log/mysql; }

sudo systemctl restart mysql   # Ubuntu
sudo systemctl restart mysqld  # Rocky
```

[⬆ 목차로 돌아가기](#목차)

---

## 6. 복제 설정

복제 상세 설정은 [rdbms_replication.md](./rdbms_replication.md) 참고.

### Primary 계정 생성

```sql
CREATE USER 'repl'@'10.0.1.%' IDENTIFIED BY '<PASSWORD>';
GRANT REPLICATION SLAVE ON *.* TO 'repl'@'10.0.1.%';
FLUSH PRIVILEGES;
```

### GTID 활성화 (my.cnf)

```ini
[mysqld]
gtid_mode                = ON
enforce_gtid_consistency = ON
log_replica_updates      = ON
```

[⬆ 목차로 돌아가기](#목차)

---

## 7. 방화벽 설정

### Ubuntu (ufw)

```bash
sudo ufw allow from 10.0.1.0/24 to any port 3306
sudo ufw reload
sudo ufw status
```

### Rocky Linux (firewalld)

```bash
sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="10.0.1.0/24" port port="3306" protocol="tcp" accept'
sudo firewall-cmd --reload
sudo firewall-cmd --list-all
```

[⬆ 목차로 돌아가기](#목차)

---

## 8. 설치 검증

```bash
# 서비스 상태
sudo systemctl status mysql      # Ubuntu
sudo systemctl status mysqld     # Rocky

# 포트 리스닝 확인
ss -tlnp | grep 3306

# 접속 테스트
mysql -u Secureuser123 -p mydb -e "SELECT VERSION(), NOW();"

# 슬로우 쿼리 로그 확인
sudo tail -f /var/log/mysql/slow.log
```

```sql
-- 주요 변수 확인
SHOW VARIABLES LIKE 'character_set_server';
SHOW VARIABLES LIKE 'innodb_buffer_pool_size';
SHOW VARIABLES LIKE 'max_connections';
SHOW VARIABLES LIKE 'log_bin';
```

[⬆ 목차로 돌아가기](#목차)

---

## 9. 트러블슈팅

| 증상                                | 원인                           | 해결 방법                                           |
|-------------------------------------|--------------------------------|-----------------------------------------------------|
| `Access denied for user 'root'`     | auth_socket 플러그인           | `sudo mysql -u root` 또는 인증 방식 변경 (섹션 4-4) |
| `Can't connect to MySQL server`     | bind-address 제한 또는 방화벽  | `bind-address = 0.0.0.0` 설정 + 방화벽 허용         |
| `ERROR 1045: Access denied`         | 계정/패스워드 불일치           | `SHOW GRANTS FOR 'user'@'host';` 확인               |
| `Table 'mysql.user' doesn't exist`  | 초기화 미완료                  | 빈 datadir에서만 `--initialize` (표 아래 참고)      |
| `InnoDB: Cannot allocate memory`    | `innodb_buffer_pool_size` 과다 | RAM의 50~70% 이하로 조정                            |
| `Too many connections`              | `max_connections` 초과         | `SET GLOBAL max_connections = 300;`                 |
| Rocky: `mysqld.log` 에 임시 PW 없음 | AppStream 패키지 또는 초기화됨 | AppStream은 빈 PW, 그 밖은 `--init-file` 재설정     |

🟡 `mysqld --initialize`는 비어 있는 데이터 디렉터리에서만 실행합니다. 데이터 디렉터리에 파일이 있으면 `--initialize specified but the data directory exists. Aborting.` 오류로 끝나고, 디렉터리를 지우거나 비우면 기존 데이터가 사라집니다. 이미 초기화되어 데이터가 있는데 root 패스워드를 모르면 다시 초기화하지 않고 `--init-file`로 재설정합니다. `ALTER USER 'root'@'localhost' IDENTIFIED BY '새 패스워드';` 한 줄을 담은 파일을 `mysql` 사용자만 읽을 수 있게 두고, 서버를 `--init-file=<파일>`로 한 번 시작(root 계정으로 시작하면 `--user=mysql`도 지정)한 뒤 파일을 지우고 정상 재시작합니다. `--skip-grant-tables` 절차도 있지만 그동안 누구나 패스워드 없이 모든 권한으로 접속할 수 있습니다([How to Reset the Root Password](https://dev.mysql.com/doc/refman/8.4/en/resetting-permissions.html)).

### 디버깅 명령

```bash
# 에러 로그 확인
sudo tail -100 /var/log/mysql/error.log    # Ubuntu
sudo tail -100 /var/log/mysqld.log         # Rocky (공식 RPM)
sudo tail -100 /var/log/mysql/mysqld.log   # Rocky (AppStream)

# 프로세스 목록
sudo mysqladmin -u root -p processlist

# 상태 확인
sudo mysqladmin -u root -p status
```

[⬆ 목차로 돌아가기](#목차)

---

## 10. 기본 사용법

### 접속

```bash
# root (Ubuntu: auth_socket)
sudo mysql -u root

# 패스워드 인증
mysql -u Secureuser123 -p mydb

# 원격 접속
mysql -h 10.0.1.10 -u Secureuser123 -p mydb
```

### DB / 테이블 기본 조작

```sql
-- DB 목록 / 선택
SHOW DATABASES;
USE mydb;

-- 테이블 생성
CREATE TABLE users (
    id         INT          NOT NULL AUTO_INCREMENT,
    username   VARCHAR(50)  NOT NULL,
    email      VARCHAR(100) NOT NULL UNIQUE,
    created_at DATETIME     NOT NULL DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- CRUD
INSERT INTO users (username, email) VALUES ('alice', 'alice@example.com');
SELECT * FROM users WHERE id = 1;
UPDATE users SET email = 'new@example.com' WHERE id = 1;
DELETE FROM users WHERE id = 1;

-- 테이블 목록 / 구조 확인
SHOW TABLES;
DESCRIBE users;
```

### 사용자 관리

```sql
-- 계정 목록
SELECT user, host FROM mysql.user;

-- 권한 확인
SHOW GRANTS FOR 'Secureuser123'@'localhost';

-- 패스워드 변경
ALTER USER 'Secureuser123'@'localhost' IDENTIFIED BY '<NEW_PASSWORD>';

-- 계정 삭제
DROP USER 'Secureuser123'@'localhost';
```

### 백업 / 복원

```bash
# 백업 (Ubuntu auth_socket은 sudo 필요, 패스워드 인증인 RHEL 계열은 root 뒤에 -p 추가)
# --single-transaction: InnoDB를 잠그지 않고 일관된 시점으로 덤프, --routines --events: 기본 제외 객체 포함
sudo mysqldump -u root --single-transaction --routines --events mydb > mydb_$(date +%Y%m%d).sql

# 전체 백업
sudo mysqldump -u root --single-transaction --routines --events --all-databases > all_$(date +%Y%m%d).sql

# 복원
sudo mysql -u root mydb < mydb_20260504.sql
```

### 서비스 관리

```bash
sudo systemctl status mysql              # status 자리에 start·stop·restart (RHEL 계열 서비스명은 mysqld)
sudo mysqladmin -u root -p status        # 간단 상태
sudo mysqladmin -u root -p processlist   # 실행 중인 쿼리
```

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- MySQL Documentation: [Installing MySQL](https://dev.mysql.com/doc/refman/8.4/en/installing.html) — ★★★☆☆
- MySQL Documentation: [Postinstallation Setup](https://dev.mysql.com/doc/refman/8.4/en/postinstallation.html) — ★★★☆☆
- MySQL Documentation: [Initializing the Data Directory](https://dev.mysql.com/doc/refman/8.4/en/data-directory-initialization.html) (비어 있지 않은 데이터 디렉터리에서 `--initialize` 중단) — ★★★☆☆
- MySQL Documentation: [How to Reset the Root Password](https://dev.mysql.com/doc/refman/8.4/en/resetting-permissions.html) (`--init-file`, `--skip-grant-tables`) — ★★★☆☆
- MySQL Documentation: [MySQL Releases: Innovation and LTS](https://dev.mysql.com/doc/refman/8.4/en/mysql-releases.html) — ★★★☆☆
- MySQL Documentation: [Installing MySQL on Linux Using the MySQL Yum Repository](https://dev.mysql.com/doc/refman/8.4/en/linux-installation-yum-repo.html) (EL8 모듈 비활성화, validate_password 기본 정책) — ★★★☆☆
- MySQL Documentation: [Installing MySQL on Linux Using RPM Packages from Oracle](https://dev.mysql.com/doc/refman/8.4/en/linux-installation-rpm.html) (RPM 설치 socket `/var/lib/mysql/mysql.sock`) — ★★★☆☆
- Oracle: [Lifetime Support Policy](https://www.oracle.com/support/lifetime-support/software.html) (LTS Premier 5년·Extended 3년) — ★★★☆☆
- Oracle: [Lifetime Support Policy: Oracle Technology Products](https://www.oracle.com/us/assets/lifetime-support-technology-069183.pdf) (MySQL Database 8.0·8.4·9.7 지원 기간) — ★★★☆☆ (확인일 2026-12-21)
- MySQL Downloads: [MySQL APT Repository](https://dev.mysql.com/downloads/repo/apt/) / [MySQL Yum Repository](https://dev.mysql.com/downloads/repo/yum/) (저장소 패키지 현재 버전) — ★★★☆☆
- MySQL Documentation: [InnoDB Startup Options and System Variables](https://dev.mysql.com/doc/refman/8.4/en/innodb-parameters.html) (`innodb_redo_log_capacity`) — ★★★☆☆
- MySQL Documentation: [Binary Logging Options and Variables](https://dev.mysql.com/doc/refman/8.4/en/replication-options-binary-log.html) (`binlog_format` 폐기 예정) — ★★★☆☆
- Rocky Linux: [Rocky 9 AppStream](https://dl.rockylinux.org/pub/rocky/9/AppStream/x86_64/os/) / [Rocky 10 AppStream](https://dl.rockylinux.org/pub/rocky/10/AppStream/x86_64/os/) (배포판 MySQL 패키지·모듈) — ★★★☆☆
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
