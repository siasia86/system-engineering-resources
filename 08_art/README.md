# Art

3D·2D 그래픽 제작 도구의 설치, 기본 조작, 제작 흐름을 정리합니다. 도구별 폴더로 나누고, 버전과 출처는 [_reference/](../_reference/)의 공식 자료 노트에 둡니다.

## 나누는 기준

| 위치                          | 다루는 내용                                                   |
|-------------------------------|---------------------------------------------------------------|
| [blender/](./blender/)        | Blender 설치·화면·모델링·재질·렌더·애니메이션·스크립트        |
| [ai_image/](./ai_image/)      | AI 이미지 생성 도구로 만드는 2D 게임 에셋, 화풍 정의와 수치화 |
| [_reference/](../_reference/) | 공식 원문 정리(버전, 지원 기간, 시험 결과)                    |

## Blender 문서 목록

| 문서                                                              | 내용                                        | 확인일     |
|-------------------------------------------------------------------|---------------------------------------------|------------|
| [Blender 설치](blender/blender_install.md)                        | 버전 고르기(LTS·최신), OS별 설치, 설정 폴더 | 2026-11-26 |
| [Blender 화면 구성](blender/blender_interface.md)                 | 작업 공간, 편집기, 모드, 기본 설정          | 2026-11-26 |
| [Blender 단축키](blender/blender_shortcuts.md)                    | 초기 설정 기준 자주 쓰는 단축키             | 2026-11-26 |
| [Blender 모델링 기초](blender/blender_modeling.md)                | 메시 구조, Edit 모드 도구, 토폴로지         | 2026-11-26 |
| [Blender 모디파이어](blender/blender_modifiers.md)                | 스택 순서, 자주 쓰는 6종, 적용 시점         | 2026-11-26 |
| [Blender 재질과 셰이딩](blender/blender_materials_shading.md)     | Principled BSDF, 텍스처, 색 공간            | 2026-11-26 |
| [Blender UV와 텍스처링](blender/blender_uv_texturing.md)          | 심, 펼치기, 텍스처 페인팅, 베이크           | 2026-11-26 |
| [Blender 조명과 렌더](blender/blender_lighting_rendering.md)      | 조명, 카메라, EEVEE·Cycles, 출력            | 2026-11-26 |
| [Blender 스컬프팅](blender/blender_sculpting.md)                  | 브러시, 복셀 리메시, Multires, 마스크       | 2026-11-26 |
| [Blender 애니메이션과 리깅](blender/blender_animation_rigging.md) | 키프레임, 그래프 편집기, 뼈대, 스키닝       | 2026-11-26 |
| [Blender 지오메트리 노드](blender/blender_geometry_nodes.md)      | 필드, 인스턴스, 모디파이어 입력, 존         | 2026-11-26 |
| [Blender 파일 형식](blender/blender_file_formats.md)              | glTF·FBX·OBJ·USD 내보내기, 왕복 시험        | 2026-11-26 |
| [Blender Python 스크립트](blender/blender_python_scripting.md)    | bpy 구조, 데이터 API, 문맥, 연산자 등록     | 2026-11-26 |
| [Blender 명령줄과 일괄 렌더](blender/blender_cli_batch_render.md) | 인수 순서, 프레임 지정, 나눠 렌더, 컨테이너 | 2026-11-26 |
| [Blender 애드온](blender/blender_addons.md)                       | 확장 manifest, 빌드·설치, 켜기 범위         | 2026-11-26 |
| [Blender 트러블슈팅](blender/blender_troubleshooting.md)          | 진단 순서, 충돌 로그, 복구, 자동 실행       | 2026-11-26 |

게임 아트 문서(조사 문서, 실행 시험 없음):

| 문서                                                               | 내용                                                    | 확인일     |
|--------------------------------------------------------------------|---------------------------------------------------------|------------|
| [게임 맵·아이템 제작 흐름](blender/blender_game_asset_workflow.md) | 단위·축, 모듈식 맵 키트, 트림 시트, 베이크, LOD, 콜리전 | 2026-12-05 |
| [게임 이펙트 리소스](blender/blender_game_vfx.md)                  | 스킬·장비 이펙트 메시, 텍스처, 플립북, 엔진 넘기기      | 2026-12-05 |
| [게임 캐릭터 동작](blender/blender_game_character_motion.md)       | 스킬 시전·공격 모션, 게임용 리그, 루트 모션, 리타겟팅   | 2026-12-05 |
| [게임 아트 자료 목록](blender/blender_game_art_resources.md)       | 애드온, 엔진 연결, 무료 에셋·텍스처·모션 자료           | 2026-12-05 |
| [쿼터뷰 MMORPG 에셋](blender/blender_isometric_mmorpg_assets.md)   | 2:1 카메라, 8방향 렌더, 렌더 애드온, Aseprite·Tiled MCP | 2026-12-08 |

AI 2D 생성 문서(조사 문서, 실행 시험 없음):

| 문서                                                                     | 내용                                                                     | 확인일     |
|--------------------------------------------------------------------------|--------------------------------------------------------------------------|------------|
| [AI 2D 게임 에셋 생성 오픈소스](ai_image/ai_2d_game_asset_generation.md) | 실행 도구, 모델 가중치 라이선스, 배경 제거·픽셀 아트·타일링, 용도별 조합 | 2026-12-07 |
| [화풍 정의서와 수치화 방법](ai_image/art_style_spec_quantification.md)   | 공개 skill의 화풍 양식, 팔레트·비율 측정, 화풍 임베딩, 숫자 기준 검수    | 2026-12-14 |

공식 원문 정리:

- [Blender 참조 노트](../_reference/blender_official_notes.md) — 5.3 버전, LTS, 명령줄 인수, 컨테이너 확인 결과(확인일 2026-11-26)
- [Blender 게임 아트 참조 노트](../_reference/blender_game_art_official_notes.md) — 게임 아트 문서의 출처, 라이선스, 미확인 목록(확인일 2026-12-05)
- [AI 2D 에셋 생성 참조 노트](../_reference/ai_2d_asset_generation_official_notes.md) — 2D 생성 도구·모델의 버전, 라이선스, 미확인 목록(확인일 2026-12-07)

## 관련 섹션

- 공식 참고 문서: [_reference/INDEX.md](../_reference/INDEX.md)

[⬆ 루트 README로 돌아가기](../README.md)

---

**작성일**: 2026-11-26

**마지막 업데이트**: 2026-12-14

© 2026 siasia86. Licensed under CC BY 4.0.
