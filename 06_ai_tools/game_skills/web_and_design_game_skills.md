# 웹 게임·기획 agent skill
<!-- reference: _reference/game_dev_agent_skills_official_notes.md -->

브라우저 3D 게임 제작, 소설 원작 각색, 게임 기획 지식을 coding agent에 주는 skill 3개를 정리합니다. 저장소마다 원문 인용과 풀이, 작업 단계, 라이선스와 원작 권리 문제를 자세히 적습니다. 세 저장소 모두 문서의 기본 언어가 중국어나 일본어이므로, 영어 원문이 있는 부분만 인용하고 나머지는 `[번역]` 표시를 붙여 한국어로 풀어 씁니다. 2026-12-08에 공식 저장소를 확인한 조사 문서이며, 설치·실행해 본 결과는 아닙니다. 전체 분류는 [게임 제작 agent skill 개요](./game_dev_agent_skills_overview.md)를 참고합니다.

## 목차

| 섹션                                                                                                    |
|---------------------------------------------------------------------------------------------------------|
| [1. 세 skill의 공통점](#1-세-skill의-공통점) / [2. guizang-game-skill](#2-guizang-game-skill)           |
| [3. novel-to-game](#3-novel-to-game) / [4. sakurai-skill](#4-sakurai-skill)                             |
| [5. 비교와 선택 기준](#5-비교와-선택-기준) / [6. 미검증 항목](#6-미검증-항목) / [참고 자료](#참고-자료) |

---

## 1. 세 skill의 공통점

세 skill은 엔진 조작보다 "어떤 순서로 무엇을 확인하며 만들지"를 agent에 주는 작업 방식 skill입니다.

| skill              | 대상                  | 형태                         | 외부 생성 서비스        | 라이선스 |
|--------------------|-----------------------|------------------------------|-------------------------|----------|
| guizang-game-skill | 브라우저 3D 액션 게임 | 단계별 흐름 + 실패 사례 목록 | 선택(3D·이미지·음악)    | AGPL-3.0 |
| novel-to-game      | 소설 원작 게임 각색   | skill 5개 pipeline           | 기본 꺼짐, 확인 후 사용 | MIT      |
| sakurai-skill      | 게임 기획·조작감 검토 | 지식 문서(원칙 요약 + 참조)  | 없음                    | 없음     |

- 공통된 검증 원칙: 결과를 실제로 실행하고 화면을 확인한 것과 "오류만 안 난 것"을 구분합니다. guizang과 novel-to-game이 같은 원칙을 각자의 말로 적었습니다(아래 인용).
- 공통된 권리 문제: 원작 소설, 생성 에셋, 영상 요약처럼 남의 저작물이 얽힙니다. 각 절의 권리 항목을 먼저 봅니다.

[⬆ 목차로 돌아가기](#목차)

## 2. guizang-game-skill

AI 생성 에셋과 three.js로 브라우저용 3D 액션 게임을 만들고 HTML 파일 하나로 포장하기까지의 단계별 흐름과 실패 사례를 담은 skill입니다.

| 항목      | 내용                                                                        |
|-----------|-----------------------------------------------------------------------------|
| 저장소    | [`op7418/guizang-game-skill`](https://github.com/op7418/guizang-game-skill) |
| 갱신      | 생성·마지막 push 2026-11-11, 릴리스 없음                                    |
| 라이선스  | skill 본체(문서·스크립트) AGPL-3.0. 데모 게임 콘텐츠는 작성자 권리 보유     |
| 지원 도구 | Claude Code, Codex 등(각 도구의 skills 폴더에 clone)                        |
| 문서 언어 | SKILL.md와 참조 문서는 중국어, 영문 README(`README.en.md`) 있음             |

**원문 인용과 풀이**

> "Have your AI coding agent build a playable 3D action game for the browser, from nothing"
> — [guizang README.en.md](https://github.com/op7418/guizang-game-skill/blob/main/README.en.md)

목표를 밝히는 문장입니다. 빈 상태에서 브라우저로 할 수 있는 3D 액션 게임을 만들게 합니다. SKILL.md 설명은 대상을 "three.js / WebGL, isometric soulslike, boss fight"로 좁히고 결과를 HTML 파일 하나로 배포한다고 적었습니다.

> "It takes its own screenshots and tells you what it looked at and what merely did not throw"
> — [guizang README.en.md](https://github.com/op7418/guizang-game-skill/blob/main/README.en.md)

검증 원칙입니다. agent가 스스로 스크린샷을 찍어, 눈으로 확인한 것과 오류만 나지 않은 것을 나눠 보고합니다. "실행은 됐다"를 "잘 동작한다"로 바꿔 말하지 않게 하는 장치입니다.

> "It keeps the direction right. It does not guarantee the result"
> — [guizang README.en.md](https://github.com/op7418/guizang-game-skill/blob/main/README.en.md)

저장소 스스로 밝힌 한계입니다. 이 skill은 방향을 잡아 줄 뿐 결과를 보장하지 않습니다. README는 프로젝트 한 건을 끝까지 만든 경험과 계획 수준 비교 시험 한 번을 근거로 만들었다고 적었습니다.

> "Please do not re-host, rebrand or use it commercially without permission"
> — [guizang README.en.md](https://github.com/op7418/guizang-game-skill/blob/main/README.en.md)

데모 게임 콘텐츠(그림·모델·음성·음악·글)에 대한 문구입니다. 플레이와 링크 공유는 되지만, 다시 올리거나 이름을 바꾸거나 상업적으로 쓰려면 허락이 필요합니다.

**작업 단계([번역] SKILL.md 요지)**

착수 전에 사용자와 네 가지를 맞춥니다.
1. 참고할 영상·게임
2. 시점과 범위(권장: 장면 1개, 잡몹 전투 1회, 보스 1개)
3. 쓸 수 있는 생성 도구와 크레딧
4. 먼저 조사하고 문서로 남긴 뒤 착수

그다음 단계는 다음과 같습니다.

| 단계 | 내용                             |
|------|----------------------------------|
| 0    | 조사와 설정                      |
| 1    | 렌더 기반(HDR·안개·블룸·색 보정) |
| 2    | 장면                             |
| 3    | 캐릭터와 동작                    |
| 4    | 전투                             |
| 5    | 연출과 보스                      |
| 6    | UI·음악·음성                     |
| 7    | 다듬기와 포장                    |

- 단계마다 스크린샷과 시험 플레이로 사용자에게 보여 주고, "검증됨"과 "오류 없음"을 나눠 할 일 목록에 적습니다.
- 외부 도구 예: 이미지 → 3D 변환과 뼈대(Tripo), 이미지 생성, 음악 생성. [번역] README는 글로 바로 3D를 만들면 품질이 낮았고, 설정 그림을 먼저 만든 뒤 이미지 → 3D로 바꾸는 편이 훨씬 나았다고 적었습니다. 도구가 없으면 무료 모델·절차적 형상·무료 에셋으로 대체합니다.
- 포장: 호스팅용, HTML 파일 하나(데모 약 33 MB, 네트워크 요청 없음), 제한된 환경용 오프라인 꾸러미 세 가지를 만듭니다.

```bash
git clone https://github.com/op7418/guizang-game-skill ~/.claude/skills/guizang-game-skill
```

- 🟠 AGPL-3.0입니다. skill 문서·스크립트를 고쳐 배포하거나 네트워크 서비스로 제공하면 수정본 소스를 같은 라이선스로 공개해야 합니다. 동봉된 `scripts/`(포장·서버 스크립트)를 게임 코드에 그대로 넣고 그 게임을 배포하면 게임 쪽에도 의무가 미칠 수 있으므로, 사내·상업 프로젝트는 스크립트를 섞지 말고 검토를 받습니다.
- 🟠 토큰 비용이 큽니다. [번역] README는 작성자가 데모를 약 6시간, 약 4.5억 토큰으로 만들었고, 시험 플레이 7회와 회차마다 문제 5~10개 지적이 필요했다고 적었습니다.
- 🔵 예시 생성 도구가 중국 서비스 위주입니다. 다른 지역에서는 대체 도구를 지정합니다.

[⬆ 목차로 돌아가기](#목차)

## 3. novel-to-game

소설 한 권을 통독·분석해 출처가 붙은 원작 설정집을 만들고, 게임 방식 비교·기획·미술 문서를 쓴 뒤 로컬 도구로 빌드하고, 소스를 보지 않은 독립 세션이 블라인드 플레이로 검수하는 skill 5개 묶음입니다.

| 항목      | 내용                                                                        |
|-----------|-----------------------------------------------------------------------------|
| 저장소    | [`zenstory-ai/novel-to-game`](https://github.com/zenstory-ai/novel-to-game) |
| 버전      | v0.9.0(2026-11-15), 마지막 push 2026-11-27                                  |
| 라이선스  | MIT                                                                         |
| 지원 도구 | Claude Code(`/novel-to-game`), Codex(`$novel-to-game`), Kimi Code           |
| 문서 언어 | 기본 README는 중국어, 영문 README(`README_EN.md`) 있음                      |

**원문 인용과 풀이**

> "Turn a novel in any language into a playable game for web, desktop, mobile, WeChat/Douyin mini-games, or TapTap Maker."
> — [novel-to-game SKILL.md](https://github.com/zenstory-ai/novel-to-game/blob/main/skills/novel-to-game/SKILL.md)

대상 범위입니다. 언어와 관계없이 소설을 웹·데스크톱·모바일·중국 미니게임 플랫폼용 게임으로 바꿉니다.

> "anything not in the book is clearly marked as a new addition."
> — [novel-to-game README_EN.md](https://github.com/zenstory-ai/novel-to-game/blob/main/README_EN.md)

원작과 창작을 섞지 않는 원칙입니다. 원작 설정집(`SOURCE_BIBLE.md`)에는 줄거리·갈등·관계·세계 규칙·각색 금지선을 장이나 파일 위치 출처와 함께 적고, 원작에 없는 것은 새로 더한 것으로 표시합니다.

> "never quietly swaps a missing native toolchain for a plain web page."
> — [novel-to-game README_EN.md](https://github.com/zenstory-ai/novel-to-game/blob/main/README_EN.md)

목표 플랫폼의 도구가 없을 때 몰래 일반 웹 페이지로 바꿔 "완성"이라고 하지 않는다는 규칙입니다. agent가 요구를 조용히 낮추는 흔한 실패를 막습니다.

> "stops to ask only on major calls like platform, core gameplay, rights, or paid generation"
> — [novel-to-game README_EN.md](https://github.com/zenstory-ai/novel-to-game/blob/main/README_EN.md)

자동 진행 모드(`quick`)에서도 멈추고 묻는 지점입니다. 플랫폼, 핵심 게임성, 권리, 유료 생성은 사용자가 정합니다. README는 이미지·영상·음성 외부 도구가 기본으로 꺼져 있고 확인한 뒤에만 쓴다고도 적었습니다.

**skill 5개와 산출물**

| skill                | 하는 일                          | 산출물                                          |
|----------------------|----------------------------------|-------------------------------------------------|
| `novel-to-game`      | 전체 진행, 모드 선택, 재개       | `_progress.md`                                  |
| `novel-game-analyze` | 원작 통독 분석                   | `analysis/SOURCE_BIBLE.md`                      |
| `game-design`        | 게임 방향 비교, 기획, 미술 방향  | `concepts/CONCEPT.md`, `design/GAME_DESIGN.md`  |
| `game-build`         | 로컬 도구 점검 후 빌드           | `build/BUILD_BRIEF.md`, `build/app/`            |
| `game-qa`            | 독립 세션 블라인드 플레이와 실측 | `qa/playtest-report.md`, `qa/verification.json` |

**동작 흐름**

1. 요구 확인: `PRODUCT_BRIEF.md`에 플랫폼·런타임·용량 상한·수익화·대상·장르·등급·예산·하지 않을 것을 정합니다.
2. 통독 분석: 원작 설정집을 출처와 함께 씁니다.
3. 개념·설계: 여러 게임 방향을 비교해 원작 갈등과 동떨어진 "껍데기만 바꾼" 방향을 탈락시키고 이유를 남깁니다.
4. 회색 상자(graybox): 핵심 반복 구조를 결말까지 플레이할 수 있는 회색 상자로 먼저 만들고 독립 세션이 시험합니다. 통과한 뒤 미술과 정식 빌드로 갑니다.
5. 검수: 소스와 기획을 읽지 않은 독립 세션이 처음부터 블라인드로 플레이하고, 실행·렌더·입력·핵심 반복·결말·재시작 6항목을 `NOT_RUN`·`FAIL`·`PASS`로 기록합니다. 실행하지 않은 항목은 통과가 아닙니다.

```bash
npx skills add zenstory-ai/novel-to-game -g -y -a claude-code -s '*'
```

- 모드: `quick`(기본, 권장안으로 자동 진행), `director`(개념·회색 상자 뒤 범위와 시각 견본을 사용자가 결정), `resume`(이어 하기).
- 🟠 원작 권리: README·SKILL.md는 원작 저작권을 일반론으로 자세히 다루지 않습니다. 기획만 요청하는 예시 프롬프트가 "Based on this novel I have rights to adapt"로 시작해 개작 권리가 있다는 전제를 둡니다. 현대 소설은 사용자가 개작 권리를 직접 확인해야 합니다.
- 🟠 [번역] SKILL.md는 흐름이 끝까지 돌았다는 사실을 재미·밸런스·저작권 준수·출시 수준으로 바꿔 말하지 말라고 규정합니다.
- 🔵 [번역] SKILL.md에는 중국 플랫폼 기준 규칙(판호, 인앱 결제, 성인 콘텐츠 제한)이 들어 있습니다. 다른 지역에서는 그 지역 규정을 따로 확인합니다.
- 🔵 공개 예제 2건 가운데 하나는 18세 이상 등급 콘텐츠입니다.

[⬆ 목차로 돌아가기](#목차)

## 4. sakurai-skill

게임 디렉터 사쿠라이 마사히로의 YouTube 채널 본편 영상 자막을 AI로 요약해 게임 제작 원칙을 정리한 비공식 skill입니다. 문서는 모두 일본어이며, 인용할 영어 원문이 없어 아래는 모두 `[번역]` 풀이입니다.

| 항목      | 내용                                                                        |
|-----------|-----------------------------------------------------------------------------|
| 저장소    | [`kociden/sakurai-skill`](https://github.com/kociden/sakurai-skill)         |
| 갱신      | 생성·마지막 push 2026-11-12, 릴리스 없음                                    |
| 라이선스  | 없음(LICENSE 파일 없음). 기본 저작권 적용                                   |
| 구성      | SKILL.md 1개 + 참조 문서 14개(기획·조작감·모션·이펙트·UI·사운드·팀 운영 등) |
| 지원 도구 | Claude Code 기준                                                            |

**[번역] README의 핵심 내용과 풀이**

아래는 일본어 README의 핵심 문장을 한국어로 풀어 쓴 것이며, 원문을 그대로 옮긴 인용이 아닙니다.

1. 자료 범위: YouTube 채널 본편 257개 전부의 자막으로 게임 제작 원칙을 정리한 Agent Skill이라고 소개합니다. 원칙 요약은 SKILL.md에 두고, 구체 수치·절차·작품 예는 범주별 참조 문서로 나눠 필요한 것만 읽게 했습니다. 각 요점에 영상 번호와 제목을 붙여 원래 영상을 찾아갈 수 있습니다.
2. 성격과 관계: 비공식 팬 제작물이며 사쿠라이 마사히로 씨와 그 회사와 관계가 없다고 밝힙니다. 내용은 영상을 AI가 요약한 것이라 본인의 발언 그대로가 아니므로, 정확한 내용은 원래 영상에서 확인하라고 안내합니다. 이 skill의 성격을 밝히는 유일한 권리 관련 문구입니다.
3. 품질 한계: 원본이 자동 자막이라 받아쓰기 오류가 요약에 남아 있을 수 있다고 적었습니다.
4. 적용 범위: 원칙이 대작·액션 중심 경험에 기반하므로, 장르나 규모에 맞지 않는 부분은 그대로 쓰지 말고 "플레이어를 즐겁게 한다"는 목적에서 다시 읽으라고 권합니다.

**쓰는 장면**

- "이 게임의 조작감을 검토해 줘", "이 상황이면 어떻게 할까?" 같은 요청에서 기획 의견과 수정 제안을 받습니다.
- 다루는 범위: 기획, 게임성, 난이도, 보상, 도입부·튜토리얼, 조작감(히트스톱·점프·카메라), 모션, 이펙트, UI, 사운드, 수치 조정, 팀 운영, 기획서, 홍보.
- 외부 서비스를 부르지 않는 문서형 skill이고, 결과는 텍스트 의견입니다.

```bash
git clone https://github.com/kociden/sakurai-skill.git
mkdir -p ~/.claude/skills
cp -r sakurai-skill/skills/sakurai ~/.claude/skills/
```

- 🟠 권리: 내용 전체가 제3자 영상 자막을 요약한 2차 자료이고, 원 저작권자의 허락을 받았다는 언급은 없습니다. 저장소 자체 라이선스도 없으므로, 개인적으로 읽고 쓰는 것 이상(사내 배포, 수정본 공개, 사내 표준 채택)은 권리를 확인한 뒤에 합니다.
- 🔵 [번역] README는 같은 채널을 바탕으로 한 다른 영어 중심 저장소를 함께 소개합니다. 대안이 있다는 뜻입니다.
- 🔵 [번역] README와 SKILL.md의 영상 수 표기가 다릅니다(본편 257개, 전체 259개 중 요약 영상 제외).

[⬆ 목차로 돌아가기](#목차)

## 5. 비교와 선택 기준

| 기준      | guizang-game-skill              | novel-to-game                         | sakurai-skill           |
|-----------|---------------------------------|---------------------------------------|-------------------------|
| 결과물    | 브라우저 3D 게임(HTML 하나)     | 원작 설정집·기획서·빌드·검수 보고     | 기획·조작감 의견        |
| 검증 방식 | 스크린샷, 확인함/오류 없음 구분 | 독립 세션 블라인드 플레이, 6항목 실측 | 없음(의견)              |
| 비용      | 토큰 많음, 생성 서비스 별도     | 여러 세션 토큰, 생성은 확인 후        | 문맥 비용만             |
| 권리 주의 | AGPL, 데모 콘텐츠 권리 보유     | 원작 개작 권리                        | 라이선스 없음, 2차 자료 |

- **결과 검증 방식이 가장 큰 차이**입니다. novel-to-game의 "소스를 안 본 독립 세션이 플레이"와 "실행하지 않은 항목은 통과 아님"은 다른 엔진 skill에도 옮겨 쓸 만한 원칙입니다.
- **기획 지식만 필요하면** sakurai-skill처럼 문서형 skill이 가볍습니다. 다만 권리 상태를 먼저 봅니다.
- **사내 프로젝트**에는 AGPL 스크립트와 라이선스 없는 저장소의 내용을 그대로 섞지 않습니다.

[⬆ 목차로 돌아가기](#목차)

## 6. 미검증 항목

| 구분      | 내용                                                                          |
|-----------|-------------------------------------------------------------------------------|
| 🟡 미검증 | 세 skill의 설치·실행을 직접 해 보지 않았습니다                                |
| 🟡 미검증 | guizang-game-skill을 읽고 agent가 새로 쓴 코드에 AGPL이 미치는지(사안별 판단) |
| 🟡 미검증 | novel-to-game 예제 원작의 저작권 상태(README에 명시 없음)                     |
| 🟡 미검증 | sakurai-skill 원 영상 저작권자의 허락 여부, 자막 수집 방법                    |
| 🟡 미검증 | 생성 에셋의 권리(각 생성 서비스 약관)                                         |

[⬆ 목차로 돌아가기](#목차)

## 참고 자료

- [guizang-game-skill](https://github.com/op7418/guizang-game-skill) — ★★☆☆☆ (확인일 2026-12-08)
- [novel-to-game](https://github.com/zenstory-ai/novel-to-game) — ★★☆☆☆ (확인일 2026-12-08)
- [sakurai-skill](https://github.com/kociden/sakurai-skill) — ★☆☆☆☆ (확인일 2026-12-08)
- three.js: [threejs.org/docs](https://threejs.org/docs/) — ★★★☆☆
- [공식 참조 노트](../../_reference/game_dev_agent_skills_official_notes.md)
- [게임 제작 agent skill 개요](./game_dev_agent_skills_overview.md)
- [라이선스 가이드](../../license_guide.md)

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
