# AWS Certificate Manager와 AWS Private CA

AWS에서 TLS 인증서와 그 개인 키를 다루는 두 서비스, AWS Certificate Manager(ACM)와 AWS Private CA를 정리합니다. ACM이 발급하는 공개 인증서, 내보내기 가능한 공개 인증서, 외부에서 가져온 인증서, Private CA가 서명하는 사설 인증서가 각각 개인 키를 어디에 두고 누가 갱신하는지 비교하고, 해지·만료 감시·비용을 함께 다룹니다. 키 관리 서비스의 기본 개념은 [AWS KMS 개념](aws_kms_concepts.md)을, TLS 자체는 [TLS/SSL 가이드](../../hardening/tls_ssl_guide.md)를 참고합니다.

## 목차

| 섹션                                                                                                                                         |
|----------------------------------------------------------------------------------------------------------------------------------------------|
| [1. 개요](#1-개요) / [2. ACM 공개 인증서](#2-acm-공개-인증서) / [3. 내보내기 가능한 공개 인증서](#3-내보내기-가능한-공개-인증서)             |
| [4. 외부 인증서 가져오기](#4-외부-인증서-가져오기) / [5. AWS Private CA](#5-aws-private-ca) / [6. 개인 키 보호 방식](#6-개인-키-보호-방식)   |
| [7. 해지: CRL과 OCSP](#7-해지-crl과-ocsp) / [8. 만료 감시](#8-만료-감시) / [9. 사용 사례별 선택](#9-사용-사례별-선택) / [10. 비용](#10-비용) |
| [11. 확인 체크리스트](#11-확인-체크리스트) / [12. 확인 범위](#12-확인-범위)                                                                  |

---

## 1. 개요

### 인증서 종류

| 종류                        | 발급 주체             | 개인 키 내보내기     | 자동 갱신         |
|-----------------------------|-----------------------|----------------------|-------------------|
| ACM 공개 인증서             | Amazon Trust Services | 불가                 | 됨(DNS 검증 조건) |
| 내보내기 가능한 공개 인증서 | Amazon Trust Services | 가능                 | 됨(배포는 직접)   |
| 가져온 인증서               | 외부 CA               | 직접 보관            | 안 됨             |
| ACM 사설 인증서             | AWS Private CA        | 가능                 | 됨(조건 있음)     |
| Private CA 직접 발급        | AWS Private CA        | CSR을 만든 쪽이 보관 | 안 됨             |

- 공개 인증서는 브라우저가 신뢰하는 인증서이고, 사설 인증서는 조직이 자기 루트 인증서를 배포한 클라이언트만 신뢰합니다.
- "Private CA 직접 발급"은 `acm-pca issue-certificate`로 CSR에 서명받는 방식입니다. 키 쌍은 CSR을 만든 쪽이 만들고 보관합니다.

### 구성도

```
                  ┌──────────────────────────────┐
                  │  AWS Private CA              │
                  │  Root CA                     │
                  │    └─ Subordinate CA         │
                  │  (CA private key in HSM)     │
                  └──────────────┬───────────────┘
                                 │ sign
               ┌─────────────────┴─────────────────┐
               v                                   v
┌──────────────────────────────┐   ┌──────────────────────────────┐
│  ACM (private certificate)   │   │  issue-certificate (CSR)     │
│  key encrypted by aws/acm    │   │  key kept by requester       │
└──────────────┬───────────────┘   └──────────────────────────────┘
               │ associate / export
               v
┌──────────────────────────────┐
│  ELB / CloudFront / API GW   │
│  or exported to host         │
└──────────────────────────────┘
```

### 지역 단위 리소스

ACM 인증서와 Private CA는 모두 리전 단위 리소스입니다. 같은 도메인을 여러 리전의 로드 밸런서에서 쓰려면 리전마다 인증서를 요청하거나 가져오며, 리전 사이에 복사할 수 없습니다.

**원문 인용과 풀이**

> "you must request or import the certificate in the US East (N. Virginia) region"
> — [What is AWS Certificate Manager?](https://docs.aws.amazon.com/acm/latest/userguide/acm-overview.html) (일부 발췌)

CloudFront에 붙일 ACM 인증서는 서비스를 어느 리전에서 운영하든 `us-east-1`에 둡니다. 이 리전의 인증서가 배포의 모든 엣지 위치로 전달됩니다.

[⬆ 목차로 돌아가기](#목차)

---

## 2. ACM 공개 인증서

ACM 공개 인증서는 Amazon Trust Services가 발급하는 도메인 검증(DV) 인증서입니다. 도메인 이름만 확인하므로 조직 이름은 인증서에 들어가지 않습니다. 새로 요청할 수 있는 키 알고리즘은 `RSA_2048`, `EC_prime256v1`, `EC_secp384r1`이며 나머지 알고리즘은 가져온 인증서용입니다.

### 도메인 검증

| 방법   | 상태                   | 자동 갱신                       |
|--------|------------------------|---------------------------------|
| DNS    | 권장                   | CNAME 레코드가 남아 있으면 자동 |
| 이메일 | 폐지 진행 중           | 기존 인증서만 별도 절차         |
| HTTP   | CloudFront 테넌트 전용 | DNS와 비슷하게 자동             |

**원문 인용과 풀이**

> "Email validation is being deprecated"
> — [Renew ACM public certificates](https://docs.aws.amazon.com/acm/latest/userguide/renew-publicly-trusted.html)

새 인증서는 DNS 검증으로 요청합니다. 이메일로 검증한 기존 인증서는 같은 문서의 이메일 갱신 절차를 따릅니다.

> "ACM public certificates are valid for 198 days."
> — [ACM public certificate characteristics](https://docs.aws.amazon.com/acm/latest/userguide/acm-certificate.html)

공개 인증서의 유효 기간은 198일입니다. 예전에 395일로 발급된 인증서는 만료 60일 전에 갱신되며 갱신본은 198일짜리입니다.

> "At 45 days prior to expiration, ACM checks for the following renewal criteria"
> — [Renewal for domains validated by DNS](https://docs.aws.amazon.com/acm/latest/userguide/dns-renewal-validation.html)

198일 인증서는 만료 45일 전에 갱신 조건을 확인합니다. 조건은 AWS 서비스가 인증서를 쓰고 있을 것과, SAN마다 ACM이 준 CNAME 레코드가 공개 DNS에서 조회될 것입니다. 갱신해도 인증서 ARN은 그대로입니다.

### 요청과 조회

```bash
# DNS 검증으로 공개 인증서 요청
aws acm request-certificate \
    --domain-name www.example.com \
    --subject-alternative-names example.com \
    --validation-method DNS \
    --region <리전>

# 검증용 CNAME과 상태 확인
aws acm describe-certificate \
    --certificate-arn <인증서 ARN> \
    --query 'Certificate.{Status:Status,NotAfter:NotAfter,DVO:DomainValidationOptions[].ResourceRecord}'

# 발급된 인증서 목록
aws acm list-certificates --certificate-statuses ISSUED
```

- `list-certificates`는 기본으로 `RSA_1024`·`RSA_2048` 인증서만 보여 줍니다. ECDSA 인증서는 `--includes` 옵션의 `keyTypes` 값으로 `EC_prime256v1` 등을 지정합니다.
- 검증은 72시간 동안 재시도한 뒤 `VALIDATION_TIMED_OUT`이 됩니다.

### 통합 서비스

공개 인증서를 바로 붙일 수 있는 서비스는 Elastic Load Balancing, CloudFront, API Gateway, App Runner, Elastic Beanstalk, Amplify, Cognito, OpenSearch Service, Network Firewall(TLS 검사) 등입니다.

> "Associating an ACM-managed certificate directly with an Amazon EC2 instance requires a Nitro Enclave."
> — [Managed automation with integrated services](https://docs.aws.amazon.com/acm/latest/userguide/acm-services.html)

EC2 인스턴스에는 Nitro Enclaves를 쓰지 않으면 일반 ACM 인증서를 직접 설치할 수 없습니다. 인스턴스에 공개 인증서가 필요하면 ACME 자동화나 다음 절의 내보내기 가능한 인증서를 씁니다.

[⬆ 목차로 돌아가기](#목차)

---

## 3. 내보내기 가능한 공개 인증서

요청할 때 `Export=ENABLED`를 지정한 공개 인증서는 인증서, 체인, 개인 키를 내보내 EC2·컨테이너·온프레미스 서버에서 쓸 수 있습니다. 검증은 DNS로 합니다.

**원문 인용과 풀이**

> "You cannot update the value of `Export` after the the certificate is created."
> — [AWS CLI: request-certificate](https://docs.aws.amazon.com/cli/latest/reference/acm/request-certificate.html)

내보내기 여부는 요청 시점에만 정합니다. 이미 발급된 일반 공개 인증서를 나중에 내보내기 가능으로 바꿀 수 없습니다.

> "ACM renews certificates set to expire 45 days before their expiration date."
> — [ACM exportable public certificates](https://docs.aws.amazon.com/acm/latest/userguide/acm-exportable-certificates.html)

ACM이 갱신본을 만들어도 서버에 다시 배포하는 일은 사용자 몫입니다. `ACM Certificate Available` 이벤트를 받아 배포를 자동화합니다.

```bash
# 내보내기 가능한 공개 인증서 요청
aws acm request-certificate \
    --domain-name app.example.com \
    --validation-method DNS \
    --options Export=ENABLED

# 내보내기 (암호 문구(passphrase)는 줄바꿈 없는 파일로 전달)
aws acm export-certificate \
    --certificate-arn <인증서 ARN> \
    --passphrase fileb://<암호 문구 파일>
```

- 내보낸 개인 키는 암호 문구로 암호화된 PEM입니다. 서버에 둘 때 파일 권한과 보관 위치를 따로 관리합니다.
- 키가 유출됐다고 의심되면 ACM의 해지 기능을 씁니다. 해지는 내보낸 인증서에만 할 수 있습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 4. 외부 인증서 가져오기

외부 CA에서 받은 인증서를 ACM에 가져와 통합 서비스에 붙일 수 있습니다. EV·OV 인증서처럼 ACM이 발급하지 않는 종류가 필요할 때 씁니다.

**원문 인용과 풀이**

> "ACM does not provide managed renewal for imported certificates."
> — [Import certificates into ACM](https://docs.aws.amazon.com/acm/latest/userguide/import-certificate.html)

가져온 인증서는 자동 갱신이 없습니다. 외부 CA에서 새 인증서를 받은 뒤 `--certificate-arn`에 기존 ARN을 지정해 다시 가져오면 서비스 연결이 유지됩니다.

> "The private key must be unencrypted."
> — [AWS CLI: import-certificate](https://docs.aws.amazon.com/cli/latest/reference/acm/import-certificate.html)

가져올 개인 키는 암호 문구 없는(암호화하지 않은) PEM이어야 하고 크기는 5KB 이하입니다. 가져온 뒤 ACM은 이 키를 `aws/acm` KMS 키로 암호화해 저장합니다([6. 개인 키 보호 방식](#6-개인-키-보호-방식)).

```bash
aws acm import-certificate \
    --certificate fileb://certificate.pem \
    --certificate-chain fileb://chain.pem \
    --private-key fileb://private_key.pem
```

- 작업이 끝나면 평문 개인 키 파일을 작업 위치에서 지웁니다.
- 다시 가져올 때는 태그를 붙일 수 없습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 5. AWS Private CA

AWS Private CA는 루트 CA와 하위 CA로 이루어진 사설 CA 계층을 직접 운영하지 않고 만들게 해 줍니다. 공식 문서는 TLS 통신, 사용자·장치·API·IoT 장치 인증, 코드 서명, OCSP를 사용 예로 듭니다.

### CA 계층

| 단계 | 내용                                                          |
|------|---------------------------------------------------------------|
| 1    | `create-certificate-authority`로 `ROOT` CA 생성               |
| 2    | CA의 CSR을 받아 `RootCACertificate/V1` 템플릿으로 자체 서명   |
| 3    | `import-certificate-authority-certificate`로 설치 → `ACTIVE`  |
| 4    | `SUBORDINATE` CA를 만들고 상위 CA로 서명해 같은 방식으로 설치 |
| 5    | 하위 CA로 최종 인증서 발급                                    |

루트 CA는 하위 CA 서명에만 쓰고, 일상 발급은 하위 CA가 맡도록 나누는 것이 일반적인 구성입니다. 하위 CA 인증서의 경로 길이(path length)가 0이면 그 CA는 최종 인증서만 발급할 수 있습니다.

### CA 모드

| 모드                      | 최대 유효 기간 | 해지 설정      | ACM 발급 |
|---------------------------|----------------|----------------|----------|
| `GENERAL_PURPOSE`(기본)   | 제한 없음      | 보통 함께 설정 | 가능     |
| `SHORT_LIVED_CERTIFICATE` | 7일            | 생략 가능      | 불가     |
| `SERVICE_AFFILIATED`      | 서비스가 정함  | 서비스가 정함  | 미확인   |

**원문 인용과 풀이**

> "You can't change the usage mode after you create the CA."
> — [AWS CLI: create-certificate-authority](https://docs.aws.amazon.com/cli/latest/reference/acm-pca/create-certificate-authority.html)

모드는 생성할 때 한 번 정합니다. 단기 인증서로 바꾸려면 새 CA를 만듭니다.

> "AWS Certificate Manager cannot issue certificates signed by a private CA with short-lived mode."
> — [Understand AWS Private CA CA modes](https://docs.aws.amazon.com/privateca/latest/userguide/short-lived-certificates.html)

단기 인증서 모드 CA는 ACM 사설 인증서를 발급하지 못하므로, 로드 밸런서에 붙일 사설 인증서가 필요하면 범용 모드 CA를 씁니다. 같은 문서는 단기 인증서 모드 CA가 계층의 마지막 CA여야 한다고 설명합니다.

### CLI 예시

```bash
# 루트 CA 생성 (ca_config.json에 KeyAlgorithm·SigningAlgorithm·Subject)
aws acm-pca create-certificate-authority \
    --certificate-authority-configuration file://ca_config.json \
    --revocation-configuration file://revoke_config.json \
    --certificate-authority-type ROOT \
    --usage-mode GENERAL_PURPOSE

# 하위 CA로 최종 인증서 발급 (CSR과 개인 키는 요청자가 준비)
aws acm-pca issue-certificate \
    --certificate-authority-arn <하위 CA ARN> \
    --csr fileb://server.csr \
    --signing-algorithm SHA256WITHRSA \
    --validity Value=30,Type=DAYS

# 발급된 인증서와 체인 받기
aws acm-pca get-certificate \
    --certificate-authority-arn <하위 CA ARN> \
    --certificate-arn <발급 인증서 ARN> \
    --output json
```

- `issue-certificate`의 서명 알고리즘 계열(RSA·ECDSA)은 CA 개인 키의 계열과 같아야 합니다.
- `--template-arn`을 생략하면 `EndEntityCertificate/V1` 템플릿을 씁니다. 하위 CA 인증서나 다른 용도는 공식 템플릿 목록에서 고릅니다.
- `--validity`의 만료일은 발급 CA 인증서의 만료일을 넘을 수 없습니다.

### ACM 사설 인증서

ACM에서 `--certificate-authority-arn`을 지정해 요청하면 Private CA가 서명한 사설 인증서가 ACM에 생깁니다. 도메인 검증은 필요 없고, 통합 서비스에 붙이거나 `export-certificate`로 내보낼 수 있습니다.

```bash
aws acm request-certificate \
    --domain-name api.internal.example.com \
    --certificate-authority-arn <하위 CA ARN>
```

ACM으로 요청한 사설 인증서는 내보냈거나 서비스에 연결돼 있으면 관리형 갱신 대상입니다. Private CA의 `issue-certificate`로 직접 발급한 인증서는 갱신 대상이 아닙니다.

[⬆ 목차로 돌아가기](#목차)

---

## 6. 개인 키 보호 방식

| 대상                          | 보관 위치                      | 사용자가 꺼낼 수 있나       |
|-------------------------------|--------------------------------|-----------------------------|
| ACM 인증서 개인 키            | ACM, `aws/acm` KMS 키로 암호화 | 내보내기 가능 인증서만      |
| Private CA의 CA 개인 키       | AWS 관리형 HSM                 | 미확인(공식 문서 문구 없음) |
| `issue-certificate` 인증서 키 | CSR을 만든 쪽                  | 요청자가 보관               |

**원문 인용과 풀이**

> "uses AWS Key Management Service (AWS KMS) to help protect the private key"
> — [Data protection in ACM](https://docs.aws.amazon.com/acm/latest/userguide/data-protection.html) (일부 발췌)

ACM은 리전에서 처음 인증서를 요청하거나 가져올 때 `aws/acm` 별칭의 AWS 관리형 KMS 키를 만듭니다. 이 키는 계정·리전마다 하나이며 그 안의 모든 인증서 개인 키를 암호화합니다.

> "ACM stores only an encrypted version of the private key"
> — [Data protection in ACM](https://docs.aws.amazon.com/acm/latest/userguide/data-protection.html) (일부 발췌)

ACM은 개인 키를 평문으로 저장하지 않습니다. 인증서를 통합 서비스에 연결하면 ACM이 암호화된 키를 서비스에 보내고, KMS grant를 만들어 그 서비스가 키를 복호화하게 합니다. 연결을 끊으면 grant가 회수됩니다. 이 grant를 지우면 해당 서비스에서 인증서가 동작하지 않습니다.

> "stored in AWS managed hardware security modules (HSMs)"
> — [Data protection in AWS Private CA](https://docs.aws.amazon.com/privateca/latest/userguide/data-protection.html) (일부 발췌)

Private CA의 CA 개인 키는 AWS가 관리하는 HSM에 보관되며, 같은 문서는 이 HSM이 FIPS PUB 140-3 Level 3 요구 사항을 따른다고 설명합니다. `create-certificate-authority`의 `--key-storage-security-standard` 기본값은 `FIPS_140_2_LEVEL_3_OR_HIGHER`이며 일부 리전은 `CCPC_LEVEL_1_OR_HIGHER`를 지정해야 합니다.

KMS의 키 정책·grant 개념은 [AWS KMS 개념](aws_kms_concepts.md)을 참고합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 7. 해지: CRL과 OCSP

Private CA는 CRL, OCSP, 또는 둘 다를 설정할 수 있습니다. 생성 시 설정하지 않았어도 나중에 `update-certificate-authority`로 켤 수 있습니다.

| 항목            | CRL                               | OCSP                           |
|-----------------|-----------------------------------|--------------------------------|
| 배포 위치       | 지정한 S3 버킷                    | AWS 관리형 응답 서버           |
| 반영 시간       | 해지 후 약 30분                   | 최대 60분                      |
| 클라이언트 부담 | 목록을 내려받아 처리(메모리 사용) | 연결마다 조회                  |
| 주의            | 버킷 퍼블릭 차단 시 ACL 지정 필요 | 응답 서버가 공개 인터넷에 있음 |

**원문 인용과 풀이**

> "The endpoint of the managed OCSP service is accessible on the public internet."
> — [Plan your certificate revocation method](https://docs.aws.amazon.com/privateca/latest/userguide/revocation-setup.html)

관리형 OCSP를 켜면 발급 인증서의 AIA 확장에 응답 서버 URL이 들어갑니다. 공개 엔드포인트를 원하지 않으면 OCSP 서버를 직접 운영해야 합니다.

- 5절 예시의 `revoke_config.json`에는 `CrlConfiguration`(`Enabled`·`ExpirationInDays`·`S3BucketName`·`S3ObjectAcl`)과 `OcspConfiguration`(`Enabled`)을 둡니다.
- `S3ObjectAcl`의 기본값은 `PUBLIC_READ`입니다. S3 퍼블릭 액세스 차단을 켠 계정에서는 `BUCKET_OWNER_FULL_CONTROL`을 지정하지 않으면 CA 생성이 실패합니다. 이때 클라이언트가 CRL을 받을 다른 경로를 마련합니다.
- 버킷 정책은 Private CA가 CRL을 쓸 수 있게 허용해야 합니다.
- 단기 인증서는 해지 알림이 퍼지는 시간과 만료 시간이 비슷해 해지 설정 없이 운영하는 방식입니다.

[⬆ 목차로 돌아가기](#목차)

---

## 8. 만료 감시

| 수단                                      | 대상                    | 시점                                       |
|-------------------------------------------|-------------------------|--------------------------------------------|
| CloudWatch `DaysToExpiry`                 | 만료 전 모든 ACM 인증서 | 하루 두 번 게시                            |
| `ACM Certificate Approaching Expiration`  | 공개·사설·가져온 인증서 | 공개 30일 전, 사설·가져온 45일 전부터 매일 |
| `ACM Certificate Renewal Action Required` | ACM 발급 인증서         | 자동 갱신 실패 시                          |
| `ACM Certificate Expired`                 | ACM 발급 인증서         | 만료 시(가져온 인증서 제외)                |
| `ACM Certificate Available`               | 발급·갱신·가져오기 완료 | 사용 가능해질 때                           |

**원문 인용과 풀이**

> "ACM publishes this metric twice per day for every certificate until expiration"
> — [Supported CloudWatch metrics](https://docs.aws.amazon.com/acm/latest/userguide/cloudwatch-metrics.html)

`AWS/CertificateManager` 네임스페이스의 `DaysToExpiry`는 `CertificateArn` 차원으로 게시됩니다. 만료 뒤에는 게시가 멈추므로 경보의 누락 데이터 처리를 함께 정합니다.

> "Certificate Expired events aren't available for imported certificates."
> — [Amazon EventBridge support for ACM](https://docs.aws.amazon.com/acm/latest/userguide/supported-events.html)

가져온 인증서는 만료 이벤트가 없으므로 `Approaching Expiration` 이벤트나 `DaysToExpiry` 경보로 감시합니다. 시작 일수는 `put-account-configuration`으로 바꿀 수 있습니다.

ACM 밖에서 쓰는 인증서까지 포함한 감시 방법은 [TLS 인증서 만료 모니터링](../../hardening/tls_certificate_expiry_monitoring.md)을 참고합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 9. 사용 사례별 선택

| 사용 사례                       | 권장                           | 이유                                        |
|---------------------------------|--------------------------------|---------------------------------------------|
| 공개 웹의 ALB·CloudFront·API GW | ACM 공개 인증서                | 무료, 자동 갱신, 키가 서비스 밖으로 안 나감 |
| EC2·온프레미스의 공개 TLS       | 내보내기 가능 인증서 또는 ACME | 서버에 키가 필요함                          |
| EV·OV 등 외부 CA 인증서         | 가져오기                       | ACM은 DV만 발급                             |
| 내부 서비스 간 mTLS             | Private CA(범용 모드)          | 내부 루트로 클라이언트·서버 인증            |
| IoT·장치 신원                   | Private CA                     | 장치별 인증서, 파티션 CRL 고려              |
| 단기 세션 인증서                | Private CA 단기 모드           | CA 월 요금이 낮고 해지 생략 가능            |
| 코드 서명                       | Private CA(`CODE_SIGNING` EKU) | ACM 공개 인증서는 도메인 검증용             |

- ACM 공개 인증서는 도메인 이름만 확인하는 DV 인증서입니다. ACM이 코드 서명을 지원하지 않는다고 직접 적은 공식 문장은 확인하지 못했습니다([12. 확인 범위](#12-확인-범위)).
- 사설 인증서를 쓰는 클라이언트에는 사설 루트 CA 인증서를 신뢰 저장소에 배포해야 합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 10. 비용

| 항목                                    | 요금                                                                                    |
|-----------------------------------------|-----------------------------------------------------------------------------------------|
| ACM 공개 인증서(통합 서비스·내보내기)   | 인증서 요금 없음. `export-certificate` API는 계정당 월 1만 건 무료, 이후 1만 건당 $0.50 |
| ACM 사설 인증서(통합 서비스에서만 사용) | 추가 요금 없음                                                                          |
| ACM 사설 인증서 내보내기                | Private CA 인증서 요금 적용                                                             |
| Private CA 범용 모드 CA                 | CA당 월 $400                                                                            |
| Private CA 단기 인증서 모드 CA          | CA당 월 $50                                                                             |
| 범용 모드 인증서(리전별 월 발급량)      | 1~1,000개 $0.75, ~10,000개 $0.35, 그 이상 $0.001                                        |
| 단기 모드 인증서                        | 개당 $0.058                                                                             |
| OCSP                                    | 응답 생성 인증서당 월 $0.06 + 10만 건당 $0.20                                           |

**원문 인용과 풀이**

> "Public certificates are available at no additional charge"
> — [AWS Certificate Manager pricing](https://aws.amazon.com/certificate-manager/pricing/)

공개 인증서는 통합 서비스에 쓰든 내보내든 인증서 요금이 없습니다. 인증서를 붙인 로드 밸런서 등 리소스 요금은 따로 냅니다.

> "$400 per private CA per month for general-purpose mode"
> — [AWS Private CA pricing](https://aws.amazon.com/private-ca/pricing/)

Private CA는 만든 시점부터 CA마다 월 요금이 붙습니다. 루트와 하위 CA를 하나씩 두면 CA 요금이 두 개 붙습니다.

> "Private certificates whose private key you cannot access are free."
> — [What is AWS Private CA?](https://docs.aws.amazon.com/privateca/latest/userguide/PcaWelcome.html)

ELB·CloudFront·API Gateway처럼 키에 접근할 수 없는 통합 서비스에서만 쓰는 사설 인증서는 인증서 요금이 없고, CA 월 요금만 냅니다.

> "You are not charged for a private CA after you delete it."
> — [AWS Private CA pricing](https://aws.amazon.com/private-ca/pricing/)

삭제한 CA는 요금이 멈춥니다. 30일 안에 복원하면 삭제부터 복원까지의 기간도 과금됩니다. 리전마다 처음 만든 CA는 30일 동안 CA 운영 요금이 없지만, 그 기간에 발급한 인증서 요금은 냅니다.

- ACM 요금표에는 조직 단위 관리 기능(ACM 플랜 Essentials·Pro) 요금이 따로 있습니다. 이 문서는 플랜 요금을 다루지 않습니다.
- 요금은 리전과 시점에 따라 바뀌므로 위 공식 요금표에서 확인합니다(확인일 2026-12-21). ACM 요금표는 내보낼 수 있는 공개 인증서(FQDN·와일드카드)와 ACME로 발급한 공개 인증서 모두 "No additional charge"로 표시하며, API 호출은 계정당 월 export-certificate 1만 건·ACME 3만 건까지 무료이고 이후 각 1만 건당 $0.50입니다.

[⬆ 목차로 돌아가기](#목차)

---

## 11. 확인 체크리스트

| # | 항목                                     | 확인 방법                                          |
|---|------------------------------------------|----------------------------------------------------|
| 1 | CloudFront용 인증서가 `us-east-1`에 있음 | `acm list-certificates --region us-east-1`         |
| 2 | 공개 인증서가 DNS 검증이고 CNAME 유지    | `describe-certificate`의 `DomainValidationOptions` |
| 3 | 가져온 인증서의 만료 경보                | `DaysToExpiry` 경보·EventBridge 규칙               |
| 4 | 내보낸 인증서의 재배포 자동화            | `ACM Certificate Available` 이벤트 처리            |
| 5 | Private CA 모드가 용도와 맞음            | `acm-pca describe-certificate-authority`           |
| 6 | CRL 버킷 정책과 퍼블릭 차단 설정         | `S3ObjectAcl`·버킷 정책 대조                       |
| 7 | 쓰지 않는 CA 삭제                        | CA 목록과 월 요금 대조                             |
| 8 | `aws/acm` KMS grant를 임의로 지우지 않음 | 운영 절차 확인                                     |

[⬆ 목차로 돌아가기](#목차)

---

## 12. 확인 범위

아래 AWS 공식 문서·요금표·CLI 참조에서 이 문서의 인용문과 수치를 원문과 대조했습니다(대조 2026-12-15). 명령 예시는 CLI 참조의 구문과 대조했으며 실제 계정에서 실행하지 않았습니다.

| 내용                                                                                                            | 확인 결과                       |
|-----------------------------------------------------------------------------------------------------------------|---------------------------------|
| CloudFront용 인증서 `us-east-1`, 리전 간 복사 불가                                                              | 공식 문서 원문 확인             |
| 공개 인증서 198일, 요청 가능 키 알고리즘, DV                                                                    | 공식 문서 원문 확인             |
| DNS 갱신 45일 전 확인, 395일 인증서 60일 전, 이메일 검증 폐지 진행                                              | 공식 문서 원문 확인             |
| 내보내기 가능 인증서: 요청 시 `Export=ENABLED`, 이후 변경 불가, 인증서 요금 없음(내보내기 API 호출 요금은 별도) | 공식 문서·CLI 참조 확인         |
| 가져온 인증서 자동 갱신 없음, 평문 키·5KB 제한                                                                  | 공식 문서·CLI 참조 확인         |
| ACM 개인 키를 `aws/acm` KMS 키로 암호화, grant 방식                                                             | 공식 문서 원문 확인             |
| Private CA 키를 AWS 관리형 HSM(FIPS 140-3 Level 3)에 보관                                                       | 공식 문서 원문 확인             |
| Private CA의 CA 개인 키를 사용자가 꺼낼 수 없다는 명시 문장                                                     | 미확인                          |
| CA 모드 3종, 단기 7일, 모드 변경 불가, 단기 모드 ACM 발급 불가                                                  | 공식 문서·CLI 참조 확인         |
| 서비스 연계 CA에서 ACM 사설 인증서 발급 가능 여부                                                               | 미확인                          |
| CRL 약 30분·OCSP 최대 60분, OCSP 공개 엔드포인트, `S3ObjectAcl` 기본값                                          | 공식 문서·CLI 참조 확인         |
| `DaysToExpiry` 하루 2회, EventBridge 이벤트 종류와 시작 일수                                                    | 공식 문서 원문 확인             |
| ACM·Private CA 요금, 30일 무료 체험, 삭제 후 과금 중지                                                          | 공식 요금표 원문 확인           |
| ACM 플랜(Essentials·Pro) 요금                                                                                   | 이 문서 범위 밖                 |
| ACM이 코드 서명 인증서를 발급하지 않는다는 명시 문장                                                            | 미확인(DV 인증서라는 점만 확인) |
| Private CA 코드 서명에 쓸 템플릿 이름                                                                           | 미확인                          |

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- What is AWS Certificate Manager?: [docs.aws.amazon.com](https://docs.aws.amazon.com/acm/latest/userguide/acm-overview.html) — ★★★☆☆
- ACM 공개 인증서 특성: [docs.aws.amazon.com](https://docs.aws.amazon.com/acm/latest/userguide/acm-certificate.html) — ★★★☆☆
- ACM 관리형 갱신: [docs.aws.amazon.com](https://docs.aws.amazon.com/acm/latest/userguide/managed-renewal.html) — ★★★☆☆
- ACM 공개 인증서 갱신: [docs.aws.amazon.com](https://docs.aws.amazon.com/acm/latest/userguide/renew-publicly-trusted.html) — ★★★☆☆
- ACM DNS 검증 갱신: [docs.aws.amazon.com](https://docs.aws.amazon.com/acm/latest/userguide/dns-renewal-validation.html) — ★★★☆☆
- ACM 내보내기 가능 공개 인증서: [docs.aws.amazon.com](https://docs.aws.amazon.com/acm/latest/userguide/acm-exportable-certificates.html) — ★★★☆☆
- ACM 사설 인증서 내보내기: [docs.aws.amazon.com](https://docs.aws.amazon.com/acm/latest/userguide/export-private.html) — ★★★☆☆
- ACM 인증서 가져오기: [docs.aws.amazon.com](https://docs.aws.amazon.com/acm/latest/userguide/import-certificate.html) — ★★★☆☆
- ACM 데이터 보호: [docs.aws.amazon.com](https://docs.aws.amazon.com/acm/latest/userguide/data-protection.html) — ★★★☆☆
- ACM 통합 서비스: [docs.aws.amazon.com](https://docs.aws.amazon.com/acm/latest/userguide/acm-services.html) — ★★★☆☆
- ACM CloudWatch 지표: [docs.aws.amazon.com](https://docs.aws.amazon.com/acm/latest/userguide/cloudwatch-metrics.html) — ★★★☆☆
- ACM EventBridge 이벤트: [docs.aws.amazon.com](https://docs.aws.amazon.com/acm/latest/userguide/supported-events.html) — ★★★☆☆
- What is AWS Private CA?: [docs.aws.amazon.com](https://docs.aws.amazon.com/privateca/latest/userguide/PcaWelcome.html) — ★★★☆☆
- Private CA 모드: [docs.aws.amazon.com](https://docs.aws.amazon.com/privateca/latest/userguide/short-lived-certificates.html) — ★★★☆☆
- Private CA 데이터 보호: [docs.aws.amazon.com](https://docs.aws.amazon.com/privateca/latest/userguide/data-protection.html) — ★★★☆☆
- Private CA 해지 방식: [docs.aws.amazon.com](https://docs.aws.amazon.com/privateca/latest/userguide/revocation-setup.html) — ★★★☆☆
- Private CA 인증서 설치: [docs.aws.amazon.com](https://docs.aws.amazon.com/privateca/latest/userguide/PCACertInstall.html) — ★★★☆☆
- AWS CLI acm request-certificate: [docs.aws.amazon.com](https://docs.aws.amazon.com/cli/latest/reference/acm/request-certificate.html) — ★★★☆☆
- AWS CLI acm describe-certificate: [docs.aws.amazon.com](https://docs.aws.amazon.com/cli/latest/reference/acm/describe-certificate.html) — ★★★☆☆
- AWS CLI acm list-certificates: [docs.aws.amazon.com](https://docs.aws.amazon.com/cli/latest/reference/acm/list-certificates.html) — ★★★☆☆
- AWS CLI acm import-certificate: [docs.aws.amazon.com](https://docs.aws.amazon.com/cli/latest/reference/acm/import-certificate.html) — ★★★☆☆
- AWS CLI acm-pca create-certificate-authority: [docs.aws.amazon.com](https://docs.aws.amazon.com/cli/latest/reference/acm-pca/create-certificate-authority.html) — ★★★☆☆
- AWS CLI acm-pca issue-certificate: [docs.aws.amazon.com](https://docs.aws.amazon.com/cli/latest/reference/acm-pca/issue-certificate.html) — ★★★☆☆
- AWS CLI acm-pca get-certificate: [docs.aws.amazon.com](https://docs.aws.amazon.com/cli/latest/reference/acm-pca/get-certificate.html) — ★★★☆☆
- AWS Certificate Manager 요금: [aws.amazon.com](https://aws.amazon.com/certificate-manager/pricing/) — ★★★☆☆
- AWS Private CA 요금: [aws.amazon.com](https://aws.amazon.com/private-ca/pricing/) — ★★★☆☆
- [AWS KMS 개념](aws_kms_concepts.md)
- [TLS/SSL 가이드](../../hardening/tls_ssl_guide.md)
- [TLS 인증서 만료 모니터링](../../hardening/tls_certificate_expiry_monitoring.md)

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
