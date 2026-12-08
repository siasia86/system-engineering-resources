# Claude Code 스킬 목록과 한 줄 설명
<!-- reference: _reference/claude_code_official_notes.md -->

Claude Code에서 쓸 수 있는 스킬을 출처별로 정리합니다. 출처는 직접 설치한 개인 스킬, Claude Code 기본 제공 스킬, claude.ai 계정 스킬, 공식 스킬 저장소와 공식 plugin 마켓입니다. 기본 제공 스킬과 공식 저장소는 공식 문서 원문과 GitHub API로 확인했고(확인일 2026-12-08), 개인·계정 스킬은 작성 환경의 세션 목록 기준입니다. 상황별로 무엇을 고를지는 [쓸 만한 스킬 고르기](claude_skills_selection_guide.md), 스킬 작성법과 frontmatter는 [확장 기능 가이드](claude_code_extensions_guide.md#4-skills)를 참고합니다.

## 목차

| 섹션                                                                                                  |
|-------------------------------------------------------------------------------------------------------|
| [1. 목록의 확인 범위](#1-목록의-확인-범위) / [2. 개인 스킬](#2-개인-스킬)                             |
| [3. 기본 제공 스킬](#3-기본-제공-스킬) / [4. claude.ai 계정 스킬](#4-claudeai-계정-스킬)              |
| [5. 공식 스킬 저장소와 plugin 마켓](#5-공식-스킬-저장소와-plugin-마켓) / [6. 호출 방법](#6-호출-방법) |
| [7. 같은 이름의 우선순위](#7-같은-이름의-우선순위) / [8. 업무별 선택 예시](#8-업무별-선택-예시)       |
| [9. 목록 유지와 스킬 수정](#9-목록-유지와-스킬-수정)                                                  |

---

## 1. 목록의 확인 범위

출처는 다음 다섯 가지입니다.
- 세션에 제공된 스킬 목록
- `~/.claude/skills/*/SKILL.md`의 `name`·`description`
- 공식 문서 [Commands](https://code.claude.com/docs/en/commands)·[Skills](https://code.claude.com/docs/en/skills) 원문(확인일 2026-12-08)
- 공식 저장소 [`anthropics/skills`](https://github.com/anthropics/skills)
- 공식 plugin 마켓 [`anthropics/claude-plugins-official`](https://github.com/anthropics/claude-plugins-official)

다른 서버나 다른 세션에 같은 스킬이 있다는 뜻은 아닙니다.

| 구분           | 위치                                                   | 개수·비고                                                 |
|----------------|--------------------------------------------------------|-----------------------------------------------------------|
| 개인 스킬      | `~/.claude/skills/<이름>/SKILL.md`                     | 16개, 작성 환경의 모든 프로젝트에 적용                    |
| 기본 제공 스킬 | Claude Code에 포함                                     | 공식 명령 표에서 **Skill** 표시 25개. 판·기능에 따라 다름 |
| 계정 스킬      | claude.ai 계정에서 `~/.claude/skills/synced/`로 동기화 | 작성 환경 세션 목록에 15개. 계정·로그인 방식에 따라 다름  |
| plugin 스킬    | 설치한 plugin                                          | `/plugin이름:스킬이름` 형식                               |
| 프로젝트 스킬  | 저장소의 `.claude/skills/`                             | 이 저장소에는 없음                                        |

🟡 목록에 보이는 것과 실제로 동작하는 것은 별개입니다. 이 문서는 목록과 파일, 공식 문서를 대조했고, 각 스킬을 새 세션에서 실행해 보지는 않았습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 2. 개인 스킬

개인 스킬 16개는 별도로 관리하는 스킬 원본 저장소에서 설치했습니다. 대부분 Codex용 원본을 옮기면서 `CODEX-COMPAT` 절만 `CLAUDE-COMPAT`로 바꿨습니다.

### 작업 규칙과 보고

| 스킬              | 한 줄 설명                                                                                             |
|-------------------|--------------------------------------------------------------------------------------------------------|
| `git-commit-rule` | 한국어 type 접두사 commit 메시지, 검토한 파일만 staging, branch·push 규칙을 적용합니다.                |
| `repo-governance` | 저장소의 `.governance/` 규칙을 찾고 전역 규칙과의 우선순위를 적용합니다.                               |
| `md-link-check`   | Markdown 파일 링크·앵커·목차·헤딩 구조·문체를 검사합니다.                                              |
| `status-report`   | 완료·중단·인계 보고와 결정 요청 답의 양식(결론, 작업 정리 표, 다음 작업 표)을 적용합니다.              |
| `prompt-refine`   | 요청을 원문·확인한 사실·추정·다듬은 지시로 정리해 보이고 멈춥니다. 사용자가 직접 부를 때만 실행됩니다. |
| `skill-review`    | 스킬·hook·프롬프트를 고치지 않고 9개 관점(범위·보안·이식성·검증 등)으로 검토합니다.                    |

- `readme-template`은 은퇴했습니다. 문서 footer 양식은 저장소에 적용된 양식을 따르며, `md-link-check`가 함께 싣는 문서 규칙이 그 기준을 안내합니다.

### 인프라 작업 흐름

| 스킬                     | 한 줄 설명                                                          |
|--------------------------|---------------------------------------------------------------------|
| `spec-driven-infra`      | 큰 인프라 변경 전에 요구 사항과 명세를 먼저 작성합니다.             |
| `planning-and-breakdown` | 큰 작업을 실행 순서·영향 범위·완료 기준이 있는 단계로 나눕니다.     |
| `incremental-change`     | 여러 자원에 걸친 IaC 변경을 작은 단위로 나눠 적용합니다.            |
| `doubt-driven-infra`     | 운영·보안·되돌릴 수 없는 변경을 확정 전에 반대 입장에서 검토합니다. |
| `shipping-checklist`     | 운영 배포·단계적 출시 전 점검 목록을 적용합니다.                    |
| `debugging-and-recovery` | 서비스·빌드·배포 장애의 근본 원인을 추측 없이 단계별로 찾습니다.    |

### 코드와 검사

| 스킬                     | 한 줄 설명                                                        |
|--------------------------|-------------------------------------------------------------------|
| `bash-script-template`   | Bash 스크립트에 헤더·로깅·에러 처리·`main()` 구조를 적용합니다.   |
| `python-script-template` | Python 스크립트에 표준 구조·로깅·argparse·에러 처리를 적용합니다. |
| `testing-guide`          | AAA 패턴, 경계값·동등 분할, 경계 조건으로 테스트를 작성합니다.    |
| `security-tools`         | IP·JSON 마스킹, AWS·Git 보안 점검 스크립트의 사용법을 안내합니다. |

[⬆ 목차로 돌아가기](#목차)

---

## 3. 기본 제공 스킬

Claude Code에 포함된 스킬입니다. 공식 문서는 둘의 차이를 이렇게 설명합니다.

> "Bundled skills are prompt-based: they give Claude detailed instructions and let it orchestrate the work using its tools. Most built-in commands instead execute fixed logic directly."
> — [Skills](https://code.claude.com/docs/en/skills)

기본 제공 스킬은 Claude에게 절차를 알려 주고 도구로 일하게 하는 반면, 대부분의 내장 명령은 정해진 동작을 바로 실행합니다. 공식 [Commands](https://code.claude.com/docs/en/commands) 표에서 Purpose 칸이 **Skill**로 시작하는 행이 기본 제공 스킬이며, 25개입니다(확인일 2026-12-08). 아래 "조건" 칸은 같은 행에 적힌 판·기능·계정 조건입니다.

### 코드 검토와 변경

| 스킬           | 한 줄 설명                                                                  | 조건                                                               |
|----------------|-----------------------------------------------------------------------------|--------------------------------------------------------------------|
| `/code-review` | 현재 diff·PR·경로의 정확성 문제를 검토합니다. `--fix`로 고치기까지 합니다   | GitLab 게시는 v2.1.257 이상                                        |
| `/simplify`    | 바뀐 코드의 재사용·단순화·효율·추상화 수준을 검토 agent 4개로 보고 고칩니다 | 버그는 찾지 않음(`/code-review` 몫)                                |
| `/batch`       | 큰 변경을 5~30개 단위로 나눠 worktree에서 병렬로 처리합니다                 | git 저장소 또는 `WorktreeCreate` hook 필요(git 밖은 v2.1.281 이상) |
| `/ship`        | commit·push·PR 생성 뒤 검토하고 PR을 지켜보며 고칩니다                      | `/ship`을 쓸 수 있는 환경                                          |
| `/steward`     | 열린 PR을 지켜보며 검토 의견·실패한 검사를 고칩니다(검토 단계 없음)         | `/ship`과 같음                                                     |

### 실행·진단

| 스킬                   | 한 줄 설명                                                              | 조건                           |
|------------------------|-------------------------------------------------------------------------|--------------------------------|
| `/run`                 | 앱을 실행해 변경이 실제로 동작하는지 봅니다                             | 없음                           |
| `/verify`              | 앱을 빌드·실행해 시험이 아닌 실제 동작으로 변경을 확인합니다            | 없음                           |
| `/run-skill-generator` | `/run`·`/verify`가 쓸 실행 절차를 프로젝트 스킬로 기록합니다            | 없음                           |
| `/doctor`              | 설치·설정·확장·`CLAUDE.md`를 점검하고 확인 뒤 고칩니다. 별칭 `/checkup` | `prompt-audit`은 v2.1.283 이상 |
| `/debug`               | 세션 debug 로그를 켜고 읽어 문제를 찾습니다                             | 실행한 시점부터 로그 수집      |
| `/loop`                | 세션이 열린 동안 요청을 반복합니다. 별칭 `/proactive`                   | 없음                           |

### 설정 변경

| 스킬                        | 한 줄 설명                                                       | 조건                       |
|-----------------------------|------------------------------------------------------------------|----------------------------|
| `/update-config`            | 설명한 설정 변경(권한·환경 변수·hook)을 `settings.json`에 씁니다 | 없음                       |
| `/fewer-permission-prompts` | 대화 기록에서 자주 쓴 읽기 명령을 찾아 허용 목록에 넣습니다      | 없음                       |
| `/claude-approvals`         | Claude Approvals 정책 파일·분류기를 고치거나 설명합니다          | v2.1.331 이상, 기능 플래그 |

### 참고 자료 불러오기

| 스킬                     | 한 줄 설명                                                       | 조건                                     |
|--------------------------|------------------------------------------------------------------|------------------------------------------|
| `/claude-api`            | Claude API·Managed Agents 참고 자료를 불러옵니다. 하위 명령 12개 | 하위 명령별 최소 판이 다름               |
| `/workflow-authoring`    | 동적 workflow 스크립트 작성 참고 자료를 불러옵니다               | 동적 workflow 켜짐, v2.1.248 이상        |
| `/dataviz`               | 차트·대시보드 설계 지침(색·접근성 검사 포함)을 줍니다            | 없음                                     |
| `/artifact-capabilities` | artifact가 쓸 수 있는 실행 기능 참고 자료를 불러옵니다           | artifact가 있는 일부 세션                |
| `/artifact-diagramming`  | artifact 안 도식(SVG) 작성 지침을 줍니다                         | artifact가 있는 일부 세션, v2.1.221 이상 |

### claude.ai 결과물 만들기

| 스킬                | 한 줄 설명                                            | 조건                                                        |
|---------------------|-------------------------------------------------------|-------------------------------------------------------------|
| `/design`           | UI 시안·화면 흐름을 Claude Design artifact로 만듭니다 | v2.1.265 이상, artifact 가능 세션, Design template 허용     |
| `/design-sync`      | 저장소의 React 디자인 시스템을 claude.ai에 올립니다   | 게시는 v2.1.329 이상, 제3자 공급자에서 불가                 |
| `/slides`           | 발표 자료를 Claude Slides artifact로 만듭니다         | v2.1.265 이상, artifact 가능 세션, Slides template 허용     |
| `/whiteboard`       | 화이트보드를 만듭니다                                 | v2.1.323 이상, artifact 가능 세션, template 허용            |
| `/motion`           | 애니메이션을 만듭니다                                 | 데스크톱 앱·클라우드 세션만, v2.1.323 이상, Team·Enterprise |
| `/claude-in-chrome` | 브라우저에서 페이지 시험·양식 작성 등을 합니다        | Chrome 연동이 켜진 세션                                     |

- 🔵 `/init`·`/security-review`·`/schedule`은 공식 명령 표에서 **Skill** 표시가 없는 일반 명령입니다. 다만 데스크톱 앱 세션의 스킬 목록에는 보일 수 있습니다. 공식 표와 세션 목록이 다를 수 있으므로, 쓰기 전에 `/` 메뉴에서 확인합니다.
- 🔵 `/claude-approvals`는 v2.1.331 이상, `/design-sync` 게시는 v2.1.329 이상이 필요합니다. 쓰는 판은 `claude --version`으로 확인합니다.
- 모든 기본 제공 스킬을 끄려면 `disableBundledSkills`, 하나만 숨기려면 `skillOverrides`에서 그 스킬을 `"off"`로 둡니다. `/doctor`는 `disableBundledSkills`를 켜도 입력할 수 있습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 4. claude.ai 계정 스킬

claude.ai 계정으로 로그인한 세션은 계정에서 켠 스킬을 받아 옵니다. 터미널 세션에서는 시작할 때 `~/.claude/skills/synced/`로 내려받고, 작업 중에는 약 10분, 쉬는 동안에는 약 40분마다 바뀐 것을 확인합니다. 목록에는 `anthropic-skills:이름`처럼 전체 이름으로 보이며, 내가 만든 파일이 아니라 계정에서 내려받은 것입니다.

작성 환경의 데스크톱 앱 세션 목록에 보인 계정 스킬 15개입니다(계정마다 다름).

| 분류        | 스킬                                                   |
|-------------|--------------------------------------------------------|
| 문서 파일   | `pdf`, `docx`, `xlsx`, `pptx`, `docs`                  |
| 조사·작성   | `deep-research`, `skill-creator`                       |
| 기억·사용량 | `consolidate-memory`, `import-memory`, `explain-usage` |
| 컴퓨터 조작 | `built-in-browser`, `chrome-browser`, `computer-use`   |
| 그 밖       | `morning`(아침 요약), `setup-claude`(설정 안내)        |

- 다음 경우에는 계정 스킬을 동기화하지 않는다고 공식 문서가 적었습니다.
  - API 키만 쓰는 세션처럼 claude.ai 자격 증명이 없는 세션
  - Bedrock 같은 제3자 공급자, Claude apps gateway 세션
  - bare 모드, `--safe-mode`
  - 기능 플래그를 받지 않는 세션(자동 동기화)
  - `ANTHROPIC_AUTH_TOKEN`·`CLAUDE_CODE_OAUTH_TOKEN`·`apiKeyHelper`를 설정한 세션(자동 동기화)
- 계정 스킬과 다른 스킬의 짧은 이름이 같으면 다른 스킬이 실행되고, 계정 스킬은 전체 이름으로만 실행됩니다.
- Cowork·클라우드 세션은 내 컴퓨터의 `~/.claude/skills/`를 읽지 않습니다. 개인 스킬을 그곳에서 쓰려면 claude.ai 계정에서 켜거나 저장소의 `.claude/skills/`에 commit합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 5. 공식 스킬 저장소와 plugin 마켓

설치해야 쓰는 공식 출처는 두 곳입니다. 무엇을 고를지는 [쓸 만한 스킬 고르기](claude_skills_selection_guide.md#3-설치해서-쓰는-것)에 있습니다.

| 출처                                 | 내용(확인일 2026-12-08)                                                        | 성격                                      |
|--------------------------------------|--------------------------------------------------------------------------------|-------------------------------------------|
| `anthropics/skills`                  | 스킬 폴더 19개(`pdf`·`docx`·`skill-creator`·`mcp-builder`·`webapp-testing` 등) | README가 시연·교육용이라고 밝힘           |
| `anthropics/claude-plugins-official` | 마켓 목록 항목 316개, 그중 저자가 Anthropic인 항목 42개                        | Claude Code가 첫 대화형 실행 때 자동 등록 |

- `anthropics/skills` README: "These skills are provided for demonstration and educational purposes only." 실제 Claude의 동작과 다를 수 있으니 중요한 작업 전에 직접 시험하라고 적었습니다.
- 공식 plugin 마켓은 자동 갱신이 기본으로 켜져 있습니다. plugin은 hook과 MCP 서버를 실행할 수 있으므로 설치 전에 내용을 읽으라고 공식 문서가 경고합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 6. 호출 방법

스킬은 사용자와 Claude 모두 호출할 수 있습니다.

| 방법      | 예시                    | 설명                                                      |
|-----------|-------------------------|-----------------------------------------------------------|
| 직접 호출 | `/git-commit-rule`      | 메시지 맨 앞에 이름을 쓰면 바로 실행                      |
| 인수 전달 | `/code-review high`     | 이름 뒤 문자열이 `$ARGUMENTS`로 전달                      |
| 자동 선택 | "이 변경을 commit해 줘" | Claude가 `description`을 보고 맞는 스킬을 불러옴          |
| 목록 확인 | `/skills`               | 사용 가능한 스킬 검색, 토큰 수 정렬, 보이기·숨기기 설정   |
| 사용 점검 | `/skill-doctor`         | 스킬별 문맥 비용과 사용 빈도, 끌 만한 스킬(v2.1.252 이상) |
| 다시 읽기 | `/reload-skills`        | 세션 중 추가·수정한 스킬을 다시 시작하지 않고 불러옴      |

- 문장 중간에 쓴 스킬 이름은 실행 허락일 뿐 바로 실행하지 않습니다. 확실히 실행하려면 메시지 맨 앞에 씁니다.
- `disable-model-invocation: true`인 스킬은 Claude가 스스로 부르지 않습니다. 배포처럼 부작용이 있는 스킬에 씁니다.
- 대화가 요약(compaction)되면 불러온 스킬의 앞부분만 남을 수 있습니다. 규칙을 놓치기 시작하면 스킬을 다시 호출합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 7. 같은 이름의 우선순위

같은 이름의 스킬이 여러 곳에 있으면 어디에 있는지로 실행 대상이 정해집니다(공식 문서 기준, 확인일 2026-12-08).

| 같은 이름이 있는 곳                               | 실행되는 것                                                         |
|---------------------------------------------------|---------------------------------------------------------------------|
| 조직·개인·프로젝트 중 둘                          | **enterprise > 개인 > 프로젝트**                                    |
| 내 스킬과 기본 제공 스킬                          | 내 스킬. 단, 기본 제공 스킬의 별칭(예: `/checkup`)은 원래 스킬 실행 |
| 내 스킬과 내장 명령(로컬 터미널)                  | 내 스킬. 내장 명령의 별칭은 원래 명령 실행                          |
| 스킬과 `.claude/commands/` 파일                   | 스킬                                                                |
| 내 스킬·명령 이름이 `ship`·`ship-local`·`steward` | `/ship`을 쓸 수 있는 곳에서는 기본 제공 스킬. 내 것은 불러오지 않음 |
| plugin 스킬과 다른 스킬                           | 둘 다 사용. plugin은 `/plugin이름:스킬이름`으로 구분                |
| 계정 동기화 스킬과 다른 스킬                      | 다른 스킬. 동기화 스킬은 전체 이름으로만 실행                       |

🟡 저장소에 넣은 프로젝트 스킬이 반영되지 않는 것처럼 보이면, 같은 이름의 개인 스킬이 `~/.claude/skills/`에 있는지 먼저 확인합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 8. 업무별 선택 예시

| 업무                    | 선택할 스킬                                                           |
|-------------------------|-----------------------------------------------------------------------|
| 새 저장소에서 작업 시작 | `repo-governance` → 저장소 지침 확인                                  |
| 서버 구성 변경 계획     | `spec-driven-infra` → `planning-and-breakdown` → `doubt-driven-infra` |
| Ansible·Terraform 적용  | `incremental-change` → `shipping-checklist`                           |
| 장애 원인 분석          | `debugging-and-recovery`                                              |
| 점검 스크립트 작성      | `bash-script-template` 또는 `python-script-template`, `testing-guide` |
| 문서 작성 후 검사       | `md-link-check`                                                       |
| 작업 보고               | `status-report`                                                       |
| 변경 검토와 게시        | `/code-review` → `git-commit-rule`                                    |
| 스킬을 고친 뒤 검토     | `skill-review` → `/skill-doctor`                                      |

상황별로 기본 제공·계정·plugin 스킬까지 넓혀 고르는 방법은 [쓸 만한 스킬 고르기](claude_skills_selection_guide.md)에 있습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 9. 목록 유지와 스킬 수정

- 개인 스킬은 스킬 원본 저장소에서 고치고 검증한 뒤 `~/.claude/skills/`에 반영합니다. 설치본만 따로 고치지 않습니다.
- Codex 스킬(`codex_*` 원본)은 Claude가 직접 고치지 않고 상호 검토로 제안합니다.
- 설치본과 원본이 같은지는 파일 해시로 확인합니다. 현재 16개 스킬의 해시 일치 여부는 미확인입니다.
- 스킬이 사라졌으면 `~/.claude/skills/.trash/`를 확인합니다. 휴지통 항목은 기본 30일 뒤 정리됩니다.
- `claude plugin validate ~/.claude/skills`로 frontmatter 해석 오류를 찾을 수 있습니다(v2.1.233 이상).
- 스킬을 추가·삭제하면 이 문서의 개수와 표를 함께 고칩니다.

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- [_reference/claude_code_official_notes.md](../../_reference/claude_code_official_notes.md) — 버전·스킬 검증 근거 노트
- [쓸 만한 스킬 고르기](claude_skills_selection_guide.md) — 상황별 선택과 주의할 스킬
- [Codex 스킬 목록](../codex/codex_skills_catalog.md) — 같은 형식의 Codex 쪽 목록
- [게임 제작 agent skill 개요](../game_skills/game_dev_agent_skills_overview.md) — 게임 엔진·에셋용 제3자 skill과 MCP 조사
- Skills: [code.claude.com/docs/en/skills](https://code.claude.com/docs/en/skills) — ★★★☆☆ (확인일 2026-12-08)
- Commands: [code.claude.com/docs/en/commands](https://code.claude.com/docs/en/commands) — ★★★☆☆ (확인일 2026-12-08)
- 공식 스킬 저장소: [anthropics/skills](https://github.com/anthropics/skills) — ★★★☆☆ (확인일 2026-12-08)
- 공식 plugin 마켓: [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) — ★★★☆☆ (확인일 2026-12-08)

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-10-15

**마지막 업데이트**: 2026-12-08

© 2026 siasia86. Licensed under CC BY 4.0.
