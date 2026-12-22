# STS AssumeRole로 다른 계정 S3에 업로드하는 가이드

> 보관 문서입니다. 업로드할 버킷이 하나이고 보내는 서버가 적으면 STS Interface Endpoint와 서버별 CLI profile이 필요 없는 [버킷 정책으로 다른 계정 S3에 업로드하는 가이드](../s3_cross_account_bucket_policy_upload_guide.md)를 먼저 봅니다. 보관 이유와 이 방식이 맞는 경우는 [보관 문서 안내](README.md)에 있습니다.

A계정 EC2가 B계정 IAM Role을 맡아(AssumeRole) B계정 S3 버킷에 파일을 올리는 구성을 처음부터 끝까지 정리합니다. 각 단계를 AWS 웹 콘솔과 AWS CLI 두 방법으로 설명하고, 보안 점검과 트러블슈팅을 함께 다룹니다. 본문은 업로드에 필요한 설정만 다루고, 버전 관리·정기 실행처럼 업로드 밖의 운영 내용은 맨 끝 [13. 기타 사항](#13-기타-사항)에 모았습니다.

## 목차

| 섹션                                                                                                                                                                                            |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [1. 개요](#1-개요) / [2. B계정: KMS 키 준비](#2-b계정-kms-키-준비) / [3. B계정: 버킷 만들기](#3-b계정-버킷-만들기)                                                                              |
| [4. A계정: EC2 인스턴스 Role 만들기와 연결](#4-a계정-ec2-인스턴스-role-만들기와-연결) / [5. B계정: 업로드 Role 생성](#5-b계정-업로드-role-생성) / [6. B계정: KMS 키 정책](#6-b계정-kms-키-정책) |
| [7. A계정 EC2: CLI profile](#7-a계정-ec2-cli-profile) / [8. 테스트](#8-테스트) / [9. 공인 IP 없는 서브넷](#9-공인-ip-없는-서브넷)                                                               |
| [10. 보안 점검표](#10-보안-점검표) / [11. 트러블슈팅](#11-트러블슈팅) / [12. 확인 범위](#12-확인-범위) / [13. 기타 사항](#13-기타-사항)                                                         |

---

## 1. 개요

### 구성도

```
Account-A (region R)                         Account-B (region R)
┌───────────────────────────┐                ┌──────────────────────────────────┐
│ EC2                       │                │ IAM Role: s3-uploader            │
│  Instance Role            │  AssumeRole    │  Trust: Account-A instance role  │
│  (sts:AssumeRole only)    │───────────────>│  Permission: s3:PutObject        │
│                           │<── temp creds ─│                                  │
│  aws s3 cp --profile b    │                │ S3 Bucket                        │
│                           │───────────────>│  Ownership: BucketOwnerEnforced  │
│                           │   PutObject    │  SSE-KMS (B key)                 │
└───────────────────────────┘                └──────────────────────────────────┘
```

1. A계정 EC2는 자기 인스턴스 Role의 임시 자격증명으로 B계정 Role에 `sts:AssumeRole`을 요청합니다.
2. STS가 B계정 Role의 신뢰 정책을 확인하고 B계정 Role의 임시 자격증명을 줍니다.
3. EC2는 그 자격증명으로 B계정 버킷에 `PutObject`를 보냅니다. 요청 주체가 B계정 Role이므로 객체 소유권과 KMS 권한이 B계정 안에서 해결됩니다.

### 전제

- A계정에 업로드할 EC2가 이미 실행 중이고, EC2에 AWS CLI v2가 설치되어 있습니다(Amazon Linux 2023은 기본 포함).
- A계정 EC2와 B계정 버킷은 같은 리전에 둡니다.
- 그 밖의 리소스(B계정 KMS 키, B계정 버킷, A계정 인스턴스 Role, B계정 업로드 Role)는 이 문서에서 새로 만듭니다. 이미 있는 키·버킷·Role을 쓰는 방법은 2·3·4절의 기존 리소스 단락에 있습니다.
- EC2 서브넷에 공인 IP와 NAT Gateway가 없다면 [9. 공인 IP 없는 서브넷](#9-공인-ip-없는-서브넷)도 함께 설정합니다.

### 설정 순서

각 단계는 앞 단계에서 만든 리소스를 가리키므로 아래 순서로 진행합니다.

| 순서 | 계정  | 작업                                      | 앞 단계가 필요한 이유                       |
|------|-------|-------------------------------------------|---------------------------------------------|
| 2    | B계정 | KMS 키 만들기(기존 키 활용 가능)          | 없음                                        |
| 3    | B계정 | 버킷 만들기                               | 기본 암호화에 2의 키 ARN을 넣음             |
| 4    | A계정 | EC2 인스턴스 Role 만들기, 기존 EC2에 연결 | 없음                                        |
| 5    | B계정 | 업로드 Role 생성                          | 신뢰 정책 Principal이 4의 Role이어야 저장됨 |
| 6    | B계정 | KMS 키 정책에 업로드 Role 추가            | 키 정책 Principal이 5의 Role이어야 저장됨   |
| 7~8  | A계정 | CLI profile, 테스트                       | 5의 Role ARN, 3·6 설정이 끝나야 업로드됨    |

### 버킷 정책 방식과 비교

다른 계정 S3에 올리는 방법은 크게 두 가지입니다. 버킷 정책 방식(A계정 Role이 직접 쓰기)은 [버킷 정책으로 다른 계정 S3에 업로드하는 가이드](../s3_cross_account_bucket_policy_upload_guide.md)에 웹·CLI 절차가 있습니다.

| 관점             | 버킷 정책 방식 (A계정 Role이 직접 쓰기)  | AssumeRole 방식 (이 문서)                                      |
|------------------|------------------------------------------|----------------------------------------------------------------|
| 권한이 있는 위치 | A계정 IAM 정책과 B계정 버킷 정책 두 곳   | B계정 Role 한 곳. A계정에는 `sts:AssumeRole`만 둠              |
| 권한 회수        | 양쪽을 고쳐야 확실함                     | 신뢰 정책 수정은 새 AssumeRole만 막음. 발급된 세션은 따로 회수 |
| KMS 키 정책      | B계정 키 정책에 A계정 Role을 허용해야 함 | B계정 Role만 허용하면 됨(계정 간 키 허용 불필요)               |
| 업로드 기록      | CloudTrail에 A계정 Role이 남음           | B계정 CloudTrail에 Role 세션 이름으로 남음                     |
| 구성 난이도      | 단순(Role 하나, 정책 두 개)              | Role이 하나 더 늘고 CLI profile 설정이 필요                    |
| 맞는 경우        | 서버 몇 대, 단순 구성                    | 계정·서버가 여러 개, 업로드 받는 계정을 별도 보안 경계로 운영  |

신뢰 정책을 고쳐도 이미 발급된 세션은 만료될 때까지 유효하므로 [세션 회수](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_revoke-sessions.html)가 필요합니다([권한 회수와 교체](#권한-회수와-교체)).

### 자리표시자

| 자리표시자          | 뜻                                      | 예                       |
|---------------------|-----------------------------------------|--------------------------|
| `<리전>`            | A계정 EC2와 B계정 버킷이 있는 리전      | `ap-northeast-2`         |
| `<A계정 ID>`        | 업로드하는 쪽 12자리 계정 ID            | `111122223333`           |
| `<B계정 ID>`        | 버킷이 있는 쪽 12자리 계정 ID           | `444455556666`           |
| `<A 인스턴스 Role>` | A계정 EC2에 연결한 IAM Role 이름        | `ec2-uploader-a`         |
| `<B 업로드 Role>`   | B계정에 만들 업로드 전용 Role 이름      | `s3-uploader`            |
| `<B계정 버킷>`      | B계정 S3 버킷 이름                      | `amzn-s3-demo-bucket`    |
| `<업로드 경로>`     | 업로드를 허용할 접두사                  | `a-account/ec2`          |
| `<키 ID>`           | B계정 KMS 고객 관리 키 ID(SSE-KMS일 때) | 2절에서 만들거나 고른 키 |

🔵 콘솔 메뉴 이름은 영어 콘솔 이름을 먼저 적고 괄호에 한국어 콘솔 이름을 적었습니다(예: **Permissions**(권한) 탭). 화면 구성과 번역은 바뀔 수 있으므로 위치나 이름이 다르면 AWS 문서의 현재 절차를 확인합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 2. B계정: KMS 키 준비

버킷을 만들 때(3절) 기본 암호화에 KMS 키를 넣어야 하므로 키를 먼저 준비합니다. 새 키를 만들거나 B계정에 이미 있는 키를 씁니다. 업로드 Role을 허용하는 키 정책 문장은 Role이 생긴 뒤 [6. B계정: KMS 키 정책](#6-b계정-kms-키-정책)에서 더합니다. SSE-S3로 충분하면 이 절과 6절을 건너뜁니다. SSE-S3·SSE-KMS 중 어느 쪽이 맞는지는 [S3 서버 측 암호화 개념](../s3_server_side_encryption_concepts.md)의 선택 기준을 봅니다.

| 방법         | 맞는 경우                                | 주의                                                  |
|--------------|------------------------------------------|-------------------------------------------------------|
| 새 키 만들기 | 업로드 버킷 전용 키를 두고 싶을 때(권장) | 키 1개당 월 요금이 생김([KMS 비용](#kms-비용))        |
| 기존 키 활용 | B계정에 이미 쓰는 고객 관리 키가 있을 때 | 다른 용도와 키를 함께 쓰므로 키 정책 변경 영향을 확인 |

**원문 인용과 풀이**

> "the AWS KMS keys must be in the same Region as the bucket."
> — [Using server-side encryption with AWS KMS keys (SSE-KMS)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingKMSEncryption.html) (일부 발췌)

키는 버킷과 같은 리전에 있어야 합니다. 새 키는 버킷 리전에서 만들고, 기존 키는 리전부터 확인합니다.

> "Amazon S3 supports only symmetric encryption KMS keys."
> — [Using server-side encryption with AWS KMS keys (SSE-KMS)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingKMSEncryption.html)

S3 기본 암호화에는 대칭 암호화 키(`SYMMETRIC_DEFAULT`, 용도 `ENCRYPT_DECRYPT`)만 쓸 수 있습니다.

### 방법 1: 새 KMS 키 만들기

#### 웹 콘솔

1. B계정 콘솔 → 리전 선택기에서 **버킷과 같은 리전** 선택 → **Key Management Service (KMS)** → **Customer managed keys**(고객 관리형 키) → **Create key**(키 생성)
2. **Configure key**(키 구성): **Key type**(키 유형) **Symmetric**(대칭), **Key usage**(키 사용) **Encrypt and decrypt**(암호화 및 해독). **Advanced options**(고급 옵션)는 기본값(키 구성 요소 원본 **KMS**, **Single-Region key**(단일 리전 키)) 그대로 → **Next**(다음)
3. **Add labels**(레이블 추가): **Alias**(별칭) 입력(예: `s3-upload-b`), 설명·태그는 선택 → **Next**(다음)
4. **Define key administrative permissions**(키 관리 권한 정의): 키를 관리할 B계정 관리자 Role이나 사용자를 고름. 고르지 않으면 계정 root 허용 문장만 남고 IAM 정책으로 관리 권한을 줍니다. **Allow key administrators to delete this key**(키 관리자가 이 키를 삭제하도록 허용)는 기본으로 켜져 있으므로 삭제를 맡길 관리자가 아니면 끕니다 → **Next**(다음)
5. **Define key usage permissions**(키 사용 권한 정의): 이 단계에서는 아무것도 고르지 않습니다. 업로드 Role은 아직 없고, 콘솔 키 사용자로 넣으면 업로드에 필요 없는 권한(`kms:Encrypt`, `kms:ReEncrypt*` 등)까지 들어갑니다. 6절에서 필요한 두 동작만 더합니다 → **Next**(다음)
6. **Edit key policy**(키 정책 편집): 그대로 → **Next**(다음)
7. **Review**(검토): 키 유형 **대칭**, 키 사양 `SYMMETRIC_DEFAULT`, 키 사용 **암호화 및 해독**, **단일 리전 키**인지 확인 → **Finish**(완료)
8. 만든 키를 열어 **ARN**을 복사해 둡니다(3절 기본 암호화와 6절 키 정책에 사용)

🔵 키 구성(키 유형, 키 사용, 리전 특성)은 만든 뒤 바꿀 수 없습니다. 검토 화면에서 확인합니다.

#### 화면 예시

한국어 콘솔 화면입니다. 빨간 테두리는 누르거나 확인할 항목이고, 계정 ID와 IAM 사용자·역할 목록은 자리표시자로 가렸습니다. 별칭·설명은 예시 값입니다. 콘솔 화면은 바뀔 수 있습니다(캡처일 2026-12-15).

→ **2단계** **Configure key**(키 구성)

- **Key type**(키 유형): **Symmetric**(대칭)
- **Key usage**(키 사용): **Encrypt and decrypt**(암호화 및 해독)
- **Advanced options**(고급 옵션)의 키 구성 요소 원본: **KMS** 기본값 유지
- **Advanced options**(고급 옵션)의 리전 특성: **Single-Region key**(단일 리전 키) 기본값 유지 → **Next**(다음)

![키 구성 화면에서 대칭, 암호화 및 해독, KMS 권장, 단일 리전 키에 빨간 테두리](../../../98_image/s3-cross-account-assume-role-upload-guide/kms_create_key_configure.png)

---

→ **3단계** **Add labels**(레이블 추가)

- **Alias**(별칭): 별칭 입력(예: `s3-upload-b`)
- **Next**(다음)

![레이블 추가 화면에서 별칭 입력칸과 다음 버튼에 빨간 테두리](../../../98_image/s3-cross-account-assume-role-upload-guide/kms_create_key_labels.png)

---

→ **4단계** **Define key administrative permissions**(키 관리 권한 정의)

- **Allow key administrators to delete this key**(키 관리자가 이 키를 삭제하도록 허용): 기본으로 켜져 있으므로 삭제를 맡길 관리자가 아니면 끔 → **Next**(다음)

![키 관리 권한 정의 화면에서 키 관리자가 이 키를 삭제하도록 허용 체크 상자에 빨간 테두리](../../../98_image/s3-cross-account-assume-role-upload-guide/kms_create_key_admins.png)

---

→ **5단계** **Define key usage permissions**(키 사용 권한 정의)

- 아무것도 고르지 않고 **Next**(다음)

![키 사용 권한 정의 화면의 키 사용자 목록, 이름은 가림](../../../98_image/s3-cross-account-assume-role-upload-guide/kms_create_key_users.png)

---

→ **7단계** **Review**(검토)

- 키 유형: **대칭**
- 키 사양: `SYMMETRIC_DEFAULT`
- 키 사용: **암호화 및 해독**
- 원본: **AWS KMS**
- 리전 특성: **단일 리전 키**

![검토 화면에서 키 유형, 키 사양, 키 사용, 원본, 리전 특성 영역에 빨간 테두리](../../../98_image/s3-cross-account-assume-role-upload-guide/kms_create_key_review.png)

---

→ **7단계** **Review**(검토) 아래쪽

- 키 정책: 관리자·사용자를 고르지 않았다면 계정 root 허용 문장 하나
- **Finish**(완료)

![검토 화면 아래쪽의 키 정책과 완료 버튼에 빨간 테두리](../../../98_image/s3-cross-account-assume-role-upload-guide/kms_create_key_finish.png)

#### CLI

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
- (선택) 자동 키 교체는 `aws kms enable-key-rotation --key-id <키 ID>`로 켭니다. 교체할 때마다 1번째와 2번째 교체에 키 요금이 월 $1씩 더해지고, 3번째부터는 늘지 않습니다([KMS 비용](#kms-비용)).

### 방법 2: 이미 있는 키 활용

기존 키가 아래 조건을 모두 만족하는지 먼저 확인합니다.

| 확인 항목    | 필요한 값                               | 맞지 않으면                                        |
|--------------|-----------------------------------------|----------------------------------------------------|
| 소유 계정    | B계정                                   | 방법 1로 B계정에 새 키를 만듦                      |
| 키 관리 주체 | 고객 관리 키(`KeyManager`가 `CUSTOMER`) | `aws/s3` 같은 AWS 관리 키는 키 정책을 바꿀 수 없음 |
| 리전         | 버킷과 같은 리전                        | 버킷 리전에 새 키를 만듦                           |
| 키 사양·용도 | `SYMMETRIC_DEFAULT`, `ENCRYPT_DECRYPT`  | S3에 쓸 수 없음. 새 키를 만듦                      |
| 상태         | `Enabled`                               | 사용 중지·삭제 대기 키는 업로드가 실패함           |

#### 웹 콘솔

1. B계정 콘솔 → 버킷과 같은 리전 → **KMS** → **Customer managed keys**(고객 관리형 키)
2. 목록에서 **Status**(상태) **Enabled**(활성화됨), **Key type**(키 유형) **Symmetric**(대칭), **Key usage**(키 사용) **Encrypt and decrypt**(암호화 및 해독)인지 확인
3. 키를 열어 **ARN**을 복사하고 **Key policy**(키 정책) 탭에서 지금 누가 이 키를 쓰는지 확인(6절에서는 기존 문장을 두고 업로드 Role 문장만 더함)

#### CLI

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
- 키를 바꿔 기본 암호화를 다시 설정해도 이미 올라간 객체의 암호화는 바뀌지 않습니다(3절).

### KMS 비용

| 항목                           | 부담 계정 | 설명                                                                  |
|--------------------------------|-----------|-----------------------------------------------------------------------|
| 고객 관리 키 보관              | B계정     | 키 1개 월 $1(시간 단위 계산). 업로드 계정이 늘어도 키는 1개           |
| 자동 키 교체(켰을 때)          | B계정     | 1·2번째 교체마다 월 $1씩 더해지고 3번째부터는 늘지 않음               |
| 삭제 예약한 키                 | 없음      | 대기 기간 동안 요금 없음. 취소하면 그 기간도 과금                     |
| AWS 관리 키 `aws/s3`           | 없음      | 보관 요금 없음. 이 방식은 B계정 Role이 올리므로 `aws/s3`도 쓸 수 있음 |
| KMS 요청(`GenerateDataKey` 등) | B계정     | API를 호출한 계정이 냄. 이 방식의 호출 주체는 B계정 Role              |

**원문 인용과 풀이**

> "Each AWS KMS key that you create in AWS KMS costs $1/month (prorated hourly)."
> — [AWS KMS pricing](https://aws.amazon.com/kms/pricing/)

고객 관리 키는 개수만큼 월 요금이 붙고 시간 단위로 나눠 계산합니다. 키는 받는 쪽인 B계정에 하나만 두면 되므로 업로드하는 계정이 늘어도 키 요금은 늘지 않습니다.

> "no charge for customer managed KMS keys" … "scheduled for deletion"
> — [AWS KMS pricing](https://aws.amazon.com/kms/pricing/) (일부 발췌)

삭제를 예약한 키는 대기 기간(7~30일) 동안 요금이 없습니다. 대기 중에 삭제를 취소하면 예약하지 않았던 것처럼 그 기간도 과금됩니다. AWS 관리 키(`aws/s3`)는 만들고 보관하는 요금이 없습니다.

> "This price increase is capped at the second rotation."
> — [AWS KMS pricing](https://aws.amazon.com/kms/pricing/) (일부 발췌)

자동 키 교체를 켜면 교체로 생긴 키 구성 요소 때문에 1번째와 2번째 교체에서 각각 월 $1(시간 단위 계산)이 더해지고, 그 뒤 교체로는 더 늘지 않습니다.

> "AWS KMS provides a free tier of 20,000 requests/month"
> — [AWS KMS pricing](https://aws.amazon.com/kms/pricing/)

SSE-KMS 업로드는 S3가 KMS에 데이터 키를 요청하므로 업로드 횟수만큼 KMS 요청이 생깁니다. 무료 범위를 넘는 요청 단가는 같은 요금표에서 리전별로 확인합니다(요금표 예시 계산은 대칭 키 요청 1만 건당 $0.03을 씀).

> "the AWS account that makes the API request is charged"
> — [AWS KMS pricing](https://aws.amazon.com/kms/pricing/) (일부 발췌)

다른 계정의 키를 쓰면 요청 요금은 API를 호출한 계정이 냅니다. 키 보관 요금은 키를 가진 B계정이 냅니다.

> "can reduce AWS KMS request costs by up to 99 percent"
> — [Reducing the cost of SSE-KMS with Amazon S3 Bucket Keys](https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucket-key.html) (일부 발췌)

버킷 키를 켜면 S3가 KMS에 보내는 요청이 줄어듭니다. 같은 문서는 절감 폭이 요청 주체 수와 요청 패턴에 따라 달라진다고 설명하므로, 업로드 계정·Role이 많을수록 절감 폭이 작아질 수 있습니다.

**업로드 계정이 여러 개일 때(예: A·C·D·E 등 10개 계정의 EC2)**

- KMS 키는 B계정에 1개만 둡니다. 키 정책은 B계정 업로드 Role만 허용하므로 바뀌지 않습니다.
- 계정을 늘릴 때는 5절 신뢰 정책에 각 계정의 인스턴스 Role을 더하거나, 계정마다 B계정 업로드 Role을 따로 만듭니다. Role을 나누면 한 계정만 권한을 회수하거나 CloudTrail에서 올린 계정을 구분하기 쉽습니다. Role을 나눠도 키는 1개입니다.
- 요청 요금은 업로드 횟수에 비례합니다. 예: 10개 계정이 하루 100건씩 올리면 월 약 30,000건이며, 무료 20,000건을 넘는 약 10,000건만 과금됩니다(버킷 키를 켜면 더 줄어듦).

[⬆ 목차로 돌아가기](#목차)

---

## 3. B계정: 버킷 만들기

업로드를 받을 버킷을 새로 만듭니다. **Create bucket**(버킷 만들기) 화면 한 곳에서 소유권·공개 차단·암호화를 함께 정하고, 기본 암호화에는 2절에서 만든 키를 씁니다. 버킷 옵션 전반은 [S3 버킷 생성 옵션](../s3_bucket_create_options.md)에 있습니다.

| 설정                | 권장 값                         | 이유                                                                             |
|---------------------|---------------------------------|----------------------------------------------------------------------------------|
| Object Ownership    | `BucketOwnerEnforced`(ACL 꺼짐) | 누가 올리든 B계정이 객체를 소유합니다                                            |
| Block Public Access | 네 항목 모두 켬                 | 업로드 버킷은 공개할 일이 없습니다                                               |
| 버전 관리           | 끔(기본값)                      | 단순 업로드에는 필요 없습니다. 켜는 경우는 [기타 사항](#버전-관리와-object-lock) |
| 기본 암호화         | SSE-KMS(B계정 고객 관리 키)     | 키 접근을 B계정이 통제하고 사용 기록이 남습니다                                  |

### 웹 콘솔

1. B계정 콘솔 → 리전 선택기에서 **2절 키와 같은 리전** 선택 → **S3** → **Create bucket**(버킷 만들기)
2. **General configuration**(일반 구성): **Bucket type**(버킷 유형) **General purpose**(범용) → **Bucket name**(버킷 이름)에 `<B계정 버킷>` 입력
3. **Object Ownership**(객체 소유권) **ACLs disabled (recommended)**(ACL 비활성화됨(권장))와 **Block all public access**(모든 퍼블릭 액세스 차단) 체크가 기본으로 켜져 있는지 확인
4. **Default encryption**(기본 암호화): **SSE-KMS** 선택 → **AWS KMS key**(AWS KMS 키)에서 **Enter AWS KMS key ARN**(AWS KMS 키 ARN 입력) 선택 → 2절에서 복사한 키 ARN 입력 → **Bucket Key**(버킷 키) **Enable**(활성화) 확인
5. 나머지는 기본값 그대로 두고 **Create bucket**(버킷 만들기)

- 화면에 **버킷 네임스페이스** 항목이 보이면 **글로벌 네임스페이스**를 고릅니다. 이 문서는 글로벌 네임스페이스 버킷을 기준으로 합니다.
- 키를 목록에서 고르는 **Choose from your AWS KMS keys**(AWS KMS 키 중에서 선택)도 쓸 수 있지만, 키 ARN을 직접 넣으면 의도하지 않은 키를 고를 일이 없습니다.

#### 화면 예시

한국어 콘솔 화면입니다. 빨간 테두리는 누르거나 확인할 항목이고, 리전은 자리표시자로 가렸습니다. 버킷 이름은 예시 값입니다. 콘솔 화면은 바뀔 수 있습니다(캡처일 2026-12-15).

→ **2단계** **General configuration**(일반 구성)

- **Bucket type**(버킷 유형): **General purpose**(범용)
- **Bucket name**(버킷 이름): `<B계정 버킷>` 입력

![버킷 만들기 화면의 일반 구성에서 범용 버킷 유형과 버킷 이름 입력칸에 빨간 테두리](../../../98_image/s3-cross-account-assume-role-upload-guide/s3_create_bucket_general.png)

---

→ **3단계** **Object Ownership**(객체 소유권), **Block Public Access**(퍼블릭 액세스 차단)

- **ACLs disabled (recommended)**(ACL 비활성화됨(권장)) 선택 확인
- **Block all public access**(모든 퍼블릭 액세스 차단) 체크 확인

![버킷 만들기 화면에서 ACL 비활성화됨(권장)과 모든 퍼블릭 액세스 차단 체크 상자에 빨간 테두리](../../../98_image/s3-cross-account-assume-role-upload-guide/s3_create_bucket_ownership_public_access.png)

---

→ **4단계** **Default encryption**(기본 암호화)

- **SSE-KMS** 선택
- **AWS KMS key**(AWS KMS 키): **Enter AWS KMS key ARN**(AWS KMS 키 ARN 입력) 선택
- **AWS KMS key ARN**(AWS KMS 키 ARN): 2절에서 복사한 키 ARN 입력
- **Bucket Key**(버킷 키): **Enable**(활성화) 확인

![버킷 만들기 화면의 기본 암호화에서 SSE-KMS, AWS KMS 키 ARN 입력, 키 ARN 입력칸, 버킷 키 활성화에 빨간 테두리](../../../98_image/s3-cross-account-assume-role-upload-guide/s3_create_bucket_default_encryption.png)

### 기존 버킷을 쓸 때

이미 있는 B계정 버킷에 올린다면 버킷을 만드는 대신 설정을 아래처럼 맞춥니다.

1. B계정 콘솔 → **S3** → 대상 버킷 선택
2. **Permissions**(권한) 탭 → **Object Ownership**(객체 소유권) → **Edit**(편집) → **ACLs disabled (recommended)**(ACL 비활성화됨(권장)) 선택 → **Save changes**(변경 사항 저장)
3. **Permissions**(권한) 탭 → **Block public access (bucket settings)**(퍼블릭 액세스 차단 - 버킷 설정) → 네 항목이 모두 켜져 있는지 확인
4. **Properties**(속성) 탭 → **Default encryption**(기본 암호화) → **Edit**(편집) → **SSE-KMS** 선택 → **AWS KMS key**(AWS KMS 키)에서 2절 키 선택(같은 리전 키만 목록에 나오며, 목록에 없으면 키 ARN 입력) → **Bucket Key**(버킷 키) 켬 → **Save changes**(변경 사항 저장)

#### 화면 예시

한국어 콘솔 화면입니다. 빨간 테두리는 누르거나 확인할 항목이고, 버킷 이름과 리전은 자리표시자로 가렸습니다. 콘솔 화면은 바뀔 수 있습니다(캡처일 2026-12-14).

→ **2단계** **Object Ownership**(객체 소유권) 편집

- **ACLs disabled (recommended)**(ACL 비활성화됨(권장)) 선택
- **Save changes**(변경 사항 저장)

![객체 소유권 편집 화면에서 ACL 비활성화됨(권장)과 변경 사항 저장 버튼에 빨간 테두리](../../../98_image/s3-cross-account-assume-role-upload-guide/s3_object_ownership_edit.png)

---

→ **3단계** **Permissions**(권한) 탭의 퍼블릭 액세스 차단

- **Permissions**(권한) 탭
- **Block public access (bucket settings)**(퍼블릭 액세스 차단 - 버킷 설정): 네 항목이 모두 켜져 있는지 확인

![권한 탭과 퍼블릭 액세스 차단 개별 설정 네 항목에 빨간 테두리](../../../98_image/s3-cross-account-assume-role-upload-guide/s3_public_access_block.png)

---

→ **4단계** **Default encryption**(기본 암호화) 편집

- **SSE-KMS** 선택 → **AWS KMS key**(AWS KMS 키)에서 2절 키 선택(목록에 없으면 키 ARN 입력). 그림은 SSE-KMS를 고르기 전 상태이며, 고르면 키를 고르는 영역이 나타납니다
- **Bucket Key**(버킷 키): 켬
- **Save changes**(변경 사항 저장)

![기본 암호화 편집 화면에서 SSE-KMS, 버킷 키 활성화, 변경 사항 저장 버튼에 빨간 테두리](../../../98_image/s3-cross-account-assume-role-upload-guide/s3_default_encryption_edit.png)

### CLI

```bash
# B계정 자격증명으로 실행. 버킷 만들기 (us-east-1이면 --create-bucket-configuration을 뺌)
aws s3api create-bucket \
  --bucket <B계정 버킷> \
  --region <리전> \
  --create-bucket-configuration LocationConstraint=<리전>

# 확인: 버킷이 생겼고 리전이 맞는지
aws s3api get-bucket-location --bucket <B계정 버킷> --output text
# 기대: <리전> (us-east-1이면 None)

# 소유권·공개 차단은 새 버킷의 기본값과 같음. 기존 버킷을 쓸 때 설정을 맞추는 명령
aws s3api put-bucket-ownership-controls \
  --bucket <B계정 버킷> \
  --ownership-controls 'Rules=[{ObjectOwnership=BucketOwnerEnforced}]'

# 확인
aws s3api get-bucket-ownership-controls --bucket <B계정 버킷> \
  --query 'OwnershipControls.Rules[0].ObjectOwnership' --output text
# 기대: BucketOwnerEnforced

aws s3api put-public-access-block \
  --bucket <B계정 버킷> \
  --public-access-block-configuration \
  BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true

# 확인
aws s3api get-public-access-block --bucket <B계정 버킷> \
  --query 'PublicAccessBlockConfiguration.[BlockPublicAcls,IgnorePublicAcls,BlockPublicPolicy,RestrictPublicBuckets]' \
  --output text
# 기대: True  True  True  True

aws s3api put-bucket-encryption \
  --bucket <B계정 버킷> \
  --server-side-encryption-configuration '{
    "Rules": [{
      "ApplyServerSideEncryptionByDefault": {
        "SSEAlgorithm": "aws:kms",
        "KMSMasterKeyID": "arn:aws:kms:<리전>:<B계정 ID>:key/<키 ID>"
      },
      "BucketKeyEnabled": true
    }]
  }'

# 확인: SSE-KMS, 2절 키, 버킷 키
aws s3api get-bucket-encryption --bucket <B계정 버킷> \
  --query 'ServerSideEncryptionConfiguration.Rules[0].[ApplyServerSideEncryptionByDefault.SSEAlgorithm,ApplyServerSideEncryptionByDefault.KMSMasterKeyID,BucketKeyEnabled]' \
  --output text
# 기대: aws:kms  arn:aws:kms:<리전>:<B계정 ID>:key/<키 ID>  True
```

- AWS 관리 키(`aws/s3`)도 이 방식에서는 쓸 수 있습니다. 요청 주체가 B계정 Role이기 때문입니다. 다만 키 정책을 바꿀 수 없어 접근 통제를 세밀하게 할 수 없으므로 고객 관리 키를 권장합니다.
- SSE-S3로 충분하다면 암호화 설정, [2. B계정: KMS 키 준비](#2-b계정-kms-키-준비), [6. B계정: KMS 키 정책](#6-b계정-kms-키-정책)은 건너뜁니다. 2023년 1월 5일부터 새 객체는 기본으로 SSE-S3 암호화됩니다. 방식별 차이는 [S3 서버 측 암호화 개념](../s3_server_side_encryption_concepts.md)에 정리했습니다.
- `KMSMasterKeyID`에는 별칭 대신 키 ARN을 씁니다. 별칭은 요청하는 쪽 계정에서 해석되므로 의도하지 않은 키가 쓰일 수 있습니다.
- 기본 암호화를 SSE-KMS로 바꿔도 이미 있는 객체의 암호화는 바뀌지 않습니다. 기존 객체까지 바꾸려면 S3 Batch Operations의 복사 작업을 씁니다.

- 새 버킷은 ACL 비활성화(`BucketOwnerEnforced`)와 퍼블릭 액세스 차단 네 항목이 기본값입니다. 위 CLI의 `put-bucket-ownership-controls`·`put-public-access-block`은 기존 버킷을 쓸 때 설정을 맞추는 용도이며, 새 버킷에 실행해도 같은 값이 다시 적용될 뿐입니다.

**원문 인용과 풀이**

> "we recommend using a fully qualified KMS key ARN."
> — [Using server-side encryption with AWS KMS keys (SSE-KMS)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingKMSEncryption.html) (일부 발췌)

고객 관리 키를 지정할 때는 키 ID나 별칭보다 전체 키 ARN을 권장합니다.

> "the encryption type of the existing Amazon S3 objects"
> — [Specifying server-side encryption with AWS KMS (SSE-KMS)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/specifying-kms-encryption.html) (일부 발췌)

버킷 기본 암호화를 SSE-KMS로 바꿔도 기존 객체의 암호화 방식은 그대로라는 문장의 일부입니다.

> "By default, all four Block Public Access settings are enabled."
> — [Creating a general purpose bucket](https://docs.aws.amazon.com/AmazonS3/latest/userguide/create-bucket-overview.html)

새 범용 버킷은 퍼블릭 액세스 차단 네 항목이 모두 켜진 상태로 만들어집니다. 같은 문서는 ACL도 기본으로 비활성화된다고 설명합니다.

> "Regions outside of `us-east-1` require the appropriate `LocationConstraint` to be specified"
> — [AWS CLI: create-bucket](https://docs.aws.amazon.com/cli/latest/reference/s3api/create-bucket.html) (일부 발췌)

`us-east-1`이 아닌 리전에 버킷을 만들 때는 `--create-bucket-configuration LocationConstraint=<리전>`을 함께 줍니다.

[⬆ 목차로 돌아가기](#목차)

---

## 4. A계정: EC2 인스턴스 Role 만들기와 연결

이미 실행 중인 A계정 EC2에 연결할 인스턴스 Role을 새로 만듭니다. 이 Role에는 B계정 Role을 맡는 권한만 두고 S3 권한은 두지 않습니다. B계정 신뢰 정책(5절)이 이 Role ARN을 가리키므로 B계정 Role보다 먼저 만듭니다. EC2에 이미 다른 Role이 연결되어 있다면 [EC2에 이미 Role이 있을 때](#ec2에-이미-role이-있을-때)를 봅니다.

### 권한 정책

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AssumeAccountBUploader",
      "Effect": "Allow",
      "Action": "sts:AssumeRole",
      "Resource": "arn:aws:iam::<B계정 ID>:role/<B 업로드 Role>"
    }
  ]
}
```

- `<B 업로드 Role>`에는 5절에서 B계정에 만들 Role의 이름(예: `s3-uploader`)을 적습니다. 대소문자까지 같아야 하며, 다르면 AssumeRole이 `AccessDenied`로 실패합니다. Role을 이미 만들었다면 B계정에서 `aws iam get-role --role-name <B 업로드 Role> --query Role.Arn --output text`로 확인한 ARN을 그대로 붙여 넣습니다.

### 웹 콘솔

1. A계정 콘솔 → **IAM** → **Roles**(역할) → **Create role**(역할 생성)
2. **Trusted entity type**(신뢰할 수 있는 엔터티 유형) **AWS service**(AWS 서비스) → **Use case**(사용 사례)에서 **EC2** 선택 → **Next**(다음)
3. **Add permissions**(권한 추가)에서 **Create inline policy**(인라인 정책 생성) 선택 → 편집 영역의 기본 내용을 위 권한 정책으로 바꿈 → **Next**(다음)
4. **Role name**(역할 이름)에 `<A 인스턴스 Role>` 입력 → **Create role**(역할 생성)
5. **EC2** → **Instances**(인스턴스) → 대상 인스턴스 선택 → **Actions**(작업) → **Security**(보안) → **Modify IAM role**(IAM 역할 수정) → **IAM role**(IAM 역할)에서 `<A 인스턴스 Role>` 선택 → **Update IAM role**(IAM 역할 업데이트)
6. **EC2** → **Instances**(인스턴스) → 5단계와 같은 인스턴스 선택 → **Actions**(작업) → **Instance settings**(인스턴스 설정) → **Modify instance metadata options**(인스턴스 메타데이터 옵션 수정) → **IMDSv2**를 **Required**(필수)로, 같은 인스턴스의 컨테이너가 IMDS를 쓰지 않으면 **HTTP PUT response hop limit**(HTTP PUT 응답 홉 제한)을 `1`로(Amazon Linux 2023 기본값은 2) → **Save**(저장)

- 3단계 화면에 **Create inline policy**(인라인 정책 생성)가 없으면 정책을 고르지 않고 **Next**(다음)로 넘어가 Role을 만든 뒤, Role의 **Permissions**(권한) 탭 → **Add permissions**(권한 추가) → **Create inline policy**(인라인 정책 생성) → **JSON**에서 더합니다([5절 화면 예시](#5-b계정-업로드-role-생성)와 같음).
- 콘솔에서 EC2용 Role을 만들면 같은 이름의 Instance Profile이 자동으로 생기므로 5단계 목록에 바로 나옵니다.

#### 화면 예시

한국어 콘솔 화면입니다. 빨간 테두리는 누르거나 확인할 항목이고, 계정 ID·리소스 이름·ID·리전은 자리표시자로 가렸습니다. 정책의 계정 ID와 Role 이름은 예시 값입니다. 콘솔 화면은 바뀔 수 있습니다(캡처일 2026-12-14·15).

→ **2단계** **Select trusted entity**(신뢰할 수 있는 엔터티 선택)

- **Trusted entity type**(신뢰할 수 있는 엔터티 유형): **AWS service**(AWS 서비스)
- **Use case**(사용 사례): **EC2** 선택 → **Next**(다음)

![역할 생성 화면에서 AWS 서비스 유형과 EC2 사용 사례에 빨간 테두리](../../../98_image/s3-cross-account-assume-role-upload-guide/iam_create_role_ec2_service.png)

---

→ **3단계** **Add permissions**(권한 추가)

- **Create inline policy**(인라인 정책 생성) 선택
- 정책 편집 영역: 기본 내용을 위 권한 정책으로 바꿈 → **Next**(다음)

![역할 생성의 권한 추가 화면에서 인라인 정책 생성 선택과 정책 편집 영역에 빨간 테두리](../../../98_image/s3-cross-account-assume-role-upload-guide/iam_create_role_ec2_inline_policy.png)

복사할 권한 정책(편집 영역의 기본 내용을 모두 지우고 붙여 넣음):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AssumeAccountBUploader",
      "Effect": "Allow",
      "Action": "sts:AssumeRole",
      "Resource": "arn:aws:iam::<B계정 ID>:role/<B 업로드 Role>"
    }
  ]
}
```

---

→ **5단계** **Instances**(인스턴스) 목록

- 대상 인스턴스 선택 → **Actions**(작업)
- **Security**(보안)
- **Modify IAM role**(IAM 역할 수정)

![인스턴스 목록에서 작업 버튼, 보안 메뉴, IAM 역할 수정 항목에 빨간 테두리](../../../98_image/s3-cross-account-assume-role-upload-guide/ec2_actions_security_modify_iam_role.png)

---

→ **5단계** **Modify IAM role**(IAM 역할 수정)

- **IAM role**(IAM 역할): 목록에서 `<A 인스턴스 Role>` 선택. 그림은 고르기 전 상태입니다
- **Update IAM role**(IAM 역할 업데이트)

![IAM 역할 수정 화면에서 IAM 역할 선택 목록과 IAM 역할 업데이트 버튼에 빨간 테두리](../../../98_image/s3-cross-account-assume-role-upload-guide/ec2_modify_iam_role.png)

---

→ **6단계** **Instances**(인스턴스) 목록

- 5단계와 같은 인스턴스 선택 → **Actions**(작업)
- **Instance settings**(인스턴스 설정)
- 하위 메뉴 맨 아래의 **Modify instance metadata options**(인스턴스 메타데이터 옵션 수정)

![인스턴스 목록에서 작업 버튼, 인스턴스 설정 메뉴, 인스턴스 메타데이터 옵션 수정 항목에 빨간 테두리](../../../98_image/s3-cross-account-assume-role-upload-guide/ec2_actions_instance_settings_metadata.png)

---

→ **6단계** **Modify instance metadata options**(인스턴스 메타데이터 옵션 수정)

- **IMDSv2**: **Required**(필수)
- **HTTP PUT response hop limit**(HTTP PUT 응답 홉 제한): 같은 인스턴스의 컨테이너가 IMDS를 쓰지 않으면 `1`
- **Save**(저장)

![인스턴스 메타데이터 옵션 수정 창에서 IMDSv2 필수, HTTP PUT 응답 홉 제한 입력칸, 저장 버튼에 빨간 테두리](../../../98_image/s3-cross-account-assume-role-upload-guide/ec2_instance_metadata_options.png)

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
  --role-name <A 인스턴스 Role> \
  --assume-role-policy-document file://ec2-trust.json

# 확인: EC2가 맡을 수 있는 Role인지
aws iam get-role --role-name <A 인스턴스 Role> \
  --query 'Role.AssumeRolePolicyDocument.Statement[].Principal.Service' --output text
# 기대: ec2.amazonaws.com

# 2. 위 권한 정책을 assume.json에 저장하고 인라인 정책으로 추가
aws iam put-role-policy \
  --role-name <A 인스턴스 Role> \
  --policy-name assume-b-uploader \
  --policy-document file://assume.json

# 확인: 인라인 정책 내용
aws iam get-role-policy --role-name <A 인스턴스 Role> --policy-name assume-b-uploader \
  --query 'PolicyDocument.Statement[].[Action,Resource]' --output text
# 기대: sts:AssumeRole  arn:aws:iam::<B계정 ID>:role/<B 업로드 Role>

# 3. Instance Profile을 만들고 Role 넣기 (콘솔에서는 자동)
aws iam create-instance-profile --instance-profile-name <A 인스턴스 Role>
aws iam add-role-to-instance-profile \
  --instance-profile-name <A 인스턴스 Role> \
  --role-name <A 인스턴스 Role>

# 확인: Instance Profile에 Role이 들어갔는지
aws iam get-instance-profile --instance-profile-name <A 인스턴스 Role> \
  --query 'InstanceProfile.Roles[].RoleName' --output text
# 기대: <A 인스턴스 Role>

# 4. 실행 중인 EC2에 연결
aws ec2 associate-iam-instance-profile \
  --instance-id i-xxxxxxxxxxxxxxxxx \
  --iam-instance-profile Name=<A 인스턴스 Role>

# 확인: EC2에 연결됐는지 (직후에는 associating)
aws ec2 describe-iam-instance-profile-associations \
  --filters Name=instance-id,Values=i-xxxxxxxxxxxxxxxxx \
  --query 'IamInstanceProfileAssociations[].[State,IamInstanceProfile.Arn]' --output text
# 기대: associated  arn:aws:iam::<A계정 ID>:instance-profile/<A 인스턴스 Role>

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

인스턴스 하나에는 Role을 하나만 연결할 수 있습니다. 이미 다른 Role이 연결되어 있다면 새 Role로 바꾸지 말고, 연결된 Role에 위 권한 정책을 인라인 정책으로 더합니다. 이 경우 5절 신뢰 정책의 `<A 인스턴스 Role>`에는 이미 연결된 Role 이름을 씁니다.

1. **EC2** → **Instances**(인스턴스) → 대상 인스턴스 선택 → 아래 **Security**(보안) 탭에서 **IAM Role**(IAM 역할) 이름 확인
2. **IAM** → **Roles**(역할) → 그 Role 선택 → **Permissions**(권한) 탭 → **Add permissions**(권한 추가) → **Create inline policy**(인라인 정책 생성) → **JSON** → 위 권한 정책 붙여넣기 → 정책 이름(예: `assume-b-uploader`) → **Create policy**(정책 생성)
3. 위 웹 콘솔 6단계처럼 IMDSv2를 확인

```bash
# A계정 자격증명으로 실행: 인스턴스에 연결된 Instance Profile 확인
aws ec2 describe-iam-instance-profile-associations \
  --filters Name=instance-id,Values=i-xxxxxxxxxxxxxxxxx \
  --query 'IamInstanceProfileAssociations[].IamInstanceProfile.Arn' --output text

# Instance Profile에 들어 있는 Role 이름 확인
aws iam get-instance-profile --instance-profile-name <Instance Profile 이름> \
  --query 'InstanceProfile.Roles[].RoleName' --output text
```

- 확인한 Role에 `put-role-policy`로 위 권한 정책을 더합니다.
- `replace-iam-instance-profile-association`으로 새 Role로 교체하면 기존 Role의 권한이 사라져, 그 Role을 쓰던 다른 작업이 멈출 수 있습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 5. B계정: 업로드 Role 생성

B계정에 업로드 전용 Role을 만듭니다. 신뢰 정책은 "누가 이 Role을 맡을 수 있는가", 권한 정책은 "맡은 뒤 무엇을 할 수 있는가"를 정합니다.

### 신뢰 정책 (A계정 인스턴스 Role만 허용)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::<A계정 ID>:role/<A 인스턴스 Role>"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

- Principal을 A계정 전체(`arn:aws:iam::<A계정 ID>:root`)로 두면 A계정에서 `sts:AssumeRole` 권한을 받은 주체는 누구나 이 Role을 맡을 수 있습니다. 백업처럼 주체가 정해져 있으면 Role ARN으로 좁힙니다.
- 신뢰 정책에 Role ARN을 적으면 IAM은 그 Role의 고유 ID로 저장합니다. A계정 Role을 지우고 같은 이름으로 다시 만들면 신뢰가 이어지지 않으므로, 이 신뢰 정책을 다시 저장해야 합니다. Role을 자주 다시 만드는 환경이라면 Principal은 A계정으로 두고 `aws:PrincipalArn` 조건으로 Role ARN을 비교하는 방법이 있으며, 이 조건은 같은 이름으로 다시 만든 Role에도 적용됩니다.
- A계정과 B계정이 같은 AWS Organization이면 `Condition`에 `"StringEquals": {"aws:PrincipalOrgID": "o-xxxxxxxxxx"}`를 더해 조직 밖 주체를 한 번 더 막을 수 있습니다.
- `sts:ExternalId` 조건은 제3자 서비스에 권한을 위임할 때 쓰는 장치라, 같은 회사의 두 계정 사이에서는 보통 필요하지 않습니다.

### 권한 정책 (업로드 전용)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PutUploadObjects",
      "Effect": "Allow",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::<B계정 버킷>/<업로드 경로>/*"
    }
  ]
}
```

예: `<B계정 버킷>`이 `amzn-s3-demo-bucket`, `<업로드 경로>`가 `a-account/ec2`이면 `"Resource": "arn:aws:s3:::amzn-s3-demo-bucket/a-account/ec2/*"`입니다. 끝의 `/*`는 그 경로 아래의 모든 객체를 뜻하며, 경로 앞에 `/`를 더 붙이지 않습니다.

- `s3:PutObject` 하나로 일반 업로드와 멀티파트 업로드를 처리합니다. 다만 실패한 멀티파트 업로드를 지우는 `s3:AbortMultipartUpload`는 주지 않으므로, 남은 조각이 쌓이지 않게 B 버킷에 미완료 멀티파트 업로드를 지우는 수명 주기 규칙(`AbortIncompleteMultipartUpload`)을 두는 것을 권합니다.
- `s3:DeleteObject`는 주지 않습니다. A계정 서버가 침해되어도 이미 올린 파일을 지울 수 없게 하는 것이 이 구성의 핵심입니다.
- `aws s3 sync`를 쓰면 `s3:ListBucket`(버킷 ARN)이, 업로드 뒤 `head-object`로 확인하면 `s3:GetObject`가 더 필요합니다. 날짜·시각이 들어간 새 이름으로 `aws s3 cp`만 한다면 `PutObject`로 충분합니다.

### 웹 콘솔

1. B계정 콘솔 → **IAM** → **Roles**(역할) → **Create role**(역할 생성)
2. Role 유형으로 **AWS account**(AWS 계정) 선택 → **Another AWS account**(다른 AWS 계정) 선택 → **Account ID**(계정 ID)에 `<A계정 ID>` 입력 → **Next**(**Require external ID**(외부 ID 필요)는 켜지 않음. 켜면 콘솔 역할 전환이 막히고 CLI·API로만 맡을 수 있습니다)
3. 권한 선택 화면은 건너뛰고(**Next**(다음)) Role 이름 `<B 업로드 Role>` 입력 → **Create role**(역할 생성)
4. 만든 Role → **Trust relationships**(신뢰 관계) 탭 → **Edit trust policy**(신뢰 정책 편집) → Principal을 위 신뢰 정책처럼 `arn:aws:iam::<A계정 ID>:role/<A 인스턴스 Role>`로 바꿈 → **Update policy**(정책 업데이트)
   - `<A 인스턴스 Role>`은 [4절](#4-a계정-ec2-인스턴스-role-만들기와-연결)에서 A계정에 만들어 EC2에 연결한 Role의 이름입니다(예: `ec2-uploader-a` → `arn:aws:iam::<A계정 ID>:role/ec2-uploader-a`). 정확한 ARN은 A계정 **IAM** → **Roles**(역할) → 해당 Role의 **ARN**에서 복사합니다.
   - 4절의 Role이 아직 없으면 저장이 실패합니다. 4절을 먼저 마칩니다.
5. **Permissions**(권한) 탭 → **Add permissions**(권한 추가) → **Create inline policy**(인라인 정책 생성) → **JSON** → 위 권한 정책 붙여넣기 → 정책 이름(예: `put-upload-objects`) → **Create policy**(정책 생성)
6. **Maximum session duration**(최대 세션 기간)은 기본 1시간 그대로 둡니다.
   - 이 구성은 EC2 인스턴스 Role 자격증명으로 B Role을 맡는 role chaining입니다. role chaining 세션은 최대 1시간으로 제한되며, profile의 `duration_seconds`를 3600보다 크게 하면 AssumeRole이 실패합니다([Role chaining](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html#iam-term-role-chaining)). 7절 profile 방식은 CLI가 만료 전에 자격증명을 다시 받으므로 긴 업로드도 이어집니다.

🔵 2단계에서 계정 ID만 넣으면 신뢰 정책이 A계정 전체(`:root`)로 만들어집니다. 4단계에서 반드시 Role ARN으로 좁힙니다.

#### 화면 예시

한국어 콘솔 화면입니다. 빨간 테두리는 누르거나 확인할 항목이고, 계정 ID·리소스 이름·ID·리전은 자리표시자로 가렸습니다. 콘솔 화면은 바뀔 수 있습니다(캡처일 2026-12-14).

→ **2단계** **Select trusted entity**(신뢰할 수 있는 엔터티 선택)

- **Trusted entity type**(신뢰할 수 있는 엔터티 유형): **AWS account**(AWS 계정)
- **Another AWS account**(다른 AWS 계정) 선택
- **Account ID**(계정 ID): `<A계정 ID>` 입력 → **Next**(다음). **Require external ID**(외부 ID 필요)는 켜지 않음

![역할 생성 화면에서 AWS 계정 유형과 다른 AWS 계정, 계정 ID 입력칸에 빨간 테두리](../../../98_image/s3-cross-account-assume-role-upload-guide/iam_create_role_other_account.png)

---

→ **4단계** 만든 Role 상세

- **Trust relationships**(신뢰 관계) 탭
- **Edit trust policy**(신뢰 정책 편집) → Principal을 위 신뢰 정책처럼 `arn:aws:iam::<A계정 ID>:role/<A 인스턴스 Role>`(4절에서 만든 Role)로 바꿈 → **Update policy**(정책 업데이트)

🟡 그림은 탭과 버튼 위치를 보이는 다른 Role(EC2 서비스용) 화면이라 Principal이 `ec2.amazonaws.com`으로 보입니다. 이 단계에서 만든 Role은 처음에 `arn:aws:iam::<A계정 ID>:root`로 보이고, 저장 뒤에는 아래 JSON처럼 보입니다.

![역할 상세 화면에서 신뢰 관계 탭과 신뢰 정책 편집 버튼에 빨간 테두리](../../../98_image/s3-cross-account-assume-role-upload-guide/iam_role_trust_relationships.png)

복사할 신뢰 정책(편집 영역의 내용을 모두 바꿈, `<A 인스턴스 Role>`은 4절에서 만든 Role):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::<A계정 ID>:role/<A 인스턴스 Role>"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

---

→ **5단계** **Permissions**(권한) 탭

- **Add permissions**(권한 추가)
- **Create inline policy**(인라인 정책 생성)

- 그림은 메뉴 위치를 보이는 다른 Role 화면이라 정책 1개와 인스턴스 프로파일 ARN이 보입니다. 이 단계에서 만든 Role은 정책이 없고 인스턴스 프로파일도 없습니다.

![역할 권한 탭에서 권한 추가 메뉴와 인라인 정책 생성 항목에 빨간 테두리](../../../98_image/s3-cross-account-assume-role-upload-guide/iam_role_create_inline_policy.png)

---

→ **5단계** 정책 편집기

- **JSON**
- 정책 편집 영역: 기본 내용을 위 권한 정책으로 바꿈 → 정책 이름(예: `put-upload-objects`) → **Create policy**(정책 생성)

![정책 생성 화면에서 JSON 전환 버튼과 정책 편집 영역에 빨간 테두리](../../../98_image/s3-cross-account-assume-role-upload-guide/iam_inline_policy_json_editor.png)

복사할 권한 정책(편집 영역의 기본 내용을 모두 지우고 붙여 넣음):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PutUploadObjects",
      "Effect": "Allow",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::<B계정 버킷>/<업로드 경로>/*"
    }
  ]
}
```

예: `<B계정 버킷>`이 `amzn-s3-demo-bucket`, `<업로드 경로>`가 `a-account/ec2`이면 `"Resource": "arn:aws:s3:::amzn-s3-demo-bucket/a-account/ec2/*"`입니다. 끝의 `/*`는 그 경로 아래의 모든 객체를 뜻하며, 경로 앞에 `/`를 더 붙이지 않습니다.

### CLI

```bash
# B계정 자격증명으로 실행. trust.json, permission.json에 위 정책을 저장
aws iam create-role \
  --role-name <B 업로드 Role> \
  --assume-role-policy-document file://trust.json \
  --max-session-duration 3600

# 확인: 신뢰 정책 Principal이 A계정 인스턴스 Role인지
aws iam get-role --role-name <B 업로드 Role> \
  --query 'Role.AssumeRolePolicyDocument.Statement[].Principal.AWS' --output text
# 기대: arn:aws:iam::<A계정 ID>:role/<A 인스턴스 Role>

aws iam put-role-policy \
  --role-name <B 업로드 Role> \
  --policy-name put-upload-objects \
  --policy-document file://permission.json

# 확인: 권한 정책 동작
aws iam get-role-policy --role-name <B 업로드 Role> --policy-name put-upload-objects \
  --query 'PolicyDocument.Statement[].Action' --output text
# 기대: 위 권한 정책에 적은 동작 목록

# 만든 Role ARN 확인 (A계정 설정과 6절 키 정책에 사용)
aws iam get-role --role-name <B 업로드 Role> --query Role.Arn --output text
```

🟡 A계정 인스턴스 Role이 아직 없으면 신뢰 정책 저장이 실패합니다(존재하지 않는 Principal). 4절에서 A계정 Role을 먼저 만듭니다.

[⬆ 목차로 돌아가기](#목차)

---

## 6. B계정: KMS 키 정책

2절에서 준비한 키의 정책에 B계정 업로드 Role을 허용하는 문장을 **추가**합니다. 5절에서 Role을 만든 뒤에 적용합니다(없는 Role ARN을 넣으면 정책 저장이 실패합니다). 새 키를 만들 때 키 사용자로 Role을 고르지 않은 이유가 이것입니다.

```json
{
  "Sid": "AllowS3UploaderUseOfKey",
  "Effect": "Allow",
  "Principal": {
    "AWS": "arn:aws:iam::<B계정 ID>:role/<B 업로드 Role>"
  },
  "Action": [
    "kms:GenerateDataKey",
    "kms:Decrypt"
  ],
  "Resource": "*"
}
```

- 키 정책의 `Resource`는 `"*"`로 적으며 "이 키"를 뜻합니다.
- `kms:Decrypt`는 업로드에도 필요합니다. `aws s3 cp`는 큰 파일을 자동으로 멀티파트로 올리고, SSE-KMS 버킷의 멀티파트 업로드에는 `kms:GenerateDataKey`와 `kms:Decrypt`가 함께 필요합니다.
- 키 정책 전체를 이 문장 하나로 바꾸지 않습니다. 관리자 문장이 빠지면 키를 더는 관리할 수 없게 됩니다.
- 키 정책의 기본 문장(계정 root 허용)이 남아 있다면, 같은 계정의 Role은 IAM 정책으로도 키를 쓸 수 있습니다. 이 경우 5절 Role 권한 정책에 KMS 문장을 넣는 방법도 됩니다. 어느 쪽이든 한 곳에서만 관리하도록 정합니다.

### 웹 콘솔

1. B계정 콘솔 → **Key Management Service (KMS)** → **Customer managed keys**(고객 관리형 키) → 대상 키 선택
2. **Key policy**(키 정책) 영역 → **Switch to policy view**(화면에 **Policy view (JSON)**(정책 보기(JSON))이 보이면 그것을 선택) → **Edit**(편집)
3. **Add new statement**(새 문 추가)를 누르거나 `Statement` 배열 끝에 위 문장을 직접 추가 → **Save changes**(변경 사항 저장)

#### 화면 예시

한국어 콘솔 화면입니다. 빨간 테두리는 누르거나 확인할 항목이고, 계정 ID·리소스 이름·ID·리전은 자리표시자로 가렸습니다. 콘솔 화면은 바뀔 수 있습니다(캡처일 2026-12-15). 키 정책은 새로 만든 키의 기본 정책(계정 root 허용 문장 하나)입니다.

→ **1단계** **Key Management Service (KMS)**

- **Customer managed keys**(고객 관리형 키)
- 대상 키의 별칭 링크 선택

![고객 관리형 키 목록에서 왼쪽 메뉴의 고객 관리형 키와 키 별칭 링크에 빨간 테두리](../../../98_image/s3-cross-account-assume-role-upload-guide/kms_customer_managed_keys.png)

---

→ **2단계** 키 상세

- **Key policy**(키 정책) 탭
- **Switch to policy view**(정책 보기(JSON))
- **Edit**(편집)

![키 상세 화면에서 키 정책 탭, 정책 보기(JSON) 버튼, 편집 버튼에 빨간 테두리](../../../98_image/s3-cross-account-assume-role-upload-guide/kms_key_policy_json_view.png)

---

→ **3단계** **Edit key policy**(키 정책 편집)

- **Add new statement**(새 문 추가)를 누르거나 `Statement` 배열 끝에 위 문장을 직접 추가
- **Save changes**(변경 사항 저장)

![키 정책 편집 화면에서 새 문 추가 버튼과 변경 사항 저장 버튼에 빨간 테두리](../../../98_image/s3-cross-account-assume-role-upload-guide/kms_key_policy_edit.png)

복사할 키 정책 문장(기존 정책을 지우지 않고 `Statement` 배열의 마지막 문장 뒤에 쉼표를 붙인 다음 이어 붙임):

```json
{
  "Sid": "AllowS3UploaderUseOfKey",
  "Effect": "Allow",
  "Principal": {
    "AWS": "arn:aws:iam::<B계정 ID>:role/<B 업로드 Role>"
  },
  "Action": [
    "kms:GenerateDataKey",
    "kms:Decrypt"
  ],
  "Resource": "*"
}
```

### CLI

```bash
# 현재 키 정책을 파일로 받기
aws kms get-key-policy \
  --key-id <키 ID> \
  --policy-name default \
  --query Policy --output text > key-policy.json

# key-policy.json의 Statement 배열에 위 문장을 추가한 뒤 적용
aws kms put-key-policy \
  --key-id <키 ID> \
  --policy-name default \
  --policy file://key-policy.json

# 확인: 추가한 문장이 키 정책에 들어갔는지
aws kms get-key-policy --key-id <키 ID> --policy-name default \
  --query Policy --output text | grep -c 'role/<B 업로드 Role>'
# 기대: 1 (0이면 문장이 빠진 것)
```

🟡 `put-key-policy`에 `--bypass-policy-lockout-safety-check`를 붙이지 않습니다. 이 검사는 적용하는 주체가 이후 키 정책을 바꿀 수 없게 되는 정책을 거부해 키 잠김을 막아 줍니다.

[⬆ 목차로 돌아가기](#목차)

---

## 7. A계정 EC2: CLI profile

EC2 안의 AWS CLI 설정에 B계정 Role용 profile을 둡니다. CLI가 인스턴스 Role 자격증명으로 AssumeRole을 하고, 받은 임시 자격증명을 `~/.aws/cli/cache`에 두었다가 만료되면 자동으로 다시 받습니다. 서버에 Access Key를 두지 않습니다.

```ini
# 업로드를 실행하는 계정의 ~/.aws/config
[profile upload-b]
role_arn = arn:aws:iam::<B계정 ID>:role/<B 업로드 Role>
credential_source = Ec2InstanceMetadata
role_session_name = upload-<호스트 이름>
region = <리전>
```

| 항목                | 뜻                                                                                               |
|---------------------|--------------------------------------------------------------------------------------------------|
| `role_arn`          | 맡을 B계정 Role                                                                                  |
| `credential_source` | AssumeRole 요청에 쓸 자격증명. `Ec2InstanceMetadata`는 EC2 인스턴스 Role                         |
| `role_session_name` | 세션 이름. 세션 ARN에 들어가 B계정 CloudTrail에 남으므로 서버를 알아볼 수 있는 이름으로 정합니다 |

🟡 `aws sts assume-role` 결과를 환경 변수(`AWS_ACCESS_KEY_ID` 등)에 넣는 방식은 만료 시각이 지나면 갱신되지 않습니다. 오래 걸리는 업로드나 정기 백업에서는 위 profile 방식을 씁니다.

[⬆ 목차로 돌아가기](#목차)

---

## 8. 테스트

```bash
# 1. A계정 EC2: 인스턴스 Role로 동작하는지 확인
aws sts get-caller-identity
# "Arn": "arn:aws:sts::<A계정 ID>:assumed-role/<A 인스턴스 Role>/i-..."

# 2. A계정 EC2: B계정 Role을 맡았는지 확인
aws sts get-caller-identity --profile upload-b
# "Arn": "arn:aws:sts::<B계정 ID>:assumed-role/<B 업로드 Role>/upload-<호스트 이름>"

# 3. A계정 EC2: 업로드
echo test > test.txt
aws s3 cp test.txt s3://<B계정 버킷>/<업로드 경로>/test-$(date +%Y%m%d%H%M%S).txt --profile upload-b

# 4. 업로드 전용 권한이면 조회는 거부되는 것이 정상
aws s3 ls s3://<B계정 버킷>/<업로드 경로>/ --profile upload-b   # AccessDenied 기대
```

B계정 콘솔에서 확인합니다.

1. **S3** → 버킷 → `<업로드 경로>/`에 파일이 있는지 확인
2. 파일 선택 → **Properties**(속성)에서 **Server-side encryption**(서버 측 암호화)이 버킷 기본 암호화와 같은지 확인
3. 같은 화면의 소유자(Owner)가 B계정인지 확인

```bash
# B계정 자격증명으로 실행: 2번 암호화 방식과 KMS 키 확인
aws s3api head-object --bucket <B계정 버킷> --key <업로드 경로>/test-<시각>.txt

# B계정 자격증명으로 실행: 3번 소유자 확인 (head-object 응답에는 소유자가 없음)
aws s3api list-objects-v2 --bucket <B계정 버킷> --prefix <업로드 경로>/test- \
  --fetch-owner --query 'Contents[].[Key,Owner.ID]' --output text
# Owner.ID가 B계정의 정규 사용자 ID(aws s3api list-buckets --query Owner.ID)와 같으면 정상
```

[⬆ 목차로 돌아가기](#목차)

---

## 9. 공인 IP 없는 서브넷

EC2에 공인 IP가 없고 NAT Gateway도 없는 서브넷에서도 이 구성은 동작합니다. 다만 인터넷으로 나가는 경로가 없으므로, EC2가 부르는 AWS 서비스마다 VPC 안의 사설 경로를 만들어 줍니다.

### 호출별 필요한 경로

| 호출                       | 가는 곳                                  | 필요한 것                                                     |
|----------------------------|------------------------------------------|---------------------------------------------------------------|
| 인스턴스 Role 자격증명     | IMDS(`169.254.169.254`, 인스턴스 내부)   | 없음                                                          |
| `sts:AssumeRole`           | STS 리전 주소 `sts.<리전>.amazonaws.com` | STS Interface Endpoint(또는 NAT Gateway)                      |
| `PutObject`                | S3                                       | S3 Gateway Endpoint(또는 NAT Gateway)                         |
| SSE-KMS 암호화             | S3가 KMS를 대신 호출                     | 없음(EC2가 KMS를 직접 호출하지 않음)                          |
| 서버 접속(Session Manager) | Systems Manager                          | `ssm`·`ssmmessages`·`ec2messages` Interface Endpoint(쓸 때만) |

- 버킷 정책 방식은 STS를 부르지 않으므로 S3 Gateway Endpoint만 있으면 됩니다. AssumeRole 방식은 STS 호출이 하나 더 있어 STS Interface Endpoint가 더 필요합니다.
- S3 Gateway Endpoint 만드는 방법은 [버킷 정책 가이드 2절](../s3_cross_account_bucket_policy_upload_guide.md#2-a계정-s3-gateway-endpoint-생성)에 있습니다. Endpoint 정책을 좁혔다면 B계정 버킷이 허용되어 있는지 확인합니다.

### STS Interface Endpoint 만들기

STS Interface Endpoint와 S3 Gateway Endpoint를 만드는 웹 콘솔·CLI 절차, 화면 예시, 확인 방법은 [VPC Endpoint 가이드](../vpc_endpoint_guide.md)에 있습니다. 이 구성에서 맞춰야 할 조건만 요약합니다.

| 조건                     | 설정                                                                                    | 자세한 절차                                                                     |
|--------------------------|-----------------------------------------------------------------------------------------|---------------------------------------------------------------------------------|
| VPC DNS 속성             | DNS 확인과 DNS 호스트 이름 모두 켬(기본 VPC가 아니면 DNS 호스트 이름 기본값은 꺼짐)     | [VPC Endpoint 가이드 3절](../vpc_endpoint_guide.md#3-사전-조건)                 |
| STS Interface Endpoint   | `com.amazonaws.<리전>.sts`, 프라이빗 DNS 켬, EC2가 있는 AZ의 서브넷                     | [VPC Endpoint 가이드 5절](../vpc_endpoint_guide.md#5-interface-endpoint-sts-예) |
| Endpoint 보안 그룹       | EC2 보안 그룹(또는 EC2 서브넷 CIDR)에서 오는 443 인바운드 허용                          | [VPC Endpoint 가이드 5절](../vpc_endpoint_guide.md#endpoint-보안-그룹-준비)     |
| S3 Gateway Endpoint      | EC2 서브넷의 라우트 테이블에 연결                                                       | [VPC Endpoint 가이드 4절](../vpc_endpoint_guide.md#4-s3-gateway-endpoint)       |
| EC2 보안 그룹 아웃바운드 | 기본 규칙(모든 트래픽 허용)을 지웠다면 Endpoint 보안 그룹 443과 S3 접두사 목록 443 허용 | [VPC Endpoint 가이드 6절](../vpc_endpoint_guide.md#6-보안-그룹-아웃바운드)      |

🔵 Endpoint만 만들고 EC2 보안 그룹 아웃바운드가 비어 있으면, STS 주소는 사설 IP로 풀리지만 연결은 시간 초과가 납니다. 실제 시험 결과는 [VPC Endpoint 가이드 7절](../vpc_endpoint_guide.md#단계별로-해-본-결과)에 있습니다.

### 리전 STS 주소 쓰기

private DNS를 켜면 리전 주소 `sts.<리전>.amazonaws.com`이 Endpoint의 사설 IP로 풀립니다. 그래서 CLI와 SDK가 **리전 주소**로 STS를 부르게 해야 합니다. 도구마다 기본값이 다릅니다.

| 도구                                 | 기본 동작                        | 설정                                                                                               |
|--------------------------------------|----------------------------------|----------------------------------------------------------------------------------------------------|
| AWS CLI v2                           | 리전 주소                        | 설정 불필요(`sts_regional_endpoints`를 지원하지 않음)                                              |
| AWS CLI v1                           | `legacy`(전역 주소를 쓸 수 있음) | profile에 `sts_regional_endpoints = regional` 또는 환경 변수 `AWS_STS_REGIONAL_ENDPOINTS=regional` |
| SDK for Python(Boto3)                | `regional`                       | 설정 불필요                                                                                        |
| Java 1.x, JavaScript 2.x, Go 1.x SDK | `legacy`                         | 위와 같은 설정 또는 해당 SDK의 리전 주소 옵션                                                      |

```ini
# AWS CLI v1이나 legacy 기본값 SDK를 쓰는 경우 ~/.aws/config
[profile upload-b]
role_arn = arn:aws:iam::<B계정 ID>:role/<B 업로드 Role>
credential_source = Ec2InstanceMetadata
role_session_name = upload-<호스트 이름>
region = <리전>
sts_regional_endpoints = regional
```

🟡 전역 주소 `sts.amazonaws.com`으로 보낸 요청이 Interface Endpoint를 거치는지는 공식 문서에서 확인하지 못했습니다. 공인 IP 없는 서브넷에서는 리전 주소를 쓰도록 설정해 두는 것이 안전합니다.

### 확인 명령

```bash
# A계정 EC2 안에서 실행
# 1. STS 리전 주소가 VPC 사설 IP로 풀리는지
getent hosts sts.<리전>.amazonaws.com

# 2. AssumeRole이 되는지
aws sts get-caller-identity --profile upload-b

# 3. 업로드가 되는지
aws s3 cp test.txt s3://<B계정 버킷>/<업로드 경로>/test-$(date +%s).txt --profile upload-b
```

| 결과                             | 뜻                                                                                                                                                                                                                              |
|----------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1번이 VPC 사설 대역 IP           | private DNS가 동작함                                                                                                                                                                                                            |
| 1번이 공인 IP                    | Endpoint의 private DNS가 꺼져 있거나 VPC DNS 속성이 꺼짐                                                                                                                                                                        |
| 2번이 시간 초과                  | STS로 가는 경로 없음(Endpoint 상태, EC2 보안 그룹 아웃바운드 443, Endpoint 보안 그룹 443 인바운드, NACL, private DNS, 리전 STS 주소 사용 확인). 메시지는 `Connect timeout on endpoint URL: "https://sts.<리전>.amazonaws.com/"` |
| 2번이 `AccessDenied`             | 경로는 있고 권한 문제([11. 트러블슈팅](#11-트러블슈팅))                                                                                                                                                                         |
| 3번만 시간 초과(`upload failed`) | S3 Gateway Endpoint가 EC2 서브넷 라우트 테이블에 없음, 또는 EC2 보안 그룹 아웃바운드에 S3 접두사 목록 443이 없음                                                                                                                |

### 비용과 관리 경로

- S3 Gateway Endpoint는 추가 요금이 없습니다.
- Interface Endpoint는 만들어 둔 AZ마다 시간당 요금과 처리한 GB당 요금이 붙습니다. STS 호출은 데이터가 매우 적으므로 대부분 시간당 요금입니다. 이미 NAT Gateway가 있는 서브넷이라면 STS는 NAT로 보내도 됩니다.
- 공인 IP가 없으면 SSH로 바로 접속할 수 없습니다. Session Manager를 쓰려면 `com.amazonaws.<리전>.ssm`, `ssmmessages`, `ec2messages` Interface Endpoint가 필요합니다. SSM Agent 3.3.40.0부터는 쓸 수 있으면 `ec2messages` 대신 `ssmmessages`를 씁니다.

[⬆ 목차로 돌아가기](#목차)

---

## 10. 보안 점검표

| # | 항목                                          | 확인 방법                                                   |
|---|-----------------------------------------------|-------------------------------------------------------------|
| 1 | 서버에 Access Key가 없음                      | `aws sts get-caller-identity`가 `assumed-role/...`로 나옴   |
| 2 | IMDSv2 강제                                   | `aws ec2 describe-instances`의 `MetadataOptions.HttpTokens` |
| 3 | A계정 Role에는 `sts:AssumeRole`만 있음        | `aws iam list-role-policies`, `get-role-policy`             |
| 4 | B계정 Role 신뢰 정책이 Role ARN으로 좁음      | `aws iam get-role --query Role.AssumeRolePolicyDocument`    |
| 5 | B계정 Role에 Delete 권한 없음                 | `aws iam get-role-policy`                                   |
| 6 | 버킷 Object Ownership이 `BucketOwnerEnforced` | `aws s3api get-bucket-ownership-controls`                   |
| 7 | Block Public Access 네 항목 켬                | `aws s3api get-public-access-block`                         |
| 8 | KMS 키를 B계정이 소유, 삭제 권한 제한         | `aws kms get-key-policy`                                    |
| 9 | KMS 키가 버킷과 같은 리전의 대칭 키           | `aws kms describe-key`                                      |

- 버킷 정책에 `aws:SecureTransport`가 `false`인 요청을 거부하는 문장을 두면 평문 HTTP 요청을 막습니다. 예시는 [버킷 정책 가이드 4절](../s3_cross_account_bucket_policy_upload_guide.md#4-b계정-버킷-만들기와-버킷-정책)에 있습니다.
- A계정 VPC에 S3 Gateway Endpoint를 두면 업로드가 NAT Gateway나 인터넷을 거치지 않습니다([버킷 정책 가이드 2절](../s3_cross_account_bucket_policy_upload_guide.md#2-a계정-s3-gateway-endpoint-생성)). 공인 IP 없는 서브넷의 STS 경로는 [9. 공인 IP 없는 서브넷](#9-공인-ip-없는-서브넷)을 봅니다.

[⬆ 목차로 돌아가기](#목차)

---

## 11. 트러블슈팅

| 증상                                             | 흔한 원인                                                                             | 확인 방법                                                                                                                     |
|--------------------------------------------------|---------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------|
| `AssumeRole`이 `AccessDenied`                    | A계정 Role에 `sts:AssumeRole` 권한이 없음                                             | A계정 Role 정책의 `Resource`가 B계정 Role ARN과 같은지 대조                                                                   |
| `AssumeRole`이 `AccessDenied`                    | B계정 신뢰 정책 Principal이 실제 Role과 다름                                          | `get-caller-identity`의 A계정 Role 이름과 신뢰 정책을 대조                                                                    |
| `AssumeRole`이 `AccessDenied`                    | A계정 Role을 지우고 다시 만듦                                                         | B계정 신뢰 정책을 다시 저장                                                                                                   |
| `get-caller-identity --profile`이 A계정으로 나옴 | profile 이름 오타, 다른 사용자의 `~/.aws/config`를 읽음                               | 실행 사용자와 `aws configure list --profile upload-b` 확인                                                                    |
| `PutObject`가 `AccessDenied`                     | B계정 Role 권한 정책의 경로가 업로드 키와 다름                                        | `Resource`의 `<업로드 경로>/*`와 실제 키를 대조                                                                               |
| `PutObject`가 `AccessDenied` (KMS)               | 키 정책에 B계정 Role이 없거나 `kms:Decrypt` 빠짐                                      | `aws kms get-key-policy`로 6절 문장 확인                                                                                      |
| `aws s3 sync`·`head-object`가 `AccessDenied`     | 업로드 전용 Role에 `ListBucket`·`GetObject`가 없음                                    | 5절 설명대로 필요한 권한만 더하거나 `aws s3 cp`로 바꿈                                                                        |
| 큰 파일 업로드 중 `ExpiredToken`                 | 환경 변수로 넣은 임시 자격증명이 만료됨                                               | 7절 profile 방식으로 바꿈                                                                                                     |
| 연결 시간 초과                                   | 인터넷 경로 없는 서브넷에 S3 Gateway Endpoint·STS Endpoint 없음                       | 라우트 테이블과 VPC Endpoint 목록 확인                                                                                        |
| Endpoint가 있는데도 연결 시간 초과               | EC2 보안 그룹에 아웃바운드 규칙이 없거나 Endpoint 보안 그룹·S3 접두사 목록 443이 빠짐 | `describe-security-group-rules`의 아웃바운드 확인([VPC Endpoint 가이드 6절](../vpc_endpoint_guide.md#6-보안-그룹-아웃바운드)) |
| AssumeRole만 시간 초과 (S3는 됨)                 | STS Interface Endpoint 없음, 또는 CLI v1이 전역 주소를 씀                             | [9절 확인 명령](#확인-명령)으로 DNS 확인, `sts_regional_endpoints = regional`                                                 |

[⬆ 목차로 돌아가기](#목차)

---

## 12. 확인 범위

아래 내용을 AWS 공식 문서와 대조했습니다(2026-12-14). CLI 명령은 9절의 Endpoint 경로를 빼고는 실제 계정에서 실행해 보지 않았습니다. 콘솔 화면은 화면 예시의 캡처일 기준으로 확인했습니다.

| 내용                                                                                                                                 | 확인 결과                                                                        |
|--------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| 키 정책 `Resource: "*"`, 잠금 방지 검사                                                                                              | 공식 문서 원문 확인                                                              |
| SSE-KMS 멀티파트 업로드의 `kms:GenerateDataKey`·`kms:Decrypt`                                                                        | 공식 문서 원문 확인                                                              |
| 2023-01-05 이후 새 객체 SSE-S3 기본 암호화                                                                                           | 공식 문서 원문 확인                                                              |
| CLI profile `credential_source = Ec2InstanceMetadata`, 자동 갱신                                                                     | 공식 문서 원문 확인                                                              |
| 다시 만든 Role은 신뢰 정책에서 끊김, `aws:PrincipalArn` 대안                                                                         | 공식 문서 원문 확인                                                              |
| Role 최대 세션 시간 1~12시간(기본 1시간), 변경 경로, role chaining은 최대 1시간                                                      | 공식 문서 원문 확인                                                              |
| EC2 Role 연결·교체 명령과 콘솔 경로, KMS 키 정책 편집 경로                                                                           | 공식 문서 원문 확인                                                              |
| STS Interface Endpoint 서비스 이름 `com.amazonaws.<리전>.sts`                                                                        | 공식 문서 원문 확인                                                              |
| CLI·SDK별 `sts_regional_endpoints` 기본값                                                                                            | 공식 문서 원문 확인                                                              |
| Interface Endpoint 콘솔 절차, 443 인바운드, VPC DNS 속성 조건                                                                        | 공식 문서 원문 확인                                                              |
| Session Manager용 Endpoint, Interface Endpoint 요금 구조                                                                             | 공식 문서 원문 확인                                                              |
| 전역 STS 주소가 Interface Endpoint를 거치는지                                                                                        | 미확인                                                                           |
| 인터넷 경로 없는 서브넷에서 STS Interface Endpoint·S3 Gateway Endpoint로 AssumeRole 뒤 업로드, 보안 그룹 아웃바운드가 비면 시간 초과 | 실제 계정 시험(2026-12-16, AWS CLI v2, 같은 계정 안의 두 Role로 재현)            |
| KMS 키 월 $1·삭제 예약 키 무료·요청 무료 범위·호출 계정 과금, 버킷 키 최대 99% 절감                                                  | 공식 요금표·문서 원문 확인(2026-12-15)                                           |
| S3 SSE-KMS 키는 버킷과 같은 리전, 대칭 키만, 키 ARN 권장, 기존 객체 암호화 유지                                                      | 공식 문서 원문 확인(2026-12-15)                                                  |
| 콘솔 키 생성 단계 이름과 기본값(키 삭제 허용 체크 켜짐, 관리자·사용자 미선택 때 root 문장만)                                         | 한국어 콘솔 화면 확인(2026-12-15)                                                |
| 콘솔 키 사용자가 받는 권한(`kms:Encrypt`·`kms:ReEncrypt*` 포함)                                                                      | 공식 문서 예시 정책 기준, 콘솔이 만드는 정책 원문은 대조 안 함                   |
| 자동 키 교체 요금(1·2번째 교체 각 월 $1, 이후 증가 없음)                                                                             | 공식 요금표 원문 확인(2026-12-15)                                                |
| IAM 권한 정책 `Resource`에 아직 없는 Role ARN을 적어도 저장됨                                                                        | 미확인(신뢰·키 정책과 달리 존재 확인을 하지 않는 것으로 알려짐)                  |
| Object Ownership 기본값 `BucketOwnerEnforced`                                                                                        | 공식 문서 원문 확인                                                              |
| 콘솔 메뉴 이름(영어 콘솔)                                                                                                            | 공식 문서 절차 기준, 화면 직접 확인 안 함                                        |
| 괄호 안 한국어 콘솔 이름                                                                                                             | 화면 예시가 있는 단계만 한국어 콘솔 화면으로 확인(2026-12-14·15), 나머지 미확인  |
| 새 범용 버킷 기본값(ACL 비활성화, 퍼블릭 액세스 차단 네 항목, 콘솔 버킷 키 활성화)                                                   | 공식 문서 원문과 한국어 콘솔 화면 확인(2026-12-15)                               |
| `create-bucket`의 `us-east-1` 밖 `LocationConstraint` 필요                                                                           | 공식 CLI 문서 원문 확인(2026-12-15)                                              |
| 버킷 만들기 화면의 버킷 네임스페이스 항목                                                                                            | 한국어 콘솔 화면 확인(2026-12-15), 계정 리전 네임스페이스는 다루지 않음          |
| 역할 생성 2단계의 인라인 정책 생성 선택지                                                                                            | 한국어 콘솔 화면 확인(2026-12-15). 정책을 넣은 뒤 다음 단계 진행은 확인하지 못함 |
| 인스턴스당 Role 하나, 콘솔 Role 생성 때 Instance Profile 자동 생성, EC2 신뢰 정책                                                    | 공식 문서 원문 확인(2026-12-15)                                                  |
| CLI 확인 명령의 출력 필드와 상태 값(`associated`, `applied` 등)                                                                      | 공식 AWS CLI 참조 확인(2026-12-15). 명령은 실제 계정에서 실행하지 않음           |

[⬆ 목차로 돌아가기](#목차)

---

## 13. 기타 사항

업로드 자체에는 필요 없지만, 올린 파일을 백업으로 보관하거나 정기적으로 올릴 때 더하는 운영 설정입니다.

### 버전 관리와 Object Lock

버전 관리는 기본으로 꺼져 있고, 단순 업로드에는 켤 필요가 없습니다. 올린 파일을 백업으로 오래 보관한다면 켜는 것을 검토합니다.

| 설정        | 켜면                                              | 주의                                                               |
|-------------|---------------------------------------------------|--------------------------------------------------------------------|
| 버전 관리   | 같은 키로 덮어쓰거나 지워도 이전 버전이 남음      | 이전 버전도 저장 요금이 붙음. 한 번 켜면 끌 수 없고 일시 중지만 됨 |
| Object Lock | 정한 보존 기간 동안 객체를 지우거나 덮어쓰지 못함 | 버전 관리가 켜져 있어야 함                                         |

- 웹 콘솔: **Properties**(속성) 탭 → **Bucket Versioning**(버킷 버전 관리) → **Edit**(편집) → **Enable**(활성화) → **Save changes**(변경 사항 저장)
- 버전 관리를 켰다면 Lifecycle 규칙에 이전 버전 만료(`NoncurrentVersionExpiration`)를 두어 쌓이는 이전 버전을 정리합니다.

```bash
# B계정 자격증명으로 실행
aws s3api put-bucket-versioning \
  --bucket <B계정 버킷> \
  --versioning-configuration Status=Enabled

# 확인
aws s3api get-bucket-versioning --bucket <B계정 버킷> --query Status --output text
# 기대: Enabled
```

### 정기 실행 (systemd timer)

```ini
# /etc/systemd/system/s3-backup.service
[Unit]
Description=Upload backup to account B S3

[Service]
Type=oneshot
User=backup
ExecStart=/usr/local/bin/s3-backup.sh
```

```ini
# /etc/systemd/system/s3-backup.timer
[Unit]
Description=Daily S3 backup

[Timer]
OnCalendar=*-*-* 03:00:00
RandomizedDelaySec=10m
Persistent=true

[Install]
WantedBy=timers.target
```

```bash
#!/usr/bin/env bash
# /usr/local/bin/s3-backup.sh
set -euo pipefail

SRC="/backup/db-$(date +%F).tar.zst"
DEST="s3://<B계정 버킷>/<업로드 경로>/$(hostname -s)/$(basename "$SRC")"

aws s3 cp "$SRC" "$DEST" \
  --profile upload-b \
  --checksum-algorithm CRC64NVME
```

`CRC64NVME`는 AWS CLI v2 2.23.0 이상에서 지원합니다([AWS CLI v2 CHANGELOG](https://github.com/aws/aws-cli/blob/v2/CHANGELOG.rst)). 이 버전부터는 옵션을 빼도 업로드에 CRC64NVME 체크섬이 기본으로 계산됩니다.

```bash
chmod 755 /usr/local/bin/s3-backup.sh
systemctl daemon-reload
systemctl enable --now s3-backup.timer
systemctl list-timers s3-backup.timer
```

- `User=backup`처럼 백업 전용 계정으로 실행하고(Amazon Linux처럼 `backup` 계정이 없으면 `useradd --system --create-home backup`으로 만듦), profile은 그 계정의 `~/.aws/config`에 둡니다.
- 파일 이름에 날짜를 넣어 같은 키에 덮어쓰지 않게 합니다. 업로드 Role에 삭제 권한이 없으므로 오래된 파일은 B계정 버킷의 Lifecycle 규칙으로 정리합니다(예: 일정 기간 뒤 삭제, 더 싼 스토리지 클래스로 전환).
- 서버가 많으면 각 서버에 timer를 두는 대신 SSM State Manager나 Run Command로 일정과 결과를 한곳에서 관리합니다.

### 누락 감지

백업이 멈추면 오류도 이벤트도 없습니다. "올라온 것"이 아니라 "안 올라온 것"을 알리는 장치를 둡니다.

- 업로드 스크립트가 성공할 때마다 CloudWatch 사용자 지표를 보내고, 정해진 시간 동안 값이 없으면 경보를 보내도록 "누락 데이터"를 위반으로 처리합니다. 지표를 A계정에 보내려면 A계정 인스턴스 Role에 `cloudwatch:PutMetricData`를 더해야 하며, 이때 10절 3번(`sts:AssumeRole`만 둠)과 달라집니다.
- B계정에서 버킷의 데이터 이벤트를 CloudTrail로 기록하면 누가 언제 올렸는지 Role 세션 이름으로 확인할 수 있습니다.

### 권한 회수와 교체

| 상황                           | 조치                                                                                                                                                          |
|--------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|
| A계정 서버가 침해됨            | B계정 Role 신뢰 정책에서 해당 Principal을 지움(즉시 새 AssumeRole 차단)                                                                                       |
| 이미 발급된 세션까지 끊어야 함 | B계정 Role의 **Revoke active sessions**(그 시각 이전 세션을 거부하는 정책 추가). 다시 허용한 뒤에도 EC2에 남은 옛 세션으로 실패하면 `~/.aws/cli/cache`를 지움 |
| 서버 교체                      | 새 인스턴스에 같은 인스턴스 Role을 연결(신뢰 정책 변경 불필요)                                                                                                |
| A계정 Role을 다시 만듦         | B계정 신뢰 정책을 다시 저장(Role 고유 ID가 바뀜)                                                                                                              |

### 기타 사항 점검

| # | 항목                                        | 확인 방법                                                          |
|---|---------------------------------------------|--------------------------------------------------------------------|
| 1 | 백업 용도면 버전 관리, 필요하면 Object Lock | `aws s3api get-bucket-versioning`, `get-object-lock-configuration` |
| 2 | 누락 감지 경보와 정기 복원 테스트           | CloudWatch 경보, 복원 기록                                         |

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- AWS IAM: [Create a role to give permissions to an IAM user](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-user.html) — ★★★☆☆
- AWS IAM: [Policy elements: Principal](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_principal.html) — ★★★☆☆
- AWS CLI: [Use an IAM role in the AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-role.html) — ★★★☆☆
- Amazon EC2: [IAM roles for Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-roles-for-amazon-ec2.html) — ★★★☆☆
- AWS KMS: [Key policies in AWS KMS](https://docs.aws.amazon.com/kms/latest/developerguide/key-policy-overview.html) — ★★★☆☆
- AWS KMS: [Change a key policy](https://docs.aws.amazon.com/kms/latest/developerguide/key-policy-modifying.html) — ★★★☆☆
- AWS KMS: [AWS KMS pricing](https://aws.amazon.com/kms/pricing/) — ★★★☆☆
- Amazon S3: [Using server-side encryption with AWS KMS keys (SSE-KMS)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingKMSEncryption.html) — ★★★☆☆
- Amazon S3: [Specifying server-side encryption with AWS KMS (SSE-KMS)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/specifying-kms-encryption.html) — ★★★☆☆
- AWS KMS: [Create a symmetric encryption KMS key](https://docs.aws.amazon.com/kms/latest/developerguide/create-symmetric-cmk.html) — ★★★☆☆
- Amazon S3: [Reducing the cost of SSE-KMS with Amazon S3 Bucket Keys](https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucket-key.html) — ★★★☆☆
- Amazon S3: [Uploading and copying objects using multipart upload](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpuoverview.html) — ★★★☆☆
- Amazon S3: [Controlling ownership of objects](https://docs.aws.amazon.com/AmazonS3/latest/userguide/about-object-ownership.html) — ★★★☆☆
- AWS PrivateLink: [Create an interface endpoint](https://docs.aws.amazon.com/vpc/latest/privatelink/create-interface-endpoint.html) — ★★★☆☆
- AWS PrivateLink: [AWS services that integrate with AWS PrivateLink](https://docs.aws.amazon.com/vpc/latest/privatelink/aws-services-privatelink-support.html) — ★★★☆☆
- AWS IAM: [AWS STS and interface VPC endpoints](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_sts_vpce.html) — ★★★☆☆
- AWS SDKs and Tools: [AWS STS Regionalized endpoints](https://docs.aws.amazon.com/sdkref/latest/guide/feature-sts-regionalized-endpoints.html) — ★★★☆☆
- AWS Systems Manager: [Use VPC endpoints for Systems Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/setup-create-vpc.html) — ★★★☆☆
- [S3 서버 측 암호화 개념](../s3_server_side_encryption_concepts.md) — SSE-S3·SSE-KMS·DSSE-KMS·SSE-C 비교와 선택 기준
- [AWS KMS 개념](../../../04_security/cloud/aws_key_management/aws_kms_concepts.md) — 키 종류, 키 정책, 계정 간 사용, 비용
- [STS AssumeRole 설정 가이드](../sts_assume_role.md) — STS 개념, 세션 유형, 파라미터
- [버킷 정책으로 다른 계정 S3에 업로드하는 가이드](../s3_cross_account_bucket_policy_upload_guide.md) — 버킷 정책 방식(웹·CLI)
- [S3 Object Lock](../s3_object_lock.md)
- [EC2 → S3 백업 운영 팁](../s3_backup_tips.md)

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-12-14

**마지막 업데이트**: 2026-12-22

© 2026 siasia86. Licensed under CC BY 4.0.
