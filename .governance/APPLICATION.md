# 32_system-engineering-resources 관리 공간 적용 기록

## 1. 적용

P31-SKILL-ROUTES-20261004-01에서 사용자의 실제 저장소 적용 요청에 따라 .governance 진입·관리 문서를 추가했습니다. 중앙 출발점은 31의 59279f9이며 이번 개정 후보 파일의 적용 해시는 Git 제외 local/P31-SKILL-ROUTES-20261004-01/application.json에 보존했습니다. 기존 운영 기록은 유지하며 개인 skill·제품 소스·DB·runtime은 변경하지 않았습니다.

## 2. 검증과 복구

새 문서의 링크·헤딩·문체와 공개/비공개 ignore를 검사합니다. 기존 관리 문서의 bytes와 적용 전 HEAD·branch·index 및 다른 변경을 대조합니다. 새 세션 선택·행동이나 원격 CI를 문서 적용으로 대신하지 않습니다. 대상 commit/push는 수행하지 않습니다.

복구 시 Git 제외 local/P31-SKILL-ROUTES-20261004-01/before의 원문과 application.json을 현재 파일에 대조하여 이번 추가·병합만 되돌립니다. 이후 사용자 변경과 기존 작업 기록은 유지합니다.

## 3. 위치 전환 — 2026-10-27

MAIN-20261027-05에서 중앙 profile(31 `aaa48f2`)의 관리 문서 위치 기준에 맞춰 루트 `TODO.md`·`PLAN.md`·`CHANGELOG.md`를 `git mv`로 `.governance/`에 옮겼습니다. 이동 문서의 상대 링크 42개와 관리 문서·TODO2·`asd_ste100_codex_communication.md`의 링크를 새 위치로 고치고, GOVERNANCE·INDEX·README의 위치 문구를 중앙 profile 문장으로 바꿨습니다. 루트에는 같은 이름의 연결 안내 문서를 별도 commit으로 두었습니다. `TODO2.md`는 루트에 유지합니다.

AGENTS·INDEX·GOVERNANCE의 나머지 구성과 설정 4개, Codex 안내는 병합하지 않았으며 [ISSUE](ISSUE.md)의 ISS-05로 관리합니다. 31의 적용 이력은 변경하지 않았습니다. 복구는 이번 두 commit을 역순으로 `git revert`합니다.

## 4. 공통 계층 병합 — 2026-10-27

MAIN-20261027-06에서 중앙 profile(31 `origin/main` `e6ada74` 기준, 32 profile 마지막 변경 `aaa48f2`)의 common 계층을 병합했습니다. AGENTS·GOVERNANCE·INDEX는 중앙 원문으로 바꾸고, `.governance/README.md`는 중앙 첫 문단만 추가하고 현장 사실 문장을 유지했습니다.

설정 4개는 중앙 공통 구간에 현장 구간을 합쳤습니다. 검사 TOML 2개는 `exclude_dirs`를 합치고 파일별 예외 6개를 보존했으며, `.gitignore`는 31 COMMON 구간 뒤 CONSUMER LOCAL 구간에 현장 패턴을 옮겼습니다. `.gitleaks.toml`은 중앙 허용 목록에 현장 허용 목록·경로와 탐지 규칙 3개를 보존해 이전과 같은 탐지 결과를 확인했습니다. Codex 계층(`.codex/repository-guidance.md`)은 적용하지 않았으며 ISS-06으로 관리합니다. 복구는 이번 commit을 `git revert`합니다.

계층 선택 확정(2026-11-01, POLICY-31 CX2CL-20261027-03 수용 판정 31 `8558b03`): 2026-10-27 CL2CX-20261027-04 판정으로 적용 계층을 common 단독으로 유지합니다. Codex 계층은 이번 적용에서 선택하지 않았으므로 .codex/repository-guidance.md를 배치하거나 필수로 요구하지 않습니다. Codex 작업은 실제 적용 AGENTS와 제공된 개인 지침·skill을 따릅니다. 향후 저장소 고유의 Codex 조건이 필요하면 해당 작업에서 common+codex를 명시적으로 선택하고 중앙 원본을 수동 병합합니다.

## 5. 기준 틀 병합 — 2026-11-14

중앙 profile 31 `633dd64`(Codex 판정 CX2CL-20261114-02 수용, 31 `aa0d6a8`)의 32 변경분을 수동 병합했습니다. INDEX 1절에 관리 공간 tree와 배치 안내 연결을 더하고 4절의 결과물 문장을 배치 기준으로 바꿨습니다. tree는 현장 실제 경로에 맞춰 Codex 계층 파일을 빼고 적용 기록·삭제 기록·트랙·이전 위치 연결 안내를 더했습니다. PLAN 11행 문장 교체는 현장 PLAN이 저장소 고유 계획이라 바꿀 문장이 없어 병합하지 않았습니다.

## 6. 문장 정정과 옮김 기록 기준 병합 — 2026-11-14·15

중앙 profile 31 `ffd7052`에 맞춰 GOVERNANCE 3절에서 같은 뜻으로 두 번 적힌 비공개 원문 보존 문장 가운데 하나를 지웠습니다(`439be13`). 이어 31 `bc68358`의 3행 공통 기준 문장(첫 이동 때 [옮김 기록](MOVED.md)을 만들고 옛 자리 안내는 외부 참조가 있을 때 둠)을 AGENTS·GOVERNANCE·INDEX·`.governance/README.md`에 병합했습니다(`82acda0`). HANDOFF와 루트 README에는 대응 문장이 없어 바꾸지 않았습니다. 복구는 각 commit을 `git revert`합니다.

## 7. 운영 기준 제목과 적용 문구 정정 — 2026-11-16

중앙 profile 31 `a08c206`(Codex 판정 CX2CL-20261116-02, 31 `808c78e`)에 맞춰 [GOVERNANCE](GOVERNANCE.md)의 제목에서 도구 이름을 빼고, 6절 끝에서 이 문서를 "중앙 profile 후보"로 부르던 문장을 현장 적용 범위는 적용 기록에서, 새 세션의 읽기·스킬 선택·실행 결과는 실제 관찰로 확인한다는 문장으로 바꿨습니다. 3절의 저장 파일 분류 기준 판 표기는 profile과 같이 그대로 두었습니다. 복구는 이 commit을 `git revert`합니다.

## 8. 수정과 마무리 기준 병합 — 2026-12-21

중앙 profile 31 `02eebdf`의 AGENTS 「수정과 마무리」 절을 같은 글로 병합했습니다(`a658c17`). [인계](HANDOFF.md)의 세션 역할·직접 요청 문장과 [TODO](TODO.md)의 「2. 진행 중인 수정」 절을 함께 맞췄습니다. `.codex/config.toml` 확인 결과는 TODO 1절에서 대기합니다. 복구는 이 commit의 `git revert`입니다.

## 9. 검사 설정 공통 허용식 교체 — 2026-12-22

중앙 profile 31 `592524c`의 `.gitleaks.toml` 공통 `regexes` 12개를 병합하고 현장 구간의 허용 목록과 규칙은 유지했습니다(`d4e94b2`). gitleaks 8.30.1 이력 탐지는 교체 전과 같은 12건, 현재 파일은 0건입니다. 복구는 이 commit의 `git revert`입니다.

## 10. 관리 문서 양식 병합 — 2026-12-29

중앙 profile 31 `df2ea87`의 common 계층에서 바뀐 문장을 GOVERNANCE·INDEX·`.governance/README.md`·PLAN·ISSUE·TODO·HANDOFF·CHANGELOG·verification에 손으로 옮겼습니다. 남긴 차이: 현장의 절 번호와 저장소 고유 내용(PLAN·HANDOFF·TODO의 구성, verification의 검사 명령·예외 표, CHANGELOG의 `[Unreleased]` 방식)을 유지하고, GOVERNANCE 7절의 검사 예외 자리는 현장 verification 2절로 적었습니다. 복구는 이 변경 commit의 `git revert`입니다.

같은 날 사용자 확인을 받아 claude 계층을 더했습니다. `CLAUDE.md`를 중앙 원문으로 두고 AGENTS 2절의 `common+claude` 문단과 「수정과 마무리」 4항 끝 문장을 병합했습니다. 적용 계층은 4절의 common 단독에서 common·claude로 바뀌며 Codex 계층은 그대로 선택하지 않습니다. 새 세션이 `CLAUDE.md`를 읽는지는 확인하지 않았습니다. 복구는 이 추가 commit의 `git revert`입니다.

## 11. 설정 파일 보존 문장 병합 — 2026-12-31

중앙 profile 31 `9ed757b`의 AGENTS 「수정과 마무리」 끝 문단을 사용자 확인 뒤 병합했습니다. `.codex/config.toml`의 유지 문장은 Codex 전용 파일 보존 문장으로 바뀌었고 설정 파일은 고치지 않았습니다. [TODO](TODO.md) 1절의 해당 줄은 시험 방법·검토 창구·인계 경로와 남은 확인을 담아 유지합니다. 복구는 이 commit의 `git revert`입니다.

---

**작성일**: 2026-10-04

**마지막 업데이트**: 2026-12-31

© 2026 siasia86. Licensed under CC BY 4.0.
