# DDoS 방어 아키텍처

## 목차

| 섹션                                    |
|-----------------------------------------|
| [전체 구조도](#전체-구조도)             |
| [데이터 플로우](#데이터-플로우)         |
| [네트워크 구성](#네트워크-구성)         |
| [레이어별 역할](#레이어별-역할)         |
| [차단 IP 추가 방법](#차단-ip-추가-방법) |
| [모니터링](#모니터링)                   |
| [비용 (월간 예상)](#비용-월간-예상)     |
| [성능 지표](#성능-지표)                 |
| [관리 명령어](#관리-명령어)             |

---

## 전체 구조도

```
Internet
  v
┌─────────────────────────────────────────────────────────────┐
│                     Global DNS Layer                        │
└─────────────────────────────────────────────────────────────┘
Route 53 (DNS)
├─ Health Check
├─ Failover Routing
└─ Geo Routing

  v
┌─────────────────────────────────────────────────────────────┐
│                  VPC Border Defense Layer                   │
└─────────────────────────────────────────────────────────────┘
AWS Network Firewall (Suricata-based IPS/IDS)
├─ Dedicated firewall subnet + IGW edge route table
├─ DDoS pattern detection
├─ Malicious traffic blocking
├─ Stateful inspection
├─ Geo blocking (GeoIP)
└─ CloudWatch Logs integration

  v
┌─────────────────────────────────────────────────────────────┐
│                  Load Balancing Layer                       │
└─────────────────────────────────────────────────────────────┘
NLB (Network Load Balancer)
├─ Cross-AZ high availability
├─ Connection Tracking
├─ Health Check
└─ PROXY Protocol v2 forwarding

  v
┌─────────────────────────────────────────────────────────────┐
│         Linux Proxy Layer (Auto Scaling Group)              │
└─────────────────────────────────────────────────────────────┘
Linux Proxy (3-5 instances, Auto Scaling)
│
├─ [Pre-stack] XDP/eBPF
│  ├─ Ultra-fast packet drop (millions pps)
│  ├─ Redis sync (10s interval) ──────────────────────────────────────┐
│  ├─ BPF Map (memory-based)                                          │
│  └─ Multi-core parallel processing                                  │
│                                                                     │
├─ [L3/L4] nftables (kernel)                                          │
│  ├─ CrowdSec Bouncer ───────────────────────────────────────┐       │
│  ├─ Stateful firewall                                       │       │
│  ├─ Rate Limiting                                           │       │
│  ├─ Connection Tracking                                     │       │
│  └─ Hash table (O(1) lookup)                                │       │
│                                                             │       │
├─ [Kernel] Kernel Tuning                                     │       │
│  ├─ TCP SYN Cookies                                         │       │
│  ├─ TCP/IP Stack optimization                               │       │
│  ├─ Connection Backlog increase                             │       │
│  └─ File Descriptor limit increase                          │       │
│                                                             │       │
├─ [Detection] CrowdSec Agent                                 │       │
│  ├─ Log analysis (realtime)                                 │       │
│  ├─ Scenario-based detection                                │       │
│  ├─ LAPI integration ───────────────────────────────────────┼───┐   │
│  └─ Auto block decision                                     │   │   │
│                                                             │   │   │
├─ [L7] HAProxy                                               │   │   │
│  ├─ Backend load balancing                                  │   │   │
│  ├─ Health Check                                            │   │   │
│  ├─ Connection Pooling                                      │   │   │
│  ├─ PROXY Protocol v2 parsing                               │   │   │
│  └─ Session management                                      │   │   │
│                                                             │   │   │
└─ [Monitoring] Zabbix Agent                                  │   │   │
   ├─ CPU/Memory/Network ─────────────────────────────────────┼───┼───┼──┐
   ├─ XDP/nftables stats                                      │   │   │  │
   ├─ CrowdSec metrics                                        │   │   │  │
   └─ HAProxy status                                          │   │   │  │
                                                              │   │   │  │
  v                                                           │   │   │  │
┌─────────────────────────────────────────────────────────┐   │   │   │  │
│                   Backend Application                   │   │   │   │  │
└─────────────────────────────────────────────────────────┘   │   │   │  │
Windows Game Server (Auto Scaling)                            │   │   │  │
├─ Game logic                                                 │   │   │  │
├─ Player session management                                  │   │   │  │
└─ Database integration                                       │   │   │  │
                                                              │   │   │  │
===========================================================   │   │   │  │
                    Central Management Layer (Separate)       │   │   │  │
===========================================================   │   │   │  │
                                                              │   │   │  │
┌─────────────────────────────────────┐                       │   │   │  │
│  CrowdSec LAPI Server               │ <─────────────────────┴───┘   │  │
│  ├─ MySQL/PostgreSQL (RDS)          │                               │  │
│  ├─ Alert collection (agents)       │                               │  │
│  ├─ Community blocklist             │                               │  │
│  └─ Block decision management       │                               │  │
└─────────────────────────────────────┘                               │  │
                                                                      │  │
┌─────────────────────────────────────┐                               │  │
│  Redis (ElastiCache)                │ <─────────────────────────────┘  │
│  ├─ XDP BPF Map sync                │                                  │
│  ├─ Realtime blocked IP sharing     │                                  │
│  └─ 10s interval update             │                                  │
└─────────────────────────────────────┘                                  │
                                                                         │
┌─────────────────────────────────────┐                                  │
│  Zabbix Server (Central Monitoring) │ <────────────────────────────────┘
│  ├─ Realtime dashboard              │
│  ├─ Alert (Slack/Email)             │
│  ├─ Traffic graph                   │
│  └─ Attack pattern analysis         │
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│  CloudWatch                         │
│  ├─ Network Firewall logs           │
│  ├─ NLB metrics                     │
│  ├─ Auto Scaling events             │
│  └─ Lambda triggers                 │
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│  S3 (Log storage)                   │
│  ├─ Network Firewall logs           │
│  ├─ VPC Flow Logs                   │
│  ├─ HAProxy access logs             │
│  └─ Long-term storage (Glacier)     │
└─────────────────────────────────────┘
```

> 대용량(L3/L4) DDoS 완화는 모든 AWS 고객에게 추가 비용 없이 자동 적용되는 AWS Shield Standard가 담당합니다([AWS Shield Standard overview](https://docs.aws.amazon.com/waf/latest/developerguide/ddos-standard-summary.html)). Network Firewall은 규칙 기반 검사·차단 계층이며 대용량 DDoS 완화 수단이 아닙니다.

[⬆ 목차로 돌아가기](#목차)

---

## 데이터 플로우

### 정상 트래픽 (메인 플로우)

```
Client
  v
Route 53 (DNS lookup)
  v
AWS Network Firewall (inspection passed)
  v
NLB (load balancing)
  v
Linux Proxy
  ├─ XDP (pass)
  ├─ nftables (pass)
  ├─ CrowdSec (log analysis)
  └─ HAProxy (backend forward)
  v
Windows Game Server
```

### 공격 트래픽 (차단 플로우)

```
Attacker
  v
Route 53
  v
AWS Network Firewall (partial block)
  v
NLB
  v
Linux Proxy
  ├─ XDP (check Redis blocklist) → DROP
  ├─ nftables (CrowdSec blocklist) → DROP
  └─ CrowdSec (realtime detection) → learn new attack
  v
Blocked
```

### 관리 플로우 (별도)

```
Linux Proxy (CrowdSec Agent)
  │ (Block decision request)
CrowdSec LAPI Server
  │ (Blocked IP list response)
Linux Proxy (nftables update)

Linux Proxy (XDP sync script)
  │ (Blocked IP query)
Redis (ElastiCache)
  │ (Blocked IP list response)
Linux Proxy (XDP BPF map update)

Linux Proxy (Zabbix Agent)
  │ (Metrics push)
Zabbix Server
  │ (Alert sent)
Admin
```

[⬆ 목차로 돌아가기](#목차)

---

## 네트워크 구성

### VPC 구조

```
VPC (10.0.0.0/16)
│
├─ Firewall Subnet (10.0.0.0/28, Network Firewall 전용)
│  └─ Network Firewall Endpoint
│
├─ Public Subnet (10.0.1.0/24)
│  ├─ NLB
│  └─ NAT Gateway
│
├─ Private Subnet - Proxy (10.0.10.0/24)
│  └─ Linux Proxy (Auto Scaling)
│
├─ Private Subnet - Backend (10.0.20.0/24)
│  └─ Windows Game Server
│
└─ Private Subnet - Management (10.0.100.0/24)
   ├─ CrowdSec LAPI Server
   ├─ Redis (ElastiCache)
   ├─ Zabbix Server
   └─ RDS (MySQL/PostgreSQL)
```

### 라우팅 (Network Firewall 경유)

방화벽 엔드포인트는 자신이 있는 서브넷의 트래픽을 검사하지 못하므로 다른 리소스를 두지 않는 전용 서브넷에 배치합니다([VPC subnet configuration](https://docs.aws.amazon.com/network-firewall/latest/developerguide/vpc-config-subnets.html)). 들어오고 나가는 트래픽이 모두 엔드포인트를 지나도록 라우팅 테이블을 구성합니다([single zone architecture with an internet gateway](https://docs.aws.amazon.com/network-firewall/latest/developerguide/arch-single-zone-igw.html)). 엔드포인트는 AZ마다 하나씩 둡니다.

| 라우팅 테이블                     | 대상 (Destination) | 경로 (Target)          |
|-----------------------------------|--------------------|------------------------|
| IGW 엣지(ingress) 라우팅 테이블   | 10.0.1.0/24        | 방화벽 엔드포인트 vpce |
| Public Subnet (NLB) 라우팅 테이블 | 10.0.0.0/16        | local                  |
| Public Subnet (NLB) 라우팅 테이블 | 0.0.0.0/0          | 방화벽 엔드포인트 vpce |
| Firewall Subnet 라우팅 테이블     | 10.0.0.0/16        | local                  |
| Firewall Subnet 라우팅 테이블     | 0.0.0.0/0          | IGW                    |

### 보안 그룹

**NLB → Linux Proxy:**
```yaml
Source: 0.0.0.0/0
Port: 27015 (게임 포트)
Protocol: TCP/UDP
```

**Linux Proxy → CrowdSec LAPI:**
```yaml
Source: 10.0.10.0/24 (Proxy Subnet)
Port: 8080
Protocol: TCP
```

**Linux Proxy → Redis:**
```yaml
Source: 10.0.10.0/24
Port: 6379
Protocol: TCP
```

**Linux Proxy → Zabbix:**
```yaml
Source: 10.0.10.0/24
Port: 10051
Protocol: TCP
```

**Linux Proxy → 게임서버:**
```yaml
Source: 10.0.10.0/24
Port: 27015
Protocol: TCP/UDP
```

> HAProxy는 일반 UDP 데이터그램을 중계하지 않습니다(UDP 부하 분산은 Enterprise 모듈). UDP 게임 트래픽에는 nftables NAT나 UDP를 지원하는 프록시 같은 별도 경로가 필요합니다([HAProxy introduction](https://github.com/haproxy/haproxy/blob/master/doc/intro.txt)).

[⬆ 목차로 돌아가기](#목차)

---

## 레이어별 역할

### Pre-stack 레이어 (XDP)

**역할:**
- 커널 네트워크 스택 진입 전(NIC 드라이버 단계) 초고속 차단
- 대량 공격 IP 처리

**동기화:**
- Redis (ElastiCache) ← 10초 주기

**성능:**
- 처리량: 10M pps
- 지연시간: < 1μs

> XDP·nftables의 출발지 IP 차단은 Proxy가 패킷에서 실제 클라이언트 IP를 볼 때만 동작합니다. NLB의 클라이언트 IP 보존은 instance 대상 그룹과 UDP 대상 그룹에서 기본으로 켜져 있지만, IP 대상 그룹의 TCP·TLS에서는 기본으로 꺼져 있어 출발지가 NLB의 사설 IP가 됩니다([Client IP preservation](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/edit-target-group-attributes.html#client-ip-preservation)). 이 상태에서 PROXY Protocol v2 헤더의 클라이언트 IP는 HAProxy(L7)에서만 읽히므로, 패킷 단계 차단 목록에 NLB IP가 들어가면 정상 트래픽까지 막힙니다. 대상 그룹 유형과 `preserve_client_ip.enabled` 값을 먼저 확인합니다.

> EC2(ENA)에서 XDP native 모드를 쓰려면 MTU도 확인합니다. multi-buffer를 지원하지 않는 XDP 프로그램은 약 3,500바이트(4KB 페이지, 커널 6.17 기준 3502)를 넘는 MTU에서 쓸 수 없어, 점보 프레임(9001) 상태의 인터페이스에서는 MTU를 낮춰야 합니다([ENA Linux 드라이버 README](https://github.com/amzn/amzn-drivers/blob/master/kernel/linux/ena/README.rst)).

---

### L3/L4 레이어 (nftables)

**역할:**
- Stateful firewall
- Rate Limiting
- Connection Tracking

**동기화:**
- CrowdSec LAPI ← 10초 주기

**성능:**
- 처리량: 5M pps
- 지연시간: < 10μs

---

### 탐지 레이어 (CrowdSec)

**역할:**
- 실시간 로그 분석
- 시나리오 기반 공격 탐지
- Auto block decision

**연동:**
- LAPI Server (중앙 관리)
- Firewall Bouncer (nftables)

---

### L7 레이어 (HAProxy)

**역할:**
- Backend load balancing
- Health Check
- PROXY Protocol v2 파싱

**성능:**
- 처리량: 100K conn/s
- 지연시간: < 1ms

[⬆ 목차로 돌아가기](#목차)

---

## 차단 IP 추가 방법

### CrowdSec을 통한 차단 (권장)

```bash
# LAPI 서버에서 실행
sudo cscli decisions add --ip 203.0.113.10 --duration 4h --reason "DDoS attack"

# 10초 후 자동 반영:
# - 모든 Linux Proxy의 nftables
```

### Redis를 통한 XDP 차단 (초고속)

```bash
# Redis에 직접 추가
redis-cli -h redis.xxxxx.cache.amazonaws.com SADD blocked_ips "203.0.113.10"

# 10초 후 자동 반영:
# - 모든 Linux Proxy의 XDP BPF Map
```

### 대량 IP 차단

```bash
# 파일에서 일괄 추가
cat blocked_ips.txt | while read ip; do
  redis-cli -h redis.xxxxx.cache.amazonaws.com SADD blocked_ips "$ip"
done
```

[⬆ 목차로 돌아가기](#목차)

---

## 모니터링

### Zabbix 대시보드

```
Realtime metrics:
├─ Packets per second (pps)
├─ XDP block stats
├─ nftables block stats
├─ CrowdSec detection count
├─ HAProxy connection count
└─ Game server status
```

### CloudWatch 알람

```
Alert conditions:
├─ NLB Unhealthy Host > 1
├─ Network Firewall blocks > 10000/min
├─ CPU usage > 80%
└─ Network In > 1Gbps
```

### 로그 분석

```bash
# S3에 저장된 로그 분석 (객체 단위로 받음, Network Firewall 로그는 .log.gz 압축)
aws s3 cp s3://<로그-버킷>/network-firewall/<로그 객체>.log.gz - | zcat | grep '"blocked"'

# 공격 IP Top 10
aws s3 cp s3://<로그-버킷>/haproxy/<로그 객체> - | awk '{print $1}' | sort | uniq -c | sort -rn | head -10
```

[⬆ 목차로 돌아가기](#목차)

---

## 비용 (월간 예상)

| 항목                 | 구성                       | 비용        |
|----------------------|----------------------------|-------------|
| **Route 53**         | Hosted Zone + 쿼리         | $1          |
| **Network Firewall** | 엔드포인트 + 데이터        | $350        |
| **NLB**              | 로드밸런서 + 데이터        | $20         |
| **Linux Proxy**      | EC2 t3.medium × 3          | $90         |
| **CrowdSec LAPI**    | EC2 t3.micro               | $10         |
| **MySQL**            | RDS db.t3.micro            | $17         |
| **Redis**            | ElastiCache cache.t3.micro | $15         |
| **Zabbix Server**    | EC2 t3.small               | $15         |
| **CloudWatch**       | 로그 + 메트릭              | $10         |
| **S3**               | 로그 저장                  | $5          |
| **총계**             |                            | **$533/월** |

🔵 구성도의 NAT Gateway(시간 요금과 처리 데이터 요금)는 위 표에 넣지 않았습니다. Network Firewall 금액은 엔드포인트 1개(단일 AZ) 기준이며, AZ마다 엔드포인트를 두면 시간 요금이 AZ 수만큼 늘어납니다.

[⬆ 목차로 돌아가기](#목차)

---

## 성능 지표

### 처리 용량

| 레이어       | 처리량      | 지연시간 |
|--------------|-------------|----------|
| **XDP**      | 10M pps     | < 1μs    |
| **nftables** | 5M pps      | < 10μs   |
| **HAProxy**  | 100K conn/s | < 1ms    |
| **전체**     | 10M pps     | < 2ms    |

🟡 위 처리량·지연시간은 설계 참고값이며 이 구성(t3.medium × 3)에서 측정한 값이 아닙니다. 인스턴스 유형과 패킷 크기에 따라 크게 달라지므로 부하 시험으로 확인합니다.

### 차단 속도

| 방법                    | 동기화 시간               | 차단 위치          |
|-------------------------|---------------------------|--------------------|
| **XDP (Redis)**         | 10초                      | NIC 드라이버 단계  |
| **nftables (CrowdSec)** | 10초                      | 커널 네트워크 스택 |
| **Network Firewall**    | 엔드포인트 동기화 후 적용 | VPC 경계           |

Network Firewall은 Rule Group·정책 변경이 Endpoint에 동기화되는 데 시간이 걸립니다. `aws network-firewall describe-firewall` 결과의 `ConfigurationSyncStateSummary`(`SyncStates`별 상태)가 `IN_SYNC`가 될 때까지 기다린 뒤 다시 시험합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 관리 명령어

### 상태 확인

```bash
# XDP 차단 map 덤프 (wc -l은 출력 줄 수이며 항목 수와 다를 수 있음)
sudo bpftool map dump name blocked_ips | wc -l
ip -s link show dev eth0

# nftables 통계
sudo nft list table ip crowdsec    # 차단 set은 origin별(crowdsec-blacklists-<origin>)로 생성
sudo nft -a list chain inet filter input

# CrowdSec 상태
sudo cscli metrics
sudo cscli decisions list

# HAProxy 상태
echo "show stat" | socat stdio /var/run/haproxy.sock
echo "show info" | socat stdio /var/run/haproxy.sock
```

### 차단 IP 관리

```bash
# CrowdSec 차단 추가
sudo cscli decisions add --ip 203.0.113.10 --duration 4h

# CrowdSec 차단 해제
sudo cscli decisions delete --ip 203.0.113.10

# Redis 차단 추가
redis-cli -h redis.xxxxx.cache.amazonaws.com SADD blocked_ips "203.0.113.10"

# Redis 차단 해제
redis-cli -h redis.xxxxx.cache.amazonaws.com SREM blocked_ips "203.0.113.10"

# Redis 전체 목록
redis-cli -h redis.xxxxx.cache.amazonaws.com SMEMBERS blocked_ips
```

---

## 참고 자료

- AWS Network Firewall: [docs.aws.amazon.com](https://docs.aws.amazon.com/network-firewall/) — ★★★☆☆
- CrowdSec Documentation: [docs.crowdsec.net](https://docs.crowdsec.net/) — ★★★☆☆
- XDP Tutorial: [github.com/xdp-project](https://github.com/xdp-project/xdp-tutorial) — ★★☆☆☆
- nftables Wiki: [wiki.nftables.org](https://wiki.nftables.org/) — ★★★☆☆
- HAProxy Documentation: [haproxy.org](https://www.haproxy.org/) — ★★★☆☆
- CrowdSec Local API(경보·결정 저장과 배포): [docs.crowdsec.net/docs/next/local_api/intro](https://docs.crowdsec.net/docs/next/local_api/intro) — ★★★☆☆
- CrowdSec 시나리오(leaky bucket 기반 탐지): [docs.crowdsec.net/docs/next/log_processor/scenarios/intro](https://docs.crowdsec.net/docs/next/log_processor/scenarios/intro) — ★★★☆☆
- CrowdSec Firewall Bouncer nftables(table ip crowdsec): [docs.crowdsec.net/u/bouncers/firewall](https://docs.crowdsec.net/u/bouncers/firewall/) — ★★★☆☆
- Network Firewall S3 로그 형식(.log.gz): [docs.aws.amazon.com/.../logging-s3](https://docs.aws.amazon.com/network-firewall/latest/developerguide/logging-s3.html) — ★★★☆☆

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-03-11

**마지막 업데이트**: 2026-12-22

© 2026 siasia86. Licensed under CC BY 4.0.
