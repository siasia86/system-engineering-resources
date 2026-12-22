# 다른 계정 VPC Peering 가이드

A계정(요청 측) VPC와 B계정(수락 측) VPC를 VPC Peering으로 연결하는 절차를 계정별로 정리합니다. 같은 리전 연결을 기본으로 설명하고, 리전까지 다를 때 바뀌는 점은 각 절과 [1. 개요](#1-개요)의 비교표에 함께 적었습니다. 각 단계는 AWS 웹 콘솔과 AWS CLI 두 방법으로 설명합니다.

개념(상태, 제한 사항, 할당량, 다른 연결 방식과 비교)은 [VPC Peering 개념](vpc_peering_concepts.md)에 정리했습니다.

## 목차

| 섹션                                                                                                                          |
|-------------------------------------------------------------------------------------------------------------------------------|
| [1. 개요](#1-개요) / [2. 사전 조건](#2-사전-조건) / [3. A계정: 피어링 요청](#3-a계정-피어링-요청)                             |
| [4. B계정: 요청 수락](#4-b계정-요청-수락) / [5. 양쪽 라우팅 테이블](#5-양쪽-라우팅-테이블) / [6. 보안 그룹](#6-보안-그룹)     |
| [7. DNS 해석](#7-dns-해석) / [8. 통신 확인](#8-통신-확인) / [9. 비용](#9-비용) / [10. 삭제와 권한 회수](#10-삭제와-권한-회수) |
| [11. 트러블슈팅](#11-트러블슈팅) / [12. 확인 범위](#12-확인-범위)                                                             |

---

## 1. 개요

### 구성도

```
Account-A (requester, region R)            Account-B (accepter, region R)
┌──────────────────────────────┐            ┌──────────────────────────────┐
│ VPC-A: 10.0.0.0/16           │ VPC Peering│ VPC-B: 10.1.0.0/16           │
│ ┌──────────────────────────┐ │ (pcx-...)  │ ┌──────────────────────────┐ │
│ │ Subnet: 10.0.1.0/24      │ │<==========>│ │ Subnet: 10.1.1.0/24      │ │
│ │ EC2: 10.0.1.10           │ │            │ │ EC2: 10.1.1.10           │ │
│ └──────────────────────────┘ │            │ └──────────────────────────┘ │
│ RTB: 10.1.0.0/16 -> pcx-...  │            │ RTB: 10.0.0.0/16 -> pcx-...  │
│ SG : allow from 10.1.0.0/16  │            │ SG : allow from 10.0.0.0/16  │
└──────────────────────────────┘            └──────────────────────────────┘
  1. A: create-vpc-peering-connection  ---> 2. B: accept-vpc-peering-connection
  3. A: route + SG + DNS option (A side)    3. B: route + SG + DNS option (B side)
```

1. A계정이 B계정 VPC를 상대로 피어링 연결을 요청합니다. 이때 B계정 ID와 B계정 VPC ID가 필요합니다.
2. B계정이 요청을 수락하면 연결이 `active`가 됩니다.
3. 두 계정이 각자 자기 VPC의 라우팅 테이블·보안 그룹·DNS 옵션을 설정합니다. 상대 계정의 리소스는 고칠 수 없으므로 한쪽만 설정하면 통신이 되지 않습니다.

### 같은 계정 피어링과 다른 점

| 항목             | 같은 계정               | 다른 계정 (이 문서)                       |
|------------------|-------------------------|-------------------------------------------|
| 수락             | 같은 계정이 요청·수락   | B계정이 따로 로그인해 수락                |
| 요청에 필요한 값 | 상대 VPC ID             | 상대 VPC ID + B계정 ID(`--peer-owner-id`) |
| 라우팅·보안 그룹 | 한 계정이 양쪽 설정     | 각 계정이 자기 쪽만 설정                  |
| DNS 해석 옵션    | 한 번에 양쪽 켤 수 있음 | 요청 측 옵션은 A, 수락 측 옵션은 B가 켬   |
| 보안 그룹 참조   | `sg-...`                | `<B계정 ID>/sg-...` (같은 리전일 때만)    |
| 태그             | 한 곳에서 관리          | 만든 계정에만 붙음. 상대 계정은 따로 붙임 |
| 거절된 요청 표시 | 2시간                   | 요청 측 2일, 수락 측 2시간                |

### 리전도 다를 때 바뀌는 점

| 항목             | 같은 리전                     | 다른 리전                             |
|------------------|-------------------------------|---------------------------------------|
| 요청             | 기본 명령                     | 요청 측 리전에서 `--peer-region` 지정 |
| 수락             | 같은 리전                     | B계정이 **수락 측 VPC 리전**에서 수락 |
| 보안 그룹        | 상대 보안 그룹 참조 가능      | 참조 불가, 상대 VPC CIDR 사용         |
| 사설 DNS 이름    | RFC 1918 대역이면 옵션 불필요 | RFC 1918 대역이어도 DNS 옵션 필요     |
| MTU              | 9001바이트                    | 8500바이트                            |
| 데이터 전송 요금 | 같은 AZ 무료, AZ 간 유료      | 리전 간 전송 요금                     |

같은 계정 리전 간 구성의 전체 절차는 [Inter-Region VPC Peering 가이드](vpc_peering_inter_region_guide.md)에 있습니다.

### 자리표시자

| 자리표시자   | 뜻                                 | 예                      |
|--------------|------------------------------------|-------------------------|
| `<리전>`     | 두 VPC가 있는 리전(같은 리전일 때) | `ap-northeast-2`        |
| `<B 리전>`   | B계정 VPC 리전(리전이 다를 때)     | `us-east-1`             |
| `<A계정 ID>` | 요청 측 12자리 계정 ID             | `111122223333`          |
| `<B계정 ID>` | 수락 측 12자리 계정 ID             | `444455556666`          |
| `<A VPC>`    | A계정 VPC ID, CIDR `10.0.0.0/16`   | `vpc-aaaaaaaaaaaaaaaaa` |
| `<B VPC>`    | B계정 VPC ID, CIDR `10.1.0.0/16`   | `vpc-bbbbbbbbbbbbbbbbb` |
| `<pcx>`      | 피어링 연결 ID                     | `pcx-xxxxxxxxxxxxxxxxx` |
| `<A rtb>`    | A계정 라우팅 테이블 ID             | `rtb-aaaaaaaaaaaaaaaaa` |
| `<B rtb>`    | B계정 라우팅 테이블 ID             | `rtb-bbbbbbbbbbbbbbbbb` |
| `<A sg>`     | A계정 EC2 보안 그룹 ID             | `sg-aaaaaaaaaaaaaaaaa`  |
| `<B sg>`     | B계정 EC2 보안 그룹 ID             | `sg-bbbbbbbbbbbbbbbbb`  |

🔵 콘솔 메뉴 이름은 AWS 공식 문서의 영어 콘솔 이름으로 적었습니다. 화면 예시가 있는 단계에는 한국어 콘솔 이름을 괄호로 함께 적었습니다([12. 확인 범위](#12-확인-범위)).

[⬆ 목차로 돌아가기](#목차)

---

## 2. 사전 조건

| 항목         | 조건                                                                           |
|--------------|--------------------------------------------------------------------------------|
| CIDR 겹침    | 두 VPC의 IPv4·IPv6 CIDR이 하나라도 겹치면 안 됨(보조 CIDR 포함)                |
| 전이 라우팅  | 지원 안 함. A-B, A-C가 연결되어도 B-C는 A를 거쳐 통신 못 함                    |
| 경계 라우팅  | 상대 VPC의 인터넷 게이트웨이·NAT·VPN·Direct Connect·Gateway Endpoint 사용 불가 |
| 연결 수      | 두 VPC 사이에는 피어링 연결 하나만 가능                                        |
| 상대 VPC DNS | 상대 VPC의 Amazon DNS 서버에 접속·질의할 수 없음                               |
| 공유 VPC     | VPC 소유자만 피어링 연결을 만들고 수락할 수 있음(참여 계정 불가)               |

CIDR이 겹친 상태로 요청하면 연결 상태가 바로 `failed`가 됩니다. IPv6 CIDR이 서로 달라도 IPv4 CIDR이 겹치면 같습니다.

### 할당량

| 할당량                         | 기본값       | 조정           |
|--------------------------------|--------------|----------------|
| VPC당 활성 피어링 연결         | 50           | 가능(최대 125) |
| 수락 대기 중인 요청(계정당)    | 25           | 가능           |
| 수락하지 않은 요청의 만료 시간 | 1주(168시간) | 불가           |

라우팅 테이블당 경로 수에도 할당량이 있습니다. 한 VPC에 피어링이 많으면 라우팅 테이블을 나눠 씁니다.

### 계정별 IAM 권한

| 계정  | 작업                 | IAM 동작                                                           |
|-------|----------------------|--------------------------------------------------------------------|
| A계정 | 피어링 요청          | `ec2:CreateVpcPeeringConnection`                                   |
| B계정 | 수락·거절            | `ec2:AcceptVpcPeeringConnection`, `ec2:RejectVpcPeeringConnection` |
| 양쪽  | 조회(콘솔 목록 포함) | `ec2:DescribeVpcPeeringConnections`, `ec2:DescribeVpcs`            |
| 양쪽  | 경로 추가            | `ec2:CreateRoute`, `ec2:ReplaceRoute`                              |
| 양쪽  | 보안 그룹 규칙       | `ec2:AuthorizeSecurityGroupIngress`                                |
| 양쪽  | DNS 옵션             | `ec2:ModifyVpcPeeringConnectionOptions`                            |
| 양쪽  | 삭제                 | `ec2:DeleteVpcPeeringConnection`                                   |

A계정 요청 권한은 VPC 리소스와 피어링 연결 리소스 두 가지에 모두 필요합니다. `CreateVpcPeeringConnection`의 VPC 리소스는 항상 요청 측 VPC입니다.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "ec2:CreateVpcPeeringConnection",
      "Resource": "arn:aws:ec2:<리전>:<A계정 ID>:vpc/<A VPC>"
    },
    {
      "Effect": "Allow",
      "Action": "ec2:CreateVpcPeeringConnection",
      "Resource": "arn:aws:ec2:<리전>:<A계정 ID>:vpc-peering-connection/*",
      "Condition": {
        "ArnEquals": {
          "ec2:AccepterVpc": "arn:aws:ec2:<리전>:<B계정 ID>:vpc/<B VPC>"
        }
      }
    }
  ]
}
```

B계정 수락 권한은 `ec2:RequesterVpc` 조건으로 A계정 VPC에서 온 요청만 받도록 좁힐 수 있습니다. 모르는 계정의 요청을 실수로 수락하는 일을 막습니다.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "ec2:AcceptVpcPeeringConnection",
      "Resource": "arn:aws:ec2:<리전>:<B계정 ID>:vpc-peering-connection/*",
      "Condition": {
        "ArnEquals": {
          "ec2:RequesterVpc": "arn:aws:ec2:<리전>:<A계정 ID>:vpc/*"
        }
      }
    },
    {
      "Effect": "Allow",
      "Action": "ec2:AcceptVpcPeeringConnection",
      "Resource": "arn:aws:ec2:<리전>:<B계정 ID>:vpc/<B VPC>"
    }
  ]
}
```

- 3절처럼 이름 태그를 붙여 요청하면 위 A계정 정책만으로는 거부됩니다. 피어링 연결 리소스에 `ec2:CreateTags`도 허용합니다(조건 `ec2:CreateAction`을 `CreateVpcPeeringConnection`으로 두면 생성할 때만 허용).
- 위 두 정책은 같은 리전 기준입니다. 리전이 다르면 `ec2:AccepterVpc` 값과 B계정 정책의 `Resource` ARN(피어링 연결·VPC)에는 `<B 리전>`을 넣고, `ec2:RequesterVpc` 값에는 A계정 VPC 리전을 넣습니다.
- `ec2:DescribeVpcPeeringConnections`는 리소스 수준 권한을 지원하지 않아 `Resource`를 `"*"`로 둡니다.
- 위 두 정책은 AWS 공식 예시를 이 문서의 자리표시자로 바꾼 것입니다. 경로·보안 그룹 권한은 운영 중인 네트워크 관리 권한을 그대로 씁니다.

[⬆ 목차로 돌아가기](#목차)

---

## 3. A계정: 피어링 요청

요청 전에 B계정에게서 `<B계정 ID>`, `<B VPC>`, B계정 VPC CIDR(겹침 확인용)을 받습니다.

### 웹 콘솔

1. A계정 콘솔 → **VPC** → 리전 선택기에서 `<A VPC>`가 있는 리전 선택
2. **Peering connections**(피어링 연결) → **Create peering connection**(피어링 연결 생성)
3. (선택) **Name**(이름)에 이름 입력(`Name` 태그가 만들어짐)
4. **VPC ID (Requester)**(VPC ID(요청자))에서 `<A VPC>` 선택
5. **Select another VPC to peer with**(피어링할 다른 VPC 선택) 영역
   - **Account**(계정): **Another account**(다른 계정) 선택 → **Account ID**(계정 ID)에 `<B계정 ID>` 입력
   - **Region**(리전): 같은 리전이면 **This Region**(현재 리전) 유지, 다르면 **Another Region**(다른 리전) → `<B 리전>` 선택
   - **VPC ID (Accepter)**(VPC ID(수락자)): `<B VPC>` 입력
6. **Create peering connection**(피어링 연결 생성) → 상태가 `pending-acceptance`인지 확인

#### 화면 예시

한국어 콘솔 화면입니다. 빨간 테두리는 누르거나 확인할 항목이고, VPC ID·CIDR·라우팅 테이블 ID·게이트웨이 ID·리전은 자리표시자로 가렸습니다. 계정 ID와 수락자 VPC ID 칸은 문서 예시 값(계정 ID `111122223333`)으로 채운 화면이며, 실제로는 B계정 ID와 B계정 VPC ID를 넣습니다. 콘솔 화면은 바뀔 수 있습니다(캡처일 2026-12-15).

→ **4~6단계** **Create peering connection**(피어링 연결 생성)

- **VPC ID (Requester)**(VPC ID(요청자)): `<A VPC>` 선택
- **Account**(계정): **Another account**(다른 계정) 선택
- **Account ID**(계정 ID): `<B계정 ID>` 입력
- **VPC ID (Accepter)**(VPC ID(수락자)): `<B VPC>` 입력
- **Create peering connection**(피어링 연결 생성)

![피어링 연결 생성 화면에서 요청자 VPC ID, 다른 계정, 계정 ID, 수락자 VPC ID 입력칸과 피어링 연결 생성 버튼에 빨간 테두리](../../98_image/vpc-peering-cross-account-guide/vpc_peering_create_other_account.png)

### CLI

```bash
# A계정 자격증명으로 실행 (A VPC가 있는 리전)
aws ec2 create-vpc-peering-connection \
  --vpc-id <A VPC> \
  --peer-vpc-id <B VPC> \
  --peer-owner-id <B계정 ID> \
  --tag-specifications 'ResourceType=vpc-peering-connection,Tags=[{Key=Name,Value=a-to-b}]' \
  --region <리전>

# 리전이 다르면 위 명령 대신 아래를 실행 (수락 측 리전을 더함)
aws ec2 create-vpc-peering-connection \
  --vpc-id <A VPC> \
  --peer-vpc-id <B VPC> \
  --peer-owner-id <B계정 ID> \
  --peer-region <B 리전> \
  --region <리전>

# 확인: 출력의 <pcx> 상태 (A계정)
aws ec2 describe-vpc-peering-connections --vpc-peering-connection-ids <pcx> --region <리전> \
  --query 'VpcPeeringConnections[].[VpcPeeringConnectionId,Status.Code,ExpirationTime]' --output text
# 기대: <pcx>  pending-acceptance  <만료 시각> (initiating-request이면 잠시 뒤 다시 확인)
```

🟡 `--peer-owner-id`의 기본값은 요청하는 자기 계정 ID이고, `--peer-region`의 기본값은 요청하는 리전입니다. 다른 계정과 연결할 때는 반드시 넣습니다.

출력의 `VpcPeeringConnectionId`(`<pcx>`)와 `ExpirationTime`을 B계정에 알려 줍니다. 태그는 만든 계정에만 붙으므로 B계정이 같은 이름을 쓰려면 B계정에서 따로 붙입니다.

[⬆ 목차로 돌아가기](#목차)

---

## 4. B계정: 요청 수락

요청은 만든 뒤 7일 안에 수락하지 않으면 `expired`가 되고, 그 뒤에는 수락도 거절도 할 수 없습니다. 이때는 A계정이 다시 요청합니다.

> "by default, requests expire after 7 days."
> — [Accept or reject a VPC peering connection](https://docs.aws.amazon.com/vpc/latest/peering/accept-vpc-peering-connection.html) (일부 발췌)

수락하지 않은 요청은 기본 7일 뒤 만료됩니다. 할당량 표에서도 이 값(168시간)은 조정할 수 없는 항목입니다.

### 웹 콘솔

1. B계정 콘솔 → 리전 선택기에서 **`<B VPC>`가 있는 리전** 선택
2. **Peering connections**(피어링 연결) → 상태가 `pending-acceptance`인 연결 선택
3. 요청 측 계정 ID와 VPC ID가 예상한 A계정 값인지 확인
4. **Actions**(작업) → **Accept request**(요청 수락) → 확인 창에서 **Accept request**(요청 수락)
5. (선택) **Modify my route tables now**(지금 내 라우팅 테이블 수정)를 눌러 [5. 양쪽 라우팅 테이블](#5-양쪽-라우팅-테이블)로 이동

#### 화면 예시

한국어 콘솔 화면입니다. 빨간 테두리는 누르거나 확인할 항목이고, 계정 ID·피어링 연결 ID·이름·ARN·VPC ID·CIDR·리전은 자리표시자로 가렸습니다. 화면은 같은 계정의 VPC끼리 연결한 예라 요청자와 수락자의 소유자 ID가 같고, 다른 계정이면 서로 다르게 보입니다. 콘솔 화면은 바뀔 수 있습니다(캡처일 2026-12-15).

→ **2·4단계** 피어링 연결 상세

- **Status**(상태): **Pending Acceptance**(수락 대기 중) 확인. 상세 화면은 영어 그대로 보일 수 있습니다
- **Accept request**(요청 수락). 그림처럼 상세 화면 안내 상자의 단추를 눌러도 되고, **Actions**(작업) 메뉴에서 골라도 됩니다

![수락 대기 중인 피어링 연결 상세 화면에서 상태와 요청 수락 버튼에 빨간 테두리](../../98_image/vpc-peering-cross-account-guide/vpc_peering_pending_acceptance.png)

---

→ **3·4단계** **Accept request**(요청 수락) 확인 창: 요청자 VPC·CIDR·소유자 ID가 A계정 값인지 확인

- **Accept request**(요청 수락)

![VPC 피어링 연결 요청 수락 확인 창에서 요청 수락 버튼에 빨간 테두리](../../98_image/vpc-peering-cross-account-guide/vpc_peering_accept_dialog.png)

---

→ 수락 뒤 피어링 연결 상세

- **Status**(상태): **Active**(활성)로 바뀜. 경로는 자동으로 생기지 않으므로 5절로 이동
- **Edit DNS settings**(DNS 설정 편집): 7절에서 사용

![활성 상태의 피어링 연결 상세 화면에서 Active 상태와 DNS 설정 편집 버튼에 빨간 테두리](../../98_image/vpc-peering-cross-account-guide/vpc_peering_active_dns.png)

목록에 요청이 보이지 않으면 먼저 선택한 리전을 확인합니다. 리전이 다른 연결은 수락 측 VPC 리전에서만 수락할 수 있습니다.

### CLI

```bash
# B계정 자격증명으로 실행 (B VPC가 있는 리전)
# 1. 나에게 온 대기 중 요청 확인
aws ec2 describe-vpc-peering-connections \
  --filters Name=status-code,Values=pending-acceptance \
            Name=requester-vpc-info.owner-id,Values=<A계정 ID> \
  --region <B 리전>

# 2. 수락
aws ec2 accept-vpc-peering-connection \
  --vpc-peering-connection-id <pcx> \
  --region <B 리전>

# 확인: 수락 뒤 상태 (직후에는 provisioning)
aws ec2 describe-vpc-peering-connections --vpc-peering-connection-ids <pcx> --region <B 리전> \
  --query 'VpcPeeringConnections[].Status.Code' --output text
# 기대: active
```

같은 리전이면 `<B 리전>` 자리에 `<리전>`을 씁니다. 수락 직후 상태는 `provisioning`이고 곧 `active`가 됩니다.

🔴 모르는 계정의 요청은 수락하지 않습니다. 공식 문서는 이런 요청을 "peer phishing"으로 부르며, 거절하거나 만료되도록 두어도 요청 측이 B계정 정보를 얻지 못한다고 설명합니다. 거절은 **Actions**(작업) → **Reject request**(요청 거부) 또는 `aws ec2 reject-vpc-peering-connection`입니다.

[⬆ 목차로 돌아가기](#목차)

---

## 5. 양쪽 라우팅 테이블

수락해도 경로는 자동으로 생기지 않습니다. 각 계정이 자기 VPC의 라우팅 테이블에 상대 CIDR을 피어링 연결로 보내는 경로를 추가합니다. 통신할 EC2가 있는 서브넷에 연결된 라우팅 테이블마다 넣어야 합니다.

| 계정  | 라우팅 테이블 | Destination   | Target  |
|-------|---------------|---------------|---------|
| A계정 | `<A rtb>`     | `10.1.0.0/16` | `<pcx>` |
| B계정 | `<B rtb>`     | `10.0.0.0/16` | `<pcx>` |

### 웹 콘솔

각 계정에서 같은 절차를 따릅니다.

1. **VPC** → **Route tables**(라우팅 테이블) → EC2 서브넷에 연결된 라우팅 테이블 선택(명시 연결이 없으면 VPC의 main 라우팅 테이블)
2. **Actions**(작업) → **Edit routes**(라우팅 편집) → **Add route**(라우팅 추가)
3. **Destination**(대상)에 상대 VPC CIDR 입력(A계정은 `10.1.0.0/16`, B계정은 `10.0.0.0/16`). 전체 CIDR 대신 일부 대역이나 `/32` 하나만 넣어도 됩니다.
4. **Target**(대상)에서 **Peering Connection**(피어링 연결) → `<pcx>` 선택 → **Save changes**(변경 사항 저장)

#### 화면 예시

한국어 콘솔 화면입니다. 빨간 테두리는 누르거나 확인할 항목이고, VPC ID·CIDR·라우팅 테이블 ID·게이트웨이 ID·리전은 자리표시자로 가렸습니다. 콘솔 화면은 바뀔 수 있습니다(캡처일 2026-12-15).

→ **2~4단계** **Edit routes**(라우팅 편집)

- **Destination**(대상): 상대 VPC CIDR 입력
- **Target**(대상): **Peering Connection**(피어링 연결)
- `<pcx>` 선택
- **Save changes**(변경 사항 저장)

![라우팅 편집 화면에서 새 경로의 대상 CIDR, 피어링 연결 대상 유형, pcx 선택칸과 변경 사항 저장 버튼에 빨간 테두리](../../98_image/vpc-peering-cross-account-guide/vpc_peering_route_edit.png)

### CLI

```bash
# A계정 자격증명으로 실행
aws ec2 create-route \
  --route-table-id <A rtb> \
  --destination-cidr-block 10.1.0.0/16 \
  --vpc-peering-connection-id <pcx>

# 확인 (A계정)
aws ec2 describe-route-tables --route-table-ids <A rtb> \
  --query "RouteTables[].Routes[?VpcPeeringConnectionId=='<pcx>'].[DestinationCidrBlock,State]" --output text
# 기대: 10.1.0.0/16  active (연결이 active가 되기 전에는 blackhole)

# B계정 자격증명으로 실행 (리전이 다르면 --region <B 리전>)
aws ec2 create-route \
  --route-table-id <B rtb> \
  --destination-cidr-block 10.0.0.0/16 \
  --vpc-peering-connection-id <pcx>

# 확인 (B계정)
aws ec2 describe-route-tables --route-table-ids <B rtb> \
  --query "RouteTables[].Routes[?VpcPeeringConnectionId=='<pcx>'].[DestinationCidrBlock,State]" --output text
# 기대: 10.0.0.0/16  active
```

- 연결이 `pending-acceptance`일 때도 경로를 넣을 수 있지만 상태가 `blackhole`이고 `active`가 될 때까지 효과가 없습니다.
- 같은 Destination 경로가 이미 있으면 `create-route`가 실패합니다. 기존 라우팅 테이블 조회, `replace-route`, 서브넷별 라우팅 테이블 처리는 [기존 라우팅 테이블에 Peering 경로 추가](vpc_peering_inter_region_guide.md#기존-라우팅-테이블에-peering-경로-추가)를 따릅니다.
- IPv6로 통신하려면 양쪽 VPC에 IPv6 CIDR을 연결하고 IPv6 경로도 같은 방법으로 넣습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 6. 보안 그룹

경로만으로는 통신이 열리지 않습니다. 각 계정이 자기 EC2 보안 그룹의 인바운드 규칙에 상대 쪽을 허용합니다. 보안 그룹은 상태 저장(stateful)이므로 응답 트래픽은 따로 열지 않아도 됩니다.

| 경우                 | Source에 넣는 값              |
|----------------------|-------------------------------|
| 다른 계정, 같은 리전 | `<B계정 ID>/<B sg>` 또는 CIDR |
| 다른 계정, 다른 리전 | 상대 VPC CIDR만 가능          |

> "can't reference the security group of a peer VPC that's in a different Region"
> — [Update your security groups to reference peer security groups](https://docs.aws.amazon.com/vpc/latest/peering/vpc-peering-security-groups.html) (일부 발췌)

리전이 다르면 상대 보안 그룹 ID를 규칙에 쓸 수 없고 상대 VPC CIDR을 씁니다. 같은 리전에서도 상대 보안 그룹을 참조하려면 연결이 `active`여야 합니다.

### 웹 콘솔

1. **VPC**(또는 **EC2**) → **Security groups**(보안 그룹) → 대상 보안 그룹 선택
2. **Actions**(작업) → **Edit inbound rules**(인바운드 규칙 편집) → **Add rule**(규칙 추가) → 유형·프로토콜·포트 지정
3. **Source**(소스)에 값 입력
   - 같은 리전: `<B계정 ID>/<B sg>` 형식으로 직접 입력(상대 계정 보안 그룹은 목록에 나오지 않음)
   - 다른 리전: 상대 VPC CIDR(`10.1.0.0/16`)
4. **Save rules**(규칙 저장)

#### 화면 예시

한국어 콘솔 화면입니다. 빨간 테두리는 누르거나 확인할 항목이고, VPC ID·CIDR·라우팅 테이블 ID·게이트웨이 ID·리전은 자리표시자로 가렸습니다. 콘솔 화면은 바뀔 수 있습니다(캡처일 2026-12-15).

→ **2~4단계** **Edit inbound rules**(인바운드 규칙 편집)

- 포트 범위 지정(그림은 443 예시, 아래 CLI는 22 예시)
- **Source**(소스): 다른 리전은 상대 VPC CIDR, 같은 리전은 `<B계정 ID>/<B sg>`
- **Save rules**(규칙 저장)

![인바운드 규칙 편집 화면에서 포트 범위, 소스 CIDR 입력칸과 규칙 저장 버튼에 빨간 테두리](../../98_image/vpc-peering-cross-account-guide/vpc_peering_sg_inbound.png)

### CLI

```bash
# A계정: B계정 보안 그룹에서 오는 SSH 허용 (같은 리전일 때)
aws ec2 authorize-security-group-ingress \
  --group-id <A sg> \
  --protocol tcp --port 22 \
  --source-group <B sg> \
  --group-owner <B계정 ID>

# A계정: CIDR로 허용 (리전이 다르거나 대역 전체를 열 때)
aws ec2 authorize-security-group-ingress \
  --group-id <A sg> \
  --protocol tcp --port 22 \
  --cidr 10.1.0.0/16

# 확인: 22번 인바운드 규칙 (보안 그룹 참조면 마지막 칸에 <B sg>, CIDR이면 셋째 칸에 대역)
aws ec2 describe-security-group-rules --filters Name=group-id,Values=<A sg> \
  --query 'SecurityGroupRules[?!IsEgress && FromPort==`22`].[IpProtocol,FromPort,CidrIpv4,ReferencedGroupInfo.GroupId]' \
  --output text
# 기대: tcp  22  None  <B sg>  또는  tcp  22  10.1.0.0/16  None
```

B계정도 자기 보안 그룹(`<B sg>`)에 같은 방식으로 `--source-group <A sg> --group-owner <A계정 ID>` 또는 `--cidr 10.0.0.0/16`을 허용합니다.

ping으로 확인하려면 ICMP도 허용합니다(`--protocol icmp --port -1`). 네트워크 ACL을 기본값에서 바꿨다면 양쪽 서브넷의 인바운드·아웃바운드 규칙도 상대 CIDR을 허용해야 합니다.

### 아웃바운드를 좁힌 보안 그룹

새 보안 그룹에는 모든 트래픽을 내보내는 아웃바운드 규칙이 기본으로 들어 있어, 보통은 인바운드만 열면 됩니다. 운영 정책으로 이 기본 규칙을 지우고 아웃바운드를 좁혔다면 **보내는 쪽 보안 그룹의 아웃바운드**에도 상대 쪽을 허용해야 합니다. 아웃바운드 규칙이 하나도 없으면 어떤 트래픽도 나가지 않아, 경로와 상대 인바운드가 모두 맞아도 연결 시간 초과가 납니다.

> "If your security group has no outbound rules, no outbound traffic is allowed."
> — [Security group rules](https://docs.aws.amazon.com/vpc/latest/userguide/security-group-rules.html) (일부 발췌)

| 경우                 | 아웃바운드 대상(Destination)  |
|----------------------|-------------------------------|
| 다른 계정, 같은 리전 | `<B계정 ID>/<B sg>` 또는 CIDR |
| 다른 계정, 다른 리전 | 상대 VPC CIDR만 가능          |

```bash
# 확인: A 보안 그룹의 아웃바운드 규칙
aws ec2 describe-security-group-rules --filters Name=group-id,Values=<A sg> \
  --query 'SecurityGroupRules[?IsEgress].[IpProtocol,FromPort,CidrIpv4,ReferencedGroupInfo.GroupId]' \
  --output text
# 기대: -1  -1  0.0.0.0/0  None (기본 규칙이 있으면 추가 불필요)
#       출력이 없거나 다른 대역만 있으면 아래처럼 상대 쪽을 추가

# A계정: B VPC로 나가는 SSH 허용
aws ec2 authorize-security-group-egress \
  --group-id <A sg> \
  --ip-permissions 'IpProtocol=tcp,FromPort=22,ToPort=22,IpRanges=[{CidrIp=10.1.0.0/16}]'

# 확인
aws ec2 describe-security-group-rules --filters Name=group-id,Values=<A sg> \
  --query 'SecurityGroupRules[?IsEgress && FromPort==`22`].[IpProtocol,FromPort,CidrIpv4]' \
  --output text
# 기대: tcp  22  10.1.0.0/16
```

B계정도 아웃바운드를 좁혔다면 응답이 아닌 새 연결(B → A)에 대해 같은 방식으로 `10.0.0.0/16`을 허용합니다. 응답 트래픽은 보안 그룹이 상태 저장이므로 따로 열지 않습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 7. DNS 해석

기본 설정에서는 상대 EC2의 공용 IPv4 DNS 이름이 공인 IP로 풀립니다. DNS 해석 옵션을 켜면 피어링 너머에서 질의할 때 같은 이름이 사설 IP로 풀립니다.

| 조건                    | 내용                                           |
|-------------------------|------------------------------------------------|
| VPC 속성                | 양쪽 VPC 모두 DNS hostnames, DNS resolution 켬 |
| 연결 상태               | `active`일 때만 설정 가능(요청할 때는 못 켬)   |
| 요청 측 옵션(Requester) | A계정만 설정                                   |
| 수락 측 옵션(Accepter)  | B계정만 설정                                   |
| 리전이 다를 때          | 각 계정이 자기 VPC 리전에서 설정               |

> "The owner of the requester VPC must modify the requester VPC peering options"
> — [Enable DNS resolution for a VPC peering connection](https://docs.aws.amazon.com/vpc/latest/peering/vpc-peering-dns.html) (일부 발췌)

같은 문장은 수락 측 옵션은 수락 측 VPC 소유자가 바꿔야 한다고 이어집니다. 다른 계정 연결에서는 한쪽 계정이 양쪽 옵션을 한 번에 켤 수 없습니다.

옵션의 방향에 주의합니다. `AllowDnsResolutionFromRemoteVpc`를 요청 측에 켜면 "A VPC 인스턴스의 이름을 B VPC에서 질의할 때" 사설 IP로 풀립니다. 즉 B에서 A의 이름을 쓰려면 A계정이, A에서 B의 이름을 쓰려면 B계정이 켭니다.

### 웹 콘솔

1. **VPC** → **Peering connections**(피어링 연결) → `<pcx>` 선택
2. **Actions**(작업) → **Edit DNS settings**(DNS 설정 편집)
3. A계정은 **Requester DNS resolution**(요청자 DNS 확인) → 수락자 VPC가 요청자 VPC 호스트의 DNS를 확인하도록 허용하는 확인란 선택
4. B계정은 **Accepter DNS resolution**(수락자 DNS 확인) → 요청자 VPC가 수락자 VPC 호스트의 DNS를 확인하도록 허용하는 확인란 선택
5. **Save changes**(변경 사항 저장)

#### 화면 예시

한국어 콘솔 화면입니다. 빨간 테두리는 누르거나 확인할 항목이고, 계정 ID·피어링 연결 ID·이름·ARN·VPC ID·CIDR·리전은 자리표시자로 가렸습니다. 화면은 같은 계정의 VPC끼리 연결한 예라 요청자와 수락자의 소유자 ID가 같고, 다른 계정이면 서로 다르게 보입니다. 콘솔 화면은 바뀔 수 있습니다(캡처일 2026-12-15).

→ **3~5단계** **Edit DNS settings**(DNS 설정 편집)

- **Requester DNS resolution**(요청자 DNS 확인)·**Accepter DNS resolution**(수락자 DNS 확인) 중 자기 쪽 항목 체크
- **Save changes**(변경 사항 저장)

![DNS 설정 편집 화면에서 요청자·수락자 DNS 확인 체크 상자와 변경 사항 저장 버튼에 빨간 테두리](../../98_image/vpc-peering-cross-account-guide/vpc_peering_dns_edit.png)

같은 계정이면 한 화면에서 둘 다 바꿀 수 있고, 다른 계정이면 각 계정이 자기 쪽만 바꿉니다. 화면 안내처럼 양쪽 VPC의 DNS 호스트 이름도 켜져 있어야 합니다.

기본 VPC가 아니면 DNS 호스트 이름(`enableDnsHostnames`)은 기본값이 꺼짐입니다. 콘솔의 **Create VPC**(VPC 생성) → **VPC and more**(VPC 등)는 생성 화면에서 **DNS 호스트 이름 활성화**가 미리 체크되어 있지만, CLI나 **VPC only**(VPC만)로 만든 VPC는 꺼져 있을 수 있으므로 각 계정이 자기 VPC에서 먼저 확인합니다.

> "The default for this attribute is `false` unless the VPC is a default VPC."
> — [DNS attributes for your VPC](https://docs.aws.amazon.com/vpc/latest/userguide/AmazonDNS-concepts.html) (일부 발췌, `enableDnsHostnames` 설명)

### CLI

```bash
# 확인: 자기 VPC의 DNS 속성 (A계정은 <A VPC>, B계정은 <B VPC>)
aws ec2 describe-vpc-attribute --vpc-id <A VPC> --attribute enableDnsSupport \
  --query 'EnableDnsSupport.Value' --output text
aws ec2 describe-vpc-attribute --vpc-id <A VPC> --attribute enableDnsHostnames \
  --query 'EnableDnsHostnames.Value' --output text
# 기대: True  /  True (False면 아래 명령으로 켬)
aws ec2 modify-vpc-attribute --vpc-id <A VPC> --enable-dns-hostnames '{"Value":true}'

# A계정 자격증명으로 실행 (A VPC 리전)
aws ec2 modify-vpc-peering-connection-options \
  --vpc-peering-connection-id <pcx> \
  --requester-peering-connection-options AllowDnsResolutionFromRemoteVpc=true

# B계정 자격증명으로 실행 (B VPC 리전)
aws ec2 modify-vpc-peering-connection-options \
  --vpc-peering-connection-id <pcx> \
  --accepter-peering-connection-options AllowDnsResolutionFromRemoteVpc=true

# 어느 계정에서나 결과 확인
aws ec2 describe-vpc-peering-connections \
  --vpc-peering-connection-ids <pcx> \
  --query 'VpcPeeringConnections[].[RequesterVpcInfo.PeeringOptions,AccepterVpcInfo.PeeringOptions]'
# 기대: 두 PeeringOptions 모두 "AllowDnsResolutionFromRemoteVpc": true
```

- RFC 1918 사설 대역 VPC를 같은 리전에서 연결하면 사설 DNS 이름(`ip-10-1-1-10...internal` 형식)은 옵션 없이도 사설 IP로 풀립니다. VPC CIDR이 RFC 1918 밖이거나 리전이 다르면 사설 DNS 이름에도 이 옵션이 필요합니다.
- 이 옵션은 EC2 DNS 이름에 대한 것입니다. Route 53 private hosted zone을 상대 VPC에서 쓰는 설정은 이 문서 범위 밖입니다.

[⬆ 목차로 돌아가기](#목차)

---

## 8. 통신 확인

### 상태 확인

```bash
aws ec2 describe-vpc-peering-connections \
  --vpc-peering-connection-ids <pcx> \
  --query 'VpcPeeringConnections[].{Status:Status.Code,Msg:Status.Message,Expire:ExpirationTime}'
```

| 상태                 | 뜻                                            | 할 수 있는 일                         |
|----------------------|-----------------------------------------------|---------------------------------------|
| `initiating-request` | 요청을 만드는 중                              | 기다림                                |
| `failed`             | 요청 실패(CIDR 겹침 등). 요청 측에 2시간 표시 | 수락·거절·삭제 불가, 원인 고쳐 재요청 |
| `pending-acceptance` | B계정 수락 대기                               | A는 삭제, B는 수락·거절               |
| `expired`            | 7일 동안 수락 안 됨. 양쪽에 2일 표시          | 재요청                                |
| `rejected`           | B계정이 거절. 요청 측 2일, 수락 측 2시간 표시 | 재요청                                |
| `provisioning`       | 수락됨, 곧 `active`                           | 기다림                                |
| `active`             | 연결됨(경로·보안 그룹이 허용하면 통신)        | 어느 쪽이든 삭제 가능, 거절 불가      |
| `deleting`           | 리전 간 연결 삭제 중                          | 기다림                                |
| `deleted`            | 삭제됨. 삭제한 쪽 2시간, 상대 쪽 2일 표시     | 없음                                  |

🔵 리전 장애로 트래픽이 흐르지 않아도 상태는 `active`로 남습니다. 상태만으로 통신을 판정하지 않고 아래 시험을 함께 합니다.

### 경로와 통신 시험

```bash
# 각 계정에서 경로가 active인지 확인 (blackhole이면 연결이나 대상 오류)
aws ec2 describe-route-tables \
  --route-table-ids <A rtb> \
  --query 'RouteTables[].Routes[?VpcPeeringConnectionId!=`null`]'

# A계정 EC2(10.0.1.10)에서 B계정 EC2(10.1.1.10)로
ping -c 3 10.1.1.10
nc -zv -w 3 10.1.1.10 22

# DNS 옵션을 켰다면 상대 EC2의 공용 DNS 이름이 사설 IP로 풀리는지
getent hosts <B EC2 공용 DNS 이름>
```

### Reachability Analyzer (선택)

Reachability Analyzer는 패킷을 보내지 않고 설정만으로 경로를 분석해, 막힌 곳이 라우팅 테이블인지 보안 그룹·네트워크 ACL인지 알려 줍니다. VPC 피어링 연결을 경로 중간 구성 요소로 지원합니다. 다만 출발지와 목적지가 같은 리전이어야 하고, 다른 계정 리소스는 같은 AWS Organizations 조직이면서 신뢰된 액세스를 켠 경우에 분석할 수 있습니다. 분석 한 번마다 요금이 붙습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 9. 비용

| 항목                           | 요금                         | 부담 계정 |
|--------------------------------|------------------------------|-----------|
| 피어링 연결 생성               | 없음                         | 없음      |
| 같은 AZ 안 전송(계정이 달라도) | 무료                         | 없음      |
| 같은 리전 AZ 간 전송           | GB당 $0.01, 들어오고 나갈 때 | 미확인    |
| 리전 간 전송                   | EC2 리전 간 전송 요금        | 미확인    |
| Multipath Resilience(리전 간)  | 보낸 데이터 GB당 추가 요금   | 미확인    |

**원문 인용과 풀이**

> "There is no charge to create a VPC peering connection."
> — [What is VPC peering?](https://docs.aws.amazon.com/vpc/latest/peering/what-is-vpc-peering.html)

연결을 만드는 요금은 없습니다. 연결을 유지하는 시간당 요금 항목은 VPC 요금표에서 찾지 못했지만, 이를 직접 부정하는 공식 문장도 확인하지 못했습니다.

> "stays within an Availability Zone is free, even if it's between different accounts"
> — [What is VPC peering?](https://docs.aws.amazon.com/vpc/latest/peering/what-is-vpc-peering.html) (일부 발췌)

같은 AZ 안에서 오가는 피어링 트래픽은 계정이 달라도 무료입니다. 여기서 같은 AZ는 AZ 이름이 아니라 **AZ ID**로 판단합니다. AWS는 AZ 이름을 계정마다 무작위로 물리 AZ에 대응시키므로, A계정의 `ap-northeast-2a`와 B계정의 `ap-northeast-2a`가 다른 곳일 수 있습니다. 양쪽에서 `aws ec2 describe-availability-zones`의 `ZoneId`(예: `apne2-az1`)를 비교합니다.

> "crosses an Availability Zone within the same AWS Region is charged at $0.01/GB"
> — [Amazon VPC pricing](https://aws.amazon.com/vpc/pricing/) (일부 발췌)

같은 리전에서 AZ를 넘는 피어링 트래픽은 GB당 $0.01이며, 요금표는 들어오는 방향과 나가는 방향 모두에 이 요금을 둡니다. 요금표는 어느 계정에 청구되는지는 적지 않습니다.

> "For cross region charges, see"
> — [Amazon VPC pricing](https://aws.amazon.com/vpc/pricing/) (일부 발췌)

리전 간 피어링 전송 요금은 VPC 요금표가 아니라 EC2 On-Demand 요금표의 리전 간 데이터 전송 항목을 따릅니다. 단가는 출발·도착 리전 조합마다 다르므로 그 표에서 확인합니다. 양쪽이 모두 Multipath Resilience를 허용한 리전 간 연결은 보낸 데이터에 GB당 요금이 더 붙습니다.

- 요금 단가는 리전과 시점에 따라 바뀌므로 위 공식 요금표에서 확인합니다(조회일 2026-12-15).
- 어느 계정이 전송 요금을 내는지는 공식 문서에서 확인하지 못했습니다. 청구서에서 양쪽 계정의 데이터 전송 항목을 함께 확인합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 10. 삭제와 권한 회수

`active` 연결은 A계정과 B계정 중 어느 쪽이든 언제든 삭제할 수 있습니다. `pending-acceptance` 요청은 요청한 A계정이 삭제하고, B계정은 거절합니다. `rejected` 상태는 삭제할 수 없고 자동으로 정리됩니다.

### 웹 콘솔

1. **VPC** → **Peering connections**(피어링 연결) → `<pcx>` 선택
2. **Actions**(작업) → **Delete peering connection**(피어링 연결 삭제)
3. 확인 창에 `delete`(한국어 콘솔은 `삭제`) 입력 → **Delete**(삭제)

#### 화면 예시

한국어 콘솔 화면입니다. 빨간 테두리는 누르거나 확인할 항목이고, 계정 ID·피어링 연결 ID·이름·ARN·VPC ID·CIDR·리전은 자리표시자로 가렸습니다. 화면은 같은 계정의 VPC끼리 연결한 예라 요청자와 수락자의 소유자 ID가 같고, 다른 계정이면 서로 다르게 보입니다. 콘솔 화면은 바뀔 수 있습니다(캡처일 2026-12-15).

→ **3단계** **Delete peering connection**(피어링 연결 삭제) 확인 창

- 이 연결을 대상으로 하는 경로 목록 확인
- 확인 칸에 `delete` 입력(한국어 콘솔은 `삭제`). 그림은 입력 전 화면이라 **삭제** 단추가 꺼져 있고, 입력하면 켜집니다
- **Delete**(삭제)

![피어링 연결 삭제 확인 창에서 연결을 대상으로 하는 라우팅 목록, 확인 입력칸, 삭제 버튼에 빨간 테두리](../../98_image/vpc-peering-cross-account-guide/vpc_peering_delete_dialog.png)

확인 창의 경로가 남아 있으면 삭제 뒤 `blackhole`이 되므로 목록을 확인하고 지웁니다.

### CLI

```bash
# A계정 또는 B계정 자격증명으로 실행
aws ec2 delete-vpc-peering-connection --vpc-peering-connection-id <pcx>

# 확인: 삭제 상태 (삭제한 연결은 잠시 목록에 남음)
aws ec2 describe-vpc-peering-connections --vpc-peering-connection-ids <pcx> \
  --query 'VpcPeeringConnections[].Status.Code' --output text
# 기대: deleted (리전 간 연결은 잠시 deleting)
```

### 삭제 뒤 정리

| 남는 것                    | 상태                                 | 정리                                                                  |
|----------------------------|--------------------------------------|-----------------------------------------------------------------------|
| 라우팅 테이블의 `pcx` 경로 | 각 계정에 남음                       | 각 계정이 `aws ec2 delete-route`로 삭제                               |
| 상대 보안 그룹 참조 규칙   | stale 규칙으로 남음(자동 삭제 안 됨) | **Actions**(작업) → **Manage stale rules**(오래된 규칙 관리)에서 삭제 |
| CIDR 허용 규칙             | 그대로 남음                          | 각 계정이 직접 삭제                                                   |

```bash
# 각 계정에서 stale 규칙 확인
aws ec2 describe-stale-security-groups --vpc-id <A VPC>
```

- 활성 피어링 연결이 있는 VPC를 콘솔에서 삭제하면 피어링 연결도 함께 삭제됩니다.
- 다른 계정이 보낸 `pending-acceptance` 요청이 있는 VPC는 삭제할 수 없습니다. B계정은 요청을 먼저 거절합니다.
- 같은 두 VPC로 피어링을 다시 만들면 연결 삭제로 stale이 된 규칙은 stale 표시가 풀립니다.

[⬆ 목차로 돌아가기](#목차)

---

## 11. 트러블슈팅

| 증상                                  | 흔한 원인                                              | 확인 방법                                                   |
|---------------------------------------|--------------------------------------------------------|-------------------------------------------------------------|
| 요청 직후 `failed`                    | 두 VPC의 CIDR(보조 포함)이 겹침                        | 양쪽 `describe-vpcs`의 CIDR 대조                            |
| B계정 목록에 요청이 없음              | 수락 측 VPC 리전이 아닌 곳을 봄                        | `<B VPC>` 리전에서 다시 조회                                |
| B계정 목록에 요청이 없음              | A계정이 `--peer-owner-id`를 빠뜨림                     | A계정 출력의 `AccepterVpcInfo.OwnerId` 확인                 |
| `expired`                             | 7일 안에 수락하지 않음                                 | A계정이 다시 요청                                           |
| 수락이 `UnauthorizedOperation`        | B계정 IAM 정책의 `ec2:RequesterVpc` 조건 불일치        | 조건의 계정 ID·리전과 요청 측 VPC ARN 대조                  |
| `active`인데 통신 안 됨               | 한쪽 계정만 경로를 넣음                                | 양쪽 라우팅 테이블에 상대 CIDR → `pcx` 경로 확인            |
| 경로가 `blackhole`                    | 연결이 `active` 전이거나 삭제됨                        | 연결 상태 확인                                              |
| 한 방향만 통신                        | 한쪽 보안 그룹·네트워크 ACL만 허용                     | 양쪽 인바운드 규칙과 NACL 확인                              |
| 경로·인바운드가 맞는데 연결 시간 초과 | 보내는 쪽 보안 그룹 아웃바운드를 좁혀 상대 대역이 빠짐 | 보내는 쪽 `describe-security-group-rules`의 `IsEgress` 규칙 |
| 보안 그룹에 상대 SG를 넣을 수 없음    | 리전이 다름 또는 `<계정 ID>/` 빠짐                     | 같은 리전이면 `<B계정 ID>/<B sg>`, 다르면 CIDR              |
| DNS 이름이 공인 IP로 풀림             | 상대 계정이 자기 쪽 DNS 옵션을 켜지 않음               | `describe-vpc-peering-connections`의 `PeeringOptions`       |
| DNS 옵션을 켰는데 공인 IP로 풀림      | 어느 한쪽 VPC의 DNS 호스트 이름이 꺼짐                 | 양쪽 `describe-vpc-attribute`의 `enableDnsHostnames`        |
| DNS 옵션 저장 실패                    | 상대 쪽 옵션을 바꾸려 함 또는 연결이 대기 중           | 자기 쪽 옵션만, `active` 뒤에 설정                          |
| 상대 VPC로 인터넷·S3 접근 안 됨       | 경계 라우팅 미지원                                     | 자기 VPC에 NAT·Endpoint를 둠                                |
| 큰 패킷만 실패(리전 간)               | MTU 8500 초과                                          | 인스턴스 MTU와 경로 MTU 확인                                |

[⬆ 목차로 돌아가기](#목차)

---

## 12. 확인 범위

아래 내용을 AWS 공식 문서와 대조했습니다(2026-12-15). 콘솔 절차와 명령은 실제 계정에서 실행해 보지 않았습니다.

| 내용                                                                                                  | 확인 결과                                                                                                            |
|-------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------|
| 다른 계정 요청·수락 절차, 리전 간 수락 리전                                                           | 공식 문서 원문 확인                                                                                                  |
| 요청 만료 7일(168시간, 조정 불가)                                                                     | 공식 문서 원문 확인                                                                                                  |
| 상태 9가지와 표시 기간                                                                                | 공식 문서·CLI 참조 원문 확인                                                                                         |
| CIDR 겹침·전이 라우팅·경계 라우팅 제한, MTU                                                           | 공식 문서 원문 확인                                                                                                  |
| 할당량(활성 50·최대 125, 대기 25)                                                                     | 공식 문서 원문 확인                                                                                                  |
| 요청·수락·삭제 IAM 예시와 조건 키                                                                     | 공식 문서 원문 확인                                                                                                  |
| `CreateRoute`·`ModifyVpcPeeringConnectionOptions` 등 IAM 동작 이름                                    | API 이름 기준, Service Authorization Reference 대조 안 함                                                            |
| 상대 보안 그룹 참조 같은 리전만, `<계정 ID>/sg-...` 형식                                              | 공식 문서 원문 확인                                                                                                  |
| DNS 옵션은 각 VPC 소유자가 자기 쪽만 설정                                                             | 공식 문서 원문 확인                                                                                                  |
| `modify-vpc-peering-connection-options` CLI 참조 설명                                                 | 피어링 가이드와 표현이 달라 가이드 기준으로 씀                                                                       |
| 어느 쪽이든 삭제 가능, stale 규칙 수동 삭제                                                           | 공식 문서 원문 확인                                                                                                  |
| 생성 요금 없음, 같은 AZ 무료, AZ 간 GB당 $0.01                                                        | 공식 문서·요금표 원문 확인                                                                                           |
| AZ 이름과 AZ ID의 계정별 대응                                                                         | 공식 문서 원문 확인                                                                                                  |
| 피어링 연결 시간당 요금 없음                                                                          | 미확인(요금표에 항목 없음만 확인)                                                                                    |
| 데이터 전송 요금을 내는 계정                                                                          | 미확인                                                                                                               |
| 리전 간 피어링 전송 단가                                                                              | 미확인(EC2 요금표 위치만 확인)                                                                                       |
| Reachability Analyzer 피어링·다른 계정 조건                                                           | 공식 문서 원문 확인                                                                                                  |
| 콘솔 메뉴 이름(영어 콘솔)                                                                             | 공식 문서 절차 기준, 영어 콘솔 화면 직접 확인 안 함                                                                  |
| 한국어 콘솔 메뉴 이름                                                                                 | 화면 예시가 있는 3·4·5·6·7·10절 확인(2026-12-15)                                                                     |
| 보안 그룹 아웃바운드 규칙이 없으면 모든 송신 차단, 새 보안 그룹의 기본 아웃바운드 전체 허용           | 공식 문서 원문 확인, 실제 계정에서 아웃바운드를 비운 EC2의 연결 시간 초과 재현(2026-12-16, VPC Endpoint 경로로 시험) |
| 기본 VPC가 아닌 VPC의 DNS 호스트 이름 기본값 꺼짐, **VPC and more**(VPC 등) 화면의 DNS 옵션 기본 체크 | 공식 문서 원문 확인, 한국어 콘솔 화면 확인(2026-12-16)                                                               |
| CLI 확인 명령의 출력 필드와 상태 값(`pending-acceptance`, `active` 등)                                | 공식 AWS CLI 참조 확인(2026-12-15). 명령은 실제 계정에서 실행하지 않음                                               |

🔵 `modify-vpc-peering-connection-options`의 CLI 참조 설명에는 "다른 계정이나 다른 리전이면 이 옵션을 쓸 수 없다"는 문장이 있습니다. 같은 계정에서 양쪽을 한 번에 켜는 경우를 말하는 것으로 보이며, 피어링 가이드는 다른 계정·리전에서도 각 소유자가 자기 쪽을 켜는 방식이 된다고 설명합니다. 이 문서는 피어링 가이드를 따랐습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- Amazon VPC Peering: [What is VPC peering?](https://docs.aws.amazon.com/vpc/latest/peering/what-is-vpc-peering.html) — ★★★☆☆
- Amazon VPC Peering: [How VPC peering connections work](https://docs.aws.amazon.com/vpc/latest/peering/vpc-peering-basics.html) — ★★★☆☆
- Amazon VPC Peering: [Create a VPC peering connection](https://docs.aws.amazon.com/vpc/latest/peering/create-vpc-peering-connection.html) — ★★★☆☆
- Amazon VPC Peering: [Accept or reject a VPC peering connection](https://docs.aws.amazon.com/vpc/latest/peering/accept-vpc-peering-connection.html) — ★★★☆☆
- Amazon VPC Peering: [Update your route tables for a VPC peering connection](https://docs.aws.amazon.com/vpc/latest/peering/vpc-peering-routing.html) — ★★★☆☆
- Amazon VPC Peering: [Update your security groups to reference peer security groups](https://docs.aws.amazon.com/vpc/latest/peering/vpc-peering-security-groups.html) — ★★★☆☆
- Amazon VPC Peering: [Enable DNS resolution for a VPC peering connection](https://docs.aws.amazon.com/vpc/latest/peering/vpc-peering-dns.html) — ★★★☆☆
- Amazon VPC Peering: [Delete a VPC peering connection](https://docs.aws.amazon.com/vpc/latest/peering/delete-vpc-peering-connection.html) — ★★★☆☆
- Amazon VPC Peering: [Identity and access management for VPC peering](https://docs.aws.amazon.com/vpc/latest/peering/security-iam.html) — ★★★☆☆
- Amazon VPC Peering: [VPC peering connection quotas for an account](https://docs.aws.amazon.com/vpc/latest/peering/vpc-peering-connection-quotas.html) — ★★★☆☆
- AWS CLI: [create-vpc-peering-connection](https://docs.aws.amazon.com/cli/latest/reference/ec2/create-vpc-peering-connection.html) — ★★★☆☆
- AWS CLI: [accept-vpc-peering-connection](https://docs.aws.amazon.com/cli/latest/reference/ec2/accept-vpc-peering-connection.html) — ★★★☆☆
- AWS CLI: [modify-vpc-peering-connection-options](https://docs.aws.amazon.com/cli/latest/reference/ec2/modify-vpc-peering-connection-options.html) — ★★★☆☆
- AWS CLI: [describe-vpc-peering-connections](https://docs.aws.amazon.com/cli/latest/reference/ec2/describe-vpc-peering-connections.html) — ★★★☆☆
- AWS RAM: [Availability Zone IDs for your AWS resources](https://docs.aws.amazon.com/ram/latest/userguide/working-with-az-ids.html) — ★★★☆☆
- Reachability Analyzer: [How Reachability Analyzer works](https://docs.aws.amazon.com/vpc/latest/reachability/how-reachability-analyzer-works.html) — ★★★☆☆
- Amazon VPC: [Amazon VPC pricing](https://aws.amazon.com/vpc/pricing/) — ★★★☆☆
- Amazon EC2: [Amazon EC2 On-Demand Pricing](https://aws.amazon.com/ec2/pricing/on-demand/) — ★★★☆☆
- [Inter-Region VPC Peering 가이드](vpc_peering_inter_region_guide.md) — 같은 계정 리전 간 연결, 기존 라우팅 테이블에 경로 추가
- [STS AssumeRole로 다른 계정 S3에 업로드하는 가이드](archive/s3_cross_account_assume_role_upload_guide.md) — 계정별 절차 구성 예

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

**마지막 업데이트**: 2026-12-22

© 2026 siasia86. Licensed under CC BY 4.0.
