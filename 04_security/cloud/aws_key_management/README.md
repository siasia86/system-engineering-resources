# AWS 키 관리 (AWS Key Management)

AWS에서 암호화 키와 인증서 개인 키를 관리하는 서비스를 정리합니다. 대부분은 AWS KMS로 충분하고, 키를 고객 전용 장비나 AWS 밖에 둬야 하거나 결제·인증서처럼 용도가 정해진 경우에 다른 서비스를 고릅니다.

## 구조

```
aws_key_management/
├── aws_kms_concepts.md            # KMS keys, key policy, rotation, cost
├── aws_kms_custom_key_stores.md   # CloudHSM key store, external key store (XKS)
├── aws_cloudhsm.md                # Single-tenant HSM cluster
├── aws_payment_cryptography.md    # Payment HSM operations (PIN, CVV, EMV)
├── aws_acm_private_ca.md          # TLS certificates, private CA
└── README.md
```

## 문서 목록

| 문서                                                      | 내용                                                                      |
|-----------------------------------------------------------|---------------------------------------------------------------------------|
| [AWS KMS 개념](aws_kms_concepts.md)                       | 키 종류·유형, 키 정책과 grant, 봉투 암호화, 교체·삭제, 계정 간 사용, 비용 |
| [KMS 사용자 지정 키 저장소](aws_kms_custom_key_stores.md) | CloudHSM 키 저장소와 외부 키 저장소(XKS), 연결 상태, 운영 위험            |
| [AWS CloudHSM](aws_cloudhsm.md)                           | 단일 테넌트 HSM 클러스터, HSM 사용자, Client SDK, 백업, 비용              |
| [AWS Payment Cryptography](aws_payment_cryptography.md)   | 결제용 키 속성, TR-31·TR-34, PIN·카드 검증 작업, 규정 준수                |
| [ACM과 AWS Private CA](aws_acm_private_ca.md)             | 공개·내보내기·가져온 인증서, 사설 CA, 해지, 만료 감시                     |

## 선택 기준

| 요구 사항                                         | 선택                     | 이유                                          |
|---------------------------------------------------|--------------------------|-----------------------------------------------|
| S3·EBS·RDS 등 AWS 서비스 암호화, 앱 봉투 암호화   | AWS KMS                  | 서비스 통합, 키 정책, 사용 기록, 키 1개 월 $1 |
| AWS 서비스 통합은 그대로, 키는 고객 전용 HSM에    | CloudHSM 키 저장소       | KMS API로 쓰되 키 구성 요소는 고객 클러스터   |
| 키를 AWS 밖에 둬야 하는 규제                      | 외부 키 저장소(XKS)      | 외부 키 관리자에 키를 두고 가용성은 고객 책임 |
| PKCS#11·JCE 등으로 HSM을 직접 쓰는 앱, 오라클 TDE | AWS CloudHSM             | 단일 테넌트 HSM, AWS도 키에 접근 불가         |
| 카드 결제의 PIN·CVV·EMV 연산                      | AWS Payment Cryptography | 결제 업계 표준 키 블록과 연산을 API로 제공    |
| ALB·CloudFront TLS, 사내 mTLS·사설 인증서         | ACM, AWS Private CA      | 인증서와 개인 키를 관리하고 자동 갱신         |

- S3 객체 암호화 방식(SSE-S3, SSE-KMS, DSSE-KMS, SSE-C) 비교는 [S3 버킷 생성 옵션](../../../02_infrastructure/cloud_aws/s3_bucket_create_options.md)에 있습니다.
- 계정 간 S3 업로드에서 KMS 키 정책과 비용은 [STS AssumeRole로 다른 계정 S3에 업로드하는 가이드](../../../02_infrastructure/cloud_aws/archive/s3_cross_account_assume_role_upload_guide.md)(보관 문서)의 2절·6절에 있습니다.
- 요금 단가는 리전과 시점에 따라 바뀌므로 각 문서의 비용 절과 공식 요금표에서 확인합니다.

## 관련 문서

- [시크릿 관리](../../hardening/secret_management.md) — Ansible Vault, AWS Secrets Manager, HashiCorp Vault, AWS KMS 비교
- [HashiCorp Vault 개념](../../hardening/hashicorp_vault_concepts.md) — Barrier, Shamir, Secret Engine
- [TLS/SSL](../../hardening/tls_ssl_guide.md) — 인증서, Let's Encrypt, mTLS
- [AWS 보안](../aws_security.md) — IAM, SG, WAF, GuardDuty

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
