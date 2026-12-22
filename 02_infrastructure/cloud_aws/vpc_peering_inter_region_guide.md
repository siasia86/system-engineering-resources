# Inter-Region VPC Peering 가이드

같은 AWS 계정 내 서로 다른 리전의 VPC를 연결하는 방법입니다.

다른 계정의 VPC와 연결하는 절차(요청·수락을 계정별로 나눔)는 [계정 간 VPC 피어링 가이드](vpc_peering_cross_account_guide.md)를 따릅니다.

개념(상태, 제한 사항, 할당량, 다른 연결 방식과 비교)은 [VPC Peering 개념](vpc_peering_concepts.md)에 정리했습니다.

## 목차

| 섹션                                                                                                |
|-----------------------------------------------------------------------------------------------------|
| [사전 조건](#1-사전-조건) / [구성도](#2-구성도) / [웹 콘솔 방법](#웹-콘솔-방법)                     |
| [CLI 방법](#cli-방법) / [통신 확인](#통신-확인) / [체크리스트](#체크리스트) / [주의사항](#주의사항) |
| [기존 라우팅 테이블에 Peering 경로 추가](#기존-라우팅-테이블에-peering-경로-추가) / [삭제](#삭제)   |


---

## 1. 사전 조건

| 항목     | 조건                                                                        |
|----------|-----------------------------------------------------------------------------|
| VPC CIDR | 양쪽 VPC의 CIDR이 겹치지 않아야 함                                          |
| 리전     | 양쪽 리전 모두 VPC Peering 지원 리전                                        |
| 계정     | 같은 계정(다른 계정은 [계정 간 가이드](vpc_peering_cross_account_guide.md)) |

[⬆ 목차로 돌아가기](#목차)

---

## 2. 구성도

```
┌──────────────────────────────┐              ┌──────────────────────────────┐
│ us-east-1 (Virginia)         │ VPC Peering  │ ap-northeast-2 (Seoul)       │
│                              │ (pcx-xxxxxx) │                              │
│ VPC: 10.0.0.0/16             │<============>│ VPC: 10.1.0.0/16             │
│ ┌──────────────────────────┐ │              │ ┌──────────────────────────┐ │
│ │ Subnet: 10.0.1.0/24      │ │              │ │ Subnet: 10.1.1.0/24      │ │
│ │ EC2: 10.0.1.10           │ │              │ │ EC2: 10.1.1.10           │ │
│ └──────────────────────────┘ │              │ └──────────────────────────┘ │
└──────────────────────────────┘              └──────────────────────────────┘
Routing:
  Virginia RTB: 10.1.0.0/16 -> pcx-xxxxxxxxx
  Seoul RTB:    10.0.0.0/16 -> pcx-xxxxxxxxx
```

[⬆ 목차로 돌아가기](#목차)

---

## 웹 콘솔 방법

화면 예시: 한국어 콘솔 화면입니다. 빨간 테두리는 누르거나 확인할 항목이고, 계정 ID·리소스 이름·ID는 자리표시자로 가렸습니다. 콘솔 화면은 바뀔 수 있습니다(캡처일 2026-12-16).

### Step 1: Peering 연결 생성 (요청 측 리전)

1. 콘솔 오른쪽 위에서 **미국 (버지니아 북부)** 리전 선택
2. **VPC** → **Peering connections**(피어링 연결) → **Create peering connection**(피어링 연결 생성)
3. 설정 입력:

| 항목                            | 값                                               |
|---------------------------------|--------------------------------------------------|
| **Name**(이름) 또는 태그 `Name` | `virginia-to-seoul`                              |
| **VPC ID (Requester)**(요청자)  | 버지니아 VPC 선택                                |
| **Account**(계정)               | **My account**(현재 계정)                        |
| **Region**(리전)                | **Another Region**(다른 리전) → `ap-northeast-2` |
| **VPC ID (Accepter)**(수락자)   | 서울 VPC ID 직접 입력                            |

4. **Create peering connection**(피어링 연결 생성) 클릭

→ **3·4단계** 설정 입력과 생성 단추

- **리전**에서 **다른 리전**을 고르면 리전 선택칸이 나타납니다. 수락자 VPC는 목록에서 고르지 않고 ID를 직접 입력합니다.
- 요청자 VPC 아래 표에서 CIDR을 확인합니다. 서울 VPC CIDR과 겹치면 안 됩니다.

![다른 리전, 서울 리전 선택칸, 수락자 VPC ID, 이름 태그, 피어링 연결 생성 단추에 빨간 테두리](../../98_image/vpc-peering-inter-region-guide/peering_create_other_region.png)

### Step 2: Peering 수락 (수락 측 리전)

1. 콘솔 오른쪽 위에서 **아시아 태평양 (서울)** 리전으로 전환
2. **VPC** → **Peering connections**(피어링 연결)
3. 상태가 `Pending acceptance`(수락 대기 중)인 연결 선택
4. **Actions**(작업) → **Accept request**(요청 수락) → 확인 창에서 **Accept request**(요청 수락)
5. 상태가 `Active`(활성)로 바뀌는지 확인

→ **3·4단계** 수락 대기 중인 연결과 **작업** 메뉴

- 요청을 만든 버지니아 콘솔에서는 수락할 수 없습니다. 수락 측 리전(서울)으로 바꿔야 목록에 **수락 대기 중** 연결이 보입니다.
- 이 상태에서는 **DNS 설정 편집**이 비활성입니다. 요청은 만든 뒤 7일 안에 수락하거나 거절해야 하며, 화면 아래 안내에 만료 시각이 나옵니다.

![수락 대기 중 상태와 작업 메뉴의 요청 수락에 빨간 테두리](../../98_image/vpc-peering-inter-region-guide/peering_pending_accept_menu.png)

---

→ **4단계** **VPC 피어링 연결 요청 수락** 창

- 요청자·수락자 VPC, 요청자 CIDR, 양쪽 리전을 확인하고 **요청 수락**을 누릅니다. 그림의 CIDR(`10.50.0.0/16`, 수락 측 기본 VPC `172.31.0.0/16`)은 화면 예시이며, 이 문서의 구성도 예(`10.0.0.0/16`·`10.1.0.0/16`)와 다릅니다. 수락자 CIDR은 수락하기 전이라 비어 있습니다.

![요청 수락 확인 창의 요청 수락 단추에 빨간 테두리](../../98_image/vpc-peering-inter-region-guide/peering_accept_dialog.png)

---

→ **5단계** 상태 **활성**

- 잠시 프로비저닝을 거쳐 **활성**이 되고 수락자 CIDR이 채워집니다. 위쪽 안내처럼 이제 양쪽 라우팅 테이블에 경로를 넣어야 통신합니다(Step 3).

![활성 상태와 지금 내 라우팅 테이블 수정 단추에 빨간 테두리](../../98_image/vpc-peering-inter-region-guide/peering_active.png)

### Step 3: 라우팅 테이블 추가 (양쪽 모두)

🔵 대부분은 VPC에 라우팅 테이블이 이미 있으므로 [Step 3-1](#step-3-1-기존-라우팅-테이블에-peering-경로만-추가)에서 경로만 추가합니다.

버지니아 측:

1. **VPC** → **Route tables**(라우팅 테이블) → 버지니아 VPC의 라우팅 테이블 선택
2. **Routes**(라우팅) 탭 → **Edit routes**(라우팅 편집) → **Add route**(라우팅 추가)

| Destination(대상) | Target(대상)                             |
|-------------------|------------------------------------------|
| `10.1.0.0/16`     | **Peering Connection**(피어링 연결) 선택 |

3. **Save changes**(변경 사항 저장)

서울 측:

1. 서울 리전으로 전환
2. **VPC** → **Route tables**(라우팅 테이블) → 서울 VPC의 라우팅 테이블 선택
3. **Routes**(라우팅) 탭 → **Edit routes**(라우팅 편집) → **Add route**(라우팅 추가)

| Destination(대상) | Target(대상)                             |
|-------------------|------------------------------------------|
| `10.0.0.0/16`     | **Peering Connection**(피어링 연결) 선택 |

4. **Save changes**(변경 사항 저장)

→ **3단계** 서울 측 **라우팅 편집**에서 새 경로 추가

- 왼쪽 **대상**에 상대 VPC CIDR `10.0.0.0/16`을 넣고, 오른쪽 **대상**(타깃) 종류에서 **피어링 연결**을 고릅니다.
- 그 아래 검색칸에 `pcx-`를 넣으면 수락된 연결이 나옵니다. 그 연결을 고른 뒤 **변경 사항 저장**을 누릅니다.

![새 경로의 대상 CIDR, 피어링 연결 대상 종류, pcx 검색칸, 변경 사항 저장 단추에 빨간 테두리](../../98_image/vpc-peering-inter-region-guide/route_add_peering_target.png)

### Step 3-1: 기존 라우팅 테이블에 Peering 경로만 추가

이미 라우팅 테이블이 존재하는 경우, 기존 경로를 건드리지 않고 Peering 경로만 추가합니다.

1. **VPC** → **Route tables**(라우팅 테이블) → 대상 라우팅 테이블 선택
2. **Routes**(라우팅) 탭에서 상대 VPC CIDR로 향하는 경로가 있는지 확인
3. 경로가 없으면: **Edit routes**(라우팅 편집) → **Add route**(라우팅 추가)

| Destination(대상) | Target(대상)                             |
|-------------------|------------------------------------------|
| `상대 VPC CIDR`   | **Peering Connection**(피어링 연결) 선택 |

4. 경로가 이미 있으면 (다른 Target으로 설정된 경우): 해당 경로의 Target을 Peering Connection으로 변경
   - 🟡 그 대역으로 VPN·Transit Gateway 등을 거쳐 가던 통신이 끊깁니다. 기존 Target이 무엇인지 먼저 확인합니다.
5. **Save changes**(변경 사항 저장)

🟡 서브넷별로 라우팅 테이블이 다를 수 있습니다. Peering 통신이 필요한 서브넷의 라우팅 테이블에만 추가합니다.

확인 방법:
1. **VPC** → **Subnets**(서브넷) → 대상 서브넷 선택
2. **Route table**(라우팅 테이블) 탭에서 연결된 라우팅 테이블 확인
3. 해당 라우팅 테이블에 Peering 경로가 있는지 확인

### Step 4: 보안 그룹 수정 (양쪽 모두)

1. **EC2** → **Security Groups**(보안 그룹) → 대상 보안 그룹 선택
2. **Inbound rules**(인바운드 규칙) 탭 → **Edit inbound rules**(인바운드 규칙 편집) → **Add rule**(규칙 추가)

| Type(유형)                   | Source(소스)    | 설명             |
|------------------------------|-----------------|------------------|
| **All traffic**(모든 트래픽) | `상대 VPC CIDR` | VPC Peering 허용 |

3. **Save rules**(규칙 저장)

→ **2단계** 서울 측 보안 그룹의 **인바운드 규칙 편집**

- **유형**은 **모든 트래픽**, **소스 유형**은 **사용자 지정**, **소스**에는 버지니아 VPC CIDR `10.0.0.0/16`을 넣습니다. 시험이 끝나면 필요한 포트만 남기도록 좁힙니다.

![모든 트래픽 유형, 소스 10.0.0.0/16, 설명, 규칙 저장 단추에 빨간 테두리](../../98_image/vpc-peering-inter-region-guide/sg_inbound_peer_cidr.png)

아웃바운드 규칙을 기본값(모든 트래픽 허용)에서 좁혔다면 **Outbound rules**(아웃바운드 규칙)에도 상대 VPC CIDR을 추가합니다. 아웃바운드 규칙이 없으면 경로와 인바운드가 맞아도 연결 시간 초과가 납니다.

### Step 5: DNS 해석 활성화 (선택)

사전 조건: 양쪽 VPC 모두 **DNS hostnames**(DNS 호스트 이름)와 **DNS resolution**(DNS 확인)이 켜져 있어야 하고, Peering 연결이 `active` 상태여야 합니다. 연결을 만들 때는 DNS 해석을 켤 수 없습니다([Enable DNS resolution for a VPC peering connection](https://docs.aws.amazon.com/vpc/latest/peering/vpc-peering-dns.html)).

🟡 기본 VPC가 아닌 VPC는 **DNS hostnames**(DNS 호스트 이름)가 꺼진 채로 만들어집니다. **VPC** → 대상 VPC → **Actions**(작업) → **Edit VPC settings**(VPC 설정 편집)에서 **Enable DNS hostnames**(DNS 호스트 이름 활성화)를 켭니다.

Peering 가이드는 같은 계정이면 양쪽 옵션을 한 번에 켤 수 있다고 적지만, CLI 참조는 리전 간 연결의 요청 측 옵션은 요청 측 리전에서, 수락 측 옵션은 수락 측 리전에서 바꿔야 한다고 적습니다([modify-vpc-peering-connection-options](https://docs.aws.amazon.com/cli/latest/reference/ec2/modify-vpc-peering-connection-options.html)). 한국어 콘솔(2026-12-16)도 리전 간 연결의 **DNS 설정 편집** 화면에 그 리전 쪽 옵션 하나만 보여 줍니다. 그래서 두 리전에서 각각 켭니다.

1. 서울 리전 → **VPC** → **Peering connections**(피어링 연결) → 해당 연결 선택 → **Actions**(작업) → **Edit DNS settings**(DNS 설정 편집)
2. **수락자 DNS 확인**의 체크 상자를 켜고 **Save changes**(변경 사항 저장)
3. 버지니아 리전으로 전환해 같은 메뉴를 열고, **요청자 DNS 확인**의 체크 상자를 켜고 **Save changes**(변경 사항 저장)

→ **2단계** 서울(수락 측)의 **DNS 설정 편집**

- **수락자 DNS 확인**은 요청자 VPC의 인스턴스가 수락자 VPC 호스트의 퍼블릭 DNS 이름을 조회하면 사설 IP를 받게 합니다.
- 아래 안내 상자는 관련 VPC 두 개에 **DNS 호스트 이름**이 켜져 있어야 한다고 알려 줍니다.

![수락자 DNS 확인 체크 상자와 변경 사항 저장 단추에 빨간 테두리](../../98_image/vpc-peering-inter-region-guide/peering_dns_accepter.png)

---

→ **3단계** 버지니아(요청 측)의 **DNS 설정 편집**

- **요청자 DNS 확인**은 반대 방향(수락자 VPC 인스턴스가 요청자 VPC 호스트를 조회)에 적용됩니다.

![요청자 DNS 확인 체크 상자와 변경 사항 저장 단추에 빨간 테두리](../../98_image/vpc-peering-inter-region-guide/peering_dns_requester.png)

[⬆ 목차로 돌아가기](#목차)

---

## CLI 방법

### Step 1: Peering 연결 생성

```bash
aws ec2 create-vpc-peering-connection \
  --vpc-id <버지니아-vpc-id> \
  --peer-vpc-id <서울-vpc-id> \
  --peer-region ap-northeast-2 \
  --tag-specifications 'ResourceType=vpc-peering-connection,Tags=[{Key=Name,Value=virginia-to-seoul}]' \
  --region us-east-1
```

출력에서 `VpcPeeringConnectionId` (pcx-xxxxxxxxx) 를 기록합니다.

### Step 2: Peering 수락

```bash
aws ec2 accept-vpc-peering-connection \
  --vpc-peering-connection-id <pcx-xxxxxxxxx> \
  --region ap-northeast-2
```

### Step 3: 라우팅 테이블 추가

```bash
# 버지니아 -> 서울 방향
aws ec2 create-route \
  --route-table-id <버지니아-rtb-id> \
  --destination-cidr-block 10.1.0.0/16 \
  --vpc-peering-connection-id <pcx-xxxxxxxxx> \
  --region us-east-1

# 서울 -> 버지니아 방향
aws ec2 create-route \
  --route-table-id <서울-rtb-id> \
  --destination-cidr-block 10.0.0.0/16 \
  --vpc-peering-connection-id <pcx-xxxxxxxxx> \
  --region ap-northeast-2
```

### Step 4: 보안 그룹 수정

```bash
# 버지니아 측 (서울 CIDR 허용)
aws ec2 authorize-security-group-ingress \
  --group-id <버지니아-sg-id> \
  --protocol all \
  --cidr 10.1.0.0/16 \
  --region us-east-1

# 서울 측 (버지니아 CIDR 허용)
aws ec2 authorize-security-group-ingress \
  --group-id <서울-sg-id> \
  --protocol all \
  --cidr 10.0.0.0/16 \
  --region ap-northeast-2
```

### Step 5: DNS 해석 활성화 (선택)

사전 조건: 양쪽 VPC 모두 **DNS hostnames**(DNS 호스트 이름)와 **DNS resolution**(DNS 확인)이 켜져 있어야 하고, Peering 연결이 `active` 상태여야 합니다. 연결을 만들 때는 DNS 해석을 켤 수 없습니다([Enable DNS resolution for a VPC peering connection](https://docs.aws.amazon.com/vpc/latest/peering/vpc-peering-dns.html)).

기본 VPC가 아니면 DNS hostnames는 기본값이 꺼짐이므로 먼저 확인합니다([DNS attributes for your VPC](https://docs.aws.amazon.com/vpc/latest/userguide/AmazonDNS-concepts.html)).

```bash
# 확인: 각 리전에서 자기 VPC의 DNS hostnames
aws ec2 describe-vpc-attribute --vpc-id <서울-vpc-id> --attribute enableDnsHostnames \
  --query 'EnableDnsHostnames.Value' --output text --region ap-northeast-2
# 기대: True (False면 켬)
aws ec2 modify-vpc-attribute --vpc-id <서울-vpc-id> --enable-dns-hostnames '{"Value":true}' --region ap-northeast-2
# 버지니아 VPC도 --region us-east-1로 같은 방식

# 버지니아 측
aws ec2 modify-vpc-peering-connection-options \
  --vpc-peering-connection-id <pcx-xxxxxxxxx> \
  --requester-peering-connection-options AllowDnsResolutionFromRemoteVpc=true \
  --region us-east-1

# 서울 측
aws ec2 modify-vpc-peering-connection-options \
  --vpc-peering-connection-id <pcx-xxxxxxxxx> \
  --accepter-peering-connection-options AllowDnsResolutionFromRemoteVpc=true \
  --region ap-northeast-2
```

[⬆ 목차로 돌아가기](#목차)

---

## 통신 확인

```bash
# Peering 상태 확인
aws ec2 describe-vpc-peering-connections \
  --filters "Name=status-code,Values=active" \
  --query "VpcPeeringConnections[].{ID:VpcPeeringConnectionId,Status:Status.Code,Requester:RequesterVpcInfo.{VpcId:VpcId,Region:Region,CIDR:CidrBlock},Accepter:AccepterVpcInfo.{VpcId:VpcId,Region:Region,CIDR:CidrBlock}}" \
  --region us-east-1

# 라우팅 확인
aws ec2 describe-route-tables \
  --route-table-ids <rtb-id> \
  --query 'RouteTables[].Routes[?VpcPeeringConnectionId!=`null`]' \
  --region us-east-1

# 통신 테스트 (버지니아 EC2에서)
ping -c 3 10.1.1.10
traceroute 10.1.1.10
```

[⬆ 목차로 돌아가기](#목차)

---

## 체크리스트

| 항목                                 | 버지니아 | 서울 | 확인 |
|--------------------------------------|----------|------|------|
| CIDR 겹침 없음                       | ✅       | ✅   |      |
| Peering 상태 active                  | ✅       | ✅   |      |
| 라우팅 테이블 경로 추가              | ✅       | ✅   |      |
| 보안 그룹 인바운드 허용              | ✅       | ✅   |      |
| 보안 그룹 아웃바운드 허용(좁혔을 때) | ✅       | ✅   |      |
| NACL 인바운드/아웃바운드 허용        | ✅       | ✅   |      |
| DNS 해석 활성화 (필요 시)            | ✅       | ✅   |      |
| ping/traceroute 통신 확인            | ✅       | ✅   |      |

[⬆ 목차로 돌아가기](#목차)

---

## 주의사항

| 항목               | 내용                                                   |
|--------------------|--------------------------------------------------------|
| 전이적 라우팅 불가 | A-B, B-C Peering이 있어도 A-C 직접 통신 불가           |
| CIDR 겹침 불가     | 겹치면 Peering 생성 자체가 실패                        |
| 비용               | Peering 자체는 무료, 리전 간 데이터 전송 비용 발생     |
| 대역폭             | 제한 없음 (인스턴스 네트워크 성능에 의존)              |
| 보안 그룹 참조     | Inter-Region Peering에서는 상대 보안 그룹 ID 참조 불가 |
| IPv6               | Inter-Region Peering에서 IPv6 지원                     |
| MTU                | Inter-Region 8500바이트, 같은 리전 9001바이트          |

MTU 값은 [VPC peering limitations](https://docs.aws.amazon.com/vpc/latest/peering/vpc-peering-basics.html#vpc-peering-limitations) 기준입니다.

[⬆ 목차로 돌아가기](#목차)

---

## 기존 라우팅 테이블에 Peering 경로 추가

이미 라우팅 테이블이 존재하는 환경에서 Peering 경로만 추가하는 방법입니다.
VPC Peering을 생성/수락해도 라우트 엔트리는 자동으로 추가되지 않습니다.

### 현재 라우팅 테이블 확인

```bash
# 대상 VPC의 라우팅 테이블과 기존 경로 확인
aws ec2 describe-route-tables \
  --filters "Name=vpc-id,Values=<vpc-id>" \
  --query "RouteTables[].{RTB:RouteTableId,Routes:Routes[].{Dest:DestinationCidrBlock,Target:GatewayId||VpcPeeringConnectionId||NatGatewayId}}" \
  --region us-east-1 \
  --output table
```

### Peering 경로가 이미 있는지 확인

```bash
# 상대 CIDR로 향하는 경로가 있는지 확인
aws ec2 describe-route-tables \
  --route-table-ids <rtb-id> \
  --query "RouteTables[].Routes[?DestinationCidrBlock=='<상대-vpc-cidr>']" \
  --region us-east-1
```

결과가 비어 있으면 (`[]`) 경로 추가가 필요합니다.

### 경로 추가 (create-route)

```bash
# 기존 라우팅 테이블에 Peering 경로만 추가
aws ec2 create-route \
  --route-table-id <rtb-id> \
  --destination-cidr-block <상대-vpc-cidr> \
  --vpc-peering-connection-id <pcx-xxxxxxxxx> \
  --region us-east-1
```

🟡 동일 destination이 이미 존재하면 `RouteAlreadyExists` 오류가 발생합니다. 이 경우 `replace-route`를 사용합니다.

### 기존 경로 변경 (replace-route)

```bash
# 동일 destination의 target만 Peering으로 변경
aws ec2 replace-route \
  --route-table-id <rtb-id> \
  --destination-cidr-block <상대-vpc-cidr> \
  --vpc-peering-connection-id <pcx-xxxxxxxxx> \
  --region us-east-1
```

### 서브넷별 라우팅 테이블이 다른 경우

Peering 통신이 필요한 서브넷의 라우팅 테이블에만 추가하면 됩니다.

```bash
# VPC 내 모든 서브넷과 연결된 라우팅 테이블 확인
aws ec2 describe-route-tables \
  --filters "Name=vpc-id,Values=<vpc-id>" \
  --query "RouteTables[].{RTB:RouteTableId,Subnets:Associations[].SubnetId}" \
  --region us-east-1 \
  --output table

# 필요한 라우팅 테이블에만 경로 추가
for rtb in rtb-aaa rtb-bbb; do
  aws ec2 create-route \
    --route-table-id $rtb \
    --destination-cidr-block <상대-vpc-cidr> \
    --vpc-peering-connection-id <pcx-xxxxxxxxx> \
    --region us-east-1
done
```

### 추가 후 확인

```bash
aws ec2 describe-route-tables \
  --route-table-ids <rtb-id> \
  --query 'RouteTables[].Routes[?VpcPeeringConnectionId!=`null`].{Dest:DestinationCidrBlock,Peering:VpcPeeringConnectionId,Status:State}' \
  --region us-east-1 \
  --output table
```

[⬆ 목차로 돌아가기](#목차)

---

## 삭제

정리할 항목은 [계정 간 가이드 10절](vpc_peering_cross_account_guide.md#10-삭제와-권한-회수)과 같습니다. 여기서는 경로와 규칙을 먼저 지우고 연결을 삭제하며, 리전 간 연결은 명령마다 그 리소스가 있는 리전을 넣습니다.

1. 양쪽 리전의 라우팅 테이블에서 이 Peering을 Target으로 하는 경로 삭제
2. 양쪽 보안 그룹에서 상대 VPC CIDR을 허용한 규칙 삭제
3. Peering 연결 삭제. 요청 측·수락 측 어느 리전에서 지워도 됩니다.

```bash
# 1. 경로 삭제 (리전마다)
aws ec2 delete-route --route-table-id <rtb-id> \
  --destination-cidr-block 10.1.0.0/16 --region us-east-1
aws ec2 delete-route --route-table-id <rtb-id> \
  --destination-cidr-block 10.0.0.0/16 --region ap-northeast-2

# 2. 보안 그룹 인바운드 규칙 삭제 (Step 4에서 더한 규칙)
aws ec2 revoke-security-group-ingress --group-id <버지니아-sg-id> \
  --protocol all --cidr 10.1.0.0/16 --region us-east-1
aws ec2 revoke-security-group-ingress --group-id <서울-sg-id> \
  --protocol all --cidr 10.0.0.0/16 --region ap-northeast-2

# 3. 연결 삭제와 확인
aws ec2 delete-vpc-peering-connection \
  --vpc-peering-connection-id <pcx-xxxxxxxxx> --region us-east-1
aws ec2 describe-vpc-peering-connections \
  --vpc-peering-connection-ids <pcx-xxxxxxxxx> \
  --query 'VpcPeeringConnections[].Status.Code' --output text --region us-east-1
# 기대: deleted (리전 간 연결은 잠시 deleting)
```

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- AWS VPC Peering Documentation: [docs.aws.amazon.com](https://docs.aws.amazon.com/vpc/latest/peering/what-is-vpc-peering.html) — ★★★☆☆
- AWS Inter-Region Peering: [docs.aws.amazon.com](https://docs.aws.amazon.com/vpc/latest/peering/vpc-peering-basics.html) — ★★★☆☆

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-04-14

**마지막 업데이트**: 2026-12-22

© 2026 siasia86. Licensed under CC BY 4.0.
