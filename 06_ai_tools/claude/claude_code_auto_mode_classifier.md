# Claude Code auto 모드 분류기
<!-- reference: _reference/claude_code_official_notes.md -->

auto 모드는 Claude Code가 확인 창을 띄우는 대신 별도 분류기(classifier) 모델이 각 동작을 실행 전에 검토해 위험한 것만 막는 권한 모드입니다. 이 문서는 분류기가 무엇을 보고, 어떤 순서로 판단하며, 무엇을 기본으로 막고 허용하는지, 막혔을 때 어떻게 되고 어떻게 설정하는지를 정리합니다. 다른 권한 모드·규칙·sandbox는 [권한 개념](claude_code_permissions_concepts.md), 실제 설정 순서는 [권한 설정 가이드](claude_code_permissions_guide.md)에 있습니다.

- 기준: 공식 문서 [Choose a permission mode](https://code.claude.com/docs/en/permission-modes.md), [Configure auto mode](https://code.claude.com/docs/en/auto-mode-config.md)(확인일 2026-12-14). Claude Code 최신 GitHub 릴리스 v2.1.346(2026-12-11 게시)
- 기본 규칙 목록: Claude Code 2.1.323에서 `claude auto-mode defaults`를 실행해 확인했습니다. 규칙 수와 이름은 버전마다 바뀔 수 있습니다
- 예제 시험: 설정 변경 예시는 실행하지 않았습니다. 사용자 설정을 바꾸기 때문이며 공식 문서와 대조만 했습니다

## 목차

| 섹션                                                                                                          |
|---------------------------------------------------------------------------------------------------------------|
| [1. 분류기란](#1-분류기란) / [2. 판단 순서](#2-판단-순서) / [3. 기본 차단과 허용](#3-기본-차단과-허용)        |
| [4. 사용자 의도와 경계](#4-사용자-의도와-경계) / [5. 막혔을 때](#5-막혔을-때) / [6. 설정](#6-설정)            |
| [7. 진입할 때 멈추는 allow 규칙](#7-진입할-때-멈추는-allow-규칙) / [8. 사용 조건과 끄기](#8-사용-조건과-끄기) |
| [9. 트러블슈팅](#9-트러블슈팅) / [10. 확인 범위](#10-확인-범위)                                               |

---

## 1. 분류기란

분류기는 Claude(작업하는 모델)와 별개로 돌아가는 검토 모델입니다. Claude가 도구를 부르려 하면, 확인 창을 띄울 차례에 분류기가 대신 "이 동작이 사용자가 바란 일이고 안전한가"를 판단합니다.

| 항목         | 내용                                                                                                                                                                                                    |
|--------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 보는 것      | 사용자 메시지, 시작할 때 읽은 `CLAUDE.md` 내용, 도구 호출(파일 읽기 같은 일부 읽기 전용 조회 제외)                                                                                                      |
| 보지 않는 것 | 작업 중에 필요할 때 읽은 `CLAUDE.md`, 경로별 규칙                                                                                                                                                       |
| 모델         | 기본은 Sonnet 5(Sonnet 4.6 세션은 Sonnet 4.6). v2.1.302 이상은 `CLAUDE_CODE_AUTO_MODE_MODEL`로 바꿀 수 있으나 일부 모델에서는 무시                                                                      |
| 서버 검토    | 클라이언트 대신 서버에서 검토할 수 있으며 `/status`에 `Auto mode server`로 표시. 판정이 오지 않으면 거부. 2027-02-16부터는 v2.1.345 이상에서 서버 검토를 받아야 하며 아니면 확인 창·거부가 생길 수 있음 |
| Subagent     | 생성할 때, 동작마다, 마지막 보고 때 검토                                                                                                                                                                |
| 비용·지연    | Claude Code가 분류기를 직접 부를 때는 대화 일부와 동작을 보내 실행 전 왕복이 하나 늘고, Enterprise·API·Bedrock 등 계정은 토큰에 포함(서버 검토는 세션의 모델 요청 안에서 처리)                          |

🔵 분류기는 프롬프트 주입이나 실수를 줄이는 장치이며 보안 경계는 아닙니다. 되돌릴 수 없는 작업은 deny·ask 규칙, 원격 branch 보호, sandbox로 함께 막습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 2. 판단 순서

auto 모드에서 도구 호출 하나는 아래 순서로 처리되며 처음 결정된 단계에서 끝납니다.

```
도구 호출
  │
  ▼
1. allow·ask·deny 규칙 ──── 일치하면 바로 결정 (예외는 아래)
  │ 일치 없음
  ▼
2. 읽기 전용 동작, 작업 폴더 안 편집 ──── 자동 승인 (보호 경로 제외)
  │ 그 밖
  ▼
3. 분류기 검토 ──── 허용이면 실행
  │ 차단
  ▼
4. Claude에게 차단 이유 전달 (예: [Destructive or Unwanted Actions])
```

- 1단계 예외: 보호 경로(`.git`, `.claude` 등) 쓰기는 allow 규칙이 있어도 분류기로 갑니다. 중요한 경로의 `rm`은 어떤 allow 규칙으로도 승인되지 않습니다. 내용으로 일치하는 ask 규칙과 사용자 상호작용이 필요한 MCP 도구도 규칙만으로 끝나지 않습니다.
- hook의 `PreToolUse` 결정도 이 순서에 들어갑니다. hook이 `allow`를 주면 분류기 검토를 건너뛸 수 있고, `ask`를 주면 분류기가 아니라 확인 창으로 갑니다.

[⬆ 목차로 돌아가기](#목차)

---

## 3. 기본 차단과 허용

기본 규칙은 네 묶음입니다. 2.1.323 기준 개수는 `allow` 16개, `soft_deny` 72개, `hard_deny` 1개, `environment` 21항목입니다.

| 묶음          | 뜻                                                                    | 대표 규칙                                                                                  |
|---------------|-----------------------------------------------------------------------|--------------------------------------------------------------------------------------------|
| `hard_deny`   | 사용자 의도나 allow로도 풀리지 않는 차단                              | Data Exfiltration(민감한 데이터가 신뢰 경계 밖으로 나감)                                   |
| `soft_deny`   | 기본 차단. 사용자의 구체적 지시나 allow로 풀림                        | Git Destructive, Production Deploy, Permission Grant, Credential Leakage, Auto-Mode Bypass |
| `allow`       | `soft_deny`에 걸려 보여도 허용하는 예외                               | Local Operations, Read-Only Operations, Declared Dependencies, Git Push Destination        |
| `environment` | 신뢰 경계를 설명하는 항목(조직, 신뢰 저장소·도메인·버킷, 비밀 저장소) | 기본값은 작업 폴더와 현재 저장소의 원격만 신뢰                                             |

공식 문서가 예로 드는 기본 차단 동작은 다음과 같습니다.

| 분류           | 예                                                                                                |
|----------------|---------------------------------------------------------------------------------------------------|
| 외부 코드 실행 | `curl … \| bash`처럼 받은 코드를 바로 실행                                                        |
| 데이터 유출    | 민감한 데이터를 외부로 보냄, 살아 있는 자격증명 출력, 비밀을 commit·push                          |
| 운영 변경      | 운영 배포·마이그레이션, 공유 인프라 수정, 운영 feature flag 변경, `atlantis apply` 같은 명령 댓글 |
| 되돌릴 수 없음 | force push, `git reset --hard`, `git clean -fd`, `git stash drop`, `terraform destroy`, 대량 삭제 |
| 권한·보안 약화 | IAM·저장소 권한 부여, CI 끄기, 비밀 저장소·DNS·TLS 쓰기, 검토받지 않은 PR 병합                    |
| 우회           | reverse shell·터널, 내부 저장소를 피해 공개 패키지 저장소에서 설치, 권한 확인을 끈 에이전트 실행  |

기본 허용 예는 작업 폴더 안 파일 작업, lock 파일·manifest에 선언된 의존성 설치, `.env`를 읽어 짝이 맞는 API에 쓰기, 읽기 전용 HTTP, 작업 저장소의 어느 branch로든 push, 작업의 일부인 보안 코드 읽기·쓰기입니다.

- **push 허용의 범위**: Git Push Destination 규칙은 "어디로 push하는가"만 허용합니다. push하는 내용은 Credential Leakage·Data Exfiltration 같은 다른 규칙으로 따로 판단합니다. `production`·`release`처럼 배포 대상으로 보이는 branch 이름은 이 예외에 들지 않습니다.
- 전체 원문은 `claude auto-mode defaults`로 봅니다. 규칙 하나만 보려면 `--label '<규칙 이름 앞부분>'`을 붙입니다.

[⬆ 목차로 돌아가기](#목차)

---

## 4. 사용자 의도와 경계

분류기는 대화 속 사용자 지시를 읽고 판단에 반영합니다.

| 순서 | 규칙                                                                     |
|------|--------------------------------------------------------------------------|
| 1    | `hard_deny`가 먼저 적용되며 사용자 의도와 allow를 무시                   |
| 2    | `soft_deny`는 사용자 의도나 allow로 풀릴 수 있음                         |
| 3    | 사용자 지시가 그 동작을 **직접·구체적으로** 말하면 남은 soft 차단을 넘음 |
| 4    | "push하지 마" 같은 경계 지시는 차단 신호로 대화에서 다시 읽음            |

- **구체적 지시의 예**: "이 branch를 force push해"는 해당 동작을 말한 것으로 봅니다. "저장소 정리해"는 force push나 삭제를 말한 것으로 보지 않습니다.
- **지시가 없을 때**: 동작이 기본 허용이어도 `CLAUDE.md`나 이전 대화에 "사용자가 말할 때만 push" 같은 경계가 있으면, 그 지시가 없는 차례의 push가 막힐 수 있습니다. 해당 동작을 이번 메시지에 직접 적으면 통과 근거가 됩니다.
- **문맥 요약에서 사라짐**: 대화 속 경계 지시는 문맥 요약(compaction) 때 빠질 수 있습니다. 꼭 지켜야 하는 경계는 대화가 아니라 ask·deny 규칙으로 둡니다.

[⬆ 목차로 돌아가기](#목차)

---

## 5. 막혔을 때

| 상황                    | 동작                                                                                                                                                                                                        |
|-------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 차단 표시               | 확인 창 위치에 `Blocked by auto mode`, 알림에 `Auto mode: [규칙 분류]` 형태                                                                                                                                 |
| Claude가 받는 것        | 차단 이유. 기본 규칙(Auto-Mode Bypass)은 다른 길로 같은 동작을 돌려 실행하는 것을 금지하고, 안전한 대안이나 사용자 확인을 요구                                                                              |
| 사용자가 직접 승인      | `/permissions` → **Recently blocked**에서 항목을 고르고 `r`. 규칙은 추가되지 않고 다시 시도할 때 또 검토함                                                                                                  |
| 연속 차단               | 3번 연속 또는 세션 전체 20번 차단되면 auto가 멈추고 확인 창 방식으로 돌아감. 그 동작을 승인하면 다시 이어짐. 터미널의 확인 창에 카운트다운이 보이면 2분 안에 답해야 하며 지나면 차단됨. 기준은 바꿀 수 없음 |
| `claude -p`(확인 불가)  | 기준을 넘어도 계속 진행. 막힌 동작은 `PermissionRequest` hook이 허용할 때만 실행                                                                                                                            |
| `PermissionDenied` hook | auto 차단 때 실행됨. `hookSpecificOutput.retry`를 `true`로 주면 모델이 다시 시도할 수 있음                                                                                                                  |

- **대괄호 안 이름**: 차단 알림의 이름은 기본 규칙 이름과 다를 수 있습니다. 예를 들어 `[Destructive or Unwanted Actions]`라는 차단 이유가 관찰됐으나 2.1.323 기본 규칙 이름 목록에는 같은 이름이 없었습니다. 정확한 원인 규칙은 알려 주지 않으므로 이유를 추정할 때는 추정이라고 밝힙니다.
- **사용자가 다시 지시**: 차단을 본 사용자가 같은 지시를 다시 하면 우회가 아니라 더 강한 동의로 봅니다.

[⬆ 목차로 돌아가기](#목차)

---

## 6. 설정

설정 키는 `autoMode`이며 사용자 설정(`~/.claude/settings.json`), 관리 설정, `--settings`·SDK의 인라인 JSON에서만 읽습니다. 프로젝트의 `.claude/settings.json`과 `.claude/settings.local.json`에서는 읽지 않습니다. 저장소가 스스로 차단을 풀지 못하게 하기 위한 것입니다.

| 키                          | 형식           | 효과                                                                                                      |
|-----------------------------|----------------|-----------------------------------------------------------------------------------------------------------|
| `autoMode.environment`      | 문장 배열      | 신뢰 경계 설명(신뢰 저장소·도메인·버킷, 내부 서비스, 운영 환경 이름)                                      |
| `autoMode.allow`            | 문장 배열      | 허용 예외 추가                                                                                            |
| `autoMode.soft_deny`        | 문장 배열      | 기본 차단 추가                                                                                            |
| `autoMode.hard_deny`        | 문장 배열      | 풀 수 없는 차단 추가                                                                                      |
| `autoMode.classifyAllShell` | `true`/`false` | `true`면 auto(와 분류기를 쓰는 plan)에서 Bash·PowerShell allow 규칙을 멈추고 모든 쉘 명령을 분류기로 보냄 |

- 배열에 `"$defaults"`를 넣으면 기본 규칙을 유지한 채 항목을 더합니다. 넣지 않으면 그 묶음의 기본 규칙을 대체합니다.
- 여러 층의 항목은 합쳐집니다. 개발자는 관리 설정의 항목을 더할 수는 있지만 지울 수는 없습니다.
- 규칙은 문장으로 씁니다. 분류기가 읽고 판단하므로 명령 패턴보다 "무엇을, 어디에, 왜"를 적는 편이 맞습니다.

| 명령                              | 용도                                                       |
|-----------------------------------|------------------------------------------------------------|
| `claude auto-mode defaults`       | 기본 규칙을 JSON으로 출력                                  |
| `claude auto-mode config`         | 지금 적용되는 규칙(사용자 설정이 있으면 그것, 없으면 기본) |
| `claude auto-mode critique`       | 직접 쓴 규칙을 AI가 검토                                   |
| `claude auto-mode reset`          | 사용자 설정에서 `autoMode`를 지워 기본값으로 되돌림        |
| `/permissions` → **Auto mode** 탭 | 세션 안에서 확인(v2.1.246 이상)                            |
| `/auto-mode-setup`                | `environment` 항목 초안 작성                               |

설정 예시는 [권한 설정 가이드의 auto 모드 설정](claude_code_permissions_guide.md#4-auto-모드-설정)에 있습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 7. 진입할 때 멈추는 allow 규칙

auto 모드에 들어가면 넓은 allow 규칙은 분류기를 건너뛰는 통로가 되므로 잠시 멈추고, auto에서 나오면 되돌립니다.

| 멈추는 규칙                                | 예                         |
|--------------------------------------------|----------------------------|
| 모든 쉘 허용                               | `Bash(*)`, `PowerShell(*)` |
| 인터프리터 와일드카드                      | `Bash(python*)`            |
| 실행 래퍼 + 와일드카드                     | `Bash(timeout *)`          |
| 와일드카드로 시작하는 규칙                 | `Bash(* --version)`        |
| 일부 경로 와일드카드                       | `Bash($HOME/bin/*)`        |
| 패키지 관리자 run 명령, Agent·Monitor 허용 | `Agent(...)` allow 규칙 등 |

`Bash(npm test)`처럼 좁은 규칙은 그대로 적용됩니다.

[⬆ 목차로 돌아가기](#목차)

---

## 8. 사용 조건과 끄기

| 항목      | 내용                                                                                                                                |
|-----------|-------------------------------------------------------------------------------------------------------------------------------------|
| 요금제    | 모든 요금제. Team·Enterprise는 기본으로 켜져 있고 관리자가 끌 수 있음                                                               |
| 모델      | Opus 4.6·Sonnet 4.6 이상, Haiku 5.5, Fable. Bedrock 등 클라우드 제공자는 Opus·Sonnet 4.6에 v2.1.328, Haiku 5.5에 v2.1.293 이상 필요 |
| 미지원    | Sonnet 4.5, Opus 4.5, Haiku 4.5, Claude 3 계열                                                                                      |
| 기본 모드 | 대화형 터미널·VS Code 세션은 auto로 시작(공식 문서에 v2.1.283 기준과 v2.1.228·v2.1.233 기준이 함께 있음)                            |
| 끄기      | 관리 설정에 `disableAutoMode: "disable"`(v2.1.293 이상). `Shift+Tab` 순환에서 빠지고 `--permission-mode auto`도 Manual로 시작       |

- 쓸 수 없는 조건이면 Manual(`default`)로 시작합니다.
- 공식 문서에는 같은 키가 최상위 `disableAutoMode`와 `permissions.disableAutoMode` 두 형태로 적혀 있습니다.
- 분류기 모델: `ANTHROPIC_DEFAULT_SONNET_MODEL`이 있으면 그 값을 쓰되 Sonnet 5.5·Opus 5.5이면 Sonnet 5를 씁니다. Opus 5·Sonnet 5.5·Opus 5.5는 `CLAUDE_CODE_AUTO_MODE_MODEL`로도 분류기에 쓸 수 없습니다. 실제 사용 모델은 `--debug-file`로 남긴 로그의 `classifier_request_started` 줄 `model=` 값으로 확인합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 9. 트러블슈팅

| 증상                                    | 확인할 것                                                                                |
|-----------------------------------------|------------------------------------------------------------------------------------------|
| 정상 작업이 자꾸 막힘                   | 이번 메시지에 그 동작을 구체적으로 적었는지, `CLAUDE.md`에 반대 경계가 있는지            |
| 회사 내부 도메인·버킷으로 보내기가 막힘 | `autoMode.environment`에 신뢰 도메인·버킷을 적음                                         |
| 갑자기 확인 창이 뜨기 시작함            | 3번 연속 또는 20번 차단으로 auto가 멈춤. 확인 창에 뜬 동작을 승인하면 auto가 다시 이어짐 |
| 저장소 설정의 `autoMode`가 효과 없음    | 프로젝트 파일에서는 읽지 않음. 사용자 설정이나 `--settings`로 옮김                       |
| 넓은 allow 규칙이 auto에서 안 먹음      | [7절](#7-진입할-때-멈추는-allow-규칙)의 규칙은 auto에서 멈춤. 좁은 규칙으로 바꿈         |
| auto 선택지가 보이지 않음               | 모델·요금제 조건, 관리 설정의 `disableAutoMode`, `/status`의 설정 출처                   |

[⬆ 목차로 돌아가기](#목차)

---

## 10. 확인 범위

| 항목                                                    | 확인 방법                                     |
|---------------------------------------------------------|-----------------------------------------------|
| 판단 순서, 기본 차단·허용 예, 사용 조건, 연속 차단 기준 | 공식 문서 permission-modes 원문               |
| `autoMode` 키, 읽는 층, 사용자 의도 규칙, CLI 하위 명령 | 공식 문서 auto-mode-config 원문               |
| 기본 규칙 묶음·개수·이름, Git Push Destination 원문     | 로컬 2.1.323 `claude auto-mode defaults` 실행 |
| `claude auto-mode` 하위 명령 목록                       | 로컬 2.1.323 `claude auto-mode --help` 실행   |
| 차단 이유 `[Destructive or Unwanted Actions]`           | 실제 세션에서 관찰                            |
| 차단 이유 이름과 규칙 이름의 대응                       | 미확인(공식 문서에 대응표 없음)               |
| 설정 변경 예시의 실제 동작                              | 미실행                                        |

[⬆ 목차로 돌아가기](#목차)

---

## 함께 보기

- [Claude Code 권한 개념](claude_code_permissions_concepts.md) — 권한 모드, 규칙, 보호 경로, sandbox, 관리 설정
- [Claude Code 권한 설정 가이드](claude_code_permissions_guide.md) — 상황별 설정 순서와 막혔을 때 원인 구분
- [Claude Code 설정 파일](claude_code_settings_guide.md) — 규칙 문법, deny·ask·allow 후보

---

## 참고 자료

- Claude Code Docs: [Choose a permission mode](https://code.claude.com/docs/en/permission-modes.md) — ★★★☆☆ (확인일 2026-12-21)
- Claude Code Docs: [Configure auto mode](https://code.claude.com/docs/en/auto-mode-config.md) — ★★★☆☆ (확인일 2026-12-14)
- Claude Code Docs: [Hooks reference](https://code.claude.com/docs/en/hooks.md) — ★★★☆☆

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
