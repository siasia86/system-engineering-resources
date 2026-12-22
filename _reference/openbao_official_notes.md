---
name: openbao-official-notes
description: OpenBao의 운영 주체·라이선스·릴리스·Vault와의 차이·이전·Storage·Seal 공식 문서 검증 노트.
tags:
  - openbao
  - vault
  - secrets
last_checked: 2026-12-22
sources:
  - https://openbao.org/
  - https://github.com/openbao/openbao/releases
  - https://github.com/openbao/openbao/blob/main/CHANGELOG.md
  - https://openbao.org/docs/install/
  - https://openbao.org/docs/platform/k8s/helm/
  - https://openbao.org/docs/configuration/storage/
  - https://openbao.org/docs/configuration/seal/
  - https://openbao.org/community/deprecation/
  - https://openbao.org/community/policies/migration/
  - https://openbao.org/community/policies/plugins/
  - https://openbao.org/docs/guides/migration/
  - https://openbao.org/docs/commands/
  - https://openbao.org/docs/api/libraries/
  - https://openbao.org/docs/concepts/dev-server/
  - https://openbao.org/docs/audit/
  - https://openbao.org/docs/api/auth/approle/
  - https://openbao.org/docs/concepts/seal/
  - https://openssf.org/blog/2025/06/17/openbao-joins-the-openssf-to-advance-secure-secrets-management-in-open-source/

## 운영 확인 항목 (v2.7.4 문서 원본, 2026-12-22)

- Seal 개념: 서버는 시작하면 sealed 상태.
- AppRole API: `secret_id_bound_cidrs`는 로그인할 수 있는 주소를 제한. `secret-id/destroy`·`secret-id-accessor/destroy`로 폐기.
- Audit: 켜진 장치가 모두 기록하지 못하면 요청에 응답하지 않음. 비차단 실패는 하나라도 기록하면 처리하지만, 차단(blocking) 실패가 있으면 풀릴 때까지 요청이 멈춤.

---

# OpenBao 공식 문서 참조 노트

## 1. 운영 주체와 라이선스

- 공식 사이트 하단: Linux Foundation OpenSSF가 관리하는 Sandbox 프로젝트입니다.
- OpenSSF 발표(2025-06-17): LF Edge에서 시작했고 기술 운영 위원회 결정으로 OpenSSF로 옮겼습니다.
- GitHub 저장소 라이선스는 `MPL-2.0`입니다. 저장소 생성일은 2023-11-09입니다.
- 갈라진 기준은 BSL 전환 전의 Vault MPL 코드(1.14 계열)입니다. 정확한 기준 commit 설명은 저장소 이슈 #282에 있고, 공식 FAQ 문장은 확인하지 못했습니다(미확인).

## 2. 릴리스

- 첫 정식 판 v2.0.0: 2024-07-17.
- 확인일 기준 최신 판 v2.7.4: 2026-12-17(보안 수정 중심). 함께 유지되는 판 v2.6.6: 2026-11-19.
- Helm chart 최신 0.30.9(2026-12-17, `openbao/openbao-helm` 릴리스). 공식 Helm 문서 예시는 0.4.0을 고정해 오래되었습니다.

## 3. Vault와의 차이

- 이전 방침: API 호환을 목표로 하고 Seal 호환은 제한적입니다. Vault Enterprise 기능은 역공학 없이 만들 수 없어 대상이 아닙니다. 플러그인이 아닌 `/sys` API는 호환 대상이 아닙니다.
- 플러그인 방침: Storage 플러그인을 제거하고 Raft로 단순화했습니다. 클라우드 Auth·Secret, 일부 DB, Consul·Nomad·Terraform·AD Secret Engine을 밖으로 옮겼습니다.
- 폐기 목록:
  - v2.7.0 제거: 내장 클라우드 KMS 자동 Unseal(awskms·gcpckms·azurekeyvault·ocikms·alicloudkms, KMS 플러그인으로 대체), HSM 배포판, 내장 LDAP·Kerberos·RADIUS, `file` Storage
  - v2.5.0 제거: `jsonx` Audit 형식, `aead` Seal
  - v2.3.2부터 API로 Audit Device 생성 기본 꺼짐
  - v2.8·v2.9 예정: Vault SDK 1.12 이전 플러그인 프로토콜, Raft `auto_join`, 사용자 지정 Token ID
- 추가 기능(CHANGELOG): 2.0.0 페이지 나누기, 2.1.0 Transactional Storage·PostgreSQL, 2.2.0 ACME Listener·Scan, 2.3.1 Namespaces, 2.4.0 선언형 자체 초기화·static Seal, 2.6.0 KMS 플러그인, 2.7.0 PostgreSQL 읽기 확장.

## 4. 이전과 호환

- 이전 안내 시험 조합: Vault 1.14.1(OSS) → OpenBao 2.2.0, Raft, Shamir. 더 높은 Vault 판과 Enterprise는 시험하지 않았고, Storage 호환은 보장하지 않습니다.
- Token: 새 Token은 `[sbr].<random>` 형식, Vault는 `{hvs,hvb,hvr}.`. 옛 Token은 TTL까지 받습니다.
- 환경 변수: `BAO_` 접두사를 우선하고 없으면 `VAULT_`를 읽습니다.
- 라이브러리·도구: Vault API 호환을 유지하려 하므로 대부분의 Vault 라이브러리·도구가 동작한다고 안내합니다.
- Terraform Vault provider·External Secrets·SOPS를 이름으로 든 공식 호환 문서는 찾지 못했습니다(미확인).

## 5. Storage와 Seal

- Storage 종류: Raft, PostgreSQL, PebbleDB(v2.7.0+, 단일 서버·HA 없음), In-memory. Raft·PostgreSQL 모두 운영 적합. 처음 운영한다면 PostgreSQL이 Raft보다 안전하게 운영하기 쉽다고 권합니다.
- Seal: 기본 Shamir. 내장 `static`·`transit`·`kmip`. 클라우드 KMS·PKCS#11 등은 v2.6.0+ KMS 플러그인.
- Static Seal 키: 32바이트 AES-256-GCM-96 키, `env://` 또는 `file://`로 제공.
- dev 서버: 메모리 저장, `127.0.0.1:8200`, TLS 없음. 운영 사용 금지 경고.

## 6. Linux 패키지 구성 (v2.7.4 `.release/`)

- `nfpm.yaml`: `/usr/bin/bao`, `/etc/openbao/openbao.hcl`·`openbao.env`(config|noreplace), `/usr/lib/systemd/system/openbao.service`. 의존 `openssl`.
- `preinst`: 시스템 계정 `openbao` 생성(셸 `/bin/false`).
- `postinst`: `/opt/openbao/tls`·`/opt/openbao/data` 생성, `CN=OpenBao` 자체 서명 인증서(RSA 4096, 1095일, SAN 없음) 생성, 이미 있으면 건너뜀, 권한 600/700.
- 기본 `openbao.hcl`: `ui = true`, `storage "pebbledb"` `/opt/openbao/data`, `listener "tcp"` `0.0.0.0:8200` TLS. CHANGELOG에 따르면 제거된 `file` 대신 `pebbledb`로 바뀜.
- `openbao.service`: `Type=notify`, `User=openbao`, `MemorySwapMax=0`, `ExecStart=/usr/bin/bao server -config=/etc/openbao/openbao.hcl`.
- 릴리스 파일: `openbao_<ver>_linux_amd64.deb`·`.rpm`·`.tar.gz`, `checksums.txt`, `.gpgsig`, `.sigstore.json`. GPG 공개키 `openbao-gpg-pub-20240618.asc`, 지문 `66D1 5FDD 8728 7219 C8E1 5478 D200 CD70 2853 E6D0`.
- `bao operator init` 기본값: `-key-shares=5`, `-key-threshold=3`.
- Self-Initialization은 자동 Unseal이 필요하고, root token을 돌려주지 않고 쓴 뒤 폐기합니다.
- 미실행: 이 노트의 설치 명령은 실제 서버에서 실행하지 않았습니다.
