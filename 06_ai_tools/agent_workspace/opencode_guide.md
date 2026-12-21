# opencode 가이드
<!-- reference: _reference/ai_agent_workspace_tools_official_notes.md -->

opencode는 모델 공급자를 가리지 않는 오픈소스 터미널 coding agent입니다. 이 묶음의 다른 도구가 agent를 띄우고 관리하는 쪽이라면, opencode는 agent 자체이면서 서버·웹 화면도 갖췄습니다. 2026-12-08에 공식 저장소(`anomalyco/opencode`)와 opencode.ai 문서·변경 이력을 확인한 조사 문서이며, 설치·실행해 본 결과는 아닙니다. 다른 도구와의 비교는 [에이전트 운영 도구 비교](../ai_agent_workspace_tools_comparison.md)를 참고합니다.

## 목차

| 섹션                                                                                                                      |
|---------------------------------------------------------------------------------------------------------------------------|
| [1. 개요와 기본 정보](#1-개요와-기본-정보) / [2. 주요 기능](#2-주요-기능) / [3. 설치와 시작](#3-설치와-시작)              |
| [4. Claude Code와 Codex를 함께 쓰는 방식](#4-claude-code와-codex를-함께-쓰는-방식) / [5. 원격과 휴대폰](#5-원격과-휴대폰) |
| [6. 제한과 미검증 항목](#6-제한과-미검증-항목) / [참고 자료](#참고-자료)                                                  |

---

## 1. 개요와 기본 정보

| 항목          | 내용                                                                                                                                        |
|---------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| 공식 저장소   | [`anomalyco/opencode`](https://github.com/anomalyco/opencode)(옛 `sst/opencode`), 문서 [opencode.ai/docs](https://opencode.ai/docs)         |
| 라이선스      | MIT                                                                                                                                         |
| 확인한 버전   | v2.4.6(2026-12-08, GitHub "Latest"). 현재 문서는 v2 기준. 2026-12-21 확인 최신 릴리스는 v2.6.6(2026-12-20)이며 그 변경은 다시 확인하지 않음 |
| 지원 운영체제 | CLI와 데스크톱 앱이 macOS·Windows(x64·ARM64)·Linux(.deb·.rpm·AppImage, x64·ARM64)용으로 나옴                                                |
| 모델 공급자   | models.dev 목록 기준 OpenAI·Anthropic·Google·xAI·Bedrock·Azure·Vertex·OpenRouter·Ollama·LM Studio·vLLM 등                                   |
| 확인일        | 2026-12-08                                                                                                                                  |

- 🔵 v2부터 설치 경로(`/v2/install`, `opencode-v2`)가 v1과 다릅니다. v1 기준 글의 설치 명령은 그대로 쓰지 않습니다.

[⬆ 목차로 돌아가기](#목차)

## 2. 주요 기능

| 기능       | 내용                                                                                                 |
|------------|------------------------------------------------------------------------------------------------------|
| 기본 agent | `build`(기본)와 `plan`. plan은 "Explores and plans without editing normal project files"             |
| 하위 agent | `general`, `explore`. 시작 agent는 `default_agent`로 정합니다                                        |
| 권한 규칙  | `{action, resource, effect}` 규칙 배열, effect는 `allow`·`ask`·`deny`. "The last matching rule wins" |
| 서버 방식  | `opencode serve`로 서버를 띄우고 다른 클라이언트가 `opencode --server <url>`로 붙습니다              |
| 웹 화면    | 같은 서버가 웹 UI를 제공합니다                                                                       |
| ACP        | `opencode acp`로 ACP agent로 동작합니다(예: Zed에서 사용). "doesn't support MCP over ACP"            |

- 🔵 기본 정책은 `*.env` 파일만 확인을 받고 나머지는 허용합니다. 규칙에 맞는 항목이 없으면 `ask`입니다. 저장소에 비밀 값 파일이 `.env` 말고 다른 이름으로 있으면 `deny` 규칙을 따로 더합니다.

[⬆ 목차로 돌아가기](#목차)

## 3. 설치와 시작

```bash
# 설치 스크립트: 내용을 먼저 확인한 뒤 실행
curl -fsSL https://opencode.ai/v2/install | bash
# 또는
brew install anomalyco/tap/opencode-v2
npm install -g @opencode/cli
mise use -g opencode

# 작업 폴더에서 실행
opencode
```

- 공식 문서: "Windows package managers are not supported." Windows는 내려받기 빌드(ARM64·x64·x64 baseline)를 씁니다.
- 🟡 미검증: 위 명령은 공식 문서 그대로이며 실행하지 않았습니다.

[⬆ 목차로 돌아가기](#목차)

## 4. Claude Code와 Codex를 함께 쓰는 방식

opencode에서 Claude 모델을 쓰는 길은 바뀌어 왔습니다.

| 시점               | 내용                                                                                                                                |
|--------------------|-------------------------------------------------------------------------------------------------------------------------------------|
| v1.3.0(2026-03-22) | "Removed anthropic oauth plugin". Claude 구독 로그인 경로를 뺐습니다. 이유는 변경 이력에 적혀 있지 않습니다                         |
| v2.2.3(2026-10-30) | "Use Claude Code in OpenCode": **Claude Agent** 공급자 추가. Claude Code를 설치해 `claude auth login` 한 뒤 `/connect`에서 고릅니다 |
| 현재               | Claude Agent 공급자는 내 컴퓨터의 Claude Code를 돌립니다("install Claude Code 2.1.248 or later"). 또는 Anthropic API 키로 연결      |

- ChatGPT Plus·Pro 로그인, GitHub Copilot 로그인도 공급자로 고를 수 있습니다. Codex를 따로 띄우는 대신 opencode 안에서 OpenAI 모델을 쓰는 방식입니다.
- 🔵 [2차 자료] Claude 구독 로그인을 뺀 이유를 Anthropic의 법적 요구로 설명하는 블로그 글이 있으나 공식 근거는 찾지 못했습니다.
- 🟠 Claude Agent 공급자가 구독 한도에 어떻게 잡히는지는 Anthropic 정책을 따릅니다. [비교 문서의 구독과 실행 방식 절](../ai_agent_workspace_tools_comparison.md#4-claude-구독과-실행-방식)을 함께 봅니다.

[⬆ 목차로 돌아가기](#목차)

## 5. 원격과 휴대폰

| 항목        | 내용                                                                                                      |
|-------------|-----------------------------------------------------------------------------------------------------------|
| 서버 포트   | 기본 49374(Windows는 28894)                                                                               |
| 인증        | Basic 인증. 사용자 이름 `opencode`, 비밀번호는 `OPENCODE_PASSWORD` 환경 변수                              |
| 원격 짝짓기 | `opencode pair`가 일회용 연결 주소(5분 뒤 만료)를 출력하고, `--remote`는 OpenTunnel을 거칩니다            |
| 컨테이너    | `ghcr.io/anomalyco/opencode` 이미지                                                                       |
| 휴대폰      | 문서에 "Scanning the QR code from the OpenCode app" 문구가 있으나 공식 휴대폰 앱의 배포처는 확인하지 못함 |

- 🟠 서버를 외부에 열 때는 `OPENCODE_PASSWORD`를 반드시 정하고, 비밀번호 값은 쉘 기록이나 문서에 남기지 않습니다. 방법은 [비밀 값 안전 스크립트 패턴](../../04_security/hardening/secret_safe_script_patterns.md)을 참고합니다.

[⬆ 목차로 돌아가기](#목차)

## 6. 제한과 미검증 항목

| 구분      | 내용                                                                               |
|-----------|------------------------------------------------------------------------------------|
| 🟡 미검증 | 설치·실행·서버 연결을 직접 해 보지 않았습니다                                      |
| 🟡 미검증 | 공식 휴대폰 앱의 존재와 배포처(검색에는 제3자 앱만 나옴)                           |
| 🟡 미검증 | Claude 구독 로그인을 뺀 공식 이유                                                  |
| 🟡 미검증 | v2.4.3의 계정 순환(`configDir`) 기능은 검색 결과로만 확인                          |
| 🔵 참고   | 버전이 빠르게 바뀝니다(며칠 간격으로 릴리스). 명령은 공식 문서에서 다시 확인합니다 |

[⬆ 목차로 돌아가기](#목차)

## 참고 자료

- opencode: [GitHub](https://github.com/anomalyco/opencode), [문서](https://opencode.ai/docs) — ★★★☆☆ (확인일 2026-12-08)
- 공급자: [opencode.ai/docs/providers](https://opencode.ai/docs/providers) — ★★★☆☆ (확인일 2026-12-08)
- agent: [opencode.ai/docs/agents](https://opencode.ai/docs/agents) — ★★★☆☆
- 권한: [opencode.ai/docs/permissions](https://opencode.ai/docs/permissions) — ★★★☆☆
- 웹·서버: [opencode.ai/docs/cli/web](https://opencode.ai/docs/cli/web) — ★★★☆☆ (확인일 2026-12-08)
- ACP: [opencode.ai/docs/acp](https://opencode.ai/docs/acp) — ★★★☆☆
- 변경 이력 v1.3.0: [opencode.ai/changelog/v1.3.0](https://opencode.ai/changelog/v1.3.0.md) — ★★★☆☆
- 변경 이력 v2.2.3: [opencode.ai/changelog/v2.2.3](https://opencode.ai/changelog/v2.2.3) — ★★★☆☆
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
