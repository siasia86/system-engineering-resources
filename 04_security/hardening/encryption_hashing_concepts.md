# 암호화와 해싱 개념

인프라에서 암호화, 해싱, HMAC, 전자서명을 각각 언제 쓰는지 정리합니다. 수학적 원리와 제품별 설정은 다루지 않으며, 설정 방법은 각 절에 연결한 문서에 있습니다.

## 목차

| 섹션                                                                                  |
|---------------------------------------------------------------------------------------|
| [1. 네 가지 구분](#1-네-가지-구분) / [2. 대칭 키와 비대칭 키](#2-대칭-키와-비대칭-키) |
| [3. 해시·HMAC·전자서명](#3-해시hmac전자서명) / [4. 비밀번호 저장](#4-비밀번호-저장)   |
| [5. 인프라 위치별 적용](#5-인프라-위치별-적용) / [6. 선택 기준](#6-선택-기준)         |
| [7. 키 관리](#7-키-관리) / [8. 확인 명령](#8-확인-명령)                               |
| [9. 점검표](#9-점검표) / [10. 확인 범위](#10-확인-범위)                               |

---

## 1. 네 가지 구분

가장 큰 차이는 **원문으로 되돌릴 수 있는지**와 **되돌리거나 만들 때 키가 필요한지**입니다.

| 구분          | 목적                     | 원문 복원                     | 키   | 예                     |
|---------------|--------------------------|-------------------------------|------|------------------------|
| 암호화        | 내용을 숨김(기밀성)      | 키가 있으면 가능              | 필요 | AES-256-GCM, TLS, LUKS |
| 해싱          | 같은 데이터인지 확인     | 불가                          | 없음 | SHA-256, 비밀번호 해시 |
| HMAC·전자서명 | 변조 여부와 만든 쪽 확인 | 해당 없음(원문은 그대로 보임) | 필요 | HMAC-SHA256, Ed25519   |
| 인코딩        | 전송·저장 형식 변환      | 누구나 가능                   | 없음 | Base64, URL 인코딩     |

- 해시 출력 길이는 입력 크기와 관계없이 고정입니다. SHA-256은 항상 256비트입니다.
- 해시는 되돌릴 수 없어도 추측할 수 있습니다. 전화번호처럼 경우의 수가 적은 값은 모두 대입해 원문을 찾을 수 있으므로, 단순 해시를 익명화로 보지 않습니다.
- Base64는 보안 기능이 아닙니다. 설정 파일의 값이 Base64로 보이면 평문과 똑같이 취급합니다.

> "does not provide any computational confidentiality"
> — [RFC 4648 12절](https://datatracker.ietf.org/doc/html/rfc4648#section-12) (일부 발췌)

[⬆ 목차로 돌아가기](#목차)

---

## 2. 대칭 키와 비대칭 키

| 항목      | 대칭 키                     | 비대칭 키                       |
|-----------|-----------------------------|---------------------------------|
| 키        | 암호화와 복호화에 같은 키   | 공개 키와 개인 키 한 쌍         |
| 속도      | 빠름, 큰 데이터에 적합      | 느림, 작은 데이터에만 사용      |
| 어려운 점 | 상대에게 키를 안전하게 전달 | 공개 키가 진짜 상대 것인지 확인 |
| 주된 용도 | 디스크, 파일, 통신 본문     | 키 교환, 전자서명, 인증서       |
| 예        | AES, ChaCha20               | RSA, ECDSA, Ed25519, X25519     |

실무에서는 둘을 함께 씁니다. 비대칭 키로 상대를 확인하고 공유 키를 정한 뒤, 본문은 그 대칭 키로 암호화합니다. TLS와 SSH가 이 구조입니다.

### 봉투 암호화

저장 데이터에는 키로 키를 감싸는 봉투 암호화를 많이 씁니다.

```
 Data ──(encrypt with DEK)──> Ciphertext      ─┐
                                               ├──> Storage
 DEK ───(encrypt with KEK)──> Encrypted DEK   ─┘

 KEK ── stays in KMS / HSM / Vault
```

- DEK(Data Encryption Key)는 데이터를, KEK(Key Encryption Key)는 DEK를 암호화합니다.
- 저장소가 통째로 유출되어도 KEK가 없으면 DEK를 풀 수 없습니다.
- KEK를 바꿀 때 큰 데이터를 다시 암호화하지 않고 DEK만 다시 감쌀 수 있습니다.

AWS에서의 흐름과 명령은 [AWS KMS 개념의 봉투 암호화](../cloud/aws_key_management/aws_kms_concepts.md#5-봉투-암호화)에 있습니다.

### 운영 모드

같은 AES라도 블록을 이어 붙이는 방식(운영 모드)에 따라 안전성이 달라집니다.

| 모드     | 변조 검출 | 판단                                                         |
|----------|-----------|--------------------------------------------------------------|
| GCM, CCM | 됨        | 우선 사용. 같은 키로 nonce를 다시 쓰지 않아야 함             |
| CTR, CBC | 안 됨     | GCM을 쓸 수 없을 때만 사용하고 HMAC 등을 따로 붙임           |
| XTS      | 안 됨     | 디스크 암호화 전용                                           |
| ECB      | 안 됨     | 쓰지 않음. 같은 평문 블록이 같은 암호문이 되어 패턴이 드러남 |

NIST는 2026-12-09에 공개한 SP 800-38A 개정 초안에서 ECB를 기밀성 모드 승인 대상에서 뺐습니다. 초안이며 의견 수렴은 2027-01-29까지입니다.

[⬆ 목차로 돌아가기](#목차)

---

## 3. 해시·HMAC·전자서명

셋 다 무결성 확인에 쓰지만 막을 수 있는 상황이 다릅니다.

| 방식          | 전송 중 손상 | 공격자의 변조                 | 만든 쪽 확인                 | 검증하는 쪽에 필요한 것          |
|---------------|--------------|-------------------------------|------------------------------|----------------------------------|
| 해시(SHA-256) | 검출         | 해시 값도 함께 바꾸면 못 막음 | 안 됨                        | 믿을 수 있는 경로로 받은 해시 값 |
| HMAC          | 검출         | 검출                          | 키를 공유한 쪽 중 하나까지만 | 같은 비밀 키                     |
| 전자서명      | 검출         | 검출                          | 개인 키를 가진 쪽            | 공개 키                          |

- **체크섬의 한계**: 파일과 `SHA256SUMS`를 같은 서버에서 받으면, 그 서버를 장악한 공격자는 둘 다 바꿀 수 있습니다. 해시 값은 다른 경로에서 받거나 서명된 것을 씁니다.
- **HMAC의 한계**: 검증하는 쪽도 같은 키로 값을 만들 수 있어, 둘 중 누가 만들었는지 제3자에게 증명하지 못합니다. 웹훅 검증처럼 양쪽이 서로 믿는 경우에 맞습니다.
- **서명의 한계**: 서명은 누가 만들었고 바뀌지 않았다는 것만 보여 줍니다. 내용에 취약점이 없다는 뜻은 아니며, 내용을 숨기지도 않습니다.

### 해시 알고리즘 상태

| 알고리즘               | 새로 쓸 때  | 설명                                                                        |
|------------------------|-------------|-----------------------------------------------------------------------------|
| SHA-256·384·512, SHA-3 | 사용        | NIST 승인 해시                                                              |
| SHA-1                  | 쓰지 않음   | NIST는 2030-12-31까지 사용을 끝내도록 권고                                  |
| MD5                    | 쓰지 않음   | 같은 해시가 나오는 다른 파일을 만들 수 있음. 우연한 손상 확인에만 남아 있음 |
| CRC32, CRC64           | 손상 확인만 | 암호학적 해시가 아니므로 변조를 막지 못함                                   |

[⬆ 목차로 돌아가기](#목차)

---

## 4. 비밀번호 저장

로그인 비밀번호는 원문이 필요 없으므로 암호화하지 않고 해싱합니다. 다만 SHA-256 같은 범용 해시는 너무 빨라서 유출된 해시에 대한 대입 공격이 쉽습니다. 일부러 느리고 메모리를 많이 쓰는 비밀번호 전용 해시를 씁니다.

| 방식               | OWASP 최소 설정               | 선택                                    |
|--------------------|-------------------------------|-----------------------------------------|
| Argon2id           | 메모리 19 MiB, 반복 2, 병렬 1 | 우선 선택                               |
| scrypt             | N=2^17, r=8, p=1              | Argon2id를 쓸 수 없을 때                |
| bcrypt             | work factor 10 이상           | 기존 시스템. 입력은 72바이트까지만 반영 |
| PBKDF2-HMAC-SHA256 | 600,000회                     | FIPS 140 요구가 있을 때                 |

- **salt**: 비밀번호마다 다른 무작위 값입니다. 같은 비밀번호라도 해시가 달라지게 하며, 비밀이 아니어서 해시와 함께 저장합니다. 전용 라이브러리는 대부분 자동으로 만듭니다.
- **pepper**: 전체에 공통으로 더하는 비밀 값입니다. 해시와 같은 DB에 두지 않고 Vault나 HSM에 둡니다.
- **구분할 것**: 애플리케이션이 DB나 외부 API에 접속할 때 쓰는 비밀번호는 원문이 필요하므로 해싱할 수 없습니다. 이런 값은 [시크릿 관리](secret_management.md) 대상입니다.

Linux 계정의 해시 방식은 `/etc/shadow` 두 번째 필드의 접두사로 구분합니다.

| 접두사 | 방식                                              |
|--------|---------------------------------------------------|
| `$y$`  | yescrypt. crypt(5)가 새 해시에 권장               |
| `$2b$` | bcrypt                                            |
| `$6$`  | sha512crypt                                       |
| `$1$`  | md5crypt. 남아 있으면 비밀번호를 다시 설정해 교체 |

[⬆ 목차로 돌아가기](#목차)

---

## 5. 인프라 위치별 적용

암호화는 적용한 구간만 보호합니다. 어떤 위협을 막으려는지 먼저 정하고 위치를 고릅니다.

| 위치             | 쓰는 기술                     | 막는 것                                    | 막지 못하는 것                            |
|------------------|-------------------------------|--------------------------------------------|-------------------------------------------|
| 전송 구간        | TLS, SSH, VPN                 | 도청, 중간 변조                            | 양 끝 서버의 침해                         |
| 디스크           | LUKS, EBS 암호화              | 디스크·장비 도난, 폐기 매체 유출           | 마운트된 상태의 서버 침입                 |
| 객체 저장소      | S3 SSE-S3, SSE-KMS            | 저장 매체 유출. SSE-KMS는 키 권한까지 요구 | 객체와 키 권한을 모두 가진 자격 증명 유출 |
| DB 열            | 애플리케이션 암호화, pgcrypto | DB 파일·백업 유출                          | 키를 가진 애플리케이션의 침해             |
| 백업             | 클라이언트 측 암호화          | 백업 저장소 유출                           | 백업 전 원본의 손상·변조                  |
| 배포 파일·이미지 | SHA-256 digest, 서명          | 바꿔치기                                   | 처음부터 취약한 내용                      |
| 서버 파일        | AIDE 기준 DB                  | 변경을 알아채지 못하는 것                  | 변경 자체                                 |

### 디스크 암호화의 범위

가장 많이 오해하는 부분입니다. 서버가 켜져 파일 시스템이 마운트되어 있으면 운영체제가 평문을 보여 주므로, 침입자도 권한이 있으면 평문을 읽습니다.

> "This does not protect against attacks while the file system is mounted"
> — [PostgreSQL Encryption Options](https://www.postgresql.org/docs/current/encryption-options.html) (일부 발췌)

`pgcrypto`처럼 DB 서버에서 복호화하면 복호화하는 동안 키와 평문이 DB 서버에 있습니다. DB 관리자도 믿지 않아야 하는 값은 클라이언트에서 암호화합니다.

### S3 ETag와 무결성

ETag를 항상 MD5로 보고 비교하면 안 됩니다. SSE-KMS·SSE-C 객체와 멀티파트 업로드 객체의 ETag는 MD5가 아닙니다. 무결성은 S3의 체크섬 기능(SHA-256, CRC64NVME 등)이나 업로드 전에 따로 저장한 SHA-256으로 확인합니다.

### 관련 문서

| 위치                | 문서                                                                                                                                                                       |
|---------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 전송 구간           | [TLS/SSL 가이드](tls_ssl_guide.md), [SSH 보안](ssh_security.md), [VPN 프로토콜 개념](../../01_fundamentals/networking/vpn_protocol_concepts.md)                            |
| 객체 저장소         | [S3 서버 측 암호화 개념](../../02_infrastructure/cloud_aws/s3_server_side_encryption_concepts.md)                                                                          |
| 백업                | [S3 백업 팁](../../02_infrastructure/cloud_aws/s3_backup_tips.md), [백업 도구 비교](../../02_infrastructure/storage/backup_tools_comparison.md)                            |
| 설정 파일의 비밀 값 | [SOPS](../../02_infrastructure/iac/sops.md), [Ansible Vault](../../02_infrastructure/iac/ansible_vault.md), [Kubernetes 비밀값](../cloud/kubernetes_secrets_management.md) |
| 배포 파일·이미지    | [컨테이너 이미지 승격](../../02_infrastructure/containers/container_image_promotion.md), [Windows 코드 서명](windows_code_signing_guide.md)                                |
| 서버 파일           | [AIDE 파일 무결성 감시](aide_file_integrity_monitoring.md)                                                                                                                 |

[⬆ 목차로 돌아가기](#목차)

---

## 6. 선택 기준

```
 Need the original value later?
 ├── Yes ──> Encrypt (AES-256-GCM, key in KMS / Vault)
 └── No
     ├── Login password?           ──> Argon2id + salt
     ├── Detect accidental damage? ──> SHA-256
     └── Detect tampering?
         ├── Both sides share a key    ──> HMAC-SHA256
         └── Many or unknown verifiers ──> Digital signature
```

| 상황                           | 선택                                                | 피할 것                             |
|--------------------------------|-----------------------------------------------------|-------------------------------------|
| DB 백업을 외부 저장소에 보관   | 클라이언트 측 암호화 후 업로드, 키는 다른 곳에 보관 | 키를 백업과 같은 버킷에 저장        |
| 사용자 로그인 비밀번호         | Argon2id                                            | SHA-256 한 번, 복호화 가능한 암호화 |
| 서비스가 쓰는 DB 접속 비밀번호 | Secrets Manager, Vault                              | 소스 코드, Base64 값                |
| 내려받은 설치 파일 확인        | 배포자 서명 확인, 없으면 SHA-256 대조               | MD5만 대조                          |
| 웹훅 요청이 진짜인지 확인      | HMAC-SHA256, 상수 시간 비교                         | 출발지 IP만 확인                    |
| 대용량 파일 전송 후 손상 확인  | SHA-256                                             | 파일 크기만 비교                    |

[⬆ 목차로 돌아가기](#목차)

---

## 7. 키 관리

암호화의 안전성은 결국 키 관리에 달려 있습니다. 키가 데이터와 같은 곳에 있으면 함께 유출되고, 키를 잃으면 데이터도 잃습니다.

| 사건              | 영향                                     | 대비                                               |
|-------------------|------------------------------------------|----------------------------------------------------|
| 키 분실           | 복호화 불가, 데이터 손실과 같음          | 키를 별도 위치에 백업하고 복구를 시험              |
| 키 유출           | 그 키로 암호화한 데이터가 모두 노출 대상 | 새 키로 **데이터를 다시 암호화**하고 옛 키를 폐기  |
| KMS 키 삭제       | 그 키로 암호화한 데이터 복구 불가        | 삭제 대신 비활성화로 먼저 확인. 대기 기간은 7~30일 |
| LUKS 헤더 손상    | 볼륨 전체 데이터 손실                    | `cryptsetup luksHeaderBackup`으로 헤더를 따로 보관 |
| 서명 개인 키 유출 | 공격자가 정상 파일처럼 서명 가능         | 인증서 폐기, 새 키로 다시 서명                     |

- **교체와 재암호화는 다릅니다.** AWS KMS의 키 교체는 새로 암호화할 때 쓰는 키 자료만 바꾸며, 이미 저장한 데이터와 데이터 키는 다시 암호화하지 않습니다. 유출 대응이라면 교체만으로 끝나지 않습니다.
- **교체 시점**: 유출이 의심될 때, 정한 사용 기간이 지났을 때, 운영 모드의 사용 한도에 가까워졌을 때입니다.
- **LUKS 헤더 백업도 비밀입니다.** 백업 당시의 비밀번호로 열 수 있으므로, 비밀번호를 바꾼 뒤에도 옛 헤더 백업이 남아 있으면 옛 비밀번호가 통합니다.

키 보관 서비스별 구성은 [AWS KMS 개념](../cloud/aws_key_management/aws_kms_concepts.md), [AWS CloudHSM](../cloud/aws_key_management/aws_cloudhsm.md), [HashiCorp Vault 개념](hashicorp_vault_concepts.md), [시크릿 관리](secret_management.md)에 있습니다.

### 양자 내성 전환

RSA와 타원 곡선 같은 공개 키 방식은 충분히 큰 양자 컴퓨터가 나오면 깨질 수 있습니다. 지금 수집한 통신을 나중에 푸는 공격이 가능하므로, 오래 비밀로 지킬 데이터는 키 교환부터 살핍니다.

- NIST는 2024년 8월 ML-KEM(FIPS 203, 키 교환), ML-DSA(FIPS 204, 서명), SLH-DSA(FIPS 205, 서명)를 표준으로 냈습니다.
- NIST는 양자 공격에 취약한 알고리즘을 2035년까지 표준에서 제거할 계획입니다. 전환 지침 IR 8547은 2026-10-27에 최종본이 나왔습니다.
- 인프라에서 먼저 할 일은 TLS·SSH·VPN·인증서가 어떤 알고리즘을 쓰는지 목록으로 만드는 것입니다.

[⬆ 목차로 돌아가기](#목차)

---

## 8. 확인 명령

Ubuntu 24.04, OpenSSL 3.0.13, GnuPG 2.4.4에서 실행해 확인했습니다. `backup.tar`는 예시 파일입니다.

### 해시로 손상 확인

```bash
sha256sum backup.tar > backup.tar.sha256
sha256sum -c backup.tar.sha256
```

정상이면 `backup.tar: OK`, 내용이 바뀌었으면 `backup.tar: FAILED`가 나오고 종료 코드는 1입니다.

### HMAC 만들기

키를 명령줄 인자로 주면 프로세스 목록에 보일 수 있으므로 파일에서 읽습니다.

```bash
(umask 077; openssl rand -hex 32 > hmac.key)

python3 - hmac.key backup.tar <<'PY'
import hashlib, hmac, sys
key = bytes.fromhex(open(sys.argv[1]).read().strip())
with open(sys.argv[2], "rb") as f:
    print(hmac.new(key, f.read(), hashlib.sha256).hexdigest())
PY
```

코드에서 받은 값과 비교할 때는 `==` 대신 `hmac.compare_digest()`를 씁니다. 비교 시간 차이로 값을 추측하는 공격을 막습니다.

### 전자서명

```bash
# 키 쌍 생성 (개인 키는 소유자만 읽기)
(umask 077; openssl genpkey -algorithm ED25519 -out sign.key)
openssl pkey -in sign.key -pubout -out sign.pub

# 서명
openssl pkeyutl -sign -rawin -inkey sign.key -in backup.tar -out backup.tar.sig

# 검증 (공개 키만 필요)
openssl pkeyutl -verify -rawin -pubin -inkey sign.pub -in backup.tar -sigfile backup.tar.sig
```

정상이면 `Signature Verified Successfully`, 파일이 바뀌었으면 `Signature Verification Failure`가 나오고 종료 코드는 1입니다.

### 파일 암호화

```bash
# 암호화: 비밀번호는 프롬프트로 입력
gpg --symmetric --cipher-algo AES256 -o backup.tar.gpg backup.tar

# 복호화
gpg -o backup.restored.tar -d backup.tar.gpg
```

같은 파일을 같은 비밀번호로 두 번 암호화해도 결과 파일의 해시는 다릅니다. 매번 무작위 값이 들어가기 때문이며 정상입니다. 원본 확인용 해시는 암호화하기 전에 만듭니다.

`openssl enc`는 파일 보관용으로 권하지 않습니다. GCM 같은 인증 암호화를 지원하지 않아 변조를 알아채지 못합니다.

> "does not support authenticated encryption modes like CCM and GCM"
> — [openssl-enc](https://docs.openssl.org/3.0/man1/openssl-enc/) (일부 발췌)

### 적용 상태 확인

```bash
# LUKS로 암호화한 장치 (FSTYPE이 crypto_LUKS)
lsblk -o NAME,FSTYPE,TYPE,MOUNTPOINT

# 계정별 비밀번호 해시 방식 (해시 값은 출력하지 않음)
sudo awk -F: '$2 ~ /^\$/ {split($2, a, "$"); print $1, "$" a[2] "$"}' /etc/shadow
```

TLS 버전과 인증서 확인 명령은 [TLS/SSL 가이드](tls_ssl_guide.md#2-openssl-명령어)에 있습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 9. 점검표

- [ ] 보호할 데이터마다 막으려는 위협(도청, 도난, 침입, 변조)을 정했다.
- [ ] 암호화 키가 암호화한 데이터와 다른 곳에 있다.
- [ ] 키 백업이 있고, 그 키로 실제 복호화해 본 기록이 있다.
- [ ] 로그인 비밀번호는 Argon2id 같은 전용 해시로 저장한다.
- [ ] MD5·SHA-1·ECB를 보안 목적으로 쓰는 곳이 없다.
- [ ] Base64 값을 암호화된 값으로 취급하는 설정이 없다.
- [ ] 배포 파일은 서명이나 별도 경로로 받은 SHA-256으로 확인한다.
- [ ] 키 유출 때 교체할 키와 다시 암호화할 데이터의 목록이 있다.
- [ ] TLS·SSH·VPN에서 쓰는 공개 키 알고리즘 목록이 있다.

[⬆ 목차로 돌아가기](#목차)

---

## 10. 확인 범위

| 항목                                   | 확인                                                                       |
|----------------------------------------|----------------------------------------------------------------------------|
| 8절 해시·HMAC·서명 명령                | 2026-12-18 실행. 정상과 변조 두 경우 확인                                  |
| 8절 `gpg` 명령                         | 2026-12-18 실행. 시험에서는 프롬프트 대신 비밀번호 파일을 사용             |
| OWASP·NIST·OpenSSL·PostgreSQL·AWS 기준 | 2026-12-18 공식 페이지 확인                                                |
| NIST IR 8547                           | 공개 페이지에서 최종본 여부와 날짜만 확인. 본문의 알고리즘별 기한은 미확인 |
| LUKS 헤더 백업                         | 공식 설명서만 확인, 실행하지 않음                                          |

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- OWASP: [Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — ★★★★★
- OWASP: [Cryptographic Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html) — ★★★★★
- NIST: [Hash Functions](https://csrc.nist.gov/projects/hash-functions) — ★★★★☆
- NIST: [NIST Retires SHA-1 Cryptographic Algorithm](https://www.nist.gov/news-events/news/2022/12/nist-retires-sha-1-cryptographic-algorithm) — ★★★★☆
- NIST: [SP 800-38A Rev. 1 초안 공개](https://csrc.nist.gov/News/2026/nist-releases-sp-800-38ar1-ipd-for-comments) — ★★★☆☆
- NIST: [SP 800-38D GCM](https://csrc.nist.gov/pubs/sp/800/38/d/final) — ★★★☆☆
- NIST: [Post-Quantum Cryptography](https://csrc.nist.gov/projects/post-quantum-cryptography) — ★★★★☆
- NIST: [IR 8547](https://csrc.nist.gov/pubs/ir/8547/final) — ★★★☆☆
- IETF: [RFC 2104 HMAC](https://datatracker.ietf.org/doc/html/rfc2104) — ★★★☆☆
- OpenSSL: [openssl-enc](https://docs.openssl.org/3.0/man1/openssl-enc/) — ★★★☆☆
- cryptsetup: [cryptsetup(8)](https://man7.org/linux/man-pages/man8/cryptsetup.8.html) — ★★★★☆
- PostgreSQL: [Encryption Options](https://www.postgresql.org/docs/current/encryption-options.html) — ★★★★☆
- Amazon S3: [Checking object integrity](https://docs.aws.amazon.com/AmazonS3/latest/userguide/checking-object-integrity.html), [Object(ETag)](https://docs.aws.amazon.com/AmazonS3/latest/API/API_Object.html) — ★★★★☆
- AWS KMS: [Rotate keys](https://docs.aws.amazon.com/kms/latest/developerguide/rotate-keys.html), [Delete keys](https://docs.aws.amazon.com/kms/latest/developerguide/deleting-keys.html) — ★★★★☆
- Sigstore: [Overview](https://docs.sigstore.dev/about/overview/) — ★★★☆☆

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-12-18

**마지막 업데이트**: 2026-12-21

© 2026 siasia86. Licensed under CC BY 4.0.
