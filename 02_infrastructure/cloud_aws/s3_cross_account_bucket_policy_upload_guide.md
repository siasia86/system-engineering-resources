# 버킷 정책으로 다른 계정 S3에 업로드하는 가이드

A계정 VPC 안의 EC2가 같은 리전에 있는 B계정 S3 버킷으로 파일을 올리는 구성을 정리합니다. A계정 Role이 B계정 버킷 정책의 허용을 받아 직접 쓰는 방식이며, B계정 Role을 맡아 올리는 방식은 [STS AssumeRole로 다른 계정 S3에 업로드하는 가이드](archive/s3_cross_account_assume_role_upload_guide.md)(보관 문서, 보내는 계정·서버가 많을 때)에 있습니다. EC2 IAM Role, B계정 버킷 정책, A계정 S3 Gateway Endpoint를 조합하는 기본 방법과 보안 보완 사항을 설명하고, 작업 빈도에 따른 대안, 트러블슈팅, 비용을 함께 다룹니다. 삭제·변조 방지와 복제처럼 업로드 밖의 운영 내용은 맨 끝 [13. 기타 사항](#13-기타-사항)에 모았습니다. 설정 단계는 웹 콘솔과 AWS CLI 두 방법으로 설명합니다.

## 목차

| 섹션                                                                                                                                                                     |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [1. 개요](#1-개요) / [2. A계정: S3 Gateway Endpoint 생성](#2-a계정-s3-gateway-endpoint-생성) / [3. A계정: 업로드 Role 만들기와 연결](#3-a계정-업로드-role-만들기와-연결) |
| [4. B계정: 버킷 만들기와 버킷 정책](#4-b계정-버킷-만들기와-버킷-정책) / [5. A계정: VPC Endpoint 정책 (선택)](#5-a계정-vpc-endpoint-정책-선택) / [6. 테스트](#6-테스트)   |
| [7. 보안 보완 사항](#7-보안-보완-사항) / [8. 작업 유형별 선택](#8-작업-유형별-선택) / [9. 트러블슈팅](#9-트러블슈팅) / [10. 비용](#10-비용)                              |
| [11. 확인 체크리스트](#11-확인-체크리스트) / [12. 확인 범위](#12-확인-범위) / [13. 기타 사항](#13-기타-사항)                                                             |

---

## 1. 개요

### 구성 요소

| 구성 요소                      | 위치      | 역할                                                          |
|--------------------------------|-----------|---------------------------------------------------------------|
| EC2 IAM Role(Instance Profile) | A계정     | EC2에 임시 자격증명을 주고, B계정 버킷에 쓸 권한을 허용합니다 |
| 버킷 정책                      | B계정     | A계정의 업로드 Role이 버킷에 쓰는 것을 허용합니다             |
| S3 버킷                        | B계정     | 업로드한 객체를 받습니다                                      |
| S3 Gateway Endpoint            | A계정 VPC | 같은 리전 S3 트래픽을 NAT Gateway나 인터넷 없이 보냅니다      |
| VPC Endpoint 정책(선택)        | A계정 VPC | Endpoint를 거쳐 갈 수 있는 S3 범위를 제한합니다               |

### 전제

- A계정에 업로드할 EC2가 이미 실행 중이고, EC2에 AWS CLI v2가 설치되어 있습니다(Amazon Linux 2023은 기본 포함).
- A계정 EC2와 B계정 버킷은 같은 리전에 둡니다. S3 Gateway Endpoint는 같은 리전 버킷에만 쓰입니다.
- 그 밖의 리소스(S3 Gateway Endpoint, A계정 업로드 Role, B계정 버킷과 버킷 정책)는 이 문서에서 새로 만듭니다. 이미 있는 Role·버킷을 쓰는 방법은 3·4절에 있습니다.

### 구성도

```
┌───────────────────────────┐          ┌───────────────────────────┐
│  Account-A (region R)     │          │  Account-B (region R)     │
│                           │          │                           │
│  EC2 (VPC CIDR)           │          │  S3 Bucket                │
│    │  (IAM Role)          │          │                           │
│    v                      │          │                           │
│  S3 Gateway Endpoint      │ ───────> │  Bucket Policy            │
│  (vpce-xxxx)              │          │    (Allow Role + VPCE)    │
└───────────────────────────┘          └───────────────────────────┘
```

### 설정 순서

버킷 정책이 Endpoint ID와 Role ARN을 가리키므로 아래 순서로 진행합니다.

| 순서 | 계정  | 작업                                | 앞 단계가 필요한 이유                                      |
|------|-------|-------------------------------------|------------------------------------------------------------|
| 2    | A계정 | S3 Gateway Endpoint 만들기          | 없음                                                       |
| 3    | A계정 | 업로드 Role 만들기, 기존 EC2에 연결 | 없음                                                       |
| 4    | B계정 | 버킷 만들기, 버킷 정책              | 정책 Principal이 3의 Role, 조건이 2의 Endpoint ID를 가리킴 |
| 5    | A계정 | VPC Endpoint 정책(선택)             | 2의 Endpoint에 붙임                                        |
| 6    | A계정 | 테스트                              | 2~4가 끝나야 업로드됨                                      |

- 버킷을 SSE-KMS로 암호화한다면 4보다 먼저 B계정 KMS 키를 준비합니다([KMS 키 준비](#kms-키-준비)). 버킷 기본 암호화에 키 ARN이 필요합니다.
- AssumeRole 방식에서 바꾸는 경우는 순서가 다릅니다([AssumeRole 방식에서 옮길 때](#assumerole-방식에서-옮길-때)).

### 장점과 주의점

| 관점           | 판단      | 근거와 보완                                                                                                                                               |
|----------------|-----------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|
| 키 관리        | 장점      | EC2 Instance Profile의 임시 자격증명을 쓰므로 장기 Access Key를 서버에 두지 않습니다. IMDSv2를 강제해 자격증명 탈취 경로를 줄입니다                       |
| 네트워크·비용  | 장점      | Gateway Endpoint는 추가 요금이 없고, 같은 리전 S3 트래픽을 NAT Gateway 없이 보냅니다                                                                      |
| 양쪽 정책      | 필수      | 계정 간 접근은 A계정 IAM 정책과 B계정 버킷 정책이 모두 허용해야 합니다                                                                                    |
| Principal 범위 | 주의      | `arn:aws:iam::<A계정 ID>:root`는 A계정에서 S3 권한을 가진 모든 사용자와 Role을 허용합니다. 업로드 Role ARN으로 좁힙니다                                   |
| 권한 범위      | 주의      | 업로드만 한다면 `s3:PutObject`로 충분합니다. 읽기가 필요할 때만 `GetObject`·`ListBucket`을 더합니다                                                       |
| 객체 소유권    | 확인 필요 | 버킷이 ACL 사용(Object writer) 설정이면 A계정이 업로드한 객체를 A계정이 소유합니다. `BucketOwnerEnforced`인지 확인합니다                                  |
| KMS 암호화     | 확인 필요 | B 버킷이 SSE-KMS를 쓰면 고객 관리 키의 키 정책과 A Role의 KMS 권한이 모두 필요합니다. AWS 관리 키 `aws/s3`로 암호화한 객체는 계정 간에 공유할 수 없습니다 |
| Endpoint 정책  | 주의      | 버킷 하나만 허용하면 같은 VPC의 다른 S3 접근이 함께 막힙니다                                                                                              |

### 자리표시자

예시의 `<...>` 값과 `-xxxxxxxx` 값은 실제 환경에 맞게 바꿉니다.

| 자리표시자                                      | 뜻                                      | 예                          |
|-------------------------------------------------|-----------------------------------------|-----------------------------|
| `<리전>`                                        | A계정 VPC와 B계정 버킷이 함께 있는 리전 | `us-east-1`                 |
| `<VPC CIDR>`                                    | EC2가 속한 A계정 VPC의 CIDR             | `10.0.0.0/16`               |
| `<A계정 ID>`, `<B계정 ID>`                      | 12자리 AWS 계정 ID                      | `111122223333`              |
| `<업로드 Role>`                                 | EC2에 연결한 A계정 IAM Role 이름        | `s3-cross-account-uploader` |
| `<B계정 버킷>`                                  | B계정 S3 버킷 이름                      | `amzn-s3-demo-bucket`       |
| `<업로드 경로>`                                 | 업로드를 허용할 접두사                  | `incoming`                  |
| `vpc-xxxxxxxx`, `rtb-xxxxxxxx`, `vpce-xxxxxxxx` | VPC, 라우트 테이블, Endpoint ID         | 콘솔이나 CLI 조회 결과      |

🔵 콘솔 메뉴 이름은 영어 콘솔 이름을 먼저 적고 괄호에 한국어 콘솔 이름을 적었습니다(예: **Permissions**(권한) 탭). 화면 구성과 번역은 바뀔 수 있으므로 위치나 이름이 다르면 AWS 문서의 현재 절차를 확인합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 2. A계정: S3 Gateway Endpoint 생성

### 웹 콘솔

1. A계정 콘솔 → **VPC** → **Endpoints**(엔드포인트) → **Create endpoint**(엔드포인트 생성)
2. **Service category**(서비스 카테고리)에서 **AWS services**(AWS 서비스) 선택 → **Services**(서비스)에서 `s3`로 검색해 `com.amazonaws.<리전>.s3` 중 **Type**(유형)이 **Gateway**인 행 선택
3. **VPC**에서 EC2가 속한 VPC 선택 → **Route tables**(라우팅 테이블)에서 EC2가 속한 서브넷의 라우트 테이블을 모두 체크
4. **Policy**(정책)는 **Full access**(전체 액세스) 기본값 유지. 제한이 필요하면 [5. A계정: VPC Endpoint 정책](#5-a계정-vpc-endpoint-정책-선택)의 방식 2 참고
5. **Create endpoint**(엔드포인트 생성)

#### 화면 예시

한국어 콘솔 화면입니다. 빨간 테두리는 누르거나 확인할 항목이고, 계정 ID·리소스 이름·ID·리전은 자리표시자로 가렸습니다. 콘솔 화면은 바뀔 수 있습니다(캡처일 2026-12-14).

→ **2단계** **Services**(서비스) 목록

- `s3`로 검색 → `com.amazonaws.<리전>.s3` 중 **Type**(유형)이 **Gateway**인 행 선택

![엔드포인트 생성 화면의 서비스 목록에서 유형이 Gateway인 s3 서비스 행에 빨간 테두리](../../98_image/s3-cross-account-bucket-policy-upload-guide/vpc_endpoint_s3_gateway_service.png)

---

→ **3단계** **Route tables**(라우팅 테이블)

- EC2가 속한 서브넷의 라우트 테이블 행 체크(그림은 체크하기 전 상태)

![라우팅 테이블 목록 행에 빨간 테두리](../../98_image/s3-cross-account-bucket-policy-upload-guide/vpc_endpoint_s3_gateway_route_table.png)

### CLI

```bash
# VPC ID 확인
aws ec2 describe-vpcs \
  --filters "Name=cidr,Values=<VPC CIDR>" \
  --query "Vpcs[].VpcId" --output text \
  --region <리전>

# EC2가 속한 서브넷의 라우트 테이블 확인
aws ec2 describe-route-tables \
  --filters "Name=vpc-id,Values=vpc-xxxxxxxx" \
  --query "RouteTables[].[RouteTableId,Associations[].SubnetId]" \
  --output table \
  --region <리전>

# Gateway Endpoint 생성
aws ec2 create-vpc-endpoint \
  --vpc-id vpc-xxxxxxxx \
  --service-name com.amazonaws.<리전>.s3 \
  --route-table-ids rtb-xxxxxxxx \
  --region <리전>

# 확인: Endpoint 유형·상태와 연결한 라우트 테이블
aws ec2 describe-vpc-endpoints \
  --filters Name=vpc-id,Values=vpc-xxxxxxxx Name=service-name,Values=com.amazonaws.<리전>.s3 \
  --query 'VpcEndpoints[].[VpcEndpointId,VpcEndpointType,State,RouteTableIds[0]]' --output text \
  --region <리전>
# 기대: vpce-xxxxxxxx  Gateway  available  rtb-xxxxxxxx

# 확인: 라우트 테이블에 S3 prefix list 경로가 생겼는지
aws ec2 describe-route-tables --route-table-ids rtb-xxxxxxxx \
  --query "RouteTables[].Routes[?GatewayId=='vpce-xxxxxxxx'].[DestinationPrefixListId,State]" \
  --output text --region <리전>
# 기대: pl-xxxxxxxx  active
```

- `--route-table-ids`에는 EC2가 속한 서브넷의 라우트 테이블을 모두 넣습니다. 빠진 라우트 테이블의 서브넷은 Endpoint를 거치지 않습니다. 위 조회 결과의 어느 행에도 EC2 서브넷 ID가 없으면 그 서브넷은 VPC의 기본(main) 라우트 테이블을 씁니다.
- 생성하면 라우트 테이블에 S3 prefix list(`pl-xxxxxxxx`) 경로가 자동으로 추가됩니다.

**원문 인용과 풀이**

> "There is no additional charge for using gateway endpoints."
> — [AWS PrivateLink: Gateway endpoints for Amazon S3](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html)

Gateway Endpoint 자체에는 시간당 요금이나 데이터 처리 요금이 붙지 않습니다. 자세한 비교는 [10. 비용](#10-비용)에 있습니다.

> "A gateway endpoint is available only in the Region where you created it."
> — [AWS PrivateLink: Gateway endpoints for Amazon S3](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html)

A계정 VPC와 B계정 버킷이 같은 리전에 있어야 Gateway Endpoint를 거칩니다. 버킷이 다른 리전에 있으면 요청은 Endpoint를 거치지 않으므로 NAT Gateway 같은 다른 경로가 필요합니다.

> "Endpoint connections cannot be extended out of a VPC."
> — [AWS PrivateLink: Gateway endpoints for Amazon S3](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html)

Gateway Endpoint는 만든 VPC 안의 리소스만 씁니다. 피어링으로 연결된 다른 VPC, VPN·Direct Connect로 연결된 온프레미스, Transit Gateway 너머에서는 이 Endpoint로 S3에 갈 수 없습니다. 업로드하는 EC2가 있는 VPC에 Endpoint를 만듭니다.

EC2 보안 그룹의 아웃바운드 규칙을 기본값(모든 트래픽 허용)에서 좁혔다면, S3 접두사 목록(`com.amazonaws.<리전>.s3`, `pl-xxxxxxxx`)으로 가는 HTTPS(443) 아웃바운드도 허용해야 합니다. 보안 그룹 아웃바운드는 Endpoint로 가는 트래픽에도 적용되므로, 규칙이 없으면 Endpoint를 만들어도 연결 시간 초과가 납니다.

```bash
# A계정: EC2 보안 그룹에 S3 접두사 목록으로 가는 443 허용 (아웃바운드를 좁혔을 때만)
PL=$(aws ec2 describe-managed-prefix-lists \
  --filters Name=prefix-list-name,Values=com.amazonaws.<리전>.s3 \
  --query 'PrefixLists[0].PrefixListId' --output text --region <리전>)
aws ec2 authorize-security-group-egress --group-id sg-xxxxxxxx \
  --ip-permissions "IpProtocol=tcp,FromPort=443,ToPort=443,PrefixListIds=[{PrefixListId=$PL}]" \
  --region <리전>

# 확인: 아웃바운드 규칙
aws ec2 describe-security-group-rules --filters Name=group-id,Values=sg-xxxxxxxx \
  --query 'SecurityGroupRules[?IsEgress].[IpProtocol,FromPort,CidrIpv4,PrefixListId]' \
  --output text --region <리전>
# 기대: -1  -1  0.0.0.0/0  None (기본 규칙) 또는 tcp  443  None  pl-xxxxxxxx
```

웹 콘솔에서는 A계정 **EC2** → **Security Groups**(보안 그룹) → EC2 보안 그룹 → **Outbound rules**(아웃바운드 규칙) 탭 → **Edit outbound rules**(아웃바운드 규칙 편집) → **Add rule**(규칙 추가)에서 아래처럼 넣고 **Save rules**(규칙 저장)를 누릅니다.

- **Type**(유형): **HTTPS**
- **Destination**(대상): `com.amazonaws.<리전>.s3`를 입력하면 **Prefix lists**(접두사 목록) 아래에 `pl-...` 항목이 나옵니다. `s3express`가 아닌 `s3` 항목을 고릅니다.

화면 예시: 한국어 콘솔 화면입니다. 빨간 테두리는 고르거나 확인할 항목이고, 보안 그룹 ID는 자리표시자로 가렸습니다. 첫 행은 다른 구성(STS Interface Endpoint)에서 쓰는 규칙으로, 이 방식에는 필요 없습니다. 콘솔 화면은 바뀔 수 있습니다(캡처일 2026-12-16).

![아웃바운드 규칙 편집 화면에서 유형 HTTPS와 대상 목록의 S3 접두사 목록 항목에 빨간 테두리](../../98_image/s3-cross-account-bucket-policy-upload-guide/sg_outbound_prefix_list_pick.png)

- 보안 그룹 아웃바운드 화면과 단계는 [VPC Endpoint 가이드 6절](vpc_endpoint_guide.md#6-보안-그룹-아웃바운드)에 더 자세히 있습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 3. A계정: 업로드 Role 만들기와 연결

이미 실행 중인 A계정 EC2에 연결할 업로드 Role을 새로 만들고, B계정 버킷에 쓰는 권한을 줍니다. 4절 버킷 정책의 Principal이 이 Role ARN을 가리키므로 버킷 정책보다 먼저 만듭니다. EC2에 이미 다른 Role이 연결되어 있다면 [EC2에 이미 Role이 있을 때](#ec2에-이미-role이-있을-때)를 봅니다.

### 권한 정책

4절 버킷 정책과 같은 범위(`s3:PutObject`, 업로드 경로)로 맞춥니다.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "UploadToAccountBBucket",
      "Effect": "Allow",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::<B계정 버킷>/<업로드 경로>/*"
    }
  ]
}
```

예: `<B계정 버킷>`이 `amzn-s3-demo-bucket`, `<업로드 경로>`가 `incoming`이면 `"Resource": "arn:aws:s3:::amzn-s3-demo-bucket/incoming/*"`입니다. 끝의 `/*`는 그 경로 아래의 모든 객체를 뜻하며, 경로 앞에 `/`를 더 붙이지 않습니다.

B 버킷이 SSE-KMS(고객 관리 키)를 쓰면 같은 Role에 KMS 권한도 더합니다. 자세한 내용은 [KMS 암호화](#kms-암호화)에 있습니다.

### 웹 콘솔

1. A계정 콘솔 → **IAM** → **Roles**(역할) → **Create role**(역할 생성)
2. **Trusted entity type**(신뢰할 수 있는 엔터티 유형) **AWS service**(AWS 서비스) → **Use case**(사용 사례)에서 **EC2** 선택 → **Next**(다음)
3. **Add permissions**(권한 추가)에서 **Create inline policy**(인라인 정책 생성) 선택 → 편집 영역의 기본 내용을 위 정책으로 바꿈(B 버킷이 SSE-KMS면 [KMS 암호화](#kms-암호화)의 A계정 정책도 더함) → **Next**(다음)
4. **Role name**(역할 이름)에 `<업로드 Role>` 입력 → **Create role**(역할 생성)
5. **EC2** → **Instances**(인스턴스) → 대상 인스턴스 선택 → **Actions**(작업) → **Security**(보안) → **Modify IAM role**(IAM 역할 수정) → **IAM role**(IAM 역할)에서 `<업로드 Role>` 선택 → **Update IAM role**(IAM 역할 업데이트)
6. **EC2** → **Instances**(인스턴스) → 5단계와 같은 인스턴스 선택 → **Actions**(작업) → **Instance settings**(인스턴스 설정) → **Modify instance metadata options**(인스턴스 메타데이터 옵션 수정) → **IMDSv2**를 **Required**(필수)로, 같은 인스턴스의 컨테이너가 IMDS를 쓰지 않으면 **HTTP PUT response hop limit**(HTTP PUT 응답 홉 제한)을 `1`로(Amazon Linux 2023 기본값은 2) → **Save**(저장)

- 3단계 화면에 **Create inline policy**(인라인 정책 생성)가 없으면 정책을 고르지 않고 **Next**(다음)로 넘어가 Role을 만든 뒤, Role의 **Permissions**(권한) 탭 → **Add permissions**(권한 추가) → **Create inline policy**(인라인 정책 생성) → **JSON**에서 더합니다([EC2에 이미 Role이 있을 때](#ec2에-이미-role이-있을-때)의 화면과 같음).
- 콘솔에서 EC2용 Role을 만들면 같은 이름의 Instance Profile이 자동으로 생기므로 5단계 목록에 바로 나옵니다.

#### 화면 예시

한국어 콘솔 화면입니다. 빨간 테두리는 누르거나 확인할 항목이고, 계정 ID·리소스 이름·ID·리전은 자리표시자로 가렸습니다. 정책의 버킷 이름과 경로는 예시 값입니다. 콘솔 화면은 바뀔 수 있습니다(캡처일 2026-12-14·15).

→ **2단계** **Select trusted entity**(신뢰할 수 있는 엔터티 선택)

- **Trusted entity type**(신뢰할 수 있는 엔터티 유형): **AWS service**(AWS 서비스)
- **Use case**(사용 사례): **EC2** 선택 → **Next**(다음)

![역할 생성 화면에서 AWS 서비스 유형과 EC2 사용 사례에 빨간 테두리](../../98_image/s3-cross-account-bucket-policy-upload-guide/iam_create_role_ec2_service.png)

---

→ **3단계** **Add permissions**(권한 추가)

- **Create inline policy**(인라인 정책 생성) 선택
- 정책 편집 영역: 기본 내용을 위 정책으로 바꿈 → **Next**(다음)

![역할 생성의 권한 추가 화면에서 인라인 정책 생성 선택과 정책 편집 영역에 빨간 테두리](../../98_image/s3-cross-account-bucket-policy-upload-guide/iam_create_role_ec2_inline_policy.png)

복사할 권한 정책(편집 영역의 기본 내용을 모두 지우고 붙여 넣음):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "UploadToAccountBBucket",
      "Effect": "Allow",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::<B계정 버킷>/<업로드 경로>/*"
    }
  ]
}
```

예: `<B계정 버킷>`이 `amzn-s3-demo-bucket`, `<업로드 경로>`가 `incoming`이면 `"Resource": "arn:aws:s3:::amzn-s3-demo-bucket/incoming/*"`입니다. 끝의 `/*`는 그 경로 아래의 모든 객체를 뜻하며, 경로 앞에 `/`를 더 붙이지 않습니다.

---

→ **5단계** **Instances**(인스턴스) 목록

- 대상 인스턴스 선택 → **Actions**(작업)
- **Security**(보안)
- **Modify IAM role**(IAM 역할 수정)

![인스턴스 목록에서 작업 버튼, 보안 메뉴, IAM 역할 수정 항목에 빨간 테두리](../../98_image/s3-cross-account-bucket-policy-upload-guide/ec2_actions_security_modify_iam_role.png)

---

→ **5단계** **Modify IAM role**(IAM 역할 수정)

- **IAM role**(IAM 역할): 목록에서 `<업로드 Role>` 선택. 그림은 고르기 전 상태입니다
- **Update IAM role**(IAM 역할 업데이트)

![IAM 역할 수정 화면에서 IAM 역할 선택 목록과 IAM 역할 업데이트 버튼에 빨간 테두리](../../98_image/s3-cross-account-bucket-policy-upload-guide/ec2_modify_iam_role.png)

---

→ **6단계** **Instances**(인스턴스) 목록

- 5단계와 같은 인스턴스 선택 → **Actions**(작업)
- **Instance settings**(인스턴스 설정)
- 하위 메뉴 맨 아래의 **Modify instance metadata options**(인스턴스 메타데이터 옵션 수정)

![인스턴스 목록에서 작업 버튼, 인스턴스 설정 메뉴, 인스턴스 메타데이터 옵션 수정 항목에 빨간 테두리](../../98_image/s3-cross-account-bucket-policy-upload-guide/ec2_actions_instance_settings_metadata.png)

---

→ **6단계** **Modify instance metadata options**(인스턴스 메타데이터 옵션 수정)

- **IMDSv2**: **Required**(필수)
- **HTTP PUT response hop limit**(HTTP PUT 응답 홉 제한): 같은 인스턴스의 컨테이너가 IMDS를 쓰지 않으면 `1`
- **Save**(저장)

![인스턴스 메타데이터 옵션 수정 창에서 IMDSv2 필수, HTTP PUT 응답 홉 제한 입력칸, 저장 버튼에 빨간 테두리](../../98_image/s3-cross-account-bucket-policy-upload-guide/ec2_instance_metadata_options.png)

### CLI

EC2가 이 Role을 맡을 수 있게 하는 신뢰 정책입니다. `ec2-trust.json`으로 저장합니다.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "ec2.amazonaws.com" },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

```bash
# A계정 자격증명으로 실행
# 1. Role 만들기
aws iam create-role \
  --role-name <업로드 Role> \
  --assume-role-policy-document file://ec2-trust.json

# 확인: EC2가 맡을 수 있는 Role인지
aws iam get-role --role-name <업로드 Role> \
  --query 'Role.AssumeRolePolicyDocument.Statement[].Principal.Service' --output text
# 기대: ec2.amazonaws.com

# 2. 위 정책을 upload-policy.json에 저장하고 인라인 정책으로 추가
aws iam put-role-policy \
  --role-name <업로드 Role> \
  --policy-name cross-account-s3-upload \
  --policy-document file://upload-policy.json

# 확인: 인라인 정책 내용
aws iam get-role-policy --role-name <업로드 Role> --policy-name cross-account-s3-upload \
  --query 'PolicyDocument.Statement[].[Action,Resource]' --output text
# 기대: s3:PutObject  arn:aws:s3:::<B계정 버킷>/<업로드 경로>/*

# 3. Instance Profile을 만들고 Role 넣기 (콘솔에서는 자동)
aws iam create-instance-profile --instance-profile-name <업로드 Role>
aws iam add-role-to-instance-profile \
  --instance-profile-name <업로드 Role> \
  --role-name <업로드 Role>

# 확인: Instance Profile에 Role이 들어갔는지
aws iam get-instance-profile --instance-profile-name <업로드 Role> \
  --query 'InstanceProfile.Roles[].RoleName' --output text
# 기대: <업로드 Role>

# 4. 실행 중인 EC2에 연결
aws ec2 associate-iam-instance-profile \
  --instance-id i-xxxxxxxxxxxxxxxxx \
  --iam-instance-profile Name=<업로드 Role>

# 확인: EC2에 연결됐는지 (직후에는 associating)
aws ec2 describe-iam-instance-profile-associations \
  --filters Name=instance-id,Values=i-xxxxxxxxxxxxxxxxx \
  --query 'IamInstanceProfileAssociations[].[State,IamInstanceProfile.Arn]' --output text
# 기대: associated  arn:aws:iam::<A계정 ID>:instance-profile/<업로드 Role>

# 5. IMDSv2 강제, 홉 제한 1 (같은 인스턴스의 컨테이너가 IMDS를 쓰면 2)
aws ec2 modify-instance-metadata-options \
  --instance-id i-xxxxxxxxxxxxxxxxx \
  --http-tokens required \
  --http-put-response-hop-limit 1 \
  --http-endpoint enabled

# 확인: IMDSv2 필수, 홉 제한 (직후에는 pending)
aws ec2 describe-instances --instance-ids i-xxxxxxxxxxxxxxxxx \
  --query 'Reservations[].Instances[].MetadataOptions.[State,HttpTokens,HttpPutResponseHopLimit,HttpEndpoint]' \
  --output text
# 기대: applied  required  1  enabled
```

**원문 인용과 풀이**

> "the instance profile is created for you with the same name as the role."
> — [Create a role to give permissions to an AWS service](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-service.html) (일부 발췌)

콘솔은 Role과 같은 이름의 Instance Profile을 자동으로 만들고, CLI로 만들 때는 위 3번처럼 따로 만듭니다. EC2에 연결하는 대상은 Role이 아니라 Instance Profile입니다.

### EC2에 이미 Role이 있을 때

> "You can only attach one IAM role to an instance"
> — [IAM roles for Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-roles-for-amazon-ec2.html) (일부 발췌)

인스턴스 하나에는 Role을 하나만 연결할 수 있습니다. 이미 다른 Role이 연결되어 있다면 새 Role로 바꾸지 말고, 연결된 Role에 위 정책을 인라인 정책으로 더합니다. 이 경우 4절 버킷 정책의 `<업로드 Role>`에는 이미 연결된 Role 이름을 씁니다.

1. **EC2** → **Instances**(인스턴스) → 대상 인스턴스 선택 → 아래 **Security**(보안) 탭에서 **IAM Role**(IAM 역할) 이름 확인
2. **IAM** → **Roles**(역할) → 그 Role 선택 → **Permissions**(권한) 탭 → **Add permissions**(권한 추가) → **Create inline policy**(인라인 정책 생성) → **JSON** → 위 정책 붙여넣기 → 정책 이름(예: `cross-account-s3-upload`) → **Create policy**(정책 생성)
3. 위 웹 콘솔 6단계처럼 IMDSv2를 확인

#### 화면 예시

한국어 콘솔 화면입니다. 빨간 테두리는 누르거나 확인할 항목이고, 계정 ID·리소스 이름·ID·리전은 자리표시자로 가렸습니다. 콘솔 화면은 바뀔 수 있습니다(캡처일 2026-12-14).

→ **2단계** **Permissions**(권한) 탭

- **Add permissions**(권한 추가)
- **Create inline policy**(인라인 정책 생성)

![역할 권한 탭에서 권한 추가 메뉴와 인라인 정책 생성 항목에 빨간 테두리](../../98_image/s3-cross-account-bucket-policy-upload-guide/iam_role_create_inline_policy.png)

---

→ **2단계** 정책 편집기

- **JSON**
- 정책 편집 영역: 위 정책 붙여넣기

![정책 생성 화면에서 JSON 전환 버튼과 정책 편집 영역에 빨간 테두리](../../98_image/s3-cross-account-bucket-policy-upload-guide/iam_inline_policy_json_editor.png)

복사할 권한 정책(3절 권한 정책과 같음, 편집 영역의 기본 내용을 모두 지우고 붙여 넣음):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "UploadToAccountBBucket",
      "Effect": "Allow",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::<B계정 버킷>/<업로드 경로>/*"
    }
  ]
}
```

예: `<B계정 버킷>`이 `amzn-s3-demo-bucket`, `<업로드 경로>`가 `incoming`이면 `"Resource": "arn:aws:s3:::amzn-s3-demo-bucket/incoming/*"`입니다. 끝의 `/*`는 그 경로 아래의 모든 객체를 뜻하며, 경로 앞에 `/`를 더 붙이지 않습니다.

#### CLI

```bash
# A계정 자격증명으로 실행: 인스턴스에 연결된 Instance Profile 확인
aws ec2 describe-iam-instance-profile-associations \
  --filters Name=instance-id,Values=i-xxxxxxxxxxxxxxxxx \
  --query 'IamInstanceProfileAssociations[].IamInstanceProfile.Arn' --output text

# Instance Profile에 들어 있는 Role 이름 확인
aws iam get-instance-profile --instance-profile-name <Instance Profile 이름> \
  --query 'InstanceProfile.Roles[].RoleName' --output text
```

- 확인한 Role에 `put-role-policy`로 위 정책을 더합니다.
- `replace-iam-instance-profile-association`으로 새 Role로 교체하면 기존 Role의 권한이 사라져, 그 Role을 쓰던 다른 작업이 멈출 수 있습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 4. B계정: 버킷 만들기와 버킷 정책

업로드를 받을 B계정 버킷을 만들고, 3절에서 만든 Role만 쓸 수 있도록 버킷 정책을 붙입니다. 이미 있는 버킷을 쓴다면 [기존 버킷을 쓸 때](#기존-버킷을-쓸-때)를 봅니다.

### 버킷 만들기

#### 웹 콘솔

1. B계정 콘솔 → 리전 선택기에서 **A계정 VPC와 같은 리전** 선택 → **S3** → **Create bucket**(버킷 만들기)
2. **General configuration**(일반 구성): **Bucket type**(버킷 유형) **General purpose**(범용) → **Bucket name**(버킷 이름)에 `<B계정 버킷>` 입력
3. **Object Ownership**(객체 소유권) **ACLs disabled (recommended)**(ACL 비활성화됨(권장))와 **Block all public access**(모든 퍼블릭 액세스 차단) 체크가 기본으로 켜져 있는지 확인
4. **Default encryption**(기본 암호화)는 기본값 **SSE-S3** 그대로 둠. SSE-KMS를 쓰려면 [KMS 암호화](#kms-암호화)를 먼저 봄
5. 나머지는 기본값 그대로 두고 **Create bucket**(버킷 만들기)

- 화면에 **버킷 네임스페이스** 항목이 보이면 **글로벌 네임스페이스**를 고릅니다. 이 문서의 버킷 ARN·정책 예시는 글로벌 네임스페이스 버킷 이름을 기준으로 합니다.

#### 화면 예시

한국어 콘솔 화면입니다. 빨간 테두리는 누르거나 확인할 항목이고, 리전은 자리표시자로 가렸습니다. 버킷 이름은 예시 값입니다. 콘솔 화면은 바뀔 수 있습니다(캡처일 2026-12-15).

→ **2단계** **General configuration**(일반 구성)

- **Bucket type**(버킷 유형): **General purpose**(범용)
- **Bucket name**(버킷 이름): `<B계정 버킷>` 입력

![버킷 만들기 화면의 일반 구성에서 범용 버킷 유형과 버킷 이름 입력칸에 빨간 테두리](../../98_image/s3-cross-account-bucket-policy-upload-guide/s3_create_bucket_general.png)

---

→ **3단계** **Object Ownership**(객체 소유권), **Block Public Access**(퍼블릭 액세스 차단)

- **ACLs disabled (recommended)**(ACL 비활성화됨(권장)) 선택 확인
- **Block all public access**(모든 퍼블릭 액세스 차단) 체크 확인

![버킷 만들기 화면에서 ACL 비활성화됨(권장)과 모든 퍼블릭 액세스 차단 체크 상자에 빨간 테두리](../../98_image/s3-cross-account-bucket-policy-upload-guide/s3_create_bucket_ownership_public_access.png)

#### CLI

```bash
# B계정 자격증명으로 실행 (us-east-1이면 --create-bucket-configuration을 뺌)
aws s3api create-bucket \
  --bucket <B계정 버킷> \
  --region <리전> \
  --create-bucket-configuration LocationConstraint=<리전>

# 확인: 버킷이 생겼고 리전이 맞는지
aws s3api get-bucket-location --bucket <B계정 버킷> --output text
# 기대: <리전> (us-east-1이면 None)

# 확인: 새 버킷 기본값(객체 소유권, 기본 암호화)
aws s3api get-bucket-ownership-controls --bucket <B계정 버킷> \
  --query 'OwnershipControls.Rules[0].ObjectOwnership' --output text
# 기대: BucketOwnerEnforced
aws s3api get-bucket-encryption --bucket <B계정 버킷> \
  --query 'ServerSideEncryptionConfiguration.Rules[0].ApplyServerSideEncryptionByDefault.SSEAlgorithm' --output text
# 기대: AES256 (SSE-S3)
```

- 새 범용 버킷은 ACL 비활성화(`BucketOwnerEnforced`), 퍼블릭 액세스 차단 네 항목, SSE-S3 기본 암호화가 기본값이라 따로 설정할 것이 없습니다.

> "Regions outside of `us-east-1` require the appropriate `LocationConstraint` to be specified"
> — [AWS CLI: create-bucket](https://docs.aws.amazon.com/cli/latest/reference/s3api/create-bucket.html) (일부 발췌)

`us-east-1`이 아닌 리전에 버킷을 만들 때는 `--create-bucket-configuration LocationConstraint=<리전>`을 함께 줍니다.

### 기존 버킷을 쓸 때

이미 있는 B계정 버킷에 올린다면 버킷을 만드는 대신 객체 소유권을 확인합니다.

1. B계정 콘솔 → **S3** → 대상 버킷 선택
2. **Permissions**(권한) 탭 → **Object Ownership**(객체 소유권)이 **Bucket owner enforced**(버킷 소유자 적용)인지 확인(다르면 [객체 소유권](#객체-소유권) 참고)
3. 🔴 같은 탭의 **Bucket policy**(버킷 정책)에 이미 문장이 있으면 지우지 않고, 아래 정책의 문장만 기존 `Statement` 배열에 더합니다. 콘솔 저장과 `put-bucket-policy`는 정책 전체를 바꿔 쓰므로, 아래 정책만 붙여 넣으면 기존 허용·거부 문장이 사라집니다. 바꾸기 전에 `aws s3api get-bucket-policy --bucket <B계정 버킷> --query Policy --output text > bucket-policy.before.json`으로 백업합니다.

### 버킷 정책

B계정 버킷에 아래 정책을 적용합니다. Principal은 A계정 전체(`:root`)가 아니라 업로드 Role ARN으로 지정하고, 업로드 경로와 동작을 좁힙니다.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowUploadFromAccountARoleViaVpce",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::<A계정 ID>:role/<업로드 Role>"
      },
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::<B계정 버킷>/<업로드 경로>/*",
      "Condition": {
        "StringEquals": {
          "aws:sourceVpce": "vpce-xxxxxxxx"
        }
      }
    },
    {
      "Sid": "DenyInsecureTransport",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": [
        "arn:aws:s3:::<B계정 버킷>",
        "arn:aws:s3:::<B계정 버킷>/*"
      ],
      "Condition": {
        "Bool": {
          "aws:SecureTransport": "false"
        }
      }
    }
  ]
}
```

예: `<B계정 버킷>`이 `amzn-s3-demo-bucket`, `<업로드 경로>`가 `incoming`이면 `"Resource": "arn:aws:s3:::amzn-s3-demo-bucket/incoming/*"`입니다. 끝의 `/*`는 그 경로 아래의 모든 객체를 뜻하며, 경로 앞에 `/`를 더 붙이지 않습니다.

- `:root` Principal은 "A계정 안에서 IAM 정책으로 허용받은 누구나"라는 뜻입니다. A계정에 S3 전체 권한을 가진 다른 Role이 있으면 그 Role도 B 버킷에 쓸 수 있게 되므로, Role ARN으로 좁히는 편이 안전합니다.
- `s3:PutObject` 하나로 일반 업로드와 멀티파트 업로드(`CreateMultipartUpload`, `CompleteMultipartUpload`)를 모두 처리합니다. 업로드 결과를 A계정에서 다시 읽어야 할 때만 `s3:GetObject`(객체 ARN)와 `s3:ListBucket`(버킷 ARN)을 별도 Statement로 더합니다.
- `DenyInsecureTransport`는 HTTP(평문) 요청을 거부합니다. AWS CLI와 SDK는 기본적으로 HTTPS를 쓰므로 정상 업로드에는 영향이 없습니다.
- 버킷 정책의 Principal은 3절에서 만든 Role을 가리켜야 하므로 Role을 먼저 만듭니다. Role을 지우고 같은 이름으로 다시 만들면 정책에 저장된 Principal이 옛 Role을 가리키게 되므로, 버킷 정책을 다시 저장합니다.

> 🟡 `aws:sourceVpce` 조건은 선택사항입니다. 넣으면 해당 Endpoint를 거친 요청만 허용됩니다. 넣었는데 EC2 서브넷의 라우트 테이블에 Endpoint가 연결되지 않았다면, 요청이 NAT Gateway로 나가서 AccessDenied가 납니다.

**원문 인용과 풀이**

> "You can't use the aws:SourceIp condition"
> — [AWS PrivateLink: Gateway endpoints for Amazon S3](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html) (일부 발췌)

Endpoint를 거친 요청에는 공인 IP가 없어서 버킷 정책에 `aws:SourceIp` 조건을 쓸 수 없습니다. 같은 페이지는 IP로 제한하려면 `aws:VpcSourceIp`를 쓰라고 안내합니다. "어느 Endpoint를 거쳤는가"로 제한할 때는 위 예시처럼 `aws:sourceVpce`를 씁니다. 두 조건은 확인하는 대상이 다르므로 목적에 맞게 고릅니다.

> "the principal ID appears in resource-based policies"
> — [IAM JSON policy elements: Principal](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_principal.html) (일부 발췌)

Role을 지우면 정책의 Principal이 ARN 대신 예전 Role의 고유 ID로 보이고, 같은 이름의 새 Role에는 적용되지 않습니다.

#### 웹 콘솔

1. B계정 콘솔 → **S3** → 버킷 선택
2. **Permissions**(권한) 탭 → **Bucket policy**(버킷 정책) → **Edit**(편집)
3. 위 JSON을 붙여넣고 자리표시자를 실제 값으로 바꿈(기존 문장이 있는 버킷이면 [기존 버킷을 쓸 때](#기존-버킷을-쓸-때) 3번처럼 문장만 더함)
4. **Save changes**(변경 사항 저장)

#### 화면 예시

한국어 콘솔 화면입니다. 빨간 테두리는 누르거나 확인할 항목이고, 버킷 ARN은 자리표시자로 가렸습니다. 콘솔 화면은 바뀔 수 있습니다(캡처일 2026-12-14).

→ **2·3단계** **Bucket policy**(버킷 정책) 편집

- 정책 편집 영역: 위 JSON을 붙여넣고 자리표시자를 실제 값으로 바꿈

![버킷 정책 편집 화면의 정책 편집 영역에 빨간 테두리](../../98_image/s3-cross-account-bucket-policy-upload-guide/s3_bucket_policy_edit.png)

복사할 버킷 정책(자리표시자를 실제 값으로 바꿔 붙여 넣음):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowUploadFromAccountARoleViaVpce",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::<A계정 ID>:role/<업로드 Role>"
      },
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::<B계정 버킷>/<업로드 경로>/*",
      "Condition": {
        "StringEquals": {
          "aws:sourceVpce": "vpce-xxxxxxxx"
        }
      }
    },
    {
      "Sid": "DenyInsecureTransport",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": [
        "arn:aws:s3:::<B계정 버킷>",
        "arn:aws:s3:::<B계정 버킷>/*"
      ],
      "Condition": {
        "Bool": {
          "aws:SecureTransport": "false"
        }
      }
    }
  ]
}
```

예: `<B계정 버킷>`이 `amzn-s3-demo-bucket`, `<업로드 경로>`가 `incoming`이면 `"Resource": "arn:aws:s3:::amzn-s3-demo-bucket/incoming/*"`입니다. 끝의 `/*`는 그 경로 아래의 모든 객체를 뜻하며, 경로 앞에 `/`를 더 붙이지 않습니다.

#### CLI

```bash
# B계정 자격증명으로 실행. bucket-policy.json에 위 정책을 저장(기존 문장이 있는 버킷이면 합친 내용)
aws s3api put-bucket-policy \
  --bucket <B계정 버킷> \
  --policy file://bucket-policy.json

# 적용된 정책 확인
aws s3api get-bucket-policy --bucket <B계정 버킷> --query Policy --output text
# 기대: 위 JSON과 같은 정책(Principal이 업로드 Role ARN)

# 확인: 정책이 공개 정책으로 판정되지 않는지
aws s3api get-bucket-policy-status --bucket <B계정 버킷> --query PolicyStatus.IsPublic --output text
# 기대: False
```

[⬆ 목차로 돌아가기](#목차)

---

## 5. A계정: VPC Endpoint 정책 (선택)

Endpoint 정책은 이 VPC에서 Endpoint를 거쳐 갈 수 있는 S3 범위를 정합니다. 기본값은 전체 허용이며, 제한할 때는 두 가지 방식이 있습니다.

**방식 1: 버킷 단위로 제한**

```bash
aws ec2 modify-vpc-endpoint \
  --vpc-endpoint-id vpce-xxxxxxxx \
  --policy-document '{
    "Version": "2012-10-17",
    "Statement": [
      {
        "Effect": "Allow",
        "Principal": "*",
        "Action": "s3:PutObject",
        "Resource": "arn:aws:s3:::<B계정 버킷>/*"
      }
    ]
  }' \
  --region <리전>
```

이렇게 하면 B 버킷 외의 모든 S3 접근이 이 Endpoint에서 막힙니다. 같은 VPC의 다른 서버가 A계정 자체 버킷이나 AWS 서비스 버킷을 쓰고 있다면 함께 실패합니다.

**방식 2: 버킷 소유 계정 단위로 제한**

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowOnlyTrustedAccounts",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "s3:ResourceAccount": [
            "<A계정 ID>",
            "<B계정 ID>"
          ]
        }
      }
    }
  ]
}
```

허용한 계정이 소유한 버킷으로만 나갈 수 있게 합니다. 버킷을 새로 만들 때마다 정책을 고칠 필요가 없고, 모르는 계정의 버킷으로 데이터가 유출되는 경로도 막습니다.

**원문 인용과 풀이**

AWS 문서는 Endpoint 정책을 좁힐 때, 사용하는 AWS 서비스가 S3 버킷 접근을 필요로 하는지 먼저 확인하고 필요하면 그 버킷에 `s3:GetObject`를 허용하라고 안내합니다([Gateway endpoints for Amazon S3](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html)). 방식 2는 AWS가 소유한 버킷을 허용 목록에 넣지 않으므로, OS 패키지 저장소나 에이전트 설치 파일처럼 AWS 소유 버킷에서 받는 것이 있다면 해당 버킷을 별도 Statement로 허용합니다. 어떤 버킷이 필요한지는 쓰는 서비스와 OS의 공식 문서에서 확인합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 6. 테스트

업로드 전용 권한이면 `aws s3 ls`는 거부되는 것이 정상입니다. 업로드는 A계정에서, 결과 확인은 B계정에서 합니다.

```bash
# A계정 EC2에서 실행: 지금 쓰는 자격증명이 EC2 Role인지 확인
aws sts get-caller-identity
# STS로 가는 경로가 없는 서브넷이면 위 명령은 시간 초과가 납니다(업로드와 무관).
# 그때는 인스턴스 메타데이터로 연결된 Role을 확인합니다.
TOKEN=$(curl -s -X PUT http://169.254.169.254/latest/api/token \
  -H 'X-aws-ec2-metadata-token-ttl-seconds: 60')
curl -s -H "X-aws-ec2-metadata-token: $TOKEN" \
  http://169.254.169.254/latest/meta-data/iam/info
# 기대: "InstanceProfileArn": "arn:aws:iam::<A계정 ID>:instance-profile/<업로드 Role>"

# A계정 EC2에서 실행: 업로드
echo "upload test" > test.txt
aws s3 cp test.txt s3://<B계정 버킷>/<업로드 경로>/test.txt --region <리전>

# B계정에서 실행: 암호화 방식 확인 (head-object 응답에는 소유자가 없음)
aws s3api head-object \
  --bucket <B계정 버킷> \
  --key <업로드 경로>/test.txt \
  --region <리전>
```

- 이 방식은 업로드할 때 STS를 부르지 않습니다. EC2 Role 자격증명은 인스턴스 메타데이터에서 받으므로, STS 경로가 없어 `get-caller-identity`만 시간 초과가 나도 업로드는 됩니다.
- `get-caller-identity`의 `Arn`이 `assumed-role/<업로드 Role>/i-...` 형태이면 EC2 Role의 임시 자격증명을 쓰고 있는 것입니다. `user/...`로 나오면 서버 어딘가에 장기 Access Key가 설정되어 있다는 뜻이므로 찾아서 제거합니다.
- B계정에서 `head-object`가 성공하고 `ServerSideEncryption` 값이 버킷 기본 암호화와 같으면 정상입니다.
- 실패하면 [9. 트러블슈팅](#9-트러블슈팅)의 증상별 표를 봅니다.

### 웹 콘솔에서 확인

1. A계정 **VPC** → **Endpoints**(엔드포인트) → 만든 Endpoint의 상태가 **Available**(사용 가능)인지 확인
2. A계정 **VPC** → **Route tables**(라우팅 테이블) → EC2 서브넷의 라우트 테이블에 `pl-xxxxxxxx`(S3 prefix list) 경로가 있는지 확인
3. A계정 **EC2** → **Instances**(인스턴스) → 대상 인스턴스 → **Actions**(작업) → **Instance settings**(인스턴스 설정) → **Modify instance metadata options**(인스턴스 메타데이터 옵션 수정)에서 IMDSv2가 **Required**(필수)인지 확인
4. B계정 **S3** → 버킷 → `<업로드 경로>/`의 파일 선택 → **Properties**(속성)에서 **Server-side encryption**(서버 측 암호화)이 버킷 기본 암호화와 같은지 확인

화면 예시: 2단계 라우트 테이블의 **Routes**(라우팅) 탭입니다. 대상 `pl-xxxxxxxx`, 대상(타깃) `vpce-xxxxxxxx` 경로가 **Active**(활성)이면 됩니다. 계정 ID·리소스 ID·이름은 자리표시자로 가렸습니다(캡처일 2026-12-16).

![라우팅 탭에서 S3 접두사 목록 경로와 local 경로 두 행에 빨간 테두리](../../98_image/s3-cross-account-bucket-policy-upload-guide/gateway_endpoint_route_added.png)

---

화면 예시: 4단계 B계정 객체의 **Properties**(속성) 탭입니다. **Server-side encryption settings**(서버 측 암호화 설정)의 암호화 유형이 버킷 기본 암호화와 같으면 됩니다. 그림은 SSE-S3 버킷이며, SSE-KMS 버킷이면 SSE-KMS와 키 ARN이 보입니다. 버킷 이름은 자리표시자로 가렸습니다(캡처일 2026-12-16).

![객체 속성 탭의 서버 측 암호화 설정 영역에 빨간 테두리](../../98_image/s3-cross-account-bucket-policy-upload-guide/s3_object_server_side_encryption.png)

[⬆ 목차로 돌아가기](#목차)

---

## 7. 보안 보완 사항

### 객체 소유권

B 버킷의 Object Ownership 설정에 따라, A계정이 업로드한 객체를 누가 소유하는지가 달라집니다.

**원문 인용과 풀이**

> "By default, Object Ownership is set to the Bucket owner enforced setting and all ACLs are disabled."
> — [Controlling ownership of objects and disabling ACLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/about-object-ownership.html)

기본값인 `BucketOwnerEnforced`에서는 ACL이 꺼져 있고, 누가 업로드했든 버킷 소유자(B계정)가 객체를 소유합니다. 계정 간 업로드에서 가장 다루기 쉬운 설정입니다.

> "The AWS account that uploads an object owns the object."
> — [Controlling ownership of objects and disabling ACLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/about-object-ownership.html) (Object writer 설정 설명)

예전에 만든 버킷이 `ObjectWriter` 설정으로 남아 있으면 A계정이 업로드한 객체를 A계정이 소유합니다. 이 경우 B계정은 버킷 소유자인데도 해당 객체를 읽지 못할 수 있습니다.

```bash
# B계정에서 실행: 현재 설정 확인
aws s3api get-bucket-ownership-controls --bucket <B계정 버킷>

# 기대 결과
# "ObjectOwnership": "BucketOwnerEnforced"

# B계정에서 실행: 다른 값이면 BucketOwnerEnforced로 변경
aws s3api put-bucket-ownership-controls \
  --bucket <B계정 버킷> \
  --ownership-controls 'Rules=[{ObjectOwnership=BucketOwnerEnforced}]'

# 확인: 바꾼 뒤 값
aws s3api get-bucket-ownership-controls --bucket <B계정 버킷> \
  --query 'OwnershipControls.Rules[0].ObjectOwnership' --output text
# 기대: BucketOwnerEnforced
```

> 🟡 이미 ACL로 다른 계정에 권한을 준 객체가 있다면, 변경하기 전에 그 권한을 버킷 정책으로 옮겨야 합니다. 그렇지 않으면 ACL로 주었던 접근이 끊깁니다.

### KMS 암호화

B 버킷의 기본 암호화가 SSE-S3이면 추가 설정이 필요 없습니다. SSE-KMS이면 어떤 키를 쓰는지에 따라 달라집니다. 암호화 방식별 차이와 선택 기준은 [S3 서버 측 암호화 개념](s3_server_side_encryption_concepts.md)에 있습니다. SSE-KMS로 정했다면 아래 순서로 설정합니다.

| 순서 | 계정  | 작업                                                  | 절                                                              |
|------|-------|-------------------------------------------------------|-----------------------------------------------------------------|
| 1    | B계정 | 고객 관리 키를 만들거나 기존 키 확인                  | [KMS 키 준비](#kms-키-준비)                                     |
| 2    | B계정 | 버킷 기본 암호화에 키 ARN 지정                        | [버킷 기본 암호화에 키 지정](#버킷-기본-암호화에-키-지정)       |
| 3    | B계정 | 키 정책에 A계정 업로드 Role 문장 추가(Role을 만든 뒤) | [KMS 키 정책과 A계정 Role 권한](#kms-키-정책과-a계정-role-권한) |
| 4    | A계정 | 업로드 Role 정책에 키 사용 권한 추가                  | [KMS 키 정책과 A계정 Role 권한](#kms-키-정책과-a계정-role-권한) |

**원문 인용과 풀이**

> "Objects encrypted using SSE-KMS with AWS managed keys can't be shared cross-account."
> — [Using server-side encryption with AWS KMS keys (SSE-KMS)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingKMSEncryption.html)

AWS 관리 키 `aws/s3`로 암호화한 객체는 다른 계정과 공유할 수 없습니다. 같은 페이지는 업로드하는 주체와 읽는 주체가 같은 계정이면 `aws/s3`를 계정 간 작업에도 쓸 수 있다고 덧붙입니다. 하지만 A계정이 올리고 B계정이 읽는 경우는 여기에 해당하지 않습니다.

> "you cannot change any properties of AWS managed keys, rotate them, change their key policies"
> — [AWS KMS concepts: AWS managed keys](https://docs.aws.amazon.com/kms/latest/developerguide/concepts.html) (일부 발췌)

AWS 관리 키는 키 정책을 바꿀 수 없어서 A계정을 허용하도록 고칠 방법이 없습니다. 계정 간 업로드에는 B계정의 고객 관리 키를 씁니다.

> "The key policy for the KMS key must give the external account"
> — [Allowing users in other accounts to use a KMS key](https://docs.aws.amazon.com/kms/latest/developerguide/key-policy-modifying-external-accounts.html) (일부 발췌)

고객 관리 키는 두 곳에서 허용해야 합니다. B계정 키 정책이 A계정(또는 A Role)을 허용하고, A계정 IAM 정책이 그 키 사용을 허용해야 합니다. 버킷 정책과 IAM 정책의 관계와 같습니다.

> "we recommend using a fully qualified KMS key ARN"
> — [Setting default server-side encryption behavior for Amazon S3 buckets](https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucket-encryption.html)

🟡 버킷 기본 암호화에는 키 별칭(`alias/...`)이 아니라 키 ARN 전체를 넣습니다. 같은 문서는 별칭을 쓰면 KMS가 요청자 계정 안에서 키를 찾는다고 설명합니다. 그러면 A계정이 올린 객체가 B계정 키가 아닌 A계정 쪽 키로 암호화될 수 있습니다.

> "The `kms:Decrypt` and `kms:GenerateDataKey` actions on the key."
> — [Uploading and copying objects using multipart upload](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpuoverview.html) (멀티파트 업로드 권한 표)

SSE-KMS 버킷에 멀티파트로 올리려면 `kms:GenerateDataKey`와 함께 `kms:Decrypt`도 필요합니다. `aws s3 cp`는 큰 파일을 자동으로 멀티파트로 올리므로 두 권한을 함께 둡니다.

### KMS 키 준비

B계정에 업로드 버킷 전용 키를 새로 만들거나, 이미 쓰는 고객 관리 키를 씁니다.

| 방법         | 맞는 경우                                | 주의                                                  |
|--------------|------------------------------------------|-------------------------------------------------------|
| 새 키 만들기 | 업로드 버킷 전용 키를 두고 싶을 때(권장) | 키 1개당 월 요금이 생김([10. 비용](#10-비용))         |
| 기존 키 활용 | B계정에 이미 쓰는 고객 관리 키가 있을 때 | 다른 용도와 키를 함께 쓰므로 키 정책 변경 영향을 확인 |

**원문 인용과 풀이**

> "the AWS KMS keys must be in the same Region as the bucket."
> — [Using server-side encryption with AWS KMS keys (SSE-KMS)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingKMSEncryption.html) (일부 발췌)

키는 버킷과 같은 리전에 있어야 합니다. 새 키는 버킷 리전에서 만들고, 기존 키는 리전부터 확인합니다.

> "Amazon S3 supports only symmetric encryption KMS keys."
> — [Using server-side encryption with AWS KMS keys (SSE-KMS)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingKMSEncryption.html)

S3 기본 암호화에는 대칭 암호화 키(`SYMMETRIC_DEFAULT`, 용도 `ENCRYPT_DECRYPT`)만 쓸 수 있습니다.

#### 방법 1: 새 KMS 키 만들기

**웹 콘솔**

1. B계정 콘솔 → 리전 선택기에서 **버킷과 같은 리전** 선택 → **Key Management Service (KMS)** → **Customer managed keys**(고객 관리형 키) → **Create key**(키 생성)
2. **Configure key**(키 구성): **Key type**(키 유형) **Symmetric**(대칭), **Key usage**(키 사용) **Encrypt and decrypt**(암호화 및 해독). **Advanced options**(고급 옵션)는 기본값(키 구성 요소 원본 **KMS**, **Single-Region key**(단일 리전 키)) 그대로 → **Next**(다음)
3. **Add labels**(레이블 추가): **Alias**(별칭) 입력(예: `s3-upload-b`), 설명·태그는 선택 → **Next**(다음)
4. **Define key administrative permissions**(키 관리 권한 정의): 키를 관리할 B계정 관리자 Role이나 사용자를 고름. 고르지 않으면 계정 root 허용 문장만 남고 IAM 정책으로 관리 권한을 줍니다. **Allow key administrators to delete this key**(키 관리자가 이 키를 삭제하도록 허용)는 기본으로 켜져 있으므로 삭제를 맡길 관리자가 아니면 끕니다 → **Next**(다음)
5. **Define key usage permissions**(키 사용 권한 정의): 아무것도 고르지 않습니다. A계정 업로드 Role은 다른 계정이라 이 목록에 없고, 아래 [KMS 키 정책과 A계정 Role 권한](#kms-키-정책과-a계정-role-권한)에서 필요한 두 동작만 더합니다 → **Next**(다음)
6. **Edit key policy**(키 정책 편집): 그대로 → **Next**(다음)
7. **Review**(검토): 키 유형 **대칭**, 키 사양 `SYMMETRIC_DEFAULT`, 키 사용 **암호화 및 해독**, **단일 리전 키**인지 확인 → **Finish**(완료)
8. 만든 키를 열어 **ARN**을 복사해 둡니다(버킷 기본 암호화, A계정 Role 정책에 사용)

🔵 키 구성(키 유형, 키 사용, 리전 특성)은 만든 뒤 바꿀 수 없습니다. 검토 화면에서 확인합니다.

**화면 예시**

한국어 콘솔 화면입니다. 빨간 테두리는 누르거나 확인할 항목이고, 계정 ID와 IAM 사용자·역할 목록은 자리표시자로 가렸습니다. 별칭·설명은 예시 값입니다. 콘솔 화면은 바뀔 수 있습니다(캡처일 2026-12-15).

→ **2단계** **Configure key**(키 구성)

- **Key type**(키 유형): **Symmetric**(대칭)
- **Key usage**(키 사용): **Encrypt and decrypt**(암호화 및 해독)
- **Advanced options**(고급 옵션)의 키 구성 요소 원본: **KMS** 기본값 유지
- **Advanced options**(고급 옵션)의 리전 특성: **Single-Region key**(단일 리전 키) 기본값 유지 → **Next**(다음)

![키 구성 화면에서 대칭, 암호화 및 해독, KMS 권장, 단일 리전 키에 빨간 테두리](../../98_image/s3-cross-account-bucket-policy-upload-guide/kms_create_key_configure.png)

---

→ **3단계** **Add labels**(레이블 추가)

- **Alias**(별칭): 별칭 입력(예: `s3-upload-b`)
- **Next**(다음)

![레이블 추가 화면에서 별칭 입력칸과 다음 버튼에 빨간 테두리](../../98_image/s3-cross-account-bucket-policy-upload-guide/kms_create_key_labels.png)

---

→ **4단계** **Define key administrative permissions**(키 관리 권한 정의)

- **Allow key administrators to delete this key**(키 관리자가 이 키를 삭제하도록 허용): 기본으로 켜져 있으므로 삭제를 맡길 관리자가 아니면 끔 → **Next**(다음)

![키 관리 권한 정의 화면에서 키 관리자가 이 키를 삭제하도록 허용 체크 상자에 빨간 테두리](../../98_image/s3-cross-account-bucket-policy-upload-guide/kms_create_key_admins.png)

---

→ **5단계** **Define key usage permissions**(키 사용 권한 정의)

- 아무것도 고르지 않고 **Next**(다음)

![키 사용 권한 정의 화면의 키 사용자 목록, 이름은 가림](../../98_image/s3-cross-account-bucket-policy-upload-guide/kms_create_key_users.png)

---

→ **7단계** **Review**(검토)

- 키 유형: **대칭**
- 키 사양: `SYMMETRIC_DEFAULT`
- 키 사용: **암호화 및 해독**
- 원본: **AWS KMS**
- 리전 특성: **단일 리전 키**

![검토 화면에서 키 유형, 키 사양, 키 사용, 원본, 리전 특성 영역에 빨간 테두리](../../98_image/s3-cross-account-bucket-policy-upload-guide/kms_create_key_review.png)

---

→ **7단계** **Review**(검토) 아래쪽

- 키 정책: 관리자·사용자를 고르지 않았다면 계정 root 허용 문장 하나
- **Finish**(완료)

![검토 화면 아래쪽의 키 정책과 완료 버튼에 빨간 테두리](../../98_image/s3-cross-account-bucket-policy-upload-guide/kms_create_key_finish.png)

**CLI**

```bash
# B계정 자격증명으로 실행 (버킷과 같은 리전)
aws kms create-key \
  --description "SSE-KMS key for cross-account upload bucket" \
  --key-spec SYMMETRIC_DEFAULT \
  --key-usage ENCRYPT_DECRYPT \
  --region <리전> \
  --query KeyMetadata.Arn --output text
# 출력: arn:aws:kms:<리전>:<B계정 ID>:key/<키 ID>

aws kms create-alias \
  --alias-name alias/s3-upload-b \
  --target-key-id <키 ID> \
  --region <리전>

# 확인: 별칭이 새 키를 가리키는지와 키 구성
aws kms describe-key --key-id alias/s3-upload-b --region <리전> \
  --query 'KeyMetadata.[Arn,KeyState,KeySpec,KeyUsage,MultiRegion]' --output text
# 기대: arn:aws:kms:<리전>:<B계정 ID>:key/<키 ID>  Enabled  SYMMETRIC_DEFAULT  ENCRYPT_DECRYPT  False
```

- `--policy`를 주지 않으면 계정 root 허용 문장 하나로 된 기본 키 정책이 붙습니다. 콘솔에서 관리자·사용자를 고르지 않았을 때와 같습니다.
- (선택) 자동 키 교체는 `aws kms enable-key-rotation --key-id <키 ID>`로 켭니다. 1번째와 2번째 교체에 키 요금이 월 $1씩 더해지고, 3번째부터는 늘지 않습니다.

#### 방법 2: 이미 있는 키 활용

기존 키가 아래 조건을 모두 만족하는지 먼저 확인합니다.

| 확인 항목    | 필요한 값                               | 맞지 않으면                                        |
|--------------|-----------------------------------------|----------------------------------------------------|
| 소유 계정    | B계정                                   | 방법 1로 B계정에 새 키를 만듦                      |
| 키 관리 주체 | 고객 관리 키(`KeyManager`가 `CUSTOMER`) | `aws/s3` 같은 AWS 관리 키는 키 정책을 바꿀 수 없음 |
| 리전         | 버킷과 같은 리전                        | 버킷 리전에 새 키를 만듦                           |
| 키 사양·용도 | `SYMMETRIC_DEFAULT`, `ENCRYPT_DECRYPT`  | S3에 쓸 수 없음. 새 키를 만듦                      |
| 상태         | `Enabled`                               | 사용 중지·삭제 대기 키는 업로드가 실패함           |

```bash
# B계정 자격증명으로 실행
aws kms list-aliases --region <리전> \
  --query 'Aliases[?TargetKeyId].[AliasName,TargetKeyId]' --output table

aws kms describe-key --key-id <키 ID> --region <리전> \
  --query 'KeyMetadata.[Arn,KeyManager,KeyState,KeySpec,KeyUsage,MultiRegion]' \
  --output text
# 기대: arn:aws:kms:<리전>:<B계정 ID>:key/<키 ID>  CUSTOMER  Enabled  SYMMETRIC_DEFAULT  ENCRYPT_DECRYPT  False
```

- 이미 다른 서비스가 쓰는 키라면 키 정책은 문장을 **더하기만** 합니다. 기존 문장을 지우거나 바꾸면 다른 서비스의 복호화가 실패할 수 있습니다.

### 버킷 기본 암호화에 키 지정

새 버킷이면 [4절 버킷 만들기](#버킷-만들기)의 4단계에서, 기존 버킷이면 버킷 **Properties**(속성) 탭 → **Default encryption**(기본 암호화) → **Edit**(편집)에서 지정합니다.

1. **Encryption type**(암호화 유형): **SSE-KMS** 선택
2. **AWS KMS key**(AWS KMS 키): **Enter AWS KMS key ARN**(AWS KMS 키 ARN 입력) 선택 → 키 준비에서 복사한 키 ARN 입력(별칭이 아니라 ARN)
3. **Bucket Key**(버킷 키): **Enable**(활성화) 확인 → 저장

화면 예시: 한국어 콘솔의 버킷 만들기 화면입니다. 빨간 테두리는 고르거나 입력할 항목이고, 계정 ID·리전·키 ID는 자리표시자로 가렸습니다. 콘솔 화면은 바뀔 수 있습니다(캡처일 2026-12-15).

![버킷 만들기 화면의 기본 암호화에서 SSE-KMS, AWS KMS 키 ARN 입력, 키 ARN 입력칸, 버킷 키 활성화에 빨간 테두리](../../98_image/s3-cross-account-bucket-policy-upload-guide/s3_create_bucket_default_encryption.png)

```bash
# B계정에서 실행: 기본 암호화를 SSE-KMS(키 ARN, 버킷 키 켬)로 설정
aws s3api put-bucket-encryption --bucket <B계정 버킷> \
  --server-side-encryption-configuration '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"aws:kms","KMSMasterKeyID":"arn:aws:kms:<리전>:<B계정 ID>:key/<키 ID>"},"BucketKeyEnabled":true}]}'

# 확인
aws s3api get-bucket-encryption --bucket <B계정 버킷> \
  --query 'ServerSideEncryptionConfiguration.Rules[0].[ApplyServerSideEncryptionByDefault.KMSMasterKeyID,BucketKeyEnabled]' --output text
# 기대: arn:aws:kms:<리전>:<B계정 ID>:key/<키 ID>  True
```

- 기본 암호화를 바꿔도 이미 올라간 객체의 암호화는 바뀌지 않습니다. 새로 올리는 객체부터 적용됩니다.

### KMS 키 정책과 A계정 Role 권한

```json
{
  "Sid": "AllowAccountAUploadRoleUseOfKey",
  "Effect": "Allow",
  "Principal": {
    "AWS": "arn:aws:iam::<A계정 ID>:role/<업로드 Role>"
  },
  "Action": [
    "kms:GenerateDataKey",
    "kms:Decrypt"
  ],
  "Resource": "*"
}
```

위 Statement는 B계정 고객 관리 키의 키 정책에 더합니다. 키 정책 안의 `"Resource": "*"`는 이 키 자신을 뜻합니다. A계정 Role에는 아래 정책을 더합니다(3절 권한 정책의 `Statement` 배열에 추가).

```json
{
  "Sid": "UseAccountBBucketKey",
  "Effect": "Allow",
  "Action": [
    "kms:GenerateDataKey",
    "kms:Decrypt"
  ],
  "Resource": "arn:aws:kms:<리전>:<B계정 ID>:key/<키 ID>"
}
```

```bash
# B계정에서 실행: 버킷 기본 암호화와 키 확인
aws s3api get-bucket-encryption --bucket <B계정 버킷>
```

웹 콘솔에서는 B계정 **KMS** → **Customer managed keys**(고객 관리형 키) → 대상 키 → **Key policy**(키 정책) 탭 → **Switch to policy view**(정책 보기(JSON)) → **Edit**(편집)에서 위 Statement를 `Statement` 배열에 더하고 **Save changes**(변경 사항 저장)를 누릅니다.

화면 예시: 한국어 콘솔 화면입니다. 빨간 테두리는 누르거나 확인할 항목이고, 계정 ID·리소스 이름·ID·리전은 자리표시자로 가렸습니다. 콘솔 화면은 바뀔 수 있습니다(캡처일 2026-12-15).

→ **1단계** **Key Management Service (KMS)**

- **Customer managed keys**(고객 관리형 키)
- 대상 키의 별칭 링크 선택

![고객 관리형 키 목록에서 왼쪽 메뉴의 고객 관리형 키와 키 별칭 링크에 빨간 테두리](../../98_image/s3-cross-account-bucket-policy-upload-guide/kms_customer_managed_keys.png)

---

→ **Edit key policy**(키 정책 편집)

- **Add new statement**(새 문 추가)를 누르거나 `Statement` 배열에 위 Statement를 직접 더함
- **Save changes**(변경 사항 저장)

![키 정책 편집 화면에서 새 문 추가 버튼과 변경 사항 저장 버튼에 빨간 테두리](../../98_image/s3-cross-account-bucket-policy-upload-guide/kms_key_policy_edit.png)

복사할 키 정책 문장(기존 정책을 지우지 않고 `Statement` 배열의 마지막 문장 뒤에 쉼표를 붙인 다음 이어 붙임):

```json
{
  "Sid": "AllowAccountAUploadRoleUseOfKey",
  "Effect": "Allow",
  "Principal": {
    "AWS": "arn:aws:iam::<A계정 ID>:role/<업로드 Role>"
  },
  "Action": [
    "kms:GenerateDataKey",
    "kms:Decrypt"
  ],
  "Resource": "*"
}
```

### EC2 자격증명 보호 (IMDSv2)

EC2 Role의 임시 자격증명은 인스턴스 메타데이터 서비스(IMDS)에서 받습니다. IMDSv2를 강제하면 세션 토큰 없이는 메타데이터를 읽을 수 없어서, 웹 애플리케이션의 SSRF 취약점 등으로 자격증명이 새어 나가는 경로가 줄어듭니다.

설정 방법은 [3. A계정: 업로드 Role 만들기와 연결](#3-a계정-업로드-role-만들기와-연결)의 웹 콘솔 6단계와 CLI 5번에 있습니다.

- 홉 제한 1이면 인스턴스 밖으로 토큰 응답이 나가지 않습니다. 같은 인스턴스에서 컨테이너가 IMDS를 써야 한다면 2로 둡니다.

### Organizations 조건 (같은 조직인 경우)

A계정과 B계정이 같은 AWS Organization에 속하면 조직 ID로 한 번 더 제한할 수 있습니다.

**원문 인용과 풀이**

> "Use this key to compare the identifier of the organization in AWS Organizations."
> — [AWS global condition context keys](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html) (`aws:PrincipalOrgID`)

요청한 주체가 속한 조직 ID를 비교하는 조건입니다. 버킷 정책의 Allow Statement에 더하면, 실수로 Principal을 넓게 적어도 조직 밖 계정은 허용되지 않습니다.

```text
"Condition": {
  "StringEquals": {
    "aws:sourceVpce": "vpce-xxxxxxxx",
    "aws:PrincipalOrgID": "o-xxxxxxxxxx"
  }
}
```

[⬆ 목차로 돌아가기](#목차)

---

## 8. 작업 유형별 선택

이 문서의 기본 구성(Role + 버킷 정책 + Gateway Endpoint)은 같은 경로로 계속 업로드하는 경우에 맞춘 것입니다. 작업 빈도에 따라 더 가벼운 방법이나 더 관리하기 쉬운 방법을 고를 수 있습니다.

| 작업 유형                     | 권장 방식                                          | 남는 권한                    | 준비 비용 |
|-------------------------------|----------------------------------------------------|------------------------------|-----------|
| 간헐적·단발성                 | B계정이 만든 Pre-signed URL                        | 없음(만료 후 무효)           | 낮음      |
| 간헐적·단발성                 | 기간 제한 버킷 정책                                | 정책 문장(만료 후 효력 없음) | 낮음      |
| 반복, 파이프라인 1개          | 기본 구성 + [7. 보안 보완 사항](#7-보안-보완-사항) | 상시                         | 중간      |
| 반복, KMS·권한을 B계정이 관리 | B계정 Role을 AssumeRole                            | 상시(B계정이 회수)           | 중간      |
| 반복, 업로드 주체 여러 개     | S3 Access Point                                    | 상시(주체별 분리)            | 중간      |

### 간헐적·단발성 작업

준비가 적고, 작업이 끝나면 권한이 남지 않는 방법이 맞습니다.

#### 방법 1: B계정이 만든 Pre-signed URL (권장)

B계정에서 PUT용 서명 URL을 만들어 넘기면, A계정 EC2에서는 IAM 설정 없이 `curl`로 업로드합니다. 객체는 처음부터 B계정이 소유합니다.

**원문 인용과 풀이**

> "If you use the AWS CLI or AWS SDKs, the expiration time can be set as high as 7 days."
> — [Download and upload objects with presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html)

CLI나 SDK로 만들면 유효 기간을 최대 7일까지 줄 수 있습니다(콘솔에서 만들면 최대 12시간). 단발성 작업이라면 업로드에 필요한 시간만큼 짧게 줍니다.

> "If you created a presigned URL by using a temporary token, then the URL expires when the token expires."
> — [Download and upload objects with presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html)

Role의 임시 자격증명으로 서명하면, 정한 만료 시간보다 자격증명이 먼저 끝날 때 URL도 함께 무효가 됩니다. 오래 써야 하는 URL이라면 서명에 쓰는 자격증명의 남은 시간도 확인합니다.

> "With a single `PUT` operation, you can upload a single object up to 5 GB in size."
> — [Uploading objects](https://docs.aws.amazon.com/AmazonS3/latest/userguide/upload-objects.html)

Pre-signed URL 하나는 PUT 한 번에 해당하므로 파일 하나는 5GB까지입니다. 더 큰 파일은 멀티파트 업로드의 파트마다 URL을 따로 만들어야 해서 단발성 작업에는 번거롭습니다. 이 경우 방법 2가 낫습니다.

`aws s3 presign` 명령은 다운로드(GET)용 URL만 만들므로, 업로드용 URL은 SDK로 만듭니다.

```python
# B계정 자격증명으로 실행: 업로드용 URL 생성 (유효 1시간)
import boto3
from botocore.config import Config

# SigV4 지정: 지정하지 않으면 us-east-1 등 일부 리전은 SigV2 URL이 만들어져 SSE-KMS 버킷 업로드가 실패
# virtual 주소 방식: URL이 리전 주소(<버킷>.s3.<리전>.amazonaws.com)로 만들어짐. 기본값은 전역 주소라
# 새로 만든 버킷은 한동안 307이 날 수 있고, curl --fail은 307을 실패로 보지 않아 업로드 없이 끝남
s3 = boto3.client("s3", region_name="<리전>",
                  config=Config(signature_version="s3v4", s3={"addressing_style": "virtual"}))
url = s3.generate_presigned_url(
    ClientMethod="put_object",
    Params={"Bucket": "<B계정 버킷>", "Key": "<업로드 경로>/data.tar.gz"},
    ExpiresIn=3600,
)
print(url)
```

```bash
# A계정 EC2에서 실행: 받은 URL로 업로드
curl --fail -T data.tar.gz "<받은 URL>"
```

- URL을 가진 사람은 누구나 그 키로 업로드할 수 있습니다. 메신저나 티켓에 남기지 말고 짧은 만료로 전달합니다.
- 업로드 대상 키가 URL에 고정되므로, URL이 유출되어도 다른 경로에는 쓸 수 없습니다.
- 요청은 서명한 B계정 주체의 권한으로 처리되므로, A계정 Role 전용 Allow 문장의 `aws:sourceVpce` 조건과는 관계가 없습니다. 다만 버킷 정책에 Endpoint 밖 접근을 막는 Deny 문장이 있다면 이 요청에도 적용되므로 함께 확인합니다.

#### 방법 2: 기간 제한 버킷 정책

이미 EC2 Role이 있고 파일이 크거나 여러 개라면, 기본 구성의 버킷 정책에 만료 시각을 넣습니다. 정한 시각이 지나면 그 Statement는 아무것도 허용하지 않습니다.

```json
{
  "Sid": "TemporaryUploadFromAccountA",
  "Effect": "Allow",
  "Principal": {
    "AWS": "arn:aws:iam::<A계정 ID>:role/<업로드 Role>"
  },
  "Action": "s3:PutObject",
  "Resource": "arn:aws:s3:::<B계정 버킷>/<업로드 경로>/*",
  "Condition": {
    "DateLessThan": {
      "aws:CurrentTime": "<만료 시각, 예: YYYY-MM-DDThh:mm:ssZ>"
    }
  }
}
```

예: `<B계정 버킷>`이 `amzn-s3-demo-bucket`, `<업로드 경로>`가 `incoming`이면 `"Resource": "arn:aws:s3:::amzn-s3-demo-bucket/incoming/*"`입니다. 끝의 `/*`는 그 경로 아래의 모든 객체를 뜻하며, 경로 앞에 `/`를 더 붙이지 않습니다.

- 시각은 UTC로 적습니다.
- 같은 Role을 만료 없이 허용하는 문장(4절의 `AllowUploadFromAccountARoleViaVpce` 등)이 남아 있으면 이 만료는 효과가 없습니다. 임시 작업이면 새 문장을 더하지 말고 그 문장의 `Condition`에 위 `DateLessThan` 블록을 더합니다(`aws:sourceVpce` 제한 유지).
- 효력이 끝나도 문장은 정책에 남으므로, 작업이 끝나면 지웁니다. A계정 Role에 더한 정책도 함께 지웁니다.

#### Gateway Endpoint는 필요한가

- EC2가 NAT Gateway 없는 Private 서브넷이면 필요합니다. 이 방식은 STS를 부르지 않으므로(EC2 Role 자격증명은 인스턴스 내부 IMDS에서 받음) 공인 IP 없는 서브넷에서도 S3 Gateway Endpoint만 있으면 됩니다(보안 그룹 아웃바운드를 좁혔다면 S3 접두사 목록으로 가는 443도 허용). AssumeRole 방식은 STS Interface Endpoint가 더 필요합니다([AssumeRole 가이드 9절](archive/s3_cross_account_assume_role_upload_guide.md#9-공인-ip-없는-서브넷)).
- NAT Gateway가 있고 데이터가 작다면 생략해도 됩니다. Endpoint는 무료이므로 만들어 두어도 손해는 없습니다.
- 데이터가 크다면 NAT Gateway의 데이터 처리 요금을 피하기 위해 만드는 편이 낫습니다.

#### 피할 방법

B계정 IAM User의 Access Key를 A계정 EC2에 넣는 방식은 빠르지만 권장하지 않습니다. 작업이 끝난 뒤 키가 서버나 쉘 기록에 남기 쉽고, 삭제를 잊으면 장기 키가 계속 유효합니다.

### 반복적인 작업

같은 경로로 계속 업로드한다면 이 문서의 기본 구성에 [7. 보안 보완 사항](#7-보안-보완-사항)을 반영하는 것이 기본입니다. 양쪽 계정의 정책은 Terraform 같은 IaC로 관리해, 누가 언제 권한을 바꿨는지 기록이 남게 합니다. 아래는 요구가 커질 때 고르는 대안입니다.

#### 방법 1: B계정 Role을 AssumeRole

B계정에 업로드 전용 Role을 만들고, A계정 EC2 Role이 그 Role을 맡아(AssumeRole) 업로드합니다. 업로드 요청은 B계정 주체로 처리됩니다. 웹 콘솔·CLI 단계별 절차와 상시 운영은 [STS AssumeRole로 다른 계정 S3에 업로드하는 가이드](archive/s3_cross_account_assume_role_upload_guide.md)에 있습니다.

- 객체 소유권과 KMS 키가 모두 B계정 안에서 해결되므로, 계정 간 KMS 키 정책을 따로 열 필요가 없습니다.
- 새 AssumeRole은 B계정 Role의 신뢰 정책만 고치면 막힙니다. 이미 발급된 세션은 만료 전까지 유효하므로 함께 끊어야 하면 Role의 활성 세션을 회수합니다([Revoke IAM role temporary security credentials](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_revoke-sessions.html), [AssumeRole 가이드의 권한 회수와 교체](archive/s3_cross_account_assume_role_upload_guide.md#권한-회수와-교체)).
- 업로드 기록(CloudTrail)이 B계정에 남습니다.

B계정 업로드 Role의 신뢰 정책은 A계정 업로드 Role을 Principal로 두고 `sts:AssumeRole`을 허용합니다. A계정 Role에는 B계정 Role ARN에 대한 `sts:AssumeRole`을 허용합니다. 신뢰 정책과 권한 정책의 전체 예시, ExternalId, 세션 유효 기간은 [STS AssumeRole 설정 가이드](sts_assume_role.md#4-trust-policy-설정)에 있습니다.

A계정 EC2의 AWS CLI 설정(`~/.aws/config`)에 profile을 두면 CLI가 AssumeRole과 자격증명 갱신을 자동으로 처리합니다.

> "`Ec2InstanceMetadata` – Uses the IAM role attached to the Amazon EC2 instance profile."
> — [Use an IAM role in the AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-role.html)

`credential_source`를 `Ec2InstanceMetadata`로 두면, CLI는 EC2 Role의 자격증명으로 B계정 Role을 맡습니다. 서버에 따로 키를 둘 필요가 없습니다.

```ini
[profile b-upload]
role_arn = arn:aws:iam::<B계정 ID>:role/<B계정 업로드 Role>
credential_source = Ec2InstanceMetadata
region = <리전>
```

```bash
aws s3 cp data.tar.gz s3://<B계정 버킷>/<업로드 경로>/ --profile b-upload
```

#### 방법 2: S3 Access Point

업로드하는 계정이나 시스템이 여러 개라면, 버킷 정책 하나에 모든 주체를 적는 대신 주체마다 Access Point를 둡니다. 각 Access Point에는 그 주체만을 위한 정책을 둡니다.

**원문 인용과 풀이**

> "To create an access point to a bucket that's owned by another account"
> — [Configuring IAM policies for using access points](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-points-policies.html) (일부 발췌)

다른 계정이 소유한 버킷에도 Access Point를 만들 수 있습니다. 이때 버킷 소유자는 버킷 정책에서 Access Point로 권한을 위임해야 합니다. 아래 예시는 B계정 버킷 정책에서, A계정이 소유한 Access Point로 들어오는 요청에 권한을 위임합니다.

```json
{
  "Sid": "DelegateToAccountAAccessPoints",
  "Effect": "Allow",
  "Principal": { "AWS": "*" },
  "Action": "*",
  "Resource": [
    "arn:aws:s3:::<B계정 버킷>",
    "arn:aws:s3:::<B계정 버킷>/*"
  ],
  "Condition": {
    "StringEquals": {
      "s3:DataAccessPointAccount": "<A계정 ID>"
    }
  }
}
```

- 실제 허용 범위는 각 Access Point 정책에서 좁힙니다. 위 문장만 두고 Access Point 정책을 넓게 두면, A계정이 만든 모든 Access Point가 버킷 전체에 접근하게 됩니다.

[⬆ 목차로 돌아가기](#목차)

---

## 9. 트러블슈팅

| 증상                                   | 흔한 원인                                                                   | 확인 방법                                                                            |
|----------------------------------------|-----------------------------------------------------------------------------|--------------------------------------------------------------------------------------|
| `PutObject`가 `AccessDenied`           | A계정 IAM 정책이나 B계정 버킷 정책 중 한쪽이 허용하지 않음                  | 두 정책의 Action·Resource(업로드 경로 포함)가 같은지 대조합니다                      |
| `PutObject`가 `AccessDenied`           | 버킷 정책 Principal이 실제 자격증명과 다름                                  | `aws sts get-caller-identity`의 Role 이름과 정책의 Role ARN을 대조합니다             |
| `PutObject`가 `AccessDenied`           | `aws:sourceVpce` 조건이 있는데 요청이 NAT Gateway로 나감                    | EC2 서브넷의 라우트 테이블에 `pl-xxxxxxxx` 경로가 있는지 확인합니다                  |
| `PutObject`가 `AccessDenied`           | SSE-KMS 키 권한 부족                                                        | 키 정책과 A계정 Role 정책에 `kms:GenerateDataKey`·`kms:Decrypt`가 있는지 확인합니다  |
| `PutObject`가 `AccessDenied`           | Endpoint 정책이 대상 버킷을 허용하지 않음                                   | `aws ec2 describe-vpc-endpoints`로 정책 문서를 확인합니다                            |
| `AccessControlListNotSupported`        | `BucketOwnerEnforced` 버킷에 ACL을 지정해 업로드                            | 업로드 명령의 `--acl` 옵션을 빼거나 `bucket-owner-full-control`만 씁니다             |
| 연결 시간 초과                         | NAT Gateway 없는 서브넷에 Endpoint 경로도 없음                              | 라우트 테이블과 Endpoint의 연결 라우트 테이블 목록을 대조합니다                      |
| 연결 시간 초과(`upload failed`)        | Endpoint 경로는 있는데 EC2 보안 그룹 아웃바운드에 S3 접두사 목록 443이 없음 | `describe-security-group-rules`의 아웃바운드에 `pl-xxxxxxxx` 443이 있는지 확인합니다 |
| 연결 시간 초과                         | 버킷이 다른 리전에 있어 Endpoint를 거치지 않음                              | `aws s3api get-bucket-location`으로 버킷 리전을 확인합니다                           |
| 업로드는 되는데 B계정이 객체를 못 읽음 | Object Ownership이 `ObjectWriter`이거나 `aws/s3` 키로 암호화됨              | [7. 보안 보완 사항](#7-보안-보완-사항)의 객체 소유권·KMS 확인 명령을 실행합니다      |

**원문 인용과 풀이**

> "Requests to set ACLs or update ACLs fail with a `400` error and return the `AccessControlListNotSupported` error code."
> — [Troubleshooting Object Ownership errors](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-ownership-error-responses.html)

`BucketOwnerEnforced` 버킷은 ACL을 지정한 업로드를 거부합니다. 예전 스크립트가 `--acl bucket-owner-full-control` 외의 ACL을 붙이고 있다면 이 오류가 납니다.

> "By default, CloudTrail doesn't log data events."
> — [Logging Amazon S3 API calls using AWS CloudTrail](https://docs.aws.amazon.com/AmazonS3/latest/userguide/cloudtrail-logging-s3-info.html)

`PutObject` 같은 객체 수준 요청은 CloudTrail 데이터 이벤트입니다. B계정에서 업로드 기록을 남기려면 버킷의 데이터 이벤트 기록을 따로 켜야 합니다. CloudTrail 기록의 `vpcEndpointId` 필드는 요청이 거친 VPC Endpoint를 나타내므로, 요청이 Endpoint를 거쳤는지 확인하는 데 씁니다([CloudTrail record contents](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-event-reference-record-contents.html)).

[⬆ 목차로 돌아가기](#목차)

---

## 10. 비용

| 항목                               | 부담 계정 | 설명                                                                 |
|------------------------------------|-----------|----------------------------------------------------------------------|
| Gateway Endpoint                   | 없음      | 추가 요금이 없습니다                                                 |
| NAT Gateway(Endpoint 없이 나갈 때) | A계정     | 시간당 요금과 처리한 데이터 GB당 요금이 붙습니다                     |
| S3로 들어오는 데이터 전송          | 없음      | S3 요금표에서 요금 예외로 둡니다                                     |
| 저장 비용                          | B계정     | 버킷 소유자가 냅니다                                                 |
| 요청 비용(`PUT` 등)                | B계정     | 기본은 버킷 소유자가 냅니다. Requester Pays 버킷이면 요청자가 냅니다 |
| KMS 고객 관리 키 보관              | B계정     | 키 1개 월 $1(시간 단위 계산). 업로드 계정이 늘어도 키는 1개          |
| KMS 요청(SSE-KMS일 때)             | 미확인    | 호출 계정이 냄. 이 방식의 청구 계정은 공식 문서에 없음               |

**원문 인용과 풀이**

> "Data processing charges apply for each gigabyte processed through the NAT gateway"
> — [Amazon VPC pricing](https://aws.amazon.com/vpc/pricing/)

Endpoint 없이 NAT Gateway로 S3에 올리면 올린 양만큼 처리 요금이 붙습니다. 업로드 양이 많을수록 Gateway Endpoint의 절감 효과가 커집니다.

> "You pay for all bandwidth into and out of Amazon S3, except for the following:"
> — [Amazon S3 pricing](https://aws.amazon.com/s3/pricing/) (Data Transfer)

같은 요금표의 예외 목록에는 인터넷에서 S3로 들어오는 데이터와, S3 버킷에서 같은 리전의 AWS 서비스로 나가는 데이터가 있습니다. 업로드 자체에는 전송 요금이 붙지 않습니다.

> "The bucket owner always pays the cost of storing data."
> — [Using Requester Pays buckets](https://docs.aws.amazon.com/AmazonS3/latest/userguide/RequesterPaysBuckets.html)

A계정이 올린 데이터라도 저장 비용은 B계정(버킷 소유자)이 냅니다. 비용을 업로드하는 쪽에 돌리려면 Requester Pays 설정을 검토하되, 이 설정으로도 저장 비용은 옮겨지지 않습니다.

버킷이 SSE-KMS이면 아래 KMS 요금이 더해집니다. 이 방식은 [KMS 암호화](#kms-암호화)대로 B계정 고객 관리 키가 필요합니다.

> "Each AWS KMS key that you create in AWS KMS costs $1/month (prorated hourly)."
> — [AWS KMS pricing](https://aws.amazon.com/kms/pricing/)

고객 관리 키는 개수만큼 월 요금이 붙고 시간 단위로 나눠 계산합니다. 키는 받는 쪽인 B계정에 하나만 두면 되므로 업로드하는 계정이 늘어도 키 요금은 늘지 않습니다.

> "no charge for customer managed KMS keys" … "scheduled for deletion"
> — [AWS KMS pricing](https://aws.amazon.com/kms/pricing/) (일부 발췌)

삭제를 예약한 키는 대기 기간(7~30일) 동안 요금이 없습니다. 대기 중에 삭제를 취소하면 예약하지 않았던 것처럼 그 기간도 과금됩니다. AWS 관리 키(`aws/s3`)는 만들고 보관하는 요금이 없습니다.

> "AWS KMS provides a free tier of 20,000 requests/month"
> — [AWS KMS pricing](https://aws.amazon.com/kms/pricing/)

SSE-KMS 업로드는 S3가 KMS에 데이터 키를 요청하므로 업로드 횟수만큼 KMS 요청이 생깁니다. 무료 범위를 넘는 요청 단가는 같은 요금표에서 리전별로 확인합니다(요금표 예시 계산은 대칭 키 요청 1만 건당 $0.03을 씀).

> "the AWS account that makes the API request is charged"
> — [AWS KMS pricing](https://aws.amazon.com/kms/pricing/) (일부 발췌)

다른 계정의 키를 쓰면 요청 요금은 API를 호출한 계정이 냅니다. 키 보관 요금은 키를 가진 B계정이 냅니다.

> "can reduce AWS KMS request costs by up to 99 percent"
> — [Reducing the cost of SSE-KMS with Amazon S3 Bucket Keys](https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucket-key.html) (일부 발췌)

버킷 키를 켜면 S3가 KMS에 보내는 요청이 줄어듭니다. 같은 문서는 절감 폭이 요청 주체 수와 요청 패턴에 따라 달라진다고 설명하므로, 업로드 계정·Role이 많을수록 절감 폭이 작아질 수 있습니다.

업로드 계정이 여러 개여도(예: 10개 계정의 EC2) KMS 키는 B계정에 1개만 둡니다. 계정을 늘릴 때는 버킷 정책과 키 정책 양쪽에 각 계정의 Role을 더합니다.

- 요금 단가는 리전과 시점에 따라 바뀌므로 위 공식 요금표에서 확인합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 11. 확인 체크리스트

| #  | 항목                                 | 확인 방법                                       |
|----|--------------------------------------|-------------------------------------------------|
| 1  | Gateway Endpoint 생성                | describe-vpc-endpoints                          |
| 2  | 라우트 테이블에 pl-xxx 경로          | describe-route-tables                           |
| 3  | B계정 버킷 정책 (업로드 Role만 허용) | s3api get-bucket-policy                         |
| 4  | 업로드 Role이 EC2에 연결됨           | ec2 describe-iam-instance-profile-associations  |
| 5  | B 버킷이 A계정 VPC와 같은 리전       | s3api get-bucket-location                       |
| 6  | A계정 IAM Role (B버킷 PutObject)     | iam get-role-policy                             |
| 7  | B 버킷 Object Ownership              | s3api get-bucket-ownership-controls             |
| 8  | B 버킷 기본 암호화와 KMS 키 정책     | s3api get-bucket-encryption, kms get-key-policy |
| 9  | EC2 IMDSv2 강제                      | ec2 describe-instances (MetadataOptions)        |
| 10 | 자격증명이 EC2 Role인지              | sts get-caller-identity                         |
| 11 | EC2 → S3 업로드와 B계정 확인         | aws s3 cp, s3api head-object                    |
| 12 | CLI 설정에 옛 `role_arn` 없음        | cat ~/.aws/config                               |

[⬆ 목차로 돌아가기](#목차)

---

## 12. 확인 범위

아래 AWS 공식 문서에서 이 문서의 인용문을 원문과 대조했습니다(인용문 대조 2026-12-04, 이후 더한 행은 행마다 날짜를 적음). 정책과 명령 예시는 실제 계정에서 실행해 보지 않았습니다(아래 "실제 계정 시험" 행은 예외).

| 내용                                                                                                    | 확인 결과                                                                                                                      |
|---------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------|
| Gateway Endpoint 무료, 같은 리전만                                                                      | 공식 문서 원문 확인                                                                                                            |
| Gateway Endpoint를 피어링·VPN·Direct Connect·Transit Gateway 너머에서 못 씀                             | 공식 문서 원문 확인                                                                                                            |
| 보안 그룹 아웃바운드가 없으면 Gateway Endpoint 경로도 시간 초과, S3 접두사 목록 443 허용 뒤 업로드 성공 | 실제 계정 시험(2026-12-16). 같은 Gateway Endpoint 경로를 AssumeRole 자격증명으로 시험했고, 버킷 정책 방식 자체는 실행하지 않음 |
| 버킷 정책 방식: STS 경로 없이 EC2 Role로 업로드, 버킷 정책 문장 추가·삭제에 따라 허용·거부              | 실제 계정 시험(2026-12-16). 계정 하나에서 시험해 계정 간 조건(A계정 IAM 정책도 필요)과 SSE-KMS는 시험하지 않음                 |
| Endpoint 경유 시 `aws:SourceIp` 불가, `aws:VpcSourceIp` 안내                                            | 공식 문서 원문 확인                                                                                                            |
| Endpoint 정책 예시의 `s3:ResourceAccount`                                                               | 공식 문서 예시 확인                                                                                                            |
| Object Ownership 기본값과 Object writer 소유                                                            | 공식 문서 원문 확인                                                                                                            |
| `AccessControlListNotSupported` 오류                                                                    | 공식 문서 원문 확인                                                                                                            |
| `aws/s3` 관리 키 계정 간 공유 불가, 키 정책 변경 불가                                                   | 공식 문서 원문 확인                                                                                                            |
| 고객 관리 키의 외부 계정 허용                                                                           | 공식 문서 원문 확인                                                                                                            |
| 멀티파트 업로드의 `kms:Decrypt`·`kms:GenerateDataKey`                                                   | 공식 문서 원문 확인                                                                                                            |
| `s3:PutObject`가 멀티파트 시작·완료를 포함                                                              | 공식 권한 표 확인(`UploadPart`는 원문 미확인)                                                                                  |
| Pre-signed URL 최대 7일, 임시 자격증명 만료 시 무효                                                     | 공식 문서 원문 확인                                                                                                            |
| 단일 PUT 5GB                                                                                            | 공식 문서 원문 확인                                                                                                            |
| `credential_source = Ec2InstanceMetadata`                                                               | 공식 문서 원문 확인                                                                                                            |
| `aws:PrincipalOrgID`                                                                                    | 공식 문서 원문 확인                                                                                                            |
| 복제본 소유자 변경, 다른 계정 버킷의 Access Point                                                       | 공식 문서 원문 확인                                                                                                            |
| CloudTrail 데이터 이벤트 기본 미기록, `vpcEndpointId` 필드                                              | 공식 문서 원문 확인(`vpcEndpointId`는 일반 필드 정의로 확인)                                                                   |
| NAT Gateway 시간당·GB당 요금, S3 전송 요금 예외, 저장 비용은 버킷 소유자                                | 공식 요금표·문서 원문 확인                                                                                                     |
| Endpoint 정책이 막는 AWS 소유 버킷의 구체적인 이름                                                      | 미확인(서비스·OS별 공식 문서에서 확인)                                                                                         |
| KMS 키 월 $1·삭제 예약 키 무료·요청 무료 범위·호출 계정 과금, 버킷 키 최대 99% 절감                     | 공식 요금표·문서 원문 확인(2026-12-15)                                                                                         |
| S3가 대신 부르는 계정 간 KMS 호출의 청구 계정                                                           | 미확인                                                                                                                         |
| 콘솔 메뉴 이름(영어 콘솔)                                                                               | 공식 문서 절차 기준, 화면 직접 확인 안 함                                                                                      |
| 괄호 안 한국어 콘솔 이름                                                                                | 화면 예시가 있는 단계만 한국어 콘솔 화면으로 확인(2026-12-14·15), 나머지는 미확인                                              |
| 새 범용 버킷 기본값(ACL 비활성화, 퍼블릭 액세스 차단, SSE-S3), `create-bucket`의 `LocationConstraint`   | 공식 문서 원문 확인(2026-12-15)                                                                                                |
| 인스턴스당 Role 하나, 콘솔 Role 생성 때 Instance Profile 자동 생성, EC2 신뢰 정책                       | 공식 문서 원문 확인(2026-12-15)                                                                                                |
| Role을 지운 뒤 리소스 기반 정책에 고유 ID가 남음                                                        | 공식 문서 원문 확인(2026-12-15)                                                                                                |
| 아직 없는 Role ARN을 Principal로 넣은 버킷 정책의 저장 거부                                             | 미확인(공식 문서에서 원문을 찾지 못함). 설정 순서는 이를 피하도록 Role을 먼저 만듦                                             |
| 역할 생성 2단계의 인라인 정책 생성 화면                                                                 | 한국어 콘솔 화면 확인(2026-12-15). 역할 생성 버튼은 누르지 않음                                                                |
| CLI 확인 명령의 출력 필드와 상태 값(`associated`, `applied` 등)                                         | 공식 AWS CLI 참조 확인(2026-12-15). 명령은 실제 계정에서 실행하지 않음                                                         |

[⬆ 목차로 돌아가기](#목차)

---

## 13. 기타 사항

업로드 자체에는 필요 없지만, 올린 파일을 백업으로 보관하거나 A계정에도 원본을 남길 때 더하는 운영 설정과, AssumeRole 방식에서 이 방식으로 옮기는 순서입니다.

### 삭제·변조 방지 (백업 용도)

B계정 버킷을 백업 보관용으로 쓴다면, A계정이 침해되어도 백업이 지워지지 않게 하는 설정이 함께 필요합니다.

- 업로드 Role에는 `s3:PutObject`만 두고 `s3:DeleteObject`·`s3:DeleteObjectVersion`은 주지 않습니다. 이 문서의 정책 예시가 이미 그렇게 되어 있습니다.
- B계정 버킷의 버전 관리를 켜고, 오래된 백업 정리는 업로더가 아니라 B계정의 Lifecycle 규칙이 맡게 합니다.
- 보존 기간 동안 삭제를 막으려면 S3 Object Lock을 씁니다. 정한 기간 동안 객체를 지우거나 덮어쓰지 못하게 하며, 버전 관리가 켜져 있어야 합니다.
- KMS 키를 쓴다면 키도 B계정이 소유하게 합니다. 키가 비활성화되거나 삭제되면 그 키로 암호화한 백업은 복구할 수 없습니다.
- 버전 관리는 기본으로 꺼져 있고 단순 업로드에는 필요 없습니다. 켜면 이전 버전도 저장 요금이 붙고, 한 번 켜면 끌 수 없으며 일시 중지만 됩니다. 켰다면 Lifecycle 규칙에 이전 버전 만료(`NoncurrentVersionExpiration`)를 둡니다.

### A계정 버킷에 업로드한 뒤 B계정으로 복제

A계정도 원본을 보관해야 하거나, B계정 정책이 바뀌어도 업로드가 멈추지 않게 하고 싶다면, A계정 자체 버킷에 업로드하고 S3 Replication으로 B계정 버킷에 복제합니다.

**원문 인용과 풀이**

> "change replica ownership to the AWS account that owns the destination bucket."
> — [Changing the replica owner](https://docs.aws.amazon.com/AmazonS3/latest/userguide/replication-change-owner.html) (일부 발췌)

복제 규칙에 소유자 변경 옵션을 두면, B계정 버킷에 생기는 복제본을 B계정이 소유합니다. 이 옵션이 없으면 복제본의 소유자가 원본 계정으로 남을 수 있습니다.

```text
"Destination": {
  "Bucket": "arn:aws:s3:::<B계정 버킷>",
  "Account": "<B계정 ID>",
  "AccessControlTranslation": {
    "Owner": "Destination"
  }
}
```

- 양쪽 버킷 모두 버전 관리(Versioning)를 켜야 합니다.
- B계정 버킷 정책은 A계정 복제 Role에 `s3:ReplicateObject`를 허용합니다. 대상 버킷이 **BucketOwnerEnforced**가 아니면 소유자 변경 옵션과 `s3:ObjectOwnerOverrideToBucketOwner`도 허용합니다. BucketOwnerEnforced면 이 권한 없이도 객체 소유자가 B계정이 됩니다([Changing the replica owner](https://docs.aws.amazon.com/AmazonS3/latest/userguide/replication-change-owner.html)).
- 저장 비용이 양쪽에서 들고 복제 요금이 더해지므로, 원본 보관이 꼭 필요할 때만 고릅니다.

### AssumeRole 방식에서 옮길 때

B계정 Role을 맡아 올리던 구성([AssumeRole 가이드](archive/s3_cross_account_assume_role_upload_guide.md))을 이 방식으로 바꿀 때는 업로드가 끊기지 않도록 B계정 허용을 먼저 넣고 서버를 바꿉니다. 서버가 여러 대이면 한 대씩 옮깁니다.

| 순서 | 계정  | 작업                                                                                       | 순서를 지키는 이유                                           |
|------|-------|--------------------------------------------------------------------------------------------|--------------------------------------------------------------|
| 1    | A계정 | 업로드 Role 만들기(3절). 기존 인스턴스 Role에 권한을 더해도 됨                             | 2·3의 Principal이 이 Role을 가리킴                           |
| 2    | B계정 | 버킷 정책에 1의 Role 허용 문장 추가(4절). 기존 문장은 지우지 않음                          | 지금 동작하는 AssumeRole 경로를 유지                         |
| 3    | B계정 | SSE-KMS면 키 정책에 1의 Role 문장 추가([KMS 암호화](#kms-암호화))                          | 빠지면 Role을 바꾼 뒤 KMS 오류로 업로드 실패                 |
| 4    | A계정 | S3 Gateway Endpoint와 보안 그룹 아웃바운드 443 → S3 접두사 목록(2절). 이미 있으면 그대로   | 서버가 있는 VPC마다 필요                                     |
| 5    | A계정 | EC2 인스턴스 Role을 1의 Role로 교체(새 Role을 만든 경우)                                   | 2·3보다 먼저 바꾸면 그 사이 `AccessDenied`                   |
| 6    | 서버  | `~/.aws/config`에서 `role_arn`·`credential_source` 줄과 업로드 스크립트의 `--profile` 정리 | 남겨 두면 CLI가 옛 B계정 Role을 맡으려 해서 신뢰 정책에 막힘 |
| 7    | 서버  | [6. 테스트](#6-테스트)로 확인하고 정기 백업 작업을 한 번 수동 실행                         | 실제 백업 경로로 확인                                        |

모든 서버를 옮긴 뒤 옛 구성을 정리합니다. 삭제는 되돌릴 수 없으므로 하나씩 확인하며 지웁니다.

- B계정: 업로드 Role(신뢰 정책에 다른 계정이 없는지 먼저 확인), KMS 키 정책의 옛 Role 문장
- A계정: 옛 인스턴스 Role의 `sts:AssumeRole` 권한, STS Interface Endpoint와 그 보안 그룹(같은 VPC에서 STS를 부르는 다른 서버가 없는지 먼저 확인), 보안 그룹 아웃바운드의 Endpoint 보안 그룹 443 규칙
- 지우기 전에 B계정 업로드 Role의 신뢰 정책에서 A계정 Role을 먼저 빼 두면, 옛 경로를 쓰는 곳이 남았는지 며칠 지켜볼 수 있습니다.

### 기타 사항 점검

| # | 항목                              | 확인 방법                                                  |
|---|-----------------------------------|------------------------------------------------------------|
| 1 | 백업 용도면 버전 관리·Object Lock | s3api get-bucket-versioning, get-object-lock-configuration |

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- AWS S3 Gateway Endpoint: [docs.aws.amazon.com](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html) — ★★★☆☆
- AWS Cross-Account S3 Access: [docs.aws.amazon.com](https://docs.aws.amazon.com/AmazonS3/latest/userguide/example-walkthroughs-managing-access-example2.html) — ★★★☆☆
- S3 Object Ownership: [docs.aws.amazon.com](https://docs.aws.amazon.com/AmazonS3/latest/userguide/about-object-ownership.html) — ★★★☆☆
- S3 Object Ownership 오류: [docs.aws.amazon.com](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-ownership-error-responses.html) — ★★★☆☆
- S3 SSE-KMS: [docs.aws.amazon.com](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingKMSEncryption.html) — ★★★☆☆
- S3 멀티파트 업로드: [docs.aws.amazon.com](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpuoverview.html) — ★★★☆☆
- KMS 외부 계정 허용: [docs.aws.amazon.com](https://docs.aws.amazon.com/kms/latest/developerguide/key-policy-modifying-external-accounts.html) — ★★★☆☆
- S3 Pre-signed URL: [docs.aws.amazon.com](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html) — ★★★☆☆
- S3 업로드 한도: [docs.aws.amazon.com](https://docs.aws.amazon.com/AmazonS3/latest/userguide/upload-objects.html) — ★★★☆☆
- AWS CLI IAM Role 사용: [docs.aws.amazon.com](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-role.html) — ★★★☆☆
- IAM 전역 조건 키: [docs.aws.amazon.com](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html) — ★★★☆☆
- S3 Access Point 정책: [docs.aws.amazon.com](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-points-policies.html) — ★★★☆☆
- S3 복제본 소유자 변경: [docs.aws.amazon.com](https://docs.aws.amazon.com/AmazonS3/latest/userguide/replication-change-owner.html) — ★★★☆☆
- S3 CloudTrail 기록: [docs.aws.amazon.com](https://docs.aws.amazon.com/AmazonS3/latest/userguide/cloudtrail-logging-s3-info.html) — ★★★☆☆
- CloudTrail 기록 필드: [docs.aws.amazon.com](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-event-reference-record-contents.html) — ★★★☆☆
- S3 Requester Pays: [docs.aws.amazon.com](https://docs.aws.amazon.com/AmazonS3/latest/userguide/RequesterPaysBuckets.html) — ★★★☆☆
- Amazon S3 요금: [aws.amazon.com](https://aws.amazon.com/s3/pricing/) — ★★★☆☆
- Amazon VPC 요금: [aws.amazon.com](https://aws.amazon.com/vpc/pricing/) — ★★★☆☆
- [S3 서버 측 암호화 개념](s3_server_side_encryption_concepts.md) — SSE-S3·SSE-KMS·DSSE-KMS·SSE-C 비교와 선택 기준
- [AWS KMS 개념](../../04_security/cloud/aws_key_management/aws_kms_concepts.md) — 키 종류, 키 정책, 계정 간 사용, 비용
- [STS AssumeRole로 다른 계정 S3에 업로드하는 가이드](archive/s3_cross_account_assume_role_upload_guide.md) — AssumeRole 방식(웹·CLI)
- [STS AssumeRole 설정 가이드](sts_assume_role.md)
- [S3 Object Lock](s3_object_lock.md)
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

**작성일**: 2026-04-08

**마지막 업데이트**: 2026-12-22

© 2026 siasia86. Licensed under CC BY 4.0.
