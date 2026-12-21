# Gemini 모델 선택 가이드
<!-- reference: _reference/gemini_official_notes.md -->

Google Gemini 모델의 현재 라인업, 가격, 선택 기준과 API·Gemini CLI에서 모델과 thinking 단계를 지정하는 방법을 정리합니다. 수치는 2026-12-08 공식 문서 기준이며, 가격과 제공 모델은 자주 바뀌므로 사용 전 공식 문서를 확인합니다. 제품 구분은 [Gemini 공통 개념](gemini_concepts.md)에서 다룹니다.

## 목차

| 섹션                                                                                |
|-------------------------------------------------------------------------------------|
| [1. 현재 라인업](#1-현재-라인업) / [2. 가격과 비용 요소](#2-가격과-비용-요소)       |
| [3. 작업별 선택](#3-작업별-선택) / [4. thinking 단계](#4-thinking-단계)             |
| [5. 모델 지정 방법](#5-모델-지정-방법) / [6. 제공자별 모델 ID](#6-제공자별-모델-id) |
| [7. 이전 모델과 폐기 일정](#7-이전-모델과-폐기-일정) / [8. 전문 모델](#8-전문-모델) |

---

## 1. 현재 라인업

| 모델                  | ID                      | 성격                                            | 기본 thinking | 무료 등급 |
|-----------------------|-------------------------|-------------------------------------------------|---------------|-----------|
| Gemini 4 Carbon       | `gemini-4-carbon`       | 가장 깊은 추론, 장시간 비동기 작업·검증         | `medium`      | 없음      |
| Gemini 4 Neon         | `gemini-4-neon`         | 복잡한 대화형 개발·분석, Carbon보다 빠름        | `high`        | 없음      |
| Gemini 4 Hydrogen     | `gemini-4-hydrogen`     | 빠르고 저렴한 일상 코딩·에이전트 (기본 예시)    | `high`        | 있음      |
| Gemini 4 Argon        | `gemini-4-argon`        | deprecated, 2026-12-15부터 Carbon으로 자동 전환 | `medium`      | 없음      |
| Gemini 3.8 Flash      | `gemini-3.8-flash`      | 이전 세대 범용 Flash                            | `medium`      | 있음      |
| Gemini 3.5 Flash-Lite | `gemini-3.5-flash-lite` | 가장 빠르고 저렴한 대량 처리                    | `minimal`     | 있음      |

- Gemini 4 공통: 입력은 텍스트·이미지·영상·음성·문서(PDF, Office, OpenDocument), 출력은 텍스트입니다. 컨텍스트는 1,048,576 토큰이고, 동기 호출의 최대 출력 기본값은 65,536 토큰입니다. background 실행의 long decode는 출력 1,048,576 토큰까지 가능합니다.
- 지식 기준일: Gemini 4 Carbon·Neon·Hydrogen과 3.8 Flash·3.5 Flash-Lite는 2026년 3월입니다.
- 공식 권장(2026-12-21 확인): 새 프로젝트는 **Gemini Helium**(`gemini-helium`) 또는 **3.5 Flash-Lite**로 시작합니다. 이전 권장이던 Hydrogen은 모델 표와 가격표에 남아 있어 계속 쓸 수 있습니다. Neon을 `high`·`xhigh`로 올려도 막히는 문제만 **Carbon**으로 올립니다.
- `gemini-helium`은 2026-12-21 확인 기준 공식 모델 표에 추가된 Gemini 4 계열 모델입니다. 대량 처리·병렬 subagent·일상 작업용이며 컨텍스트 1M·최대 출력 64K입니다. 가격은 Hydrogen과 같고(입력 $1.50 / 출력 $7.50 / 캐시 읽기 $0.075, 암묵 캐시만) 무료 등급이 있습니다. stable·preview 표기와 thinking 기본값은 공식 문서에 적혀 있지 않아 미확인입니다. 이 문서의 예시는 기존 `gemini-4-hydrogen`을 그대로 둡니다. `gemini-4-argon`은 2026-12-15부터 기존 프로젝트가 Carbon으로 자동 전환되고 새 프로젝트에서는 쓸 수 없습니다.
- 이 밖에 `gemini-3.6-flash`, `gemini-3.1-flash-lite`(stable), `gemini-3.1-pro-preview`, `gemini-3-flash-preview`(preview), `gemini-2.5-flash-lite`(legacy)가 남아 있습니다. 7절의 대체 경로를 따릅니다.

[⬆ 목차로 돌아가기](#목차)

---

## 2. 가격과 비용 요소

Gemini API 유료 등급 가격(1M 토큰당, USD)입니다. 2026-12-01부터 적용되는 값을 적었습니다.

| 모델                  | 입력  | 출력   | 캐시 읽기 |
|-----------------------|-------|--------|-----------|
| Gemini 4 Carbon       | $4.00 | $20.00 | $0.20     |
| Gemini 4 Argon        | $4.00 | $20.00 | $0.20     |
| Gemini 4 Neon         | $3.00 | $15.00 | $0.15     |
| Gemini 4 Hydrogen     | $1.50 | $7.50  | $0.075    |
| Gemini 3.8 Flash      | $1.50 | $7.50  | $0.15     |
| Gemini 3.5 Flash-Lite | $0.30 | $2.50  | $0.03     |

- 3.8 Flash·3.6 Flash는 2026-12-31까지 할인가(입력 $0.75 / 출력 $3.75, 캐시 읽기 $0.075)가 적용되고 2027-01-01부터 위 표 값이 됩니다.
- `gemini-3.1-pro-preview`는 프롬프트 길이별 가격입니다(200K 토큰 이하 $2.00 / $12.00, 초과 $4.00 / $18.00). Gemini 4와 3.x Flash 계열은 길이별 가격이 없습니다.
- Batch API와 Flex 추론은 표준의 50%입니다. Priority 추론은 더 비쌉니다.
- 캐시: Gemini 4는 암묵 캐시만 씁니다. 4,096 토큰 이상 프롬프트에 기본으로 적용되며 캐시된 입력 토큰을 95% 할인합니다. 밀려난 캐시 접두부는 암호화된 SSD에 최대 12시간 추가 요금 없이 보관됩니다. 명시적 캐시는 Gemini 3·2.5 계열에서만 되고 저장 시간당 요금이 붙습니다.
- thinking 토큰은 출력 토큰으로 과금됩니다. 모델을 바꾸기 전에 thinking 단계를 먼저 조정하는 것이 공식 권장입니다(4절).
- Google Search grounding(Gemini 3 이상)은 월 5,000건 무료, 이후 1,000건당 $14입니다.
- 무료 등급 입력·출력은 제품 개선에 쓰이고, 유료 등급은 쓰이지 않습니다([공통 개념](gemini_concepts.md) 5절).
- Gemini platform(구 Vertex AI) 가격은 Gemini API와 다를 수 있습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 3. 작업별 선택

| 작업                                                 | 권장 모델           | thinking        |
|------------------------------------------------------|---------------------|-----------------|
| 일상 코딩, 작은 수정, 대화형 웹 앱                   | Hydrogen            | `high`(기본)    |
| 여러 파일 리팩터링, 저장소 전체 디버깅               | Neon                | `high`          |
| 몇 시간 걸리는 background 작업, 깊은 조사, 보안 감사 | Carbon              | `medium`~`high` |
| Neon `xhigh`로도 해결되지 않는 문제                  | Carbon              | `high`          |
| 번역·요약·JSON 추출, 1초 미만 응답 목표              | 3.5 Flash-Lite      | `minimal`(기본) |
| 라벨·예/아니오·점수만 필요한 분류                    | `gemini-decision-1` | 해당 없음       |
| 하위 에이전트의 병렬 작업, 문서 처리 파이프라인      | Hydrogen            | `low`~`medium`  |

🟡 위 표는 공식 선택 기준(choosing-a-model 페이지의 모델별 용도와 "Before switching to a larger or smaller model, tune thinking_level.")을 바탕으로 정리한 이 문서의 출발점입니다. 실제 선택은 자기 작업으로 비교해 정합니다.

- 공식 조합 예: 첫 턴에서 Carbon·Neon이 설계나 어려운 버그의 원인을 찾고, `previous_interaction_id`로 Hydrogen에 넘겨 코드 수정과 테스트 반복을 맡깁니다.
- 평가할 때는 `max_output_tokens`를 65,536 이상으로 두고, 품질 기준을 통과하는 가장 낮은 thinking 단계를 고르라고 안내합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 4. thinking 단계

Gemini 모델은 기본으로 동적 thinking을 쓰며, `thinking_level`로 생각의 양을 조절합니다.

| 단계      | 의미               | 지원                                   |
|-----------|--------------------|----------------------------------------|
| `minimal` | 거의 생각하지 않음 | Gemini 4와 3.8 Flash는 미지원          |
| `low`     | 짧게 생각          | 전 모델                                |
| `medium`  | 보통               | 전 모델(Carbon·Argon·3.8 Flash 기본값) |
| `high`    | 깊게 생각          | 전 모델(Neon·Hydrogen 기본값)          |
| `xhigh`   | 가장 깊게 생각     | Neon·Hydrogen                          |

- `thinking_budget`(토큰 수 지정)은 Gemini 4에서 deprecated입니다. `thinking_level`과 함께 보내면 400 오류가 납니다. 옛 코드를 옮길 때 이 값을 지웁니다.
- `max_output_tokens`는 thinking 토큰을 포함한 상한입니다. 너무 작게 두면 답이 잘립니다.
- 생각 요약은 `thinking_summaries`(`auto`·`none`)로 켜고 끕니다.
- 비스트리밍 호출에서 Carbon·Argon은 foreground 1회당 32,768 토큰 상한이 있으므로 긴 작업은 background 실행을 검토합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 5. 모델 지정 방법

### API (Python SDK)

```python
from google import genai

client = genai.Client()  # GEMINI_API_KEY 환경 변수 사용
interaction = client.interactions.create(
    model="gemini-4-neon",
    input="이 함수의 경계 조건 버그를 찾아줘",
)
print(interaction.output_text)
```

thinking 단계를 지정하는 형식과 generateContent 방식 예시는 [API 가이드](gemini_api_guide.md) 3절에 있습니다.

### Gemini CLI

```bash
# 시작 시 지정
gemini -m gemini-4-hydrogen

# 환경 변수
export GEMINI_MODEL=gemini-4-hydrogen

# 세션 중 변경
/model
```

```json
{
  "model": {
    "name": "gemini-4-hydrogen"
  }
}
```

- Gemini CLI 우선순위: `--model` → `GEMINI_MODEL` → 설정 `model.name` → 기본 `auto`. 별칭 `auto`·`pro`·`flash`·`flash-lite`가 가리키는 실제 모델은 CLI 버전과 계정에 따라 다릅니다.
- Gemini CLI README는 "Not optimized for Gemini 4+"라고 적습니다. Gemini 4를 터미널 에이전트로 쓰려면 Antigravity CLI가 공식 권장입니다([CLI 가이드](gemini_cli_linux_guide.md) 1절).

### 별칭

| 별칭                  | 의미                                                |
|-----------------------|-----------------------------------------------------|
| `gemini-flash-latest` | 최신 Flash 계열을 가리킴(바뀌기 2주 전 이메일 공지) |
| `gemini-pro-latest`   | 최신 Pro 계열을 가리킴(바뀌기 2주 전 이메일 공지)   |

- 운영 코드에는 별칭 대신 stable ID를 고정합니다("Most production apps should use a specific stable model."). 별칭이 지금 가리키는 모델은 이 문서에서 확인하지 못했습니다.
- python-genai 3.0.0부터 Developer API 기본 버전이 `v1`이며, `*-latest` 별칭은 v1beta에서만 됩니다.

[⬆ 목차로 돌아가기](#목차)

---

## 6. 제공자별 모델 ID

| 제공자                        | Hydrogen ID         | 형식                  |
|-------------------------------|---------------------|-----------------------|
| Gemini API                    | `gemini-4-hydrogen` | 날짜·버전 접미사 없음 |
| Gemini platform(구 Vertex AI) | `gemini-4-hydrogen` | API ID와 같음         |

- 현재 Gemini 모델은 두 경로의 ID가 같고 `@001` 같은 접미사가 없습니다. 접미사는 옛 임베딩 모델에만 남아 있습니다.
- Gemini platform 전용 ID: 허용 목록 신청이 필요한 보안 연구용 변형(`gemini-4-neon-cyber-permissive` 등)이 있습니다. API에서는 자동 전환되는 `gemini-3.7-flash`·`gemini-3.5-flash`와 deprecated된 `gemini-4-argon`도 platform 목록에는 남아 있습니다.
- Gemini platform은 리전(global, us, eu 등)마다 제공 모델이 다릅니다. Hydrogen은 global과 us·eu 멀티 리전에서 제공됩니다.
- Cursor·Antigravity 등 다른 도구에서 Gemini를 쓸 때는 그 도구가 보여 주는 모델 이름과 목록을 따릅니다.

[⬆ 목차로 돌아가기](#목차)

---

## 7. 이전 모델과 폐기 일정

| 모델                                   | 상태                                                  | 대체 모델                       |
|----------------------------------------|-------------------------------------------------------|---------------------------------|
| `gemini-4-argon`                       | deprecated, 2026-12-15부터 Carbon으로 자동 전환·과금  | Carbon, 빠른 응답은 Neon        |
| `gemini-2.5-pro`                       | deprecated, 2026-12-01부터 3.8 Flash로 자동 전환·과금 | Hydrogen 또는 Carbon            |
| `gemini-2.5-flash`                     | deprecated, 2026-12-01부터 3.5 Flash-Lite로 자동 전환 | Hydrogen 또는 3.5 Flash-Lite    |
| `gemini-2.5-flash-lite`                | 사용 가능, 폐기 예고 없음                             | 3.5 Flash-Lite                  |
| `gemini-3.5-flash`, `gemini-3.7-flash` | API에서 3.6 Flash, 3.8 Flash로 자동 전환              | Hydrogen                        |
| `gemini-3.1-flash-lite`                | 사용 가능, 2027-05-07 종료 예정                       | 3.5 Flash-Lite                  |
| `gemini-3.1-pro-preview`               | preview, 종료일 미발표                                | Neon, 가장 어려운 문제는 Carbon |
| `gemini-3-pro-preview`                 | 2026-03-09 종료                                       | Neon                            |
| `gemini-2.0-flash` 계열                | 2026-06-01 종료                                       | Hydrogen                        |

- 폐기 표의 날짜는 "the earliest possible dates on which a model might be retired"입니다. 실제 종료는 더 늦을 수 있지만 빨라지지는 않습니다.
- 자동 전환은 오류 대신 다른 모델이 답하고 그 모델 요금으로 과금되므로, 품질·비용이 조용히 바뀝니다. 스크립트·CI에 고정한 모델 ID를 폐기 일정 페이지와 주기적으로 대조합니다.
- Gemini platform은 GA 모델을 출시 후 최소 12개월 제공하고, 종료 전 최소 45일의 이전 기간을 둡니다. 종료일이 Gemini API와 다를 수 있습니다. 예: platform에서 `gemini-4-argon`은 2027-10-13 이후까지 제공되고, `gemini-3.7-flash`·`gemini-3.6-flash`는 2027-01-28 종료 예정입니다.

[⬆ 목차로 돌아가기](#목차)

---

## 8. 전문 모델

| 용도             | 시작 모델                 | 비고                                                                          |
|------------------|---------------------------|-------------------------------------------------------------------------------|
| 이미지 생성·편집 | `gemini-nano-banana-3`    | Nano Banana 계열. `gemini-nano-banana-2.1`도 사용 가능                        |
| 영상 생성        | `gemini-omni-1.2-flash`   | Gemini API의 Veo는 종료됨                                                     |
| 실시간 음성 대화 | `gemini-live-1`           | Live API. `gemini-4-live`도 사용 가능, `gemini-3.8-live`의 대체 모델          |
| 실시간 통역      | `gemini-4-live-translate` | Live API, 70개 이상 언어                                                      |
| 음성 합성(TTS)   | `gemini-3.8-flash-tts`    | 130개 언어. 저비용판 `gemini-3.8-flash-lite-tts`                              |
| 음성 인식        | `gemini-transcribe-1`     | 실시간판 `gemini-transcribe-live-1`. `gemini-3.5-transcribe` 계열의 대체 모델 |
| 임베딩           | `gemini-embedding-2`      | 멀티모달. `gemini-embedding-001`은 텍스트 전용                                |
| 분류·점수        | `gemini-decision-2`       | Decisions API, 출력 토큰 없음. `gemini-decision-1`도 사용 가능                |
| 음악             | `lyria-4`                 | `lyria-3.5`도 사용 가능                                                       |

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- [_reference/gemini_official_notes.md](../../_reference/gemini_official_notes.md) — 모델·가격 검증 근거 노트
- Gemini models: [aistudio.google.com/docs/models](https://aistudio.google.com/docs/models) — ★★★☆☆ (확인일 2026-12-21)
- Choosing a model: [aistudio.google.com/docs/choosing-a-model](https://aistudio.google.com/docs/choosing-a-model) — ★★★☆☆ (확인일 2026-12-08)
- Pricing: [aistudio.google.com/docs/pricing](https://aistudio.google.com/docs/pricing) — ★★★☆☆ (확인일 2026-12-08)
- Thinking: [aistudio.google.com/docs/thinking](https://aistudio.google.com/docs/thinking) — ★★★☆☆ (확인일 2026-12-08)
- Deprecations: [aistudio.google.com/docs/deprecations](https://aistudio.google.com/docs/deprecations) — ★★★☆☆ (확인일 2026-12-21)
- Gemini platform models: [docs.cloud.google.com/gemini-enterprise-agent-platform/models/google-models](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/google-models) — ★★★☆☆ (확인일 2026-12-08)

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
