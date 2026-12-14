# Blender 게임 아트 자료 목록
<!-- reference: _reference/blender_game_art_official_notes.md -->

Blender로 게임 맵·아이템·이펙트·캐릭터 동작을 만들 때 쓸 만한 애드온, 엔진 연결 도구, 무료 에셋·텍스처·모션 자료를 모았습니다. 항목마다 라이선스, 버전, 지원 Blender 버전, 유지 상태를 적습니다. 2026-12-05에 GitHub API, Blender Extensions API, 각 공식 페이지로 확인한 조사 목록이며, 설치·실행해 본 결과는 아닙니다.

- 버전·날짜·별 수는 확인 당시 값이며 바뀝니다. 쓰기 전에 원래 페이지를 다시 확인합니다.
- Blender Extensions 항목의 지원 버전은 API의 최소 버전만 확인했습니다. 최신 버전(5.3)에서의 동작은 확인하지 않았습니다.
- AI agent skill과 Blender MCP는 [Blender MCP와 게임 아트 skill](../../06_ai_tools/game_skills/blender_mcp_and_art_skills.md)에 따로 정리했습니다.

## 목차

| 섹션                                                                                                        |
|-------------------------------------------------------------------------------------------------------------|
| [1. 고르는 기준](#1-고르는-기준) / [2. 맵·아이템 애드온](#2-맵아이템-애드온) / [3. 엔진 연결](#3-엔진-연결) |
| [4. 리깅·리타겟팅](#4-리깅리타겟팅) / [5. 이펙트·플립북](#5-이펙트플립북)                                   |
| [6. 무료 에셋·텍스처](#6-무료-에셋텍스처) / [7. 모션 자료](#7-모션-자료) / [8. 미확인](#8-미확인)           |

---

## 1. 고르는 기준

| 기준            | 확인할 것                                                                              |
|-----------------|----------------------------------------------------------------------------------------|
| 유지 상태       | 마지막 갱신이 1년 넘었거나 보관(archived)된 저장소는 최신 Blender에서 깨질 수 있음     |
| 지원 버전       | 쓰는 Blender 버전(5.x, LTS)이 지원 범위 안인지. 4.2부터 확장(Extensions) 형식으로 바뀜 |
| 애드온 라이선스 | Blender 애드온은 대부분 GPL. 애드온으로 만든 결과물(모델·텍스처)의 권리와는 별개       |
| 에셋 라이선스   | CC0는 출처 표기 없이 상업 사용 가능. CC BY는 표기 필요, NC는 상업 사용 불가            |
| 공식 여부       | 엔진 회사·도구 회사가 직접 내는 것인지, 개인 저장소인지                                |

- 확장 형식과 설치·켜기 범위는 [Blender 애드온](./blender_addons.md)에 있습니다.
- 유료 애드온은 판매처 표기만 확인했습니다. 라이선스 조건은 구매 전에 판매처에서 확인합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 2. 맵·아이템 애드온

| 애드온                                          | 용도                                | 라이선스 | 버전·날짜               | 지원 Blender     | 상태                   |
|-------------------------------------------------|-------------------------------------|----------|-------------------------|------------------|------------------------|
| [Texel Density Checker][tdc]                    | texel density 측정·맞춤             | GPL-3.0  | v2026.1.1 (2026-07-06)  | 4.2 이상         | 유지 중                |
| [TexTools][textools]                            | UV 도구, 베이크, texel density      | GPL-3.0  | v1.6.1 (2024-03-13)     | 3.2 이상(README) | 2024-12 이후 갱신 없음 |
| [Material Combiner][matcomb]                    | 여러 재질을 아틀라스 한 장으로 합침 | GPL-3.0  | 2.1.2.9 (2023-11-20)    | 미확인           | 2025-11 push           |
| Game Tools (`blender_game_tools`)               | 게임 에셋 작업 보조                 | GPL-3.0+ | 0.3.2                   | 4.2 이상         | Extensions 등록        |
| Game Asset Optimizer (`asset_optimizer`)        | 면 줄이기, LOD, 두 번째 UV          | GPL-3.0+ | 1.0.2                   | 4.2 이상         | Extensions 등록        |
| LODGen (`lod_gen`)                              | LOD 생성                            | GPL-3.0+ | 0.0.5                   | 4.5 이상         | 초기 버전              |
| EasyMesh Batch Exporter                         | 여러 객체를 파일별로 내보내기       | GPL-3.0+ | 1.6.2                   | 4.2 이상         | Extensions 등록        |
| Super Duper Batch Exporter                      | 여러 객체를 파일별로 내보내기       | GPL-3.0+ | 2.9.3                   | 4.2 이상         | Extensions 등록        |
| Texel Kit, Polygraph, Mat-Baker, Zen UV Checker | texel·면 수 예산·PBR 베이크·UV 확인 | GPL-3.0+ | 1.0.1·1.1.0·1.2.0·1.5.1 | 4.2 이상         | Extensions 등록        |

- 괄호 안은 Blender Extensions의 확장 ID입니다. Preferences > Get Extensions에서 이 이름으로 찾습니다.
- UV 패킹 전용 무료 애드온은 확인하지 못했습니다. 기본 기능 Pack Islands로 대신합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 3. 엔진 연결

| 도구                                                      | 대상 엔진 | 라이선스 | 버전·날짜           | 상태                                                  |
|-----------------------------------------------------------|-----------|----------|---------------------|-------------------------------------------------------|
| [Send to Unreal (Epic BlenderTools)][s2u]                 | Unreal    | MIT      | 2.4.3 (2023-11-09)  | Epic 공식. 보관은 아니나 코드 갱신은 2024-07이 마지막 |
| [Blender for UnrealEngine][bfu]                           | Unreal    | GPL-3.0  | v4.4.8 (2026-07-22) | 유지 중(2026-12 push)                                 |
| [Godot Blender Exporter][gbe]                             | Godot     | GPL-2.0  | 릴리스 없음         | README가 실험적이라며 glTF를 권장                     |
| Goblend (`goblend`)                                       | Godot     | GPL-3.0+ | 2.2.1               | Extensions 등록, 4.5.7 이상                           |
| OMI Physics Body glTF (`omi_physics_body_gltf_extension`) | Godot 등  | GPL-3.0+ | 1.6.5               | glTF에 충돌 형상을 실음. 5.0 이상                     |

- 연결 도구가 멈추면 엔진 버전이 바뀔 때 함께 깨집니다. 표준 경로(Godot은 glTF, Unity·Unreal은 FBX)를 기본으로 두고 연결 도구는 편의로 씁니다.

[⬆ 목차로 돌아가기](#목차)

---

## 4. 리깅·리타겟팅

| 도구                            | 용도                                 | 라이선스 | 버전·날짜                 | 상태                         |
|---------------------------------|--------------------------------------|----------|---------------------------|------------------------------|
| Rigify                          | 자동 리깅(Blender 동봉)              | GPL      | Blender와 함께            | 5.x 동봉 여부 미확인         |
| [Rokoko Studio Live][rokoko]    | 모션 캡처 연결, 리타겟팅             | LGPL-3.0 | v1-4-4 (2026-11-12)       | Rokoko 공식, 유지 중         |
| Retarget (Extensions)           | 리타겟팅(Expy Kit·AnimAide 파생)     | GPL-3.0  | 미확인                    | Blender 5 이상 전용          |
| [rigify-game-exporter][rge]     | Rigify 리그를 게임용으로 내보내기    | GPL-3.0  | 릴리스 없음(2026-09 push) | 소규모                       |
| [GameRig][gamerig]              | Rigify 기능 세트, 게임용 뼈대        | 미확인   | 미확인                    | Blender 2.92 기준, 오래됨    |
| [rigify_gamerig_extension][rgx] | Rigify 게임용 뼈대                   | GPL-3.0  | 0.0.2 (2023-03-21)        | 갱신 없음                    |
| [Mixamo Converter][mixconv]     | Mixamo 동작을 Unreal 루트 모션용으로 | GPL-3.0  | 릴리스 없음(2024-03 push) | 갱신 없음                    |
| Game Rig Tools (유료)           | Rigify 리그를 게임용으로 변환        | 상용     | 미확인                    | 판매처 표기 Blender 3.0~4.5  |
| Auto-Rig Pro (유료)             | 자동 리깅, 리타겟팅, 엔진별 내보내기 | 상용     | 미확인                    | 판매처 표기 Blender 2.93~5.2 |
| [Expy Kit][expy]                | 리그 변환·리타겟팅                   | 미확인   | 미확인                    | 미확인                       |

- Rigify-To-Unity(MIT)는 2021년 이후 갱신이 없어 표에서 뺐습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 5. 이펙트·플립북

| 애드온                          | 용도                                      | 라이선스                                  | 버전·날짜           | 지원 Blender | 상태              |
|---------------------------------|-------------------------------------------|-------------------------------------------|---------------------|--------------|-------------------|
| [sprite-sheet-generator][ssg]   | 애니메이션을 PNG 시트와 JSON으로          | GPL-3.0                                   | v2.0.0 (2026-05-01) | 3.6 이상     | 유지 중           |
| [Blender Flipbook Manager][bfm] | 시퀀스·시트 가져오기·나누기·시트 내보내기 | GPL-3.0                                   | v1.0.8 (2026-07-10) | 5.0 이상     | 유지 중           |
| [SpriteSheetMaker][ssm]         | 3D를 2D 스프라이트 시트로                 | GitHub 표시 MIT, manifest GPL-3.0+ 불일치 | 5.3.1 (2026-09-08)  | 5.1 이상     | 유지 중           |
| [Blender Flipbook Maker][bfmk]  | 게임 VFX 플립북 렌더(OpenCV 사용)         | MIT(manifest는 MIT와 GPL-2.0+)            | v0.0.1              | 4.2 이상     | 2024-12 이후 없음 |
| [SpriteAtlasAddon][sa]          | 애니메이션을 여러 각도 시트로 렌더        | MIT                                       | 릴리스 없음         | 미확인       | 2026-04 push      |

- 무기 트레일·베기 궤적 메시를 만드는 전용 공개 도구는 GitHub 검색에서 찾지 못했습니다. 엔진의 트레일 기능이나 직접 모델링으로 만듭니다([게임 이펙트 리소스](./blender_game_vfx.md) 2절).
- [Effekseer](https://github.com/effekseer/Effekseer)(MIT, 1.80.8, 2026-10-30)는 Blender 애드온이 아니라 별도 이펙트 제작 도구입니다. Blender에서 만든 FBX·glTF 메시를 가져와 씁니다.

[⬆ 목차로 돌아가기](#목차)

---

## 6. 무료 에셋·텍스처

| 자료                            | 내용               | 라이선스(원문 확인)                                |
|---------------------------------|--------------------|----------------------------------------------------|
| [Poly Haven][polyhaven]         | HDRI, 텍스처, 모델 | 모두 CC0, 상업 사용 가능                           |
| [ambientCG][ambientcg]          | PBR 텍스처, HDRI   | CC0 1.0, 상업 사용 가능                            |
| [Kenney][kenney]                | 2D·3D 게임 에셋    | 에셋 페이지의 게임 에셋은 CC0, 출처 표기 불필요    |
| [Kenney Particle Pack][kpp]     | 이펙트 텍스처 80장 | CC0                                                |
| [Quaternius][quaternius]        | 로우폴리 모델·키트 | 키트마다 CC0 또는 QAL(직접 재판매만 금지)          |
| [Brackeys VFX Bundle][brackeys] | 이펙트 텍스처      | CC0, 원하는 만큼 지불(0원 가능)                    |
| [Effekseer 샘플][efksample]     | 이펙트 샘플        | 대부분 CC0(출처 표기 요청). "Old" 묶음은 별도 조건 |
| [OpenGameArt][oga]              | 여러 작가의 에셋   | 작품마다 다름(CC0, CC BY, GPL 등). 항목별 확인     |

[⬆ 목차로 돌아가기](#목차)

---

## 7. 모션 자료

| 자료                  | 조건                                                                       |
|-----------------------|----------------------------------------------------------------------------|
| [Mixamo][mixamo]      | 무료, 개인·상업 프로젝트에 royalty-free. 현행 약관 원문은 미확인           |
| [CMU Mocap][cmu]      | 상용 제품에 포함 가능, 데이터 재판매 금지. 4TU의 FBX 변환본은 CC BY-NC 4.0 |
| [Quaternius UAL][ual] | CC0. UAL 2는 일부만 무료                                                   |
| [FreeMoCap][fmc]      | 영상 기반 모션 캡처 도구, AGPL-3.0, v2.0.0-alpha.26(2026-11-11)            |

- 동작을 쓰는 방법과 리타겟팅은 [게임 캐릭터 동작](./blender_game_character_motion.md) 7절에 있습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 8. 미확인

| 구분      | 내용                                                                       |
|-----------|----------------------------------------------------------------------------|
| 🟡 미확인 | 모든 애드온의 설치·실행, Blender 5.3에서의 동작                            |
| 🟡 미확인 | Blender Extensions 항목의 갱신 날짜·내려받기 수(API에 없음)                |
| 🟡 미확인 | Expy Kit·GameRig 라이선스, Retarget 버전, 유료 애드온의 최신 버전          |
| 🟡 미확인 | Mixamo 현행 약관 원문, OpenGameArt 개별 이펙트 묶음의 라이선스(페이지 403) |
| 🟡 미확인 | SpriteSheetMaker의 실제 라이선스(GitHub 표시와 manifest 불일치)            |

[⬆ 목차로 돌아가기](#목차)

---

## 함께 보기

- [Blender 게임 맵·아이템 제작 흐름](./blender_game_asset_workflow.md)
- [Blender 게임 이펙트 리소스](./blender_game_vfx.md)
- [Blender 게임 캐릭터 동작](./blender_game_character_motion.md)
- [Blender 애드온](./blender_addons.md) — 확장 설치와 켜기 범위

---

## 참고 자료

- Blender: [Extensions API](https://extensions.blender.org/api/v1/extensions/) — ★★★☆☆
- 각 표의 링크(GitHub 저장소, 공식 라이선스 페이지) — ★★☆☆☆

[tdc]: https://github.com/mrven/Blender-Texel-Density-Checker
[textools]: https://github.com/franMarz/TexTools-Blender
[matcomb]: https://github.com/Grim-es/material-combiner-addon
[s2u]: https://github.com/EpicGames/BlenderTools
[bfu]: https://github.com/xavier150/Blender-For-UnrealEngine-Addons
[gbe]: https://github.com/godotengine/godot-blender-exporter
[rokoko]: https://github.com/Rokoko/rokoko-studio-live-blender
[rge]: https://github.com/aleksa2808/rigify-game-exporter
[gamerig]: https://github.com/Arminando/GameRig
[rgx]: https://github.com/cgtinker/rigify_gamerig_extension
[mixconv]: https://github.com/enziop/mixamo_converter
[expy]: https://github.com/pKrime/Expy-Kit
[ssg]: https://github.com/GameSomeStudio/sprite-sheet-generator
[bfm]: https://github.com/Alkionei/Blender_Flipbook_Manager
[ssm]: https://github.com/ManasMakde/SpriteSheetMaker
[bfmk]: https://github.com/shady-poly/Blender-Flipbook-Maker
[sa]: https://github.com/Mattline1/SpriteAtlasAddon
[polyhaven]: https://polyhaven.com/license
[ambientcg]: https://ambientcg.com/license
[kenney]: https://kenney.nl/support
[kpp]: https://kenney.nl/assets/particle-pack
[quaternius]: https://quaternius.com/faq.html
[brackeys]: https://brackeysgames.itch.io/brackeys-vfx-bundle
[efksample]: https://effekseer.github.io/en/contribute.html
[oga]: https://opengameart.org/content/faq
[mixamo]: https://helpx.adobe.com/creative-cloud/faq/mixamo-faq.html
[cmu]: https://mocap.cs.cmu.edu/resources.php
[ual]: https://quaternius.com/packs/universalanimationlibrary.html
[fmc]: https://github.com/freemocap/freemocap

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

**마지막 업데이트**: 2026-12-14

© 2026 siasia86. Licensed under CC BY 4.0.
