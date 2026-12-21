---
name: ai-agent-workspace-tools-official-notes
description: AI 코딩 에이전트를 실행·관리·병렬화하는 도구(herdr, omp, Orca, pi, OpenCode, cmux, Claude Squad, container-use, ccusage, Zed, Paseo, T3 Code)의 공식 저장소·README 기반 참조 노트와 Anthropic의 Agent SDK 구독 정책.
tags:
  - ai-tools
  - coding-agent
  - herdr
  - oh-my-pi
  - orca
  - worktree
  - zed
  - paseo
  - t3code
last_checked: 2026-12-08
sources:
  - https://github.com/herdrdev/herdr
  - https://herdr.dev/docs/
  - https://herdr.dev/docs/windows-beta/
  - https://herdr.dev/docs/integrations/
  - https://github.com/can1357/oh-my-pi
  - https://omp.sh/
  - https://github.com/stablyai/orca
  - https://www.onorca.dev/docs
  - https://github.com/earendil-works/pi
  - https://github.com/anomalyco/opencode
  - https://github.com/manaflow-ai/cmux
  - https://github.com/smtg-ai/claude-squad
  - https://github.com/dagger/container-use
  - https://github.com/ccusage/ccusage
  - https://github.com/BloopAI/vibe-kanban
  - https://github.com/stravu/crystal
  - https://orca.dev/docs
  - https://github.com/zed-industries/zed
  - https://zed.dev/docs/ai/overview
  - https://zed.dev/pricing
  - https://github.com/zed-industries/zed/blob/main/docs/src/installation.md
  - https://zed.dev/docs/ai/external-agents
  - https://zed.dev/blog/terminal-threads
  - https://github.com/getpaseo/paseo
  - https://paseo.sh/docs
  - https://orca.dev/docs/mobile
  - https://github.com/pingdotgg/t3code
  - https://opencode.ai/docs
  - https://code.claude.com/docs/en/legal-and-compliance
  - https://support.claude.com/en/articles/15036540-use-the-claude-agent-sdk-with-your-claude-plan
---

# AI 에이전트 운영 도구 참조 노트

## 1. 확인 범위

2026-10-27에 각 도구의 공식 GitHub 저장소 정보(GitHub API)와 README를 직접 확인했습니다. 같은 이름의 fork·mirror 저장소가 여럿 있으므로 아래 저장소를 공식 원본으로 봅니다. 별 수·버전은 확인 시점 값이며 빠르게 바뀝니다.

## 2. 저장소 정보 (2026-10-27)

| 도구           | 공식 저장소                                 | 라이선스                         | 최신 릴리스           | 저장소 생성 | GitHub 별 |
|----------------|---------------------------------------------|----------------------------------|-----------------------|-------------|-----------|
| herdr          | `herdrdev/herdr`                            | Apache-2.0                       | v0.9.5 (2026-10-14)   | 2026-03-27  | 약 4.6만  |
| omp (Oh My Pi) | `can1357/oh-my-pi`                          | MIT                              | v18.13.1 (2026-10-27) | 2025-12-31  | 약 3.7만  |
| Orca           | `stablyai/orca`                             | MIT                              | v1.4.242 (2026-10-27) | 2026-03-17  | 약 10.7만 |
| pi             | `earendil-works/pi` (옛 `badlogic/pi-mono`) | MIT                              | v1.4.0 (2026-10-21)   | 2025-08-09  | 약 11.8만 |
| OpenCode       | `anomalyco/opencode` (옛 `sst/opencode`)    | MIT                              | v1.19.4 (2026-10-22)  | -           | 약 22.2만 |
| cmux           | `manaflow-ai/cmux`                          | 자체 라이선스(GitHub 분류 Other) | v0.65.2 (2026-10-16)  | -           | 약 2.9만  |
| Claude Squad   | `smtg-ai/claude-squad`                      | AGPL-3.0                         | v1.0.20 (2026-08-20)  | -           | 약 0.9만  |
| container-use  | `dagger/container-use`                      | Apache-2.0                       | v0.4.2 (2025-08-19)   | -           | 약 0.4만  |
| ccusage        | `ccusage/ccusage`                           | MIT(LICENSE 파일)                | v20.0.45 (2026-10-26) | -           | 약 1.9만  |

## 3. 도구별 README 확인 사항

### herdr

- 설명: "the runtime your coding agents live on". Rust 단일 바이너리이며 Electron을 쓰지 않습니다.
- 클라이언트를 닫거나 SSH가 끊겨도 터미널은 백그라운드 서버에서 계속 실행됩니다. 서버·기기 재시작 뒤에는 저장된 배치를 복원하고 지원 agent의 세션을 재개할 수 있지만 원래 프로세스는 살아남지 않습니다.
- 각 pane을 working·blocked·idle로 표시합니다. agent는 CLI와 socket API로 pane을 만들고 다른 agent에 지시하며, 다른 agent가 막힐 때까지 기다릴 수 있습니다.
- Claude Code·Codex·Cursor·OpenCode·Grok 등 기존 agent를 감싸거나 바꾸지 않고 터미널만 맡습니다. 저장한 SSH 기기를 한 창에서 함께 다룹니다. tmux식 prefix 키와 마우스를 모두 지원하며 plugin marketplace가 있습니다.
- 설치: `curl -fsSL https://herdr.dev/install.sh | sh`, `brew install herdr`, `mise use -g herdr`, Windows는 PowerShell 설치 스크립트(Windows 지원 상태는 4절). 실행은 `herdr`, 분리는 `ctrl+b q`, 재연결은 `herdr`입니다.

### omp (Oh My Pi)

- 설명: "Coding agent with the IDE wired in. Built by Stencil Labs." pi를 바탕으로 기능을 더한 coding agent이며 명령은 `omp`입니다.
- README의 주요 기능: 도구를 다시 호출할 수 있는 지속 Python·Bun 실행, 쓰기마다 LSP 연동(이름 바꾸기 등), 실제 디버거 구동(lldb, dlv, debugpy 등 DAP), schema로 검증한 결과를 돌려주는 subagent(격리된 worktree), 매 턴을 읽고 의견을 넣는 advisor 모델, 내용 hash로 편집 위치를 가리키는 Hashline 편집, Zed에서 쓰는 ACP, Cursor MDC·Cline·Codex `AGENTS.md` 등 기존 규칙 파일 8종 읽기, `omp commit`.
- 설치: `curl -fsSL https://omp.sh/install | sh`, `brew install can1357/tap/omp`, `bun install -g @oh-my-pi/pi-coding-agent`(권장), Nix. bun이 없으면 설치 스크립트가 미리 빌드한 바이너리를 받아 SHA-256을 확인합니다.

### Orca

- 설명: 여러 agent를 함께 다루는 데스크톱 작업 공간이며 자기 구독으로 어떤 coding agent든 실행합니다. 데스크톱(macOS·Windows·Linux)과 모바일 동반 앱(iOS·Android)이 있습니다.
- README의 주요 기능: 한 prompt를 여러 agent에 나눠 각자 git worktree에서 실행하고 결과를 비교해 고르는 병렬 worktree, 재시작 뒤에도 남는 터미널 분할, Chromium 창의 UI 요소를 prompt에 넣는 Design Mode, GitHub·Linear 연동, SSH worktree, AI diff 줄 단위 주석, `orca worktree create` 등을 쓰는 Orca CLI, Claude·Codex 사용량·한도 표시와 계정 전환, Computer Use.
- 지원 agent: 터미널에서 실행되는 CLI agent라면 모두 지원합니다.
- 설치: onorca.dev 내려받기 또는 GitHub 릴리스, `brew install --cask stablyai/orca/orca`(이름 `orca`만 쓰면 다른 Plotly cask), Arch는 `yay -S stably-orca-bin`.

### pi

- 설명: AI agent toolkit(통합 LLM API, agent loop, TUI, coding agent CLI). omp의 바탕입니다.
- 설치: `curl -fsSL https://pi.dev/install.sh | sh`, Windows PowerShell 설치 스크립트, 또는 `npm install -g --ignore-scripts @earendil-works/pi-coding-agent`. Node.js 22.19 이상이 필요합니다.

### OpenCode

- 설명: "The open source coding agent." 내장 agent 두 개를 `Tab`으로 바꿉니다. `build`는 기본 전체 권한, `plan`은 읽기 전용(파일 편집 거부, bash 실행 전 확인)입니다.
- 설치: `curl -fsSL https://opencode.ai/v2/install | bash`, `npm i -g @opencode/cli@latest`, `brew install anomalyco/tap/opencode-v2`, mise, Nix, 데스크톱 앱 `brew install --cask opencode-desktop`.

### cmux

- 설명: Ghostty 기반 macOS 터미널. agent가 응답을 기다리면 pane과 탭에 표시하고 알림을 모아 보여 줍니다. 터미널 옆 브라우저 분할, git branch·PR·포트를 보여 주는 사이드바, CLI·socket API를 제공합니다. Swift·AppKit으로 만든 macOS 전용 앱입니다.

### Claude Squad

- 설명: Claude Code·Codex·Gemini 등 터미널 agent 여러 개를 한 터미널 창에서 관리합니다. 작업마다 격리된 git workspace를 쓰고 적용 전 변경을 검토합니다. 백그라운드 자동 수락(yolo) 모드가 있습니다. 명령은 `cs`입니다.

### container-use

- 설명: coding agent에 컨테이너 기반 개발 환경을 주는 MCP 서버이자 CLI입니다. 각 agent가 자기 git branch의 새 컨테이너에서 일하며 명령 기록과 로그를 봅니다. Dagger 기반입니다. 마지막 릴리스는 2025-08이며 저장소 갱신은 2026-09입니다.
- 갱신(2026-12-21): GitHub API에서 `dagger/container-use`가 보관(`archived: true`, 읽기 전용) 상태입니다. 마지막 push는 2026-12-07이며 최신 릴리스는 그대로 v0.4.2(2025-08-19)입니다(https://github.com/dagger/container-use).

### ccusage

- 설명: coding agent CLI의 로컬 기록에서 토큰 사용량과 비용을 분석합니다. `npx ccusage@latest`로 실행하며 `daily`·`weekly`·`monthly`·`session` 보고서와 Codex·OpenCode·Amp 등 출처별 명령(`ccusage codex daily` 등)을 제공합니다.

### 상태 주의

- Vibe Kanban(`BloopAI/vibe-kanban`)은 README 첫머리에 서비스 종료(sunsetting)를 알렸습니다.
- Crystal(`stravu/crystal`)은 저장소 설명에 Nimbalyst로 바뀌었다고 적었고 2026-02 이후 갱신이 없습니다.

## 4. 2026-12-08 재확인

공식 저장소(GitHub API: 릴리스·라이선스·별 수·보관 여부)와 공식 문서를 다시 확인했습니다. 이 절의 값이 아래 5절(2026-12-02)과 다르면 이 절이 우선합니다. 보관(archived)된 저장소는 없습니다.

### 저장소 정보 (2026-12-08)

| 도구           | 공식 저장소            | 라이선스(GitHub 표시) | 최신 정식 릴리스          | GitHub 별 |
|----------------|------------------------|-----------------------|---------------------------|-----------|
| herdr          | `herdrdev/herdr`       | Apache-2.0            | v0.9.5 (2026-10-14)       | 약 5.5만  |
| Orca           | `stablyai/orca`        | MIT                   | v1.4.298 (2026-12-08)     | 약 16.5만 |
| Zed            | `zed-industries/zed`   | NOASSERTION           | v1.31.0 (2026-12-02)      | 약 9.7만  |
| Paseo          | `getpaseo/paseo`       | NOASSERTION           | v0.20.2 (2026-12-08)      | 약 2.7만  |
| T3 Code        | `pingdotgg/t3code`     | MIT                   | v0.1.15 (2026-12-08)      | 약 9.3만  |
| OpenCode       | `anomalyco/opencode`   | MIT                   | v2.4.6 (2026-12-08)       | 약 23.2만 |
| omp (Oh My Pi) | `can1357/oh-my-pi`     | MIT                   | v19.4.9 (2026-12-08)      | 약 4.1만  |
| pi             | `earendil-works/pi`    | MIT                   | v1.8.0 (2026-12-03)       | 약 12.6만 |
| cmux           | `manaflow-ai/cmux`     | NOASSERTION           | v0.65.2.2 (2026-10-27)    | 약 2.9만  |
| Claude Squad   | `smtg-ai/claude-squad` | AGPL-3.0              | v1.0.20 (2026-08-20)      | 약 0.9만  |
| container-use  | `dagger/container-use` | Apache-2.0            | v0.4.2 (2025-08-19)       | 약 0.4만  |
| ccusage        | `ccusage/ccusage`      | MIT                   | v20.1.2 (2026-11-25)      | 약 2.0만  |
| Vibe Kanban    | `BloopAI/vibe-kanban`  | Apache-2.0            | v0.1.48 계열 (2026-12-05) | 약 2.9만  |
| Crystal        | `stravu/crystal`       | MIT                   | v0.3.5 (2026-02-26)       | 약 0.3만  |

- OpenCode의 GitHub "Latest" 표시는 v2.4.6입니다.
- herdr는 정식 릴리스와 별도로 preview 판(최근 2026-12-05)을 냅니다. Zed는 v1.32.0-pre, T3 Code는 nightly 판이 따로 있습니다.
- Vibe Kanban README는 "Vibe Kanban is sunsetting."이라고 적었으나 릴리스는 이어집니다. Crystal은 저장소 설명에 "(Crystal is now Nimbalyst)"가 있고 2026-02-26 이후 push가 없습니다.

### 문서 확인 사항 (2026-12-08)

- herdr Windows: 공식 문서 [herdr.dev/docs/windows-beta](https://herdr.dev/docs/windows-beta/)(페이지 제목 "Windows support")가 "Native Windows support is generally available."이라고 적었습니다. 미지원: `herdr terminal attach`, live server handoff, Unix 파일 기술자 넘기기, Unix foreground process group, 로컬 pane의 클립보드 이미지 연결, 서명된 바이너리(SmartScreen 회피). plugin은 preview("best-effort on Windows"). 엔드포인트 보호가 PowerShell 설치를 막으면 `curl.exe` 대안을 안내합니다.
- herdr 연동: `herdr integration install claude`는 Claude 설정 폴더에 `hooks/herdr-agent-state.sh`를 쓰고 `settings.json`에 hook 항목을 더합니다. hook 이벤트는 `SessionStart`만 적혀 있고 상태는 "Herdr's screen manifest detection"으로 읽습니다. 판 표기는 "Claude integration v10"(matcher)과 세션 복원 요구 "Claude Code version `6`"이 따로 있습니다.
- Orca: 휴대폰 문서 "The mobile companion is in beta." 짝짓기 코드는 휴대폰용 10분, runtime 클라이언트용 1시간 뒤 만료. 기본 포트 6768. 중계는 WSS 연결이라는 전송 방식만 적혀 있고 종단 간 암호화 여부는 적혀 있지 않습니다.
- Zed: 외부 agent 문서 목록은 Claude·Codex·OpenCode·Copilot·Cursor·Pi Coding Agent("This list is curated, not exhaustive."). 권한은 "Zed ACP/tool forwarding permissions may apply; native tool permissions depend on the agent." 지원 운영체제(저장소 `docs/src/installation.md`): macOS 12.0 이상, Windows 10 1903+·11 22H2+(64비트), Linux x86_64·aarch64(Vulkan 1.3). 요금: Personal 무료, Pro 월 10달러(호스팅 토큰 5달러 포함), Business 좌석당 월 30달러. Terminal Threads 블로그(2026-05-20)에 보류 관련 수정 표시는 없습니다.
- Paseo: README 지원 agent에 fx·Hoplite 추가. Docker 실행 예시는 `docker run ... -e PASEO_PASSWORD=... ghcr.io/getpaseo/paseo:latest`. 보안 문서의 중계 기본 꺼짐·종단 간 암호화·접속 제어 문장은 그대로입니다. Windows 지원 명시 목록은 여전히 찾지 못했습니다(릴리스에 Windows x64·arm64 설치 파일 있음).
- T3 Code: README 지원 agent 목록에서 Cursor가 빠졌습니다. Windows PowerShell 설치 줄(`irm https://t3.codes/install.ps1 | iex`) 추가. T3 Connect 무료 호스트 3대, T3 Chat Pro 10대·Premier 100대. 기본 권한 Full access, 원격 수집·FAQ 문장은 그대로입니다.
- OpenCode: 설치(`/v2/install`, `opencode-v2`, `@opencode/cli`, mise 등)와 "Windows package managers are not supported." 그대로. 서버 포트 49374(Windows 28894), `opencode pair` 주소는 5분 뒤 만료. Claude Agent 공급자는 "install Claude Code 2.1.248 or later and sign in first."
- Anthropic 지원 문서: 최종 갱신 2026-10-30. 6월 15일 변경 보류와 구독 한도 차감 문장은 그대로입니다. 월 API 크레딧은 연결된 Console 조직의 API 키로 쓰는 Claude API·Agent SDK·`claude -p`에 적용됩니다.

### 미확인 (2026-12-08)

- Orca Relay·T3 Connect의 종단 간 암호화 여부, 중계 직접 운영 절차(Paseo 포함).
- Orca의 Claude 구독·API 키 사용 방식, 각 도구의 Claude Code hook 처리.
- herdr 원격 수집 여부, Paseo Windows 정식 지원, Zed `tool_permissions`의 외부 agent 적용 여부, OpenCode 공식 휴대폰 앱의 배포처.

## 5. 2026-12-02 재확인과 추가 도구

에이전트 운영 도구 여섯(herdr·Orca·Zed·Paseo·T3 Code·opencode) 비교를 위해 공식 저장소(GitHub API)와 공식 문서를 다시 확인했습니다. 핵심 문장(Paseo 구독·중계, T3 Code 원격 수집·권한·FAQ, herdr README, Orca 원격 수집, Anthropic 정책 문장, opencode 변경 이력)은 원문과 대조했습니다.

### 저장소 정보 (2026-12-02)

| 도구     | 공식 저장소          | 라이선스                                                  | 확인한 판             | 저장소 생성 | GitHub 별 |
|----------|----------------------|-----------------------------------------------------------|-----------------------|-------------|-----------|
| herdr    | `herdrdev/herdr`     | Apache-2.0                                                | v0.9.5 (2026-10-14)   | 2026-03-27  | 약 5.4만  |
| Orca     | `stablyai/orca`      | MIT                                                       | v1.4.286 (2026-12-01) | 2026-03-17  | 약 15만   |
| Zed      | `zed-industries/zed` | Apache-2.0·GPL 파일 공존(GitHub 표시 NOASSERTION)         | v1.30.2 (2026-11-25)  | 2021-02-20  | 약 9.6만  |
| Paseo    | `getpaseo/paseo`     | Apache-2.0, 제3자 구성 요소 제외(GitHub 표시 NOASSERTION) | v0.18.2 (2026-11-30)  | 2025-10-13  | 약 2.7만  |
| T3 Code  | `pingdotgg/t3code`   | MIT(상표 제외)                                            | v0.1.13 (2026-11-26)  | 2026-02-08  | 약 8.6만  |
| OpenCode | `anomalyco/opencode` | MIT                                                       | v2.4.3 (2026-11-29)   | 2025-04-30  | 약 23만   |

- OpenCode는 GitHub "Latest" 표시가 v1.19.6(2026-11-17)에 남아 있으나 v2.x 릴리스가 이어지고 문서도 v2 기준입니다.
- Orca 공식 사이트는 `orca.dev`로 바뀌었습니다.

### 10-27 이후 달라진 점

- herdr: 새 정식 릴리스 없음(preview 판은 별도). README에 Windows 설치 줄(`install.ps1`) 추가. Windows 정식 지원은 4절(2026-12-08) 참고. Claude Code 연동은 `SessionStart` hook과 화면 감지. 원격은 SSH만.
- Orca: "Run any agent in Chat UI or as the raw CLI". 채팅 방식은 코드상 `@anthropic-ai/claude-agent-sdk`로 실제 CLI 프로세스를 띄움. 휴대폰 앱(beta)과 Orca Relay·LAN·Tailscale 연결, `orca serve`, 클라우드 VM(실험). 원격 수집은 설정·`DO_NOT_TRACK=1`·`ORCA_TELEMETRY_DISABLED=1`로 끔.
- OpenCode: v1.3.0(2026-03-22) "Removed anthropic oauth plugin". v2.2.3(2026-10-30) Claude Agent 공급자 추가("Claude Agent in /connect to use your Claude Code login and models").

### 새로 확인한 도구

- Zed: 외부 agent는 ACP Registry로 설치하며 "Claude Agent owns its own authentication and billing". Claude 어댑터 `agentclientprotocol/claude-agent-acp`의 설명은 "Use Claude Agent SDK from any ACP client". Terminal Threads(2026-05-20 블로그), Parallel Agents, `agent.tool_permissions`. 공식 휴대폰 기능 없음.
- Paseo: "Paseo runs Claude Code through the official `claude` CLI and the Claude Agent SDK", "counts against your normal Claude plan limits". "Relay is off on new installations", 중계 사용 시 종단 간 암호화. "Paseo collects no telemetry, requires no account".
- T3 Code: Claude 어댑터가 Agent SDK 사용(`apps/server/package.json`). FAQ "Can I use T3 Code with my Claude Code subscription?" → "Yes." 새 대화 기본 권한 Full access. 원격 수집 기본 켜짐, `T3CODE_TELEMETRY_ENABLED=false`·`DO_NOT_TRACK=1`로 끔.

### Anthropic 정책

- 법률·준수 문서: Agent SDK를 쓰는 제품·서비스는 API 키 인증을 써야 하며, 제3자 개발자가 Claude.ai 로그인을 제공하는 것은 허용하지 않음. 최종 사용자가 "unmodified Claude Code binary with their own Claude subscription"으로 로그인하는 것은 막지 않음.
- 지원 문서(2026-10-30 판): "Update June 15, 2026: We've paused the previously-announced changes to Claude Agent SDK usage." "Claude Agent SDK, `claude -p`, and third-party app usage still draw from your subscription limits." 2026-10-07 갱신의 월 API 크레딧은 플랜 로그인 상태 SDK 사용에는 쓰이지 않음.
- Zed 블로그(2026-05-20)의 "Terminal Threads are now the only way to keep using Claude Code in Zed with your existing Claude subscription"은 보류 전 공지에 근거한 설명입니다.
- 6월 변경의 첫 공지 원문은 찾지 못했습니다(2차 보도만 확인).

### 미확인

- Orca Relay·T3 Connect의 종단 간 암호화 여부, 중계 직접 운영 절차(Paseo 포함).
- Orca의 Claude 구독·API 키 사용 방식(문서 없음), 각 도구의 Claude Code hook 처리.
- herdr 원격 수집 여부, Paseo Windows 정식 지원, Zed `tool_permissions`의 외부 agent 적용 여부, OpenCode 공식 휴대폰 앱.

## 6. 적용 범위와 제한

- 기능 설명은 각 README의 주장이며 성능 수치(예: 토큰 절감률)는 독립 검증하지 않았습니다.
- 설치 스크립트를 `curl | sh`로 실행하는 방식은 실행 전에 스크립트 내용과 출처를 확인합니다.
- 별 수·버전은 수시로 바뀌므로 문서에서 인용할 때 확인일을 함께 적습니다.
