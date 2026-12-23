# 인프라 민감 정보 관리

인프라 작업에서 다루는 비밀번호, 키, 토큰, 인증서를 **무엇을, 어디에, 어떻게 둘지** 정하는 안내입니다. 개별 도구의 사용법은 [시크릿 관리](secret_management.md), [Ansible Vault](../../02_infrastructure/iac/ansible_vault.md), [SOPS](../../02_infrastructure/iac/sops.md), [OpenBao 가이드](openbao_guide.md)를 봅니다.

> 확인일 2026-12-23. 4절의 SSH CA 서명(OpenSSH 9.6)과 Docker build secret은 직접 실행해 확인했습니다. OpenBao, Vagrant, Docker SSH context 설명은 공식 문서를 근거로 하며 실행하지 않았습니다.

## 목차

| 단계 | 섹션                                                                                                                            |
|------|---------------------------------------------------------------------------------------------------------------------------------|
| 기본 | [1. 무엇을 관리하나](#1-무엇을-관리하나) / [2. 원칙](#2-원칙) / [3. 보관 방법 고르기](#3-보관-방법-고르기)                      |
| 대상 | [4. 대상별 관리](#4-대상별-관리) / [5. 중앙 저장소를 도입할 때](#5-중앙-저장소를-도입할-때)                                     |
| 운영 | [6. Git에 넣지 않기](#6-git에-넣지-않기) / [7. 새었을 때](#7-새었을-때) / [8. 점검표](#8-점검표) / [9. 함께 보기](#9-함께-보기) |

---

## 1. 무엇을 관리하나

| 종류             | 예                                   | 흔히 새는 곳                          |
|------------------|--------------------------------------|---------------------------------------|
| 접속 키          | SSH 개인 키, kubeconfig              | 공용 서버에 복사한 사본, 백업, 메신저 |
| 비밀번호         | DB, 관리 콘솔, 서비스 계정           | 설정 파일, shell 기록, 문서           |
| API 토큰         | 클라우드 access key, registry, CI    | Git 저장소, CI 로그, 컨테이너 이미지  |
| 인증서와 개인 키 | 웹 TLS, VPN, 코드 서명               | 서버 간 복사, 메일, 만료 방치         |
| 암호화 키        | 백업 암호, vault 암호, `secret_key`  | 데이터와 같은 곳에 함께 보관          |
| 복구 수단        | 초기 관리자 계정, 복구 코드, 해제 키 | 만든 사람의 개인 PC에만 있음          |

먼저 **목록**을 만듭니다. 이름, 쓰는 곳, 소유자, 만료일, 교체 방법을 적고 값은 적지 않습니다. 목록에 없는 것은 교체도 회수도 할 수 없습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 2. 원칙

| 원칙                         | 뜻                                                      |
|------------------------------|---------------------------------------------------------|
| 평문을 저장소에 두지 않음    | Git 이력에 한 번 들어가면 지워도 남음                   |
| 짧게 쓰는 것을 우선          | 만료되는 토큰·인증서는 회수를 잊어도 끝이 있음          |
| 사람 것과 자동화 것을 나눔   | 퇴사 때 사람 것만, 장애 때 자동화 것만 바꿀 수 있음     |
| 사람마다 자기 키             | 공용 키는 누가 썼는지 알 수 없고 한 명 때문에 모두 교체 |
| 필요한 범위만                | 하나가 새도 피해가 그 범위에서 멈춤                     |
| 교체와 회수를 먼저 설계      | 바꾸는 방법이 없는 비밀값은 결국 안 바뀜                |
| 암호화한 것과 여는 키를 분리 | 백업과 백업 암호를 같은 곳에 두지 않음                  |

[⬆ 목차로 돌아가기](#목차)

---

## 3. 보관 방법 고르기

| 방법                         | 맞는 경우                                    | 한계                                                |
|------------------------------|----------------------------------------------|-----------------------------------------------------|
| 비밀번호 관리자              | 사람이 직접 쓰는 계정                        | 서버·자동화가 가져가기 어려움                       |
| Ansible Vault                | Ansible에서만 쓰는 값, 작은 팀               | 암호 하나를 함께 씀, 누가 읽었는지 모름             |
| SOPS + age 또는 클라우드 KMS | 설정 파일을 암호화해 Git으로 관리            | 읽을 수 있던 사람의 과거 사본은 회수 불가           |
| 클라우드 secret 서비스       | 작업이 대부분 한 클라우드 안                 | 그 클라우드에 묶임                                  |
| OpenBao·Vault                | 여러 환경, 동적 비밀, 감사, 단기 인증서 발급 | 직접 운영해야 함([5절](#5-중앙-저장소를-도입할-때)) |

중앙 저장소(OpenBao·Vault)는 아래 중 둘 이상일 때 검토합니다.

- 비밀값을 두 사람 이상이 함께 씁니다.
- 누가 읽었는지 확인하고 바로 회수해야 합니다.
- Ansible·CI처럼 사람 없이 비밀값을 가져가는 작업이 있습니다.
- 사내 인증서를 반복해서 발급하고 갱신합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 4. 대상별 관리

### SSH 키

- 사람은 자기 개인 키를 자기 장비에 두고 passphrase를 겁니다. 중앙에 모으지 않습니다.
- 자동화 키는 용도별로 따로 만들고 `authorized_keys`에서 쓸 수 있는 명령과 접속 원본을 제한합니다.
- 서버와 사람이 늘면 공개 키를 서버마다 배포하는 대신 **SSH CA**로 짧은 수명의 인증서를 발급합니다. 서버는 CA 공개 키 하나만 신뢰합니다.

```bash
ssh-keygen -s ca -I deploy@ci -n deploy -V +1h id_ed25519.pub   # id_ed25519-cert.pub 생성
```

```bash
ssh-keygen -L -f id_ed25519-cert.pub                            # 사용자, 유효 시간 확인
```

서버의 `sshd_config`에는 CA **공개** 키를 지정합니다.

```text
TrustedUserCAKeys /etc/ssh/trusted-user-ca-keys.pem
```

CA 개인 키를 가진 쪽은 누구로든 접속할 인증서를 만들 수 있습니다. 파일로 두기 어렵다면 OpenBao의 SSH secrets engine이 키를 보관하고 서명만 해 줍니다(실행 확인 안 함).

```bash
bao secrets enable -path=ssh-client-signer ssh
bao write ssh-client-signer/config/ca generate_signing_key=true
```

```bash
bao write -field=signed_key ssh-client-signer/sign/<role> public_key=@$HOME/.ssh/id_ed25519.pub > ~/.ssh/id_ed25519-cert.pub
```

role에는 `key_type=ca`, `allow_user_certificates`, 허용할 사용자 이름, 짧은 `ttl`을 지정합니다. 서버 설정 강화는 [SSH 보안](ssh_security.md)을 봅니다.

### Ansible

- playbook과 inventory에 평문 비밀번호를 두지 않습니다. Vault로 암호화하거나 실행 시점에 중앙 저장소에서 조회합니다.
- Vault 암호 파일은 저장소 밖에 두고 권한을 `600`으로 합니다.
- 비밀값을 다루는 task에는 `no_log: true`를 둡니다. 없으면 실행 로그와 CI 로그에 값이 남을 수 있습니다.
- 중앙 저장소를 조회할 때는 사람의 토큰 대신 자동화 전용 인증(AppRole 등)을 쓰고 읽을 수 있는 경로를 좁힙니다.

### Docker

- 이미지를 만들 때 필요한 토큰은 `ENV`나 `ARG`가 아니라 build secret으로 넘깁니다. 값은 해당 `RUN` 동안만 보이고 이미지 이력에 남지 않습니다.

```dockerfile
RUN --mount=type=secret,id=token cat /run/secrets/token > /dev/null
```

```bash
docker build --secret id=token,src=./token.txt -t app .
```

- 실행 중인 컨테이너의 환경 변수는 `docker inspect`로 보입니다. 가능하면 파일로 mount합니다.
- 원격 Docker는 TCP API를 열지 않고 SSH로 접속합니다. 접속 키 관리는 위의 SSH 방식을 그대로 씁니다.

```bash
docker context create remote --docker "host=ssh://<user>@<host>"
```

Kubernetes의 비밀값은 [Kubernetes 비밀값 관리](../cloud/kubernetes_secrets_management.md)를 봅니다.

### Vagrant

- 기본값(`config.ssh.insert_key`)에서는 Vagrant가 공개된 기본 키를 VM마다 새 키로 바꿉니다. 이 값을 끄지 않습니다.
- 생성된 키는 프로젝트의 `.vagrant/` 아래에 있습니다. `.vagrant/`는 `.gitignore`에 넣습니다.
- `Vagrantfile`에 실제 계정의 비밀번호나 토큰을 적지 않습니다. 시험 VM에는 운영 비밀값을 넣지 않습니다.

### TLS 인증서와 개인 키

- 인증서는 공개 정보이고 **개인 키가 비밀**입니다. 키를 메일이나 메신저로 옮기지 않습니다.
- 자동 갱신(ACME)을 쓸 수 있으면 키를 서버 밖에 보관할 필요가 없습니다. 서버에서 만들고 갱신합니다([TLS 인증서 자동화 가이드](../../02_infrastructure/web_server/tls_cert_automation_guide.md), [HAProxy ACME 가이드](../../02_infrastructure/web_server/haproxy_acme_guide.md)).
- 구매한 인증서는 키를 접근이 통제되는 저장소에 두고, 누가 꺼냈는지 남깁니다.
- 저장소에 넣었다고 만료를 알려 주지는 않습니다. [만료 감시](tls_certificate_expiry_monitoring.md)를 서버별로 둡니다.

### 클라우드와 CI 토큰

- 오래 쓰는 access key 대신 인스턴스 Role, workload identity, CI의 OIDC 연동처럼 **발급받아 쓰고 만료되는 방식**을 씁니다.
- 남겨야 하는 키는 소유자와 교체일을 목록에 적고, 안 쓰는 키는 지웁니다.
- CI 변수는 가려 보이게(masked) 설정해도 작업 안에서는 읽을 수 있습니다. 배포용 값은 보호된 branch에서만 쓰게 합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 5. 중앙 저장소를 도입할 때

| 함께 따라오는 일  | 정할 것                                                       |
|-------------------|---------------------------------------------------------------|
| 잠금 해제(unseal) | 재시작 뒤 누가 어떻게 푸는지, 자동 해제에 쓸 키는 어디 두는지 |
| 백업과 복원       | 주기, 보관 위치, 복원 시험                                    |
| 장애              | 멈추면 배포도 멈춤. 비상 접속 수단은 저장소 밖에 둠           |
| 감사 로그         | 켜고 감시. 기록할 곳이 없으면 요청이 멈출 수 있음             |
| 첫 번째 비밀      | 자동화가 저장소에 인증할 값(secret zero)을 어떻게 넣는지      |

한 번에 모두 옮기지 않습니다.

```text
+------------------+    +----------------+    +----------+    +-------------+
| KV + audit log   | -> | Ansible / CI   | -> |  SSH CA  | -> | PKI (certs) |
| backup + restore |    | read secrets   |    |          |    |             |
+------------------+    +----------------+    +----------+    +-------------+
```

백업 복원을 한 번 시험하기 전에는 중요한 비밀값을 넣지 않습니다. 구성과 운영 확인 항목은 [OpenBao 가이드](openbao_guide.md), 설치는 [OpenBao 설치](openbao_install.md)를 봅니다.

[⬆ 목차로 돌아가기](#목차)

---

## 6. Git에 넣지 않기

- `.gitignore`에 `.env`, `*.pem`, `*.key`, `.vagrant/`, 암호 파일을 넣습니다. 이미 추적 중인 파일에는 적용되지 않습니다.
- commit 전과 CI에서 비밀값 검사를 합니다([Gitleaks 가이드](gitleaks_guide.md)).

```bash
gitleaks git --redact      # commit 이력 검사
```

```bash
gitleaks dir --redact .    # 작업 폴더의 파일 검사
```

- 스크립트에서 값이 명령 인자나 로그에 남지 않게 하는 방법은 [비밀값에 안전한 스크립트](secret_safe_script_patterns.md)를 봅니다.

[⬆ 목차로 돌아가기](#목차)

---

## 7. 새었을 때

| 순서 | 할 일                                                               |
|------|---------------------------------------------------------------------|
| 1    | **폐기하고 새로 발급.** 파일이나 commit을 지우는 것보다 먼저        |
| 2    | 그 값으로 한 접속과 작업을 로그에서 확인                            |
| 3    | 같은 값을 쓰는 다른 곳을 목록에서 찾아 함께 교체                    |
| 4    | 저장소 이력·이미지·로그의 사본 정리. 이미 복사된 것은 회수되지 않음 |
| 5    | 샌 경로를 막고 기록                                                 |

[⬆ 목차로 돌아가기](#목차)

---

## 8. 점검표

| 점검                                 | 확인 방법                                |
|--------------------------------------|------------------------------------------|
| 비밀값 목록에 소유자와 만료일이 있음 | 목록 검토                                |
| 저장소에 평문 비밀값이 없음          | `gitleaks git`                           |
| 퇴사자의 키·계정이 남아 있지 않음    | 서버의 `authorized_keys`, 계정 목록 대조 |
| 공용으로 쓰는 개인 키가 없음         | 접속 로그의 키 지문 확인                 |
| 만료 30일 이내 인증서·토큰이 없음    | 만료 감시                                |
| 백업과 백업 암호가 다른 곳에 있음    | 보관 위치 확인                           |
| 중앙 저장소의 복원을 시험함          | 시험 기록                                |
| 한 사람만 아는 복구 수단이 없음      | 두 번째 담당자가 열어 보기               |

[⬆ 목차로 돌아가기](#목차)

---

## 9. 함께 보기

| 문서                                                        | 내용                 |
|-------------------------------------------------------------|----------------------|
| [시크릿 관리](secret_management.md)                         | 도구별 명령과 비교   |
| [OpenBao 개념](openbao_concepts.md)                         | 구조와 용어          |
| [Linux 자격증명 저장](linux_credential_storage.md)          | 서버에 값을 둘 때    |
| [로컬 자격증명 보호](local_credential_protected_storage.md) | 작업 PC에 값을 둘 때 |
| [암호화와 해싱](encryption_hashing_concepts.md)             | 암호화 기초          |

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- OWASP Secrets Management Cheat Sheet: [cheatsheetseries.owasp.org](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html) — ★★☆☆☆
- OpenBao SSH 서명 인증서: [openbao.org/docs/secrets/ssh](https://openbao.org/docs/secrets/ssh/signed-ssh-certificates/) — ★★★☆☆
- Docker build secrets: [docs.docker.com](https://docs.docker.com/build/building/secrets/) — ★★★☆☆
- Docker 원격 접속 보호: [docs.docker.com](https://docs.docker.com/engine/security/protect-access/) — ★★★☆☆
- Vagrant SSH 설정: [developer.hashicorp.com/vagrant](https://developer.hashicorp.com/vagrant/docs/vagrantfile/ssh_settings) — ★★★☆☆

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-12-23

**마지막 업데이트**: 2026-12-23

© 2026 siasia86. Licensed under CC BY 4.0.
