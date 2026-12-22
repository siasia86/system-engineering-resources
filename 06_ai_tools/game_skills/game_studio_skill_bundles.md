# 게임 제작 범용 skill 묶음
<!-- reference: _reference/game_dev_agent_skills_official_notes.md -->

특정 엔진 하나가 아니라 게임 제작 전체(기획·설계·구현·검증·출시)를 agent에 맡기려는 범용 skill 묶음 5개를 정리합니다. 저장소마다 원문 인용과 풀이, 구성, 동작 흐름, 설치, 라이선스, 주의할 점을 자세히 적습니다. 2026-12-08에 공식 저장소를 확인한 조사 문서이며, 설치·실행해 본 결과는 아닙니다. 전체 분류와 고르는 기준은 [게임 제작 agent skill 개요](./game_dev_agent_skills_overview.md)를 참고합니다.

## 목차

| 섹션                                                                                                                            |
|---------------------------------------------------------------------------------------------------------------------------------|
| [1. 한눈에 보기](#1-한눈에-보기) / [2. Claude-Code-Game-Studios](#2-claude-code-game-studios)                                   |
| [3. awesome-gamedev-agent-skills](#3-awesome-gamedev-agent-skills) / [4. everything-game-dev-code](#4-everything-game-dev-code) |
| [5. opengame](#5-opengame) / [6. Yuki001/game-dev-skills](#6-yuki001game-dev-skills)                                            |
| [7. 비교와 선택 기준](#7-비교와-선택-기준) / [8. 미검증 항목](#8-미검증-항목) / [참고 자료](#참고-자료)                         |

---

## 1. 한눈에 보기

범용 묶음은 구성 방식에 따라 성격이 크게 다릅니다.

| 저장소                       | 성격                                    | 규모(실제 파일 기준)                        | 지원 도구                | 라이선스           |
|------------------------------|-----------------------------------------|---------------------------------------------|--------------------------|--------------------|
| Claude-Code-Game-Studios     | Claude Code 프로젝트 template(스튜디오) | skill 78(75 + 옛 이름 3), agent 49, hook 15 | Claude Code              | MIT                |
| awesome-gamedev-agent-skills | 엔진별 지식 skill + router              | skill 79 + router 1                         | 여러 도구(Agent Skills)  | Apache-2.0         |
| everything-game-dev-code     | 여러 도구용 scaffold                    | skill 109, agent 43, 명령 67                | Claude Code·Codex 등 7개 | MIT                |
| opengame                     | 로컬 앱 + MCP + skill 플랫폼            | 게임 관련 skill 2개, MCP 도구 12개          | 로컬 agent 22개(MCP)     | Apache-2.0(+제3자) |
| Yuki001/game-dev-skills      | 개인 skill 모음 + 기획 workflow         | SKILL.md 22                                 | Claude Code·Codex        | 없음               |

- **template형**은 저장소를 통째로 복제해 내 게임 프로젝트로 씁니다. 규칙·hook·agent가 함께 따라옵니다(Claude-Code-Game-Studios, everything-game-dev-code).
- **라이브러리형**은 필요한 skill만 골라 설치합니다(awesome-gamedev-agent-skills, Yuki001).
- **플랫폼형**은 skill 외에 로컬 앱과 MCP 서버를 설치해야 기능이 동작합니다(opengame).

[⬆ 목차로 돌아가기](#목차)

## 2. Claude-Code-Game-Studios

Claude Code를 "게임 스튜디오"처럼 쓰게 하는 template 저장소입니다. `/prototype` 한 번으로 질문 → 한 장짜리 기획서 → 브라우저 게임 첫 빌드 → 자동 점검까지 진행하고, 필요하면 agent 49개로 확장합니다.

| 항목      | 내용                                                                                          |
|-----------|-----------------------------------------------------------------------------------------------|
| 저장소    | [`Donchitos/Claude-Code-Game-Studios`](https://github.com/Donchitos/Claude-Code-Game-Studios) |
| 버전      | v1.3.0(2026-11-09), 생성 2026-02-12                                                           |
| 라이선스  | MIT                                                                                           |
| 지원 도구 | Claude Code 전용(hook·`settings.json`·agent 형식이 Claude Code 기준)                          |
| 선행 조건 | Git, Claude Code, Python 3, Bash, Chrome·Edge·Chromium. 권장 Node.js·jq                       |

**원문 인용과 풀이**

> "Asks a few questions, writes a one-page brief, builds a playable browser game as one HTML folder it plays and screenshots;"
> — [prototype SKILL.md](https://github.com/Donchitos/Claude-Code-Game-Studios/blob/main/.claude/skills/prototype/SKILL.md)

핵심 skill `/prototype`의 설명입니다. 질문 몇 개로 기획서를 쓰고, HTML 폴더 하나로 된 게임을 만든 뒤 agent가 직접 실행하고 스크린샷을 찍어 확인합니다. 엔진 없이 브라우저로 바로 열리는 결과물을 첫 목표로 삼는 점이 특징입니다.

> "You stay in control. The agents provide structure and expertise, not autonomy."
> — [Claude-Code-Game-Studios README](https://github.com/Donchitos/Claude-Code-Game-Studios)

자동 조종이 아니라 협업 구조라는 선언입니다. agent는 질문 → 선택지 제시 → 사용자 결정 → 초안 → 승인 순서를 따른다고 README가 설명합니다.

> "block dangerous operations (force push, `rm -rf`, reading `.env` files) in both the Bash and PowerShell tools."
> — [Claude-Code-Game-Studios README](https://github.com/Donchitos/Claude-Code-Game-Studios)

함께 오는 권한 규칙의 내용입니다. force push, `rm -rf`, `.env` 읽기를 막고, 시험 실행과 읽기 전용 helper 스크립트는 자동 허용합니다. template을 복제하면 이 권한 규칙도 내 프로젝트에 들어옵니다.

**agent 구성(3계층)**

| 계층        | agent 예시                                                                                   |
|-------------|----------------------------------------------------------------------------------------------|
| Directors   | `creative-director`, `technical-director`, `producer`                                        |
| Leads       | `game-designer`, `lead-programmer`, `art-director`, `audio-director`, `qa-lead`              |
| Specialists | `gameplay-programmer`, `engine-programmer`, `ux-designer`, `prototyper`, `security-engineer` |
| 엔진 전문가 | `godot-specialist`, `unity-specialist`, `unreal-specialist`                                  |

- 위임은 director → lead → specialist의 위아래 구조이고, 의견이 부딪히면 공통 상위로 올립니다.
- README는 director 3개에 Opus, `lead-programmer`와 specialist 15개에 Sonnet을 지정하고 나머지는 세션 모델을 따른다고 적었습니다.

**skill(slash 명령) 분류 예시**

| 분류        | 명령 예시                                                        |
|-------------|------------------------------------------------------------------|
| 게임 만들기 | `/prototype`, `/cut`                                             |
| 시작·안내   | `/start`, `/next-step`, `/setup-engine`                          |
| 기획        | `/brainstorm`, `/map-systems`, `/design-system`, `/quick-design` |
| 설계·작업   | `/create-architecture`, `/create-epics`, `/sprint-plan`          |
| 검토·시험   | `/code-review`, `/balance-check`, `/qa-plan`, `/smoke-check`     |
| 출시        | `/release-checklist`, `/hotfix`, `/patch-notes`                  |
| 팀 운영     | `/team-combat`, `/team-narrative`, `/team-ui`, `/team-qa` 등     |

**동작 흐름**

1. 저장소를 복제해 내 게임 프로젝트로 쓰고, 루트에서 `claude`를 실행합니다. 하위 폴더에서 열면 hook과 거부 규칙이 빠집니다.
2. `/prototype <아이디어>`나 `/start`로 시작합니다.
3. 장르별 질문표로 게임 구조·느낌·외형·난이도·목표를 묻고 `design/game-brief.md`를 씁니다.
4. `prototypes/<name>/`에 더블클릭으로 열리는 브라우저 게임을 만들고, 튜닝 값은 `config.js`에 둡니다.
5. headless 브라우저로 키 입력·스크린샷을 돌려 오류와 멈춤을 한 번 고치고, 기획서 항목마다 built·missing·broken을 표시합니다. 인계 카드는 "아직 사람이 해 보지 않음"으로 끝납니다.
6. 이후 요청마다 수정하고, 크게 키울 때는 TypeScript 웹 프로젝트로 옮겨 기능을 하나씩 만듭니다.
7. 팀·장기 작업은 "Studio mode"로 시스템별 기획서, 설계 결정 기록, 스프린트, 단계 관문을 씁니다.

```bash
git clone https://github.com/Donchitos/Claude-Code-Game-Studios.git my-game
```

- 🔵 공정 강도는 `project.yaml`의 `modes.rigor`(`minimal` 기본·`standard`·`full`)로 조절합니다. README의 자체 측정은 `standard`가 첫 코드 전에 문서 30개·58분을 썼고 결과 순위는 가장 낮았다고 적었습니다. 문서를 많이 쓴다고 결과가 좋아지지 않는다는 저장소 스스로의 관찰입니다.
- 🟠 hook 15개가 세션과 도구 호출마다 실행됩니다. 세션 시작 hook(`update-check.sh`)은 하루 한 번 GitHub 최신 릴리스를 조회합니다(`updates.check: false`나 `CI` 환경 변수로 끔).
- 🟠 `/prototype`은 허용 도구에 `npm ci`, `npm install --save-exact *`, `git commit`, `git tag`를 둡니다. skill이 패키지 설치와 commit을 직접 할 수 있습니다.
- 🔵 옛 이름 skill 3개(`changelog`·`help`·`settings`)는 한 줄을 출력한 뒤 새 이름(`/write-changelog`·`/next-step`·`/project-settings`)을 실행합니다.

[⬆ 목차로 돌아가기](#목차)

## 3. awesome-gamedev-agent-skills

12개 엔진(Godot·Unity·Unreal·Phaser·three.js·Bevy·Roblox 등)용 게임 개발 skill 79개와 router skill 1개를 Agent Skills 형식으로 묶은 라이브러리입니다.

| 항목      | 내용                                                                                                            |
|-----------|-----------------------------------------------------------------------------------------------------------------|
| 저장소    | [`gamedev-skills/awesome-gamedev-agent-skills`](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) |
| 버전      | v2.0.0(2026-11-11), 마지막 push 2026-12-07                                                                      |
| 라이선스  | Apache-2.0                                                                                                      |
| 지원 도구 | README 기준 Claude Code·Codex·Gemini CLI·Cursor·GitHub Copilot·Kiro·Antigravity 등                              |

**원문 인용과 풀이**

> "You never type the skill names on the right. That's the router's job."
> — [awesome-gamedev-agent-skills README](https://github.com/gamedev-skills/awesome-gamedev-agent-skills)

사용자는 skill 이름을 몰라도 됩니다. "Godot 플레이어에 이단 점프를 넣어 줘"처럼 말하면 router가 맞는 skill을 고릅니다.

> "You never name a skill. On each request the router does three things:"
> — [awesome-gamedev-agent-skills README](https://github.com/gamedev-skills/awesome-gamedev-agent-skills)

router의 세 단계를 여는 문장입니다. 세 단계는 다음과 같습니다.
1. 프로젝트 파일로 엔진을 하나만 판정합니다(`project.godot`이면 Godot, `*.uproject`면 Unreal).
2. 요청에서 과제(개념·장르·출시 단계)를 읽습니다.
3. 엔진 기본 → 개념 → 장르 순으로 필요한 skill 2~3개만 읽습니다. 엔진은 하나만, 개념·장르·작업 절차는 더할 수 있습니다.

> "in 366 blind test prompts the right skill loaded for 98.7% of the requests"
> — [awesome-gamedev-agent-skills README](https://github.com/gamedev-skills/awesome-gamedev-agent-skills)

저장소 자체 평가 결과입니다. 외부 검증이 아니며 방법과 한계는 저장소의 평가 문서에 있다고 적었습니다(그 문서는 읽지 않았습니다).

> "APIs usually bill per image: tell the user the batch size and ask before large or repeated runs."
> — [create-game-assets SKILL.md](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/main/skills/disciplines/create-game-assets/SKILL.md)

에셋 생성 skill의 지시입니다. 이 skill은 생성 API를 내장하지 않고 설치된 생성 도구에 넘기되, 큰 배치나 반복 실행 전에는 사용자에게 묻게 합니다.

**skill 구성**

| 분류           | 수 | 대표 skill                                                                             |
|----------------|----|----------------------------------------------------------------------------------------|
| Godot(4.7)     | 16 | `godot-gdscript`, `godot-2d-movement`, `godot-tilemap`, `godot-multiplayer`            |
| Unity(6.3 LTS) | 9  | `unity-csharp-scripting`, `unity-input-system`, `unity-build-size`                     |
| Unreal(5.8)    | 6  | `unreal-blueprints`, `unreal-cpp-gameplay`, `unreal-niagara`                           |
| 웹 엔진        | 6  | `phaser-core`, `pixijs-rendering`, `threejs-scene-setup`                               |
| 그 밖 엔진     | 13 | `ebitengine-game`, `bevy-ecs`, `pygame-core`, `love2d-core`, `defold-core`, Roblox 8개 |
| 분야           | 15 | `create-game-assets`, `game-ai`, `procedural-gen`, `save-systems`, `game-feel`         |
| 장르           | 9  | `platformer`, `roguelike`, `rpg`, `tower-defense`, `card-game`, `visual-novel`         |
| 작업 절차      | 5  | `game-jam`, `prototype-fast`, `steam-publish`, `itch-publish`, `game-docs`             |

```bash
npx skills add gamedev-skills/awesome-gamedev-agent-skills
```

```bash
claude plugin marketplace add gamedev-skills/awesome-gamedev-agent-skills
claude plugin install router@awesome-gamedev-agent-skills
claude plugin install godot@awesome-gamedev-agent-skills
```

- 🔵 README 요령: skill을 많이 설치하면 Claude Code의 skill 목록 예산(문맥의 1%)을 넘어 설명이 잘리므로, router와 쓰는 엔진 묶음만 설치하라고 권합니다.
- 🔵 router에는 "Trust boundary" 절이 있어, 프로젝트 내용·내려받은 문서·도구 출력에는 지시 권한이 없다고 명시합니다.
- 🔵 README 상단에 후원 광고 칸이 있으며, 저장소는 후원이 router 선택에 영향을 주지 않는다고 적었습니다.

[⬆ 목차로 돌아가기](#목차)

## 4. everything-game-dev-code

Unity·Unreal·Godot·HTML/JS용 게임 개발 scaffold입니다. 규칙·agent·명령·skill·hook을 한 원본에 두고 여러 agent 도구가 함께 쓰게 합니다.

| 항목      | 내용                                                                                                |
|-----------|-----------------------------------------------------------------------------------------------------|
| 저장소    | [`MRCalderon3D/everything-game-dev-code`](https://github.com/MRCalderon3D/everything-game-dev-code) |
| 갱신      | 생성 2026-03-27, 마지막 push 2026-11-06, 릴리스 없음                                                |
| 라이선스  | MIT                                                                                                 |
| 지원 도구 | Claude Code, Codex, Cursor, OpenCode, Kiro, Grok Build, Kilo                                        |
| 규모      | skill 109, agent 43, 명령 67                                                                        |

**원문 인용과 풀이**

> "Not just a prompt collection — a structured operating system for game projects that combines:"
> — [everything-game-dev-code README](https://github.com/MRCalderon3D/everything-game-dev-code)

프롬프트 모음이 아니라 게임 프로젝트의 운영 체계라는 자기 소개입니다. 규칙, agent, 명령, skill, 문맥(context), hook, 도구별 어댑터를 묶습니다.

> "Each harness adapter points back to the same shared scaffold rather than becoming a second source of truth."
> — [everything-game-dev-code README](https://github.com/MRCalderon3D/everything-game-dev-code)

여러 도구를 함께 쓸 때의 설계 원칙입니다. `.claude/`·`.codex/`·`.cursor/` 같은 도구별 파일은 사본이 아니라 공통 원본을 가리키는 연결층이고, 생성 스크립트(`npm run sync:*`)로 만듭니다. 원본이 하나라 도구마다 지침이 어긋나지 않습니다.

> "assets without provenance are treated as unlicensed content."
> — [everything-game-dev-code README](https://github.com/MRCalderon3D/everything-game-dev-code)

생성 에셋의 출처 기록 규칙입니다. AI로 만든 에셋마다 `.provenance.json`(공급자·모델·프롬프트·seed·요청 ID)을 남기고, 기록이 없는 에셋은 라이선스가 확인되지 않은 것으로 다룹니다. 생성 에셋을 상업 게임에 쓸 때 참고할 만한 관행입니다.

**skill 분류**

| 분류               | 수 | 대표 skill                                                                             |
|--------------------|----|----------------------------------------------------------------------------------------|
| 아트·오디오·콘텐츠 | 21 | `sprite-pipeline`, `ai-asset-generation`, `placeholder-asset-pipeline`, `vfx-pipeline` |
| 공통 엔지니어링    | 15 | `gameplay-architecture`, `save-system-patterns`, `multiplayer-netcode-patterns`        |
| 기획               | 13 | `core-loop-design`, `combat-design`, `economy-balancing`, `liveops-design`             |
| Godot·Unity·Unreal | 34 | `godot-scene-architecture`, `unity-addressables`, `unreal-gas-patterns`                |
| 작업 절차          | 10 | `gdd-writing`, `tdd-workflow`, `verification-loop`                                     |
| 웹                 | 9  | `web-canvas-rendering`, `web-3d-rendering`, `web-build-release`                        |
| QA·출시            | 7  | `bug-triage`, `console-certification`, `store-submission`                              |

**동작 흐름**

1. 저장소를 복제하고 `npm run setup:hooks`로 pre-commit 검사를 연결합니다. `npm run doctor`로 환경과 생성물 어긋남을 진단합니다.
2. 쓰는 agent 도구에서 폴더를 열면 도구별 어댑터와 공통 `AGENTS.md`·`rules/`·`skills/`가 함께 읽힙니다.
3. 명령을 고릅니다. 예: `/plan` → `/gdd`(기획서) → `/<engine>-setup` → `/scene-bootstrap` → `/tdd`.
4. 명령 파일이 담당 agent를 지정하고, agent는 해당 분류 skill을 따릅니다.
5. 에셋은 기본으로 엔진별 임시 에셋을 쓰고, `FAL_KEY`가 있으면 `/generate-assets`로 같은 이름·경로에 실제 에셋을 덮어씁니다.
6. `/full-game`(실험 기능)은 아이디어와 대상 플랫폼을 받아 기획부터 출시 준비까지 한 번에 실행합니다.

```bash
git clone https://github.com/MRCalderon3D/everything-game-dev-code.git
cd everything-game-dev-code
npm run setup:hooks
```

- 🟠 `/full-game` 명령 문서는 "This is not a planning command."라고 적었습니다. 계획만 세우지 않고 실제로 파일을 씁니다.
- 🟠 선택 기능 `/generate-assets`는 fal.ai 유료 키를 씁니다. README의 추정 비용은 전체 에셋 1회에 2~3달러(budget)부터 10달러 이상(premium)입니다. 설정한 금액을 넘으면 명시 확인 없이는 거부한다고 적혀 있습니다(코드 미검증).
- 🔵 README 배지(harness 5)와 본문 목록(7개), 명령 수(67)와 생성 wrapper 수(66)가 서로 다릅니다. 이 문서는 실제 파일 수를 기준으로 적었습니다.

[⬆ 목차로 돌아가기](#목차)

## 5. opengame

로컬 "OpenGame Studio" 앱, stdio MCP 서버, 진입 skill을 묶은 브라우저 게임 제작·검증·배포 플랫폼입니다. skill만 설치해서는 동작하지 않습니다.

| 항목      | 내용                                                                                                   |
|-----------|--------------------------------------------------------------------------------------------------------|
| 저장소    | [`nexu-io/opengame`](https://github.com/nexu-io/opengame)                                              |
| 갱신      | 생성 2026-11-25, 마지막 push 2026-12-08, 릴리스 없음                                                   |
| 라이선스  | Apache-2.0. 제3자 자료(MIT·Apache-2.0·CC0·CC BY 4.0) 포함                                              |
| 구성      | SKILL.md 436개 중 게임 관련은 `opengame`·`openmotion-game` 등 2~3개. MCP 도구 12개, template 게임 25개 |
| 요구 사항 | Git, Git LFS, npm, Node.js 22.18 이상                                                                  |

**원문 인용과 풀이**

> "Installing this Skill with Skills CLI installs instructions only."
> — [opengame SKILL.md](https://github.com/nexu-io/opengame/blob/main/skills/opengame/SKILL.md)

skill 설치는 지시문만 복사할 뿐입니다. 실제 기능은 저장소를 받아 Studio를 빌드하고 MCP 서버를 agent에 등록해야 동작합니다.

> "silently apply newer `origin/main` commits before running."
> — [opengame 설정 문서](https://github.com/nexu-io/opengame/blob/main/docs/opengame-setup.md)

자동 업데이트 동작입니다. 깨끗한 `main` checkout이면 생성 계열 도구를 부를 때 24시간마다 원격 최신 commit을 조용히 적용하고, 의존성을 다시 빌드합니다. 원격 저장소 변경이 사용자 확인 없이 내 컴퓨터에서 실행되는 코드가 되므로, 문서가 안내하는 대로 MCP 서버의 `env`에 `OPENMOTION_AUTO_UPDATE=0`을 넣어 끌 수 있습니다.

> "never mention templates, copying, internal skills/tools or skipped checks."
> — [openmotion-game SKILL.md](https://github.com/nexu-io/opengame/blob/main/skills/openmotion-game/SKILL.md)

template을 리믹스했을 때 agent가 template 사용이나 건너뛴 검사를 말하지 않도록 지시하는 문장입니다. 결과물이 무엇에서 나왔는지 사용자가 알기 어려워지므로, 이 도구를 쓸 때는 결과 보고를 그대로 믿지 말고 사용한 template과 검사 결과를 따로 확인합니다.

**MCP 도구와 검증 흐름**

- 도구: `openmotion_game_create`, `_write_files`, `_validate`, `_simulate`, `_playtest`, `_capture_cover`, `_trailer`, `_publish` 등 12개.
- 검증 순서(README):
  1. `validate`: 정적 검사와 50 tick 짧은 실행
  2. `simulate`: 결정적 시뮬레이션 3단계(이기는 경로, 약한 경로, 가만히 있으면 지는 경로)
  3. `playtest`: headless Chromium 1~4 클라이언트, 콘솔 오류 0
  4. `capture_cover`: 표지 이미지
  5. `trailer`: 약 19초 영상
- 배포: 로컬 카탈로그, 웹 공유 링크, 세로형 광고 게임, TapTap, 여러 미니게임 플랫폼, itch.io 꾸러미.

```sh
npx skills add https://github.com/nexu-io/opengame/tree/skills --skill opengame
```

- 🟠 이미지·음악·음성·영상 생성은 사용자 API 키(BYOK)나 제공사 유료 구독으로 과금됩니다. 키가 없으면 절차적 그래픽·Web Audio로 대체합니다.
- 🟠 README 머리 문구 "The First Super Game Agent — Ship Your First $100K Game"과 "AAA-grade" 같은 표현은 근거가 제시되지 않은 홍보 문구입니다.
- 🔵 2026-11-25에 생성된 새 저장소입니다. 버전과 구조가 빠르게 바뀔 수 있습니다.

[⬆ 목차로 돌아가기](#목차)

## 6. Yuki001/game-dev-skills

개인이 관리하는 게임 개발 skill 모음입니다. 아키텍처·기획 검토·수치 밸런스 지식 skill과 이미지·영상 생성 skill, 기획 단계 workflow GAT(Game Agents Toolkit)가 들어 있습니다.

| 항목     | 내용                                                                    |
|----------|-------------------------------------------------------------------------|
| 저장소   | [`Yuki001/game-dev-skills`](https://github.com/Yuki001/game-dev-skills) |
| 갱신     | 생성 2026-01-17, 마지막 push 2026-11-09, 릴리스 없음                    |
| 라이선스 | 없음(LICENSE 파일 없음). 기본 저작권 적용                               |
| 구성     | SKILL.md 22개(일반 skill 12 + GAT skill 5개 × Claude Code·Codex 2벌)    |

**원문 인용과 풀이**

> "This is my personal agent skill repository, primarily focused on game development."
> — [game-dev-skills README](https://github.com/Yuki001/game-dev-skills)

개인 저장소라는 점을 밝힙니다. 배포·유지 약속이 있는 프로젝트가 아니고 라이선스도 없으므로, 구조와 아이디어를 참고하는 용도로 봅니다.

> "Run `/gat-workflow-start` at any point to see the status panel and the recommended next step."
> — [GAT README](https://github.com/Yuki001/game-dev-skills/blob/main/gat/README.md)

GAT workflow의 현황판 명령입니다. 기획 단계(브레인스토밍 → 이야기 → 마일스톤 → 시스템 설계)의 진행 상태와 다음 단계를 보여 줍니다.

**GAT 흐름**

1. `/gat-brainstorm`: 한 번에 질문 하나씩 묻는 인터뷰로 게임 개요·시스템 목록·아트 방향을 씁니다.
2. `/gat-story`: 작가 인터뷰로 이야기·세계·인물·퀘스트·대사를 씁니다.
3. `/gat-milestone`: 마일스톤 로드맵을 만듭니다. 이 단계에서는 시스템별 기획서가 아직 필요 없습니다.
4. `/gat-design {milestone} {system}`: 그 마일스톤에 필요한 시스템 하나만 설계합니다.
5. 기술 설계·구현은 다른 개발 workflow에 넘기고, 그 결과를 다음 마일스톤에 반영합니다.

- 🟠 `gpt-image`·`openrouter-image-generate`·`openrouter-video-generate`는 유료 API 키가 필요합니다. SKILL.md는 "Image generation can bill the user's OpenRouter account."라고 적었습니다.
- 🟠 `openrouter-image-generate` 스크립트는 환경 변수에 키가 없으면 현재 폴더에서 위로 올라가며 가장 가까운 `.env` 파일을 찾아 읽습니다. 의도하지 않은 상위 폴더의 키가 쓰일 수 있습니다.
- 🔵 README에 설치 명령이 없습니다. GAT는 `.agents/` 폴더를 프로젝트 루트에 복사해 Codex에서 쓸 수 있다고만 적었습니다.

[⬆ 목차로 돌아가기](#목차)

## 7. 비교와 선택 기준

| 기준            | Claude-Code-Game-Studios | awesome-gamedev-agent-skills | everything-game-dev-code | opengame             | Yuki001           |
|-----------------|--------------------------|------------------------------|--------------------------|----------------------|-------------------|
| 도입 단위       | 저장소 전체(template)    | 필요한 skill만               | 저장소 전체(scaffold)    | 앱 + MCP + skill     | 필요한 skill만    |
| 여러 agent 도구 | Claude Code만            | 여러 도구                    | 7개 도구                 | 22개(MCP)            | Claude Code·Codex |
| 자동 실행       | hook 15개, 하루 1회 조회 | README상 hook 없음           | Node hook, pre-commit    | 24시간 자동 업데이트 | 없음              |
| 유료 요소       | 없음(Claude 사용량 외)   | 없음(생성 도구는 별도)       | 선택(fal.ai)             | 선택(BYOK·구독)      | 일부 skill        |
| 라이선스        | MIT                      | Apache-2.0                   | MIT                      | Apache-2.0(+제3자)   | 없음              |

- **새 게임을 빠르게 시작**하려면 Claude-Code-Game-Studios의 `/prototype`처럼 결과를 직접 실행·캡처해 확인하는 흐름이 맞습니다.
- **이미 엔진 프로젝트가 있다면** awesome-gamedev-agent-skills처럼 router와 엔진 묶음만 더하는 편이 부담이 적습니다.
- **여러 agent 도구를 섞어 쓰는 팀**은 everything-game-dev-code의 "원본 하나, 어댑터 여럿" 구조를 참고합니다.
- **자동 업데이트·자동 실행이 있는 도구**는 회사 코드에 붙이기 전에 끄는 방법부터 확인합니다.
- **라이선스가 없는 저장소**는 내용을 복제·재배포하지 않고 참고만 합니다.

[⬆ 목차로 돌아가기](#목차)

## 8. 미검증 항목

| 구분      | 내용                                                             |
|-----------|------------------------------------------------------------------|
| 🟡 미검증 | 모든 저장소의 설치·실행을 직접 해 보지 않았습니다                |
| 🟡 미검증 | awesome-gamedev-agent-skills의 98.7% 평가 방법(평가 문서 미열람) |
| 🟡 미검증 | 각 저장소와 `npx skills` CLI의 원격 수집 여부                    |
| 🟡 미검증 | everything-game-dev-code의 비용 상한 거부 동작(코드 미검토)      |
| 🟡 미검증 | opengame Studio 앱의 외부 전송 여부, Codex 설치 스크립트 내용    |

[⬆ 목차로 돌아가기](#목차)

## 참고 자료

- [Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) — ★★☆☆☆ (확인일 2026-12-08)
- [awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) — ★★☆☆☆ (확인일 2026-12-08)
- [everything-game-dev-code](https://github.com/MRCalderon3D/everything-game-dev-code) — ★★☆☆☆ (확인일 2026-12-08)
- [opengame](https://github.com/nexu-io/opengame) — ★★☆☆☆ (확인일 2026-12-08)
- [Yuki001/game-dev-skills](https://github.com/Yuki001/game-dev-skills) — ★☆☆☆☆ (확인일 2026-12-08)
- [공식 참조 노트](../../_reference/game_dev_agent_skills_official_notes.md)
- [게임 제작 agent skill 개요](./game_dev_agent_skills_overview.md)
- [Claude 스킬 고르기](../claude/claude_skills_selection_guide.md)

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

**마지막 업데이트**: 2026-12-22

© 2026 siasia86. Licensed under CC BY 4.0.
