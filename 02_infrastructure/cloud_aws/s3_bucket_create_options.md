# S3 버킷 생성 옵션 비교

S3 버킷 생성 시 선택하는 주요 옵션을 Web Console 기준으로 정리합니다.
각 옵션의 차이와 선택 기준을 비교합니다.

## 목차

| 섹션                                                                                               |
|----------------------------------------------------------------------------------------------------|
| [1. 버킷 유형](#1-버킷-유형) / [2. AWS 리전](#2-aws-리전) / [3. 버킷 이름](#3-버킷-이름)           |
| [4. 객체 소유권](#4-객체-소유권) / [5. 퍼블릭 액세스 차단](#5-퍼블릭-액세스-차단)                  |
| [6. 버전 관리](#6-버전-관리) / [7. 태그](#7-태그) / [8. 기본 암호화](#8-기본-암호화)               |
| [9. 고급 설정 — Object Lock](#9-고급-설정--object-lock) / [10. 선택 기준 요약](#10-선택-기준-요약) |

---

## 1. 버킷 유형

### 범용 vs 디렉터리

| 항목            | 범용 (General Purpose)             | 디렉터리 (Directory)                  |
|-----------------|------------------------------------|---------------------------------------|
| 스토리지 클래스 | S3 Standard, IA, Glacier 등 전체   | S3 Express One Zone 전용              |
| 가용 영역       | 리전 내 다중 AZ                    | 단일 AZ                               |
| 지연 시간       | 일반 (수십 ms)                     | 한 자릿수 ms (10배 빠름)              |
| 내구성          | 99.999999999% (11 nine)            | 수치 미기재 (단일 AZ 안에만 저장)     |
| 가격            | 낮음                               | 높음 (성능 프리미엄)                  |
| Object Lock     | ✅ 지원                            | ❌ 미지원                             |
| Lifecycle       | ✅ 지원                            | 🟡 만료만 지원 (전환 미지원)          |
| S3 Replication  | ✅ 지원                            | ❌ 미지원                             |
| 버전 관리       | ✅ 지원                            | ❌ 미지원                             |
| 용도            | 일반 백업, 로그, 정적 웹, 아카이브 | ML 학습 데이터, 고빈도 트랜잭션, 캐시 |

🟡 디렉터리 버킷(S3 Express One Zone)은 단일 AZ 안의 여러 장치에 중복 저장하지만 AZ 간에는 중복 저장하지 않으며, 가용성은 단일 AZ 기준 99.95%로 설계되었습니다([High performance workloads](https://docs.aws.amazon.com/AmazonS3/latest/userguide/directory-bucket-high-performance.html)). 단일 AZ 장애 시 데이터 손실 위험이 있습니다. 중요 데이터에는 범용 버킷을 사용합니다.

---

## 2. AWS 리전

### 선택 기준

| 기준              | 설명                                                          |
|-------------------|---------------------------------------------------------------|
| 지연 시간         | 클라이언트(EC2, 사용자)와 가장 가까운 리전 선택               |
| 규제 준수         | 데이터 국외 반출 금지 규정 시 국내 리전 (ap-northeast-2) 필수 |
| 리전 간 전송 비용 | 같은 리전 AWS 서비스와 S3 간 전송 무료, 리전 간 전송은 유료   |
| DR 구성           | 메인 리전과 다른 리전에 복제 버킷 구성                        |

```bash
# 서울 리전 버킷 생성 예시 (계정 리전 네임스페이스, 3절 참고)
aws s3api create-bucket \
  --bucket my-bucket-123456789012-ap-northeast-2-an \
  --bucket-namespace account-regional \
  --region ap-northeast-2 \
  --create-bucket-configuration LocationConstraint=ap-northeast-2
```

🟡 `us-east-1`은 `--create-bucket-configuration` 옵션을 지정하면 오류가 발생합니다. us-east-1은 해당 옵션을 생략해야 합니다.

---

## 3. 버킷 이름

### 글로벌 네임스페이스 vs 계정-리전 네임스페이스

| 항목                | 글로벌 네임스페이스 (기본)                       | 계정 리전 네임스페이스 (권장)     |
|---------------------|--------------------------------------------------|-----------------------------------|
| 이름 충돌           | 🟡 타 계정과 충돌 가능                           | ✅ 계정·리전 접미사로 구분        |
| 버킷 소유 계정 식별 | 🟡 이름에 계정ID를 넣어도 표시일 뿐 보장 없음    | ✅ 접미사의 계정만 생성 가능      |
| Terraform 재사용    | 🟡 하드코딩 필요                                 | ✅ 변수 조합으로 자동 생성        |
| 버킷 이름 선점      | ❌ 다른 계정이 먼저 만들거나 삭제 후 재생성 가능 | ✅ 다른 계정의 생성 요청은 거부됨 |
| 멀티 리전 운영      | 🟡 이름 충돌 위험                                | ✅ 리전별 구분 명확               |

계정 리전 네임스페이스는 이름에 계정ID와 리전을 넣는 것만으로 적용되지 않습니다. 이름이 `{접두사}-{계정ID}-{리전}-an` 형식이어야 하고, `CreateBucket` 요청에 `x-amz-bucket-namespace: account-regional` 헤더(CLI는 `--bucket-namespace account-regional`)를 함께 지정해야 합니다. 이 헤더 없이 만든 버킷은 기본값인 글로벌 네임스페이스에 속하므로, 이름에 계정ID가 들어 있어도 다른 계정이 그 이름을 먼저 만들 수 있습니다([Namespaces for general purpose buckets](https://docs.aws.amazon.com/AmazonS3/latest/userguide/gpbucketnamespaces.html)).

- 접미사(`-{계정ID}-{리전}-an`)도 63자 제한에 포함됩니다.
- 콘솔은 접미사를 자동으로 붙이고, API·CLI는 접미사까지 포함한 전체 이름을 지정합니다.
- 디렉터리 버킷은 지원하지 않습니다(`aws s3api create-bucket help`의 `--bucket-namespace` 설명).
- 중동(바레인)·중동(UAE) 리전은 지원하지 않습니다.
- `s3:x-amz-bucket-namespace` 조건 키로 계정 리전 네임스페이스 생성만 허용하도록 IAM 정책·SCP·RCP에서 강제할 수 있습니다.

> 버킷 이름 선점(bucket name squatting): 다른 계정이 예측 가능한 이름의 버킷을 먼저 만들거나,
> 삭제된 버킷 이름으로 다시 만들어 원래 버킷으로 가야 할 요청을 받는 문제입니다.
> 글로벌 네임스페이스에서는 이름에 계정ID를 넣어도 막을 수 없으며, AWS도 버킷 이름 규칙을
> 가용성·보안 검증 수단으로 쓰지 말라고 안내합니다.

실제 방어 수단은 다음과 같습니다.

- 계정 리전 네임스페이스로 생성: 다른 계정이 같은 접미사로 버킷을 만드는 요청은 거부됩니다.
- 요청에 `--expected-bucket-owner {계정ID}` 지정(버킷 소유자 조건): 버킷 소유 계정이 다르면 `Access Denied`로 실패합니다. `CreateBucket`·`ListBuckets`에는 적용되지 않습니다([Verifying bucket ownership with bucket owner condition](https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucket-owner-condition.html)).
- IAM 정책에 `aws:ResourceAccount` 조건: 요청 대상 리소스의 소유 계정을 비교해 지정한 계정 소유 리소스만 허용하거나 나머지를 거부합니다([AWS global condition context keys](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html#condition-keys-resourceaccount)).

```
권장 네이밍 패턴 (계정 리전 네임스페이스):
  {목적}-{계정ID}-{리전}-an

예시:
  game-resource-db-123456789012-ap-northeast-2-an
  backup-logs-123456789012-ap-northeast-2-an
```

```bash
# AWS CLI 예시
aws s3api create-bucket \
  --bucket backup-logs-123456789012-ap-northeast-2-an \
  --bucket-namespace account-regional \
  --region ap-northeast-2 \
  --create-bucket-configuration LocationConstraint=ap-northeast-2
```

```bash
# Terraform 예시 (이름 조합만)
bucket = "${var.purpose}-${data.aws_caller_identity.current.account_id}-${var.region}-an"
```

🟡 Terraform aws provider가 버킷 네임스페이스 지정을 지원하는지는 확인하지 못했습니다. 이름만 위처럼 만들고 네임스페이스를 지정하지 않으면 계정 리전 네임스페이스가 적용되지 않으므로, 사용하는 provider 버전 문서에서 해당 인수를 확인한 뒤 씁니다. CloudFormation은 `BucketNamespace: "account-regional"` 속성을 지원합니다.

### 이름 규칙 제약

| 규칙              | 내용                                           |
|-------------------|------------------------------------------------|
| 길이              | 3~63자                                         |
| 허용 문자         | 소문자, 숫자, 하이픈(`-`), 마침표(`.`, 비권장) |
| 시작/끝 문자      | 소문자 또는 숫자만 가능                        |
| IP 주소 형식 금지 | `192.168.1.1` 형태 불가                        |
| 전역 유일성       | 전 세계 모든 AWS 계정에서 중복 불가            |

---

## 4. 객체 소유권

### ACL 비활성화 vs 활성화

| 항목                 | ACL 비활성화 (권장)             | ACL 활성화                     |
|----------------------|---------------------------------|--------------------------------|
| 소유권               | 버킷 소유자가 모든 객체 소유    | 업로드한 계정이 객체 소유      |
| 접근 제어 방식       | IAM Policy + 버킷 Policy만 사용 | ACL + Policy 혼용 가능         |
| Cross-account 업로드 | 버킷 Policy로 제어              | ACL로 개별 객체 권한 부여 가능 |
| 복잡도               | 낮음 (단순)                     | 높음 (ACL + Policy 혼재)       |
| AWS 권장             | ✅ 권장                         | 🟡 레거시 방식                 |

🟡 2023년 이후 생성 버킷은 ACL 비활성화가 기본값입니다. 특별한 이유가 없으면 비활성화를 유지합니다.

---

## 5. 퍼블릭 액세스 차단

### 4가지 설정 항목

| 설정 항목                                    | 설명                                 | 권장  |
|----------------------------------------------|--------------------------------------|-------|
| 새 ACL을 통한 퍼블릭 액세스 차단             | 새로 추가되는 ACL로 퍼블릭 허용 차단 | ✅ ON |
| 임의의 ACL을 통한 퍼블릭 액세스 차단         | 기존 ACL의 퍼블릭 허용도 무시        | ✅ ON |
| 새 퍼블릭 버킷/액세스 포인트 Policy 차단     | 새 버킷 Policy로 퍼블릭 허용 차단    | ✅ ON |
| 임의의 퍼블릭 버킷/액세스 포인트 Policy 차단 | 기존 Policy의 퍼블릭 허용도 차단     | ✅ ON |

| 용도                 | 퍼블릭 액세스 차단 설정                   |
|----------------------|-------------------------------------------|
| 내부 백업, 로그, DB  | 전체 ON (기본값 유지)                     |
| 정적 웹사이트 호스팅 | 전체 OFF (CloudFront 병행 권장)           |
| CloudFront Origin    | 전체 ON + OAC(Origin Access Control) 사용 |

🟡 정적 웹사이트 목적이라도 퍼블릭 액세스를 직접 여는 것보다 CloudFront + OAC 조합을 권장합니다.

---

## 6. 버전 관리

### 비활성화 vs 활성화

| 항목                     | 비활성화                   | 활성화                            |
|--------------------------|----------------------------|-----------------------------------|
| 동일 key 재업로드        | 기존 파일 교체 (복구 불가) | 새 버전 추가 (이전 버전 보존)     |
| 삭제 동작                | 즉시 삭제                  | Delete Marker 생성 (복구 가능)    |
| 스토리지 비용            | 낮음                       | 🟡 버전 누적 시 증가              |
| Object Lock 사용         | ❌ 불가                    | ✅ 전제 조건                      |
| 롤백 가능 여부           | ❌ 불가                    | ✅ 가능                           |
| Lifecycle 이전 버전 삭제 | 해당 없음                  | 별도 규칙 필요 (없으면 영구 누적) |

```bash
# 버전 관리 활성화
aws s3api put-bucket-versioning \
  --bucket my-bucket \
  --versioning-configuration Status=Enabled

# 버전 목록 확인
aws s3api list-object-versions \
  --bucket my-bucket \
  --prefix resource/A.db \
  --query 'Versions[].[VersionId,LastModified,IsLatest]' \
  --output table
```

🟡 버전 관리를 한번 활성화하면 비활성화가 불가합니다. Suspended(중단) 상태로만 전환됩니다. Suspended 전환 후에도 기존 버전은 삭제되지 않습니다.

---

## 7. 태그

### 권장 태그 구성

| 키            | 값 예시               | 용도                         |
|---------------|-----------------------|------------------------------|
| `Name`        | `game-resource-db`    | 리소스 식별                  |
| `Environment` | `prod` / `dev`        | 환경 구분                    |
| `Project`     | `game-backend`        | 프로젝트 분류                |
| `Owner`       | `infra-team`          | 담당팀                       |
| `CostCenter`  | `cc-1234`             | 비용 배분                    |
| `DataClass`   | `internal` / `public` | 데이터 분류 (보안 정책 적용) |

버킷 태그는 비용 배분(Cost Allocation Tags)과 IAM Policy 조건(ABAC)에 활용됩니다. S3 Lifecycle 규칙의 필터는 버킷 태그가 아니라 객체 태그(와 prefix)를 기준으로 합니다([Tagging your objects](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-tagging.html)).

---

## 8. 기본 암호화

S3 서버 측 암호화(SSE)는 저장 데이터의 **기밀성**을 보장합니다. 암호화 키를 누가 관리하느냐에 따라 3가지 방식으로 나뉩니다. 2023년 1월 5일부터 새로 올리는 객체는 따로 설정하지 않아도 SSE-S3로 암호화되므로, 이 설정은 SSE-KMS 같은 다른 방식이 필요할 때 바꿉니다.

### SSE 방식 비교

| 항목         | SSE-S3        | SSE-KMS (권장)                       | DSSE-KMS                   |
|--------------|---------------|--------------------------------------|----------------------------|
| 키 관리      | AWS 자동 관리 | KMS CMK (사용자 제어)                | KMS CMK (이중 암호화)      |
| 키 교체      | 자동          | 수동 또는 자동 (설정 가능)           | 수동 또는 자동             |
| 접근 감사    | ❌ 불가       | ✅ CloudTrail KMS API 로깅           | ✅ CloudTrail KMS API 로깅 |
| 키 권한 제어 | ❌ 불가       | ✅ KMS Key Policy로 세분화           | ✅ KMS Key Policy로 세분화 |
| 추가 비용    | 없음          | 🟡 KMS API 호출 비용 발생            | 🟡 SSE-KMS보다 높음        |
| 규제 준수    | 일반          | 금융, 의료, 공공 기관 요건 충족 가능 | 상위 규제 요건             |
| Bucket Key   | 해당 없음     | ✅ 활성화 권장 (비용 절감)           | ❌ 미지원                  |

### 8.1 SSE-S3 — AWS 자동 관리

AWS가 키 생성·관리·교체를 모두 자동으로 처리합니다. 사용자가 키를 제어할 수 없습니다.

```
업로드 흐름:
  평문 객체
    → S3가 DEK 자동 생성 (AES-256)
    → DEK로 객체 암호화
    → DEK를 KEK로 암호화하여 함께 저장
    → 평문 DEK 폐기

다운로드 흐름:
  암호화된 객체
    → S3가 KEK로 DEK 복호화
    → DEK로 객체 복호화
    → 평문 반환
```

| 계층 | 키 이름                   | 관리 주체   | 설명                           |
|------|---------------------------|-------------|--------------------------------|
| 1    | DEK (Data Encryption Key) | AWS S3 자동 | 객체 1개당 1개 생성, AES-256   |
| 2    | KEK (Key Encryption Key)  | AWS S3 자동 | DEK를 암호화, 주기적 자동 교체 |

> DEK(Data Encryption Key): 실제 데이터를 암호화하는 키입니다.
> KEK(Key Encryption Key): DEK 자체를 암호화하는 키입니다. 키를 암호화하는 키 계층 구조로 객체와 함께 저장되는 것은 암호화된 DEK뿐이며 평문 DEK는 남기지 않습니다.

**적합한 경우**: 정적 웹사이트, 공개 데이터, 규제 요건 없는 일반 스토리지

### 8.2 SSE-KMS — 사용자 키 제어

AWS KMS(Key Management Service)의 CMK를 사용합니다. 키 접근 권한을 IAM/KMS Key Policy로 세분화하고 CloudTrail로 모든 키 사용을 감사할 수 있습니다.

```
업로드 흐름:
  평문 객체
    → S3가 KMS에 GenerateDataKey 요청
    → KMS가 DEK(평문) + DEK(CMK로 암호화) 반환
    → DEK(평문)으로 객체 암호화
    → DEK(암호화본)을 객체 메타데이터에 저장
    → DEK(평문) 폐기

다운로드 흐름:
  암호화된 객체
    → S3가 KMS에 Decrypt 요청 (DEK 암호화본 전달)
    → KMS가 CMK로 DEK 복호화 후 반환
    → DEK로 객체 복호화
    → 평문 반환
```

| 계층 | 키 이름                   | 관리 주체   | 설명                            |
|------|---------------------------|-------------|---------------------------------|
| 1    | DEK (Data Encryption Key) | KMS 생성    | 객체 1개당 1개, KMS가 생성·반환 |
| 2    | CMK (Customer Master Key) | 사용자 제어 | DEK를 암호화, KMS에 저장        |

> CMK(Customer Master Key): KMS에 저장되는 최상위 키입니다. CMK 자체는 KMS 밖으로 나오지 않으며, 모든 암호화/복호화 요청은 KMS API를 통해 처리됩니다.

**STS와의 연동**: STS로 발급된 임시 자격증명이 SSE-KMS 버킷에 접근하려면 S3 권한 외에 KMS Key Policy에서 `kms:GenerateDataKey`(업로드)와 `kms:Decrypt`(다운로드)를 별도로 허용해야 합니다. 멀티파트 업로드는 업로드인데도 `kms:Decrypt`가 함께 필요하며, `aws s3 cp`는 큰 파일을 자동으로 멀티파트로 올리므로 업로드 전용 주체에도 두 권한을 함께 둡니다([Uploading and copying objects using multipart upload](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpuoverview.html)).

| 단계 | 체크포인트          | 필요 권한                                      | 없을 때 결과       |
|------|---------------------|------------------------------------------------|--------------------|
| 1    | STS AssumeRole      | sts:AssumeRole                                 | AssumeRole 실패    |
| 2    | S3 PutObject        | s3:PutObject                                   | AccessDenied (S3)  |
| 3    | KMS GenerateDataKey | kms:GenerateDataKey (멀티파트는 + kms:Decrypt) | AccessDenied (KMS) |
| 4    | S3 GetObject        | s3:GetObject + kms:Decrypt                     | AccessDenied (KMS) |

**적합한 경우**: 내부 백업, DB 스냅샷, 감사 로그, 규제 환경

### 8.3 DSSE-KMS — 이중 암호화

SSE-KMS의 암호화를 2단계로 적용합니다. 단일 암호화 레이어 손상 시에도 데이터가 보호됩니다. 미국 DoD(국방부) 등 최상위 규제 요건을 충족하기 위해 설계되었습니다.

```
upload flow:
  plaintext object
    → KMS generates DEK → layer 1: encrypt object with AES-256 (DEK)
    → layer 2: encrypt layer-1 ciphertext with AES-256 (S3 managed key)
    → store DEK encrypted by CMK in object metadata
```

평문 객체는 KMS가 만든 DEK로 1차 암호화되고, 그 암호문이 S3가 관리하는 별도 AES-256 키로 다시 암호화됩니다. CMK로 암호화한 DEK는 메타데이터에 저장됩니다(AWS 공식 문서의 DSSE-KMS 설명과 같음).

| 계층 | 키 이름          | 관리 주체   | 설명                                 |
|------|------------------|-------------|--------------------------------------|
| 1    | DEK (1차 암호화) | KMS 생성    | 객체를 AES-256으로 1차 암호화        |
| 2    | S3 관리 키 (2차) | AWS S3      | 1차 암호문을 다시 AES-256으로 암호화 |
| 3    | CMK              | 사용자 제어 | DEK를 암호화, KMS에 저장             |

**적합한 경우**: 공공기관, 금융 규제 최상위 등급, DoD 요건

### 8.4 Bucket Key

SSE-KMS 사용 시 객체 업로드마다 KMS API를 호출합니다. 대량 업로드 환경에서는 KMS API 비용이 급증합니다. Bucket Key는 버킷 레벨 데이터 키를 S3에 캐싱하여 KMS 직접 호출 횟수를 줄입니다.

```
Bucket Key OFF:
  객체 100개 업로드 → KMS API 100회 호출 → 비용 100배

Bucket Key ON:
  버킷 키 1개 캐싱 → 객체 100개 암호화 → KMS API 소수 호출
  → KMS API 호출 비용 최대 99% 절감
```

🟡 Bucket Key는 SSE-KMS에서만 동작합니다. SSE-S3는 해당 없고 DSSE-KMS는 지원하지 않습니다.

```bash
# SSE-KMS + Bucket Key 활성화
aws s3api put-bucket-encryption \
  --bucket my-bucket \
  --server-side-encryption-configuration '{
    "Rules": [{
      "ApplyServerSideEncryptionByDefault": {
        "SSEAlgorithm": "aws:kms",
        "KMSMasterKeyID": "arn:aws:kms:ap-northeast-2:123456789012:key/KEY-ID"
      },
      "BucketKeyEnabled": true
    }]
  }'
```

---

## 9. 고급 설정 — Object Lock

### 활성화 조건 및 주의사항

| 항목        | 내용                                  |
|-------------|---------------------------------------|
| 활성화 시점 | 버킷 생성 시 또는 기존 버킷에도 가능  |
| 버전 관리   | 필수 (생성 시 자동 활성화, 중단 불가) |
| 비활성화    | 불가 (한번 켜면 영구 적용)            |
| 버킷 유형   | 범용 버킷만 지원 (디렉터리 버킷 불가) |

### 모드 선택

| 모드       | 삭제 가능 여부                                      | 용도                              |
|------------|-----------------------------------------------------|-----------------------------------|
| Governance | 특별 권한(`BypassGovernanceRetention`) 보유 시 가능 | 내부 보호, 테스트, 게임 리소스 DB |
| Compliance | 누구도 불가 (root 포함)                             | 금융·의료·공공 규제 준수          |

🟡 Compliance 모드는 보존 기간 내 삭제가 불가합니다. 설정 전 법무/컴플라이언스팀 확인 및 비용 시뮬레이션이 필수입니다.

상세 내용은 [s3_object_lock.md](s3_object_lock.md) 참고.

---

## 10. 선택 기준 요약

### 용도별 권장 설정

| 용도                 | 버킷 유형 | 퍼블릭 차단 | 버전 관리 | 암호화  | Object Lock         |
|----------------------|-----------|-------------|-----------|---------|---------------------|
| 게임 리소스 DB 백업  | 범용      | 전체 ON     | ON        | SSE-KMS | Governance 30일     |
| 유저 데이터 백업     | 범용      | 전체 ON     | ON        | SSE-KMS | OFF (GDPR 고려)     |
| 정적 웹사이트        | 범용      | OFF         | OFF       | SSE-S3  | OFF                 |
| ML 학습 데이터       | 디렉터리  | 전체 ON     | ❌ 미지원 | SSE-S3  | ❌ 미지원           |
| 감사 로그            | 범용      | 전체 ON     | ON        | SSE-KMS | Compliance 또는 OFF |
| CloudFront 배포 원본 | 범용      | 전체 ON     | ON        | SSE-S3  | OFF                 |

---


## 부록. STS(Security Token Service) 개요

S3 버킷 생성 옵션과 직접적인 관계는 없지만, SSE-KMS(섹션 8.2)와 Cross-account 접근에서 반드시 이해가 필요한 개념입니다. 상세 설정은 [sts_assume_role.md](sts_assume_role.md)를 참고합니다.

> STS(Security Token Service): IAM 영구 키 대신 임시 자격증명을 발급하는 AWS 서비스입니다.
> 유효 기간이 지나면 자동으로 만료되므로 키 유출 피해 범위를 줄일 수 있습니다.

### AssumeRole 흐름

```
Account-A EC2                 AWS STS                      Account-B
     │                            │                            │
     ├── AssumeRole request ─────>│                            │
     │   (Account-B Role ARN)     │── Trust Policy check ─────>│
     │                            │<── allowed ────────────────┤
     │<── temp credentials ───────┤                            │
     │   (AccessKeyId             │                            │
     │    SecretAccessKey         │                            │
     │    SessionToken            │                            │
     │    Expiration)             │                            │
     │                            │                            │
     ├── S3 PutObject ────────────┼───────────────────────────>│
     │   (using temp credentials) │                            │ Account-B S3 + KMS
```

### 임시 자격증명 구성

| 항목            | 내용                                    |
|-----------------|-----------------------------------------|
| AccessKeyId     | 임시 액세스 키 ID                       |
| SecretAccessKey | 임시 시크릿 키                          |
| SessionToken    | 임시 세션 토큰 (필수, 없으면 인증 실패) |
| Expiration      | 만료 시각 (기본 1시간, 최대 12시간)     |

🟡 SessionToken은 일반 API 호출 시 `AWS_SESSION_TOKEN` 환경변수 또는 헤더에 반드시 포함해야 합니다. 누락 시 `InvalidClientTokenId` 오류가 발생합니다.

### STS 임시 자격증명 vs IAM 영구 키

| 항목          | IAM 영구 키                             | STS 임시 자격증명              |
|---------------|-----------------------------------------|--------------------------------|
| 유효 기간     | 만료 없음 (수동 삭제 전까지)            | 15분~12시간 (설정 가능)        |
| 키 유출 시    | 즉시 악용 가능                          | 만료 후 자동 무효화            |
| 권한 범위     | 연결된 정책과 조건에 따라 결정          | 역할 정책과 세션 정책의 교집합 |
| Cross-account | 대상 계정 사용자 키를 건네야 함(비권장) | Trust Policy로 역할 위임       |
| 감사 추적     | CloudTrail: IAM 사용자                  | CloudTrail: 역할 + 세션명      |
| 자격증명 개수 | 키 최대 2개                             | 필요 시마다 발급               |

### Cross-account S3 + SSE-KMS 권한 체크포인트

SSE-KMS 버킷에 Cross-account로 접근할 때 권한이 누락되기 쉬운 지점입니다.

| 계층 | 위치          | 설정 내용                        | 누락 시 증상        |
|------|---------------|----------------------------------|---------------------|
| 1    | A계정 IAM     | sts:AssumeRole 허용              | AssumeRole API 실패 |
| 2    | B계정 Role    | Trust Policy에 A계정 허용        | AccessDenied (STS)  |
| 3    | B계정 Role    | s3:PutObject, s3:GetObject       | AccessDenied (S3)   |
| 4    | B계정 KMS Key | kms:GenerateDataKey, kms:Decrypt | AccessDenied (KMS)  |

계층 3까지 설정하고 계층 4를 누락하는 경우가 가장 흔합니다. S3 권한은 있어도 KMS가 막으면 업로드 자체가 실패합니다.

상세 설정(Trust Policy, IAM Policy 전문, CLI 예시)은 [sts_assume_role.md](sts_assume_role.md) 참고.

---

## 참고 자료

- AWS Documentation: [docs.aws.amazon.com/AmazonS3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/create-bucket-overview.html) — ★★★☆☆
- AWS Documentation: [S3 Express One Zone](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-express-one-zone.html) — ★★★☆☆
- AWS Documentation: [Differences for directory buckets](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-express-differences.html) — ★★★☆☆
- AWS Documentation: [General purpose bucket naming rules](https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucketnamingrules.html) — ★★★☆☆
- AWS Documentation: [DSSE-KMS](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingDSSEncryption.html) — ★★★☆☆
- AWS Documentation: [Configuring S3 Object Lock](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock-configure.html) — ★★★☆☆
- [s3_object_lock.md](s3_object_lock.md)
- [sts_assume_role.md](sts_assume_role.md)

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-08-12

**마지막 업데이트**: 2026-12-15

© 2026 siasia86. Licensed under CC BY 4.0.
