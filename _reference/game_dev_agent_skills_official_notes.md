---
name: game-dev-agent-skills-official-notes
description: 게임 제작용 coding agent skill·MCP 연동(엔진 공식 Unity·Unreal·Roblox와 커뮤니티 저장소 30개)의 공식 문서·GitHub 저장소 기반 참조 노트. 판·라이선스·구성 수·주의 사항과 확인 방법.
tags:
  - ai-tools
  - coding-agent
  - agent-skills
  - game-development
  - mcp
  - unity
  - unreal
  - roblox
  - godot
last_checked: 2026-12-02
sources:
  - https://docs.unity.com/en-us/ai/unity-plugin/about-unity-plugin
  - https://docs.unity.com/en-us/ai/unity-plugin/claude-code
  - https://github.com/Unity-Technologies/unity-agent-plugin
  - https://github.com/Unity-Technologies/skills
  - https://dev.epicgames.com/documentation/unreal-engine/unreal-mcp-in-unreal-editor
  - https://github.com/EpicGames/unreal-engine-skills-for-claude-code-plugin
  - https://create.roblox.com/docs/studio/mcp
  - https://github.com/Roblox/studio-rust-mcp-server
  - https://github.com/Donchitos/Claude-Code-Game-Studios
  - https://github.com/gamedev-skills/awesome-gamedev-agent-skills
  - https://github.com/MRCalderon3D/everything-game-dev-code
  - https://github.com/nexu-io/opengame
  - https://github.com/Yuki001/game-dev-skills
  - https://github.com/htdt/godogen
  - https://github.com/jame581/GodotPrompter
  - https://github.com/thedivergentai/Game-Dev-Agentic-Skills
  - https://github.com/haxqer/godot-skill
  - https://github.com/RandallLiuXin/GodotMaker
  - https://github.com/youichi-uda/godot-mcp-pro
  - https://github.com/IvanMurzak/Godot-MCP
  - https://github.com/ee0pdt/Godot-MCP
  - https://github.com/IvanMurzak/Unity-MCP
  - https://github.com/CoderGamester/mcp-unity
  - https://github.com/nuskey8/UnityAgentClient
  - https://github.com/TabooHarmony/roblox-brain
  - https://github.com/brockmartin/roblox-game-skill
  - https://github.com/indiesoftby/defold-agent-config
  - https://github.com/aldegad/sprite-gen
  - https://github.com/mankidev/codixel
  - https://github.com/Sunghwan0112/spritecast
  - https://github.com/danielwh2/sprite-stacking
  - https://github.com/kanaworksai-hue/effekseer-vfx-skill
  - https://github.com/EL4CTEO/blender-skills
  - https://github.com/op7418/guizang-game-skill
  - https://github.com/zenstory-ai/novel-to-game
  - https://github.com/kociden/sakurai-skill
---

# 게임 제작 agent skill 참조 노트

## 1. 확인 범위

2026-12-02에 다음을 확인했습니다.

- 엔진 공식 자료: Unity·Epic·Roblox 공식 문서 원문(Markdown·HTML)과 공식 GitHub 저장소.
- 커뮤니티 저장소: GitHub API(`gh api`)로 저장소 정보·최신 릴리스·README·`SKILL.md` 목록·LICENSE를 읽기 전용으로 받았습니다. 후보는 GitHub 저장소 검색(별 수 순)으로 골랐습니다.
- 인용: 문서에 옮긴 영어 원문은 받은 원본 파일과 글자 단위로 대조했습니다(`grep -F`). 중국어·일본어 원문은 옮기지 않고 한국어로 풀었습니다.
- 하지 않은 것: 설치, 스크립트 실행, 편집기 연결, 생성 API 호출, 비용 실측.

별 수·판은 확인 시점 값이며 빠르게 바뀝니다. 저장소 본문 분석 일부는 하위 조사 agent가 원문을 읽고 정리한 것을 표본 대조로 확인했습니다.

## 2. 엔진 공식 자료

| 엔진   | 자료                                                    | 판·상태                                        | 라이선스                                    | 확인한 핵심                                                                    |
|--------|---------------------------------------------------------|------------------------------------------------|---------------------------------------------|--------------------------------------------------------------------------------|
| Unity  | `Unity-Technologies/unity-agent-plugin`                 | v0.1.10-beta(2026-11-16), 문서 갱신 2026-11-17 | Unity Companion License(GitHub NOASSERTION) | 라우터 skill `using-unity` 1개 + `references/` 하위 skill 33개, Unity 6.0 이상 |
| Unity  | `Unity-Technologies/skills`                             | 마지막 push 2026-12-01                         | Unity Companion License                     | SKILL.md 37개. Claude Code·Codex는 plugin 사용을 권함                          |
| Unreal | Unreal MCP(편집기 plugin)                               | Experimental, UE 5.9 문서로 확인               | 엔진 라이선스                               | 로컬 HTTP `127.0.0.1:8000/mcp`, 인증 없음, Tools·Resources 지원                |
| Unreal | `EpicGames/unreal-engine-skills-for-claude-code-plugin` | 마지막 push 2026-10-27, 별 2,056               | MIT                                         | `claude-plugins-official` 배포, SKILL.md 3개, SessionStart hook                |
| Roblox | Roblox Studio MCP 서버                                  | 문서 갱신 2026-12-01                           | Roblox 약관                                 | Studio 내장, stdio, 빠른 연결 7개 client                                       |
| Roblox | `Roblox/studio-rust-mcp-server`                         | 보관(archived), 마지막 push 2026-04-03         | MIT                                         | 옛 참조 구현                                                                   |
| Godot  | 없음                                                    | -                                              | -                                           | 공식 agent 도구를 찾지 못함                                                    |

- 🔵 [2차 자료] Unity plugin 발표 보도는 2026-09-09 발표와 "29 built-in engine skills"를 적었습니다. 저장소 트리 기준 현재 하위 skill은 33개입니다.
- 🔵 [2차 자료] Unreal MCP가 UE 5.8(2026-06-17)에 처음 들어갔다는 보도가 있습니다. Epic 릴리스 노트는 직접 확인하지 않았습니다.
- 🔵 Unity의 Claude Code 설치 문서에는 Claude Code를 "Third Party Product"로 보는 면책 고지가 붙어 있습니다.

## 3. 커뮤니티 저장소 정보 (2026-12-02)

| 분류      | 저장소                                        | 별     | 라이선스(GitHub 표시 → 실제)       | 최신 릴리스         | 마지막 push | SKILL.md(실측) |
|-----------|-----------------------------------------------|--------|------------------------------------|---------------------|-------------|----------------|
| 범용      | `Donchitos/Claude-Code-Game-Studios`          | 41,751 | MIT                                | v1.3.0(2026-11-09)  | 2026-11-09  | 78             |
| 범용      | `gamedev-skills/awesome-gamedev-agent-skills` | 12,811 | Apache-2.0                         | v2.0.0(2026-11-11)  | 2026-11-30  | 80             |
| 범용      | `MRCalderon3D/everything-game-dev-code`       | 114    | MIT                                | 없음                | 2026-11-06  | 109            |
| 범용      | `nexu-io/opengame`                            | 4,777  | Apache-2.0(+제3자)                 | 없음                | 2026-12-02  | 433(게임 2~3)  |
| 범용      | `Yuki001/game-dev-skills`                     | 134    | 없음                               | 없음                | 2026-11-09  | 22             |
| Godot     | `htdt/godogen`                                | 7,479  | MIT                                | 없음                | 2026-11-21  | 2              |
| Godot     | `jame581/GodotPrompter`                       | 1,013  | MIT                                | v1.18.0(2026-11-29) | 2026-12-01  | 59(배포)       |
| Godot     | `thedivergentai/Game-Dev-Agentic-Skills`      | 1,021  | LGPL-3.0                           | 없음                | 2026-10-16  | 184            |
| Godot     | `haxqer/godot-skill`                          | 259    | MIT                                | v0.5.0(2026-09-23)  | 2026-09-23  | 1              |
| Godot     | `RandallLiuXin/GodotMaker`                    | 568    | NOASSERTION → BUSL 1.1             | v1.1.0(2026-09-11)  | 2026-10-23  | 41             |
| Godot MCP | `youichi-uda/godot-mcp-pro`                   | 650    | NOASSERTION → addon MIT, 서버 독점 | v1.18.1(2026-12-01) | 2026-12-01  | 0              |
| Godot MCP | `IvanMurzak/Godot-MCP`                        | 396    | Apache-2.0(의존 PolyForm Shield)   | v0.45.1(2026-12-02) | 2026-12-02  | 0(생성 방식)   |
| Godot MCP | `ee0pdt/Godot-MCP`                            | 624    | MIT                                | 없음                | 2025-03-19  | 0              |
| Unity     | `IvanMurzak/Unity-MCP`                        | 4,760  | Apache-2.0(의존 PolyForm Shield)   | 2.0.1(2026-12-02)   | 2026-12-02  | 0(생성 방식)   |
| Unity     | `CoderGamester/mcp-unity`                     | 2,021  | MIT                                | 1.5.0(2026-09-03)   | 2026-10-11  | 0              |
| Unity     | `nuskey8/UnityAgentClient`                    | 288    | MIT                                | v0.1.0(2025-11-05)  | 2025-11-05  | 0              |
| Roblox    | `TabooHarmony/roblox-brain`                   | 233    | MIT                                | v3.0.1(2026-12-02)  | 2026-12-02  | 23             |
| Roblox    | `brockmartin/roblox-game-skill`               | 544    | 없음                               | 없음                | 2026-03-04  | 1              |
| Defold    | `indiesoftby/defold-agent-config`             | 110    | NOASSERTION → CC0 1.0              | 없음                | 2026-04-23  | 13             |
| 에셋      | `aldegad/sprite-gen`                          | 4,432  | Apache-2.0                         | v4.4.0(2026-11-26)  | 2026-12-01  | 1              |
| 에셋      | `mankidev/codixel`                            | 315    | MIT                                | 없음                | 2026-11-02  | 1              |
| 에셋      | `Sunghwan0112/spritecast`                     | 616    | MIT                                | 없음                | 2026-12-01  | 1              |
| 에셋      | `danielwh2/sprite-stacking`                   | 1,384  | MIT                                | 없음                | 2026-11-28  | 1              |
| 에셋      | `kanaworksai-hue/effekseer-vfx-skill`         | 198    | MIT                                | 없음                | 2026-10-29  | 2              |
| 에셋      | `EL4CTEO/blender-skills`                      | 4,234  | MIT                                | v1.3.5(2026-12-01)  | 2026-12-01  | 28             |
| 웹·기획   | `op7418/guizang-game-skill`                   | 546    | AGPL-3.0                           | 없음                | 2026-11-11  | 1              |
| 웹·기획   | `zenstory-ai/novel-to-game`                   | 1,325  | MIT                                | v0.9.0(2026-11-15)  | 2026-11-27  | 5              |
| 웹·기획   | `kociden/sakurai-skill`                       | 797    | 없음                               | 없음                | 2026-11-12  | 1              |

- SKILL.md 수는 저장소 트리의 `SKILL.md` 경로 수입니다. 관리용·시험용 SKILL.md를 뺀 배포 수와 다를 때는 표에 배포 수를 적고 본문에 설명했습니다(GodotPrompter 전체 96개 중 배포 59개, GodotMaker 목록 43줄 중 SKILL.md 41개).
- "생성 방식"은 저장소에 SKILL.md가 없고 편집기나 CLI가 사용자 프로젝트에 skill을 생성하는 구조입니다.

## 4. 확인 사항

### 라이선스 판정

- GitHub 표시가 NOASSERTION인 저장소는 LICENSE 원문을 열어 실제 조건을 확인했습니다. GodotMaker는 BUSL 1.1(각 판 배포 4년 뒤 Apache-2.0 전환, 경쟁 workflow·서비스 제공 금지), godot-mcp-pro는 MIT 본문 뒤에 서버 독점 문단이 붙은 혼합, defold-agent-config는 CC0 이름과 주소만 있는 짧은 파일입니다. GitHub 판별 내부 이유는 확인하지 못했습니다.
- LICENSE 파일이 없는 저장소(Yuki001, brockmartin, sakurai-skill)는 GitHub license API가 404 또는 null을 돌려주었습니다.
- Unity-MCP·Godot-MCP의 의존 라이브러리 RQL·Code-Exec는 PolyForm Shield 1.0.0이라고 README가 밝힙니다.

### 보안 관련 원문

- Unreal MCP 문서: 같은 컴퓨터 연결만 받고, 인증이 없으며, 원격 사용을 전제로 하지 않음. Origin 허용 목록으로 DNS rebinding을 막음.
- Epic plugin README: "Localhost is not a trust boundary", `execute_tool_script`의 임의 Python 실행, `--dangerously-skip-permissions` 사용 자제.
- Roblox 문서: 연결한 client가 열린 place를 읽고 고칠 수 있으므로 믿을 수 있는 client만 연결.
- Unity plugin README: agent가 스크립트·장면·에셋을 직접 고치고, Unity CLI가 있으면 편집기에서 C#을 실행.
- godot-mcp-pro SECURITY.md: 연결에 기본 인증 없음, 스크립트 차단은 사고 방지일 뿐 보안 통제가 아님.
- Unity-MCP·Godot-MCP README: 로컬 기본 인증 `none`, 클라우드 중계 기본값과 메타데이터 기록.

### 제외한 저장소

GitHub 검색에서 별 수가 많았지만 게임 "제작" skill로 보지 않아 본문에서 다루지 않은 저장소입니다. 이 노트의 다른 저장소와 달리 GitHub 검색 결과의 설명만 확인했습니다.

| 저장소                          | 검색 결과 설명(요지)                         | 제외 이유                                      |
|---------------------------------|----------------------------------------------|------------------------------------------------|
| `1llu50ry/Decompile`            | 게임 해킹·역공학용 MCP 서버                  | 이용 약관·치트 방지 정책과 충돌할 수 있는 용도 |
| `rehan-remade/universal-modder` | 거의 모든 PC 게임의 모드를 만드는 skill·도구 | 남의 게임 수정, 약관·치트 방지 정책 확인 필요  |
| `Agentshire/Agentshire`         | agent를 게임 마을의 NPC로 보여 주는 plugin   | 게임 제작 도구가 아님                          |
| `iamlukethedev/Hermes3D`        | agent 기반 3D 엔진                           | skill이 아니라 엔진                            |

### 미확인

- 엔진 공식 도구의 실제 동작(설치·연결 시험 없음).
- 각 저장소와 `npx skills` CLI의 원격 수집 여부.
- 생성 API 비용 실측과 생성물 권리(각 서비스 약관).
- README의 평가 수치(예: 98.7%, 통과율)와 "tested" 주장.
- Godot 공식 기관의 agent 도구 관련 입장.

## 5. 적용 범위와 제한

- 기능 설명은 각 문서·README의 내용이며 평가 수치는 독립 검증하지 않았습니다.
- 설치 명령은 원문 그대로 옮겼고 실행하지 않았습니다. `curl | sh`·`npx`·plugin 설치는 실행 전에 내용과 출처를 확인합니다.
- 별 수·판·skill 수는 수시로 바뀌므로 인용할 때 확인일을 함께 적습니다.
