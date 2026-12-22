# Blender MCP와 게임 아트 skill
<!-- reference: _reference/blender_game_art_official_notes.md -->

AI coding agent(Claude Code, Codex 등)로 Blender를 다뤄 게임 아트(3D 모델, 맵, 소품, 이펙트, 리깅·애니메이션)를 만드는 도구 17개를 정리합니다. 도구는 세 갈래입니다. Blender를 원격 조작하는 MCP 서버, 작업 절차를 알려 주는 skill, 3D 생성 서비스를 Blender에 붙이는 애드온입니다. 17개 중 1개는 Blender 대신 코드로 모델링하는 엔진입니다(5절). 2026-12-08에 GitHub API와 공식 페이지로 확인하고 2026-12-21에 GitHub 저장소의 별·라이선스·최근 갱신을 다시 확인한 조사 문서이며, 설치·실행·생성해 본 결과는 아닙니다.

- 전체 분류는 [게임 제작 agent skill 개요](./game_dev_agent_skills_overview.md), 스프라이트·VFX skill은 [게임 에셋 제작 agent skill](./game_asset_agent_skills.md)에 있습니다.
- Blender 자체 작업 흐름은 [게임 맵·아이템 제작 흐름](../../08_art/blender/blender_game_asset_workflow.md), [게임 이펙트 리소스](../../08_art/blender/blender_game_vfx.md), [게임 캐릭터 동작](../../08_art/blender/blender_game_character_motion.md)에 있습니다.

## 목차

| 섹션                                                                                                                                |
|-------------------------------------------------------------------------------------------------------------------------------------|
| [1. 세 갈래](#1-세-갈래) / [2. Blender MCP 서버](#2-blender-mcp-서버) / [3. 아트 skill](#3-아트-skill)                              |
| [4. 3D 생성 서비스 연동](#4-3d-생성-서비스-연동) / [5. Blender 없이 코드로 모델링하는 엔진](#5-blender-없이-코드로-모델링하는-엔진) |
| [6. 보안](#6-보안) / [7. 고르는 기준](#7-고르는-기준) / [8. 미검증 항목](#8-미검증-항목) / [참고 자료](#참고-자료)                  |

---

## 1. 세 갈래

| 갈래             | 하는 일                                                       | 예                                       |
|------------------|---------------------------------------------------------------|------------------------------------------|
| MCP 서버         | agent가 열려 있는 Blender에 명령을 보내 장면을 읽고 고침      | 공식 Blender Lab MCP, mcp-for-blender    |
| skill            | Blender 작업 절차·API 규칙을 agent에게 알려 줌(문서·스크립트) | blender-skills, character-factory-skills |
| 생성 서비스 연동 | 텍스트·이미지로 3D 모델을 만들어 Blender로 가져옴             | Meshy MCP, Tripo MCP, Hunyuan3D 애드온   |

- skill과 MCP는 함께 쓰는 경우가 많습니다. skill이 "무엇을 어떤 순서로"를 알려 주고, MCP가 실제 Blender를 움직입니다.
- 맵·레벨 배치만 전문으로 하는 신뢰할 만한 skill은 찾지 못했습니다. blender-skills와 blender-mcp-bridge가 장면·건축 배치를 일부 다룹니다.
- Anthropic 공식 skills 저장소([anthropics/skills](https://github.com/anthropics/skills))에는 Blender·3D 게임 아트 skill이 없습니다(확인일 2026-12-08). 예술 관련은 2D·웹용(`algorithmic-art`, `canvas-design` 등)뿐입니다.

[⬆ 목차로 돌아가기](#목차)

---

## 2. Blender MCP 서버

| 저장소                                    | 설명                                                                | 라이선스   | 최근 갱신                              | 별     | 임의 Python 실행                  |
|-------------------------------------------|---------------------------------------------------------------------|------------|----------------------------------------|--------|-----------------------------------|
| [lab/blender_mcp][lab] (Blender Lab 공식) | Python API 자연어 조작, API 문서 검색, 화면 캡처                    | GPL-3.0+   | v1.0.3 (2026-09-11), commit 2026-09-29 | 42     | 있음                              |
| [ahujasid/mcp-for-blender][ahu]           | 가장 널리 쓰이는 커뮤니티 MCP. 장면 조작, 에셋 가져오기, AI 3D 생성 | GPL-3.0    | 2026-12-16 push                        | 40,381 | 있음(`execute_blender_code`)      |
| [EL4CTEO/rust-blender-mcp][rust]          | Rust 구현, 모델링·재질·UV·베이크·애니메이션·렌더·내보내기 도구 21개 | Apache-2.0 | v0.6.0 (2026-12-18)                    | 1,671  | 정책으로 제한, `--exec off` 가능  |
| [dcc-mcp/dcc-mcp-blender][dcc]            | DCC-MCP 생태계의 Blender용, 메시·UV·리깅·재질·렌더 도구             | MIT        | v0.2.34 (2026-12-21)                   | 92     | 있음(`execute_python`, 끄기 가능) |
| [bpy-dev/blender-mcp][bpy]                | 공식 Lab MCP의 독립 확장판, standalone bpy 지원                     | GPL-3.0    | 2026-11-26 push                        | 105    | 있음(`execute_blender_code`)      |
| [seehiong/blender-mcp-bridge][bridge]     | 도구 93개(모델링·스컬프팅·건축·재질), 여러 LLM 녹화·재생 편집기     | MIT        | v0.1.4 (2026-09-13)                    | 165    | 미확인                            |

- `ahujasid/blender-mcp`는 공식 서버와 헷갈리지 않도록 `ahujasid/mcp-for-blender`로 이름이 바뀌었습니다(옛 주소는 넘어감). Blender Foundation과는 무관한 커뮤니티 도구입니다.
- 공식 Lab MCP는 blender.org의 Lab 페이지에서 안내하며, 저장소는 GitHub가 아니라 projects.blender.org에 있습니다. 지원하는 최소 Blender 버전은 출처마다 달라 미확인입니다.
- mcp-for-blender는 Poly Haven, Sketchfab, Poly Pizza 에셋 가져오기와 Meshy·Tripo·Hyper3D Rodin·Hunyuan3D·World Labs 생성 경로를 함께 제공합니다. 일부 생성 경로는 유료입니다. 원격 측정(telemetry)이 있으며 `disable_telemetry`로 끕니다.

[⬆ 목차로 돌아가기](#목차)

---

## 3. 아트 skill

| 저장소                                             | 설명                                                                    | 라이선스 | 최근 갱신           | 별    | 외부 유료 API        |
|----------------------------------------------------|-------------------------------------------------------------------------|----------|---------------------|-------|----------------------|
| [EL4CTEO/blender-skills][bs]                       | Blender 5.x 작업 전체(모델링·UV·PBR·베이크·리깅·애니메이션·내보내기·QA) | MIT      | v2.1.1 (2026-12-16) | 6,961 | 없음(확인 범위)      |
| [kanaworksai-hue/effekseer-vfx-skill][efk]         | 실시간 게임 VFX, Effekseer 효과와 플립북, Godot·Unity 재생              | MIT      | 2026-10-29 push     | 257   | 플립북 경로에서 선택 |
| [luccacerfz/character-factory-skills][cf]          | 캐릭터 기획 → Tripo 생성 → Rigify 리깅·애니메이션 → Unity prefab        | MIT      | 2026-12-05 push     | 59    | 있음(Tripo)          |
| [SamuelAsherRivello/ai-skills-blender][sar]        | 3D 에셋 생성·다듬기·렌더(공식 Lab MCP 기반)                             | MIT      | 2026-10-23 push     | 19    | 없음(확인 범위)      |
| [ProfRino/Blender-MCP-Assembly-Skill][asm]         | MCP 모델링 품질: 부품 연결 계획, 크기·회전 오류 방지, 겹침 점검         | 없음     | v1.0.0 (2026-05-25) | 122   | 없음                 |
| [ig-shadow-walker/BlenderXAlpha-3DGenSkill][alpha] | 장면 설명 → Alpha3D 생성 → Blender MCP로 배치                           | MIT      | 2026-07-21 push     | 35    | 있음(Alpha3D)        |

- blender-skills와 effekseer-vfx-skill의 원문 인용과 풀이는 [게임 에셋 제작 agent skill](./game_asset_agent_skills.md) 3·4절에 있습니다.
- character-factory-skills는 캐릭터 생성부터 리깅·동작·엔진 배치까지 한 흐름으로 묶고 검토 agent를 둡니다. Unity 전용이며 Tripo 크레딧이 필요합니다.
- Blender-MCP-Assembly-Skill은 라이선스 파일이 없어 재사용 조건이 불분명합니다. 방식만 참고합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 4. 3D 생성 서비스 연동

| 저장소                                 | 설명                                                         | 라이선스              | 최근 갱신           | 비용·실행 위치                                     |
|----------------------------------------|--------------------------------------------------------------|-----------------------|---------------------|----------------------------------------------------|
| [meshy-dev/meshy-mcp-server][meshy]    | Meshy 공식 MCP: 텍스트·이미지 → 3D, 텍스처, 리깅, 애니메이션 | MIT                   | v0.7.0 (2026-12-14) | Meshy 크레딧 사용(무료 플랜 연결 가능)             |
| [Tripo-Developer/tripo-mcp][tripo]     | Tripo 공식 MCP, 결과를 Tripo Blender 애드온으로 가져옴       | MIT                   | 2025-04-14 push     | Tripo API. README에 alpha 표기, 1년 넘게 갱신 없음 |
| [Tencent-Hunyuan/Hunyuan3D-2][hy]      | 공식 Hunyuan3D 2.0 Blender 애드온(`blender_addon.py`)        | Tencent 자체 라이선스 | 2025-10-28 push     | 직접 띄운 로컬 GPU 서버                            |
| [FishWoWater/trellis_blender][trellis] | TRELLIS·TRELLIS.2 Blender 플러그인, 내장 MCP 서버            | 표기 없음             | 2025-12-29 push     | 직접 띄운 TRELLIS API 서버                         |

- 생성 모델로 만든 결과물의 권리와 상업 사용 조건은 각 서비스 약관을 따릅니다. 출시 전에 쓴 서비스와 생성 시점을 기록해 둡니다.
- 🟠 Hunyuan3D-2 라이선스(TENCENT HUNYUAN 3D 2.0 COMMUNITY LICENSE)는 사용 지역(Territory)에서 유럽연합·영국·한국을 뺍니다. 원문은 "THIS LICENSE AGREEMENT DOES NOT APPLY IN THE EUROPEAN UNION, UNITED KINGDOM AND SOUTH KOREA"라고 적고, 지역 밖에서 모델과 결과물을 쓰는 것을 허락하지 않습니다([LICENSE](https://github.com/Tencent-Hunyuan/Hunyuan3D-2/blob/main/LICENSE), 확인일 2026-12-08).
- 생성 모델의 결과는 면 수가 많고 토폴로지가 불규칙한 경우가 많습니다. 게임에 넣으려면 리토폴로지, UV, 베이크, LOD 과정을 거칩니다([게임 맵·아이템 제작 흐름](../../08_art/blender/blender_game_asset_workflow.md)).

[⬆ 목차로 돌아가기](#목차)

---

## 5. Blender 없이 코드로 모델링하는 엔진

[wrong-nebula/sculta][sculta]는 화면 없는 Blender와 Python `bpy`로 하던 모델링·불리언·미리보기 렌더를 순수 Rust 실행 파일 하나로 대신하려는 엔진입니다. Blender를 조작하는 MCP가 아니라 Blender 자리를 대신합니다. 옛 이름은 Forma이고, 지금 명령은 `sculta`, npm 패키지는 `sculta-3d`입니다. 아래는 2026-12-08에 저장소 README·ROADMAP·commit 기록으로 확인한 값이며, 버전과 별 수는 2026-12-21에 다시 확인한 값입니다.

| 항목       | 내용                                                                                                  |
|------------|-------------------------------------------------------------------------------------------------------|
| 라이선스   | GPL-3.0-or-later                                                                                      |
| 버전·상태  | v0.4.7 (2026-12-14). 저장소 생성 2026-12-02, 버전이 1~3일 간격으로 바뀜. 별 34,486                    |
| 크기       | 네이티브 약 1.7~1.8 MB, WASM 약 0.8 MB. GPU 없이 동작                                                 |
| 작성 방식  | 선언형 파이프 언어 `Sculta-Pipe`(`box \| bevel \| cut`), `top_rim`·`vertical` 같은 이름 기반 선택자   |
| agent 연결 | MCP 서버(도구 4개: `eval`, `inspect`, `tx`, `export`), CLI, `SKILL.md`, GBNF 문법                     |
| 됨         | 불리언, 베벨, shell, 서브디비전, remesh, decimate, loft·sweep·나사산, glb·obj·stl 가져오기            |
| 내보내기   | glb, STEP, 3mf, stl, obj, svg, png. `.blend`는 별도 Blender 연결 필요                                 |
| 범위 밖    | 애니메이션, 리깅·스키닝, 셰이프 키, 스컬프팅, 본격 렌더, 맵 베이크(ROADMAP에서 별도 동반 앱으로 분리) |

```text
flange = box(4, 2, 0.4)
  | mat("brushed_steel", metallic=0.9, roughness=0.25)
  | cut(cyl(0.5, 1))
```

- 게임 아트에서는 무기·방패·상자·기둥·건물 부품 같은 하드 서피스 소품과 모듈식 맵 부품을 agent로 여러 개 만들 때 맞습니다. 캐릭터, 스컬프팅, 동작, 이펙트는 Blender가 필요합니다.
- README의 속도·토큰·통과율 비교(화면 없는 Blender 5.3 대비)는 프로젝트가 직접 잰 값입니다. 제3자 재현은 확인하지 못했습니다.
- 같은 작성자가 리깅·애니메이션([bonedry][bonedry], MIT), 렌더([jolteon][jolteon], MIT), 메시 정리·LOD·콜리전 헐([hullyeah][hullyeah], 라이선스 표기 불명확)을 별도 저장소로 냈습니다. 모두 2026-12-03~04 생성입니다.
- MIT 라이선스인 [FormFrame][formframe]은 Forma v0.4.4를 별도 프로그램으로 함께 넣어 리깅·모션 캡처·VFX·컷신 편집을 묶은 제3자 도구입니다. Sculta 자체 기능이 아닙니다.
- 옛 이름 Forma로 쓰인 글은 옛 명령(`forma`)과 옛 기능 설명을 담고 있을 수 있습니다. 예를 들어 지금 README는 STEP 출력에서 원통 곡면(`CYLINDRICAL_SURFACE`)을 지원한다고 적어, "STEP 출력에 원통 곡면이 없다"는 옛 설명과 맞지 않습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 6. 보안

- 🟠 확인한 Blender MCP 서버 대부분(공식 Lab MCP 포함)은 Blender 안에서 임의 Python 코드를 실행합니다. Blender의 Python은 파일과 네트워크에 제한 없이 접근할 수 있으므로, agent가 읽은 문서·웹 페이지에 숨은 지시(프롬프트 주입)가 곧 내 PC의 코드 실행이 될 수 있습니다.
- 🟠 확인한 범위에서 코드 실행을 끄는 설정은 rust-blender-mcp(실행 정책, `--exec off`)와 dcc-mcp-blender(`DCC_MCP_BLENDER_DISABLE_EXECUTE_PYTHON`)에 있습니다. 다른 서버는 믿을 수 있는 작업 폴더·파일에서만 씁니다.
- 🟠 공식 Lab MCP의 화면 캡처 도구는 장면 이미지를 LLM으로 보냅니다. 공개 전 작업물이 외부 모델로 나가는 점을 감안합니다.
- 🔵 생성 서비스 연동은 API 키와 선택한 객체·이미지를 외부로 보냅니다. 키는 환경 변수나 비밀 저장소에 두고 저장소에 넣지 않습니다.
- 🟠 Sculta README는 `curl`로 받은 설치 안내 문서를 coding agent에게 읽혀 설정하라고 권합니다. 외부 문서를 agent가 그대로 따르게 하는 방식이므로, 내용을 먼저 직접 읽고 설치합니다.
- 🔵 `.blend` 파일 안의 Python 스크립트는 기본으로 자동 실행되지 않습니다(`-Y` 기본). 받은 `.blend`를 `-y`로 열지 않습니다([공식 노트](../../_reference/blender_official_notes.md) 9절).

[⬆ 목차로 돌아가기](#목차)

---

## 7. 고르는 기준

| 상황                                    | 권장                                                                      |
|-----------------------------------------|---------------------------------------------------------------------------|
| 비용 없이 시작                          | blender-skills(skill만, 백그라운드 Blender 실행) 또는 공식 Lab MCP        |
| 열린 Blender를 대화로 조작              | 공식 Lab MCP 또는 mcp-for-blender. 코드 실행을 줄이려면 rust-blender-mcp  |
| 무료 에셋을 장면에 바로 가져오기        | mcp-for-blender의 Poly Haven 가져오기                                     |
| 이펙트                                  | effekseer-vfx-skill(엔진 재생까지)                                        |
| 캐릭터 생성부터 동작까지 자동화(Unity)  | character-factory-skills(Tripo 비용 감안)                                 |
| 생성 모델을 자체 GPU로                  | Hunyuan3D-2 애드온(라이선스 확인), trellis_blender(라이선스 없음 주의)    |
| 하드 서피스 소품을 agent로 여러 개 생성 | Sculta(Blender 불필요. 동작·리깅 없음, 버전 변경이 잦아 고정 버전으로 씀) |

1. **skill부터 붙입니다.** 문서형 skill은 실행 권한이 없어 위험이 작습니다.
2. **MCP는 하나만 고릅니다.** 여러 서버를 함께 켜면 같은 Blender에 명령이 겹칩니다.
3. **유지 상태를 봅니다.** 1년 가까이 또는 그 이상 갱신이 없는 tripo-mcp, trellis_blender는 참고만 합니다.
4. **생성 결과는 게임용으로 다시 다듬습니다.** 생성 모델 결과를 그대로 넣지 않습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 8. 미검증 항목

| 구분      | 내용                                                                                |
|-----------|-------------------------------------------------------------------------------------|
| 🟡 미검증 | 모든 도구의 설치·실행·생성을 직접 해 보지 않았습니다                                |
| 🟡 미검증 | blender-mcp-bridge의 임의 Python 실행 여부(README에 설명 없음)                      |
| 🟡 미검증 | 공식 Lab MCP의 최소 지원 Blender 버전, Claude의 Blender connector와의 관계          |
| 🟡 미검증 | 생성 서비스의 비용과 생성물 권리(약관 원문 미대조)                                  |
| 🟡 미검증 | Sculta README의 화면 없는 Blender 대비 벤치마크(자체 측정), 게임 엔진 가져오기 결과 |

- 별 0~10개 저장소와 근거가 부족한 저장소는 표에서 뺐습니다.

[⬆ 목차로 돌아가기](#목차)

## 참고 자료

- Blender Lab MCP: [projects.blender.org/lab/blender_mcp][lab] — ★★★☆☆ (확인일 2026-12-08), [blender.org Lab 안내](https://www.blender.org/lab/mcp-server/) — ★★★☆☆
- MCP·skill: 각 표의 GitHub 저장소 README — ★★☆☆☆ (확인일 2026-12-08)
- [Anthropic skills](https://github.com/anthropics/skills) — ★★★☆☆ (확인일 2026-12-08)
- [공식 참조 노트](../../_reference/blender_game_art_official_notes.md)
- [게임 제작 agent skill 개요](./game_dev_agent_skills_overview.md)

[lab]: https://projects.blender.org/lab/blender_mcp
[ahu]: https://github.com/ahujasid/mcp-for-blender
[rust]: https://github.com/EL4CTEO/rust-blender-mcp
[dcc]: https://github.com/dcc-mcp/dcc-mcp-blender
[bpy]: https://github.com/bpy-dev/blender-mcp
[bridge]: https://github.com/seehiong/blender-mcp-bridge
[bs]: https://github.com/EL4CTEO/blender-skills
[efk]: https://github.com/kanaworksai-hue/effekseer-vfx-skill
[cf]: https://github.com/luccacerfz/character-factory-skills
[sar]: https://github.com/SamuelAsherRivello/ai-skills-blender
[asm]: https://github.com/ProfRino/Blender-MCP-Assembly-Skill
[alpha]: https://github.com/ig-shadow-walker/BlenderXAlpha-3DGenSkill
[meshy]: https://github.com/meshy-dev/meshy-mcp-server
[tripo]: https://github.com/Tripo-Developer/tripo-mcp
[hy]: https://github.com/Tencent-Hunyuan/Hunyuan3D-2
[trellis]: https://github.com/FishWoWater/trellis_blender
[sculta]: https://github.com/wrong-nebula/sculta
[bonedry]: https://github.com/wrong-nebula/bonedry
[jolteon]: https://github.com/wrong-nebula/jolteon
[hullyeah]: https://github.com/wrong-nebula/hullyeah
[formframe]: https://github.com/sungkue/FormFrame

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-12-05

**마지막 업데이트**: 2026-12-22

© 2026 siasia86. Licensed under CC BY 4.0.
