---
name: gemini-official-notes
description: Google Gemini 모델 라인업·가격·폐기 일정, Gemini API·SDK·Interactions API, Gemini platform(구 Vertex AI), Gemini CLI v0.72.1과 Antigravity CLI 전환, 제품별 데이터 정책 공식 참조 노트
tags:
  - gemini
  - google
  - llm
  - gemini-cli
last_checked: 2026-12-08
sources:
  - https://aistudio.google.com/docs/models
  - https://aistudio.google.com/docs/choosing-a-model
  - https://aistudio.google.com/docs/pricing
  - https://aistudio.google.com/docs/thinking
  - https://aistudio.google.com/docs/deprecations
  - https://aistudio.google.com/docs/changelog
  - https://aistudio.google.com/docs/rate-limits
  - https://aistudio.google.com/docs/billing
  - https://aistudio.google.com/docs/api-key
  - https://aistudio.google.com/docs/libraries
  - https://aistudio.google.com/docs/get-started
  - https://aistudio.google.com/docs/interactions-overview
  - https://aistudio.google.com/docs/migrate-to-cloud
  - https://aistudio.google.com/docs/caching
  - https://aistudio.google.com/docs/batch-api
  - https://aistudio.google.com/docs/openai
  - https://aistudio.google.com/docs/terms
  - https://aistudio.google.com/llms.txt
  - https://github.com/googleapis/python-genai
  - https://docs.cloud.google.com/gemini-enterprise-agent-platform/overview
  - https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/google-models
  - https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/model-versions
  - https://deepmind.google/models/model-cards/gemini-4-hydrogen/
  - https://github.com/google-gemini/gemini-cli/tree/v0.72.1
  - https://geminicli.com/docs/
  - https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli/
  - https://developers.google.com/gemini-code-assist/docs/gemini-cli
  - https://docs.cloud.google.com/gemini/docs/codeassist/overview
  - https://github.com/google-github-actions/run-gemini-cli
  - https://gemini.google/subscriptions/
  - https://antigravity.google/
  - https://firebase.google.com/docs/ai-logic
---

# Google Gemini 공식 자료 참조 노트

| 항목               | 내용                                                                                 |
|--------------------|--------------------------------------------------------------------------------------|
| 확인일             | 2026-12-08                                                                           |
| 버전               | Gemini CLI v0.72.1(2026-12-07), google-genai·`@google/genai` 3.8.0(2026-12-08)       |
| 라이선스·인용 범위 | Google 문서는 Google 저작물. Gemini CLI 저장소는 Apache-2.0. 짧은 인용과 요약·링크만 |
| 표준 여부          | 공식 문서 기준. 가격·모델·한도는 자주 바뀜                                           |

## 1. 문서 위치 변경

- `ai.google.dev/gemini-api/docs/*`와 `/terms`는 `aistudio.google.com/docs/*`로 301 이동합니다(확인일 2026-12-08). 페이지 주소에 `.md`를 붙이면 Markdown 원문이 나오고, 목록은 `aistudio.google.com/llms.txt`에 있습니다. AI Studio 문서에는 마지막 업데이트 날짜 표시가 없습니다.
- `cloud.google.com/vertex-ai/generative-ai/docs/models`는 `docs.cloud.google.com/gemini-enterprise-agent-platform/models/google-models`로 이동했습니다(페이지 갱신 2026-12-07).
- Gemini CLI 문서 사이트는 `geminicli.com/docs/`입니다. `google-gemini.github.io/gemini-cli/`는 옛 무료 한도와 Gemini 2.5 Pro를 그대로 적고 있어 인용하지 않습니다.

## 2. 모델 라인업 (models, choosing-a-model)

| 모델 ID                  | 상태    | 출시       | thinking 단계(기본값)            | 무료 등급 |
|--------------------------|---------|------------|----------------------------------|-----------|
| `gemini-4-carbon`        | GA      | 2026-11-10 | low, medium(기본), high          | 없음      |
| `gemini-4-neon`          | GA      | 2026-11-18 | low, medium, high(기본), xhigh   | 없음      |
| `gemini-4-hydrogen`      | GA      | 2026-11-12 | low, medium, high(기본), xhigh   | 있음      |
| `gemini-4-argon`         | 폐기    | 2026-10-13 | low, medium(기본), high          | 없음      |
| `gemini-3.8-flash`       | Stable  | 2026-09-02 | low, medium(기본), high          | 있음      |
| `gemini-3.6-flash`       | Stable  | 2026-07-21 | minimal, low, medium(기본), high | 있음      |
| `gemini-3.5-flash-lite`  | Stable  | 2026-07-21 | minimal(기본), low, medium, high | 있음      |
| `gemini-3.1-flash-lite`  | Stable  | 2026-05-07 | minimal(기본)~high               | 있음      |
| `gemini-3.1-pro-preview` | Preview | 2026-02-19 | low, medium, high(기본)          | 없음      |
| `gemini-3-flash-preview` | Preview | 2025-12-17 | minimal~high(기본 high)          | 있음      |
| `gemini-2.5-flash-lite`  | Stable  | -          | thinking 기본 꺼짐               | 있음      |

- `gemini-4-argon`은 deprecated입니다. 2026-12-15부터 AI Studio에서 고를 수 없고 API 요청은 `gemini-4-carbon`으로 자동 전환되어 Carbon 요금으로 과금됩니다. 공식 권장 대체는 Carbon, 빠른 응답이 필요하면 Neon입니다.
- Gemini 4 공통: 입력은 텍스트·이미지·영상·음성·문서(PDF, Office, OpenDocument), 출력은 텍스트. 컨텍스트 1,048,576 토큰. 동기 호출의 최대 출력 기본값은 65,536이고, background 실행의 "long decode"는 1,048,576까지 가능합니다. 명시적 캐시는 지원하지 않습니다("Explicit caching is not supported.").
- 지식 기준일: Carbon·Neon·Hydrogen·3.8 Flash·3.6 Flash·3.5 Flash-Lite는 2026년 3월(DeepMind model card). 2.5 Flash-Lite는 2025년 1월.
- 공식 문서 기본 예시 모델은 `gemini-4-hydrogen`이며, 새 프로젝트에는 Hydrogen 또는 3.5 Flash-Lite를 권합니다. choosing 페이지의 업그레이드 표는 Argon → Carbon(빠른 응답은 Neon)입니다.
- 선택 기준 원문:
  - Hydrogen: "Fast and cost-efficient for everyday coding and agentic workflows."
  - Neon: "complex, interactive software engineering, dense knowledge work, and science workflows"
  - Carbon: "long-horizon asynchronous work and deep verification", "escalate to Carbon when Neon at `high` or `xhigh` thinking gets stuck."
  - 3.5 Flash-Lite: "fastest, lowest-cost general model for high-volume tasks"
- 조합 예: Carbon·Neon이 첫 턴에서 설계·원인 분석을 하고, `previous_interaction_id`로 Hydrogen에 넘겨 구현합니다.
- 선택 순서: "Before switching to a larger or smaller model, tune thinking_level."
- 별칭: `gemini-flash-latest`, `gemini-pro-latest`. 바꾸기 2주 전에 이메일로 알립니다. 현재 가리키는 모델은 미확인입니다.
- Preview 모델은 최소 2주 전 예고 후 폐기될 수 있습니다. 운영에는 stable ID를 권합니다("Most production apps should use a specific stable model.").
- 전문 모델: Live `gemini-4-live`(2026-12-02 출시, 3.8 Live는 이전 세대), 실시간 통역 `gemini-4-live-translate`, TTS `gemini-3.8-flash-tts`·`gemini-3.8-flash-lite-tts`, 음성 인식 `gemini-3.5-transcribe`, 이미지 `gemini-nano-banana-2.1`, 영상 `gemini-omni-1.2-flash`, 임베딩 `gemini-embedding-2`, 분류·점수 `gemini-decision-1`, 음악 `lyria-3.5`, 상호작용 월드 생성 `genie-4`.

## 3. thinking (thinking)

- 매개변수는 `thinking_level`(minimal, low, medium, high, xhigh)입니다. minimal은 Gemini 4와 3.8 Flash에서 지원하지 않습니다.
- `thinking_budget`은 Gemini 4에서 deprecated이며 `thinkingLevel`과 함께 보내면 400 오류가 납니다.
- thinking 토큰은 출력 토큰으로 과금되고, `max_output_tokens`는 thinking을 포함한 상한입니다.
- 비동기 아닌 호출에서 Carbon·Argon은 foreground 1회당 32,768 토큰 상한이 있습니다.

## 4. 가격 (pricing, 1M 토큰당 USD)

| 모델                   | 입력 / 출력                                            | 캐시 읽기                | 비고                  |
|------------------------|--------------------------------------------------------|--------------------------|-----------------------|
| gemini-4-carbon        | $4.00 / $20.00                                         | $0.20                    | Argon도 같은 가격     |
| gemini-4-neon          | $3.00 / $15.00                                         | $0.15                    |                       |
| gemini-4-hydrogen      | $1.50 / $7.50                                          | $0.075                   | 무료 등급 있음        |
| gemini-3.8-flash       | $1.50 / $7.50 (2026-12-31까지 할인 $0.75 / $3.75)      | $0.15 (할인 기간 $0.075) | 3.6 Flash도 같은 가격 |
| gemini-3.5-flash-lite  | $0.30 / $2.50                                          | $0.03                    |                       |
| gemini-3.1-flash-lite  | $0.25(음성 $0.50) / $1.50                              | $0.025                   |                       |
| gemini-3.1-pro-preview | $2.00 / $12.00 (200K 이하), $4.00 / $18.00 (200K 초과) | $0.20 / $0.40            | 프롬프트 길이별 가격  |

- Gemini 4는 암묵 캐시만 씁니다. "Runs by default on Gemini 4 prompts of at least 4,096 tokens and discounts cached input tokens by 95%"(choosing 페이지). Gemini 4는 밀려난 암묵 캐시 접두부를 암호화된 SSD에 최대 12시간 추가 요금 없이 보관합니다(changelog 2026-12-04). ZDR 예외 승인 프로젝트는 메모리 캐시만 씁니다.
- Batch·Flex는 표준의 50%입니다. Priority는 더 비쌉니다.
- 무료 등급 데이터는 "Used to improve our products: Yes", 유료는 "No"입니다.
- Google Search grounding(Gemini 3 이상): 월 5,000건 무료, 이후 1,000건당 $14, 하루 기본 1,500건.
- 기업용 Gemini platform 가격은 다를 수 있다고 적혀 있습니다. 그 가격 페이지는 읽지 않았습니다.

## 5. 폐기 일정 (deprecations)

- 원문: "The shutdown dates listed in the table indicate the earliest possible dates on which a model might be retired."
- `gemini-4-argon`: deprecated. 2026-12-15부터 `gemini-4-carbon`으로 자동 전환되고 Carbon 요금으로 과금됩니다. Carbon은 thinking 토큰을 더 쓸 수 있어 `thinking_level`·`max_output_tokens`·클라이언트 타임아웃을 점검하라고 안내합니다.
- `gemini-2.5-pro`: deprecated, AI Studio 선택 불가. 2026-12-01부터 API 요청이 `gemini-3.8-flash`로 자동 전환되고 3.8 Flash 요금으로 과금됩니다.
- `gemini-2.5-flash`: deprecated, AI Studio 선택 불가. 2026-12-01부터 `gemini-3.5-flash-lite`로 자동 전환됩니다.
- `gemini-2.5-flash-lite`: 폐기 예고 없음("remains available through the API until further notice"). models 페이지는 2.5 모델 접근을 과거에 사용한 사용자로 제한한다고 적습니다.
- 종료된 모델: gemini-2.0-flash 계열(2026-06-01), gemini-3-pro-preview(2026-03-09), gemini-3.1-flash-lite-preview(2026-05-25).
- 자동 전환: `gemini-3.5-flash` → `gemini-3.6-flash`, `gemini-3.7-flash` → `gemini-3.8-flash`.
- 예정: `gemini-3.1-flash-tts-preview` 2026-12-18(대체 3.8 Flash TTS·3.8 Flash-Lite TTS), `gemini-3.1-flash-lite` 2027-05-07(대체 3.5 Flash-Lite), `gemini-embedding-001` 2028-05-14.
- Gemini 4(Argon 제외), 3.8, 3.6, 3.5 Flash-Lite, 3.1 Pro preview, 3 Flash preview는 종료일 발표가 없습니다.
- Gemini platform 쪽(model-versions, 갱신 2026-12-07): GA 모델은 출시 후 최소 12개월 제공, 단기 모델(Carbon·Neon·Hydrogen 등)은 종료일 미발표, "at least 45 days to migrate". `gemini-4-argon`은 12개월 제공 표에 있어(2027-10-13 이후) API와 달리 자동 전환 공지가 없습니다. `gemini-3.7-flash`·`gemini-3.6-flash`는 2027-01-28 종료 예정(대체 Hydrogen)입니다. 2.5 Pro·Flash는 종료일 2026-10-20으로 적힌 채 12개월 제공 표에 남아 있어 실제 상태는 미확인입니다.

## 6. 사용 한도와 결제 (rate-limits, billing)

- "Rate limits are applied per project, not per API key." RPD는 태평양 시간 자정에 초기화됩니다.

| 등급   | 조건                                                 | 결제 상한         | 10분당 지출 상한 |
|--------|------------------------------------------------------|-------------------|------------------|
| Free   | 활성 프로젝트                                        | 해당 없음         | 해당 없음        |
| Tier 1 | 선불 $5 이상 충전, 후불은 결제 계정 연결             | $250              | $10              |
| Tier 2 | 선불 누적 $100(대기 없음), 후불 $100 결제 + 3일      | $2,000            | $200             |
| Tier 3 | 선불 누적 $1,000(대기 없음), 후불 $1,000 결제 + 30일 | $20,000~$100,000+ | $200             |

- 10분당 상한을 넘으면 429 `RESOURCE_EXHAUSTED`. 모델별 RPM·TPM·RPD는 페이지에 없고 AI Studio에서 봅니다.
- 신규 계정은 선불(Prepay)이 기본입니다(2026-03-23 시행). 잔액 0이면 그 결제 계정의 키가 모두 402를 받습니다. 프로젝트별 "Monthly spend cap"은 Experimental이며 약 10분 지연이 있습니다.

## 7. API와 SDK (libraries, get-started, interactions-overview, api-key, migrate-to-cloud)

- 공식 SDK(Google Gen AI SDK): `pip install google-genai`, `npm install @google/genai`, `go get google.golang.org/genai`, Java `com.google.genai:google-genai`, `dotnet add package Google.GenAI`.
- 옛 라이브러리(google-generativeai 등)는 "deprecated as of November 30th, 2025".
- 기본 API: llms.txt 원문 "Use the Interactions API (`client.interactions`) as the default … `generateContent` is still supported for existing integrations, but is considered a legacy API." interactions-overview는 2026년 6월 GA라고 적습니다.
- Interactions는 기본 저장(`store=true`)이며 보관 기간은 유료 55일, 무료 1일입니다. `store=false`면 background 실행과 `previous_interaction_id`를 쓸 수 없습니다. REST는 `POST /v1beta/interactions`에 `Api-Revision` 헤더를 붙입니다.
- python-genai 3.0.0(2026-11-06): Developer API 기본 버전이 `v1`로 바뀌었습니다. 명시적 캐시·Live API·`*-latest` 별칭 등은 v1beta 전용이며 `GOOGLE_GENAI_API_VERSION=beta`로 예전 동작을 씁니다.
- 환경 변수: `GEMINI_API_KEY`나 `GOOGLE_API_KEY`. "If both are set, `GOOGLE_API_KEY` takes precedence."
- API 키: 2026-05-28부터 AI Studio에서 새로 만드는 키는 서비스 계정에 묶인 Auth 키이며, 제한 없는 Standard 키는 거부됩니다. "Never check API keys into source control", "Never expose keys client-side in production".
- Gemini platform 전환: `genai.Client(enterprise=True, project=..., location="global")` 또는 `GOOGLE_GENAI_USE_ENTERPRISE=true`. generateContent 예시는 아직 `vertexai=True`를 씁니다. 인증은 ADC(`gcloud auth application-default login`).
- 이름: python-genai README "Gemini platform (formerly Vertex AI)". Cloud 개요(갱신 2026-12-07)는 "The Gemini platform (or, simply Gemini)"라고 쓰고 Vertex AI를 언급하지 않습니다. 문서 주소는 `gemini-enterprise-agent-platform` 그대로입니다.
- python-genai 3.7.0(2026-12-02)은 Interactions API `SystemInputStep`을 추가했습니다. 대화 중 system 지시·도구 변경(`system_input` step)은 Public Preview, v1beta, Gemini 4 전용입니다(changelog 2026-12-03).
- 기능: Batch API(50%, 목표 24시간), Files API(파일당 2GB, 48시간 뒤 삭제), 명시적 캐시(Gemini 3·2.5만, v1beta), OpenAI 호환 `base_url=https://generativelanguage.googleapis.com/v1beta/openai/`, `count_tokens`, 조절 가능한 safety 필터는 Gemini 2.5 이상에서 기본 Off.

## 8. Gemini CLI (v0.72.1 태그 docs, README)

- 전환 공지(2026-05-19): 2026-06-18부터 무료 개인 사용과 Google AI Pro/Ultra는 Antigravity CLI(`agy`)로 옮겨졌습니다. README 원문 "No free tier or Google AI plans", "Not optimized for Gemini 4+". 남은 경로는 Code Assist Standard/Enterprise, Code Assist for GitHub, 유료 Gemini API 키, Gemini platform 키입니다. README는 에이전트가 아닌 상태 없는 API 명령줄 도구로 Gemini API CLI(`gemini-api`)를 따로 안내합니다.
- Code Assist 페이지(갱신 2026-12-05): "not optimized for the latest Gemini models", Antigravity CLI를 권합니다. Code Assist 신규 구독은 더 이상 판매하지 않습니다.
- 버전: stable v0.72.1(2026-12-07), preview v0.73.0-preview.2(2026-12-02), nightly 매일. v0.71.1과 v0.72.1 사이에는 README·설정 스키마·인증 코드 변경이 없습니다. stable·preview는 매주 화요일.
- 요구 사항: Node.js 20 이상, Ubuntu 20.04+·macOS 15+·Windows 11 24H2+, RAM 4GB 이상.
- 설치: `npm install -g @google/gemini-cli`(`@preview`, `@nightly`), `npx @google/gemini-cli`, `brew install gemini-cli`, macOS MacPorts `sudo port install gemini-cli`. 갱신 `gemini update`.
- 인증 자동 판정 순서(v0.72.1 소스 기준): `GOOGLE_GENAI_USE_GCA=true` → `GOOGLE_GENAI_USE_VERTEXAI=true` → `GOOGLE_GEMINI_BASE_URL` → `GEMINI_API_KEY` → Cloud Shell·Compute ADC.
- `.env`: 현재 디렉터리에서 위로 `.gemini/.env`·`.env`를 찾고, 없으면 `~/.gemini/.env`·`~/.env`. 처음 찾은 파일 하나만 씁니다.
- 지침 파일: `~/.gemini/GEMINI.md` → 작업 디렉터리와 상위의 `GEMINI.md` → 도구가 건드린 디렉터리의 `GEMINI.md`(JIT). `@./file.md` 가져오기. 이름은 `context.fileName`(예: `["AGENTS.md", "GEMINI.md"]`)으로 바꿀 수 있습니다.
- 설정 우선순위(낮음→높음): 기본값 → `/etc/gemini-cli/system-defaults.json` → `~/.gemini/settings.json` → `.gemini/settings.json` → `/etc/gemini-cli/settings.json` → 환경 변수 → 명령줄 인자.
- 승인 모드: `--approval-mode default|auto_edit|plan|yolo`. `-y/--yolo`는 deprecated. YOLO는 설정의 기본값이 될 수 없고 `security.disableYoloMode`로 막을 수 있습니다.
- 정책 엔진: `~/.gemini/policies/*.toml`의 `[[rule]]`(`toolName`, `commandPrefix`, `decision` allow/deny/ask_user, `priority`). 작업 공간 정책은 꺼져 있고, 관리자 정책은 `/etc/gemini-cli/policies`. 비대화형에서 `ask_user`는 deny로 처리됩니다. `--allowed-tools`·`tools.exclude`는 정책으로 대체 중입니다.
- 신뢰 폴더: `~/.gemini/trustedFolders.json`. 신뢰하지 않은 폴더는 작업 공간 설정을 무시합니다. 문서는 "disabled by default", 설정 스키마 기본값은 `true`로 서로 다릅니다(미확인).
- 샌드박스: `-s/--sandbox`, `GEMINI_SANDBOX=true|docker|podman|runsc|lxc`, `tools.sandbox`. Docker·Podman 기본 이미지와 현재 디렉터리 마운트. 네트워크 기본 차단(`tools.sandboxNetworkAccess` 기본 false).
- 비대화형: `-p/--prompt` 또는 TTY 없음. `-o text|json|stream-json`. 종료 코드 0 성공, 1 일반·API 오류, 42 입력 오류, 53 턴 한도 초과. 확인이 필요한 도구는 승인 모드나 정책으로 허용하지 않으면 거부됩니다.
- 모델: `--model` → `GEMINI_MODEL` → `model.name` → 기본 `auto`. 별칭 `auto`, `pro`, `flash`, `flash-lite`. 별칭이 가리키는 실제 모델은 문서 표와 소스가 달라 버전에 따라 다릅니다(미확인).
- 확장: MCP(`mcpServers`, `gemini mcp add`), extensions(`gemini-extension.json`, `gemini extensions install`), 사용자 명령(`.gemini/commands/*.toml`), checkpointing(`general.checkpointing.enabled`, `/restore`), hooks(`BeforeTool` 등, 종료 코드 2면 차단), subagents(`.gemini/agents/*.md`), skills.
- GitHub Action `google-github-actions/run-gemini-cli` v0.1.22(2026-04-24).

## 9. 제품별 과금·데이터 정책

- Gemini 앱: 무료·AI Plus·AI Pro·AI Ultra 구독. 활동 기록이 켜져 있으면 대화가 생성형 AI 학습에 쓰이고 일부는 사람이 검토합니다. USD 가격은 조회 지역의 현지 통화로 표시되어 확인하지 못했습니다.
- Gemini in Google Workspace: "Workspace does not use customer data for training models without customer's prior permission or instruction"(2026-11-10 갱신).
- Gemini API 약관(시행 2026-03-23): 무료는 제품 개선에 쓰이고 사람이 검토할 수 있으며 "Do not submit sensitive, confidential, or personal information". 유료는 제품 개선에 쓰지 않습니다. EEA·스위스·영국 대상 서비스는 유료만 허용됩니다.
- Gemini platform: 고객 허가 없이 학습에 쓰지 않습니다. 무보관(ZDR) 조건은 검색 결과 요약으로만 확인했습니다.
- Code Assist: "Gemini doesn't use your prompts or its responses as data to train its models."
- Antigravity: App·IDE·CLI(`agy`)·SDK. 개인 개발자는 "at no charge". 데이터 정책은 미확인.
- Firebase AI Logic: 모바일·웹 클라이언트 SDK, API 키를 서버 쪽 프록시에 두고 App Check로 보호.

## 10. 미확인

- `gemini-flash-latest`·`gemini-pro-latest`가 현재 가리키는 모델.
- "Vertex AI → Gemini platform" 이름 변경의 공식 공지 문서(SDK README·주소 이동으로만 확인).
- Gemini platform 가격, Code Assist 가격, Antigravity 기업용 가격과 데이터 정책.
- 2026-06-18 이후 무료 Gemini API 키로 Gemini CLI를 쓸 수 있는지(공지는 "paid" 키만 언급).
- Code Assist Standard·Enterprise의 전환 후 일일 한도.
- Gemini CLI `auto` 별칭이 인증 방식별로 고르는 실제 모델, 신뢰 폴더와 도구 샌드박스의 기본값.
- 실행 시험: 이 저장소 환경에 Gemini CLI를 설치하지 않았고 API를 호출하지 않았습니다. 명령·코드 예시는 공식 문서와 대조만 했습니다.
