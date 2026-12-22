# MongoDB 설치 가이드

## 목차

| 섹션                                                                                                                              |
|-----------------------------------------------------------------------------------------------------------------------------------|
| [1. 개요](#1-개요) / [2. Ubuntu 설치](#2-ubuntu-설치) / [3. RHEL 계열 설치](#3-rhel-계열-설치)                                    |
| [4. 초기 보안 설정](#4-초기-보안-설정) / [5. 기본 설정 (mongod.conf)](#5-기본-설정-mongodconf) / [6. 기본 사용법](#6-기본-사용법) |
| [7. 실무 팁](#7-실무-팁) / [8. 트러블슈팅](#8-트러블슈팅)                                                                         |
| [9. 구판(8.0) 차이](#9-구판80-차이)                                                                                               |

---

## 1. 개요

### 시스템 요구사항

| 항목   | 최소      | 권장 (프로덕션) |
|--------|-----------|-----------------|
| CPU    | 2 core    | 4 core 이상     |
| RAM    | 2 GB      | 8 GB 이상       |
| 디스크 | 10 GB     | SSD 100 GB 이상 |
| 포트   | 27017/tcp | 27017/tcp       |

### 버전 선택

| 버전        | 상태        | 권장 여부         |
|-------------|-------------|-------------------|
| MongoDB 6.0 | EOL 2025-07 | ❌ 지원 종료      |
| MongoDB 7.0 | EOL 2027-08 | ✅ 권장           |
| MongoDB 8.0 | EOL 2029-10 | ✅ 권장           |
| MongoDB 9.0 | EOL 2031-10 | ✅ 신규 구축 권장 |

[⬆ 목차로 돌아가기](#목차)

---

## 2. Ubuntu 설치

### 2-1. 시스템 업데이트

```bash
sudo apt update && sudo apt upgrade -y
```

### 2-2. MongoDB 공식 저장소 추가

```bash
sudo apt install gnupg curl -y
curl -fsSL https://pgp.mongodb.com/server-9.asc \
    | sudo gpg --dearmor -o /usr/share/keyrings/mongodb-server-9.gpg

echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-9.gpg ] \
    https://repo.mongodb.org/apt/ubuntu $(lsb_release -cs)/mongodb-org/9.0 multiverse" \
    | sudo tee /etc/apt/sources.list.d/mongodb-org-9.0.list

sudo apt update
sudo apt install mongodb-org -y
sudo systemctl enable --now mongod
```

### 2-3. 설치 확인

```bash
mongod --version
sudo systemctl status mongod --no-pager | head -5
mongosh --eval "db.runCommand({ connectionStatus: 1 })"
```

[⬆ 목차로 돌아가기](#목차)

---

## 3. RHEL 계열 설치

### 3-1. 시스템 업데이트

```bash
sudo dnf update -y
```

### 3-2. MongoDB 공식 저장소 추가

```bash
sudo tee /etc/yum.repos.d/mongodb-org-9.0.repo << 'EOF'
[mongodb-org-9.0]
name=MongoDB Repository
baseurl=https://repo.mongodb.org/yum/redhat/$releasever/mongodb-org/9.0/x86_64/
gpgcheck=1
enabled=1
gpgkey=https://pgp.mongodb.com/server-9.asc
EOF

sudo dnf install mongodb-org -y
sudo systemctl enable --now mongod
```

### 3-3. SELinux 설정

```bash
# SELinux 정책 설치 (공식 정책 저장소를 빌드, 기본 경로·포트 설정 전제)
sudo dnf install git make checkpolicy policycoreutils selinux-policy-devel -y
git clone https://github.com/mongodb/mongodb-selinux
cd mongodb-selinux
make
sudo make install
```

[⬆ 목차로 돌아가기](#목차)

---

## 4. 초기 보안 설정

### 4-1. 관리자 계정 생성

```bash
mongosh
```

```javascript
use admin
db.createUser({
  user: "Secureuser123",
  pwd: passwordPrompt(),   // 명령 기록에 비밀번호가 남지 않도록 입력받음
  roles: [{ role: "userAdminAnyDatabase", db: "admin" }, "readWriteAnyDatabase"]
})
exit
```

위 계정은 사용자 관리와 데이터 읽기·쓰기 권한만 있습니다. 7·8절의 `db.serverStatus()`·`db.currentOp()`에는 `clusterMonitor`, `db.setProfilingLevel()`에는 대상 DB의 `dbAdmin` 역할을 `db.grantRolesToUser()`로 추가해야 합니다.

### 4-2. 인증 활성화

```bash
sudo vi /etc/mongod.conf
```

```yaml
security:
  authorization: enabled
```

```bash
sudo systemctl restart mongod

# 인증 접속 확인 (-p 뒤에 값을 쓰지 않으면 비밀번호를 입력받음)
mongosh -u Secureuser123 -p --authenticationDatabase admin
```

### 4-3. 애플리케이션 전용 계정 생성

```javascript
use mydb
db.createUser({
  user: "appuser",
  pwd: passwordPrompt(),
  roles: [{ role: "readWrite", db: "mydb" }]
})
```

[⬆ 목차로 돌아가기](#목차)

---

## 5. 기본 설정 (mongod.conf)

```bash
sudo vi /etc/mongod.conf
```

```yaml
# 네트워크
net:
  port: 27017
  bindIp: 127.0.0.1   # 원격 허용 시 서버 사설 IP 추가 (0.0.0.0은 인증·방화벽 확인 후에만)

# 스토리지
storage:
  dbPath: /var/lib/mongodb
  # storage.journal.enabled는 6.1에서 제거됨 (저널링 항상 사용)
  wiredTiger:
    engineConfig:
      cacheSizeGB: 2    # 기본값: (RAM - 1GB)의 50% 또는 256MB 중 큰 값

# 로그
systemLog:
  destination: file
  logAppend: true
  path: /var/log/mongodb/mongod.log
  logRotate: reopen

# 보안
security:
  authorization: enabled

# 프로세스
processManagement:
  timeZoneInfo: /usr/share/zoneinfo
```

```bash
sudo systemctl restart mongod
```

[⬆ 목차로 돌아가기](#목차)

---

## 6. 기본 사용법

### mongosh 접속

```bash
# 로컬 (인증 없음)
mongosh

# 인증 접속 (-p만 주면 비밀번호 입력 프롬프트)
mongosh -u Secureuser123 -p --authenticationDatabase admin

# 원격 접속 (URI에 비밀번호를 넣으면 셸 기록·프로세스 목록에 남으므로 생략하고 -p로 입력)
mongosh "mongodb://10.0.1.10:27017/mydb" -u appuser -p
```

### CRUD

```javascript
// DB 선택 / 생성
use mydb

// 문서 삽입
db.users.insertOne({ name: "alice", email: "alice@example.com", age: 30 })
db.users.insertMany([
  { name: "bob",   email: "bob@example.com",   age: 25 },
  { name: "carol", email: "carol@example.com", age: 35 }
])

// 조회
db.users.find()
db.users.find({ age: { $gte: 30 } })
db.users.findOne({ name: "alice" })

// 수정
db.users.updateOne({ name: "alice" }, { $set: { age: 31 } })
db.users.updateMany({ age: { $lt: 30 } }, { $inc: { age: 1 } })

// 삭제
db.users.deleteOne({ name: "alice" })
db.users.deleteMany({ age: { $lt: 20 } })

// 인덱스
db.users.createIndex({ email: 1 }, { unique: true })
db.users.getIndexes()

// 컬렉션 / DB 관리
show collections
show dbs
db.stats()
```

### 백업 / 복원

```bash
# 백업 (-u만 주고 --password를 생략하면 비밀번호를 입력받음)
mongodump -u Secureuser123 \
    --authenticationDatabase admin \
    --db mydb \
    --out /backup/$(date +%Y%m%d)

# 복원
mongorestore -u Secureuser123 \
    --authenticationDatabase admin \
    --nsInclude 'mydb.*' \
    /backup/20260504
```

[⬆ 목차로 돌아가기](#목차)

---

## 7. 실무 팁

### Tip 1: 인덱스 전략

```javascript
// 복합 인덱스 (쿼리 패턴에 맞게)
db.orders.createIndex({ user_id: 1, created_at: -1 })

// 부분 인덱스 (조건부)
db.orders.createIndex(
  { status: 1 },
  { partialFilterExpression: { status: "pending" } }
)

// 인덱스 사용 여부 확인
db.orders.find({ user_id: "u1" }).explain("executionStats")
```

### Tip 2: 슬로우 쿼리 프로파일링

```javascript
// 프로파일링 활성화 (100ms 이상)
db.setProfilingLevel(1, { slowms: 100 })

// 슬로우 쿼리 조회
db.system.profile.find().sort({ ts: -1 }).limit(10)
```

### Tip 3: WiredTiger 캐시 모니터링

```javascript
db.serverStatus().wiredTiger.cache
// "bytes currently in the cache" / "maximum bytes configured"
```

[⬆ 목차로 돌아가기](#목차)

---

## 8. 트러블슈팅

| 증상                    | 원인                           | 해결 방법                                   |
|-------------------------|--------------------------------|---------------------------------------------|
| `Authentication failed` | 계정/패스워드 오류             | `--authenticationDatabase admin` 확인       |
| `connection refused`    | mongod 미실행 또는 bindIp      | `systemctl status mongod`, bindIp 설정 확인 |
| `not primary` 오류      | Replica Set에서 Secondary 쓰기 | Primary 노드에 연결                         |
| 디스크 사용량 급증      | 저널 + 데이터 파일             | `compact` 명령 (repairDatabase는 4.2 제거)  |
| 메모리 사용량 과다      | WiredTiger 캐시 과다           | `cacheSizeGB` 조정                          |

```bash
# 로그 확인
sudo tail -100 /var/log/mongodb/mongod.log

# 현재 연결 및 작업 확인
mongosh --eval "db.currentOp()" -u Secureuser123 -p --authenticationDatabase admin
```

[⬆ 목차로 돌아가기](#목차)

---

## 9. 구판(8.0) 차이

🔵 MongoDB 8.0은 2029-10-31에 지원이 끝납니다([MongoDB Software Lifecycle Schedules](https://www.mongodb.com/legal/support-policy/lifecycles)). 8.0을 설치할 때는 2·3절에서 다음만 바꿉니다.

- GPG 키: `https://pgp.mongodb.com/server-8.0.asc`, 키링 `mongodb-server-8.0.gpg` (9.0부터 키 이름은 `server-9.asc`처럼 주 버전 숫자만 씁니다)
- 저장소: `mongodb-org/8.0`, 파일 `mongodb-org-8.0.list`·`mongodb-org-8.0.repo`, 저장소 이름 `[mongodb-org-8.0]`
- 지원 OS: 8.0은 Ubuntu 20.04·22.04·24.04, RHEL 8·9·10 / 9.0은 Ubuntu 22.04·24.04·26.04, RHEL 8·9·10
- 8.1~9.0 호환성 변경에 이 문서의 설정 파일·명령에 해당하는 항목은 없습니다
- 기존 8.0(또는 8.3) 배포는 9.0으로 바로 올릴 수 있고, 7.0 이하는 8.0을 거칩니다 ([Upgrade a Standalone to 9.0](https://www.mongodb.com/docs/manual/release-notes/9.0-upgrade-standalone/))

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- MongoDB Documentation: [mongodb.com/docs](https://www.mongodb.com/docs/) — ★★★☆☆
- MongoDB CRUD: [mongodb.com/docs/manual/crud](https://www.mongodb.com/docs/manual/crud/) — ★★★☆☆
- MongoDB 지원 기간: [MongoDB Software Lifecycle Schedules](https://www.mongodb.com/legal/support-policy/lifecycles) — ★★★☆☆
- 설정 옵션 (storage.journal.enabled 제거, cacheSizeGB 기본값): [Configuration File Options](https://www.mongodb.com/docs/manual/reference/configuration-options/) — ★★★☆☆
- 9.0 설치 (Ubuntu·RHEL 저장소, 키 `server-9.asc`, 지원 OS): [Install MongoDB Community on Linux](https://www.mongodb.com/docs/manual/administration/install-community-linux/) — ★★★☆☆
- SELinux 정책: [Configure the MongoDB SELinux Policy](https://www.mongodb.com/docs/manual/tutorial/selinux/mongodb-policy/) — ★★★☆☆
- 9.0 호환성 변경: [Compatibility Changes in MongoDB 9.0](https://www.mongodb.com/docs/manual/release-notes/9.0-compatibility/) — ★★★☆☆
- 8.0 설치 (구판 차이): [Install MongoDB on Ubuntu (v8.0)](https://www.mongodb.com/docs/v8.0/tutorial/install-mongodb-on-ubuntu/) — ★★★☆☆
- mongorestore `--nsInclude`: [mongorestore](https://www.mongodb.com/docs/database-tools/mongorestore/) — ★★★☆☆
- compact 명령: [compact](https://www.mongodb.com/docs/manual/reference/command/compact/) — ★★★☆☆
- [nosql_mongodb.md](./nosql_mongodb.md)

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
