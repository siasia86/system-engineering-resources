# Blender 게임 맵·아이템 제작 흐름
<!-- reference: _reference/blender_game_art_official_notes.md -->

게임에 넣을 맵(레벨) 조각과 아이템·소품(prop)을 Blender로 만들 때의 흐름을 정리합니다. 단위와 축 맞추기 → 모듈식 맵 키트 → 트림 시트와 texel density → 베이크(high → low) → LOD → 콜리전 메시 → 내보내기와 에셋 관리 순서입니다. 엔진은 Unity·Unreal·Godot 공통으로 다루고, 엔진마다 다른 부분은 표로 나눕니다.

- 기준 버전: Blender 5.3 (2026-12-05 공식 문서 확인), LTS는 5.2·4.5
- 조사 문서입니다. 공식 문서와 엔진 문서를 대조했고, 이 문서의 절차를 Blender나 엔진에서 실행해 보지는 않았습니다.
- 공식 근거가 없는 업계 관행(격자 크기, texel density 값 등)은 "관행"으로 표시합니다.

## 목차

| 섹션                                                                                                                 |
|----------------------------------------------------------------------------------------------------------------------|
| [1. 게임 에셋의 조건](#1-게임-에셋의-조건) / [2. 단위·축·변환](#2-단위축변환)                                        |
| [3. 모듈식 맵 키트](#3-모듈식-맵-키트) / [4. 트림 시트와 texel density](#4-트림-시트와-texel-density)                |
| [5. 베이크](#5-베이크) / [6. LOD](#6-lod) / [7. 콜리전 메시](#7-콜리전-메시)                                         |
| [8. 내보내기와 에셋 관리](#8-내보내기와-에셋-관리) / [9. 점검 목록](#9-점검-목록) / [10. 트러블슈팅](#10-트러블슈팅) |

---

## 1. 게임 에셋의 조건

렌더용 모델과 게임용 모델은 목표가 다릅니다. 게임은 매 프레임 실시간으로 그리므로 면 수, 재질 수, 텍스처 크기가 곧 성능입니다.

| 항목       | 렌더용                     | 게임용                                         |
|------------|----------------------------|------------------------------------------------|
| 면 수      | 제한이 거의 없음           | 플랫폼·화면 비중에 맞춘 예산                   |
| 재질       | 객체마다 여러 개도 가능    | 재질 하나가 draw call 하나에 가까우므로 줄임   |
| 세부 표현  | 실제 형상(Subdivision 등)  | 노멀 맵으로 굽고 형상은 단순하게               |
| 모디파이어 | 마지막까지 살려 둠         | 내보낼 때 적용(Apply)되는지 확인               |
| 변환       | 크기·회전이 남아 있어도 됨 | 크기 1, 회전 0으로 적용해 엔진과 어긋나지 않게 |

- 맵 조각은 여러 번 반복해 배치하므로 하나를 가볍게 만드는 효과가 큽니다.
- 아이템은 화면에서 작게 보이는 경우가 많아, 가까이 볼 때(인벤토리·상세 화면)와 바닥에 떨어졌을 때의 세부를 나눠 생각합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 2. 단위·축·변환

| 항목      | Blender                                   | 엔진 쪽                                                         |
|-----------|-------------------------------------------|-----------------------------------------------------------------|
| 길이 단위 | Scene 속성 > Units, Unit Scale 초기값 1.0 | glTF 규격은 미터. Unity 물리는 1 unit = 1 m를 기대함            |
| 위쪽 축   | Z 위쪽                                    | glTF는 +Y 위쪽(오른손 좌표계). 내보내기의 `+Y Up` 옵션이 변환함 |
| 변환 적용 | `Ctrl+A` > Rotation & Scale               | 적용하지 않으면 엔진에서 크기 100배·회전 90도 같은 차이가 생김  |
| 원점      | Object > Set Origin                       | 엔진에서 배치·회전의 기준점이 됨                                |

- Unreal의 기본 단위(1 uu = 1 cm)는 이번에 공식 문서로 대조하지 못했습니다(미확인). FBX 내보내기·가져오기의 크기 옵션으로 맞춥니다.
- 사람 키(약 1.8 m)짜리 상자를 기준 객체로 두고 모든 조각을 그 옆에서 만들면 크기가 어긋나는 일을 줄입니다(관행).
- FBX 애드온의 Apply Transform 옵션은 옵션 설명(툴팁)에 실험 기능이며 아마추어·애니메이션에서 깨진다고 적혀 있습니다(매뉴얼에는 레거시 가져오기 항목에 같은 경고). 내보내기 전에 `Ctrl+A`로 적용하는 쪽이 안전합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 3. 모듈식 맵 키트

모듈식 키트(modular kit)는 벽·바닥·기둥·계단 같은 조각을 같은 격자 규격으로 만들어 엔진에서 레고처럼 조립하는 방식입니다.

### 3.1 격자와 스냅

| 설정                               | 위치                           | 용도                                |
|------------------------------------|--------------------------------|-------------------------------------|
| Snap Target: Increment             | 3D 뷰포트 머리줄의 자석 아이콘 | 이동을 격자 단위로                  |
| Absolute Increment Snap            | Snap 메뉴, Increment 선택 시   | 현재 위치가 아니라 격자 눈금에 맞춤 |
| Snap Target: Grid                  | 같은 메뉴                      | 뷰포트 격자 눈금에 바로 붙임        |
| Snap Target: Vertex                | 같은 메뉴                      | 조각끼리 꼭짓점을 맞대어 붙임       |
| Overlays > Grid Scale·Subdivisions | 뷰포트 Overlays 메뉴           | 격자 눈금 간격을 키트 규격에 맞춤   |

- 격자 크기(예: 1 m, 2 m, 4 m)는 공식 표준이 없는 관행입니다. 캐릭터 이동 속도와 점프 높이, 문 크기에 맞춰 정하고 키트 전체에 같은 값을 씁니다.
- 조각의 원점은 바닥 모서리나 바닥 중앙에 둡니다(관행). 엔진에서 격자 스냅으로 배치할 때 원점이 기준이 되기 때문입니다.

### 3.2 조각 설계

| 원칙                    | 이유                                                      |
|-------------------------|-----------------------------------------------------------|
| 이음매가 격자 위에 오게 | 두 조각을 붙였을 때 틈·겹침이 생기지 않음                 |
| 보이지 않는 면 지우기   | 벽 뒷면, 바닥 아래처럼 카메라가 보지 않는 면은 면 수 낭비 |
| 같은 두께·높이 규격     | 벽 두께가 조각마다 다르면 모서리가 맞지 않음              |
| 변형 조각 미리 만들기   | 모서리, T자, 끝막음, 문틀 조각이 있어야 조립이 끝남       |
| 재질 공유               | 키트 전체가 트림 시트 하나를 쓰면 draw call이 줄어듦      |

- 반복 배치할 조각은 Blender 안에서 `Alt+D`(Linked Duplicate)로 메시 데이터를 공유하며 시험 조립해 봅니다. 원본을 고치면 모든 복사본이 함께 바뀝니다.
- 실제 조립은 엔진에서 하고, Blender에는 조각 단위로 둡니다. 맵 전체를 Blender에서 한 메시로 합치면 엔진의 컬링·LOD·충돌 처리가 불리해집니다.

[⬆ 목차로 돌아가기](#목차)

---

## 4. 트림 시트와 texel density

### 4.1 트림 시트와 아틀라스

| 방식            | 설명                                                                     | 맞는 대상            |
|-----------------|--------------------------------------------------------------------------|----------------------|
| 고유 UV         | 객체마다 텍스처 한 장. 겹침 없이 펼침                                    | 주인공 무기, 큰 소품 |
| 트림 시트       | 띠 모양 패턴(몰딩, 테두리, 판자)을 한 장에 모아 두고 UV를 띠에 맞춰 놓음 | 맵 키트 전체         |
| 텍스처 아틀라스 | 여러 작은 물체의 텍스처를 한 장에 모음                                   | 작은 아이템 묶음     |
| 타일링          | 한 방향 또는 두 방향으로 반복되는 텍스처, UV가 0~1 밖으로 나가도 됨      | 바닥, 벽 넓은 면     |

- 트림 시트는 공식 기능 이름이 아니라 업계 작업 방식입니다. Blender에서는 UV Editor에서 섬(island)을 띠 영역에 옮기고 크기를 맞추는 수동 작업입니다.
- 여러 객체의 재질을 한 장으로 합치는 작업은 애드온(Material Combiner 등, [자료 목록](./blender_game_art_resources.md) 참고)이나 베이크로 합니다.
- UV 펼치기와 Pack Islands는 [UV와 텍스처링](./blender_uv_texturing.md)에 있습니다.

### 4.2 texel density

texel density는 모델 표면 길이 1 m에 텍스처 화소가 몇 개 들어가는지(px/m)입니다. 조각마다 값이 다르면 옆에 놓인 두 물체의 선명도가 눈에 띄게 달라집니다.

- 목표값(예: 512 px/m, 1024 px/m)은 공식 기준이 없는 관행입니다. 카메라 거리와 플랫폼의 메모리 예산으로 정합니다.
- Blender 기본 기능에는 texel density를 숫자로 보여 주는 도구가 없습니다. Texel Density Checker(GPL-3.0) 같은 애드온으로 측정·맞춤합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 5. 베이크

고면수(high poly) 모델의 세부를 저면수(low poly) 모델의 텍스처로 옮기는 작업입니다. Blender에서는 Cycles 렌더 엔진의 Bake 기능을 씁니다.

1. 저면수 모델에 겹치지 않는 UV를 펼칩니다.
2. 저면수 모델의 재질에 Image Texture 노드를 추가하고 새 이미지를 연결합니다. 이 노드를 선택(활성) 상태로 둡니다.
3. 고면수 모델을 먼저 선택하고 저면수 모델을 마지막에 선택합니다(활성 객체).
4. Render Properties > Bake에서 종류(Normal, Ambient Occlusion 등)를 고르고 Selected to Active를 켭니다.
5. Bake를 누르고 결과 이미지를 저장합니다. 이미지는 따로 저장하지 않으면 파일을 닫을 때 사라집니다.

| 설정               | 의미                                                                        |
|--------------------|-----------------------------------------------------------------------------|
| Selected to Active | 저면수 표면에서 고면수 쪽으로 광선을 쏘아 값을 읽음                         |
| Extrusion          | 광선 출발점을 저면수 표면 바깥으로 밀어 냄. 고면수가 바깥으로 튀어나온 만큼 |
| Max Ray Distance   | 광선이 찾아갈 최대 거리. 너무 크면 엉뚱한 면을 읽음                         |
| Cage               | 광선 출발 형상을 따로 지정하는 객체. 모서리에서 노멀이 갈라질 때 씀         |
| Normal 공간        | 게임용은 보통 Tangent. 엔진의 녹색 채널 방향(OpenGL·DirectX)을 확인         |

- 노멀 맵의 녹색 채널 방향은 엔진마다 다를 수 있습니다. 결과가 위아래로 뒤집혀 보이면 녹색 채널을 뒤집습니다.
- 노멀 맵 이미지는 색 공간을 Non-Color로 둡니다([재질과 셰이딩](./blender_materials_shading.md) 참고).
- 저장할 텍스처를 여러 장 굽는 반복 작업은 애드온(Mat-Baker, TexTools 등)으로 줄일 수 있습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 6. LOD

LOD(Level of Detail)는 카메라에서 멀어질수록 면 수가 적은 모델로 바꿔 그리는 방식입니다.

| 방법                | 설명                                                                          |
|---------------------|-------------------------------------------------------------------------------|
| Decimate 모디파이어 | Collapse(비율), Un-Subdivide, Planar(평면 합치기) 세 방식으로 면을 줄임       |
| 직접 만들기         | 실루엣이 중요한 물체는 수동으로 단순화한 버전을 따로 만듦                     |
| 엔진 자동 생성      | Godot은 가져올 때 LOD를 자동 생성함. Unity·Unreal도 자체 도구가 있음          |
| 애드온              | LODGen, Game Asset Optimizer 등([자료 목록](./blender_game_art_resources.md)) |

- 이름 규칙(예: `_LOD0`, `_LOD1`)은 엔진과 가져오기 설정마다 다릅니다. 쓰는 엔진 문서를 확인하고 키트 전체에 같은 규칙을 씁니다.
- Decimate는 UV 이음매와 노멀을 망가뜨릴 수 있으므로 결과를 텍스처를 입힌 상태로 확인합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 7. 콜리전 메시

충돌 판정은 화면에 그리는 메시보다 훨씬 단순한 형상으로 합니다. 엔진마다 Blender에서 넘기는 방법이 다릅니다.

| 엔진   | 방법                                                                                                                             |
|--------|----------------------------------------------------------------------------------------------------------------------------------|
| Unreal | 콜리전 메시 이름을 `UBX_`(상자), `UCP_`(캡슐), `USP_`(구), `UCX_`(볼록체) + `렌더메시이름_##`로 지음. 렌더 메시 이름과 같아야 함 |
| Godot  | 노드 이름 끝에 `-col`, `-convcol`, `-colonly`, `-convcolonly`를 붙이면 가져올 때 충돌체를 만듦                                   |
| Unity  | 이름 규칙 없음. 모델 가져오기의 Generate Colliders 또는 Mesh Collider 컴포넌트를 씀                                              |

- Unreal: 한 파일에 여러 메시를 넣으면 첫 메시의 충돌만 들어온다고 공식 문서에 적혀 있습니다. 조각마다 파일을 나누거나 가져오기 설정을 확인합니다.
- Godot: 그 밖에 `-noimp`(가져오지 않음), `-occ`(가림 판정), `-navmesh`, `-rigid`, `-loop`(애니메이션 반복) 접미사가 있습니다.
- Unity: Mesh Collider를 Convex로 쓰면 삼각형 255개 제한이 있습니다. Generate Colliders는 움직이는 물체에는 피하라고 안내합니다.
- 콜리전 메시는 볼록(convex) 형상 여러 개로 나누어 만드는 것이 일반적입니다. 오목한 형상 하나는 물리 계산이 비쌉니다.

[⬆ 목차로 돌아가기](#목차)

---

## 8. 내보내기와 에셋 관리

### 8.1 형식 고르기

| 형식     | 맞는 경우       | 메모                                                              |
|----------|-----------------|-------------------------------------------------------------------|
| glTF 2.0 | Godot, 웹, 범용 | Godot이 권장. `.blend`를 Godot에 바로 넣어도 내부에서 glTF를 거침 |
| FBX      | Unity, Unreal   | Blender 5.x의 FBX 내보내기는 FBX Add-on이 맡음                    |

- 형식별 기본값과 왕복 시험은 [파일 형식](./blender_file_formats.md) 4~6절에 있습니다.
- glTF의 Include > Custom Properties를 켜면 객체의 사용자 속성이 `extras`로 나갑니다. 엔진 쪽 가져오기 스크립트에서 "이 조각은 문", "이 아이템의 등급" 같은 정보를 읽을 때 씁니다.
- Apply Modifiers가 꺼져 있으면 모디파이어가 적용되지 않은 형상이 나갑니다(5.3 glTF 내보내기 초기값 꺼짐, [공식 노트](../../_reference/blender_official_notes.md) 8절).

### 8.2 Asset Browser로 키트 관리

- 조각과 아이템을 Asset으로 표시(Mark as Asset)하고 Catalog로 분류하면, 다른 `.blend`에서 끌어다 쓸 수 있습니다.
- Asset은 data-block(객체, 재질, 노드 그룹, 포즈 등) 단위입니다. 이미지·소리 같은 파일형 Asset은 공식 문서 기준 아직 지원하지 않습니다.
- 키트 `.blend`를 한 폴더에 두고 Preferences > File Paths > Asset Libraries에 등록합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 9. 점검 목록

내보내기 전에 확인합니다.

| 항목   | 확인                                                           |
|--------|----------------------------------------------------------------|
| 변환   | 크기 1, 회전 0으로 적용됨                                      |
| 원점   | 키트 규칙(바닥 모서리 등)에 맞음                               |
| 면     | 보이지 않는 면 삭제, 겹친 정점 합치기(Merge by Distance)       |
| 노멀   | 면 방향이 바깥쪽(Overlays > Face Orientation에서 빨간 면 없음) |
| UV     | 겹침 없음(베이크·라이트맵용), texel density 키트 기준과 같음   |
| 재질   | 이름 규칙, 개수 최소                                           |
| 이름   | 조각·LOD·콜리전 이름이 엔진 규칙과 맞음                        |
| 텍스처 | 노멀·마스크 맵은 Non-Color, 경로는 상대 경로                   |

[⬆ 목차로 돌아가기](#목차)

---

## 10. 트러블슈팅

| 증상                           | 원인                             | 해결                                                 |
|--------------------------------|----------------------------------|------------------------------------------------------|
| 엔진에서 크기가 100배 차이     | 단위·크기 옵션 불일치            | Unit Scale과 FBX 크기 옵션 확인, 변환 적용           |
| 엔진에서 90도 누워 있음        | 축 변환 누락, 회전 미적용        | `Ctrl+A`, 내보내기 축 옵션 확인                      |
| 조각을 붙이면 틈이 보임        | 이음매가 격자에서 벗어남         | Absolute Increment Snap·Grid 스냅으로 정점 위치 맞춤 |
| 일부 면이 안 보임              | 면 방향 뒤집힘, 엔진의 뒷면 컬링 | Face Orientation 확인, `Shift+N`으로 바깥쪽 맞춤     |
| 베이크 결과에 검은 얼룩        | Extrusion·Max Ray Distance 부족  | 값을 늘리거나 Cage 사용                              |
| 노멀 맵이 위아래로 뒤집혀 보임 | 녹색 채널 방향 차이              | 엔진 설정 또는 이미지의 녹색 채널 반전               |
| 콜리전이 들어오지 않음         | 이름 규칙 불일치                 | 엔진별 접두사·접미사와 렌더 메시 이름 확인           |
| 모디파이어 결과가 빠짐         | Apply Modifiers 꺼짐             | 내보내기 옵션 켜기 또는 모디파이어 적용              |

[⬆ 목차로 돌아가기](#목차)

---

## 함께 보기

- [Blender 게임 이펙트 리소스](./blender_game_vfx.md) — 스킬·장비 이펙트용 메시·텍스처
- [Blender 게임 캐릭터 동작](./blender_game_character_motion.md) — 스킬 시전·공격 모션
- [Blender 게임 아트 자료 목록](./blender_game_art_resources.md) — 애드온과 무료 에셋
- [Blender 모디파이어](./blender_modifiers.md) — Decimate·Bevel 등
- [Blender 파일 형식](./blender_file_formats.md) — glTF·FBX 내보내기 기본값

---

## 참고 자료

- Blender Manual: [Snapping](https://docs.blender.org/manual/en/latest/editors/3dview/controls/snapping.html) · [Apply](https://docs.blender.org/manual/en/latest/scene_layout/object/editing/apply.html) · [Scene Properties](https://docs.blender.org/manual/en/latest/scene_layout/scene/properties.html) — ★★★☆☆
- Blender Manual: [Cycles Baking](https://docs.blender.org/manual/en/latest/render/cycles/baking.html) · [Decimate](https://docs.blender.org/manual/en/latest/modeling/modifiers/generate/decimate.html) · [Asset Libraries](https://docs.blender.org/manual/en/latest/files/asset_libraries/introduction.html) — ★★★☆☆
- Blender Manual: [glTF 2.0](https://docs.blender.org/manual/en/latest/addons/scene_gltf2.html) · [FBX (legacy)](https://docs.blender.org/manual/en/latest/files/import_export/fbx_legacy.html) — ★★★☆☆
- Khronos: [glTF 2.0 규격](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html) — ★★★☆☆
- Unreal: [FBX Static Mesh Pipeline](https://dev.epicgames.com/documentation/en-us/unreal-engine/fbx-static-mesh-pipeline-in-unreal-engine) — ★★★☆☆
- Godot: [Node type customization](https://docs.godotengine.org/en/stable/tutorials/assets_pipeline/importing_3d_scenes/node_type_customization.html) · [Mesh LOD](https://docs.godotengine.org/en/stable/tutorials/3d/mesh_lod.html) — ★★★☆☆
- Unity: [Model Import Settings](https://docs.unity3d.com/Manual/FBXImporter-Model.html) · [Mesh Collider](https://docs.unity3d.com/Manual/class-MeshCollider.html) — ★★★☆☆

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
