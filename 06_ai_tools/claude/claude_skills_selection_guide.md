# 쓸 만한 Claude Code 스킬 고르기
<!-- reference: _reference/claude_code_official_notes.md -->

Claude Code에서 고를 수 있는 스킬을 "기본 제공", "버전·설정에 따라 다름", "설치해야 씀"의 세 가지로 나누고, 상황별로 무엇을 먼저 볼지 정리합니다. 공식 문서와 공식 저장소에는 목록만 있고 추천 순위는 없습니다. 아래 선택은 이 문서의 판단이며 공식 권장이 아닙니다. 공식 문서·저장소 원문으로 확인했고(확인일 2026-12-08), 각 스킬을 실행해 보지는 않았습니다. 스킬을 두는 위치와 `SKILL.md` 형식은 [확장 기능 가이드의 Skills 절](claude_code_extensions_guide.md#4-skills)에 있습니다.

## 목차

| 섹션                                                                                                    |
|---------------------------------------------------------------------------------------------------------|
| [1. 고르기 전에 알아 둘 것](#1-고르기-전에-알아-둘-것) / [2. 세 가지 구분](#2-세-가지-구분)             |
| [3. 설치해서 쓰는 것](#3-설치해서-쓰는-것) / [4. 상황별 고르기](#4-상황별-고르기)                       |
| [5. 권하지 않고 주의만 적는 것](#5-권하지-않고-주의만-적는-것) / [6. 겹치는 것](#6-겹치는-것)           |
| [7. 고른 뒤 확인하기](#7-고른-뒤-확인하기) / [8. 미검증 항목](#8-미검증-항목) / [참고 자료](#참고-자료) |

---

## 1. 고르기 전에 알아 둘 것

스킬은 많이 둘수록 좋은 것이 아닙니다. 공식 문서는 다음과 같이 적었습니다.

> "Every skill in the skill listing adds to your context on every turn, whether or not Claude ever uses it."
> — [Skills: Find unused skills](https://code.claude.com/docs/en/skills)

목록에 올라간 스킬은 쓰든 안 쓰든 설명이 매 차례 문맥을 차지합니다. 그래서 필요한 것만 켜고, 안 쓰는 것은 끄는 편이 낫습니다. `/skill-doctor`가 스킬별 문맥 비용과 사용 빈도를 보여 줍니다(v2.1.252 이상).

> "Seeing a skill trigger tells you Claude found it, not that it did what you intended."
> — [Skills: Evaluate and iterate on a skill](https://code.claude.com/docs/en/skills)

스킬이 불렸다는 사실은 Claude가 그 스킬을 찾았다는 뜻일 뿐, 원하는 결과를 냈다는 뜻이 아닙니다. 고른 스킬은 [7절](#7-고른-뒤-확인하기)의 방법으로 확인합니다.

[⬆ 목차로 돌아가기](#목차)

## 2. 세 가지 구분

| 구분                  | 뜻                                                                       | 확인 방법                                       |
|-----------------------|--------------------------------------------------------------------------|-------------------------------------------------|
| 기본 제공             | Claude Code에 들어 있고 버전·계정 조건이 따로 없음                       | 공식 명령 표에서 **Skill** 표시, 조건 문구 없음 |
| 버전·설정에 따라 다름 | 들어 있지만 최소 버전, 기능 플래그, 계정·template, 실행 환경 조건이 붙음 | 같은 행의 "Requires"·"Available" 문구, `/` 메뉴 |
| 설치해야 씀           | 공식 plugin 마켓·공식 스킬 저장소·제3자에서 설치                         | `/plugin`, 저장소 README                        |

### 기본 제공(조건 없음)

| 스킬                                          | 무엇에 쓰나                                                          |
|-----------------------------------------------|----------------------------------------------------------------------|
| `/code-review`                                | 현재 변경이나 PR의 정확성 문제 찾기, `--fix`로 고치기                |
| `/simplify`                                   | 바뀐 코드 정리(재사용·단순화·효율), 버그는 찾지 않음                 |
| `/run`, `/verify`                             | 앱을 실제로 실행해 변경 확인                                         |
| `/run-skill-generator`                        | 앱 실행 절차를 프로젝트 스킬로 기록                                  |
| `/doctor`                                     | 설치·설정·확장·`CLAUDE.md` 점검(고치기 전 확인)                      |
| `/debug`                                      | 세션 debug 로그로 문제 찾기                                          |
| `/loop`                                       | 세션이 열린 동안 요청 반복                                           |
| `/claude-api`                                 | Claude API 코드 작업 참고 자료(하위 명령은 판별 조건)                |
| `/dataviz`                                    | 차트·대시보드 설계 지침                                              |
| `/batch`                                      | 큰 변경을 나눠 병렬 처리(git 저장소 또는 `WorktreeCreate` hook 필요) |
| `/update-config`, `/fewer-permission-prompts` | 설정 변경. [5절](#5-권하지-않고-주의만-적는-것) 주의 참고            |

### 버전·설정에 따라 다름

| 스킬                                              | 조건(공식 명령 표, 확인일 2026-12-08)                                                      |
|---------------------------------------------------|--------------------------------------------------------------------------------------------|
| `/doctor prompt-audit`                            | v2.1.283 이상                                                                              |
| `/workflow-authoring`                             | 동적 workflow가 켜진 세션, v2.1.248 이상                                                   |
| `/ship`, `/steward`                               | `/ship`을 쓸 수 있는 환경(GitHub·GitLab·Bitbucket·Azure DevOps PR)                         |
| `/claude-in-chrome`                               | Chrome 연동이 켜진 세션                                                                    |
| `/artifact-capabilities`, `/artifact-diagramming` | artifact가 있는 일부 세션                                                                  |
| `/design`, `/slides`, `/whiteboard`               | artifact 가능 세션, 계정의 template 허용, v2.1.265(whiteboard는 v2.1.323) 이상             |
| `/motion`                                         | 데스크톱 앱·클라우드 세션, Team·Enterprise, v2.1.323 이상                                  |
| `/design-sync`                                    | 게시는 v2.1.329 이상, 제3자 공급자에서 불가                                                |
| `/claude-approvals`                               | v2.1.331 이상, 기능 플래그                                                                 |
| `/eval-builder`                                   | Claude 구독 로그인, v2.1.346 이상, 기능 플래그 가져오기(2026-12-21 확인)                   |
| claude.ai 계정 스킬(`pdf`·`deep-research` 등)     | claude.ai 로그인 세션. API 키 전용·제3자 공급자·bare 모드·`--safe-mode`에서는 동기화 안 됨 |

- 🔵 `/init`·`/security-review`·`/schedule`은 공식 명령 표에서 **Skill** 표시 없이 일반 명령으로 나오지만, 데스크톱 앱 세션의 스킬 목록에는 보일 수 있습니다. 실제로 쓸 수 있는지는 `/` 메뉴로 확인합니다.

[⬆ 목차로 돌아가기](#목차)

## 3. 설치해서 쓰는 것

### 공식 plugin 마켓

[`anthropics/claude-plugins-official`](https://github.com/anthropics/claude-plugins-official)은 Claude Code가 첫 대화형 터미널 실행 때 자동으로 등록하는 마켓입니다. 목록 파일에는 항목 316개가 있고, 그중 저자가 Anthropic으로 적힌 것이 42개입니다(확인일 2026-12-08). 나머지는 다른 회사·개인이 올린 것입니다.

```text
/plugin install skill-creator@claude-plugins-official
```

저자가 Anthropic인 plugin 가운데 이 문서가 설명 줄을 읽은 것을 쓰임새별로 묶었습니다.

| 쓰임새           | plugin                                                                                                | 설명 줄 요지                                                     |
|------------------|-------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|
| 스킬·확장 만들기 | `skill-creator`, `plugin-dev`, `mcp-server-dev`, `mcp-apps`, `agent-sdk-dev`                          | 스킬 작성과 평가, plugin·MCP 서버·Agent SDK 개발                 |
| 지침·설정 관리   | `claude-md-management`, `claude-code-setup`, `hookify`                                                | `CLAUDE.md` 점검·갱신, 자동화 추천, hook 규칙 만들기             |
| 코드 검토·보안   | `code-review`, `pr-review-toolkit`, `code-simplifier`, `security-guidance`, `claude-security`         | PR 검토 agent, 코드 단순화, 보안 경고·취약점 탐색                |
| 개발 흐름        | `feature-dev`, `commit-commands`, `ralph-loop`, `code-modernization`                                  | 기능 개발 흐름, commit·push·PR 명령, 반복 작업, 낡은 코드 현대화 |
| 사용량·보고      | `session-report`, `receipts`, `project-artifact`                                                      | 세션 사용량 HTML 보고, 개인 성과 보고, 프로젝트 상태 페이지      |
| 언어 서버        | `pyright-lsp`, `typescript-lsp`, `gopls-lsp`, `rust-analyzer-lsp`, `clangd-lsp`, `csharp-lsp` 등 12개 | 해당 언어의 코드 이해(정의 찾기·타입 검사)                       |
| 출력 방식·화면   | `explanatory-output-style`, `learning-output-style`, `playground`, `frontend-design`                  | 설명형·학습형 출력, HTML 실험 화면, 프런트엔드 화면              |

- 🟠 plugin은 스킬만이 아니라 hook과 MCP 서버도 실행할 수 있습니다. 공식 문서는 "A plugin can run hooks and MCP servers, so read the pane before you install."이라고 경고합니다. 공식 마켓은 자동 갱신이 기본으로 켜져 있습니다.
- 🔵 설명 줄은 마켓 목록 파일의 문구입니다. 각 plugin의 실제 구성(스킬 수, hook 유무)은 설치 화면이나 plugin 폴더에서 확인합니다.

### 공식 스킬 저장소

[`anthropics/skills`](https://github.com/anthropics/skills)에는 스킬 폴더 19개가 있습니다(`algorithmic-art`, `canvas-design`, `doc-coauthoring`, `frontend-design`, `mcp-builder`, `webapp-testing`, `pdf`·`docx`·`xlsx`·`pptx` 등).

> "These skills are provided for demonstration and educational purposes only."
> — [anthropics/skills README](https://github.com/anthropics/skills)

README는 이 스킬들이 시연·교육용이며, Claude가 실제로 보이는 동작과 다를 수 있다고 밝힙니다. 다만 `pdf`·`docx`·`xlsx`·`pptx`는 Claude의 문서 기능에 실제로 쓰이는 스킬을 참고용으로 공개한 것이라고 적었습니다. 그대로 설치하기보다 스킬 작성 예시로 읽는 용도에 맞습니다.

[⬆ 목차로 돌아가기](#목차)

## 4. 상황별 고르기

| 상황                              | 먼저 볼 것                                                         | 이유                                                       |
|-----------------------------------|--------------------------------------------------------------------|------------------------------------------------------------|
| 여러 저장소·세션의 운영 조율      | `/code-review`, `consolidate-memory`(계정), `/doctor prompt-audit` | 변경 검토, 기억 파일 정리, 오래되거나 충돌하는 지침 찾기   |
| 지침·스킬 자체의 품질 관리        | `skill-creator`(plugin), `/skill-doctor`                           | 스킬 평가·설명 줄 조정, 안 쓰는 스킬 찾기                  |
| 사용량과 작업 흐름 파악           | `explain-usage`(계정) 또는 `session-report`(plugin)                | 토큰이 어디에 쓰였는지 보기                                |
| 낡은 서버 코드의 복원 계획과 검토 | `code-modernization`(plugin), 대상 언어의 언어 서버 plugin         | 평가 → 계획 승인 → 이전·재작성과 동작 비교, 코드 이해 보강 |
| 변경을 실제로 확인                | `/run`, `/verify`, `/run-skill-generator`                          | 시험 통과가 아니라 실행 결과로 확인                        |
| 큰 변경 정리                      | `/simplify` → `/code-review`                                       | 정리와 버그 찾기를 나눠 수행                               |
| Word·Excel·PDF·PowerPoint 파일    | `docx`·`xlsx`·`pdf`·`pptx`(계정)                                   | 파일 형식 작업 전용                                        |
| 여러 출처 조사 보고               | `deep-research`(계정)                                              | 여러 출처를 모아 보고서로 정리                             |

- `code-modernization` 설명 줄은 "start with /modernize, get an assessment, an interactive map, the business rules mined from the code, and a plan you approve"라고 적었습니다. 계획을 사람이 승인한 뒤 진행하는 구조라 복원 작업에 주제가 가깝습니다. 다만 설명 줄 기준이며 실행해 보지 않았습니다.
- 언어 서버 plugin은 대상 언어가 맞을 때만 의미가 있습니다. 해당 언어 서버 실행 파일이 컴퓨터에 따로 필요할 수 있습니다(미확인).

[⬆ 목차로 돌아가기](#목차)

## 5. 권하지 않고 주의만 적는 것

권한·hook·설정을 바꾸는 스킬은 있다는 사실과 주의점만 적습니다. 바뀐 설정은 그 뒤의 모든 세션에 영향을 주기 때문입니다.

| 스킬                        | 바꾸는 것                                                       | 주의                                                        |
|-----------------------------|-----------------------------------------------------------------|-------------------------------------------------------------|
| `/update-config`            | `settings.json`의 권한·환경 변수·hook                           | 어느 범위(사용자·프로젝트·로컬) 파일을 고치는지 diff로 확인 |
| `/fewer-permission-prompts` | 프로젝트 `.claude/settings.json`에 읽기 명령 허용 목록 추가     | 허용 목록이 공유 파일에 들어가 팀 전체에 적용될 수 있음     |
| `/doctor`의 권한 제안       | auto 모드를 기본으로 하는 제안, 자주 거부한 읽기 명령 사전 허용 | 확인을 요청하므로 제안 내용을 읽고 고름                     |
| `hookify`(plugin)           | hook 규칙 추가                                                  | hook은 도구 호출마다 실행됨                                 |
| `claude-code-setup`(plugin) | hook·스킬·MCP·subagent 자동화 추천                              | 추천을 적용하기 전에 범위 확인                              |
| `/claude-approvals`         | Claude Approvals 정책·분류기                                    | 승인 정책 자체를 바꿈                                       |
| `ralph-loop`(plugin)        | 같은 작업을 끝날 때까지 반복                                    | 반복 횟수와 사용량이 늘어남                                 |

- 권한 규칙 문법과 설정 파일 층은 [설정 가이드](claude_code_settings_guide.md)를 참고합니다.

[⬆ 목차로 돌아가기](#목차)

## 6. 겹치는 것

| 겹치는 것                                                  | 차이                                                                                 |
|------------------------------------------------------------|--------------------------------------------------------------------------------------|
| `/code-review`(기본 제공)와 `code-review`(plugin)          | plugin은 `/code-review:…`처럼 이름 앞에 plugin 이름이 붙어 따로 실행됨               |
| `/simplify`(기본 제공)와 `code-simplifier`(plugin)         | 둘 다 코드 정리. 하나만 씀                                                           |
| `skill-creator`(계정·plugin·`anthropics/skills`)           | 같은 이름이 세 곳에 있음. 계정 스킬은 다른 스킬과 이름이 같으면 전체 이름으로만 실행 |
| `commit-commands`(plugin), `/ship`, 개인 commit 규칙 스킬  | commit·push 흐름이 겹침. 저장소 commit 규칙이 있으면 그것을 따르는 쪽 하나만 씀      |
| `explain-usage`(계정), `session-report`·`receipts`(plugin) | 사용량 보기. 설명은 대화 안 차트, 보고서는 HTML, `receipts`는 성과 보고용            |

같은 이름의 실행 순서는 [확장 기능 가이드의 Skills 절](claude_code_extensions_guide.md#4-skills)과 공식 [Skills 문서](https://code.claude.com/docs/en/skills)를 참고합니다.

[⬆ 목차로 돌아가기](#목차)

## 7. 고른 뒤 확인하기

1. `/skills`로 목록과 토큰 수를 봅니다. `t`로 토큰 수 순 정렬이 됩니다.
2. 실제 프롬프트 몇 개를 정해, 새 세션에서 스킬을 켠 상태와 끈 상태로 각각 돌려 비교합니다. 공식 문서가 권하는 기준 비교(baseline) 방식입니다. 개인·프로젝트 스킬은 `skillOverrides`에서 `"off"`로 끄고, plugin 스킬은 `claude plugin eval`을 씁니다.
3. 직접 만든 스킬은 `skill-creator`로 시험 사례·채점·설명 줄 조정을 자동화할 수 있습니다.
4. 며칠 쓴 뒤 `/skill-doctor`로 한 번도 불리지 않은 스킬을 찾아 끕니다.
5. 지침 파일과 스킬이 서로 어긋나지 않는지 `/doctor prompt-audit`으로 점검합니다.

[⬆ 목차로 돌아가기](#목차)

## 8. 미검증 항목

| 구분      | 내용                                                                               |
|-----------|------------------------------------------------------------------------------------|
| 🟡 미검증 | 이 문서의 스킬·plugin을 실행해 보지 않았습니다. 각 스킬이 실제로 동작하는지 미확인 |
| 🟡 미검증 | plugin 설명 줄 뒤쪽과 각 plugin의 실제 구성(스킬 수, hook 유무)                    |
| 🟡 미검증 | 공식 마켓의 Anthropic 외 저자 plugin 274개                                         |
| 🟡 미검증 | `anthropics/skills`의 `academy-guide`·`discernment-nudge` 내용                     |
| 🟡 미검증 | claude.com의 plugin 목록 화면                                                      |
| 🟡 미검증 | 언어 서버 plugin이 별도 실행 파일을 요구하는지                                     |

[⬆ 목차로 돌아가기](#목차)

## 참고 자료

- [확장 기능 가이드](claude_code_extensions_guide.md)
- [설정 가이드](claude_code_settings_guide.md)
- [_reference/claude_code_official_notes.md](../../_reference/claude_code_official_notes.md)
- Skills: [code.claude.com/docs/en/skills](https://code.claude.com/docs/en/skills) — ★★★☆☆ (확인일 2026-12-08)
- Commands: [code.claude.com/docs/en/commands](https://code.claude.com/docs/en/commands) — ★★★☆☆ (확인일 2026-12-21)
- plugin 찾기·설치: [code.claude.com/docs/en/discover-plugins](https://code.claude.com/docs/en/discover-plugins) — ★★★☆☆ (확인일 2026-12-08)
- 공식 plugin 마켓: [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) — ★★★☆☆ (확인일 2026-12-08)
- 공식 스킬 저장소: [anthropics/skills](https://github.com/anthropics/skills) — ★★★☆☆ (확인일 2026-12-08)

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
