# MySQL 접속 자격의 보호 저장
<!-- reference: _reference/local_credential_storage_official_notes.md -->

MySQL 클라이언트에 비밀번호를 넘길 때 명령줄·환경 변수·평문 파일 대신 암호화 접속 프로필(login path)과 권한이 제한된 옵션 파일을 쓰는 방법을 정리합니다. MySQL 8.4 LTS와 9.7 공식 문서 기준이며(2026-12-01 확인), 명령은 이 저장소 환경에서 실행하지 않아 미검증입니다. 보호 저장 전반의 선택 기준은 [로컬 자격증명 보호 저장 개요](../../04_security/hardening/local_credential_protected_storage.md)에서 다룹니다.

## 목차

| 섹션                                                                                              |
|---------------------------------------------------------------------------------------------------|
| [1. 비밀번호를 넘기는 방법 비교](#1-비밀번호를-넘기는-방법-비교) / [2. login path](#2-login-path) |
| [3. 옵션 파일](#3-옵션-파일) / [4. 읽는 순서와 우선순위](#4-읽는-순서와-우선순위)                 |
| [5. 비밀번호 없는 로컬 인증](#5-비밀번호-없는-로컬-인증) / [6. 시험 전용 계정](#6-시험-전용-계정) |
| [7. MySQL Shell과 MariaDB](#7-mysql-shell과-mariadb) / [8. 문제 해결](#8-문제-해결)               |

---

## 1. 비밀번호를 넘기는 방법 비교

| 방법                        | 남는 곳                                | 판단                                      |
|-----------------------------|----------------------------------------|-------------------------------------------|
| `-p비밀번호` 명령줄 인자    | `ps` 출력, 쉘 기록, 터미널 제목 표시줄 | 쓰지 않음                                 |
| `MYSQL_PWD` 환경 변수       | 같은 사용자·root가 읽는 프로세스 환경  | 쓰지 않음(8.0부터 deprecated)             |
| `-p`만 주고 입력 받기       | 남지 않음                              | 사람이 직접 접속할 때 권장                |
| login path(`.mylogin.cnf`)  | 사용자 홈의 난독화 파일                | 스크립트·반복 접속에 권장                 |
| 옵션 파일(`~/.my.cnf`, 600) | 사용자 홈의 평문 파일                  | 권한을 지킬 수 있으면 사용 가능           |
| `auth_socket`(로컬 소켓)    | 비밀번호 자체가 없음                   | 같은 호스트의 운영체제 계정이면 가장 단순 |

- 공식 지침 원문: "the safest methods are to have the client program prompt for the password or to specify the password in a properly protected option file".
- `-p비밀번호`: "convenient but insecure ... visible to system status programs such as ps". 프로그램이 값을 지우기 전 짧은 시간에도 보입니다. 백업 스크립트의 같은 주의는 [MySQL 논리 백업](mysql_logical_backup.md)에도 있습니다.
- `MYSQL_PWD`: "must be considered extremely insecure and should not be used". MySQL 8.0부터 deprecated이며("deprecated as of MySQL 8.0") 이후 버전에서 제거될 수 있습니다.
- `CREATE USER ... IDENTIFIED BY '...'` 같은 문은 `~/.mysql_history`와 쉘 기록에 남을 수 있습니다. 비밀번호를 바꾸는 문은 기록이 남지 않는 방법으로 실행하고 기록 파일을 점검합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 2. login path

`mysql_config_editor`는 접속 정보를 이름 붙인 프로필로 `.mylogin.cnf`에 저장합니다. 비밀번호는 입력 화면에서 받으므로 명령줄과 기록에 남지 않습니다.

```bash
# 프로필 저장 (비밀번호는 프롬프트에서 입력)
mysql_config_editor set --login-path=testdb \
  --host=127.0.0.1 --port=3306 --user=app_test --password

# 저장된 프로필 확인 (비밀번호는 ***** 로 표시)
mysql_config_editor print --login-path=testdb
mysql_config_editor print --all

# 사용
mysql --login-path=testdb
mysqldump --login-path=testdb --single-transaction appdb > appdb.sql

# 삭제
mysql_config_editor remove --login-path=testdb
mysql_config_editor reset      # 파일 전체 비움
```

| 항목          | 내용                                                                               |
|---------------|------------------------------------------------------------------------------------|
| 파일 위치     | Linux 등: 현재 사용자 홈의 `.mylogin.cnf`, Windows: `%APPDATA%\MySQL\.mylogin.cnf` |
| 다른 위치     | `MYSQL_TEST_LOGIN_FILE` 환경 변수                                                  |
| 기본 프로필   | `--login-path`를 생략하면 `client`                                                 |
| 권한 조건     | 현재 사용자만 읽고 쓸 수 있어야 함. 아니면 도구와 클라이언트가 파일을 무시         |
| 읽는 프로그램 | `mysql`, `mysqladmin` 등 표준 MySQL 클라이언트                                     |

- 한계 원문: "the obfuscation used is not likely to deter a determined attacker and you should not consider it unbreakable. A user who can gain system administration privileges on your machine to access your files could unobfuscate the .mylogin.cnf file with some effort."
- 즉 login path는 **평문이 화면·기록·백업 검색에 그대로 드러나는 사고**를 막는 장치입니다. 같은 계정이나 관리자 권한을 가진 사람으로부터 값을 지키지는 못합니다.
- 클라이언트는 `--no-defaults`를 줘도 `.mylogin.cnf`를 읽습니다. 읽지 않게 하려면 `--no-login-paths`를 함께 줍니다.
- 🟡 공식 문서는 login path를 읽는 프로그램을 "standard MySQL clients (mysql, mysqladmin, and so forth)"로만 적습니다. `mysqldump` 등 다른 도구는 자동화에 넣기 전에 시험용 DB로 한 번 접속해 확인합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 3. 옵션 파일

login path를 쓸 수 없는 클라이언트(MariaDB 등)는 권한을 제한한 옵션 파일을 씁니다.

```bash
# 새 파일을 처음부터 600으로 만들고 편집
install -m 600 /dev/null ~/.my.cnf
"${EDITOR:-vi}" ~/.my.cnf
ls -l ~/.my.cnf          # -rw------- 확인
```

```ini
[client]
user=app_test
password=<입력하지 말고 편집기에서 직접 넣음>
host=127.0.0.1
```

- 공식 지침은 옵션 파일 권한을 "400 or 600"으로 둡니다. Unix에서 MySQL은 누구나 쓸 수 있는(world-writable) 옵션 파일을 일부러 무시합니다.
- `[client]` 그룹은 모든 클라이언트 프로그램이 읽고 서버(`mysqld`)는 읽지 않습니다. 모든 클라이언트가 아는 옵션만 넣습니다.
- 특정 작업에만 쓰려면 별도 파일을 만들고 `--defaults-extra-file=경로`로 지정합니다. 이 옵션은 첫 번째 인자로 줍니다.
- 옵션 파일은 **평문**입니다. 백업·동기화 폴더·저장소에 들어가지 않는 위치에 두고, 저장소 안이라면 `.gitignore`와 [gitleaks](../../04_security/hardening/gitleaks_guide.md)로 막습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 4. 읽는 순서와 우선순위

Unix에서 MySQL 클라이언트는 아래 순서로 읽고, 나중에 읽은 값이 앞의 값을 덮습니다("files read later take precedence").

| 순서 | 파일                         | 비고                        |
|------|------------------------------|-----------------------------|
| 1    | `/etc/my.cnf`                | 전역                        |
| 2    | `/etc/mysql/my.cnf`          | 전역                        |
| 3    | `SYSCONFDIR/my.cnf`          | 빌드 설정에 따름            |
| 4    | `--defaults-extra-file` 지정 | 명령줄 옵션                 |
| 5    | `~/.my.cnf`                  | 사용자                      |
| 6    | `~/.mylogin.cnf`             | login path, 클라이언트 전용 |

- login path는 다른 옵션 파일보다 우선하고, 명령줄에 직접 준 옵션보다는 낮습니다.
- 예상과 다른 계정으로 접속되면 `mysql --print-defaults`로 실제로 적용되는 옵션을 확인합니다(비밀번호도 출력되므로 화면 공유·로그에 주의).

[⬆ 목차로 돌아가기](#목차)

---

## 5. 비밀번호 없는 로컬 인증

같은 호스트에서 운영체제 계정과 DB 계정을 1:1로 묶을 수 있으면 비밀번호를 저장할 필요가 없습니다.

```sql
-- MySQL: auth_socket 플러그인 (Unix 소켓 연결만 허용, TCP는 거부)
INSTALL PLUGIN auth_socket SONAME 'auth_socket.so';
CREATE USER 'backup'@'localhost' IDENTIFIED WITH auth_socket;

-- MariaDB: unix_socket 플러그인 (대부분의 판에 기본 설치)
CREATE USER backup@localhost IDENTIFIED VIA unix_socket;
```

- 운영체제 계정 `backup`으로 로그인한 프로세스만 DB 계정 `backup`으로 접속됩니다. 비밀번호 파일이 없으므로 유출될 값도 없습니다.
- 원격 접속(TCP)에는 쓸 수 없습니다. 원격은 login path나 옵션 파일과 TLS를 씁니다.

[⬆ 목차로 돌아가기](#목차)

---

## 6. 시험 전용 계정

```sql
-- 🟡 미검증 예시: 이름·DB·권한은 상황에 맞게 바꿈
CREATE USER 'app_test'@'127.0.0.1' IDENTIFIED WITH caching_sha2_password BY '<프롬프트나 파일에서 받은 값>';
GRANT SELECT, INSERT, UPDATE, DELETE ON appdb_test.* TO 'app_test'@'127.0.0.1';
SHOW GRANTS FOR 'app_test'@'127.0.0.1';
```

- 시험용 계정은 운영 계정과 나누고, 필요한 스키마에만 필요한 권한을 줍니다. `ALL PRIVILEGES ON *.*`, `GRANT OPTION`, `SUPER`, 파일 권한(`FILE`)은 주지 않습니다.
- 접속 호스트를 `%` 대신 실제 접속 주소로 한정합니다.
- `caching_sha2_password`는 8.4의 기본 인증 방식입니다. 첫 연결에는 TLS·Unix 소켓 같은 보안 연결이나 RSA 키 교환이 필요합니다. `mysql_native_password`는 8.4에서 기본 비활성, 9.0에서 제거되었습니다.
- 값이 노출되었다고 의심되면 `ALTER USER ... IDENTIFIED BY`로 바꾸고, 그 값을 쓰던 login path·옵션 파일을 함께 갱신합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 7. MySQL Shell과 MariaDB

### MySQL Shell

MySQL Shell(버전 번호 26.x)은 직접 입력한 비밀번호를 비밀 저장소에 저장할 수 있습니다. 저장소는 login path(Linux 빌드는 `mysql_config_editor`를 함께 제공), macOS keychain, Windows API 중 하나입니다.

| 옵션                             | 값                               | 기본값    |
|----------------------------------|----------------------------------|-----------|
| `credentialStore.helper`         | 저장소 이름, 끄려면 `<disabled>` | `default` |
| `credentialStore.savePasswords`  | `always`, `never`, `prompt`      | `prompt`  |
| `credentialStore.excludeFilters` | 저장하지 않을 접속(glob 목록)    | 빈 목록   |

- "Passwords are only persisted when they are entered manually". URI나 명령줄로 준 비밀번호는 저장하지 않습니다. 비대화형 모드에서는 항상 `never`로 동작합니다.
- 공용 PC나 시험 VM 이미지에서는 `shell.options.set("credentialStore.helper", "<disabled>")`로 저장을 끄는 편이 안전합니다.

### MariaDB

MariaDB는 login path를 지원하지 않습니다("MariaDB and MariaDB Enterprise Server do not support this feature."). 권한을 제한한 옵션 파일(3절)이나 `unix_socket` 인증(5절)을 씁니다.

[⬆ 목차로 돌아가기](#목차)

---

## 8. 문제 해결

| 증상                                     | 원인 후보                                  | 조치                                               |
|------------------------------------------|--------------------------------------------|----------------------------------------------------|
| login path를 줬는데 비밀번호를 다시 물음 | `.mylogin.cnf` 권한이 다른 사용자에게 열림 | `chmod 600 ~/.mylogin.cnf` 후 다시 시도            |
| 옵션 파일 설정이 무시됨                  | world-writable 파일                        | 권한 600·400으로 변경                              |
| 다른 계정으로 접속됨                     | 뒤에 읽힌 파일이나 login path가 값을 덮음  | `mysql --print-defaults`로 실제 값 확인            |
| `--no-defaults`인데 login path가 적용됨  | 공식 동작                                  | `--no-login-paths` 추가                            |
| MariaDB에서 `--login-path`가 동작 안 함  | MariaDB 미지원                             | 옵션 파일이나 `unix_socket` 사용                   |
| 첫 연결 오류(인증 방식)                  | `caching_sha2_password`에 보안 연결이 없음 | TLS 또는 소켓 연결, 필요하면 RSA 공개 키 교환 설정 |

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- [_reference/local_credential_storage_official_notes.md](../../_reference/local_credential_storage_official_notes.md) — 공식 문구 대조 노트
- mysql_config_editor (8.4): [dev.mysql.com/doc/refman/8.4/en/mysql-config-editor.html](https://dev.mysql.com/doc/refman/8.4/en/mysql-config-editor.html) — ★★★★☆
- End-User Guidelines for Password Security: [dev.mysql.com/doc/refman/8.4/en/password-security-user.html](https://dev.mysql.com/doc/refman/8.4/en/password-security-user.html) — ★★★★☆
- Using Option Files: [dev.mysql.com/doc/refman/8.4/en/option-files.html](https://dev.mysql.com/doc/refman/8.4/en/option-files.html) — ★★★☆☆
- Socket Peer-Credential Pluggable Authentication: [dev.mysql.com/doc/refman/8.4/en/socket-pluggable-authentication.html](https://dev.mysql.com/doc/refman/8.4/en/socket-pluggable-authentication.html) — ★★★☆☆
- MySQL Shell Pluggable Password Store: [dev.mysql.com/doc/mysql-shell/9.5/en/mysql-shell-pluggable-password-store.html](https://dev.mysql.com/doc/mysql-shell/9.5/en/mysql-shell-pluggable-password-store.html) — ★★★☆☆
- MariaDB option files: [mariadb.com/kb/en/configuring-mariadb-with-option-files](https://mariadb.com/kb/en/configuring-mariadb-with-option-files/) — ★★★☆☆

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-12-01

**마지막 업데이트**: 2026-12-21

© 2026 siasia86. Licensed under CC BY 4.0.
