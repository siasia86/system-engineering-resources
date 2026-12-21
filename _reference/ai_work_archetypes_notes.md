---
name: ai-work-archetypes-notes
description: Boris Cherny의 다섯 업무 원형과 제품 단계별 조합에 관한 출처·확인 한계
tags:
  - ai-work
  - boris-cherny
  - claude-code
  - product-teams
last_checked: 2026-11-09
sources:
  - https://x.com/bcherny/status/2071379474277613732
  - https://www.readside.dev/read/9edf9c1c-b2ec-4d27-8db6-2e23e5bc501f
  - https://tech.yahoo.com/ai/claude/articles/5-job-archetypes-future-according-141801028.html
  - https://resources.anthropic.com/webinar/claude-code-live
  - https://www.anthropic.com/research/how-ai-is-transforming-work-at-anthropic
  - https://thakicloud.com/tech-blog/en/culture/five-product-role-archetypes/
  - https://github.com/twitter-archive/snowflake
---

# AI 시대 다섯 업무 원형 참조 노트

## 1. 확인 범위와 출처

2026-10-13에 웹 자료를 조사했습니다. 제안자는 Anthropic에서 Claude Code를 만든 Boris Cherny(보리스 체르니)입니다. 다섯 원형은 그의 팀 관찰에서 나온 역할 구분입니다. Anthropic 공식 웨비나는 그를 Claude Code 개발 배경을 소개하는 제작진으로 안내합니다. [공식 웨비나](https://resources.anthropic.com/webinar/claude-code-live).

본문: [AI 시대 일하는 사람의 다섯 원형](../06_ai_tools/ai_work_archetypes.md).

| 자료                                                                                                                        | 구분      | 확인 결과                                        |
|-----------------------------------------------------------------------------------------------------------------------------|-----------|--------------------------------------------------|
| [Boris Cherny의 X 게시물](https://x.com/bcherny/status/2071379474277613732)                                                 | 1차 출처  | 원문 URL 확인; 직접 열람은 HTTP 403              |
| [Readside 전재](https://www.readside.dev/read/9edf9c1c-b2ec-4d27-8db6-2e23e5bc501f)                                         | 원문 전재 | 작성자·게시일·다섯 정의·팀 조합 확인             |
| [Business Insider / Yahoo 기사](https://tech.yahoo.com/ai/claude/articles/5-job-archetypes-future-according-141801028.html) | 보도      | 검색 결과 본문 확인; 페이지 직접 열람은 HTTP 403 |
| [Anthropic 공식 웨비나](https://resources.anthropic.com/webinar/claude-code-live)                                           | 공식 자료 | 제작진과 개발 배경 소개 확인                     |
| [Anthropic 내부 업무 연구](https://www.anthropic.com/research/how-ai-is-transforming-work-at-anthropic)                     | 공식 연구 | AI 활용에 따른 업무 범위 확대와 연구 한계 확인   |
| [ThakiCloud 해설](https://thakicloud.com/tech-blog/en/culture/five-product-role-archetypes/)                                | 2차 해설  | 정의와 제품 단계별 조합 교차 확인                |

Readside는 게시일을 **2026-06-28**로 표시합니다. 일부 해설은 2026-06-29로 표기하므로 날짜 차이를 보존합니다. X 원문의 표시 시간대와 게시 시각은 직접 확인하지 못했습니다. 2026-11-09에 게시물 ID를 Snowflake 형식(기준 시각 `1288834974657` ms, 22비트 이동, [twitter-archive/snowflake](https://github.com/twitter-archive/snowflake))으로 계산하면 작성 시각은 2026-06-28 23:45 UTC, 한국 시간 2026-06-29 08:45입니다. 두 날짜 표기는 시간대 차이로 설명됩니다. 원문 전재와 보도 대조를 원문 직접 검증으로 기록하지 않습니다.

- 갱신(2026-12-21): GitHub API에서 `twitter-archive/snowflake`는 보관(`archived: true`) 상태이며 마지막 push는 2020-07-22입니다. 위 계산은 ID 형식 참고용으로만 쓰며 링크는 200으로 열립니다.

## 2. 확인된 주장

다음은 Readside가 전재한 Cherny의 설명을 짧게 요약한 것입니다. 원문 전체 번역은 싣지 않습니다. [전재 자료](https://www.readside.dev/read/9edf9c1c-b2ec-4d27-8db6-2e23e5bc501f).

| 원형       | 핵심 기여                                  |
|------------|--------------------------------------------|
| Prototyper | 새 아이디어 탐색                           |
| Builder    | 제품·인프라의 운영 품질 확보               |
| Sweeper    | 정리·단순화·제거·성능 개선                 |
| Grower     | 기존 제품의 시장 적합성 개선               |
| Maintainer | 성숙한 시스템의 보안·신뢰성·속도·효율 유지 |

원형은 직무와 일대일로 대응하지 않습니다. 한 사람이 두 원형, 때로 세 원형에 걸칠 수 있다는 설명도 포함됩니다. [보도 자료](https://tech.yahoo.com/ai/claude/articles/5-job-archetypes-future-according-141801028.html).

## 3. 제품 단계별 조합

아래 조합은 전재 자료의 제안을 ThakiCloud 해설과 대조했습니다. 인원 비율이나 조직별 의무 기준은 제시되지 않습니다. [전재 자료](https://www.readside.dev/read/9edf9c1c-b2ec-4d27-8db6-2e23e5bc501f), [해설](https://thakicloud.com/tech-blog/en/culture/five-product-role-archetypes/).

| 단계                 | 중심 원형                  | 보완 원형       |
|----------------------|----------------------------|-----------------|
| 신규·PMF 확보 전     | Prototyper·Builder·Sweeper | 별도 지정 없음  |
| PMF 확보 후 성장     | Builder·Sweeper·Grower     | 일부 Maintainer |
| 강한 PMF를 가진 제품 | Sweeper·Grower·Maintainer  | 일부 Builder    |

PMF는 Product-Market Fit, 즉 제품과 시장의 적합성을 뜻합니다. 원문에서 특정 원형을 중심으로 제시했다고 다른 원형의 업무를 없애야 한다는 뜻으로 해석하지 않습니다.

## 4. AI 관련 근거의 범위

Anthropic의 2025-12-02 연구는 2025년 8월 내부 엔지니어·연구자 132명 설문, 53명 인터뷰와 Claude Code 사용 데이터를 다룹니다. 전문 분야를 넘어서는 업무 수행이 늘고, 검증과 감독이 여전히 필요하다는 관찰을 제공합니다. 이 연구는 다섯 원형을 검증한 연구가 아니며, AI 개발사 내부 표본이라는 한계가 있습니다. [공식 연구](https://www.anthropic.com/research/how-ai-is-transforming-work-at-anthropic).

본문의 산출물·지표·인프라 적용 예시는 이 저장소에서 작성한 실무 해석입니다. Cherny의 직접 발언이나 Anthropic의 채용·평가 정책으로 인용하지 않습니다.

## 5. 사실 대조 기록

- 1차 대조: 공식 웨비나로 제작진 소개를 확인하고, Readside 전재에서 원형 명칭·직무와의 관계·제품 단계별 조합을 확인했습니다.
- 2차 대조: Business Insider / Yahoo 검색 본문과 ThakiCloud 해설로 명칭·복수 원형·팀 조합을 다시 확인했습니다.
- 한계: X 원문과 댓글은 직접 확인하지 못했습니다. 날짜 표기 차이와 직접 열람 제한을 기록했습니다.
- 날짜 대조(2026-11-09): 게시물 ID에서 작성 시각을 계산해 날짜 차이가 UTC와 한국 시간의 차이임을 확인했습니다.
- 미확인: 다섯 분류의 통계적 타당성, 채용 성과, 인원 비율, 직무 소멸 시점은 확인된 근거가 없습니다.
- 본문 검토: 출처에서 확인한 주장과 작성자의 적용 예시를 구분했습니다.

---

**작성일**: 2026-10-13

**마지막 업데이트**: 2026-12-21

© 2026 siasia86. Licensed under CC BY 4.0.
