# AWS Payment Cryptography 개요

AWS Payment Cryptography는 카드 결제 처리에 쓰는 암호 연산과 키 관리를 관리형으로 제공하는 AWS 서비스입니다. 결제 전용 HSM(Hardware Security Module)을 직접 사들이거나 운영하지 않고 API로 PIN 변환·검증, CVV 생성·검증, MAC, EMV 암호문(ARQC) 검증 같은 결제 업계 연산을 수행합니다. 이 문서는 서비스의 개념, AWS KMS·AWS CloudHSM과의 차이, 두 API 영역, 키 속성과 키 교환 방식, 비용 구조와 리전을 개요 수준으로 정리합니다. 실제 연동 절차는 공식 사용자 가이드를 따릅니다.

같은 폴더의 관련 문서: [AWS KMS 개념](aws_kms_concepts.md) / [AWS CloudHSM](aws_cloudhsm.md)

## 목차

| 섹션                                                                                                                                       |
|--------------------------------------------------------------------------------------------------------------------------------------------|
| [1. 개요](#1-개요) / [2. KMS·CloudHSM과의 차이](#2-kmscloudhsm과의-차이) / [3. 제어 영역과 데이터 영역](#3-제어-영역과-데이터-영역)        |
| [4. 키 속성과 KCV](#4-키-속성과-kcv) / [5. 키 가져오기와 내보내기](#5-키-가져오기와-내보내기) / [6. 주요 데이터 작업](#6-주요-데이터-작업) |
| [7. 사용 사례](#7-사용-사례) / [8. CLI 예시](#8-cli-예시) / [9. 규정 준수](#9-규정-준수) / [10. 비용](#10-비용)                            |
| [11. 리전과 할당량](#11-리전과-할당량) / [12. 확인 범위](#12-확인-범위)                                                                    |

---

## 1. 개요

**원문 인용과 풀이**

> "without the need for you to procure dedicated payment HSM instances"
> — [What is AWS Payment Cryptography?](https://docs.aws.amazon.com/payment-cryptography/latest/userguide/what-is.html) (일부 발췌)

결제용 HSM 장비를 따로 구매·설치하지 않고 결제 암호 연산을 쓸 수 있다는 뜻입니다. 공식 문서는 대상 고객으로 매입사(acquirer), 결제 대행사(payment facilitator), 카드 네트워크, 스위치, 프로세서, 은행을 듭니다.

> "PCI PTS HSM V3 and FIPS 140-2 Level 3 certified"
> — [What is AWS Payment Cryptography?](https://docs.aws.amazon.com/payment-cryptography/latest/userguide/what-is.html) (일부 발췌)

서비스가 쓰는 하드웨어의 인증 수준입니다. 키 자료는 HSM 안에서 보호되고, 용도가 다른 키끼리 섞여 쓰이지 않도록 키 분리(key separation)를 강제합니다. 하드웨어 조달, 키 백업 보관 같은 온프레미스 HSM 운영 부담을 서비스가 맡고, 파트너와는 종이 평문 키 구성요소 대신 전자적으로 키를 공유할 수 있습니다.

### 구성도

```
┌──────────────────────┐
│  Payment application │
└──────────┬───────────┘
           │ AWS API (SigV4)
     ┌─────┴──────────────────────────┐
     v                                v
┌──────────────────────┐   ┌──────────────────────┐
│  Control plane       │   │  Data plane          │
│  payment-cryptography│   │  payment-crypto-data │
│  CreateKey, ImportKey│   │  TranslatePinData    │
│  ExportKey, Alias    │   │  VerifyCardValidation│
└──────────┬───────────┘   └──────────┬───────────┘
           │                          │
           v                          v
┌─────────────────────────────────────────────────┐
│  PCI PTS HSM (service managed)                  │
└─────────────────────────────────────────────────┘
```

[⬆ 목차로 돌아가기](#목차)

---

## 2. KMS·CloudHSM과의 차이

세 서비스 모두 HSM으로 키를 보호하지만 다루는 연산과 운영 방식이 다릅니다.

| 항목         | AWS KMS              | AWS CloudHSM          | AWS Payment Cryptography |
|--------------|----------------------|-----------------------|--------------------------|
| 형태         | 관리형 키 서비스     | 전용 단일 테넌트 HSM  | 관리형 결제 암호 서비스  |
| 주 용도      | 데이터 보호용 키     | 범용 암호 연산        | 결제 업계 암호 연산      |
| 대표 연산    | 키 생성·데이터 보호  | 키 생성·서명·암복호화 | PIN·CVV·ARQC·MAC 등      |
| HSM 인스턴스 | 사용자가 다루지 않음 | 전용 인스턴스 사용    | 사용자가 다루지 않음     |

**원문 인용과 풀이**

> "AWS CloudHSM provides customers with dedicated general purpose HSM instances"
> — [What is AWS Payment Cryptography?](https://docs.aws.amazon.com/payment-cryptography/latest/userguide/what-is.html) (Related services, 일부 발췌)

CloudHSM은 범용 HSM을 전용으로 받아 직접 쓰는 서비스입니다. FAQ는 Payment Cryptography가 KMS·CloudHSM과 비슷한 점이 있지만 결제 전용 기능을 제공한다고 구분합니다.

- KMS·CloudHSM이 결제 전용 연산이나 TR-31 키 블록을 지원하는지는 공식 문서로 확인하지 못했습니다(미확인).
- KMS·CloudHSM의 자세한 내용은 [AWS KMS 개념](aws_kms_concepts.md)과 [AWS CloudHSM](aws_cloudhsm.md)을 봅니다.

[⬆ 목차로 돌아가기](#목차)

---

## 3. 제어 영역과 데이터 영역

API는 두 개로 나뉘며 AWS CLI 명령 이름과 endpoint도 다릅니다.

| 구분                     | CLI 명령                        | 하는 일                                    |
|--------------------------|---------------------------------|--------------------------------------------|
| 제어 영역(Control plane) | `aws payment-cryptography`      | 키 생성·가져오기·내보내기·삭제, 별칭, 태그 |
| 데이터 영역(Data plane)  | `aws payment-cryptography-data` | 키를 써서 결제 데이터를 처리하는 암호 연산 |

### 제어 영역의 대표 작업

| 작업                                                | 설명                                        |
|-----------------------------------------------------|---------------------------------------------|
| `CreateKey`                                         | 키 생성. 속성은 생성 뒤 바꿀 수 없음        |
| `ImportKey` / `ExportKey`                           | 키 가져오기·내보내기                        |
| `GetParametersForImport` / `GetParametersForExport` | 키 교환에 쓸 인증서 등 준비                 |
| `GetKey` / `ListKeys`                               | 키 메타데이터 조회. 키 자료는 반환하지 않음 |
| `DeleteKey` / `RestoreKey`                          | 삭제 예약과 복원                            |
| `StartKeyUsage` / `StopKeyUsage`                    | 키 사용 시작·중지                           |
| `CreateAlias` 등                                    | 별칭 생성·변경·삭제                         |
| `AddKeyReplicationRegions` 등                       | 다중 리전 키 복제                           |

별칭은 항상 `alias/`로 시작하며 계정·리전 안에서 키를 가리키는 이름입니다. 애플리케이션이 별칭을 쓰면 키를 바꿔도 코드를 고치지 않아도 됩니다.

[⬆ 목차로 돌아가기](#목차)

---

## 4. 키 속성과 KCV

키를 만들 때 정한 속성(`KeyAttributes`)은 바꿀 수 없습니다. 유효 기간 같은 일부 값만 나중에 바꿀 수 있습니다.

| 속성            | 뜻                 | 값 예                                               |
|-----------------|--------------------|-----------------------------------------------------|
| `KeyAlgorithm`  | 알고리즘과 길이    | `TDES_2KEY`, `AES_256`, `RSA_2048`, `ECC_NIST_P256` |
| `KeyClass`      | 대칭·비대칭 구분   | `SYMMETRIC_KEY`, `ASYMMETRIC_KEY_PAIR`              |
| `KeyUsage`      | TR-31 기준 키 용도 | `TR31_C0_CARD_VERIFICATION_KEY`                     |
| `KeyModesOfUse` | 허용 연산          | `Encrypt`, `Generate`, `Verify`, `DeriveKey`        |

**원문 인용과 풀이**

> "section A.5.2 of the TR-31 spec"
> — [KeyAttributes](https://docs.aws.amazon.com/payment-cryptography/latest/APIReference/API_KeyAttributes.html) (KeyUsage, 일부 발췌)

`KeyUsage` 값은 ANSI X9 TR-31 표준의 키 용도 분류를 그대로 따릅니다. 예를 들어 `TR31_P0_PIN_ENCRYPTION_KEY`는 PIN 암호화 키, `TR31_E0_EMV_MKEY_APP_CRYPTOGRAMS`는 EMV 암호문용 마스터 키입니다.

### 대표 KeyUsage

| KeyUsage                                | 용도                    |
|-----------------------------------------|-------------------------|
| `TR31_B0_BASE_DERIVATION_KEY`           | DUKPT 기본 파생 키(BDK) |
| `TR31_C0_CARD_VERIFICATION_KEY`         | CVV·CVV2 생성·검증      |
| `TR31_D0_SYMMETRIC_DATA_ENCRYPTION_KEY` | 데이터 암호화           |
| `TR31_E0_EMV_MKEY_APP_CRYPTOGRAMS`      | EMV 암호문(ARQC)        |
| `TR31_K0_KEY_ENCRYPTION_KEY`            | 키 암호화 키(KEK)       |
| `TR31_M7_HMAC_KEY`                      | HMAC                    |
| `TR31_P0_PIN_ENCRYPTION_KEY`            | PIN 암호화(PEK)         |
| `TR31_V2_VISA_PIN_VERIFICATION_KEY`     | PVV 생성·검증           |

전체 값 목록은 [KeyAttributes](https://docs.aws.amazon.com/payment-cryptography/latest/APIReference/API_KeyAttributes.html)에서 확인합니다.

### KCV(Key Check Value)

> "used to check if all parties holding a given key have the same key"
> — [get-key (AWS CLI)](https://docs.aws.amazon.com/cli/latest/reference/payment-cryptography/get-key.html) (KeyCheckValue, 일부 발췌)

KCV는 키 자체를 드러내지 않고 양쪽이 같은 키를 가졌는지, 키가 바뀌었는지 확인하는 짧은 값입니다. 키를 주고받은 뒤 상대방과 KCV를 맞춰 보는 용도로 씁니다.

| KeyCheckValueAlgorithm | 대상 키 | 계산 방법(요약)                                                 |
|------------------------|---------|-----------------------------------------------------------------|
| `ANSI_X9_24`           | TDES    | 0으로 채운 8바이트를 암호화한 결과의 앞 3바이트                 |
| `CMAC`                 | AES     | 0으로 채운 16바이트의 CMAC 앞 3바이트                           |
| `HMAC`                 | HMAC    | 키를 만들 때 고른 해시로 길이 0 메시지를 해시한 값의 앞 3바이트 |
| `SHA_1`                | -       | API 유효값에 있으나 계산 방법은 공식 문서에 설명 없음(미확인)   |

### 키 상태

`KeyState`는 `CREATE_IN_PROGRESS`, `CREATE_COMPLETE`, `DELETE_PENDING`, `DELETE_COMPLETE` 중 하나입니다. 요금에서 말하는 활성 키는 `CREATE_COMPLETE` 상태의 키입니다([10. 비용](#10-비용)).

[⬆ 목차로 돌아가기](#목차)

---

## 5. 키 가져오기와 내보내기

결제 업무에서는 카드사·매입사·단말 제조사 같은 상대와 키를 주고받는 일이 많습니다. 이 서비스는 표준 키 블록 방식으로 전자적 교환을 지원합니다.

| 방식     | 대상     | 설명                                         |
|----------|----------|----------------------------------------------|
| TR-31    | 대칭 키  | 이미 공유한 KEK로 키를 감싸 주고받음         |
| TR-34    | 대칭 KEK | 비대칭 키 쌍으로 KEK 자체를 처음 주고받음    |
| RSA·ECDH | 대칭 키  | 비대칭 기법으로 키를 감싸거나 공유 키를 파생 |

**원문 인용과 풀이**

> "symmetric (ANSI TR-31) and asymmetric (ANSI TR-34, RSA, ECDH) cryptographic techniques"
> — [AWS Payment Cryptography FAQs](https://aws.amazon.com/payment-cryptography/faqs/) (일부 발췌)

보통 TR-34로 KEK를 먼저 교환하고, 그 KEK로 실제 업무 키를 TR-31 키 블록에 담아 주고받는 순서입니다. 키 블록에는 키 용도 같은 속성이 함께 묶여 다른 용도로 쓰이지 않게 합니다.

> "You are responsible for management of any key material before import or after export"
> — [AWS Payment Cryptography FAQs](https://aws.amazon.com/payment-cryptography/faqs/) (일부 발췌)

서비스 밖에 있는 동안의 키 관리는 사용자 책임입니다. 가져오기 전과 내보낸 뒤의 키 보관·전달 절차는 자체 통제로 관리합니다.

- 키를 만들 때 `--exportable` 여부를 정하며, 이 값도 생성 뒤 바꿀 수 없습니다.
- 요금표에는 물리적 키 교환(Physical Key Exchange) 옵션이 따로 있습니다([10. 비용](#10-비용)).

[⬆ 목차로 돌아가기](#목차)

---

## 6. 주요 데이터 작업

데이터 영역 API의 작업 이름과 용도입니다(2026-12-15 API 목록 기준).

| 작업                                            | 용도                                      |
|-------------------------------------------------|-------------------------------------------|
| `EncryptData` / `DecryptData` / `ReEncryptData` | 데이터 암호화·복호화·다른 키로 재암호화   |
| `TranslatePinData`                              | 암호화된 PIN 블록을 다른 키·형식으로 변환 |
| `GeneratePinData` / `VerifyPinData`             | PIN·PIN 검증값 생성과 검증                |
| `GenerateCardValidationData`                    | CVV·CVV2·dCVV·CSC 생성                    |
| `VerifyCardValidationData`                      | 위 값 검증                                |
| `GenerateMac` / `VerifyMac`                     | MAC 생성·검증                             |
| `VerifyAuthRequestCryptogram`                   | EMV 칩 카드 ARQC 검증, ARPC 생성          |
| `GenerateAuthRequestCryptogram`                 | 인증 요청 암호문 생성                     |
| `GenerateMacEmvPinChange`                       | EMV PIN 변경용 MAC 생성                   |
| `TranslateKeyMaterial`                          | 키 자료 변환                              |
| `GenerateAs2805KekValidation`                   | AS2805 KEK 검증값 생성                    |

**원문 인용과 풀이**

> "PIN data never enters or leaves AWS Payment Cryptography in clear text"
> — [TranslatePinData](https://docs.aws.amazon.com/payment-cryptography/latest/DataAPIReference/API_TranslatePinData.html) (일부 발췌)

PIN 변환은 HSM 경계 안에서만 일어나고 평문 PIN이 서비스 밖으로 나오지 않습니다. 예를 들어 단말의 DUKPT 키로 암호화된 PIN 블록을 받아 카드 네트워크로 보낼 PEK 기준 PIN 블록으로 바꿉니다.

> "Verifies Authorization Request Cryptogram (ARQC) for a EMV chip payment card authorization."
> — [VerifyAuthRequestCryptogram](https://docs.aws.amazon.com/payment-cryptography/latest/DataAPIReference/API_VerifyAuthRequestCryptogram.html)

EMV 칩 거래에서 카드가 만든 ARQC를 발급사 쪽에서 검증하는 작업입니다. 필요하면 응답 암호문(ARPC)도 함께 만듭니다.

`GenerateAuthRequestCryptogram`·`TranslateKeyMaterial`·`GenerateAs2805KekValidation`의 세부 용도는 각 API 문서와 대조하지 않았습니다(미확인). 표의 설명은 작업 이름 수준입니다.

[⬆ 목차로 돌아가기](#목차)

---

## 7. 사용 사례

| 역할                     | 대표 작업                                                 |
|--------------------------|-----------------------------------------------------------|
| 매입사·결제 대행사       | 단말에서 받은 PIN 블록 변환(`TranslatePinData`), MAC 검증 |
| 발급사                   | CVV·CVV2 생성·검증, PIN 검증, ARQC 검증                   |
| 네트워크·스위치·프로세서 | 기관 사이 PIN 변환, 파트너와 키 교환                      |

**원문 인용과 풀이**

> "processes credit, debit, and stored-value card payments"
> — [AWS Payment Cryptography FAQs](https://aws.amazon.com/payment-cryptography/faqs/) (일부 발췌)

FAQ는 신용·직불·선불 카드 결제를 처리하는 결제 서비스 사업자나 프로세서를 대상으로 설명합니다. 위 표의 역할 구분은 사용자 가이드의 대상 고객 목록과 데이터 작업을 묶어 정리한 것이며, 역할별 권장 구성은 공식 사용자 가이드의 사용 사례 장에서 확인합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 8. CLI 예시

아래 명령은 AWS CLI 참조와 사용자 가이드 예시를 기준으로 썼으며 실제 계정에서 실행해 보지 않았습니다. `<...>`는 자리표시자이며 `<PAN>`에는 시험용 카드 번호만 씁니다.

### CVV·CVV2용 키 생성(제어 영역)

```bash
aws payment-cryptography create-key --exportable \
    --key-attributes KeyAlgorithm=TDES_2KEY,KeyUsage=TR31_C0_CARD_VERIFICATION_KEY,KeyClass=SYMMETRIC_KEY,KeyModesOfUse='{Generate=true,Verify=true}'
```

응답에는 `KeyArn`, `KeyCheckValue`, `KeyState`(`CREATE_COMPLETE`)가 들어 있습니다.

### 키 목록과 메타데이터 조회

```bash
aws payment-cryptography list-keys --key-state CREATE_COMPLETE

aws payment-cryptography get-key \
    --key-identifier alias/<별칭>
```

`get-key`는 속성·상태·KCV 같은 메타데이터만 돌려주고 키 자료는 돌려주지 않습니다.

### CVV2 생성(데이터 영역)

```bash
aws payment-cryptography-data generate-card-validation-data \
    --key-identifier arn:aws:payment-cryptography:<리전>:<계정 12자리 ID>:key/<키 ID> \
    --primary-account-number <PAN> \
    --generation-attributes CardVerificationValue2={CardExpiryDate=<MMYY>}
```

응답의 `ValidationData`가 생성된 CVV2입니다. 길이는 `--validation-data-length`로 정하며 기본값은 3입니다. 실제 카드 번호는 문서·로그·명령 기록에 남기지 않습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 9. 규정 준수

**원문 인용과 풀이**

> "designed to meet applicable industry rules including PCI PIN, PCI P2PE, and PCI DSS"
> — [What is AWS Payment Cryptography?](https://docs.aws.amazon.com/payment-cryptography/latest/userguide/what-is.html) (일부 발췌)

서비스가 결제 업계 규칙인 PCI PIN, PCI P2PE, PCI DSS를 충족하도록 설계됐다는 설명입니다. FAQ는 여기에 PCI 3-D Secure(3DS)를 함께 적습니다.

- "설계됐다"는 서비스 쪽 설명입니다. 사용자의 결제 시스템 전체가 인증을 받는 것은 아니며, 자체 범위의 평가는 따로 받아야 합니다.
- 각 표준의 인증서·증명 문서 위치와 최신 상태는 확인하지 못했습니다(미확인). AWS Artifact 등 공식 경로에서 확인합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 10. 비용

요금은 활성 키 수와 API 호출 수 두 가지로 정해집니다.

| 항목           | 과금 기준                                                                           | 요금표 예시의 단가     |
|----------------|-------------------------------------------------------------------------------------|------------------------|
| 활성 키        | 키 1개당 월(시간 단위 계산)                                                         | $1.00                  |
| API 호출       | 1만 건 단위                                                                         | $2.00(대량 구간 $0.75) |
| 물리적 키 교환 | 교환하는 키 1개당 1회(미국 내 AWS 시설에서 진행, 지원 요청이나 계정 팀을 통해 신청) | $3,000                 |

**원문 인용과 풀이**

> "There is no upfront commitment or minimum fee."
> — [AWS Payment Cryptography pricing](https://aws.amazon.com/payment-cryptography/pricing/)

선납이나 최소 요금 없이 쓴 만큼만 냅니다.

> "Active keys are billed on a pro-rated basis in one hour increments."
> — [AWS Payment Cryptography pricing](https://aws.amazon.com/payment-cryptography/pricing/)

활성 키는 `KeyState`가 `CREATE_COMPLETE`인 키이며 시간 단위로 나눠 계산합니다. 만들었거나 가져온 키가 이 상태에 있는 동안 과금됩니다.

> "100,000 API calls at $2.00 per 10,000 API calls"
> — [AWS Payment Cryptography pricing](https://aws.amazon.com/payment-cryptography/pricing/) (예시 1, 일부 발췌)

API 단가는 요금표의 계산 예시에 나옵니다. 대량 예시는 일정 건수를 넘는 호출에 1만 건당 $0.75를 적용하지만, 구간 경계는 명시 문장이나 구간 정의 표로는 확인하지 못했고, 대량 예시로 보면 월 2,000만 건입니다([12. 확인 범위](#12-확인-범위)).

- 요금표에서 무료 사용 구간은 확인하지 못했습니다.
- 리전별 단가 차이는 요금표에 따로 나오지 않았습니다. 다중 리전 예시는 두 리전에 같은 단가를 씁니다.
- 실제 청구 전에는 요금표와 AWS Pricing Calculator에서 최신 값을 확인합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 11. 리전과 할당량

AWS 일반 참조의 endpoint 목록(2026-12-21 확인)에서 제어 영역과 데이터 영역 모두 아래 17개 리전에 endpoint가 있습니다. 2026-12-15 확인 때의 16개에 뉴질랜드(`ap-southeast-6`)가 더해졌습니다.

| 지역          | 리전 코드                                                                                                            |
|---------------|----------------------------------------------------------------------------------------------------------------------|
| 미국          | `us-east-1`, `us-east-2`, `us-west-2`                                                                                |
| 캐나다·남미   | `ca-central-1`, `sa-east-1`                                                                                          |
| 유럽          | `eu-central-1`, `eu-west-1`, `eu-west-2`, `eu-west-3`                                                                |
| 아시아·태평양 | `ap-northeast-1`, `ap-northeast-3`, `ap-south-1`, `ap-south-2`, `ap-southeast-1`, `ap-southeast-2`, `ap-southeast-6` |
| 아프리카      | `af-south-1`                                                                                                         |

- 같은 목록에 서울 리전(`ap-northeast-2`)은 없었습니다. 지원 리전은 늘어날 수 있으므로 사용 전에 다시 확인합니다.
- 키는 리전 단위 자원입니다. 다른 리전에서 같은 키를 쓰려면 다중 리전 키 복제를 검토합니다.

### 기본 할당량

| 항목                        | 기본값(리전당) | 조정 |
|-----------------------------|----------------|------|
| 키                          | 2,000개        | 가능 |
| 별칭                        | 2,000개        | 가능 |
| 제어 영역 요청              | 초당 5건       | 가능 |
| 데이터 영역 요청(대칭 키)   | 초당 500건     | 가능 |
| 데이터 영역 요청(비대칭 키) | 초당 20건      | 가능 |

[⬆ 목차로 돌아가기](#목차)

---

## 12. 확인 범위

아래 AWS 공식 문서에서 이 문서의 인용문과 사실을 대조했습니다(2026-12-15). CLI 예시는 실제 계정에서 실행하지 않았습니다.

| 내용                                                                    | 확인 결과                                                                                         |
|-------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------|
| 서비스 정의, 대상 고객, PCI PTS HSM V3·FIPS 140-2 Level 3               | 공식 문서 원문 확인                                                                               |
| PCI PIN·P2PE·DSS 설계, FAQ의 3DS                                        | 공식 문서·FAQ 원문 확인                                                                           |
| 제어 영역·데이터 영역 작업 이름                                         | 공식 API 목록 확인                                                                                |
| KeyAlgorithm·KeyClass·KeyUsage 값                                       | 공식 API 참조 확인                                                                                |
| KCV 용도와 알고리즘별 계산 방법                                         | 공식 CLI 참조 확인                                                                                |
| TR-31·TR-34·RSA·ECDH 키 교환                                            | 공식 문서·FAQ 원문 확인                                                                           |
| `create-key`·`list-keys`·`get-key`·`generate-card-validation-data` 옵션 | 공식 CLI 참조·사용자 가이드 확인                                                                  |
| 요금 구성, 활성 키 정의, 예시 단가                                      | 공식 요금표 확인                                                                                  |
| API 단가 구간 경계                                                      | 요금표 예시 확인: 월 2,000만 건까지 1만 건당 $2.00, 넘는 분은 1만 건당 $0.75(구간 정의 표는 없음) |
| 무료 사용 구간                                                          | 요금표 확인: 무료 구간 언급 없음(선결제·최소 요금 없음만 명시)                                    |
| 리전 17개(2026-12-21 재확인), 기본 할당량                               | 공식 endpoint 문서 확인                                                                           |
| KMS·CloudHSM의 결제 전용 연산·TR-31 지원 여부                           | 미확인                                                                                            |
| 일부 데이터 작업의 세부 용도                                            | 미확인(작업 이름 수준)                                                                            |
| 표준별 인증서·증명 문서                                                 | 미확인                                                                                            |

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- AWS Payment Cryptography 소개: [docs.aws.amazon.com](https://docs.aws.amazon.com/payment-cryptography/latest/userguide/what-is.html) — ★★★☆☆
- AWS Payment Cryptography 개념: [docs.aws.amazon.com](https://docs.aws.amazon.com/payment-cryptography/latest/userguide/concepts.html) — ★★★☆☆
- 키 생성: [docs.aws.amazon.com](https://docs.aws.amazon.com/payment-cryptography/latest/userguide/create-keys.html) — ★★★☆☆
- 제어 영역 API 목록: [docs.aws.amazon.com](https://docs.aws.amazon.com/payment-cryptography/latest/APIReference/API_Operations.html) — ★★★☆☆
- 데이터 영역 API 목록: [docs.aws.amazon.com](https://docs.aws.amazon.com/payment-cryptography/latest/DataAPIReference/API_Operations.html) — ★★★☆☆
- KeyAttributes: [docs.aws.amazon.com](https://docs.aws.amazon.com/payment-cryptography/latest/APIReference/API_KeyAttributes.html) — ★★★☆☆
- TranslatePinData: [docs.aws.amazon.com](https://docs.aws.amazon.com/payment-cryptography/latest/DataAPIReference/API_TranslatePinData.html) — ★★★☆☆
- VerifyAuthRequestCryptogram: [docs.aws.amazon.com](https://docs.aws.amazon.com/payment-cryptography/latest/DataAPIReference/API_VerifyAuthRequestCryptogram.html) — ★★★☆☆
- AWS CLI get-key: [docs.aws.amazon.com](https://docs.aws.amazon.com/cli/latest/reference/payment-cryptography/get-key.html) — ★★★☆☆
- AWS CLI list-keys: [docs.aws.amazon.com](https://docs.aws.amazon.com/cli/latest/reference/payment-cryptography/list-keys.html) — ★★★☆☆
- AWS CLI generate-card-validation-data: [docs.aws.amazon.com](https://docs.aws.amazon.com/cli/latest/reference/payment-cryptography-data/generate-card-validation-data.html) — ★★★☆☆
- Endpoint와 할당량: [docs.aws.amazon.com](https://docs.aws.amazon.com/general/latest/gr/payment-cryptography.html) — ★★★☆☆
- AWS Payment Cryptography 요금: [aws.amazon.com](https://aws.amazon.com/payment-cryptography/pricing/) — ★★★☆☆
- AWS Payment Cryptography FAQ: [aws.amazon.com](https://aws.amazon.com/payment-cryptography/faqs/) — ★★★☆☆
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
