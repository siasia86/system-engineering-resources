# OpenBao 개념
<!-- reference: _reference/openbao_official_notes.md, _reference/hashicorp_vault_official_notes.md -->

## 목차

| 단계 | 섹션                                                                          |
|------|-------------------------------------------------------------------------------|
| 기본 | [1. 개요](#1-개요) / [2. 전체 구조](#2-전체-구조)                             |
| 내부 | [3. Storage 계층](#3-storage-계층) / [4. Seal 체계](#4-seal-체계)             |
| 확장 | [5. 플러그인 모델](#5-플러그인-모델) / [6. Namespaces](#6-namespaces)         |
| 운영 | [7. 선언형 구성](#7-선언형-구성) / [8. Token과 API 동작](#8-token과-api-동작) |
| 참고 | [9. 관련 문서](#9-관련-문서) / [10. 용어 정리](#10-용어-정리)                 |

---

## 1. 개요

OpenBao는 Vault의 MPL 2.0 코드에서 갈라진 Secret 관리 서비스입니다. Barrier, Shamir Secret Sharing, Auth Method, Policy, Secret Engine, Lease 같은 기본 개념은 Vault와 같으므로 [HashiCorp Vault 개념](hashicorp_vault_concepts.md)을 먼저 읽습니다.

이 문서는 OpenBao에서 새로 생기거나 구조가 달라진 개념을 다룹니다.

| 개념        | Vault와 비교                                                             |
|-------------|--------------------------------------------------------------------------|
| Storage     | 플러그인 Storage를 없애고 Raft·PostgreSQL·PebbleDB로 줄임. 트랜잭션 지원 |
| Seal        | 클라우드 KMS 자동 Unseal을 본체에서 빼고 KMS 플러그인으로 제공           |
| 플러그인    | OCI 이미지로 배포하고 설정 파일에서 선언해 자동으로 받아 등록            |
| Namespaces  | Vault Enterprise 전용이던 기능을 오픈소스로 제공                         |
| 선언형 구성 | 첫 기동 때 설정 파일의 요청을 실행해 스스로 초기화(Self-Initialization)  |

[⬆ 목차로 돌아가기](#목차)

---

## 2. 전체 구조

```text
Client (bao CLI / API / SDK)
        │  HTTPS :8200
        v
Listener ──▶ Auth Method ──▶ Token
        │
        v
Namespace (tenant)
        │
        ├──▶ Policy ──▶ allow / deny
        │
        v
Secret Engine (built-in / plugin)
        │
        v
Barrier (encrypt / decrypt)
        │                    ▲
        v                    │ unseal
Storage (Raft / PostgreSQL   Seal (Shamir / Static / Transit /
         / PebbleDB)               KMIP / KMS plugin)
```

- Client 요청은 Listener를 거쳐 인증·Policy 검사를 받은 뒤 Secret Engine에 닿습니다.
- Namespace는 이 경로 전체를 테넌트별로 나눕니다. Namespace를 쓰지 않으면 모든 요청은 root Namespace에서 처리됩니다.
- Storage에 쓰는 모든 값은 Barrier에서 암호화됩니다. Seal은 Barrier의 키를 여는 방법입니다.

[⬆ 목차로 돌아가기](#목차)

---

## 3. Storage 계층

### Backend 종류

| Backend    | HA     | 용도                                                                 |
|------------|--------|----------------------------------------------------------------------|
| Raft       | 예     | 내장 저장소. 노드끼리 투표로 쓰기를 확정. 외부 DB 없이 클러스터 구성 |
| PostgreSQL | 예     | 외부 PostgreSQL에 저장. 노드 합류·장애 전환에 특별한 절차 없음       |
| PebbleDB   | 아니오 | 단일 서버용 내구 저장소. 여러 노드가 한 저장소를 함께 쓰면 안 됨     |
| In-memory  | 아니오 | 시험용. 재시작하면 데이터가 사라짐                                   |

- v2.7.0에서 `file` Backend가 빠지고 PebbleDB가 들어왔습니다. Linux 패키지의 기본 설정 파일도 PebbleDB를 씁니다.
- 공식 문서는 처음 운영한다면 PostgreSQL이 Raft보다 안전하게 운영하기 쉽다고 권합니다. Raft는 노드 합류·장애 전환에 별도 절차와 경험이 필요합니다.

### Transactional Storage

v2.1.0부터 물리 Storage가 지원하면 여러 키를 한 트랜잭션으로 바꿀 수 있습니다. 내부 작업이 중간에 실패해도 일부만 반영된 상태로 남지 않게 하고, 플러그인 개발자도 이 API를 씁니다. 이를 바탕으로 Auth·Secret mount 표를 여러 항목으로 나눠 mount 표 크기 제한을 없앴습니다.

### 목록 조회

| 기능          | 판    | 설명                                  |
|---------------|-------|---------------------------------------|
| 페이지 나누기 | 2.0.0 | `after`·`limit`로 큰 목록을 나눠 받음 |
| Scan          | 2.2.0 | 하위 경로까지 재귀로 목록을 받음      |
| 필터링        | 2.4.0 | LIST·SCAN 결과를 조건으로 거름        |

[⬆ 목차로 돌아가기](#목차)

---

## 4. Seal 체계

Seal은 서버가 시작될 때 Root Key를 얻는 방법입니다. Unseal 전에는 Storage의 데이터를 읽을 수 없습니다.

```text
Server start ──▶ Sealed
                   │
                   ├── Shamir    : operators enter key shares (threshold)
                   ├── Static    : 32-byte key from env:// or file://
                   ├── Transit   : another OpenBao/Vault Transit engine
                   ├── KMIP      : KMIP key server
                   └── KMS plugin: cloud KMS / PKCS#11 HSM
                   │
                   v
               Unsealed ──▶ serve requests
```

| 방식         | 제공 형태        | 핵심 위험                                                            |
|--------------|------------------|----------------------------------------------------------------------|
| Shamir       | 내장(기본)       | 재시작마다 사람이 Key Share를 넣어야 함. Key Share 분실 시 복구 불가 |
| Static       | 내장(2.4.0+)     | 키 파일·환경 변수를 읽는 사람이 모든 Secret을 풀 수 있음             |
| Transit      | 내장             | Transit을 제공하는 다른 클러스터가 멈추면 Unseal 불가                |
| KMIP         | 내장             | KMIP 서버 가용성과 접근 권한에 의존                                  |
| KMS 플러그인 | 플러그인(2.6.0+) | 플러그인 배포·버전 관리와 KMS 권한에 의존                            |

- 자동 Unseal(Shamir 외 방식)에서는 Shamir Key Share 대신 Recovery Key가 만들어지며, 특정 관리 작업의 승인에만 씁니다.
- Namespace별로 따로 Seal을 두는 Sealable Namespace도 있습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 5. 플러그인 모델

### 본체와 플러그인의 경계

OpenBao는 본체 크기와 의존성을 줄이려고 많은 기능을 플러그인으로 옮겼습니다.

| 위치          | 예                                                                                                |
|---------------|---------------------------------------------------------------------------------------------------|
| 본체 내장     | KV, PKI, Transit, Database(일부 DB), JWT/OIDC·Kubernetes·userpass·AppRole Auth, Kubernetes Secret |
| 외부 플러그인 | AWS·Azure·GCP 등 클라우드 Auth·Secret, LDAP·Kerberos·RADIUS(v2.7.0부터), 클라우드 KMS Seal        |

> 내장 목록은 판마다 바뀝니다. 쓰려는 기능이 내장인지 [폐기 예정 목록](https://openbao.org/community/deprecation/)과 해당 판의 문서로 확인합니다.

### OCI 배포와 선언형 등록

```text
openbao.hcl  plugin "secret" "aws" { image = "...", command = "...", version = "..." }
        │
        v
Server start ──▶ local cache check ──▶ OCI registry pull (only if new)
        │                                   │
        │                                   v
        │                            verify integrity
        v                                   │
plugin catalog registration  ◀──────────────┘
```

- 설정 파일의 `plugin` 블록에 OCI 이미지(`image`), 실행 이름(`command`), 판(`version`)을 적으면, 서버가 시작할 때 필요한 플러그인만 받아 무결성을 확인하고 등록합니다.
- 공식 문서는 이 방식(OCI 배포·자동 다운로드·자동 등록)을 권장 배포 방식으로 안내합니다.
- `kms`(Seal)와 `join`(Raft 합류) 플러그인은 Sealed 상태에서도 있어야 하므로 API로 등록할 수 없고, 설정 파일 선언만 가능합니다.
- 판을 바꿀 때 모든 노드에 바이너리를 복사하지 않고 설정 파일의 판만 바꿉니다.

[⬆ 목차로 돌아가기](#목차)

---

## 6. Namespaces

Namespace는 한 OpenBao 안에 격리된 작은 OpenBao를 만드는 기능입니다. v2.3.1에서 들어왔고 Vault Enterprise와 같은 애플리케이션 API를 씁니다.

```text
root namespace
 ├── team-a/      (own auth, policies, secret engines)
 │    └── team-a/dev/
 └── team-b/      (own auth, policies, secret engines)
```

| Namespace 안에서 따로 가지는 것 | 설명                                                  |
|---------------------------------|-------------------------------------------------------|
| Secret Engine                   | 같은 경로 이름을 써도 다른 Namespace와 섞이지 않음    |
| Auth Method와 로그인 경로       | 테넌트마다 따로 인증                                  |
| Policy                          | 테넌트 관리자에게 자기 Namespace의 Policy 관리를 위임 |
| Identity·Token                  | Token은 만든 Namespace 범위에서만 유효                |

- CLI는 `-namespace` 옵션이나 `BAO_NAMESPACE` 환경 변수로 Namespace를 고릅니다.
- 여러 팀이 한 클러스터를 함께 쓰면서 관리 권한을 팀에 나눠 줄 때 씁니다. 팀 하나만 쓰면 Namespace 없이 경로와 Policy로 나누는 편이 단순합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 7. 선언형 구성

v2.4.0부터 첫 기동 때 할 일을 설정 파일에 적어 둘 수 있습니다.

| 기능                 | 설명                                                                                   |
|----------------------|----------------------------------------------------------------------------------------|
| Self-Initialization  | `initialize` 블록의 API 요청(Audit·Auth·Secret Engine 설정 등)을 첫 기동 때 한 번 실행 |
| 설정 파일 기반 Audit | Audit Device를 설정 파일에 선언. v2.3.2부터 API로 만드는 기능은 기본으로 꺼짐          |
| 선언형 플러그인      | 5절의 `plugin` 블록                                                                    |

Self-Initialization의 조건과 성질:

- 자동 Unseal 방식이 있어야 씁니다. Shamir에서는 쓸 수 없습니다.
- 초기화 중 쓰는 root token은 호출자에게 돌려주지 않고, 다 쓰면 폐기합니다.
- 한 번만 실행됩니다. 다시 하려면 Storage를 비우고 처음부터 초기화합니다.
- `TRACE` 로그는 요청·응답 전체를 남기므로 민감 정보가 기록됩니다. 문제를 찾을 때만 잠깐 씁니다.

```text
Manual (Shamir)                      Declarative (auto-unseal)
-------------------------------      ----------------------------------
bao operator init                    openbao.hcl
  └── keep key shares + root token     ├── seal "static" / "transit" / kms
bao operator unseal (x threshold)      └── initialize { audit, auth, ... }
bao audit enable ...                 Server start
bao auth enable ...                    └── self-init runs once
```

[⬆ 목차로 돌아가기](#목차)

---

## 8. Token과 API 동작

| 항목                 | 내용                                                                                     |
|----------------------|------------------------------------------------------------------------------------------|
| Token 형식           | `s.`(service), `b.`(batch), `r.`(recovery) 접두사. Vault의 `hvs.`·`hvb.`·`hvr.`보다 짧음 |
| Vault Token          | Vault에서 옮긴 Token은 TTL이 끝날 때까지 받음                                            |
| 환경 변수            | `BAO_ADDR`, `BAO_TOKEN`, `BAO_CACERT`, `BAO_NAMESPACE` 등. 없으면 `VAULT_` 변수를 읽음   |
| API 호환             | Vault API와 호환을 목표로 함. 플러그인이 아닌 `/sys` API는 호환 대상이 아님              |
| 사용자 지정 Token ID | 폐기 예정(v2.8·v2.9)                                                                     |

[⬆ 목차로 돌아가기](#목차)

---

## 9. 관련 문서

- Vault와의 관계·차이·호환성·이전: [OpenBao 가이드](openbao_guide.md)
- 따라 하는 설치: [OpenBao 설치 가이드](openbao_install.md)
- Barrier·Shamir·Policy·Secret Engine 기본 개념: [HashiCorp Vault 개념](hashicorp_vault_concepts.md)
- Secret Store 비교: [시크릿 관리](secret_management.md)
- 공식 문서 검증 노트: [_reference/openbao_official_notes.md](../../_reference/openbao_official_notes.md)

## 10. 용어 정리

| 용어                  | 정의                                                                |
|-----------------------|---------------------------------------------------------------------|
| PebbleDB              | 단일 서버용 내장 KV 저장소. HA 없음                                 |
| Transactional Storage | 여러 Storage 쓰기를 한 트랜잭션으로 묶는 기능                       |
| KMS 플러그인          | 클라우드 KMS·HSM 자동 Unseal을 본체 밖에서 제공하는 Seal 플러그인   |
| Recovery Key          | 자동 Unseal에서 만들어지는 관리 작업 승인용 키                      |
| OCI 플러그인 배포     | 플러그인을 컨테이너 레지스트리의 OCI 아티팩트로 배포하는 방식       |
| Plugin Catalog        | 서버가 쓸 수 있도록 등록된 플러그인 목록                            |
| Namespace             | 한 인스턴스 안의 격리된 테넌트 영역                                 |
| Sealable Namespace    | 자기 Seal을 따로 가지는 Namespace                                   |
| Self-Initialization   | 설정 파일의 `initialize` 요청으로 첫 기동 때 스스로 초기화하는 기능 |
| Scan                  | 하위 경로까지 재귀로 목록을 받는 API 동작                           |

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- OpenBao 공식 문서: [openbao.org/docs](https://openbao.org/docs/) — ★★★☆☆
- Storage: [openbao.org/docs/configuration/storage](https://openbao.org/docs/configuration/storage/) — ★★★☆☆
- PebbleDB Storage: [openbao.org/docs/configuration/storage/pebbledb](https://openbao.org/docs/configuration/storage/pebbledb/) — ★★★☆☆
- Seal: [openbao.org/docs/configuration/seal](https://openbao.org/docs/configuration/seal/) — ★★★☆☆
- 선언형 플러그인: [openbao.org/docs/configuration/plugins](https://openbao.org/docs/configuration/plugins/) — ★★★☆☆
- Namespaces: [openbao.org/docs/concepts/namespaces](https://openbao.org/docs/concepts/namespaces/) — ★★★☆☆
- Self-Initialization: [openbao.org/docs/configuration/self-init](https://openbao.org/docs/configuration/self-init/) — ★★★☆☆
- Token 형식: [openbao.org/docs/concepts/tokens](https://openbao.org/docs/concepts/tokens/) — ★★★☆☆
- CHANGELOG: [github.com/openbao/openbao](https://github.com/openbao/openbao/blob/main/CHANGELOG.md) — ★★★☆☆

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

**마지막 업데이트**: 2026-12-21

© 2026 siasia86. Licensed under CC BY 4.0.
