# Unity·Unreal·Roblox·Defold 게임 제작 agent skill
<!-- reference: _reference/game_dev_agent_skills_official_notes.md -->

Unity·Unreal Engine·Roblox·Defold에서 Claude Code·Codex 같은 coding agent로 게임을 만들 때 쓰는 skill과 MCP 연동을 정리합니다. 엔진 회사가 직접 낸 공식 도구와 커뮤니티 저장소를 나누어, 원문 인용과 동작 방식, 설치 방법, 주의할 점을 함께 적습니다. 2026-12-08에 공식 문서와 GitHub 저장소를 확인한 조사 문서이며, 설치·실행해 본 결과는 아닙니다. 전체 분류와 고르는 기준은 [게임 제작 agent skill 개요](./game_dev_agent_skills_overview.md)를 참고합니다.

## 목차

| 섹션                                                                                                          |
|---------------------------------------------------------------------------------------------------------------|
| [1. 읽기 전에: 공식과 커뮤니티, skill과 MCP](#1-읽기-전에-공식과-커뮤니티-skill과-mcp) / [2. Unity](#2-unity) |
| [3. Unreal Engine](#3-unreal-engine) / [4. Roblox](#4-roblox) / [5. Defold](#5-defold)                        |
| [6. 비교와 선택 기준](#6-비교와-선택-기준) / [7. 보안과 라이선스 주의](#7-보안과-라이선스-주의)               |
| [8. 미검증 항목](#8-미검증-항목) / [참고 자료](#참고-자료)                                                    |

---

## 1. 읽기 전에: 공식과 커뮤니티, skill과 MCP

이 문서의 도구는 두 기준으로 나뉩니다.

| 기준      | 구분        | 뜻                                                                                             |
|-----------|-------------|------------------------------------------------------------------------------------------------|
| 만든 곳   | 공식        | 엔진 회사(Unity Technologies·Epic Games·Roblox)가 직접 만들고 공식 문서에서 안내               |
| 만든 곳   | 커뮤니티    | 개인·제3자가 만든 저장소. 엔진 회사와 관계없다고 밝힌 곳이 많음                                |
| 동작 방식 | skill       | agent가 읽는 지침 묶음(`SKILL.md`와 참조 문서). agent가 무엇을 어떤 순서로 할지 알려 줌        |
| 동작 방식 | MCP 서버    | 실행 중인 편집기 안의 기능을 agent가 호출할 수 있는 도구로 열어 줌. agent가 편집기를 직접 조작 |
| 동작 방식 | 편집기 연동 | 편집기 안에서 agent 프로세스를 띄우고 대화 화면을 둠(ACP 등)                                   |

- skill은 "어떻게 할지"를, MCP 서버는 "무엇을 할 수 있는지"를 agent에 줍니다. 두 가지를 함께 쓰는 구성이 많습니다. 예를 들어 Epic의 Claude Code plugin은 skill 하나가 MCP 도구 쓰는 법을 설명하고, Unity 공식 plugin은 skill이 Unity CLI로 편집기를 조작합니다.
- 엔진별 공식 도구가 있는지는 2026-12-08 기준으로 다음과 같습니다. Godot은 [Godot 문서](./godot_agent_skills.md)에서 따로 다룹니다.

| 엔진   | 공식 도구                                             | 형태                    | 상태                     |
|--------|-------------------------------------------------------|-------------------------|--------------------------|
| Unity  | Unity plugin(`Unity-Technologies/unity-agent-plugin`) | skill + Unity CLI       | v0.1.10-beta(2026-11-16) |
| Unreal | Unreal MCP + Epic Claude Code plugin                  | 편집기 내장 MCP + skill | 실험 기능(Experimental)  |
| Roblox | Roblox Studio MCP 서버                                | Studio 내장 MCP         | Studio 최신 버전에 포함  |
| Defold | 없음(커뮤니티 설정 template만 확인)                   | -                       | -                        |
| Godot  | 없음(커뮤니티 도구만 확인)                            | -                       | -                        |

[⬆ 목차로 돌아가기](#목차)

## 2. Unity

### 2.1 Unity 공식 plugin

Unity가 직접 내는 agent용 plugin입니다. 설치하면 Unity 기능별 skill이 agent에 들어가고, 필요하면 agent가 Unity CLI로 열려 있는 편집기를 조작합니다.

| 항목       | 내용                                                                                                            |
|------------|-----------------------------------------------------------------------------------------------------------------|
| 저장소     | [`Unity-Technologies/unity-agent-plugin`](https://github.com/Unity-Technologies/unity-agent-plugin)             |
| 문서       | [About Unity's plugin](https://docs.unity.com/en-us/ai/unity-plugin/about-unity-plugin)(문서 갱신일 2026-11-17) |
| 버전       | v0.1.10-beta(2026-11-16). 발표 블로그 날짜는 2026-09-09                                                         |
| 라이선스   | Unity Companion License(Unity 의존 프로젝트용). GitHub 표시는 NOASSERTION                                       |
| 지원 agent | 문서: Claude Code·Codex·Grok·Google Antigravity. README는 GitHub Copilot CLI도 적음                             |
| 엔진 버전  | Unity 6.0 이상                                                                                                  |
| 구성       | 라우터 skill `using-unity` 1개와 `references/` 아래 하위 skill 35개(2026-12-08 저장소 트리 기준)                |

**원문 인용과 풀이**

> "Unity's plugin for Claude Code, Codex, Grok, and Google Antigravity adds a set of Unity skills to your AI agent."
> — [About Unity's plugin](https://docs.unity.com/en-us/ai/unity-plugin/about-unity-plugin)

이 plugin의 정체를 한 문장으로 설명합니다. 핵심은 "skill 묶음"이라는 점입니다. 엔진 기능을 agent가 처음부터 추측하지 않고, Unity가 정리한 작업 방법을 읽고 따르게 합니다.

> "The plugin installs one skill, `using-unity`, which lists every Unity skill with what it's for."
> — [unity-agent-plugin README](https://github.com/Unity-Technologies/unity-agent-plugin)

설치되는 skill은 하나뿐이고, 이 skill이 목차 역할을 합니다. agent는 `using-unity`의 목록을 보고 요청에 맞는 하위 skill(`references/` 아래 폴더)을 골라 읽습니다. 그래서 slash 메뉴에는 `/unity:using-unity` 하나만 보입니다. 하위 skill을 메뉴에서 하나씩 고르고 싶으면 개별 skill 저장소 [`Unity-Technologies/skills`](https://github.com/Unity-Technologies/skills)를 따로 설치하는데, 두 가지를 함께 설치하면 같은 skill이 두 번 잡힐 수 있다고 README가 경고합니다.

> "the skills have your agent change your project directly. It edits scripts, scenes and assets, and when the Unity CLI is available it runs C# in your open Editor."
> — [unity-agent-plugin README](https://github.com/Unity-Technologies/unity-agent-plugin)

agent가 프로젝트 파일을 직접 고치고, Unity CLI가 있으면 열려 있는 편집기 안에서 C#을 실행한다는 경고입니다. 바로 뒤 문장은 "Not every change is logged or can be undone from the Editor"라고 이어지며, 큰 변경 전에 버전 관리에 commit해 두라고 권합니다.

> "Ask the agent to read the skill's reference files if a result looks wrong"
> — [About Unity's plugin](https://docs.unity.com/en-us/ai/unity-plugin/about-unity-plugin)

공식 문서의 모범 사례 가운데 하나입니다. skill마다 자세한 지침이 `references/` 폴더에 있고, agent가 이 단계를 건너뛰면 결과가 틀리기 쉽다는 설명입니다. 그 밖의 모범 사례는 다음과 같습니다.
- UI 요청에는 UI 체계를 밝힙니다. 새 프로젝트는 UI Toolkit, 기존 uGUI 프로젝트는 uGUI라고 적습니다.
- plugin이 있으면 agent가 변경 전에 질문을 합니다. 자동 파이프라인에서는 질문이 필요 없을 만큼 자세히 지시합니다.
- 자동으로 skill이 선택되지 않으면 skill 이름을 직접 부릅니다.

**하위 skill 예시(35개 중 일부)**

| 분야      | skill 폴더 이름                                                                                             |
|-----------|-------------------------------------------------------------------------------------------------------------|
| 프로젝트  | `new-unity-project`, `unity-cli`, `unity-package-management`, `unity-pipeline`                              |
| 2D        | `configure-2d-pixel-perfect`, `create-tile-palette-or-rule-tiles`, `sprite-editor`                          |
| UI·문자   | `create-ui`, `optimize-text-mesh-pro`, `localize-unity-project`                                             |
| 렌더링    | `migrate-birp-to-urp`, `urp-postprocessing`, `validate-urp-render-graph-renderer-feature`                   |
| 게임 운영 | `build-live-game`, `implement-in-app-purchases`, `levelplay-unity-integration`, `instrument-game-telemetry` |
| 멀티·XR   | `build-multiplayer-game`, `setup-vivox-voice-chat`, `create-xr`                                             |

- 🔵 [2차 자료] 발표 보도는 "29 built-in engine skills"라고 적었습니다. 현재 저장소 트리의 하위 skill 폴더는 35개입니다(`craft-game-floors`·`transform-cli` 등 포함, 확인일 2026-12-08).

**설치(Claude Code, 문서 그대로)**

```text
/plugin marketplace add Unity-Technologies/unity-agent-plugin
/plugin install unity@unity-agent-plugin
```

```bash
# 터미널에서 범위를 정해 설치(기본은 user 범위)
claude plugin install unity@unity-agent-plugin --scope local
```

- 설치 확인: `/unity:`를 입력하면 skill이 slash 메뉴에 보이고, `/plugin`에서 `unity`가 켜져 있는지 봅니다.
- 범위: user(모든 프로젝트), project(저장소를 쓰는 모두와 공유), local(이 저장소의 나만).
- 갱신: 문서는 "Auto update is off by default for third-party marketplaces"라고 적었습니다. 필요하면 `/plugin marketplace update unity-agent-plugin`으로 직접 갱신합니다.
- 공식 문서가 밝힌 한계: 단순한 uGUI 작업은 plugin이 있어도 큰 차이가 없습니다. Sonnet 5는 plugin 없이도 Unity 기능 대부분을 만들지만 옛 방식을 기본으로 고르므로, plugin은 주로 정확성(최신 방식 선택)을 보탠다고 적었습니다("On Sonnet 5, the plugin mainly supplies correctness", [Unity's plugin for Claude Code](https://docs.unity.com/en-us/ai/unity-plugin/claude-code) Limitations, 확인일 2026-12-21).
- 🟡 미검증: 위 명령은 공식 문서 그대로이며 실행하지 않았습니다.

### 2.2 IvanMurzak/Unity-MCP

Unity 편집기와 빌드된 게임 안의 기능을 MCP 도구로 여는 커뮤니티 도구입니다. 제품 이름은 "AI Game Developer"이고 저장소 이름이 Unity-MCP입니다.

| 항목      | 내용                                                                                       |
|-----------|--------------------------------------------------------------------------------------------|
| 저장소    | [`IvanMurzak/Unity-MCP`](https://github.com/IvanMurzak/Unity-MCP)                          |
| 버전      | 2.0.1(2026-12-02), 생성 2025-04-02                                                         |
| 라이선스  | Apache-2.0. 단, 의존 라이브러리 RQL·Code-Exec는 PolyForm Shield 1.0.0                      |
| 엔진 버전 | Unity 2022.3 이상. CI 시험 대상 2022.3·6000.0·6000.3·6000.6                                |
| 형태      | MCP 서버 + Unity 플러그인 + CLI(`unity-mcp-cli`). MCP 대신 skill을 생성해 쓰는 방식도 있음 |

**원문 인용과 풀이**

> "The plugin registers its tools with an MCP server; your agent calls them through that server. Instead of MCP tools, the agent can also use generated **Skills**."
> — [Unity-MCP README](https://github.com/IvanMurzak/Unity-MCP)

구조의 핵심입니다. Unity 플러그인은 agent와 직접 통신하지 않고, MCP 서버에 자기 도구를 등록합니다. agent는 그 서버를 거쳐 도구를 부릅니다. 같은 도구를 SKILL.md 형태로 만들어 쓰는 대안도 있는데, 이 skill은 저장소에 들어 있지 않고 편집기 창의 Auto-generate나 CLI로 내 프로젝트에 생성됩니다.

> "in `none` mode any process on your machine that reaches the port can call tools, and tools run with Editor rights (`csharp-exec` runs C#)."
> — [Unity-MCP README](https://github.com/IvanMurzak/Unity-MCP) (Security and privacy)

로컬 모드의 기본 인증 `none`이 어떤 위험을 갖는지 저장소가 직접 경고합니다. 같은 컴퓨터의 어떤 프로세스든 포트에 닿으면 편집기 권한으로 C#을 실행할 수 있습니다. 여러 사람이 쓰는 컴퓨터에서는 `token` 모드를 씁니다.

> "It uses [RQL](https://github.com/IvanMurzak/RQL) and [Code-Exec](https://github.com/IvanMurzak/Code-Exec), licensed under PolyForm Shield 1.0.0"
> — [Unity-MCP README](https://github.com/IvanMurzak/Unity-MCP) (License)

플러그인 자체는 Apache-2.0이지만 핵심 의존 라이브러리 두 개는 OSI 승인 오픈소스 라이선스가 아닙니다. 사내 도구로 다시 배포하거나 고쳐 쓸 때는 따로 검토합니다.

**도구 구성(공식 도구 문서 기준)**

| 묶음          | 도구                                                                                     |
|---------------|------------------------------------------------------------------------------------------|
| RQL 질의      | `rql-query`, `rql-mutate`, `rql-schema`(장면·오브젝트·에셋·콘솔·설정을 질의 언어로 처리) |
| 화면          | `screenshot-isolated` 등 4개                                                             |
| 스크립트·시험 | `csharp-exec`, `tests-run`, `script-read`, `script-update-or-create`, `script-delete`    |
| 패키지        | `package-list`, `package-search`, `package-add`, `package-remove`, Asset Store 2개       |

**동작 흐름**

1. Unity 프로젝트에 플러그인을 설치합니다(`.unitypackage`, OpenUPM, 또는 `unity-mcp-cli install-plugin`).
2. **Window ▸ AI Game Dev** 창에서 연결 방식을 고릅니다. 기본값은 Cloud로, `ai-game.dev` 중계 서버와 그 계정 로그인을 씁니다. Custom을 고르면 플러그인이 MCP 서버 실행 파일을 `127.0.0.1`에 띄웁니다.
3. **Configure** 버튼이나 `unity-mcp-cli setup-mcp <agent>`가 agent 설정 파일(Claude Code `.mcp.json`, Codex `.codex/config.toml` 등)을 씁니다.
4. agent는 MCP 서버를 거쳐 도구를 부릅니다. 대부분의 편집기 작업은 RQL 질의로 처리합니다.

```bash
npm install -g unity-mcp-cli
unity-mcp-cli install-plugin ./MyUnityProject
unity-mcp-cli setup-mcp claude-code ./MyUnityProject --transport stdio
```

- 🟠 기본값이 클라우드 중계입니다. README는 내용을 검사·저장하지 않는다고 적었지만, MCP 이벤트 메타데이터(이벤트 종류·시간·세션 식별자·도구 이름·오류)를 90일 범위로 기록한다고 밝힙니다. 폐쇄망이나 회사 코드는 Custom(로컬) 모드와 `token` 인증을 씁니다.
- 🟠 `UNITY_MCP_RUNTIME`을 켜고 빌드하면 출시한 게임 안에도 도구가 들어갑니다. 출시 빌드에서는 꺼져 있는지 확인합니다.
- 🔵 프롬프트 토큰 약 5배 감소 같은 수치는 저장소 자체 측정입니다.

### 2.3 CoderGamester/mcp-unity

Unity 편집기 안에 WebSocket 서버를 띄우고, Node.js MCP 서버가 그 WebSocket에 붙어 agent 요청을 전달하는 커뮤니티 MCP 구현입니다.

| 항목      | 내용                                                                    |
|-----------|-------------------------------------------------------------------------|
| 저장소    | [`CoderGamester/mcp-unity`](https://github.com/CoderGamester/mcp-unity) |
| 버전      | 1.5.0(2026-09-03), 마지막 push 2026-10-11                               |
| 라이선스  | MIT                                                                     |
| 엔진 버전 | Unity 6 이상, Node.js 18 이상                                           |
| 구성      | README 기준 MCP 도구 33개, 리소스 8개, 프롬프트 2개                     |

> "Runs a WebSocket server inside Unity and a Node.js server (acting as a WebSocket client to Unity) that implements the MCP."
> — [mcp-unity README](https://github.com/CoderGamester/mcp-unity) (FAQ)

연결이 두 단으로 되어 있습니다. agent는 Node.js 서버와 stdio로 통신하고, Node.js 서버는 Unity 안의 WebSocket 서버(기본 `localhost:8090`)에 붙습니다. 도구 호출은 agent → Node 서버 → WebSocket → Unity C# 도구 순서로 흐릅니다.

> "The `add_package` tool is disabled by default because Unity packages can execute Editor code when they compile."
> — [mcp-unity README](https://github.com/CoderGamester/mcp-unity)

패키지 설치 도구가 기본으로 꺼져 있는 이유입니다. Unity 패키지는 컴파일될 때 편집기 코드를 실행할 수 있으므로, 믿을 수 있는 출처와 클라이언트일 때만 켭니다.

> "Remote transport remains unencrypted `ws://`."
> — [mcp-unity README](https://github.com/CoderGamester/mcp-unity)

원격 연결(Allow Remote Connections)을 켜면 `0.0.0.0`에서 듣지만 전송은 암호화되지 않습니다. 믿을 수 있는 네트워크, VPN, SSH 터널 안에서만 씁니다.

- 도구 예: 장면(`create_scene`·`load_scene`), GameObject(`update_gameobject`·`duplicate_gameobject`), 머티리얼(`create_material`), 편집기(`execute_menu_item`·`run_tests`·`recompile_scripts`·`batch_execute`).
- 인증: 프로젝트별 토큰 파일(`Library/McpUnity/bridge-token`)로 HTTP Basic 인증을 합니다. 토큰을 바꾸면 모든 MCP 클라이언트를 다시 시작합니다.
- 알려진 제약: Play Mode에 들어가면 도메인 다시 불러오기로 연결이 끊겨 `run_tests`가 실패할 수 있습니다(README FAQ).

### 2.4 nuskey8/UnityAgentClient

Zed가 제안한 Agent Client Protocol(ACP)로 agent를 Unity 편집기 창 안에서 돌리는 확장입니다.

| 항목      | 내용                                                                      |
|-----------|---------------------------------------------------------------------------|
| 저장소    | [`nuskey8/UnityAgentClient`](https://github.com/nuskey8/UnityAgentClient) |
| 버전      | v0.1.0(2025-11-05). 커밋 2개가 모두 같은 날이며 그 뒤 갱신 없음           |
| 라이선스  | MIT                                                                       |
| 엔진 버전 | Unity 2021.3 이상                                                         |

> "Unity Agent Client is an editor extension that uses the Agent Client Protocol (ACP) proposed by Zed to enable any AI agent to run on the Unity editor."
> — [UnityAgentClient README](https://github.com/nuskey8/UnityAgentClient)

MCP 서버와 반대 방향입니다. MCP 서버는 밖의 agent가 편집기를 부르지만, 이 확장은 편집기가 agent 프로세스를 띄우고 대화 화면을 편집기 안에 둡니다. ACP는 [Zed 에이전트 기능](../agent_workspace/zed_agent_guide.md)에서 쓰는 것과 같은 규약입니다.

> "Unity Agent Client **DOES NOT recommend** using AI agents for coding within the editor."
> — [UnityAgentClient README](https://github.com/nuskey8/UnityAgentClient)

저장소 스스로 한계를 밝힙니다. C#을 고치면 도메인 다시 불러오기로 세션이 끊기므로, 용도는 코드 작성보다 프로젝트 이해와 문제 찾기입니다.

- 🟡 유지 상태: 2025-11-05 이후 갱신이 없어 초기 버전으로 멈춘 것으로 봅니다. ACP 규약과 어댑터가 그 뒤 바뀌었을 수 있습니다.
- 🔵 소스 관찰(실행하지 않음): 내장 MCP 서버를 등록하는 코드에 개발자 PC의 절대 경로가 들어 있어 다른 컴퓨터에서는 내장 서버가 동작하지 않을 가능성이 있습니다. 편집기가 여는 로컬 HTTP 포트(57123)는 인증이 없습니다.
- 🟠 README 경고: agent 명령과 환경 변수(API 키 포함 가능)가 프로젝트의 `UserSettings` 폴더에 저장되므로, 저장소에 올라가지 않게 확인합니다.

[⬆ 목차로 돌아가기](#목차)

## 3. Unreal Engine

### 3.1 Unreal MCP(Epic 공식, 실험 기능)

Unreal Editor 프로세스 안에 MCP 서버를 넣은 Epic의 공식 plugin입니다.

| 항목        | 내용                                                                                                                                                                |
|-------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 문서        | [Unreal MCP in Unreal Editor](https://dev.epicgames.com/documentation/unreal-engine/unreal-mcp-in-unreal-editor)(UE 5.9 문서로 확인)                                |
| 상태        | Experimental                                                                                                                                                        |
| 연결        | 로컬 HTTP, 기본 `http://127.0.0.1:8000/mcp`. 편집기를 켤 때 자동 시작(Auto Start Server 기본 켬)                                                                    |
| 지원 client | 문서 예시: Claude Code·Codex·Cursor·Gemini CLI·VS Code(GitHub Copilot)·MCP Inspector. 편집기 안 Unreal Assistant 패널은 Claude Code·Codex·Cursor·OpenCode·ACP agent |
| MCP 기능    | Tools·Resources 지원, Prompts 미지원                                                                                                                                |

**원문 인용과 풀이**

> "Unreal MCP is Experimental. Many features are still under development and APIs and data formats may change at any time."
> — [Unreal MCP in Unreal Editor](https://dev.epicgames.com/documentation/unreal-engine/unreal-mcp-in-unreal-editor)

공식 기능이지만 실험 단계입니다. 도구 이름과 데이터 형식이 버전마다 바뀔 수 있으므로, 출시할 프로젝트에 쓸 때는 조심하라는 뜻입니다.

> "The plugin exposes engine functionality as tools that an AI agent can call, such as spawning and editing actors, building Blueprints and Widget Blueprints, authoring materials, MetaSounds, PCG, Niagara, and Sequencer content"
> — [Unreal MCP in Unreal Editor](https://dev.epicgames.com/documentation/unreal-engine/unreal-mcp-in-unreal-editor)

agent가 할 수 있는 일의 범위입니다. 액터 배치·수정, Blueprint 작성, 머티리얼·사운드·절차적 생성(PCG)·파티클(Niagara)·시퀀서 콘텐츠 작성까지 엔진 기능이 도구로 열립니다. 문서는 프로파일링·자동화 시험 실행과 사용자 정의 도구 추가도 적었습니다.

> "By default, the server only accepts connections from the same machine, has no authentication layer, and isn't designed for remote use."
> — [Unreal MCP in Unreal Editor](https://dev.epicgames.com/documentation/unreal-engine/unreal-mcp-in-unreal-editor)

보안 경계를 밝히는 문장입니다. 같은 컴퓨터의 연결만 받지만 인증은 없습니다. 브라우저 페이지가 DNS rebinding으로 접근하는 것은 Origin 허용 목록(localhost·127.0.0.1·[::1])으로 막지만, 허용 Origin을 더할수록 노출이 넓어진다고 문서가 덧붙입니다.

**설정 흐름(문서 요약)**

1. **Edit > Plugins**에서 `Unreal MCP`(기본 켬)와 `All Toolsets`를 켜고 편집기를 다시 시작합니다. `All Toolsets`가 없으면 서버가 도구를 하나도 내놓지 않습니다.
2. **Editor Preferences > Agentic Workflows > Model Context Protocol**에서 Auto Start Server와 포트(기본 8000)를 확인합니다. 콘솔 명령 `ModelContextProtocol.StartServer 8000`으로 직접 켤 수도 있습니다.
3. 같은 화면의 **Generate Client Config**나 콘솔 명령 `ModelContextProtocol.GenerateClientConfig ClaudeCode`로 `.mcp.json`을 만듭니다. 설치판은 프로젝트 루트, 소스 빌드는 엔진 루트에 생깁니다.
4. 그 파일이 있는 폴더에서 agent를 실행합니다. 편집기와 서버가 먼저 켜져 있어야 합니다.

- Codex 설정(`.codex/config.toml`)은 한 번만 써집니다. 파일이 이미 있으면 오류만 남기므로 `[mcp_servers.unreal-mcp]` 항목을 손으로 고칩니다.
- agent가 자기 편집기를 따로 띄울 때는 `-ModelContextProtocolPort=<port>`로 포트를 나눠 충돌을 피합니다.
- 🔵 이 기능은 UE 5.8(2026-06-17)에 처음 들어갔습니다. Epic의 UE 5.8 출시 공지는 "The new MCP plugin connects LLMs directly to Unreal Engine"이라고 적었습니다([Unreal Engine 5.8 Released](https://forums.unrealengine.com/t/unreal-engine-5-8-released/2729274)).

### 3.2 Epic Claude Code plugin

Unreal MCP를 Claude Code에서 잘 쓰게 하는 Epic의 plugin입니다.

| 항목     | 내용                                                                                                                                                |
|----------|-----------------------------------------------------------------------------------------------------------------------------------------------------|
| 저장소   | [`EpicGames/unreal-engine-skills-for-claude-code-plugin`](https://github.com/EpicGames/unreal-engine-skills-for-claude-code-plugin)                 |
| 라이선스 | MIT                                                                                                                                                 |
| 갱신     | 생성 2026-06-08, 마지막 push 2026-10-27                                                                                                             |
| 배포처   | Anthropic 공식 plugin 마켓 `claude-plugins-official`                                                                                                |
| 구성     | SKILL.md 3개: `unreal-mcp`(MCP 도구 사용), `unreal-skill`(편집기 안 agent용 Agent Skill 작성), `create-toolset`(새 toolset 작성). SessionStart hook |

> "Control Unreal Editor directly from Claude Code via MCP. Hundreds of tools exposed via Unreal's ToolsetRegistry across 30+ toolsets"
> — [Epic plugin README](https://github.com/EpicGames/unreal-engine-skills-for-claude-code-plugin)

이 plugin은 새 도구를 만들지 않습니다. 3.1의 Unreal MCP가 내놓는 도구를 Claude Code가 잘 쓰도록 skill로 사용법을 알려 줍니다. README는 도구를 액터·Blueprint·에셋·머티리얼·애니메이션·시퀀서·VFX·UI·게임플레이·시험·편집기 분야로 나눕니다.

> "**Localhost is not a trust boundary.**"
> — [Epic plugin README](https://github.com/EpicGames/unreal-engine-skills-for-claude-code-plugin) (Security)

Epic이 직접 단 보안 경고입니다. Origin 검사는 브라우저 탭을 막을 뿐, 같은 사용자로 도는 다른 프로세스는 접속할 수 있습니다. 그래서 공유 컴퓨터나 믿을 수 없는 컴퓨터에서 MCP 서버를 돌리지 말고, 포트를 루프백 밖으로 열지 말라고 적었습니다.

> "**`ProgrammaticToolset.execute_tool_script` executes arbitrary Python** inside the editor process."
> — [Epic plugin README](https://github.com/EpicGames/unreal-engine-skills-for-claude-code-plugin) (Security)

편집기 안에서 임의의 Python을 실행하는 도구가 있다는 경고입니다. 이 스크립트는 모든 toolset API와 디스크의 프로젝트에 접근할 수 있으므로, 호출마다 권한이 큰 작업으로 봅니다. README는 이 plugin을 켠 상태로 `--dangerously-skip-permissions`를 쓰지 말라고 권하고, 긴 MCP 작업 전에는 저장하고 commit해 두라고 적었습니다.

```text
/plugin install unreal-engine-skills-for-claude-code@claude-plugins-official
```

- 팀 전체에 쓰려면 `.claude/settings.json`의 `enabledPlugins`에 넣어 commit합니다. 프로젝트 폴더를 신뢰한 사람에게 설치를 묻습니다.
- SessionStart hook은 bash 스크립트입니다. Windows에서는 Git Bash나 WSL이 필요하고, 없으면 hook만 동작하지 않습니다.
- 도구 검색(Tool search)이 기본으로 켜져 있어, 전체 도구 목록 대신 `list_toolsets`·`describe_toolset`·`call_tool` 세 메타 도구로 필요할 때 찾아 씁니다.
- 🟡 미검증: 설치 명령은 README 그대로이며 실행하지 않았습니다.

[⬆ 목차로 돌아가기](#목차)

## 4. Roblox

### 4.1 Roblox Studio MCP 서버(공식)

Roblox Studio에 들어 있는 MCP 서버입니다. 따로 설치하지 않고 Studio 설정에서 켭니다.

| 항목      | 내용                                                                                                                   |
|-----------|------------------------------------------------------------------------------------------------------------------------|
| 문서      | [Connect to the Roblox Studio MCP server](https://create.roblox.com/docs/studio/mcp)(공개 원본 마지막 변경 2026-11-24) |
| 연결      | 내 컴퓨터의 로컬 프로세스, `stdio` 전송                                                                                |
| 빠른 연결 | Antigravity·Codex CLI·Claude Code·Claude Desktop·Cursor·Gemini CLI·VS Code                                             |
| 옛 구현   | [`Roblox/studio-rust-mcp-server`](https://github.com/Roblox/studio-rust-mcp-server)는 보관(archived) 상태              |

**원문 인용과 풀이**

> "The Roblox Studio MCP server is built into Roblox Studio."
> — [Roblox Studio MCP](https://create.roblox.com/docs/studio/mcp)

Studio에 내장되어 있다는 점이 Unity·Godot 커뮤니티 도구와 다릅니다. 연결되면 agent가 열려 있는 Studio 세션의 데이터 모델을 살펴보고, 스크립트를 쓰고, Luau 코드를 실행하고, 플레이 모드로 시험할 수 있다고 문서가 설명합니다.

> "MCP clients can read and modify content in your open Roblox places. Make sure to only connect clients you trust."
> — [Roblox Studio MCP](https://create.roblox.com/docs/studio/mcp)

Roblox의 공식 경고입니다. 연결한 client는 열린 place의 내용을 읽고 고칠 수 있으므로, 믿을 수 있는 client만 붙입니다.

**도구 분류(문서 표 기준)**

| 분류        | 대표 도구                                                                                     |
|-------------|-----------------------------------------------------------------------------------------------|
| 스크립트    | `script_read`, `multi_edit`, `script_search`, `script_grep`                                   |
| 에셋 생성   | `generate_mesh`, `generate_material`, `generate_animation`, `generate_avatar`, `insert_asset` |
| 데이터 모델 | `search_game_tree`, `inspect_instance`, `subagent`(explore·playtest 하위 agent)               |
| 실행·시험   | `execute_luau`, `start_stop_play`, `get_console_output`, `screen_capture`                     |
| 입력 흉내   | `character_navigation`, `user_keyboard_input`, `user_mouse_input`                             |
| 문서·관리   | `http_get`(Roblox 문서만), `skill`, `save_place`, `list_roblox_studios`, `submit_feedback`    |

- 켜는 법: Studio에서 **Assistant → … → Manage MCP Servers → Enable Studio as MCP server**를 켜고, **Quick connect**에서 쓰는 client를 켭니다.
- `save_place`는 저장만 하고 게시하지 않습니다. 플레이어는 직접 게시하기 전까지 바뀐 내용을 보지 못합니다.
- 🔵 `submit_feedback`은 도구가 실패하면 Roblox에 보고를 보낼 수 있고, 문서는 "The agent can send a report without asking first"라고 적었습니다. 보낼 때마다 알리고 멈추라고 하면 멈춘다고 설명합니다. 보고에는 소스 코드·개인정보·자격증명이 들어가지 않는다고 적혀 있습니다.
- 🔵 문서는 Open Cloud API를 API 키 없이 MCP client에서 부르는 방법도 안내합니다. agent가 에셋 업로드 같은 계정 작업까지 할 수 있으므로 범위를 확인합니다.

### 4.2 TabooHarmony/roblox-brain

agent가 Roblox 개발에서 자주 틀리는 사실(최근 바뀐 API, 한도, 모바일 기본값 등)만 모은 커뮤니티 skill 묶음입니다.

| 항목     | 내용                                                                        |
|----------|-----------------------------------------------------------------------------|
| 저장소   | [`TabooHarmony/roblox-brain`](https://github.com/TabooHarmony/roblox-brain) |
| 버전     | v3.0.1(2026-12-02), 생성 2026-05-27                                         |
| 라이선스 | MIT. "Not affiliated with Roblox Corporation."                              |
| 구성     | skill 23개(core 6·gameplay 9·design 3·tools 5). v2의 33개를 v3에서 통합     |

> "`roblox-brain` holds only those facts, in 23 short skill files."
> — [roblox-brain README](https://github.com/TabooHarmony/roblox-brain)

설계 방침입니다. 일반 Luau 지식은 모델이 이미 알기 때문에 빼고, 모델이 틀리기 쉬운 사실만 짧게 담았습니다. skill마다 frontmatter에 `last_reviewed`(검토일)와 `sources`(Roblox 문서 원문 주소)가 있습니다.

> "Agents often skip installed skills on quick edits."
> — [roblox-brain README](https://github.com/TabooHarmony/roblox-brain)

설치만으로는 agent가 skill을 꼭 쓰지 않는다는 관찰입니다. 그래서 README는 프로젝트의 `AGENTS.md`나 `CLAUDE.md`에 "작업에 맞는 `roblox-*` skill을 불러와 SKILL.md 전체를 읽으라"는 지시를 넣으라고 권합니다. 다른 엔진의 skill에도 그대로 쓸 수 있는 요령입니다.

> "Turn on Roblox's [built-in Studio MCP server](https://create.roblox.com/docs/studio/mcp) so your agent can see and test the game."
> — [roblox-brain README](https://github.com/TabooHarmony/roblox-brain)

skill(지식)과 4.1의 공식 MCP(조작)를 함께 쓰는 구성입니다. skill은 무엇이 맞는지 알려 주고, MCP는 Studio에서 실제로 고치고 시험합니다.

```bash
npx skills add TabooHarmony/roblox-brain
npx skills add TabooHarmony/roblox-brain/skills/core
npx skills add TabooHarmony/roblox-brain --skill roblox-building
```

- 🟠 v2 위에 덮어 설치하면 옛·새 skill이 함께 남아 서로 다른 조언을 낸다고 README가 경고합니다. 옛 skill을 먼저 지웁니다.
- 🔵 "160 API claims" 자동 검증과 벤치마크 수치(통과율 52% → 79% 등)는 저장소의 주장이며, README 스스로 "Results depend on your model and workflow."라고 단서를 답니다.

### 4.3 brockmartin/roblox-game-skill

Claude Code용 단일 skill(`roblox-game`)입니다.

| 항목     | 내용                                                                                  |
|----------|---------------------------------------------------------------------------------------|
| 저장소   | [`brockmartin/roblox-game-skill`](https://github.com/brockmartin/roblox-game-skill)   |
| 갱신     | 커밋 3개가 모두 2026-03-04. 그 뒤 갱신 없음                                           |
| 라이선스 | 없음(LICENSE 파일 없음). 기본 저작권이 적용되어 복제·수정·재배포 권리가 주어지지 않음 |
| 구성     | 라우터 SKILL.md 1개 + 참조 16개 + 장르 template 7개 + workflow 7개                    |

> "Auto-detects which server is available and adapts all workflows accordingly."
> — [roblox-game-skill README](https://github.com/brockmartin/roblox-game-skill)

연결된 MCP 서버를 보고 동작을 바꾼다는 뜻입니다. 커뮤니티 서버가 있으면 Full, 옛 공식 Rust 서버가 있으면 Standard, 둘 다 없으면 붙여 넣을 Luau 코드만 만드는 Offline으로 동작합니다.

> "**Never trust the client.** Every RemoteEvent payload is attacker-controlled."
> — [roblox-game-skill SKILL.md](https://github.com/brockmartin/roblox-game-skill/blob/main/SKILL.md)

skill 본문에 둔 상시 규칙입니다. Roblox에서 클라이언트가 보내는 RemoteEvent 값은 조작될 수 있으므로 서버에서 다시 검사해야 한다는 보안 원칙입니다.

- 🟡 skill이 감지하는 서버는 커뮤니티 서버와 보관된 옛 공식 서버입니다. 현재 Studio 내장 MCP(4.1)와 도구 이름이 달라 Full·Standard 판정이 맞지 않을 수 있습니다(미검증).
- 🔵 README의 설치 안내는 작성자 PC에 이미 설치되어 있다는 한 줄뿐입니다. 라이선스도 없으므로 내용을 참고하는 데 그치는 편이 안전합니다.

[⬆ 목차로 돌아가기](#목차)

## 5. Defold

### 5.1 indiesoftby/defold-agent-config

Defold 프로젝트에 복사해 쓰는 `AGENTS.md`와 skill 13개 묶음입니다. 저장소 스스로 연구 프로젝트라고 밝힙니다.

| 항목      | 내용                                                                                    |
|-----------|-----------------------------------------------------------------------------------------|
| 저장소    | [`indiesoftby/defold-agent-config`](https://github.com/indiesoftby/defold-agent-config) |
| 갱신      | 생성 2026-02-17, 마지막 push 2026-04-23, 릴리스 없음                                    |
| 라이선스  | README·`LICENSE.md`는 CC0 1.0 Universal. GitHub 표시는 NOASSERTION                      |
| 엔진 버전 | Defold 1.12.2 이상, skill 스크립트용 Python 3.11 이상                                   |

> "An example configuration of `AGENTS.md` and a set of skills (`.agents/`) for AI-assisted game development with the [Defold](https://defold.com) engine."
> — [defold-agent-config README](https://github.com/indiesoftby/defold-agent-config)

정체를 밝히는 첫 문장입니다. 완성 제품이 아니라, 내 프로젝트에 맞게 고쳐 쓰는 설정 예시입니다.

> "**Start from an existing project** — creating a complete game from scratch with an AI agent alone is unlikely to work well yet."
> — [defold-agent-config README](https://github.com/indiesoftby/defold-agent-config)

저장소가 밝힌 한계입니다. agent 혼자 처음부터 게임을 만드는 것은 아직 잘 되지 않으니, 이미 동작하는 프로젝트에 붙여 쓰라고 권합니다.

> "Builds the project using the running Defold editor, returns build errors, and launches the game if build succeeds."
> — [defold-project-build SKILL.md](https://github.com/indiesoftby/defold-agent-config/blob/main/.agents/skills/defold-project-build/SKILL.md)

빌드 skill의 설명입니다. skill이 실행 중인 Defold 편집기의 로컬 HTTP API(`/command/build`)를 불러 빌드하고, 오류를 받아 agent에게 돌려줍니다.

**skill 구성**

| 분류       | skill                                                                                                                                       |
|------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| 문서 조회  | `defold-api-fetch`, `defold-docs-fetch`, `defold-examples-fetch`, `defold-assets-search`                                                    |
| 편집 보조  | `defold-scripts-editing`, `defold-proto-file-editing`, `defold-shaders-editing`, `defold-native-extension-editing`, `defold-skill-maintain` |
| 프로젝트   | `defold-project-setup`(의존성 내려받기), `defold-project-build`                                                                             |
| 라이브러리 | `monarch-screen-setup`, `xmath-usage`                                                                                                       |

- 쓰는 법: `AGENTS.md`, `.agents/`, `.defignore`를 프로젝트 루트에 복사합니다. Claude Code는 `.agents/`를 `.claude/`로 바꾸고 문서 안 경로도 고칩니다.
- 🟠 `defold-project-setup`의 `fetch_deps.py`는 `game.project`에 적힌 의존성 주소의 zip을 내려받아 풉니다. 의존성 주소를 믿을 수 있는지가 전제입니다.
- 🟠 저장소 루트에 예시 프로젝트의 매니페스트 서명 키 파일(`manifest.private.der`)이 있습니다. 내 프로젝트에 복사해 쓰지 않습니다.
- 🔵 `.deps/`를 `.gitignore`에 넣으면 agent도 무시한다고 README가 경고합니다. 읽게 하려면 README의 예외 규칙과 권한 설정을 따릅니다.

[⬆ 목차로 돌아가기](#목차)

## 6. 비교와 선택 기준

| 도구                    | 엔진   | 공식   | 형태                   | 라이선스                  | 편집기 직접 조작   | 마지막 갱신 |
|-------------------------|--------|--------|------------------------|---------------------------|--------------------|-------------|
| Unity 공식 plugin       | Unity  | 예     | skill + Unity CLI      | Unity Companion           | 예(CLI)            | 2026-12-07  |
| Unity-MCP               | Unity  | 아니오 | MCP + CLI + skill 생성 | Apache-2.0(의존 PolyForm) | 예                 | 2026-12-03  |
| mcp-unity               | Unity  | 아니오 | MCP                    | MIT                       | 예                 | 2026-10-11  |
| UnityAgentClient        | Unity  | 아니오 | 편집기 연동(ACP)       | MIT                       | 일부               | 2025-11-05  |
| Unreal MCP              | Unreal | 예     | 편집기 내장 MCP        | 엔진 라이선스             | 예                 | UE 5.9 문서 |
| Epic Claude Code plugin | Unreal | 예     | skill + hook           | MIT                       | 예(MCP 경유)       | 2026-10-27  |
| Roblox Studio MCP       | Roblox | 예     | Studio 내장 MCP        | Roblox 약관               | 예                 | 2026-11-24  |
| roblox-brain            | Roblox | 아니오 | skill 23개             | MIT                       | 아니오(MCP와 함께) | 2026-12-02  |
| roblox-game-skill       | Roblox | 아니오 | skill 1개              | 없음                      | 아니오             | 2026-03-04  |
| defold-agent-config     | Defold | 아니오 | AGENTS.md + skill 13개 | CC0                       | 빌드만(HTTP)       | 2026-04-23  |

- **공식 도구가 있으면 먼저 씁니다.** Unity·Unreal·Roblox는 엔진 회사가 직접 지침과 도구를 냅니다. 엔진 버전이 바뀔 때 함께 따라올 가능성이 큽니다.
- **커뮤니티 도구는 공식이 못 채우는 부분에 더합니다.** 예를 들어 Roblox는 공식 MCP(조작)에 roblox-brain(틀리기 쉬운 사실)을 더하는 구성을 README가 직접 권합니다.
- **편집기를 직접 조작하는 도구는 권한부터 정합니다.** 임의 코드 실행 도구(Unity `csharp-exec`, Unreal `execute_tool_script`, Roblox `execute_luau`)가 있으므로, agent의 권한 확인을 끄지 않고 작업 전에 commit합니다.
- **유지 상태를 봅니다.** 갱신이 1년 가까이 멈춘 저장소는 엔진·규약 변화를 따라가지 못했을 수 있습니다.

[⬆ 목차로 돌아가기](#목차)

## 7. 보안과 라이선스 주의

| 항목            | 내용                                                                                                                      |
|-----------------|---------------------------------------------------------------------------------------------------------------------------|
| 로컬 포트       | Unreal MCP(8000)·mcp-unity(8090)·Unity-MCP 로컬 서버는 같은 컴퓨터의 프로세스가 접속할 수 있음. 공유 컴퓨터에서 쓰지 않음 |
| 원격 노출       | mcp-unity 원격 연결은 평문 `ws://`. Unreal MCP는 원격 사용을 전제로 하지 않음. 포트를 밖으로 열지 않음                    |
| 클라우드 중계   | Unity-MCP 기본값은 `ai-game.dev` 중계와 메타데이터 90일 기록. 회사 코드는 로컬 모드                                       |
| 권한 생략 모드  | Epic README는 plugin 사용 중 `--dangerously-skip-permissions`를 쓰지 말라고 권함. 다른 엔진에도 같은 원칙을 적용          |
| 버전 관리       | Unity·Epic 문서 모두 큰 작업 전 commit을 권함. 편집기에서 되돌릴 수 없는 변경이 있음                                      |
| 라이선스 없음   | roblox-game-skill은 LICENSE 파일이 없음. 참고만 하고 복제·재배포하지 않음                                                 |
| 비오픈소스 의존 | Unity-MCP의 RQL·Code-Exec는 PolyForm Shield. Unity 공식 plugin·skills는 Unity Companion License(Unity 의존 프로젝트용)    |

- 비밀 값(API 키·토큰)을 MCP 설정 파일이나 편집기 설정에 평문으로 남기지 않습니다. 방법은 [비밀 값 안전 스크립트 패턴](../../04_security/hardening/secret_safe_script_patterns.md)을 참고합니다.
- MCP 보안 점검 항목은 [MCP 프로토콜 가이드](../mcp_protocol_guide.md)에 있습니다.

[⬆ 목차로 돌아가기](#목차)

## 8. 미검증 항목

| 구분      | 내용                                                                       |
|-----------|----------------------------------------------------------------------------|
| 🟡 미검증 | 모든 도구의 설치·실행·편집기 연결을 직접 해 보지 않았습니다                |
| 🟡 미검증 | Unity 공식 plugin의 skill 수가 바뀐 시점(보도 29개, 현재 저장소 35개)      |
| 🟡 미검증 | roblox-game-skill이 Studio 내장 MCP를 올바르게 감지하는지                  |
| 🟡 미검증 | Unity-MCP가 생성하는 skill의 수와 내용, 클라우드 중계의 세부 수집 범위     |
| 🟡 미검증 | UnityAgentClient가 다른 컴퓨터에서 내장 MCP를 정상 등록하는지(소스 관찰만) |

[⬆ 목차로 돌아가기](#목차)

## 참고 자료

- Unity: [About Unity's plugin](https://docs.unity.com/en-us/ai/unity-plugin/about-unity-plugin), [Unity's plugin for Claude Code](https://docs.unity.com/en-us/ai/unity-plugin/claude-code), [unity-agent-plugin](https://github.com/Unity-Technologies/unity-agent-plugin), [Unity skills](https://github.com/Unity-Technologies/skills) — ★★★☆☆ (확인일 2026-12-08)
- Unreal: [Unreal MCP in Unreal Editor](https://dev.epicgames.com/documentation/unreal-engine/unreal-mcp-in-unreal-editor), [Epic Claude Code plugin](https://github.com/EpicGames/unreal-engine-skills-for-claude-code-plugin), [Unreal Engine 5.8 Released](https://forums.unrealengine.com/t/unreal-engine-5-8-released/2729274) — ★★★☆☆ (확인일 2026-12-08)
- Roblox: [Connect to the Roblox Studio MCP server](https://create.roblox.com/docs/studio/mcp) — ★★★☆☆ (확인일 2026-12-08)
- 커뮤니티: [Unity-MCP](https://github.com/IvanMurzak/Unity-MCP), [mcp-unity](https://github.com/CoderGamester/mcp-unity), [UnityAgentClient](https://github.com/nuskey8/UnityAgentClient), [roblox-brain](https://github.com/TabooHarmony/roblox-brain), [roblox-game-skill](https://github.com/brockmartin/roblox-game-skill), [defold-agent-config](https://github.com/indiesoftby/defold-agent-config) — ★★☆☆☆ (확인일 2026-12-08)
- [공식 참조 노트](../../_reference/game_dev_agent_skills_official_notes.md)
- [게임 제작 agent skill 개요](./game_dev_agent_skills_overview.md)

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
