# 화풍 정의서와 수치화 방법

AI로 그림을 만들 때 화풍이 흔들리지 않게 하려면, 화풍을 말로만 적지 말고 **잴 수 있는 값**으로 적어 두고 결과물을 그 값과 비교해야 합니다. 이 문서는 공개 agent skill이 화풍을 어떤 양식으로 적는지 정리합니다. 이어서 그 양식의 숫자 칸을 이미지 분석으로 채우는 방법과, 생성 결과를 숫자로 검수하는 절차를 다룹니다.

조사 문서입니다. skill 원문과 연구 자료는 2026-12-09·12-14에 확인했습니다. 팔레트 추출 예제(4.1절)는 합성 이미지로 실행해 확인했고, 화풍 임베딩 도구(CSD·CLIP)는 실행하지 않았습니다.

🟡 **권리 확인이 먼저입니다.** 수치화는 자기 그림이나 사용 권리가 확인된 기준 이미지에만 적용합니다. 생존 작가의 작품을 허락 없이 화풍 기준으로 쓰지 않습니다([게임 에셋 skill 문서](../../06_ai_tools/game_skills/game_asset_agent_skills.md)에도 같은 주의가 있습니다).

## 목차

| 섹션                                                                                                         |
|--------------------------------------------------------------------------------------------------------------|
| [1. 요약](#1-요약) / [2. 공개 skill의 화풍 정의 양식](#2-공개-skill의-화풍-정의-양식)                        |
| [3. 화풍 정의서 양식](#3-화풍-정의서-양식) / [4. 숫자 칸을 채우는 측정 방법](#4-숫자-칸을-채우는-측정-방법)  |
| [5. 생성 결과 검수 절차](#5-생성-결과-검수-절차) / [6. 한계와 주의](#6-한계와-주의) / [7. 미확인](#7-미확인) |

---

## 1. 요약

| 화풍 요소      | 숫자로 적을 수 있는가              | 측정 방법                             |
|----------------|------------------------------------|---------------------------------------|
| 색             | 예. hex 값과 면적 비율             | 색 양자화(팔레트 추출)와 픽셀 수 집계 |
| 명도·채도      | 예. 평균과 분산                    | HSV·Lab 변환 후 통계                  |
| 선             | 부분적. 기준 해상도에서의 px 굵기  | 경계 검출로 추정(표준 지표 없음)      |
| 형태·구도      | 대부분 서술. 비율·격자 일부만 숫자 | 사람 검토 중심                        |
| 빛·질감·분위기 | 서술                               | 기준 이미지와 사람 검토               |
| 전체 화풍      | 유사도 점수로 간접 표현            | 화풍 임베딩(CSD, CLIP 계열)의 거리    |

공개 skill은 대부분 **색(hex와 비율)과 선 굵기(px)만 숫자로** 적고 나머지는 서술형 체크리스트로 둡니다. 화풍 전체를 숫자 하나로 정의하는 표준은 없습니다. 실무에서는 "숫자로 적을 수 있는 칸은 측정값으로 채우고, 나머지는 기준 이미지와 서술로 고정"하는 방식이 현실적입니다.

[⬆ 목차로 돌아가기](#목차)

---

## 2. 공개 skill의 화풍 정의 양식

| skill             | 출처                                                                                                                                              | 숫자로 적는 항목                                                                  | 특징                                                                                 |
|-------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------|--------------------------------------------------------------------------------------|
| art-style-creator | [aiskillstore/marketplace](https://github.com/aiskillstore/marketplace/tree/main/skills/cesaraugustusgrob/art-style-creator) (라이선스 표기 없음) | 주·보조·강조 색 60/30/10 비율과 hex, 선 굵기 "X px at Y 해상도", 작업·출력 해상도 | 10단계 질문으로 스타일 가이드를 만듦. 금지 색, 구도 체계(삼분할·황금비) 항목 포함    |
| style-format      | [MadAppGang/claude-code](https://github.com/MadAppGang/claude-code/tree/main/plugins/nanobanana/skills/style-format) (MIT)                        | 주·보조·배경 색 hex                                                               | 스타일 하나를 `styles/<이름>.md` 한 파일로 두고, 파일 전체를 생성 프롬프트 앞에 붙임 |
| art-consistency   | [omer-metin/skills-for-antigravity](https://github.com/omer-metin/skills-for-antigravity/tree/main/skills/art-consistency) (Apache-2.0)           | 없음                                                                              | 시리즈 전체의 캐릭터·화풍 일관성과 생성마다 QA. 기준 이미지를 "계약"으로 둠          |

세 양식의 공통점은 다음과 같습니다.

- 색은 hex로 적고, 역할(주·보조·강조·배경)을 붙입니다.
- 빛, 재질, 분위기는 서술로 적습니다.
- 기준 이미지를 화풍의 최종 근거로 둡니다.

반면 **적은 값이 실제 그림과 맞는지 재는 단계는 세 skill 모두 없습니다.** 3~5절은 이 빈칸을 채우는 방법입니다.

[⬆ 목차로 돌아가기](#목차)

---

## 3. 화풍 정의서 양식

공개 양식을 바탕으로, 숫자 칸마다 "어떻게 쟀는지"를 함께 적는 형태로 정리했습니다. `측정` 표시가 있는 칸은 4절 방법으로 채웁니다.

```markdown
# <프로젝트> 화풍 정의서

## 기준 이미지
| 파일 | 권리 근거 | 역할 |
|---|---|---|
| ref/hero_01.png | 자체 제작 | 캐릭터 기준 |
| ref/bg_01.png | 자체 제작 | 배경 기준 |

## 색 (측정)
| 역할 | hex | 면적 비율 | 허용 범위 |
|---|---|---|---|
| 주색 | #1E285A | 0.60 | 0.50~0.70 |
| 보조색 | #C8B478 | 0.30 | 0.20~0.40 |
| 강조색 | #E63C28 | 0.10 | 0.05~0.15 |
- 금지 색: 형광 녹색 계열(이유: 세계관과 맞지 않음)
- 측정: palette_stats.py --colors 6, 기준 이미지 2장 평균

## 명도·채도 (측정)
- 명도 평균 0.54 (허용 ±0.08), 명도 표준편차 0.23
- 채도 평균 0.60 (허용 ±0.10)

## 선
- 외곽선 3 px (1024 px 높이 기준), 내부선 1~2 px
- 선 색: 순검정 대신 주색을 어둡게 한 색

## 형태·구도 (서술)
- 둥근 형태 위주, 캐릭터 머리:몸 비율 1:3
- 주인공은 화면 삼분할 교차점 근처

## 빛·질감·분위기 (서술)
- 왼쪽 위 단일 광원, 셀 셰이딩 2단계
- 질감 노이즈 없음

## 전체 화풍 유사도 (측정, 선택)
- 기준 임베딩: ref/*.png의 평균
- 통과 기준: 기준 이미지끼리 유사도 분포의 하위 10% 이상

## 측정 기록
- 측정일, 도구와 판, 이미지 크기, 실행 명령
```

- **허용 범위를 함께 적습니다.** 값 하나만 적으면 검수할 때 무엇을 통과로 볼지 정할 수 없습니다.
- **측정 조건을 남깁니다.** 같은 그림도 축소 크기, 색 개수, 색 공간에 따라 값이 달라집니다.
- 생성 프롬프트에 붙일 때(style-format 방식)는 서술 칸과 색 hex만 넘기고, 허용 범위와 측정 기록은 검수용으로 둡니다.

[⬆ 목차로 돌아가기](#목차)

---

## 4. 숫자 칸을 채우는 측정 방법

### 4.1 색과 면적 비율

대표 색 추출에는 [color-thief](https://github.com/lokesh/color-thief)(JavaScript, MIT)가 널리 쓰입니다. color-thief 3.x가 돌려주는 `Color` 객체에는 전체에서 차지하는 비율(`proportion`)도 있습니다. Python에서 같은 값을 뽑으려면 색을 양자화한 뒤 색마다 픽셀 수를 세면 됩니다. 아래는 Pillow만 쓰는 예제입니다.

```python
#!/usr/bin/env python3
# palette_stats.py
"""기준 이미지에서 대표 색(hex)과 면적 비율, 명도·채도 통계를 뽑아 출력한다."""
import argparse
import colorsys
import json
import statistics
import sys

from PIL import Image


def palette(path, colors):
    img = Image.open(path).convert("RGB")
    img.thumbnail((512, 512))  # 속도를 위해 축소
    q = img.quantize(colors=colors, method=Image.Quantize.MEDIANCUT)
    pal = q.getpalette()
    counts = sorted(q.getcolors(), reverse=True)  # [(픽셀 수, 색 번호)]
    total = sum(c for c, _ in counts)
    rows = []
    for c, idx in counts:
        r, g, b = pal[idx * 3: idx * 3 + 3]
        rows.append({"hex": f"#{r:02X}{g:02X}{b:02X}", "ratio": round(c / total, 3)})
    data = img.tobytes()  # RGB 바이트열
    pixels = zip(data[0::3], data[1::3], data[2::3])
    hsv = [colorsys.rgb_to_hsv(r / 255, g / 255, b / 255) for r, g, b in pixels]
    stats = {
        "value_mean": round(statistics.mean(v for _, _, v in hsv), 3),
        "value_stdev": round(statistics.pstdev(v for _, _, v in hsv), 3),
        "saturation_mean": round(statistics.mean(s for _, s, _ in hsv), 3),
    }
    return {"file": path, "palette": rows, "stats": stats}


def main():
    ap = argparse.ArgumentParser(description=__doc__)
    ap.add_argument("images", nargs="+")
    ap.add_argument("--colors", type=int, default=6)
    args = ap.parse_args()
    for p in args.images:
        print(json.dumps(palette(p, args.colors), ensure_ascii=False))
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

```bash
python3 -m venv .venv && .venv/bin/pip install pillow
.venv/bin/python palette_stats.py --colors 6 ref/hero_01.png ref/bg_01.png
```

60:30:10 면적으로 칠한 합성 이미지에 `--colors 3`으로 실행하면 다음과 같이 나옵니다(Pillow 13.0.0, Python 3.14에서 확인, `Image.Quantize`는 Pillow 9.1 이상 필요).

```json
{"file": "sample.png", "palette": [{"hex": "#1E285A", "ratio": 0.6}, {"hex": "#C8B478", "ratio": 0.3}, {"hex": "#E63C28", "ratio": 0.1}],
 "stats": {"value_mean": 0.537, "value_stdev": 0.228, "saturation_mean": 0.603}}
```

- 실제 그림은 그라데이션과 안티에일리어싱 때문에 색이 많습니다. `--colors`를 6~12로 두고, 비율이 아주 작은 색은 합치거나 버립니다.
- 두 팔레트의 색 차이를 비교할 때는 RGB 거리보다 사람 눈에 가까운 Lab 색 공간의 색차(CIEDE2000, ΔE00)를 씁니다. scikit-image의 `skimage.color.deltaE_ciede2000`이 이 계산을 제공합니다.

### 4.2 선 굵기

선 굵기를 재는 표준 지표는 찾지 못했습니다. 실무에서 쓸 수 있는 추정 방법은 다음과 같습니다.

1. 기준 해상도로 크기를 맞춥니다(정의서의 "1024 px 높이 기준" 등).
2. 어두운 외곽선을 임계값으로 분리합니다.
3. 선 영역의 거리 변환(distance transform) 값을 선 중심선(skeleton)에서 읽어 두 배 하면 그 지점의 굵기입니다. 중앙값을 대표 굵기로 씁니다.

선이 없는 화풍(페인팅, 셀 경계만 있는 그림)에는 맞지 않으므로 해당 칸을 서술로 둡니다.

### 4.3 전체 화풍 유사도 (임베딩)

색과 선으로는 붓질, 형태 왜곡, 화면 구성 같은 "느낌"을 다 담지 못합니다. 연구에서는 이미지를 화풍 임베딩 벡터로 바꾸고 벡터 사이의 거리로 화풍이 얼마나 가까운지 잽니다.

| 도구·연구                                                                                                                                                                                      | 내용                                                                                        | 상태(확인일)                                                                                                       |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------|
| [CSD](https://github.com/learn2phoenix/CSD) ([arXiv 2404.01292](https://arxiv.org/abs/2404.01292))                                                                                             | 내용보다 화풍에 반응하도록 학습한 임베딩. 생성 이미지와 학습 자료의 화풍 유사도 측정 목적   | 코드 MIT, 가중치 CC-BY-4.0. 마지막 push 2024-10. README가 올린 가중치의 수치 차이를 조사 중이라고 경고(2026-12-14) |
| [CLIP](https://github.com/openai/CLIP)                                                                                                                                                         | 범용 이미지·텍스트 임베딩. 화풍 전용은 아니지만 비교 기준선으로 자주 쓰임                   | MIT                                                                                                                |
| [WP-CLIP](https://openaccess.thecvf.com/content/ICCV2025W/AI4VA/papers/Ghildyal_WP-CLIP_Leveraging_CLIP_to_Predict_Wolfflins_Principles_in_Visual_Art_ICCVW_2025_paper.pdf) (ICCV 2025 워크숍) | CLIP으로 뵐플린의 양식 원리(선적·회화적 등)를 예측. 화풍을 설명 가능한 축으로 나누려는 시도 | 논문                                                                                                               |
| [Large-scale Classification of Fine-Art Paintings](https://arxiv.org/abs/1505.00855)                                                                                                           | 작품 특징으로 화풍·화가·장르를 분류하는 거리 학습                                           | 논문(2015)                                                                                                         |

임베딩 점수는 **절대 기준이 아닙니다.** 같은 기준 이미지 묶음 안에서 서로의 유사도를 먼저 재 두고, 새 결과가 그 분포 안에 드는지로 판단합니다. 점수가 낮을 때 무엇이 달라졌는지는 설명해 주지 않으므로, 4.1·4.2의 값과 사람 검토를 함께 봅니다.

[⬆ 목차로 돌아가기](#목차)

---

## 5. 생성 결과 검수 절차

art-consistency의 "생성마다 QA" 원칙을 숫자 기준으로 바꾼 흐름입니다.

```
기준 이미지 준비(권리 확인)
        |
        v
기준값 측정: 팔레트·비율, 명도·채도, 선 굵기, (선택) 임베딩
        |
        v
정의서에 값과 허용 범위 기록
        |
        v
새 결과 생성 --> 같은 조건으로 측정 --> 허용 범위 비교
                                            |
                         +------------------+------------------+
                         |                                     |
                      범위 안                               범위 밖
                         |                                     |
                  사람 검토(서술 항목)                 다시 생성 또는 프롬프트·LoRA 조정
```

| 단계      | 판정 기준 예                                                        |
|-----------|---------------------------------------------------------------------|
| 색        | 주·보조·강조 색마다 결과 팔레트의 가장 가까운 색과 ΔE00이 기준 이하 |
| 비율      | 각 역할 색의 면적 비율이 허용 범위 안                               |
| 명도·채도 | 평균이 허용 범위 안                                                 |
| 금지 색   | 금지 색과 가까운 색의 면적이 정한 비율 이하                         |
| 임베딩    | 기준 이미지끼리 유사도 분포의 하위 백분위 이상                      |
| 사람 검토 | 형태, 구도, 빛, 분위기 서술과 맞는지                                |

- 기준값은 프로젝트마다 다릅니다. 처음에는 기준 이미지끼리의 차이를 재서 허용 범위를 정하고, 사람이 통과·탈락으로 판정한 결과와 비교하며 조정합니다.
- 화풍 자체를 맞추는 일은 측정이 아니라 생성 쪽에서 합니다. 자기 그림으로 학습한 LoRA, 고정 팔레트 후처리 등은 [AI 2D 게임 에셋 생성](ai_2d_game_asset_generation.md)을 봅니다.

[⬆ 목차로 돌아가기](#목차)

---

## 6. 한계와 주의

| 항목          | 내용                                                                                      |
|---------------|-------------------------------------------------------------------------------------------|
| 화풍의 정의   | 손으로 정한 지표만으로는 화풍을 다 담지 못한다고 연구들이 보고하며, 학습 임베딩과 함께 씀 |
| 재현성        | 스캔·사진 촬영·압축에서 색과 질감이 바뀌므로 기준 이미지는 원본 파일을 씀                 |
| 측정 조건     | 축소 크기, 색 개수, 색 공간이 바뀌면 값도 바뀜. 정의서에 조건을 기록                      |
| 임베딩 도구   | CSD는 가중치 문제 경고가 있고 갱신이 멈춤. 도입 전 자기 기준 이미지로 먼저 시험           |
| 권리          | 타인의 작품을 기준으로 측정·학습하지 않음. 기준 이미지마다 권리 근거를 정의서에 적음      |
| 프롬프트 길이 | 정의서 전체를 프롬프트에 붙이면 길어지므로 생성용 요약과 검수용 값을 나눔                 |

[⬆ 목차로 돌아가기](#목차)

---

## 7. 미확인

- CSD·CLIP 임베딩을 실제 게임 에셋에 적용한 결과(이 문서에서 실행하지 않음)
- 4.2절 선 굵기 추정 방법의 정확도(일반적인 영상 처리 방법을 정리한 것으로, 시험하지 않음)
- art-style-creator 원본 저장소의 라이선스(수집 저장소에 라이선스 표기가 없음)
- 5절 판정 기준의 적정 값(프로젝트별로 정해야 함)

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- skill: [art-style-creator](https://github.com/aiskillstore/marketplace/tree/main/skills/cesaraugustusgrob/art-style-creator), [style-format(nanobanana)](https://github.com/MadAppGang/claude-code/tree/main/plugins/nanobanana/skills/style-format), [art-consistency](https://github.com/omer-metin/skills-for-antigravity/tree/main/skills/art-consistency) — ★★☆☆☆ (확인일 2026-12-14)
- color-thief: [lokesh/color-thief](https://github.com/lokesh/color-thief) — ★★☆☆☆ (확인일 2026-12-14)
- Pillow: [Image.quantize](https://pillow.readthedocs.io/en/stable/reference/Image.html#PIL.Image.Image.quantize) — ★★★☆☆ (확인일 2026-12-14)
- scikit-image: [skimage.color.deltaE_ciede2000](https://scikit-image.org/docs/stable/api/skimage.color.html#skimage.color.deltaE_ciede2000) — ★★★☆☆ (확인일 2026-12-14)
- CSD: [learn2phoenix/CSD](https://github.com/learn2phoenix/CSD), [가중치(Hugging Face)](https://huggingface.co/tomg-group-umd/CSD-ViT-L) — ★★☆☆☆ (확인일 2026-12-14)
- CLIP: [openai/CLIP](https://github.com/openai/CLIP) — ★★★☆☆ (확인일 2026-12-14)
- 논문: Somepalli 외, [Measuring Style Similarity in Diffusion Models](https://arxiv.org/abs/2404.01292) (2024)
- 논문: Ghildyal 외, [WP-CLIP: Leveraging CLIP to Predict Wölfflin's Principles in Visual Art](https://openaccess.thecvf.com/content/ICCV2025W/AI4VA/papers/Ghildyal_WP-CLIP_Leveraging_CLIP_to_Predict_Wolfflins_Principles_in_Visual_Art_ICCVW_2025_paper.pdf) (ICCVW 2025)
- 논문: Saleh·Elgammal, [Large-scale Classification of Fine-Art Paintings](https://arxiv.org/abs/1505.00855) (2015)
- 논문: Ye 외, [Everyone Can Be Picasso? A Computational Framework into the Myth of Human versus AI Painting](https://arxiv.org/abs/2304.07999) (2023)

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-12-14

**마지막 업데이트**: 2026-12-22

© 2026 siasia86. Licensed under CC BY 4.0.
