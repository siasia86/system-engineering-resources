# Godot 게임 제작 agent skill
<!-- reference: _reference/game_dev_agent_skills_official_notes.md -->

Godot 엔진으로 게임을 만들 때 Claude Code·Codex 같은 coding agent에 붙이는 skill, 무인 pipeline, MCP 서버를 정리합니다. 저장소마다 원문 인용과 동작 방식, 설치 방법, 라이선스, 주의할 점을 자세히 적습니다. 2026-12-08에 공식 저장소와 문서를 확인한 조사 문서이며, 설치·실행해 본 결과는 아닙니다. 전체 분류와 고르는 기준은 [게임 제작 agent skill 개요](./game_dev_agent_skills_overview.md)를 참고합니다.

## 목차

| 섹션                                                                                                    |
|---------------------------------------------------------------------------------------------------------|
| [1. 개요: 공식 도구와 네 가지 방식](#1-개요-공식-도구와-네-가지-방식) / [2. skill 묶음](#2-skill-묶음)  |
| [3. 무인 pipeline: GodotMaker](#3-무인-pipeline-godotmaker) / [4. MCP 서버](#4-mcp-서버)                |
| [5. 비교와 선택 기준](#5-비교와-선택-기준) / [6. 미검증 항목](#6-미검증-항목) / [참고 자료](#참고-자료) |

---

## 1. 개요: 공식 도구와 네 가지 방식

2026-12-08 기준으로 Godot 엔진이나 Godot Foundation이 직접 낸 agent skill·MCP 서버는 찾지 못했습니다. 이 문서의 도구는 모두 커뮤니티 저장소입니다.

- 🔵 [2차 자료] 웹 검색 결과에 나온 Godot Asset Library의 MCP 도구 항목과 PyPI의 Godot MCP 패키지는 스스로 Godot Foundation과 관계없다고 밝힙니다. 공식 입장 자료는 찾지 못했습니다.

Godot용 도구는 agent가 Godot을 다루는 방법에 따라 네 가지로 나뉩니다.

| 방식          | 어떻게 동작하나                                                                                  | 해당 저장소                                           |
|---------------|--------------------------------------------------------------------------------------------------|-------------------------------------------------------|
| skill + CLI   | skill이 지식을 주고, 동봉 스크립트가 `godot` 명령을 headless로 실행해 장면 생성·시험·캡처를 처리 | godogen, Game-Dev-Agentic-Skills, haxqer/godot-skill  |
| skill만       | 모범 사례와 작업 절차만 주고, 편집은 agent의 일반 파일 도구로 처리                               | GodotPrompter                                         |
| 무인 pipeline | 여러 역할 agent를 CLI가 오래 돌려 기획부터 시험까지 자동 반복                                    | GodotMaker                                            |
| MCP 서버      | 편집기 plugin과 서버를 이어 실행 중인 편집기·게임을 agent가 직접 조작                            | godot-mcp-pro, IvanMurzak/Godot-MCP, ee0pdt/Godot-MCP |

GodotPrompter README는 skill을 이렇게 정의합니다.

> "GodotPrompter is a plugin that provides **skills** — structured domain knowledge that AI agents load on demand."
> — [GodotPrompter README](https://github.com/jame581/GodotPrompter)

skill은 agent가 필요할 때 읽는 "구조화된 분야 지식"입니다. 편집기와 직접 통신하지 않으므로 포트·인증 문제는 없지만, 설명(description)이 매 세션 문맥에 올라가므로 문맥 비용이 듭니다. 반대로 MCP 서버는 편집기를 조작하는 대신 포트·인증·임의 코드 실행 문제가 따라옵니다. 두 방식을 함께 쓰는 저장소도 있습니다. 예를 들어 IvanMurzak/Godot-MCP는 질의 문법을 `godot-rql` skill로 함께 줍니다.

[⬆ 목차로 돌아가기](#목차)

## 2. skill 묶음

### 2.1 htdt/godogen

Claude Code·Codex·Antigravity용 skill 2개로 Godot(그리고 Bevy·Babylon.js·three.js·HTML) 게임과 영상을 만들게 하는 묶음입니다.

| 항목       | 내용                                                      |
|------------|-----------------------------------------------------------|
| 저장소     | [`htdt/godogen`](https://github.com/htdt/godogen)         |
| 라이선스   | MIT                                                       |
| 갱신       | 생성 2026-02-06, 마지막 push 2026-11-21, 릴리스 없음      |
| 구성       | `engine-guide`(엔진 안내), `asset-gen`(에셋 생성) 2개     |
| Godot 버전 | "Godot 4"(세부 최소 버전은 미확인). C#과 GDScript 중 선택 |

**원문 인용과 풀이**

> "Skills for Claude Code, Codex and Antigravity to build games, and anything else a game engine renders well: video presentations, trailers, interactive 3D."
> — [godogen README](https://github.com/htdt/godogen)

대상이 게임에 그치지 않습니다. 게임 엔진으로 잘 그릴 수 있는 영상 발표, 트레일러, 인터랙티브 3D까지 만들게 합니다.

> "The agent is already a capable developer. Godogen doesn't plan for it, check its work or decide when it's done."
> — [godogen README](https://github.com/htdt/godogen)

설계 철학을 밝히는 문장입니다. skill이 계획·검수·완료 판정을 강제하지 않고, agent가 스스로 못 하는 부분(엔진 함정, 화면 캡처 방법, 에셋 생성 도구)만 줍니다. README는 초기 버전에 있던 계획 분해, 하위 agent별 단계, 채점 같은 장치를 "As models got better, each of those became something the agent does better on its own."이라며 걷어냈다고 설명합니다. 모델이 좋아질수록 skill은 얇아진다는 사례입니다.

> "Say what assets may cost ("free", "local only", a budget) and generation follows it. Otherwise the agent asks before its first paid call."
> — [godogen README](https://github.com/htdt/godogen)

유료 생성 비용을 사용자가 지시로 통제합니다. "무료만", "로컬만", "예산 얼마"라고 말하면 그대로 따르고, 아무 말이 없으면 첫 유료 호출 전에 묻습니다.

**동작 흐름**

1. 프로젝트 폴더(새 작업이면 빈 폴더)에서 agent를 열고 만들 것을 설명합니다.
2. 작업에 맞으면 skill이 자동으로 불려 옵니다. 직접 부를 때는 Claude Code `/engine-guide`, Codex `$engine-guide`입니다.
3. `engine-guide`는 결과를 어디서 볼지에 따라 엔진을 권합니다. 휴대폰·원격으로 볼 거면 브라우저 엔진, 데스크톱이면 Godot 같은 식입니다.
4. agent가 고른 엔진과 에셋에 필요한 도구를 직접 설치합니다.
5. `asset-gen`이 비용 지시에 따라 유료 API나 로컬 GPU로 이미지·스프라이트·3D·소리를 만듭니다.
6. 사용자는 언제든 스크린샷·영상을 요청해 진행 상태를 봅니다(headless 캡처).

```bash
npx skills add htdt/godogen
```

- 🟠 이미지 생성 기본값이 유료입니다. `asset-gen` SKILL.md는 "It is paid: 2.2¢ for a batched 1024x1024 at medium."이라고 적었습니다. OpenAI·xAI·Gemini·Tripo API 키를 환경 변수로 씁니다.
- 🔵 무료 로컬 생성(3D·소리·음성)은 NVIDIA GPU와 별도 저장소가 필요합니다.
- 🔵 agent가 엔진과 도구를 스스로 설치하므로 내려받기가 생깁니다. 설치 범위는 미확인입니다.

### 2.2 jame581/GodotPrompter

Godot 4.3 이상의 GDScript·C# 개발 지식을 skill 59개와 전문 agent 9개로 주는 plugin입니다.

| 항목       | 내용                                                                |
|------------|---------------------------------------------------------------------|
| 저장소     | [`jame581/GodotPrompter`](https://github.com/jame581/GodotPrompter) |
| 버전       | v1.18.0(2026-11-29)                                                 |
| 라이선스   | MIT                                                                 |
| 구성       | 배포 skill 59개, 전문 agent 9개, SessionStart hook                  |
| Godot 버전 | 4.3 이상 기준. 4.5~4.8 기능은 따로 표시                             |

**원문 인용과 풀이**

> "Agentic skills framework for Godot 4.x game development. Gives AI coding agents domain-specific expertise for GDScript and C# projects."
> — [GodotPrompter README](https://github.com/jame581/GodotPrompter)

범용 지식 대신 Godot 전용 모범 사례를 agent에 넣는 것이 목적입니다. 예제는 GDScript와 C#을 함께 줍니다.

> "GodotPrompter registers a SessionStart hook that injects its skill-routing card when it detects"
> — [GodotPrompter README](https://github.com/jame581/GodotPrompter)

`project.godot`가 보이면 세션 시작 때 "어떤 일에 어떤 skill을 쓰는지" 안내 카드를 문맥에 넣습니다. README는 이 hook이 `project.godot`와 홈 폴더의 자기 상태 파일만 읽고, 네트워크 요청과 쓰기를 하지 않는다고 적었습니다. 이 설명은 저장소 주장이며 코드는 검토하지 않았습니다.

> "Skills load by description match, so each one costs a little context in every session."
> — [GodotPrompter README](https://github.com/jame581/GodotPrompter)

skill이 많을수록 매 세션 문맥 비용이 든다는 점을 저장소 스스로 인정합니다. 그래서 도구별로 개별 skill을 끄는 방법 표를 둡니다. skill 묶음을 고를 때 늘 따져 볼 점입니다.

**skill 구성(README 분류)**

| 분류              | 수 | 대표 skill                                                                                       |
|-------------------|----|--------------------------------------------------------------------------------------------------|
| 핵심·작업 절차    | 8  | `godot-project-setup`, `godot-brainstorming`, `godot-grill`, `godot-code-review`, `godot-mentor` |
| 구조·패턴         | 6  | `scene-organization`, `state-machine`, `event-bus`                                               |
| 게임플레이 시스템 | 13 | `player-controller`, `inventory-system`, `save-load`, `dialogue-system`                          |
| 멀티플레이        | 4  | `multiplayer-basics`, `multiplayer-sync`, `dedicated-server`                                     |
| 빌드·배포         | 6  | `export-pipeline`, `web-export`                                                                  |
| 스크립트          | 4  | `gdscript-patterns`, `csharp-godot`, `csharp-signals`                                            |
| 제3자 addon       | 5  | `limboai`, `beehave`, `popochiu`, `dialogue-manager`, `phantom-camera`                           |
| 그 밖             | 13 | 물리·2D/3D·XR, UI/UX, 렌더링, 네이티브·성능, 수학                                                |

**작업 흐름**

1. 설계: 정할 것이 남아 있으면 `godot-grill`이 권장안과 함께 한 번에 최대 4개씩 묻고, 정한 내용을 표로 남깁니다. 이어서 `godot-brainstorming`이 접근법·장면 트리·신호 지도·작업 계획을 만듭니다.
2. 구현: 작업마다 맞는 skill을 불러옵니다. 예를 들어 플레이어 구현에는 `player-controller`, `input-handling`, `state-machine`을 함께 씁니다.
3. 검토: `godot-code-review`가 Godot 전용 점검표로 검토합니다.
4. 선택: "teach me as we go"라고 하면 mentor 모드로 개념과 확인 방법을 함께 설명합니다.

```bash
claude plugins marketplace add jame581/skillsmith
claude plugins install godot-prompter@skillsmith
```

- 지원 agent: Claude Code와 GitHub Copilot CLI는 검증됐다고 적혀 있습니다. Codex·Antigravity·OpenCode는 설치 방법만 문서화되어 있습니다. README는 Codex·Antigravity에 hook 기능이 없다고 보고 SessionStart hook 대신 `AGENTS.md`로 안내를 넣습니다. 다만 Codex 공식 문서는 `hooks.json`·`config.toml`의 hook(`SessionStart` 포함)을 기본으로 켜 둔다고 설명하므로, README의 이 부분은 현재 Codex와 맞지 않습니다([Codex Hooks](https://developers.openai.com/codex/hooks), 확인일 2026-12-21).
- 🔵 하위 agent에는 hook이 전달되지 않습니다. 그래서 프로젝트 지침 파일에 `## GodotPrompter` 절을 더하자고 한 번 제안합니다.
- 🔵 품질 관리: `scripts/validate-skills.mjs` 검사기가 PR과 릴리스마다 돌며, Godot 3 문법이 섞이면 실패시킨다고 적었습니다.

### 2.3 thedivergentai/Game-Dev-Agentic-Skills

Godot 4.7 이상과 Bevy 0.20 이상용 skill 184개를 담은 대형 라이브러리입니다.

| 항목     | 내용                                                                                                  |
|----------|-------------------------------------------------------------------------------------------------------|
| 저장소   | [`thedivergentai/Game-Dev-Agentic-Skills`](https://github.com/thedivergentai/Game-Dev-Agentic-Skills) |
| 라이선스 | LGPL-3.0                                                                                              |
| 갱신     | 마지막 push 2026-10-16(README 최신 항목 v0.1.1), GitHub 릴리스 없음                                   |
| 구성     | Godot 100개(master 1 + 분야별 99), Bevy 83개, 공용 1개                                                |

**원문 인용과 풀이**

> "Agents must not implement from general training data alone."
> — [Game-Dev-Agentic-Skills README](https://github.com/thedivergentai/Game-Dev-Agentic-Skills)

이 라이브러리의 핵심 규칙입니다. 저장소는 이를 DIA(Discovery-Ingestion-Application) 절차로 부릅니다. 구현하기 전에 색인에서 skill을 찾고(Discovery), 그 SKILL.md를 실제로 읽고(Ingestion), 의존 skill부터 적용합니다(Application).

> "It is dense (~15k tokens) but provides a complete blueprint."
> — [Game-Dev-Agentic-Skills README](https://github.com/thedivergentai/Game-Dev-Agentic-Skills)

`godot-master` hub skill이 약 1만 5천 토큰으로 무겁다는 경고입니다. README는 184개를 한꺼번에 설치하면 설명만으로 문맥이 가득 차는 "Context Storm"이 생기므로, master 하나나 분야 skill 하나만 설치하라고 권합니다.

> "Use Godot CLI scripts such as `create_scene.py`, `add_node.py`, and `run_project.py`."
> — [Game-Dev-Agentic-Skills README](https://github.com/thedivergentai/Game-Dev-Agentic-Skills)

장면 구성과 headless 실행을 MCP가 아니라 `godot-builder` skill의 Python 스크립트로 처리합니다. 저장소는 v0.0.7에서 MCP 관련 skill을 뺐다고 기록합니다.

```bash
npx skills add thedivergentai/Game-Dev-Agentic-Skills/skills/godot-master
npx skills add thedivergentai/Game-Dev-Agentic-Skills/skills/godot-characterbody-2d
```

- 분야 구성(README): 구조·기반 15, 월드·렌더링·애니메이션 18, 게임플레이 17, UI 6, 플랫폼·연결 11, 이전 안내 5, 장르 설계도 27.
- 🔵 LGPL-3.0입니다. README는 skill로 만든 게임은 비공개·상업화해도 되고, 라이브러리 자체를 고친 것은 공개해야 한다고 설명합니다.
- 🟠 `godot-agent-vision`은 호스트 화면을 캡처하고, 편집기 bridge addon을 프로젝트에 잠시 넣었다 뺍니다. SKILL.md는 bridge를 commit하지 말고 `.gdskills/`를 gitignore하라고 경고합니다. 화면 캡처에 다른 창이 찍힐 수 있는지는 미확인입니다.
- 🔵 README 안에 참조 문서·스크립트 수가 서로 다르게 적혀 있습니다(100·91·99, 982·185). 어느 쪽이 현재 값인지는 미확인입니다.

### 2.4 haxqer/godot-skill

Codex 형식 skill loader용 단일 skill(`godot`)입니다. 모든 검증 결과를 텍스트로 돌려받게 설계했습니다.

| 항목       | 내용                                                          |
|------------|---------------------------------------------------------------|
| 저장소     | [`haxqer/godot-skill`](https://github.com/haxqer/godot-skill) |
| 버전       | v0.5.0(2026-09-23)                                            |
| 라이선스   | MIT                                                           |
| Godot 버전 | 4.7에서 검증, 4.x 호환 주장                                   |

**원문 인용과 풀이**

> "Built for weak models and models without vision:"
> — [godot-skill README](https://github.com/haxqer/godot-skill)

화면을 볼 수 없는 모델과 작은 모델을 위해 만들었다는 뜻입니다. Godot 없이 도는 정적 lint, 텍스트(ASCII) 지도, 수치로 된 오디오 검사로 결과를 확인합니다.

> "verify it all as text (node trees, UI layout, 2D/3D placement, level, image, audio read-backs), no vision or hearing needed."
> — [godot-skill SKILL.md](https://github.com/haxqer/godot-skill/blob/main/skill/godot/SKILL.md)

노드 트리, UI 배치, 2D·3D 위치, 레벨, 이미지, 소리를 모두 텍스트로 읽어 검증합니다. SKILL.md의 작업별 표에는 "Verify" 열이 있어, 예를 들어 `lint_project.py`의 오류 수가 0이어야 통과입니다.

> "The bundled dispatcher fallback and runtime runner require a local `godot` CLI with shell access."
> — [godot-skill README](https://github.com/haxqer/godot-skill)

로컬 `godot` 실행 파일과 쉘 권한이 전제입니다. agent가 쉘에서 Python 스크립트와 Godot을 실행합니다.

- 동봉 도구: 프로젝트 생성(`scaffold_project.py --preset pixel2d|hd2d|3d|ui`), API 조회(`api_lookup.py`), 정적 lint, 장면 입력 fuzzing(`smoke_scenes.py`), 효과음·음악 생성, 내보내기(`export_project.py`).
- 설치: README는 `skill/godot/` 폴더를 skills 폴더에 복사하거나 `dist/godot.zip`을 풀라고 안내합니다.
- 🟠 `run_gdscript` 연산은 엔진 안에서 임의 코드를 실행합니다. 설치 전에 스크립트를 검토합니다.

[⬆ 목차로 돌아가기](#목차)

## 3. 무인 pipeline: GodotMaker

게임 아이디어를 기획서(GDD)로 만들고, 여러 역할 agent를 CLI가 오래 돌려 2D Godot 시제품을 만드는 workflow입니다.

| 항목       | 내용                                                                                          |
|------------|-----------------------------------------------------------------------------------------------|
| 저장소     | [`RandallLiuXin/GodotMaker`](https://github.com/RandallLiuXin/GodotMaker)                     |
| 버전       | v1.1.0(2026-09-11), 마지막 push 2026-10-23                                                    |
| 라이선스   | Business Source License 1.1(GitHub 표시 NOASSERTION). 각 버전 배포 4년 뒤 Apache-2.0으로 전환 |
| 구성       | skill 41개(역할·도구 23, 에셋 10, 검토 8) + `godotmaker-cli`                                  |
| 요구 사항  | Godot 4.5 이상, Node.js 22 이상, Python 3.10 이상, Git 2.30 이상                              |
| 지원 agent | Claude Code, Codex, OpenCode, Pi                                                              |

**원문 인용과 풀이**

> "Bring your idea. Give it to GodotMaker. Get a playable game."
> — [GodotMaker README](https://github.com/RandallLiuXin/GodotMaker)

아이디어를 넣으면 플레이 가능한 게임이 나온다는 지향을 요약한 홍보 문구입니다. 실제 범위는 아래 제한을 함께 봅니다.

> "A small prototype usually takes about **5-8 hours of agent runtime**."
> — [GodotMaker README](https://github.com/RandallLiuXin/GodotMaker)

작은 시제품에도 agent 실행이 몇 시간 걸린다는 저장소의 추정입니다. 그만큼 토큰이나 구독 사용량이 많이 듭니다.

> "The current framework targets 2D Godot games."
> — [GodotMaker README](https://github.com/RandallLiuXin/GodotMaker)

현재 2D 전용입니다. README는 3D 요청으로 시작하지 말라고 안내하고, 픽셀 아트·오디오 생성은 지원하지 않는다고 적었습니다.

> "Each released version converts to Apache License 2.0 four years after that version is first publicly distributed."
> — [GodotMaker README](https://github.com/RandallLiuXin/GodotMaker)

BUSL 1.1의 전환 조항입니다. 지금은 오픈소스가 아닙니다. LICENSE의 추가 허가는 게임 개발에 쓰는 것(게임 출시·판매 포함)은 허용하고, GodotMaker와 경쟁하는 workflow·서비스 제공은 금지합니다. 만든 게임과 에셋은 만든 사람 소유라고 적혀 있습니다.

**동작 흐름(저장소 문서 기준)**

1. 빈 폴더에서 `godotmaker-cli`를 실행하고 게임 아이디어를 줍니다.
2. 계획: 아이디어를 `GDD.md`로 정리하고, 작업 계획·구조·장면·에셋 문서를 만듭니다.
3. 에셋: 초안 에셋과 TileSet을 만듭니다(알파 단계).
4. 구현: worker agent가 위험한 작업부터 구현하고 gdUnit4 단위 시험을 함께 씁니다.
5. 검증: headless Godot 검사와 시험을 돌리고, 검토 skill이 물리·UI·애니메이션 등 함정을 점검합니다.
6. 평가: 게임을 실행해 플레이어 동작을 흉내 내고, 스크린샷으로 기획서와 비교합니다.
7. 다르면 수정 계획을 만들어 4번으로 돌아갑니다. 5번 넘게 돌아도 통과하지 못하면 "수렴 실패"로 멈춥니다.

```bash
npm install -g godotmaker-cli
godotmaker-cli --agent claude-code
```

- 🟠 기본이 사람 없는 무인 실행입니다. agent가 오래 혼자 파일을 쓰고 명령을 실행하므로, 버전 관리가 있는 빈 폴더에서 시작합니다.
- 🔵 런타임 문제 진단 skill(`mcp-driver`)은 외부 MCP 서버 `@coding-solo/godot-mcp`를 요구합니다. SKILL.md는 이를 "MCP is the **upgrade path** when faster tools hit a wall."이라고 설명합니다. 평소에는 headless 도구를 쓰고, 막힐 때만 MCP를 쓴다는 뜻입니다.

[⬆ 목차로 돌아가기](#목차)

## 4. MCP 서버

### 4.1 youichi-uda/godot-mcp-pro

Godot 편집기 plugin과 Node.js MCP 서버를 WebSocket으로 이어 도구 194개로 편집기와 실행 중인 게임을 조작하는 유료 MCP 서버입니다.

| 항목       | 내용                                                                        |
|------------|-----------------------------------------------------------------------------|
| 저장소     | [`youichi-uda/godot-mcp-pro`](https://github.com/youichi-uda/godot-mcp-pro) |
| 버전       | v1.20.1(2026-12-08)                                                         |
| 라이선스   | 편집기 addon은 MIT, MCP 서버는 독점(유료). GitHub 표시는 NOASSERTION        |
| Godot 버전 | 4.4 이상(4.4~4.7 시험, 4.8 beta 확인). 일부 도구는 4.6·4.7·4.8 이상         |
| 도구 모드  | Full 194(기본), 3D 100, Lite 89, Minimal 35                                 |

**원문 인용과 풀이**

> "The MCP server (Node.js, required to connect AI assistants) is distributed as part of the paid package"
> — [godot-mcp-pro README](https://github.com/youichi-uda/godot-mcp-pro)

공개 저장소를 clone해도 agent를 연결할 서버는 없습니다. 서버는 유료 꾸러미(일회 구매)에만 들어 있습니다. 가격은 README에 없어 확인하지 못했습니다.

> "AI Assistant ←—stdio/MCP—→ Node.js Server ←—WebSocket:6505—→ Godot Editor Plugin"
> — [godot-mcp-pro README](https://github.com/youichi-uda/godot-mcp-pro)

3단 구조입니다. agent와 서버는 stdio MCP로, 서버와 편집기 plugin은 WebSocket(기본 6505, 6505~6509 자동 탐색)으로 통신합니다. 편집기 plugin은 편집기 API와 실행 취소(UndoRedo)로 명령을 실행하므로, 노드·속성 변경은 Ctrl+Z로 되돌릴 수 있다고 적었습니다.

> "By default there is **no authentication on that connection**."
> — [godot-mcp-pro SECURITY.md](https://github.com/youichi-uda/godot-mcp-pro/blob/master/SECURITY.md)

저장소가 직접 밝힌 보안 한계입니다. 다른 로컬 프로세스가 포트를 먼저 차지하면 편집기 명령(임의 GDScript 실행 포함)을 보낼 수 있습니다. 선택형 연결 token도 같은 사용자로 도는 공격자는 막지 못한다고 적었습니다. 또 `execute_editor_script`의 차단 기능에 대해 "**This is an accident guard, not a security control.**"이라고 밝힙니다.

- 도구 분류 예: 프로젝트·장면·노드·스크립트·편집기, 입력 흉내(`simulate_key`·`simulate_sequence`), 실행 중 게임(`get_game_scene_tree`·`record_frames`), 애니메이션, 타일맵, 셰이더, 내보내기, 시험(`run_test_scenario`·`assert_node_state`), Android 배포(`deploy_to_android`).
- 🟠 저장소에 Claude Code 권한 예시 파일(`settings.local.permissive.json`)이 있고, `"Bash(*)"`를 허용합니다. 그대로 쓰면 쉘 권한이 넓어지므로 복사하지 않습니다.
- 🔵 SKILL.md 대신 `addons/godot_mcp/skills.md`를 `.claude/skills.md`로 복사해 도구 사용법 문맥으로 쓰라고 안내합니다. Claude Code의 skill 폴더 형식과는 다릅니다.

### 4.2 IvanMurzak/Godot-MCP

C# 편집기 addon과 `godot-cli`로 Godot 편집기를 MCP에 잇고, 질의 언어(RQL) 도구로 적은 호출 수로 장면을 다루게 하는 MCP입니다. [Unity-MCP](./unity_unreal_roblox_defold_agent_skills.md#22-ivanmurzakunity-mcp)와 같은 개발자가 만들었습니다.

| 항목       | 내용                                                                                          |
|------------|-----------------------------------------------------------------------------------------------|
| 저장소     | [`IvanMurzak/Godot-MCP`](https://github.com/IvanMurzak/Godot-MCP)                             |
| 버전       | v0.45.1(2026-12-02)                                                                           |
| 라이선스   | Apache-2.0. 의존 라이브러리 RQL·Code-Exec는 PolyForm Shield 1.0.0                             |
| Godot 버전 | .NET 버전 Godot 4.3~4.7. GDScript 프로젝트도 C# solution이 한 번 필요                         |
| 도구       | agent에 보이는 21개(RQL 3, 스크립트 8, 스크린샷 3, 게임 실행·콘솔·reflection 등) + 시스템 4개 |

> "The addon connects out to an MCP server, and your agent connects to the same server and calls the addon's tools."
> — [Godot-MCP README](https://github.com/IvanMurzak/Godot-MCP)

중계형 구조입니다. addon과 agent가 모두 같은 MCP 서버에 붙습니다. 서버는 로컬(addon이 내려받아 실행)이나 호스팅 `ai-game.dev` 가운데 고르며, addon 기본값은 클라우드입니다.

> "You do not write queries: the agent reads the RQL guide that comes with the tools (`rql-schema`, the `godot-rql` skill) and writes them itself."
> — [Godot-MCP README](https://github.com/IvanMurzak/Godot-MCP)

MCP 도구와 skill을 함께 쓰는 사례입니다. 질의 문법은 skill이 가르치고, 실제 조작은 MCP 도구가 합니다.

> "Tool calls change your project and run C# in the editor: use version control, and never expose a server with authorization `none` to a network."
> — [Godot-MCP README](https://github.com/IvanMurzak/Godot-MCP)

도구 호출이 프로젝트를 바꾸고 편집기 안에서 C#을 실행하므로 버전 관리를 쓰고, 인증 `none`인 서버를 네트워크에 열지 말라는 경고입니다.

```bash
npm install -g godot-cli
godot-cli install-plugin ./MyGodotProject
```

- 🟠 클라우드 모드에서는 중계 서버가 요청 메타데이터(IP, 시각, 도구 이름, 호출 수 등)를 기록한다고 README가 밝힙니다. 도구 호출 내용은 보지도 저장하지도 않는다고 주장합니다.
- 🟠 편집기 token이 `user://godot-mcp-config.json`에 평문으로 저장됩니다. 비밀 값으로 다룹니다.
- 🔵 README는 addon과 `godot-cli`가 사용 통계를 보내지 않는다("**No telemetry**")고 적었습니다.

### 4.3 ee0pdt/Godot-MCP

Godot 편집기 안의 WebSocket 서버 plugin과 Node.js MCP 서버로 Claude Desktop에서 스크립트·장면·노드를 다루게 한 초기 오픈소스 MCP입니다.

| 항목     | 내용                                                                      |
|----------|---------------------------------------------------------------------------|
| 저장소   | [`ee0pdt/Godot-MCP`](https://github.com/ee0pdt/Godot-MCP)                 |
| 라이선스 | MIT                                                                       |
| 갱신     | 생성 2025-02-27, 마지막 push 2025-03-19. 약 21개월 갱신 없음              |
| 구성     | 명령 19개(노드 5, 스크립트 5, 장면 4, 프로젝트 2, 편집기 3), resource 3개 |

> "A comprehensive integration between Godot Engine and AI assistants using the Model Context Protocol (MCP)."
> — [ee0pdt/Godot-MCP README](https://github.com/ee0pdt/Godot-MCP)

초기에 나온 Godot MCP 구현입니다. godot-mcp-pro와 달리 편집기 쪽이 WebSocket 서버(기본 9080)를 열고 MCP 서버가 접속합니다.

- 🟡 갱신이 오래 멈췄습니다. 지금의 Godot·MCP 규약과 맞는지 확인되지 않았으므로, 새로 쓴다면 4.1·4.2를 먼저 봅니다.
- 🔵 인증과 바인딩 주소에 관한 문서 설명은 찾지 못했습니다.

[⬆ 목차로 돌아가기](#목차)

## 5. 비교와 선택 기준

| 도구                    | 방식          | skill 수 / 도구 수 | 라이선스                  | Godot 버전   | 유료 요소                 | 마지막 갱신 |
|-------------------------|---------------|--------------------|---------------------------|--------------|---------------------------|-------------|
| godogen                 | skill + CLI   | 2                  | MIT                       | 4            | 이미지 생성 기본 유료 API | 2026-11-21  |
| GodotPrompter           | skill만       | 59(+agent 9)       | MIT                       | 4.3+         | 없음                      | 2026-12-01  |
| Game-Dev-Agentic-Skills | skill + CLI   | 184(Godot 100)     | LGPL-3.0                  | 4.7+         | 없음(언급 없음)           | 2026-10-16  |
| haxqer/godot-skill      | skill + CLI   | 1                  | MIT                       | 4.7(4.x)     | 없음(언급 없음)           | 2026-09-23  |
| GodotMaker              | 무인 pipeline | 41                 | BUSL 1.1                  | 4.5+         | agent 실행 시간 큼        | 2026-10-23  |
| godot-mcp-pro           | MCP           | 도구 194           | addon MIT, 서버 독점      | 4.4+         | 서버 유료                 | 2026-12-08  |
| IvanMurzak/Godot-MCP    | MCP + skill   | 도구 21            | Apache-2.0(의존 PolyForm) | 4.3~4.7 .NET | 없음("free" 클라우드)     | 2026-12-05  |
| ee0pdt/Godot-MCP        | MCP           | 명령 19            | MIT                       | 4.x          | 없음                      | 2025-03-19  |

- **처음 시작하면 skill부터 씁니다.** GodotPrompter처럼 지식만 주는 skill은 포트·인증 문제가 없고, 기존 작업 방식에 바로 더할 수 있습니다.
- **결과를 눈으로 확인하고 싶으면 skill + CLI 방식을 봅니다.** godogen·haxqer/godot-skill은 headless 캡처나 텍스트 검증으로 agent가 결과를 스스로 확인합니다. 쉘 권한이 필요합니다.
- **편집기를 실시간으로 조작해야 하면 MCP를 씁니다.** 이때는 로컬 전용, token 인증, 버전 관리, 임의 코드 실행 도구의 승인 유지를 먼저 정합니다.
- **문맥 비용을 따집니다.** skill이 많을수록 매 세션 설명이 문맥에 올라갑니다. 필요한 skill만 설치합니다.
- **라이선스를 봅니다.** LGPL·BUSL·독점 서버는 사내 배포나 수정본 공유 조건이 다릅니다.

[⬆ 목차로 돌아가기](#목차)

## 6. 미검증 항목

| 구분      | 내용                                                                   |
|-----------|------------------------------------------------------------------------|
| 🟡 미검증 | 모든 도구의 설치·실행·편집기 연결을 직접 해 보지 않았습니다            |
| 🟡 미검증 | Godot 공식 기관의 agent 도구·입장 자료(찾지 못함)                      |
| 🟡 미검증 | GodotPrompter hook의 네트워크 미사용 주장(코드 미검토)                 |
| 🟡 미검증 | godot-mcp-pro 유료 서버의 가격과 코드(비공개)                          |
| 🟡 미검증 | Game-Dev-Agentic-Skills의 참조 문서·스크립트 수(README 안 수치 불일치) |
| 🟡 미검증 | ee0pdt/Godot-MCP의 인증·바인딩 주소와 현재 Godot 호환성                |
| 🟡 미검증 | godogen이 자동 설치하는 도구의 범위                                    |

[⬆ 목차로 돌아가기](#목차)

## 참고 자료

- skill: [godogen](https://github.com/htdt/godogen), [GodotPrompter](https://github.com/jame581/GodotPrompter), [Game-Dev-Agentic-Skills](https://github.com/thedivergentai/Game-Dev-Agentic-Skills), [godot-skill](https://github.com/haxqer/godot-skill) — ★★☆☆☆ (확인일 2026-12-08)
- pipeline: [GodotMaker](https://github.com/RandallLiuXin/GodotMaker) — ★★☆☆☆ (확인일 2026-12-08)
- MCP: [godot-mcp-pro](https://github.com/youichi-uda/godot-mcp-pro), [IvanMurzak/Godot-MCP](https://github.com/IvanMurzak/Godot-MCP), [ee0pdt/Godot-MCP](https://github.com/ee0pdt/Godot-MCP) — ★★☆☆☆ (확인일 2026-12-08)
- Godot 공식 문서: [docs.godotengine.org](https://docs.godotengine.org/) — ★★★☆☆
- [공식 참조 노트](../../_reference/game_dev_agent_skills_official_notes.md)
- [게임 제작 agent skill 개요](./game_dev_agent_skills_overview.md)
- [MCP 프로토콜 가이드](../mcp_protocol_guide.md)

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
