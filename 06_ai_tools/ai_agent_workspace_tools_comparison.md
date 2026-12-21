# AI 에이전트 운영 도구 비교 (herdr·Orca·Zed·Paseo·T3 Code·opencode)
<!-- reference: _reference/ai_agent_workspace_tools_official_notes.md -->

Claude Code·Codex 같은 coding agent를 여러 개 돌리고, 원격이나 휴대폰에서 지켜보는 도구 여섯 개를 비교합니다. 2026-12-08에 각 도구의 공식 저장소·문서와 Anthropic 공식 문서를 확인한 조사 문서이며, 도구를 설치하거나 실행해 본 결과는 아닙니다. 도구별 자세한 내용은 [agent_workspace](agent_workspace/) 폴더의 안내 문서, omp·cmux 등 다른 도구는 [AI 에이전트 운영 도구](ai_agent_workspace_tools.md), agent 자체의 비교는 [AI 코딩 도구 비교](ai_coding_tools_comparison.md)에 있습니다.

## 목차

| 섹션                                                                                               |
|----------------------------------------------------------------------------------------------------|
| [1. 개요](#1-개요) / [2. 한눈에 보는 비교](#2-한눈에-보는-비교) / [3. 도구별 요약](#3-도구별-요약) |
| [4. Claude 구독과 실행 방식](#4-claude-구독과-실행-방식) / [5. 선택 기준](#5-선택-기준)            |
| [6. 도입 전 확인 사항과 미검증 항목](#6-도입-전-확인-사항과-미검증-항목) / [참고 자료](#참고-자료) |

---

## 1. 개요

여섯 도구는 같은 문제("agent를 여러 개, 오래, 어디서든")를 서로 다른 층에서 다룹니다.

```text
[편집기]          Zed                    - 코드 편집 화면 안에 agent 창과 터미널 대화
[에이전트 본체]   opencode               - 직접 코드를 읽고 고치는 agent(서버·웹 화면 포함)
[터미널 작업 공간] herdr                  - agent 터미널을 서버에 두고 상태 표시
[병렬 앱]         Orca                   - worktree마다 agent를 돌리고 diff 비교·검토
[관제 화면]       T3 Code                - 대화 단위로 여러 agent를 조작, 공급자 바꾸기
[원격 관제]       Paseo                  - 데몬 하나에 데스크톱·휴대폰·웹·CLI가 붙음
```

경계는 겹칩니다. Orca와 T3 Code도 휴대폰 원격을 지원하고, Paseo도 worktree와 여러 agent를 다룹니다. 위 구분은 각 도구가 가장 앞세우는 역할입니다.

[⬆ 목차로 돌아가기](#목차)

## 2. 한눈에 보는 비교

| 항목               | herdr                     | Orca                     | Zed(agent 기능)          | Paseo                          | T3 Code                      | opencode                     |
|--------------------|---------------------------|--------------------------|--------------------------|--------------------------------|------------------------------|------------------------------|
| 형태               | 터미널 다중화기(Rust)     | 데스크톱 앱              | 코드 편집기              | 데몬 + 여러 화면               | 데스크톱 앱 + 서버           | 터미널 agent + 서버          |
| 라이선스           | Apache-2.0                | MIT                      | Apache-2.0·GPL 혼합      | Apache-2.0(제3자 부분 제외)    | MIT(상표 제외)               | MIT                          |
| 확인한 버전        | v0.9.5                    | v1.4.298                 | v1.31.0                  | v0.20.2                        | v0.1.15                      | v2.4.6                       |
| 최신 릴리스(12-21) | v0.9.5                    | v1.4.316                 | v1.33.0                  | v0.22.1                        | v0.1.17                      | v2.6.6                       |
| Windows            | 정식 지원(일부 기능 제외) | 지원                     | 지원                     | 설치 파일 있음(지원 명시 없음) | 지원(winget·scoop)           | 내려받기 빌드                |
| Claude 실행        | CLI 그대로                | CLI 그대로 또는 SDK 채팅 | SDK(ACP) 또는 CLI 터미널 | CLI + Agent SDK                | Agent SDK로 Claude Code 구동 | Claude Code 구동 또는 API 키 |
| 휴대폰             | 전용 앱 없음(SSH)         | iOS·Android 앱(beta)     | 없음                     | iOS·Android 앱                 | iOS·Android 앱               | 미확인                       |
| 원격 경로          | SSH                       | SSH·`orca serve`·중계    | SSH 원격 개발            | 직접 연결·선택형 E2E 중계      | T3 Connect·LAN·Tailscale·SSH | `opencode serve`·터널        |
| worktree 병렬      | 직접 구성                 | 핵심 기능                | 선택 기능                | 지원                           | 대화별 지원                  | 하위 agent                   |
| agent 사이 넘기기  | socket API로 지시         | 같은 작업 병렬 비교      | 대화별 agent             | `/paseo-handoff`               | 대화 중 공급자 바꾸기        | 해당 없음(단일 agent)        |
| 원격 수집          | 문서 언급 없음            | 있음(끌 수 있음)         | 이 조사 범위 밖          | 없음("no telemetry")           | 기본 켜짐(끌 수 있음)        | 미확인                       |

- herdr Windows: 정식 지원입니다(공식 Windows 문서 "Native Windows support is generally available.", 확인일 2026-12-08). `herdr terminal attach`·live handoff·서명된 바이너리는 미지원이고 plugin은 preview입니다.
- "확인한 버전"은 이 문서의 기능 설명을 확인한 2026-12-08 값이고, "최신 릴리스(12-21)"는 2026-12-21에 GitHub "latest release" API로 확인한 값입니다. 새 버전의 기능 변경은 다시 확인하지 않았습니다. 여섯 도구 모두 릴리스가 잦습니다.

[⬆ 목차로 돌아가기](#목차)

## 3. 도구별 요약

| 도구     | 한 줄 요약                                                                    | 안내 문서                                                      |
|----------|-------------------------------------------------------------------------------|----------------------------------------------------------------|
| herdr    | agent CLI를 감싸지 않고 터미널만 맡아 끊김 없이 유지하고 상태를 표시          | [herdr 가이드](agent_workspace/herdr_guide.md)                 |
| Orca     | 한 작업을 여러 agent에 worktree로 맡겨 비교하고 diff를 검토, 휴대폰·원격 서버 | [Orca 가이드](agent_workspace/orca_guide.md)                   |
| Zed      | 편집기 안에서 ACP 외부 agent·Terminal Threads·Parallel Agents                 | [Zed 에이전트 기능 가이드](agent_workspace/zed_agent_guide.md) |
| Paseo    | 내 컴퓨터의 데몬에 휴대폰·웹·데스크톱이 붙어 agent를 원격 관제                | [Paseo 가이드](agent_workspace/paseo_guide.md)                 |
| T3 Code  | 대화 단위로 여러 agent를 다루고 대화 중 Claude→Codex로 넘김                   | [T3 Code 가이드](agent_workspace/t3_code_guide.md)             |
| opencode | 공급자를 가리지 않는 오픈소스 agent, 서버·웹 화면·ACP 지원                    | [opencode 가이드](agent_workspace/opencode_guide.md)           |

[⬆ 목차로 돌아가기](#목차)

## 4. Claude 구독과 실행 방식

도구가 Claude Code를 돌리는 방식은 크게 둘입니다.

| 방식         | 설명                                                              | 해당 도구                                                      |
|--------------|-------------------------------------------------------------------|----------------------------------------------------------------|
| CLI 그대로   | 터미널에서 수정하지 않은 `claude` CLI를 실행. 화면만 도구가 맡음  | herdr, Orca 터미널 방식, Zed Terminal Threads                  |
| SDK로 감싸기 | Claude Agent SDK로 Claude Code를 구동하고 도구 화면에 결과를 그림 | T3 Code, Paseo, Orca 채팅 방식, Zed ACP, opencode Claude Agent |

### Anthropic 공식 문서의 내용 (2026-12-08 확인)

- 정책 문서: "Developers building products or services that interact with Claude's capabilities, including those using the Agent SDK, should use API key authentication through Claude Console or a supported cloud provider."
- 같은 문서: 제3자 개발자가 자기 앱에 Claude.ai 로그인을 제공하거나 사용자 대신 구독 자격 증명으로 요청을 보내는 것을 허용하지 않습니다. 다만 최종 사용자가 "unmodified Claude Code binary with their own Claude subscription"으로 로그인하는 것은 막지 않습니다.
- 지원 문서(2026-10-30 버전): "Update June 15, 2026: We've paused the previously-announced changes to Claude Agent SDK usage." 그리고 "Claude Agent SDK, `claude -p`, and third-party app usage still draw from your subscription limits."
- 같은 지원 문서: Max·Ultra·Team 플랜의 월 API 크레딧은 연결된 Claude Console 조직의 API 키로 쓰는 Claude API·Agent SDK·`claude -p`에 적용됩니다. 플랜으로 로그인한 상태의 SDK·`claude -p` 사용은 구독 한도에서 차감됩니다.

### 정리

| 질문                                           | 2026-12-08 기준 답                                                                                                                                        |
|------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|
| 6월 15일부터 SDK 사용이 별도 한도로 바뀌었나   | 아닙니다. Anthropic이 같은 날 보류했습니다. Zed 블로그(2026-05-20)의 "터미널 방식만 구독 사용 가능" 설명은 보류 전 내용이며 블로그에 수정 표시는 없습니다 |
| SDK로 감싸는 도구는 구독 한도를 쓰나           | 지원 문서 기준 플랜 로그인 상태의 SDK·제3자 앱 사용은 구독 한도에서 차감됩니다. Paseo 문서도 같은 설명입니다                                              |
| 도구 회사가 Claude 로그인을 대신 제공해도 되나 | 정책 문서상 허용하지 않습니다. 여섯 도구는 모두 사용자가 설치·로그인한 Claude Code를 쓰는 구조입니다                                                      |
| 무엇을 우선 고르나                             | 정책이 바뀔 수 있으므로, 구독으로 쓸 때는 CLI 그대로 방식이 가장 영향이 적습니다                                                                          |

- 🟠 정책 해석: SDK로 감싸는 도구를 개인 구독으로 쓰는 것이 "ordinary, individual usage"에 드는지는 Anthropic 문서가 도구별로 답하지 않습니다. 회사 업무라면 API 키 또는 조직 계약 범위를 먼저 확인합니다.
- 🔵 6월 15일 변경의 첫 공지 원문은 찾지 못했고, 2차 보도(2026-05-14 무렵)와 지원 문서의 보류 공지로만 확인했습니다.

[⬆ 목차로 돌아가기](#목차)

## 5. 선택 기준

| 상황                                         | 우선 검토                  | 이유                                       |
|----------------------------------------------|----------------------------|--------------------------------------------|
| SSH 서버에서 agent를 오래 돌리고 끊김이 잦음 | herdr                      | 터미널을 서버에 두고 CLI를 그대로 실행     |
| 같은 작업을 여러 agent에 맡겨 결과를 비교    | Orca                       | worktree 병렬과 diff 검토가 핵심 기능      |
| 편집기를 떠나지 않고 agent 결과를 검토       | Zed                        | Agent Panel과 편집·검토 화면이 붙어 있음   |
| 휴대폰에서 자주 지켜보고 승인                | Paseo, T3 Code, Orca       | 세 도구 모두 iOS·Android 앱이 있음         |
| 외부 중계 없이 휴대폰 원격을 쓰고 싶음       | Paseo(중계 끔), herdr(SSH) | Paseo는 중계가 기본 꺼짐, herdr는 SSH만 씀 |
| 여러 PC의 agent를 한곳에서                   | T3 Code, Orca, herdr       | T3 Connect·원격 Orca 서버·저장한 SSH 기기  |
| Claude로 계획하고 Codex로 구현               | T3 Code, Paseo             | 대화 중 공급자 바꾸기, handoff skill       |
| 특정 모델 회사에 묶이지 않는 agent가 필요    | opencode                   | 여러 공급자를 한 agent에서 씀              |
| Windows에서 바로 쓰기                        | Orca, Zed, T3 Code, herdr  | Windows 설치 경로를 공식 안내함            |

[⬆ 목차로 돌아가기](#목차)

## 6. 도입 전 확인 사항과 미검증 항목

### 확인 사항

- **기본 권한:** T3 Code 새 대화의 기본값과 Orca Bots의 채팅 기본값은 Full access입니다. 처음에는 확인을 받는 모드로 낮춥니다.
- **원격 노출:** Paseo 데몬과 opencode 서버는 듣는 주소를 넓히면 접속 제어가 필요합니다. 비밀번호를 정하고 VPN·방화벽 안으로 제한합니다.
- **중계 서비스:** Orca Relay·T3 Connect는 회사 밖 서비스를 거칩니다. 암호화 방식이 문서에 없으므로 회사 코드에는 LAN·Tailscale·SSH 경로를 먼저 검토합니다.
- **원격 수집:** Orca·T3 Code는 사용 기록을 보냅니다(프롬프트·파일 내용은 제외한다고 적음). 끄는 방법은 각 안내 문서에 있습니다.
- **Claude 설정 변경:** herdr 연동 명령은 Claude Code의 `settings.json`에 hook을 더합니다. 실행 전 백업합니다.
- **worktree는 보안 경계가 아님:** 파일만 나눕니다. 권한·네트워크 격리는 [Harness Engineering](harness_engineering.md)을 참고합니다.
- **설치 스크립트:** `curl ... | sh` 방식은 실행 전 내용을 확인하고, 패키지 관리자가 있으면 그쪽을 우선합니다.

### 미검증 항목

| 항목                                                  | 상태                                          |
|-------------------------------------------------------|-----------------------------------------------|
| 여섯 도구의 설치·실행·휴대폰 연결                     | 🟡 미검증(직접 해 보지 않음)                  |
| Orca Relay·T3 Connect의 종단 간 암호화 여부           | 🟡 미검증(문서에 없음)                        |
| Orca가 Claude 구독과 API 키 중 무엇을 쓰는지          | 🟡 미검증(코드 주석으로만 추정)               |
| Paseo의 Windows 정식 지원, Claude API 키 지원         | 🟡 미검증                                     |
| 각 도구가 Claude Code hook을 다루는 방식              | 🟡 미검증(herdr의 `SessionStart` hook만 확인) |
| Zed `tool_permissions`가 외부 agent에 적용되는지      | 🟡 미검증(문서는 "may apply"로만 적음)        |
| opencode 공식 휴대폰 앱, Claude 구독 로그인 제거 이유 | 🟡 미검증(이유는 2차 자료만 있음)             |
| herdr의 원격 수집 여부                                | 🟡 미검증(문서 언급·코드 검색 결과 없음)      |
| Anthropic 6월 변경 첫 공지 원문                       | 🟡 미검증(2차 보도와 보류 공지로만 확인)      |

[⬆ 목차로 돌아가기](#목차)

## 참고 자료

- Anthropic 법률·준수: [code.claude.com/docs/en/legal-and-compliance](https://code.claude.com/docs/en/legal-and-compliance) — ★★★☆☆
- Anthropic Agent SDK와 구독 플랜: [support.claude.com](https://support.claude.com/en/articles/15036540-use-the-claude-agent-sdk-with-your-claude-plan) — ★★★☆☆ (확인일 2026-12-08)
- Zed Terminal Threads 블로그: [zed.dev/blog/terminal-threads](https://zed.dev/blog/terminal-threads) — ★★★☆☆ (확인일 2026-12-08)
- 6월 변경 보도(2차): [The Register](https://www.theregister.com/ai-ml/2026/05/14/anthropic-tosses-agents-into-the-api-billing-pool/5240748) — ★★☆☆☆
- herdr: [GitHub](https://github.com/herdrdev/herdr), [Windows 지원 문서](https://herdr.dev/docs/windows-beta/) — ★★★☆☆ (확인일 2026-12-08)
- Orca: [GitHub](https://github.com/stablyai/orca) — ★★★☆☆ (확인일 2026-12-08)
- Zed: [AI 문서](https://zed.dev/docs/ai/overview), [GitHub](https://github.com/zed-industries/zed) — ★★★☆☆ (확인일 2026-12-08)
- Paseo: [GitHub](https://github.com/getpaseo/paseo) — ★★★☆☆ (확인일 2026-12-08)
- T3 Code: [GitHub](https://github.com/pingdotgg/t3code) — ★★★☆☆ (확인일 2026-12-08)
- opencode: [GitHub](https://github.com/anomalyco/opencode) — ★★★☆☆ (확인일 2026-12-08)
- [공식 참조 노트](../_reference/ai_agent_workspace_tools_official_notes.md)
- [AI 에이전트 운영 도구](ai_agent_workspace_tools.md)
- [AI 코딩 도구 비교](ai_coding_tools_comparison.md)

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
