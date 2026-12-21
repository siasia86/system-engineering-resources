# Blender 게임 캐릭터 동작
<!-- reference: _reference/blender_game_art_official_notes.md -->

게임 캐릭터의 스킬 시전·공격 동작을 Blender로 만들어 엔진에 넘기는 방법을 정리합니다. 동작의 구조(예비 동작 → 타격 → 회복) → 게임용 리그 준비 → 동작 세트 관리 → 루트 모션 → 내보내기 → 엔진 가져오기 → 모션 데이터와 리타겟팅 순서입니다. 키프레임·뼈대·스키닝 같은 기초는 [애니메이션과 리깅](./blender_animation_rigging.md)에 있습니다.

- 기준 버전: Blender 5.3 (2026-12-05 확인), LTS는 5.2·4.5
- 조사 문서입니다. 공식 문서·엔진 문서·공개 강연 자료를 대조했고, 이 문서의 절차를 실행해 보지는 않았습니다.
- Blender 공식 매뉴얼 일부(NLA, Bone Constraints, Rigify 본문, FBX의 일부 옵션 설명)는 이번 조사에서 본문을 직접 읽지 못했습니다. 해당 내용은 "미확인"으로 표시합니다.

## 목차

| 섹션                                                                                               |
|----------------------------------------------------------------------------------------------------|
| [1. 스킬 동작의 구조](#1-스킬-동작의-구조) / [2. 게임용 리그](#2-게임용-리그)                      |
| [3. 동작 세트 관리](#3-동작-세트-관리) / [4. 루트 모션](#4-루트-모션) / [5. 내보내기](#5-내보내기) |
| [6. 엔진 가져오기](#6-엔진-가져오기) / [7. 모션 데이터와 리타겟팅](#7-모션-데이터와-리타겟팅)      |
| [8. 트러블슈팅](#8-트러블슈팅)                                                                     |

---

## 1. 스킬 동작의 구조

공격·스킬 동작은 보통 세 구간으로 나눕니다.

| 구간                    | 하는 일                              | 게임에서의 의미                                |
|-------------------------|--------------------------------------|------------------------------------------------|
| 예비 동작(anticipation) | 힘을 모으는 자세, 팔을 뒤로 당김     | 상대(또는 플레이어)가 공격을 읽을 수 있는 시간 |
| 타격(attack, active)    | 실제로 휘두르거나 기를 내뿜는 순간   | 판정(hitbox)이 켜지는 구간                     |
| 회복(recovery)          | 동작을 마무리하고 기본 자세로 돌아감 | 다음 행동을 못 하는 빈틈, 캔슬 가능 구간을 둠  |

공개 강연·분석 자료에서 확인한 내용입니다.

- 예비 동작은 한 프레임만 있어도 동작이 읽히기 쉬워진다고 설명합니다(Skullgirls, GDC 2014 Animation Bootcamp).
- Dark Souls 3 적 공격 분석에서는 판정이 실제로 켜지는 구간이 2~4프레임 정도로 짧았습니다(Game Developer 기사).
- 강한 타격은 맞는 순간 몇 프레임 멈추는 hitstop으로 강조합니다(Devil May Cry 5 디렉터 인터뷰, GDC 2019 관련 기사).
- 타격 프레임, 무적 구간 같은 정보는 애니메이션 이벤트 태그로 관리합니다(The Last of Us Part II, GDC 2021 관련 기사).
- 캔슬 가능 구간(cancel window)을 어떻게 두느냐에 따라 조작감이 둔해지거나 날렵해집니다(God of War 전투 설계 분석).

Blender 작업에 옮기면 다음과 같습니다.

- 타격 프레임 번호를 Timeline 마커(`M`)로 표시해 두고 이름을 붙입니다(예: `hit`, `cancel_start`). 엔진으로 마커가 넘어가는지는 형식·엔진마다 달라 미확인이므로, 프레임 번호를 따로 기록해 엔진 이벤트로 다시 넣는 방식이 안전합니다.
- 이펙트(베기 궤적, 기공파)는 타격 프레임에 맞춰 재생되므로, 이펙트 담당과 같은 프레임 번호를 공유합니다([게임 이펙트 리소스](./blender_game_vfx.md)).
- 동작 하나를 예비·타격·회복 세 Action으로 나누어 엔진에서 이어 붙이는 방식도 있습니다. 캔슬 처리를 엔진에서 세밀하게 할 수 있습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 2. 게임용 리그

### 2.1 Rigify

Rigify는 Blender에 들어 있는 자동 리깅 도구입니다. 사람형 기본 뼈대(metarig)를 캐릭터에 맞춘 뒤 Generate Rig를 누르면 조작용 컨트롤과 IK·FK 전환을 갖춘 리그가 만들어집니다.

- 4.2부터 많은 애드온이 Extensions 플랫폼으로 옮겨졌지만 Rigify는 기본 동봉(core) 애드온으로 남았습니다. 소스의 `scripts/addons_core/rigify`가 4.2.0·5.2.5·5.3.0 태그에 모두 있습니다(2026-12-21 확인). 기본으로 꺼져 있으므로 Preferences > Add-ons에서 Rigify를 검색해 켭니다.
- Rigify 리그는 뼈 이름에 접두사로 역할을 나눕니다. `DEF-`(메시를 변형하는 뼈), `ORG-`(원본), `MCH-`(내부 계산), 접두사 없는 컨트롤 뼈입니다.

### 2.2 Rigify를 게임에 쓸 때의 문제

| 문제                             | 설명                                                                                 | 대응                                                |
|----------------------------------|--------------------------------------------------------------------------------------|-----------------------------------------------------|
| 뼈가 너무 많음                   | 컨트롤·계산용 뼈까지 내보내면 엔진 뼈 수가 크게 늘어남                               | FBX의 Only Deform Bones로 `DEF-` 뼈만 내보냄        |
| 변형 뼈 계층이 끊김              | `DEF-` 뼈끼리 부모·자식 관계가 metarig과 달라짐(예: 골반 뼈가 root나 척추 밑이 아님) | 게임용 뼈대로 다시 정리하는 애드온·스크립트 사용    |
| 제약(constraint)이 넘어가지 않음 | IK·Copy Transforms 같은 제약은 FBX에 실리지 않음                                     | 내보낼 때 애니메이션을 굽기(bake)                   |
| 루트 뼈 문제                     | Unreal 루트 모션은 계층 맨 위 뼈만 씀                                                | 맨 위에 `root` 뼈 하나를 두고 나머지를 그 아래에 둠 |

- 이 문제를 줄이는 도구로 rigify-game-exporter, GameRig, Game Rig Tools(유료), Auto-Rig Pro(유료, 엔진별 내보내기 설정 포함)가 있습니다. 버전·라이선스·유지 상태는 [자료 목록](./blender_game_art_resources.md) 4절에 있습니다.
- Rigify를 쓰지 않고 뼈를 직접 만들면 계층 문제는 없지만, IK·FK 전환 같은 조작 편의를 직접 꾸며야 합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 3. 동작 세트 관리

스킬이 늘어나면 동작이 수십 개가 됩니다. Action 하나를 동작(clip) 하나로 두는 것이 관리의 기본입니다.

| 기능                      | 쓰임                                                                                              |
|---------------------------|---------------------------------------------------------------------------------------------------|
| Action                    | 동작 하나. 이름이 엔진의 clip 이름이 됨                                                           |
| Slotted Actions(4.4 이후) | Action 하나가 여러 data-block의 애니메이션을 슬롯으로 담음. 옛 파일은 Legacy Slot으로 자동 변환됨 |
| NLA 편집기                | Action을 클립처럼 늘어놓고 이어 붙이거나 섞음. 동작 목록을 한눈에 보는 데도 씀                    |
| Pose Library              | 자주 쓰는 자세(주먹 쥐기, 기본 자세)를 Pose Asset으로 저장하고 Asset Shelf에서 적용               |
| Fake User                 | 쓰지 않는 Action이 저장할 때 지워지지 않게 함                                                     |

- 이름 규칙을 정해 둡니다(예: `skill_fireball_cast`, `atk_combo_01`). Godot은 이름이 `loop`나 `cycle`로 시작하거나 끝나면 반복 동작으로 가져옵니다.
- Pose Asset은 Asset으로 표시한 한 프레임짜리 Action입니다. Action Editor의 Create Pose Asset으로 만듭니다.
- 5.0에서 옛 Action Python API(`action.fcurves` 등)가 제거되어 4.4 이전에 만든 내보내기·리타겟팅 스크립트가 깨질 수 있다는 글이 있습니다. 공식 릴리스 노트와는 대조하지 못했습니다(미확인). 기존 스크립트를 쓰면 5.x에서 먼저 시험합니다. 5.x의 Action 구조는 [애니메이션과 리깅](./blender_animation_rigging.md) 3절에 있습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 4. 루트 모션

루트 모션(root motion)은 동작 안에 들어 있는 몸 전체의 이동(돌진 베기, 뒤로 물러나기)을 엔진이 캐릭터 위치 이동으로 바꿔 쓰는 방식입니다. 동작과 실제 이동 거리가 정확히 맞습니다.

| 엔진   | 방식                                                                                                                                            |
|--------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| Unity  | 몸 변환을 Root Transform으로 투영. 회전·Y·XZ 축별 Bake Into Pose 선택. Animator의 Apply Root Motion으로 적용. Generic 리그는 Root node 지정     |
| Unreal | Animation Sequence·Montage마다 Enable Root Motion을 켬. AnimBP의 Root Motion Mode를 "Root Motion from Montages Only"로 둘 수 있음. 루트 뼈 필요 |
| Godot  | AnimationMixer의 `root_motion_track`을 지정하고 `get_root_motion_position()` 등으로 이동량을 읽어 캐릭터를 움직임                               |

- Blender에서는 맨 위 `root` 뼈를 바닥 높이에 두고, 이동은 `root` 뼈에, 몸의 출렁임은 골반 뼈에 키를 넣습니다(관행).
- 제자리 동작(in-place)과 루트 모션 동작을 섞어 쓰면 엔진 설정이 복잡해집니다. 프로젝트에서 한 방식을 정합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 5. 내보내기

| 형식 | 동작 여러 개 내보내기                                                                       | 메모                                                                                |
|------|---------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------|
| FBX  | All Actions를 켜면 아마추어에 맞는 모든 Action을 clip으로, 끄면 현재 Action만               | Only Deform Bones, Add Leaf Bones, Bake Animation 설명은 매뉴얼에 비어 있음(미확인) |
| glTF | Animation 모드 Actions(Action마다 animation 하나), Active actions merged, NLA Tracks, Scene | 모드 설명은 옛 매뉴얼 기준(미확인)                                                  |

- FBX의 Add Leaf Bones는 5.3 초기값이 켜짐입니다([공식 노트](../../_reference/blender_official_notes.md) 8절). 엔진에서 뼈 끝마다 `_end` 뼈가 생기므로 게임용은 끄는 경우가 많습니다(관행).
- 제약을 쓴 리그는 Bake Animation을 켠 상태로 내보내야 엔진에서 같은 동작이 나옵니다.
- 형식별 기본값과 축·단위는 [파일 형식](./blender_file_formats.md) 4~6절에 있습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 6. 엔진 가져오기

| 엔진   | 확인할 설정                                                                                                  |
|--------|--------------------------------------------------------------------------------------------------------------|
| Unity  | Rig 탭에서 Humanoid(사람형, Avatar로 뼈 매핑해 다른 캐릭터 동작 공유) 또는 Generic(Root node 지정) 선택      |
| Unreal | 같은 Skeleton 자산을 공유하는 메시끼리 동작을 함께 씀. Montage로 예비·타격·회복 구간과 이벤트(Notify)를 다룸 |
| Godot  | Animation Library로 가져와 AnimationPlayer에서 참조. FPS·Trimming 옵션과 `.blend` 전용 옵션이 있음           |

- 엔진 쪽 이벤트(Unity Animation Event, Unreal Anim Notify, Godot 메서드 호출 트랙)에 1절에서 기록한 타격 프레임을 넣습니다.
- Unreal의 Montage와 Notify는 이번 조사에서 공식 문서 본문을 대조하지 않았습니다(미확인).

[⬆ 목차로 돌아가기](#목차)

---

## 7. 모션 데이터와 리타겟팅

리타겟팅(retargeting)은 다른 뼈대에 맞춰 만든 동작을 내 캐릭터 뼈대로 옮기는 작업입니다. 모션 캡처 데이터나 공개 동작 묶음을 쓸 때 필요합니다.

| 도구·기능                    | 설명                                                                               |
|------------------------------|------------------------------------------------------------------------------------|
| Rokoko Studio Live(Blender)  | Rokoko 공식 애드온(LGPL-3.0). 리타겟팅 기능은 유료 계정 없이 쓸 수 있다고 안내함   |
| Retarget(Blender Extensions) | Expy Kit과 AnimAide에서 갈라져 나온 확장(GPL-3.0). Blender 5 이상 전용             |
| Godot 리타겟팅               | BoneMap과 SkeletonProfileHumanoid로 뼈를 맞추고 Rest Fixer로 기본 자세 차이를 고침 |
| Unity Humanoid               | Avatar 매핑으로 사람형 동작을 다른 사람형 캐릭터에 공유                            |

| 모션 자료      | 조건                                                                                                               |
|----------------|--------------------------------------------------------------------------------------------------------------------|
| Mixamo         | 무료. 개인·상업 프로젝트에 royalty-free로 사용 가능. 원본 파일 재배포 금지 등 세부 조건은 현행 약관 원문 미확인    |
| CMU Mocap      | 상용 제품에 포함해 사용 가능, 데이터 자체 재판매 금지. 다른 곳의 FBX 변환본(4TU)은 CC BY-NC 4.0이라 상업 사용 불가 |
| Quaternius UAL | CC0. Universal Animation Library 2는 일부만 무료                                                                   |
| FreeMoCap      | 영상으로 모션 캡처하는 오픈 소스(AGPL-3.0). 도구 라이선스이며 만든 동작의 권리와는 별개                            |

- 무술·격투 같은 특수 동작은 공개 묶음에 원하는 것이 없는 경우가 많습니다. 공개 동작은 기본 이동·피격·사망 같은 공통 동작에 쓰고, 스킬 동작은 직접 키프레임으로 만드는 조합이 현실적입니다.
- 라이선스는 묶음마다 다르고 바뀔 수 있습니다. 내려받을 때 라이선스 원문을 함께 보관합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 8. 트러블슈팅

| 증상                              | 원인                                 | 해결                                                  |
|-----------------------------------|--------------------------------------|-------------------------------------------------------|
| 엔진에서 뼈가 수백 개             | 컨트롤·계산용 뼈까지 내보냄          | Only Deform Bones, 게임용 뼈대 정리                   |
| 엔진에서 동작이 Blender와 다름    | 제약이 굽혀지지 않음                 | Bake Animation 켜고 다시 내보내기                     |
| 뼈 끝마다 `_end` 뼈가 생김        | Add Leaf Bones 켜짐                  | 옵션 끄기                                             |
| 동작이 하나만 들어옴              | All Actions 꺼짐, NLA 설정           | All Actions 켜기 또는 glTF Animation 모드 확인        |
| 돌진 동작 후 캐릭터가 제자리로 튐 | 루트 모션 미설정                     | 엔진 루트 모션 켜기, 이동을 `root` 뼈에 넣었는지 확인 |
| 저장 후 동작이 사라짐             | Action 사용자 0                      | Fake User 켜기                                        |
| 옛 스크립트가 5.x에서 오류        | Action API 변경                      | Slotted Actions 경로로 스크립트 수정                  |
| 리타겟팅 후 팔이 비틀림           | 기본 자세(T·A 포즈)와 뼈 회전축 차이 | 기본 자세 맞추기, 엔진 Rest Fixer·Avatar 설정 확인    |

[⬆ 목차로 돌아가기](#목차)

---

## 함께 보기

- [Blender 애니메이션과 리깅](./blender_animation_rigging.md) — 키프레임, 뼈대, 스키닝 기초
- [Blender 게임 이펙트 리소스](./blender_game_vfx.md) — 타격 프레임에 맞출 이펙트
- [Blender 게임 아트 자료 목록](./blender_game_art_resources.md) — 리깅·리타겟팅 도구와 모션 자료
- [Blender 게임 맵·아이템 제작 흐름](./blender_game_asset_workflow.md) — 단위·축·내보내기 점검

---

## 참고 자료

- Blender: [4.4 릴리스(Slotted Actions)](https://www.blender.org/press/blender-4-4-release) · [Pose Library](https://docs.blender.org/manual/en/5.0/animation/armatures/posing/editing/pose_library.html) · [FBX](https://docs.blender.org/manual/en/5.0/addons/import_export/scene_fbx.html) · [Rigify](https://docs.blender.org/manual/en/latest/addons/rigify/index.html) — ★★★☆☆
- Blender 개발자 포럼: [4.2 이후 애드온 동봉 변경](https://devtalk.blender.org/t/changes-to-add-on-bundling-4-2-onwards/34593) — ★★☆☆☆
- Unity: [Root Motion](https://docs.unity.com/en-us/engine/current/manual/animation-section/animation-mecanim/avatar-creationand-setup/root-motion) · [Rig 탭](https://docs.unity3d.com/Manual/FBXImporter-Rig.html) — ★★★☆☆
- Unreal: [Root Motion](https://dev.epicgames.com/documentation/en-us/unreal-engine/root-motion-in-unreal-engine) — ★★★☆☆
- Godot: [Import configuration](https://docs.godotengine.org/en/stable/tutorials/assets_pipeline/importing_3d_scenes/import_configuration.html) · [Retargeting 3D Skeletons](https://docs.godotengine.org/en/stable/tutorials/assets_pipeline/retargeting_3d_skeletons.html) · [AnimationMixer](https://docs.godotengine.org/en/stable/classes/class_animationmixer.html) — ★★★☆☆
- 공격 동작 설계: [Dark Souls 3 적 공격 분석](https://www.gamedeveloper.com/game-platforms/anatomy-of-an-enemy-attack-in-dark-souls-3) · [GDC 2014 Animation Bootcamp](https://gdcvault.com/play/1020575/Animation-Bootcamp-Fluid-and-Powerful) · [God of War 캔슬 설계](https://www.gamedeveloper.com/game-platforms/combat-canceled-i-god-of-war-i-action-game-design) — ★★☆☆☆
- 모션 자료: [Mixamo FAQ](https://helpx.adobe.com/creative-cloud/faq/mixamo-faq.html) · [CMU Mocap](https://mocap.cs.cmu.edu/resources.php) · [Quaternius UAL](https://quaternius.com/packs/universalanimationlibrary.html) · [FreeMoCap](https://github.com/freemocap/freemocap) — ★★☆☆☆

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

**마지막 업데이트**: 2026-12-21

© 2026 siasia86. Licensed under CC BY 4.0.
