# Claude 모델 선택 가이드
<!-- reference: _reference/claude_code_official_notes.md -->

Anthropic Claude 모델의 현재 라인업, 가격, 선택 기준과 Claude Code에서 모델·effort를 지정하는 방법을 정리합니다. 수치는 2026-12-08 공식 문서 기준이며, 가격과 제공 모델은 자주 바뀌므로 사용 전 공식 문서를 확인합니다. 🟡 2026-12-21에 Claude Opus 5.6·Sonnet 5.6이 출시되었습니다(입출력 단가는 5.5와 같음). Claude Code v2.1.354 이상에서 `opus`·`sonnet` 별칭은 Anthropic API뿐 아니라 Amazon Bedrock·Google Cloud·Microsoft Foundry·Claude Platform on AWS에서도 5.6을 가리킵니다(리전·조직 제한에 따라 이전 판일 수 있음). 아래 라인업·별칭·기본 모델 설명은 5.6을 반영하기 전 내용입니다.

## 목차

| 섹션                                                                                              |
|---------------------------------------------------------------------------------------------------|
| [1. 현재 라인업](#1-현재-라인업) / [2. 가격과 비용 요소](#2-가격과-비용-요소)                     |
| [3. 작업별 선택](#3-작업별-선택) / [4. Claude Code에서 지정](#4-claude-code에서-지정)             |
| [5. 제공자별 모델 ID](#5-제공자별-모델-id) / [6. 이전 모델과 폐기 일정](#6-이전-모델과-폐기-일정) |
| [7. 제한 제공 모델 Claude Mythos](#7-제한-제공-모델-claude-mythos)                                |

---

## 1. 현재 라인업

| 모델              | 성격                                        | 지연      | 컨텍스트 | 최대 출력 | 기본 effort |
|-------------------|---------------------------------------------|-----------|----------|-----------|-------------|
| Claude Fable 5.2  | 가장 높은 성능, 어려운 추론·장시간 에이전트 | 보통      | 1M       | 128K      | `high`      |
| Claude Opus 5.5   | 장시간 에이전트 코딩·지식 작업 (기본 권장)  | 보통      | 1M       | 128K      | `medium`    |
| Claude Sonnet 5.5 | 속도와 성능의 균형                          | 빠름      | 1M       | 128K      | `high`      |
| Claude Haiku 5.5  | 대량·저지연 처리 (분류, 추출, 라우팅)       | 가장 빠름 | 1M       | 128K      | `medium`    |

- 공식 권장: 대부분의 작업은 **Opus 5.5**로 시작하고, `xhigh`·`max` effort로도 부족한 어려운 추론·장시간 작업만 **Fable 5.2**로 올립니다.
- 네 모델 모두 adaptive thinking(모델이 생각할 양을 스스로 정함)을 사용하며, 지식 기준일은 2026년 6월입니다.
- Claude Mythos 5.2·5.1·5는 검증받은 조직에만 제공되는 모델로 일반 라인업에는 없습니다([7절](#7-제한-제공-모델-claude-mythos)).
- Fable 5.1은 Fable 5.2로 대체되어 이전 모델 목록으로 옮겨졌습니다(Claude API에서 `claude-fable-5-1`로 계속 지정 가능).

[⬆ 목차로 돌아가기](#목차)

---

## 2. 가격과 비용 요소

API 종량제 가격(1M 토큰당)입니다. 구독(Pro·Max 등)으로 Claude Code를 쓰면 토큰 요금 대신 플랜 사용량 한도가 적용됩니다.

| 모델              | 입력  | 출력  | 캐시 읽기 |
|-------------------|-------|-------|-----------|
| Claude Fable 5.2  | $8    | $40   | $0.20     |
| Claude Opus 5.5   | $4    | $20   | $0.20     |
| Claude Sonnet 5.5 | $2    | $10   | $0.10     |
| Claude Haiku 5.5  | $0.10 | $0.50 | $0.01     |

- Haiku 5.5는 프롬프트가 100,000 토큰을 넘으면 입력 $0.50, 출력 $2.50, 캐시 읽기 $0.05로 올라갑니다.
- Batch API는 50% 할인됩니다.
- 4.7 세대 이후 tokenizer는 같은 텍스트에서 이전보다 약 30% 많은 토큰을 만듭니다. 이전 모델과 비용을 비교할 때 단가만 보지 않습니다.
- 모델을 바꾸기 전에 effort를 조정하는 것이 비용·속도 조절에 더 효과적인 경우가 많습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 3. 작업별 선택

| 작업                                          | 권장 모델  | effort   |
|-----------------------------------------------|------------|----------|
| 일반 기능 구현, 버그 수정                     | Opus 5.5   | `medium` |
| 대규모 리팩터링, 장애 근본 원인 분석          | Opus 5.5   | `high`   |
| 수 시간 걸리는 자율 작업, 깊은 조사·분석 문서 | Fable 5.2  | `high`   |
| 스크립트 작성, 문서 작성, 일상 코딩           | Sonnet 5.5 | `medium` |
| 이름 변경 같은 작은 수정, 빠른 질문           | Sonnet 5.5 | `low`    |
| 로그 분류·추출, subagent의 단순 탐색          | Haiku 5.5  | `low`    |
| CI에서 대량 반복 처리                         | Haiku 5.5  | `medium` |

🟡 위 표는 공식 모델 선택 기준(Opus 5.5 기본, Fable 5.2는 상위 단계, Haiku 5.5는 저지연·대량 처리)과 effort 설명을 바탕으로 정리한 이 문서의 권장 출발점입니다. 실제 선택은 자기 작업으로 비교해 정합니다.

- 설계는 강한 모델로, 실행은 빠른 모델로 나누려면 Claude Code의 `opusplan` 별칭을 씁니다(plan 모드는 Opus, 실행은 Sonnet).
- subagent마다 `model`을 지정하면 탐색은 Haiku, 리뷰는 Opus처럼 나눠 쓸 수 있습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 4. Claude Code에서 지정

### 별칭

| 별칭       | 의미                                       |
|------------|--------------------------------------------|
| `default`  | 계정의 기본 모델로 되돌림                  |
| `best`     | `opus`와 같은 모델                         |
| `fable`    | Fable 모델 (Anthropic API에서 Fable 5.2)   |
| `opus`     | 최신 Opus (Anthropic API에서 Opus 5.5)     |
| `sonnet`   | 최신 Sonnet (Anthropic API에서 Sonnet 5.5) |
| `haiku`    | Haiku (Anthropic API에서 Haiku 5.5)        |
| `opusplan` | plan 모드는 Opus, 실행은 Sonnet            |

### 지정 방법

```bash
# 시작 시 지정
claude --model opus
claude --model claude-sonnet-5-5

# 세션 중 변경 (effort는 좌우 화살표로 조정)
/model sonnet
```

```json
{
  "model": "opus"
}
```

- 별칭이 가리키는 모델은 제공자마다 다릅니다. 예를 들어 v2.1.354보다 이전 판에서는 `sonnet`이 Amazon Bedrock Invoke API에서 Sonnet 4.5, Claude Platform on AWS에서 Sonnet 4.6이고, Anthropic API 밖의 제공자에서 `haiku`는 지금도 Haiku 4.5입니다. 특정 모델을 고정하려면 `ANTHROPIC_DEFAULT_OPUS_MODEL`·`ANTHROPIC_DEFAULT_SONNET_MODEL` 등 환경 변수나 전체 모델 ID를 사용합니다.
- effort 단계: Fable 모델과 Opus 5.5·Sonnet 5.5·Haiku 5.5·Opus 5·Sonnet 5·Opus 4.8·Opus 4.7은 `low`·`medium`·`high`·`xhigh`·`max`, Opus 4.6·Sonnet 4.6은 `xhigh`가 없습니다.
- 1절 표의 기본 effort는 Claude API 기준입니다. Claude Code에서는 Fable 5.2·Opus 5.5·Sonnet 5.5·Haiku 5.5의 기본값이 `medium`이고, Opus 5·Sonnet 5·Opus 4.8은 `high`, Opus 4.7은 `xhigh`입니다.
- 모델이 지원하지 않는 effort를 지정하면 그 이하에서 가장 높은 지원 단계로 실행됩니다(예: Opus 4.6에서 `xhigh`는 `high`). effort는 `CLAUDE_CODE_EFFORT_LEVEL` 환경 변수 → 세션 선택(`/effort`, `/model`) → `--effort` → 저장된 설정 → 모델 기본값 순서로 정해집니다.
- Claude Code의 기본 모델은 Pro·Max·Team·Enterprise·Anthropic API에서 Opus 5.5이며, Fable은 어떤 플랜·제공자에서도 기본 모델이 아닙니다(관리자가 조직 기본 모델을 정하면 그 값이 우선).

[⬆ 목차로 돌아가기](#목차)

---

## 5. 제공자별 모델 ID

| 제공자                 | Opus 5.5 ID                 | 형식                |
|------------------------|-----------------------------|---------------------|
| Claude API             | `claude-opus-5-5`           | 날짜 없는 ID        |
| Amazon Bedrock         | `anthropic.claude-opus-5-5` | `anthropic.` 접두사 |
| Google Cloud           | `claude-opus-5-5`           | API ID와 같음       |
| Microsoft Foundry      | `claude-opus-5-5`           | 배포 이름으로 호출  |
| Claude Platform on AWS | `claude-opus-5-5`           | API ID와 같음       |

- 4.6 세대부터는 날짜 없는 ID 자체가 고정 스냅샷입니다. 이전 모델은 별칭이 날짜 붙은 ID(예: `claude-sonnet-4-5-20250929`)를 가리킵니다.
- Fable 5.2의 Bedrock ID는 `anthropic.` 대신 `global.anthropic.claude-fable-5-2`(전역 추론 프로필 ID)이며, 다른 제공자는 `claude-fable-5-2`를 씁니다.
- Bedrock·Google Cloud는 리전과 엔드포인트(global, regional)에 따라 제공 여부와 폐기 일정이 다를 수 있습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 6. 이전 모델과 폐기 일정

| 모델                          | 상태                                           | 대체 모델             |
|-------------------------------|------------------------------------------------|-----------------------|
| Fable 5.1·5, Opus 5, Sonnet 5 | 사용 가능 (legacy)                             | Fable 5.2, 5.5 세대   |
| Opus 4.8·4.7·4.6              | 사용 가능 (legacy)                             | Opus 5.5              |
| Opus 4.5                      | 폐기 예고(2026-11-23), 2027-01-22 종료 예정    | Opus 5.5              |
| Sonnet 4.6, Haiku 4.5         | 사용 가능 (legacy)                             | Sonnet 5.5, Haiku 5.5 |
| Sonnet 4.5                    | 2026-11-30 종료 (Bedrock bedrock-runtime 예외) | Sonnet 5.5            |
| Sonnet 4, Opus 4, Opus 4.1    | 종료 (Google Cloud, Opus 4.1은 Bedrock도 예외) | Sonnet 5.5, Opus 4.8  |

- Anthropic은 현행 모델의 종료를 최소 2027년 9월 이후로 약속하고 있습니다(Fable 5.2 2027-11-09, Opus 5.5 2027-09-22, Sonnet 5.5 2027-09-28, Haiku 5.5 2027-10-07 이후).
- 스크립트·CI에 모델 ID를 고정했다면 폐기 일정 페이지를 주기적으로 확인합니다.
- Kiro 등 다른 도구에서 Claude 모델을 쓸 때는 그 도구가 제공하는 모델 목록과 이름을 따릅니다. 예: [Kiro CLI 레퍼런스 19절](../kiro/kiro_cli_command_reference.md#19-model-모델-선택).

[⬆ 목차로 돌아가기](#목차)

---

## 7. 제한 제공 모델 Claude Mythos

Claude Mythos는 Fable과 **같은 기반 모델**을 사이버 보안·생명과학 분야 안전장치를 일부 풀어 제공하는 등급입니다. Anthropic 검증 프로그램을 통과한 조직만 쓸 수 있습니다.

> "Claude Fable and Claude Mythos are the same underlying model. Fable has strong cybersecurity and biology safeguards to guard against misuse, which allows us to make it available to all users." — Claude Fable·Mythos 5.2 발표(2026-11-09)

| 모델              | API ID              | 출시       | 입력 / 출력 | 지식 기준일 | 종료 약속       |
|-------------------|---------------------|------------|-------------|-------------|-----------------|
| Claude Mythos 5.2 | `claude-mythos-5-2` | 2026-11-09 | $8 / $40    | 2026년 6월  | 2027-11-09 이후 |
| Claude Mythos 5.1 | `claude-mythos-5-1` | 2026-09-01 | $10 / $50   | 2026년 6월  | 2027-09-01 이후 |
| Claude Mythos 5   | `claude-mythos-5`   | 2026-06-09 | $10 / $50   | 2026년 1월  | 2027-06-09 이후 |

- 사양과 가격은 같은 버전의 Fable과 같습니다: 컨텍스트 1M, 최대 출력 128K, adaptive thinking 상시 사용, Claude API 기본 effort `high`. Mythos 5.2만 Claude API에서 fast mode($16 / $80)를 지원합니다.
- 제공자별 ID: Bedrock은 5.2가 `global.anthropic.claude-mythos-5-2`, 5.1·5는 `anthropic.` 접두사를 붙입니다. Google Cloud·Microsoft Foundry는 API ID를 그대로 씁니다.
- 앞선 버전: Claude Mythos Preview(`claude-mythos-preview`, 2026-04 Project Glasswing 참여 조직 한정)는 2026-06-09 deprecated, 종료일은 미발표입니다.

### 사용 조건

- 원문: "Available only to organizations verified through Anthropic's verification programs, such as the Cyber Verification Program. To request access, apply to the program that covers your use case."
- 검증 프로그램은 사이버 보안용 Cyber Verification Program(CVP)과 생명과학용 Life Sciences Verification Program(LSVP)이 있습니다.
- CVP 등급(2026-10-06 갱신 안내 기준): Defense Access는 조직·개인 모두 신청할 수 있고 Pro·Max·Ultra·Team·Enterprise·API에서 씁니다. Red Team Access(최대 75명)와 Specialized Access(최대 25명, 미국 정부와 함께 심사)는 조직만, Enterprise·API에서만 씁니다. Free 플랜은 해당하지 않습니다. 2026-12-15부터 Defense Access도 피싱 방지 MFA를 요구하고 고정·장기 API 키를 허용하지 않습니다.
- 프로그램 참여자는 데이터 보관이 필수입니다. Mythos 등급 모델 트래픽의 보관 기간(30일)은 현재 CVP 안내에서 찾지 못해 미확인입니다. 사용 정책은 그대로 적용되고, 대량 파괴·서비스 거부·물리적 피해 등은 모든 등급에서 금지됩니다.
- Claude Enterprise 고객은 Mythos 5.2 기반의 Claude Security 제품으로 보안 점검을 할 수 있습니다.

### 선택 기준

| 상황                                                             | 선택                         |
|------------------------------------------------------------------|------------------------------|
| 일반 개발·인프라 작업                                            | Opus 5.5, 부족하면 Fable 5.2 |
| 보안 작업이 Fable의 안전 분류기에 반복해 막히고, 조직이 검증받음 | Mythos 5.2                   |
| 검증받지 않은 조직                                               | Mythos 사용 불가, Fable 5.2  |

- Anthropic은 대부분의 코딩·지식 작업을 Opus 5.5로 시작해 필요할 때 Fable이나 Mythos로 올리라고 권합니다. Mythos는 성능이 더 높은 모델이 아니라 **허용 범위가 다른 같은 모델**이므로, 검증 절차와 데이터 보관 조건을 감수할 이유가 있을 때만 고릅니다.
- Claude Code에서 Fable의 안전 분류기가 요청을 막으면 다른 모델로 자동 전환됩니다(주로 사이버 보안·생명과학 분야).
- 🟡 Claude Code 모델 설정 문서에는 Mythos용 별칭(`mythos`)이나 환경 변수가 없습니다. 검증받은 조직에서 `claude --model claude-mythos-5-2`처럼 전체 ID로 지정할 수 있는지는 확인하지 못했습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- [_reference/claude_code_official_notes.md](../../_reference/claude_code_official_notes.md) — 모델·가격 검증 근거 노트
- Models overview: [platform.claude.com/docs/en/about-claude/models/overview](https://platform.claude.com/docs/en/about-claude/models/overview) — ★★★☆☆ (확인일 2026-12-08)
- Choosing a model: [platform.claude.com/docs/en/about-claude/models/choosing-a-model](https://platform.claude.com/docs/en/about-claude/models/choosing-a-model) — ★★★☆☆ (확인일 2026-12-08)
- Pricing: [platform.claude.com/docs/en/about-claude/pricing](https://platform.claude.com/docs/en/about-claude/pricing) — ★★★☆☆ (확인일 2026-12-08)
- Model deprecations: [platform.claude.com/docs/en/about-claude/model-deprecations](https://platform.claude.com/docs/en/about-claude/model-deprecations) — ★★★☆☆ (확인일 2026-12-08)
- Claude Code model configuration: [code.claude.com/docs/en/model-config](https://code.claude.com/docs/en/model-config) — ★★★☆☆ (확인일 2026-12-08)
- Claude Fable·Mythos 5.2 발표: [anthropic.com/claude-fable-and-mythos-5-2](https://www.anthropic.com/claude-fable-and-mythos-5-2) — ★★★☆☆
- Claude Mythos 5.2 model page: [platform.claude.com/docs/en/models/mythos-5-2/overview](https://platform.claude.com/docs/en/models/mythos-5-2/overview) — ★★★☆☆ (확인일 2026-12-08)
- Cyber Verification Program: [support.claude.com/en/articles/14604842](https://support.claude.com/en/articles/14604842) — ★★★☆☆ (확인일 2026-12-08)

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-10-14

**마지막 업데이트**: 2026-12-22

© 2026 siasia86. Licensed under CC BY 4.0.
