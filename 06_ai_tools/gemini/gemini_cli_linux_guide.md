# Gemini CLI Linux 가이드
<!-- reference: _reference/gemini_official_notes.md -->

Google의 오픈소스 터미널 에이전트 Gemini CLI를 Linux에 설치하고, 인증·지침 파일·권한·샌드박스·비대화형 실행을 안전하게 설정하는 가이드입니다. 기준 버전은 v0.72.1(2026-12-07)이며, 내용은 해당 태그의 공식 문서·README와 전환 공지를 대조해 정리했습니다(확인일 2026-12-08). 제품 구분은 [Gemini 공통 개념](gemini_concepts.md), 모델 선택은 [모델 가이드](gemini_models_guide.md)를 참고합니다.

## 목차

| 섹션                                                                                                |
|-----------------------------------------------------------------------------------------------------|
| [1. 현재 상태와 사전 점검](#1-현재-상태와-사전-점검) / [2. 설치와 갱신](#2-설치와-갱신)             |
| [3. 인증](#3-인증) / [4. GEMINI.md 지침 파일](#4-geminimd-지침-파일) / [5. 설정 파일](#5-설정-파일) |
| [6. 승인 모드와 정책](#6-승인-모드와-정책) / [7. 신뢰 폴더와 샌드박스](#7-신뢰-폴더와-샌드박스)     |
| [8. 비대화형 실행](#8-비대화형-실행) / [9. 확장 기능](#9-확장-기능)                                 |
| [10. 명령 빠른 참조](#10-명령-빠른-참조) / [11. 문제 해결](#11-문제-해결)                           |

---

## 1. 현재 상태와 사전 점검

### 누가 쓸 수 있나

2026-06-18부터 Gemini CLI의 무료 개인 사용과 Google AI Pro·Ultra(Google One) 사용은 Antigravity CLI(`agy`)로 옮겨졌습니다. README 원문은 "No free tier or Google AI plans", "Not optimized for Gemini 4+"입니다.

| 계정·인증                              | Gemini CLI 사용       | 권장 도구                       |
|----------------------------------------|-----------------------|---------------------------------|
| Gemini Code Assist Standard·Enterprise | 가능                  | Gemini CLI 또는 Antigravity CLI |
| Code Assist for GitHub(Google Cloud)   | 가능                  | Gemini CLI                      |
| 유료 Gemini API 키, Gemini platform 키 | 가능                  | Gemini CLI 또는 Antigravity CLI |
| 무료 개인 계정, Google AI Pro·Ultra    | 불가                  | Antigravity CLI                 |
| Gemini 4 세대를 주로 쓰려는 경우       | 가능하나 최적화 안 됨 | Antigravity CLI                 |

- 🟡 무료 Gemini API 키로 계속 쓸 수 있는지는 공지가 "paid" 키만 언급해 확인하지 못했습니다. 저장소 문서 일부(quota-and-pricing)는 아직 옛 무료 한도를 적고 있으니 따르지 않습니다.
- README는 이 밖에 코딩 하네스가 아닌 상태 없는 API 명령 도구 Gemini API CLI(`gemini-api`, 저장소 `google-gemini/gemini-api-cli`)를 따로 안내합니다. 스크립트·CI나 다른 에이전트가 Gemini 모델·파일 분석을 직접 호출할 때 쓰는 도구이며 이 문서의 `gemini`와 다릅니다(확인일 2026-12-21).
- 2026-12-21 확인 기준 최신 릴리스는 v0.74.1(2026-12-17)입니다. 이 문서의 옵션·설정은 v0.72.1 기준이므로 새 버전에서는 `gemini --help`와 릴리스 노트로 차이를 확인합니다.
- `google-gemini.github.io/gemini-cli/`는 옛 내용입니다. 현재 문서는 `geminicli.com/docs/`와 GitHub 저장소의 `docs/`입니다.

### 사전 점검

```bash
uname -srm
node --version        # v20 이상 필요
npm --version
git rev-parse --show-toplevel
```

- 요구 사항: Node.js 20 이상, Ubuntu 20.04 이상(macOS 15+, Windows 11 24H2+), RAM 4GB 이상(많이 쓰면 16GB).
- Cloud Shell과 Cloud Workstations에는 미리 설치되어 있습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 2. 설치와 갱신

```bash
# stable (매주 화요일 갱신)
npm install -g @google/gemini-cli

# preview / nightly
npm install -g @google/gemini-cli@preview
npm install -g @google/gemini-cli@nightly

# 설치 없이 한 번 실행
npx @google/gemini-cli

# Homebrew (Linux도 가능)
brew install gemini-cli

# 확인
gemini --version
command -v gemini
```

- 갱신: `gemini update` 또는 설치 명령을 다시 실행합니다. 자동 갱신은 설정 `general.enableAutoUpdate`로 제어합니다.
- 제거: `npm uninstall -g @google/gemini-cli`, `brew uninstall gemini-cli`. npx 캐시는 `rm -rf "$(npm config get cache)/_npx"`로 지웁니다.
- 운영 서버에는 `npm install -g @google/gemini-cli@0.72.1`처럼 버전을 고정하고, 갱신은 시험 환경에서 먼저 확인합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 3. 인증

| 방식                    | 설정                                                                                   | 적합한 환경                 |
|-------------------------|----------------------------------------------------------------------------------------|-----------------------------|
| Sign in with Google     | `gemini` 실행 후 선택, 브라우저 로그인. 조직 계정은 `GOOGLE_CLOUD_PROJECT` 필요        | Code Assist 라이선스 사용자 |
| Gemini API 키           | `GEMINI_API_KEY` 설정 후 "Use Gemini API key" 선택                                     | 유료 API 키 사용자          |
| Gemini platform(Vertex) | `GOOGLE_CLOUD_PROJECT`, `GOOGLE_CLOUD_LOCATION`과 ADC·서비스 계정·Cloud API 키 중 하나 | 조직 Google Cloud 프로젝트  |
| Cloud Shell·Compute ADC | 자동                                                                                   | Cloud Shell, Compute Engine |

```bash
# Gemini platform + ADC (API 키 변수가 남아 있으면 그쪽이 먼저 쓰일 수 있어 비움)
unset GOOGLE_API_KEY GEMINI_API_KEY
export GOOGLE_CLOUD_PROJECT="<project-id>"
export GOOGLE_CLOUD_LOCATION="global"
export GOOGLE_GENAI_USE_VERTEXAI=true
gcloud auth application-default login
```

- 환경 변수로 인증을 고르는 순서(v0.72.1 소스 기준): `GOOGLE_GENAI_USE_GCA=true` → `GOOGLE_GENAI_USE_VERTEXAI=true` → `GOOGLE_GEMINI_BASE_URL` → `GEMINI_API_KEY` → Cloud Shell·Compute ADC.
- 비대화형 실행은 저장된 로그인 정보가 없으면 API 키나 platform 환경 변수가 필요합니다.
- `.env` 파일: 현재 디렉터리에서 위로 `.gemini/.env`·`.env`를 찾고, 없으면 `~/.gemini/.env`·`~/.env`를 씁니다. **처음 찾은 파일 하나만** 읽고 합치지 않습니다.
- 🟡 API 키를 저장소의 `.env`에 두면 실수로 commit될 수 있습니다. `~/.gemini/.env`(권한 600)나 secret manager에 두고, 저장소 `.gitignore`에 `.env`를 넣습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 4. GEMINI.md 지침 파일

Gemini CLI는 찾은 지침 파일을 모두 이어 붙여 매 프롬프트와 함께 보냅니다.

| 순서 | 위치                                        | 용도                    |
|------|---------------------------------------------|-------------------------|
| 1    | `~/.gemini/GEMINI.md`                       | 개인 공통 규칙          |
| 2    | 작업 디렉터리와 그 상위의 `GEMINI.md`       | 저장소 규칙             |
| 3    | 도구가 건드린 디렉터리와 상위의 `GEMINI.md` | 하위 디렉터리 규칙(JIT) |

```markdown
# 저장소 규칙
- 변경 후 `make test`를 실행하고 결과를 보고한다.
- 운영 설정 파일(`deploy/prod/`)은 수정하지 않는다.

@./docs/coding-style.md
```

- `@./file.md`, `@../file.md`로 다른 파일을 가져옵니다. 중첩 가져오기와 순환 감지를 지원합니다.
- `/init`은 현재 저장소를 분석해 `GEMINI.md` 초안을 만들고, `/memory show`는 실제로 읽힌 내용을 보여 줍니다.
- 다른 도구와 같은 지침을 쓰려면 파일 이름을 바꿉니다. 이렇게 하면 Codex의 `AGENTS.md`를 함께 쓸 수 있습니다.

```json
{
  "context": {
    "fileName": ["AGENTS.md", "GEMINI.md"]
  }
}
```

- `.geminiignore`로 읽지 않을 파일을 지정합니다. `.gitignore`도 기본으로 따릅니다.

[⬆ 목차로 돌아가기](#목차)

---

## 5. 설정 파일

설정은 아래로 갈수록 우선합니다.

| 순서 | 위치                                   | 범위                       |
|------|----------------------------------------|----------------------------|
| 1    | 기본값                                 | 내장                       |
| 2    | `/etc/gemini-cli/system-defaults.json` | 시스템 기본값              |
| 3    | `~/.gemini/settings.json`              | 사용자                     |
| 4    | `.gemini/settings.json`                | 프로젝트(신뢰 폴더일 때만) |
| 5    | `/etc/gemini-cli/settings.json`        | 시스템 강제값(관리자)      |
| 6    | 환경 변수                              | 실행 환경                  |
| 7    | 명령줄 인자                            | 이번 실행                  |

```json
{
  "model": { "name": "gemini-4-hydrogen" },
  "general": {
    "defaultApprovalMode": "default",
    "checkpointing": { "enabled": true }
  },
  "tools": {
    "sandbox": "docker",
    "sandboxNetworkAccess": false
  },
  "security": { "disableYoloMode": true },
  "privacy": { "usageStatisticsEnabled": false }
}
```

- v0.3.0부터 설정은 중첩 형식(`model.name`, `tools.sandbox`)입니다. 옛 자료의 평면 키(`"theme"`, `"sandbox"`)는 그대로 쓰지 않습니다.
- 값 안에서 `$VAR`, `${VAR}`, `${VAR:-default}` 형식으로 환경 변수를 쓸 수 있습니다.
- 대화형 편집은 `/settings`입니다. 전체 키는 저장소의 `schemas/settings.schema.json`에 있습니다.
- 조직에서 강제할 값(YOLO 금지, 텔레메트리 끄기)은 5번 시스템 강제값에 둡니다.

[⬆ 목차로 돌아가기](#목차)

---

## 6. 승인 모드와 정책

### 승인 모드

| 모드        | 동작                             | 지정                                  |
|-------------|----------------------------------|---------------------------------------|
| `default`   | 파일 수정·쉘 명령마다 확인       | 기본값                                |
| `auto_edit` | 파일 수정은 자동, 쉘 명령은 확인 | `--approval-mode auto_edit`           |
| `plan`      | 읽기 전용 조사·계획              | `--approval-mode plan`, `/plan`       |
| `yolo`      | 모든 도구 자동 승인              | `--approval-mode yolo`(명령줄만 가능) |

- `Shift+Tab`으로 Default → Auto-Edit → Plan을 돌아가며 바꿉니다.
- `-y`/`--yolo`는 deprecated입니다. YOLO는 설정 기본값으로 둘 수 없고 `security.disableYoloMode`로 막을 수 있습니다.

### 정책 엔진

도구별 허용·거부는 TOML 정책 파일로 정합니다. 사용자 정책은 `~/.gemini/policies/*.toml`, 관리자 정책은 `/etc/gemini-cli/policies`에 두며, 작업 공간 정책은 꺼져 있습니다.

```toml
# ~/.gemini/policies/shell.toml
[[rule]]
toolName = "run_shell_command"
commandPrefix = "git status"
decision = "allow"
priority = 100

[[rule]]
toolName = "run_shell_command"
commandPrefix = "rm -rf"
decision = "deny"
priority = 200
```

- `decision`은 `allow`, `deny`, `ask_user`입니다. 비대화형 실행에서 `ask_user`는 `deny`로 처리됩니다.
- `--allowed-tools`와 설정 `tools.exclude`는 정책으로 대체되는 중입니다. 새 설정은 정책 파일로 작성합니다.
- `/policies list`로 적용된 규칙을 확인합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 7. 신뢰 폴더와 샌드박스

### 신뢰 폴더

처음 여는 폴더에서는 신뢰 여부를 묻습니다(이 폴더 신뢰 / 상위 폴더 신뢰 / 신뢰 안 함). 선택은 `~/.gemini/trustedFolders.json`에 저장됩니다.

- 신뢰하지 않은 폴더는 safe mode로 열려 프로젝트 설정(`.gemini/settings.json`), 명령, MCP 서버, hook을 적용하지 않습니다.
- 받은 저장소를 열기 전에 확인 화면에서 그 폴더가 등록하려는 명령·MCP·hook을 봅니다.
- 🟡 문서는 이 기능을 "disabled by default"라고 하지만 설정 스키마 기본값은 `true`입니다. `/permissions`나 설정 `security.folderTrust.enabled`로 실제 상태를 확인합니다.

### 샌드박스

```bash
# 이번 실행만 Docker 샌드박스
gemini -s

# 환경 변수로 방식 지정
export GEMINI_SANDBOX=docker     # podman, runsc(gVisor), lxc도 가능
```

- 지정 우선순위: `-s`/`--sandbox` → `GEMINI_SANDBOX` → 설정 `tools.sandbox`.
- Docker·Podman은 현재 디렉터리를 같은 절대 경로로 마운트합니다. 네트워크는 기본 차단(`tools.sandboxNetworkAccess: false`)입니다.
- 사용자 지정 이미지는 `.gemini/sandbox.Dockerfile`, 추가 컨테이너 옵션은 `SANDBOX_FLAGS`로 줍니다. rootless Podman은 `--userns=keep-id`가 붙습니다.
- 샌드박스가 없는 YOLO 모드는 운영 자격 증명이 있는 호스트에서 쓰지 않습니다. 격리 원칙은 [AI 에이전트 샌드박스 개념](../../04_security/hardening/ai_agent_sandbox_concepts.md)을 참고합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 8. 비대화형 실행

TTY가 없거나 `-p`를 주면 headless 모드로 한 번 실행하고 끝납니다.

```bash
# 표준 입력과 함께
cat build.log | gemini -p "실패 원인을 3줄로 요약"

# JSON 출력 (response, stats, error 필드)
gemini -p "README의 깨진 링크 목록" -o json > result.json

# 이벤트 스트림 (init, message, tool_use, tool_result, error, result)
gemini -p "테스트 코드를 읽고 실패할 수 있는 부분을 보고" -o stream-json
```

| 종료 코드 | 의미               |
|-----------|--------------------|
| 0         | 성공               |
| 1         | 일반 오류·API 오류 |
| 42        | 입력 오류          |
| 53        | 턴 한도 초과       |

- headless에서 확인이 필요한 도구는 승인 모드나 정책으로 허용하지 않으면 거부됩니다. CI에는 필요한 명령만 `allow` 정책으로 엽니다.
- 🟠 headless 실행에서 `--approval-mode plan`을 끝까지 읽기 전용이라고 믿지 않습니다. 비대화형에서는 계획을 마치고 plan 모드를 나갈 때 YOLO 모드로 자동 전환되어 확인 없이 구현을 실행합니다.
- 그 밖의 옵션: `-m` 모델, `--include-directories a,b` 작업 범위 추가, `-r latest` 세션 재개, `-i` 프롬프트 실행 후 대화형으로 계속.
- GitHub Actions에는 `google-github-actions/run-gemini-cli`(v0.1.22)를 씁니다. 키는 저장소 secret으로 주고, Google Cloud는 Workload Identity 연동을 우선합니다. 설정 명령은 `/setup-github`입니다.

[⬆ 목차로 돌아가기](#목차)

---

## 9. 확장 기능

| 기능          | 위치·명령                                              | 설명                                       |
|---------------|--------------------------------------------------------|--------------------------------------------|
| MCP           | 설정 `mcpServers`, `gemini mcp add <name> <cmd>`       | stdio·SSE(`url`)·HTTP(`httpUrl`) 서버 연결 |
| Extensions    | `gemini extensions install <git-url>`                  | 프롬프트·MCP·명령·hook·skill 묶음          |
| 사용자 명령   | `~/.gemini/commands/*.toml`, `.gemini/commands/*.toml` | `git/commit.toml` → `/git:commit`          |
| Checkpointing | `general.checkpointing.enabled: true`, `/restore`      | 파일 수정 전 상태를 shadow git에 저장      |
| Hooks         | 설정 `hooks.<Event>`                                   | `BeforeTool` 등 이벤트, 종료 코드 2면 차단 |
| Subagents     | `.gemini/agents/*.md`, `/agents`                       | 작업을 별도 에이전트에 위임                |
| Skills        | `gemini skills install`, `/skills`                     | 필요할 때 불러오는 작업 지침 묶음          |

```toml
# .gemini/commands/review.toml
description = "현재 변경의 위험 요소 검토"
prompt = """
다음 diff를 보안·호환성 관점에서 검토하고 위험도 순으로 보고:
!{git diff --staged}
"""
```

- MCP 도구 이름은 `mcp_<서버>_<도구>` 형식이므로 서버 별칭에 밑줄을 피합니다. `includeTools`·`excludeTools`로 노출 도구를 줄입니다.
- 확장과 MCP 서버는 쉘 권한으로 실행됩니다. 출처를 확인하고 버전(`--ref`)을 고정합니다. 공통 점검은 [MCP 프로토콜 가이드](../mcp_protocol_guide.md)를 참고합니다.
- 프로젝트 hook은 지문으로 관리되어 내용이 바뀌면 다시 신뢰를 받아야 합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 10. 명령 빠른 참조

| 입력                  | 동작                                 |
|-----------------------|--------------------------------------|
| `@path/to/file`       | 파일 내용을 프롬프트에 넣음          |
| `!git status`         | 쉘 명령 실행, `!`만 입력하면 쉘 모드 |
| `/help`               | 명령 목록                            |
| `/model`              | 모델 선택                            |
| `/memory show`        | 읽힌 지침 파일 확인                  |
| `/compress`           | 대화를 요약해 컨텍스트 줄이기        |
| `/chat save <tag>`    | 대화 저장, `/resume`으로 재개        |
| `/restore`, `/rewind` | checkpoint 복원, 대화 되감기         |
| `/stats model`        | 모델별 사용량·한도                   |
| `/mcp list`, `/tools` | 연결된 MCP 서버·사용 가능한 도구     |
| `/plan`               | 읽기 전용 계획 모드                  |
| `/quit`               | 종료                                 |

[⬆ 목차로 돌아가기](#목차)

---

## 11. 문제 해결

| 증상                                 | 원인 후보                                         | 조치                                                         |
|--------------------------------------|---------------------------------------------------|--------------------------------------------------------------|
| Google 로그인 후 요청이 거부됨       | 무료 개인·AI Pro/Ultra 계정(2026-06-18 이후 종료) | Code Assist 라이선스, 유료 API 키, 또는 Antigravity CLI 사용 |
| 조직 계정 로그인 실패                | `GOOGLE_CLOUD_PROJECT` 미설정, API·IAM 미허용     | 프로젝트 지정, Gemini for Cloud API와 IAM 권한 확인          |
| platform 인증인데 API 키로 동작      | `GEMINI_API_KEY`·`GOOGLE_API_KEY`가 남아 있음     | 변수를 `unset`하고 `GOOGLE_GENAI_USE_VERTEXAI=true` 확인     |
| 프로젝트 설정·명령이 적용되지 않음   | 신뢰하지 않은 폴더(safe mode)                     | 내용을 확인한 뒤 `/permissions trust`                        |
| CI에서 도구 실행이 모두 거부됨       | headless에서 `ask_user`는 deny                    | 필요한 명령만 `allow` 정책 추가                              |
| 429 오류                             | 프로젝트 한도·10분 지출 상한 초과                 | `/stats model` 확인, 재시도 간격, 등급 상향                  |
| 옛 문서의 설정 키가 무시됨           | v0.3.0 이후 중첩 형식                             | `model.name` 같은 새 키로 변경                               |
| Gemini 4 모델의 결과가 기대보다 낮음 | Gemini CLI가 Gemini 4에 최적화되지 않음           | Antigravity CLI에서 비교                                     |

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- [_reference/gemini_official_notes.md](../../_reference/gemini_official_notes.md) — 버전·설정 검증 근거 노트
- Gemini CLI repository: [github.com/google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli) — ★★★★☆ (확인일 2026-12-08)
- Gemini CLI docs: [geminicli.com/docs](https://geminicli.com/docs/) — ★★★☆☆ (확인일 2026-12-08)
- Gemini CLI → Antigravity CLI 전환 공지: [developers.googleblog.com](https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli/) — ★★★☆☆ (확인일 2026-12-08)
- Gemini CLI in Code Assist: [developers.google.com/gemini-code-assist/docs/gemini-cli](https://developers.google.com/gemini-code-assist/docs/gemini-cli) — ★★★☆☆ (확인일 2026-12-08)
- run-gemini-cli GitHub Action: [github.com/google-github-actions/run-gemini-cli](https://github.com/google-github-actions/run-gemini-cli) — ★★★☆☆ (확인일 2026-12-08)

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-11-30

**마지막 업데이트**: 2026-12-22

© 2026 siasia86. Licensed under CC BY 4.0.
