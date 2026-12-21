# Orca 가이드
<!-- reference: _reference/ai_agent_workspace_tools_official_notes.md -->

Orca는 여러 coding agent를 각자의 git worktree에서 병렬로 돌리고, 결과를 비교·검토하는 데스크톱 작업 공간입니다. 휴대폰 앱과 원격 서버 실행도 지원합니다. 2026-12-08에 공식 저장소(`stablyai/orca`, v1.4.298)와 orca.dev 문서를 확인한 조사 문서이며, 설치·실행해 본 결과는 아닙니다. 다른 운영 도구는 [AI 에이전트 운영 도구](../ai_agent_workspace_tools.md), 다른 도구와의 비교는 [에이전트 운영 도구 비교](../ai_agent_workspace_tools_comparison.md)에 있습니다.

## 목차

| 섹션                                                                                                                      |
|---------------------------------------------------------------------------------------------------------------------------|
| [1. 개요와 기본 정보](#1-개요와-기본-정보) / [2. 주요 기능](#2-주요-기능) / [3. 설치와 시작](#3-설치와-시작)              |
| [4. Claude Code와 Codex를 함께 쓰는 방식](#4-claude-code와-codex를-함께-쓰는-방식) / [5. 원격과 휴대폰](#5-원격과-휴대폰) |
| [6. 제한과 미검증 항목](#6-제한과-미검증-항목) / [참고 자료](#참고-자료)                                                  |

---

## 1. 개요와 기본 정보

저장소 설명은 "Orca lets you run a fleet of bots with your own subscription"입니다. 공식 사이트는 `orca.dev`입니다(옛 주소 `onorca.dev`).

| 항목          | 내용                                                                                                                        |
|---------------|-----------------------------------------------------------------------------------------------------------------------------|
| 공식 저장소   | [`stablyai/orca`](https://github.com/stablyai/orca), 사이트 [orca.dev](https://orca.dev)                                    |
| 라이선스      | MIT                                                                                                                         |
| 확인한 버전   | v1.4.298(2026-12-08). 거의 매일 릴리스. 2026-12-21 확인 최신 릴리스는 v1.4.316(2026-12-20)이며 그 변경은 다시 확인하지 않음 |
| 지원 운영체제 | macOS(arm64·x64), Windows, Linux(AppImage, AUR)                                                                             |
| 휴대폰        | iOS·Android 앱(beta, 문서 "The mobile companion is in beta.")                                                               |
| 지원 agent    | "any CLI agent". README 로고 기준 Claude Code·Codex·Cursor·Copilot·Grok·OpenCode·Kiro 등 30여 개                            |
| 확인일        | 2026-12-08                                                                                                                  |

[⬆ 목차로 돌아가기](#목차)

## 2. 주요 기능

| 기능          | 내용                                                                                                            |
|---------------|-----------------------------------------------------------------------------------------------------------------|
| 두 실행 화면  | "Run any agent in Chat UI or as the raw CLI". 채팅 화면과 실제 CLI 터미널 중 고릅니다                           |
| 병렬 worktree | 한 작업을 여러 agent에 나눠 각자 worktree에서 실행하고 결과를 비교해 하나를 고릅니다                            |
| 리뷰          | AI가 만든 diff의 줄마다 주석을 달아 agent에 돌려보냅니다                                                        |
| CLI           | `orca worktree`·`terminal`·`file`·`automations` 등 명령 묶음. agent가 직접 작업 공간을 만듭니다                 |
| 사용량 표시   | 5시간·주간 사용 창과 80% 경고, 계정 전환. 비용은 추정이며 "Prefer the provider console for authoritative spend" |
| Bots          | Slack·GitHub·Linear 요청을 받아 agent가 처리합니다(Orca Cloud가 요청 본문을 최대 7일 보관)                      |

[⬆ 목차로 돌아가기](#목차)

## 3. 설치와 시작

```bash
# macOS: 이름 orca만 쓰면 관계없는 Plotly cask가 설치됨
brew install --cask stablyai/orca/orca

# Arch Linux
yay -S stably-orca-bin
```

- Windows·Linux AppImage는 [orca.dev](https://orca.dev) 또는 GitHub Releases에서 받습니다.
- `orca` CLI는 앱에 함께 들어 있고 설정 화면에서 등록합니다.
- 🟡 미검증: 위 명령은 README 그대로이며 실행하지 않았습니다.

[⬆ 목차로 돌아가기](#목차)

## 4. Claude Code와 Codex를 함께 쓰는 방식

| 항목        | 내용                                                                                                                     |
|-------------|--------------------------------------------------------------------------------------------------------------------------|
| 터미널 방식 | 설치된 CLI를 터미널 pane에서 그대로 돌립니다                                                                             |
| 채팅 방식   | 저장한 명령과 인자로 설치된 Claude CLI를 띄웁니다. 코드상으로는 Claude Agent SDK가 실제 CLI 프로세스를 띄우는 구조입니다 |
| 로그인      | 문서에 구독과 API 키 중 무엇을 쓰는지 적혀 있지 않습니다. Bots는 "your own sign-in for the agent you picked"를 씁니다    |
| 권한        | 채팅 방식에서 Claude·Codex마다 Manual·Auto·Yolo를 고릅니다. 승인을 기다리면 알림을 줍니다                                |
| 병렬 비교   | 같은 작업을 Claude Code와 Codex에 각자 worktree로 맡기고 diff를 비교합니다                                               |

- 🔵 채팅 방식의 SDK 사용은 문서가 아니라 저장소 코드(`package.json`의 `@anthropic-ai/claude-agent-sdk`, 프로세스 생성 코드 주석 "Orca retains process ownership")에서 확인했습니다.
- 🟠 Bots 문서는 "Orca's default chat permission is Full access"라고 적었습니다. 사람 없이 요청을 처리하는 bot에는 권한을 낮춰 둡니다.
- 🟠 구독 처리: 터미널 방식은 Claude Code를 직접 쓸 때와 같고, 채팅 방식은 Agent SDK 경유입니다. [비교 문서의 구독과 실행 방식 절](../ai_agent_workspace_tools_comparison.md#4-claude-구독과-실행-방식)을 함께 봅니다.

[⬆ 목차로 돌아가기](#목차)

## 5. 원격과 휴대폰

| 방식           | 내용                                                                                                   |
|----------------|--------------------------------------------------------------------------------------------------------|
| SSH 호스트     | "Agents keep running on the host; laptop reattaches"                                                   |
| 원격 Orca 서버 | 직접 관리하는 컴퓨터에서 `orca serve`. Tailscale 사용을 권장                                           |
| 클라우드 VM    | worktree마다 VM을 띄우는 실험 기능. 사용자의 클라우드 계정을 씀                                        |
| 휴대폰 짝짓기  | 일회용 코드·QR로 짝짓고 기기 토큰을 만듭니다. 코드는 휴대폰용 10분, runtime 클라이언트용 1시간 뒤 만료 |
| 휴대폰 연결    | Orca Relay(로그인 필요) 또는 LAN·Tailscale 직접 연결(기본 포트 6768). 세션은 데스크톱이 가집니다       |

- 🟡 미검증: Orca Relay의 종단 간 암호화 여부와 중계 서버 직접 운영 방법은 문서에서 찾지 못했습니다. 휴대폰 문서는 중계가 바깥으로 여는 WSS 연결을 쓴다는 전송 방식만 적었습니다.

[⬆ 목차로 돌아가기](#목차)

## 6. 제한과 미검증 항목

| 구분      | 내용                                                                                                                                  |
|-----------|---------------------------------------------------------------------------------------------------------------------------------------|
| 🟡 미검증 | 설치·실행·휴대폰 연결을 직접 해 보지 않았습니다                                                                                       |
| 🟡 미검증 | Claude 구독과 API 키 중 무엇을 쓰는지(문서에 없음), Claude 사용량을 읽는 방법과 계정 토큰 저장 위치                                   |
| 🟡 미검증 | Claude Code hook을 다루는 방식(문서에 없음)                                                                                           |
| 🟡 미검증 | 원격 수집이 기본으로 켜지는지(문서는 "optional"이라고만 씀)                                                                           |
| 🔵 참고   | 원격 수집 끄기: Settings → Privacy, `DO_NOT_TRACK=1`, `ORCA_TELEMETRY_DISABLED=1`. 끄기 전에 보낸 기록은 지워지지 않음                |
| 🔵 참고   | 원격 수집은 "designed to exclude file contents, prompts, agent responses"라고 적혀 있고, 설치 ID·OS 정보·기능 사용·토큰 수는 보냅니다 |

[⬆ 목차로 돌아가기](#목차)

## 참고 자료

- Orca: [GitHub](https://github.com/stablyai/orca), [orca.dev](https://orca.dev) — ★★★☆☆ (확인일 2026-12-08)
- Orca 채팅 화면: [orca.dev/docs/agents/native-chat](https://orca.dev/docs/agents/native-chat) — ★★★☆☆
- Orca 실행 방식: [orca.dev/docs/ways-to-run](https://orca.dev/docs/ways-to-run) — ★★★☆☆
- Orca 휴대폰: [orca.dev/docs/mobile](https://orca.dev/docs/mobile) — ★★★☆☆ (확인일 2026-12-08)
- Orca 원격 수집: [orca.dev/docs/telemetry](https://orca.dev/docs/telemetry) — ★★★☆☆
- Orca Bots 보안: [orca.dev/docs/bots/security](https://orca.dev/docs/bots/security) — ★★★☆☆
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

**마지막 업데이트**: 2026-12-21

© 2026 siasia86. Licensed under CC BY 4.0.
