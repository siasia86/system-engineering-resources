# Kiro CLI 모델 가이드

## 목차

| 섹션                                                                                                                              |
|-----------------------------------------------------------------------------------------------------------------------------------|
| [모델 목록](#1-모델-목록) / [용도별 추천](#2-용도별-추천) / [인프라 엔지니어 시나리오별 추천](#3-인프라-엔지니어-시나리오별-추천) |
| [모델 변경 방법](#4-모델-변경-방법) / [에이전트별 모델 고정](#5-에이전트별-모델-고정) / [크레딧 확인](#6-크레딧-확인)             |
| [선택 우선순위](#7-선택-우선순위)                                                                                                 |


---


[⬆ 목차로 돌아가기](#목차)

---

## 1. 모델 목록

| 모델                | 크레딧 배율 | 컨텍스트 | 특징                       |
|---------------------|-------------|----------|----------------------------|
| `auto` (기본)       | 1.00x       | -        | 작업별 최적 모델 자동 선택 |
| `claude-opus-4.6`   | 2.20x       | 1M       | 복잡한 추론에 적합         |
| `claude-sonnet-4.6` | 1.30x       | 1M       | 성능/비용 균형             |
| `claude-sonnet-4`   | 1.30x       | 200K     | 2026-10-14 지원 종료(EOL)  |
| `claude-haiku-4.5`  | 0.40x       | 200K     | 경량, 빠른 응답            |
| `deepseek-3.2`      | 0.25x       | 128K     | 실험적(Experimental)       |
| `minimax-m2.5`      | 0.25x       | 200K     | 오픈 웨이트, 정식(Active)  |
| `qwen3-coder-next`  | 0.05x       | 256K     | 최저 비용, 실험적          |

> 🟡 모델 목록은 리전과 시점에 따라 달라질 수 있습니다. 위 표는 기존 모델만 정리했으며, 공식 목록에는 Claude Opus 5.5(2.0x)·Sonnet 5.5(1.3x)·Haiku 5.5(0.06x, 100K 토큰 초과 0.3x), GPT-5.6 Sol(4.4x)·Terra(2.2x)·Luna(0.6x, 272K 토큰 초과 2배) 등 더 새로운 모델이 있습니다(확인일 2026-12-08). 공식 문서는 표시 이름만 적으므로 CLI 모델 ID는 `kiro-cli chat --list-models`로 확인하고, 현재 목록은 [Kiro 모델 문서](https://kiro.dev/docs/models/)를 확인합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 2. 용도별 추천

| 용도                         | 추천 모델           | 이유                                    |
|------------------------------|---------------------|-----------------------------------------|
| 일반 작업 (기본)             | `auto`              | 작업별 최적 모델 자동 선택              |
| 복잡한 아키텍처 설계         | `claude-opus-4.6`   | 복잡한 추론에 적합, 긴 컨텍스트 필요 시 |
| 장애 분석 / 근본 원인 추적   | `claude-opus-4.6`   | 복잡한 인과관계 추론                    |
| 일상 코딩 / 스크립트 작성    | `claude-sonnet-4.6` | 성능/비용 균형                          |
| 문서 작성 / README / 가이드  | `claude-sonnet-4.6` | 충분한 품질, 합리적 비용                |
| 간단한 질문 / 명령어 확인    | `claude-haiku-4.5`  | 빠른 응답, 저렴                         |
| 반복 작업 / CI/CD 자동화     | `claude-haiku-4.5`  | 비용 절감, 속도 우선                    |
| 대량 코드 생성 / 비용 최소화 | `qwen3-coder-next`  | 0.05x 최저 비용, 코딩 특화              |
| 마이그레이션 계획 수립       | `claude-opus-4.6`   | 단계별 추론, 리스크 분석                |
| Ansible / Terraform 작성     | `claude-sonnet-4.6` | 코드 품질과 비용 균형                   |

[⬆ 목차로 돌아가기](#목차)

---

## 3. 인프라 엔지니어 시나리오별 추천

```
┌───────────────────────────┬───────────────────────────┬───────────────────────────┐
│ High Cost / Quality       │ Medium                    │ Low Cost / Fast           │
│ claude-opus-4.6 (2.20x)   │ claude-sonnet-4.6 (1.30x) │ claude-haiku-4.5 (0.40x)  │
├───────────────────────────┼───────────────────────────┼───────────────────────────┤
│ - Architecture Design     │ - Code Write/Review       │ - Command Lookup          │
│ - Root Cause Analysis     │ - Documentation           │ - Simple Q&A              │
│ - Migration Planning      │ - Ansible/Terraform       │ - Repetitive Automation   │
│ - Security Audit          │ - Log Analysis            │ - CI/CD Pipeline          │
└───────────────────────────┴───────────────────────────┴───────────────────────────┘
```

- High Cost / Quality: 아키텍처 설계, 장애 원인 분석, 마이그레이션 계획, 보안 취약점 분석
- Medium: 코드 작성/리뷰, 문서 작성, Ansible/Terraform, 로그 분석
- Low Cost / Fast: 명령어 확인, 간단한 질문, 반복 자동화, CI/CD 파이프라인

[⬆ 목차로 돌아가기](#목차)

---

## 4. 모델 변경 방법

```bash
# 채팅 중 대화형 선택
/model

# 직접 지정
/model claude-sonnet-4.6

# 현재 모델을 기본값으로 저장
/model set-current-as-default

# CLI 시작 시 지정
kiro-cli chat --model claude-opus-4.6

# 영구 기본 모델 설정
kiro-cli settings chat.defaultModel claude-sonnet-4.6

# 사용 가능한 모델 목록
kiro-cli chat --list-models
```

[⬆ 목차로 돌아가기](#목차)

---

## 5. 에이전트별 모델 고정

특정 에이전트에 모델을 고정하면 매번 변경할 필요 없습니다:

```json
// ~/.kiro/agents/infra.json
{
  "name": "infra",
  "model": "claude-opus-4.6",
  "description": "아키텍처 설계 / 장애 분석 전용"
}
```

```json
// ~/.kiro/agents/daily.json
{
  "name": "daily",
  "model": "claude-sonnet-4.6",
  "description": "일상 코딩 / 문서 작업"
}
```

[⬆ 목차로 돌아가기](#목차)

---

## 6. 크레딧 확인

```bash
/usage
```

[⬆ 목차로 돌아가기](#목차)

---

## 7. 선택 우선순위

```
--model 옵션 > 에이전트 model 필드 > chat.defaultModel 설정 > auto
```

---

## 참고 자료

- Kiro CLI Documentation: [kiro.dev](https://kiro.dev/docs/) — ★★★☆☆
- Kiro 모델 목록·크레딧 배율: [kiro.dev/docs/models](https://kiro.dev/docs/models/) — ★★★☆☆ (확인일 2026-12-08)
- Kiro 모델 수명 주기(EOL 날짜): [kiro.dev/docs/models/available-models](https://kiro.dev/docs/models/available-models/) — ★★★☆☆ (확인일 2026-12-08)
- Kiro CLI 명령(`--model` 우선순위): [kiro.dev/docs/reference/cli-commands](https://kiro.dev/docs/reference/cli-commands/) — ★★★☆☆ (확인일 2026-12-08)
- Anthropic Claude Models: [platform.claude.com](https://platform.claude.com/docs/en/models/overview) — ★★★☆☆

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-04-14

**마지막 업데이트**: 2026-12-08

© 2026 siasia86. Licensed under CC BY 4.0.
