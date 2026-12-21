# AWS Network Firewall

AWS Network Firewall이 무엇이며 어떤 구성 요소와 규칙 엔진으로 트래픽을 검사하는지, 어떤 배포 모델과 라우팅 조건에서 동작하는지 설명하는 개념 문서입니다. 비용 모델, 제한 사항, 다른 AWS 보안 서비스와의 차이도 함께 정리합니다.

서브넷·라우팅 변경, 규칙 그룹·정책·Firewall 생성, 로깅 설정, 검증·트러블슈팅·삭제 절차는 실습 문서 [AWS Network Firewall 가이드](../../04_security/cloud/aws_network_firewall_guide.md)에서 다룹니다. 이 문서는 기존 방식인 Classic Network Firewall 정책(Stateless·Stateful 엔진)을 기준으로 설명합니다.

## 목차

| 섹션                                                                 |
|----------------------------------------------------------------------|
| [1. 개요](#1-개요)                                                   |
| [2. 구성 요소](#2-구성-요소)                                         |
| [3. 규칙 엔진과 평가 순서](#3-규칙-엔진과-평가-순서)                 |
| [4. 트래픽 흐름과 배포 모델](#4-트래픽-흐름과-배포-모델)             |
| [5. 라우팅과 대칭 라우팅 요구사항](#5-라우팅과-대칭-라우팅-요구사항) |
| [6. 로깅과 모니터링](#6-로깅과-모니터링)                             |
| [7. TLS 검사](#7-tls-검사)                                           |
| [8. 비용 모델](#8-비용-모델)                                         |
| [9. 제한 사항과 쿼터](#9-제한-사항과-쿼터)                           |
| [10. 다른 AWS 보안 서비스와 비교](#10-다른-aws-보안-서비스와-비교)   |

## 1. 개요

AWS Network Firewall은 VPC용 관리형 Stateful 네트워크 방화벽이자 침입 탐지·방지(IDS/IPS) 서비스입니다. Internet Gateway, NAT Gateway, Transit Gateway, Cloud WAN, Virtual Private Gateway, VPN, Direct Connect를 지나는 트래픽과 서브넷 사이 트래픽을 필터링할 수 있습니다. 조건은 트래픽이 라우팅으로 Firewall Endpoint를 거쳐야 한다는 것입니다.

| 항목        | 내용                                                                     |
|-------------|--------------------------------------------------------------------------|
| 유형        | 관리형 네트워크 방화벽·IPS (L3~L7)                                       |
| 배포 위치   | VPC 안의 전용 서브넷(Firewall Subnet)에 AZ별 Firewall Endpoint           |
| 트래픽 유도 | VPC Route Table의 next-hop을 Firewall Endpoint(`vpce-...`)로 지정        |
| 처리 방식   | Stateless 엔진 → (전달 시) Stateful 엔진 순서로 평가                     |
| 규칙 형식   | 5-tuple, 도메인 목록, Suricata 호환 규칙                                 |
| 기본 동작   | Stateful 엔진은 기본 허용(PASS), 기본 차단은 Strict order 기본 동작 사용 |
| 비활성화    | ❌ 별도 꺼짐 상태 없음. 라우팅에서 빼거나 규칙을 바꾸거나 삭제           |

주요 기능은 다음과 같습니다.

| 기능             | 설명                                                     |
|------------------|----------------------------------------------------------|
| Stateless 필터링 | 패킷 하나만 보고 5-tuple로 판단 (NACL과 비슷)            |
| Stateful 필터링  | 흐름 문맥과 방향을 추적 (Security Group과 비슷)          |
| IPS              | Suricata 호환 규칙, AWS 관리형 위협 시그니처             |
| 도메인 필터링    | HTTP Host·TLS SNI 기반 허용·차단 목록                    |
| TLS 검사         | SSL/TLS 복호화 후 Stateful 규칙으로 검사하고 다시 암호화 |

Firewall을 만들 때 두 가지 방식 중 하나를 고릅니다.

| 방식            | 설명                                                                        |
|-----------------|-----------------------------------------------------------------------------|
| Routed firewall | 원래 출발지·목적지 IP를 유지하고 Route Table로 트래픽을 유도. 일반적인 방식 |
| NAT/Proxy       | AZ마다 NAT Gateway와 Endpoint를 만들고 명시적 HTTP/HTTPS 프록시 역할도 수행 |

🟡 AWS는 새 Firewall에 단일 정책 안에서 firewall engine과 IPS engine을 차례로 쓰는 **Next Generation** 정책을 권장하며, 기존 **Classic** 정책도 계속 지원합니다. 한 Firewall에는 둘 중 하나만 연결합니다. 이 문서의 Stateless·Stateful 설명은 Classic 정책 기준입니다.

[⬆ 목차로 돌아가기](#목차)

---

## 2. 구성 요소

```text
Network Firewall
├── Firewall Policy                  (Firewall 1개당 정책 1개)
│   ├── Stateless Rule Group         (Priority 순서로 평가)
│   │   ├── Rule: aws:drop      ...  (명확히 버릴 트래픽)
│   │   └── Rule: aws:forward_to_sfe (나머지는 Stateful 엔진으로)
│   ├── Stateless default actions    (규칙에 안 걸린 패킷 처리)
│   ├── Stateful Rule Group
│   │   ├── Domain List              (HTTP_HOST / TLS_SNI)
│   │   ├── Standard Rules           (5-tuple)
│   │   └── Suricata Rules           (Suricata 호환 문자열)
│   ├── Managed Rule Group           (AWS 관리형 위협 시그니처 등)
│   └── TLS Inspection Configuration (선택)
└── Firewall (VPC에 연결)
    ├── Firewall Endpoint            (AZ마다 1개, Firewall Subnet 안)
    └── Logging Configuration        (ALERT / FLOW / TLS)
```

| 구성 요소                    | 설명                                                                                  |
|------------------------------|---------------------------------------------------------------------------------------|
| Firewall                     | 보호할 VPC와 AZ별 Firewall Subnet을 지정하는 리소스. 정책 1개를 연결                  |
| Firewall Endpoint            | Firewall Subnet마다 만들어지는 Endpoint. Route Table의 대상이 되며 과금 단위          |
| VPC Endpoint Association     | 다른 VPC에 추가 Endpoint를 만들어 같은 Firewall을 공유                                |
| Firewall Policy              | Rule Group을 우선순위대로 묶고 기본 동작·평가 순서·TLS 검사 설정을 담는 상위 컨테이너 |
| Stateless Rule Group         | 패킷 단위 5-tuple 규칙. 액션은 Pass / Drop / Forward to stateful                      |
| Stateful Rule Group          | 흐름 단위 규칙. Standard(5-tuple), Domain List, Suricata 호환 문자열 형식             |
| Managed Rule Group           | AWS가 관리하는 위협 시그니처·악성 도메인 규칙 그룹                                    |
| TLS Inspection Configuration | ACM 인증서로 TLS 복호화·재암호화 범위를 정하는 설정                                   |
| Logging Configuration        | ALERT·FLOW·TLS 로그를 CloudWatch Logs·S3·Data Firehose로 보내는 설정                  |

Rule Group은 재사용할 수 있는 리소스로, 만들 때 용량(capacity)을 미리 정하며 나중에 바꿀 수 없습니다. 여러 정책이 같은 Rule Group을 참조할 수 있습니다.

### Stateful 규칙 형식

| 형식          | 설명                                                                          |
|---------------|-------------------------------------------------------------------------------|
| Standard      | 프로토콜·출발지·목적지·포트·방향과 액션을 지정하는 5-tuple 규칙               |
| Domain List   | 도메인 목록을 HTTP Host·TLS SNI와 비교. 목록 전체에 Allow 또는 Deny 하나 지정 |
| Suricata 호환 | Suricata 규칙 문법 문자열. 프로토콜 탐지·콘텐츠 매칭 등 복잡한 조건 가능      |

Domain List의 Allow(ALLOWLIST)는 지정한 프로토콜(HTTP·TLS)에서 목록과 일치하면 통과시키고 일치하지 않으면 차단합니다. Deny(DENYLIST)는 일치하면 차단하고 일치하지 않으면 아무 동작도 하지 않습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 3. 규칙 엔진과 평가 순서

Network Firewall은 두 엔진으로 패킷을 검사합니다. Stateless 엔진이 먼저 패킷을 보고, 결과에 따라 버리거나, 그대로 통과시키거나, Stateful 엔진으로 넘깁니다.

```text
Packet received
    |
    v
Stateless rules (lower Priority number first, stop at first match)
    |
    +-- aws:pass           -> allow, ALL inspection ends (stateful skipped)
    +-- aws:drop           -> block, ALL inspection ends
    +-- aws:forward_to_sfe -> stateful engine
    +-- (no match)         -> stateless default action
                                |
                                v
                        Stateful rules (flow context)
                                |
                                +-- pass  -> allow
                                +-- drop / reject -> block (alert log)
                                +-- alert -> log, continue evaluation
                                +-- (no match) -> allow by default
                                                  (strict order: default actions)
```

### Stateless 액션

| 액션                 | 동작                                                         |
|----------------------|--------------------------------------------------------------|
| `aws:pass`           | 모든 검사를 끝내고 목적지로 보냄. **Stateful 엔진을 건너뜀** |
| `aws:drop`           | 모든 검사를 끝내고 패킷을 버림                               |
| `aws:forward_to_sfe` | Stateless 검사만 끝내고 Stateful 엔진으로 넘김               |

정책의 Stateless 기본 동작(`StatelessDefaultActions`)과 UDP 조각 패킷 기본 동작(`StatelessFragmentDefaultActions`)도 같은 세 액션 중에서 고릅니다. UDP 외 프로토콜의 조각 패킷은 조용히 버려집니다.

### `aws:pass`와 `aws:forward_to_sfe`의 차이

🔴 Stateless 규칙에서 `aws:pass`로 허용한 트래픽은 Stateful 엔진에 도달하지 않습니다. 예를 들어 Stateless 규칙에 "TCP 443 → `aws:pass`"를 두면 HTTPS 트래픽에는 Stateful의 도메인 허용 목록, Suricata 규칙, 관리형 위협 시그니처가 하나도 적용되지 않습니다. 또 Firewall 로그는 Stateful 엔진으로 넘어간 트래픽만 기록하므로 FLOW·ALERT 로그에도 남지 않습니다.

그래서 도메인 필터링·IPS·로그가 필요한 트래픽은 Stateless 단계에서 `aws:forward_to_sfe`로 넘기고, 허용·차단 판단은 Stateful 규칙에서 합니다. Stateless 규칙은 명확히 버릴 트래픽(`aws:drop`)이나 검사를 일부러 생략할 트래픽에만 씁니다. 가장 단순한 구성은 Stateless Rule Group 없이 기본 동작을 `aws:forward_to_sfe`로 두는 것입니다. 실제 규칙 예시는 [가이드의 Rule Group 생성](../../04_security/cloud/aws_network_firewall_guide.md#3-rule-group-생성)을 참고합니다.

### Stateful 평가 순서

| 평가 순서               | 동작                                                                                         |
|-------------------------|----------------------------------------------------------------------------------------------|
| Action order (기본)     | 액션 순서 pass → drop → reject → alert로 평가. 같은 액션 안에서는 Suricata `priority`로 조정 |
| Strict order (AWS 권장) | Rule Group Priority 숫자가 낮은 것부터, 그룹 안에서는 작성 순서대로 평가                     |

- 평가 순서(RuleOrder)는 정책을 만들 때만 정할 수 있고 나중에 바꿀 수 없습니다. Rule Group의 설정도 정책과 같아야 합니다.
- Action order에서는 어떤 규칙에도 맞지 않는 트래픽을 허용합니다. pass 규칙에 맞은 흐름의 나머지 패킷은 더 검사하지 않습니다.
- Action order는 규칙 작성 순서가 아니라 액션 우선순위로 평가합니다. 모든 pass 규칙을 drop·reject·alert 규칙보다 먼저 평가하므로(`priority` 값과 무관) pass 규칙에 맞은 트래픽에는 drop 규칙이 적용되지 않습니다([Managing evaluation order](https://docs.aws.amazon.com/network-firewall/latest/developerguide/suricata-rule-evaluation-order.html)).
- Strict order에서는 규칙에 맞지 않은 트래픽에 적용할 기본 동작을 고릅니다.

| Strict order 기본 동작                              | 설명                                                                                                                                                  |
|-----------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------|
| Drop all (`aws:drop_strict`)                        | 모든 패킷 차단                                                                                                                                        |
| Drop established                                    | 연결 수립 패킷은 허용하고 수립된 연결의 클라이언트→서버 패킷을 차단. 서버→클라이언트 반환 패킷은 허용. 기본 차단 구성에 사용                          |
| Application drop established (bidirectional)        | 서버가 먼저 보내는 배너 패킷과 수립된 연결의 패킷을 양방향 차단. 분할된 TLS Client Hello·HTTP 요청은 SNI·Host 확인까지 허용                           |
| Application drop established (server-directed only) | 수립된 연결에서 pass 규칙에 맞지 않는 클라이언트→서버 TCP·IP 패킷만 차단. 서버→클라이언트 배너·TCP 제어 패킷은 허용. 분할 처리는 bidirectional과 같음 |
| Alert all / Alert established                       | 차단하지 않고 "Drop 했다면 차단됐을 패킷"을 ALERT 로그로 기록                                                                                         |

🟡 Strict order에서 직접 만든 Domain List를 쓰면 Drop established를 고릅니다. Domain List는 연결이 수립된 뒤에 통과·차단을 판단하기 때문입니다. UDP·ICMP 같은 비연결 프로토콜은 Drop established에서 모두 차단되므로 필요한 트래픽은 별도 pass 규칙으로 허용합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 4. 트래픽 흐름과 배포 모델

### 단일 AZ·Internet Gateway 구성

공식 문서의 단일 AZ·Internet Gateway 구성(arch-single-zone-igw)을 기준으로 한 그림입니다. 보호 대상 서브넷(Protected Subnet)은 공인 IP를 가진 리소스가 있는 서브넷이며, 들어오는 트래픽과 나가는 트래픽이 모두 Firewall Endpoint를 거칩니다.

```text
          Internet
             ^
             |
             v
      Internet Gateway
  (Edge RT: 10.0.1.0/24 -> vpce)
             ^
             |
             v
  +-----------------------------------------+
  |        Firewall Subnet (10.0.3.0/28)    |
  |   Firewall Endpoint (vpce-xxxxxxxx)     |
  |   Stateless Rules -> Stateful Rules     |
  |   (RT: 0.0.0.0/0 -> igw)                |
  +-----------------------------------------+
             ^
             |
             v
  +-----------------------------------------+
  |       Protected Subnet (10.0.1.0/24)    |
  |   EC2 Instances (public IP / EIP)       |
  |   (RT: 0.0.0.0/0 -> vpce)               |
  +-----------------------------------------+
```

공인 IP 없이 NAT Gateway로 나가는 Private 서브넷을 보호하려면 NAT Gateway 서브넷을 따로 두는 구성(공식 문서 arch-igw-ngw)을 따릅니다. 이 경우 Private 서브넷 → NAT Gateway → Firewall Endpoint → Internet Gateway 순서가 됩니다.

### 배포 모델

| 모델                 | 구조                                                                                     | 맞는 경우                                                   |
|----------------------|------------------------------------------------------------------------------------------|-------------------------------------------------------------|
| 분산형 (Distributed) | VPC마다 자체 Firewall과 Endpoint를 두고 그 VPC의 IGW 트래픽을 검사                       | VPC 수가 적거나 VPC별 정책이 크게 다를 때                   |
| 중앙형 (Centralized) | 검사 전용 VPC에 Firewall을 두고 Transit Gateway로 여러 VPC·온프레미스 트래픽을 모아 검사 | VPC가 많고 동서(east-west)·외부 트래픽을 한곳에서 통제할 때 |
| 결합형 (Combined)    | 인터넷 경계는 VPC별로, VPC 간·온프레미스 트래픽은 중앙 검사 VPC에서 검사                 | 경계 트래픽과 내부 트래픽의 통제 주체가 다를 때             |

- 중앙형에서는 Suricata `HOME_NET` 기본값이 검사 VPC CIDR이므로, 정책 변수로 보호 대상 전체 CIDR을 `HOME_NET`에 지정하는 것을 검토합니다.
- VPC Endpoint Association을 쓰면 다른 VPC에도 같은 Firewall의 Endpoint를 만들 수 있습니다. 추가 VPC의 Endpoint는 기본 VPC에 Endpoint가 있는 AZ에만 둘 수 있습니다.
- Routed firewall은 VPC 연결과 Transit Gateway 연결을 모두 지원합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 5. 라우팅과 대칭 라우팅 요구사항

### Firewall Subnet

- Endpoint를 둘 AZ마다 서브넷을 하나씩 지정합니다. 서브넷에는 사용 가능한 IP가 1개 이상 있어야 하며, 관례적으로 /28 같은 작은 전용 서브넷을 씁니다.
- Firewall Endpoint는 자신이 있는 서브넷으로 들어오거나 나가는 트래픽을 필터링하지 못합니다. 그래서 Firewall Subnet에는 다른 리소스를 두지 않습니다.
- 서브넷의 IP 주소 유형(IPv4·IPv6·dual-stack)은 만든 뒤 바꿀 수 없습니다.

### Route Table 배치

보호할 트래픽의 **양방향 경로 모두**에 Firewall Endpoint를 넣어야 합니다. IGW 구성에서는 세 Route Table을 바꿉니다.

| Route Table                       | 경로                                    | 역할                         |
|-----------------------------------|-----------------------------------------|------------------------------|
| Protected Subnet RT               | `0.0.0.0/0 -> vpce`                     | 나가는 트래픽을 Endpoint로   |
| IGW Edge RT (Gateway association) | `<보호 서브넷 CIDR> -> vpce`            | 들어오는 트래픽을 Endpoint로 |
| Firewall Subnet RT                | `0.0.0.0/0 -> igw`, VPC CIDR `-> local` | 검사 후 트래픽을 목적지로    |

IGW Edge RT는 Route Table을 Internet Gateway에 연결(Ingress Routing)해 들어오는 트래픽의 next-hop을 바꾸는 기능입니다.

### 대칭 라우팅

Firewall Endpoint는 흐름 상태를 추적하는 Stateful 장비입니다. 한 흐름의 요청과 응답이 **같은 Endpoint**를 지나야 Stateful 규칙이 올바르게 동작합니다. 한쪽 방향만 Endpoint를 지나거나 방향마다 다른 AZ의 Endpoint를 지나면 Stateful 엔진이 흐름을 온전히 보지 못해 연결이 끊기거나 규칙이 의도와 다르게 적용됩니다.

- 멀티 AZ에서는 각 AZ의 Protected Subnet RT와 IGW Edge RT가 **같은 AZ의 Endpoint**를 가리키게 합니다. 다른 AZ Endpoint로 보내면 AZ 간 전송 요금도 생깁니다.
- 중앙형에서 Transit Gateway를 쓰면 Firewall Endpoint가 있는 VPC의 Transit Gateway VPC attachment에 **Appliance mode**를 켭니다. Appliance mode는 한 흐름의 수명 동안 Transit Gateway가 같은 AZ의 attachment를 계속 쓰게 합니다.

### 지원하지 않는 구성

- VPC Peering 트래픽 검사
- 클라이언트 IP 보존을 켠 AWS Global Accelerator 트래픽 검사
- EC2의 AmazonProvidedDNS 트래픽 검사

[⬆ 목차로 돌아가기](#목차)

---

## 6. 로깅과 모니터링

Firewall 로그는 **Stateful 엔진으로 넘어간 트래픽만** 기록합니다. Stateless 단계에서 `aws:pass`·`aws:drop`으로 끝난 패킷은 로그에 남지 않습니다.

| 로그 유형 | 내용                                                               |
|-----------|--------------------------------------------------------------------|
| ALERT     | DROP·ALERT·REJECT 액션 Stateful 규칙에 맞은 트래픽                 |
| FLOW      | Stateful 엔진이 받은 트래픽의 표준 흐름 로그                       |
| TLS       | TLS 검사 관련 이벤트. TLS Inspection Configuration이 있어야 기록됨 |

| 대상                 | `LogDestinationType`  | `LogDestination` 키         |
|----------------------|-----------------------|-----------------------------|
| CloudWatch Logs      | `CloudWatchLogs`      | `logGroup`                  |
| Amazon S3            | `S3`                  | `bucketName`, 선택 `prefix` |
| Amazon Data Firehose | `KinesisDataFirehose` | `deliveryStream`            |

- 로그 유형마다 같은 대상이나 다른 대상을 고를 수 있으며, 로깅은 Firewall을 만든 뒤 켭니다.
- `UpdateLoggingConfiguration` 한 번의 호출에서는 로그 대상(`LogDestinationConfig`) 하나만 추가·삭제·변경할 수 있습니다. 여러 로그 유형은 순서대로 하나씩 바꿉니다.
- CloudWatch 지표는 `AWS/NetworkFirewall` 네임스페이스에 Stateless·Stateful 양쪽 정보를 제공합니다. Classic 정책의 주요 지표는 `ReceivedPackets`, `PassedPackets`, `DroppedPackets`, `RejectedPackets`이며 `Engine`(Stateless·Stateful), `AvailabilityZone`, `FirewallName` 차원으로 나눠 봅니다.
- 로깅은 대상 서비스 요금이 추가로 발생합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 7. TLS 검사

TLS Inspection Configuration은 Firewall을 지나는 SSL/TLS 트래픽을 복호화해 Stateful 규칙으로 검사한 뒤 다시 암호화합니다. 들어오는 트래픽, 나가는 트래픽 또는 둘 다 검사할 수 있습니다.

| 방향       | 필요한 인증서                        | 동작 개요                                                                |
|------------|--------------------------------------|--------------------------------------------------------------------------|
| 인바운드   | ACM의 서버 인증서 (구성당 최대 10개) | 보호 대상 서버를 대신해 TLS를 종료하고 검사 후 재암호화                  |
| 아웃바운드 | ACM에 가져온 CA 인증서 (구성당 1개)  | CA로 서명한 인증서를 클라이언트에 제시. 클라이언트가 그 CA를 신뢰해야 함 |

- 사용 순서는 ACM에 인증서 준비 → TLS Inspection Configuration 생성 → **새 Firewall Policy**에 추가 → 정책을 Firewall에 연결입니다.
- 정책 하나에 TLS Inspection Configuration은 1개까지 연결합니다.
- TLS 검사 트래픽은 고급 검사(advanced inspection) 요금이 추가됩니다.
- 복호화하지 않아도 Domain List와 Suricata `tls.sni` 규칙으로 SNI 기반 필터링은 할 수 있습니다. TLS 검사는 페이로드 검사가 필요할 때 검토합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 8. 비용 모델

| 항목                       | 과금 방식                                                                                   |
|----------------------------|---------------------------------------------------------------------------------------------|
| Firewall Endpoint          | Endpoint(AZ)당 시간 요금. 멀티 AZ면 AZ 수만큼 발생                                          |
| 트래픽 처리                | Endpoint를 지난 데이터 GB당 요금                                                            |
| 보조 Endpoint              | VPC Endpoint Association 등 보조 Endpoint는 낮은 시간 요금, GB 요금은 Firewall 단위로 한 번 |
| 고급 검사 (TLS)            | TLS 검사를 쓰면 AZ별 추가 시간 요금                                                         |
| NAT Gateway 상쇄           | 같은 경로의 공개 zonal NAT Gateway 시간·처리 요금을 Firewall 사용량만큼 면제                |
| Firewall Policy·Rule Group | 리소스 자체 요금 없음 (Marketplace 관리형 규칙 그룹은 판매자 요금 별도)                     |
| 부가 비용                  | 로그 대상 요금, AZ 간 전송 요금                                                             |

참고 단가 (ap-northeast-3 기준):

| 항목              | 단가               |
|-------------------|--------------------|
| Firewall Endpoint | $0.395 / 시간 / AZ |
| 트래픽 처리       | $0.065 / GB        |
| Firewall Policy   | 무료               |
| Rule Group        | 무료               |

단가는 AWS Price List API(AWSNetworkFirewall, ap-northeast-3)로 2026-11-16에 확인하고 2026-12-21에 2026-11-23 게시본으로 다시 확인했습니다(같은 값). 과금 항목 구성은 AWS 요금 페이지에서 2026-12-14에 확인했습니다. 리전과 시점에 따라 단가가 다르므로 사용 전에 요금 페이지를 다시 확인합니다.

🟡 Endpoint 요금은 트래픽이 없어도 Firewall이 있는 동안 계속 발생합니다. 시험용 Firewall은 끝나면 삭제합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 9. 제한 사항과 쿼터

리전·계정별 기본 쿼터 중 자주 확인하는 항목입니다. 조정 가능 항목은 Service Quotas 콘솔에서 늘릴 수 있습니다.

| 항목                                           | 기본값          | 조정 |
|------------------------------------------------|-----------------|------|
| 계정·리전당 Firewall 수                        | 5               | 가능 |
| 계정·리전당 Firewall Policy 수                 | 20              | 가능 |
| 계정·리전당 Stateful / Stateless Rule Group 수 | 각 50           | 가능 |
| 정책당 Stateful 규칙 합계                      | 30,000          | 가능 |
| 정책당 Stateful / Stateless Rule Group 수      | 각 20           | 불가 |
| Rule Group 최대 용량 (Stateful·Stateless)      | 30,000          | 불가 |
| Suricata 규칙 1개 최대 길이                    | 8,192자         | 불가 |
| Rule Group의 Suricata 규칙 문자열 크기         | 2,000,000바이트 | 불가 |
| 정책당 TLS Inspection Configuration            | 1               | 불가 |
| AZ 하나의 Firewall Endpoint 대역폭             | 100 Gbps        | 불가 |
| Firewall당 정책 수                             | 1 (필수)        | 불가 |

- AZ당 100 Gbps는 그 AZ의 모든 Endpoint(VPC Endpoint Association 포함)가 함께 쓰며, 초과 트래픽은 버려집니다. 더 필요하면 Firewall을 나눕니다.
- Rule Group 용량과 정책 평가 순서는 만든 뒤 바꿀 수 없으므로 처음에 여유 있게 정합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 10. 다른 AWS 보안 서비스와 비교

| 서비스                         | 적용 위치                       | 계층·상태                    | 주요 용도                                                             |
|--------------------------------|---------------------------------|------------------------------|-----------------------------------------------------------------------|
| Security Group                 | ENI(인스턴스 등)                | L3/L4, Stateful, 허용 규칙만 | 리소스 단위 접근 제어 (인바운드 기본 차단, 아웃바운드 기본 전체 허용) |
| Network ACL                    | 서브넷 경계                     | L3/L4, Stateless, 허용·차단  | 서브넷 단위 거친 필터링                                               |
| AWS Network Firewall           | Route Table로 유도한 VPC 트래픽 | L3~L7, Stateless+Stateful    | 도메인 필터링, IPS, VPC·하이브리드 경계 중앙 통제                     |
| AWS WAF                        | CloudFront, ALB, API Gateway 등 | L7 HTTP(S)                   | SQL 인젝션·XSS·봇 등 웹 요청 필터링                                   |
| Route 53 Resolver DNS Firewall | VPC Resolver로 가는 DNS 질의    | DNS                          | 악성 도메인 질의 차단, DNS 유출 방지                                  |

- Security Group·NACL은 무료이며 기본 접근 제어로 항상 함께 씁니다. Network Firewall은 그 위에 도메인·콘텐츠 기반 검사를 더합니다.
- AWS WAF는 HTTP 요청 내용(헤더·본문·쿼리)을 보는 웹 애플리케이션 방화벽이고, Network Firewall은 HTTP 외 프로토콜까지 다루는 네트워크 방화벽입니다.
- DNS Firewall과 Network Firewall은 둘 다 도메인 기반 필터링을 하지만, DNS Firewall은 Resolver 질의를 보고 Network Firewall은 Resolver 질의를 보지 못합니다. 두 서비스를 함께 쓰면 Network Firewall의 Resolved IP validation으로 목적지 IP가 Resolver가 실제로 응답한 IP인지 확인할 수 있습니다.
- 여러 계정의 Network Firewall·DNS Firewall 정책은 AWS Firewall Manager로 중앙 관리할 수 있습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- What is AWS Network Firewall: [docs.aws.amazon.com/.../what-is-aws-network-firewall](https://docs.aws.amazon.com/network-firewall/latest/developerguide/what-is-aws-network-firewall.html) — ★★★☆☆ (확인일 2026-12-14)
- Stateless·Stateful 규칙 엔진: [docs.aws.amazon.com/.../firewall-rules-engines](https://docs.aws.amazon.com/network-firewall/latest/developerguide/firewall-rules-engines.html) — ★★★☆☆ (확인일 2026-12-14)
- 규칙 액션(Pass·Drop·Forward to stateful): [docs.aws.amazon.com/.../rule-action](https://docs.aws.amazon.com/network-firewall/latest/developerguide/rule-action.html) — ★★★☆☆ (확인일 2026-12-14)
- Suricata 규칙 평가 순서(Action order·Strict order): [docs.aws.amazon.com/.../suricata-rule-evaluation-order](https://docs.aws.amazon.com/network-firewall/latest/developerguide/suricata-rule-evaluation-order.html) — ★★★☆☆ (확인일 2026-12-14)
- Firewall Policy 설정: [docs.aws.amazon.com/.../firewall-policy-settings](https://docs.aws.amazon.com/network-firewall/latest/developerguide/firewall-policy-settings.html) — ★★★☆☆ (확인일 2026-12-14)
- 예시 아키텍처: [docs.aws.amazon.com/.../architectures](https://docs.aws.amazon.com/network-firewall/latest/developerguide/architectures.html) — ★★★☆☆ (확인일 2026-12-14)
- 단일 AZ IGW 구성: [docs.aws.amazon.com/.../arch-single-zone-igw](https://docs.aws.amazon.com/network-firewall/latest/developerguide/arch-single-zone-igw.html) — ★★★☆☆ (확인일 2026-11-16)
- IGW·NAT Gateway 구성: [docs.aws.amazon.com/.../arch-igw-ngw](https://docs.aws.amazon.com/network-firewall/latest/developerguide/arch-igw-ngw.html) — ★★★☆☆ (확인일 2026-11-16)
- VPC 서브넷 구성: [docs.aws.amazon.com/.../vpc-config-subnets](https://docs.aws.amazon.com/network-firewall/latest/developerguide/vpc-config-subnets.html) — ★★★☆☆ (확인일 2026-12-14)
- VPC Route Table 구성: [docs.aws.amazon.com/.../vpc-config-route-tables](https://docs.aws.amazon.com/network-firewall/latest/developerguide/vpc-config-route-tables.html) — ★★★☆☆ (확인일 2026-12-14)
- Transit Gateway attachment와 Appliance mode: [docs.aws.amazon.com/.../vpc-config-tgw-multi-az](https://docs.aws.amazon.com/network-firewall/latest/developerguide/vpc-config-tgw-multi-az.html) — ★★★☆☆ (확인일 2026-12-14)
- 로깅: [docs.aws.amazon.com/.../firewall-logging](https://docs.aws.amazon.com/network-firewall/latest/developerguide/firewall-logging.html) — ★★★☆☆ (확인일 2026-12-14)
- CloudWatch 지표: [docs.aws.amazon.com/.../monitoring-cloudwatch](https://docs.aws.amazon.com/network-firewall/latest/developerguide/monitoring-cloudwatch.html) — ★★★☆☆ (확인일 2026-12-14)
- TLS Inspection Configuration: [docs.aws.amazon.com/.../tls-inspection-configurations](https://docs.aws.amazon.com/network-firewall/latest/developerguide/tls-inspection-configurations.html) — ★★★☆☆ (확인일 2026-12-14)
- 쿼터: [docs.aws.amazon.com/.../quotas](https://docs.aws.amazon.com/network-firewall/latest/developerguide/quotas.html) — ★★★☆☆ (확인일 2026-12-14)
- AWS Network Firewall 요금: [aws.amazon.com/network-firewall/pricing](https://aws.amazon.com/network-firewall/pricing/) — ★★★☆☆ (확인일 2026-12-14)
- AWS Price List API (AWSNetworkFirewall, ap-northeast-3): [pricing.us-east-1.amazonaws.com](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AWSNetworkFirewall/current/ap-northeast-3/index.json) — ★★★☆☆ (확인일 2026-11-16)
- Route 53 Resolver DNS Firewall: [docs.aws.amazon.com/Route53/.../resolver-dns-firewall](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver-dns-firewall.html) — ★★★☆☆ (확인일 2026-12-14)
- AWS WAF: [docs.aws.amazon.com/waf/.../waf-chapter](https://docs.aws.amazon.com/waf/latest/developerguide/waf-chapter.html) — ★★★☆☆ (확인일 2026-12-14)
- Deployment models for AWS Network Firewall (AWS 블로그): [aws.amazon.com/blogs/...](https://aws.amazon.com/blogs/networking-and-content-delivery/deployment-models-for-aws-network-firewall/) — ★★☆☆☆

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-06-17

**마지막 업데이트**: 2026-12-21

© 2026 siasia86. Licensed under CC BY 4.0.
