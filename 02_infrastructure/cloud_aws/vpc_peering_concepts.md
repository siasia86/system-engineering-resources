# VPC Peering 개념

AWS VPC Peering이 무엇이고 어떻게 동작하는지, 어떤 제한이 있고 다른 연결 방식과 어떻게 다른지를 개념 중심으로 정리합니다. 실제 생성·수락·경로·보안 그룹 설정 절차는 다루지 않습니다. 다른 계정 VPC와 연결하는 단계별 절차는 [계정 간 VPC 피어링 가이드](vpc_peering_cross_account_guide.md)에, 같은 계정에서 리전이 다른 VPC를 연결하는 절차는 [Inter-Region VPC Peering 가이드](vpc_peering_inter_region_guide.md)에 있습니다.

## 목차

| 섹션                                                                                           |
|------------------------------------------------------------------------------------------------|
| [1. 개요](#1-개요) / [2. 연결 유형](#2-연결-유형) / [3. 수명 주기와 상태](#3-수명-주기와-상태) |
| [4. 제한 사항](#4-제한-사항) / [5. 라우팅](#5-라우팅) / [6. DNS 해석 옵션](#6-dns-해석-옵션)   |
| [7. 보안 고려 사항](#7-보안-고려-사항) / [8. 할당량](#8-할당량) / [9. 비용](#9-비용)           |
| [10. 다른 연결 방식과 비교](#10-다른-연결-방식과-비교) / [11. 확인 범위](#11-확인-범위)        |

---

## 1. 개요

VPC Peering 연결은 두 VPC 사이의 네트워크 연결입니다. 연결된 두 VPC의 리소스는 사설 IPv4 주소나 IPv6 주소로 서로 통신하며, 같은 네트워크 안에 있는 것처럼 동작합니다.

```
VPC-A 10.0.0.0/16                         VPC-B 10.1.0.0/16
┌────────────────────┐                    ┌────────────────────┐
│ EC2 10.0.1.10      │   pcx-xxxxxxxxxx   │ EC2 10.1.1.10      │
│                    │<==================>│                    │
│ RTB: 10.1.0.0/16   │  private IP only   │ RTB: 10.0.0.0/16   │
│      -> pcx        │  AWS network       │      -> pcx        │
└────────────────────┘                    └────────────────────┘
```

**원문 인용과 풀이**

> "A VPC peering connection is a one to one relationship between two VPCs."
> — [How VPC peering connections work](https://docs.aws.amazon.com/vpc/latest/peering/vpc-peering-basics.html)

피어링 연결 하나는 정확히 두 VPC를 잇습니다. 한 VPC가 여러 VPC와 피어링할 수는 있지만, 각 연결은 별개의 1:1 관계입니다.

> "it is neither a gateway nor a VPN connection"
> — [What is VPC peering?](https://docs.aws.amazon.com/vpc/latest/peering/what-is-vpc-peering.html) (일부 발췌)

AWS는 VPC의 기존 인프라로 피어링을 만들며 별도 물리 장비에 의존하지 않습니다. 사용자가 관리할 게이트웨이나 VPN 터널, 중계 인스턴스가 없습니다.

> "There is no single point of failure for communication or a bandwidth bottleneck."
> — [What is VPC peering?](https://docs.aws.amazon.com/vpc/latest/peering/what-is-vpc-peering.html)

공식 문서는 피어링 연결에 단일 장애 지점과 대역폭 병목이 없다고 설명합니다. 이 문장은 연결 자체에 대한 설명입니다. 인스턴스 유형별 네트워크 성능 한도까지 없어진다는 뜻으로 읽지 않습니다(해석, [11. 확인 범위](#11-확인-범위)).

| 특징      | 내용                                                        |
|-----------|-------------------------------------------------------------|
| 주소      | 사설 IPv4 또는 IPv6로 통신                                  |
| 경로      | AWS 네트워크 안. 리전 간 트래픽도 공용 인터넷을 지나지 않음 |
| 중계 장비 | 없음(게이트웨이·VPN·별도 하드웨어 아님)                     |
| 방향      | 양방향. 경로와 보안 그룹이 허용하는 범위에서 통신           |
| 설정 책임 | 경로·보안 그룹·DNS 옵션은 각 VPC 소유자가 자기 쪽만 설정    |

[⬆ 목차로 돌아가기](#목차)

---

## 2. 연결 유형

피어링은 계정과 리전 조합에 따라 세 가지로 나눌 수 있습니다. 동작 원리는 같고, 누가 수락하는지와 일부 기능 지원이 다릅니다.

| 유형                 | 수락                      | 상대 보안 그룹 참조    | MTU(점보 프레임) |
|----------------------|---------------------------|------------------------|------------------|
| 같은 계정, 같은 리전 | 같은 계정이 요청·수락     | 가능(`sg-...`)         | 9001바이트       |
| 다른 계정, 같은 리전 | 상대 계정이 수락          | 가능(`계정 ID/sg-...`) | 9001바이트       |
| 리전 간(계정 무관)   | 수락 측 VPC 리전에서 수락 | 불가, CIDR 사용        | 8500바이트       |

> "All inter-Region traffic is encrypted before leaving AWS facilities"
> — [What is VPC peering?](https://docs.aws.amazon.com/vpc/latest/peering/what-is-vpc-peering.html) (일부 발췌)

리전 간 피어링 트래픽은 AWS 시설을 나가기 전에 암호화되고 AWS 글로벌 백본 안에 머문다고 공식 문서가 설명합니다. 리전 간 연결에서 사설 DNS 이름을 사설 IP로 풀려면 VPC CIDR이 RFC 1918 대역이어도 DNS 해석 옵션이 필요합니다([6. DNS 해석 옵션](#6-dns-해석-옵션)).

- 다른 계정 연결의 계정별 역할·IAM 조건은 [계정 간 VPC 피어링 가이드](vpc_peering_cross_account_guide.md)에서 다룹니다.
- 공유 VPC에서는 VPC 소유자만 피어링 연결을 조회·생성·수락·거절·수정·삭제할 수 있고 참여 계정은 할 수 없습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 3. 수명 주기와 상태

피어링 연결은 요청 측이 요청하고 수락 측이 수락해야 활성화됩니다. 수명이 끝난 연결도 일정 기간 콘솔·API에 보입니다.

```
initiating-request --> failed
        |
        v
pending-acceptance --> expired  (no action for 7 days)
        |          --> rejected (accepter rejects)
        |          --> deleted  (requester deletes)
        v
provisioning --> active --> deleting (inter-Region only) --> deleted
```

| 상태                 | 뜻                      | 표시 기간                                   |
|----------------------|-------------------------|---------------------------------------------|
| `initiating-request` | 요청 생성 중            | 다음 상태로 넘어감                          |
| `failed`             | 요청 실패(CIDR 겹침 등) | 요청 측 2시간                               |
| `pending-acceptance` | 수락 대기               | 7일 뒤 `expired`                            |
| `expired`            | 수락 없이 만료          | 양쪽 2일                                    |
| `rejected`           | 수락 측이 거절          | 요청 측 2일, 수락 측 2시간(같은 계정 2시간) |
| `provisioning`       | 수락됨, 곧 `active`     | 다음 상태로 넘어감                          |
| `active`             | 연결됨                  | 삭제 전까지                                 |
| `deleting`           | 리전 간 연결 삭제 중    | 다음 상태로 넘어감                          |
| `deleted`            | 삭제됨                  | 삭제한 쪽 2시간, 상대 2일(같은 계정 2시간)  |

**원문 인용과 풀이**

> "If no action is taken on the request, it expires after 7 days."
> — [How VPC peering connections work](https://docs.aws.amazon.com/vpc/latest/peering/vpc-peering-basics.html)

수락 대기 요청은 7일 뒤 만료되고, 만료된 요청은 어느 쪽도 처리할 수 없어 다시 요청해야 합니다. 할당량 표에서도 이 값(1주, 168시간)은 조정할 수 없습니다.

- `failed` 상태는 수락·거절·삭제할 수 없습니다.
- `pending-acceptance`에서는 요청 측이 삭제하고 수락 측이 수락·거절합니다.
- `active`에서는 양쪽 소유자 누구나 삭제할 수 있고 거절은 할 수 없습니다.
- 🔵 VPC가 있는 리전에 사건이 생겨 트래픽이 흐르지 않아도 상태는 `active`로 남습니다. 상태만으로 통신 가능 여부를 판정하지 않습니다.

상태는 다음처럼 조회합니다.

```bash
aws ec2 describe-vpc-peering-connections \
  --vpc-peering-connection-ids pcx-xxxxxxxxxxxxxxxxx \
  --query 'VpcPeeringConnections[].{Status:Status.Code,Expire:ExpirationTime}'
```

[⬆ 목차로 돌아가기](#목차)

---

## 4. 제한 사항

| 구분            | 제한                                                     |
|-----------------|----------------------------------------------------------|
| CIDR 겹침       | IPv4·IPv6 CIDR이 같거나 겹치면 연결 불가(보조 CIDR 포함) |
| 전이 피어링     | 지원 안 함. 직접 연결된 VPC끼리만 통신                   |
| 경계 간 라우팅  | 상대 VPC의 게이트웨이·사설 연결을 빌려 쓸 수 없음        |
| 연결 수         | 두 VPC 사이에 동시에 하나의 피어링 연결만 가능           |
| 상대 Amazon DNS | 상대 VPC의 Amazon DNS 서버에 접속·질의 불가              |
| 태그            | 만든 계정·리전에만 적용                                  |
| Unicast RPF     | 지원 안 함(응답 경로를 원래 출발지로 되돌리지 않음)      |
| MTU             | 같은 리전 9001바이트, 리전 간 8500바이트                 |
| 보안 그룹 참조  | 같은 리전만 가능                                         |

### CIDR 겹침

> "You cannot create a VPC peering connection between VPCs that have matching or overlapping"
> — [How VPC peering connections work](https://docs.aws.amazon.com/vpc/latest/peering/vpc-peering-basics.html) (일부 발췌)

IPv4 CIDR이 여러 개인 VPC는 그중 하나만 겹쳐도 연결할 수 없습니다. 겹치지 않는 CIDR이나 IPv6만 쓰려는 경우도 마찬가지입니다. 나중에 피어링할 가능성이 있는 VPC는 처음부터 겹치지 않는 대역으로 설계합니다.

### 전이 피어링

> "VPC peering does not support transitive peering relationships."
> — [How VPC peering connections work](https://docs.aws.amazon.com/vpc/latest/peering/vpc-peering-basics.html)

A-B, A-C가 연결되어 있어도 B는 A를 거쳐 C로 갈 수 없습니다. B와 C가 통신하려면 B-C 연결을 따로 만듭니다.

```
Not allowed (transitive)              Allowed (direct peering)

VPC-B <--pcx--> VPC-A <--pcx--> VPC-C     VPC-B <--pcx--> VPC-C

B -> A -> C : dropped                     B -> C : routed over B-C pcx
```

### 경계 간 라우팅

상대 VPC에 있는 다음 연결을 내 VPC에서 빌려 쓸 수 없습니다. 각 VPC가 자기 연결을 따로 둡니다.

| 상대 VPC에 있는 것    | 내 VPC에서 안 되는 일       |
|-----------------------|-----------------------------|
| 인터넷 게이트웨이     | 그 게이트웨이로 인터넷 접속 |
| NAT 장치              | 그 NAT로 인터넷 접속        |
| Site-to-Site VPN      | 그 VPN으로 사내망 접속      |
| Direct Connect        | 그 연결로 사내망 접속       |
| S3용 Gateway Endpoint | 그 엔드포인트로 S3 접속     |

이 제한 때문에 피어링만 쓰는 구성에서는 온프레미스 연결(VPN·Direct Connect)도 VPC마다 따로 만들어야 한다고 AWS 백서가 설명합니다.

### IPv6

IPv6로 통신하려면 양쪽 VPC에 IPv6 CIDR을 연결하고, 인스턴스를 IPv6 통신용으로 설정하고, 상대 VPC IPv6 대역을 피어링 연결로 보내는 경로를 넣습니다. 공식 문서는 리전이 다른 리소스 사이에서도 리전 간 피어링 연결에 IPv6 경로를 넣어 통신할 수 있다고 설명합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 5. 라우팅

수락해도 경로는 자동으로 생기지 않습니다. 각 VPC 소유자가 통신할 서브넷에 연결된 라우팅 테이블에 상대 VPC 대역을 피어링 연결(`pcx-...`)로 보내는 경로를 넣습니다. 한쪽만 넣으면 응답이 돌아오지 않습니다.

| VPC   | Destination   | Target    |
|-------|---------------|-----------|
| VPC-A | `10.0.0.0/16` | local     |
| VPC-A | `10.1.0.0/16` | `pcx-...` |
| VPC-B | `10.1.0.0/16` | local     |
| VPC-B | `10.0.0.0/16` | `pcx-...` |

### 일부 대역만 라우팅

Destination에는 상대 VPC CIDR 전체, 그 일부 대역, 단일 IP(`/32`)를 넣을 수 있습니다. 이렇게 하면 상대 VPC의 특정 서브넷이나 인스턴스로만 피어링 트래픽을 보낼 수 있습니다.

### 가장 긴 접두사 일치

> "the route table uses longest prefix match to prioritize the routes"
> — [VPC peering configurations with specific routes](https://docs.aws.amazon.com/vpc/latest/peering/peering-configurations-partial-access.html) (일부 발췌)

라우팅 테이블은 목적지와 가장 길게 일치하는 경로를 고릅니다. 중앙 VPC가 CIDR이 같은 두 VPC와 피어링한 경우, 특정 서브넷이나 IP에 더 구체적인 경로를 넣어 트래픽을 원하는 연결로 보냅니다. AWS는 피어링에서 Unicast RPF를 지원하지 않으므로, 이런 구성에서는 응답 트래픽이 엉뚱한 VPC로 가지 않도록 경로를 직접 설계해야 합니다.

### 대기 중 연결로 향하는 경로

> "the route has a state of `blackhole`"
> — [Update your route tables for a VPC peering connection](https://docs.aws.amazon.com/vpc/latest/peering/vpc-peering-routing.html) (일부 발췌)

`pending-acceptance` 상태 연결로도 경로를 넣을 수 있지만 경로 상태가 `blackhole`이고 연결이 `active`가 될 때까지 효과가 없습니다. 연결을 삭제한 뒤 남은 경로도 쓸모가 없으므로 각 소유자가 지웁니다.

- 라우팅 테이블당 경로 수에는 할당량이 있습니다([8. 할당량](#8-할당량)). 피어링이 많으면 서브넷별 라우팅 테이블로 나눕니다.
- 기존 라우팅 테이블에 경로를 넣는 명령은 [기존 라우팅 테이블에 Peering 경로 추가](vpc_peering_inter_region_guide.md#기존-라우팅-테이블에-peering-경로-추가)를 따릅니다.

[⬆ 목차로 돌아가기](#목차)

---

## 6. DNS 해석 옵션

기본값에서는 상대 EC2 인스턴스의 공용 IPv4 DNS 이름이 공인 IPv4 주소로 풀립니다. 피어링 연결의 DNS 해석 옵션을 켜면 피어링 너머에서 질의할 때 같은 이름이 사설 IPv4 주소로 풀립니다.

| 조건      | 내용                                                                                                                                                                                                       |
|-----------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| VPC 속성  | 양쪽 VPC 모두 DNS hostnames와 DNS resolution을 켬                                                                                                                                                          |
| 연결 상태 | `active`일 때만 설정(연결을 만들 때는 켤 수 없음)                                                                                                                                                          |
| 설정 주체 | 요청 측 옵션은 요청 측 소유자, 수락 측 옵션은 수락 측 소유자                                                                                                                                               |
| 같은 계정 | 양쪽 옵션을 한 번에 켤 수 있음(공식 문서, 같은 리전·리전 간 모두). 다만 CLI 참조는 리전 간 연결의 옵션을 각 리전에서 바꾸라고 적고, 한국어 콘솔(2026-12-16)도 리전마다 자기 쪽 옵션만 보여 리전별로 저장함 |

> "The owner of the requester VPC must modify the requester VPC peering options"
> — [Enable DNS resolution for a VPC peering connection](https://docs.aws.amazon.com/vpc/latest/peering/vpc-peering-dns.html) (일부 발췌)

다른 계정 연결에서는 각 계정이 자기 쪽 옵션만 바꿀 수 있습니다. 한쪽만 켜면 한 방향의 이름 해석만 바뀝니다.

언제 이 옵션이 필요한지는 다음과 같습니다.

| 경우                            | 사설 DNS 이름 해석 | 공용 DNS 이름을 사설 IP로 |
|---------------------------------|--------------------|---------------------------|
| 같은 리전, CIDR이 RFC 1918 대역 | 옵션 없이 가능     | 옵션 필요                 |
| 같은 리전, CIDR이 RFC 1918 밖   | 옵션 필요          | 옵션 필요                 |
| 리전 간                         | 옵션 필요          | 옵션 필요                 |

- 이 옵션으로도 상대 VPC의 Amazon DNS 서버에 직접 질의할 수는 없습니다.
- Route 53 private hosted zone을 상대 VPC에 연결하는 일은 이 옵션과 별개입니다.

[⬆ 목차로 돌아가기](#목차)

---

## 7. 보안 고려 사항

피어링은 두 VPC 사이에 사설 IP 경로를 여는 것입니다. 경로가 열려도 실제로 허용되는 트래픽은 보안 그룹과 네트워크 ACL이 정합니다.

| 항목         | 권장 방향                                                                                 |
|--------------|-------------------------------------------------------------------------------------------|
| 경로 범위    | 필요한 서브넷·IP만 라우팅(CIDR 전체를 꼭 열 필요 없음)                                    |
| 보안 그룹    | 필요한 포트만 허용, 같은 리전은 상대 보안 그룹 참조. 아웃바운드를 좁혔다면 상대 쪽도 허용 |
| 네트워크 ACL | 기본값에서 바꿨다면 양쪽 서브넷 인바운드·아웃바운드 모두 확인                             |
| 수락 판단    | 모르는 계정·VPC의 요청은 수락하지 않음                                                    |
| 삭제 권한    | `active` 연결은 양쪽 누구나 삭제 가능하므로 IAM으로 범위를 좁힘                           |
| 삭제 뒤 정리 | 남은 경로와 stale 보안 그룹 규칙을 각자 삭제                                              |

### 상대 보안 그룹 참조

> "can't reference the security group of a peer VPC that's in a different Region"
> — [Update your security groups to reference peer security groups](https://docs.aws.amazon.com/vpc/latest/peering/vpc-peering-security-groups.html) (일부 발췌)

같은 리전이면 상대 VPC의 보안 그룹을 규칙의 소스·대상으로 쓸 수 있습니다. 다른 계정이면 `111122223333/sg-xxxxxxxxxxxxxxxxx`처럼 계정 ID를 붙입니다. 참조하려면 연결이 `active`여야 하고, 상대 계정 보안 그룹은 콘솔 목록에 나오지 않아 직접 입력합니다. 리전이 다르면 상대 VPC CIDR을 씁니다.

### stale 보안 그룹 규칙

> "When a security group rule becomes stale, it's not automatically removed"
> — [Update your security groups to reference peer security groups](https://docs.aws.amazon.com/vpc/latest/peering/vpc-peering-security-groups.html) (일부 발췌)

피어링 연결이 삭제되거나 상대가 참조된 보안 그룹을 지우면 그 규칙은 stale이 됩니다. 자동으로 지워지지 않으므로 직접 정리합니다. 같은 두 VPC로 피어링을 다시 만들면 연결 삭제로 stale이 된 규칙은 stale 표시가 풀립니다.

```bash
aws ec2 describe-stale-security-groups --vpc-id vpc-aaaaaaaaaaaaaaaaa
```

내 보안 그룹을 상대 VPC가 참조하는지는 `aws ec2 describe-security-group-references`로 확인합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 8. 할당량

| 할당량                               | 기본값       | 조정               |
|--------------------------------------|--------------|--------------------|
| VPC당 활성 피어링 연결               | 50           | 가능(최대 125)     |
| 수락 대기 중인 피어링 요청           | 25           | 가능               |
| 수락하지 않은 요청의 만료 시간       | 1주(168시간) | 불가               |
| 라우팅 테이블당 경로(전파 경로 제외) | 500          | 가능(최대 1,000)   |
| 피어링 포함 Network Address Usage    | 128,000      | 가능(최대 512,000) |

활성 피어링은 VPC당 기본 50개, 요청하면 최대 125개까지 늘릴 수 있습니다. 최대값이 125이므로 한 VPC를 중심으로 피어링만으로 연결할 수 있는 VPC 수에는 상한이 있습니다.

- 라우팅 테이블 경로 할당량은 IPv4와 IPv6에 따로 적용됩니다. 1,000까지 늘리면 네트워크 성능에 영향이 있을 수 있다고 공식 문서가 적고 있습니다.
- Peered Network Address Usage는 한 VPC와 같은 리전에서 피어링된 VPC들의 주소 사용 단위 합계입니다. 리전 간 피어링 VPC는 이 합계에 들어가지 않습니다.
- 할당량은 바뀔 수 있으므로 Service Quotas 콘솔에서 현재 값을 확인합니다(조회일 2026-12-15).

[⬆ 목차로 돌아가기](#목차)

---

## 9. 비용

| 항목                 | 요금                                  |
|----------------------|---------------------------------------|
| 피어링 연결 생성     | 없음                                  |
| 같은 AZ 안 전송      | 무료(계정이 달라도)                   |
| 같은 리전 AZ 간 전송 | GB당 $0.01, 들어오고 나가는 방향 모두 |
| 리전 간 전송         | EC2 리전 간 데이터 전송 요금          |
| Multipath Resilience | 리전 간 보낸 데이터에 GB당 추가 요금  |

**원문 인용과 풀이**

> "There is no charge to create a VPC peering connection."
> — [What is VPC peering?](https://docs.aws.amazon.com/vpc/latest/peering/what-is-vpc-peering.html)

연결을 만드는 요금은 없고, 데이터 전송에 요금이 붙습니다. Transit Gateway·PrivateLink처럼 연결 시간당 요금이나 GB당 데이터 처리 요금 항목은 VPC 요금표의 피어링 항목에서 찾지 못했습니다.

> "stays within an Availability Zone is free, even if it's between different accounts"
> — [What is VPC peering?](https://docs.aws.amazon.com/vpc/latest/peering/what-is-vpc-peering.html) (일부 발췌)

같은 AZ인지는 AZ 이름이 아니라 AZ ID로 비교합니다. AWS는 물리 AZ를 계정마다 무작위로 AZ 이름에 대응시키므로 두 계정의 `us-east-1a`가 다른 곳일 수 있습니다. AZ ID(예: `use1-az1`)는 모든 계정에서 같은 물리 위치를 가리킵니다.

> "crosses an Availability Zone within the same AWS Region is charged at $0.01/GB"
> — [Amazon VPC pricing](https://aws.amazon.com/vpc/pricing/) (일부 발췌)

같은 리전에서 AZ를 넘는 피어링 트래픽은 GB당 $0.01이며 요금표는 들어오는 방향과 나가는 방향 모두에 이 요금을 둡니다. 리전 간 단가는 EC2 On-Demand 요금표의 데이터 전송 항목에 있고 리전 조합마다 다릅니다.

- 단가는 리전과 시점에 따라 바뀌므로 공식 요금표에서 확인합니다(조회일 2026-12-15).
- 어느 계정이 전송 요금을 내는지는 공식 문서에서 확인하지 못했습니다([11. 확인 범위](#11-확인-범위)).

[⬆ 목차로 돌아가기](#목차)

---

## 10. 다른 연결 방식과 비교

### 연결 수가 늘어날 때

피어링은 1:1이고 전이되지 않으므로, 모든 VPC가 서로 통신하려면 모든 쌍을 직접 연결하는 full mesh가 필요합니다. 연결 수는 `n(n-1)/2`로 늘어납니다. 허브 방식(Transit Gateway)은 VPC마다 연결 하나만 둡니다.

```
Full mesh (peering), n = 4          Hub and spoke (Transit Gateway), n = 4

  VPC-1 ------- VPC-2                  VPC-1       VPC-2
    | \       / |                          \       /
    |   \   /   |                           \     /
    |     X     |                            [TGW]
    |   /   \   |                           /     \
    | /       \ |                          /       \
  VPC-3 ------- VPC-4                  VPC-3       VPC-4

  connections = n(n-1)/2 = 6           attachments = n = 4
```

| VPC 수(n) | full mesh 피어링 연결 수 | VPC당 피어링 수(n-1) |
|-----------|--------------------------|----------------------|
| 3         | 3                        | 2                    |
| 5         | 10                       | 4                    |
| 10        | 45                       | 9                    |
| 51        | 1,275                    | 50(기본 할당량)      |
| 100       | 4,950                    | 99                   |
| 126       | 7,875                    | 125(최대 할당량)     |

> "the number of VPCs to be connected is less than 10"
> — [VPC peering](https://docs.aws.amazon.com/whitepapers/latest/building-scalable-secure-multi-vpc-network-infrastructure/vpc-peering.html) (일부 발췌)

AWS 백서는 연결할 VPC가 10개 미만이고 각 연결을 따로 관리할 수 있을 때 피어링을 권합니다. 100개 VPC를 full mesh로 묶으면 4,950개 연결이 필요하다는 예도 같은 백서에 있습니다. 위 표의 51·126은 기본·최대 할당량에서 계산한 full mesh 상한입니다.

> "VPC peering offers the lowest overall cost and highest aggregate performance"
> — [VPC peering](https://docs.aws.amazon.com/whitepapers/latest/building-scalable-secure-multi-vpc-network-infrastructure/vpc-peering.html) (일부 발췌)

같은 백서는 VPC 간 연결 방식 중 피어링이 전체 비용이 가장 낮고 총 성능이 가장 높다고 설명합니다. 대신 연결 수가 늘면 관리가 어려워집니다.

### 방식별 비교

| 방식             | 연결 모양                   | 다른 VPC 경유     | 과금 구조                        | 고를 때                        |
|------------------|-----------------------------|-------------------|----------------------------------|--------------------------------|
| VPC Peering      | VPC 1:1                     | 안 됨             | 전송량(같은 AZ 무료)             | VPC 수 적음, 대량 전송         |
| Transit Gateway  | 리전 허브·스포크            | 됨(라우팅 테이블) | 연결 시간 + GB당 처리            | VPC 많음, 온프레미스 연결 통합 |
| PrivateLink      | 소비자 -> 서비스 단방향     | 해당 없음         | 엔드포인트 AZ별 시간 + GB당 처리 | 특정 서비스만 공개, CIDR 겹침  |
| VPC Lattice      | 서비스 네트워크             | 해당 없음         | 서비스 시간·전송량·요청 수       | 서비스 단위 연결과 인증 정책   |
| Cloud WAN        | 정책 기반 전역 core network | 같은 세그먼트 안  | 연결 시간 + 데이터 처리          | 여러 리전·지점을 정책으로 관리 |
| Site-to-Site VPN | VPC - 원격 네트워크         | 해당 없음         | 연결 시간 + 전송량               | 온프레미스·원격 사이트 연결    |

**원문 인용과 풀이**

> "the consumer and service provider VPCs can have overlapping IP address ranges"
> — [AWS PrivateLink](https://docs.aws.amazon.com/whitepapers/latest/building-scalable-secure-multi-vpc-network-infrastructure/aws-privatelink.html) (일부 발췌)

PrivateLink는 소비자 VPC에 만든 네트워크 인터페이스로 서비스에 접근하므로 두 VPC의 CIDR이 겹쳐도 됩니다. 연결은 소비자 쪽에서만 시작할 수 있습니다. 피어링·Transit Gateway는 VPC 사이에 3계층 IP 연결을 만들 때 씁니다.

> "an MTU size mismatch between VPC peering and the transit gateway"
> — [AWS Transit Gateway Quotas](https://docs.aws.amazon.com/vpc/latest/tgw/transit-gateway-quotas.html) (일부 발췌)

Transit Gateway의 VPC 간 MTU는 8500바이트로, 같은 리전 피어링(9001바이트)보다 작습니다. 피어링에서 Transit Gateway로 옮길 때는 크기 차이로 점보 패킷이 버려지지 않도록 양쪽 VPC를 함께 바꿉니다.

- Transit Gateway는 리전 자원이고, 기본 할당량은 게이트웨이당 연결 5,000개입니다. VPC 연결은 AZ별로 방향마다 최대 100Gbps입니다.
- VPC Lattice는 공식 문서가 겹치는 CIDR을 지원한다고 적고, AZ 간 데이터 전송 요금이 없다고 설명합니다.
- Cloud WAN은 같은 세그먼트 안의 연결끼리만 기본으로 통신하고, 세그먼트 간 공유는 정책으로 정합니다.
- 실제 구성에서는 이 방식들을 섞어 씁니다. 예를 들어 API형 서비스는 PrivateLink, 대량 전송이 필요한 소수 VPC는 피어링, 나머지는 Transit Gateway로 묶습니다.
- 다른 방식의 단가는 각 요금 페이지에서 확인합니다. 이 문서는 과금 구조만 비교했습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 11. 확인 범위

아래 내용을 AWS 공식 문서·요금표·백서와 대조했습니다(2026-12-15). 명령은 실제 계정에서 실행해 보지 않았습니다.

| 내용                                                    | 확인 결과                                     |
|---------------------------------------------------------|-----------------------------------------------|
| 1:1 연결, 게이트웨이·VPN 아님, 병목·단일 장애 지점 없음 | 공식 문서 원문 확인                           |
| "병목 없음"이 인스턴스 성능 한도까지 없앤다는 뜻인지    | 미확인(관련 공식 문장 없음, 해석으로만 적음)  |
| 리전 간 트래픽 암호화, 백본 경유                        | 공식 문서 원문 확인                           |
| 상태 9가지, 7일 만료, 표시 기간                         | 공식 문서 원문 확인                           |
| CIDR 겹침·전이·경계 간 라우팅·Unicast RPF 제한          | 공식 문서 원문 확인                           |
| MTU(같은 리전 9001, 리전 간 8500, TGW 8500)             | 공식 문서 원문 확인                           |
| 일부 대역 라우팅, 가장 긴 접두사 일치, `blackhole`      | 공식 문서 원문 확인                           |
| DNS 옵션 조건과 설정 주체                               | 공식 문서 원문 확인                           |
| 상대 보안 그룹 참조 같은 리전만, stale 규칙             | 공식 문서 원문 확인                           |
| 피어링 할당량(50·최대 125, 대기 25, 168시간)            | 공식 문서 원문 확인                           |
| 라우팅 테이블 경로 500·최대 1,000, Peered NAU           | 공식 문서 원문 확인                           |
| 생성 요금 없음, 같은 AZ 무료, AZ 간 GB당 $0.01          | 공식 문서·요금표 원문 확인                    |
| 같은 AZ 판단을 AZ ID로 함                               | AZ ID 문서 기준 해석, 요금표에 직접 문장 없음 |
| 리전 간 피어링 전송 단가                                | 미확인(EC2 요금표 위치만 확인)                |
| 데이터 전송 요금을 내는 계정                            | 미확인                                        |
| 피어링 연결 시간당 요금 없음                            | 미확인(요금표에 항목 없음만 확인)             |
| 10개 미만 권장, 4,950 예시, 비용·성능 우위 서술         | AWS 백서 원문 확인                            |
| TGW 연결 5,000개·100Gbps, 과금 구조                     | 공식 문서·요금표 확인                         |
| PrivateLink·Lattice·Cloud WAN·VPN 과금 구조와 특징      | 공식 문서·요금표 확인, 단가는 적지 않음       |
| TGW·Cloud WAN에서 CIDR 겹침 허용 여부                   | 미확인(비교표에 넣지 않음)                    |

🔵 옛 `invalid-peering-configurations.html` 주소는 조회 시 [How VPC peering connections work](https://docs.aws.amazon.com/vpc/latest/peering/vpc-peering-basics.html)의 내용으로 연결되었습니다. 제한 사항은 이 페이지 기준으로 적었습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- Amazon VPC Peering: [What is VPC peering?](https://docs.aws.amazon.com/vpc/latest/peering/what-is-vpc-peering.html) — ★★★☆☆
- Amazon VPC Peering: [How VPC peering connections work](https://docs.aws.amazon.com/vpc/latest/peering/vpc-peering-basics.html) — ★★★☆☆
- Amazon VPC Peering: [Update your route tables for a VPC peering connection](https://docs.aws.amazon.com/vpc/latest/peering/vpc-peering-routing.html) — ★★★☆☆
- Amazon VPC Peering: [VPC peering configurations with specific routes](https://docs.aws.amazon.com/vpc/latest/peering/peering-configurations-partial-access.html) — ★★★☆☆
- Amazon VPC Peering: [Update your security groups to reference peer security groups](https://docs.aws.amazon.com/vpc/latest/peering/vpc-peering-security-groups.html) — ★★★☆☆
- Amazon VPC Peering: [Enable DNS resolution for a VPC peering connection](https://docs.aws.amazon.com/vpc/latest/peering/vpc-peering-dns.html) — ★★★☆☆
- Amazon VPC Peering: [VPC peering connection quotas for an account](https://docs.aws.amazon.com/vpc/latest/peering/vpc-peering-connection-quotas.html) — ★★★☆☆
- Amazon VPC: [Amazon VPC quotas](https://docs.aws.amazon.com/vpc/latest/userguide/amazon-vpc-limits.html) — ★★★☆☆
- Amazon VPC: [Amazon VPC pricing](https://aws.amazon.com/vpc/pricing/) — ★★★☆☆
- AWS RAM: [Availability Zone IDs for your AWS resources](https://docs.aws.amazon.com/ram/latest/userguide/working-with-az-ids.html) — ★★★☆☆
- AWS 백서: [VPC peering](https://docs.aws.amazon.com/whitepapers/latest/building-scalable-secure-multi-vpc-network-infrastructure/vpc-peering.html) — ★★★☆☆
- AWS 백서: [AWS Transit Gateway](https://docs.aws.amazon.com/whitepapers/latest/building-scalable-secure-multi-vpc-network-infrastructure/transit-gateway.html) — ★★★☆☆
- AWS 백서: [AWS PrivateLink](https://docs.aws.amazon.com/whitepapers/latest/building-scalable-secure-multi-vpc-network-infrastructure/aws-privatelink.html) — ★★★☆☆
- Amazon VPC Transit Gateways: [AWS Transit Gateway Quotas](https://docs.aws.amazon.com/vpc/latest/tgw/transit-gateway-quotas.html) — ★★★☆☆
- AWS Transit Gateway: [AWS Transit Gateway pricing](https://aws.amazon.com/transit-gateway/pricing/) — ★★★☆☆
- AWS PrivateLink: [AWS PrivateLink pricing](https://aws.amazon.com/privatelink/pricing/) — ★★★☆☆
- Amazon VPC Lattice: [What is Amazon VPC Lattice?](https://docs.aws.amazon.com/vpc-lattice/latest/ug/what-is-vpc-lattice.html) — ★★★☆☆
- AWS Cloud WAN: [What is AWS Cloud WAN?](https://docs.aws.amazon.com/network-manager/latest/cloudwan/what-is-cloudwan.html) — ★★★☆☆
- AWS Site-to-Site VPN: [What is AWS Site-to-Site VPN?](https://docs.aws.amazon.com/vpn/latest/s2svpn/VPC_VPN.html) — ★★★☆☆
- [계정 간 VPC 피어링 가이드](vpc_peering_cross_account_guide.md) — 다른 계정 VPC 연결 단계별 절차
- [Inter-Region VPC Peering 가이드](vpc_peering_inter_region_guide.md) — 같은 계정 리전 간 연결 단계별 절차

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-12-15

**마지막 업데이트**: 2026-12-16

© 2026 siasia86. Licensed under CC BY 4.0.
