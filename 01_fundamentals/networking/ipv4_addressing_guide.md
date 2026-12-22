# IPv4 주소 체계 가이드

## 목차

| 단계 | 섹션                                                                                      |
|------|-------------------------------------------------------------------------------------------|
| 기초 | [1. IP 주소 기본 구조](#1-ip-주소-기본-구조) / [2. 클래스별 IP 주소](#2-클래스별-ip-주소) |
| 중급 | [3. 서브넷 마스크](#3-서브넷-마스크) / [4. 특수 IP 주소](#4-특수-ip-주소)                 |
| 고급 | [5. CIDR 표기법](#5-cidr-표기법) / [6. AWS VPC 서브넷](#6-aws-vpc-서브넷)                 |
| 실전 | [7. 실전 예시](#7-실전-예시) / [8. 계산 도구](#8-계산-도구)                               |

---

## 1. IP 주소 기본 구조

### IPv4 주소 구성

```
192.168.1.100
├── Octet1: 192
├── Octet2: 168
├── Octet3: 1  
└── Octet4: 100

Each octet: 0 ~ 255 (8 bits = 1 byte)
Total: 32 bits (4 bytes)
```

- 각 옥텟: 0~255 (8비트)
- 전체: 32비트

### 네트워크 영역 vs 호스트 영역

```
IP Address = Network Part + Host Part

192.168.1.100/24
├── Network: 192.168.1  (identifies network)
└── Host:    100        (identifies device) 
```

| 영역          | 역할                          |
|---------------|-------------------------------|
| 네트워크 영역 | 어느 네트워크에 속하는지 식별 |
| 호스트 영역   | 네트워크 내 특정 장치 식별    |

비유: `192.168.1` = 서울시 강남구, `100` = 100번지

[⬆ 목차로 돌아가기](#목차)

---

## 2. 클래스별 IP 주소

### 클래스 비교표

| 클래스 | 범위                        | 기본 마스크         | 네트워크 비트 | 호스트 비트 | 호스트 수  | 용도       |
|--------|-----------------------------|---------------------|---------------|-------------|------------|------------|
| **A**  | 0.0.0.0 ~ 127.255.255.255   | 255.0.0.0 (/8)      | 8             | 24          | 16,777,214 | 대규모     |
| **B**  | 128.0.0.0 ~ 191.255.255.255 | 255.255.0.0 (/16)   | 16            | 16          | 65,534     | 중규모     |
| **C**  | 192.0.0.0 ~ 223.255.255.255 | 255.255.255.0 (/24) | 24            | 8           | 254        | 소규모     |
| **D**  | 224.0.0.0 ~ 239.255.255.255 | -                   | -             | -           | -          | 멀티캐스트 |
| **E**  | 240.0.0.0 ~ 255.255.255.255 | -                   | -             | -           | -          | 예약       |

### 사설 IP 대역

| 클래스 | 사설 IP 대역                                   |
|--------|------------------------------------------------|
| A      | 10.0.0.0 ~ 10.255.255.255 (10.0.0.0/8)         |
| B      | 172.16.0.0 ~ 172.31.255.255 (172.16.0.0/12)    |
| C      | 192.168.0.0 ~ 192.168.255.255 (192.168.0.0/16) |

[⬆ 목차로 돌아가기](#목차)

---

## 3. 서브넷 마스크

### 개념

```
Subnet mask: separates network and host parts

Binary:
11111111.11111111.11111111.00000000
└──────────── 1 (network) ────────┘└── 0 (host) ──┘

Decimal: 255.255.255.0
CIDR:    /24
```

### 주요 서브넷 마스크

| CIDR | 서브넷 마스크   | 호스트 비트 | 전체 IP    | 사용 가능 IP    |
|------|-----------------|-------------|------------|-----------------|
| /8   | 255.0.0.0       | 24          | 16,777,216 | 16,777,214      |
| /12  | 255.240.0.0     | 20          | 1,048,576  | 1,048,574       |
| /16  | 255.255.0.0     | 16          | 65,536     | 65,534          |
| /20  | 255.255.240.0   | 12          | 4,096      | 4,094           |
| /21  | 255.255.248.0   | 11          | 2,048      | 2,046           |
| /23  | 255.255.254.0   | 9           | 512        | 510             |
| /24  | 255.255.255.0   | 8           | 256        | 254             |
| /25  | 255.255.255.128 | 7           | 128        | 126             |
| /26  | 255.255.255.192 | 6           | 64         | 62              |
| /27  | 255.255.255.224 | 5           | 32         | 30              |
| /28  | 255.255.255.240 | 4           | 16         | 14              |
| /29  | 255.255.255.248 | 3           | 8          | 6               |
| /30  | 255.255.255.252 | 2           | 4          | 2               |
| /32  | 255.255.255.255 | 0           | 1          | 1 (단일 호스트) |

### 서브넷 계산 예시

#### /20 네트워크 — 10.120.0.0/20

```
Network:   10.120.0.0
Broadcast: 10.120.15.255
Host range: 10.120.0.1 ~ 10.120.15.254
Total IPs: 4,096  |  Usable: 4,094

Bit structure:
Octet:  1         2         3         4
Value: 10  .    120  .     0   .     0
Bin: 00001010.01111000.0000|0000.00000000
                        ^^^^
                        /20 boundary (top 20 bits = network)

3rd octet range: 0 ~ 15 (lower 4 bits variable)
```

#### /24 네트워크 — 192.168.1.0/24

```
Network:    192.168.1.0
Broadcast:  192.168.1.255
Host range: 192.168.1.1 ~ 192.168.1.254
Usable:     254
```

#### /30 네트워크 — Point-to-Point

```
Network:    10.0.0.0
Broadcast:  10.0.0.3
Host range: 10.0.0.1 ~ 10.0.0.2
Usable:     2
Usage:      router-to-router link
```

[⬆ 목차로 돌아가기](#목차)

---

## 4. 특수 IP 주소

| 종류          | 범위/예시                      | 설명                               |
|---------------|--------------------------------|------------------------------------|
| 네트워크 주소 | 호스트 영역 전부 0             | 네트워크 식별, 호스트 할당 불가    |
| 브로드캐스트  | 호스트 영역 전부 1             | 서브넷 전체 전송, 호스트 할당 불가 |
| 루프백        | 127.0.0.0/8 (대표: 127.0.0.1)  | 자기 자신 (localhost)              |
| 사설 IP       | 10.x / 172.16~31.x / 192.168.x | 인터넷 라우팅 불가, NAT 필요       |
| APIPA         | 169.254.0.0/16                 | DHCP 실패 시 자동 할당             |
| 공유 주소     | 100.64.0.0/10                  | 통신사 CGNAT용 (RFC 6598)          |
| 문서용        | 192.0.2.0/24 등 3개 /24        | 예시 전용, 실사용 불가 (RFC 5737)  |
| 멀티캐스트    | 224.0.0.0/4                    | 그룹 전송 (클래스 D)               |

- 문서용 대역은 192.0.2.0/24(TEST-NET-1), 198.51.100.0/24(TEST-NET-2), 203.0.113.0/24(TEST-NET-3)입니다.
- 클라우드의 인스턴스 메타데이터 주소 169.254.169.254도 링크 로컬 대역에 있습니다. SSRF로 이 주소에 닿지 않게 막습니다.
- 100.64.0.0/10은 사설 대역(RFC 1918)이 아니지만 인터넷에서 라우팅되지 않습니다. 사내망·VPN 대역으로 쓰면 통신사 CGNAT 구간과 겹칠 수 있습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 5. CIDR 표기법

### 개념

```
Format: IP/prefix-length
Example: 192.168.1.0/24

/8  → 16,777,216 IPs
/16 →     65,536 IPs
/24 →        256 IPs
/28 →         16 IPs
/30 →          4 IPs
/32 →          1 IP  (single host)
```

### 서브넷 분할 예시

```
Original: 192.168.1.0/24  (254 hosts)

Split into 4 subnets (/26):
├── 192.168.1.0/26   (192.168.1.1   ~ 192.168.1.62) 
├── 192.168.1.64/26  (192.168.1.65  ~ 192.168.1.126)
├── 192.168.1.128/26 (192.168.1.129 ~ 192.168.1.190)
└── 192.168.1.192/26 (192.168.1.193 ~ 192.168.1.254)

Each subnet: 62 usable hosts
```

### 서브넷 분할 공식

```
필요한 서브넷 수 → 추가 비트 수 (log2)

2개  → 1비트  (/24 → /25)
4개  → 2비트  (/24 → /26)
8개  → 3비트  (/24 → /27)
16개 → 4비트  (/24 → /28)
```

[⬆ 목차로 돌아가기](#목차)

---

## 6. AWS VPC 서브넷

### AWS 예약 IP 규칙

AWS VPC의 모든 서브넷은 **5개 IP를 자동 예약**합니다.

```
Example: 10.0.1.0/24

┌─────────────┬──────────────────────┐   
│ IP          │ Purpose              │   
├─────────────┼──────────────────────┤   
│ 10.0.1.0    │ Network address      │   
│ 10.0.1.1    │ VPC router           │   
│ 10.0.1.2    │ DNS server           │   
│ 10.0.1.3    │ Reserved (future)    │   
│ 10.0.1.255  │ Broadcast            │   
└─────────────┴──────────────────────┘   

Usable: 256 - 5 = 251
```

### CIDR별 실사용 가능 IP

| CIDR | 전체 IP | AWS 예약 | 실사용 가능 | 비고             |
|------|---------|----------|-------------|------------------|
| /18  | 16,384  | 5        | 16,379      | ✅ 대규모 VPC    |
| /20  | 4,096   | 5        | 4,091       | ✅ 중규모 VPC    |
| /24  | 256     | 5        | 251         | ✅ 일반적        |
| /28  | 16      | 5        | 11          | ✅ AWS 허용 최소 |
| /29  | 8       | 5        | 3           | ❌ 생성 불가     |
| /30  | 4       | 5        | 0           | ❌ 생성 불가     |

### /30 사용 불가 이유

```
10.0.0.0/30 — Total 4 IPs

┌────────────┬──────────────────────────┐
│ IP         │ AWS reserved             │
├────────────┼──────────────────────────┤
│ 10.0.0.0   │ Network address          │
│ 10.0.0.1   │ VPC router               │
│ 10.0.0.2   │ DNS server               │
│ 10.0.0.3   │ Reserved + Broadcast     │
└────────────┴──────────────────────────┘

All 4 IPs reserved → no hosts assignable
```

🟡 AWS VPC IPv4 서브넷은 **/16 ~ /28**만 생성할 수 있습니다. 최소 크기는 **/28** (실사용 11개)이며 /29·/30은 예약 IP 계산과 별개로 생성 자체가 불가합니다.

### 10.120.0.0/20 서브넷 분할 예시

```
VPC CIDR: 10.120.0.0/20
Range:    10.120.0.0 ~ 10.120.15.255
Total:    4,096 IPs  |  Usable: 4,091

Subnet split example (/24):
├── 10.120.0.0/24   Public  - AZ-a
├── 10.120.1.0/24   Public  - AZ-b
├── 10.120.2.0/24   Public  - AZ-c
├── 10.120.3.0/24   Private - AZ-a
├── 10.120.4.0/24   Private - AZ-b
└── 10.120.5.0/24   Private - AZ-c
```

[⬆ 목차로 돌아가기](#목차)

---

## 7. 실전 예시

### IP 주소 판별

```
IP: 172.16.5.100

1. Class:   1st octet 172 (128~191) → Class B
2. Type:    172.16.0.0 ~ 172.31.255.255 → Private IP
3. Mask:    Class B default → 255.255.0.0 (/16)
4. Network: 172.16.0.0
5. Host:    5.100
```

### 보안 그룹 CIDR 확인

```
Allow CIDR: 203.0.113.0/25
Range:      203.0.113.0 ~ 203.0.113.127

203.0.113.55  → Allow  (in range)
198.51.100.1  → Deny   (out of range)
```

[⬆ 목차로 돌아가기](#목차)

---

## 8. 계산 도구

### Linux 명령어

```bash
# ipcalc
ipcalc 192.168.1.100/24

# ip 명령어로 인터페이스 확인
ip addr show
```

### Python 스크립트

```python
import ipaddress

network = ipaddress.ip_network('192.168.1.0/24')
print(network.network_address)   # 192.168.1.0
print(network.broadcast_address) # 192.168.1.255
print(network.netmask)           # 255.255.255.0
print(network.num_addresses - 2) # 254

ip = ipaddress.ip_address('192.168.1.100')
print(ip in network)  # True
```

### 온라인 도구

| 도구              | URL                                |
|-------------------|------------------------------------|
| Subnet Calculator | https://www.subnet-calculator.com/ |
| CIDR.xyz          | https://cidr.xyz/                  |

### 핵심 공식

```
호스트 수       = 2^(호스트 비트) - 2
서브넷 분할     = 기존 프리픽스 + log2(필요한 서브넷 수)
AWS 실사용 IP   = 전체 IP - 5
```

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- RFC 791: Internet Protocol
- RFC 1918: Private Address Space
- RFC 4632: CIDR
- RFC 5737: IPv4 Address Blocks Reserved for Documentation
- RFC 6598: IANA-Reserved IPv4 Prefix for Shared Address Space
- Subnet Calculator: [subnet-calculator.com](https://www.subnet-calculator.com/) — ★☆☆☆☆
- AWS VPC Subnet sizing: [docs.aws.amazon.com](https://docs.aws.amazon.com/vpc/latest/userguide/subnet-sizing.html) — ★★★☆☆

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-04-22

**마지막 업데이트**: 2026-12-22

© 2026 siasia86. Licensed under CC BY 4.0.
