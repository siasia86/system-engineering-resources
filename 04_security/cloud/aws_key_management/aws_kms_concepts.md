# AWS KMS 개념

AWS Key Management Service(KMS)의 키 종류, 키 유형, 접근 제어(키 정책·IAM 정책·grant), 봉투 암호화, 키 교체·삭제, 다중 리전 키, 계정 간 사용, CloudTrail 기록, 비용을 정리합니다. 단일 테넌트 HSM이나 외부 키 관리 시스템이 필요한 경우는 끝의 [12. KMS와 다른 키 관리 방식 선택](#12-kms와-다른-키-관리-방식-선택)에서 같은 폴더의 다른 문서로 연결합니다.

## 목차

| 섹션                                                                                                                                              |
|---------------------------------------------------------------------------------------------------------------------------------------------------|
| [1. 개요](#1-개요) / [2. 키 종류](#2-키-종류) / [3. 키 유형과 용도](#3-키-유형과-용도) / [4. 접근 제어](#4-접근-제어)                             |
| [5. 봉투 암호화](#5-봉투-암호화) / [6. 키 교체](#6-키-교체) / [7. 키 비활성화와 삭제](#7-키-비활성화와-삭제) / [8. 다중 리전 키](#8-다중-리전-키) |
| [9. 계정 간 사용](#9-계정-간-사용) / [10. CloudTrail 기록](#10-cloudtrail-기록) / [11. 비용](#11-비용)                                            |
| [12. KMS와 다른 키 관리 방식 선택](#12-kms와-다른-키-관리-방식-선택) / [13. 확인 범위](#13-확인-범위)                                             |

---

## 1. 개요

KMS는 암호 키(KMS key)를 만들고 보관하며, 그 키로 암호화·복호화·서명·HMAC 같은 작업을 API로 수행하는 관리형 서비스입니다. 키 자료는 KMS 안의 HSM에서 만들어지고 암호화되지 않은 상태로 밖에 나오지 않습니다. 사용자는 키 자료를 직접 받지 않고, 키 ID·ARN·별칭으로 키를 가리켜 KMS에 작업을 요청합니다.

### 키 식별자

| 식별자    | 예시                                                 |
|-----------|------------------------------------------------------|
| 키 ID     | `1234abcd-12ab-34cd-56ef-1234567890ab`               |
| 키 ARN    | `arn:aws:kms:<리전>:111122223333:key/<키 ID>`        |
| 별칭 이름 | `alias/ExampleAlias`                                 |
| 별칭 ARN  | `arn:aws:kms:<리전>:111122223333:alias/ExampleAlias` |

- 다중 리전 키의 키 ID는 `mrk-`로 시작합니다.
- `alias/aws/` 접두사는 AWS 관리 키용으로 예약되어 있어 직접 만들 수 없습니다.
- API마다 받는 식별자가 다릅니다. 암호 작업과 `DescribeKey`는 네 가지를 모두 받지만, 키 관리 API 다수(`GetKeyPolicy`·`PutKeyPolicy`·`EnableKey`·`EnableKeyRotation`·`ScheduleKeyDeletion`·`CancelKeyDeletion`·`CreateAlias`의 대상 키)는 키 ID나 키 ARN만 받습니다.

### 키 생성과 별칭

```bash
# 대칭 암호화 키 생성 (기본 key spec)
aws kms create-key \
  --description "example data key" \
  --key-spec SYMMETRIC_DEFAULT \
  --key-usage ENCRYPT_DECRYPT

# 별칭 연결 (대상은 키 ID 또는 키 ARN)
aws kms create-alias \
  --alias-name alias/example-app \
  --target-key-id 1234abcd-12ab-34cd-56ef-1234567890ab

# 키 정보 확인 (별칭도 받음)
aws kms describe-key --key-id alias/example-app
```

`describe-key` 응답의 `KeyManager`가 `CUSTOMER`면 고객 관리 키, `AWS`면 AWS 관리 키입니다.

[⬆ 목차로 돌아가기](#목차)

---

## 2. 키 종류

| 구분         | 위치            | 관리 주체  | 키 정책       | 교체                 | 요금                         |
|--------------|-----------------|------------|---------------|----------------------|------------------------------|
| 고객 관리 키 | 내 계정         | 사용자     | 사용자가 작성 | 선택(자동·수동)      | 월 요금 + 사용 요금          |
| AWS 관리 키  | 내 계정         | AWS 서비스 | 조회만 가능   | 매년 자동(변경 불가) | 월 요금 없음, 사용 요금 있음 |
| AWS 소유 키  | AWS 서비스 계정 | AWS 서비스 | 볼 수 없음    | 서비스가 결정        | 없음                         |

- **고객 관리 키**: 사용자가 만들고 키 정책·IAM 정책·grant, 활성화·비활성화, 교체, 태그, 별칭, 삭제 예약까지 모두 관리합니다.
- **AWS 관리 키**: AWS 서비스가 내 계정에 만든 키이며 별칭은 `aws/<서비스>` 형식입니다(예: `aws/s3`, `aws/ebs`). 해당 서비스 안에서, 같은 계정의 주체만 쓸 수 있습니다. 키 정책 변경·교체 설정·삭제는 할 수 없습니다.
- **AWS 소유 키**: AWS 서비스가 자기 계정에 두고 여러 계정에 걸쳐 쓰는 키입니다. 사용자는 정책을 보거나 사용 기록을 감사할 수 없습니다.

**원문 인용과 풀이**

> "You cannot share resources encrypted under an AWS managed key with other accounts."
> — [AWS KMS keys](https://docs.aws.amazon.com/kms/latest/developerguide/concepts.html)

`aws/s3` 같은 AWS 관리 키로 암호화한 리소스는 다른 계정과 공유할 수 없습니다. 다른 계정이 복호화해야 하는 데이터는 처음부터 고객 관리 키로 암호화합니다.

> "a legacy key type that is no longer being created for new AWS services"
> — [AWS KMS keys](https://docs.aws.amazon.com/kms/latest/developerguide/concepts.html) (일부 발췌)

같은 문서는 2021년 이후 새 서비스는 AWS 관리 키 대신 AWS 소유 키를 기본 암호화에 쓴다고 설명합니다. 기존 서비스의 `aws/<서비스>` 키는 계속 보일 수 있습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 3. 키 유형과 용도

키를 만들 때 정하는 key spec·key usage·키 자료 출처(origin)는 생성 후 바꿀 수 없습니다. 키 정책은 언제든 바꿀 수 있습니다.

| 유형        | 대표 key spec       | key usage                            | 주된 용도                    |
|-------------|---------------------|--------------------------------------|------------------------------|
| 대칭 암호화 | `SYMMETRIC_DEFAULT` | `ENCRYPT_DECRYPT`                    | AWS 서비스 암호화, 데이터 키 |
| 비대칭 RSA  | `RSA_2048` 등       | `ENCRYPT_DECRYPT` 또는 `SIGN_VERIFY` | AWS 밖 암호화, 서명          |
| 비대칭 ECC  | NIST 곡선 등        | `SIGN_VERIFY` 또는 `KEY_AGREEMENT`   | 서명, 공유 비밀 도출         |
| HMAC        | HMAC 계열           | `GENERATE_VERIFY_MAC`                | 토큰·메시지 무결성 확인      |

- `SYMMETRIC_DEFAULT`는 256비트 AES-GCM 키입니다. AWS 서비스와 연동하는 암호화에는 대칭 암호화 키만 쓸 수 있습니다.
- 비대칭 키는 공개 키를 내려받아 AWS 밖에서 쓸 수 있고, 개인 키는 KMS 밖으로 나오지 않습니다. ML-DSA·ML-KEM 같은 양자 내성 키와 중국 리전 전용 SM2 키도 있습니다.
- HMAC 키는 `GenerateMac`·`VerifyMac`만 지원하며 자동 교체와 사용자 지정 키 저장소를 지원하지 않습니다.
- 키 하나는 key usage를 하나만 가집니다. 암호화와 서명을 같은 키로 함께 하지 않습니다.
- 키 자료 출처는 `AWS_KMS`(기본), `EXTERNAL`(가져온 키 자료), `AWS_CLOUDHSM`, `EXTERNAL_KEY_STORE` 중 하나입니다.

[⬆ 목차로 돌아가기](#목차)

---

## 4. 접근 제어

KMS 키 접근은 세 가지를 함께 평가합니다.

| 수단     | 붙는 곳     | 특징                                                 |
|----------|-------------|------------------------------------------------------|
| 키 정책  | KMS 키      | 모든 KMS 키에 하나씩 있는 기본 통제 수단             |
| IAM 정책 | 사용자·Role | 키 정책이 계정에 위임을 허용할 때만 허용 효과가 있음 |
| grant    | KMS 키      | 특정 주체에 특정 작업을 임시로 허용. 거부는 못 함    |

### 기본 키 정책

API·CLI로 키를 만들 때 정책을 주지 않으면 KMS는 아래 문장 하나로 된 기본 키 정책을 붙입니다. 콘솔로 만들면 이 문장 뒤에 키 관리자·키 사용자 문장이 더해집니다.

```json
{
  "Sid": "Enable IAM User Permissions",
  "Effect": "Allow",
  "Principal": { "AWS": "arn:aws:iam::111122223333:root" },
  "Action": "kms:*",
  "Resource": "*"
}
```

`arn:aws:iam::<계정 ID>:root`는 루트 사용자 한 명이 아니라 계정 자체를 뜻합니다. 이 문장은 IAM 주체에게 직접 권한을 주지 않고, 그 계정이 IAM 정책으로 키 권한을 위임할 수 있게 합니다.

**원문 인용과 풀이**

> "The following default key policy statement is critical."
> — [Default key policy](https://docs.aws.amazon.com/kms/latest/developerguide/key-policy-default.html)

다른 AWS 리소스 정책과 달리 KMS 키 정책은 계정에 자동으로 권한을 주지 않습니다. 이 문장을 지우면 키를 관리할 주체가 사라질 수 있습니다.

> "Without this permission, IAM policies that allow access to the key are ineffective"
> — [Default key policy](https://docs.aws.amazon.com/kms/latest/developerguide/key-policy-default.html) (일부 발췌)

이 문장이 없으면 IAM 정책의 허용은 효과가 없고 거부만 효과가 있습니다. 같은 문서는 키 정책에 사용자 한 명만 두고 그 사용자를 지우면 AWS Support에 연락해야 키를 다시 관리할 수 있다고 설명합니다.

KMS는 키 생성·정책 변경 때 정책 잠금 안전 검사를 합니다. 요청한 주체가 나중에 `PutKeyPolicy`를 다시 부를 수 없게 만드는 정책은 거부합니다(`BypassPolicyLockoutSafetyCheck`로 건너뛸 수 있지만 권장하지 않음).

### 키 정책 조회와 변경

```bash
# 키 정책 조회 (키 ID 또는 키 ARN만, 별칭 불가)
aws kms get-key-policy \
  --key-id 1234abcd-12ab-34cd-56ef-1234567890ab \
  --policy-name default \
  --query Policy --output text > key-policy.json

# 키 정책 교체 (키 ID 또는 키 ARN만, 별칭 불가)
aws kms put-key-policy \
  --key-id 1234abcd-12ab-34cd-56ef-1234567890ab \
  --policy-name default \
  --policy file://key-policy.json
```

- `put-key-policy`는 정책 전체를 바꿉니다. 조회한 정책을 고친 뒤 넣고, 기본 계정 문장이 남아 있는지 먼저 확인합니다.
- `--policy-name`을 빼면 `default`로 처리됩니다. AWS RAM으로 공유한 키에는 RAM이 관리하는 `AWS_RAM` 정책이 따로 있으며 `put-key-policy`로는 바꿀 수 없습니다.

### grant

grant는 키 정책을 고치지 않고 특정 주체에 특정 작업을 허용하는 수단입니다. EBS·RDS 같은 AWS 서비스가 사용자 대신 키를 쓸 때 주로 만듭니다.

> "A grant can allow access to a KMS key, but not deny access."
> — [Grants in AWS KMS](https://docs.aws.amazon.com/kms/latest/developerguide/grants.html)

grant는 허용만 하므로 막으려면 키 정책·IAM 정책의 거부를 씁니다. grant를 만든 직후에는 전파 지연으로 권한이 바로 안 보일 수 있으며, 이때 `CreateGrant`가 돌려준 grant 토큰을 요청에 넣으면 즉시 쓸 수 있습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 5. 봉투 암호화

KMS의 `Encrypt` API는 작은 데이터만 직접 암호화합니다. 큰 데이터는 KMS가 만든 데이터 키로 애플리케이션에서 암호화하고, 데이터 키만 KMS 키로 암호화해 함께 저장합니다. 이것을 봉투 암호화(envelope encryption)라고 합니다.

> "Encrypts plaintext of up to 4,096 bytes using a KMS key."
> — [Encrypt API](https://docs.aws.amazon.com/kms/latest/APIReference/API_Encrypt.html)

대칭 키(`SYMMETRIC_DEFAULT`)로 직접 암호화할 수 있는 크기는 4,096바이트입니다. RSA 키는 key spec과 알고리즘에 따라 더 작습니다. 비밀번호나 개인 식별자 같은 작은 값에만 `Encrypt`를 쓰고, 파일·대용량 데이터는 데이터 키를 씁니다.

### 흐름

```
 [Encrypt]
  App ── GenerateDataKey(KMS key) ──> KMS
  App <── plaintext data key + encrypted data key ── KMS
  App: encrypt data with plaintext data key -> erase it from memory
  Store: ciphertext + encrypted data key

 [Decrypt]
  App ── Decrypt(encrypted data key) ──> KMS
  App <── plaintext data key ── KMS
  App: decrypt data -> erase plaintext data key from memory
```

```bash
# 256비트 데이터 키 생성 (별칭 사용 가능)
aws kms generate-data-key \
  --key-id alias/example-app \
  --key-spec AES_256
```

- 응답의 `Plaintext`는 바로 쓰고 지우며, `CiphertextBlob`은 데이터와 함께 저장합니다. CLI 출력은 둘 다 Base64입니다.
- 데이터 키 생성에는 대칭 암호화 KMS 키만 쓸 수 있습니다. `--key-spec`(`AES_128`·`AES_256`)과 `--number-of-bytes` 중 하나만 지정합니다.
- 나중에 쓸 키를 미리 만들어 두려면 암호화된 사본만 돌려주는 `generate-data-key-without-plaintext`를 씁니다.
- 직접 구현하기보다 AWS Encryption SDK 같은 클라이언트 라이브러리를 쓰는 편이 안전합니다.

> "AWS KMS does not store, manage, or track your data keys"
> — [Generate data keys](https://docs.aws.amazon.com/kms/latest/developerguide/data-keys.html) (일부 발췌)

KMS는 데이터 키를 만들고 암호화·복호화만 할 뿐 보관하지 않습니다. 암호화된 데이터 키를 잃으면 데이터도 복호화할 수 없습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 6. 키 교체

키 교체는 키 ID·ARN·정책은 그대로 두고 키 자료(key material)만 새로 만듭니다. 이전 키 자료는 남아 있어 예전 암호문도 자동으로 복호화됩니다.

| 키 종류·유형                         | 자동 교체        | 즉시(on-demand) 교체 |
|--------------------------------------|------------------|----------------------|
| 고객 관리 대칭 키(`AWS_KMS` 출처)    | 선택. 기본 365일 | 가능                 |
| 고객 관리 대칭 키(가져온 키 자료)    | 불가             | 가능                 |
| 비대칭·HMAC·사용자 지정 키 저장소 키 | 불가             | 불가(수동 교체)      |
| AWS 관리 키                          | 매년, 변경 불가  | 해당 없음            |
| AWS 소유 키                          | 서비스가 결정    | 해당 없음            |

- 자동 교체 주기(`RotationPeriodInDays`)는 90~2560일 사이로 정하며, 지정하지 않으면 365일입니다.
- 수동 교체는 새 키를 만들고 별칭을 새 키로 옮기는 방식입니다. 이전 키는 예전 암호문 복호화를 위해 남겨 둡니다.
- 다중 리전 키는 기본 키(primary)에서만 교체를 설정합니다.

```bash
# 자동 교체 켜기, 180일 주기 (키 ID 또는 키 ARN만)
aws kms enable-key-rotation \
  --key-id 1234abcd-12ab-34cd-56ef-1234567890ab \
  --rotation-period-in-days 180

# 교체 상태 확인
aws kms get-key-rotation-status \
  --key-id 1234abcd-12ab-34cd-56ef-1234567890ab
```

**원문 인용과 풀이**

> "Key rotation has no effect on the data that the KMS key protects."
> — [Rotate AWS KMS keys](https://docs.aws.amazon.com/kms/latest/developerguide/rotate-keys.html)

교체는 KMS 키 자료만 바꿉니다. 이미 만든 데이터 키를 바꾸거나 데이터를 다시 암호화하지 않으므로, 데이터 키가 유출된 경우의 대응이 되지 않습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 7. 키 비활성화와 삭제

| 동작      | 되돌리기            | 결과                                           |
|-----------|---------------------|------------------------------------------------|
| 비활성화  | `enable-key`로 즉시 | 암호 작업에 쓸 수 없음. 키 자료는 유지         |
| 삭제 예약 | 대기 기간 안에 취소 | `PendingDeletion` 상태. 암호 작업에 쓸 수 없음 |
| 삭제 완료 | 불가                | 키 자료·메타데이터·별칭 삭제. 암호문 복구 불가 |

- 삭제는 고객 관리 키만 예약할 수 있습니다. 대기 기간은 7~30일이며 기본은 30일입니다. 실제 삭제 시각은 예약보다 최대 24시간 늦을 수 있습니다.
- 삭제를 취소하면 키는 `Disabled` 상태로 돌아오므로 `enable-key`로 다시 켭니다.
- 삭제 전에 먼저 비활성화해 두고, 대기 기간 동안 사용 시도가 있는지 CloudTrail·CloudWatch 경보로 확인합니다.
- 비대칭 암호화 키는 공개 키가 AWS 밖에 퍼져 있으면 삭제 뒤에도 그 공개 키로 만든 암호문이 계속 생길 수 있어 특히 주의합니다.

```bash
# 1) 먼저 비활성화
aws kms disable-key --key-id 1234abcd-12ab-34cd-56ef-1234567890ab

# 2) 삭제 예약, 대기 기간 30일 (키 ID 또는 키 ARN만)
aws kms schedule-key-deletion \
  --key-id 1234abcd-12ab-34cd-56ef-1234567890ab \
  --pending-window-in-days 30

# 취소 (키 ID 또는 키 ARN만) 후 다시 켜기
aws kms cancel-key-deletion --key-id 1234abcd-12ab-34cd-56ef-1234567890ab
aws kms enable-key --key-id 1234abcd-12ab-34cd-56ef-1234567890ab
```

**원문 인용과 풀이**

> "Deleting an AWS KMS key is destructive and potentially dangerous."
> — [Delete an AWS KMS key](https://docs.aws.amazon.com/kms/latest/developerguide/deleting-keys.html)

삭제가 끝나면 그 키로 암호화한 데이터는 복구할 수 없습니다. 같은 문서는 예외로 다중 리전 복제본 키와, 가져온 키 자료를 쓰는 비대칭·HMAC 키를 듭니다.

> "If you are not sure, consider disabling the KMS key instead of deleting it."
> — [Delete an AWS KMS key](https://docs.aws.amazon.com/kms/latest/developerguide/deleting-keys.html)

필요 여부가 불확실하면 삭제 대신 비활성화로 둡니다. 요금표가 요금 제외로 적은 것은 삭제 예약 중인 키이며, 비활성화한 키의 요금은 [11. 비용](#11-비용)의 확인 범위를 참고합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 8. 다중 리전 키

다중 리전 키는 여러 리전에 같은 키 ID와 같은 키 자료를 가진 KMS 키 묶음입니다. 한 리전에서 암호화한 데이터를 다른 리전에서 다시 암호화하지 않고, 리전 간 KMS 호출 없이 복호화할 수 있습니다.

```
 Region A                       Region B
 ┌──────────────────────┐       ┌──────────────────────┐
 │ primary key          │ ────> │ replica key          │
 │ mrk-1234...          │ copy  │ mrk-1234... (same ID)│
 │ key policy A, alias A│       │ key policy B, alias B│
 └──────────────────────┘       └──────────────────────┘
   shared:      key ID, key material, key spec, key usage, rotation
   independent: key policy, grants, aliases, tags, enabled state
```

- 기존 단일 리전 키를 다중 리전 키로 바꿀 수 없습니다. 생성할 때 `--multi-region`으로 정합니다.
- 자동으로 다른 리전에 복제되지 않으며, 사용자가 `replicate-key`로 복제할 리전을 고릅니다. 같은 파티션 안에서만 복제됩니다.
- 사용자 지정 키 저장소에는 만들 수 없고, AWS 관리 키는 항상 단일 리전 키입니다.
- 기본 키를 지우려면 복제본을 먼저 모두 지워야 합니다.
- 대부분의 AWS 서비스는 다중 리전 키도 단일 리전 키처럼 다룹니다. 예를 들어 S3 리전 간 복제는 대상 리전 키로 데이터 키를 다시 암호화합니다.

```bash
aws kms create-key --multi-region --description "example multi-region key"

aws kms replicate-key \
  --key-id mrk-1234abcd12ab34cd56ef1234567890ab \
  --replica-region <대상 리전>
```

**원문 인용과 풀이**

> "Multi-Region keys are not global."
> — [Multi-Region keys in AWS KMS](https://docs.aws.amazon.com/kms/latest/developerguide/multi-region-keys-overview.html)

각 리전의 키는 독립된 리소스이므로 키 정책·별칭을 리전마다 따로 관리합니다. 같은 문서는 대부분의 경우 단일 리전 키가 가장 알맞고, 여러 리전에서 클라이언트 측 암호화가 필요할 때 다중 리전 키를 검토하라고 설명합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 9. 계정 간 사용

다른 계정(예: `444455556666`)이 내 계정(`111122223333`)의 키를 쓰려면 두 정책이 모두 필요합니다.

```
 Key owner account 111122223333       User account 444455556666
 ┌──────────────────────────┐        ┌──────────────────────────┐
 │ KMS key                  │        │ IAM Role                 │
 │  key policy:             │ <───── │  IAM policy:             │
 │   Principal = 4444...    │  call  │   Resource = key ARN     │
 │   Action = allowed ops   │        │   Action = allowed ops   │
 └──────────────────────────┘        └──────────────────────────┘
```

키 소유 계정의 키 정책에 추가하는 문장 예시입니다.

```json
{
  "Sid": "AllowExternalAccountUse",
  "Effect": "Allow",
  "Principal": { "AWS": "arn:aws:iam::444455556666:root" },
  "Action": ["kms:Encrypt", "kms:Decrypt", "kms:ReEncrypt*", "kms:GenerateDataKey*", "kms:DescribeKey"],
  "Resource": "*"
}
```

사용 계정 Role에 붙이는 IAM 정책 예시입니다. `Resource`에는 키 ARN을 적습니다.

```json
{
  "Sid": "UseKeyInOtherAccount",
  "Effect": "Allow",
  "Action": ["kms:Encrypt", "kms:Decrypt", "kms:ReEncrypt*", "kms:GenerateDataKey*", "kms:DescribeKey"],
  "Resource": "arn:aws:kms:<리전>:111122223333:key/<키 ID>"
}
```

- 다른 계정의 키는 키 ARN이나 별칭 ARN으로 지정합니다. 키 ID나 별칭 이름만 쓰면 내 계정의 키로 해석됩니다.
- 계정 간 허용이 효과를 내는 작업은 암호 작업, `CreateGrant`·`ListGrants`·`RetireGrant`·`RevokeGrant`, `DescribeKey`, `GetKeyRotationStatus`, `GetPublicKey`뿐입니다. 키 삭제·정책 변경은 다른 계정에 줄 수 없습니다.
- 키 정책의 `Principal`을 조건 없이 `*`로 두지 않습니다.
- AWS 관리 키(`aws/<서비스>`)는 키 정책을 바꿀 수 없어 계정 간 공유에 쓸 수 없습니다. 고객 관리 키를 씁니다.
- AWS RAM으로 고객 관리 키를 공유할 수도 있으며, 이때도 사용 계정의 IAM 정책은 필요합니다.

**원문 인용과 풀이**

> "Neither the key policy nor the IAM policy alone is sufficient"
> — [Allowing users in other accounts to use a KMS key](https://docs.aws.amazon.com/kms/latest/developerguide/key-policy-modifying-external-accounts.html) (일부 발췌)

키 정책은 누가 쓸 수 있는지의 범위를 정하고, 사용 계정의 IAM 정책은 그 범위 안에서 실제로 누가 쓰는지를 정합니다. 한쪽만 고치면 `AccessDenied`가 납니다.

[⬆ 목차로 돌아가기](#목차)

---

## 10. CloudTrail 기록

KMS는 키 관리 작업(`CreateKey`·`PutKeyPolicy` 등), 조회 작업, 암호 작업(`GenerateDataKey`·`Decrypt` 등)과 KMS가 내부에서 부르는 작업(`RotateKey`·`DeleteKey` 등)을 모두 CloudTrail에 남깁니다. 이벤트 소스는 `kms.amazonaws.com`입니다.

- 보안상 `Encrypt` 요청의 `Plaintext`, `GetKeyPolicy` 응답, 암호 작업 응답은 기록에서 빠집니다.
- 암호화 컨텍스트는 기록에 남을 수 있으므로 민감한 값을 넣지 않습니다.
- 트레일에서 KMS 이벤트 전체를 제외하는 설정이 있습니다. 특정 KMS 이벤트만 골라 빼지는 못하며, 제외한 동안의 이벤트는 나중에 복구되지 않습니다.
- AWS 소유 키의 사용 기록은 고객이 볼 수 없습니다.

> "logged in both the caller account and the KMS key owner account"
> — [Logging AWS KMS API calls with AWS CloudTrail](https://docs.aws.amazon.com/kms/latest/developerguide/logging-using-cloudtrail.html) (일부 발췌)

계정 간 KMS 작업은 호출 계정과 키 소유 계정 양쪽에 남습니다. 같은 문서에 따르면 권한 거부로 실패한 계정 간 요청은 호출 계정에만 남습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 11. 비용

| 항목                         | 요금                                                                                        |
|------------------------------|---------------------------------------------------------------------------------------------|
| 고객 관리 키 보관            | 키 1개 월 $1(시간 단위 계산)                                                                |
| 키 교체                      | 첫째·둘째 교체마다 월 $1 추가, 이후는 추가 없음                                             |
| 다중 리전 키                 | 기본 키·복제본 키 각각 월 $1                                                                |
| 삭제 예약 중인 키            | 요금 없음                                                                                   |
| AWS 관리 키·AWS 소유 키 보관 | 요금 없음                                                                                   |
| 요청                         | 월 20,000건 무료(비대칭 키 요청·`GenerateDataKeyPair` 계열 제외), 초과분은 유형·리전별 단가 |
| 계정 간 요청                 | API를 호출한 계정이 냄                                                                      |

**원문 인용과 풀이**

> "Each AWS KMS key that you create in AWS KMS costs $1/month (prorated hourly)."
> — [AWS KMS pricing](https://aws.amazon.com/kms/pricing/)

고객 관리 키는 개수만큼 월 요금이 붙고 시간 단위로 나눠 계산합니다. 요금표는 비활성화한 키를 따로 언급하지 않으므로, 요금 제외로 확인된 것은 삭제 예약 중인 키뿐입니다.

> "the first and second rotation of the key adds $1/month (prorated hourly) in cost"
> — [AWS KMS pricing](https://aws.amazon.com/kms/pricing/) (일부 발췌)

교체할 때마다 보관하는 키 자료가 늘어나므로 첫째·둘째 교체까지 요금이 늘어납니다. 교체 문서는 이 증가가 둘째 교체에서 멈춘다고 설명합니다.

> "There is no charge for customer managed KMS keys that you manage and are scheduled for deletion."
> — [AWS KMS pricing](https://aws.amazon.com/kms/pricing/)

삭제를 예약한 고객 관리 키는 대기 기간(7~30일) 동안 요금이 없습니다.

> "AWS KMS provides a free tier of 20,000 requests/month"
> — [AWS KMS pricing](https://aws.amazon.com/kms/pricing/)

`GenerateDataKeyPair`·`GenerateDataKeyPairWithoutPlaintext` 요청과 비대칭 키를 쓰는 `Sign`·`Verify`·`Encrypt`·`Decrypt`·`GetPublicKey` 요청은 무료 범위에서 빠집니다. 무료 범위를 넘는 요청 단가는 키 유형과 리전에 따라 다릅니다. 요금표의 예시 계산은 대칭 키 요청 1만 건당 $0.03, 비대칭 서명 요청 1만 건당 $0.15를 씁니다. AWS 관리 키도 사용 요금은 붙을 수 있으며, 일부 서비스는 이 요금을 대신 냅니다.

> "the AWS account that makes the API request is charged for the key use"
> — [AWS KMS pricing](https://aws.amazon.com/kms/pricing/) (일부 발췌)

다른 계정의 키를 쓰면 요청 요금은 호출한 계정이, 키 보관 요금은 키 소유 계정이 냅니다.

> "can reduce AWS KMS request costs by up to 99 percent"
> — [Reducing the cost of SSE-KMS with Amazon S3 Bucket Keys](https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucket-key.html) (일부 발췌)

S3 버킷 키를 켜면 S3가 짧게 쓰는 버킷 수준 키로 객체별 데이터 키를 만들어 KMS 요청이 줄어듭니다. 절감 폭은 요청 주체 수와 요청 패턴에 따라 달라지고, 이미 있던 객체에는 적용되지 않습니다.

- 요금 단가는 리전과 시점에 따라 바뀌므로 공식 요금표에서 확인합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 12. KMS와 다른 키 관리 방식 선택

| 요구 사항                               | 선택                     | 문서                                                                                                |
|-----------------------------------------|--------------------------|-----------------------------------------------------------------------------------------------------|
| 일반적인 데이터 암호화, AWS 서비스 연동 | KMS 표준 키 저장소       | 이 문서                                                                                             |
| 키 자료를 직접 만들고 만료·삭제를 통제  | KMS 가져온 키 자료(BYOK) | [Importing key material](https://docs.aws.amazon.com/kms/latest/developerguide/importing-keys.html) |
| 단일 테넌트 HSM에 키 자료를 두는 규제   | KMS CloudHSM 키 저장소   | [사용자 지정 키 저장소](aws_kms_custom_key_stores.md)                                               |
| 키 자료를 AWS 밖에 두는 명시적 요구     | KMS 외부 키 저장소(XKS)  | [사용자 지정 키 저장소](aws_kms_custom_key_stores.md)                                               |
| 애플리케이션이 HSM을 직접 사용          | AWS CloudHSM             | [AWS CloudHSM](aws_cloudhsm.md)                                                                     |
| 결제 업계 암호 작업                     | AWS Payment Cryptography | [AWS Payment Cryptography](aws_payment_cryptography.md)                                             |
| 사설 인증서 발급                        | AWS Private CA           | [AWS Private CA](aws_acm_private_ca.md)                                                             |

- 사용자 지정 키 저장소는 대칭 암호화 키만 지원합니다. 비대칭·HMAC 키, 자동 교체, 다중 리전 키, 가져온 키 자료는 쓸 수 없습니다.
- CloudHSM 키 저장소와 외부 키 저장소는 처리량이 낮고 지연이 크며 SLA가 없습니다. 공식 문서는 대량 S3 작업·DynamoDB·데이터 분석처럼 요청이 많은 작업에 쓰지 말라고 안내합니다.

**원문 인용과 풀이**

> "For most customers, the AWS KMS standard key store provides the optimal balance"
> — [Key stores](https://docs.aws.amazon.com/kms/latest/developerguide/key-store-overview.html) (일부 발췌)

표준 키 저장소의 HSM은 FIPS 140-3 Level 3 검증을 받았고, 같은 문서는 사용자 지정 키 저장소가 표준보다 더 안전하지는 않다고 설명합니다. 규제가 단일 테넌트 HSM이나 AWS 밖 HSM을 명시적으로 요구할 때만 검토합니다.

> "External key stores are not recommended."
> — [Key stores](https://docs.aws.amazon.com/kms/latest/developerguide/key-store-overview.html)

사용자 지정 키 저장소가 꼭 필요하면 AWS 네트워크 안에서 연결되는 CloudHSM 키 저장소를 외부 키 저장소보다 먼저 검토합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 13. 확인 범위

아래 AWS 공식 문서에서 이 문서의 인용문과 설명을 원문과 대조했습니다(마지막 대조 2026-12-15). CLI 예시는 API 참조의 파라미터와 대조했으며 실제 계정에서 실행하지 않았습니다.

| 내용                                                      | 확인 결과                                                                          |
|-----------------------------------------------------------|------------------------------------------------------------------------------------|
| 키 종류 3가지, `aws/<서비스>` 별칭, AWS 관리 키 공유 불가 | 공식 문서 원문 확인                                                                |
| key spec·key usage·origin 생성 후 변경 불가               | 공식 문서 원문 확인                                                                |
| HMAC key spec의 정확한 이름 목록                          | 미확인(key spec 참조 문서 미대조)                                                  |
| 기본 키 정책 문장과 IAM 위임, 정책 잠금 안전 검사         | 공식 문서 원문 확인                                                                |
| grant는 허용만 가능, grant 토큰                           | 공식 문서 원문 확인                                                                |
| `Encrypt` 4,096바이트, `GenerateDataKey` 파라미터         | API 참조 원문 확인                                                                 |
| 자동 교체 기본 365일, 90~2560일, 지원 키 유형             | 공식 문서·API 참조 원문 확인                                                       |
| 삭제 대기 7~30일(기본 30일), 취소 후 `Disabled`           | 공식 문서·API 참조 원문 확인                                                       |
| 키 ID·ARN만 받는 API(정책·활성화·교체·삭제·별칭 대상)     | API 참조 원문 확인                                                                 |
| 다중 리전 키 공유·독립 속성, 변환 불가                    | 공식 문서 원문 확인                                                                |
| 계정 간 사용의 두 정책, 허용 작업 목록, ARN 지정          | 공식 문서 원문 확인                                                                |
| CloudTrail 기록 범위, 양쪽 계정 기록, KMS 이벤트 제외     | 공식 문서 원문 확인                                                                |
| 키 월 $1, 교체 추가 요금, 삭제 예약 무료, 무료 요청 범위  | 공식 요금표 원문 확인                                                              |
| 다중 리전 키 각각 월 $1, 호출 계정 과금                   | 공식 요금표 원문 확인                                                              |
| 요청 단가(리전별), HMAC 요청 단가                         | 미확인(예시 계산 값만 확인)                                                        |
| 무료 요청 범위에서 제외되는 요청 유형                     | 요금표 원문 확인(2026-12-22)                                                       |
| 사용자 지정 키 저장소 요금                                | 이 문서에서 미대조([사용자 지정 키 저장소](aws_kms_custom_key_stores.md) 8절 참고) |
| 비활성화한 키의 보관 요금 부과 여부                       | 미확인(요금표에 명시 없음)                                                         |
| S3 버킷 키 최대 99% 절감                                  | 공식 문서 원문 확인                                                                |
| 키 저장소 선택 기준, 사용자 지정 키 저장소 제약           | 공식 문서 원문 확인                                                                |
| Payment Cryptography·Private CA 기능 세부                 | 이 문서 범위 밖(각 문서에서 확인)                                                  |

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- AWS KMS 키 개념: [docs.aws.amazon.com](https://docs.aws.amazon.com/kms/latest/developerguide/concepts.html) — ★★★☆☆
- KMS 키 생성: [docs.aws.amazon.com](https://docs.aws.amazon.com/kms/latest/developerguide/create-keys.html) — ★★★☆☆
- 비대칭 키: [docs.aws.amazon.com](https://docs.aws.amazon.com/kms/latest/developerguide/symmetric-asymmetric.html) — ★★★☆☆
- HMAC 키: [docs.aws.amazon.com](https://docs.aws.amazon.com/kms/latest/developerguide/hmac.html) — ★★★☆☆
- 기본 키 정책: [docs.aws.amazon.com](https://docs.aws.amazon.com/kms/latest/developerguide/key-policy-default.html) — ★★★☆☆
- grant: [docs.aws.amazon.com](https://docs.aws.amazon.com/kms/latest/developerguide/grants.html) — ★★★☆☆
- 데이터 키: [docs.aws.amazon.com](https://docs.aws.amazon.com/kms/latest/developerguide/data-keys.html) — ★★★☆☆
- 키 교체: [docs.aws.amazon.com](https://docs.aws.amazon.com/kms/latest/developerguide/rotate-keys.html) — ★★★☆☆
- 키 삭제: [docs.aws.amazon.com](https://docs.aws.amazon.com/kms/latest/developerguide/deleting-keys.html) — ★★★☆☆
- 다중 리전 키: [docs.aws.amazon.com](https://docs.aws.amazon.com/kms/latest/developerguide/multi-region-keys-overview.html) — ★★★☆☆
- 다른 계정의 키 사용: [docs.aws.amazon.com](https://docs.aws.amazon.com/kms/latest/developerguide/key-policy-modifying-external-accounts.html) — ★★★☆☆
- KMS CloudTrail 기록: [docs.aws.amazon.com](https://docs.aws.amazon.com/kms/latest/developerguide/logging-using-cloudtrail.html) — ★★★☆☆
- 키 저장소: [docs.aws.amazon.com](https://docs.aws.amazon.com/kms/latest/developerguide/key-store-overview.html) — ★★★☆☆
- KMS API 참조(Encrypt·GenerateDataKey·EnableKeyRotation·ScheduleKeyDeletion·CancelKeyDeletion 등): [docs.aws.amazon.com](https://docs.aws.amazon.com/kms/latest/APIReference/Welcome.html) — ★★★☆☆
- S3 버킷 키: [docs.aws.amazon.com](https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucket-key.html) — ★★★☆☆
- AWS KMS 요금: [aws.amazon.com](https://aws.amazon.com/kms/pricing/) — ★★★☆☆
- [AWS CloudHSM](aws_cloudhsm.md)
- [KMS 사용자 지정 키 저장소](aws_kms_custom_key_stores.md)
- [AWS Payment Cryptography](aws_payment_cryptography.md)
- [AWS Private CA](aws_acm_private_ca.md)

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
