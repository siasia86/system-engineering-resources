# S3 서버 측 암호화 개념

Amazon S3 서버 측 암호화(SSE)의 네 가지 방식인 SSE-S3·SSE-KMS·DSSE-KMS·SSE-C가 어떻게 동작하고 어떻게 다른지, 기본 암호화가 어떻게 적용되는지, 어떤 기준으로 고르는지를 개념 중심으로 정리합니다. 버킷을 만들 때의 나머지 옵션은 [S3 버킷 생성 옵션](s3_bucket_create_options.md)에, KMS 키를 만드는 단계별 절차는 [B계정: KMS 키 준비](archive/s3_cross_account_assume_role_upload_guide.md#2-b계정-kms-키-준비)에, KMS 자체의 키 종류·정책·교체는 [AWS KMS 개념](../../04_security/cloud/aws_key_management/aws_kms_concepts.md)에 있습니다.

## 목차

| 섹션                                                                                      |
|-------------------------------------------------------------------------------------------|
| [1. 개요](#1-개요) / [2. 기본 암호화](#2-기본-암호화) / [3. SSE-S3](#3-sse-s3)            |
| [4. SSE-KMS](#4-sse-kms) / [5. DSSE-KMS](#5-dsse-kms) / [6. SSE-C](#6-sse-c)              |
| [7. S3 Bucket Key](#7-s3-bucket-key) / [8. 계정 간 사용 시 주의](#8-계정-간-사용-시-주의) |
| [9. 비용](#9-비용) / [10. 방식 선택](#10-방식-선택) / [11. 확인 명령](#11-확인-명령)      |
| [12. 확인 범위](#12-확인-범위)                                                            |

---

## 1. 개요

서버 측 암호화는 S3가 객체를 디스크에 쓸 때 암호화하고, 권한이 있는 요청이 읽을 때 복호화하는 방식입니다. 인증과 권한이 맞으면 암호화된 객체와 그렇지 않은 객체를 읽는 방법은 같습니다. 암호화 대상은 객체 데이터이며 객체 메타데이터는 암호화하지 않습니다.

**원문 인용과 풀이**

> "you have four mutually exclusive options for server-side encryption"
> — [Protecting data with server-side encryption](https://docs.aws.amazon.com/AmazonS3/latest/userguide/serv-side-encryption.html) (일부 발췌)

한 객체에는 네 방식 중 하나만 적용됩니다. 방식은 누가 키를 관리하는지와 암호화를 몇 겹 적용하는지로 나뉩니다.

| 항목             | SSE-S3            | SSE-KMS                             | DSSE-KMS                | SSE-C                    |
|------------------|-------------------|-------------------------------------|-------------------------|--------------------------|
| 요청 헤더 값     | `AES256`          | `aws:kms`                           | `aws:kms:dsse`          | 고객 키 헤더 3개         |
| 키 관리          | S3                | KMS(AWS 관리 키 또는 고객 관리 키)  | KMS 키 + S3 관리 키     | 사용자(요청마다 키 전달) |
| 암호화 겹 수     | 1겹               | 1겹                                 | 2겹(각각 AES-256)       | 1겹                      |
| 키 교체          | S3가 정기 교체    | AWS 관리 키 매년, 고객 관리 키 선택 | SSE-KMS와 같음          | 사용자가 직접            |
| 키 사용 감사     | 키 단위 기록 없음 | CloudTrail KMS 이벤트               | CloudTrail KMS 이벤트   | 키 단위 기록 없음        |
| 키 권한 분리     | 없음(S3 권한만)   | 키 정책·IAM 정책                    | 키 정책·IAM 정책        | 키를 가진 사람만         |
| 버킷 기본 암호화 | 가능(기본값)      | 가능                                | 가능                    | 불가                     |
| S3 Bucket Key    | 해당 없음         | 지원                                | 미지원                  | 해당 없음                |
| 추가 비용        | 없음              | KMS 요금                            | KMS 요금 + GB당 S3 요금 | 없음                     |

- "키 사용 감사"는 KMS 키를 쓴 기록이 CloudTrail에 남는지를 뜻합니다. S3 요청 자체의 기록(CloudTrail 데이터 이벤트·서버 액세스 로그)은 암호화 방식과 별개입니다.
- 비용 세부는 [9. 비용](#9-비용), 고르는 기준은 [10. 방식 선택](#10-방식-선택)에 있습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 2. 기본 암호화

모든 범용 버킷에는 기본 암호화 설정이 있고, 따로 지정하지 않으면 SSE-S3입니다. 요청에 암호화 헤더가 없으면 버킷 기본 암호화가 적용되고, 헤더가 있으면 요청의 값이 우선합니다.

**원문 인용과 풀이**

> "Starting January 5, 2023, all new object uploads to Amazon S3 are automatically encrypted"
> — [Protecting data with server-side encryption](https://docs.aws.amazon.com/AmazonS3/latest/userguide/serv-side-encryption.html) (일부 발췌)

2023년 1월 5일부터 새로 올리는 객체는 추가 비용 없이 SSE-S3로 암호화됩니다. 기본 암호화 설정은 SSE-KMS나 DSSE-KMS 같은 다른 방식이 필요할 때 바꿉니다.

> "There is no change to the encryption of the objects that existed"
> — [Configuring default encryption](https://docs.aws.amazon.com/AmazonS3/latest/userguide/default-bucket-encryption.html) (일부 발췌)

기본 암호화를 바꿔도 이미 있는 객체는 그대로입니다. 기존 객체의 암호화 방식을 바꾸려면 객체를 다시 써야 하며, 대량이면 S3 Batch Operations의 Copy 작업으로 같은 버킷에 덮어씁니다. 한 Batch Operations 작업이 수십억 개 객체를 처리할 수 있다고 공식 문서가 설명합니다.

> "Server-side encryption with customer-provided keys (SSE-C) is not supported for default encryption."
> — [Configuring default encryption](https://docs.aws.amazon.com/AmazonS3/latest/userguide/default-bucket-encryption.html)

버킷 기본값으로 고를 수 있는 것은 SSE-S3·SSE-KMS·DSSE-KMS입니다. SSE-C는 요청마다 헤더로만 지정합니다. 버킷 암호화 설정에서 SSE-C에 대해 정하는 것은 허용 여부(`BlockedEncryptionTypes`)뿐입니다([6. SSE-C](#6-sse-c)).

| 경우                            | 적용되는 암호화                             |
|---------------------------------|---------------------------------------------|
| 요청에 암호화 헤더 없음         | 버킷 기본 암호화                            |
| 요청에 암호화 헤더 있음         | 요청의 값(기본 암호화보다 우선)             |
| 기본 암호화 변경 전에 있던 객체 | 변경 없음, 다시 써야 바뀜                   |
| `CopyObject`로 복사             | 복사 요청의 헤더 또는 대상 버킷 기본 암호화 |
| 서버 액세스 로그 대상 버킷      | SSE-S3만 사용                               |

- 서버 액세스 로그 대상 버킷이 SSE-KMS 기본 암호화를 쓰면 읽을 수 없는 키로 로그가 암호화될 수 있다고 공식 문서가 적고 있습니다.
- SSE-KMS·DSSE-KMS를 기본 암호화로 쓰면 KMS의 초당 요청 수(RPS) 할당량을 받습니다.
- `PutBucketEncryption`은 KMS 키 ID가 맞는지 검증하지 않으므로 설정 뒤 직접 확인합니다([11. 확인 명령](#11-확인-명령)).

[⬆ 목차로 돌아가기](#목차)

---

## 3. SSE-S3

S3가 키 생성·보관·교체를 모두 맡습니다. 사용자가 키를 보거나 권한을 따로 줄 수 없습니다.

```
Upload:
  plaintext object
    -> S3 creates a unique data key (DEK) for the object
    -> encrypt object with DEK (AES-256-GCM)
    -> encrypt DEK with S3 root key, store encrypted DEK
    -> discard plaintext DEK

Download:
  encrypted object
    -> S3 decrypts DEK with root key
    -> decrypt object with DEK
    -> return plaintext
```

| 계층 | 키                | 관리 주체 | 설명                                          |
|------|-------------------|-----------|-----------------------------------------------|
| 1    | 데이터 키(DEK)    | S3        | 객체마다 고유한 키, 객체를 AES-256으로 암호화 |
| 2    | 루트 키(KEK 역할) | S3        | 데이터 키를 암호화, S3가 정기적으로 교체      |

**원문 인용과 풀이**

> "it encrypts the key itself with a key that it rotates regularly"
> — [Using server-side encryption with Amazon S3 managed keys (SSE-S3)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingServerSideEncryption.html) (일부 발췌)

객체마다 고유한 키로 데이터를 암호화하고, 그 키를 다시 S3가 정기적으로 교체하는 루트 키로 암호화합니다. 이렇게 키를 키로 감싸는 구조를 봉투 암호화라고 하며, 데이터 키(DEK, Data Encryption Key)는 데이터를, 키 암호화 키(KEK, Key Encryption Key)는 데이터 키를 암호화합니다. 공식 문서는 두 번째 키를 "root key"라고 부르며 교체 주기는 밝히지 않습니다.

- 암호화 알고리즘은 256비트 AES-GCM입니다.
- 추가 요금은 없고, 기본 암호화 설정 요청에 일반 S3 요청 요금이 붙습니다.
- 버킷 정책에서 `s3:x-amz-server-side-encryption` 조건을 `AES256`으로 걸어 SSE-S3만 받도록 강제할 수 있습니다. 이 Deny 정책은 암호화 헤더 없이 로그를 넣는 서비스(예: ELB 액세스 로그)의 쓰기도 막을 수 있습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 4. SSE-KMS

AWS KMS 키로 데이터 키를 보호합니다. 키 정책으로 누가 키를 쓸 수 있는지 정하고, 키를 쓸 때마다 CloudTrail에 기록이 남고, 키를 비활성화하거나 교체할 수 있습니다.

### KMS 키 종류

| 키                    | 만드는 주체                         | 키 정책 변경 | 다른 계정과 공유 | 자동 교체        | 보관 요금 |
|-----------------------|-------------------------------------|--------------|------------------|------------------|-----------|
| AWS 관리 키(`aws/s3`) | 첫 SSE-KMS 업로드 때 S3가 자동 생성 | 불가         | 불가             | 매년(변경 불가)  | 없음      |
| 고객 관리 키          | 사용자                              | 가능         | 키 정책으로 허용 | 선택(기본 365일) | 월 $1     |

- 예전 문서의 "CMK(Customer Master Key)"는 현재 AWS 문서에서 "KMS 키"로 부르며, 사용자가 만드는 키는 "고객 관리 키(customer managed key)"입니다. SSE-KMS는 AWS 관리 키로도 동작하므로 SSE-KMS가 곧 고객 관리 키는 아닙니다.
- 키를 지정하지 않고 `aws:kms`만 요청하면 AWS 관리 키 `aws/s3`가 쓰입니다.
- 고객 관리 키의 교체 주기와 요금은 [AWS KMS 개념의 키 교체](../../04_security/cloud/aws_key_management/aws_kms_concepts.md#6-키-교체)를 따릅니다. 교체는 키 자료만 바꾸고 이미 암호화된 데이터를 다시 암호화하지 않습니다.

### 동작 흐름

```
Upload (PutObject):
  S3 --GenerateDataKey--> KMS
  KMS returns: plaintext data key + data key encrypted under KMS key
  S3 encrypts object with plaintext data key
  S3 stores encrypted data key as object metadata
  S3 removes plaintext data key from memory

Download (GetObject):
  S3 --Decrypt(encrypted data key)--> KMS
  KMS returns plaintext data key
  S3 decrypts object, removes plaintext data key from memory
```

| 계층 | 키             | 관리 주체          | 설명                                        |
|------|----------------|--------------------|---------------------------------------------|
| 1    | 데이터 키(DEK) | KMS가 생성         | 객체를 암호화, 암호화본만 객체와 함께 저장  |
| 2    | KMS 키         | KMS(정책은 사용자) | 데이터 키를 암호화·복호화, KMS API로만 사용 |

**원문 인용과 풀이**

> "Amazon S3 supports only symmetric encryption KMS keys."
> — [Using server-side encryption with AWS KMS keys (SSE-KMS)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingKMSEncryption.html)

비대칭 키나 HMAC 키는 SSE-KMS에 쓸 수 없습니다. 고객 관리 키는 대칭 암호화 키로 만듭니다.

> "the AWS KMS keys must be in the same Region as the bucket"
> — [Using server-side encryption with AWS KMS keys (SSE-KMS)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingKMSEncryption.html) (일부 발췌)

버킷과 리전이 다른 키는 쓸 수 없습니다. 다중 리전 키도 쓸 수 있지만 S3는 이를 단일 리전 키처럼 다룹니다.

### 권한 확인 지점

KMS 권한은 S3 권한과 별개입니다. S3 권한이 있어도 KMS 키 권한이 없으면 업로드·다운로드가 거부됩니다. STS AssumeRole로 받은 임시 자격증명도 같습니다.

> "you must have the kms:GenerateDataKey and kms:Decrypt permissions for the key"
> — [Using server-side encryption with AWS KMS keys (SSE-KMS)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingKMSEncryption.html) (일부 발췌)

멀티파트 업로드는 업로드인데도 `kms:Decrypt`가 함께 필요합니다. `aws s3 cp`는 큰 파일을 자동으로 멀티파트로 올리므로 업로드 전용 주체에도 두 권한을 함께 둡니다([Uploading and copying objects using multipart upload](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpuoverview.html)).

| 단계 | 확인 지점                 | 필요 권한                                         | 없을 때 결과                 |
|------|---------------------------|---------------------------------------------------|------------------------------|
| 1    | 역할 전환(다른 계정일 때) | `sts:AssumeRole`                                  | AssumeRole 실패              |
| 2    | S3 업로드                 | `s3:PutObject`                                    | S3 권한으로 거부             |
| 3    | 데이터 키 생성            | `kms:GenerateDataKey`(멀티파트는 `kms:Decrypt`도) | 업로드가 KMS 권한으로 거부   |
| 4    | S3 다운로드               | `s3:GetObject`                                    | S3 권한으로 거부             |
| 5    | 데이터 키 복호화          | `kms:Decrypt`                                     | 다운로드가 KMS 권한으로 거부 |

- 같은 계정에서는 키 정책이 계정에 권한을 위임한 경우 IAM 정책으로 KMS 권한을 줄 수 있습니다. 다른 계정의 키는 키 정책과 IAM 정책 둘 다 필요합니다([8. 계정 간 사용 시 주의](#8-계정-간-사용-시-주의)).
- SSE-KMS 객체의 `GET`·`PUT` 요청은 TLS와 서명된 자격증명(Signature Version 4 등)이 필요합니다.
- SSE-KMS 객체를 `GET`·`HEAD`할 때 암호화 요청 헤더를 보내면 `400 Bad Request`가 납니다.

### 암호화 컨텍스트

S3는 KMS 요청에 객체 ARN(Bucket Key를 켜면 버킷 ARN)을 암호화 컨텍스트로 넣습니다. CloudTrail의 `encryptionContext`에서 어느 객체·버킷에 키가 쓰였는지 볼 수 있고, 키 정책 조건에도 쓸 수 있습니다. 암호화 컨텍스트는 암호화되지 않으므로 추가 컨텍스트에 민감 정보를 넣지 않습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 5. DSSE-KMS

SSE-KMS와 비슷하지만 서로 독립된 AES-256 암호화를 두 겹 적용합니다. 다층 암호화를 요구하는 준수 기준을 맞추기 위한 방식입니다.

```
Upload:
  plaintext object
    -> layer 1: encrypt with unique data key generated by AWS KMS (AES-256)
    -> layer 2: encrypt layer-1 ciphertext with separate S3 managed key (AES-256)
    -> store dual-encrypted object
```

| 계층 | 키                | 관리 주체          | 설명                                 |
|------|-------------------|--------------------|--------------------------------------|
| 1    | 데이터 키(1겹째)  | KMS가 생성         | 객체를 AES-256으로 1차 암호화        |
| 2    | S3 관리 키(2겹째) | S3                 | 1차 암호문을 다시 AES-256으로 암호화 |
| 3    | KMS 키            | KMS(정책은 사용자) | 1겹째 데이터 키를 보호               |

**원문 인용과 풀이**

> "two independent layers of AES-256 encryption"
> — [Using dual-layer server-side encryption with AWS KMS keys (DSSE-KMS)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingDSSEncryption.html) (일부 발췌)

공식 문서는 한 겹이 뚫려도 다른 겹이 데이터를 보호한다고 설명합니다. 대신 처리량이 늘어 지연이 약간 커지고 비용이 SSE-KMS보다 높습니다.

> "S3 Bucket Keys aren't supported for DSSE-KMS."
> — [Using dual-layer server-side encryption with AWS KMS keys (DSSE-KMS)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingDSSEncryption.html)

DSSE-KMS는 Bucket Key로 KMS 요청을 줄일 수 없습니다. 요청이 많은 버킷에서는 KMS 요청 요금과 RPS 할당량을 먼저 계산합니다.

- KMS 키는 버킷과 같은 리전에 있어야 합니다. 권한 확인 지점은 SSE-KMS와 같습니다.
- 버킷 정책에서 `s3:x-amz-server-side-encryption` 조건을 `aws:kms:dsse`로 걸어 강제할 수 있습니다.
- 1겹째 데이터 키를 KMS 키로 암호화해 객체와 함께 저장한다는 점은 SSE-KMS 흐름에서 유추한 것이며, DSSE-KMS 문서에 그 문장은 없습니다([12. 확인 범위](#12-확인-범위)).

[⬆ 목차로 돌아가기](#목차)

---

## 6. SSE-C

사용자가 요청마다 256비트 키를 보내고, S3는 그 키로 암호화·복호화만 하고 키를 버립니다. 키 보관·교체·어느 객체에 어느 키를 썼는지의 대응은 모두 사용자 몫입니다.

```
Upload (HTTPS only):
  client sends object + key + key MD5
    -> S3 encrypts object with the key (AES-256)
    -> S3 stores salted HMAC of the key (not the key)
    -> S3 removes the key from memory

Download (HTTPS only):
  client sends the same key
    -> S3 checks key against stored HMAC
    -> S3 decrypts and returns object
```

| 헤더                                              | 내용                             |
|---------------------------------------------------|----------------------------------|
| `x-amz-server-side-encryption-customer-algorithm` | 알고리즘, 값은 `AES256`          |
| `x-amz-server-side-encryption-customer-key`       | base64로 인코딩한 256비트 키     |
| `x-amz-server-side-encryption-customer-key-MD5`   | 키의 MD5(base64), 전송 오류 확인 |

**원문 인용과 풀이**

> "S3 never stores the encryption key when you use SSE-C."
> — [Using server-side encryption with customer-provided keys (SSE-C)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/ServerSideEncryptionCustomerKeys.html)

S3는 키 대신 무작위 salt를 넣은 HMAC 값만 저장해 이후 요청의 키를 검증합니다. 이 값으로 키를 되살리거나 객체를 복호화할 수 없으므로 키를 잃으면 객체도 잃습니다.

> "Amazon S3 rejects any requests made over HTTP when using SSE-C."
> — [Using server-side encryption with customer-provided keys (SSE-C)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/ServerSideEncryptionCustomerKeys.html)

키가 요청 헤더에 실리므로 HTTPS가 필수입니다. 공식 문서는 실수로 HTTP로 보낸 키는 유출된 것으로 보고 폐기하라고 권합니다.

### 2026년 4월 기본 차단

> "Starting April 2026, SSE-C is disabled by default for all new general purpose buckets"
> — [Using server-side encryption with customer-provided keys (SSE-C)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/ServerSideEncryptionCustomerKeys.html) (일부 발췌)

2026년 4월 S3는 새 범용 버킷에서 SSE-C 쓰기를 기본으로 막았습니다. SSE-C 객체가 하나도 없던 계정은 기존 버킷도 막혔고, SSE-C 객체가 있던 계정은 어떤 버킷도 바뀌지 않았습니다. 막힌 버킷에 SSE-C를 지정한 `PutObject`·`CopyObject`·`PostObject`·멀티파트 업로드·복제 요청은 `403 AccessDenied`로 거부됩니다. 이미 있는 SSE-C 객체는 키 헤더를 주면 계속 읽을 수 있습니다.

| 항목         | 내용                                                                        |
|--------------|-----------------------------------------------------------------------------|
| 적용 시점    | 2026년 4월 배포 완료                                                        |
| 적용 리전    | 37개 리전(중국·GovCloud 포함). 중동(바레인)·중동(UAE)은 새 버킷 기본값 제외 |
| 새 범용 버킷 | SSE-C 차단                                                                  |
| 기존 버킷    | SSE-C 객체가 없던 계정만 차단, 있던 계정은 변경 없음                        |
| 다시 허용    | `BlockedEncryptionTypes`를 `NONE`으로 설정                                  |
| 필요 권한    | 변경 `s3:PutEncryptionConfiguration`, 조회 `s3:GetEncryptionConfiguration`  |

```bash
# SSE-C 허용 (기본 암호화 SSE-S3 유지)
aws s3api put-bucket-encryption \
  --bucket amzn-s3-demo-bucket \
  --server-side-encryption-configuration '{
    "Rules": [{
      "ApplyServerSideEncryptionByDefault": { "SSEAlgorithm": "AES256" },
      "BlockedEncryptionTypes": { "EncryptionType": ["NONE"] }
    }]
  }'

# SSE-C 차단은 같은 명령에서 "NONE" 대신 "SSE-C"
```

- 콘솔로는 SSE-C 객체를 올리거나 수정할 수 없습니다. presigned URL도 SSE-C 헤더를 함께 보내야 해서 브라우저에 붙여 넣는 방식으로는 쓸 수 없습니다.
- 디렉터리 버킷은 SSE-C를 지원하지 않습니다.
- 공식 문서는 다른 사용자·역할·AWS 서비스와 키를 나누기 어려워 대부분의 워크로드가 SSE-S3나 SSE-KMS를 쓴다고 설명합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 7. S3 Bucket Key

Bucket Key가 없으면 SSE-KMS 객체마다 KMS 데이터 키를 따로 쓰고, KMS 암호화 객체에 요청할 때마다 KMS를 호출합니다. Bucket Key를 켜면 KMS에서 받은 수명이 짧은 버킷 수준 키를 S3가 잠시 보관하며 객체별 데이터 키를 만듭니다.

```
Bucket Key OFF:
  1,000 objects -> about 1,000 KMS requests (one per object request)

Bucket Key ON:
  KMS -> short-lived bucket-level key (kept in S3 for a limited time)
  bucket-level key -> unique data key per object
  -> fewer GenerateDataKey / Decrypt requests to KMS
```

**원문 인용과 풀이**

> "can reduce AWS KMS request costs by up to 99 percent"
> — [Reducing the cost of SSE-KMS with Amazon S3 Bucket Keys](https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucket-key.html) (일부 발췌)

99%는 최대치입니다. 버킷 수준 키는 요청자마다 적어도 한 번 새로 받으므로 절감 폭은 요청자 수, 요청 패턴, 객체 나이에 따라 다릅니다. 적은 요청자가 짧은 시간에 같은 키의 객체를 많이 읽을수록 많이 줄어듭니다.

> "do not result in AWS KMS API requests or validate access"
> — [Reducing the cost of SSE-KMS with Amazon S3 Bucket Keys](https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucket-key.html) (일부 발췌)

버킷 수준 키를 재사용하는 동안의 요청은 KMS를 부르지 않고 키 정책도 다시 검사하지 않습니다. 감사·권한 설계를 바꿔야 하는 지점은 다음과 같습니다.

| 항목                | Bucket Key 끔           | Bucket Key 켬                            |
|---------------------|-------------------------|------------------------------------------|
| 암호화 컨텍스트     | 객체 ARN                | 버킷 ARN                                 |
| CloudTrail KMS 기록 | 객체 ARN, 요청마다      | 버킷 ARN, 건수 감소                      |
| 키 정책 조건        | 객체 ARN 조건 사용 가능 | 객체 ARN 조건은 동작 안 함, 버킷 ARN으로 |
| 기존 객체           | 해당 없음               | 적용 안 됨, `CopyObject`로 다시 써야 함  |

- Bucket Key는 SSE-KMS에서만 동작합니다. SSE-S3·SSE-C는 해당이 없고 DSSE-KMS는 지원하지 않습니다.
- 같은 KMS 키로 암호화한 객체끼리만 버킷 수준 키를 공유합니다. 다른 키를 지정한 객체는 그 키의 버킷 수준 키를 따로 씁니다.
- 요청의 `x-amz-server-side-encryption-bucket-key-enabled` 헤더로 객체 단위로 켜고 끌 수 있으며, 버킷 설정보다 우선합니다.

```bash
# SSE-KMS + Bucket Key를 기본 암호화로 설정 (SSE-C 차단 유지)
aws s3api put-bucket-encryption \
  --bucket amzn-s3-demo-bucket \
  --server-side-encryption-configuration '{
    "Rules": [{
      "ApplyServerSideEncryptionByDefault": {
        "SSEAlgorithm": "aws:kms",
        "KMSMasterKeyID": "arn:aws:kms:<리전>:111122223333:key/<키 ID>"
      },
      "BucketKeyEnabled": true,
      "BlockedEncryptionTypes": { "EncryptionType": ["SSE-C"] }
    }]
  }'
```

🟡 `BlockedEncryptionTypes`를 빼고 `put-bucket-encryption`을 실행할 때 기존 SSE-C 차단 상태가 유지되는지는 공식 문서에서 확인하지 못했습니다. 위처럼 원하는 값을 함께 적고, 실행 뒤 `get-bucket-encryption`으로 확인합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 8. 계정 간 사용 시 주의

다른 계정이 객체를 올리거나 읽는 구성에서는 KMS 키 선택이 성패를 가릅니다. 실제 구성 절차는 [B계정: KMS 키 준비](archive/s3_cross_account_assume_role_upload_guide.md#2-b계정-kms-키-준비)와 [버킷 정책 방식의 KMS 암호화](s3_cross_account_bucket_policy_upload_guide.md#kms-암호화)에 있습니다.

**원문 인용과 풀이**

> "Objects encrypted using SSE-KMS with AWS managed keys can't be shared cross-account."
> — [Using server-side encryption with AWS KMS keys (SSE-KMS)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingKMSEncryption.html)

AWS 관리 키 `aws/s3`는 키 정책을 바꿀 수 없어 다른 계정에 권한을 줄 수 없습니다. 올리는 주체와 읽는 주체가 같은 계정일 때만 `aws/s3`로 충분합니다. 계정 간에 공유할 데이터는 고객 관리 키로 암호화하고 키 정책에서 상대 계정을 허용합니다.

> "AWS KMS resolves the key within the requester's account."
> — [Using server-side encryption with AWS KMS keys (SSE-KMS)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingKMSEncryption.html) (일부 발췌)

키를 별칭으로 지정하면 KMS가 요청자 계정에서 별칭을 찾습니다. 버킷 소유자의 키가 아니라 요청자 계정의 키로 암호화될 수 있으므로 계정 간 작업에는 전체 키 ARN을 씁니다.

| 확인 항목     | 내용                                                                             |
|---------------|----------------------------------------------------------------------------------|
| 키 종류       | 고객 관리 키. `aws/s3`는 계정 간 공유 불가                                       |
| 키 지정 방식  | 전체 키 ARN. 별칭·키 ID는 요청자 계정 기준으로 해석될 수 있음                    |
| 키 리전       | 버킷과 같은 리전                                                                 |
| 키 유형       | 대칭 암호화 키만                                                                 |
| 키 정책       | 상대 계정(또는 그 Role)에 필요한 KMS 작업 허용                                   |
| 상대 계정 IAM | 상대 계정 주체의 IAM 정책에도 그 키 ARN에 대한 KMS 권한                          |
| 기본 키 사용  | 키를 지정하지 않으면 올리는 계정의 `aws/s3`가 쓰여 버킷 소유자가 못 읽을 수 있음 |

- 업로드 요청자는 지정한 키에 대한 암호화 권한이 있어야 한다고 공식 문서가 적고 있습니다. SSE-KMS 업로드에 실제로 필요한 작업 이름은 `kms:GenerateDataKey`입니다.
- 키 정책과 IAM 정책의 조합 원리는 [AWS KMS 개념의 계정 간 사용](../../04_security/cloud/aws_key_management/aws_kms_concepts.md#9-계정-간-사용)에 정리되어 있습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 9. 비용

| 방식     | S3 추가 요금              | KMS 요금                     |
|----------|---------------------------|------------------------------|
| SSE-S3   | 없음                      | 없음                         |
| SSE-KMS  | 없음                      | 키 보관(고객 관리 키) + 요청 |
| DSSE-KMS | 암호화·복호화 GB당 $0.003 | 키 보관(고객 관리 키) + 요청 |
| SSE-C    | 없음                      | 없음                         |

| KMS 항목          | 요금                                                  |
|-------------------|-------------------------------------------------------|
| 고객 관리 키 보관 | 키당 월 $1(시간 단위 비례)                            |
| 키 교체           | 첫 번째·두 번째 교체마다 월 $1 추가, 세 번째부터 없음 |
| AWS 관리 키 보관  | 없음(요청 요금은 있음)                                |
| 요청 무료 사용량  | 월 20,000건                                           |
| 요청 요금 예시    | 10,000건당 $0.03(요금표의 S3 예시 기준)               |

**원문 인용과 풀이**

> "you pay an additional per gigabyte encryption fee for the second layer"
> — [Amazon S3 pricing](https://aws.amazon.com/s3/pricing/) (일부 발췌)

DSSE-KMS는 KMS 요금에 더해 두 번째 겹의 암호화·복호화에 GB당 요금이 붙습니다. 조회 시 미국 동부(버지니아 북부)와 아시아 태평양(서울)의 단가는 암호화·복호화 모두 GB당 $0.003이었습니다.

> "the AWS account that makes the API request is charged for the key use"
> — [AWS KMS pricing](https://aws.amazon.com/kms/pricing/) (일부 발췌)

다른 계정의 키를 쓰는 요청은 키 소유 계정이 아니라 요청한 계정에 요청 요금이 붙습니다. 키 보관 요금은 키를 가진 계정이 냅니다.

- SSE-KMS의 요청 수는 객체 요청 수에 비례하므로 객체가 많고 자주 읽히는 버킷은 Bucket Key로 줄입니다([7. S3 Bucket Key](#7-s3-bucket-key)).
- 단가는 리전과 시점에 따라 바뀌므로 공식 요금표에서 확인합니다(조회일 2026-12-15).

[⬆ 목차로 돌아가기](#목차)

---

## 10. 방식 선택

기본값인 SSE-S3로 충분한 경우가 많습니다. 다른 방식은 키에 대한 추가 통제가 필요할 때 고릅니다.

| 필요                                              | 고를 방식             |
|---------------------------------------------------|-----------------------|
| 저장 데이터 암호화만 필요, 별도 키 관리 원치 않음 | SSE-S3                |
| 서버 액세스 로그 대상 버킷                        | SSE-S3                |
| 키 사용 기록을 CloudTrail로 감사                  | SSE-KMS               |
| S3 권한과 별개로 키 권한을 나눔                   | SSE-KMS(고객 관리 키) |
| 키를 비활성화해 데이터 접근을 한 번에 막을 수단   | SSE-KMS(고객 관리 키) |
| 다른 계정과 암호화 객체 공유                      | SSE-KMS(고객 관리 키) |
| 다층 암호화를 요구하는 준수 기준                  | DSSE-KMS              |
| 키를 AWS에 두지 않고 직접 보관해야 함             | SSE-C                 |

- SSE-KMS는 KMS 요청 요금과 RPS 할당량을 함께 고려합니다. 요청이 많으면 Bucket Key를 켭니다.
- DSSE-KMS는 Bucket Key가 없고 GB당 요금이 붙으므로 다층 암호화 요구가 분명할 때만 씁니다.
- SSE-C는 2026년 4월부터 새 버킷에서 막혀 있고, 키를 잃으면 복구할 수 없으며, AWS 관리형 서비스가 직접 복호화하지 못합니다. 키를 AWS 밖에 둬야 하는 이유가 분명할 때만 씁니다.
- 공식 문서는 KMS 보안 통제가 암호화 관련 준수 요건을 맞추는 데 "도움이 될 수 있다"고만 설명합니다. 특정 규제(금융·의료·공공)를 어느 방식이 충족하는지는 해당 규제 기준으로 따로 판단합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 11. 확인 명령

```bash
# 버킷 기본 암호화, Bucket Key, SSE-C 차단 상태 확인
aws s3api get-bucket-encryption --bucket amzn-s3-demo-bucket

# 객체별 암호화 방식 확인
aws s3api head-object \
  --bucket amzn-s3-demo-bucket \
  --key path/to/object \
  --query '{SSE:ServerSideEncryption,KeyId:SSEKMSKeyId,BucketKey:BucketKeyEnabled}'
```

| 필드                     | 값                                | 뜻                              |
|--------------------------|-----------------------------------|---------------------------------|
| `SSEAlgorithm`           | `AES256`·`aws:kms`·`aws:kms:dsse` | 버킷 기본 암호화 방식           |
| `KMSMasterKeyID`         | 키 ARN 등                         | 기본 암호화에 쓰는 KMS 키       |
| `BucketKeyEnabled`       | `true`·`false`                    | Bucket Key 사용 여부(버킷·객체) |
| `BlockedEncryptionTypes` | `SSE-C`·`NONE`                    | SSE-C 쓰기 차단 여부            |
| `ServerSideEncryption`   | `AES256`·`aws:kms`·`aws:kms:dsse` | 객체에 실제 적용된 방식         |
| `SSEKMSKeyId`            | 키 ARN                            | 객체 암호화에 쓰인 KMS 키       |

- SSE-KMS·DSSE-KMS·SSE-S3 객체를 HEAD·GET으로 조회할 때 `x-amz-server-side-encryption` 같은 암호화 요청 헤더를 넣지 않습니다. SDK나 직접 요청에서 넣으면 `400 Bad Request`가 납니다. CLI `head-object`에는 이 옵션이 없고, 응답의 `ServerSideEncryption` 필드로 방식을 확인합니다.
- SSE-C 객체는 `--sse-customer-algorithm`·`--sse-customer-key`·`--sse-customer-key-md5`를 함께 줘야 조회됩니다.
- `get-bucket-encryption`은 `s3:GetEncryptionConfiguration` 권한이 필요합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 12. 확인 범위

아래 내용을 AWS 공식 문서·요금표와 대조했습니다(2026-12-15). 명령은 실제 계정에서 실행해 보지 않았습니다.

| 내용                                                     | 확인 결과                                      |
|----------------------------------------------------------|------------------------------------------------|
| 네 방식 상호 배타, 메타데이터 미암호화                   | 공식 문서 원문 확인                            |
| 2023-01-05 기본 SSE-S3, 기존 객체 불변, Batch Operations | 공식 문서 원문 확인                            |
| 요청 헤더가 기본 암호화보다 우선, SSE-C 기본값 불가      | 공식 문서 원문 확인                            |
| SSE-S3 객체별 고유 키, 루트 키 정기 교체, AES-GCM        | 공식 문서 원문 확인                            |
| SSE-S3 루트 키 교체 주기                                 | 미확인(공식 문서에 주기 없음)                  |
| SSE-KMS 흐름, 대칭 키만, 같은 리전, 멀티파트 권한        | 공식 문서 원문 확인                            |
| AWS 관리 키 매년 교체, 고객 관리 키 선택 교체            | KMS 공식 문서 원문 확인                        |
| `aws/s3` 계정 간 공유 불가, 전체 키 ARN 권장             | 공식 문서 원문 확인                            |
| DSSE-KMS 두 겹 구조, Bucket Key 미지원                   | 공식 문서 원문 확인                            |
| DSSE-KMS 1겹째 데이터 키 저장 위치                       | 미확인(SSE-KMS 흐름에서 유추)                  |
| SSE-C 키 미저장·HMAC·HTTPS 필수·헤더 3개                 | 공식 문서 원문 확인                            |
| SSE-C 2026년 4월 기본 차단, 37개 리전, 바레인·UAE 제외   | 공식 문서·FAQ 원문 확인                        |
| `BlockedEncryptionTypes` 생략 시 기존 차단 유지 여부     | 미확인                                         |
| Bucket Key 최대 99%, 요청자별 키, 키 정책 재검사 없음    | 공식 문서 원문 확인                            |
| Bucket Key 켠 상태에서 키 비활성화가 반영되는 시점       | 미확인(버킷 수준 키 보관 시간 미공개)          |
| KMS 키 월 $1, 무료 20,000건, 요청자 계정 과금, 교체 요금 | KMS 요금표 원문 확인                           |
| KMS 요청 단가 10,000건당 $0.03                           | 요금표 S3 예시 확인, 리전별 단가 미확인        |
| DSSE-KMS GB당 $0.003                                     | S3 요금표 단가 데이터 확인(버지니아 북부·서울) |
| `head-object`·`get-bucket-encryption` 출력 필드          | AWS CLI 참조 문서 확인                         |
| 특정 규제 충족 여부(금융·의료·공공·국방)                 | 미확인(공식 문서에 근거 없음, 본문에서 뺌)     |

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- Amazon S3: [Protecting data with server-side encryption](https://docs.aws.amazon.com/AmazonS3/latest/userguide/serv-side-encryption.html) — ★★★☆☆
- Amazon S3: [Using server-side encryption with Amazon S3 managed keys (SSE-S3)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingServerSideEncryption.html) — ★★★☆☆
- Amazon S3: [Using server-side encryption with AWS KMS keys (SSE-KMS)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingKMSEncryption.html) — ★★★☆☆
- Amazon S3: [Specifying server-side encryption with AWS KMS (SSE-KMS)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/specifying-kms-encryption.html) — ★★★☆☆
- Amazon S3: [Using dual-layer server-side encryption with AWS KMS keys (DSSE-KMS)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingDSSEncryption.html) — ★★★☆☆
- Amazon S3: [Using server-side encryption with customer-provided keys (SSE-C)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/ServerSideEncryptionCustomerKeys.html) — ★★★☆☆
- Amazon S3: [Specifying server-side encryption with customer-provided keys (SSE-C)](https://docs.aws.amazon.com/AmazonS3/latest/userguide/specifying-s3-c-encryption.html) — ★★★☆☆
- Amazon S3: [Blocking or unblocking SSE-C for a general purpose bucket](https://docs.aws.amazon.com/AmazonS3/latest/userguide/blocking-unblocking-s3-c-encryption-gpb.html) — ★★★☆☆
- Amazon S3: [Default SSE-C setting for new buckets FAQ](https://docs.aws.amazon.com/AmazonS3/latest/userguide/default-s3-c-encryption-setting-faq.html) — ★★★☆☆
- Amazon S3: [Configuring default encryption](https://docs.aws.amazon.com/AmazonS3/latest/userguide/default-bucket-encryption.html) — ★★★☆☆
- Amazon S3: [Reducing the cost of SSE-KMS with Amazon S3 Bucket Keys](https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucket-key.html) — ★★★☆☆
- Amazon S3: [Amazon S3 pricing](https://aws.amazon.com/s3/pricing/) — ★★★☆☆
- AWS KMS: [Rotate AWS KMS keys](https://docs.aws.amazon.com/kms/latest/developerguide/rotate-keys.html) — ★★★☆☆
- AWS KMS: [AWS KMS pricing](https://aws.amazon.com/kms/pricing/) — ★★★☆☆
- AWS CLI: [head-object](https://docs.aws.amazon.com/cli/latest/reference/s3api/head-object.html) — ★★★☆☆
- AWS CLI: [get-bucket-encryption](https://docs.aws.amazon.com/cli/latest/reference/s3api/get-bucket-encryption.html) — ★★★☆☆
- [S3 버킷 생성 옵션](s3_bucket_create_options.md) — 버킷 생성 시 나머지 설정
- [STS AssumeRole로 다른 계정 S3에 업로드하는 가이드](archive/s3_cross_account_assume_role_upload_guide.md) — KMS 키 준비와 키 정책 절차
- [버킷 정책으로 다른 계정 S3에 업로드하는 가이드](s3_cross_account_bucket_policy_upload_guide.md) — 버킷 정책 방식의 KMS 암호화
- [AWS KMS 개념](../../04_security/cloud/aws_key_management/aws_kms_concepts.md) — 키 종류·정책·교체·계정 간 사용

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
