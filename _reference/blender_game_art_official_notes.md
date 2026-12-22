---
name: blender-game-art-official-notes
description: Blender 게임 아트(맵·아이템, 이펙트, 캐릭터 동작) 문서와 Blender MCP·아트 skill 문서의 판·출처·라이선스·미확인 목록 정리. 2026-12-05 조사, 2026-12-08 판·저장소 수치 재확인, 실행 시험 없음.
tags:
  - blender
  - game-art
  - vfx
  - animation
  - mcp
last_checked: 2026-12-08
sources:
  - https://projects.blender.org/blender/blender-developer-docs/raw/branch/main/docs/release_notes/index.md
  - https://download.blender.org/release/
  - https://docs.blender.org/manual/en/latest/
  - https://extensions.blender.org/api/v1/extensions/
  - https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html
  - https://dev.epicgames.com/documentation/en-us/unreal-engine/fbx-static-mesh-pipeline-in-unreal-engine
  - https://docs.godotengine.org/en/stable/tutorials/assets_pipeline/importing_3d_scenes/node_type_customization.html
  - https://docs.unity3d.com/Manual/FBXImporter-Model.html
  - https://github.com/effekseer/Effekseer
  - https://projects.blender.org/lab/blender_mcp
  - https://github.com/wrong-nebula/sculta
  - https://github.com/Tencent-Hunyuan/Hunyuan3D-2
  - https://extensions.blender.org/add-ons/sprite-sheet-generator/
---

# Blender 게임 아트 공식 자료 참조 노트

## 1. 조사 방법 (2026-12-05)

| 항목    | 내용                                                                                                                                  |
|---------|---------------------------------------------------------------------------------------------------------------------------------------|
| 방법    | 웹 검색, 공식 문서 열람(curl·WebFetch), `gh api` 읽기 호출, Blender Extensions API(확장 1,731개 목록), projects.blender.org Gitea API |
| 실행    | 설치·실행·생성 시험 없음                                                                                                              |
| 막힌 곳 | docs.blender.org·extensions.blender.org 개별 페이지가 일부 도구에서 403. curl·검색 발췌·API로 대신한 항목은 아래 "미확인"에 적음      |
| 분담    | 맵·아이템, 이펙트, 캐릭터 동작, agent skill·MCP의 네 갈래를 나눠 조사                                                                 |
| 재확인  | 2026-12-08: 2절 Blender 판(release_notes index, `blender/blender` 태그), 7절 저장소 수치(`gh api`, projects.blender.org Gitea API)    |

## 2. Blender 판

| 항목        | 내용                                                                 | 근거                                         |
|-------------|----------------------------------------------------------------------|----------------------------------------------|
| 최신 안정판 | 5.3 (2026-11-10). 5.4는 alpha                                        | developer docs release_notes index           |
| LTS         | 5.2 LTS (2026-07-14, 2028-07까지), 4.5 LTS (2025-07-15, 2027-07까지) | 같은 문서                                    |
| 최신 패치   | 5.3.0, 5.2.5 (2026-11-24), 4.5.17                                    | GitHub `blender/blender` 태그(git ls-remote) |

- 4.5 LTS의 최신 패치는 4.5.17입니다(GitHub `blender/blender` 태그, 확인일 2026-12-08). [Blender 공식 노트](./blender_official_notes.md)의 4.5 값과 다르면 태그 기준 값을 씁니다.

## 3. 맵·아이템 근거

| 주제          | 확인한 내용                                                                                                       | 근거                               |
|---------------|-------------------------------------------------------------------------------------------------------------------|------------------------------------|
| glTF 좌표     | 오른손 좌표계, +Y 위쪽, 미터                                                                                      | Khronos glTF 2.0 규격              |
| Unity 단위    | 물리는 1 unit = 1 m 기대. Scale Factor, Convert Units, Bake Axis Conversion 옵션                                  | Unity Model Import Settings        |
| Unreal 충돌   | `UBX_`·`UCP_`·`USP_`·`UCX_` + `렌더메시이름_##`. 한 파일 여러 메시면 첫 메시 충돌만. FBX 2020.2 기준(UE 5.9 문서) | Unreal FBX Static Mesh Pipeline    |
| Godot 접미사  | `-col`, `-convcol`, `-colonly`, `-convcolonly`, `-noimp`, `-occ`, `-navmesh`, `-rigid`, `-loop`                   | Godot Node type customization      |
| Unity 충돌    | Generate Colliders는 움직이는 물체에 피함. Convex Mesh Collider 삼각형 255개 제한                                 | Unity Model Import, Mesh Collider  |
| Godot LOD     | 가져올 때 LOD 자동 생성                                                                                           | Godot Mesh LOD                     |
| 베이크        | Selected to Active, Extrusion, Max Ray Distance, Cage                                                             | Blender Manual Cycles Baking       |
| FBX           | 5.x 새 FBX는 가져오기 전용, 내보내기는 FBX Add-on. Apply Transform은 실험 기능, 아마추어에서 깨짐                 | Blender Manual FBX, FBX (legacy)   |
| glTF          | Custom Properties → extras. Godot은 glTF 권장, `.blend` 가져오기도 내부 glTF 변환                                 | Blender Manual glTF, Godot formats |
| Asset Browser | data-block 단위, Catalog. 파일형 asset(이미지·소리) 미지원                                                        | Blender Manual Asset Libraries     |

## 4. 이펙트 근거

| 주제        | 확인한 내용                                                                                         | 근거                               |
|-------------|-----------------------------------------------------------------------------------------------------|------------------------------------|
| 정점 색     | glTF Use Vertex Color 초기값 `Material`(Base Color 곱셈에 쓰일 때만), `Active`는 활성 색 속성       | Blender Manual glTF                |
| glTF 알파   | Alpha 소켓 연결 노드로 Opaque·Mask·Blend 자동 결정                                                  | 같음                               |
| 알파 방식   | Straight는 PNG, Premultiplied는 렌더·OpenEXR 기본. 순수 발광은 premultiplied가 정확. Channel Packed | Image Settings, Image Texture 노드 |
| 투명 배경   | Film > Transparent                                                                                  | Cycles Film                        |
| 시트 합치기 | Blender 기본 기능 없음(공식 문서에서 찾지 못함)                                                     | —                                  |
| Effekseer   | MIT(LICENSE, LICENSE_TOOL). 1.80.8, 태그 2026-10-30. 모델 FBX·MQO·glTF/GLB·OBJ·GEO → `.efkmodel`    | GitHub, 도움말 모델 렌더러         |
| 트레일 도구 | "blender weapon trail", "blender slash mesh" GitHub 검색 결과 없음                                  | gh search                          |

## 5. 캐릭터 동작 근거

| 주제               | 확인한 내용                                                                                    | 근거                                          |
|--------------------|------------------------------------------------------------------------------------------------|-----------------------------------------------|
| Rigify 동봉        | 4.2에 Extensions로 옮겼다가 다시 동봉. 5.x 동봉 여부 미확인                                    | devtalk 공지, manual PR 104852                |
| Rigify 게임 문제   | DEF 뼈 계층이 metarig과 다름, 제약은 FBX에 안 실림, Unreal 루트 모션은 맨 위 뼈                | blender-addons PR 104644, T57536, Unreal 포럼 |
| Slotted Actions    | 4.4 도입, 옛 파일 Legacy Slot 자동 변환                                                        | Blender 4.4 릴리스                            |
| Pose Library       | Pose Asset은 Asset 표시한 1프레임 Action, Create Pose Asset                                    | Manual 5.0 Pose Library(검색 발췌)            |
| FBX 동작           | All Actions 켜면 모든 호환 Action을 clip으로. Only Deform Bones·Bake 설명은 매뉴얼에 비어 있음 | Manual 5.0 FBX(검색 발췌)                     |
| Unity·Unreal·Godot | 루트 모션, Rig 탭, Import configuration, 리타겟팅, `root_motion_track`                         | 각 엔진 공식 문서                             |
| 공격 동작 원칙     | 예비·타격·회복, hitstop, 이벤트 태그, 캔슬 구간                                                | Game Developer 기사, GDC Vault                |

## 6. 라이선스 확인 값

| 대상                | 값                                                              |
|---------------------|-----------------------------------------------------------------|
| Poly Haven          | CC0                                                             |
| ambientCG           | CC0 1.0                                                         |
| Kenney              | CC0(에셋 페이지 게임 에셋), Particle Pack CC0                   |
| Quaternius          | 키트마다 CC0 또는 QAL. UAL 1·2 CC0, UAL 2 일부만 무료           |
| Brackeys VFX Bundle | CC0                                                             |
| Effekseer 샘플      | 대부분 CC0, "Old" 묶음 별도                                     |
| CMU Mocap           | 상용 포함 가능, 데이터 재판매 금지. 4TU FBX 변환본 CC BY-NC 4.0 |
| Mixamo              | royalty-free(FAQ). 현행 약관 원문 미확인                        |
| FreeMoCap           | AGPL-3.0                                                        |

## 7. agent skill·MCP 수치 (2026-12-08)

| 저장소                                    | 라이선스                | 갱신·판              | 별     |
|-------------------------------------------|-------------------------|----------------------|--------|
| lab/blender_mcp                           | GPL-3.0+                | v1.0.3 (2026-09-11)  | 42     |
| ahujasid/mcp-for-blender                  | GPL-3.0                 | push 2026-12-08      | 37,836 |
| EL4CTEO/rust-blender-mcp                  | Apache-2.0              | v0.5.0 (2026-12-07)  | 855    |
| dcc-mcp/dcc-mcp-blender                   | MIT                     | v0.2.30 (2026-11-20) | 78     |
| bpy-dev/blender-mcp                       | GPL-3.0                 | push 2026-11-26      | 102    |
| seehiong/blender-mcp-bridge               | MIT                     | v0.1.4 (2026-09-13)  | 153    |
| EL4CTEO/blender-skills                    | MIT                     | v1.4.3 (2026-12-07)  | 5,222  |
| kanaworksai-hue/effekseer-vfx-skill       | MIT                     | push 2026-10-29      | 221    |
| luccacerfz/character-factory-skills       | MIT                     | push 2026-12-05      | 47     |
| SamuelAsherRivello/ai-skills-blender      | MIT                     | push 2026-10-23      | 19     |
| ProfRino/Blender-MCP-Assembly-Skill       | 없음                    | v1.0.0 (2026-05-25)  | 115    |
| ig-shadow-walker/BlenderXAlpha-3DGenSkill | MIT                     | push 2026-07-21      | 34     |
| meshy-dev/meshy-mcp-server                | MIT                     | push 2026-12-07      | 101    |
| Tripo-Developer/tripo-mcp                 | MIT                     | push 2025-04-14      | 248    |
| Tencent-Hunyuan/Hunyuan3D-2               | 자체(EU·영국·한국 제외) | push 2025-10-28      | 15,705 |
| FishWoWater/trellis_blender               | 없음                    | push 2025-12-29      | 81     |
| wrong-nebula/sculta (옛 이름 forma)       | GPL-3.0-or-later        | v0.4.6 (2026-12-07)  | 13,271 |

- 임의 Python 실행 도구: dcc-mcp-blender `execute_python`(`DCC_MCP_BLENDER_DISABLE_EXECUTE_PYTHON`으로 끔), bpy-dev/blender-mcp `execute_blender_code`. 각 README 기준.
- Hunyuan3D-2 LICENSE의 Territory는 "excluding the territory of the European Union, United Kingdom and South Korea"입니다.
- rust-blender-mcp README는 도구를 "21 typed tools"라고 적었습니다.
- 갱신(2026-12-22, `gh api`): sculta v0.4.7(2026-12-14)·별 35,306, mcp-for-blender 별 40,547, rust-blender-mcp v0.6.0(2026-12-18), dcc-mcp-blender v0.2.34(2026-12-21), blender-skills v2.1.1(2026-12-16)·별 7,041, meshy-mcp-server v0.7.0(2026-12-14). 위 표는 2026-12-08 값입니다.

## 8. 쿼터뷰 MMORPG 에셋 근거 (2026-12-08 추가)

| 대상                      | 확인한 값                                                                                     | 근거                   |
|---------------------------|-----------------------------------------------------------------------------------------------|------------------------|
| Sprite Sheet Generator    | 2.2.3, GPL-3.0-or-later, Blender 4.2+, "armature rotation"                                    | Blender Extensions API |
| Sprite Sheet Maker        | 5.3.1, GPL-3.0-or-later, Blender 5.1+, 픽셀화 옵션                                            | 같음                   |
| Isometric Scene Setup     | 1.0.1, GPL-3.0-or-later·MIT, Blender 4.2+, 2D 노멀 맵 렌더                                    | 같음                   |
| Sequenced Bake            | 1.2.1, GPL-3.0-or-later, Blender 5.0+                                                         | 같음                   |
| diivi/aseprite-mcp        | MIT, push 2026-11-29, 별 1,137                                                                | GitHub API             |
| MalloyTheDev/aseprite-mcp | MIT, push 2026-12-06, 별 47                                                                   | 같음                   |
| mapeditor/tiled           | NOASSERTION, push 2026-12-04, 별 13,128                                                       | 같음                   |
| chrisgliddon/tiled-mcp    | MIT, push 2026-03-01, 별 6                                                                    | 같음                   |
| ClassicUO / flare-engine  | BSD-2-Clause / GPL-3.0                                                                        | 같음                   |
| 쿼터뷰 LoRA 4개           | REDMOND klein·Z-Image Apache-2.0, SDXL slider MIT, Flux-Isometric(FLUX.1 dev 기반) OpenRAIL-M | Hugging Face API       |
| 2:1 카메라(X 60°, Z 45°)  | 투영 계산(고도 30°에서 √2 : √2 sin 30° = 2 : 1). 공식 문서 근거 아님                          | 계산                   |

## 9. 미확인

- Unreal 기본 단위(1 uu = 1 cm) 공식 문서 대조
- 격자 규격, texel density 목표값, 트림 시트, 이펙트 UV 배치: 공식 근거 없는 관행
- Blender Manual 본문: NLA, Bone Constraints, Rigify, FBX Only Deform Bones·Bake·NLA 옵션, 현행 glTF Animation 모드
- 5.x Rigify 동봉 여부, 5.0 옛 Action API 제거(제3자 글만 확인)
- Godot BaseMaterial3D의 UV1 offset·Particles Anim 속성 설명, Unity 셰이더 그래프 UV 스크롤 문서
- Expy Kit·GameRig 라이선스, Retarget 판, 유료 애드온 판, Blender Extensions 항목 날짜
- Mixamo 현행 약관, OpenGameArt 개별 묶음 라이선스(403), SpriteSheetMaker 라이선스 불일치
- Sculta README 벤치마크(자체 측정)의 제3자 재현, hullyeah 라이선스(GitHub 표기 NOASSERTION)
- 쿼터뷰 렌더 도구 중 검색 발췌로만 본 Omnidirectional Isometric Render·2DFactory·8 Directions Render Plugin의 라이선스·판
- Godot TileMap·Unity Isometric Tilemap 공식 문서 대조
- blender-mcp-bridge의 임의 Python 실행 여부, Lab MCP 최소 판
