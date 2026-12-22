# Codex CLI Linux 설치 및 사용 가이드
<!-- reference: _reference/codex_cli_official_notes.md -->

OpenAI Codex CLI를 Linux 터미널에서 설치하고, 안전한 권한으로 TUI·로컬 작업·비대화형 실행을 수행하는 가이드입니다. 인터페이스 공통 원칙은 [Codex 공통 개념](codex_concepts.md), 웹·데스크톱 UI는 [GUI 가이드](codex_gui_guide.md), 편집기 통합은 [IDE 가이드](codex_ide_guide.md), 제품·CI 통합은 [API·자동화 가이드](codex_api_guide.md)를 참고합니다.

## 목차

| 섹션                                                                                                  |
|-------------------------------------------------------------------------------------------------------|
| [1. 개요와 사전 점검](#1-개요와-사전-점검) / [2. 설치](#2-설치) / [3. 인증](#3-인증)                  |
| [4. 대화형 사용](#4-대화형-사용) / [5. 권한과 샌드박스](#5-권한과-샌드박스)                           |
| [6. 비대화형 실행](#6-비대화형-실행) / [7. 설정과 AGENTS.md](#7-설정과-agentsmd)                      |
| [8. 핵심 사용 팁](#8-핵심-사용-팁) / [9. 운영 체크리스트와 문제 해결](#9-운영-체크리스트와-문제-해결) |

---

## 1. 개요와 사전 점검

Codex CLI는 현재 Git 저장소의 파일을 읽고, 변경하고, 로컬 명령을 실행하는 터미널 기반 코딩 에이전트입니다. 대화형 TUI와 `codex exec` 비대화형 모드를 모두 제공합니다.

> TUI(Terminal User Interface): 터미널 안에서 키보드와 명령어로 사용하는 대화형 화면입니다. GUI 없이 모델·권한·세션을 조작할 수 있습니다.

### 사전 점검

```bash
uname -srm
command -v curl
command -v git
git rev-parse --show-toplevel
```

- Linux 호스트와 `git`을 확인합니다.
- Codex 작업은 기본적으로 Git 저장소 안에서 실행합니다.
- 현재 저장소가 없다면 먼저 안전한 작업 디렉터리를 만들고 Git 초기화를 검토합니다.
- 설치 후 Linux 샌드박스를 사용할 예정이면 `bubblewrap`도 확인합니다.

```bash
command -v bwrap || true
```

[⬆ 목차로 돌아가기](#목차)

---

## 2. 설치

### Linux standalone installer

OpenAI 공식 설치 명령은 macOS와 Linux에서 사용할 수 있습니다.

```bash
curl -fsSL https://chatgpt.com/codex/install.sh | sh
```

원격 스크립트를 표준 입력으로 바로 실행하므로 운영 환경에서는 다음처럼 검토 가능한 절차를 우선합니다.

```bash
curl -fsSL https://chatgpt.com/codex/install.sh -o /tmp/codex-install.sh
less /tmp/codex-install.sh
sh /tmp/codex-install.sh
rm -f /tmp/codex-install.sh
```

🟡 `/tmp/codex-install.sh`는 공식 URL에서 직접 받은 파일인지 확인한 뒤 실행합니다. 조직 정책상 임시 파일 실행이 허용되지 않으면 패키지 저장소 또는 npm 경로를 사용합니다.

### npm 설치

Node.js와 npm을 이미 관리하고 있다면 npm 경로를 사용할 수 있습니다.

```bash
npm install -g @openai/codex
```

버전 확인과 실행 파일 위치를 확인합니다.

```bash
codex --version
command -v codex
```

### Homebrew 설치

Linuxbrew를 운영 중인 환경에서는 Homebrew Cask를 사용할 수 있습니다.

```bash
brew install --cask codex
brew upgrade --cask codex
```

### Linux 샌드박스 의존성

Codex가 Linux에서 명령을 제한된 환경에서 실행하도록 하려면 `bubblewrap`을 설치합니다.

> `bubblewrap`: Linux user namespace 기반으로 프로세스의 파일시스템·권한 경계를 만드는 샌드박스 도구입니다. Codex는 `bwrap` 실행 파일을 사용합니다.

Ubuntu/Debian:

```bash
sudo apt update
sudo apt install bubblewrap
```

Fedora:

```bash
sudo dnf install bubblewrap
```

설치 후 확인합니다.

```bash
command -v bwrap
bwrap --version
```

Ubuntu 24.04에서 user namespace 또는 AppArmor 경고가 계속되면 [공식 Sandbox 문서](https://developers.openai.com/codex/sandboxing.md)의 해당 배포판 절차를 검토합니다. 전역 AppArmor 제한을 무조건 해제하지 말고, 영향 범위와 보완 통제를 먼저 확인합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 3. 인증

### ChatGPT 계정 인증

대화형 브라우저 인증을 시작합니다.

```bash
codex login
```

인증 상태를 확인합니다.

```bash
codex login status
```

공유 호스트에서 작업을 끝냈다면 저장된 인증정보를 삭제합니다.

```bash
codex logout
```

### API key 인증

API key는 명령행 인자나 문서에 직접 쓰지 않고 표준 입력으로 전달합니다.

```bash
printenv OPENAI_API_KEY | codex login --with-api-key
```

API key를 파일·shell history·CI 전체 환경에 남기지 않습니다. 자동화에서는 작업에 필요한 한 번의 실행 범위로만 주입하고, 가능하면 short-lived workload identity를 사용합니다.

Enterprise access token을 사용하는 자동화에서는 다음 공식 경로를 사용합니다.

```bash
printenv CODEX_ACCESS_TOKEN | codex login --with-access-token
```

`OPENAI_API_KEY`는 `codex login --with-api-key`에 표준 입력으로 전달할 때 사용합니다. 비대화형 `codex exec` 실행에서는 `CODEX_API_KEY`를 실행 단위로 주입할 수 있습니다. API key와 access token은 파일·shell history·로그에 남기지 않습니다.

ChatGPT 계정 로그인은 ChatGPT 플랜의 Codex 사용량·크레딧을 사용하며 대화형 로컬 작업에 적합합니다. OpenAI API key 로그인은 OpenAI Platform의 표준 API 요금을 사용하며 CI, 자동화, 사용량 분리에 적합합니다.

API key 인증은 ChatGPT 플랜에 포함된 Codex 사용량을 사용하지 않습니다. 로그인 방식은 `codex login status`로 확인합니다.

### 인증 파일 보호

```bash
ls -l ~/.codex/auth.json 2>/dev/null || true
# 키 값이 화면에 출력되지 않도록 파일 이름만 확인
grep -RliE 'OPENAI_API_KEY|CODEX_API_KEY|CODEX_ACCESS_TOKEN' . --exclude-dir=.git || true
```

`~/.codex/auth.json`이 존재하면 자격증명 저장 파일로 취급합니다. Git에 추가하지 않고, 백업·로그·화면 공유 대상에서도 제외합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 4. 대화형 사용

Git 저장소에서 Codex를 시작합니다.

```bash
cd /path/to/repository
codex
```

첫 프롬프트는 작업 범위와 검증 방법을 함께 지정하는 방식이 안전합니다.

```text
이 저장소의 구조를 요약하고, 변경하지 않은 상태에서 테스트 실행 방법과 위험 요소를 제시해.
```

### 자주 사용하는 명령

| 명령어                | 용도                                           |
|-----------------------|------------------------------------------------|
| `/model`              | 현재 모델과 reasoning effort 선택              |
| `/status`             | 모델·승인 정책·writable roots·token usage 확인 |
| `/usage`              | 계정의 일·주·누적 token 활동 확인              |
| `/permissions`        | 세션의 활성 권한 프로필 선택·변경              |
| `/diff`               | 현재 Git 변경 확인                             |
| `/review`             | working tree·commit·base branch 코드 리뷰      |
| `/compact`            | 대화 이력 요약으로 context token 절약          |
| `/resume`             | 저장된 세션 선택                               |
| `/exit`, `/quit`      | CLI 종료                                       |
| `?`                   | TUI 단축키 도움말 표시                         |
| `codex resume --last` | 현재 디렉터리의 최근 대화 재개                 |
| `codex fork --last`   | 최근 대화를 새 세션으로 분기                   |

장시간 작업에서는 `/status`로 현재 권한과 context 사용량을 확인하고, 중간 결과·결정·다음 작업을 파일에 기록한 후 `/compact`를 실행합니다. `/status`에 표시되는 사용량 창은 계정·클라이언트에 따라 일부일 수 있습니다. 계정의 token 활동은 `/usage`로 볼 수 있고, 5시간 단위 한도·크레딧·정확한 리셋 시각은 [Codex Usage Dashboard](https://chatgpt.com/codex/settings/usage)에서 확인합니다.

### `/permissions`로 세션 권한 변경

대화형 TUI에서 다음을 입력하면 권한 선택기를 엽니다.

```text
/permissions
```

이 명령은 단순히 파일 쓰기 권한만 바꾸는 것이 아니라, 현재 세션에서 Codex가 실행할 수 있는 로컬 명령의 파일시스템·네트워크 경계와 승인 요청 방식을 선택하는 진입점입니다. 선택 가능한 항목과 이름은 Codex 버전, 설정 파일, 조직의 관리 정책에 따라 달라질 수 있습니다.

일반적으로 다음과 같은 프로필 또는 이에 대응하는 설정을 볼 수 있습니다.

| 선택 기준                                    | 샌드박스·승인 동작                                                                            | 적합한 작업                            |
|----------------------------------------------|-----------------------------------------------------------------------------------------------|----------------------------------------|
| 읽기 전용 / `read-only`                      | 파일을 탐색하고 분석하지만 수정·경계 밖 실행은 제한하며, 필요한 경우 승인을 요청              | 코드 리뷰, 구조 분석, 장애 원인 조사   |
| 승인 요청 / `workspace-write` + `on-request` | 현재 작업공간 안에서 파일 수정과 일반 명령을 허용하고, 인터넷·작업공간 밖 접근 등은 승인 요청 | 일반 개발, 문서 작성, 테스트 실행      |
| 전체 접근 / `danger-full-access` + `never`   | 샌드박스와 승인 프롬프트를 사실상 해제                                                        | 격리된 runner·container 등 통제된 환경 |

실제 적용 상태는 선택 직후 `/status`로 확인합니다.

```text
/status
```

공식 문서 기준 `/status`는 활성 모델·승인 정책·writable roots·토큰 사용량을 보여 줍니다. 다음 항목을 함께 확인하되, 화면의 표시 이름은 아래 설정 키와 다를 수 있습니다.

- `sandbox_mode`: 파일시스템·네트워크 경계
- `approval_policy`: 승인이 필요한 작업의 요청·거부 방식
- `approvals_reviewer`: 승인 요청을 사용자 또는 자동 검토 agent에 전달하는 설정
- writable roots: Codex가 쓸 수 있는 작업공간 경로
- 현재 프로필·모델·세션의 기타 실행 정책

`/permissions`와 명령행 옵션의 관계는 다음과 같습니다.

```bash
# TUI를 시작할 때 기본 권한을 지정
codex --sandbox workspace-write --ask-for-approval on-request

# 읽기 전용 분석 세션
codex --sandbox read-only --ask-for-approval on-request
```

이미 실행 중인 TUI에서는 `/permissions`로 세션의 선택을 바꾸고, 새 세션을 시작할 때는 `--sandbox`와 `--ask-for-approval`로 같은 의도를 명시할 수 있습니다. 설정 파일의 `sandbox_mode`와 `approval_policy`는 기본값을 정하며, CLI 옵션은 해당 실행에만 적용되는 우선 설정입니다.

권한을 높이기 전에 다음 순서를 권장합니다.

1. `/status`로 현재 모드와 writable roots를 확인합니다.
2. 작업 대상이 현재 저장소와 필요한 하위 경로로 한정되는지 확인합니다.
3. 먼저 `read-only`에서 분석·계획을 수행합니다.
4. 수정이 필요할 때만 `workspace-write`로 전환합니다.
5. 승인 요청이 표시되면 실행할 명령, 접근 경로, 네트워크 사용 여부를 검토한 뒤 승인합니다.
6. 작업 후 `/diff`와 테스트 결과를 확인하고 필요하면 다시 읽기 전용 모드로 낮춥니다.

🟡 `/permissions`에서 더 넓은 권한을 선택해도 Codex가 변경한 내용의 정확성이나 명령의 안전성이 보장되는 것은 아닙니다. `danger-full-access`는 임의의 저장소 코드·설치 스크립트·삭제 명령이 실행될 수 있는 환경에서 사용하지 않습니다. `.env`, SSH 키, cloud credential 같은 민감한 파일이 작업공간 또는 writable roots 안에 있으면 별도로 접근을 차단하거나 작업 디렉터리에서 제외합니다.

> 현재 공식 설정 문서는 `:read-only`, `:workspace`, `:danger-full-access` 권한 프로필을 안내합니다. 사용자 정의 프로필은 `[permissions.<name>]`에 선언하고 `default_permissions`로 선택합니다. 기존 `sandbox_mode` 방식에서 전환할 때는 설치 버전의 지원 범위와 관리 정책을 확인하고, 새 세션의 `/status`에서 표시되는 권한을 확인합니다. [공식 설정 안내](https://learn.chatgpt.com/docs/config-file/config-basic)

### `/model`의 reasoning effort 선택

`/model`은 모델을 바꾸는 명령이면서, 선택한 모델이 지원하는 reasoning effort(추론 노력 수준)를 조정하는 메뉴이기도 합니다.

```text
/model
```

일반적인 선택 기준은 다음과 같습니다. 실제 표시 항목과 기본값은 모델·Codex 버전·계정·관리 정책에 따라 다를 수 있습니다.

| 수준                   | 의미                      | 권장 용도                                                     |
|------------------------|---------------------------|---------------------------------------------------------------|
| `low`                  | 빠르고 가벼운 추론        | 명확한 질의, 단순 수정, 형식 변환, 짧은 요약                  |
| `medium`               | 속도와 분석 깊이의 균형   | 일반적인 개발·디버깅·문서 작업의 시작 수준으로 권장           |
| `high`                 | 더 깊은 추론과 검토       | 복잡한 버그, 다단계 변경, 여러 파일·조건을 함께 고려하는 작업 |
| `xhigh` / `extra high` | 매우 깊은 추론            | 어려운 장시간 작업이나 높은 정확도가 중요한 분석              |
| `max`                  | 한 작업을 가장 깊게 추론  | 지원 모델에서 가장 어려운 문제를 분석할 때; 시간·사용량 확인  |
| `ultra`                | subagent로 나눠 병렬 처리 | 나눌 수 있는 큰 작업 (지원 모델만); 사용량 증가 확인          |

`medium`에서 시작해 결과가 부족할 때만 `high` 이상으로 올리는 방식이 일반적입니다. reasoning effort를 높이면 복잡한 작업의 계획·검토 품질이 좋아질 수 있지만, 응답 시간이 길어지고 token 사용량도 증가합니다. 반대로 단순 작업에서 무조건 높은 수준을 사용해도 품질 향상이 작을 수 있습니다.

`ultra`를 제외한 reasoning effort와 subagent 병렬 작업은 별개의 기능입니다. 독립적인 조사·리뷰·테스트 분석이 필요할 때는 Codex에 subagent 위임을 직접 요청하고, 실행 중인 thread는 `/subagents`에서 확인·전환합니다. 각 subagent는 별도의 모델·도구 호출을 사용하므로, 같은 파일을 동시에 수정시키기보다 읽기 중심의 독립 작업에 우선 사용합니다.

대화형 메뉴를 사용하지 않는 실행에서는 `-c`/`--config`로 reasoning effort를 한 번만 지정할 수 있습니다.

```bash
# 대화형 실행: 이번 실행만 high로 지정
codex -c model_reasoning_effort=high

# 비대화형 실행: 빠른 분석은 low, 복잡한 분석은 high
codex exec -c model_reasoning_effort=low "변경 없이 저장소 구조를 요약해"
codex exec -c model_reasoning_effort=high "동시성 문제와 최소 수정안을 분석해"
```

선택한 모델이 해당 수준을 지원하지 않으면 실행 버전의 지원 범위에 맞춰 낮은 수준을 선택하거나 `/model` 메뉴에서 사용 가능한 값을 확인합니다. reasoning effort는 권한·샌드박스 설정이 아니므로 `high`로 올려도 파일 수정 권한이나 네트워크 접근 권한이 확대되지는 않습니다.

선택한 수준이 실제로 적용되었는지는 `/status`에서 모델과 reasoning 설정을 확인합니다. 모델마다 지원 범위가 다르므로 지원하지 않는 값을 설정하지 말고, 메뉴에 표시되는 값을 우선 사용합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 5. 권한과 샌드박스

샌드박스는 실행 명령이 접근할 수 있는 파일과 네트워크 범위를 제한하고, 승인 정책은 승인이 필요한 작업을 요청하거나 거부하는 방식을 정합니다. 승인 요청의 검토 주체는 `approvals_reviewer`로 구분합니다. `user`는 사용자, `auto_review`는 자동 검토 agent에 요청을 전달하며, 자동 검토도 샌드박스 안의 일반 작업마다 실행되는 것은 아닙니다. [공식 승인 안내](https://learn.chatgpt.com/docs/agent-approvals-security)

| 모드                 | 기본 의미                           | 사용 기준                     |
|----------------------|-------------------------------------|-------------------------------|
| `read-only`          | 읽기 중심, 파일 수정 제한           | 분석·리뷰·탐색                |
| `workspace-write`    | 작업 디렉터리 중심의 파일 수정 허용 | 일반 개발·문서 작성           |
| `danger-full-access` | 파일시스템·네트워크 제한 제거       | 격리된 runner·container에서만 |

일반적인 로컬 작업은 다음 조합으로 시작합니다.

```bash
codex --sandbox workspace-write --ask-for-approval on-request
```

읽기 전용 리뷰는 권한을 더 낮춥니다.

```bash
codex --sandbox read-only --ask-for-approval on-request
```

사용자 입력을 받을 수 없는 CI에서는 `codex exec`에 작업에 필요한 최소 샌드박스만 지정합니다.

```bash
codex exec --sandbox read-only "변경 없이 저장소의 위험 요소를 점검해"
codex exec --sandbox workspace-write "테스트 실패의 최소 수정안을 적용해"
```

`codex exec`는 기본으로 `read-only` 샌드박스에서 실행합니다. `--full-auto`는 더 이상 지원되지 않으므로 기존 스크립트는 `--sandbox workspace-write`로 바꾸거나, 승인 요청을 자동 검토로 넘기는 `--approve-for-me`(`workspace-write` 샌드박스 사용)를 씁니다. 승인 프롬프트를 끄는 옵션은 `--ask-for-approval never`(`-a never`)이며 샌드박스를 해제하지 않으므로 샌드박스 밖의 권한이 필요한 작업은 거부될 수 있습니다(2026-12-21 확인). [공식 비대화형 실행 설명](https://learn.chatgpt.com/docs/non-interactive-mode#permissions-and-safety), [공식 승인 정책 설명](https://learn.chatgpt.com/docs/agent-approvals-security#run-without-approval-prompts)

🟡 `--sandbox danger-full-access`는 명령의 파일시스템·네트워크 샌드박스 제한을 제거합니다. 이 모드를 사용해야 한다면 격리된 runner, 최소 권한 토큰, 변경 검토 단계를 함께 둡니다.

설정 파일 예시:

```toml
# ~/.codex/config.toml
# Use a model available to this account.
model = "gpt-6.2-sol"
# Supported values depend on the selected model.
model_reasoning_effort = "medium"
approval_policy = "on-request"
sandbox_mode = "workspace-write"
```

[⬆ 목차로 돌아가기](#목차)

---

## 6. 비대화형 실행

`codex exec`는 CI, scheduled job, shell pipeline에서 사용하는 비대화형 모드입니다.

### 기본 실행

```bash
codex exec "저장소 구조를 요약하고 위험 영역 5개를 제시해"
```

진행 정보는 `stderr`, 최종 응답은 `stdout`으로 출력되므로 파이프라인에 연결할 수 있습니다.

```bash
codex exec "최근 10개 commit의 release note를 작성해" | tee release-notes.md
```

### JSON Lines 출력

자동화에서 이벤트를 처리하려면 JSON Lines를 사용합니다.

```bash
codex exec --json "저장소 구조를 JSON 이벤트로 분석해" | jq
```

### 세션·출력 관리

```bash
codex exec --ephemeral "저장소를 분석하고 다음 단계를 제시해"
codex exec "동시성 문제를 검토해"
codex exec resume --last "발견한 동시성 문제의 최소 수정안을 제시해"
```

`--ephemeral`은 세션 rollout 파일을 디스크에 저장하지 않는 옵션입니다. 장기 작업의 재개가 필요하면 사용하지 않고 세션 보존 정책을 확인합니다.

### Git 저장소 안전 확인

Codex는 기본적으로 Git 저장소 안에서 실행하도록 요구합니다.

```bash
git rev-parse --show-toplevel
```

`--skip-git-repo-check`는 작업 디렉터리와 변경 영향 범위를 직접 확인한 경우에만 사용합니다.

### CI 자격증명 원칙

- 공개 저장소 또는 저장소 제어 코드가 실행되는 job에 API key를 전역 환경변수로 노출하지 않습니다.
- 공식 GitHub Actions를 사용할 수 있으면 직접 설치·인증보다 우선 검토합니다.
- API key가 필요한 경우 Codex 실행 단계에만 최소 범위로 주입합니다.
- `auth.json`, API key, access token을 artifact·로그·PR에 포함하지 않습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 7. 설정과 AGENTS.md

### 설정 파일

- 사용자 설정: `$CODEX_HOME/config.toml`. `CODEX_HOME`의 기본값은 `~/.codex`이므로 기본 경로는 `~/.codex/config.toml`입니다.
- 프로젝트 설정: 신뢰된 저장소의 `.codex/config.toml`. 프로젝트 루트부터 현재 작업 디렉터리까지 발견한 설정을 읽고, 같은 키는 현재 디렉터리에 가까운 설정이 우선합니다.
- 한 번만 적용할 설정: `-c key=value` 또는 `--config key=value`.
- 설정 profile: `$CODEX_HOME/<name>.config.toml`을 `--profile <name>`으로 선택합니다. `/permissions`의 권한 선택과 구분합니다.
- 기본 설정 우선순위(높음 → 낮음): CLI 옵션·일회성 override > 프로젝트 설정 > 선택한 profile > 사용자 설정 > 전달된 클라우드 관리 기본값 > system 설정 > 내장 기본값.

여기서 사용자는 명령을 실행하는 OS 계정입니다. `~`는 그 계정의 홈이며, 예를 들어 `root`의 기본 설정 경로는 `/root/.codex/config.toml`입니다. 사용자 설정은 그 실행 환경의 여러 프로젝트에서 사용합니다. 다른 서버·컨테이너·OS 계정에서는 해당 실행 환경의 `CODEX_HOME`과 설정 파일 위치를 확인합니다. [공식 경로 설명](https://learn.chatgpt.com/docs/config-file/config-advanced)

위 우선순위는 기본값을 합치는 순서입니다. 조직의 강제 요구사항은 별도로 적용됩니다. 프로젝트 설정으로 모든 키를 덮어쓸 수 있는 것도 아닙니다. `model_provider`, `model_providers`, `notify`, `profile`, `otel` 등은 프로젝트 설정에서 무시되므로 사용자 설정에 둡니다. [공식 우선순위](https://learn.chatgpt.com/docs/config-file/config-basic), [키별 적용 범위](https://learn.chatgpt.com/docs/config-file/config-reference)

```toml
# ~/.codex/config.toml
# Choose a model shown by `/model` for this account.
approval_policy = "on-request"
sandbox_mode = "workspace-write"
model_auto_compact_token_limit = 120000
```

`model_auto_compact_token_limit`은 자동 대화 요약을 시작할 token threshold이며, 지정하지 않으면 모델 기본값을 사용합니다. 위 `120000`은 예시값입니다. 설정 파일을 변경하면 새 CLI 실행에서 읽히며, `/status`는 화면에 표시되는 모델·권한 등의 상태를 확인하는 데 사용합니다. 모든 설정 키가 `/status`에 표시된다고 가정하지 않습니다. [공식 키 설명](https://learn.chatgpt.com/docs/config-file/config-reference)

### AGENTS.md 지침

Codex는 실행 시작 시 사용자 지침과 프로젝트 지침을 다음 순서로 읽습니다.

1. 사용자 지침은 `$CODEX_HOME`에서 `AGENTS.override.md`를 우선 탐색하고, 없으면 `AGENTS.md`를 탐색합니다. 기본 경로는 `~/.codex`입니다.
2. 프로젝트 지침은 프로젝트 루트(보통 Git root)부터 현재 작업 디렉터리까지 탐색합니다. 루트를 찾지 못하면 현재 디렉터리만 확인합니다.
3. 각 디렉터리에서 `AGENTS.override.md` → `AGENTS.md` → `project_doc_fallback_filenames`에 등록한 이름 순으로 탐색하고, 디렉터리당 최대 한 파일을 선택합니다. 빈 파일은 제외합니다.
4. 상위 지침 뒤에 하위 지침을 결합하며, 하위 지침은 같은 범위의 앞선 지침보다 우선합니다.

기존 파일이 있다면 내용을 검토해 필요한 규칙만 병합합니다. 지침 파일을 수정하면 다음 CLI 실행에서 탐색 결과를 다시 확인합니다. [공식 지침 탐색 규칙](https://learn.chatgpt.com/docs/agent-configuration/agents-md)

`project_doc_max_bytes`는 지침을 읽는 바이트 제한입니다. [공식 AGENTS.md 안내](https://learn.chatgpt.com/docs/agent-configuration/agents-md)는 결합 크기 제한과 기본값 32 KiB를 설명하지만, [고급 설정 안내](https://learn.chatgpt.com/docs/config-file/config-advanced#project-instructions-discovery)는 파일별 제한으로 표현합니다(확인일 2026-12-08). 이 문서는 AGENTS.md 안내를 기준으로 프로젝트 지침의 합계를 32 KiB 이내로 유지하도록 권장합니다. 파일마다 32 KiB를 읽는다고 단정하지 않으며, 더 큰 지침이 필요하면 사용하는 버전의 실제 탐색·절단 동작을 검증합니다.

전역 `~/.codex/AGENTS.md`의 내용 예시는 다음과 같습니다.

```md
# Global instructions

- Run the relevant tests after modifying files.
- Do not expose secrets in command output or documentation.
```

프로젝트 지침은 저장소 루트 `AGENTS.md`에 둡니다.

```md
# Repository instructions

- Read the repository contribution guide before editing.
- Run the documented lint and test commands before committing.
```

### MCP 연결

MCP(Model Context Protocol)는 AI 클라이언트를 외부 도구·데이터에 연결하는 규격이며, MCP 서버가 사용할 도구를 제공합니다. 명령으로 시작하는 로컬 프로세스는 STDIO(표준 입출력), URL로 연결하는 서버는 Streamable HTTP 방식을 사용합니다.

로컬 서버 등록 문법은 다음과 같습니다. `<...>`는 실제 서버 이름·명령·인수로 바꿉니다.

```bash
codex mcp add <server-name> -- <server-command> <arg>
```

OpenAI 공식 문서를 검색·읽는 HTTP 서버는 다음 명령으로 등록합니다. 문서 조회용 서버이며 OpenAI API를 대신 호출하지 않습니다. [공식 Docs MCP 안내](https://developers.openai.com/learn/docs-mcp)

```bash
codex mcp add openaiDeveloperDocs --url https://developers.openai.com/mcp
codex mcp list
```

`codex mcp add`는 사용자 설정에 등록하므로 저장소마다 반복할 필요가 없습니다. 특정 프로젝트에만 적용하려면 신뢰된 프로젝트의 `.codex/config.toml`에 다음 설정을 둡니다. 같은 Codex 호스트의 CLI·IDE 확장·데스크톱 앱은 이 설정을 공유하며, ChatGPT 웹은 로컬 설정 파일을 읽지 않습니다. [공식 MCP 설정 범위](https://learn.chatgpt.com/docs/extend/mcp)

```toml
# <project>/.codex/config.toml
[mcp_servers.openaiDeveloperDocs]
url = "https://developers.openai.com/mcp"
```

새 세션의 `/mcp`에서 연결 상태를 확인하고, 공식 문서 조회가 필요할 때 이 MCP를 사용하도록 요청합니다. OAuth 인증을 지원하고 로그인이 필요한 서버에만 다음 명령을 사용합니다. OpenAI Docs MCP에는 OAuth 로그인이 필요하지 않습니다.

```bash
codex mcp login <server-name>
```

외부 MCP 서버는 도구 권한과 전송 데이터 범위를 먼저 검토하고, 필요하지 않은 서버는 활성화하지 않습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 8. 핵심 사용 팁

### 요청은 목표·범위·검증을 함께 지정

Codex에게 작업을 맡길 때 목표만 전달하지 말고 변경 범위, 제약 조건, 검증 방법을 함께 지정합니다.

```text
목표:
- Ansible 역할의 SSH 설정을 개선해.

범위:
- ansible/roles/ssh_hardening/ 내부만 수정해.

제약:
- 비밀번호 인증은 비활성화하되 기존 SSH 포트는 변경하지 마.
- 비밀정보를 파일이나 출력에 기록하지 마.

검증:
- YAML 문법 검사와 ansible-lint를 실행해.
- 변경 파일, 테스트 결과, rollback 방법을 보고해.

먼저 현재 구조와 위험 요소를 분석하고, 승인 없이 수정하지 마.
```

### 분석·수정·검증을 분리

처음에는 읽기 전용으로 분석한 뒤, 계획을 검토하고 수정 권한을 부여합니다.

```bash
codex exec --sandbox read-only "저장소 구조와 변경 위험을 분석하고 수정 계획만 제시해"
codex --sandbox workspace-write --ask-for-approval on-request
```

수정 후에는 `/status`, `/diff`, `/review`와 프로젝트의 테스트·lint 명령을 차례로 실행합니다. `Codex가 완료했다고 보고한 것`과 실제 검증 통과 여부를 구분합니다.

### `AGENTS.md`와 Skills로 반복 규칙 고정

skill 저장 위치·작성 예제·설치 도구·호출 검증·비활성화는 [Codex Skills 설정 가이드](codex_skills_setup_guide.md)에서 확인합니다.

- 저장소 공통 규칙은 루트 `AGENTS.md`에 둡니다.
- 반복 작업은 `/skills`로 목록을 확인하고 `$skill-name`으로 명시적으로 호출합니다.
- Codex에는 `skill-creator`, `skill-installer` 같은 시스템 Skills가 기본 제공됩니다. 추가 Skills는 별도로 설치하거나 저장소에 배치합니다.
- 시작 시에는 Skills 목록만 읽고, 명시적으로 호출하거나 작업에 맞아 선택한 Skill의 `SKILL.md` 본문을 읽습니다. 모든 Skill의 본문을 매번 읽는 것은 아닙니다. Codex CLI 0.176.0부터 처음 목록에는 기본으로 이름과 위치만 들어가고 description은 빠지므로, 작업이 description에만 드러나는 skill은 명시적으로 호출하거나 이름에 작업을 담습니다. description을 다시 넣으려면 `~/.codex/config.toml`의 `[features]`에 `omit_skill_descriptions = false`를 둡니다(확인일 2026-12-21). [공식 Skills 안내](https://learn.chatgpt.com/docs/build-skills)
- Codex 공식 Skills 문서에 따라 repository·user·admin·system 위치에서 skills를 찾습니다. 실제 검색 경로와 활성화 상태는 설치 버전·client·관리 정책에 따라 `/skills`와 `config.toml`에서 확인합니다.
- 일반적인 local 경로는 repository의 `.agents/skills/`, 사용자 `$HOME/.agents/skills/`, admin `/etc/codex/skills/`입니다. `~/.kiro/skills/`는 Codex의 자동 검색 경로로 가정하지 않고, 필요한 경우 skill을 명시적으로 등록·호출합니다.

### 최소 권한과 자격증명 보호

- 일반 작업은 `workspace-write`와 `on-request`로 시작합니다.
- `danger-full-access`는 격리된 runner·container에서만 사용합니다. 승인 요청을 생략하는 `never`는 샌드박스 제한을 유지하며, CI에서는 필요한 sandbox 범위를 함께 명시합니다.
- API key, `~/.codex/auth.json`, access token을 프롬프트·`AGENTS.md`·로그·commit에 기록하지 않습니다.
- 외부 Skill과 MCP는 지침 및 실행 스크립트를 검토한 후 최소 권한으로 활성화합니다.

### 긴 작업은 요약·재개 단위로 관리

대화가 길어지면 `/compact` 전에 목표, 변경 파일, 완료된 검증, 남은 작업을 요약하도록 요청합니다. 작업을 이어갈 때는 다음 명령을 사용합니다.

```bash
codex resume --last
```

[⬆ 목차로 돌아가기](#목차)

---

## 9. 운영 체크리스트와 문제 해결

### 설치·실행 확인

```bash
codex --version
codex login status
command -v bwrap
codex --help
```

### 문제별 확인

| 증상                       | 확인 항목                                                      |
|----------------------------|----------------------------------------------------------------|
| `codex: command not found` | `command -v codex`, PATH, 설치 방식과 shell 재시작             |
| 로그인 실패                | `codex login status`, 브라우저 인증, 조직 workspace 권한       |
| Linux sandbox 경고         | `command -v bwrap`, `bwrap --version`, user namespace·AppArmor |
| 파일 수정이 거부됨         | `/permissions`, `--sandbox`, writable roots, 승인 정책         |
| 세션을 찾지 못함           | 같은 작업 디렉터리에서 `codex resume --last` 실행              |
| CI가 대화 입력에서 멈춤    | `codex exec`, 명시적 sandbox·approval, `--json` 출력           |

### 변경 전후 운영 순서

1. `git status`와 `git diff`로 현재 변경을 확인합니다.
2. 요청 범위와 writable directory를 최소화합니다.
3. `workspace-write`와 `on-request`로 시작합니다.
4. Codex 변경 후 테스트·lint·보안 검사를 직접 재실행합니다.
5. `git diff`를 검토한 뒤 별도 commit 또는 PR 절차를 진행합니다.
6. 실패 시 변경을 무조건 자동 되돌리지 말고 diff와 로그를 확인한 후 필요한 범위만 rollback합니다.

> `codex exec`는 자동화 도구이지 승인된 배포 절차를 대체하지 않습니다. 운영 환경 변경은 별도 IaC plan·review·rollback 절차를 적용합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- OpenAI Codex CLI: [developers.openai.com/codex/cli.md](https://developers.openai.com/codex/cli.md) — ★★★☆☆ (확인일 2026-12-08)
- OpenAI Authentication: [developers.openai.com/codex/auth.md](https://developers.openai.com/codex/auth.md) — ★★★☆☆ (확인일 2026-12-08)
- OpenAI Sandbox: [developers.openai.com/codex/sandboxing.md](https://developers.openai.com/codex/sandboxing.md) — ★★★☆☆ (확인일 2026-12-08)
- OpenAI Non-interactive mode: [developers.openai.com/codex/non-interactive-mode.md](https://developers.openai.com/codex/non-interactive-mode.md) — ★★★☆☆ (확인일 2026-12-08)
- OpenAI Configuration reference: [developers.openai.com/codex/config-file/config-reference.md](https://developers.openai.com/codex/config-file/config-reference.md) — ★★★☆☆ (확인일 2026-12-08)
- OpenAI Skills & Plugins: [developers.openai.com/codex/skills-and-plugins.md](https://developers.openai.com/codex/skills-and-plugins.md) — ★★★☆☆ (확인일 2026-12-08)
- OpenAI Build skills: [developers.openai.com/codex/build-skills.md](https://developers.openai.com/codex/build-skills.md) — ★★★☆☆ (확인일 2026-12-08)
- OpenAI Codex releases: [github.com/openai/codex/releases](https://github.com/openai/codex/releases) — ★★★☆☆ (확인일 2026-12-08)
- OpenAI Codex models: [learn.chatgpt.com/docs/models](https://learn.chatgpt.com/docs/models) — ★★★☆☆ (확인일 2026-12-08)
- OpenAI Codex slash commands: [learn.chatgpt.com/docs/cli/slash-commands](https://learn.chatgpt.com/docs/cli/slash-commands) — ★★★☆☆ (확인일 2026-12-08)

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-09-14

**마지막 업데이트**: 2026-12-22

© 2026 siasia86. Licensed under CC BY 4.0.
