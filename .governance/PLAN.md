# 32_system-engineering-resources 작업 계획

여러 단계로 나눠 하는 작업의 순서, 검증, 복구를 적습니다. 지금 상태와 다음 행동은 [TODO](TODO.md)에 있습니다. 이 저장소에서 지킬 경계는 [운영 기준 1절](GOVERNANCE.md#1-대상과-권한)에 있습니다.

## 목차

| 섹션                                                                                                             |
|------------------------------------------------------------------------------------------------------------------|
| [1. Repository 목적](#1-repository-목적) / [2. 30 통합 역할](#2-30-통합-역할) / [3. 관리 범위](#3-관리-범위)     |
| [4. 현재 상태](#4-현재-상태) / [5. 문서 운영 계획](#5-문서-운영-계획) / [6. 검증과 rollback](#6-검증과-rollback) |
| [7. 직접 요청 계획](#7-직접-요청-계획)                                                                           |

---

## 1. Repository 목적

저장소 소개와 영역 목록은 [루트 README](../README.md)에 있습니다. 문서마다 지킬 작성 기준은 5절에 있습니다.

## 2. 30 통합 역할

30·31·35와의 책임 경계는 [운영 기준 2절](GOVERNANCE.md#2-책임과-변경-보존)에 있습니다.

## 3. 관리 범위

대상과 제외 범위는 [운영 기준](GOVERNANCE.md) 1절·2절에, 문서 작업 순서는 5절에 있습니다.

## 4. 현재 상태

### 문서 repository

32는 system engineering 학습 자료 영역·하위 README·문서 inventory·Markdown 품질 검증 기준을 유지합니다. 완료 이력은 `CHANGELOG.md`에서 관리합니다.

### 30 consumer

완료된 30 consumer 전환·검증 이력은 `CHANGELOG.md`의 `[4.0.0]`에 기록합니다.

현재 승인된 consumer baseline은 다음과 같습니다. 2026-12-29에 [검사 workflow](../.github/workflows/update-date.yml)의 고정 값과 대조했습니다.

```text
repository: siasia86/30_sia-scripts
release:    v0.7.0
artifact:   sia_scripts_0.7.0.tar.gz
sha256:     53749376656bc4e638cece58b001fa83de29fd18dcdef17bcb110f9b73a01a2d
```

판을 바꾼 경과는 `CHANGELOG.md`의 "검사 도구 고정 판" 항목(0.6.0은 2026-11-17, 0.7.0은 2026-11-21)에 있습니다. 다음 고정 판 갱신도 31·32·35를 함께 바꾸는 일괄 결정을 따르며, 바꿀 때는 workflow의 판·checksum, [검증 기준](verification.md)의 판, 이 절을 같은 변경에서 고칩니다.

## 5. 문서 운영 계획

### 문서 작성·수정

- 새 문서는 적절한 영역과 파일명 규칙에 맞게 배치합니다.
- 각 문서는 학습·운영 목적과 대상 독자를 분명히 하고, 특정 도구 전환 기록이 저장소 전체 구조를 대표하지 않게 씁니다.
- 문서 첫 등장 기술 용어와 약어를 설명합니다.
- 명령어·설정·경로는 실제 실행 가능성을 확인합니다.
- 예시 credential은 표준 placeholder를 사용합니다.
- 내부 링크와 목차를 같은 변경에서 갱신합니다.
- 실행 결과와 검증 날짜를 필요한 범위로 기록합니다.
- 기술 문서는 한 문서에 한 기술을 다루고, 그 문서만으로 설치 → 기본 사용 → 검증을 따라 할 수 있게 씁니다. 다른 기술은 "함께 보기"로 연결합니다.
- 기존 문서의 내용을 다른 문서로 옮기면 원래 자리에는 안내만 남겨 본문을 중복하지 않습니다. 파일 경로를 바꿀 때는 [옮김 기록](MOVED.md)을 따릅니다.
- 본문은 특정 작업 PC나 시험 환경에 묶지 않고 범용으로 씁니다. 기준 판, 확인 날짜, 실행하지 못한 범위는 문서 머리말에 둡니다.
- 공식 자료 요약은 `_reference/<주제>_official_notes.md`에 `sources`·`last_checked` frontmatter와 함께 둡니다. 이미 있으면 새로 쓰지 않고 확인일만 갱신합니다.
- 상용·SaaS 도구는 계정·비용 없이 확인할 수 있는 공식 자료 범위에서 비교 문서로 씁니다.
- 예제는 컨테이너나 시험 디렉터리에서 실행해 확인하고, 호스트에 설치하지 않습니다.

### 문서 품질

- Markdown style·heading·link 검사를 통과합니다.
- README inventory를 갱신합니다.
- 문서 변경 시 gitleaks와 `git diff --check`를 실행합니다.
- 저장소 policy exception은 `.md-style-check.sia_scripts.toml`에 최소 범위로 기록합니다.
- 30 release 변경 시 consumer version·checksum을 함께 검토합니다.

### Consumer workflow

32 workflow는 다음 순서로 동작해야 합니다.

```text
30 private release download
          |
          v
SHA-256 checksum verification
          |
          v
manifest + embedded file hash verification
          |
          v
32 checker profile + sia-* wrapper
```

artifact 검증에 실패하면 문서 검사를 실행하지 않습니다. token·private key·password는 workflow YAML·commit·log에 기록하지 않습니다.

## 6. 검증과 rollback

### 검증 명령

검증된 30 release wrapper를 사용하는 환경에서는 다음 순서를 적용합니다.

```bash
R32="$HOME/32_system-engineering-resources"

sia-md-link-check "$R32"
sia-md-style-check \
  --config "$R32/.md-style-check.sia_scripts.toml" \
  "$R32"
sia-md-heading-check "$R32"
sia-readme-inventory-check "$R32/README.md"
gitleaks detect --source "$R32" --no-git --no-banner
git -C "$R32" diff --check
```

local 환경에 wrapper가 없으면 승인된 30 artifact를 먼저 설치합니다. 도구가 없는 상태를 통과로 처리하지 않습니다.

### Rollback

- 문서 내용 오류: 변경 commit을 revert합니다.
- checker profile 오류: 이전 승인 profile을 복구합니다.
- 30 release consumer 오류: 이전 승인 version·checksum으로 pin을 되돌립니다.
- root checker cleanup 오류: cleanup commit `fe4a9d6d48aba374645542cec812eda583487057`를 revert합니다.
- 실제 host 배포 오류: 30 installation guide의 이전 release rollback 절차를 따릅니다.

기존 release tag와 artifact를 force update하거나 삭제하지 않습니다.

30 release 연계의 후속 작업은 30 `.governance/PLAN.md`의 "32 system-engineering-resources 후속 작업" 절이 원본이고, 32 문서 작업은 [TODO](TODO.md)에서 관리합니다. 이 문서에 중복 기록하지 않습니다.

---

## 7. 직접 요청 계획

진행 중인 큰 계획은 없습니다. 끝난 계획(DO-07·DO-10·DO-11)의 문서·시험 범위는 [완료 기록](CHANGELOG.md)에 있고, 시험하지 못한 항목은 [TODO](TODO.md) 1절에 둡니다. 새 큰 계획이 생기면 이 절에 추가하고, 끝나면 완료 기록으로 옮깁니다. 계획을 적었다고 실행이 승인된 것은 아니며 실제 실행은 사용자의 요청과 승인 범위를 따릅니다.

---

## 참고 자료

- 30 installation guide: [30 `sia_scripts` installation guide](https://github.com/siasia86/30_sia-scripts/blob/main/docs/installation_guide.md) — ★★★☆☆
- 30 CI guide: [30 `sia_scripts` CI guide](https://github.com/siasia86/30_sia-scripts/blob/main/docs/ci_guide.md) — ★★★☆☆

---

**작성일**: 2026-08-27

**마지막 업데이트**: 2026-12-29

© 2026 siasia86. Licensed under CC BY 4.0.
