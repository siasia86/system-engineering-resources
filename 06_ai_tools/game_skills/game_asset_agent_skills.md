# 게임 에셋 제작 agent skill
<!-- reference: _reference/game_dev_agent_skills_official_notes.md -->

스프라이트·픽셀 아트·가짜 3D·실시간 VFX·Blender 3D 에셋을 coding agent로 만드는 skill 6개를 정리합니다. 저장소마다 원문 인용과 풀이, 입력과 출력, 호출하는 생성 모델, 비용, 생성물 권리를 자세히 적습니다. 2026-12-08에 공식 저장소를 확인한 조사 문서이며, 설치·실행·생성해 본 결과는 아닙니다. 전체 분류와 고르는 기준은 [게임 제작 agent skill 개요](./game_dev_agent_skills_overview.md)를 참고합니다.

## 목차

| 섹션                                                                                                    |
|---------------------------------------------------------------------------------------------------------|
| [1. 에셋 skill의 공통 구조](#1-에셋-skill의-공통-구조) / [2. 2D 스프라이트](#2-2d-스프라이트)           |
| [3. 가짜 3D와 VFX](#3-가짜-3d와-vfx) / [4. Blender 3D 파이프라인](#4-blender-3d-파이프라인)             |
| [5. 비교와 선택 기준](#5-비교와-선택-기준) / [6. 미검증 항목](#6-미검증-항목) / [참고 자료](#참고-자료) |

---

## 1. 에셋 skill의 공통 구조

에셋 skill은 대부분 "생성 모델에게 통째로 맡기지 않는다"는 같은 문제의식에서 출발합니다. 이미지 모델에 스프라이트 시트를 그냥 요청하면 프레임마다 얼굴이 달라지고 칸이 어긋나 엔진에서 쓰기 어렵기 때문입니다. 그래서 각 skill은 다음 중 하나로 일관성을 잡습니다.

| 방식                | 설명                                                            | 해당 skill          |
|---------------------|-----------------------------------------------------------------|---------------------|
| 기준 이미지 고정    | 한 장의 기준 그림에서 상태별로 나눠 생성하고 프레임을 잘라 맞춤 | sprite-gen          |
| 실제 이미지 변환    | agent가 상상으로 그리지 않고, 참고 이미지를 코드로 픽셀화       | codixel             |
| 3D 가이드 후 덧그림 | 3D가 동작·각도를 맡고 이미지 모델은 다시 그리기만 함            | spritecast          |
| 기하 연산           | 네 방향 그림을 깎아 층을 만드는 결정적 계산                     | sprite-stacking     |
| 코드 레시피 + 검토  | 효과를 코드로 짜고 실제 엔진 렌더를 독립 agent가 채점           | effekseer-vfx-skill |
| 도구 자체 기능      | 생성 AI 없이 Blender의 bpy·지오메트리 노드로 작업               | blender-skills      |

- 🟠 생성 모델을 부르는 skill은 비용과 생성물 권리가 그 모델의 약관을 따릅니다. 상업 게임에 쓰기 전에 각 서비스 약관을 확인합니다.
- 🟠 남의 그림을 화풍 참고나 원본으로 쓰지 않습니다. 여러 저장소가 같은 주의를 직접 적어 두었습니다(아래 인용).

[⬆ 목차로 돌아가기](#목차)

## 2. 2D 스프라이트

### 2.1 aldegad/sprite-gen

기준 이미지 한 장에서 이미지·영상 생성 모델을 돌려 투명 배경 스프라이트 아틀라스(+`manifest.json`)나 동작별 투명 루프를 만드는 skill 겸 Python CLI입니다.

| 항목      | 내용                                                          |
|-----------|---------------------------------------------------------------|
| 저장소    | [`aldegad/sprite-gen`](https://github.com/aldegad/sprite-gen) |
| 버전      | v4.4.0(2026-11-26)                                            |
| 라이선스  | Apache-2.0                                                    |
| 지원 도구 | README 기준 Codex·Claude skill                                |
| 요구 사항 | CPython 3.11 이상, 영상 경로는 `ffmpeg`·`img2webp`            |

**원문 인용과 풀이**

> "One drawing in. Game-ready sprites out — as an atlas, or as transparent motion loops."
> — [sprite-gen README](https://github.com/aldegad/sprite-gen)

입력은 그림 한 장이고, 출력은 두 가지입니다. 하나는 상태별 프레임을 모은 아틀라스이고, 다른 하나는 동작별 투명 루프(GIF·WebP·strip)입니다.

> "Cute demo, useless asset."
> — [sprite-gen README](https://github.com/aldegad/sprite-gen)

이 도구가 왜 필요한지를 요약한 문장입니다. 이미지 모델에 스프라이트 시트를 그냥 요청하면 그럴듯한 데모는 나오지만, 프레임마다 얼굴이 바뀌고 격자가 어긋나 게임 에셋으로는 쓸 수 없다는 뜻입니다.

> "A call on an API key is billed per call and says so on stderr before the request leaves"
> — [sprite-gen README](https://github.com/aldegad/sprite-gen)

과금 방식입니다. 생성 호출은 사용자 본인의 자격증명으로 나가고, 구독 로그인을 먼저 쓰며 API 키는 로그인이 없을 때만 씁니다. API 키로 부르면 호출마다 과금되고, 요청을 보내기 전에 그 사실을 오류 출력(stderr)에 먼저 알립니다.

**동작 흐름**

1. 입력: 기준 이미지 1장과 상태 목록(idle·walk·run·jump·attack 등). 측면 스프라이트는 바라보는 방향(`--facing right|left`)을 줍니다.
2. 아틀라스 경로: `prepare` → `gen-set`(상태별 행을 이미지 모델로 생성) → `extract`(단색 배경을 알파로 분리해 프레임 추출) → `compose-atlas`(`sprite-sheet-alpha.png`와 프레임 사각형·fps·루프 여부를 담은 `manifest.json`).
3. 영상 경로: 정지 이미지를 영상 모델에 넘겨 클립을 만들고, 프레임을 뽑아 클립 주기로 끊어 상태별 투명 루프를 만듭니다. 걷기·달리기는 프레임 보간(RIFE)으로 튀는 프레임을 보정합니다.
4. 후처리: 색 바꾸기, Aseprite JSON 내보내기(Phaser·Flame용), 그림자·배경 타일.

- 생성 공급자(README·SKILL.md 표기): codex CLI(ChatGPT 로그인), grok CLI 또는 `XAI_API_KEY`, `OPENAI_API_KEY`(선택 시만), Claude Code 로그인 또는 `ANTHROPIC_API_KEY`(픽셀 그리기), Higgsfield, Antigravity.
- 🟠 API 키 경로는 호출마다 과금되고, 구독 로그인 경로도 구독 사용량을 씁니다. 비용 수치는 README에 없습니다.
- 🟠 SKILL.md는 Antigravity 경로에 대해 계정을 쓰기 전에 약관 문서를 읽으라고 경고합니다.
- 🔵 README는 방향 감지가 기본으로 기록만 하고 "can be wrong even at high confidence"라고 한계를 밝힙니다. 결과는 눈으로 확인합니다.

### 2.2 mankidev/codixel

Claude Code가 상상으로 픽셀 아트를 그리지 않고, 참고 이미지를 받아 픽셀화 → 뼈대(rig) → 애니메이션 순서로 매 단계 사용자 확인을 받게 하는 작업 방식 skill입니다.

| 항목      | 내용                                                      |
|-----------|-----------------------------------------------------------|
| 저장소    | [`mankidev/codixel`](https://github.com/mankidev/codixel) |
| 갱신      | 생성 2026-10-31, 마지막 push 2026-11-02, 릴리스 없음      |
| 라이선스  | MIT                                                       |
| 지원 도구 | Claude Code. Node.js 필요                                 |
| 생성 모델 | 부르지 않음. 동봉 코드 `core/pixel.js`로 처리             |

**원문 인용과 풀이**

> "Claude Code cannot draw pixel art from scratch like a painter. It only writes code."
> — [codixel README](https://github.com/mankidev/codixel)

이 skill의 출발점입니다. agent는 화가가 아니라 코드 작성자이므로, 백지에서 그리게 하면 결과가 나쁩니다. SKILL.md는 이어서 "When you start from a real image and turn it into pixels, the result looks good."이라고 적어, 실제 이미지를 픽셀로 바꾸는 방식을 택했다고 설명합니다.

> "Use your own, or ones whose license allows it."
> — [codixel README](https://github.com/mankidev/codixel)

참고 이미지는 본인 것이나 라이선스가 허락하는 것만 쓰라는 지침입니다. SKILL.md는 사용자가 요청하지 않으면 웹에서 참고 이미지를 찾지 말라고 규정하고, 남의 작품처럼 보이는 이미지를 공개·판매용으로 쓰려 하면 한 번 알리게 합니다.

> "Don't let the AI make the sounds for your game."
> — [codixel README](https://github.com/mankidev/codixel)

효과음은 AI로 만들지 말고 찾아 쓰라는 저장소의 권고입니다.

**처리 순서**

1. 배경 제거(`removeBg`)
2. 축소와 색 수 줄이기(`resize`, `quantize`, 경계에만 dither)
3. 잡픽셀 정리
4. 뼈대 정의와 바인딩(`Rig.bone`, `bind`)
5. 포즈별 프레임 렌더
6. 외곽선과 림라이트

- 확인 방법: 터미널은 그림을 못 보여 주므로 PNG·GIF로 저장하고, agent가 파일을 직접 열어 확인한 뒤 사용자에게 전체 경로를 줍니다. GIF는 첫 프레임만 보이므로 번호 붙은 프레임 시트로 움직임을 확인합니다.

```bash
git clone https://github.com/mankidev/codixel ~/.claude/skills/codixel
```

- 🔵 매 단계 확인을 강조하므로 사용자가 자주 개입하는 방식입니다. 자동 대량 생성용은 아닙니다.

### 2.3 Sunghwan0112/spritecast

3D 가이드를 게임 카메라로 렌더하고 OpenAI 이미지 모델이 그 위를 사용자 화풍으로 다시 그리게 해, 8방향 걷기·액션·픽셀 아트·소품 스프라이트를 그림자·기준점(anchor)과 함께 만드는 Claude Code plugin입니다.

| 항목      | 내용                                                                    |
|-----------|-------------------------------------------------------------------------|
| 저장소    | [`Sunghwan0112/spritecast`](https://github.com/Sunghwan0112/spritecast) |
| 갱신      | 생성 2026-11-03, 마지막 push 2026-12-06, 릴리스 없음                    |
| 라이선스  | MIT(코드·예제). 동봉 동작 데이터·효과는 CC0 1.0, three.js는 MIT         |
| 지원 도구 | Claude Code. Python·Playwright·로컬 Chrome/Chromium 필요                |
| 내보내기  | Godot 4, Unity, Phaser 3, Aseprite                                      |

**원문 인용과 풀이**

> "**3D does the moving; the image model only redraws** each rendered frame in your illustration's"
> — [spritecast README](https://github.com/Sunghwan0112/spritecast)

핵심 설계입니다. 몸의 움직임·각도·그림자는 3D가 맡고, 이미지 모델은 렌더된 프레임을 사용자 그림체로 다시 그리기만 합니다. 이렇게 하면 방향이 바뀌어도 형태가 무너지지 않습니다.

> "nothing goes to the author, and every paid step shows its cost and waits for your OK."
> — [spritecast README](https://github.com/Sunghwan0112/spritecast)

과금 통제 규칙입니다. 유료 단계마다 비용을 먼저 보여 주고 동의를 기다립니다. SKILL.md는 "A paid step run **without `--yes` prints its cost and spends nothing**."이라고 같은 규칙을 적었습니다.

> "Don't use a living artist's work as your style picture without their permission."
> — [spritecast README](https://github.com/Sunghwan0112/spritecast)

생존 작가의 그림을 허락 없이 화풍 참고로 쓰지 말라는 주의입니다. README는 실존 브랜드·로고·기존 게임 캐릭터를 빼고, 실존 인물 사진은 동의한 사람만 쓰라고도 적었습니다.

**동작 흐름**

1. 입력: 캐릭터 일러스트 1장(정면·직립)이나 설명 문장과 게임 화면 한 장. 소품은 설명 문장.
2. 3D 가이드: 소품은 Claude가 미터 단위 블록으로 짜고, 걷는 캐릭터는 Tripo로 3D 모델·뼈대·애니메이션을 만들거나 자체 3D 마네킹 포즈를 씁니다.
3. 렌더: Playwright와 로컬 브라우저로 게임 카메라 각도(기본 2:1 아이소메트릭)에서 렌더합니다. 이 단계는 무료입니다.
4. 다시 그리기: OpenAI 이미지 API가 렌더 프레임을 사용자 화풍으로 다시 그리고, 가이드 윤곽에 맞춰 붙입니다.
5. 출력: `sprite.png`, `shadow.png`, `sprite.json`(기준점), 8방향 스트립·시트, 픽셀 아트판.

```text
claude plugin marketplace add Sunghwan0112/spritecast
claude plugin install spritecast@spritecast
```

- 🟠 비용(README 표, 스크립트 추정치): 걷는 캐릭터 약 2.9달러(3D 모델 경로) 또는 약 0.54달러(마네킹 경로), 액션 1개 0.8~1.5달러, 소품 0.08달러. 실측하지 않았습니다.
- 🔵 키 없는 수동 모드(`--manual`)는 API를 부르지 않고 로컬 페이지에 작업을 띄워 사용자가 직접 그리게 합니다.
- 🔵 README는 키가 내 컴퓨터에만 있고 OpenAI로만 간다고 적었습니다("Your key stays on your computer; it is only sent to OpenAI.").

[⬆ 목차로 돌아가기](#목차)

## 3. 가짜 3D와 VFX

### 3.1 danielwh2/sprite-stacking

위·옆·앞·뒤 네 방향 픽셀 아트를 깎아 층(slice) 스트립을 만들고, 돌릴 수 있는 가짜 3D 스프라이트와 HTML 뷰어를 만드는 skill입니다.

- 🔵 저장소 이름 변경(2026-12-21 확인): `danielwh2/sprite-stacking`은 `danielwh2/ply2d`로 이름이 바뀌어 옛 주소가 새 저장소로 넘어갑니다. 저장소는 WebGL 없이 2D canvas에 그리는 2.5D 픽셀 아트 엔진(`ply2d`)이 되었고, skill은 `skills/sprite-stacking/`에 그대로 남아 있습니다(README: "The original standalone skill stays intact under `skills/sprite-stacking/`").

| 항목      | 내용                                                                                         |
|-----------|----------------------------------------------------------------------------------------------|
| 저장소    | [`danielwh2/ply2d`](https://github.com/danielwh2/ply2d)(옛 이름 `danielwh2/sprite-stacking`) |
| 갱신      | 생성 2026-11-20, 마지막 push 2026-12-17(2026-12-21 확인)                                     |
| 라이선스  | MIT                                                                                          |
| 요구 사항 | Python 3, Pillow, NumPy(네 방향 slicer)                                                      |
| 엔진 대상 | 웹 Canvas, Godot, Unity, Phaser                                                              |

**원문 인용과 풀이**

> "Turns four orthographic views (top, side, front, back) into a visual-hull carved slice strip, checks it, and renders a crisp turntable for web Canvas, Godot, Unity or Phaser."
> — [sprite-stacking SKILL.md](https://github.com/danielwh2/ply2d/blob/main/skills/sprite-stacking/SKILL.md)

네 방향 정투영 그림으로 층 스트립을 깎고, 확인한 뒤 돌릴 수 있는 가짜 3D로 그린다는 정의입니다. 층을 쌓아 그리는 "sprite stacking" 기법을 씁니다.

> "The slicer keeps a voxel only where every view covers it"
> — [sprite-stacking SKILL.md](https://github.com/danielwh2/ply2d/blob/main/skills/sprite-stacking/SKILL.md)

깎기 원리입니다. 네 방향 그림이 모두 덮는 자리의 복셀만 남깁니다. 결정적 계산이므로 같은 입력에서 늘 같은 결과가 나옵니다.

> "Sprite stacking is a long-standing indie game technique, not invented here."
> — [ply2d README](https://github.com/danielwh2/ply2d)

기법 자체는 오래된 인디 게임 기법이고, 이 저장소는 런타임·가져오기 도구·엔진 어댑터와 agent 작업 흐름을 더했다는 선행 사례 고지입니다.

> "Never ship a stack you have not rendered and looked at."
> — [sprite-stacking SKILL.md](https://github.com/danielwh2/ply2d/blob/main/skills/sprite-stacking/SKILL.md)

검증 규칙입니다. 렌더해서 직접 보지 않은 결과는 내보내지 않습니다.

```bash
npx skills add danielwh2/ply2d
# 아래 python3은 clone한 폴더에서 실행: git clone https://github.com/danielwh2/ply2d && cd ply2d
# (npx 설치본을 쓰면 설치된 sprite-stacking skill 폴더의 scripts/ 경로를 사용)
python3 skills/sprite-stacking/scripts/views_to_slices.py views.png slices.png \
  --slices 36 --preview check.png --html viewer.html
```

- 이미지 생성기가 없으면 agent가 Python/PIL 스크립트로 네 방향 그림을 직접 그리는 방법을 SKILL.md가 안내합니다("Draw the four views yourself as pixel art in a short Python/PIL script").
- 기존 프로젝트에서는 기존 렌더러를 먼저 읽고 두 번째 캔버스를 만들지 말라고 SKILL.md가 규정합니다.
- 🔵 유료 API가 필요 없습니다. 이미지 생성 도구를 함께 쓰면 그 도구의 비용과 약관이 적용됩니다.

### 3.2 kanaworksai-hue/effekseer-vfx-skill

agent가 Effekseer 실시간 게임 VFX를 Python 레시피 코드로 짜고, 공식 EffekseerCore로 빌드하고, 실제 Godot 렌더로 확인한 뒤, 별도 검토 agent가 채점하는 반복 작업을 하게 하는 skill 2개(작성·검토)입니다.

| 항목     | 내용                                                                                            |
|----------|-------------------------------------------------------------------------------------------------|
| 저장소   | [`kanaworksai-hue/effekseer-vfx-skill`](https://github.com/kanaworksai-hue/effekseer-vfx-skill) |
| 갱신     | 생성 2026-10-10, 마지막 push 2026-10-29                                                         |
| 라이선스 | MIT. Effekseer 등 의존물은 각자 라이선스. 저장소 브랜드·캐릭터는 MIT 대상 아님                  |
| 구성     | `effekseer-vfx`(작성), `vfx-review`(검토)                                                       |
| 엔진     | Effekseer 1.80, Godot 4(Forward+), Unity 6 URP                                                  |

**원문 인용과 풀이**

> "a separate agent scores the strip against a fixed rubric without seeing the"
> — [effekseer-vfx-skill README](https://github.com/kanaworksai-hue/effekseer-vfx-skill)

독립 검토 구조입니다(원문 문장은 다음 줄의 "recipe"로 이어집니다). 효과를 만든 agent가 아닌 다른 agent가, 레시피 코드를 보지 않고 렌더 결과(필름스트립)만 고정 채점표로 평가합니다. 작성자가 자기 결과를 후하게 보는 문제를 줄이려는 설계입니다.

> "Do not draw complex painted shapes with Python."
> — [effekseer-vfx SKILL.md](https://github.com/kanaworksai-hue/effekseer-vfx-skill/blob/main/skills/effekseer-vfx/SKILL.md)

역할 나누기 규칙입니다. 글로우·링·노이즈 같은 수학적 모양은 코드로 만들고, 연기·불꽃·검기·균열처럼 그린 듯한 모양은 이미지 생성 모델에서 가져옵니다. 쓴 프롬프트는 `vfx/texture_prompts.json`에 기록합니다.

> "clips and images you generate (for example with Seedance 2.5) follow that model's terms, not this license."
> — [effekseer-vfx-skill README](https://github.com/kanaworksai-hue/effekseer-vfx-skill)

생성물 권리 안내입니다. 생성한 클립·이미지는 이 저장소의 MIT가 아니라 생성 모델의 약관을 따릅니다. README는 만든 효과·텍스처 자체는 사용자 소유라고 적었습니다.

> "Review metrics are pixel heuristics on the real viewport, not GPU or overdraw measurements."
> — [effekseer-vfx-skill README](https://github.com/kanaworksai-hue/effekseer-vfx-skill)

검토 점수의 한계입니다. 화면 픽셀 기반 추정일 뿐 GPU 부하나 overdraw 측정이 아니므로, 성능은 엔진 프로파일러로 따로 확인합니다.

**동작 흐름(README)**

1. 디자인 브리프 → 텍스처 → Python 레시피 작성
2. EffekseerCore 빌드 → 실제 Godot에서 필름스트립 렌더 → 결과 보기
3. 한 가지만 고치고 다시 빌드하는 반복
4. `vfx-review`의 독립 검토. 검토를 받기 전까지 검증 상태는 `verified: false`
5. 출력: `.efk` 런타임 파일, `.efkefc` 소스, Godot용 API(`Vfx.play` 등), Unity URP 꾸러미

```text
/plugin marketplace add kanaworksai-hue/effekseer-vfx-skill
/plugin install effekseer-vfx@effekseer-vfx
```

- 🟠 빌드·렌더는 Apple silicon macOS와 Windows x64에서만 검증됐습니다. Linux는 작성만 되고 headless 캡처는 지원하지 않습니다.
- 🟠 첫 설정 때 도구 약 250 MB와 Godot plugin 약 34 MB를 내려받습니다(사용자에게 먼저 묻도록 규정).
- 🟠 Windows 설치에는 `-ExecutionPolicy Bypass` PowerShell 실행이 들어 있습니다. 스크립트를 검토한 뒤 실행합니다.
- 🔵 README는 예제 16개 중 2개가 "iterate"(더 고쳐야 함) 판정이었다고 스스로 밝힙니다.

[⬆ 목차로 돌아가기](#목차)

## 4. Blender 3D 파이프라인

### 4.1 EL4CTEO/blender-skills

모델링·UV·텍스처·베이킹·리깅·애니메이션·환경·최적화·내보내기·렌더링·QA까지 Blender 3D 작업 전체를 skill 28개로 나눈 묶음입니다. Blender 자체 사용법은 [Blender 문서 묶음](../../08_art/blender/blender_install.md)에 있습니다.

| 항목      | 내용                                                                                                                                  |
|-----------|---------------------------------------------------------------------------------------------------------------------------------------|
| 저장소    | [`EL4CTEO/blender-skills`](https://github.com/EL4CTEO/blender-skills)                                                                 |
| 버전      | v1.4.3(2026-12-07, 아래 인용 기준). `blender-core` 표기는 1.2.0. 2026-12-16에 v2.1.1 출시(2026-12-22 확인, README·SKILL.md 문구 변경) |
| 라이선스  | MIT                                                                                                                                   |
| 지원 도구 | Claude Code, Codex, OpenCode, Gemini CLI, Copilot, Cursor                                                                             |
| 요구 사항 | Blender 5.2 LTS 이상(5.3에서 검증). Blender MCP 서버는 선택                                                                           |
| 내보내기  | Roblox, Unity, Unreal, Godot, web, USD                                                                                                |

**원문 인용과 풀이**

> "A Blender MCP server is optional: with one, agents work in your open Blender; without, they run Blender in the background."
> — [blender-skills README](https://github.com/EL4CTEO/blender-skills)

실행 방식이 둘입니다. Blender MCP 서버가 있으면 열려 있는 Blender에서 바로 작업하고, 없으면 Blender를 백그라운드로 실행해 스크립트를 돌립니다. skill과 MCP를 함께 쓸 수도, skill만 쓸 수도 있는 구조입니다.

> "Use first for any Blender, bpy, .blend or 3D-asset request; routes to the specialized blender-* skills."
> — [blender-core SKILL.md](https://github.com/EL4CTEO/blender-skills/blob/main/skills/blender-core/SKILL.md)

`blender-core`가 진입점이자 router입니다. Blender 관련 요청이면 먼저 이 skill을 읽고, 작업에 맞는 전문 skill로 넘깁니다.

> "find them by `type` (`n.type == "BSDF_PRINCIPLED"`), never by `name`, because names are localized."
> — [blender-core SKILL.md](https://github.com/EL4CTEO/blender-skills/blob/main/skills/blender-core/SKILL.md)

구체적인 API 규칙의 예입니다. Blender 노드 이름은 언어 설정에 따라 바뀌므로 이름이 아니라 종류(`type`)로 찾아야 합니다. agent가 학습 데이터만으로는 놓치기 쉬운 함정을 skill이 짚어 주는 사례입니다.

**대표 skill**

| skill                       | 하는 일                                            |
|-----------------------------|----------------------------------------------------|
| `blender-core`              | 진입·분기, Blender 5.x API 규칙                    |
| `blender-retopology-uv`     | 리토폴로지와 UV 펼치기                             |
| `blender-texture-baking`    | 노멀·AO·곡률·ORM 맵 베이크                         |
| `blender-character-rigging` | 캐릭터 뼈대                                        |
| `blender-game-optimization` | 폴리곤 예산, LOD, draw call                        |
| `blender-export-pipelines`  | 엔진별 내보내기(Roblox·Unity·Unreal·Godot·web·USD) |
| `blender-asset-qa`          | 에셋 검사                                          |

```bash
# 플래그가 없으면 ~/.claude/skills와 ~/.agents/skills 두 곳에 설치. 한 프로젝트만이면 --project . --agent claude
# 아래 plugin 설치와는 둘 중 하나만 사용
npx @el4cteo/blender-skills
```

```text
/plugin marketplace add EL4CTEO/blender-skills
/plugin install blender-agent-skills@blender-agent-skills
```

- 🟠 agent가 임의 bpy Python 코드를 Blender에서 실행합니다. Blender MCP 서버는 열린 Blender에 코드 실행 권한을 주므로 믿을 수 있는 서버만 씁니다.
- 🔵 생성 AI를 부르지 않고 Blender 기능(절차적 모델링·지오메트리 노드·시뮬레이션)으로 작업합니다. 외부 에셋(HDRI 등) 내려받기 여부는 미확인입니다.
- 🔵 "Every script is tested in a real Blender."는 저장소 주장입니다. README 개발 절은 headless Blender 시험 실행 명령(`python tools/run_tests.py`)을 안내합니다.

[⬆ 목차로 돌아가기](#목차)

## 5. 비교와 선택 기준

| skill               | 결과물                     | 생성 모델 필요      | 비용                        | 지원 도구    | 라이선스   |
|---------------------|----------------------------|---------------------|-----------------------------|--------------|------------|
| sprite-gen          | 아틀라스, 투명 루프        | 예(이미지·영상)     | API 키면 호출당 과금        | Codex·Claude | Apache-2.0 |
| codixel             | 픽셀 스프라이트, 뼈대 동작 | 아니오              | 없음                        | Claude Code  | MIT        |
| spritecast          | 8방향 스프라이트, 그림자   | 예(OpenAI, Tripo)   | 캐릭터당 약 0.5~3달러(추정) | Claude Code  | MIT        |
| sprite-stacking     | 가짜 3D 층 스프라이트      | 선택                | 없음                        | 여러 도구    | MIT        |
| effekseer-vfx-skill | 실시간 VFX(.efk)           | 선택(텍스처·플립북) | 모델 사용 시 별도           | 여러 도구    | MIT        |
| blender-skills      | 3D 모델·리그·베이크        | 아니오              | 없음                        | 6개 도구     | MIT        |

- **비용 없이 시작**하려면 codixel·sprite-stacking·blender-skills처럼 생성 모델이 필요 없는 skill부터 봅니다.
- **그림체 일관성이 중요**하면 기준 이미지나 3D 가이드로 고정하는 sprite-gen·spritecast가 맞습니다.
- **비용 통제 방식**을 확인합니다. spritecast는 유료 단계마다 비용을 보여 주고 동의를 받으며, sprite-gen은 호출 전에 과금 사실을 알립니다.
- **생성물 권리**는 생성 모델 약관을 따릅니다. 상업 출시 전에 쓴 모델과 프롬프트를 기록해 둡니다([everything-game-dev-code의 출처 기록 규칙](./game_studio_skill_bundles.md#4-everything-game-dev-code) 참고).

[⬆ 목차로 돌아가기](#목차)

## 6. 미검증 항목

| 구분      | 내용                                                                 |
|-----------|----------------------------------------------------------------------|
| 🟡 미검증 | 모든 skill의 설치·실행·생성을 직접 해 보지 않았습니다                |
| 🟡 미검증 | 생성 비용 실측(README 추정치만 확인)                                 |
| 🟡 미검증 | README에 적힌 생성 모델 이름과 기본값(버전이 바뀌면 달라질 수 있음)  |
| 🟡 미검증 | sprite-gen·codixel·sprite-stacking의 생성물 권리 문구(README에 없음) |
| 🟡 미검증 | blender-skills의 외부 에셋 내려받기 여부와 "tested" 주장             |

[⬆ 목차로 돌아가기](#목차)

## 참고 자료

- 2D: [sprite-gen](https://github.com/aldegad/sprite-gen), [codixel](https://github.com/mankidev/codixel), [spritecast](https://github.com/Sunghwan0112/spritecast) — ★★☆☆☆ (확인일 2026-12-08)
- 가짜 3D·VFX: [sprite-stacking(현 ply2d)](https://github.com/danielwh2/ply2d)(확인일 2026-12-21), [effekseer-vfx-skill](https://github.com/kanaworksai-hue/effekseer-vfx-skill) — ★★☆☆☆ (확인일 2026-12-08)
- 3D: [blender-skills](https://github.com/EL4CTEO/blender-skills) — ★★☆☆☆ (확인일 2026-12-08)
- Effekseer: [effekseer.github.io](https://effekseer.github.io/en/) — ★★★☆☆
- [Blender Python 스크립팅](../../08_art/blender/blender_python_scripting.md)
- [공식 참조 노트](../../_reference/game_dev_agent_skills_official_notes.md)
- [게임 제작 agent skill 개요](./game_dev_agent_skills_overview.md)

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-12-02

**마지막 업데이트**: 2026-12-22

© 2026 siasia86. Licensed under CC BY 4.0.
