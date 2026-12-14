# herdr 가이드
<!-- reference: _reference/ai_agent_workspace_tools_official_notes.md -->

herdr는 coding agent가 도는 터미널을 백그라운드 서버에 맡기고, 각 agent가 일하는지·막혔는지를 표시하는 터미널 작업 공간입니다. 2026-12-08에 공식 저장소(`herdrdev/herdr`, v0.9.5)와 herdr.dev 문서를 확인한 조사 문서이며, 설치·실행해 본 결과는 아닙니다. 다른 운영 도구는 [AI 에이전트 운영 도구](../ai_agent_workspace_tools.md), 다른 도구와의 비교는 [에이전트 운영 도구 비교](../ai_agent_workspace_tools_comparison.md)에 있습니다.

## 목차

| 섹션                                                                                                                      |
|---------------------------------------------------------------------------------------------------------------------------|
| [1. 개요와 기본 정보](#1-개요와-기본-정보) / [2. 주요 기능](#2-주요-기능) / [3. 설치와 시작](#3-설치와-시작)              |
| [4. Claude Code와 Codex를 함께 쓰는 방식](#4-claude-code와-codex를-함께-쓰는-방식) / [5. 원격과 휴대폰](#5-원격과-휴대폰) |
| [6. 제한과 미검증 항목](#6-제한과-미검증-항목) / [참고 자료](#참고-자료)                                                  |

---

## 1. 개요와 기본 정보

공식 설명은 "the runtime your coding agents live on"입니다. tmux처럼 터미널을 서버에 두되, agent 상태를 알아보는 기능을 더했습니다. agent를 감싸지 않습니다. README: "herdr doesn't wrap or replace them; it owns their terminals."

| 항목          | 내용                                                                                         |
|---------------|----------------------------------------------------------------------------------------------|
| 공식 저장소   | [`herdrdev/herdr`](https://github.com/herdrdev/herdr), 사이트 [herdr.dev](https://herdr.dev) |
| 라이선스      | Apache-2.0                                                                                   |
| 확인한 버전   | v0.9.5(2026-10-14)가 최신 정식 릴리스. 별도 preview 버전이 있음(최근 2026-12-05)             |
| 형태          | Rust 단일 바이너리, 기존 터미널 안에서 실행("one rust binary, no electron")                  |
| 지원 운영체제 | macOS·Linux·Windows(정식 지원, 아래 참고)                                                    |
| 지원 agent    | Claude Code·Codex·Cursor·OpenCode·Grok 등 터미널에서 도는 agent                              |
| 확인일        | 2026-12-08                                                                                   |

- 🔵 Windows: 정식 지원입니다. 공식 Windows 문서(제목 "Windows support", 주소는 `/docs/windows-beta/`)가 "Native Windows support is generally available."이라고 적었습니다(확인일 2026-12-08). 같은 문서는 plugin을 preview("best-effort on Windows")로, `herdr terminal attach`·live server handoff·Unix 파일 기술자 넘기기·로컬 pane의 클립보드 이미지 연결·서명된 바이너리(SmartScreen 회피)를 미지원으로 적었습니다.

[⬆ 목차로 돌아가기](#목차)

## 2. 주요 기능

| 기능               | 내용                                                                                                 |
|--------------------|------------------------------------------------------------------------------------------------------|
| 분리해도 계속 실행 | 클라이언트를 닫거나 SSH가 끊겨도 터미널은 서버에서 계속 돕니다                                       |
| 재시작 뒤 복원     | 배치를 복원하고 지원 agent의 세션을 재개합니다. 다만 "the original processes do not survive"         |
| 상태 표시          | pane마다 working·blocked·idle을 표시해 답을 기다리는 agent를 바로 찾습니다                           |
| agent가 직접 조작  | agent가 CLI와 socket API로 pane을 만들고, 다른 agent에 지시하고, 다른 agent가 막힐 때까지 기다립니다 |
| 여러 기기          | 로컬과 저장한 SSH 기기를 한 창에서 다룹니다                                                          |
| 조작               | tmux식 prefix 키와 마우스를 모두 지원하고 plugin을 더할 수 있습니다                                  |

[⬆ 목차로 돌아가기](#목차)

## 3. 설치와 시작

```bash
# 설치 스크립트: 내용과 도메인을 먼저 확인한 뒤 실행
curl -fsSL https://herdr.dev/install.sh | sh
# 또는
brew install herdr
mise use -g herdr

# 작업 폴더에서 시작, ctrl+b q로 분리, herdr로 다시 연결
herdr
```

```powershell
# Windows (README의 설치 줄)
powershell -ExecutionPolicy Bypass -c "irm https://herdr.dev/install.ps1 | iex"
```

- 🟡 미검증: 위 명령은 README 그대로이며 실행하지 않았습니다. 엔드포인트 보호가 PowerShell 설치 줄을 막으면 Windows 문서가 명령 프롬프트에서 `curl.exe`로 설치하는 대안을 안내합니다.

[⬆ 목차로 돌아가기](#목차)

## 4. Claude Code와 Codex를 함께 쓰는 방식

herdr는 agent CLI를 그대로 터미널에서 돌립니다. agent의 로그인·구독·권한 확인 창은 원래 CLI의 것을 그대로 씁니다.

| 항목        | 내용                                                                                                         |
|-------------|--------------------------------------------------------------------------------------------------------------|
| 실행 방식   | 실제 CLI를 터미널에서 실행(감싸지 않음)                                                                      |
| Claude 연동 | `herdr integration install claude`로 Claude Code 설정 폴더에 hook 스크립트와 `settings.json` 항목을 더합니다 |
| hook 범위   | 연동 hook은 `SessionStart`(세션 식별)만 다룹니다. 상태는 "Herdr's screen manifest detection"으로 읽습니다    |
| 권한 확인   | Claude Code의 질문은 blocked로 표시됩니다. 답은 해당 pane에서 직접 합니다                                    |
| 여러 agent  | Claude Code·Codex를 pane별로 띄우고, agent끼리 socket API로 지시를 주고받을 수 있습니다                      |

- 🟠 연동 명령은 Claude Code 사용자 설정(`settings.json`)을 고칩니다. 실행 전에 설정 파일을 백업하고, 바뀐 hook 항목을 확인합니다.
- 🔵 구독: herdr는 CLI를 그대로 돌리므로 구독 처리는 Claude Code를 직접 쓸 때와 같습니다. 근거는 [비교 문서의 구독과 실행 방식 절](../ai_agent_workspace_tools_comparison.md#4-claude-구독과-실행-방식)에 있습니다.

[⬆ 목차로 돌아가기](#목차)

## 5. 원격과 휴대폰

| 항목      | 내용                                                                                                 |
|-----------|------------------------------------------------------------------------------------------------------|
| 원격      | SSH만 씁니다. `herdr --remote <host>`, 문서: "Remote attach uses your normal OpenSSH authentication" |
| 중계 서버 | 없습니다                                                                                             |
| 휴대폰    | 전용 앱이 없습니다. 휴대폰 SSH 터미널 앱으로 접속하는 방식입니다                                     |
| 넘기기    | `--handoff`는 실험 기능입니다                                                                        |

- 🔵 중계 서버가 없어 외부 서비스에 세션이 나가지 않습니다. 대신 휴대폰에서 쓰려면 SSH 접속 경로(VPN 등)를 직접 마련해야 합니다.

[⬆ 목차로 돌아가기](#목차)

## 6. 제한과 미검증 항목

| 구분      | 내용                                                                                                                                             |
|-----------|--------------------------------------------------------------------------------------------------------------------------------------------------|
| 🟡 미검증 | 설치·실행·SSH 원격 연결을 직접 해 보지 않았습니다                                                                                                |
| 🟡 미검증 | 원격 수집(telemetry) 여부. 문서에 언급이 없고 코드 검색 결과도 0건이지만 없다는 증거는 아님                                                      |
| 🔵 참고   | 연동 문서는 matcher 버전을 "Claude integration v10", 세션 복원 요구 버전을 "Claude Code version `6`"으로 따로 적고 둘의 관계는 설명하지 않습니다 |

[⬆ 목차로 돌아가기](#목차)

## 참고 자료

- herdr: [GitHub](https://github.com/herdrdev/herdr), [문서](https://herdr.dev/docs/) — ★★★☆☆ (확인일 2026-12-08)
- herdr 연동: [herdr.dev/docs/integrations](https://herdr.dev/docs/integrations/) — ★★★☆☆ (확인일 2026-12-08)
- herdr 유지·원격: [herdr.dev/docs/persistence-remote](https://herdr.dev/docs/persistence-remote/) — ★★★☆☆
- herdr Windows 지원(제목 "Windows support"): [herdr.dev/docs/windows-beta](https://herdr.dev/docs/windows-beta/) — ★★★☆☆ (확인일 2026-12-08)
- [공식 참조 노트](../../_reference/ai_agent_workspace_tools_official_notes.md)
- [AI 에이전트 운영 도구](../ai_agent_workspace_tools.md)
- [에이전트 운영 도구 비교](../ai_agent_workspace_tools_comparison.md)

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-12-02

**마지막 업데이트**: 2026-12-14

© 2026 siasia86. Licensed under CC BY 4.0.
