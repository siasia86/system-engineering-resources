# 로컬 자격증명 보호 저장 개요
<!-- reference: _reference/local_credential_storage_official_notes.md -->

개인 PC·시험 VM에서 비밀번호·토큰을 평문 파일(`.env`, 스크립트 상수, 메모)에 두지 않고, 한 번 보호 저장소에 넣어 도구가 꺼내 쓰게 하는 방식의 선택 기준을 정리합니다. 운영체제·도구별 방법은 아래 여섯 문서로 이어지고, 서버·클라우드 규모의 비밀 관리는 [시크릿 관리](secret_management.md)에서 다룹니다.

## 목차

| 섹션                                                                                 |
|--------------------------------------------------------------------------------------|
| [1. 문서 지도](#1-문서-지도) / [2. 네 가지 방식 비교](#2-네-가지-방식-비교)          |
| [3. 보호 저장이 막는 것과 못 막는 것](#3-보호-저장이-막는-것과-못-막는-것)           |
| [4. 선택 순서](#4-선택-순서) / [5. 운영 원칙](#5-운영-원칙) / [6. 점검표](#6-점검표) |

---

## 1. 문서 지도

| 문서                                                                                        | 다루는 내용                                                   |
|---------------------------------------------------------------------------------------------|---------------------------------------------------------------|
| 이 문서                                                                                     | 방식 비교, 위협 모델, 선택 순서                               |
| [Windows DPAPI와 자격 증명 관리자](windows_dpapi_credential_manager.md)                     | DPAPI 범위, PowerShell 저장·조회, SecretManagement, cmdkey    |
| [Windows 자동 로그인과 LSA secret](windows_autologon_lsa_secret.md)                         | 평문 레지스트리와 LSA secret, 설정·확인·해제, 남는 위험       |
| [Linux 자격증명 보호 저장](linux_credential_storage.md)                                     | 파일 권한, 키 에이전트, secret-tool, pass, systemd credential |
| [MySQL 접속 자격의 보호 저장](../../05_database/operations/mysql_login_path_credentials.md) | login path, 옵션 파일, 소켓 인증, 시험 계정                   |
| [스크립트의 비밀 값 처리](secret_safe_script_patterns.md)                                   | 인자·환경 변수·기록·로그로 새는 경로, gitleaks                |
| [에이전트 환경의 자격증명 취급](../../07_ai_transformation/agent_credential_handling.md)    | 값이 에이전트 문맥에 닿지 않는 구조, 승인과 비노출            |
| [시크릿 관리](secret_management.md)                                                         | Ansible Vault, Secrets Manager, HashiCorp Vault, CI, KMS      |

[⬆ 목차로 돌아가기](#목차)

---

## 2. 네 가지 방식 비교

| 방식       | 예                                                     | 값이 놓이는 곳                                   | 맞는 규모                   |
|------------|--------------------------------------------------------|--------------------------------------------------|-----------------------------|
| 평문 파일  | `.env`, `~/.my.cnf`, 스크립트 상수                     | 디스크에 그대로                                  | 피함. 불가피하면 권한 600   |
| 보호 저장  | DPAPI, 자격 증명 관리자, secret-tool, pass, login path | 운영체제·사용자 키로 암호화(login path는 난독화) | 개인 PC, 시험 VM, 소수 도구 |
| 키 인증    | SSH 키, 클라이언트 인증서, 소켓 인증                   | 비밀 값 자체를 넘기지 않음                       | 접속 대상이 지원하면 우선   |
| 중앙 Vault | HashiCorp Vault, 클라우드 비밀 관리 서비스             | 중앙 서버, 접근 기록·수명 관리                   | 팀·서비스·운영 환경         |

- **키 인증**이 가능하면 그것이 먼저입니다. 저장할 비밀번호가 없으면 새어 나갈 비밀번호도 없습니다.
- **보호 저장**은 "평문 파일을 없애는 가장 가까운 단계"입니다. 설치할 서버가 없고 사용자 한 명이 쓰는 환경에 맞습니다.
- **중앙 Vault**는 여러 사람·서비스가 같은 비밀을 쓰고, 교체·감사·수명 관리가 필요할 때 씁니다. 개인 PC에서는 Vault 접속 토큰 자체를 다시 보호 저장에 두게 됩니다.

[⬆ 목차로 돌아가기](#목차)

---

## 3. 보호 저장이 막는 것과 못 막는 것

| 막는 것                                                       | 못 막는 것                                                  |
|---------------------------------------------------------------|-------------------------------------------------------------|
| 평문 파일이 화면 공유·스크린숏·백업 검색에 그대로 드러나는 일 | 같은 사용자 계정으로 실행되는 다른 프로세스의 의도적 복호화 |
| 저장소에 `.env`·설정 파일을 commit하는 사고                   | 그 컴퓨터의 관리자·root                                     |
| 파일만 다른 PC·다른 사용자에게 복사되었을 때의 노출           | 꺼낸 값이 명령줄·로그·에이전트 문맥으로 다시 새는 일        |
| 다른 사용자 계정의 단순 읽기                                  | 키로거, 화면 녹화 같은 악성 코드                            |

- 공식 문서들도 같은 한계를 적습니다. DPAPI: "all applications running under the same user can access any protected data that they know about." MySQL login path: "A user who can gain system administration privileges on your machine ... could unobfuscate the .mylogin.cnf file with some effort." Sysinternals Autologon: "a user with administrative rights can easily retrieve and decrypt it."
- 그러므로 보호 저장은 **우발적 노출을 줄이는 장치**로 이해하고, 계정 권한 최소화와 값 교체 절차를 함께 둡니다.
- 꺼낸 뒤의 처리(위 표 '못 막는 것' 열의 세 번째 행)가 가장 흔한 실패입니다. [스크립트의 비밀 값 처리](secret_safe_script_patterns.md)를 함께 적용합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 4. 선택 순서

```text
1. 비밀 값 없이 인증할 수 있는가? (SSH 키, 인증서, 소켓 인증)
   └─ 예 → 키 인증
2. 여러 사람·서비스가 같은 값을 쓰거나, 교체·감사 기록이 필요한가?
   └─ 예 → 중앙 Vault (시크릿 관리 문서)
3. 이 PC·VM의 한 사용자(또는 한 서비스)만 쓰는가?
   ├─ Windows 사용자 스크립트 → DPAPI(Export-Clixml) 또는 자격 증명 관리자
   ├─ Linux 데스크톱 → secret-tool, 헤드리스 → pass
   ├─ Linux 서비스 → systemd credential
   └─ MySQL 클라이언트 → login path
4. 위가 모두 불가능하다 → 권한 600 평문 파일 + 저장소 제외 + gitleaks
```

- 같은 값이 여러 방식에 중복 저장되지 않게 합니다. 교체할 때 한 곳을 빠뜨리면 그곳이 옛 값으로 남거나 실패합니다.
- 시험 VM은 이미지·스냅숏으로 복제되므로, 보호 저장한 값과 자동 로그인 설정이 사본에 따라가는지 확인합니다([Windows 자동 로그인](windows_autologon_lsa_secret.md) 8절).

[⬆ 목차로 돌아가기](#목차)

---

## 5. 운영 원칙

- **원본과 사본 구분**: 보호 저장소의 값은 사본입니다. DPAPI처럼 계정·PC에 묶인 저장은 비밀번호 재설정이나 PC 교체 때 사라질 수 있으므로, 원본 위치와 다시 넣는 절차를 정합니다.
- **시험 전용 계정**: 시험 환경에는 운영과 다른 계정을 만들고 권한을 최소로 둡니다. 노출되어도 피해가 시험 환경에 머물게 합니다.
- **한 번 넣고 여러 번 꺼냄**: 값은 사람이 한 번 입력하고, 도구는 이름으로 조회합니다. 스크립트에는 값이 아니라 항목 이름만 남습니다.
- **노출되면 교체**: 저장 위치를 고치는 것과 값을 바꾸는 것은 별개입니다. 노출이 의심되면 값부터 바꿉니다.
- **자동화 도구에 맡길 때**: Ansible 변수 암호화는 [Ansible Vault](../../02_infrastructure/iac/ansible_vault.md), Windows 원격 접속은 [Windows OpenSSH Server 설치](windows_openssh_install.md)의 키 인증을 참고합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 6. 점검표

- [ ] 작업 폴더·홈 디렉터리에 평문 비밀 파일이 남아 있지 않다.
- [ ] 키 인증으로 바꿀 수 있는 접속을 먼저 바꿨다.
- [ ] 보호 저장한 값마다 원본 위치, 사용하는 도구, 교체 절차를 기록했다(값 자체는 기록하지 않음).
- [ ] 스크립트·에이전트가 값을 꺼낸 뒤 명령줄·로그·출력에 남기지 않는다.
- [ ] 시험 계정은 운영 계정과 분리되어 있다.
- [ ] 저장소에 gitleaks pre-commit 검사가 있다.

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- [_reference/local_credential_storage_official_notes.md](../../_reference/local_credential_storage_official_notes.md) — 공식 문구 대조 노트
- OWASP Secrets Management Cheat Sheet: [cheatsheetseries.owasp.org](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html) — ★★★★☆
- CryptProtectData: [learn.microsoft.com/en-us/windows/win32/api/dpapi/nf-dpapi-cryptprotectdata](https://learn.microsoft.com/en-us/windows/win32/api/dpapi/nf-dpapi-cryptprotectdata) — ★★★☆☆
- systemd Credentials: [systemd.io/CREDENTIALS](https://systemd.io/CREDENTIALS/) — ★★★☆☆
- mysql_config_editor: [dev.mysql.com/doc/refman/8.4/en/mysql-config-editor.html](https://dev.mysql.com/doc/refman/8.4/en/mysql-config-editor.html) — ★★★☆☆

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-12-01

**마지막 업데이트**: 2026-12-21

© 2026 siasia86. Licensed under CC BY 4.0.
