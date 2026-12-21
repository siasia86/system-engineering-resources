# 에이전트 환경의 자격증명 취급

<!-- reference: _reference/local_credential_storage_official_notes.md -->

코딩 에이전트가 명령을 실행하는 환경에서 비밀번호·토큰·키가 에이전트의 문맥(대화, 도구 출력, 로그)에 닿지 않게 하는 구조와, 노출되었을 때의 처리를 정리합니다. 특정 도구에 묶이지 않는 원칙을 먼저 두고, 도구별 설정은 공식 문서에서 확인한 예로만 듭니다(2026-12-01 확인, Claude Code·Codex 설정은 2026-12-21 재확인). 위협 분류 전반은 [에이전트 보안 위협 점검](agent_security_risks.md)을 따릅니다.

## 목차

| 섹션                                                                                                            |
|-----------------------------------------------------------------------------------------------------------------|
| [1. 왜 따로 다루나](#1-왜-따로-다루나) / [2. 값이 문맥에 닿는 경로](#2-값이-문맥에-닿는-경로)                   |
| [3. 값을 닿지 않게 하는 구조](#3-값을-닿지-않게-하는-구조) / [4. 승인과 비노출의 구분](#4-승인과-비노출의-구분) |
| [5. 도구별 설정 예](#5-도구별-설정-예) / [6. 노출되었을 때](#6-노출되었을-때) / [7. 점검표](#7-점검표)          |
| [8. 미확인](#8-미확인)                                                                                          |

## 1. 왜 따로 다루나

사람이 쓰는 스크립트에서는 값이 화면·기록에 남지 않게 하면 충분했습니다([스크립트의 비밀 값 처리](../04_security/hardening/secret_safe_script_patterns.md)). 에이전트 환경에는 위험이 두 가지 더 있습니다.

- 에이전트가 읽은 내용은 모델 입력이 되어 대화 기록, 세션 저장, 요약, 원격 서비스로 이어집니다. 사람이 보지 않아도 **읽은 순간 노출된 것**으로 봅니다.
- 에이전트는 문서·웹 페이지·도구 출력에 들어 있는 지시에 흔들릴 수 있습니다(프롬프트 주입). 값에 접근할 수 있는 에이전트는 그 값을 밖으로 보내라는 지시를 따를 수도 있습니다.

OWASP LLM Top 10(2026판)의 LLM02 Sensitive Information Disclosure와 LLM03 Excessive Agency가 이 두 위험에 해당합니다. LLM03은 "Limit the permissions that LLM tools are granted to other systems to the minimum necessary"를 권합니다.

[⬆ 목차로 돌아가기](#목차)

## 2. 값이 문맥에 닿는 경로

| 경로                 | 예                                                                      |
|----------------------|-------------------------------------------------------------------------|
| 파일 읽기            | `.env`, `~/.my.cnf`, `~/.aws/credentials`, 키 파일을 에이전트가 열어 봄 |
| 명령 출력            | `env`, `printenv`, `cat` 설정 파일, 디버그 출력이 도구 결과로 돌아옴    |
| 환경 변수 상속       | 에이전트 프로세스의 환경 변수가 모든 하위 명령에 그대로 전달됨          |
| 사용자가 붙여 넣음   | 오류 해결을 위해 토큰이 든 로그나 설정을 대화에 붙여 넣음               |
| 에이전트가 만든 코드 | 테스트 편의로 값을 코드·설정에 직접 적어 commit                         |
| 원격 도구 응답       | MCP 서버·API 응답에 토큰이 섞여 돌아옴                                  |

[⬆ 목차로 돌아가기](#목차)

## 3. 값을 닿지 않게 하는 구조

원칙은 **"에이전트는 값을 쓰는 명령을 실행할 수 있어도, 값을 볼 수는 없게"**입니다.

| 구조                     | 방법                                                                                     | 관련 문서                                                                                                                              |
|--------------------------|------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------|
| 키 인증                  | SSH 키·인증서처럼 비밀 값이 아닌 서명으로 인증. 개인 키는 에이전트(ssh-agent)에만 둠     | [SSH](../01_fundamentals/networking/ssh.md)                                                                                            |
| 보호 저장 + 실행 시 조회 | 명령이 보호 저장소에서 바로 읽어 표준 입력으로 넘김. 값이 출력에 나오지 않음             | [Linux](../04_security/hardening/linux_credential_storage.md), [Windows](../04_security/hardening/windows_dpapi_credential_manager.md) |
| 접속 프로필              | DB 접속을 이름 붙인 프로필로 저장하고 에이전트는 프로필 이름만 씀                        | [MySQL login path](../05_database/operations/mysql_login_path_credentials.md)                                                          |
| 대리 경로(proxy)         | 인증을 붙여 주는 중계 서비스·래퍼 스크립트만 에이전트에 열어 줌. 토큰은 중계 쪽에만 있음 | [MCP 서버 도입·운영 점검](mcp_server_adoption_checklist.md)                                                                            |
| 짧은 수명 토큰           | 작업마다 발급하고 끝나면 만료. 노출되어도 피해 시간이 짧음                               | [시크릿 관리](../04_security/hardening/secret_management.md)                                                                           |
| 격리 실행                | 자격증명이 없는 VM·컨테이너·샌드박스에서 실행                                            | [AI 에이전트 샌드박스 개념](../04_security/hardening/ai_agent_sandbox_concepts.md)                                                     |

- 에이전트를 실행하는 쉘의 환경 변수에 비밀을 넣어 두지 않습니다. 넣어 두면 에이전트가 실행하는 모든 명령이 그 값을 받습니다.
- 대리 경로를 MCP 서버로 만들 때는 받은 토큰을 그대로 다른 API로 넘기지 않습니다. MCP 보안 모범 사례(draft) 원문: "MCP servers MUST NOT accept any tokens that were not explicitly issued for the MCP server."
- 시험 환경용 계정은 운영과 나누고 권한을 최소로 둡니다. 노출을 전제로 설계하면 교체 비용이 줄어듭니다.

[⬆ 목차로 돌아가기](#목차)

## 4. 승인과 비노출의 구분

건별 승인(명령을 실행하기 전에 사람이 확인)과 값 비노출은 다른 통제입니다. 하나가 다른 하나를 대신하지 않습니다.

| 통제      | 막는 것                                 | 못 막는 것                                            |
|-----------|-----------------------------------------|-------------------------------------------------------|
| 건별 승인 | 원하지 않는 명령 실행(삭제, 배포, 전송) | 승인한 명령의 **출력**에 값이 섞여 문맥에 들어오는 것 |
| 값 비노출 | 값이 문맥·로그·원격 서비스로 가는 것    | 값을 쓰는 명령의 잘못된 실행                          |

- 예: `cat ~/.my.cnf`는 무해해 보여 승인하기 쉽지만, 승인하는 순간 비밀번호가 문맥에 들어갑니다. 승인 화면에서 "이 명령이 비밀을 출력하는가"를 따로 봅니다.
- 반대로 값을 숨겨도, 그 값으로 운영 DB에 쓰는 명령을 자동 실행하게 두면 위험은 남습니다. OWASP LLM03:2026: "Use human-in-the-loop control to require a human to approve high-impact actions before they are taken."
- 두 통제를 함께 두고, 승인 규칙에는 "비밀 파일을 출력하는 명령은 거부"를 넣습니다.

[⬆ 목차로 돌아가기](#목차)

## 5. 도구별 설정 예

공식 문서에서 확인한 설정이며, 도구 버전에 따라 바뀔 수 있습니다.

### Claude Code

```json
{
  "permissions": {
    "deny": ["Read(./.env)", "Read(./.env.*)", "Read(./secrets/**)"]
  }
}
```

- 한계: Read·Edit deny 규칙은 내장 파일 도구와 Claude Code가 분석할 수 있는 Bash 명령(`cat`, `head`, `tail`, `sed`, `tee` 등)에 적용됩니다. 공식 문서는 우회 예로 "A subprocess that reads or writes files indirectly, like a Python or Node script that opens files itself"를 들고, 운영체제 수준 제한이 필요하면 샌드박스를 켜고 샌드박스 밖 재시도(unsandboxed retry)를 끄라고 안내합니다.
- 샌드박스는 v2.1.341부터 `~/.ssh`(`known_hosts`·`allowed_signers`·공개 키 `*.pub` 최대 100개 제외), `~/.aws`, `~/.config/gcloud`, `~/.azure`, `~/.gnupg` 같은 흔한 자격증명 위치를 샌드박스 안 명령에서 기본으로 숨깁니다. 다만 npm·GitHub CLI·Git HTTPS·Docker·Kubernetes 자격증명과 환경 변수는 숨기지 않으며("Environment variables ... aren't covered"), 이 목록은 Read 도구와 샌드박스 밖에서 실행되는 명령에는 적용되지 않습니다. 추가로 막을 파일·변수는 `sandbox.credentials`(`files`, `envVars`)에 `deny`로 등록합니다.
- 공식 문서는 Bash 샌드박스가 보안 경계가 아니라고 밝힙니다("Bash sandboxing isn't a security boundary"). Claude Code 자체가 닿는 범위를 제한하려면 컨테이너·VM에서 실행합니다.
- `.claudeignore`는 효과가 없습니다("it has no effect"). 그 항목은 `Read` deny 규칙으로 옮깁니다.
- Claude Code 자체 인증 정보는 macOS Keychain(Keychain 쓰기가 거부되면 `~/.claude/.credentials.json`), Linux에서는 권한 `0600` 파일(`~/.claude/.credentials.json`)에 둡니다. 짧은 수명 토큰은 `apiKeyHelper` 스크립트로 받을 수 있습니다.

### Codex

```toml
# ~/.codex/config.toml
[shell_environment_policy]
inherit = "core"                 # 최소한의 변수만 상속 ("none"은 빈 환경)
ignore_default_excludes = false  # KEY·SECRET·TOKEN이 든 이름을 자동 제외
```

- 공식 원문: "`ignore_default_excludes` defaults to `true`, so Codex doesn't automatically remove variable names containing `KEY`, `SECRET`, or `TOKEN`." 기본값 그대로면 이런 이름의 변수도 하위 명령에 전달됩니다.
- 샌드박스 모드(`read-only`, `workspace-write`)와 네트워크 허용(`sandbox_workspace_write.network_access`)을 작업에 맞게 좁힙니다.

### 공통

- 도구의 거부 규칙은 보조 수단입니다. 비밀 파일을 작업 폴더 밖에 두고, 가능하면 자격증명이 없는 격리 환경에서 에이전트를 실행하는 것이 먼저입니다.

[⬆ 목차로 돌아가기](#목차)

## 6. 노출되었을 때

에이전트 문맥에 값이 들어간 것을 알았다면, 그 대화가 어디까지 저장·전송되었는지와 관계없이 노출로 처리합니다.

1. 값을 폐기·교체합니다. 대화를 지우거나 세션을 닫는 것으로는 부족합니다.
2. 그 값을 쓰는 보호 저장소·CI 변수·접속 프로필을 새 값으로 바꿉니다.
3. 노출 시점 이후 그 자격증명의 사용 기록을 확인합니다.
4. 에이전트가 같은 세션에서 만든 commit·파일에 값이 들어가지 않았는지 [gitleaks](../04_security/hardening/gitleaks_guide.md)로 검사합니다.
5. 값이 문맥에 들어온 경로(2절)를 막고 승인 규칙·거부 규칙을 고칩니다.

공통 교체 절차는 [스크립트의 비밀 값 처리](../04_security/hardening/secret_safe_script_patterns.md) 7절과 같습니다.

[⬆ 목차로 돌아가기](#목차)

## 7. 점검표

- [ ] 에이전트를 실행하는 쉘·서비스의 환경 변수에 비밀이 없다.
- [ ] 비밀 파일은 작업 폴더 밖에 있고, 도구의 읽기 거부 규칙에도 등록했다.
- [ ] 값을 쓰는 명령은 보호 저장소·접속 프로필·표준 입력으로 받으며, 출력에 값이 나오지 않는다.
- [ ] 승인 규칙이 비밀 파일 출력 명령과 고위험 명령을 따로 다룬다.
- [ ] 에이전트용 계정·토큰은 시험 전용이고 권한이 최소이며 수명이 짧다.
- [ ] 노출 시 교체 담당과 절차가 정해져 있다.

[⬆ 목차로 돌아가기](#목차)

## 8. 미확인

- 각 도구가 대화 기록·세션을 어디에 얼마나 보관하는지는 도구·플랜마다 달라 이 문서에서 다루지 않았습니다.
- MCP 보안 모범 사례 인용은 draft 버전 기준이며, 확정 버전과 문구가 같은지 대조하지 않았습니다.
- Codex `inherit`의 기본값은 공식 문서에 적혀 있지 않습니다.
- 위 설정 예는 이 저장소 환경에서 실행 시험하지 않았습니다.

[⬆ 목차로 돌아가기](#목차)

## 참고 자료

- [_reference/local_credential_storage_official_notes.md](../_reference/local_credential_storage_official_notes.md) — 공식 문구 대조 노트
- OWASP GenAI Security Project: [LLM Top 10 for 2026](https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/) — ★★★☆☆ (확인일 2026-12-09)
- OWASP: [LLM02:2026 Sensitive Information Disclosure (원문)](https://github.com/GenAI-Security-Project/GenAI-LLM-Top10/blob/main/2026/final/LLM02_SensitiveInformationDisclosure.md) — ★★★☆☆ (확인일 2026-12-09)
- OWASP: [LLM03:2026 Excessive Agency (원문)](https://github.com/GenAI-Security-Project/GenAI-LLM-Top10/blob/main/2026/final/LLM03_ExcessiveAgency.md) — ★★★☆☆ (확인일 2026-12-09)
- Claude Code: [Permissions](https://code.claude.com/docs/en/permissions), [Sandboxing](https://code.claude.com/docs/en/sandboxing), [Sandbox reference](https://code.claude.com/docs/en/sandbox-reference), [Security](https://code.claude.com/docs/en/security) — ★★★☆☆
- Codex: [Advanced configuration](https://learn.chatgpt.com/docs/config-file/config-advanced) — ★★★☆☆
- MCP: [Security Best Practices (draft)](https://modelcontextprotocol.io/specification/draft/basic/security_best_practices) — ★★★☆☆
- [에이전트 보안 위협 점검](agent_security_risks.md)

[⬆ 07 README로 돌아가기](README.md)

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
