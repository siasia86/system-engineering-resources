# VPC Endpoint 가이드

인터넷 경로(인터넷 게이트웨이·NAT Gateway) 없이 VPC 안에서 AWS 서비스를 부르는 VPC Endpoint를 정리합니다. Gateway Endpoint(S3 예)와 Interface Endpoint(STS 예)를 AWS 웹 콘솔과 AWS CLI 두 방법으로 만들고, 놓치기 쉬운 보안 그룹 아웃바운드 규칙과 VPC DNS 속성, 확인 방법, 비용, 트러블슈팅을 함께 다룹니다.

## 목차

| 섹션                                                                                                                                                                   |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [1. 개요](#1-개요) / [2. Gateway와 Interface 비교](#2-gateway와-interface-비교) / [3. 사전 조건](#3-사전-조건)                                                         |
| [4. S3 Gateway Endpoint](#4-s3-gateway-endpoint) / [5. Interface Endpoint (STS 예)](#5-interface-endpoint-sts-예) / [6. 보안 그룹 아웃바운드](#6-보안-그룹-아웃바운드) |
| [7. 동작 확인](#7-동작-확인) / [8. Endpoint 정책](#8-endpoint-정책) / [9. 비용](#9-비용) / [10. 삭제](#10-삭제)                                                        |
| [11. 트러블슈팅](#11-트러블슈팅) / [12. 확인 범위](#12-확인-범위)                                                                                                      |

---

## 1. 개요

### 구성도

```
VPC (region R)
┌──────────────────────────────────────────────────────────────┐
│ Private subnet (no IGW / NAT route)                          │
│ ┌──────────────────┐                                         │
│ │ EC2              │  443 ──> Interface endpoint (ENI) ──────┼──> STS
│ │  SG egress:      │          private IP, endpoint SG        │
│ │   443 -> ep SG   │                                         │
│ │   443 -> S3 pl   │  443 ──> route: S3 prefix list ─────────┼──> S3
│ └──────────────────┘          -> Gateway endpoint            │
│                                                              │
│ VPC DNS: enableDnsSupport = true, enableDnsHostnames = true  │
└──────────────────────────────────────────────────────────────┘
```

- **Gateway Endpoint**: 라우트 테이블에 서비스의 접두사 목록(prefix list) 경로를 넣어 트래픽을 보냅니다. S3와 DynamoDB만 지원합니다.
- **Interface Endpoint**: 서브넷에 사설 IP를 가진 네트워크 인터페이스(ENI)를 만들고, private DNS로 서비스 주소를 그 사설 IP로 풉니다. STS, SSM, CloudWatch 등 대부분의 AWS 서비스가 이 방식입니다.
- 어느 쪽이든 EC2 보안 그룹의 **아웃바운드 규칙**이 적용됩니다. 아웃바운드를 기본값(모든 트래픽 허용)에서 좁혔다면 Endpoint를 만들어도 규칙을 더해야 통신됩니다([6. 보안 그룹 아웃바운드](#6-보안-그룹-아웃바운드)).

### 자리표시자

| 자리표시자        | 뜻                                        | 예               |
|-------------------|-------------------------------------------|------------------|
| `<리전>`          | VPC와 서비스가 있는 리전                  | `ap-northeast-2` |
| `vpc-xxxxxxxx`    | Endpoint를 만들 VPC ID                    |                  |
| `subnet-xxxxxxxx` | EC2가 있는 서브넷 ID                      |                  |
| `rtb-xxxxxxxx`    | EC2 서브넷에 연결된 라우트 테이블 ID      |                  |
| `sg-ec2xxxxx`     | EC2에 붙은 보안 그룹 ID                   |                  |
| `sg-epxxxxxx`     | Interface Endpoint에 붙일 보안 그룹 ID    |                  |
| `pl-xxxxxxxx`     | S3 접두사 목록 ID(리전마다 AWS가 정한 값) |                  |

[⬆ 목차로 돌아가기](#목차)

---

## 2. Gateway와 Interface 비교

| 항목                                                       | Gateway Endpoint                      | Interface Endpoint                       |
|------------------------------------------------------------|---------------------------------------|------------------------------------------|
| 지원 서비스                                                | S3, DynamoDB                          | 대부분의 AWS 서비스(S3 포함)             |
| 동작 방식                                                  | 라우트 테이블에 접두사 목록 경로 추가 | 서브넷에 ENI(사설 IP) 생성, private DNS  |
| 고르는 것                                                  | 라우트 테이블                         | 서브넷(AZ마다 하나), Endpoint 보안 그룹  |
| 요금                                                       | 추가 요금 없음                        | AZ마다 시간당 요금 + 처리한 GB당 요금    |
| VPC 밖(피어링·VPN·Direct Connect·Transit Gateway)에서 사용 | 불가                                  | 가능(사설 IP로 접근)                     |
| 리전                                                       | 같은 리전 서비스만                    | 같은 리전이 기본                         |
| 클라이언트 쪽 보안 그룹 아웃바운드 대상                    | S3 접두사 목록 `pl-xxxxxxxx` 443      | Endpoint 보안 그룹(또는 서브넷 CIDR) 443 |

> "Endpoint connections cannot be extended out of a VPC."
> — [AWS PrivateLink: Gateway endpoints for Amazon S3](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html)

### 자주 쓰는 서비스 이름

| 용도                   | 서비스 이름                                              | 유형                         |
|------------------------|----------------------------------------------------------|------------------------------|
| S3 업로드·다운로드     | `com.amazonaws.<리전>.s3`                                | Gateway(무료) 또는 Interface |
| AssumeRole 등 STS 호출 | `com.amazonaws.<리전>.sts`                               | Interface                    |
| Session Manager 접속   | `com.amazonaws.<리전>.ssm`, `ssmmessages`, `ec2messages` | Interface                    |
| CloudWatch 지표·로그   | `com.amazonaws.<리전>.monitoring`, `logs`                | Interface                    |
| KMS를 직접 호출할 때   | `com.amazonaws.<리전>.kms`                               | Interface                    |

- S3에 SSE-KMS로 올릴 때는 S3가 KMS를 대신 부르므로 EC2에 KMS Endpoint가 필요하지 않습니다. EC2가 `aws kms` 명령처럼 KMS를 직접 부를 때만 필요합니다.
- 같은 VPC 안에서는 S3를 Gateway Endpoint로 쓰는 것이 무료입니다. 온프레미스나 피어링 VPC에서 S3에 사설 경로로 가야 할 때 S3 Interface Endpoint를 씁니다.

[⬆ 목차로 돌아가기](#목차)

---

## 3. 사전 조건

| 조건                                        | 왜 필요한가                                                                                                    | 확인 방법                                               |
|---------------------------------------------|----------------------------------------------------------------------------------------------------------------|---------------------------------------------------------|
| VPC **DNS resolution**(DNS 확인) 켜짐       | Interface Endpoint private DNS에 필요. 기본값은 켜짐                                                           | `describe-vpc-attribute --attribute enableDnsSupport`   |
| VPC **DNS hostnames**(DNS 호스트 이름) 켜짐 | Interface Endpoint private DNS에 필요. 기본 VPC가 아니면 기본값은 꺼짐(콘솔의 "VPC 등" 마법사는 켜짐으로 시작) | `describe-vpc-attribute --attribute enableDnsHostnames` |
| Endpoint 보안 그룹 인바운드 443             | Interface Endpoint의 ENI로 들어오는 HTTPS를 받음                                                               | Endpoint 보안 그룹 인바운드 규칙                        |
| EC2 보안 그룹 아웃바운드 443                | 보안 그룹 아웃바운드는 Endpoint로 가는 트래픽에도 적용됨                                                       | EC2 보안 그룹 아웃바운드 규칙                           |
| 같은 리전                                   | Gateway Endpoint는 같은 리전 서비스만                                                                          | 서비스 이름의 `<리전>`                                  |
| NACL 허용                                   | 서브넷 NACL이 443과 응답 포트(1024–65535)를 막지 않아야 함                                                     | 서브넷 NACL 규칙                                        |

> "The default for this attribute is `false` unless the VPC is a default VPC."
> — [DNS attributes for your VPC](https://docs.aws.amazon.com/vpc/latest/userguide/AmazonDNS-concepts.html) (일부 발췌, `enableDnsHostnames` 설명)

```bash
# 확인: VPC DNS 속성
aws ec2 describe-vpc-attribute --vpc-id vpc-xxxxxxxx --attribute enableDnsSupport \
  --query EnableDnsSupport.Value --output text --region <리전>
aws ec2 describe-vpc-attribute --vpc-id vpc-xxxxxxxx --attribute enableDnsHostnames \
  --query EnableDnsHostnames.Value --output text --region <리전>
# 기대: True (두 명령 모두)

# 꺼져 있으면 켬 (속성마다 한 번씩)
aws ec2 modify-vpc-attribute --vpc-id vpc-xxxxxxxx --enable-dns-support '{"Value":true}' --region <리전>
aws ec2 modify-vpc-attribute --vpc-id vpc-xxxxxxxx --enable-dns-hostnames '{"Value":true}' --region <리전>
```

VPC 만들기와 DNS 설정 화면은 [VPC 기본 구성 가이드](vpc_basics_guide.md)에 있습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 4. S3 Gateway Endpoint

### 웹 콘솔

1. 콘솔 → **VPC** → **Endpoints**(엔드포인트) → **Create endpoint**(엔드포인트 생성)
2. **Services**(서비스)에서 `s3`로 검색 → `com.amazonaws.<리전>.s3` 중 **Type**(유형)이 **Gateway**인 행 선택
3. **VPC**에서 EC2가 있는 VPC 선택
4. **Route tables**(라우팅 테이블)에서 EC2 서브넷에 연결된 라우트 테이블 선택
5. **Policy**(정책)는 **Full access**(전체 액세스) 유지(좁히려면 [8. Endpoint 정책](#8-endpoint-정책)) → **Create endpoint**(엔드포인트 생성)
6. 라우트 테이블의 **Routes**(라우팅) 탭에 `pl-xxxxxxxx` 경로가 생겼는지 확인

화면 예시: 한국어 콘솔 화면입니다. 빨간 테두리는 누르거나 확인할 항목이고, 계정 ID·리소스 이름·ID는 자리표시자로 가렸습니다. 콘솔 화면은 바뀔 수 있습니다(캡처일 2026-12-16).

→ **2단계** **Create endpoint**(엔드포인트 생성)의 서비스 목록

- `com.amazonaws.<리전>.s3`로 검색하면 Gateway와 Interface 두 행이 나옵니다. **유형**이 **Gateway**인 행을 고릅니다.

![서비스 검색 필터와 유형이 Gateway인 s3 서비스 행에 빨간 테두리](../../98_image/vpc-endpoint-guide/gateway_endpoint_service_s3.png)

---

→ **3·4·5단계** VPC, 라우팅 테이블, 정책

- **VPC**: EC2가 있는 VPC
- **라우팅 테이블**: EC2 서브넷이 연결된 테이블에 체크(**연결된 ID** 열에서 서브넷 확인)
- 아래 안내처럼 Endpoint를 거치면 S3가 보는 원본 IP가 공인 IP가 아닌 사설 IP가 됩니다. 버킷 정책에 `aws:SourceIp` 조건이 있다면 `aws:SourceVpce`나 `aws:SourceVpc`로 바꿔야 합니다.
- **정책**: **전체 액세스** 유지

![라우팅 테이블 목록에서 EC2 서브넷이 연결된 행과 정책의 전체 액세스에 빨간 테두리](../../98_image/vpc-endpoint-guide/gateway_endpoint_route_table.png)

---

→ **6단계** 라우트 테이블의 **라우팅** 탭

- 대상 `pl-xxxxxxxx`, 대상(타깃) `vpce-xxxxxxxx` 경로가 **활성** 상태로 생겼는지 확인합니다.

![라우팅 탭에서 S3 접두사 목록 경로와 local 경로 두 행에 빨간 테두리](../../98_image/vpc-endpoint-guide/gateway_endpoint_route_added.png)

### CLI

```bash
# 1. S3 Gateway Endpoint 생성
aws ec2 create-vpc-endpoint \
  --vpc-endpoint-type Gateway \
  --vpc-id vpc-xxxxxxxx \
  --service-name com.amazonaws.<리전>.s3 \
  --route-table-ids rtb-xxxxxxxx \
  --region <리전>

# 확인: Endpoint 상태
aws ec2 describe-vpc-endpoints \
  --filters Name=vpc-id,Values=vpc-xxxxxxxx Name=service-name,Values=com.amazonaws.<리전>.s3 \
  --query 'VpcEndpoints[].[VpcEndpointId,VpcEndpointType,State]' --output text --region <리전>
# 기대: vpce-xxxxxxxx  Gateway  available

# 확인: 라우트 테이블에 S3 접두사 목록 경로
aws ec2 describe-route-tables --route-table-ids rtb-xxxxxxxx \
  --query 'RouteTables[].Routes[?DestinationPrefixListId].[DestinationPrefixListId,GatewayId,State]' \
  --output text --region <리전>
# 기대: pl-xxxxxxxx  vpce-xxxxxxxx  active
```

- 이미 만든 Endpoint에 라우트 테이블을 더하려면 `aws ec2 modify-vpc-endpoint --vpc-endpoint-id vpce-xxxxxxxx --add-route-table-ids rtb-yyyyyyyy --region <리전>`를 씁니다.
- EC2 보안 그룹 아웃바운드를 좁혔다면 S3 접두사 목록으로 가는 443도 허용합니다([6절](#6-보안-그룹-아웃바운드)).

[⬆ 목차로 돌아가기](#목차)

---

## 5. Interface Endpoint (STS 예)

AssumeRole을 쓰는 EC2는 STS를 부르므로, 인터넷 경로가 없으면 STS Interface Endpoint가 필요합니다. 다른 서비스도 서비스 이름만 바꾸어 같은 순서로 만듭니다.

### Endpoint 보안 그룹 준비

Interface Endpoint의 ENI에 붙일 보안 그룹을 먼저 만듭니다. 인바운드는 EC2 보안 그룹(또는 EC2 서브넷 CIDR)에서 오는 HTTPS(443)만 허용합니다.

🟡 private DNS를 켜면 같은 VPC의 **모든** 리소스가 `sts.<리전>.amazonaws.com`을 Endpoint 사설 IP로 풉니다. Endpoint 보안 그룹이 특정 EC2 보안 그룹만 허용하면, 같은 VPC에서 STS를 부르던 다른 서버(NAT로 인터넷에 나가던 서버 포함)는 Endpoint에서 막혀 시간 초과가 납니다. 다른 서버도 STS를 부른다면 인바운드 대상을 VPC CIDR로 하거나 그 서버들의 보안 그룹도 허용합니다.

```bash
# Endpoint 보안 그룹 생성, EC2 보안 그룹에서 오는 443만 허용
EP_SG=$(aws ec2 create-security-group --group-name sts-endpoint-sg \
  --description "HTTPS from EC2 SG to STS endpoint" \
  --vpc-id vpc-xxxxxxxx --query GroupId --output text --region <리전>)
aws ec2 authorize-security-group-ingress --group-id "$EP_SG" \
  --protocol tcp --port 443 --source-group sg-ec2xxxxx --region <리전>

# 확인: 인바운드 규칙
aws ec2 describe-security-group-rules --filters Name=group-id,Values="$EP_SG" \
  --query 'SecurityGroupRules[?!IsEgress].[IpProtocol,FromPort,ReferencedGroupInfo.GroupId]' \
  --output text --region <리전>
# 기대: tcp  443  sg-ec2xxxxx
```

### 웹 콘솔

1. 콘솔 → **VPC** → **Endpoints**(엔드포인트) → **Create endpoint**(엔드포인트 생성)
2. **Services**(서비스)에서 `sts`로 검색 → `com.amazonaws.<리전>.sts` 선택
3. **VPC** 선택 → **Additional settings**(추가 설정)의 **Enable DNS name**(프라이빗 DNS 이름 활성화)이 켜져 있는지 확인(기본값 유지)
4. **Subnets**(서브넷)에서 EC2가 있는 AZ의 서브넷 선택
5. **Security groups**(보안 그룹)에서 위의 Endpoint 보안 그룹 선택
6. **Policy**(정책)는 **Full access**(전체 액세스) 유지 → **Create endpoint**(엔드포인트 생성)
7. 상태가 **Pending**(대기 중)에서 **Available**(사용 가능)이 되면 [7. 동작 확인](#7-동작-확인)

화면 예시: 한국어 콘솔 화면입니다. 빨간 테두리는 누르거나 확인할 항목이고, 계정 ID·리소스 이름·ID는 자리표시자로 가렸습니다. 콘솔 화면은 바뀔 수 있습니다(캡처일 2026-12-16).

→ **2단계** **Create endpoint**(엔드포인트 생성)의 서비스 리전과 서비스 목록

- 위쪽 **서비스 리전**의 **리전 간 엔드포인트 활성화**는 다른 리전의 서비스에 연결할 때 쓰는 항목입니다. 같은 리전 서비스를 쓰는 이 문서에서는 체크하지 않습니다.
- `sts`로 검색 → `com.amazonaws.<리전>.sts` 선택(비슷한 이름의 `sts-oidc`와 구별)

![리전 간 엔드포인트 활성화 체크 상자, sts 검색 필터, sts 서비스 행에 빨간 테두리](../../98_image/vpc-endpoint-guide/interface_endpoint_service_sts.png)

---

→ **3·4단계** 네트워크 설정과 서브넷

- **VPC**: EC2가 있는 VPC
- **프라이빗 DNS 이름 활성화**: 켜짐(기본값). 화면 설명처럼 VPC의 DNS 호스트 이름과 DNS 확인 속성이 모두 켜져 있어야 합니다.
- **서브넷**: EC2가 있는 AZ의 행에 체크하고 서브넷 선택. 서브넷이 없는 AZ는 "사용 가능한 서브넷 없음"으로 나옵니다.

![VPC 선택칸, 프라이빗 DNS 이름 활성화 체크, EC2가 있는 AZ의 서브넷 행에 빨간 테두리](../../98_image/vpc-endpoint-guide/interface_endpoint_network.png)

---

→ **5·6단계** 보안 그룹과 정책

- **보안 그룹**: 위에서 만든 Endpoint 보안 그룹에 체크
- **정책**: **전체 액세스** 유지

![보안 그룹 목록에서 Endpoint 보안 그룹 행과 정책의 전체 액세스에 빨간 테두리](../../98_image/vpc-endpoint-guide/interface_endpoint_security_group.png)

---

→ **7단계** 생성 직후 Endpoint 목록

- 만든 직후 **상태**는 **대기 중**입니다. **사용 가능**이 될 때까지 기다립니다.

![엔드포인트 목록에서 상태 열의 대기 중에 빨간 테두리](../../98_image/vpc-endpoint-guide/interface_endpoint_created_pending.png)

### CLI

```bash
# STS Interface Endpoint 생성 (private DNS 켬)
aws ec2 create-vpc-endpoint \
  --vpc-endpoint-type Interface \
  --vpc-id vpc-xxxxxxxx \
  --service-name com.amazonaws.<리전>.sts \
  --subnet-ids subnet-xxxxxxxx \
  --security-group-ids "$EP_SG" \
  --private-dns-enabled \
  --region <리전>

# 확인: 상태와 private DNS (직후에는 pending)
aws ec2 describe-vpc-endpoints \
  --filters Name=vpc-id,Values=vpc-xxxxxxxx Name=service-name,Values=com.amazonaws.<리전>.sts \
  --query 'VpcEndpoints[].[VpcEndpointId,State,PrivateDnsEnabled]' --output text --region <리전>
# 기대: vpce-xxxxxxxx  available  True
```

### 서브넷과 AZ

- Endpoint는 AZ마다 서브넷 하나를 고릅니다. 같은 VPC라면 Endpoint가 없는 AZ의 서브넷에서도 private DNS로 접근할 수 있지만, Endpoint를 둔 AZ에 장애가 나면 접근을 잃습니다.
- 운영 환경에서는 EC2가 있는 AZ를 포함해 2개 이상 AZ에 둡니다. AZ를 늘리면 시간당 요금도 AZ 수만큼 늘어납니다([9. 비용](#9-비용)).

### STS 리전 주소

private DNS는 리전 주소 `sts.<리전>.amazonaws.com`을 Endpoint 사설 IP로 풉니다. AWS SDK·도구 참조 가이드의 `sts_regional_endpoints` 설정 표(확인일 2026-12-21) 기준으로, AWS CLI v2와 SDK for Java 2.x·JavaScript 3.x·Go V2·.NET 4.x 등 새 메이저 버전은 이 설정 없이 항상 리전 주소를 쓰고, Boto3·.NET 3.x·PHP 3.x·Ruby 3.x는 설정 기본값이 `regional`입니다. AWS CLI v1, SDK for Java 1.x·JavaScript 2.x·Go 1.x(V1)는 기본값이 `legacy`라 전역 주소 `sts.amazonaws.com`을 쓰므로, `sts_regional_endpoints = regional`(또는 `AWS_STS_REGIONAL_ENDPOINTS=regional`)로 바꿔야 Endpoint를 거칩니다. 리전을 설정하지 않으면 여러 도구가 전역 주소로 되돌아가므로 리전도 함께 지정합니다([AWS STS Regional endpoints](https://docs.aws.amazon.com/sdkref/latest/guide/feature-sts-regionalized-endpoints.html)). 도구별 설정은 [AssumeRole 가이드 9절](archive/s3_cross_account_assume_role_upload_guide.md#리전-sts-주소-쓰기)에 있습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 6. 보안 그룹 아웃바운드

새 보안 그룹에는 모든 아웃바운드를 허용하는 규칙이 기본으로 있어, 이 규칙을 그대로 두면 아래 설정은 필요 없습니다. 보안 정책에 따라 이 규칙을 지웠다면 Endpoint로 가는 트래픽도 막히므로 필요한 대상만 다시 허용합니다.

> "If your security group has no outbound rules, no outbound traffic is allowed."
> — [Security group rules](https://docs.aws.amazon.com/vpc/latest/userguide/security-group-rules.html) (일부 발췌)

| 대상                       | 프로토콜·포트 | 아웃바운드 대상(Destination)                                 |
|----------------------------|---------------|--------------------------------------------------------------|
| Interface Endpoint(STS 등) | TCP 443       | Endpoint 보안 그룹 `sg-epxxxxxx` (또는 Endpoint 서브넷 CIDR) |
| S3 Gateway Endpoint        | TCP 443       | S3 접두사 목록 `pl-xxxxxxxx` (`com.amazonaws.<리전>.s3`)     |

- 보안 그룹은 상태 기반(stateful)이라 응답 트래픽은 따로 허용하지 않아도 됩니다.
- 접두사 목록을 보안 그룹 규칙에 넣으면 그 목록의 항목 수(가중치)만큼 규칙 수 할당량에 계산됩니다.

### 웹 콘솔

1. 콘솔 → **EC2** → **Security Groups**(보안 그룹) → EC2에 붙은 보안 그룹 선택
2. **Outbound rules**(아웃바운드 규칙) 탭 → **Edit outbound rules**(아웃바운드 규칙 편집)
3. **Add rule**(규칙 추가) → **Type**(유형) **HTTPS** → **Destination**(대상)에서 Endpoint 보안 그룹 선택
4. **Add rule**(규칙 추가) → **Type**(유형) **HTTPS** → **Destination**(대상)에 `com.amazonaws.<리전>.s3`를 입력해 접두사 목록 선택
5. **Save rules**(규칙 저장)

화면 예시: 한국어 콘솔 화면입니다. 빨간 테두리는 누르거나 확인할 항목이고, 계정 ID·리소스 이름·ID는 자리표시자로 가렸습니다. 콘솔 화면은 바뀔 수 있습니다(캡처일 2026-12-16).

→ **2단계** 아웃바운드 규칙이 하나도 없는 보안 그룹

- "이 보안 그룹에는 아웃바운드 규칙이 없습니다."가 보이면 모든 송신이 막힌 상태입니다. **규칙 추가**를 누릅니다.

![아웃바운드 규칙이 없다는 안내와 규칙 추가 단추에 빨간 테두리](../../98_image/vpc-endpoint-guide/sg_outbound_empty.png)

---

→ **3·4단계** 대상 고르기

- 첫 행: **유형** **HTTPS**, **대상**에 Endpoint 보안 그룹
- 둘째 행: **유형** **HTTPS**, **대상** 칸에 `com.amazonaws.<리전>.s3`를 입력하면 **접두사 목록** 아래에 `pl-...` 항목이 나옵니다. `s3express`가 아닌 `s3` 항목을 고릅니다.

![둘째 행 유형 HTTPS와 대상 목록의 S3 접두사 목록 항목에 빨간 테두리](../../98_image/vpc-endpoint-guide/sg_outbound_prefix_list_pick.png)

---

→ **5단계** 두 규칙을 넣고 저장

- 두 행이 모두 HTTPS, TCP 443인지 확인 → **규칙 저장**

![HTTPS 규칙 두 행과 규칙 저장 단추에 빨간 테두리](../../98_image/vpc-endpoint-guide/sg_outbound_rules_two.png)

---

→ 저장 뒤 **아웃바운드 규칙** 탭

- 규칙 2개(Endpoint 보안 그룹 443, S3 접두사 목록 443)가 보이면 됩니다.

![아웃바운드 규칙 탭과 저장된 규칙 두 행에 빨간 테두리](../../98_image/vpc-endpoint-guide/sg_outbound_rules_saved.png)

### CLI

```bash
# S3 접두사 목록 ID 찾기
PL=$(aws ec2 describe-managed-prefix-lists \
  --filters Name=prefix-list-name,Values=com.amazonaws.<리전>.s3 \
  --query 'PrefixLists[0].PrefixListId' --output text --region <리전>)

# 1. Interface Endpoint 보안 그룹으로 가는 443
aws ec2 authorize-security-group-egress --group-id sg-ec2xxxxx \
  --ip-permissions 'IpProtocol=tcp,FromPort=443,ToPort=443,UserIdGroupPairs=[{GroupId=sg-epxxxxxx}]' \
  --region <리전>

# 2. S3 접두사 목록으로 가는 443
aws ec2 authorize-security-group-egress --group-id sg-ec2xxxxx \
  --ip-permissions "IpProtocol=tcp,FromPort=443,ToPort=443,PrefixListIds=[{PrefixListId=$PL}]" \
  --region <리전>

# 확인: 아웃바운드 규칙
aws ec2 describe-security-group-rules --filters Name=group-id,Values=sg-ec2xxxxx \
  --query 'SecurityGroupRules[?IsEgress].[IpProtocol,FromPort,ReferencedGroupInfo.GroupId,PrefixListId]' \
  --output text --region <리전>
# 기대:
# tcp  443  sg-epxxxxxx  None
# tcp  443  None         pl-xxxxxxxx
```

[⬆ 목차로 돌아가기](#목차)

---

## 7. 동작 확인

### 확인 명령

```bash
# EC2 안에서 실행
# 1. STS 리전 주소가 VPC 사설 IP로 풀리는지
getent hosts sts.<리전>.amazonaws.com

# 2. STS로 443 연결이 되는지 (000이면 연결 실패, 다른 숫자면 연결은 됨)
curl -s -o /dev/null -m 10 -w '%{http_code}\n' https://sts.<리전>.amazonaws.com/

# 3. STS 호출
aws sts get-caller-identity --region <리전>

# 4. S3 업로드 (쓰기 권한이 있는 버킷과 경로)
echo test > test.txt
aws s3 cp test.txt s3://<버킷>/<경로>/test-$(date +%s).txt --region <리전>
```

### 단계별로 해 본 결과

인터넷 경로가 없는 서브넷에서, 아웃바운드 규칙이 하나도 없는 보안 그룹을 붙인 EC2로 아래 순서대로 해 본 결과입니다(2026-12-16, 서울 리전).

| 단계 | 설정                                                                                 | DNS(`getent hosts`) | STS·S3 호출 결과                                                                             |
|------|--------------------------------------------------------------------------------------|---------------------|----------------------------------------------------------------------------------------------|
| 1    | Endpoint 없음, 아웃바운드 규칙 없음                                                  | 공인 IP             | `Connect timeout on endpoint URL: "https://sts.<리전>.amazonaws.com/"`, S3는 `upload failed` |
| 2    | STS Interface Endpoint(private DNS)와 S3 Gateway Endpoint 추가, 아웃바운드 규칙 없음 | VPC 사설 IP         | 1단계와 같은 시간 초과                                                                       |
| 3    | 아웃바운드 443 두 줄(Endpoint 보안 그룹, S3 접두사 목록) 추가                        | VPC 사설 IP         | `get-caller-identity`, AssumeRole, `s3 cp` 모두 성공                                         |

- 2단계에서 DNS는 사설 IP로 바뀌었지만 연결은 여전히 시간 초과였습니다. Endpoint를 만든 것만으로는 부족하고, 보안 그룹 아웃바운드가 Endpoint 트래픽에도 적용된다는 뜻입니다.
- 시간 초과(`Connect timeout`)는 권한 문제가 아니라 네트워크 경로 문제입니다. 권한 문제라면 `AccessDenied`처럼 서비스가 응답한 오류가 나옵니다.

### 결과 읽는 법

| 결과                          | 뜻                                                                                              |
|-------------------------------|-------------------------------------------------------------------------------------------------|
| 1번이 공인 IP                 | Interface Endpoint의 private DNS가 꺼져 있거나 VPC DNS 속성이 꺼짐                              |
| 1번이 사설 IP인데 2번이 `000` | EC2 보안 그룹 아웃바운드, Endpoint 보안 그룹 인바운드, NACL 중 하나가 막음                      |
| 3번은 되고 4번만 시간 초과    | S3 Gateway Endpoint가 EC2 서브넷 라우트 테이블에 없거나, 아웃바운드에 S3 접두사 목록 443이 없음 |
| 3·4번이 `AccessDenied`        | 경로는 정상, IAM·버킷·Endpoint 정책 문제                                                        |

[⬆ 목차로 돌아가기](#목차)

---

## 8. Endpoint 정책

Endpoint 정책은 그 Endpoint를 거치는 요청을 한 번 더 제한하는 리소스 정책입니다. 기본값 **전체 액세스**는 제한하지 않으며, 실제 권한은 IAM 정책과 버킷 정책이 정합니다.

S3 Gateway Endpoint를 특정 버킷 경로 업로드만 되게 좁히는 예입니다.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowUploadToOneBucketPath",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::<버킷>/<경로>/*"
    }
  ]
}
```

- `Resource` 예: `arn:aws:s3:::example-backup-bucket/incoming/*`
- 같은 VPC에서 S3를 쓰는 다른 작업(다른 버킷 읽기, 패키지 저장소 등)도 모두 이 정책을 거칩니다. 좁히기 전에 VPC 안의 S3 사용처를 확인합니다.
- 다른 계정 버킷에 올린다면 그 버킷도 `Resource`에 넣어야 합니다.

```bash
# 정책 파일 적용
aws ec2 modify-vpc-endpoint --vpc-endpoint-id vpce-xxxxxxxx \
  --policy-document file://endpoint-policy.json --region <리전>

# 확인
aws ec2 describe-vpc-endpoints --vpc-endpoint-ids vpce-xxxxxxxx \
  --query 'VpcEndpoints[0].PolicyDocument' --output text --region <리전>
```

[⬆ 목차로 돌아가기](#목차)

---

## 9. 비용

| 항목                           | 요금                                                                                                                        |
|--------------------------------|-----------------------------------------------------------------------------------------------------------------------------|
| Gateway Endpoint(S3, DynamoDB) | 추가 요금 없음                                                                                                              |
| Interface Endpoint             | Endpoint를 둔 AZ마다 시간당 요금 + 처리한 GB당 요금([AWS PrivateLink pricing](https://aws.amazon.com/privatelink/pricing/)) |
| NAT Gateway(비교)              | 시간당 요금 + 처리한 GB당 요금                                                                                              |

- STS 호출은 데이터가 매우 적으므로 Interface Endpoint 요금은 대부분 시간당 요금입니다.
- 이미 NAT Gateway가 있는 서브넷이라면 STS는 NAT로 보내도 됩니다. 대량 S3 전송은 NAT 처리 요금이 크므로 Gateway Endpoint를 두는 편이 낫습니다.
- 시험용으로 만든 Interface Endpoint는 쓰지 않을 때 지웁니다([10. 삭제](#10-삭제)).

[⬆ 목차로 돌아가기](#목차)

---

## 10. 삭제

- 웹 콘솔: **VPC** → **Endpoints**(엔드포인트) → Endpoint 선택 → **Actions**(작업) → **Delete VPC endpoints**(VPC 엔드포인트 삭제)
- Gateway Endpoint를 지우면 라우트 테이블의 접두사 목록 경로도 함께 사라집니다.
- Interface Endpoint를 지우면 private DNS도 사라져 서비스 주소가 다시 공인 IP로 풀립니다. 인터넷 경로가 없는 서브넷에서는 그 서비스 호출이 바로 시간 초과가 됩니다.

```bash
aws ec2 delete-vpc-endpoints --vpc-endpoint-ids vpce-xxxxxxxx --region <리전>

# 확인: 상태가 deleted가 되거나 목록에서 사라짐
aws ec2 describe-vpc-endpoints --vpc-endpoint-ids vpce-xxxxxxxx \
  --query 'VpcEndpoints[].State' --output text --region <리전>
```

보안 그룹은 아래 순서로 정리합니다. 다른 보안 그룹 규칙이 가리키고 있거나 Endpoint 네트워크 인터페이스에 붙어 있는 보안 그룹은 지울 수 없습니다.

1. EC2 보안 그룹 아웃바운드에서 Endpoint 보안 그룹·S3 접두사 목록을 가리키는 규칙 삭제
2. Endpoint 삭제(위 명령)와 `deleted` 확인
3. Endpoint 보안 그룹 삭제

```bash
# 1. EC2 보안 그룹 아웃바운드 규칙 삭제 (규칙 ID는 describe-security-group-rules로 확인)
aws ec2 revoke-security-group-egress --group-id sg-ec2xxxxx \
  --security-group-rule-ids sgr-xxxxxxxx sgr-yyyyyyyy --region <리전>

# 3. Endpoint 보안 그룹 삭제
aws ec2 delete-security-group --group-id sg-epxxxxxx --region <리전>
```

[⬆ 목차로 돌아가기](#목차)

---

## 11. 트러블슈팅

| 증상                                                      | 흔한 원인                                                                                      | 확인 방법                                                                         |
|-----------------------------------------------------------|------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------|
| `Connect timeout on endpoint URL` (STS)                   | 인터넷 경로도 STS Interface Endpoint도 없음                                                    | VPC Endpoint 목록에서 `com.amazonaws.<리전>.sts` 확인                             |
| Endpoint를 만들었는데도 시간 초과                         | EC2 보안 그룹에 아웃바운드 규칙이 없거나 443 대상이 빠짐                                       | `describe-security-group-rules`의 아웃바운드 확인([6절](#6-보안-그룹-아웃바운드)) |
| DNS가 공인 IP로 풀림                                      | private DNS 꺼짐, 또는 VPC DNS 호스트 이름 꺼짐                                                | Endpoint의 `PrivateDnsEnabled`, VPC DNS 속성 두 가지                              |
| private DNS를 켜려니 오류                                 | VPC DNS 호스트 이름이나 DNS 확인이 꺼짐                                                        | `modify-vpc-attribute`로 둘 다 켬                                                 |
| STS만 되고 S3 `upload failed`                             | S3 Gateway Endpoint가 EC2 서브넷 라우트 테이블에 없음, 또는 S3 접두사 목록 443 아웃바운드 없음 | 라우트 테이블의 `pl-xxxxxxxx` 경로와 아웃바운드 규칙                              |
| 다른 리전 버킷만 실패                                     | Gateway Endpoint는 같은 리전만                                                                 | 버킷 리전 확인, 다른 리전은 NAT 등 다른 경로                                      |
| 피어링·VPN 너머에서 S3 Gateway Endpoint를 못 씀           | Gateway Endpoint는 VPC 밖으로 확장되지 않음                                                    | 그 VPC에 Endpoint를 만들거나 S3 Interface Endpoint 사용                           |
| 버킷 정책 `aws:SourceIp` 조건에 걸려 `AccessDenied`       | Endpoint를 거치면 원본 IP가 사설 IP가 됨                                                       | `aws:SourceVpce`나 `aws:SourceVpc` 조건으로 바꿈                                  |
| Endpoint 정책을 좁힌 뒤 다른 S3 작업 실패                 | 정책의 `Resource`에 없는 버킷                                                                  | Endpoint 정책에 필요한 버킷 추가                                                  |
| Endpoint를 만든 뒤 같은 VPC의 다른 서버에서 STS 시간 초과 | private DNS로 그 서버도 Endpoint로 가는데 Endpoint 보안 그룹 인바운드가 막음                   | Endpoint 보안 그룹 인바운드에 VPC CIDR나 그 서버의 보안 그룹 추가                 |
| STS 호출 시간 초과(CLI v1·legacy 설정)                    | 전역 STS 주소 `sts.amazonaws.com`을 씀                                                         | `sts_regional_endpoints = regional` 설정                                          |

[⬆ 목차로 돌아가기](#목차)

---

## 12. 확인 범위

아래 내용을 AWS 공식 문서와 대조하고, 일부는 실제 계정에서 실행했습니다(2026-12-16).

| 내용                                                                                              | 확인 결과                                                          |
|---------------------------------------------------------------------------------------------------|--------------------------------------------------------------------|
| Gateway Endpoint는 S3·DynamoDB만, 추가 요금 없음, 같은 리전만                                     | 공식 문서 원문 확인                                                |
| Gateway Endpoint를 VPC 밖(피어링·VPN·Direct Connect·Transit Gateway)에서 못 씀                    | 공식 문서 원문 확인                                                |
| 새 보안 그룹의 아웃바운드 기본값(모든 트래픽 허용), 규칙이 없으면 송신 전부 차단                  | 공식 문서 원문 확인                                                |
| 보안 그룹 아웃바운드가 Endpoint 트래픽에도 적용됨                                                 | 실제 계정 시험(7절 표)                                             |
| 접두사 목록을 보안 그룹 대상으로 쓸 수 있고 가중치만큼 할당량 계산                                | 공식 문서 원문 확인                                                |
| private DNS는 VPC DNS 속성 두 가지가 모두 켜져야 함, DNS 호스트 이름 기본값(기본 VPC 아니면 꺼짐) | 공식 문서 원문 확인                                                |
| 콘솔 "VPC 등" 마법사의 DNS 옵션 두 개가 켜진 채 시작                                              | 한국어 콘솔 화면 확인                                              |
| Interface Endpoint 콘솔 절차, 프라이빗 DNS 기본 켜짐, 정책 기본 전체 액세스                       | 한국어 콘솔 화면 확인, STS Endpoint 실제 생성                      |
| S3 Gateway Endpoint 콘솔 절차, 라우트 테이블 경로 자동 추가, 원본 IP가 사설 IP가 된다는 안내      | 한국어 콘솔 화면 확인, 실제 생성                                   |
| 서비스 리전의 **리전 간 엔드포인트 활성화** 항목                                                  | 한국어 콘솔 화면에서 항목만 확인. 영어 이름과 동작은 확인하지 않음 |
| `Connect timeout`·`upload failed` 메시지, 아웃바운드 두 줄 뒤 성공                                | 실제 계정 시험(AWS CLI v2)                                         |
| private DNS가 VPC 전체에 적용되어 다른 서버의 STS 호출도 Endpoint로 감                            | 공식 문서 설명 기준, 다른 서버 영향은 실제 시험하지 않음           |
| Endpoint 정책 예시(8절)                                                                           | 공식 문서 형식 기준, 실제 계정에 적용하지 않음                     |
| Endpoint 삭제 뒤 DNS가 공인 IP로 돌아감                                                           | 미확인(동작 설명은 private DNS 원리에 따른 것)                     |
| Interface Endpoint 요금 단가                                                                      | 숫자는 적지 않음, 요금 페이지 링크만                               |
| 괄호 밖 영어 콘솔 메뉴 이름                                                                       | 공식 문서 절차 기준, 영어 화면 직접 확인 안 함                     |

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- AWS PrivateLink: [Gateway endpoints for Amazon S3](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html) — ★★★☆☆
- AWS PrivateLink: [Create an interface endpoint](https://docs.aws.amazon.com/vpc/latest/privatelink/create-interface-endpoint.html) — ★★★☆☆
- AWS PrivateLink: [AWS services that integrate with AWS PrivateLink](https://docs.aws.amazon.com/vpc/latest/privatelink/aws-services-privatelink-support.html) — ★★★☆☆
- AWS PrivateLink: [Control access to VPC endpoints using endpoint policies](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-access.html) — ★★★☆☆
- AWS PrivateLink: [AWS PrivateLink pricing](https://aws.amazon.com/privatelink/pricing/) — ★★★☆☆
- Amazon VPC: [Security group rules](https://docs.aws.amazon.com/vpc/latest/userguide/security-group-rules.html) — ★★★☆☆
- Amazon VPC: [DNS attributes for your VPC](https://docs.aws.amazon.com/vpc/latest/userguide/AmazonDNS-concepts.html) — ★★★☆☆
- AWS IAM: [AWS STS and interface VPC endpoints](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_sts_vpce.html) — ★★★☆☆
- [VPC 기본 구성 가이드](vpc_basics_guide.md) — VPC, 서브넷, 라우팅, 보안 그룹, DNS 속성
- [AssumeRole로 다른 계정 S3에 업로드하는 가이드](archive/s3_cross_account_assume_role_upload_guide.md) — 공인 IP 없는 서브넷의 STS·S3 경로
- [버킷 정책으로 다른 계정 S3에 업로드하는 가이드](s3_cross_account_bucket_policy_upload_guide.md) — S3 Gateway Endpoint와 버킷 정책
- [EC2 → S3 백업 운영 팁](s3_backup_tips.md)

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

**마지막 업데이트**: 2026-12-22

© 2026 siasia86. Licensed under CC BY 4.0.
