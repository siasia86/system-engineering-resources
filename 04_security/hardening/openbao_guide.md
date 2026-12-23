# OpenBao 가이드
<!-- reference: _reference/openbao_official_notes.md, _reference/hashicorp_vault_official_notes.md -->

## 목차

| 단계 | 섹션                                                                                                 |
|------|------------------------------------------------------------------------------------------------------|
| 기본 | [1. 개요](#1-개요) / [2. Vault와의 관계](#2-vault와의-관계)                                          |
| 비교 | [3. Vault와 달라진 점](#3-vault와-달라진-점) / [4. 호환성](#4-호환성)                                |
| 구성 | [5. 설치](#5-설치) / [6. Storage와 Seal 선택](#6-storage와-seal-선택) / [7. 빠른 시작](#7-빠른-시작) |
| 운영 | [8. Vault에서 옮기기](#8-vault에서-옮기기) / [9. 도입 판단 기준](#9-도입-판단-기준)                  |
| 활용 | [10. 용도별 활용](#10-용도별-활용) / [11. 운영에서 확인할 것](#11-운영에서-확인할-것)                |
| 참고 | [12. 관련 문서](#12-관련-문서) / [13. 용어 정리](#13-용어-정리)                                      |

---

## 1. 개요

OpenBao는 HashiCorp Vault의 MPL 2.0 코드에서 갈라져 나온 오픈소스 Secret 관리 서비스입니다. Linux Foundation의 OpenSSF 아래 Sandbox 프로젝트로 운영되며, 라이선스는 MPL-2.0입니다.

Secret 저장, 동적 Credential 발급, PKI, Auth Method·Policy, Seal·Unseal 같은 핵심 개념은 Vault와 같습니다. 개념 설명은 [HashiCorp Vault 개념](hashicorp_vault_concepts.md)을 따르고, 이 문서는 OpenBao를 고르거나 Vault에서 옮길 때 달라지는 점을 다룹니다.

| 항목      | 내용                                                         |
|-----------|--------------------------------------------------------------|
| 명령      | `bao` (Windows는 `bao.exe`)                                  |
| 기본 주소 | `https://127.0.0.1:8200` (dev 서버는 `http`)                 |
| 환경 변수 | `BAO_ADDR`, `BAO_TOKEN` 등. 없으면 `VAULT_` 변수를 대신 읽음 |
| 최신 판   | v2.7.4 (2026-12-17, 확인일 2026-12-21)                       |
| 운영 주체 | OpenSSF Sandbox 프로젝트 (처음에는 LF Edge에서 시작)         |

> 판 번호와 지원 기능은 자주 바뀝니다. 도입 전에 [릴리스 목록](https://github.com/openbao/openbao/releases)과 [폐기 예정 목록](https://openbao.org/community/deprecation/)을 다시 확인합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 2. Vault와의 관계

```text
HashiCorp Vault (MPL 2.0)
        │  1.14.x line
        │
        ├──▶ Vault 1.15.0+ ──▶ BSL 1.1 (HashiCorp / IBM)
        │
        └──▶ OpenBao fork ──▶ MPL 2.0 (OpenSSF)
                  │
                  v
             v2.0.0 GA (2024-07)  ──▶  v2.7.x (2026-12)
```

- Vault는 1.15.0부터 BSL 1.1로 라이선스를 바꿨습니다. OpenBao는 그 전의 MPL 2.0 코드(1.14 계열)에서 갈라졌습니다.
- 첫 정식 판 v2.0.0은 2024-07-17에 나왔습니다. 판 번호는 2부터 시작하므로 Vault 판 번호와 대응하지 않습니다.
- OpenBao의 이전 방침은 "API 호환을 목표로 하고, Seal 호환은 제한적"입니다. Vault Enterprise 기능을 역공학으로 만들지 않는다고 밝힙니다.

[⬆ 목차로 돌아가기](#목차)

---

## 3. Vault와 달라진 점

### 빠지거나 밖으로 옮긴 것

| 구분                 | 내용                                                                                                                      |
|----------------------|---------------------------------------------------------------------------------------------------------------------------|
| Storage Backend      | Raft·PostgreSQL과 단일 서버용 PebbleDB(v2.7.0+). Consul·etcd·S3·DynamoDB·MySQL 등은 제거. `file` 백엔드는 v2.7.0에서 제거 |
| 클라우드 Auth        | AWS·Azure·GCP·AliCloud·OCI Auth와 Secret Engine은 본체에서 빠져 외부·커뮤니티 플러그인으로 이동                           |
| 기타 플러그인        | GitHub·Okta·CF Auth, MongoDB·MSSQL·Snowflake 등 일부 DB, Consul·Nomad·Terraform·AD Secret Engine을 밖으로 이동            |
| 자동 Unseal          | AWS KMS·GCP CKMS·Azure Key Vault·OCI KMS·AliCloud KMS 내장 방식은 v2.7.0에서 제거되고 KMS 플러그인으로 대체               |
| LDAP·Kerberos·RADIUS | 내장 플러그인은 v2.7.0에서 제거(외부 플러그인으로 사용)                                                                   |
| Enterprise 기능      | Replication, Seal Wrapping 등 Vault Enterprise 전용 기능은 처음부터 없음                                                  |

> 클라우드 KMS 자동 Unseal은 기능이 없어진 것이 아니라 플러그인으로 바뀐 것입니다. 공식 문서는 KMS 플러그인이 기존 Seal 설정을 그대로 받는다고 설명합니다. v2.6 이하에서 올릴 때는 플러그인 등록을 먼저 준비합니다.

### 더해진 것

| 판    | 기능                                                                                                |
|-------|-----------------------------------------------------------------------------------------------------|
| 2.0.0 | 목록 조회 페이지 나누기(`after`·`limit`)                                                            |
| 2.1.0 | Transactional Storage, PostgreSQL Storage 재도입                                                    |
| 2.2.0 | Listener 인증서의 ACME 자동 발급, 재귀 목록 조회(Scan)                                              |
| 2.3.1 | Namespaces (Vault Enterprise와 같은 애플리케이션 API)                                               |
| 2.4.0 | 선언형 자체 초기화(Declarative Self-Initialization), static key Unseal, 설정 파일 기반 Audit Device |
| 2.6.0 | Seal용 KMS 플러그인                                                                                 |
| 2.7.0 | PostgreSQL 읽기 수평 확장                                                                           |

### 보안 기본값

- v2.3.2부터 API로 Audit Device를 만드는 기능이 기본으로 꺼져 있습니다. 설정 파일에서 선언합니다.
- 앞으로 빠질 예정인 항목(v2.8·v2.9)으로 Vault SDK 1.12 이전 플러그인 프로토콜, Raft `auto_join`(→ `auto_join_plugin`), 사용자 지정 Token ID가 있습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 4. 호환성

| 대상                                             | 상태                                                                                                                                    |
|--------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------|
| Vault HTTP API                                   | 호환 목표. 다만 플러그인이 아닌 `/sys` API는 호환 대상이 아님                                                                           |
| Vault 클라이언트 라이브러리·도구                 | 공식 문서: 대부분 그대로 동작한다고 안내                                                                                                |
| CLI                                              | 명령 이름만 `vault` → `bao`. 경로·URL은 같음                                                                                            |
| 환경 변수                                        | `BAO_` 접두사 우선, 없으면 `VAULT_` 접두사를 읽음                                                                                       |
| Token 형식                                       | 새 Token은 `s.`·`b.`·`r.` 접두사(Vault는 `hvs.`·`hvb.`·`hvr.`). 옮긴 Token은 TTL까지 유효. Token 형식을 검사하는 클라이언트는 확인 필요 |
| Terraform Vault provider, External Secrets, SOPS | 공식 OpenBao 문서에서 이름을 들어 확인한 내용 없음(미확인). Vault 호환 API로 연결하는 방식이므로 쓰는 기능별로 시험이 필요              |

[⬆ 목차로 돌아가기](#목차)

---

## 5. 설치

### 패키지

```bash
# macOS
brew install openbao

# RHEL 계열은 EPEL 필요. Fedora는 epel-release 줄 생략
dnf install -y epel-release
dnf install -y openbao

# Arch Linux
pacman -Syu openbao

# FreeBSD
pkg install openbao
```

처음 설치한다면 [OpenBao 설치 가이드](openbao_install.md)를 따라 합니다. Debian·Ubuntu·Amazon Linux용 패키지와 zip 바이너리는 [다운로드 페이지](https://openbao.org/downloads/)에서 받습니다.

### 컨테이너 이미지

| 종류   | 이미지                                                                                        |
|--------|-----------------------------------------------------------------------------------------------|
| Alpine | `ghcr.io/openbao/openbao`, `quay.io/openbao/openbao`, `docker.io/openbao/openbao`             |
| UBI    | `ghcr.io/openbao/openbao-ubi`, `quay.io/openbao/openbao-ubi`, `docker.io/openbao/openbao-ubi` |

### Kubernetes (Helm)

```bash
helm repo add openbao https://openbao.github.io/openbao-helm
helm repo update
helm search repo openbao/openbao --versions | head
helm install openbao openbao/openbao --version <chart-version>
```

> 공식 Helm 문서의 예시는 오래된 chart 판을 고정합니다. `helm search repo`로 현재 판을 확인하고 고정합니다(확인일 2026-12-21 기준 최신 chart 0.30.9).

[⬆ 목차로 돌아가기](#목차)

---

## 6. Storage와 Seal 선택

### Storage

| Backend    | 운영 적합 | 특징                                                               |
|------------|-----------|--------------------------------------------------------------------|
| Raft       | 예        | 내장 저장소. 외부 DB 없이 HA 구성. 노드 수·quorum·스냅숏 관리 필요 |
| PostgreSQL | 예        | 기존 DB 운영 체계를 활용. v2.7.0부터 읽기 수평 확장                |
| PebbleDB   | 단일 서버 | v2.7.0부터. HA 없음. Linux 패키지 기본 설정의 저장소               |

공식 문서는 OpenBao를 처음 운영한다면 Raft보다 PostgreSQL이 안전하게 운영하기 쉽다고 권합니다. 이미 PostgreSQL의 백업·복제·감시 체계가 있으면 PostgreSQL을, 외부 의존 없이 독립 클러스터가 필요하면 Raft를 고릅니다.

### Seal

| 방식                 | 제공 형태         | 쓰는 경우                                                                                 |
|----------------------|-------------------|-------------------------------------------------------------------------------------------|
| Shamir               | 기본              | 사람이 Key Share로 Unseal. 재시작마다 Unseal 절차 필요                                    |
| Transit              | 내장              | 다른 OpenBao·Vault의 Transit Engine으로 자동 Unseal                                       |
| KMIP                 | 내장              | KMIP 지원 키 관리 장비                                                                    |
| Static               | 내장 (2.4.0+)     | 32바이트 AES-256 키를 `env://` 또는 `file://`로 제공. 키 보관 책임이 전부 운영자에게 있음 |
| 클라우드 KMS·PKCS#11 | 플러그인 (2.6.0+) | AWS KMS, GCP CKMS, Azure Key Vault, OCI KMS, AliCloud KMS, PKCS#11 HSM 등                 |

> Static Seal은 Unseal 키가 서버 파일이나 환경 변수에 있으므로, 그 키를 읽을 수 있는 사람은 모든 Secret을 풀 수 있습니다. 시험 환경이나 키를 따로 보호하는 체계가 있을 때만 씁니다.

[⬆ 목차로 돌아가기](#목차)

---

## 7. 빠른 시작

dev 서버는 메모리에만 저장하고 TLS 없이 `127.0.0.1:8200`에서 뜹니다. 공식 문서는 운영에 dev 서버를 절대 쓰지 말라고 경고합니다.

```bash
# 1) dev 서버 (시험용, 다른 터미널에서 실행)
bao server -dev -dev-root-token-id="<dev-root-token>"

# 2) 접속 설정
export BAO_ADDR=http://127.0.0.1:8200/
bao login            # 위의 dev root token 입력

# 3) KV에 넣고 읽기 (값은 표준 입력으로 받아 셸 기록에 남기지 않음)
# 터미널에서 Enter·Ctrl+D로 직접 넣으면 줄바꿈까지 저장되므로 read로 받아 넘김
read -rsp 'Password: ' PW; echo; printf '%s' "$PW" | bao kv put -mount=secret app-config password=-; unset PW
bao kv get -mount=secret -field=password app-config

# 4) userpass 인증 켜기
bao auth enable userpass
read -rsp 'Password: ' PW; echo; printf '%s' "$PW" | bao write auth/userpass/users/<user-name> password=-; unset PW
```

- 값을 명령 인자로 넘기지 않고 `-`(표준 입력)로 받습니다. 인자는 쉘 기록과 프로세스 목록에 남습니다([스크립트의 비밀 값 처리](secret_safe_script_patterns.md)).
- dev root token은 시험이 끝나면 서버와 함께 사라집니다. 운영 서버의 root token은 초기 설정 뒤 폐기합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 8. Vault에서 옮기기

공식 안내는 Vault Community Edition에서 같은 자리로 옮기는(in-place) 절차입니다.

| 항목           | 공식 안내 범위                                                |
|----------------|---------------------------------------------------------------|
| 시험한 조합    | Vault 1.14.1 (OSS) → OpenBao 2.2.0, Raft Storage, Shamir Seal |
| 그보다 낮은 판 | Vault 1.14.1로 먼저 올림                                      |
| 그보다 높은 판 | 시험하지 않음                                                 |
| Enterprise     | 시험하지 않음                                                 |
| Storage 호환   | 보장하지 않음 ("Use at your own risk")                        |

절차 요약:

1. 전체 Raft 스냅숏과 설정 파일을 백업하고, 복원 시험을 먼저 합니다.
2. 쓰는 Auth Method·Secret Engine이 OpenBao 본체에 있는지 [3절](#3-vault와-달라진-점)과 대조합니다. 없는 플러그인의 mount는 건너뛰어지므로 외부 플러그인을 준비하거나 `bao secrets disable`·`bao auth disable`로 정리합니다.
3. Follower 노드를 하나씩 바꿉니다. Vault를 멈추고 OpenBao를 새 저장 경로(권장)로 시작한 뒤(`disable_mlock` 설정은 제거) `bao operator raft join`, `bao operator unseal`을 실행하고, `bao operator raft list-peers`에서 Voter가 `true`가 된 것을 확인하고 다음 노드로 넘어갑니다.
4. 마지막으로 Leader를 step-down한 뒤 바꿉니다.
5. 클라이언트의 명령을 `vault`에서 `bao`로 바꾸고, 환경 변수는 `BAO_`로 옮깁니다(전환 기간에는 `VAULT_`도 읽음).

> 옮긴 뒤 되돌리기는 공식 절차가 없습니다. 스냅숏으로 Vault 클러스터를 새로 복원하는 계획을 따로 세우고, 시험 클러스터에서 먼저 전 과정을 돌립니다.

[⬆ 목차로 돌아가기](#목차)

---

## 9. 도입 판단 기준

[Vault 도입 판단 기준](hashicorp_vault_concepts.md#8-도입-판단-기준)에 더해 다음을 확인합니다.

- [ ] 라이선스 요건이 MPL 2.0(OpenBao)을 요구하는지, BSL 1.1(Vault)로도 문제가 없는지 정해집니다.
- [ ] 쓰려는 Auth Method·Secret Engine·Storage가 OpenBao 본체나 유지되는 플러그인에 있습니다.
- [ ] 클라우드 KMS 자동 Unseal을 쓰면 KMS 플러그인 배포·등록 절차가 있습니다.
- [ ] Vault Enterprise 전용 기능(Replication 등)에 의존하지 않습니다.
- [ ] Terraform·External Secrets·SOPS 등 연동 도구를 쓰는 기능 단위로 시험했습니다.
- [ ] 보안 릴리스를 따라갈 판 갱신 주기와 담당이 있습니다(유지 판은 두 줄이 함께 나옴).

[⬆ 목차로 돌아가기](#목차)

---

## 10. 용도별 활용

어디에 OpenBao를 쓸지 용도별로 정리합니다. 도구를 고르는 기준 전반은 [인프라 민감 정보 관리](infra_secrets_management.md)를 봅니다. 이 절의 구성은 실행해 확인하지 않았습니다.

### 일반 인프라

| 용도                        | 적합성      | 방법                                               |
|-----------------------------|-------------|----------------------------------------------------|
| Ansible의 비밀번호·토큰     | 잘 맞음     | KV에 두고 실행할 때 AppRole로 조회                 |
| Ansible의 SSH 접속 키       | 잘 맞음     | 키를 보관하기보다 SSH secrets engine으로 짧게 서명 |
| Docker 배포 비밀값·registry | 맞음        | CI나 OpenBao Agent가 실행 시점에 주입              |
| Docker 원격 접속            | 저장 불필요 | SSH context를 쓰고 SSH 방식으로 관리               |
| Vagrant                     | 거의 불필요 | 로컬 VM은 장비마다 키를 자동 생성                  |
| 구매한 SSL 인증서 보관      | 맞음        | KV에 두고 접근 권한과 감사 로그 적용               |
| 사내 SSL 인증서             | 잘 맞음     | 보관이 아니라 PKI secrets engine으로 발급·갱신     |

### 게임 서비스

| 용도                  | 예                                                                                         | 방법                                    |
|-----------------------|--------------------------------------------------------------------------------------------|-----------------------------------------|
| 플랫폼·스토어 키      | Steam publisher Web API 키, Google Play 서비스 계정, App Store Connect `.p8`, 결제 검증 키 | KV, 타이틀별 권한 분리, 감사 로그       |
| 게임 DB 계정          | 운영자·DBA의 임시 접속, 서버용 계정                                                        | database secrets engine의 만료 계정     |
| 게임 서버 설정 비밀값 | DB 접속 문자열, 서버 간 인증 키, 운영툴 API 키                                             | 배포·기동 때 OpenBao Agent로 주입       |
| 외부 연동 토큰        | 푸시(FCM·APNs), CDN 갱신, 안티치트, 분석, 알림 webhook                                     | KV, 교체 담당자 지정                    |
| 빌드·패치 서명        | Android keystore, 패치 목록 서명 키                                                        | 파일 보관은 KV, 서명만 필요하면 transit |
| 결제·개인정보 암호화  | 저장 데이터의 암호화 키와 교체                                                             | transit (키를 꺼내지 않고 암복호화)     |
| 장비 관리 계정        | IDC BMC, 스위치, 방화벽, Windows 서버 관리자                                               | KV, 비상 계정은 따로 통제               |
| 서버 간 통신 인증서   | 게임·매칭·채팅 서버의 mTLS                                                                 | PKI secrets engine으로 짧은 수명 발급   |

### 넣지 않거나 주의할 것

| 대상                      | 이유와 대안                                                                                                                               |
|---------------------------|-------------------------------------------------------------------------------------------------------------------------------------------|
| 공인 코드 서명 키         | 2023-06-01부터 하드웨어 암호 모듈에서 생성·보관·사용해야 함. HSM이나 서명 서비스를 씀([Windows 코드 서명](windows_code_signing_guide.md)) |
| 게임 클라이언트에 넣는 키 | 배포되는 순간 비밀이 아님. 서버에서 검증하는 구조로 바꿈                                                                                  |
| 유저 비밀번호             | 보관 대상이 아님. DB에 해시로 저장([암호화와 해싱](encryption_hashing_concepts.md))                                                       |
| 개인 SSH 개인 키          | 중앙에 모으지 않음. 각자 보관하고 SSH CA로 서명                                                                                           |
| 지원하지 않는 DB          | 내장 DB plugin은 Cassandra, InfluxDB, MySQL/MariaDB, PostgreSQL, Valkey. MSSQL 등은 custom plugin 여부를 먼저 확인                        |
| KV에 넣은 인증서          | 만료를 알려 주지 않음. [만료 감시](tls_certificate_expiry_monitoring.md)를 따로 둠                                                        |

### 게임 서비스에서 더 챙길 것

- **실행 중 의존하지 않게 합니다.** 게임 서버는 기동할 때 받아 메모리에 두고, 접속·전투 같은 처리 경로에서 조회하지 않습니다.
- **한꺼번에 뜨는 상황을 시험합니다.** 오픈이나 점검 직후에는 모든 서버가 동시에 비밀값을 요청합니다.
- **환경과 타이틀을 나눕니다.** dev·QA·live, 타이틀, 리전을 경로와 policy로 분리하고 개발자가 live 값을 읽지 못하게 합니다.
- **동적 DB 계정은 연결 풀과 함께 시험합니다.** 계정이 만료될 때 새 계정으로 다시 연결하지 못하면 장애가 됩니다. 처음에는 사람 접속에만 적용합니다.
- **점검·이벤트 일정과 만료를 대조합니다.** token, `secret_id`, 인증서가 이벤트 기간에 만료되지 않게 미리 교체합니다.
- **외주사·퍼블리셔 접근을 따로 관리합니다.** 별도 인증과 경로를 주고 계약이 끝나면 회수합니다.
- **봉인과 비상 절차를 점검 시간에 연습합니다.** 재시작하면 봉인된 상태로 뜹니다([11절](#11-운영에서-확인할-것)).

### 도입 순서

```text
+--------------------+    +------------------+    +------------------+    +--------------+
| platform & payment | -> | inject config at | -> | temporary DB     | -> | server mTLS  |
| keys into KV       |    | deploy time      |    | users for humans |    | certificates |
+--------------------+    +------------------+    +------------------+    +--------------+
```

[⬆ 목차로 돌아가기](#목차)

---

## 11. 운영에서 확인할 것

Shamir Seal과 AppRole을 쓰는 서버에서 놓치기 쉬운 항목입니다. 2.7.4 시험 환경의 관찰을 공식 문서와 맞춰 적었습니다(2026-12-22). 이 저장소에서는 실행하지 않았습니다.

### 재시작하면 봉인됩니다

서비스나 서버를 다시 시작하면 OpenBao는 봉인 상태로 뜹니다. systemd가 자동 시작해도 사람이 Unseal하기 전에는 Secret을 읽을 수 없습니다. 봉인 상태를 감시하고, Unseal 담당자와 절차를 정해 둡니다. 자동 Unseal은 [6절](#6-storage와-seal-선택)의 Seal 방식을 봅니다.

### AppRole secret_id 교체

- 옛 `secret_id`를 폐기(`secret-id/destroy` 또는 `secret-id-accessor/destroy`)하면 그 값으로는 로그인할 수 없습니다(400).
- **이미 발급된 token은 남습니다.** 바로 끊어야 하면 token도 폐기합니다(`bao token revoke -accessor <accessor>`). 폐기한 token의 요청은 403입니다.

### 로그인 주소 제한

`secret_id_bound_cidrs`를 두면 목록 밖 주소의 로그인은 400입니다. 교체 도구가 있는 서버가 목록 밖이면 새 `secret_id`로 로그인해 보는 확인을 할 수 없으므로, 실제 사용하는 서버에서 확인한 뒤 옛 값을 폐기하는 순서를 따로 정합니다.

### 감사 장치는 두 개 이상

| 상황                                          | 결과                         |
|-----------------------------------------------|------------------------------|
| 켜진 감사 장치가 모두 기록에 실패             | 요청에 응답하지 않음         |
| 여러 장치 중 일부가 오류를 내며 실패          | 하나라도 기록하면 요청 처리  |
| 어떤 장치의 쓰기가 끝나지 않고 멈춤(blocking) | 풀릴 때까지 요청이 함께 멈춤 |

장치를 두 개 두면 한쪽 디스크·권한 오류에는 견디지만, 네트워크 대상이 응답 없이 멈추는 경우까지 막지는 못합니다. 감사 로그의 디스크 여유와 기록 지연을 감시합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 12. 관련 문서

- OpenBao 고유 개념(Storage·Seal·플러그인·Namespaces·선언형 구성): [OpenBao 개념](openbao_concepts.md)
- 단일 서버 따라 하는 설치: [OpenBao 설치 가이드](openbao_install.md)
- Vault 개념(Barrier·Shamir·Secret Engine·Policy): [HashiCorp Vault 개념](hashicorp_vault_concepts.md)
- Vault 설치·초기화·TLS: [HashiCorp Vault 설치 가이드](vault_install.md)
- Secret Store 비교와 위협 모델: [시크릿 관리](secret_management.md)
- 무엇을 어디에 둘지: [인프라 민감 정보 관리](infra_secrets_management.md)
- Kubernetes에서 외부 Secret 저장소 연결: [Kubernetes 시크릿 관리](../cloud/kubernetes_secrets_management.md)
- 공식 문서 검증 노트: [_reference/openbao_official_notes.md](../../_reference/openbao_official_notes.md)

## 13. 용어 정리

| 용어                  | 정의                                                                       |
|-----------------------|----------------------------------------------------------------------------|
| OpenBao               | Vault MPL 2.0 코드에서 갈라진 OpenSSF 오픈소스 Secret 관리 서비스          |
| BSL 1.1               | Vault 1.15.0 이후 라이선스. 경쟁형 제공을 제한하고 4년 뒤 MPL 2.0으로 전환 |
| MPL 2.0               | 파일 단위 copyleft 오픈소스 라이선스                                       |
| KMS 플러그인          | 클라우드 KMS·HSM 자동 Unseal을 본체 밖에서 제공하는 Seal 플러그인          |
| Static Seal           | 운영자가 준 32바이트 키로 자동 Unseal하는 방식                             |
| Declarative Self-Init | 설정 파일에 적은 초기 구성으로 서버가 스스로 초기화하는 기능               |
| Transactional Storage | 여러 Storage 쓰기를 한 트랜잭션으로 묶는 기능                              |
| In-place Migration    | 같은 Raft 클러스터의 노드를 하나씩 Vault에서 OpenBao로 바꾸는 이전 방식    |

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- OpenBao database secrets engine: [openbao.org/docs/secrets/databases](https://openbao.org/docs/secrets/databases/) — ★★★☆☆
- OpenBao transit secrets engine: [openbao.org/docs/secrets/transit](https://openbao.org/docs/secrets/transit/) — ★★★☆☆
- OpenBao Agent: [openbao.org/docs/agent-and-proxy/agent](https://openbao.org/docs/agent-and-proxy/agent/) — ★★★☆☆
- Code Signing Baseline Requirements 6.2.7.4: [github.com/cabforum/code-signing](https://github.com/cabforum/code-signing/blob/main/docs/CSBR.md) — ★★★☆☆
- OpenBao 공식 사이트: [openbao.org](https://openbao.org/) — ★★★☆☆
- OpenBao 저장소·릴리스(v2.7.4, 2026-12-17): [github.com/openbao/openbao](https://github.com/openbao/openbao/releases) — ★★★☆☆
- OpenBao 설치: [openbao.org/docs/install](https://openbao.org/docs/install/) — ★★★☆☆
- OpenBao Helm: [openbao.org/docs/platform/k8s/helm](https://openbao.org/docs/platform/k8s/helm/) — ★★★☆☆
- Storage 선택: [openbao.org/docs/configuration/storage](https://openbao.org/docs/configuration/storage/) — ★★★☆☆
- Seal 설정: [openbao.org/docs/configuration/seal](https://openbao.org/docs/configuration/seal/) — ★★★☆☆
- 폐기 예정 목록: [openbao.org/community/deprecation](https://openbao.org/community/deprecation/) — ★★★☆☆
- 이전 방침: [openbao.org/community/policies/migration](https://openbao.org/community/policies/migration/) — ★★★☆☆
- 플러그인 방침: [openbao.org/community/policies/plugins](https://openbao.org/community/policies/plugins/) — ★★★☆☆
- Vault CE에서 옮기기: [openbao.org/docs/guides/migration](https://openbao.org/docs/guides/migration/) — ★★★☆☆
- Audit Device(막힌 장치의 동작): [openbao.org/docs/audit](https://openbao.org/docs/audit/) — ★★★☆☆
- AppRole API: [openbao.org/docs/api/auth/approle](https://openbao.org/docs/api/auth/approle/) — ★★★☆☆
- dev 서버: [openbao.org/docs/concepts/dev-server](https://openbao.org/docs/concepts/dev-server/) — ★★★☆☆
- OpenSSF 이관 발표(2025-06-17): [openssf.org](https://openssf.org/blog/2025/06/17/openbao-joins-the-openssf-to-advance-secure-secrets-management-in-open-source/) — ★★★☆☆

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-12-21

**마지막 업데이트**: 2026-12-23

© 2026 siasia86. Licensed under CC BY 4.0.
