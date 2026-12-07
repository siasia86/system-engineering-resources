---
name: ai-2d-asset-generation-official-notes
description: 게임용 2D 에셋 생성 오픈소스(실행 도구, 이미지 모델, 배경 제거·픽셀 아트·타일링 보조 도구)의 판·라이선스·유지 상태·미확인 목록 정리. 2026-12-07 조사, 실행 시험 없음.
tags:
  - image-generation
  - game-art
  - comfyui
  - stable-diffusion
  - pixel-art
last_checked: 2026-12-07
sources:
  - https://github.com/Comfy-Org/ComfyUI
  - https://github.com/invoke-ai/InvokeAI
  - https://github.com/Acly/krita-ai-diffusion
  - https://github.com/carson-katri/dream-textures
  - https://huggingface.co/black-forest-labs/FLUX.1-schnell
  - https://huggingface.co/Qwen/Qwen-Image
  - https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0
  - https://github.com/danielgatis/rembg
  - https://github.com/huchenlei/ComfyUI-layerdiffuse
  - https://github.com/dimtoneff/ComfyUI-PixelArt-Detector
---

# AI 2D 에셋 생성 공식 자료 참조 노트

## 1. 조사 방법 (2026-12-07)

| 항목    | 내용                                                                                                       |
|---------|------------------------------------------------------------------------------------------------------------|
| 방법    | `gh api`로 저장소 라이선스·마지막 push·별 수·보관 여부·최신 릴리스·README 확인, Hugging Face 모델 API 조회 |
| 실행    | 설치·실행·생성 시험 없음                                                                                   |
| 검증    | 같은 API를 두 번 조회해 값 대조(라이선스·보관 여부·최신 릴리스)                                            |
| 값 성격 | 별 수와 날짜는 확인 당시 값이며 바뀜                                                                       |

## 2. 실행 도구

| 저장소                               | 코드 라이선스 | 최신 릴리스        | 마지막 push | 별      | 근거·특징                                                                             |
|--------------------------------------|---------------|--------------------|-------------|---------|---------------------------------------------------------------------------------------|
| Comfy-Org/ComfyUI                    | GPL-3.0       | v0.47.0            | 2026-12-07  | 150,312 | 노드 그래프 GUI·API·백엔드(저장소 설명)                                               |
| invoke-ai/InvokeAI                   | Apache-2.0    | v7.0.0             | 2026-12-07  | 29,256  | 레이어 캔버스, 인페인트·아웃페인트, 노드 workflow, PSD 내보내기(README)               |
| Acly/krita-ai-diffusion              | GPL-3.0       | v1.53.0            | 2026-12-07  | 10,994  | Krita 플러그인. 로컬 실행은 NVIDIA 6 GB VRAM 이상, 백엔드로 ComfyUI 서버 연결(README) |
| carson-katri/dream-textures          | GPL-3.0       | 0.4.1 (2024-08-26) | 2026-09-17  | 8,291   | Blender 내장. Seamless 옵션, Project Dream Texture(README)                            |
| AUTOMATIC1111/stable-diffusion-webui | AGPL-3.0      | 확인 안 함         | 2026-03-02  | 165,415 | 예전 표준 WebUI                                                                       |
| lllyasviel/Fooocus                   | GPL-3.0       | 확인 안 함         | 2025-12-01  | 54,070  | 단순 화면                                                                             |

## 3. 이미지 모델 가중치

| 모델                             | 가중치 라이선스(Hugging Face)                       | 접근        |
|----------------------------------|-----------------------------------------------------|-------------|
| FLUX.1 schnell                   | apache-2.0                                          | 동의 필요   |
| FLUX.1 dev                       | other: `flux-1-dev-non-commercial-license`          | 동의 필요   |
| Qwen-Image                       | apache-2.0                                          | 동의 불필요 |
| Stable Diffusion XL base 1.0     | openrail++                                          | 동의 불필요 |
| Stable Diffusion 3.5 Large       | other: `stabilityai-ai-community`                   | 동의 필요   |
| nerijs/pixel-art-xl (SDXL LoRA)  | creativeml-openrail-m                               | 동의 불필요 |
| Tencent-Hunyuan/HunyuanImage-2.1 | GitHub 표기 NOASSERTION(자체 라이선스), 원문 미확인 | 확인 안 함  |

- 코드 저장소 black-forest-labs/flux는 Apache-2.0이지만, 이는 추론 코드 라이선스이며 dev 가중치 조건과 별개입니다.

## 4. 보조 도구

| 저장소                              | 라이선스   | 마지막 push | 별     | 근거·특징                                                             |
|-------------------------------------|------------|-------------|--------|-----------------------------------------------------------------------|
| danielgatis/rembg                   | MIT        | 2026-12-04  | 26,019 | 배경 제거. v2.0.89. u2net·isnet-anime·birefnet-* 등 모델 선택(README) |
| ZhengPeng7/BiRefNet                 | MIT        | 2026-12-05  | 4,493  | 고해상도 전경 분리 모델                                               |
| lllyasviel/LayerDiffuse             | Apache-2.0 | 2024-06-16  | 2,226  | 잠재 공간 투명도로 투명 이미지 생성                                   |
| huchenlei/ComfyUI-layerdiffuse      | Apache-2.0 | 2025-02-25  | 1,771  | ComfyUI 노드. SDXL·SD1.5, 전경·배경 합성 일부 기능은 SD1.5만(README)  |
| dimtoneff/ComfyUI-PixelArt-Detector | MIT        | 2025-10-31  | 457    | SDXL 픽셀 아트 생성·축소·팔레트 변경·복원(저장소 설명)                |
| Astropulse/pixeldetector            | MIT        | 2024-04-04  | 372    | 크기가 바뀌거나 깨진 픽셀 아트 축소·복원                              |
| spinagon/ComfyUI-seamless-tiling    | GPL-3.0    | 2026-02-12  | 297    | 이음새 없는 타일 생성                                                 |
| lllyasviel/ControlNet               | Apache-2.0 | 2024-02-25  | 34,166 | 포즈·윤곽 조건 생성                                                   |
| facebookresearch/AnimatedDrawings   | MIT        | 2025-09-03  | 12,813 | 보관됨(archived). 사람 형태 그림 애니메이션                           |
| Doubiiu/ToonCrafter                 | Apache-2.0 | 2025-03-19  | 6,079  | 만화 프레임 사이 보간                                                 |
| joenorton/comfyui-mcp-server        | Apache-2.0 | 2026-02-17  | 411    | 로컬 ComfyUI용 MCP 서버                                               |
| Comfy-Org/ComfyUI-Manager           | GPL-3.0    | 2026-12-07  | 17,047 | 확장 노드 설치·제거·켜기 관리                                         |

## 5. 픽셀 아트·스프라이트 전용 저장소 검색

| 검색어(gh search repos)                 | 결과 요약                                                                               |
|-----------------------------------------|-----------------------------------------------------------------------------------------|
| `pixel art diffusion`                   | KaliYuga-ai/Pixel-Art-Diffusion(별 384, 2023-04, 라이선스 없음) 외 대부분 별 100개 미만 |
| `sprite sheet diffusion`                | chenganhsieh/Sprite-Sheet-Diffusion(별 52, 2025-03, 라이선스 없음)                      |
| `pixel art lora`                        | 별 20개 미만 저장소만                                                                   |
| `seamless texture generation diffusion` | 결과 없음                                                                               |

## 6. 미확인

- FLUX.1 dev, SD 3.5 Large, HunyuanImage 라이선스 원문의 상업 사용 조건
- 각 모델·도구의 최소 VRAM(Krita AI Diffusion README의 6 GB 외)
- 생성 결과물의 저작권 인정 여부(국가별 법률), 학습 데이터 출처 관련 위험
- 유료 픽셀 아트 생성 서비스(PixelLab, Retro Diffusion 등)의 기능·약관
- Dream Textures의 Blender 5.x 동작(최신 릴리스 2024-08)

---

**작성일**: 2026-12-07

**마지막 업데이트**: 2026-12-07

© 2026 siasia86. Licensed under CC BY 4.0.
