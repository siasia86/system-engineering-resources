# Gemini API와 자동화 가이드
<!-- reference: _reference/gemini_official_notes.md -->

Gemini 모델을 코드·CI·내부 도구에서 호출할 때 Gemini API와 Gemini platform(구 Vertex AI)의 차이, Google Gen AI SDK 사용법, 키·비용·데이터 경계를 정리합니다. 2026-12-08 공식 문서 기준이며, 예시 코드는 공식 문서와 대조했지만 이 저장소 환경에서 실행하지는 않았습니다. 제품 구분은 [Gemini 공통 개념](gemini_concepts.md), 모델 선택은 [모델 가이드](gemini_models_guide.md)를 참고합니다.

## 목차

| 섹션                                                                                                              |
|-------------------------------------------------------------------------------------------------------------------|
| [1. 통합 방식 선택](#1-통합-방식-선택) / [2. SDK 설치와 키](#2-sdk-설치와-키)                                     |
| [3. Interactions API](#3-interactions-api) / [4. generateContent와 OpenAI 호환](#4-generatecontent와-openai-호환) |
| [5. Gemini platform 전환](#5-gemini-platform-전환) / [6. 주요 기능](#6-주요-기능)                                 |
| [7. 한도·결제·비용 통제](#7-한도결제비용-통제) / [8. 보안](#8-보안) / [9. 운영 검증](#9-운영-검증)                |

---

## 1. 통합 방식 선택

| 방식                          | 적합한 경우                                               | 적합하지 않은 경우                                     |
|-------------------------------|-----------------------------------------------------------|--------------------------------------------------------|
| Interactions API              | 새 프로젝트, 서버 쪽 대화 상태, background 실행, 에이전트 | 요청을 전혀 저장하면 안 되는데 상태 기능이 필요한 경우 |
| generateContent               | 이미 이 API로 만든 기존 통합                              | 새 프로젝트(공식 문서가 legacy로 분류)                 |
| OpenAI 호환 엔드포인트        | OpenAI SDK로 만든 코드를 빠르게 시험                      | Gemini 전용 기능을 모두 써야 하는 경우                 |
| Gemini platform(구 Vertex AI) | 조직 IAM·감사·리전·Cloud 결제가 필요한 운영               | 개인 시험, 빠른 시작                                   |
| Firebase AI Logic             | 모바일·웹 앱이 직접 호출                                  | 서버 배치 처리                                         |
| Gemini CLI headless           | 저장소를 읽고 고치는 CI 작업                              | 단순 텍스트 생성                                       |

- 공식 문서(llms.txt) 원문: "Use the Interactions API (`client.interactions`) as the default … `generateContent` is still supported for existing integrations, but is considered a legacy API."
- 저장소를 분석·수정하는 에이전트형 CI는 [Gemini CLI Linux 가이드](gemini_cli_linux_guide.md) 8절의 headless 실행이 더 단순합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 2. SDK 설치와 키

공식 SDK는 Google Gen AI SDK입니다. 최신 버전은 Python `google-genai`와 JavaScript `@google/genai` 모두 3.12.0(2026-12-18)입니다(PyPI·npm 확인일 2026-12-21).

```bash
pip install google-genai              # Python
npm install @google/genai             # JavaScript / TypeScript
go get google.golang.org/genai        # Go
dotnet add package Google.GenAI       # .NET
# Java: Maven com.google.genai:google-genai
```

- 옛 라이브러리(`google-generativeai` 등)는 2025-11-30부터 deprecated이며 유지 보수되지 않습니다. 옛 예제의 `import google.generativeai as genai`는 새 SDK의 `from google import genai`로 바꿉니다.
- API 키는 Google AI Studio에서 만듭니다. 2026-05-28부터 새로 만드는 키는 서비스 계정에 묶인 Auth 키이며, 제한 없는 Standard 키는 거부됩니다.
- SDK는 `GEMINI_API_KEY`나 `GOOGLE_API_KEY`를 자동으로 읽습니다. 둘 다 있으면 `GOOGLE_API_KEY`가 우선합니다.

```bash
# 쉘 기록에 남지 않게 입력 받아 설정
read -rs GEMINI_API_KEY && export GEMINI_API_KEY
```

- python-genai 3.0.0(2026-11-06)부터 Developer API 기본 버전이 `v1`입니다. 명시적 캐시, Live API, `*-latest` 별칭, 일부 preview 모델은 v1beta에서만 되므로 필요하면 `GOOGLE_GENAI_API_VERSION=beta`를 설정합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 3. Interactions API

### 기본 호출

```python
from google import genai

client = genai.Client()

interaction = client.interactions.create(
    model="gemini-4-hydrogen",
    input="Explain how AI works in a few words",
)
print(interaction.output_text)
```

```bash
curl -X POST "https://generativelanguage.googleapis.com/v1beta/interactions" \
  -H "x-goog-api-key: $GEMINI_API_KEY" \
  -H 'Content-Type: application/json' \
  -H "Api-Revision: 2026-05-20" \
  -d '{
    "model": "gemini-4-hydrogen",
    "input": "Explain how AI works in a few words"
  }'
```

### thinking 단계와 구조화 출력

```python
from pydantic import BaseModel

class Finding(BaseModel):
    file: str
    risk: str
    reason: str

interaction = client.interactions.create(
    model="gemini-4-neon",
    input="다음 diff의 위험 요소를 JSON으로 보고: ...",
    generation_config={"thinking_level": "high"},
    response_format={
        "type": "text",
        "mime_type": "application/json",
        "schema": Finding.model_json_schema(),
    },
)
finding = Finding.model_validate_json(interaction.output_text)
```

- `thinking_level`은 minimal·low·medium·high·xhigh입니다. 모델별 지원 단계는 [모델 가이드](gemini_models_guide.md) 4절을 봅니다.
- `thinking_budget`은 Gemini 4에서 deprecated이며 `thinking_level`과 함께 보내면 400 오류가 납니다.

### 대화 이어가기와 스트리밍

```python
turn1 = client.interactions.create(model="gemini-4-carbon", input="이 장애의 원인 후보를 좁혀줘: ...")
turn2 = client.interactions.create(
    model="gemini-4-hydrogen",              # 설계는 Carbon, 구현은 Hydrogen
    input="1번 후보를 고치는 패치를 작성해",
    previous_interaction_id=turn1.id,
)

stream = client.interactions.create(model="gemini-4-hydrogen", input="Count from 1 to 25.", stream=True)
for event in stream:
    if event.event_type == "step.delta" and event.delta.type == "text":
        print(event.delta.text, end="", flush=True)
```

### 저장과 보관

- Interactions API는 요청을 기본 저장합니다(`store=true`). 보관 기간은 유료 등급 55일(7·14·28·55일 선택), 무료 등급 1일입니다.
- `store=false`로 저장을 끌 수 있지만, 그러면 background 실행과 `previous_interaction_id`를 쓸 수 없습니다.
- 개인정보·비밀 자료를 다루는 처리는 `store=false`와 유료 등급(또는 Gemini platform)을 함께 검토합니다.
- 대화 중 system 지시나 함수 도구를 바꾸는 `system_input` step은 Public Preview(v1beta, Gemini 4 전용)이며, 프롬프트 캐시를 무효화하지 않습니다. Python SDK는 3.7.0부터 `SystemInputStep`을 지원합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 4. generateContent와 OpenAI 호환

### generateContent (기존 통합)

```python
response = client.models.generate_content(
    model="gemini-4-hydrogen",
    contents="Explain how AI works in a few words",
)
print(response.text)
```

```bash
curl "https://generativelanguage.googleapis.com/v1beta/models/gemini-4-hydrogen:generateContent" \
  -H "x-goog-api-key: $GEMINI_API_KEY" \
  -H 'Content-Type: application/json' \
  -X POST \
  -d '{"contents":[{"parts":[{"text":"Explain how AI works in a few words"}]}]}'
```

- 스트리밍은 `client.models.generate_content_stream(...)`, REST는 `:streamGenerateContent`입니다.
- 기존 코드는 계속 동작하지만 새 기능은 Interactions API 기준으로 문서화됩니다. 옮길 때는 공식 `migrate-to-interactions` 문서를 따릅니다.

### OpenAI 호환 엔드포인트

```python
# pip install openai
import os

from openai import OpenAI

# 기존 OPENAI_API_KEY를 덮어쓰지 않고 Gemini 키를 직접 넘김
client = OpenAI(
    api_key=os.environ["GEMINI_API_KEY"],
    base_url="https://generativelanguage.googleapis.com/v1beta/openai/",
)
response = client.chat.completions.create(
    model="gemini-4-hydrogen",
    messages=[{"role": "user", "content": "Explain how AI works in a few words"}],
)
```

- REST는 `Authorization: Bearer $GEMINI_API_KEY` 헤더를 씁니다. 기존 OpenAI 코드의 비교 시험에는 편하지만, Gemini 전용 기능은 Gen AI SDK로 씁니다.

[⬆ 목차로 돌아가기](#목차)

---

## 5. Gemini platform 전환

같은 SDK에서 클라이언트 설정만 바꿔 Gemini platform(구 Vertex AI)으로 옮깁니다. 인증은 API 키 대신 ADC(Application Default Credentials)를 씁니다.

```python
client = genai.Client(enterprise=True, project="your-project-id", location="global")
```

```bash
export GOOGLE_GENAI_USE_ENTERPRISE=true
export GOOGLE_CLOUD_PROJECT="<project-id>"
export GOOGLE_CLOUD_LOCATION=global
gcloud auth application-default login     # 로컬 개발. 서버는 서비스 계정·Workload Identity
```

- 공식 문서의 generateContent 예시는 아직 `genai.Client(vertexai=True, project=..., location=...)`를 씁니다. SDK 3.0.0 변경 기록이 두 인자를 함께 언급해 옛 인자도 받는 것으로 보이지만, 앞으로의 지원 여부는 확인하지 못했습니다.
- Interactions API는 platform에서 preview 기간 동안 global 엔드포인트만 지원합니다.
- 모델 ID는 Gemini API와 같습니다(`gemini-4-hydrogen`). 리전마다 제공 모델과 종료 일정이 다를 수 있습니다([모델 가이드](gemini_models_guide.md) 6절).
- platform은 고객 허가 없이 데이터를 학습에 쓰지 않으며, 조직 IAM·감사 로그·VPC 경계를 적용할 수 있습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 6. 주요 기능

| 기능               | 핵심 사실                                                                                                                            |
|--------------------|--------------------------------------------------------------------------------------------------------------------------------------|
| 함수 호출          | 여러 함수 동시 호출(parallel)·연쇄 호출(compositional), 호출 강제 모드 지원                                                          |
| 구조화 출력        | JSON schema 지정(3절 예시)                                                                                                           |
| 암묵 캐시          | Gemini 2.5 이상 기본 적용, Gemini 4·3.x는 4,096 토큰 이상, 절감 보장 없음. Gemini 4는 SSD에 최대 12시간 보관(ZDR 예외 프로젝트 제외) |
| 명시적 캐시        | Gemini 3·2.5만, v1beta 전용, 기본 TTL 1시간, Gemini 4 미지원                                                                         |
| Batch API          | 표준의 50%, 목표 24시간, 48시간 지나면 만료, 동시 배치 100개                                                                         |
| Flex 추론          | `service_tier: flex`, 50% 할인(preview)                                                                                              |
| Files API          | 파일당 2GB, 프로젝트당 20GB, 48시간 뒤 자동 삭제                                                                                     |
| Google Search 연결 | Gemini 3 이상 월 5,000건 무료, 이후 1,000건당 $14, 하루 기본 1,500건                                                                 |
| 코드 실행          | Python만, 최대 30초, 추가 요금 없이 토큰만 과금                                                                                      |
| URL context        | 요청당 URL 20개, URL당 34MB, 공개 URL만                                                                                              |
| 토큰 계산          | `client.models.count_tokens(...)`는 입력만 셈. 실제 사용량은 응답의 사용량 필드                                                      |
| Safety 설정        | 조절 가능한 필터는 Gemini 2.5 이상에서 기본 Off. 핵심 위해는 항상 차단                                                               |

- 안전 필터가 기본 Off이므로 사용자 입력을 그대로 받는 서비스는 필요한 차단 단계(`BLOCK_MEDIUM_AND_ABOVE` 등)를 직접 정합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 7. 한도·결제·비용 통제

- **한도는 프로젝트 단위**입니다. "Rate limits are applied per project, not per API key." RPM·TPM·RPD로 재며, RPD는 태평양 시간 자정에 초기화됩니다. 모델별 수치는 AI Studio에서 확인합니다.

| 등급   | 조건                                                 | 결제 상한         | 10분당 지출 상한 |
|--------|------------------------------------------------------|-------------------|------------------|
| Free   | 활성 프로젝트                                        | 해당 없음         | 해당 없음        |
| Tier 1 | 선불 $5 이상 충전, 후불은 결제 계정 연결             | $250              | $10              |
| Tier 2 | 선불 누적 $100(대기 없음), 후불 $100 결제 + 3일      | $2,000            | $200             |
| Tier 3 | 선불 누적 $1,000(대기 없음), 후불 $1,000 결제 + 30일 | $20,000~$100,000+ | $200             |

- 한도나 10분당 지출 상한을 넘으면 429 `RESOURCE_EXHAUSTED`가 반환됩니다. 지수 백오프로 재시도하고 재시도 횟수에 상한을 둡니다.
- **선불이 기본**입니다(2026-03-23 시행). 크레딧은 12개월 뒤 만료되고 환불되지 않으며, 잔액이 0이면 그 결제 계정의 키가 모두 402를 받습니다. 운영 서비스는 자동 충전과 잔액 알림을 둡니다.
- AI Studio의 프로젝트별 "Monthly spend cap"(Experimental)은 약 10분 지연이 있어 그 사이 초과될 수 있고, batch·agent 작업은 상한을 넘을 수 있습니다. 상한 하나에만 의존하지 않습니다.
- 비용을 줄이는 순서: thinking 단계 낮추기 → 반복 입력은 암묵 캐시가 적중하도록 앞부분 고정 → 급하지 않은 작업은 Batch·Flex → 더 작은 모델.
- 2026-03-02 이후 만든 결제 계정은 Google Cloud 환영 크레딧($300)을 Gemini API에 쓸 수 없습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 8. 보안

- 공식 원문: "Never check API keys into source control", "Never expose keys client-side in production". 브라우저·모바일 앱에는 키를 넣지 않고 백엔드 프록시나 Firebase AI Logic(App Check)을 씁니다.
- 키는 secret manager나 CI secret으로 실행 시점에만 주입합니다. 저장소, 빌드 산출물, 쉘 기록, 오류 로그에 키가 남지 않는지 비밀 검사 도구로 확인합니다.
- Google Cloud 운영은 장기 키 대신 서비스 계정과 Workload Identity를 우선합니다.
- 무료 등급의 입력·출력은 제품 개선에 쓰이고 사람이 검토할 수 있습니다. 업무 자료, 개인정보, 비밀값은 무료 등급에 넣지 않습니다.
- 모델 출력(특히 함수 호출 인자, 생성된 쉘 명령)을 검증 없이 실행하지 않습니다. 허용 목록과 사람 검토 단계를 둡니다. 공통 원칙은 [AI가 만든 인프라 코드 검토](../ai_generated_infra_code_review.md)를 참고합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 9. 운영 검증

자동화는 다음 순서로 작은 범위에서 검증한 뒤 넓힙니다.

1. 무료가 아닌 시험용 프로젝트와 별도 키로 시작하고, 월 상한과 잔액 알림을 먼저 설정합니다.
2. 모델 ID를 stable ID로 고정하고, 폐기 일정 페이지와 대조하는 점검을 일정에 넣습니다(자동 전환은 오류 없이 모델과 요금이 바뀜).
3. 구조화 출력은 schema 검증 실패를 일부러 만들어 처리 경로를 확인합니다.
4. 429·402·400(thinking 설정 충돌) 오류를 재현해 재시도·중단 동작을 확인합니다.
5. 응답의 사용량 필드(입력·출력·thinking·캐시 토큰)를 기록해 단가와 캐시 적중률을 추적합니다.
6. `store` 설정과 보관 기간, 로그에 남는 입력 원문의 마스킹 정책을 운영 문서에 기록합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- [_reference/gemini_official_notes.md](../../_reference/gemini_official_notes.md) — API·SDK 검증 근거 노트
- Gemini API quickstart: [aistudio.google.com/docs/get-started](https://aistudio.google.com/docs/get-started) — ★★★☆☆ (확인일 2026-12-08)
- Interactions API overview: [aistudio.google.com/docs/interactions-overview](https://aistudio.google.com/docs/interactions-overview) — ★★★☆☆ (확인일 2026-12-08)
- API keys: [aistudio.google.com/docs/api-key](https://aistudio.google.com/docs/api-key) — ★★★☆☆ (확인일 2026-12-08)
- Rate limits: [aistudio.google.com/docs/rate-limits](https://aistudio.google.com/docs/rate-limits) — ★★★☆☆ (확인일 2026-12-08)
- Billing: [aistudio.google.com/docs/billing](https://aistudio.google.com/docs/billing) — ★★★☆☆ (확인일 2026-12-08)
- Migrate to Gemini platform: [aistudio.google.com/docs/migrate-to-cloud](https://aistudio.google.com/docs/migrate-to-cloud) — ★★★☆☆ (확인일 2026-12-08)
- Google Gen AI Python SDK: [github.com/googleapis/python-genai](https://github.com/googleapis/python-genai) — ★★★★☆ (확인일 2026-12-08)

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

**마지막 업데이트**: 2026-12-22

© 2026 siasia86. Licensed under CC BY 4.0.
