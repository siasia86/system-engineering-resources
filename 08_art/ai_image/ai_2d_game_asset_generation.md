# AI 2D 게임 에셋 생성 오픈소스
<!-- reference: _reference/ai_2d_asset_generation_official_notes.md -->

텍스트나 그림을 넣으면 게임용 2D 에셋(아이템 아이콘, 맵 타일·텍스처, 픽셀 아트 스프라이트, 캐릭터 일러스트)을 만들어 주는 오픈소스 도구를 정리합니다. 3D 생성 서비스처럼 한 번에 끝나는 완성형 오픈소스는 찾지 못했고, 실제로는 실행 도구·이미지 모델·보조 도구를 조합해 씁니다. 2026-12-07에 GitHub API와 Hugging Face API로 확인한 조사 문서이며(3절 ComfyUI·InvokeAI·Krita AI Diffusion 버전은 2026-12-21 재확인), 설치·생성해 본 결과는 아닙니다.

- 버전·날짜·별 수는 확인 당시 값이며 바뀝니다. 쓰기 전에 원래 페이지를 다시 확인합니다.
- 3D 생성 연동과 Blender MCP는 [Blender MCP와 게임 아트 skill](../../06_ai_tools/game_skills/blender_mcp_and_art_skills.md)에, 손으로 만드는 이펙트는 [Blender 게임 이펙트 리소스](../blender/blender_game_vfx.md)에 있습니다.

## 목차

| 섹션                                                                                         |
|----------------------------------------------------------------------------------------------|
| [1. 구성](#1-구성) / [2. 고르는 기준](#2-고르는-기준) / [3. 실행 도구](#3-실행-도구)         |
| [4. 이미지 모델](#4-이미지-모델) / [5. 게임 에셋용 보조 도구](#5-게임-에셋용-보조-도구)      |
| [6. 용도별 조합](#6-용도별-조합) / [7. 한계와 주의](#7-한계와-주의) / [8. 미확인](#8-미확인) |

---

## 1. 구성

2D 생성은 세 층을 조합합니다. 실행 도구가 모델을 불러 생성하고, 보조 도구가 결과를 게임에서 쓸 수 있는 형태로 다듬습니다.

```
+------------------+     +------------------+     +----------------------+
| 실행 도구        | --> | 이미지 모델      | --> | 보조 도구            |
| ComfyUI          |     | FLUX.1 schnell   |     | 배경 제거(rembg)     |
| InvokeAI         |     | Qwen-Image       |     | 픽셀 아트 정리       |
| Krita 플러그인   |     | SDXL + LoRA      |     | 이음새 없는 타일     |
+------------------+     +------------------+     +----------------------+
                                                             |
                                                             v
                                                   엔진에 넣을 PNG·시트
```

| 층          | 역할                                       | 고를 때 보는 것                     |
|-------------|--------------------------------------------|-------------------------------------|
| 실행 도구   | 화면·노드·캔버스, 모델 불러오기, 일괄 생성 | 작업 방식(노드·캔버스·그림판), 확장 |
| 이미지 모델 | 실제 그림 생성                             | 가중치 라이선스, VRAM, 화풍         |
| 보조 도구   | 투명 배경, 픽셀 격자, 타일링, 포즈 고정    | 실행 도구에서 쓸 수 있는지          |

[⬆ 목차로 돌아가기](#목차)

---

## 2. 고르는 기준

| 기준            | 확인할 것                                                                                |
|-----------------|------------------------------------------------------------------------------------------|
| 코드 라이선스   | 도구를 고쳐 배포할 때의 조건. GPL·AGPL은 배포 시 소스 공개 의무, Apache-2.0·MIT는 느슨함 |
| 가중치 라이선스 | 상업 게임에 쓸 수 있는지는 모델 가중치 라이선스가 정함. 코드 라이선스와 별개             |
| 결과물 권리     | 생성 이미지의 저작권 인정 여부는 나라마다 다르며 이 문서에서 확인하지 않음               |
| 유지 상태       | 마지막 갱신이 1년 넘었거나 보관(archived)된 저장소는 새 모델·도구와 맞지 않을 수 있음    |
| 하드웨어        | 로컬 생성은 GPU VRAM이 필요. 큰 모델일수록 요구량이 큼                                   |

- GPL 프로그램의 출력물은 프로그램 일부를 담지 않는 한 GPL 대상이 아니라고 [GNU GPL FAQ](https://www.gnu.org/licenses/gpl-faq.html#GPLOutput)가 설명합니다. 따라서 결과물 조건은 주로 가중치 라이선스를 봅니다.
- Hugging Face에서 "동의 필요(gated)"인 모델은 내려받기 전에 약관 동의가 필요합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 3. 실행 도구

| 도구                        | 코드 라이선스 | 최신 버전·갱신      | 맞는 작업                                                          |
|-----------------------------|---------------|---------------------|--------------------------------------------------------------------|
| [ComfyUI][comfy]            | GPL-3.0       | v0.49.0, 2026-12-15 | 노드 그래프로 생성 과정을 저장·반복. 확장 노드가 가장 많음         |
| [InvokeAI][invoke]          | Apache-2.0    | v7.0.1, 2026-12-19  | 레이어 캔버스에서 인페인트·아웃페인트, 노드 workflow, PSD 내보내기 |
| [Krita AI Diffusion][krita] | GPL-3.0       | v2.0.1, 2026-12-13  | 그림판(Krita) 안에서 부분 생성·수정. 직접 그리는 작업자에게 맞음   |
| [Dream Textures][dream]     | GPL-3.0       | 0.4.1, 2024-08-26   | Blender 안에서 텍스처 생성, Seamless 타일, 장면 투영               |
| [SD WebUI][a1111]           | AGPL-3.0      | 갱신 2026-03-02     | 예전 표준. 자료는 많으나 갱신이 느려짐                             |
| [Fooocus][fooocus]          | GPL-3.0       | 갱신 2025-12-01     | 가장 단순한 화면. 사실상 정체                                      |

- **처음 고르기:** 반복 생산과 자동화가 목적이면 ComfyUI, 손으로 고치며 다듬는 작업이면 InvokeAI나 Krita AI Diffusion을 씁니다.
- **Krita AI Diffusion:** README 기준 로컬 실행에 NVIDIA 6 GB VRAM 이상이 필요하고, 백엔드로 ComfyUI 서버를 설치하거나 연결합니다.
- **Dream Textures:** 최신 릴리스가 2024-08이라 Blender 5.x에서의 동작은 확인되지 않았습니다.
- **에이전트 연결:** AI 에이전트에서 생성 작업을 부르려면 Apache-2.0인 [comfyui-mcp-server][comfymcp]처럼 로컬 ComfyUI를 MCP로 여는 서버가 있습니다. MCP 도입 점검은 [MCP 서버 도입·운영 점검](../../07_ai_transformation/mcp_server_adoption_checklist.md)을 따릅니다.

[⬆ 목차로 돌아가기](#목차)

---

## 4. 이미지 모델

| 모델             | 가중치 라이선스                        | 판단                                                                            |
|------------------|----------------------------------------|---------------------------------------------------------------------------------|
| FLUX.1 schnell   | Apache-2.0                             | 상업 사용이 자유로운 편. 내려받기 전 동의 필요                                  |
| Qwen-Image       | Apache-2.0                             | 상업 사용이 자유로운 편. 그림 속 글자 표현·편집에 강함                          |
| SDXL base 1.0    | CreativeML OpenRAIL++-M                | 사용 제한 조항이 있으나 상업 사용 가능. LoRA 자료가 가장 많음                   |
| FLUX.1 dev       | FLUX.1 dev Non-Commercial License      | 모델 실행·파생은 비상업 목적 한정. 상업 게임 제작에 돌리려면 상업 라이선스 필요 |
| SD 3.5 Large     | Stability AI Community License         | 연 매출 100만 달러 이하는 상업 사용 가능, 넘으면 별도 계약                      |
| HunyuanImage 2.1 | 자체 라이선스(GitHub 표기 NOASSERTION) | 원문 미확인                                                                     |

- **화풍 맞추기:** 같은 게임의 에셋은 화풍이 같아야 합니다. 기본 모델만으로는 흔들리므로 자기 그림으로 학습한 LoRA나 참고 이미지 조건을 함께 씁니다.
- **픽셀 아트 LoRA:** SDXL용 [pixel-art-xl][pixelxl] LoRA는 CreativeML OpenRAIL-M입니다. LoRA에도 따로 라이선스가 붙으므로 기본 모델과 함께 확인합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 5. 게임 에셋용 보조 도구

| 용도                    | 도구                                | 라이선스   | 비고                                                    |
|-------------------------|-------------------------------------|------------|---------------------------------------------------------|
| 배경 제거               | [rembg][rembg]                      | MIT        | 명령줄·Python. u2net, isnet-anime, birefnet-* 모델 선택 |
| 배경 제거 모델          | [BiRefNet][birefnet]                | MIT        | 고해상도 전경 분리. rembg에서도 선택 가능               |
| 처음부터 투명 배경 생성 | [ComfyUI-layerdiffuse][layerd]      | Apache-2.0 | SDXL·SD1.5. 전경·배경 합성 일부 기능은 SD1.5만          |
| 픽셀 아트 축소·팔레트   | [ComfyUI-PixelArt-Detector][pixdet] | MIT        | 격자에 맞춰 축소, 팔레트 바꾸기, 깨진 픽셀 복원         |
| 픽셀 아트 복원(단독)    | [pixeldetector][pixdet2]            | MIT        | 2024-04 이후 갱신 없음                                  |
| 이음새 없는 타일        | [ComfyUI-seamless-tiling][seamless] | GPL-3.0    | 바닥·벽·지형 텍스처                                     |
| 포즈·윤곽 고정          | [ControlNet][controlnet]            | Apache-2.0 | 원 저장소는 2024-02 이후 갱신 없음, 실행 도구에 통합    |
| 그림 움직이기           | [AnimatedDrawings][animd]           | MIT        | 보관됨. 사람 형태 그림만                                |
| 프레임 사이 보간        | [ToonCrafter][toon]                 | Apache-2.0 | 2025-03 이후 갱신 없음                                  |
| 확장 노드 관리          | [ComfyUI-Manager][manager]          | GPL-3.0    | ComfyUI 확장 설치·제거·켜기                             |

[⬆ 목차로 돌아가기](#목차)

---

## 6. 용도별 조합

| 만들 것                        | 조합                                                  | 다듬기                                                      |
|--------------------------------|-------------------------------------------------------|-------------------------------------------------------------|
| 아이템·스킬 아이콘             | FLUX.1 schnell 또는 Qwen-Image + 같은 프롬프트 틀     | rembg로 배경 제거, 같은 크기·여백으로 잘라 시트화           |
| 맵 바닥·벽 텍스처              | SDXL + seamless-tiling, 또는 Blender의 Dream Textures | 엔진에서 반복 배치해 이음새 확인                            |
| 픽셀 아트 스프라이트           | SDXL + 픽셀 아트 LoRA + PixelArt-Detector             | 격자 축소, 고정 팔레트, 손으로 프레임 정리                  |
| 캐릭터 일러스트·변형           | InvokeAI·Krita의 인페인트 + ControlNet 포즈           | 레이어로 부분 수정, 화풍 LoRA                               |
| 이펙트 텍스처(불꽃·연기 한 장) | 실행 도구에서 검은 배경으로 생성                      | 가산 혼합용이면 검은 배경 그대로 씀(관행), 알파는 따로 만듦 |

- **아이콘·텍스처:** 생성이 가장 잘 맞는 영역입니다. 같은 프롬프트 틀과 seed 기록을 남기면 같은 계열을 다시 만들 수 있습니다.
- **스프라이트 시트·플립북:** 여러 프레임이 같은 모양을 유지해야 해서 생성 모델이 약합니다. 동작 프레임은 [Blender 게임 이펙트 리소스](../blender/blender_game_vfx.md)처럼 3D나 손작업으로 만들고, 생성은 한 장짜리 원화나 텍스처에 씁니다.
- **엔진으로 넘기기:** 투명 PNG의 알파 방식(straight·premultiplied)은 [Blender 게임 이펙트 리소스](../blender/blender_game_vfx.md)의 텍스처 절을 따릅니다.

[⬆ 목차로 돌아가기](#목차)

---

## 7. 한계와 주의

| 항목                  | 내용                                                                                            |
|-----------------------|-------------------------------------------------------------------------------------------------|
| 픽셀 아트 전용 저장소 | GitHub 검색 결과 대부분 2023년에 멈췄고 별 100개 미만. 범용 도구 + LoRA + 보조 노드가 현실적    |
| 프레임 일관성         | 걷기·공격 시트처럼 같은 캐릭터를 여러 장 만들면 모양이 흔들림                                   |
| 라이선스 혼동         | 도구가 Apache-2.0이어도 모델이 비상업이면 상업 게임에 쓸 수 없음                                |
| 결과물 권리           | 생성 이미지의 저작권 등록·인정은 나라마다 다름. 출시 전 법무 확인                               |
| 확장 노드 보안        | ComfyUI 확장 노드는 임의 Python 코드. 저장소 신뢰도와 내용을 보고 설치                          |
| 기록                  | 모델 이름·버전, LoRA, 프롬프트, seed를 에셋과 함께 남겨야 다시 만들고 라이선스를 증명할 수 있음 |

[⬆ 목차로 돌아가기](#목차)

---

## 8. 미확인

- HunyuanImage 라이선스 원문의 상업 사용 조건(SD 3.5 Large는 Stability AI Community License 원문에서 연 매출 100만 달러 기준을 2026-12-21 확인)
- 모델별 최소 VRAM(Krita AI Diffusion의 6 GB 외)
- 생성 결과물의 저작권 인정 여부(나라별), 학습 데이터 관련 위험
- 유료 픽셀 아트 생성 서비스(PixelLab, Retro Diffusion 등)의 기능·약관
- Dream Textures의 Blender 5.x 동작

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- ComfyUI: [Comfy-Org/ComfyUI][comfy] — ★★★☆☆
- InvokeAI: [invoke-ai/InvokeAI][invoke] — ★★★☆☆
- FLUX.1 schnell 모델 카드: [Hugging Face](https://huggingface.co/black-forest-labs/FLUX.1-schnell) — ★★★☆☆
- Qwen-Image 모델 카드: [Hugging Face](https://huggingface.co/Qwen/Qwen-Image) — ★★★☆☆
- Stability AI: [Community License Agreement](https://stability.ai/community-license-agreement) — ★★★☆☆ (확인일 2026-12-21)
- rembg: [danielgatis/rembg][rembg] — ★★☆☆☆

[comfy]: https://github.com/Comfy-Org/ComfyUI
[invoke]: https://github.com/invoke-ai/InvokeAI
[krita]: https://github.com/Acly/krita-ai-diffusion
[dream]: https://github.com/carson-katri/dream-textures
[a1111]: https://github.com/AUTOMATIC1111/stable-diffusion-webui
[fooocus]: https://github.com/lllyasviel/Fooocus
[comfymcp]: https://github.com/joenorton/comfyui-mcp-server
[pixelxl]: https://huggingface.co/nerijs/pixel-art-xl
[rembg]: https://github.com/danielgatis/rembg
[birefnet]: https://github.com/ZhengPeng7/BiRefNet
[layerd]: https://github.com/huchenlei/ComfyUI-layerdiffuse
[pixdet]: https://github.com/dimtoneff/ComfyUI-PixelArt-Detector
[pixdet2]: https://github.com/Astropulse/pixeldetector
[seamless]: https://github.com/spinagon/ComfyUI-seamless-tiling
[controlnet]: https://github.com/lllyasviel/ControlNet
[animd]: https://github.com/facebookresearch/AnimatedDrawings
[toon]: https://github.com/Doubiiu/ToonCrafter
[manager]: https://github.com/Comfy-Org/ComfyUI-Manager

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-12-07

**마지막 업데이트**: 2026-12-22

© 2026 siasia86. Licensed under CC BY 4.0.
