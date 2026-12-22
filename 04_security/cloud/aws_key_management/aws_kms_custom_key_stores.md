# AWS KMS 사용자 지정 키 저장소

AWS KMS 사용자 지정 키 저장소(custom key store)는 KMS 키의 키 구성 요소를 KMS 표준 HSM이 아니라 고객이 소유·관리하는 키 관리 장치에 두는 기능입니다. 이 문서의 "키 구성 요소"(key material)는 다른 문서의 "키 자료"와 같은 말입니다. 고객의 AWS CloudHSM 클러스터를 쓰는 AWS CloudHSM 키 저장소와, AWS 밖의 외부 키 관리자를 XKS 프록시로 연결하는 외부 키 저장소(XKS) 두 가지가 있습니다. 이 문서는 두 방식의 구조, 표준 KMS 키와 같은 점과 다른 점, 연결 상태, CLI 예시, 비용, 운영 위험을 정리합니다. KMS 키·키 정책 같은 기본 개념은 [AWS KMS 개념](aws_kms_concepts.md), CloudHSM 클러스터 자체는 [AWS CloudHSM](aws_cloudhsm.md)에서 다룹니다.

## 목차

| 섹션                                                                                                                                                       |
|------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [1. 개요](#1-개요) / [2. 키 저장소 선택 기준](#2-키-저장소-선택-기준) / [3. 표준 KMS 키와 같은 점과 다른 점](#3-표준-kms-키와-같은-점과-다른-점)           |
| [4. AWS CloudHSM 키 저장소](#4-aws-cloudhsm-키-저장소) / [5. 외부 키 저장소(XKS)](#5-외부-키-저장소xks) / [6. 연결 상태와 키 상태](#6-연결-상태와-키-상태) |
| [7. CLI 예시](#7-cli-예시) / [8. 비용](#8-비용) / [9. 운영 위험과 점검](#9-운영-위험과-점검) / [10. 확인 범위](#10-확인-범위)                              |

---

## 1. 개요

### 키 저장소 종류

| 종류                       | 키 구성 요소 위치        | 관리 주체                  | `Origin` 값          |
|----------------------------|--------------------------|----------------------------|----------------------|
| 표준 키 저장소             | KMS 표준 HSM             | AWS                        | `AWS_KMS`            |
| 표준 + 가져온 키 구성 요소 | KMS 표준 HSM             | AWS(구성 요소 원본은 고객) | `EXTERNAL`           |
| AWS CloudHSM 키 저장소     | 고객의 CloudHSM 클러스터 | 고객(클러스터·HSM·백업)    | `AWS_CLOUDHSM`       |
| 외부 키 저장소(XKS)        | AWS 밖 외부 키 관리자    | 고객(키 관리자·XKS 프록시) | `EXTERNAL_KEY_STORE` |

가져온 키 구성 요소(`EXTERNAL`)는 사용자 지정 키 저장소가 아니라 표준 키 저장소의 한 형태입니다. 이름이 비슷한 `EXTERNAL_KEY_STORE`와 구분합니다.

### 구성도: AWS CloudHSM 키 저장소

```
┌──────────────────────────────────────────────────────────────┐
│  AWS account (region R)                                      │
│                                                              │
│  AWS service / app                                           │
│        │  (Encrypt, Decrypt, GenerateDataKey)                │
│        v                                                     │
│  AWS KMS ──> CloudHSM key store (logs in as kmsuser)         │
│                    │                                         │
│                    v                                         │
│        ┌───────────────────────────────┐                     │
│        │  CloudHSM cluster             │                     │
│        │  HSM (AZ-a)     HSM (AZ-b)    │                     │
│        │  AES-256 key material         │                     │
│        └───────────────────────────────┘                     │
└──────────────────────────────────────────────────────────────┘
```

### 구성도: 외부 키 저장소(XKS)

```
┌──────────────────────────────────┐        ┌───────────────────────────┐
│  AWS account (region R)          │        │  Outside AWS              │
│                                  │        │  (on-premises, other DC)  │
│  AWS service / app               │        │                           │
│        │                         │ HTTPS  │  XKS proxy                │
│        v                         │ (443)  │     │                     │
│  AWS KMS ──> external key store ─┼───────>│     v                     │
│   (SigV4 signed proxy requests)  │        │  External key manager     │
│                                  │        │  (HSM / key software)     │
│  connectivity:                   │        │  external key (AES-256)   │
│   PUBLIC_ENDPOINT or             │        │                           │
│   VPC_ENDPOINT_SERVICE           │        │                           │
└──────────────────────────────────┘        └───────────────────────────┘
```

VPC 엔드포인트 서비스 연결을 쓰더라도 XKS 프록시는 VPC 안에 두거나 AWS 밖에 두고 VPC를 통신 경로로만 쓸 수 있습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 2. 키 저장소 선택 기준

**원문 인용과 풀이**

> "For most customers, the AWS KMS standard key store provides the optimal balance"
> — [Key stores](https://docs.aws.amazon.com/kms/latest/developerguide/key-store-overview.html) (일부 발췌)

AWS는 대부분의 경우 표준 키 저장소를 권장합니다. 보안·성능·비용·운영 단순성의 균형이 가장 좋다는 설명입니다.

> "Custom key stores are not more secure than the standard key store"
> — [Key stores](https://docs.aws.amazon.com/kms/latest/developerguide/key-store-overview.html) (일부 발췌)

사용자 지정 키 저장소를 쓴다고 보안이 더 강해지지는 않습니다. 달라지는 것은 키 구성 요소를 누가 관리하느냐와 그에 따른 운영 부담·비용입니다.

> "External key stores are not recommended."
> — [Key stores](https://docs.aws.amazon.com/kms/latest/developerguide/key-store-overview.html)

같은 문서는 키 구성 요소를 AWS 밖에 두라는 명시적이고 바꿀 수 없는 요구가 있을 때만 외부 키 저장소를 고려하라고 설명합니다. 사용자 지정 키 저장소가 꼭 필요하다면 연결 경로가 AWS 네트워크 안에 머무는 CloudHSM 키 저장소를 외부 키 저장소보다 먼저 권장합니다.

### 운영 특성 비교

| 항목             | 표준      | CloudHSM 키 저장소 | 외부 키 저장소   |
|------------------|-----------|--------------------|------------------|
| 처리량(TPS)      | 가장 높음 | 낮음               | 가장 낮음        |
| 지연             | 가장 낮음 | 더 높음            | 가장 높음        |
| 가용성 SLA       | 99.999%   | 없음               | 없음             |
| 가용성 책임      | AWS       | 고객 클러스터 구성 | 고객 외부 인프라 |
| AWS 쪽 문제 해결 | 가능      | 제한적             | 외부 경로는 불가 |

공식 문서는 두 사용자 지정 키 저장소 모두 EBS 볼륨·RDS 데이터베이스 암호화 같은 낮은 TPS 작업에만 맞고, 데이터 분석 서비스·대량 S3 작업·DynamoDB처럼 TPS가 높은 작업에는 쓰지 말라고 설명합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 3. 표준 KMS 키와 같은 점과 다른 점

### 같은 점

- KMS API와 파라미터가 같고, IAM 정책·키 정책·태그·별칭·활성화·삭제 예약도 같은 절차로 관리합니다.
- 고객 관리형 대칭 키를 지원하는 AWS 서비스와 통합해 서버 측 암호화에 쓸 수 있습니다.

### 다른 점

**원문 인용과 풀이**

> "Custom key stores support symmetric encryption KMS keys only."
> — [Key stores](https://docs.aws.amazon.com/kms/latest/developerguide/key-store-overview.html)

사용자 지정 키 저장소에는 대칭 암호화 키만 만들 수 있습니다. `create-key`의 `KeySpec`은 `SYMMETRIC_DEFAULT`여야 합니다.

> "Neither automatic nor on-demand key rotation is supported"
> — [Rotate AWS KMS keys](https://docs.aws.amazon.com/kms/latest/developerguide/rotate-keys.html) (일부 발췌)

사용자 지정 키 저장소의 키는 자동 교체와 즉시(on-demand) 교체를 모두 지원하지 않습니다. 교체가 필요하면 새 KMS 키를 만들고 별칭이나 애플리케이션 설정을 새 키로 바꾸는 수동 교체를 씁니다.

| 기능                       | 표준 키 저장소 | 사용자 지정 키 저장소 |
|----------------------------|----------------|-----------------------|
| 대칭 암호화 키             | ✅ 지원        | ✅ 지원               |
| 비대칭 키·HMAC 키          | ✅ 지원        | ❌ 미지원             |
| 가져온 키 구성 요소        | ✅ 지원        | ❌ 미지원             |
| 자동 교체                  | ✅ 지원        | ❌ 미지원(수동 교체)  |
| 즉시(on-demand) 교체       | ✅ 지원        | ❌ 미지원(수동 교체)  |
| 다중 리전 키               | ✅ 지원        | ❌ 미지원             |
| 연결 끊김에 따른 사용 불가 | 해당 없음      | 있음(`Unavailable`)   |

- 계정·리전당 사용자 지정 키 저장소는 연결 상태와 관계없이 두 종류를 합쳐 최대 10개입니다.
- 사용자 지정 키 저장소의 키 사용에는 별도 요청 할당량이 있습니다. 구체적인 값은 [요청 할당량](https://docs.aws.amazon.com/kms/latest/developerguide/requests-per-second.html) 문서에서 확인합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 4. AWS CloudHSM 키 저장소

KMS 키를 만들면 KMS가 연결된 CloudHSM 클러스터 안에 추출할 수 없는 256비트 AES 대칭 키를 만들고, 암호화 작업은 클러스터의 HSM에서 수행됩니다. 키 저장소는 KMS에서, 클러스터는 CloudHSM에서 관리합니다.

### 요건

**원문 인용과 풀이**

> "The cluster must have at least two active HSMs in different Availability Zones."
> — [AWS CloudHSM key stores](https://docs.aws.amazon.com/kms/latest/developerguide/keystore-cloudhsm.html)

키 저장소를 만들거나(`create-custom-key-store`) 고칠 때(`update-custom-key-store`), 그리고 키를 만들 때 서로 다른 가용 영역에 활성 HSM이 두 개 이상 있어야 합니다([CreateCustomKeyStore](https://docs.aws.amazon.com/kms/latest/APIReference/API_CreateCustomKeyStore.html)·[UpdateCustomKeyStore](https://docs.aws.amazon.com/kms/latest/APIReference/API_UpdateCustomKeyStore.html) API 참조, 2026-12-21 확인). 연결(`connect-custom-key-store`)에는 활성 HSM이 하나 이상 필요합니다. 클러스터 ID나 `kmsuser` 암호를 바꾸는 `update-custom-key-store`는 키 저장소 연결을 끊은 상태에서만 할 수 있습니다.

| 요건             | 내용                                                                                |
|------------------|-------------------------------------------------------------------------------------|
| 클러스터 상태    | 초기화되고 활성 상태                                                                |
| 계정·리전        | 키 저장소와 같은 계정·같은 리전                                                     |
| HSM 수           | 저장소 생성·수정과 키 생성 때 서로 다른 AZ에 활성 HSM 2개 이상                      |
| 전용 사용자      | 클러스터의 Crypto User(CU) `kmsuser`                                                |
| 신뢰 앵커 인증서 | 클러스터 초기화 때 만든 `customerCA.crt` 내용(CloudHSM 문서의 `customerRootCA.crt`) |
| 서브넷 여유 IP   | 연결 시 클러스터의 각 사설 서브넷에 여유 IP 1개 이상(2개 권장)                      |
| 클러스터 연결    | 클러스터 1개에 키 저장소 1개. 다른 키 저장소와 백업 이력 공유 불가                  |
| 클러스터 교체    | 생성 후 변경 불가. 같은 백업 이력의 클러스터로만 대체                               |

### `kmsuser` Crypto User

- 키 저장소를 만들기 전에 CloudHSM CLI의 `user create` 명령으로 `kmsuser` CU를 만들고, 키 저장소 생성 때 그 암호를 KMS에 알려 줍니다.
- 연결할 때 KMS가 `kmsuser`로 클러스터에 로그인하고 암호를 교체합니다. 연결 중에는 로그인 상태를 유지합니다.
- 이 계정을 다른 용도로 쓰지 않습니다. 다른 사용자가 `kmsuser`로 로그인해 있으면 연결이 `USER_LOGGED_IN` 오류로 실패합니다.

### 삭제

- 키 저장소를 지우려면 먼저 그 안의 KMS 키를 모두 삭제 예약하고 대기 기간이 끝나야 합니다. 키 저장소를 지워도 CloudHSM 클러스터는 그대로 남습니다.
- KMS 키를 삭제하면 KMS는 클러스터의 키 구성 요소를 최선을 다해 지우지만, 클러스터와 백업에 남은 고아 키 구성 요소는 직접 지워야 할 수 있습니다.
- CloudHSM 키 저장소는 공식 문서 기준 멜버른, 베이징, 닝샤, 스페인 리전을 제외한 KMS 지원 리전에서 쓸 수 있습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 5. 외부 키 저장소(XKS)

외부 키 저장소의 KMS 키는 AWS 밖의 외부 키 관리자에 있는 외부 키(external key)와 짝을 이룹니다. 암호화·복호화는 외부 키 관리자가 수행하며, 이를 HYOK(Hold Your Own Keys)라고 부릅니다.

### 구성 요소

**원문 인용과 풀이**

> "AWS KMS never interacts directly with your external key manager"
> — [External key stores](https://docs.aws.amazon.com/kms/latest/developerguide/keystore-external.html) (일부 발췌)

KMS는 외부 키 관리자와 직접 통신하지 않고, 고객이 제공하는 XKS 프록시와만 통신합니다. KMS는 외부 키를 만들거나 보거나 지울 수 없습니다.

| 구성 요소        | 역할                                          |
|------------------|-----------------------------------------------|
| 외부 키 관리자   | AES-256 외부 키를 보관하고 암호화·복호화 수행 |
| 외부 키          | KMS 키와 1:1로 짝을 이루는 키(`XksKeyId`)     |
| XKS 프록시       | KMS 요청을 외부 키 관리자 형식으로 중계       |
| 프록시 인증 정보 | KMS가 프록시 요청에 SigV4 서명할 때 쓰는 값   |
| 프록시 연결 방식 | `PUBLIC_ENDPOINT` 또는 `VPC_ENDPOINT_SERVICE` |

- XKS 프록시는 공개된 [XKS Proxy API 명세](https://github.com/aws/aws-kms-xksproxy-api-spec/)를 따라야 하며, 직접 만들거나 업체 제품을 쓸 수 있습니다.
- 프록시 인증 정보는 IAM 자격 증명과 관계없는 별도 값입니다. IAM 액세스 키를 재사용하지 않습니다.
- 프록시는 HTTPS(443, IPv4), TLS 1.2 이상을 지원해야 하고, TLS 인증서는 공식 신뢰 CA 목록에 있는 CA가 발급해야 합니다.

### 연결 방식

| 항목           | `PUBLIC_ENDPOINT`               | `VPC_ENDPOINT_SERVICE`             |
|----------------|---------------------------------|------------------------------------|
| 경로           | 인터넷을 거쳐 공개 엔드포인트로 | 고객 VPC 엔드포인트 서비스로       |
| 구성 난이도    | 단순                            | VPC·NLB·사설 DNS 필요              |
| 연결 시험 시점 | 키 저장소 생성 때               | 키 저장소 연결 때                  |
| 주요 요건      | 방화벽에서 443 허용             | 서로 다른 AZ 서브넷 2개 이상의 NLB |

VPC 엔드포인트 서비스는 허용 주체 목록에 리전별 KMS 서비스 주체 `cks.kms.<region>.amazonaws.com`을 넣고, 연결 요청 수락을 요구하지 않으며, 도메인 검증이 끝난 사설 DNS 이름을 가져야 합니다.

### 이중 암호화

KMS는 평문을 먼저 KMS 키 고유의 KMS 키 구성 요소로 암호화하고, 그 결과를 외부 키 관리자가 외부 키로 한 번 더 암호화합니다. 따라서 KMS와 외부 키 소유자 어느 한쪽만으로는 복호화할 수 없고, 외부 키를 가지고 있어도 AWS 밖에서 복호화할 수 없습니다. 삭제한 KMS 키는 같은 외부 키로도 다시 만들 수 없습니다.

### 책임 분담

> "You are responsible for the availability, durability, and latency of key operations."
> — [External key stores](https://docs.aws.amazon.com/kms/latest/developerguide/keystore-external.html)

외부 키 저장소에서는 키 작업의 가용성·내구성·지연 책임이 고객에게 넘어옵니다. 외부 키 관리자의 개발·구매·운영·라이선스 비용도 고객이 부담합니다.

> "respond within the 250 millisecond timeout for each request"
> — [Create an external key store](https://docs.aws.amazon.com/kms/latest/developerguide/create-xks-keystore.html) (일부 발췌)

공식 문서는 프록시와 외부 키 관리자가 초당 최대 1,800건을 처리하고 요청마다 250밀리초 안에 응답하도록 구성하라고 권장합니다. 왕복 지연(RTT)이 35밀리초 이하인 리전 가까이에 외부 키 관리자를 두라고 권장합니다.

### 외부 키 관리자에 닿지 못할 때

> "ciphertext encrypted under your KMS keys can't be decrypted."
> — [External key stores](https://docs.aws.amazon.com/kms/latest/developerguide/keystore-external.html) (일부 발췌)

키 저장소 연결을 끊거나 외부 키 관리자와 프록시의 연결이 끊긴 동안에는 해당 KMS 키로 암호화한 데이터를 복호화할 수 없습니다. 접근을 영구히 끊으면 그 데이터는 복구할 수 없습니다. 예외로 데이터 키를 잠시 캐시하는 AWS 서비스는 캐시가 만료되거나 리소스를 비활성화할 때까지 동작할 수 있습니다.

- 외부 키를 잃거나 지우면 연결된 KMS 키로 암호화한 데이터는 복구할 수 없습니다.
- 외부 키 저장소는 공식 문서 기준 베이징, 닝샤 리전을 제외한 KMS 지원 리전에서 쓸 수 있습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 6. 연결 상태와 키 상태

새 키 저장소는 연결 끊김 상태로 만들어집니다. KMS 키를 만들고 쓰려면 먼저 연결해야 합니다. 연결 요청은 비동기라서 명령이 바로 끝나도 연결이 끝난 것은 아니며, `describe-custom-key-stores`의 `ConnectionState`로 확인합니다.

| `ConnectionState` | 뜻                                           |
|-------------------|----------------------------------------------|
| `CONNECTED`       | 연결됨. 키 생성·사용 가능                    |
| `CONNECTING`      | 연결 진행 중                                 |
| `DISCONNECTED`    | 한 번도 연결하지 않았거나 직접 연결을 끊음   |
| `DISCONNECTING`   | 연결 해제 진행 중                            |
| `FAILED`          | 연결 실패. `ConnectionErrorCode`로 원인 확인 |

> "You can view and manage unavailable KMS keys, but you cannot use them"
> — [Key states of AWS KMS keys](https://docs.aws.amazon.com/kms/latest/developerguide/key-state.html) (일부 발췌)

키 저장소를 일부러 연결 해제하면 그 안의 KMS 키는 `Unavailable` 상태가 됩니다. 조회·관리는 되지만 암호화 작업에는 쓸 수 없습니다. 반대로 CloudHSM의 키 구성 요소나 외부 키가 비활성화·삭제되어도 KMS 키 상태는 바뀌지 않으므로, 상태가 `Enabled`인데 암호화 작업이 실패할 수 있습니다.

### 자주 보는 연결 오류 코드

| 오류 코드                    | 대상     | 원인                                        |
|------------------------------|----------|---------------------------------------------|
| `INSUFFICIENT_CLOUDHSM_HSMS` | CloudHSM | 클러스터에 활성 HSM 없음                    |
| `INVALID_CREDENTIALS`        | 둘 다    | `kmsuser` 암호 또는 프록시 인증 정보 불일치 |
| `XKS_PROXY_NOT_REACHABLE`    | XKS      | 프록시에 닿지 못하거나 키 관리자 전체 불가  |
| `XKS_PROXY_TIMED_OUT`        | XKS      | 프록시가 제한 시간 안에 응답하지 않음       |

대부분은 연결 해제 → `update-custom-key-store`로 설정 수정 → 다시 연결 순서로 고칩니다.

[⬆ 목차로 돌아가기](#목차)

---

## 7. CLI 예시

`<...>` 값은 실제 환경 값으로 바꿉니다. 명령 형식은 AWS CLI 참조 문서와 대조했고 실제 계정에서는 실행하지 않았습니다.

### CloudHSM 키 저장소 만들기

```bash
aws kms create-custom-key-store \
    --custom-key-store-name <key-store-name> \
    --cloud-hsm-cluster-id cluster-xxxxxxxxxxx \
    --key-store-password <kmsuser-password> \
    --trust-anchor-certificate file://customerCA.crt
```

`--custom-key-store-type`을 생략하면 기본값 `AWS_CLOUDHSM`이 적용됩니다. `--key-store-password`는 클러스터의 `kmsuser` 암호를 KMS에 알려 줄 뿐이며 클러스터의 암호를 바꾸지 않습니다.

위 형식은 암호가 셸 기록과 프로세스 목록에 남습니다. 운영에서는 암호를 권한 600인 JSON 파일에 두고 `--cli-input-json`으로 넘깁니다. 파일 안에서는 `file://`을 쓸 수 없으므로 `TrustAnchorCertificate`에는 `customerCA.crt` 내용을 줄바꿈을 `\n`으로 바꾼 PEM 문자열로 넣습니다. 키 이름은 `aws kms create-custom-key-store --generate-cli-skeleton input`으로 확인할 수 있습니다.

```bash
umask 077                      # 새 파일을 600 권한으로 만듦
${EDITOR:-vi} cks-input.json   # 아래 내용을 편집기로 입력 (암호를 명령줄 인자로 쓰지 않음)
# {
#   "CustomKeyStoreName": "<key-store-name>",
#   "CloudHsmClusterId": "cluster-xxxxxxxxxxx",
#   "TrustAnchorCertificate": "-----BEGIN CERTIFICATE-----\n...\n-----END CERTIFICATE-----\n",
#   "KeyStorePassword": "<kmsuser-password>"
# }
chmod 600 cks-input.json
aws kms create-custom-key-store --cli-input-json file://cks-input.json
shred -u cks-input.json   # 사용 후 삭제
```

### 외부 키 저장소 만들기

```bash
aws kms create-custom-key-store \
    --custom-key-store-name <key-store-name> \
    --custom-key-store-type EXTERNAL_KEY_STORE \
    --xks-proxy-connectivity PUBLIC_ENDPOINT \
    --xks-proxy-uri-endpoint "https://xks-proxy.example.com" \
    --xks-proxy-uri-path "/kms/xks/v1" \
    --xks-proxy-authentication-credential "AccessKeyId=<access-key-id>,RawSecretAccessKey=<secret>"
```

VPC 엔드포인트 서비스 연결이면 `--xks-proxy-connectivity VPC_ENDPOINT_SERVICE`로 바꾸고, `--xks-proxy-uri-endpoint`에 `https://` + 엔드포인트 서비스의 사설 DNS 이름을, `--xks-proxy-vpc-endpoint-service-name`에 `com.amazonaws.vpce.<region>.vpce-svc-xxxxxxxx` 형식의 이름을 지정합니다.

- `--xks-proxy-uri-path`는 `/`로 시작하고 `/kms/xks/v1`로 끝나야 합니다.
- 엔드포인트 서비스가 다른 계정 소유이면 `--xks-proxy-vpc-endpoint-service-owner`로 그 계정 ID를 지정합니다.
- AWS CLI 1.x는 HTTP·HTTPS 값을 URL 내용으로 바꿔 읽을 수 있으므로 먼저 `aws configure set cli_follow_urlparam false`를 실행합니다.
- 위 예시의 `RawSecretAccessKey`도 셸 기록에 남으므로, 운영에서는 CloudHSM 예시와 같이 권한 600 JSON 파일의 `XksProxyAuthenticationCredential` 항목에 넣고 `--cli-input-json file://...`로 넘깁니다.

### 연결·상태 확인·연결 해제

```bash
aws kms connect-custom-key-store \
    --custom-key-store-id cks-xxxxxxxxxxxxxxxxx

aws kms describe-custom-key-stores \
    --custom-key-store-id cks-xxxxxxxxxxxxxxxxx \
    --query 'CustomKeyStores[0].[ConnectionState,ConnectionErrorCode]'

aws kms disconnect-custom-key-store \
    --custom-key-store-id cks-xxxxxxxxxxxxxxxxx
```

🔴 연결을 끊으면 그 키 저장소의 KMS 키를 쓰는 모든 암호화 작업이 실패합니다. 운영 중인 키 저장소는 영향 범위를 확인한 뒤에만 끊습니다.

### KMS 키 만들기

```bash
# CloudHSM 키 저장소
aws kms create-key \
    --origin AWS_CLOUDHSM \
    --custom-key-store-id cks-xxxxxxxxxxxxxxxxx

# 외부 키 저장소 (외부 키 관리자의 기존 AES-256 키 ID 지정)
aws kms create-key \
    --origin EXTERNAL_KEY_STORE \
    --custom-key-store-id cks-yyyyyyyyyyyyyyyyy \
    --xks-key-id <external-key-id>
```

`--xks-key-id`는 `Origin`이 `EXTERNAL_KEY_STORE`일 때만 쓰며, 프록시가 그 외부 키를 부르는 ID와 같아야 합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 8. 비용

| 항목                           | 요금                            | 비고                    |
|--------------------------------|---------------------------------|-------------------------|
| 사용자 지정 키 저장소의 KMS 키 | 키 1개 월 $1(시간 단위 계산)    | 표준 키와 같음          |
| KMS API 요청                   | 표준 요청 요금과 무료 범위 적용 | 리전별 단가는 요금표    |
| 키 저장소 자체 요금            | 별도 항목 없음                  | XKS 별도 요금 표기 없음 |
| CloudHSM HSM                   | HSM당 시간 요금                 | CloudHSM 요금표         |
| 외부 키 관리자·프록시          | 고객 부담                       | 개발·구매·운영·라이선스 |
| XKS 네트워크 구성              | 해당 서비스 요금                | NLB·엔드포인트 등       |

**원문 인용과 풀이**

> "These keys will also cost $1/month (prorated hourly)."
> — [AWS KMS pricing](https://aws.amazon.com/kms/pricing/)

`Origin`이 CloudHSM이거나 외부 키 저장소인 KMS 키도 표준 키와 같은 월 $1을 시간 단위로 나눠 냅니다.

> "If using AWS CloudHSM, standard AWS CloudHSM charges apply."
> — [AWS KMS pricing](https://aws.amazon.com/kms/pricing/)

CloudHSM 키 저장소는 KMS 요금과 별도로 CloudHSM 요금이 붙습니다.

> "an hourly fee for each HSM you launch"
> — [AWS CloudHSM pricing](https://aws.amazon.com/cloudhsm/pricing/) (일부 발췌)

CloudHSM은 만든 HSM마다 종료할 때까지 시간 요금이 붙고 선불 비용은 없습니다. 키 생성에 서로 다른 AZ의 HSM 2개 이상이 필요하므로 최소 2대분의 시간 요금을 계획합니다.

- 요금 단가는 리전과 시점에 따라 바뀌므로 위 공식 요금표에서 확인합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 9. 운영 위험과 점검

| 위험                        | 영향                   | 완화                                 |
|-----------------------------|------------------------|--------------------------------------|
| CloudHSM HSM 부족·장애      | 키 생성·사용 실패      | AZ별 HSM 유지, 클러스터 백업         |
| `kmsuser` 잠금·암호 불일치  | 연결 실패              | 다른 용도로 로그인 금지              |
| XKS 프록시·외부 관리자 장애 | 암호화·복호화 실패     | 키 관리자 2대 이상, 프록시 이중화    |
| 지연·제한 시간 초과         | 요청 실패, 서비스 지연 | 가까운 리전, RTT 35ms 이하           |
| 외부 키 분실·삭제           | 데이터 복구 불가       | 외부 키 관리자 백업                  |
| 순환 의존                   | 장애 시 복구 불가      | 프록시 운영이 XKS 키에 의존하지 않게 |
| 높은 TPS 서비스에 적용      | 스로틀링·지연          | 표준 키 저장소 사용                  |

외부 키 저장소에는 KMS가 전용 CloudWatch 지표를 기록하며, AWS는 이 지표로 경보를 만들 것을 강하게 권장합니다. 지연·오류율과 프록시 인증 정보 경과 일수(`XksProxyCredentialAge`)에 경보를 겁니다.

### 점검 목록

| # | 항목                              | 확인 방법                                 |
|---|-----------------------------------|-------------------------------------------|
| 1 | 키 저장소 연결 상태               | describe-custom-key-stores                |
| 2 | CloudHSM 클러스터의 AZ별 활성 HSM | cloudhsmv2 describe-clusters              |
| 3 | KMS 키 `Origin`과 키 저장소 ID    | kms describe-key                          |
| 4 | XKS 지연·오류 경보                | CloudWatch 경보 목록                      |
| 5 | 연결 해제 권한 제한               | IAM 정책의 `kms:DisconnectCustomKeyStore` |

[⬆ 목차로 돌아가기](#목차)

---

## 10. 확인 범위

아래 AWS 공식 문서에서 이 문서의 내용과 인용문을 원문과 대조했습니다(마지막 대조 2026-12-15). CLI 명령은 실제 계정에서 실행해 보지 않았습니다.

| 내용                                                         | 확인 결과                                                                                |
|--------------------------------------------------------------|------------------------------------------------------------------------------------------|
| 두 종류 정의, 표준 키 저장소 권장, XKS 비권장                | 공식 문서 원문 확인                                                                      |
| 대칭 암호화 키만 지원, 비대칭·HMAC·가져오기·다중 리전 미지원 | 공식 문서 원문 확인                                                                      |
| 자동·즉시 교체 미지원, 수동 교체 안내                        | 공식 문서 원문 확인                                                                      |
| 서로 다른 AZ의 활성 HSM 2개 이상, `kmsuser`, 클러스터 1:1    | 공식 문서 원문 확인                                                                      |
| 계정·리전당 사용자 지정 키 저장소 10개                       | 공식 문서 원문 확인                                                                      |
| 지원 리전 예외(CloudHSM 4곳, XKS 2곳)                        | 공식 문서 원문 확인(2026-12-15 기준)                                                     |
| XKS 프록시 중계, 연결 방식 2종, 이중 암호화, 책임 분담       | 공식 문서 원문 확인                                                                      |
| 1,800 요청/초·250ms 응답·RTT 35ms 권장                       | 공식 문서 원문 확인                                                                      |
| `ConnectionState` 값, 오류 코드, `Unavailable` 키 상태       | 공식 CLI 참조·문서 확인                                                                  |
| CLI 옵션 이름과 형식                                         | AWS CLI 참조 확인, 실행 안 함                                                            |
| 키 월 $1, CloudHSM 요금 별도, HSM 시간 요금                  | 공식 요금표 확인                                                                         |
| 사용자 지정 키 저장소 키의 요청 할당량 수치                  | 미확인                                                                                   |
| CloudHSM HSM 리전별 시간 단가                                | 미확인(요금 계산기 안내만 있음)                                                          |
| CloudHSM 백업 저장 요금 여부                                 | 자동 백업 보관은 과금 안 함([AWS CloudHSM](aws_cloudhsm.md) 10절)                        |
| 표준 키와 사용자 지정 키 저장소 키의 요청 단가 차이          | 요금표의 CloudHSM 키 저장소 예시는 대칭 키 무료 범위·단가를 그대로 적용(XKS는 명시 없음) |

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- AWS KMS Key stores: [docs.aws.amazon.com](https://docs.aws.amazon.com/kms/latest/developerguide/key-store-overview.html) — ★★★☆☆
- AWS CloudHSM key stores: [docs.aws.amazon.com](https://docs.aws.amazon.com/kms/latest/developerguide/keystore-cloudhsm.html) — ★★★☆☆
- External key stores: [docs.aws.amazon.com](https://docs.aws.amazon.com/kms/latest/developerguide/keystore-external.html) — ★★★☆☆
- Create an external key store: [docs.aws.amazon.com](https://docs.aws.amazon.com/kms/latest/developerguide/create-xks-keystore.html) — ★★★☆☆
- Rotate AWS KMS keys: [docs.aws.amazon.com](https://docs.aws.amazon.com/kms/latest/developerguide/rotate-keys.html) — ★★★☆☆
- Key states of AWS KMS keys: [docs.aws.amazon.com](https://docs.aws.amazon.com/kms/latest/developerguide/key-state.html) — ★★★☆☆
- AWS KMS 요청 할당량: [docs.aws.amazon.com](https://docs.aws.amazon.com/kms/latest/developerguide/requests-per-second.html) — ★★★☆☆
- AWS CLI create-custom-key-store: [docs.aws.amazon.com](https://docs.aws.amazon.com/cli/latest/reference/kms/create-custom-key-store.html) — ★★★☆☆
- AWS CLI connect-custom-key-store: [docs.aws.amazon.com](https://docs.aws.amazon.com/cli/latest/reference/kms/connect-custom-key-store.html) — ★★★☆☆
- AWS CLI describe-custom-key-stores: [docs.aws.amazon.com](https://docs.aws.amazon.com/cli/latest/reference/kms/describe-custom-key-stores.html) — ★★★☆☆
- AWS CLI disconnect-custom-key-store: [docs.aws.amazon.com](https://docs.aws.amazon.com/cli/latest/reference/kms/disconnect-custom-key-store.html) — ★★★☆☆
- AWS CLI create-key: [docs.aws.amazon.com](https://docs.aws.amazon.com/cli/latest/reference/kms/create-key.html) — ★★★☆☆
- XKS Proxy API 명세: [github.com](https://github.com/aws/aws-kms-xksproxy-api-spec/) — ★★★☆☆
- AWS KMS 요금: [aws.amazon.com](https://aws.amazon.com/kms/pricing/) — ★★★☆☆
- AWS CloudHSM 요금: [aws.amazon.com](https://aws.amazon.com/cloudhsm/pricing/) — ★★★☆☆
- [AWS KMS 개념](aws_kms_concepts.md)
- [AWS CloudHSM](aws_cloudhsm.md)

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
