# Blender 쿼터뷰(아이소메트릭) MMORPG 에셋 제작
<!-- reference: _reference/blender_game_art_official_notes.md -->

2.5D 쿼터뷰(아이소메트릭) MMORPG의 지형 타일, 건물, 소품, 8방향 캐릭터·몬스터 스프라이트를 Blender로 만들고, AI agent와 코드로 반복 작업을 자동화하는 흐름을 정리합니다. 3D로 만들어 쿼터뷰 고정 카메라로 렌더한 뒤 스프라이트·타일로 굽는 방식을 중심으로 다룹니다. 2026-12-08에 Blender Extensions API, GitHub API, Hugging Face API, 웹 검색으로 확인한 조사 문서이며, 설치·렌더해 본 결과는 아닙니다.

- 3D 소품 제작 흐름은 [게임 맵·아이템 제작 흐름](./blender_game_asset_workflow.md), 이펙트는 [게임 이펙트 리소스](./blender_game_vfx.md), 동작은 [게임 캐릭터 동작](./blender_game_character_motion.md)에 있습니다.
- AI 이미지 생성 도구 전반은 [AI 2D 게임 에셋 생성 오픈소스](../ai_image/ai_2d_game_asset_generation.md), Blender MCP는 [Blender MCP와 게임 아트 skill](../../06_ai_tools/game_skills/blender_mcp_and_art_skills.md)에 있습니다.

## 목차

| 섹션                                                                                                                   |
|------------------------------------------------------------------------------------------------------------------------|
| [1. 왜 3D로 만들어 굽는가](#1-왜-3d로-만들어-굽는가) / [2. 제작 흐름](#2-제작-흐름)                                    |
| [3. 쿼터뷰 카메라와 타일 규격](#3-쿼터뷰-카메라와-타일-규격) / [4. 8방향 렌더](#4-8방향-렌더)                          |
| [5. 렌더 도구](#5-렌더-도구) / [6. 다듬기와 맵 배치](#6-다듬기와-맵-배치) / [7. AI 생성의 자리](#7-ai-생성의-자리)     |
| [8. agent로 자동화](#8-agent로-자동화) / [9. 참고할 오픈소스 게임](#9-참고할-오픈소스-게임) / [10. 미확인](#10-미확인) |

---

## 1. 왜 3D로 만들어 굽는가

쿼터뷰 MMORPG는 캐릭터 하나에 8방향 × 동작(대기·걷기·달리기·공격·스킬·피격·사망) × 프레임이 필요하고, 장비를 바꾸면 그 수만큼 다시 그려야 합니다. 3D 모델을 고정 카메라로 렌더하면 방향과 프레임이 늘어도 모양이 일관되고, 장비만 바꿔 다시 렌더할 수 있습니다.

| 에셋                | 권장 제작 방식                        | 이유                                                      |
|---------------------|---------------------------------------|-----------------------------------------------------------|
| 캐릭터·몬스터 8방향 | 3D 모델 + 리그 + 렌더                 | 방향·프레임·장비 조합이 많아 손그림·AI 생성은 일관성 부족 |
| 지형 타일           | 3D 타일 렌더 또는 손그림·AI 원화 정리 | 이음새와 높이 규격을 맞추기 쉬움                          |
| 건물·벽·소품        | 3D 렌더(모듈식 키트)                  | 같은 부품을 재조합, 가림(occlusion) 처리 규격화           |
| 배경 원화·콘셉트    | AI 생성 + 손 수정                     | 한 장짜리라 일관성 부담이 작음                            |
| 이펙트              | 3D 이펙트 렌더 또는 플립북            | [게임 이펙트 리소스](./blender_game_vfx.md) 참고          |
| 아이콘              | 3D 렌더 또는 AI 생성                  | 같은 조명·각도 틀로 묶음 생산                             |

[⬆ 목차로 돌아가기](#목차)

---

## 2. 제작 흐름

```text
[3D 제작]   Blender(+MCP·skill), Sculta(하드 서피스 소품), 3D 생성 서비스
     |
     v
[쿼터뷰 렌더]   정사영 카메라 고정 -> 8방향 x 동작 프레임 -> 시트 + JSON
     |
     v
[2D 다듬기]   Aseprite(+MCP): 픽셀 정리, 팔레트, 외곽선 / 그림자 분리
     |
     v
[맵 배치]   Tiled(+MCP) 아이소메트릭 맵 -> 엔진(Godot, Unity 등)
```

| 단계        | 산출물                                        | 점검                                    |
|-------------|-----------------------------------------------|-----------------------------------------|
| 3D 제작     | 규격 크기의 모델, 리그, 동작 Action           | 1칸 크기·높이 단위 통일                 |
| 쿼터뷰 렌더 | 방향·동작별 PNG 시퀀스 또는 시트, 기준점 JSON | 방향 순서, 프레임 수, 기준점(발밑) 위치 |
| 2D 다듬기   | 정리된 시트, 그림자 시트, 노멀 맵(선택)       | 팔레트 수, 반투명 픽셀, 외곽선 두께     |
| 맵 배치     | 타일셋, 맵 파일                               | 타일 이음새, 그리기 순서(뒤에서 앞으로) |

[⬆ 목차로 돌아가기](#목차)

---

## 3. 쿼터뷰 카메라와 타일 규격

### 3.1 카메라 각도

| 방식                        | 카메라 회전(Blender)       | 결과                                                     |
|-----------------------------|----------------------------|----------------------------------------------------------|
| 2:1 픽셀 아이소메트릭(관행) | X 60°, Y 0°, Z 45°, 정사영 | 바닥 정사각형이 가로:세로 2:1 마름모. 픽셀 계단이 규칙적 |
| 수학적 등각(true isometric) | X 약 54.74°, Z 45°, 정사영 | 세 축 길이가 같음. 픽셀 선이 불규칙                      |

- 계산 근거: 카메라 X 회전 60°는 바닥 기준 고도 30°에서 내려다보는 시점입니다. Z 45°로 돌린 정사각형의 화면 폭은 √2, 높이는 √2 × sin 30° = √2 / 2이므로 2:1이 됩니다. 세로 1 m 기둥은 화면에서 cos 30° ≈ 0.87배로 보입니다.
- 카메라는 반드시 Orthographic(정사영)으로 둡니다. 원근 카메라는 화면 끝 타일이 어긋납니다.

### 3.2 타일 크기와 Orthographic Scale

| 항목        | 관행 예                       | 계산                                              |
|-------------|-------------------------------|---------------------------------------------------|
| 바닥 타일   | 64 × 32 px(또는 128 × 64 px)  | 1 m × 1 m 바닥 칸을 Z 45°로 보면 화면 폭 √2 m     |
| Ortho Scale | 렌더 폭에 들어갈 타일 수 × √2 | 예: 512 px 폭에 64 px 타일 8칸이면 8 × √2 ≈ 11.31 |
| 렌더 해상도 | 타일 폭의 정수배              | 정수배가 아니면 픽셀이 반 칸씩 밀림               |

- 타일 크기와 1칸의 실제 크기(1 m 등)는 게임마다 정하는 관행이며 공식 표준은 없습니다. 프로젝트 초기에 정하고 모든 모델을 같은 단위로 만듭니다.
- Orthographic Scale은 렌더 해상도의 긴 변 기준으로 적용됩니다. 캐릭터처럼 세로가 긴 렌더는 계산 기준을 확인합니다.

### 3.3 픽셀 아트로 렌더할 때

| 설정                | 하는 일                                                                  |
|---------------------|--------------------------------------------------------------------------|
| 필름 필터 크기 최소 | 가장자리 번짐(anti-aliasing)을 줄여 픽셀 경계를 선명하게(Render > Film)  |
| 투명 배경           | Film > Transparent로 배경 없이 렌더                                      |
| 낮은 해상도 렌더    | 목표 크기로 바로 렌더하거나, 크게 렌더 후 최근접(nearest) 축소           |
| 고정 팔레트         | 렌더 뒤 Aseprite나 스크립트로 팔레트 맞춤                                |
| 외곽선              | Freestyle·Line Art 또는 2D 후처리. 방향마다 두께가 같도록 같은 방법 유지 |

[⬆ 목차로 돌아가기](#목차)

---

## 4. 8방향 렌더

| 항목        | 권장                                                                                    |
|-------------|-----------------------------------------------------------------------------------------|
| 돌리는 대상 | 카메라가 아니라 모델(아마추어 루트)을 45°씩 회전. 조명·그림자 방향이 모든 방향에서 같음 |
| 방향 순서   | 엔진 코드와 맞춘 순서로 고정(예: 남, 남서, 서, 북서, 북, 북동, 동, 남동)                |
| 기준점      | 발밑(바닥 접점)을 모든 프레임에서 같은 픽셀에 두고 JSON에 기록                          |
| 그림자      | 본체와 분리한 그림자 패스로 렌더하면 엔진에서 반투명·바닥 투영을 따로 처리 가능         |
| 노멀 맵     | 2D 동적 조명(횃불, 스킬 빛)을 쓰면 같은 방향·프레임의 노멀 맵을 함께 렌더               |
| 장비 교체   | 몸·무기·방어구를 레이어별로 따로 렌더해 엔진에서 겹치면 조합 수만큼 다시 렌더하지 않음  |
| 좌우 대칭   | 좌우 대칭 캐릭터는 5방향만 렌더하고 3방향은 좌우 반전으로 아낄 수 있음(무기 손 주의)    |

- 모델을 돌리는 방식은 Blender Extensions의 Sprite Sheet Generator가 설명에 "armature rotation"으로 적은 방식입니다.
- 레이어 분리와 좌우 반전은 메모리·작업량을 줄이는 관행이며, 쓰는 엔진의 스프라이트 합성 방식에 맞춥니다.

[⬆ 목차로 돌아가기](#목차)

---

## 5. 렌더 도구

| 도구                                     | 라이선스              | 버전·지원             | 특징                                                                       | 근거                   |
|------------------------------------------|-----------------------|-----------------------|----------------------------------------------------------------------------|------------------------|
| [Sprite Sheet Generator][ssg]            | GPL-3.0-or-later      | 2.2.3, Blender 4.2+   | 애니메이션 → 시트, 아마추어 회전(자료 목록의 같은 이름 GitHub 도구와 별개) | Blender Extensions API |
| Sprite Sheet Maker                       | GPL-3.0-or-later      | 5.3.1, Blender 5.1+   | 3D → 2D 시트, 픽셀화 옵션                                                  | 같음                   |
| Isometric Scene Setup                    | GPL-3.0-or-later, MIT | 1.0.1, Blender 4.2+   | 쿼터뷰 장면 설정, 2D 노멀 맵 렌더                                          | 같음                   |
| Sequenced Bake                           | GPL-3.0-or-later      | 1.2.1, Blender 5.0+   | 재질 시퀀스 베이크, 시트 생성                                              | 같음                   |
| [Omnidirectional Isometric Render][omni] | 무료, 라이선스 미확인 | 미확인                | 쿼터뷰 여러 방향 → 시트                                                    | itch.io(검색 발췌)     |
| [2DFactory][2df]                         | 유료                  | Blender 5.2 지원 표기 | 방향 수 선택, JSON 메타데이터                                              | 판매 페이지(검색 발췌) |
| [8 Directions Render Plugin][8dir]       | 미확인                | 3.6+, 2026-02 v2      | 8각 쿼터뷰 카메라 구성                                                     | itch.io(검색 발췌)     |

- Blender Extensions 항목은 Blender 안의 확장 설치로 받을 수 있습니다. 설치와 켜기 범위는 [Blender 애드온](./blender_addons.md)을 따릅니다.
- 검색 발췌로만 확인한 도구는 판매·배포 페이지에서 라이선스와 지원 버전을 다시 확인합니다.
- 애드온 없이도 Python으로 "모델 회전 → 프레임 렌더 → 저장"을 반복하는 스크립트를 쓸 수 있습니다. 명령줄 실행은 [Blender 명령줄과 일괄 렌더](./blender_cli_batch_render.md), API는 [Blender Python 스크립트](./blender_python_scripting.md)에 있습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 6. 다듬기와 맵 배치

| 도구                                 | 라이선스                                            | 갱신       | 별     | 용도                                                |
|--------------------------------------|-----------------------------------------------------|------------|--------|-----------------------------------------------------|
| [diivi/aseprite-mcp][asemcp]         | MIT                                                 | 2026-11-29 | 1,137  | agent가 Aseprite API로 픽셀 정리·팔레트·프레임 편집 |
| [MalloyTheDev/aseprite-mcp][asemcp2] | MIT                                                 | 2026-12-06 | 47     | Aseprite를 화면 없이 실행하고 그린 결과를 측정      |
| [mapeditor/tiled][tiled]             | GPL-2.0-or-later(편집기), BSD-2-Clause(libtiled 등) | 2026-12-04 | 13,128 | 맵 편집기. 아이소메트릭·엇갈림(staggered) 맵        |
| [chrisgliddon/tiled-mcp][tiledmcp]   | MIT                                                 | 2026-03-01 | 6      | agent가 Tiled를 조작(시험 단계로 봄)                |

- Tiled는 GitHub 라이선스 표기가 "Other"로 나오며, 저장소의 `COPYING` 파일이 디렉터리별 라이선스를 나눠 적습니다(편집기·플러그인은 GPL, 소스 머리말 기준 버전 2 이상, 2026-12-21 확인).
- Aseprite MCP는 무료지만 Aseprite 자체는 유료 도구입니다.
- Tiled MCP 저장소는 별 10개 미만입니다. 맵 생성 규칙(타일 연결, 높이 단차)은 스크립트로 직접 두고 MCP는 보조로 씁니다.
- 쿼터뷰 맵에서는 그리기 순서가 중요합니다. 화면 위쪽(먼) 칸부터 아래쪽(가까운) 칸 순서로 그리고, 큰 건물은 여러 칸으로 나누거나 엔진의 정렬 기준점을 바닥 접점에 둡니다.
- Godot의 TileMap, Unity의 Isometric Tilemap처럼 엔진 자체 아이소메트릭 타일 기능도 있습니다. 이번 조사에서 엔진 공식 문서와는 대조하지 않았습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 7. AI 생성의 자리

| LoRA(Hugging Face)                         | 기본 모델       | 표기 라이선스 | 판단                                                                            |
|--------------------------------------------|-----------------|---------------|---------------------------------------------------------------------------------|
| [ISOMETRIC-REDMOND-FLUXKLEIN9B][redklein]  | FLUX.2 klein 9B | Apache-2.0    | 기본 모델 라이선스를 따로 확인                                                  |
| [ISOMETRIC-REDMOND-ZIMAGE][redz]           | Z-Image Turbo   | Apache-2.0    | 같음                                                                            |
| [SDXL-LoRA-slider.isometric-view][sdxliso] | SDXL            | MIT           | SDXL은 OpenRAIL++(상업 사용 가능, 사용 제한 조항)                               |
| [Flux-Isometric-3D-LoRA][fluxiso]          | FLUX.1 dev      | OpenRAIL-M    | 기본 모델 사용 자체가 비상업 한정이라 상업 게임 제작에는 BFL 상업 라이선스 필요 |

- LoRA 라이선스 표기와 기본 모델 라이선스는 별개입니다. 결과물 사용 조건은 둘 다 확인합니다.
- FLUX.1 [dev] Non-Commercial License v1.1.1은 모델과 파생 모델의 사용·배포를 비상업 목적(수익 활동·최종 사용자 영향·운영 환경 제외)으로 한정합니다(§1(c), §2(b)). 생성 결과물(Outputs)은 §2(d)에서 상업 목적을 포함해 사용할 수 있다고 하지만, 경쟁 모델 학습 금지 같은 예외가 있고 §4(a)는 모델이 만든 데이터의 상업 목적 사용도 금지 항목에 적습니다. 상업 게임 제작 과정에서 모델을 돌리는 일은 비상업 목적에 해당하지 않으므로 상업 라이선스를 받거나 다른 기본 모델을 씁니다([라이선스 원문](https://github.com/black-forest-labs/flux/blob/main/model_licenses/LICENSE-FLUX1-dev), 2026-12-21 확인).
- 생성은 배경 원화, 건물·지형 콘셉트, 아이콘에 맞습니다. 8방향 캐릭터 시트는 방향·프레임마다 모양이 흔들려 3D 렌더가 낫습니다.
- 3D 가이드를 렌더하고 AI가 화풍을 덧그리는 중간형은 [게임 에셋 제작 agent skill](../../06_ai_tools/game_skills/game_asset_agent_skills.md)의 spritecast를 참고합니다.
- 쿼터뷰 8방향 캐릭터·타일셋을 한 번에 만드는 도구는 PixelLab, Ludo.ai 같은 유료 서비스였고, 같은 수준의 오픈소스는 찾지 못했습니다(검색 발췌, 기능·약관 미확인).

[⬆ 목차로 돌아가기](#목차)

---

## 8. agent로 자동화

| 작업                | 도구 조합                                              | 주의                                        |
|---------------------|--------------------------------------------------------|---------------------------------------------|
| 소품 대량 생성      | Sculta(하드 서피스) → glb → Blender에서 쿼터뷰 렌더    | Sculta는 동작·리깅 없음, 버전 변경이 잦음   |
| 캐릭터 8방향 시트   | Blender MCP 또는 blender-skills + 렌더 스크립트·애드온 | 리그·Action 이름 규칙을 먼저 고정           |
| 장비 바꿔 다시 렌더 | 렌더 스크립트에 장비 목록을 입력으로 주고 일괄 실행    | 출력 파일 이름에 장비·방향·동작·프레임 포함 |
| 픽셀 정리·팔레트    | Aseprite MCP 또는 Aseprite 명령줄                      | 팔레트 파일을 저장소에 함께 둠              |
| 맵 초안             | 스크립트로 Tiled 맵 생성 → Tiled에서 사람이 수정       | 자동 생성 맵은 길찾기·충돌 영역을 따로 검사 |

- 렌더 설정(카메라 각도, Ortho Scale, 해상도, 방향 순서)은 한 파일에 모아 두고 agent가 그 값을 읽어 쓰게 합니다. 대화마다 값을 다시 말하면 방향·크기가 어긋납니다.
- Blender MCP 대부분은 임의 Python 코드를 실행합니다. 보안 주의는 [Blender MCP와 게임 아트 skill](../../06_ai_tools/game_skills/blender_mcp_and_art_skills.md)의 보안 절을 따릅니다.

[⬆ 목차로 돌아가기](#목차)

---

## 9. 참고할 오픈소스 게임

| 프로젝트               | 라이선스(코드) | 참고할 점                                                          |
|------------------------|----------------|--------------------------------------------------------------------|
| [ClassicUO][classicuo] | BSD-2-Clause   | Ultima Online 클라이언트 구현. 쿼터뷰 MMORPG의 타일·방향·겹침 처리 |
| [Flare engine][flare]  | GPL-3.0        | 쿼터뷰 액션 RPG 엔진. 8방향 스프라이트와 Tiled 맵 사용 구조        |

- 코드 라이선스만 확인했습니다. 원작 게임의 그림·데이터는 재사용할 수 없으며, 에셋 라이선스는 따로 확인합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 10. 미확인

- 검색 발췌로만 본 렌더 도구(Omnidirectional Isometric Render, 2DFactory, 8 Directions Render Plugin)의 라이선스·가격·지원 버전
- FLUX.2 klein 9B, Z-Image Turbo 기본 모델의 상업 사용 조건
- Godot TileMap, Unity Isometric Tilemap 공식 문서 대조
- 위 Blender Extensions 항목의 Blender 5.3 동작(최소 버전만 확인)
- 유료 생성 서비스(PixelLab, Ludo.ai)의 기능과 약관

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- Blender Extensions: [Sprite Sheet Generator][ssg] — ★★★☆☆
- 3D 모델로 아이소메트릭 시트 만들기(커뮤니티 글): [OpenGameArt](https://lpc.opengameart.org/node/97700) — ★★☆☆☆
- Tiled: [mapeditor/tiled][tiled] — ★★★☆☆
- [Blender 게임 아트 참조 노트](../../_reference/blender_game_art_official_notes.md)

[ssg]: https://extensions.blender.org/add-ons/sprite-sheet-generator/
[omni]: https://s3rdia.itch.io/omnidirectional-isometric-render
[2df]: https://superhivemarket.com/products/2dfactory
[8dir]: https://auteddy.itch.io/8-directions-render-plugin-for-blender
[asemcp]: https://github.com/diivi/aseprite-mcp
[asemcp2]: https://github.com/MalloyTheDev/aseprite-mcp
[tiled]: https://github.com/mapeditor/tiled
[tiledmcp]: https://github.com/chrisgliddon/tiled-mcp
[redklein]: https://huggingface.co/artificialguybr/ISOMETRIC-REDMOND-FLUXKLEIN9B
[redz]: https://huggingface.co/artificialguybr/ISOMETRIC-REDMOND-ZIMAGE
[sdxliso]: https://huggingface.co/ntc-ai/SDXL-LoRA-slider.isometric-view
[fluxiso]: https://huggingface.co/strangerzonehf/Flux-Isometric-3D-LoRA
[classicuo]: https://github.com/ClassicUO/ClassicUO
[flare]: https://github.com/flareteam/flare-engine

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-12-08

**마지막 업데이트**: 2026-12-22

© 2026 siasia86. Licensed under CC BY 4.0.
