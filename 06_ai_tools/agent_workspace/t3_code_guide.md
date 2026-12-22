# T3 Code 가이드
<!-- reference: _reference/ai_agent_workspace_tools_official_notes.md -->

T3 Code는 Claude Code·Codex 등 여러 coding agent를 한 앱에서 대화(thread) 단위로 다루고, 휴대폰이나 다른 컴퓨터에서 원격으로 조작하는 도구입니다. 2026-12-08에 공식 저장소(`pingdotgg/t3code`, v0.1.15)와 저장소 안 사용자 문서를 확인한 조사 문서이며, 설치·실행해 본 결과는 아닙니다. 다른 도구와의 비교는 [에이전트 운영 도구 비교](../ai_agent_workspace_tools_comparison.md)를 참고합니다.

## 목차

| 섹션                                                                                                                      |
|---------------------------------------------------------------------------------------------------------------------------|
| [1. 개요와 기본 정보](#1-개요와-기본-정보) / [2. 주요 기능](#2-주요-기능) / [3. 설치와 시작](#3-설치와-시작)              |
| [4. Claude Code와 Codex를 함께 쓰는 방식](#4-claude-code와-codex를-함께-쓰는-방식) / [5. 원격과 휴대폰](#5-원격과-휴대폰) |
| [6. 제한과 미검증 항목](#6-제한과-미검증-항목) / [참고 자료](#참고-자료)                                                  |

---

## 1. 개요와 기본 정보

저장소 설명은 "The best way to control Claude Code, Codex and more from any computer or phone"입니다. agent는 내 컴퓨터(호스트)에서 돌고, 데스크톱 앱·휴대폰 앱은 그 호스트를 조작합니다.

| 항목          | 내용                                                                                                                              |
|---------------|-----------------------------------------------------------------------------------------------------------------------------------|
| 공식 저장소   | [`pingdotgg/t3code`](https://github.com/pingdotgg/t3code), 사이트 [t3.codes](https://t3.codes)                                    |
| 라이선스      | MIT(소스 코드만 해당, 상표는 제외)                                                                                                |
| 확인한 버전   | v0.1.15(2026-12-08). nightly 버전이 따로 나옴. 2026-12-21 확인 최신 릴리스는 v0.1.17(2026-12-19)이며 그 변경은 다시 확인하지 않음 |
| 지원 운영체제 | macOS·Windows·Linux(Arch·Debian/Ubuntu·Nix), WSL                                                                                  |
| 지원 agent    | README 기준 Claude Code·Codex·OpenCode·Grok Build·Antigravity·Kiro·Pi·Muse Code·fx와 ACP를 지원하는 agent                         |
| 원격 수집     | 기본으로 사용 이벤트를 보냄. "Prompts, responses, file contents, and credentials are never included"                              |
| 확인일        | 2026-12-08                                                                                                                        |

[⬆ 목차로 돌아가기](#목차)

## 2. 주요 기능

| 기능            | 내용                                                                                                              |
|-----------------|-------------------------------------------------------------------------------------------------------------------|
| 대화별 worktree | "Each thread can work in its own worktree"                                                                        |
| 공급자 바꾸기   | "Change models in the middle of a thread. Let Claude hand a task to Codex."                                       |
| 넘길 때의 문맥  | 공급자를 바꾸면 이전 대화 일부를 정해진 토큰 상한 안에서 옮깁니다(`T3CODE_CONTEXT_HANDOFF_TOKEN_CAP`, 기본 16000) |
| 권한 모드       | Supervised·Auto-accept edits·Auto·Full access 네 단계. 관리 정책으로 쓸 수 있는 모드를 제한할 수 있음             |
| 원격 우선       | `t3 up`으로 아무 컴퓨터에서 띄우고 다른 곳에서 조작                                                               |

- 🟠 새 대화의 기본 권한은 **Full access**(확인 없이 명령 실행·편집)입니다. 공식 문서는 Full access에서도 Claude 자체 설정이 승인을 요구할 수 있다고 적었지만("Full access, Claude's own settings can still require approval"), 처음 쓸 때는 기본값을 한 단계 낮춰 두는 편이 안전합니다(Settings → Threads → New threads → Permissions).
- Full access보다 낮은 모드에서는 PR을 열며 로컬 Git hook(`pre-push` 등)이 실행될 때마다 확인을 받습니다.

[⬆ 목차로 돌아가기](#목차)

## 3. 설치와 시작

```bash
# macOS
brew install --cask t3-code

# Arch Linux
yay -S t3code-bin

# CLI(서버) 설치 스크립트: 내용을 먼저 확인한 뒤 실행
curl -fsSL https://t3.codes/install.sh | sh

# 설치 없이 한 번 실행
npx t3@latest
```

```powershell
# Windows
winget install T3Tools.T3Code
# 또는
scoop install extras/t3code
# CLI(서버) 설치 스크립트: 내용을 먼저 확인한 뒤 실행
irm https://t3.codes/install.ps1 | iex
```

- Debian/Ubuntu는 GitHub Releases의 `.deb`, Nix는 nixpkgs의 `t3code`를 씁니다. Scoop은 먼저 `scoop bucket add extras`가 필요합니다.
- CLI를 설치했으면 `t3`로 서버를 시작해 웹 앱을 엽니다. 대화를 시작하려면 agent(Claude Code·Codex 등)가 하나 이상 설치·로그인돼 있어야 합니다.
- 🟡 미검증: 위 명령은 README와 설치 문서 그대로이며 실행하지 않았습니다.

[⬆ 목차로 돌아가기](#목차)

## 4. Claude Code와 Codex를 함께 쓰는 방식

| 항목         | 내용                                                                                                                                 |
|--------------|--------------------------------------------------------------------------------------------------------------------------------------|
| 실행 방식    | Claude Agent SDK로 설치된 Claude Code를 구동합니다. 문서: "T3 Code drives your Claude Code installation, login, skills, and plugins" |
| 로그인       | `claude auth login`으로 로그인한 상태를 씁니다. FAQ "Can I use T3 Code with my Claude Code subscription?"의 답은 "Yes."              |
| API 키       | API 키·OpenRouter를 별도 공급자 항목으로 추가할 수 있습니다                                                                          |
| 권한 확인    | 모든 모드에서 SDK의 권한 콜백을 겁니다(소스 주석 "T3 installs canUseTool in every mode on purpose")                                  |
| Codex 넘기기 | 같은 대화 안에서 Claude → Codex로 공급자를 바꿉니다                                                                                  |

- 🔵 SDK 사용은 문서가 아니라 저장소 코드(`apps/server/package.json`의 `@anthropic-ai/claude-agent-sdk`, Claude 어댑터 파일)에서 확인했습니다.
- 🟠 구독 처리: Agent SDK로 감싸는 방식이 구독 한도에 어떻게 잡히는지는 Anthropic 정책을 따릅니다. [비교 문서의 구독과 실행 방식 절](../ai_agent_workspace_tools_comparison.md#4-claude-구독과-실행-방식)을 함께 봅니다.

[⬆ 목차로 돌아가기](#목차)

## 5. 원격과 휴대폰

휴대폰 앱(iOS·Android)은 "a remote control—your host computer runs the agents"입니다. 연결 방법은 네 가지입니다.

| 연결 방법  | 내용                                                                                                                                                                                    |
|------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| T3 Connect | 계정 로그인 필요. 트래픽은 Cloudflare tunnel(`cloudflared`)로 흐르고 T3 중계는 연결만 조율("without proxying"). 무료 계정은 호스트 3대까지(T3 Chat 유료 연결 시 Pro 10대·Premier 100대) |
| LAN 짝짓기 | `t3 up --lan`(또는 `t3 serve --lan`)으로 LAN에 연 뒤 `t3 pair`                                                                                                                          |
| Tailscale  | Tailscale HTTPS 주소로 연결                                                                                                                                                             |
| SSH        | SSH로 호스트에 연결                                                                                                                                                                     |

- 🟡 미검증: T3 Connect가 종단 간 암호화인지는 문서에 적혀 있지 않습니다. 회사 코드를 다룰 때는 LAN·Tailscale·SSH처럼 직접 관리하는 경로를 먼저 검토합니다.

[⬆ 목차로 돌아가기](#목차)

## 6. 제한과 미검증 항목

| 구분      | 내용                                                                                                               |
|-----------|--------------------------------------------------------------------------------------------------------------------|
| 🟡 미검증 | 설치·실행·휴대폰 연결을 직접 해 보지 않았습니다                                                                    |
| 🟡 미검증 | T3 Connect의 암호화 방식                                                                                           |
| 🟡 미검증 | Claude Code hook을 다루는 방식(권한 모드 설명 밖의 내용은 찾지 못함)                                               |
| 🔵 참고   | 원격 수집 끄기: `T3CODE_TELEMETRY_ENABLED=false` 또는 `DO_NOT_TRACK=1`. CI 환경에서는 기본으로 꺼짐                |
| 🔵 참고   | 버전 번호가 0.1.x이고, 공식 사이트와 README에 알파·베타 표시는 없습니다. 대화 저장 형식 V1→V2 이전 문서가 있습니다 |

[⬆ 목차로 돌아가기](#목차)

## 참고 자료

- T3 Code: [GitHub](https://github.com/pingdotgg/t3code), [t3.codes](https://t3.codes) — ★★★☆☆ (확인일 2026-12-08)
- 사용자 문서(저장소 `docs/user/`): [설치](https://github.com/pingdotgg/t3code/blob/main/docs/user/install.md), [권한 모드](https://github.com/pingdotgg/t3code/blob/main/docs/user/permission-modes.md), [원격 접속](https://github.com/pingdotgg/t3code/blob/main/docs/user/remote-access.md), [원격 수집](https://github.com/pingdotgg/t3code/blob/main/docs/user/telemetry.md), [FAQ](https://github.com/pingdotgg/t3code/blob/main/docs/user/faq.md) — ★★★☆☆ (확인일 2026-12-08)
- [공식 참조 노트](../../_reference/ai_agent_workspace_tools_official_notes.md)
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

**마지막 업데이트**: 2026-12-22

© 2026 siasia86. Licensed under CC BY 4.0.
