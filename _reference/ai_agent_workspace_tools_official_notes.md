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
last_checked: 2026-12-02
sources:
  - https://github.com/herdrdev/herdr
  - https://herdr.dev/docs/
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
  - https://zed.dev/docs/ai/external-agents
  - https://zed.dev/blog/terminal-threads
  - https://github.com/getpaseo/paseo
  - https://paseo.sh/docs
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
- 설치: `curl -fsSL https://herdr.dev/install.sh | sh`, `brew install herdr`, `mise use -g herdr`, Windows는 PowerShell 설치 스크립트(beta). 실행은 `herdr`, 분리는 `ctrl+b q`, 재연결은 `herdr`입니다.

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

### ccusage

- 설명: coding agent CLI의 로컬 기록에서 토큰 사용량과 비용을 분석합니다. `npx ccusage@latest`로 실행하며 `daily`·`weekly`·`monthly`·`session` 보고서와 Codex·OpenCode·Amp 등 출처별 명령(`ccusage codex daily` 등)을 제공합니다.

### 상태 주의

- Vibe Kanban(`BloopAI/vibe-kanban`)은 README 첫머리에 서비스 종료(sunsetting)를 알렸습니다.
- Crystal(`stravu/crystal`)은 저장소 설명에 Nimbalyst로 바뀌었다고 적었고 2026-02 이후 갱신이 없습니다.

## 4. 2026-12-02 재확인과 추가 도구

에이전트 운영 도구 여섯(herdr·Orca·Zed·Paseo·T3 Code·opencode) 비교를 위해 공식 저장소(GitHub API)와 공식 문서를 다시 확인했습니다. 일부 항목은 하위 조사 도구가 원문을 읽어 요약했고, 핵심 문장(Paseo 구독·중계, T3 Code 원격 수집·권한·FAQ, herdr README, Orca 원격 수집, Anthropic 정책 문장, opencode 변경 이력)은 원문에서 다시 대조했습니다.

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

- herdr: 새 정식 릴리스 없음(preview 판은 별도). README에 Windows 설치 줄(`install.ps1`) 추가. Windows 문서의 정식 지원 문구는 하위 조사 보고이며 원문 대조 못 함. Claude Code 연동은 `SessionStart` hook과 화면 감지. 원격은 SSH만.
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

## 5. 적용 범위와 제한

- 기능 설명은 각 README의 주장이며 성능 수치(예: 토큰 절감률)는 독립 검증하지 않았습니다.
- 설치 스크립트를 `curl | sh`로 실행하는 방식은 실행 전에 스크립트 내용과 출처를 확인합니다.
- 별 수·버전은 수시로 바뀌므로 문서에서 인용할 때 확인일을 함께 적습니다.
