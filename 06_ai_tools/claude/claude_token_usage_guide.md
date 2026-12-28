# Claude 모델별 토큰 사용량 가이드
<!-- reference: _reference/claude_code_official_notes.md -->

같은 일을 해도 모델과 effort에 따라 토큰 사용량과 비용이 달라집니다. 이 문서는 무엇이 사용량을 정하는지 → 모델별 비용 계산 예 → 생각(thinking)과 문맥 → 구독 플랜 한도 → 확인하는 방법 → 줄이는 방법 순서로 정리합니다.

- 기준: 공식 문서(확인일 2026-12-28). 가격·한도·기본값은 자주 바뀝니다. 모델 라인업과 단가표는 [Claude 모델 가이드](./claude_models_guide.md)에 있습니다
- 예제 시험: 미실행. 비용 예는 공식 단가로 계산한 값이며 실제 요청을 보내 측정하지 않았습니다

## 목차

| 섹션                                                                                              |
|---------------------------------------------------------------------------------------------------|
| [1. 사용량을 정하는 것](#1-사용량을-정하는-것) / [2. 모델별 비용 계산 예](#2-모델별-비용-계산-예) |
| [3. effort와 thinking](#3-effort와-thinking) / [4. 문맥과 tokenizer](#4-문맥과-tokenizer)         |
| [5. 구독 플랜 한도](#5-구독-플랜-한도) / [6. 확인하는 방법](#6-확인하는-방법)                     |
| [7. 줄이는 방법](#7-줄이는-방법) / [8. 알 수 없는 것](#8-알-수-없는-것)                           |

---

## 1. 사용량을 정하는 것

```text
cost  = input x price_in + cache_write x price_cw + cache_read x price_cr + output x price_out
                                                                            (includes thinking)

tokens per task = tokens per request x number of requests x number of parallel agents
```

| 요인              | 영향                                                                       |
|-------------------|----------------------------------------------------------------------------|
| 모델              | 토큰당 단가. Claude Code 구독은 단가 대신 플랜 한도를 더 빨리 또는 늦게 씀 |
| effort            | 답·도구 호출·생각을 포함한 모든 출력의 양                                  |
| 문맥 크기         | 턴마다 다시 보내는 입력(대부분 캐시 읽기)                                  |
| 요청 횟수         | 도구 호출이 많은 작업일수록 문맥을 여러 번 다시 읽음                       |
| 동시에 도는 agent | subagent·agent team·병렬 세션이 각자 사용량을 씀                           |

[⬆ 목차로 돌아가기](#목차)

---

## 2. 모델별 비용 계산 예

요청 한 번에 새 입력 10,000, 캐시 쓰기(5분) 5,000, 출력 5,000 토큰을 쓰고, 캐시에서 읽는 양만 60,000(전체 프롬프트 75,000)과 150,000(전체 165,000)으로 다르게 잡은 계산입니다. **모델이 달라도 토큰 수가 같다고 가정**한 값입니다.

| 모델              | 프롬프트 75K | 프롬프트 165K |
|-------------------|--------------|---------------|
| Claude Fable 5.2  | $0.342       | $0.360        |
| Claude Opus 5.6   | $0.177       | $0.195        |
| Claude Sonnet 5.6 | $0.0885      | $0.0975       |
| Claude Haiku 5.5  | $0.0047      | $0.0281       |

- 출력이 비용의 절반 이상입니다. 75K 예에서 Opus 5.6은 $0.177 중 $0.10이 출력입니다.
- 캐시 읽기는 단가가 낮아, 문맥이 두 배가 되어도 비용은 조금만 늘어납니다. 단 캐시가 만료되면 같은 문맥을 다시 씁니다(캐시 쓰기는 기본 입력가의 1.25배, 1시간 캐시는 2배).
- Haiku 5.5는 프롬프트 전체(캐시 포함)가 100,000 토큰을 넘으면 그 요청 전체에 5배 단가가 붙습니다. 165K 예가 6배가 된 이유입니다.
- 실제로는 모델과 effort에 따라 출력·생각 토큰 수가 다르므로, 비싼 모델이 더 적은 턴으로 끝내면 차이가 줄 수 있습니다. 작업 하나를 끝내는 비용으로 비교합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 3. effort와 thinking

effort는 모델이 답에 쓰는 토큰의 양을 조절하는 신호입니다. 정해진 토큰 예산이 아니며, 답 본문·도구 호출·생각 모두에 영향을 줍니다.

| 모델       | API 기본 effort | 공식 안내                                                              |
|------------|-----------------|------------------------------------------------------------------------|
| Fable 5.2  | `high`          | `high`로 시작. `max`는 `xhigh`보다 느리고 비싼데 이득이 작을 때가 많음 |
| Opus 5.6   | `medium`        | 기본값 `medium`으로 시작                                               |
| Sonnet 5.6 | `medium`        | `medium`으로 시작. `max` 전에 `high`·`xhigh`를 먼저 시험               |
| Haiku 5.5  | `medium`        | 에이전트 코딩을 포함한 대부분의 작업에 `medium`                        |

- 생각 토큰은 **화면에 보이지 않아도 출력 단가로 과금**됩니다. 요약 표시를 켜거나 꺼도 비용은 같습니다.
- 생각 토큰은 `max_tokens`에 포함되고 분당 사용 한도(rate limit)에도 잡힙니다.
- Opus 4.5 이상·Sonnet 4.6 이상·Haiku 5.5·Fable 5.x는 이전 턴의 생각 블록을 기본으로 유지합니다. 유지된 블록은 다음 요청의 입력이 됩니다.
- Claude Code의 기본 effort는 API와 다릅니다. Fable 5.2·Opus 5.5 이상·Sonnet 5.5 이상·Haiku 5.5는 `medium`입니다([모델 가이드 4절](./claude_models_guide.md#4-claude-code에서-지정)).

[⬆ 목차로 돌아가기](#목차)

---

## 4. 문맥과 tokenizer

| 항목                | 내용                                                                                    |
|---------------------|-----------------------------------------------------------------------------------------|
| tokenizer           | Claude 4.7 이상은 새 tokenizer를 써서 같은 텍스트가 이전보다 약 30% 많은 토큰이 됨      |
| 도구 사용 고정 비용 | 도구를 주면 시스템 프롬프트가 붙음: Opus 5.6·Sonnet 5.6 285, Haiku 5.5 286 토큰(`auto`) |
| 내장 도구 정의      | bash +325, text editor +974 입력 토큰(4.7 이상)                                         |
| 서버 도구           | 웹 검색 1,000회당 $10(토큰 별도), 웹 fetch는 토큰 비용만                                |
| 캐시                | 캐시된 앞부분도 컨텍스트 창을 차지함. 캐시는 가격만 낮춤                                |

모델을 바꾸기 전에는 그 모델로 토큰 수를 다시 셉니다. `count_tokens` API는 무료이며 결과는 추정치입니다.

```bash
curl https://api.anthropic.com/v1/messages/count_tokens \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2023-06-01" \
  -H "content-type: application/json" \
  -d '{"model": "claude-sonnet-5-6", "messages": [{"role": "user", "content": "Hello"}]}'
```

[⬆ 목차로 돌아가기](#목차)

---

## 5. 구독 플랜 한도

구독(Pro·Max·Ultra·Team·Enterprise)은 토큰 요금이 아니라 사용량 한도가 적용됩니다.

| 항목            | 내용                                                                                              |
|-----------------|---------------------------------------------------------------------------------------------------|
| 세션 한도       | 5시간마다 초기화. 첫 메시지를 보낸 때부터 셈. 확인된 Ultra 계정은 5시간 한도 없음                 |
| 주간 한도       | 계정에 정해진 요일·시각에 초기화, 모든 모델 합산                                                  |
| Fable 별도 한도 | 일부 플랜(Max·Ultra 안내에 명시)은 Fable의 주간 한도가 따로 있음                                  |
| 공유 범위       | claude.ai 채팅·Claude Code·데스크톱 앱이 같은 한도                                                |
| 소비에 영향     | 대화 길이·복잡도, 쓰는 기능, **모델**, **effort**                                                 |
| 모델 사이 차이  | 턴당 Opus가 Sonnet보다 몇 배, Sonnet이 Haiku보다 많이 씀(공식 비율 수치는 없음)                   |
| 플랜 사이 배수  | Pro는 Free의 5배 이상(5시간 기준), Max는 Pro의 5배, Ultra는 주간 기준 Pro의 10배(2026-12-08 확인) |

- Fable은 플랜 한도 대신 usage credits로 과금될 수 있습니다. `/model` 목록에 `Requires usage credits`로 표시됩니다.
- Max·Ultra에 포함된 월간 API 크레딧은 Claude Code나 Claude 앱에서 쓸 수 없습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 6. 확인하는 방법

| 방법       | 보이는 것                                                                       |
|------------|---------------------------------------------------------------------------------|
| `/usage`   | 모델별 입력·출력·캐시 읽기·쓰기 토큰, 추정 비용. 구독이면 한도 사용 내역도 표시 |
| `/context` | 컨텍스트를 무엇이 차지하는지(MCP 서버 포함)                                     |
| API 응답   | `usage`의 입력·출력·`cache_read_input_tokens`                                   |
| 종량제     | Claude Console의 사용량·비용 화면                                               |

- `/usage`의 `Estimated cost`는 정가로 내 컴퓨터에서 계산한 값이며, Pro·Max·Ultra의 청구액이 아닙니다.
- 공식 참고값(기업 배포 기준): 개발자 한 명이 활동일당 평균 약 $13, 월 $150~250이며 90%는 활동일당 $30 아래입니다.

[⬆ 목차로 돌아가기](#목차)

---

## 7. 줄이는 방법

| 방법                                    | 이유                                                                                |
|-----------------------------------------|-------------------------------------------------------------------------------------|
| 일상 작업은 Sonnet, 단순 작업은 Haiku   | 턴당 소비가 작음. subagent에는 `model: haiku` 지정 가능                             |
| effort 낮추기(`/effort`)                | 생각·도구 호출·답이 모두 줄어듦                                                     |
| 작업이 바뀌면 `/clear`, 길면 `/compact` | 턴마다 다시 보내는 문맥이 작아짐                                                    |
| `CLAUDE.md`를 200줄 아래로              | 모든 턴의 입력에 들어감                                                             |
| 쓰지 않는 MCP 서버 끄기, 지연 로딩      | 도구 정의가 문맥을 차지함                                                           |
| hook으로 긴 출력 거르기                 | 로그 전체가 문맥에 쌓이지 않음                                                      |
| 병렬 agent 수 줄이기                    | agent마다 문맥이 따로 듦. agent team은 teammate가 plan 모드일 때 일반 세션의 약 7배 |

agent team은 한 세션(lead)이 별도 Claude Code 인스턴스(teammate)를 띄워 공유 작업 목록과 메시지로 함께 일하는 실험 기능입니다(기본 꺼짐). 위 "약 7배"는 teammate들이 plan 모드(계획을 먼저 승인받고 구현)로 돌 때 팀 전체를 일반 세션 하나와 비교한 공식 수치이며, teammate 수와 실행 시간에 따라 달라집니다. 다른 조건의 배수는 공개돼 있지 않습니다.

사용자가 시키지 않아도 쓰는 토큰이 있습니다: 세션 요약과 쉬는 동안의 compaction, 다음 요청 제안, 예약 작업, 백그라운드 명령 확인, 목표(goal) 확인입니다.

[⬆ 목차로 돌아가기](#목차)

---

## 8. 알 수 없는 것

| 질문                                        | 상태                                         |
|---------------------------------------------|----------------------------------------------|
| 같은 작업을 모델별로 하면 토큰을 몇 배 쓰나 | 공식 수치 없음. 자기 작업을 `/usage`로 비교  |
| effort 한 단계를 올리면 얼마나 늘어나나     | 공식 수치 없음(작업에 따라 다름)             |
| 플랜별 5시간·주간 허용량은 몇 토큰인가      | 공개돼 있지 않음(플랜 사이 배수만 안내)      |
| 모델별 한도 차감 비율                       | 공개돼 있지 않음("몇 배" 수준의 설명만 있음) |

직접 비교할 때는 같은 저장소의 같은 요청을 새 세션에서 모델만 바꿔 실행하고, `/usage`의 모델별 토큰과 결과 품질을 함께 적습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 함께 보기

- [Claude 모델 가이드](./claude_models_guide.md) — 라인업, 단가, 별칭
- [Claude Code 클라우드 작업 환경](./claude_code_cloud_environment_guide.md) — 클라우드 세션도 같은 한도를 씀
- [Claude Code의 Projects](./claude_code_projects.md) — 8절 프로젝트 사용량
- [harness engineering](../harness_engineering.md) — 문맥을 작게 유지하는 작업 환경 설계

---

## 참고 자료

- [_reference/claude_code_official_notes.md](../../_reference/claude_code_official_notes.md) — 검증 근거 노트
- Pricing: [platform.claude.com/docs/en/about-claude/pricing](https://platform.claude.com/docs/en/about-claude/pricing) — ★★★☆☆ (확인일 2026-12-28)
- Effort: [platform.claude.com/docs/en/build-with-claude/effort](https://platform.claude.com/docs/en/build-with-claude/effort) — ★★★☆☆ (확인일 2026-12-28)
- Thinking: [platform.claude.com/docs/en/build-with-claude/thinking](https://platform.claude.com/docs/en/build-with-claude/thinking) — ★★★☆☆ (확인일 2026-12-28)
- Token counting: [platform.claude.com/docs/en/build-with-claude/token-counting](https://platform.claude.com/docs/en/build-with-claude/token-counting) — ★★★☆☆ (확인일 2026-12-28)
- Context windows: [platform.claude.com/docs/en/build-with-claude/context-windows](https://platform.claude.com/docs/en/build-with-claude/context-windows) — ★★★☆☆ (확인일 2026-12-28)
- Manage costs effectively: [code.claude.com/docs/en/costs](https://code.claude.com/docs/en/costs) — ★★★☆☆ (확인일 2026-12-28)
- Agent teams: [code.claude.com/docs/en/agent-teams](https://code.claude.com/docs/en/agent-teams) — ★★★☆☆ (확인일 2026-12-28)
- Understanding usage and length limits: [support.claude.com/en/articles/11647753](https://support.claude.com/en/articles/11647753-understanding-usage-and-length-limits) — ★★★☆☆ (확인일 2026-12-28)
- Plans & Pricing: [claude.com/pricing](https://claude.com/pricing) — ★★★☆☆ (확인일 2026-12-08)
- Using Claude Code with your Pro or Max plan: [support.claude.com/en/articles/11145838](https://support.claude.com/en/articles/11145838-using-claude-code-with-your-pro-or-max-plan) — ★★★☆☆ (확인일 2026-12-28)
- Models, usage, and limits in Claude Code: [support.claude.com/en/articles/14552983](https://support.claude.com/en/articles/14552983-models-usage-and-limits-in-claude-code) — ★★★☆☆ (확인일 2026-12-28)

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-12-28

**마지막 업데이트**: 2026-12-28

© 2026 siasia86. Licensed under CC BY 4.0.
