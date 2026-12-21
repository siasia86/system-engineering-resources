# 게임 제작 agent skill 개요
<!-- reference: _reference/game_dev_agent_skills_official_notes.md -->

Claude Code·Codex 같은 coding agent로 게임을 만들 때 쓰는 skill과 MCP 연동을 한눈에 정리한 개요입니다. 무엇이 있는지, 서로 어떻게 다른지, 어떤 기준으로 고르고 어떤 순서로 들이면 되는지를 다룹니다. 도구별 자세한 인용·설치·주의 사항은 아래 여섯 문서에 있습니다. 2026-12-08에 엔진 공식 문서와 GitHub 저장소 30여 개를 확인한 조사 문서이며, 설치·실행해 본 결과는 아닙니다.

## 목차

| 섹션                                                                                                      |
|-----------------------------------------------------------------------------------------------------------|
| [1. 게임 제작 skill이란](#1-게임-제작-skill이란) / [2. skill·MCP·pipeline 차이](#2-skillmcppipeline-차이) |
| [3. 문서 지도](#3-문서-지도) / [4. 대표 도구 비교](#4-대표-도구-비교)                                     |
| [5. 고르는 기준과 도입 순서](#5-고르는-기준과-도입-순서) / [6. 공통 주의 사항](#6-공통-주의-사항)         |
| [7. 미검증 항목](#7-미검증-항목) / [참고 자료](#참고-자료)                                                |

---

## 1. 게임 제작 skill이란

skill은 agent가 필요할 때 읽는 지침 묶음입니다. 폴더 하나에 `SKILL.md`(이름·설명·본문)와 참조 문서·스크립트가 들어 있고, agent는 설명을 보고 지금 일에 맞는 skill을 골라 읽습니다. 다만 Codex CLI는 0.176.0부터 처음 skill 목록에 설명을 넣지 않고 이름과 위치만 주므로, Codex에서는 skill 이름이 작업을 드러내거나 skill을 직접 지정해야 합니다([Build skills](https://learn.chatgpt.com/docs/build-skills), 2026-12-21 확인). skill의 일반 구조와 호출 방식은 [Claude Code 확장 가이드](../claude/claude_code_extensions_guide.md)와 [Claude 스킬 고르기](../claude/claude_skills_selection_guide.md)에 있습니다.

게임 제작 skill이 따로 필요한 이유는 다음과 같습니다.

- **엔진 지식의 빈틈**: 모델은 일반 코드는 잘 쓰지만, 엔진 버전마다 바뀐 API, 조용히 실패하는 설정, 플랫폼 한도 같은 사실을 자주 틀립니다. 예를 들어 [roblox-brain](./unity_unreal_roblox_defold_agent_skills.md#42-tabooharmonyroblox-brain)은 모델이 틀리기 쉬운 사실만 골라 담았다고 밝힙니다.
- **결과 확인의 어려움**: 게임은 화면과 조작감으로 평가해야 하는데 agent는 화면을 직접 보지 못합니다. 그래서 많은 skill이 headless 캡처, 텍스트 판독, 독립 검토 agent 같은 확인 방법을 함께 줍니다.
- **에셋 일관성**: 이미지 모델에 스프라이트를 통째로 맡기면 프레임마다 모양이 달라집니다. 에셋 skill은 기준 이미지나 3D 가이드로 일관성을 잡습니다.
- **작업 순서**: 기획 → 회색 상자 → 구현 → 검증 → 다듬기처럼 사람 개발팀이 쓰는 순서를 agent에 줍니다.

한편 모델이 좋아지면서 skill이 얇아지는 흐름도 있습니다. [godogen](./godot_agent_skills.md#21-htdtgodogen) README는 초기의 계획 분해·단계별 workflow·채점 장치를 걷어 냈다고 적었습니다.

> "As models got better, each of those became something the agent does better on its own."
> — [godogen README](https://github.com/htdt/godogen)

모델이 스스로 잘하게 된 일은 skill에서 빼고, 모델이 모르는 사실과 도구만 남겼다는 뜻입니다. skill을 고르거나 직접 만들 때 무엇을 담을지 정하는 기준으로 삼을 만합니다. 같은 생각은 [하네스 엔지니어링](../harness_engineering.md) 문서에서도 다룹니다.

[⬆ 목차로 돌아가기](#목차)

## 2. skill·MCP·pipeline 차이

게임 제작 도구는 agent에 무엇을 주는지에 따라 네 가지로 나뉩니다.

| 형태        | agent에 주는 것                       | 장점                              | 대가                                        | 예                                                |
|-------------|---------------------------------------|-----------------------------------|---------------------------------------------|---------------------------------------------------|
| 지식 skill  | 사실·모범 사례·작업 절차              | 포트·권한 문제가 없고 붙이기 쉬움 | 설명이 매 세션 문맥을 씀, 실제 확인은 못 함 | GodotPrompter, roblox-brain, sakurai-skill        |
| skill + CLI | 지식과 headless 실행 스크립트         | 결과를 스스로 실행·캡처해 확인    | 쉘 권한 필요, 스크립트 검토 필요            | godogen, haxqer/godot-skill, Unity 공식 plugin    |
| MCP 서버    | 실행 중인 편집기·게임을 조작하는 도구 | 실시간 조작, 화면·상태 직접 확인  | 로컬 포트, 인증, 임의 코드 실행 위험        | Unreal MCP, Roblox Studio MCP, godot-mcp-pro      |
| pipeline    | 여러 역할 agent를 오래 돌리는 실행기  | 기획부터 시험까지 자동 반복       | 실행 시간·토큰이 큼, 무인 실행              | GodotMaker, Claude-Code-Game-Studios(Studio mode) |

두 형태를 함께 쓰는 구성이 흔합니다.
- Epic의 Claude Code plugin은 skill이 Unreal MCP 도구 사용법을 가르칩니다.
- IvanMurzak/Godot-MCP는 질의 문법을 skill로 줍니다.
- roblox-brain은 Roblox 공식 MCP와 함께 쓰라고 권합니다.

MCP 일반 구조와 보안 점검은 [MCP 프로토콜 가이드](../mcp_protocol_guide.md)에 있습니다.

[⬆ 목차로 돌아가기](#목차)

## 3. 문서 지도

```text
06_ai_tools/game_skills/
├── game_dev_agent_skills_overview.md        이 문서: 분류, 비교, 고르는 기준
├── game_studio_skill_bundles.md             범용 묶음 5개(template·라이브러리·플랫폼)
├── godot_agent_skills.md                    Godot skill 4개, pipeline 1개, MCP 3개
├── unity_unreal_roblox_defold_agent_skills.md  엔진 공식 도구와 Unity·Roblox·Defold 커뮤니티 도구
├── game_asset_agent_skills.md               스프라이트·픽셀·가짜 3D·VFX·Blender skill 6개
├── blender_mcp_and_art_skills.md            Blender MCP·아트 skill·3D 생성 연동·Sculta 17개
└── web_and_design_game_skills.md            브라우저 3D 게임·소설 각색·기획 지식 skill 3개
```

| 이런 경우                                | 볼 문서                                                                    |
|------------------------------------------|----------------------------------------------------------------------------|
| 엔진 회사의 공식 도구가 있는지 알고 싶다 | [Unity·Unreal·Roblox·Defold](./unity_unreal_roblox_defold_agent_skills.md) |
| 새 게임을 처음부터 agent와 만들고 싶다   | [범용 skill 묶음](./game_studio_skill_bundles.md)                          |
| Godot 프로젝트에 붙이고 싶다             | [Godot](./godot_agent_skills.md)                                           |
| 스프라이트·이펙트·3D 에셋을 만들고 싶다  | [에셋](./game_asset_agent_skills.md)                                       |
| Blender를 agent로 조작하고 싶다          | [Blender MCP·아트 skill](./blender_mcp_and_art_skills.md)                  |
| 웹 게임, 원작 각색, 기획 검토가 필요하다 | [웹 게임·기획](./web_and_design_game_skills.md)                            |
| 출처·버전·라이선스 원자료를 보고 싶다    | [참조 노트](../../_reference/game_dev_agent_skills_official_notes.md)      |

[⬆ 목차로 돌아가기](#목차)

## 4. 대표 도구 비교

엔진별 공식 도구와 갈래별 대표 도구만 골랐습니다. 전체 목록과 수치는 [참조 노트](../../_reference/game_dev_agent_skills_official_notes.md) 3절에 있습니다.

| 도구                         | 갈래      | 공식   | 형태             | 대상 엔진          | 라이선스             | 지원 agent           |
|------------------------------|-----------|--------|------------------|--------------------|----------------------|----------------------|
| Unity 공식 plugin            | 엔진 공식 | 예     | skill + CLI      | Unity 6+           | Unity Companion      | Claude Code·Codex 등 |
| Unreal MCP + Epic plugin     | 엔진 공식 | 예     | MCP + skill      | Unreal(실험)       | 엔진 라이선스·MIT    | MCP client 전반      |
| Roblox Studio MCP            | 엔진 공식 | 예     | 내장 MCP         | Roblox Studio      | Roblox 약관          | 빠른 연결 7개        |
| Claude-Code-Game-Studios     | 범용      | 아니오 | template         | 브라우저·여러 엔진 | MIT                  | Claude Code          |
| awesome-gamedev-agent-skills | 범용      | 아니오 | skill 라이브러리 | 12개 엔진          | Apache-2.0           | 여러 도구            |
| GodotPrompter                | Godot     | 아니오 | 지식 skill       | Godot 4.3+         | MIT                  | Claude Code 등       |
| godot-mcp-pro                | Godot     | 아니오 | MCP              | Godot 4.4+         | addon MIT, 서버 독점 | MCP client 전반      |
| roblox-brain                 | Roblox    | 아니오 | 지식 skill       | Roblox Studio      | MIT                  | 여러 도구            |
| spritecast                   | 에셋      | 아니오 | skill + 생성     | Godot·Unity·Phaser | MIT                  | Claude Code          |
| blender-skills               | 에셋      | 아니오 | skill + CLI/MCP  | 내보내기 6종       | MIT                  | 6개 도구             |
| novel-to-game                | 기획·웹   | 아니오 | skill pipeline   | 웹·모바일·미니게임 | MIT                  | Claude Code·Codex 등 |

[⬆ 목차로 돌아가기](#목차)

## 5. 고르는 기준과 도입 순서

### 고르는 기준

1. **공식 도구가 있으면 먼저 씁니다.** Unity·Unreal·Roblox는 엔진 회사가 skill이나 MCP를 직접 냅니다. 엔진 버전이 바뀔 때 함께 따라올 가능성이 큽니다.
2. **지식 skill부터 붙입니다.** 포트·권한 문제가 없고 기존 작업 방식에 바로 더할 수 있습니다.
3. **확인 수단이 있는지 봅니다.** 스크린샷, 텍스트 판독, 독립 검토, 블라인드 플레이 같은 확인 방법이 없는 skill은 "실행됨"과 "잘 동작함"을 구분하지 못합니다.
4. **문맥 비용을 따집니다.** skill이 많을수록 매 세션 설명이 문맥에 올라갑니다. router 하나와 쓰는 엔진 묶음만 설치하라는 권고가 여러 저장소에 있습니다.
5. **유지 상태와 라이선스를 봅니다.** 1년 가까이 갱신이 없거나 라이선스가 없는 저장소는 참고만 합니다.

### 도입 순서(권장)

1. 버전 관리가 있는 프로젝트에서 시작하고, 큰 작업 전에 commit합니다. Unity·Epic 문서 모두 같은 권고를 합니다.
2. 지식 skill을 project 범위로 설치하고, 프로젝트 지침 파일(`AGENTS.md`·`CLAUDE.md`)에 언제 그 skill을 읽을지 적습니다. 설치만으로는 agent가 skill을 건너뛸 수 있습니다.

   > "Agents often skip installed skills on quick edits."
   > — [roblox-brain README](https://github.com/TabooHarmony/roblox-brain)

3. 결과 확인 수단(headless 캡처, 시험)을 붙입니다.
4. 실시간 조작이 필요할 때만 MCP 서버를 켭니다. 로컬 전용, 인증, 임의 코드 실행 도구의 승인 유지를 먼저 정합니다.
5. 유료 생성 도구는 비용 상한을 지시하고, 쓴 모델과 프롬프트를 기록합니다.
6. 무인 pipeline은 마지막에, 격리된 폴더에서 시험합니다.

[⬆ 목차로 돌아가기](#목차)

## 6. 공통 주의 사항

| 항목           | 내용                                                                                                                                      |
|----------------|-------------------------------------------------------------------------------------------------------------------------------------------|
| 임의 코드 실행 | Unity `csharp-exec`, Unreal `execute_tool_script`, Roblox `execute_luau`, Godot `execute_editor_script` 등. 승인 확인을 끄지 않음         |
| 로컬 포트      | 편집기 MCP는 대부분 인증 없는 로컬 포트. 공유 컴퓨터에서 쓰지 않고 밖으로 열지 않음                                                       |
| 자동 실행      | hook, 하루 1회 업데이트 조회, 24시간 자동 업데이트(opengame) 등. 끄는 방법을 먼저 확인                                                    |
| 클라우드 중계  | Unity-MCP·Godot-MCP 기본값은 클라우드 중계와 메타데이터 기록. 회사 코드는 로컬 모드                                                       |
| 비용           | 생성 API는 호출당 과금, 무인 pipeline은 실행 시간이 큼. 비용 상한을 지시                                                                  |
| 라이선스       | AGPL·LGPL·BUSL·독점 서버·라이선스 없음이 섞여 있음. 사내 배포 전에 각 저장소를 확인([라이선스 가이드](../../license_guide.md))            |
| 생성물 권리    | 생성 모델 약관을 따름. 남의 그림·원작·영상을 쓸 때는 권리를 먼저 확인                                                                     |
| 비밀 값        | API 키·token을 설정 파일에 평문으로 남기지 않음([비밀 값 안전 스크립트 패턴](../../04_security/hardening/secret_safe_script_patterns.md)) |

- 🟠 게임 해킹·역공학용 MCP(`1llu50ry/Decompile`)와 남의 PC 게임 모드 제작용 저장소(`rehan-remade/universal-modder`)는 별 수가 많지만 이 문서 묶음에서 다루지 않았습니다. 게임 이용 약관이나 치트 방지 정책과 부딪힐 수 있는 용도이기 때문입니다.
- 🔵 README의 평가 수치(스킬 선택 정확도, 통과율, 토큰 절감)는 모두 저장소 자체 측정입니다.

[⬆ 목차로 돌아가기](#목차)

## 7. 미검증 항목

| 구분      | 내용                                              |
|-----------|---------------------------------------------------|
| 🟡 미검증 | 이 묶음의 모든 도구를 설치·실행해 보지 않았습니다 |
| 🟡 미검증 | Godot 공식 기관의 agent 도구(찾지 못함)           |
| 🟡 미검증 | 각 저장소와 `npx skills` CLI의 원격 수집 여부     |
| 🟡 미검증 | 생성 비용 실측, 생성물 권리                       |
| 🟡 미검증 | 저장소 자체 평가 수치                             |

도구별 미검증 항목은 각 문서의 마지막 절에 있습니다.

[⬆ 목차로 돌아가기](#목차)

## 참고 자료

- 엔진 공식: [Unity's plugin](https://docs.unity.com/en-us/ai/unity-plugin/about-unity-plugin), [Unreal MCP](https://dev.epicgames.com/documentation/unreal-engine/unreal-mcp-in-unreal-editor), [Roblox Studio MCP](https://create.roblox.com/docs/studio/mcp) — ★★★☆☆ (확인일 2026-12-08)
- [공식 참조 노트](../../_reference/game_dev_agent_skills_official_notes.md)
- [Agent Skills 규격 참조 노트](../../_reference/agent_skills_spec_official_notes.md)
- [Claude 스킬 고르기](../claude/claude_skills_selection_guide.md), [Codex 스킬 목록](../codex/codex_skills_catalog.md)
- [MCP 프로토콜 가이드](../mcp_protocol_guide.md)
- [하네스 엔지니어링](../harness_engineering.md)
- 게임 테스트: [게임 테스트 문서](../../01_fundamentals/cs/game_testing/README.md)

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
