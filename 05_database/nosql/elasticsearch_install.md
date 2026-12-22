# Elasticsearch 설치 가이드

## 목차

| 섹션                                                                                                                                          |
|-----------------------------------------------------------------------------------------------------------------------------------------------|
| [1. 개요](#1-개요) / [2. Ubuntu 설치](#2-ubuntu-설치) / [3. RHEL 계열 설치](#3-rhel-계열-설치)                                                |
| [4. 초기 보안 설정](#4-초기-보안-설정) / [5. 기본 설정 (elasticsearch.yml)](#5-기본-설정-elasticsearchyml) / [6. 기본 사용법](#6-기본-사용법) |
| [7. ELK 스택 (Docker Compose)](#7-elk-스택-docker-compose) / [8. 실무 팁](#8-실무-팁) / [9. 트러블슈팅](#9-트러블슈팅)                        |
| [10. 구판(8.x) 차이](#10-구판8x-차이)                                                                                                         |

---

## 1. 개요

### ELK 스택 구조

```
Application Logs
      │
      v
┌─────────────┐  ship   ┌───────────────┐  store  ┌──────────────┐
│  Filebeat   │ ──────> │  Logstash     │ ──────> │Elasticsearch │
│  (collect)  │         │  (parse)      │         │  (index)     │
└─────────────┘         └───────────────┘         └──────┬───────┘
                                                         │ query
                                                  ┌──────▼───────┐
                                                  │   Kibana     │
                                                  │  (visualize) │
                                                  └──────────────┘
```

### 시스템 요구사항

| 항목   | 최소       | 권장 (프로덕션)    |
|--------|------------|--------------------|
| CPU    | 2 core     | 8 core 이상        |
| RAM    | 4 GB       | 16 GB 이상         |
| 디스크 | 20 GB      | SSD 500 GB 이상    |
| JVM    | JDK 21     | 번들 JDK 사용 권장 |
| 포트   | 9200, 9300 | 9200/tcp, 9300/tcp |

[⬆ 목차로 돌아가기](#목차)

---

## 2. Ubuntu 설치

### 2-1. 시스템 요구사항 설정

```bash
# vm.max_map_count 설정 (Elasticsearch 필수)
sudo sysctl -w vm.max_map_count=262144
echo "vm.max_map_count=262144" | sudo tee -a /etc/sysctl.conf
```

### 2-2. Elastic 공식 저장소 추가

```bash
wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch \
    | sudo gpg --dearmor -o /usr/share/keyrings/elasticsearch-keyring.gpg

echo "deb [signed-by=/usr/share/keyrings/elasticsearch-keyring.gpg] \
    https://artifacts.elastic.co/packages/9.x/apt stable main" \
    | sudo tee /etc/apt/sources.list.d/elastic-9.x.list

sudo apt update
```

### 2-3. Elasticsearch 설치

```bash
sudo apt install elasticsearch -y
sudo systemctl enable --now elasticsearch
```

🟡 최초 설치 시 `elastic` 슈퍼유저 패스워드가 터미널에 출력됩니다. 반드시 저장합니다.

### 2-4. 설치 확인

```bash
sudo systemctl status elasticsearch --no-pager | head -5

# HTTPS + 인증 (8.x부터 기본)
# /etc/elasticsearch는 root·elasticsearch만 읽을 수 있어 sudo 필요
sudo curl -s --cacert /etc/elasticsearch/certs/http_ca.crt \
    -u elastic \
    https://localhost:9200
# -u에 사용자만 주면 curl이 비밀번호를 입력받음 (명령줄에 쓰면 셸 기록·ps에 남음)
```

[⬆ 목차로 돌아가기](#목차)

---

## 3. RHEL 계열 설치

### 3-1. 시스템 요구사항 설정

```bash
sudo sysctl -w vm.max_map_count=262144
echo "vm.max_map_count=262144" | sudo tee -a /etc/sysctl.conf
```

### 3-2. Elastic 공식 저장소 추가

```bash
sudo rpm --import https://artifacts.elastic.co/GPG-KEY-elasticsearch

sudo tee /etc/yum.repos.d/elasticsearch.repo << 'EOF'
[elasticsearch]
name=Elasticsearch repository for 9.x packages
baseurl=https://artifacts.elastic.co/packages/9.x/yum
gpgcheck=1
gpgkey=https://artifacts.elastic.co/GPG-KEY-elasticsearch
enabled=1
autorefresh=1
type=rpm-md
EOF

sudo dnf install elasticsearch -y
sudo systemctl enable --now elasticsearch
```

[⬆ 목차로 돌아가기](#목차)

---

## 4. 초기 보안 설정

### elastic 패스워드 재설정

```bash
sudo /usr/share/elasticsearch/bin/elasticsearch-reset-password -u elastic
```

### enrollment token 생성 (Kibana 연동용)

```bash
sudo /usr/share/elasticsearch/bin/elasticsearch-create-enrollment-token -s kibana
```

### 보안 설정 확인

```bash
# 8.x부터 기본적으로 TLS + 인증 활성화
sudo grep -E "xpack.security|xpack.security.http.ssl" /etc/elasticsearch/elasticsearch.yml
```

[⬆ 목차로 돌아가기](#목차)

---

## 5. 기본 설정 (elasticsearch.yml)

```bash
sudo vi /etc/elasticsearch/elasticsearch.yml
```

```yaml
# 패키지 설치본에는 path.data·path.logs·xpack.security.enabled 등이 이미 있습니다.
# 같은 키를 덧붙이면 기동에 실패하므로 있는 줄의 값을 고칩니다

# 클러스터
cluster.name: my-cluster
node.name: node-1

# 네트워크
# network.host 기본값은 루프백이지만, 패키지 자동 구성은 http.host: 0.0.0.0을 넣어
# HTTP(9200)를 모든 인터페이스에 엽니다. 로컬만 받으려면 그 줄을 127.0.0.1로 바꿉니다.
# 원격 노드 연결이 필요할 때만 서버 사설 IP를 지정합니다 (방화벽으로 접근 대상 제한)
# network.host: 10.0.1.10
http.port: 9200

# 경로
path.data: /var/lib/elasticsearch
path.logs: /var/log/elasticsearch

# 메모리
bootstrap.memory_lock: true   # swap 방지 (systemd에 LimitMEMLOCK=infinity 필요)

# 클러스터 초기 마스터 노드 (단일 노드)
# 패키지 자동 구성이 넣은 cluster.initial_master_nodes 줄은 지웁니다 (함께 두면 기동 실패)
discovery.type: single-node   # 단일 노드 클러스터

# 보안 (8.x부터 기본값)
xpack.security.enabled: true
```

### JVM 힙 메모리 설정

```bash
sudo vi /etc/elasticsearch/jvm.options.d/heap.options
```

```
# RAM의 50% 이하, compressed oops 한계 이하 (대부분 26GB, 일부 시스템 30GB까지)
-Xms4g
-Xmx4g
```

```bash
# bootstrap.memory_lock: true를 쓰면 편집기에 아래 두 줄을 넣어 메모리 잠금을 허용
#   [Service]
#   LimitMEMLOCK=infinity
sudo systemctl edit elasticsearch
sudo systemctl restart elasticsearch
```

[⬆ 목차로 돌아가기](#목차)

---

## 6. 기본 사용법

```bash
# 환경 변수 설정 (편의)
ES_URL="https://localhost:9200"
# 일반 사용자는 /etc/elasticsearch를 읽을 수 없으므로 CA 인증서(공개 정보)를 홈에 복사
sudo install -m 644 /etc/elasticsearch/certs/http_ca.crt "$HOME/es_http_ca.crt"
ES_CERT="$HOME/es_http_ca.crt"
ES_NETRC="$HOME/.es_netrc"

# 비밀번호는 권한 600 netrc 파일에 두고 --netrc-file로 읽음
# (-u user:password로 넘기면 실행 중인 명령의 인자로 ps 등 프로세스 목록에 보일 수 있음)
read -rs -p "elastic password: " ES_PW; echo
( umask 077; printf 'machine localhost login elastic password %s\n' "$ES_PW" > "$ES_NETRC" )
unset ES_PW
# 비밀번호에 공백이 있으면 netrc 대신 -u elastic만 주고 curl이 묻는 비밀번호를 입력
# 작업이 끝나면 rm -f "$ES_NETRC"
```

### 인덱스 관리

```bash
# 인덱스 목록
curl -s --cacert "$ES_CERT" --netrc-file "$ES_NETRC" "$ES_URL/_cat/indices?v"

# 인덱스 생성
curl -s --cacert "$ES_CERT" --netrc-file "$ES_NETRC" -X PUT "$ES_URL/myindex" \
    -H 'Content-Type: application/json' -d '{
  "settings": { "number_of_shards": 1, "number_of_replicas": 0 }
}'

# 인덱스 삭제
curl -s --cacert "$ES_CERT" --netrc-file "$ES_NETRC" -X DELETE "$ES_URL/myindex"
```

### 문서 CRUD

```bash
# 문서 색인
curl -s --cacert "$ES_CERT" --netrc-file "$ES_NETRC" -X POST "$ES_URL/myindex/_doc" \
    -H 'Content-Type: application/json' -d '{
  "title": "test document",
  "content": "hello elasticsearch",
  "timestamp": "2026-05-04T20:00:00"
}'

# 검색
curl -s --cacert "$ES_CERT" --netrc-file "$ES_NETRC" "$ES_URL/myindex/_search?q=hello&pretty"

# 쿼리 DSL 검색
curl -s --cacert "$ES_CERT" --netrc-file "$ES_NETRC" -X GET "$ES_URL/myindex/_search" \
    -H 'Content-Type: application/json' -d '{
  "query": {
    "match": { "content": "hello" }
  }
}'
```

### 클러스터 상태

```bash
curl -s --cacert "$ES_CERT" --netrc-file "$ES_NETRC" "$ES_URL/_cluster/health?pretty"
curl -s --cacert "$ES_CERT" --netrc-file "$ES_NETRC" "$ES_URL/_cat/nodes?v"
```

[⬆ 목차로 돌아가기](#목차)

---

## 7. ELK 스택 (Docker Compose)

```bash
# compose.yaml과 같은 폴더에 .env 작성 (서로 다른 값 사용, 저장소에 올리지 않음)
cat > .env <<'EOF'
ELASTIC_PASSWORD=<PASSWORD>
KIBANA_PASSWORD=<KIBANA_PASSWORD>
EOF
chmod 600 .env
```

```yaml
# compose.yaml
services:
  elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:9.5.6
    environment:
      - discovery.type=single-node
      # 비밀번호는 같은 폴더의 .env(권한 600, 저장소 제외)에 둠
      - ELASTIC_PASSWORD=${ELASTIC_PASSWORD}
      # 명시 설정 시 보안 자동 구성(TLS 인증서 생성)을 건너뛰므로 HTTP는 평문입니다 (로컬 실습용)
      - xpack.security.enabled=true
      - ES_JAVA_OPTS=-Xms1g -Xmx1g
    volumes:
      - es_data:/usr/share/elasticsearch/data
    ports:
      - "127.0.0.1:9200:9200"
    ulimits:
      memlock:
        soft: -1
        hard: -1
    restart: unless-stopped

  kibana:
    image: docker.elastic.co/kibana/kibana:9.5.6
    environment:
      - ELASTICSEARCH_HOSTS=http://elasticsearch:9200
      - ELASTICSEARCH_USERNAME=kibana_system
      - ELASTICSEARCH_PASSWORD=${KIBANA_PASSWORD}
    ports:
      - "5601:5601"
    depends_on:
      - elasticsearch
    restart: unless-stopped

volumes:
  es_data:
```

```bash
docker compose up -d

# kibana_system 패스워드는 ELASTIC_PASSWORD로 설정되지 않으므로 Elasticsearch 기동 후 따로 지정합니다
# 비밀번호가 curl 인자(프로세스 목록)에 남지 않도록 netrc 파일과 표준 입력으로 넘깁니다
set -a; . ./.env; set +a
( umask 077; printf 'machine 127.0.0.1 login elastic password %s\n' "$ELASTIC_PASSWORD" > ./.es_netrc )
# 기동까지 수십 초가 걸리므로 응답할 때까지 대기 (바로 요청하면 조용히 실패함)
until curl -sf --netrc-file ./.es_netrc http://127.0.0.1:9200/_cluster/health >/dev/null; do sleep 5; done
printf '{"password":"%s"}' "$KIBANA_PASSWORD" | \
    curl -s --netrc-file ./.es_netrc -X POST "http://127.0.0.1:9200/_security/user/kibana_system/_password" \
    -H 'Content-Type: application/json' --data-binary @-
rm -f ./.es_netrc
docker compose restart kibana

# Kibana: http://SERVER_IP:5601 (elastic / .env의 ELASTIC_PASSWORD)
# 5601은 모든 인터페이스에 열리고 HTTP 평문이므로 실습 외에는 "127.0.0.1:5601:5601"로 제한
```

[⬆ 목차로 돌아가기](#목차)

---

## 8. 실무 팁

### Tip 1: 인덱스 수명 주기 관리 (ILM)

로그 인덱스는 ILM으로 자동 롤오버/삭제 설정을 권장합니다. 정책은 만들기만 해서는 적용되지 않으며, 인덱스 템플릿의 `index.lifecycle.name`에 지정하고 rollover 대상은 data stream(또는 rollover alias)이어야 합니다.

```bash
# ILM 정책 생성 (30일 후 삭제)
curl -s --cacert "$ES_CERT" --netrc-file "$ES_NETRC" -X PUT "$ES_URL/_ilm/policy/logs-policy" \
    -H 'Content-Type: application/json' -d '{
  "policy": {
    "phases": {
      "hot":    { "actions": { "rollover": { "max_primary_shard_size": "50gb", "max_age": "7d" } } },
      "delete": { "min_age": "30d", "actions": { "delete": {} } }
    }
  }
}'
```

### Tip 2: 샤드 크기 가이드

| 인덱스 크기 | 권장 샤드 수 |
|-------------|--------------|
| < 10 GB     | 1            |
| 10 ~ 50 GB  | 1 ~ 2        |
| > 50 GB     | 크기 / 30GB  |

🟡 샤드가 너무 많으면 오버헤드 증가. 샤드당 10~50 GB, 문서 2억 건 미만 권장.

### Tip 3: 슬로우 로그 활성화

```bash
curl -s --cacert "$ES_CERT" --netrc-file "$ES_NETRC" -X PUT "$ES_URL/myindex/_settings" \
    -H 'Content-Type: application/json' -d '{
  "index.search.slowlog.threshold.query.warn": "5s",
  "index.indexing.slowlog.threshold.index.warn": "2s"
}'
```

[⬆ 목차로 돌아가기](#목차)

---

## 9. 트러블슈팅

| 증상                               | 원인                          | 해결 방법                                 |
|------------------------------------|-------------------------------|-------------------------------------------|
| `max virtual memory areas too low` | vm.max_map_count 미설정       | `sysctl -w vm.max_map_count=262144`       |
| 클러스터 상태 `red`                | 샤드 미할당                   | `GET /_cluster/allocation/explain` 확인   |
| `circuit_breaking_exception`       | JVM 힙 부족                   | `Xmx` 증가 또는 쿼리 최적화               |
| 인증 실패 (8.x 이후)               | 패스워드 오류 또는 TLS 설정   | `elasticsearch-reset-password -u elastic` |
| 노드 연결 불가                     | 방화벽 또는 network.host 설정 | 9200/9300 포트 확인                       |

```bash
# 로그 확인
sudo journalctl -u elasticsearch -f
sudo tail -100 /var/log/elasticsearch/my-cluster.log

# 클러스터 상태
curl -s --cacert "$ES_CERT" --netrc-file "$ES_NETRC" "$ES_URL/_cluster/health?pretty"
```

[⬆ 목차로 돌아가기](#목차)

---

## 10. 구판(8.x) 차이

🔵 8.x는 2027-01-15에 유지보수가, 2027-07-15에 지원이 끝납니다([Elastic Product End of Life Dates](https://www.elastic.co/support/eol)). 8.x 최신 패치는 8.19.24(2026-11-02)입니다.

- 저장소: `packages/8.x/apt`·`packages/8.x/yum`, 목록 파일 `elastic-8.x.list`, 저장소 이름 `repository for 8.x packages` (GPG 키는 같음)
- Docker 이미지: `elasticsearch:8.19.24`, `kibana:8.19.24`
- 번들 JDK 대신 자체 JDK를 쓸 때: 8.19.x는 JDK 17·21·24·25·26, 9.5.x는 JDK 21·26 지원
- 9.0 호환성 변경에 이 문서의 `elasticsearch.yml` 설정·보안 자동 구성·API 사용법에 해당하는 항목은 없습니다
- 8.x에서 9.x로 올릴 때는 먼저 8.x 최신판으로 올린 뒤 진행합니다 ([Breaking changes](https://www.elastic.co/docs/release-notes/elasticsearch/breaking-changes))

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- Elastic Documentation: [elastic.co/docs/reference/elasticsearch](https://www.elastic.co/docs/reference/elasticsearch) — ★★★☆☆
- Elastic 지원 기간 (8.x 유지보수 2027-01-15까지): [Elastic Product End of Life Dates](https://www.elastic.co/support/eol) — ★★★☆☆
- 9.x 설치 (저장소 `9.x`, 최신 9.5.6): [Install Elasticsearch with a Debian package](https://www.elastic.co/docs/deploy-manage/deploy/self-managed/install-elasticsearch-with-debian-package) — ★★★☆☆
- 9.x RPM 저장소: [Install Elasticsearch with RPM](https://www.elastic.co/docs/deploy-manage/deploy/self-managed/install-elasticsearch-with-rpm) — ★★★☆☆
- JDK 지원 버전 (Product and JVM): [Elastic Support Matrix](https://www.elastic.co/support/matrix) — ★★★☆☆
- 9.x 호환성 변경·업그레이드 경로: [Elasticsearch breaking changes](https://www.elastic.co/docs/release-notes/elasticsearch/breaking-changes) — ★★★☆☆
- 보안 자동 구성 생략 조건: [Automatic security setup](https://www.elastic.co/docs/deploy-manage/security/self-auto-setup) — ★★★☆☆
- JVM 힙 크기: [JVM settings](https://www.elastic.co/docs/reference/elasticsearch/jvm-settings) — ★★★☆☆
- 메모리 잠금 (LimitMEMLOCK): [Disable swapping](https://www.elastic.co/docs/deploy-manage/deploy/self-managed/setup-configuration-memory) — ★★★☆☆
- ILM rollover (`max_size`는 9.3부터 deprecated): [Rollover](https://www.elastic.co/docs/reference/elasticsearch/index-lifecycle-actions/ilm-rollover) — ★★★☆☆
- 샤드 크기: [Size your shards](https://www.elastic.co/docs/deploy-manage/production-guidance/optimize-performance/size-shards) — ★★★☆☆
- [nosql_elasticsearch.md](./nosql_elasticsearch.md)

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
