# Blender 게임 이펙트 리소스
<!-- reference: _reference/blender_game_art_official_notes.md -->

게임의 스킬 이펙트(베기 궤적, 기공파, 충격파, 오라)와 장비 이펙트(무기 발광, 잔상, 강화 표시)에 쓰는 리소스를 Blender로 만드는 방법을 정리합니다. 실시간 이펙트는 대부분 엔진의 파티클·셰이더가 완성하고, Blender는 그 재료인 메시·텍스처·플립북을 만듭니다. 이 문서는 역할 분담 → 이펙트 메시 → 텍스처 → 플립북 → 장비 이펙트 → 엔진으로 넘기기 순서입니다.

- 기준 버전: Blender 5.3 (2026-12-05 공식 문서 확인), Effekseer 1.80.8
- 조사 문서입니다. 공식 문서와 엔진 문서를 대조했고, 이 문서의 절차를 실행해 보지는 않았습니다.
- UV 스크롤용 UV 배치, 메시 모양 같은 작업 방식은 공식 근거가 없는 관행입니다. "관행"으로 표시합니다.

## 목차

| 섹션                                                                                                 |
|------------------------------------------------------------------------------------------------------|
| [1. 역할 분담](#1-역할-분담) / [2. 이펙트 메시](#2-이펙트-메시) / [3. 텍스처](#3-텍스처)             |
| [4. 플립북](#4-플립북) / [5. 장비 이펙트](#5-장비-이펙트) / [6. 엔진으로 넘기기](#6-엔진으로-넘기기) |
| [7. 엔진별 기능 문서](#7-엔진별-기능-문서) / [8. 트러블슈팅](#8-트러블슈팅)                          |

---

## 1. 역할 분담

| 작업                                            | Blender | 엔진 |
|-------------------------------------------------|---------|------|
| 이펙트 메시(베기 궤적, 원기둥, 돔, 고리) 모델링 | 예      |      |
| UV 배치(스크롤 방향 정하기)                     | 예      |      |
| 정점 색으로 끝부분 투명도·색 차이 넣기          | 예      |      |
| 노이즈·그라디언트 텍스처 굽기                   | 예      |      |
| 플립북(연속 이미지 시트) 렌더                   | 예      |      |
| 파티클 생성·수명·속도                           |         | 예   |
| UV 스크롤, 디졸브, 색 변화 셰이더               |         | 예   |
| 트레일·리본(움직이는 물체 뒤 궤적)              |         | 예   |
| 블렌드 모드(가산, premultiplied), 발광 세기     |         | 예   |
| 타이밍(애니메이션 이벤트에 맞춰 재생)           |         | 예   |

- 무기 휘두르기에 맞춰 나오는 베기 궤적은 두 방식이 있습니다. 미리 만든 궤적 메시를 엔진에서 펼치는 방식과, 엔진의 트레일 기능이 칼끝 위치를 따라 띠를 그리는 방식입니다.
- Blender의 파티클·시뮬레이션은 실시간으로 엔진에 넘어가지 않습니다. 쓰려면 렌더해서 플립북으로 만들거나 결과 형상을 메시로 굽습니다(4절).

[⬆ 목차로 돌아가기](#목차)

---

## 2. 이펙트 메시

이펙트 메시는 면 수가 매우 적고, UV를 엔진 셰이더가 텍스처를 흘려보낼 방향에 맞춰 놓은 것이 핵심입니다.

| 모양          | 쓰임                  | 만드는 법(관행)                                                |
|---------------|-----------------------|----------------------------------------------------------------|
| 베기 궤적(호) | 칼·창 베기, 회전 베기 | 평면을 세로로 나누고 Simple Deform(Bend) 또는 원호 따라 구부림 |
| 원기둥·관     | 기공파, 빔, 회오리    | 원기둥의 위·아래 면을 지우고 옆면만 남김                       |
| 돔·반구       | 보호막, 폭발 구       | UV 구의 아래 절반 삭제                                         |
| 고리·원판     | 충격파, 착지 충격     | 원 두 개 사이를 면으로 채우거나 Torus를 납작하게               |
| 교차 평면     | 불꽃·연기 빌보드 대체 | 평면 두세 장을 축 기준으로 돌려 겹침                           |

- UV는 텍스처가 흘러갈 방향(예: 베기 궤적은 칼끝 방향, 원기둥은 위쪽 방향)이 U 또는 V 한 축에 일직선으로 오게 펴 둡니다. 엔진에서 그 축으로 UV를 움직이면 텍스처가 흘러 보입니다(관행).
- 정점 색(Color Attribute)으로 시작과 끝을 검게·투명하게 칠해 두면 엔진에서 끝이 자연스럽게 사라집니다. 정점 색이 엔진으로 넘어가는 조건은 6절에 있습니다.
- 양면에서 보이는 이펙트는 엔진 재질에서 뒷면 그리기(two-sided)를 켭니다. Blender 쪽에서 면을 두 겹으로 만들 필요는 없습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 3. 텍스처

| 종류             | 만드는 법                                                                                   |
|------------------|---------------------------------------------------------------------------------------------|
| 노이즈           | Noise·Voronoi Texture 노드를 Emission에 연결하고 Cycles Bake의 Emit으로 굽기                |
| 그라디언트 띠    | Gradient Texture + Color Ramp로 띠 모양을 만들어 같은 방법으로 굽기                         |
| 이음매 없는 반복 | UV 0~1 평면에서 4D Noise의 Vector·W에 cos 2πU, sin 2πU, cos 2πV, sin 2πV를 넣음(시험 안 함) |
| 채널 묶음        | 흑백 마스크 여러 장을 R·G·B·A 채널에 나눠 담아 텍스처 수를 줄임                             |

- 굽기 절차(대상 Image Texture 노드 선택, Bake 버튼)는 [맵·아이템 제작 흐름](./blender_game_asset_workflow.md) 5절과 같습니다. 이펙트 텍스처는 Selected to Active 없이 평면 하나에 굽습니다.
- 마스크·노이즈 텍스처는 색이 아니라 데이터이므로 엔진에서 sRGB를 끄고 선형으로 읽게 합니다.
- 채널 묶음(Channel Packed)은 Blender 이미지 설정에도 있는 방식이며, 공식 문서는 게임 엔진에서 메모리를 아끼는 용도라고 설명합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 4. 플립북

플립북(flipbook, sprite sheet)은 연속 이미지를 한 장의 격자에 모아 엔진이 칸을 차례로 보여 주는 방식입니다. 폭발·연기·번개처럼 형태가 복잡하게 변하는 이펙트에 씁니다.

### 4.1 렌더 준비

1. 이펙트를 Blender에서 애니메이션으로 만듭니다. 파티클, Simulation Zone(Geometry Nodes), 셰이더 애니메이션 모두 됩니다.
2. Render Properties > Film > Transparent를 켜서 배경을 투명하게 합니다.
3. Output Properties에서 이미지 시퀀스(PNG RGBA 또는 OpenEXR)로 출력하도록 정합니다.
4. 렌더 크기는 시트 한 칸 크기로 둡니다(예: 8×8 시트에 2048 px 텍스처면 한 칸 256 px).
5. Render > Render Animation(`Ctrl+F12`)으로 프레임을 렌더합니다.

- Simulation Zone 결과는 먼저 모디파이어 패널의 Bake로 굽고 렌더합니다(5.3 초기값은 `.blend` 안에 저장하는 Packed, Disk로 바꾸면 폴더에 저장). 굽지 않으면 프레임을 건너뛸 때 결과가 달라질 수 있습니다.
- 명령줄 렌더와 나눠 렌더는 [명령줄과 일괄 렌더](./blender_cli_batch_render.md)에 있습니다.

### 4.2 알파 방식

| 방식          | Blender에서                     | 맞는 이펙트                               |
|---------------|---------------------------------|-------------------------------------------|
| Straight      | PNG 저장 시 쓰임                | 연기처럼 색과 투명도가 따로 노는 것       |
| Premultiplied | 렌더 결과와 OpenEXR의 기본 형식 | 불꽃처럼 스스로 빛나는 것(공식 문서 설명) |

- 엔진 재질의 블렌드 모드와 이미지의 알파 방식이 맞지 않으면 가장자리에 검은 테두리나 흰 테두리가 생깁니다.

### 4.3 시트로 합치기

Blender에는 이미지 시퀀스를 한 장의 시트로 합치는 기본 기능이 없습니다(공식 문서에서 찾지 못함). 다음 중 하나를 씁니다.

| 방법           | 예                                                                                              |
|----------------|-------------------------------------------------------------------------------------------------|
| Blender 애드온 | sprite-sheet-generator, Blender Flipbook Maker 등([자료 목록](./blender_game_art_resources.md)) |
| 이미지 도구    | ImageMagick `montage` 같은 명령줄 도구로 격자 배치                                              |
| 엔진·전용 도구 | 엔진의 플립북 가져오기 기능, Effekseer 등                                                       |

- 엔진에서는 Unity의 Texture Sheet Animation, Unreal의 Sub UV(Flipbook 노드), Godot의 Particles Anim 설정으로 칸 수(가로·세로)를 지정합니다(7절).

[⬆ 목차로 돌아가기](#목차)

---

## 5. 장비 이펙트

무기·장비에 붙는 상시 이펙트입니다. 대부분 장비 메시의 재질과 엔진 셰이더로 표현하고, Blender에서는 마스크와 보조 메시를 준비합니다.

| 이펙트            | Blender에서 준비                                                 | 엔진에서                                    |
|-------------------|------------------------------------------------------------------|---------------------------------------------|
| 발광(칼날, 보석)  | 발광 부위만 흰색인 emission 마스크 텍스처, 또는 재질을 따로 나눔 | 발광 색·세기(HDR), 블룸 후처리              |
| 강화 표시(반짝임) | 흐름 방향을 정한 두 번째 UV, 흐름용 노이즈 텍스처                | UV 스크롤·시간 변수로 띠가 지나가는 셰이더  |
| 잔상(trail)       | 칼끝·칼자루 위치에 빈 객체(Empty)나 뼈를 두어 엔진에 위치를 알림 | 트레일·리본 렌더러가 두 점 사이에 띠를 그림 |
| 오라·주변 입자    | 장비 주변에 감길 원기둥·나선 이펙트 메시                         | 파티클 시스템, 메시 파티클                  |

- 발광 부위를 별도 재질로 나누면 draw call이 늘어납니다. 마스크 텍스처 한 장으로 같은 재질 안에서 구분하는 쪽이 가볍습니다.
- 발광 값이 glTF·FBX로 어떻게 넘어가는지는 이번에 공식 문서로 대조하지 않았습니다(미확인). 엔진마다 발광 세기 해석도 다르므로 엔진 재질에서 다시 맞춥니다.
- 트레일 위치용 Empty는 엔진에서 소켓(socket)·부착점으로 쓰입니다. 이름 규칙은 엔진과 프로젝트에서 정합니다.
- 장비 등급별로 이펙트 세기만 다른 경우, 메시와 텍스처는 하나로 두고 엔진 재질 변수로 나누면 리소스가 늘지 않습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 6. 엔진으로 넘기기

| 항목            | glTF                                                                                                              | FBX                       |
|-----------------|-------------------------------------------------------------------------------------------------------------------|---------------------------|
| 정점 색         | Use Vertex Color 초기값 `Material`: 재질에서 Base Color에 곱해 쓰일 때만 내보냄. `Active`는 활성 색 속성을 내보냄 | 정점 색 옵션으로 내보냄   |
| 알파            | Alpha 소켓에 연결된 노드를 보고 Opaque·Mask·Blend를 자동으로 정함                                                 | 엔진에서 재질을 다시 설정 |
| 애니메이션 메시 | 형상 키·뼈 애니메이션으로 내보냄                                                                                  | 같음                      |

- 이펙트 재질은 거의 항상 엔진에서 새로 만듭니다. Blender 재질은 미리보기용으로 보고, 메시·UV·정점 색·텍스처만 넘긴다고 생각하는 편이 맞습니다.
- Effekseer(MIT, 1.80.8)는 FBX, glTF/GLB, OBJ, MQO 모델을 가져와 자체 형식 `.efkmodel`로 바꿉니다. Blender 전용 내보내기 도구는 찾지 못했으므로 FBX나 glTF로 내보내 넣습니다.
- Effekseer는 Unity, Unreal, Godot 등에 재생 플러그인이 있습니다. 엔진 기본 파티클 대신 Effekseer로 이펙트를 짜고 엔진에서 재생하는 방식도 있습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 7. 엔진별 기능 문서

| 기능            | Unity                                                                                                                                             | Unreal                                                                                                                                                | Godot                                                                                         |
|-----------------|---------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------|
| 플립북 재생     | [Texture Sheet Animation](https://docs.unity3d.com/Manual/PartSysTexSheetAnimModule.html)                                                         | [Flipbook 노드](https://dev.epicgames.com/documentation/en-us/unreal-engine/flipbook-material-expression-in-unreal-engine)                            | [BaseMaterial3D](https://docs.godotengine.org/en/stable/classes/class_basematerial3d.html)    |
| 트레일·리본     | [Trail Renderer](https://docs.unity.com/en-us/engine/current/manual/visual-effects/lines-trails-billboards/rendering-trails/class-trail-renderer) | [Niagara Ribbon](https://dev.epicgames.com/documentation/en-us/unreal-engine/ribbon-renderer-reference-for-niagara-effects-in-unreal-engine)          | [3D 파티클 트레일](https://docs.godotengine.org/en/stable/tutorials/3d/particles/trails.html) |
| 파티클 트레일   | [Trails 모듈](https://docs.unity3d.com/Manual/PartSysTrailsModule.html)                                                                           | 위와 같음                                                                                                                                             | 위와 같음                                                                                     |
| 메시 파티클     | Shuriken Renderer 모듈                                                                                                                            | [Niagara Mesh Renderer](https://dev.epicgames.com/documentation/en-us/unreal-engine/mesh-renderer-reference-for-niagara-effects-in-unreal-engine)     | 미확인                                                                                        |
| UV 스크롤       | 셰이더 그래프의 시간 변수                                                                                                                         | [Panner 노드](https://dev.epicgames.com/documentation/en-us/unreal-engine/panner-material-expression-in-unreal-engine)                                | BaseMaterial3D의 UV1 offset                                                                   |
| 그래프형 이펙트 | [VFX Graph Flipbook Player](https://docs.unity3d.com/Packages/com.unity.visualeffectgraph@17.0/manual/Block-FlipbookPlayer.html)                  | [Niagara Sprite Renderer](https://dev.epicgames.com/documentation/en-us/unreal-engine/sprite-renderer-reference-for-niagara-effects-in-unreal-engine) | GPUParticles3D                                                                                |

- Godot BaseMaterial3D의 UV1 offset·Particles Anim 속성은 클래스 문서가 있는 것만 확인했고 속성 설명은 대조하지 않았습니다(미확인).
- Unity의 셰이더 그래프 UV 스크롤과 Shuriken Renderer 모듈 문서는 이번에 링크를 대조하지 않았습니다(미확인).

[⬆ 목차로 돌아가기](#목차)

---

## 8. 트러블슈팅

| 증상                                        | 원인                                                  | 해결                                        |
|---------------------------------------------|-------------------------------------------------------|---------------------------------------------|
| 텍스처가 흐르는 방향이 엇나감               | UV 축과 엔진 스크롤 축이 다름                         | UV를 90도 돌리거나 엔진에서 스크롤 축 바꿈  |
| 이펙트 끝이 칼로 자른 듯 끊김               | 끝부분 투명도 처리 없음                               | 정점 색이나 그라디언트 마스크로 끝을 흐리게 |
| 엔진에서 정점 색이 안 보임                  | glTF Use Vertex Color가 `Material`인데 재질에서 안 씀 | `Active`로 바꾸거나 재질에서 정점 색 연결   |
| 플립북 가장자리에 검은 테두리               | 알파 방식과 블렌드 모드 불일치                        | premultiplied·straight 중 하나로 맞춤       |
| 플립북 칸이 옆 칸과 섞여 번짐               | 밉맵·필터가 칸 경계를 넘음                            | 칸 사이 여백 두기, 엔진 텍스처 설정 확인    |
| 시뮬레이션 렌더 결과가 프레임마다 튐        | Simulation Zone을 굽지 않음                           | Bake로 굽고 렌더                            |
| 장비 발광이 엔진에서 약하거나 하얗게 날아감 | 엔진의 발광 세기·톤매핑 차이                          | 엔진 재질에서 세기 다시 조정                |

[⬆ 목차로 돌아가기](#목차)

---

## 함께 보기

- [Blender 게임 맵·아이템 제작 흐름](./blender_game_asset_workflow.md) — 베이크 절차, 내보내기 점검
- [Blender 게임 캐릭터 동작](./blender_game_character_motion.md) — 이펙트를 맞출 스킬 시전 모션
- [Blender 게임 아트 자료 목록](./blender_game_art_resources.md) — 플립북 애드온, 무료 이펙트 텍스처
- [Blender 지오메트리 노드](./blender_geometry_nodes.md) — Simulation Zone
- [게임 에셋 제작 agent skill](../../06_ai_tools/game_skills/game_asset_agent_skills.md) — effekseer-vfx-skill

---

## 참고 자료

- Blender Manual: [Film (Transparent)](https://docs.blender.org/manual/en/latest/render/cycles/render_settings/film.html) · [Output Properties](https://docs.blender.org/manual/en/latest/render/output/properties/output.html) · [Image Settings](https://docs.blender.org/manual/en/latest/editors/image/image_settings.html) — ★★★☆☆
- Blender Manual: [Cycles Baking](https://docs.blender.org/manual/en/latest/render/cycles/baking.html) · [Simulation Zone](https://docs.blender.org/manual/en/latest/modeling/geometry_nodes/simulation/simulation_zone.html) · [Image Texture 노드](https://docs.blender.org/manual/en/latest/render/shader_nodes/textures/image.html) — ★★★☆☆
- Blender Manual: [glTF 2.0](https://docs.blender.org/manual/en/latest/addons/scene_gltf2.html) — ★★★☆☆
- Effekseer: [공식 사이트](https://effekseer.github.io/en/) · [모델 렌더러](https://effekseer.github.io/Help_Tool/en/ToolReference/rendererModel.html) · [GitHub](https://github.com/effekseer/Effekseer) — ★★★☆☆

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
