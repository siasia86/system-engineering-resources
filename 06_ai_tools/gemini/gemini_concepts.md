# Google Gemini 공통 개념과 제품 구분
<!-- reference: _reference/gemini_official_notes.md -->

Gemini는 Google의 생성형 AI 모델 계열이자, 그 모델을 쓰는 여러 제품(소비자 앱, 개발자 API, 기업용 클라우드 플랫폼, 코딩 도구)을 함께 가리키는 이름입니다. 같은 "Gemini"라도 제품마다 과금, 데이터 사용 정책, 인증 방식이 다르므로 먼저 어느 제품을 쓰는지 구분해야 합니다.

이 문서는 Gemini를 처음 다루는 사람이 **어떤 제품이 무엇을 하는지, 어디에 돈과 데이터가 걸리는지** 이해하기 위한 입문 문서입니다. 수치와 제품 상태는 2026-12-08 공식 문서 기준입니다. 모델 선택은 [모델 가이드](gemini_models_guide.md), 터미널 에이전트는 [Gemini CLI Linux 가이드](gemini_cli_linux_guide.md), 코드에서 호출하는 방법은 [API 가이드](gemini_api_guide.md)에서 다룹니다.

## 목차

| 섹션                                                                                     |
|------------------------------------------------------------------------------------------|
| [1. 모델과 제품의 구분](#1-모델과-제품의-구분) / [2. 제품 지도](#2-제품-지도)            |
| [3. 개발자 경로 선택](#3-개발자-경로-선택) / [4. 코딩 도구의 변화](#4-코딩-도구의-변화)  |
| [5. 데이터 사용 정책](#5-데이터-사용-정책) / [6. 계정과 비용](#6-계정과-비용)            |
| [7. Claude·Codex와 비교](#7-claudecodex와-비교) / [8. 추천 학습 순서](#8-추천-학습-순서) |

---

## 1. 모델과 제품의 구분

| 구분     | 역할                                         | 예시                                                |
|----------|----------------------------------------------|-----------------------------------------------------|
| 모델     | 입력을 이해하고 답을 생성                    | Gemini Helium, Gemini 4 Neon, Gemini 3.5 Flash-Lite |
| API      | 프로그램이 모델을 호출하는 통로              | Gemini API(Interactions API, generateContent)       |
| 플랫폼   | 인증·결제·한도·감사를 묶어 관리              | Google AI Studio, Gemini platform(구 Vertex AI)     |
| 에이전트 | 모델에 도구(파일·쉘·검색)를 붙여 작업을 진행 | Antigravity CLI, Gemini CLI, Jules                  |
| 앱       | 사람이 대화창에서 직접 사용                  | Gemini 앱(gemini.google.com), Workspace의 Gemini    |

- 모델 이름은 세대 숫자와 이름(Carbon·Neon·Hydrogen·Argon)이나 등급(Pro·Flash·Flash-Lite)을 붙입니다. 같은 모델을 여러 제품이 함께 씁니다.
- 2026-12-21 확인 기준 공식 모델 문서는 새 프로젝트의 시작 모델로 **Gemini Helium**(`gemini-helium`) 또는 **3.5 Flash-Lite**를 권장합니다. Helium은 모델 ID에 세대 숫자가 없습니다([모델 가이드](gemini_models_guide.md) 1절).
- 제품을 바꾸면 같은 모델이라도 과금 주체, 데이터 보관, 사용 한도가 바뀝니다.

[⬆ 목차로 돌아가기](#목차)

---

## 2. 제품 지도

| 제품                          | 대상             | 과금                                      | 비고                                               |
|-------------------------------|------------------|-------------------------------------------|----------------------------------------------------|
| Gemini 앱                     | 개인             | 무료, AI Plus·AI Pro·AI Ultra 구독        | 대화형 챗봇                                        |
| Gemini in Google Workspace    | 조직             | Workspace 라이선스에 추가                 | Gmail·Docs 등에서 사용, 조직 데이터 경계 유지      |
| Google AI Studio              | 개발자           | 화면 자체는 무료, 연결한 키의 사용량 과금 | 프롬프트 시험, API 키·결제·한도 관리               |
| Gemini API(Developer API)     | 개발자           | 무료 등급, 유료 Tier 1~3(선불 기본)       | API 키로 호출                                      |
| Gemini platform(구 Vertex AI) | 기업             | Google Cloud 결제                         | IAM·ADC 인증, 리전 선택, 거버넌스                  |
| Antigravity                   | 개발자           | 개인 개발자 무료, AI Pro·Ultra 한도 상향  | App·IDE·CLI(`agy`)·SDK를 갖춘 에이전트 개발 플랫폼 |
| Gemini CLI                    | Code Assist 조직 | Code Assist 라이선스 또는 유료 API 키     | 오픈소스 터미널 에이전트, 무료 개인 사용 종료      |
| Gemini Code Assist            | 조직             | Standard·Enterprise(신규 구독 판매 중단)  | IDE 확장과 agent mode                              |
| Jules                         | 개발자           | 무료·Pro·Ultra별 일일 작업 수             | GitHub 저장소를 VM에서 다루는 비동기 코딩 에이전트 |
| Firebase AI Logic             | 모바일·웹 앱     | 선택한 공급자(API 또는 platform) 과금     | 클라이언트 SDK, API 키를 서버 쪽 프록시에 둠       |

- Vertex AI의 문서 주소는 `gemini-enterprise-agent-platform` 경로로 옮겨졌고, SDK README는 "Gemini platform (formerly Vertex AI)"라고 씁니다. 이 문서는 **Gemini platform(구 Vertex AI)**으로 적습니다.
- 공식 개발자 문서 주소도 `ai.google.dev/gemini-api/docs`에서 `aistudio.google.com/docs`로 옮겨졌습니다. 옛 주소는 새 주소로 이동합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 3. 개발자 경로 선택

```text
모델을 코드에서 호출하려는가?
├── 개인·작은 팀, 빠른 시작        → Gemini API + AI Studio 키
├── 조직 계정, IAM·감사·리전 필요   → Gemini platform(구 Vertex AI)
└── 모바일·웹 앱에서 직접 호출       → Firebase AI Logic(키를 클라이언트에 두지 않음)

에이전트에게 코드 작업을 맡기려는가?
├── 개인 계정, 최신 Gemini 4        → Antigravity(CLI `agy`, IDE)
├── Code Assist 라이선스 보유 조직   → Gemini CLI 또는 Code Assist agent mode
└── GitHub 저장소의 비동기 작업      → Jules
```

- 같은 Google Gen AI SDK가 Gemini API와 Gemini platform을 모두 지원합니다. 시작은 API 키로 하고, 운영 단계에서 클라이언트 설정만 바꿔 platform으로 옮기는 흐름을 공식 문서가 안내합니다([API 가이드](gemini_api_guide.md) 5절).
- 무료 등급 API는 입력이 제품 개선에 쓰이므로 업무 자료를 넣는 시험은 유료 등급이나 platform에서 합니다(5절).

[⬆ 목차로 돌아가기](#목차)

---

## 4. 코딩 도구의 변화

2026년 코딩 도구 구성이 크게 바뀌었습니다. 옛 자료를 따라 설치하기 전에 현재 상태를 확인합니다.

| 날짜       | 변화                                                                                                         |
|------------|--------------------------------------------------------------------------------------------------------------|
| 2026-05-19 | Google이 Gemini CLI에서 Antigravity CLI로의 전환을 공지                                                      |
| 2026-06-18 | Gemini CLI의 무료 개인 사용(Code Assist for individuals)과 Google AI Pro·Ultra 사용이 Antigravity CLI로 이동 |
| 2026-06    | Interactions API GA, 새 프로젝트의 권장 API가 됨(generateContent는 legacy)                                   |
| 2026-10~11 | Gemini 4 세대(Argon·Carbon·Hydrogen·Neon) GA                                                                 |
| 2026-12-15 | Gemini API에서 `gemini-4-argon` 요청이 `gemini-4-carbon`으로 자동 전환(Argon deprecated)                     |

- Gemini CLI README 원문: "No free tier or Google AI plans", "Not optimized for Gemini 4+". Code Assist Standard·Enterprise, Code Assist for GitHub, 유료 API 키 사용자는 계속 쓸 수 있습니다.
- Gemini Code Assist는 "New Gemini Code Assist subscriptions are no longer available for purchase."라고 안내합니다. 기존 라이선스 조직만 해당합니다.
- 새로 시작하는 개인 개발자는 Antigravity를 먼저 검토합니다. Antigravity 세부 사용법은 이 저장소에서 아직 다루지 않습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 5. 데이터 사용 정책

| 경로                 | 입력·출력을 제품 개선에 쓰는지     | 근거 문구                                                                            |
|----------------------|------------------------------------|--------------------------------------------------------------------------------------|
| Gemini API 무료 등급 | 씀, 사람 검토 가능                 | "Do not submit sensitive, confidential, or personal information"                     |
| Gemini API 유료 등급 | 쓰지 않음(정책 위반 탐지용 기록만) | "Google doesn't use your prompts … or responses to improve our products"             |
| Gemini platform      | 고객 허가 없이 학습에 쓰지 않음    | Cloud 데이터 거버넌스 문서                                                           |
| Workspace의 Gemini   | 고객 허가 없이 학습에 쓰지 않음    | "does not use customer data for training models without customer's prior permission" |
| Gemini Code Assist   | 학습에 쓰지 않음                   | "Gemini doesn't use your prompts or its responses as data to train its models."      |
| Gemini 앱(개인)      | 활동 기록이 켜져 있으면 학습에 씀  | 활동 기록 설정과 사람 검토 안내                                                      |

- Gemini API 약관(2026-03-23 시행): EEA·스위스·영국 사용자에게 서비스할 때는 유료 등급만 허용됩니다.
- Interactions API는 요청을 기본 저장합니다(유료 55일, 무료 1일). 저장하지 않으려면 `store=false`를 씁니다([API 가이드](gemini_api_guide.md) 3절).
- 🟡 데이터 정책은 약관 개정으로 바뀝니다. 업무 자료를 넣기 전에 해당 제품의 최신 약관을 다시 확인합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 6. 계정과 비용

- **구독과 API는 별개입니다.** Gemini 앱 구독(AI Pro·Ultra)은 API 요금을 대신하지 않습니다. 다만 개인 구독자는 AI Studio 한도 상향과 월 API 크레딧을 받습니다.
- **Gemini API는 선불이 기본입니다.** 2026-03-23부터 새 결제 계정은 크레딧을 먼저 충전하고, 잔액이 0이면 그 결제 계정의 키가 모두 402 오류를 받습니다.
- **한도는 프로젝트 단위입니다.** "Rate limits are applied per project, not per API key." 키를 여러 개 만들어도 한도는 늘지 않습니다.
- **비용 요소:** 모델 단가, 입력 길이, thinking 토큰(출력으로 과금), 캐시 적중, Batch·Flex 사용(50% 할인), 검색 grounding 호출 수입니다. 세부는 [모델 가이드](gemini_models_guide.md) 2절에 있습니다.
- **지출 상한:** 등급별 결제 상한과 10분당 지출 상한이 있고, AI Studio에서 프로젝트별 월 상한(Experimental)을 둘 수 있습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 7. Claude·Codex와 비교

| 항목          | Gemini                                    | Claude                          | Codex                 |
|---------------|-------------------------------------------|---------------------------------|-----------------------|
| 대표 에이전트 | Antigravity CLI(`agy`), Gemini CLI(조직)  | Claude Code                     | Codex CLI·앱          |
| 지침 파일     | `GEMINI.md`(Gemini CLI, 이름 변경 가능)   | `CLAUDE.md`                     | `AGENTS.md`           |
| 모델 API      | Gemini API(Interactions), Gemini platform | Claude API, Bedrock 등 클라우드 | OpenAI API(Responses) |
| 추론량 조절   | `thinking_level`(minimal~xhigh)           | effort(low~max)                 | reasoning effort      |

- 세 도구 모두 지침 파일, MCP, 승인 모드, 비대화형 실행이라는 같은 틀을 갖습니다. 하나를 익히면 나머지 도구의 같은 기능을 찾기 쉽습니다.
- 각 도구 문서: [Claude Code 공통 개념](../claude/claude_code_concepts.md), [Codex 공통 개념](../codex/codex_concepts.md), [AI 코딩 도구 비교](../ai_coding_tools_comparison.md).

[⬆ 목차로 돌아가기](#목차)

---

## 8. 추천 학습 순서

1. 이 문서로 제품과 데이터 정책을 구분합니다.
2. [모델 가이드](gemini_models_guide.md)에서 Helium·Hydrogen·Neon·Carbon·Flash-Lite의 차이와 가격을 봅니다.
3. [API 가이드](gemini_api_guide.md)로 AI Studio 키를 만들고 Interactions API를 한 번 호출합니다.
4. 조직에 Code Assist 라이선스가 있으면 [Gemini CLI Linux 가이드](gemini_cli_linux_guide.md)로 터미널 에이전트를 설정합니다.
5. 운영 단계에서는 Gemini platform 전환, 지출 상한, 키 관리를 점검합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- [_reference/gemini_official_notes.md](../../_reference/gemini_official_notes.md) — 제품·정책 검증 근거 노트
- Gemini API docs: [aistudio.google.com/docs](https://aistudio.google.com/docs) — ★★★☆☆ (확인일 2026-12-08)
- Gemini models: [aistudio.google.com/docs/models](https://aistudio.google.com/docs/models) — ★★★☆☆ (확인일 2026-12-21)
- Gemini API terms: [aistudio.google.com/docs/terms](https://aistudio.google.com/docs/terms) — ★★★☆☆ (확인일 2026-12-08)
- Gemini platform overview: [docs.cloud.google.com/gemini-enterprise-agent-platform/overview](https://docs.cloud.google.com/gemini-enterprise-agent-platform/overview) — ★★★☆☆ (확인일 2026-12-08)
- Gemini CLI → Antigravity CLI 전환 공지: [developers.googleblog.com](https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli/) — ★★★☆☆ (확인일 2026-12-08)
- Gemini Code Assist overview: [docs.cloud.google.com/gemini/docs/codeassist/overview](https://docs.cloud.google.com/gemini/docs/codeassist/overview) — ★★★☆☆ (확인일 2026-12-08)
- Google Antigravity: [antigravity.google](https://antigravity.google/) — ★★★☆☆ (확인일 2026-12-08)
- Firebase AI Logic: [firebase.google.com/docs/ai-logic](https://firebase.google.com/docs/ai-logic) — ★★★☆☆

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-11-30

**마지막 업데이트**: 2026-12-21

© 2026 siasia86. Licensed under CC BY 4.0.
