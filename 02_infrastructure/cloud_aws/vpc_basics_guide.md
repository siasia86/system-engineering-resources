# VPC 기본 구성 가이드

AWS VPC를 처음 만들 때 알아야 할 구성 요소(VPC, 서브넷, 라우팅 테이블, 인터넷 게이트웨이, NAT Gateway, 보안 그룹, 네트워크 ACL, DNS 속성)를 정리하고, 웹 콘솔과 AWS CLI로 만드는 방법을 설명합니다. AWS 서비스를 인터넷 없이 부르는 방법은 [VPC Endpoint 가이드](vpc_endpoint_guide.md)에서 다룹니다.

## 목차

| 섹션                                                                                                                                  |
|---------------------------------------------------------------------------------------------------------------------------------------|
| [1. 구성도](#1-구성도) / [2. VPC](#2-vpc) / [3. 서브넷](#3-서브넷) / [4. 라우팅 테이블](#4-라우팅-테이블)                             |
| [5. 인터넷 게이트웨이와 NAT Gateway](#5-인터넷-게이트웨이와-nat-gateway) / [6. 보안 그룹과 네트워크 ACL](#6-보안-그룹과-네트워크-acl) |
| [7. 웹 콘솔로 만들기](#7-웹-콘솔로-만들기) / [8. CLI로 만들기와 확인](#8-cli로-만들기와-확인)                                         |
| [9. 비용](#9-비용) / [10. 트러블슈팅](#10-트러블슈팅) / [11. 확인 범위](#11-확인-범위)                                                |

---

## 1. 구성도

```
VPC 10.0.0.0/16 (region R)
┌─────────────────────────────────────────────────────────────────┐
│  AZ a                              AZ b                         │
│  ┌──────────────────────────┐      ┌──────────────────────────┐ │
│  │ Public subnet            │      │ Public subnet            │ │
│  │  10.0.0.0/20             │      │  10.0.16.0/20            │ │
│  │  NAT Gateway, ALB        │      │                          │ │
│  └────────────┬─────────────┘      └──────────────────────────┘ │
│  ┌────────────┴─────────────┐      ┌──────────────────────────┐ │
│  │ Private subnet           │      │ Private subnet           │ │
│  │  10.0.128.0/20           │      │  10.0.144.0/20           │ │
│  │  EC2, RDS                │      │  EC2, RDS                │ │
│  └──────────────────────────┘      └──────────────────────────┘ │
│                                                                 │
│  Public route table : 0.0.0.0/0 -> Internet Gateway             │
│  Private route table: 0.0.0.0/0 -> NAT Gateway (or none)        │
└────────────────────────────────┬────────────────────────────────┘
                                 │
                         Internet Gateway ── Internet
```

| 구성 요소              | 역할                                       | 범위            |
|------------------------|--------------------------------------------|-----------------|
| VPC                    | 격리된 사설 네트워크, IP 대역(CIDR)을 정함 | 리전            |
| 서브넷                 | VPC 대역을 나눈 조각, 리소스가 놓이는 곳   | AZ 하나         |
| 라우팅 테이블          | 서브넷에서 나가는 트래픽의 다음 목적지     | 서브넷에 연결   |
| 인터넷 게이트웨이(IGW) | VPC와 인터넷 사이 출입구                   | VPC에 하나 연결 |
| NAT Gateway            | 사설 서브넷의 송신 전용 인터넷 경로        | AZ(또는 리전)   |
| 보안 그룹              | 리소스(ENI) 단위 방화벽, 상태 기반         | VPC             |
| 네트워크 ACL           | 서브넷 경계 방화벽, 상태 비저장            | 서브넷에 연결   |

[⬆ 목차로 돌아가기](#목차)

---

## 2. VPC

### CIDR

- VPC를 만들 때 IPv4 CIDR 블록을 하나 정합니다. 크기는 `/16`(65,536개)에서 `/28`(16개) 사이입니다.
- 사설 대역(RFC 1918: `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`)에서 고릅니다.
- 나중에 피어링·VPN·Transit Gateway로 다른 VPC나 사내망과 연결할 수 있으므로, 서로 겹치지 않는 대역을 미리 나누어 둡니다. 대역이 겹치는 VPC끼리는 피어링할 수 없습니다.
- 대역이 모자라면 보조 CIDR 블록을 더할 수 있지만, 처음 정한 기본 CIDR은 바꿀 수 없습니다.

### 기본 VPC

리전마다 AWS가 만들어 둔 기본 VPC가 있습니다.

| 항목              | 기본 VPC                                            | 새로 만든 VPC                                     |
|-------------------|-----------------------------------------------------|---------------------------------------------------|
| CIDR              | `172.31.0.0/16`                                     | 직접 정함                                         |
| 서브넷            | AZ마다 `/20` 기본 서브넷                            | 직접 만듦                                         |
| 인터넷 게이트웨이 | 연결되어 있고 기본 라우팅 테이블에 `0.0.0.0/0` 경로 | 직접 만들고 연결                                  |
| 공인 IP 자동 할당 | 기본 서브넷에서 켜짐                                | 서브넷마다 직접 켬                                |
| DNS 호스트 이름   | 켜짐                                                | 기본값 꺼짐(콘솔 "VPC 등" 마법사는 켜짐으로 시작) |

기본 VPC는 빠른 시험에는 편하지만 모든 서브넷이 공개 서브넷이므로, 운영 환경은 새 VPC를 만들어 공개·사설 서브넷을 나눕니다.

### DNS 속성

| 속성                                  | 뜻                                                                                                              | 기본값                 |
|---------------------------------------|-----------------------------------------------------------------------------------------------------------------|------------------------|
| `enableDnsSupport`(DNS 확인)          | VPC 안의 Amazon DNS 서버(VPC 대역 +2 주소, `169.254.169.253`)를 씀                                              | 켜짐                   |
| `enableDnsHostnames`(DNS 호스트 이름) | 공인 IP가 있는 인스턴스에 공인 DNS 이름을 줌. Interface Endpoint private DNS와 Route 53 사설 호스팅 영역에 필요 | 기본 VPC가 아니면 꺼짐 |

> "The default for this attribute is `false` unless the VPC is a default VPC."
> — [DNS attributes for your VPC](https://docs.aws.amazon.com/vpc/latest/userguide/AmazonDNS-concepts.html) (일부 발췌, `enableDnsHostnames` 설명)

웹 콘솔에서 바꾸는 경로는 **VPC** → **Your VPCs**(VPC) → VPC 선택 → **Actions**(작업) → **Edit VPC settings**(VPC 설정 편집)입니다.

화면 예시: 한국어 콘솔 화면입니다. 빨간 테두리는 누르거나 확인할 항목이고, 계정 ID·리소스 ID는 자리표시자로 가렸습니다. 콘솔 화면은 바뀔 수 있습니다(캡처일 2026-12-16).

→ **VPC 설정 편집**의 DNS 설정

- **DNS 확인 활성화**와 **DNS 호스트 이름 활성화**에 체크 → **저장**

![VPC 설정 편집 화면에서 DNS 설정의 두 체크 상자와 저장 단추에 빨간 테두리](../../98_image/vpc-basics-guide/edit_vpc_dns_settings.png)

[⬆ 목차로 돌아가기](#목차)

---

## 3. 서브넷

- 서브넷은 AZ 하나에만 속합니다. 여러 AZ에 걸쳐 고가용성을 얻으려면 AZ마다 서브넷을 만듭니다.
- 서브넷마다 IP 5개는 AWS가 예약합니다(첫 4개와 마지막 1개). `/24` 서브넷이면 쓸 수 있는 IP는 251개입니다.
- **공개 서브넷과 사설 서브넷은 이름이 아니라 라우팅이 정합니다.** 연결된 라우팅 테이블에 `0.0.0.0/0 → 인터넷 게이트웨이` 경로가 있으면 공개 서브넷, 없으면 사설 서브넷입니다.
- 공개 서브넷에서 인스턴스가 인터넷과 통신하려면 공인 IP(또는 Elastic IP)도 있어야 합니다. 서브넷의 **공인 IPv4 주소 자동 할당** 설정이나 인스턴스 시작 때 설정으로 줍니다.

| 서브넷 종류    | 라우팅 테이블 기본 경로 | 두는 것                                                                         |
|----------------|-------------------------|---------------------------------------------------------------------------------|
| 공개           | `0.0.0.0/0 → igw-...`   | 로드 밸런서, NAT Gateway, 배스천 호스트                                         |
| 사설(NAT 있음) | `0.0.0.0/0 → nat-...`   | 애플리케이션 서버(송신만 인터넷)                                                |
| 사설(격리)     | 기본 경로 없음          | DB, 인터넷이 필요 없는 서버(AWS 서비스는 [VPC Endpoint](vpc_endpoint_guide.md)) |

[⬆ 목차로 돌아가기](#목차)

---

## 4. 라우팅 테이블

- VPC를 만들면 **기본(main) 라우팅 테이블**이 함께 생깁니다. 명시적으로 연결하지 않은 서브넷은 기본 라우팅 테이블을 씁니다.
- 모든 라우팅 테이블에는 VPC 대역 안의 통신을 위한 `local` 경로가 있고, 지울 수 없습니다.
- 공개·사설 서브넷용 라우팅 테이블을 따로 만들어 서브넷에 명시적으로 연결하고, 기본 라우팅 테이블에는 인터넷 경로를 넣지 않는 편이 안전합니다. 새 서브넷이 실수로 공개되는 것을 막습니다.
- 여러 경로가 맞으면 가장 구체적인 경로(접두사가 긴 것)가 이깁니다.

| 대상(Destination) | 대상(Target) 예 | 뜻                            |
|-------------------|-----------------|-------------------------------|
| `10.0.0.0/16`     | `local`         | VPC 안 통신                   |
| `0.0.0.0/0`       | `igw-...`       | 인터넷(공개 서브넷)           |
| `0.0.0.0/0`       | `nat-...`       | 송신 전용 인터넷(사설 서브넷) |
| `pl-...`          | `vpce-...`      | S3·DynamoDB Gateway Endpoint  |
| `10.1.0.0/16`     | `pcx-...`       | VPC 피어링 상대               |

[⬆ 목차로 돌아가기](#목차)

---

## 5. 인터넷 게이트웨이와 NAT Gateway

| 항목      | 인터넷 게이트웨이 | NAT Gateway                                |
|-----------|-------------------|--------------------------------------------|
| 방향      | 들어오고 나감     | 사설 서브넷에서 나가는 것만(응답은 돌아옴) |
| 놓는 곳   | VPC에 연결        | 공개 서브넷(공개 NAT의 경우)               |
| 필요한 것 | 인스턴스 공인 IP  | Elastic IP(공개 NAT)                       |
| 요금      | 없음              | 시간당 요금 + 처리한 GB당 요금             |
| 고가용성  | 관리형            | AZ마다 하나씩 두는 것이 기존 권장          |

- 사설 서브넷의 라우팅 테이블에 `0.0.0.0/0 → nat-...`를 넣으면 그 서브넷의 인스턴스가 패키지 설치, 외부 API 호출 등 송신을 할 수 있습니다.
- NAT Gateway의 GB당 처리 요금은 S3처럼 같은 리전 AWS 서비스로 가는 대량 전송에도 붙습니다. S3·DynamoDB는 무료인 Gateway Endpoint로 보내는 편이 낫습니다([VPC Endpoint 가이드](vpc_endpoint_guide.md)).
- 콘솔 "VPC 등" 마법사의 NAT 게이트웨이 선택지는 **없음**, **리전별 - 신규**, **영역별**입니다. 화면 안내에 따르면 리전 NAT 게이트웨이는 가용 영역마다 따로 두지 않아도 되는 방식입니다. 세부 동작과 요금은 [NAT gateways](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html) 문서에서 확인하고 고릅니다.

[⬆ 목차로 돌아가기](#목차)

---

## 6. 보안 그룹과 네트워크 ACL

| 항목      | 보안 그룹                                                      | 네트워크 ACL                                    |
|-----------|----------------------------------------------------------------|-------------------------------------------------|
| 적용 위치 | 리소스의 네트워크 인터페이스(ENI)                              | 서브넷 경계                                     |
| 상태      | 상태 기반(응답 자동 허용)                                      | 상태 비저장(응답도 규칙 필요)                   |
| 규칙      | 허용만                                                         | 허용과 거부                                     |
| 평가      | 모든 규칙을 함께 봄                                            | 번호가 작은 규칙부터, 처음 맞는 규칙 적용       |
| 기본값    | 새 보안 그룹: 인바운드 없음(차단), 아웃바운드 모든 트래픽 허용 | 기본 NACL: 모두 허용. 새로 만든 NACL: 모두 거부 |
| 대상 지정 | CIDR, 다른 보안 그룹, 접두사 목록                              | CIDR                                            |

- 보안 그룹 아웃바운드의 기본 "모든 트래픽 허용" 규칙을 지우면 VPC Endpoint로 가는 트래픽까지 막힙니다. 좁힐 때는 필요한 대상만 다시 허용합니다([VPC Endpoint 가이드 6절](vpc_endpoint_guide.md#6-보안-그룹-아웃바운드)).
- 네트워크 ACL은 상태 비저장이라, 아웃바운드로 443을 허용했다면 응답이 돌아오는 임시 포트(1024–65535) 인바운드도 허용해야 합니다.
- 보통은 보안 그룹으로 세밀하게 막고, 네트워크 ACL은 기본값(모두 허용)으로 두거나 특정 대역 차단처럼 거친 필터에만 씁니다.

> "If your security group has no outbound rules, no outbound traffic is allowed."
> — [Security group rules](https://docs.aws.amazon.com/vpc/latest/userguide/security-group-rules.html) (일부 발췌)

[⬆ 목차로 돌아가기](#목차)

---

## 7. 웹 콘솔로 만들기

콘솔 **VPC** → **Your VPCs**(VPC) → **Create VPC**(VPC 생성)에는 두 가지 방식이 있습니다.

| 방식                     | 만들어지는 것                                                                           | 쓸 때                                     |
|--------------------------|-----------------------------------------------------------------------------------------|-------------------------------------------|
| **VPC only**(VPC만)      | VPC 하나(기본 라우팅 테이블, 기본 NACL, 기본 보안 그룹 포함)                            | 서브넷과 라우팅을 직접 설계할 때          |
| **VPC and more**(VPC 등) | VPC, 서브넷, 라우팅 테이블, 인터넷 게이트웨이, 선택한 NAT Gateway와 S3 Gateway Endpoint | 일반적인 공개·사설 구성을 한 번에 만들 때 |

화면 예시: 한국어 콘솔 화면입니다. 빨간 테두리는 누르거나 확인할 항목이고, 리소스 ID는 자리표시자로 가렸습니다. 콘솔 화면은 바뀔 수 있습니다(캡처일 2026-12-16).

### VPC만

→ **VPC 생성**에서 **VPC만** 선택

- **이름 태그**: VPC 이름(예: `my-vpc-01`)
- **IPv4 CIDR**: 직접 입력(예: `10.0.0.0/16`). 화면 안내대로 `/16`에서 `/28` 사이. 그림의 `10.0.0.0/24`는 입력 전 흐린 안내 문구입니다
- IPv6, 테넌시는 기본값

![VPC 생성 화면에서 VPC만 선택과 IPv4 CIDR 입력칸에 빨간 테두리](../../98_image/vpc-basics-guide/create_vpc_only.png)

VPC만 만들면 서브넷, 인터넷 게이트웨이, 라우팅 테이블은 이어서 따로 만듭니다. 만든 뒤 [2절 DNS 속성](#dns-속성)의 DNS 호스트 이름을 켭니다.

### VPC 등

→ **1단계** **VPC 등** 선택과 미리 보기

- **이름 태그 자동 생성**: 입력한 이름(예: `프로젝트`)이 모든 리소스 이름 앞에 붙습니다.
- **IPv4 CIDR 블록**: 예 `10.0.0.0/16`
- 오른쪽 **미리 보기**에서 만들어질 서브넷과 라우팅 테이블을 확인합니다(AZ 2개, 공개·사설 서브넷 각 2개면 서브넷 4개, 라우팅 테이블 3개).

![VPC 등 선택, IPv4 CIDR 블록 입력칸, 미리 보기 영역에 빨간 테두리](../../98_image/vpc-basics-guide/create_vpc_and_more_preview.png)

---

→ **2단계** AZ 수, 서브넷 수, NAT 게이트웨이

- **가용 영역(AZ) 수**: 운영 환경은 2개 이상
- **퍼블릭 서브넷 수**, **프라이빗 서브넷 수**: AZ 수에 맞춰 고름
- **NAT 게이트웨이**: **없음**, **리전별 - 신규**, **영역별** 중 선택. NAT Gateway는 요금이 붙으므로 사설 서브넷에서 인터넷 송신이 필요할 때만 고릅니다.

![가용 영역 수, 퍼블릭·프라이빗 서브넷 수, NAT 게이트웨이 선택지에 빨간 테두리](../../98_image/vpc-basics-guide/create_vpc_and_more_subnets_nat.png)

---

→ **3단계** VPC 엔드포인트, DNS 옵션, 생성

- **VPC 엔드포인트**: **S3 게이트웨이**를 고르면 S3 Gateway Endpoint(무료)가 함께 만들어집니다.
- **DNS 옵션**: **DNS 호스트 이름 활성화**와 **DNS 확인 활성화**가 켜진 채 시작합니다. 그대로 둡니다.
- **VPC 생성**

![VPC 엔드포인트 선택지, DNS 옵션 두 체크 상자, VPC 생성 단추에 빨간 테두리](../../98_image/vpc-basics-guide/create_vpc_and_more_endpoint_dns.png)

### 서브넷 만들기

**VPC** → **Subnets**(서브넷) → **Create subnet**(서브넷 생성)에서 VPC를 고른 뒤 서브넷을 정합니다.

→ **서브넷 생성**의 서브넷 설정

- **서브넷 이름**: 예 `my-subnet-01`
- **가용 영역**: 서브넷을 둘 AZ. **기본 설정 없음**이면 AWS가 고릅니다.
- **IPv4 서브넷 CIDR 블록**: VPC 대역 안에서 다른 서브넷과 겹치지 않게 입력. 그림은 기본 VPC(`172.31.0.0/16`)에 넣은 예라 `172.31.0.0/20`이 보이지만, 기본 VPC에는 이미 AZ별 `/20` 기본 서브넷이 있으므로 비어 있는 대역(예: `172.31.96.0/20`)을 씁니다
- **서브넷 생성**

![서브넷 이름, 가용 영역, IPv4 서브넷 CIDR 블록 입력칸과 서브넷 생성 단추에 빨간 테두리](../../98_image/vpc-basics-guide/create_subnet.png)

[⬆ 목차로 돌아가기](#목차)

---

## 8. CLI로 만들기와 확인

공개 서브넷 하나와 사설 서브넷 하나를 가진 VPC를 만드는 예입니다. 각 명령의 결과 ID를 다음 명령에 넣습니다.

```bash
# 1. VPC와 DNS 호스트 이름
VPC=$(aws ec2 create-vpc --cidr-block 10.0.0.0/16 \
  --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=my-vpc-01}]' \
  --query Vpc.VpcId --output text --region <리전>)
aws ec2 modify-vpc-attribute --vpc-id "$VPC" --enable-dns-hostnames '{"Value":true}' --region <리전>

# 2. 서브넷 (공개용, 사설용)
PUB=$(aws ec2 create-subnet --vpc-id "$VPC" --cidr-block 10.0.0.0/20 \
  --availability-zone <리전>a --query Subnet.SubnetId --output text --region <리전>)
PRI=$(aws ec2 create-subnet --vpc-id "$VPC" --cidr-block 10.0.128.0/20 \
  --availability-zone <리전>a --query Subnet.SubnetId --output text --region <리전>)

# 3. 인터넷 게이트웨이 만들고 VPC에 연결
IGW=$(aws ec2 create-internet-gateway --query InternetGateway.InternetGatewayId \
  --output text --region <리전>)
aws ec2 attach-internet-gateway --internet-gateway-id "$IGW" --vpc-id "$VPC" --region <리전>

# 4. 공개용 라우팅 테이블: 0.0.0.0/0 -> IGW, 공개 서브넷에 연결
RT_PUB=$(aws ec2 create-route-table --vpc-id "$VPC" \
  --query RouteTable.RouteTableId --output text --region <리전>)
aws ec2 create-route --route-table-id "$RT_PUB" \
  --destination-cidr-block 0.0.0.0/0 --gateway-id "$IGW" --region <리전>
aws ec2 associate-route-table --route-table-id "$RT_PUB" --subnet-id "$PUB" --region <리전>

# 5. 공개 서브넷에서 공인 IP 자동 할당 (필요할 때)
aws ec2 modify-subnet-attribute --subnet-id "$PUB" --map-public-ip-on-launch --region <리전>

# 사설 서브넷은 기본 라우팅 테이블(local 경로만)을 그대로 씀
```

```bash
# 확인: DNS 속성
aws ec2 describe-vpc-attribute --vpc-id "$VPC" --attribute enableDnsHostnames \
  --query EnableDnsHostnames.Value --output text --region <리전>
# 기대: True

# 확인: 서브넷과 AZ, 사용 가능한 IP 수
aws ec2 describe-subnets --filters Name=vpc-id,Values="$VPC" \
  --query 'Subnets[].[SubnetId,CidrBlock,AvailabilityZone,AvailableIpAddressCount,MapPublicIpOnLaunch]' \
  --output text --region <리전>
# 기대: /20 서브넷이면 AvailableIpAddressCount 4091 (4096 - 예약 5)

# 확인: 공개 라우팅 테이블 경로
aws ec2 describe-route-tables --route-table-ids "$RT_PUB" \
  --query 'RouteTables[].Routes[].[DestinationCidrBlock,GatewayId,State]' --output text --region <리전>
# 기대:
# 10.0.0.0/16  local     active
# 0.0.0.0/0    igw-...   active
```

[⬆ 목차로 돌아가기](#목차)

---

## 9. 비용

| 항목                                                                   | 요금                                  |
|------------------------------------------------------------------------|---------------------------------------|
| VPC, 서브넷, 라우팅 테이블, 인터넷 게이트웨이, 보안 그룹, 네트워크 ACL | 추가 요금 없음                        |
| 공인 IPv4 주소(인스턴스 공인 IP, Elastic IP)                           | 주소마다 시간당 요금                  |
| NAT Gateway                                                            | 시간당 요금 + 처리한 GB당 요금        |
| Interface Endpoint                                                     | AZ마다 시간당 요금 + 처리한 GB당 요금 |
| Gateway Endpoint(S3, DynamoDB)                                         | 추가 요금 없음                        |
| AZ 간 데이터 전송                                                      | GB당 요금                             |

단가는 리전마다 다르므로 [Amazon VPC pricing](https://aws.amazon.com/vpc/pricing/)에서 확인합니다. 시험용 NAT Gateway와 쓰지 않는 Elastic IP는 지워 두는 것이 비용을 줄이는 가장 쉬운 방법입니다.

[⬆ 목차로 돌아가기](#목차)

---

## 10. 트러블슈팅

| 증상                                   | 흔한 원인                                                           | 확인 방법                                                           |
|----------------------------------------|---------------------------------------------------------------------|---------------------------------------------------------------------|
| 공개 서브넷 인스턴스가 인터넷 안 됨    | 라우팅 테이블에 `0.0.0.0/0 → igw` 없음, 또는 인스턴스 공인 IP 없음  | 서브넷에 연결된 라우팅 테이블, 인스턴스 공인 IP                     |
| 사설 서브넷에서 패키지 설치 안 됨      | NAT Gateway 경로 없음                                               | 라우팅 테이블 `0.0.0.0/0 → nat`                                     |
| AWS 서비스 호출이 시간 초과            | 인터넷 경로도 VPC Endpoint도 없음, 또는 보안 그룹 아웃바운드가 막음 | [VPC Endpoint 가이드 11절](vpc_endpoint_guide.md#11-트러블슈팅)     |
| 서버에서 응답이 안 돌아옴(NACL 사용)   | NACL에 임시 포트(1024–65535) 허용 없음                              | 서브넷 NACL 인바운드·아웃바운드                                     |
| 서브넷 생성 실패                       | CIDR가 VPC 대역 밖이거나 다른 서브넷과 겹침                         | VPC CIDR와 기존 서브넷 대역                                         |
| 새 서브넷이 의도치 않게 공개됨         | 기본 라우팅 테이블에 IGW 경로가 있음                                | 기본 라우팅 테이블에서 인터넷 경로를 빼고 공개용 테이블을 따로 연결 |
| Interface Endpoint private DNS를 못 켬 | VPC DNS 호스트 이름이 꺼짐                                          | [2절 DNS 속성](#dns-속성)                                           |
| 피어링 생성이 `failed`                 | 두 VPC CIDR가 겹침                                                  | 두 VPC CIDR 비교([VPC 피어링 개념](vpc_peering_concepts.md))        |

[⬆ 목차로 돌아가기](#목차)

---

## 11. 확인 범위

아래 내용을 AWS 공식 문서와 대조했습니다(2026-12-16). 콘솔 절차와 CLI 명령은 실제 계정에서 VPC를 만들어 실행해 보지 않았습니다.

| 내용                                                                     | 확인 결과                                        |
|--------------------------------------------------------------------------|--------------------------------------------------|
| VPC CIDR 크기 `/16`~`/28`                                                | 한국어 콘솔 화면 안내 확인                       |
| DNS 속성 두 가지의 뜻과 기본값(DNS 호스트 이름은 기본 VPC가 아니면 꺼짐) | 공식 문서 원문 확인                              |
| "VPC 등" 마법사의 AZ·서브넷 수, NAT 선택지, S3 게이트웨이, DNS 옵션 켜짐 | 한국어 콘솔 화면 확인                            |
| 리전 NAT 게이트웨이의 동작과 요금                                        | 콘솔 안내 문구만 확인, 세부 동작은 확인하지 않음 |
| 새 보안 그룹 아웃바운드 기본 허용, 규칙이 없으면 송신 차단               | 공식 문서 원문 확인, 실제 계정에서 차단 확인     |
| 서브넷 예약 IP 5개, 기본 VPC `172.31.0.0/16`·AZ별 `/20`                  | 일반적으로 알려진 AWS 동작, 원문 미대조          |
| 네트워크 ACL 기본값(기본 NACL 모두 허용, 새 NACL 모두 거부)              | 일반적으로 알려진 AWS 동작, 원문 미대조          |
| 서브넷 생성 화면 항목(이름, 가용 영역, IPv4 서브넷 CIDR)                 | 한국어 콘솔 화면 확인                            |
| 괄호 밖 영어 콘솔 메뉴 이름                                              | 공식 문서 절차 기준, 영어 화면 직접 확인 안 함   |
| 요금 단가                                                                | 숫자는 적지 않음, 요금 페이지 링크만             |

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- Amazon VPC: [How Amazon VPC works](https://docs.aws.amazon.com/vpc/latest/userguide/how-it-works.html) — ★★★☆☆
- Amazon VPC: [Subnets for your VPC](https://docs.aws.amazon.com/vpc/latest/userguide/configure-subnets.html) — ★★★☆☆
- Amazon VPC: [Configure route tables](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Route_Tables.html) — ★★★☆☆
- Amazon VPC: [NAT gateways](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html) — ★★★☆☆
- Amazon VPC: [Security group rules](https://docs.aws.amazon.com/vpc/latest/userguide/security-group-rules.html) — ★★★☆☆
- Amazon VPC: [Control subnet traffic with network access control lists](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html) — ★★★☆☆
- Amazon VPC: [DNS attributes for your VPC](https://docs.aws.amazon.com/vpc/latest/userguide/AmazonDNS-concepts.html) — ★★★☆☆
- Amazon VPC: [Amazon VPC pricing](https://aws.amazon.com/vpc/pricing/) — ★★★☆☆
- [VPC Endpoint 가이드](vpc_endpoint_guide.md) — 인터넷 없이 AWS 서비스 호출
- [VPC 피어링 개념](vpc_peering_concepts.md) — VPC 간 연결
- [AWS Network Firewall 개념](aws_network_firewall_concepts.md) — 보안 그룹·NACL과 다른 보안 서비스 비교

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-12-16

**마지막 업데이트**: 2026-12-16

© 2026 siasia86. Licensed under CC BY 4.0.
