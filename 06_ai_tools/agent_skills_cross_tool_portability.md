# 같은 skill을 Claude Code·Codex·Gemini CLI에서 함께 쓰기
<!-- reference: _reference/agent_skills_spec_official_notes.md -->

세 도구 모두 [Agent Skills](https://agentskills.io) 공개 규격의 `SKILL.md` 폴더를 읽습니다. 그래도 **찾는 경로와 인식하는 frontmatter 필드가 서로 다릅니다.** 이 문서는 skill 하나를 세 도구에서 고치지 않고 함께 쓰려면 어디에 두고 무엇을 지켜야 하는지 정리합니다. 규격 자체(필드 제한, 단계적 로딩)는 [Agent Skills 규격 노트](../_reference/agent_skills_spec_official_notes.md), 도구별 설치·호출은 [Claude Code 확장 가이드](claude/claude_code_extensions_guide.md#4-skills), [Codex Skills 설정 가이드](codex/codex_skills_setup_guide.md), [Gemini CLI 가이드](gemini/gemini_cli_linux_guide.md)를 봅니다.

공식 문서는 2026-12-14에 확인했습니다. 아래 배치 방법은 문서 대조로 정리했으며, 세 도구에서 실제로 실행해 보지는 않았습니다.

## 목차

| 섹션                                                                                                                         |
|------------------------------------------------------------------------------------------------------------------------------|
| [1. 요약](#1-요약) / [2. 도구별 skill 위치](#2-도구별-skill-위치) / [3. frontmatter 호환 범위](#3-frontmatter-호환-범위)     |
| [4. 공통 배치 방법](#4-공통-배치-방법) / [5. 본문 작성 주의](#5-본문-작성-주의) / [6. MCP로 skill 배포](#6-mcp로-skill-배포) |
| [7. 점검 체크리스트](#7-점검-체크리스트) / [8. 미확인](#8-미확인)                                                            |

---

## 1. 요약

| 질문                                  | 답                                                                                                                  |
|---------------------------------------|---------------------------------------------------------------------------------------------------------------------|
| 같은 `SKILL.md`를 그대로 쓸 수 있는가 | 규격 공통 필드만 쓰고 본문에 도구 전용 기능을 넣지 않으면 가능                                                      |
| 같은 경로 하나로 세 도구가 다 읽는가  | 아니오. Codex·Gemini CLI는 `.agents/skills/`를 읽고, Claude Code는 `.claude/skills/`만 읽음                         |
| 해결 방법                             | 원본을 `.agents/skills/`에 두고 `.claude/skills/<이름>`을 심볼릭 링크로 연결(Claude Code·Codex 모두 링크를 따라감)  |
| 도구 전용 설정은                      | Claude Code 전용 필드, Codex의 `agents/openai.yaml`은 해당 도구에서만 의미가 있음                                   |
| MCP로 한 번에 배포할 수 있는가        | MCP 공식 Skills 확장(SEP-2640)은 Final이지만, 2026-12-09 클라이언트 지원 표에서 Claude Code·Cursor는 지원 표기 없음 |

[⬆ 목차로 돌아가기](#목차)

---

## 2. 도구별 skill 위치

| 범위         | Claude Code                                    | Codex                                                       | Gemini CLI                                          |
|--------------|------------------------------------------------|-------------------------------------------------------------|-----------------------------------------------------|
| 개인(사용자) | `~/.claude/skills/<이름>/SKILL.md`             | `~/.agents/skills/<이름>/SKILL.md`                          | `~/.gemini/skills/` 또는 별칭 `~/.agents/skills/`   |
| 저장소       | `.claude/skills/<이름>/SKILL.md`               | 현재 디렉터리부터 저장소 루트까지의 `.agents/skills/`       | `.gemini/skills/` 또는 별칭 `.agents/skills/`       |
| 하위 폴더    | `<하위>/.claude/skills/`(그 폴더 작업 때)      | 실행한 폴더부터 위로 탐색하므로 하위 폴더에서 실행하면 포함 | 문서에 별도 설명 없음                               |
| 조직·관리자  | 관리 설정 디렉터리의 `.claude/skills/`         | `/etc/codex/skills/`                                        | 문서에 설명 없음(기본 제공 skill은 따로 있음)       |
| 묶음 배포    | plugin `skills/`(`/plugin:skill`로 호출)       | plugin                                                      | extension에 포함, `gemini skills install <git URL>` |
| 심볼릭 링크  | skill 폴더 링크 허용, 같은 대상은 한 번만 읽음 | 링크를 따라가 대상 폴더를 읽음                              | 문서에 설명 없음(`/skills link`로 로컬 폴더 연결)   |

- **같은 이름이 겹칠 때:** Claude Code는 조직 > 개인 > 프로젝트 순으로 이깁니다. Gemini CLI는 기본 제공 < extension < 사용자 < 작업 공간 순으로 뒤가 이기고, 같은 단계 안에서는 `.agents/skills/`가 `.gemini/skills/`보다 앞섭니다. Codex는 같은 `name`을 자동으로 합치지 않습니다.
- **Gemini CLI의 `.agents/skills/` 별칭**은 공식 문서가 "다른 AI 도구와 호환되는 경로"라고 소개합니다. Codex와 Gemini CLI는 같은 폴더를 그대로 공유할 수 있습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 3. frontmatter 호환 범위

Agent Skills 규격의 필드는 `name`, `description`, `license`, `compatibility`, `metadata`, `allowed-tools` 여섯 개입니다. 세 도구가 함께 쓰는 skill은 이 여섯 개 안에서 작성합니다.

| 필드                       | 규격       | Claude Code                                                                                | Codex                                       | Gemini CLI             |
|----------------------------|------------|--------------------------------------------------------------------------------------------|---------------------------------------------|------------------------|
| `name`                     | 필수       | 선택(없으면 폴더 이름)                                                                     | 필수                                        | 필수, 폴더 이름과 같게 |
| `description`              | 필수       | 권장, 자동 선택 근거                                                                       | 필수, 암묵적 선택 근거                      | 필수, 자동 선택 근거   |
| `license`, `compatibility` | 선택       | 받아들이지만 동작에 쓰지 않음                                                              | 문서에 설명 없음                            | 문서에 설명 없음       |
| `metadata`                 | 선택       | 받아들이지만 동작에 쓰지 않음                                                              | 문서에 설명 없음                            | 문서에 설명 없음       |
| `allowed-tools`            | 선택(실험) | 호출 뒤 묻지 않고 쓸 도구                                                                  | 해석 방식 미확인                            | 문서에 설명 없음       |
| 그 밖의 필드               | 규격 밖    | `disable-model-invocation`, `user-invocable`, `model`, `context`, `hooks`, `paths` 등 전용 | 규격 밖 필드 대신 `agents/openai.yaml` 사용 | 문서에 설명 없음       |

- **`name`은 항상 폴더 이름과 같게 씁니다.** Claude Code에서는 생략해도 되지만, 규격과 Gemini CLI는 폴더 이름과 맞추기를 요구합니다.
- **`description`은 항상 씁니다.** 세 도구 모두 이 값으로 skill을 고르므로, 무엇을 하고 언제 쓰는지와 쓰지 않을 경우를 함께 적습니다.
- **Claude Code 전용 필드는 다른 배포 경로에서 오류가 납니다.** Claude Code 공식 문서에 따르면 claude.ai 업로드, Skills API, `package_skill.py` 패키징은 규격 밖 필드가 있으면 무시하지 않고 "Unexpected key(s)" 오류로 멈춥니다.
- **Codex의 `agents/openai.yaml`**은 표시 이름, 기본 요청, 도구 의존성, 암묵적 선택 차단(`policy.allow_implicit_invocation: false`)을 정하는 Codex 전용 파일입니다. `SKILL.md`를 건드리지 않고 Codex 동작만 바꿀 때 씁니다.

[⬆ 목차로 돌아가기](#목차)

---

## 4. 공통 배치 방법

원본 한 벌을 `.agents/skills/`에 두면 Codex와 Gemini CLI가 바로 읽습니다. Claude Code용으로는 같은 폴더를 가리키는 심볼릭 링크만 둡니다.

```
<저장소>/
├── .agents/skills/
│   └── review-checklist/          <- 원본
│       ├── SKILL.md
│       ├── references/
│       └── agents/openai.yaml     <- Codex 전용(선택)
└── .claude/skills/
    └── review-checklist -> ../../.agents/skills/review-checklist
```

```bash
# 저장소 루트에서 실행
mkdir -p .agents/skills/review-checklist .claude/skills
# 이어서 .agents/skills/review-checklist/SKILL.md를 작성(frontmatter에 name: review-checklist와 description)
ln -s ../../.agents/skills/review-checklist .claude/skills/review-checklist

# 링크가 원본을 가리키는지 확인
ls -l .claude/skills/
test -f .claude/skills/review-checklist/SKILL.md && echo "link ok"
```

개인 범위도 같은 방식입니다. `~/.agents/skills/<이름>/`에 원본을 두고 `~/.claude/skills/<이름>`을 링크로 연결합니다.

```bash
mkdir -p ~/.agents/skills ~/.claude/skills
ln -s ~/.agents/skills/review-checklist ~/.claude/skills/review-checklist
```

| 방식                       | 장점                                   | 주의                                                                                        |
|----------------------------|----------------------------------------|---------------------------------------------------------------------------------------------|
| 심볼릭 링크(위 방법)       | 원본 한 벌, 고치면 세 도구에 함께 반영 | Windows에서는 Git 설정(`core.symlinks`)과 권한에 따라 링크가 일반 파일로 체크아웃될 수 있음 |
| 복사본 두 벌               | 링크를 못 쓰는 환경에서도 동작         | 한쪽만 고치기 쉬우므로 CI에서 두 폴더의 차이를 검사                                         |
| 설치 도구로 각 경로에 배포 | 여러 skill을 한 번에 관리              | 도구마다 설치 목적지가 다를 수 있어 실제 발견 결과를 각각 확인                              |

설치한 뒤에는 도구마다 실제로 발견되는지 확인합니다. Claude Code는 `/` 메뉴, Codex는 `/skills`, Gemini CLI는 `/skills list`에서 이름이 보이는지 봅니다. 파일이 있다는 사실만으로 발견을 판정하지 않습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 5. 본문 작성 주의

frontmatter가 맞아도 본문이 한 도구에 묶여 있으면 다른 도구에서 다르게 동작합니다.

| 항목               | 피할 것                                               | 대신 쓸 것                                                  |
|--------------------|-------------------------------------------------------|-------------------------------------------------------------|
| 명령 미리 실행     | Claude Code의 동적 문맥 주입(`` !`명령` `` 줄)        | "먼저 `git diff HEAD`를 실행해 결과를 확인한다" 같은 지시문 |
| 인자 치환          | Claude Code의 `$ARGUMENTS`, `$이름` 치환              | "사용자가 준 파일 경로를 대상으로 한다" 같은 서술           |
| 도구 이름          | `Bash`, `Read`, `Edit`처럼 특정 도구의 내부 도구 이름 | "쉘 명령으로", "파일을 읽어" 같은 동작 서술                 |
| 동봉 스크립트 경로 | 절대 경로, 특정 홈 디렉터리                           | skill 폴더 기준 상대 경로(`scripts/check.py`)               |
| 다른 skill 호출    | `/skill-name`, `$skill-name` 같은 도구별 호출 문법    | "`review-checklist` skill이 있으면 그 절차를 따른다"        |
| 실행 환경          | 특정 OS 쉘만 가정                                     | `compatibility`에 필요 환경을 적고 본문에서 OS별로 나눔     |

- 규격은 `SKILL.md`를 500줄 이하로 두고 긴 내용은 `references/`로 나누라고 권합니다. 세 도구 모두 처음에는 이름과 설명만 읽으므로 이 권장이 그대로 통합니다.
- 도구마다 꼭 다르게 해야 하는 부분은 본문에서 짧게 나눕니다(예: "Codex에서는 …, Claude Code에서는 …"). 다만 나누는 부분이 커지면 도구별 skill로 분리하는 편이 관리하기 쉽습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 6. MCP로 skill 배포

### 공식 Skills 확장 (SEP-2640)

MCP에는 서버가 skill을 내보내는 공식 확장 `io.modelcontextprotocol/skills`가 있습니다. SEP-2640은 Final 상태이고, 규격은 `modelcontextprotocol/ext-skills` 저장소에 있습니다. 서버는 기존 Resources 기능으로 `SKILL.md`와 동봉 파일을 제공하고, 클라이언트는 메타데이터로 목록을 보고 필요할 때 본문을 읽습니다. 공식 문서는 `resources/read`로 `SKILL.md`를 읽는 것만으로 skill이 켜지지 않고, 호스트가 자기 skill 적재 경로에서 내용 확인과 사용자 승인을 거쳐야 한다고 적습니다.

| 클라이언트 (공식 지원 표, 2026-12-09 확인)                       | Skills 확장 지원 |
|------------------------------------------------------------------|------------------|
| ChatGPT, MCP Inspector, fast-agent                               | Partial          |
| Claude Code, Claude Desktop, Claude(웹), Cursor, VS Code Copilot | 표기 없음        |
| Codex, Gemini CLI                                                | 표에 없음        |

공식 문서도 SDK와 호스트 지원은 아직 구현 중이라고 밝힙니다. 지금은 MCP 확장보다 4절의 파일 배치가 세 도구 모두에서 확실히 동작하는 방법입니다.

### 제3자 서비스 예: skillsovermcp.com

`SKILL.md` 폴더를 담은 공개 GitHub 저장소를 MCP 서버 URL로 바꿔 주는 서비스입니다(2026-12-09 확인, v0.4.2, MIT, 공식 MCP 프로젝트가 아님). 현재는 `SKILL.md` 하나를 MCP 도구 하나로 노출하며, 사이트는 나중에 resources 방식으로 옮겨 갈 계획이라고 적습니다.

```bash
# Claude Code (--scope project를 붙이면 저장소의 .mcp.json에 기록)
claude mcp add --transport http my-skills https://mcp.skillsovermcp.com/mcp/<owner>/<repo>

# Codex
codex mcp add my-skills --url https://mcp.skillsovermcp.com/mcp/<owner>/<repo>
```

Gemini CLI는 `settings.json`의 `mcpServers`에 `httpUrl`로 등록합니다.

```json
{ "mcpServers": { "my-skills": { "httpUrl": "https://mcp.skillsovermcp.com/mcp/<owner>/<repo>" } } }
```

| 확인 항목   | 내용                                                                                    |
|-------------|-----------------------------------------------------------------------------------------|
| 공개 범위   | 공개 저장소만 지원하므로 내부 절차·주소·자격증명이 담긴 skill은 올리지 않음             |
| 변경 반영   | 저장소에 push하면 바로 반영되므로, 검토 없이 바뀐 지시가 모든 사용자에게 퍼질 수 있음   |
| 공급망 위험 | skill은 에이전트가 따르는 지시문이므로 저장소 쓰기 권한과 변경 검토를 관리해야 함       |
| 서비스 의존 | 외부 서비스가 멈추면 skill도 함께 쓸 수 없음. 4절의 파일 배치를 기본으로 두고 보조로 씀 |

MCP 서버를 들이기 전 일반 점검은 [MCP 서버 도입 체크리스트](../07_ai_transformation/mcp_server_adoption_checklist.md), 프로토콜 구조는 [MCP 프로토콜 가이드](mcp_protocol_guide.md)를 봅니다.

[⬆ 목차로 돌아가기](#목차)

---

## 7. 점검 체크리스트

| 항목                                                                 | 확인 |
|----------------------------------------------------------------------|------|
| `name`이 폴더 이름과 같고, 소문자·숫자·하이픈만 씀                   | [ ]  |
| `description`에 하는 일, 쓸 때, 쓰지 않을 때를 적음                  | [ ]  |
| frontmatter가 규격 여섯 필드 안에 있음(전용 필드는 의도한 도구용만)  | [ ]  |
| 본문에 동적 문맥 주입, 인자 치환, 도구 내부 이름이 없음              | [ ]  |
| 동봉 파일을 skill 폴더 기준 상대 경로로 참조함                       | [ ]  |
| 원본은 `.agents/skills/`, Claude Code용은 링크 또는 동기화된 복사본  | [ ]  |
| 세 도구에서 각각 목록에 보이고, 대표 요청으로 실제 선택되는지 확인함 | [ ]  |
| 공개 배포(MCP 서비스 등)에 민감한 내용이 없음                        | [ ]  |

[⬆ 목차로 돌아가기](#목차)

---

## 8. 미확인

- Gemini CLI가 `license`, `compatibility`, `metadata`, `allowed-tools`와 규격 밖 필드를 어떻게 처리하는지(공식 문서는 `name`, `description`만 설명)
- Codex의 `allowed-tools` 해석 방식
- Gemini CLI가 심볼릭 링크로 된 skill 폴더를 따라가는지
- 4절 배치를 세 도구에서 실제로 실행한 결과(문서 대조만 함)
- MCP 클라이언트 지원 표는 자주 바뀌므로, 적용 전 다시 확인해야 함

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- Agent Skills: [Specification](https://agentskills.io/specification) — ★★★☆☆ (확인일 2026-12-08)
- Claude Code: [Extend Claude with skills](https://code.claude.com/docs/en/skills) — ★★★☆☆ (확인일 2026-12-14)
- OpenAI: [Build skills (Codex)](https://learn.chatgpt.com/docs/build-skills) — ★★★☆☆ (확인일 2026-12-14)
- Gemini CLI: [Agent Skills](https://github.com/google-gemini/gemini-cli/blob/main/docs/cli/skills.md), [Creating skills](https://github.com/google-gemini/gemini-cli/blob/main/docs/cli/creating-skills.md) — ★★★☆☆ (확인일 2026-12-21, 2026-12-21 기준 최신 릴리스 v0.74.1)
- MCP: [Skills extension](https://modelcontextprotocol.io/extensions/skills/overview), [Client support matrix](https://modelcontextprotocol.io/extensions/client-matrix), [ext-skills 저장소](https://github.com/modelcontextprotocol/ext-skills) — ★★★☆☆ (확인일 2026-12-09)
- skillsovermcp: [skillsovermcp.com](https://skillsovermcp.com/) — ★★☆☆☆ (확인일 2026-12-09, 제3자 서비스)
- [Agent Skills 규격 노트](../_reference/agent_skills_spec_official_notes.md), [Claude Code 공식 노트](../_reference/claude_code_official_notes.md), [Codex CLI 공식 노트](../_reference/codex_cli_official_notes.md)

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-12-14

**마지막 업데이트**: 2026-12-22

© 2026 siasia86. Licensed under CC BY 4.0.
