# Git 실무 가이드
<!-- reference: _reference/git_official_notes.md -->

Git 저장소의 설정, 일상 작업, 브랜치·병합, 되돌리기·복구, 원격 협업, 문제 해결에서 자주 쓰는 절차와 명령을 한 문서에 정리합니다. 객체 모델, 참조, 브랜치 전략 같은 개념은 [Git 개념](../../01_fundamentals/cs/git_concepts.md)에서 다루고, 이 문서는 실제 작업 순서와 명령에 집중합니다. 마지막 절의 [명령 참조 표](#15-명령-참조-표)에서 작업별 명령과 해당 절을 빠르게 찾을 수 있습니다.

신규 작업에서는 브랜치 변경에 `git switch`, 파일 복원에 `git restore`를 사용합니다. 두 명령은 Git 2.23부터 제공되며, 그보다 오래된 Git이나 기존 문서와의 호환이 필요할 때 `git checkout`을 사용합니다.

## 목차

| 단계      | 섹션                                                                                                                                                                    |
|-----------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 기본 설정 | [1. 기본 개념](#1-기본-개념) / [2. 설치와 기본 설정](#2-설치와-기본-설정) / [3. 저장소 생성과 복제](#3-저장소-생성과-복제)                                              |
| 일상 작업 | [4. 스테이징과 커밋](#4-스테이징과-커밋) / [5. diff — 변경 내용 확인](#5-diff--변경-내용-확인) / [6. log — 히스토리 조회](#6-log--히스토리-조회) / [7. stash](#7-stash) |
| 브랜치    | [8. 브랜치 관리](#8-브랜치-관리) / [9. merge와 rebase](#9-merge와-rebase)                                                                                               |
| 복구      | [10. 되돌리기와 복구](#10-되돌리기와-복구)                                                                                                                              |
| 원격      | [11. 원격 저장소 관리](#11-원격-저장소-관리) / [12. 원격 동기화와 push](#12-원격-동기화와-push) / [13. 저장소 이전 절차](#13-저장소-이전-절차)                          |
| 참조      | [14. 문제 해결](#14-문제-해결) / [15. 명령 참조 표](#15-명령-참조-표)                                                                                                   |

---

## 1. 기본 개념

작업 영역과 객체 모델의 자세한 설명은 [Git 개념](../../01_fundamentals/cs/git_concepts.md)을 참고합니다. 여기서는 명령이 어느 영역 사이에서 동작하는지만 요약합니다.

### 작업 영역 구조

```text
Working Directory    Staging Area (Index)    Local Repo         Remote Repo
      │                      │                   │                   │
      │── git add ──────────>│                   │                   │
      │                      │── git commit ────>│                   │
      │                      │                   │── git push ──────>│
      │<─────────────────── git switch/restore ──┤                   │
      │<──────────────────────────────────────────── git pull ───────┤
      │                      │                   │<── git fetch ─────┤
```

### 파일 상태 전이

```text
Untracked --> Staged --> Committed --> Modified
    │            ^           │              │
    │            │           v              │
    │         git add    git commit      git add
    │                                       │
    └──────────── git rm --cached <─────────┘
```

[⬆ 목차로 돌아가기](#목차)

---

## 2. 설치와 기본 설정

### 설치와 버전 확인

```bash
git --version                       # git version 2.x
sudo apt-get install -y git         # Ubuntu / Debian
sudo dnf install -y git             # RHEL 계열
```

배포판 패키지는 공식 최신 버전(2026-12-14 확인 기준 2.56.1, 2026-10-26 출시)보다 낮을 수 있습니다. 새 기능이 꼭 필요할 때만 배포판의 백포트 저장소나 공식 소스를 검토합니다.

### 설정 확인과 적용 범위

```bash
# 적용 중인 전체 설정 목록: system·global·local 설정을 합쳐 출력
git config --list

# 현재 저장소(local) 설정만 확인
git config --local --list

# 설정 범위와 설정 파일 위치 포함
git config --list --show-origin --show-scope

# 사용자 정보 확인
git config user.name
git config user.email
```

설정 파일은 `--system`, `--global`, `--local` 순서로 읽히며, 나중에 읽힌 더 좁은 범위의 값이 우선합니다.

```bash
# 모든 저장소에 적용
git config --global user.name "user_name"
git config --global user.email "user@example.com"

# 현재 저장소에만 적용
git config --local user.name "user_name"
git config --local user.email "user@example.com"
```

### global 설정 권장값

새 환경 세팅 시 한 번만 적용하면 됩니다.

```bash
# merge commit 방지 (ff-only)
git config --global merge.ff only

# pull 시 rebase 사용 (선형 히스토리)
git config --global pull.rebase true

# 한글 파일명 깨짐 방지 (git status에서 8진수 대신 한글 출력)
git config --global core.quotePath false

# 기본 브랜치명 설정
git config --global init.defaultBranch main

# 현재 전역 설정 전체 확인
git config --global --list
```

| 설정                 | 기본값   | 권장값  | 효과                                       |
|----------------------|----------|---------|--------------------------------------------|
| `merge.ff`           | `true`   | `only`  | merge commit 생성 방지, 메시지 편집기 차단 |
| `pull.rebase`        | `false`  | `true`  | pull 시 선형 히스토리 유지                 |
| `core.quotePath`     | `true`   | `false` | 한글 파일명을 8진수 대신 그대로 출력       |
| `init.defaultBranch` | `master` | `main`  | 신규 저장소 기본 브랜치명                  |

`init.defaultBranch`를 설정하지 않으면 Git 2.x의 `git init`은 `master`로 시작하고 이름이 바뀔 수 있다는 안내(hint)를 출력합니다. Git 프로젝트의 BreakingChanges 문서는 Git 3.0부터 새 저장소의 기본 브랜치명을 `main`으로 바꿀 예정이라고 밝히고 있습니다(2026-12-21 기준 최신 릴리스는 2.56.1). 버전에 따른 차이를 없애려면 위처럼 명시적으로 설정합니다.

`merge.ff`와 `pull.rebase`의 동작은 [9. merge와 rebase](#9-merge와-rebase)에서 설명합니다.

### alias 설정

```bash
git config --global alias.st "status -s"
git config --global alias.lg "log --oneline --graph --all"
git config --global alias.df "diff --staged"
git config --global alias.undo "reset --soft HEAD~1"
```

### Credential 저장

```bash
# 현재 저장소에만 store helper 사용 설정
git config credential.helper store

# 모든 저장소에 store helper 사용 설정
git config --global credential.helper store
```

helper 설정 범위와 관계없이 `store` 방식은 Credential을 기본적으로 `~/.git-credentials` 한 파일에 평문으로 저장합니다. 서버 운영 환경에서는 패스워드 저장보다 SSH 키, 운영체제 Credential Manager 또는 보안 Credential Helper 사용을 우선합니다.

```bash
# HTTPS 대신 SSH 원격 URL 사용
git remote set-url origin git@github.com:owner/repository.git
```

[⬆ 목차로 돌아가기](#목차)

---

## 3. 저장소 생성과 복제

```bash
# 현재 디렉터리에 저장소 생성
git init

# 원격 저장소 복제
git clone git@github.com:owner/repository.git

# 지정한 디렉터리로 복제
git clone git@github.com:owner/repository.git repository
```

복제한 저장소의 원격 이름과 URL 관리는 [11. 원격 저장소 관리](#11-원격-저장소-관리)를 참고합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 4. 스테이징과 커밋

### 상태 확인

```bash
git status          # 전체 상태
git status -s       # 간략 표시 (--short)
```

```text
M  file1.txt    # Staged (수정)
 M file2.txt    # Modified (미스테이징)
?? file3.txt    # Untracked
A  file4.txt    # Staged (신규)
```

### 스테이징

```bash
# 특정 파일 스테이징
git add file.txt

# 현재 디렉터리 이하 전체
git add .

# 변경·삭제·신규 파일 전체 (저장소 전체)
git add -A

# 이미 추적 중인 파일의 변경만 (Untracked 제외)
git add -u

# 대화형 스테이징 (헝크 단위 선택)
git add -p
```

스테이징을 취소할 때는 다음 명령을 사용합니다. 파일의 작업 내용은 유지됩니다.

```bash
# 권장 방식
git restore --staged file.txt

# 구형 방식
git reset HEAD file.txt
```

### 커밋

```bash
# 기본 커밋
git commit -m "feat: add user login"

# 추적 중인 파일 스테이징 + 커밋 (Untracked 제외)
git commit -am "fix: correct typo"

# 마지막 커밋 수정 (미푸시 상태에서만)
git commit --amend --no-edit          # 메시지 유지, 내용만 수정
git commit --amend -m "new message"   # 메시지 변경

# 빈 커밋 (CI 트리거 등)
git commit --allow-empty -m "chore: trigger CI"
```

### 커밋 전 체크리스트

```bash
# 1. 변경 파일 확인
git status -s

# 2. 내용 검토
git diff --staged

# 3. 로컬 vs 원격 차이 확인
git fetch origin && git diff main origin/main --stat

# 4. 커밋
git commit -m "feat: ..."
```

[⬆ 목차로 돌아가기](#목차)

---

## 5. diff — 변경 내용 확인

### 비교 대상별 명령어

| 명령어                         | 비교 대상                    | 용도                             |
|--------------------------------|------------------------------|----------------------------------|
| `git diff`                     | Working Dir vs Staging       | `git add` 전 변경사항            |
| `git diff --staged`            | Staging vs 마지막 Commit     | 커밋 예정 내용 검토              |
| `git diff HEAD`                | Working Dir vs 마지막 Commit | 스테이징 여부 무관 전체 변경사항 |
| `git diff <commit1> <commit2>` | 두 커밋                      | 특정 커밋 간 비교                |
| `git diff main origin/main`    | 로컬 브랜치 vs 원격 브랜치   | fetch 후 원격과의 차이           |
| `git diff origin/main`         | Working Dir vs 원격 브랜치   | 원격 브랜치 tip과의 내용 차이    |
| `git diff feature/login main`  | 두 브랜치                    | 브랜치 간 비교                   |
| `git diff HEAD -- file.txt`    | 특정 파일                    | 파일 하나만 비교                 |

### 로컬 vs Remote 차이 확인 (커밋 전)

```bash
# 1. 원격 최신 정보 가져오기 (merge 없이)
git fetch origin

# 2. 로컬과 원격 브랜치 diff
git diff main origin/main

# 3. 파일 목록만 확인
git diff --name-only main origin/main

# 4. 통계 요약
git diff --stat main origin/main
```

```text
 src/app.py   | 12 ++++++------
 src/utils.py |  3 ++-
 2 files changed, 9 insertions(+), 6 deletions(-)
```

### 유용한 옵션

```bash
# 공백 변경 무시
git diff -w

# 단어 단위 diff
git diff --word-diff

# 변경된 파일 목록과 상태만
git diff --name-status HEAD~3 HEAD
```

```text
M       src/app.py
A       src/new_feature.py
D       src/old_module.py
```

```bash
# -C 옵션: 해당 경로에서 git 명령 실행 (cd 없이)
git -C /path/to/repo diff origin/main

# 위 명령과 동일
cd /path/to/repo && git diff origin/main
```

[⬆ 목차로 돌아가기](#목차)

---

## 6. log — 히스토리 조회

### 기본 조회

```bash
# 기본 로그
git log

# 한 줄 요약
git log --oneline

# 그래프 + 브랜치 시각화
git log --oneline --graph --all

# 최근 N개
git log -5

# 특정 파일 히스토리
git log --oneline -- src/app.py

# 특정 기간
git log --since="2026-01-01" --until="2026-04-30"

# 특정 작성자
git log --author="alice"

# 커밋 메시지 검색
git log --grep="fix"
```

### 포맷 커스터마이징

```bash
git log --pretty=format:"%h %ad %s [%an]" --date=short
```

```text
a1b2c3d 2026-04-30 feat: add user login [alice]
d4e5f6a 2026-04-29 fix: correct null check [alice]
```

### 로컬에만 있는 커밋 확인

```bash
# origin/main에 없고 로컬 main에만 있는 커밋
git log origin/main..main --oneline

# 반대: 원격에만 있고 로컬에 없는 커밋
git log main..origin/main --oneline
```

[⬆ 목차로 돌아가기](#목차)

---

## 7. stash

작업 중인 변경사항을 임시 저장하고 Working Directory를 깨끗하게 만듭니다.

```bash
# 저장 (Staged + Modified)
git stash

# 메시지 포함
git stash push -m "WIP: login feature"

# Untracked 파일도 포함
git stash push -u

# 목록 확인
git stash list
```

```text
stash@{0}: On main: WIP: login feature
stash@{1}: On main: hotfix 전 임시 저장
```

```bash
# 적용 (stash 유지)
git stash apply stash@{0}

# 적용 + 삭제
git stash pop

# 특정 stash 삭제
git stash drop stash@{1}

# 전체 삭제
git stash clear

# stash 내용 확인
git stash show -p stash@{0}
```

[⬆ 목차로 돌아가기](#목차)

---

## 8. 브랜치 관리

### 브랜치 확인과 이동

```bash
# 로컬 브랜치 목록
git branch

# 원격 추적 브랜치 목록
git branch -r

# 로컬·원격 브랜치 전체 목록
git branch -a

# 브랜치 이동
git switch branch_name

# 신규 브랜치 생성 후 이동
git switch -c feature/login

# 원격 브랜치를 추적하는 로컬 브랜치 생성 (로컬 이름은 branch_name)
git switch --track origin/branch_name

# 특정 커밋으로 이동: detached HEAD 상태
git switch --detach <commit_id>
```

`git checkout`은 브랜치 이동, 커밋 이동, 파일 복원 기능을 함께 제공하는 기존 명령입니다. 신규 작업에서는 기능이 분리된 `git switch`와 `git restore` 사용을 권장합니다.

```bash
# 기존 문법
git checkout branch_name
git checkout -b feature/login
git checkout -t origin/branch_name
git checkout <commit_id>
```

### 브랜치 이름 변경·삭제

```bash
# 현재 브랜치 이름 변경
git branch -m new_branch_name

# 지정한 브랜치 이름 변경
git branch -m old_branch_name new_branch_name

# 병합 완료 브랜치 삭제
git branch -d branch_name

# 병합 여부와 관계없이 강제 삭제
git branch -D branch_name

# 이미 main에 merge된 브랜치 일괄 삭제
git branch --merged main | grep -v "main\|master\|\*" | xargs git branch -d
```

`-D`는 미병합 커밋을 참조하는 로컬 브랜치를 삭제할 수 있으므로, 삭제 전에 `git log branch_name`으로 이력을 확인합니다. 원격 브랜치 삭제는 [12. 원격 동기화와 push](#12-원격-동기화와-push)를 참고합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 9. merge와 rebase

### merge

```bash
# 현재 브랜치에 대상 브랜치 병합
git switch main
git merge feature/login

# 병합 중 충돌 해결을 포기하고 취소
git merge --abort

# 공통 조상이 없는 두 history를 의도적으로 병합
git merge main --allow-unrelated-histories
```

`refusing to merge unrelated histories` 오류는 두 브랜치에 공통 조상 커밋이 없다는 뜻입니다. 새 저장소의 `README.md` 초기 커밋과 기존 저장소의 전체 history를 합치는 경우처럼 의도가 명확할 때만 `--allow-unrelated-histories`를 사용합니다.

### rebase

```bash
# 로컬 feature 브랜치를 main 위로 재배치
git switch feature/login
git rebase main

# 충돌 해결 후 계속
git rebase --continue

# rebase 취소
git rebase --abort

# 대화형 rebase (커밋 squash, 순서 변경)
git rebase -i HEAD~3
```

### 히스토리 비교

```text
-- merge --
main:    A---B---C---M
                    /
feature:     D---E

-- rebase --
main:    A---B---C
feature:             D'---E'
```

| 구분        | merge                         | rebase                         |
|-------------|-------------------------------|--------------------------------|
| 히스토리    | 분기 구조 유지 (merge commit) | 선형 히스토리                  |
| 충돌 해결   | 1회                           | 커밋마다 발생 가능             |
| 협업 안전성 | 높음 (원본 커밋 유지)         | 낮음 (공유 브랜치에 사용 금지) |
| 권장 상황   | 팀 공유 브랜치, PR merge      | 로컬 정리, feature → main 전   |

### fast-forward merge

분기 없이 한 줄로 이어지는 경우 merge commit 없이 포인터만 이동합니다.

```text
# fast-forward 가능 (직선 관계)
main:   A---B
             \
feature:      C---D

git merge feature  ->  main이 D로 이동 (merge commit 없음, 편집기 안 열림)
main:   A---B---C---D

# fast-forward 불가 (분기 발생)
main:   A---B---E
             \
feature:      C---D

git merge feature  ->  merge commit M 생성 (메시지 편집기 열림)
main:   A---B---E---M
             \   /
              C---D
```

| 설정                   | 동작                                         |
|------------------------|----------------------------------------------|
| `merge.ff true` (기본) | ff 가능하면 ff, 불가능하면 merge commit 생성 |
| `merge.ff only`        | ff 가능한 경우만 허용, 불가능하면 오류       |
| `merge.ff false`       | 항상 merge commit 생성 (ff 강제 비활성)      |

```bash
# ff-only 설정: merge commit 생성 자체를 방지 (편집기 열리는 상황 차단)
git config --global merge.ff only

# pull 시 merge 대신 rebase 사용: 선형 히스토리 유지
git config --global pull.rebase true

# 적용 확인
git config --global --list | grep -E "merge|pull"
```

> `pull.rebase true` 설정 시 `git pull`은 내부적으로 `git fetch` + `git rebase`로 동작합니다.
> 로컬 커밋이 원격 커밋 위에 재배치되므로 히스토리가 선형으로 유지됩니다.

🟡 `merge.ff only` 설정 후 분기된 브랜치를 merge하면 오류가 발생합니다. 이 경우 rebase하거나, merge commit이 필요하면 `git pull --no-rebase --no-ff` 또는 `git merge --no-ff`를 씁니다. `pull.rebase true`에서 `git pull --no-ff`만 주면 rebase합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 10. 되돌리기와 복구

### 커밋 되돌리기

```bash
# 마지막 커밋 취소: 변경사항은 Staging Area에 유지
git reset --soft HEAD~1

# 마지막 커밋 취소: 변경사항은 작업 트리에 유지 (기본 --mixed)
git reset HEAD~1

# 마지막 커밋과 추적 파일 변경사항 삭제 (주의)
git reset --hard HEAD~1

# 이미 push한 커밋을 새 커밋으로 되돌림
git revert HEAD
git revert <commit-hash>
```

| 모드             | HEAD·브랜치 | Staging Area   | 작업 트리                              |
|------------------|-------------|----------------|----------------------------------------|
| `--soft`         | 이동        | 유지           | 유지                                   |
| `--mixed` (기본) | 이동        | 대상 커밋 상태 | 유지                                   |
| `--hard`         | 이동        | 대상 커밋 상태 | 대상 커밋 상태 (추적 파일 덮어씀·삭제) |

공유 브랜치나 이미 원격에 push한 커밋은 `reset`보다 `git revert`를 우선합니다. `reset --hard`는 추적 파일을 대상 커밋 상태로 덮어쓰고 대상 커밋에 없는 추적 파일을 삭제하며, 경로가 겹치는 Untracked 파일도 덮어쓸 수 있습니다.

### `reset --hard` 후 복구 범위

```bash
# HEAD 이동 이력 확인
git reflog

# reset 직전 커밋으로 되돌림 (reset은 이전 HEAD를 ORIG_HEAD에 기록)
git reset --hard ORIG_HEAD

# 위 명령 대신 쓰는 방법 (둘 다 실행하면 복구가 취소됨): reflog에서 찾은 위치로 되돌림
# git reset --hard HEAD@{1}

# 삭제·reset 전 커밋 확인
git log --oneline --all
```

- ✅ 커밋된 내용: `reset --hard`로 브랜치에서 떨어진 커밋은 `ORIG_HEAD`나 `git reflog`의 이전 HEAD로 복구할 수 있습니다.
- ❌ 커밋하지 않은 작업 트리 변경: reflog는 참조(브랜치·HEAD)의 이동만 기록하므로 덮어쓴 작업 내용은 reflog로 복구할 수 없습니다.
- 🟡 reflog는 로컬 저장소에만 있으며 clone·fetch·push로 전달되지 않습니다. 기본값으로 현재 브랜치에서 도달할 수 없는 항목은 30일(`gc.reflogExpireUnreachable`), 그 밖의 항목은 90일(`gc.reflogExpire`)이 지나면 정리 대상이 됩니다.

### 파일 복원

```bash
# 작업 트리 파일을 Staging Area 상태로 복원: add하지 않은 변경 폐기
git restore file_name

# 작업 트리와 Staging Area를 모두 마지막 커밋 상태로 복원
git restore --source=HEAD --staged --worktree file_name

# 특정 커밋의 파일로 작업 트리만 복원
git restore --source <commit_id> file_name

# Staging만 취소하고 작업 파일은 유지
git restore --staged file_name

# 기존 문법: 특정 커밋의 파일로 Staging Area와 작업 트리를 함께 복원
git checkout <commit-hash> -- src/app.py
```

`git restore file_name`은 `--source`를 지정하지 않으면 마지막 커밋이 아니라 Staging Area를 기준으로 복원합니다. `--staged`만 지정하면 `HEAD`를 기준으로 Staging Area를 복원합니다. 이미 `git add`한 변경은 남아 있으므로, 마지막 커밋 상태로 되돌리려면 `--source=HEAD --staged --worktree`를 함께 지정합니다. 복원으로 버린 작업 트리 변경은 Git에 기록되지 않아 되돌릴 수 없습니다.

### Untracked 파일 정리

```bash
# 삭제 대상 미리 확인
git clean -n
git clean -fdn

# Untracked 파일 삭제
git clean -f

# Untracked 파일과 디렉터리 삭제
git clean -fd

# Ignored 파일까지 삭제: git clean -ndx로 대상을 확인한 뒤 실행
# git clean -fdx
```

`git clean`으로 삭제한 파일은 일반적인 Git history나 reflog로 복구되지 않습니다. 먼저 `-n` 또는 `-fdn`으로 삭제 목록을 확인합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 11. 원격 저장소 관리

```bash
# 원격 저장소 목록과 URL 확인
git remote -v

# origin URL 확인
git remote get-url origin

# 원격 저장소 추가
git remote add upstream git@github.com:owner/repository.git

# 원격 URL 변경
git remote set-url origin git@github.com:owner/new-repository.git

# 원격 저장소 이름 변경
git remote rename origin github

# 원격 저장소 설정 삭제
git remote remove upstream

# 원격 저장소와 원격 브랜치 상세 정보
git remote show origin
```

`origin`은 Git이 복제 시 자동으로 지정하는 원격 저장소 별칭입니다. GitHub를 의미하는 고정된 이름이 아니며, `upstream`, `backup`, `gitlab` 등으로 추가할 수 있습니다.

```bash
# 원본 프로젝트의 변경사항을 가져오는 원격 추가
git remote add upstream git@github.com:original-owner/repository.git

# 원본 프로젝트의 원격 참조 갱신
git fetch upstream
```

[⬆ 목차로 돌아가기](#목차)

---

## 12. 원격 동기화와 push

### fetch vs pull 비교

| 구분        | `git fetch`                          | `git pull`                  |
|-------------|--------------------------------------|-----------------------------|
| 동작        | 원격 참조만 갱신 (merge 없음)        | fetch + merge (또는 rebase) |
| Working Dir | 변경 없음                            | 변경됨                      |
| 안전성      | 높음 (검토 후 merge 가능)            | 낮음 (즉시 반영)            |
| 권장 상황   | 변경 내용 확인 후 신중하게 반영할 때 | 단순 동기화, 충돌 없을 때   |

변경 내용을 확인해야 하는 운영 저장소에서는 `fetch` 후 검토하는 방식을 우선합니다.

### fetch 활용 패턴

```bash
# 원격 참조만 갱신: 작업 트리와 현재 브랜치는 변경하지 않음
git fetch origin

# 원격 브랜치 목록 확인
git branch -r

# 원격과 차이 확인 후 merge 결정
git diff main origin/main
git log main..origin/main --oneline

# 확인 후 merge
git merge origin/main

# 또는 rebase로 깔끔하게 반영
git rebase origin/main
```

### pull 옵션

```bash
# merge 방식 (merge.ff only면 분기된 상태에서 거부, 9절)
git pull --no-rebase origin main

# rebase 방식 (히스토리 선형 유지)
git pull --rebase origin main

# fast-forward만 허용 (merge commit 생성 안 함)
git pull --ff-only origin main
```

### push

```bash
# 지정한 로컬 브랜치를 같은 이름의 원격 브랜치로 push
git push origin branch_name

# 현재 브랜치를 같은 이름의 원격 브랜치로 push
git push origin HEAD

# 최초 push와 추적 관계 설정
git push -u origin branch_name

# 모든 로컬 브랜치 push
git push origin --all

# 모든 태그 push
git push origin --tags
```

### 원격 추적 관계 설정

`-u` 또는 `--set-upstream`을 사용하면 이후 `git push`, `git pull`에서 원격과 브랜치를 생략할 수 있습니다.

```bash
# 일반적으로는 push와 동시에 설정
git push -u origin feature/login
git push
git pull

# 이미 있는 브랜치의 upstream 설정
git branch --set-upstream-to=origin/branch_name branch_name
```

### 원격 브랜치 삭제와 정리

```bash
# 원격 브랜치 삭제
git push origin --delete branch_name

# 예시 (gh-pages 브랜치를 지우는 명령)
# git push origin --delete gh-pages
```

`--delete`의 하이픈은 ASCII 하이픈 2개여야 합니다. 유니코드 긴 대시(`—`)나 `-- delete`처럼 옵션을 분리한 표기는 사용할 수 없습니다.

로컬 브랜치 삭제와 원격 브랜치 삭제는 별도 작업입니다.

```bash
git branch -d branch_name
git push origin --delete branch_name
```

```bash
# 원격에서 삭제된 브랜치를 로컬 추적 목록에서 제거
git fetch --prune
git fetch -p

# 원격 브랜치 목록 확인
git branch -r
```

[⬆ 목차로 돌아가기](#목차)

---

## 13. 저장소 이전 절차

### 기존 작업 디렉터리를 새 경로로 복사

`cp -a`는 작업 파일뿐 아니라 `.git` 디렉터리와 `.git/config`도 복사합니다. 따라서 Git history와 현재 remote 설정을 함께 보존합니다.

```bash
cp -a /path/to/source/. /path/to/destination/
```

복사 후 대상 저장소의 remote를 새 저장소로 변경합니다.

```bash
git -C /path/to/destination remote -v
git -C /path/to/destination remote set-url origin git@github.com:owner/new-repository.git
git -C /path/to/destination remote set-url --push origin git@github.com:owner/new-repository.git
```

### 전체 브랜치와 태그 이전

새 원격 저장소가 비어 있는지 확인한 뒤 실행합니다.

```bash
git -C /path/to/destination push --all origin
git -C /path/to/destination push --tags origin
```

`--all`과 `--tags`는 브랜치와 태그가 가리키는 커밋 history를 함께 전송합니다. 새 원격 저장소에 초기 `README.md` 커밋이 있으면 fast-forward가 거부될 수 있으므로, 바로 `--force`를 사용하지 말고 두 history를 병합할지 먼저 결정합니다.

🟡 `--all`은 로컬 브랜치(`refs/heads/*`)만 보냅니다. `git branch -r`에만 보이는 브랜치는 `git branch --track <branch> origin/<branch>`로 로컬 브랜치를 만들어야 옮겨집니다(원격의 최신 상태가 필요하면 URL을 바꾸기 전 원본에서 `git fetch`).

### 복사·이전 검증

```bash
# 현재 HEAD 비교
git -C /path/to/source rev-parse HEAD
git -C /path/to/destination rev-parse HEAD

# 대상 remote 확인
git -C /path/to/destination remote -v

# 브랜치·태그 확인
git -C /path/to/destination branch -a
git -C /path/to/destination tag
```

🟡 `git push --mirror`는 원격의 참조를 로컬과 완전히 맞추며 원격 브랜치·태그를 삭제하거나 덮어쓸 수 있습니다. 일반적인 저장소 이전에는 `git push --all`과 `git push --tags`를 우선합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 14. 문제 해결

### 자주 만나는 오류

| 증상                                              | 원인                                | 조치                                                                                                                                 |
|---------------------------------------------------|-------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------|
| `fatal: detected dubious ownership in repository` | 현재 사용자와 저장소 소유자가 다름  | [safe.directory](#safedirectory) 설정 또는 소유권 변경                                                                               |
| `refusing to merge unrelated histories`           | 두 브랜치에 공통 조상 커밋이 없음   | 의도가 명확할 때만 `--allow-unrelated-histories` ([9. merge와 rebase](#9-merge와-rebase))                                            |
| `merge.ff only`·`--ff-only`에서 merge 거부        | 브랜치가 분기되어 fast-forward 불가 | `git merge --no-ff`(pull은 `git pull --no-rebase --no-ff`)로 merge commit 생성, 또는 rebase ([9. merge와 rebase](#9-merge와-rebase)) |
| push가 non-fast-forward로 거부                    | 원격에 로컬에 없는 커밋이 있음      | `fetch` 후 검토하고 merge 또는 rebase한 뒤 push. 공유 브랜치에 `--force` 사용 금지                                                   |
| 한글 파일명이 `"\355\225\234..."`처럼 표시        | `core.quotePath` 기본값 `true`      | `git config --global core.quotePath false` ([2. 설치와 기본 설정](#2-설치와-기본-설정))                                              |

### safe.directory

Git 2.35.2부터 추가된 **소유권 보안 검사** 설정입니다.
현재 사용자와 `.git` 디렉터리 소유자가 다르면 아래 오류가 발생합니다.

```text
fatal: detected dubious ownership in repository at '/path/to/repo'
To add an exception for this directory, call:
    git config --global --add safe.directory /path/to/repo
```

#### 발생 상황

| 상황                                   | 예시                             |
|----------------------------------------|----------------------------------|
| root로 clone한 repo를 일반 유저가 접근 | sudo git clone 후 일반 유저 사용 |
| Docker 컨테이너 내 마운트된 디렉터리   | CI/CD 파이프라인                 |
| NFS/공유 마운트 디렉터리               | 팀 공유 서버                     |

#### 해결 방법

```bash
# 특정 경로만 허용 (권장)
git config --global --add safe.directory /path/to/repo

# 모든 경로 허용 (보안 주의, CI 환경에서만 사용)
git config --global --add safe.directory '*'

# 설정 확인
git config --global --get-all safe.directory

# 설정 파일 위치
cat ~/.gitconfig
```

#### 근본적 해결: 소유권 변경

```bash
# 디렉터리 소유자를 현재 유저로 변경
sudo chown -R $(whoami):$(whoami) /path/to/repo
```

[⬆ 목차로 돌아가기](#목차)

---

## 15. 명령 참조 표

| 작업                       | 명령                                                                          | 절                           |
|----------------------------|-------------------------------------------------------------------------------|------------------------------|
| 버전 확인                  | `git --version`                                                               | [2](#2-설치와-기본-설정)     |
| 설정 확인 (범위·파일 포함) | `git config --list --show-origin --show-scope`                                | [2](#2-설치와-기본-설정)     |
| 사용자 정보 설정           | `git config --global user.name "user_name"`                                   | [2](#2-설치와-기본-설정)     |
| 저장소 생성·복제           | `git init` / `git clone <url>`                                                | [3](#3-저장소-생성과-복제)   |
| 상태 확인                  | `git status -s`                                                               | [4](#4-스테이징과-커밋)      |
| 스테이징                   | `git add <file>` / `git add -A` / `git add -p`                                | [4](#4-스테이징과-커밋)      |
| 스테이징 취소              | `git restore --staged <file>`                                                 | [4](#4-스테이징과-커밋)      |
| 커밋·마지막 커밋 수정      | `git commit -m "msg"` / `git commit --amend --no-edit`                        | [4](#4-스테이징과-커밋)      |
| 변경 비교                  | `git diff` / `git diff --staged` / `git diff HEAD`                            | [5](#5-diff--변경-내용-확인) |
| 히스토리 조회              | `git log --oneline --graph --all`                                             | [6](#6-log--히스토리-조회)   |
| 임시 저장·적용             | `git stash push -m "msg"` / `git stash pop`                                   | [7](#7-stash)                |
| 브랜치 이동·생성           | `git switch <branch>` / `git switch -c <branch>`                              | [8](#8-브랜치-관리)          |
| 원격 브랜치 추적 생성      | `git switch --track origin/<branch>`                                          | [8](#8-브랜치-관리)          |
| 브랜치 이름 변경·삭제      | `git branch -m <new>` / `git branch -d <branch>`                              | [8](#8-브랜치-관리)          |
| 병합·취소                  | `git merge <branch>` / `git merge --abort`                                    | [9](#9-merge와-rebase)       |
| 재배치                     | `git rebase main` / `git rebase -i HEAD~3`                                    | [9](#9-merge와-rebase)       |
| 커밋 취소                  | `git reset --soft HEAD~1` / `git reset HEAD~1`                                | [10](#10-되돌리기와-복구)    |
| push한 커밋 되돌림         | `git revert <commit>`                                                         | [10](#10-되돌리기와-복구)    |
| reset 직후 복구            | `git reflog` / `git reset --hard ORIG_HEAD`                                   | [10](#10-되돌리기와-복구)    |
| 파일 복원                  | `git restore <file>` / `git restore --source=HEAD --staged --worktree <file>` | [10](#10-되돌리기와-복구)    |
| Untracked 정리 (미리 보기) | `git clean -fdn` / `git clean -fd`                                            | [10](#10-되돌리기와-복구)    |
| 원격 목록·추가·변경        | `git remote -v` / `git remote add` / `git remote set-url`                     | [11](#11-원격-저장소-관리)   |
| 원격 참조 갱신             | `git fetch origin` / `git fetch --prune`                                      | [12](#12-원격-동기화와-push) |
| 원격 변경 반영             | `git pull --ff-only` / `git pull --rebase`                                    | [12](#12-원격-동기화와-push) |
| 최초 push·추적 설정        | `git push -u origin <branch>`                                                 | [12](#12-원격-동기화와-push) |
| 원격 브랜치 삭제           | `git push origin --delete <branch>`                                           | [12](#12-원격-동기화와-push) |
| 전체 브랜치·태그 이전      | `git push --all origin` / `git push --tags origin`                            | [13](#13-저장소-이전-절차)   |
| 소유권 검사 예외           | `git config --global --add safe.directory <path>`                             | [14](#safedirectory)         |

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- Git Documentation: [git-scm.com/docs](https://git-scm.com/docs) — ★★★☆☆
- Pro Git Book: [git-scm.com/book](https://git-scm.com/book/ko/v2) — ★★★★☆
- Git Reference: [git-scm.com/docs/git](https://git-scm.com/docs/git) — ★★★☆☆
- git-reset: [git-scm.com/docs/git-reset](https://git-scm.com/docs/git-reset) — ★★★☆☆ (확인일 2026-12-14)
- git-restore: [git-scm.com/docs/git-restore](https://git-scm.com/docs/git-restore) — ★★★☆☆ (확인일 2026-12-14)
- git-switch: [git-scm.com/docs/git-switch](https://git-scm.com/docs/git-switch) — ★★★☆☆ (확인일 2026-12-14)
- git-reflog: [git-scm.com/docs/git-reflog](https://git-scm.com/docs/git-reflog) — ★★★☆☆ (확인일 2026-12-14)
- Git safe.directory: [git-scm.com/docs](https://git-scm.com/docs/git-config#Documentation/git-config.txt-safedirectory) — ★★★☆☆
- Git 최신 버전: [git-scm.com](https://git-scm.com/) — ★★★☆☆ (확인일 2026-12-14)
- [Git 개념](../../01_fundamentals/cs/git_concepts.md) — 객체 모델, 참조, 브랜치 전략
- [gh_command_reference.md](./gh_command_reference.md) — GitHub 서버 작업(PR·Actions·Release)

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-04-30

**마지막 업데이트**: 2026-12-22

© 2026 siasia86. Licensed under CC BY 4.0.
