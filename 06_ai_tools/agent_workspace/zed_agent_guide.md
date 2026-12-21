# Zed 에이전트 기능 가이드
<!-- reference: _reference/ai_agent_workspace_tools_official_notes.md -->

코드 편집기 Zed의 AI agent 기능(Agent Panel, 외부 agent 연결, Terminal Threads, Parallel Agents)만 정리합니다. 편집기 전체 사용법은 다루지 않습니다. 2026-12-08에 공식 문서(zed.dev/docs/ai)와 블로그, 공식 저장소(`zed-industries/zed`, v1.31.0)를 확인한 조사 문서이며, 설치·실행해 본 결과는 아닙니다. 다른 도구와의 비교는 [에이전트 운영 도구 비교](../ai_agent_workspace_tools_comparison.md)를 참고합니다.

## 목차

| 섹션                                                                                                                      |
|---------------------------------------------------------------------------------------------------------------------------|
| [1. 개요와 기본 정보](#1-개요와-기본-정보) / [2. 주요 기능](#2-주요-기능) / [3. 설치와 시작](#3-설치와-시작)              |
| [4. Claude Code와 Codex를 함께 쓰는 방식](#4-claude-code와-codex를-함께-쓰는-방식) / [5. 원격과 휴대폰](#5-원격과-휴대폰) |
| [6. 제한과 미검증 항목](#6-제한과-미검증-항목) / [참고 자료](#참고-자료)                                                  |

---

## 1. 개요와 기본 정보

Zed의 Agent Panel은 agent에 지시하고, 문맥을 넣고, 변경을 검토하고, 대화(thread)를 관리하는 곳입니다. 여기서 Zed 자체 agent와 외부 agent(Claude Code·Codex 등)를 함께 씁니다.

| 항목          | 내용                                                                                                                                                                   |
|---------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 공식 저장소   | [`zed-industries/zed`](https://github.com/zed-industries/zed), 문서 [zed.dev/docs/ai](https://zed.dev/docs/ai/overview)                                                |
| 라이선스      | 저장소 최상위에 Apache-2.0과 GPL 라이선스 파일이 함께 있음(GitHub 표시는 NOASSERTION)                                                                                  |
| 확인한 버전   | v1.31.0(2026-12-02). 미리보기 버전 v1.32.0-pre가 따로 있음. 2026-12-21 확인 최신 릴리스는 v1.33.0(2026-12-16), 미리보기는 v1.34.0-pre이며 그 변경은 다시 확인하지 않음 |
| 지원 운영체제 | macOS 12 이상, Windows 10 1903+·11 22H2+(64비트), Linux x86_64·aarch64(Vulkan 1.3)                                                                                     |
| 외부 agent    | 외부 agent 문서 기준 Claude·Codex·OpenCode·Copilot·Cursor·Pi Coding Agent 등("This list is curated, not exhaustive.")                                                  |
| 휴대폰        | 공식 휴대폰 접속 기능을 찾지 못함                                                                                                                                      |
| 확인일        | 2026-12-08                                                                                                                                                             |

[⬆ 목차로 돌아가기](#목차)

## 2. 주요 기능

| 기능             | 내용                                                                                                                        |
|------------------|-----------------------------------------------------------------------------------------------------------------------------|
| Zed Agent        | Zed 자체 agent. 모델 공급자·도구·profile·skill·MCP를 씁니다                                                                 |
| 외부 agent(ACP)  | Agent Client Protocol로 외부 agent를 Agent Panel에 붙입니다. "Extension-provided agents are deprecated"                     |
| Terminal Threads | Agent Panel 안에서 터미널을 열어 `claude`·`codex`·`amp`·`pi` 같은 CLI를 그대로 돌립니다(2026-05-20 블로그)                  |
| Parallel Agents  | 여러 대화를 동시에 돌립니다. "Each thread works independently with its own agent, context window, and conversation history" |
| worktree 격리    | 선택 기능. 대화마다 별도 Git worktree(분리된 HEAD에서 시작)를 줍니다                                                        |
| 대화 사이드바    | `cmd-alt-j`(macOS), `ctrl-alt-j`(Windows·Linux)                                                                             |

### 도구 권한 설정

Zed Agent의 도구 승인은 `agent.tool_permissions`로 정합니다.

```json
{
  "agent": {
    "tool_permissions": {
      "default": "confirm"
    }
  }
}
```

- 값은 `confirm`·`allow`·`deny`이고, 도구별 `default`와 `always_allow`·`always_deny`·`always_confirm` 규칙 목록을 둘 수 있습니다.
- 우선순위: 내장 보안 규칙 > deny > confirm > allow > 도구 기본값 > 전체 기본값.
- 🟡 미검증: 외부 agent 문서는 "Zed ACP/tool forwarding permissions may apply; native tool permissions depend on the agent."라고만 적었고 `tool_permissions` 이름으로 적용 여부를 밝히지 않습니다. 외부 agent의 권한은 그 agent 자체 설정도 따로 확인합니다.

[⬆ 목차로 돌아가기](#목차)

## 3. 설치와 시작

```bash
# macOS
brew install --cask zed

# Linux: 설치 스크립트 내용을 먼저 확인한 뒤 실행
curl -f https://zed.dev/install.sh | sh
```

```powershell
# Windows
winget install -e --id ZedIndustries.Zed
```

- 외부 agent는 Agent Panel에서 ACP Registry로 설치합니다.
- 🟡 미검증: 위 명령은 설치 문서 그대로이며 실행하지 않았습니다.

[⬆ 목차로 돌아가기](#목차)

## 4. Claude Code와 Codex를 함께 쓰는 방식

Zed에서 Claude Code를 쓰는 길은 두 가지입니다.

| 방식             | 동작                                                                                                                  | 로그인·과금                                                                                         |
|------------------|-----------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------|
| 외부 agent(ACP)  | 어댑터 `agentclientprotocol/claude-agent-acp`("Use Claude Agent SDK from any ACP client")가 Agent SDK로 Claude를 구동 | "Claude Agent owns its own authentication and billing". `/login`에서 API 키 또는 Claude Code 로그인 |
| Terminal Threads | Agent Panel 안의 터미널에서 실제 `claude` CLI를 실행                                                                  | Claude Code를 직접 쓸 때와 같음                                                                     |

- ACP 방식은 편집·검토 화면과 더 깊게 붙습니다. Zed 블로그: "Agents connected through ACP still offer tighter integration with Zed's editing and review workflows."
- Codex·OpenCode 등도 같은 두 방식(ACP 또는 터미널)으로 씁니다. Zed는 외부 agent에 요금을 받지 않습니다("Zed does not charge for External Agents").
- 🟠 블로그와 현재 정책의 차이: 2026-05-20 Zed 블로그는 6월 15일부터 구독 플랜의 Agent SDK 사용이 별도 한도로 바뀐다는 Anthropic 공지를 근거로 "Terminal Threads are now the only way to keep using Claude Code in Zed with your existing Claude subscription"이라고 적었습니다. 그러나 Anthropic 지원 문서는 "Update June 15, 2026: We've paused the previously-announced changes"라고 적었고, 2026-10-30 버전에서도 플랜 로그인 상태의 Agent SDK 사용은 구독 한도에서 차감된다고 설명합니다. 자세한 내용은 [비교 문서의 구독과 실행 방식 절](../ai_agent_workspace_tools_comparison.md#4-claude-구독과-실행-방식)에 있습니다.

[⬆ 목차로 돌아가기](#목차)

## 5. 원격과 휴대폰

| 항목            | 내용                                                                                                                  |
|-----------------|-----------------------------------------------------------------------------------------------------------------------|
| 원격 개발       | 원격 호스트에 headless 서버를 두고 SSH로 통신합니다. "AI features work in remote sessions, including the Agent Panel" |
| 외부 agent 원격 | "Check the specific agent's setup path when using SSH, dev containers" — agent마다 원격 설치 경로를 따로 확인         |
| 휴대폰          | 공식 기능 없음. 휴대폰에서 agent를 지켜봐야 하면 다른 도구와 조합합니다                                               |

[⬆ 목차로 돌아가기](#목차)

## 6. 제한과 미검증 항목

| 구분      | 내용                                                                                                                    |
|-----------|-------------------------------------------------------------------------------------------------------------------------|
| 🟡 미검증 | 설치·실행·외부 agent 연결을 직접 해 보지 않았습니다                                                                     |
| 🟡 미검증 | `tool_permissions`가 외부 agent에 적용되는지(문서는 "may apply"로만 적음)                                               |
| 🟡 미검증 | Parallel Agents의 첫 출시 버전(블로그 날짜 2026-04-22는 검색 결과로만 확인)                                             |
| 🔵 참고   | Terminal Threads 블로그(2026-05-20)에는 Anthropic 보류를 알리는 수정 표시가 없습니다(확인일 2026-12-08)                 |
| 🔵 참고   | 대화 가져오기는 Cursor·Gemini CLI를 지원하지 않습니다                                                                   |
| 🔵 참고   | Zed 자체 모델 요금: Personal 무료(자기 키·외부 agent), Pro 월 10달러(호스팅 토큰 5달러 포함), Business 좌석당 월 30달러 |

[⬆ 목차로 돌아가기](#목차)

## 참고 자료

- Zed AI 개요: [zed.dev/docs/ai/overview](https://zed.dev/docs/ai/overview) — ★★★☆☆
- 외부 agent: [zed.dev/docs/ai/external-agents](https://zed.dev/docs/ai/external-agents) — ★★★☆☆ (확인일 2026-12-08)
- Parallel Agents: [zed.dev/docs/ai/parallel-agents](https://zed.dev/docs/ai/parallel-agents) — ★★★☆☆
- 도구 권한: [zed.dev/docs/ai/tool-permissions](https://zed.dev/docs/ai/tool-permissions) — ★★★☆☆
- Terminal Threads 블로그(2026-05-20): [zed.dev/blog/terminal-threads](https://zed.dev/blog/terminal-threads) — ★★★☆☆ (확인일 2026-12-08)
- 설치·지원 운영체제: [저장소 `docs/src/installation.md`](https://github.com/zed-industries/zed/blob/main/docs/src/installation.md) — ★★★☆☆ (확인일 2026-12-08)
- Zed 요금: [zed.dev/pricing](https://zed.dev/pricing) — ★★★☆☆ (확인일 2026-12-08)
- 원격 개발: [zed.dev/docs/remote-development](https://zed.dev/docs/remote-development) — ★★★☆☆
- Claude ACP 어댑터: [GitHub](https://github.com/agentclientprotocol/claude-agent-acp) — ★★★☆☆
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

**마지막 업데이트**: 2026-12-21

© 2026 siasia86. Licensed under CC BY 4.0.
