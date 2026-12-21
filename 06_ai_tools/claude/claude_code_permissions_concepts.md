# Claude Code 권한 개념
<!-- reference: _reference/claude_code_official_notes.md -->

Claude Code가 도구 호출 하나를 실행할지, 사용자에게 물을지, 막을지를 정하는 장치들을 정리합니다. 권한 모드, 권한 규칙, 보호 경로, 작업 폴더 경계, hook, sandbox, 관리 설정이 어떤 순서로 겹치는지를 이해하는 것이 목적입니다. auto 모드 분류기는 [auto 모드 분류기](claude_code_auto_mode_classifier.md), 실제 설정 순서는 [권한 설정 가이드](claude_code_permissions_guide.md)에 따로 있습니다.

- 기준: 공식 문서 [Choose a permission mode](https://code.claude.com/docs/en/permission-modes.md), [Configure permissions](https://code.claude.com/docs/en/permissions.md), [Sandboxing](https://code.claude.com/docs/en/sandboxing.md), [Managed settings](https://code.claude.com/docs/en/managed-settings.md), [Security](https://code.claude.com/docs/en/security.md)(확인일 2026-12-14, permission-modes는 2026-12-21 재확인). Claude Code 최신 GitHub 릴리스 v2.1.353(2026-12-18 게시)
- 예제 시험: 설정 예시는 실행하지 않았습니다. 공식 문서와 대조만 했습니다

## 목차

| 섹션                                                                                                                   |
|------------------------------------------------------------------------------------------------------------------------|
| [1. 결정 흐름](#1-결정-흐름) / [2. 권한 모드](#2-권한-모드) / [3. 권한 규칙](#3-권한-규칙)                             |
| [4. 보호 경로](#4-보호-경로) / [5. 작업 폴더 경계](#5-작업-폴더-경계) / [6. hook 결정](#6-hook-결정)                   |
| [7. sandbox](#7-sandbox) / [8. 관리 설정](#8-관리-설정) / [9. 신뢰 확인과 프롬프트 주입](#9-신뢰-확인과-프롬프트-주입) |
| [10. 확인 범위](#10-확인-범위)                                                                                         |

---

## 1. 결정 흐름

권한은 한 장치가 아니라 여러 층이 겹쳐서 정해집니다. 앞 층이 "실행해도 된다"고 해도 뒤 층이 실행 범위를 다시 좁힐 수 있습니다.

```
도구 호출
  │
  ▼
PreToolUse hook ─────── deny면 막음, ask면 확인 창
  │
  ▼
권한 규칙 (deny → ask → allow) ── 첫 일치로 결정
  │ 일치 없음
  ▼
권한 모드 ──── default: 확인 창 / acceptEdits: 편집 허용
  │            auto: 분류기 / dontAsk: 거부 / bypass: 허용
  ▼
실행 ──── Bash 명령이면 sandbox가 파일·네트워크 범위를 제한
```

| 층          | 결정하는 것                               | 보안 경계인가                                             |
|-------------|-------------------------------------------|-----------------------------------------------------------|
| 권한 규칙   | 도구·명령·경로 단위의 허용·확인·거부      | 아님. 명령 글자를 비교하므로 다른 표기로 피할 수 있음     |
| 권한 모드   | 규칙에 없는 호출을 어떻게 처리할지        | 아님                                                      |
| auto 분류기 | 규칙에 없는 호출의 위험도 판단            | 아님. 실수와 프롬프트 주입을 줄이는 장치                  |
| hook        | 조직·개인이 정한 검사 코드                | 검사 코드에 달림                                          |
| sandbox     | 실행 중 쓰기 가능 경로와 접속 가능 호스트 | 운영체제 수준 제한. 공식 문서도 보안 경계는 아니라고 밝힘 |
| 관리 설정   | 위 설정을 사용자가 바꾸지 못하게 고정     | 조직 정책 배포 수단                                       |

[⬆ 목차로 돌아가기](#목차)

---

## 2. 권한 모드

| 모드                | 화면 이름    | 묻지 않고 실행                                                        | 맞는 경우                   |
|---------------------|--------------|-----------------------------------------------------------------------|-----------------------------|
| `default`           | Manual       | 읽기                                                                  | 처음 보는 코드, 민감한 작업 |
| `acceptEdits`       | Accept edits | 작업 폴더 안 파일 편집과 `mkdir`·`touch`·`rm`·`mv`·`cp`·`sed` 등      | 검토하며 반복 수정          |
| `plan`              | Plan         | 읽기와 탐색. 편집은 계획 승인 뒤                                      | 변경 전 분석·설계           |
| `auto`              | Auto         | 분류기가 허용한 동작                                                  | 긴 작업, 확인 피로 줄이기   |
| `dontAsk`           | Don't ask    | 미리 허용한 도구만. 물어야 할 호출은 모두 거부                        | 허용 목록이 고정된 CI       |
| `bypassPermissions` | Bypass       | 거의 모두(어떤 모드도 자동 승인하지 않는 동작 제외). deny는 계속 적용 | 격리된 컨테이너·VM          |

- **시작 모드 결정 순서**: `--permission-mode`(또는 `--dangerously-skip-permissions`) → 설정 파일의 `permissions.defaultMode` → 내장 기본값. 프로젝트 설정 파일에 적은 `auto`·`bypassPermissions`는 무시됩니다.
- **내장 기본값**: 터미널·VS Code 확장은 v2.1.283 이상에서 `auto`입니다. 설정 파일이 `disableAutoMode`를 `"disable"`로 두었거나 `claude -p`·SDK로 실행하면 `default`입니다. `auto`가 골라졌어도 그 세션에서 auto를 쓸 수 없으면 Manual로 시작합니다. CLI는 `default` 대신 `manual`이라는 별칭도 받습니다.
- **`Shift+Tab` 순환**: `default` → `acceptEdits` → `plan` 순서이고, 켜 둔 경우 그 뒤에 `bypassPermissions`, 마지막에 `auto`가 옵니다. `dontAsk`는 순환에 없습니다. auto에서 처음 누르면 `default`로 갑니다.
- **`bypassPermissions` 진입**: `--permission-mode bypassPermissions`, `--dangerously-skip-permissions`, `--allow-dangerously-skip-permissions`(순환에만 추가) 또는 `defaultMode`로 켠 세션에서만 고를 수 있습니다. 이 모드에서는 allow 규칙이 의미가 없고 deny는 계속 막습니다.
- **plan 모드의 명령**: auto를 쓸 수 있고 `useAutoModeDuringPlan`이 켜져 있으면(기본) 계획 중의 쉘 명령도 분류기가 검토합니다. 그렇지 않으면 내장 읽기 전용 목록 밖의 명령은 확인 창을 띄웁니다.
- **`claude -p`·SDK**: v2.1.302 이상에서 모드를 정하지 않으면 `default`로 시작하고, 확인이 필요한 호출은 `--allowedTools`·hook·`canUseTool`·`--permission-prompt-tool`로 허용하지 않는 한 거부됩니다.
- **`--restricted`**(v2.1.248 이상): bypass를 거부하고, 분류기가 보호 경로 쓰기를 승인하지 못하게 합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 3. 권한 규칙

규칙은 `permissions.allow`·`ask`·`deny` 배열에 `도구` 또는 `도구(지정자)` 형식으로 적습니다. 평가 순서는 deny → ask → allow이며 처음 일치한 것이 결과입니다. 규칙이 더 구체적이라고 순서가 바뀌지 않으므로, 넓은 deny(`Bash(aws *)`)는 좁은 allow(`Bash(aws s3 ls)`)보다 앞섭니다.

| 도구       | 지정자 예                                         | 비고                                                              |
|------------|---------------------------------------------------|-------------------------------------------------------------------|
| Bash       | `Bash(npm run build)`, `Bash(git log *)`          | 명령 글자를 비교. `&&`·`;`·`\|`로 이은 명령은 부분마다 판단       |
| Read, Edit | `Read(./.env)`, `Edit(/src/**)`, `Read(//etc/**)` | gitignore 문법. `//`는 절대 경로, `~/`는 홈, `/`는 설정 파일 기준 |
| WebFetch   | `WebFetch(domain:example.com)`                    | `domain:*.example.com`은 하위 도메인만                            |
| MCP        | `mcp__서버__도구`, `mcp__서버`                    | 서버 이름만 쓰면 그 서버의 모든 도구                              |
| Agent      | `Agent(Explore)`                                  | subagent 실행 허용·거부                                           |

- 규칙의 자세한 문법, 함정(`:*`, 옵션 위치, `+` refspec), 업무별 deny·ask·allow 후보는 [Claude Code 설정 파일 가이드](claude_code_settings_guide.md#4-권한-규칙-문법)에 있습니다.
- 공유 프로젝트 파일의 allow와 `additionalDirectories`는 폴더 신뢰를 수락한 뒤에 적용되고, deny와 ask는 바로 적용됩니다.
- 확인 창에서 "Yes, and don't ask again"을 고르면 allow 규칙이 Git 루트의 `.claude/settings.local.json`에 저장됩니다. 이 파일의 allow는 프로젝트·관리 설정의 ask보다 앞서지 못합니다.
- `/permissions`에서 규칙과 그 규칙이 들어 있는 파일을 볼 수 있고, **Recently blocked**·**Auto mode** 탭이 있습니다. 바꾼 규칙은 다음 도구 호출부터 적용됩니다.

🟡 Bash 규칙은 보안 경계가 아닙니다. `Bash(curl *)` deny는 `/usr/bin/curl`이나 `sh -c 'curl …'`을 막지 못합니다. 실수 방지용으로 쓰고, 실제 차단은 sandbox·네트워크 정책·원격 저장소 보호에 둡니다.

[⬆ 목차로 돌아가기](#목차)

---

## 4. 보호 경로

설정·버전 관리·쉘 시작 파일처럼 바뀌면 다음 실행에 영향을 주는 경로는 따로 보호합니다.

| 종류 | 예                                                                                                     |
|------|--------------------------------------------------------------------------------------------------------|
| 폴더 | `.git`, `.claude`(작업 트리·계획 파일·메모리 일부 제외), `.vscode`, `.idea`, `.husky`, `.devcontainer` |
| 파일 | `.gitconfig`, `.gitmodules`, `.bashrc`·`.zshrc`·`.profile`, `.npmrc`, `.mcp.json`, `.claude.json`      |

| 모드                     | 보호 경로 쓰기 |
|--------------------------|----------------|
| `default`, `acceptEdits` | 확인 창        |
| `auto`                   | 분류기 검토    |
| `dontAsk`                | 거부           |
| `bypassPermissions`      | 허용           |

- `Edit(.claude/**)` 같은 allow 규칙은 보호 경로를 미리 승인하지 않습니다.
- 중요한 경로를 지우는 `rm`은 어떤 allow 규칙으로도 자동 승인되지 않습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 5. 작업 폴더 경계

- 기본 작업 폴더는 Claude Code를 시작한 폴더입니다. `--add-dir`, `/add-dir`, `permissions.additionalDirectories`로 넓힙니다.
- `acceptEdits`의 자동 편집 허용은 작업 폴더와 추가 폴더 안에서만 적용됩니다.
- `blockReadsOutsideWorkingDirectories`(v2.1.257 이상)와 `blockWritesOutsideWorkingDirectories`(v2.1.314 이상)를 켜면 작업 폴더 밖 읽기·쓰기를 막습니다. 이 두 키는 관리 설정이 `false`여도 어느 층에서 켜든 적용됩니다.

🟡 작업 폴더 경계는 Claude Code 도구에 대한 경계입니다. 승인한 Bash 명령은 사용자 계정이 쓸 수 있는 곳이면 어디든 쓸 수 있으므로, 운영체제 수준 제한은 sandbox로 겁니다.

[⬆ 목차로 돌아가기](#목차)

---

## 6. hook 결정

`PreToolUse` hook은 도구 호출 전에 실행되어 결정을 돌려줄 수 있습니다.

| 값      | 효과                                                                                              |
|---------|---------------------------------------------------------------------------------------------------|
| `allow` | 확인 창 없이 진행(어떤 모드도 자동 승인하지 않는 동작은 예외). auto에서는 분류기를 건너뛸 수 있음 |
| `deny`  | 호출을 막고 이유를 Claude에게 전달                                                                |
| `ask`   | 확인 창을 띄움. auto에서도 분류기가 아니라 사람에게 물음                                          |
| `defer` | `claude -p`에서 도구 호출 하나일 때만. 차례를 끝내고 나중에 이어서 실행                           |

- 여러 hook의 결과가 다르면 deny → defer → ask → allow 순서로 앞선 것이 이깁니다.
- hook이 `allow`를 줘도 일치하는 deny 규칙은 막고, 일치하는 ask 규칙은 확인 창을 띄웁니다.
- 종료 코드 2는 거부이며 stderr가 이유가 됩니다. 시간 초과나 실행 실패는 기본으로 막지 않으므로, 막아야 하면 `onFailure: "block"`(v2.1.295 이상)을 씁니다.
- `PermissionRequest` hook은 확인 창이 뜰 차례에 실행되어 허용·거부를 대신 정합니다. `PermissionDenied` hook은 auto 차단 때 실행됩니다.
- hook 실패 처리와 배포 방식은 [Claude Code 설정 파일 가이드](claude_code_settings_guide.md#8-hook-실패-시-동작)에 있습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 7. sandbox

sandbox는 Bash 명령과 그 명령이 띄운 프로그램을 운영체제 수준에서 가둡니다. 권한 규칙과 모드가 "실행할지"를 정하고, sandbox는 "실행 중에 어디까지 쓰고 어디로 접속할지"를 제한합니다.

| 항목        | 내용                                                                                                               |
|-------------|--------------------------------------------------------------------------------------------------------------------|
| 대상        | Bash·PowerShell·Monitor 도구와 그 하위 프로세스, subagent 포함                                                     |
| 대상 아님   | Read·Edit·Write·WebFetch 같은 내장 도구(권한 규칙을 따름), hook, 로컬 MCP 서버, statusLine                         |
| 필요 조건   | Linux·WSL2는 `bubblewrap`과 `socat` 설치. macOS는 설치 불필요. Windows는 WSL2에서만                                |
| 파일 시스템 | 작업 폴더와 임시 폴더 등에 쓰기 허용. 읽기는 대부분 허용                                                           |
| 자격증명    | v2.1.341 이상은 `~/.ssh`(공개 키 등 제외), `~/.aws`, `~/.config/gcloud`, `~/.azure`, `~/.gnupg` 등을 기본으로 숨김 |
| 네트워크    | 프록시가 허용·거부 도메인을 확인. 허용 목록은 비어 있는 상태로 시작                                                |

| 모드                     | 새 호스트 접속 요청                           |
|--------------------------|-----------------------------------------------|
| `default`, `acceptEdits` | 사용자에게 물음                               |
| `auto`                   | Claude가 접속할 호스트를 밝히고 분류기가 검토 |
| `dontAsk`                | 거부                                          |
| `bypassPermissions`      | 접속                                          |

- sandbox 안에서 막힌 명령은 기본으로 sandbox 밖에서 다시 시도할 수 있고, Manual 모드에서는 "unsandboxed" 확인 창이 뜹니다. `sandbox.allowUnsandboxedCommands`를 `false`로 두면 이 재시도를 막습니다.
- "Sandbox commands, with auto-allow" 방식은 sandbox 안 명령을 확인 없이 실행합니다. v2.1.345 이상에서는 auto 모드에서 이 자동 허용을 쓰지 않습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 8. 관리 설정

조직 관리자가 배포하는 설정이며 모든 층 가운데 가장 앞섭니다. 우선순위는 관리 설정 → 명령줄(`--settings`) → 개인 프로젝트 파일 → 공유 프로젝트 파일 → 사용자 파일입니다.

| 운영체제   | 파일 위치                                                       |
|------------|-----------------------------------------------------------------|
| Linux, WSL | `/etc/claude-code/managed-settings.json`                        |
| macOS      | `/Library/Application Support/ClaudeCode/managed-settings.json` |
| Windows    | `C:\Program Files\ClaudeCode\managed-settings.json`             |

| 키                                         | 효과                                             |
|--------------------------------------------|--------------------------------------------------|
| `allowManagedPermissionRulesOnly`          | 권한 규칙을 관리 설정에서만 받음                 |
| `allowManagedHooksOnly`                    | 관리 설정 hook만 실행(강제 활성화된 plugin 제외) |
| `allowManagedMcpServersOnly`               | 관리 설정의 MCP 서버 목록만 인정                 |
| `permissions.disableBypassPermissionsMode` | `"disable"`이면 bypass 진입 거부                 |
| `disableAutoMode`                          | `"disable"`이면 auto 모드 제거                   |

- 같은 폴더의 `managed-settings.d/*.json`은 기본 파일 뒤에 이름 순서로 합쳐집니다. 서버 관리 설정, macOS MDM 프로필, Windows 레지스트리 정책으로도 배포할 수 있습니다.
- `/status`의 **Setting sources**에서 관리 설정이 적용됐는지 확인합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 9. 신뢰 확인과 프롬프트 주입

- **폴더 신뢰 확인**: 대화형 세션은 처음 여는 폴더에서 신뢰 여부를 묻습니다. 프로젝트 MCP 서버는 따로 승인을 받습니다. `claude -p`는 둘 다 묻지 않으므로 신뢰하지 않은 저장소에서는 프로젝트 설정을 읽지 않게 실행합니다([설정 파일 가이드](claude_code_settings_guide.md#7-안전-설정)).
- **네트워크 명령**: Manual 모드에서 `curl`·`wget`은 기본으로 확인 창을 띄웁니다. 기본 차단 목록이 있는 것은 아니며, 막으려면 deny 규칙을 둡니다.
- **일치하지 않으면 확인**: Manual 모드에서 규칙에 일치하지 않는 명령과 분석할 수 없는 명령은 확인을 받습니다.
- **WebFetch**: 대부분의 페이지는 별도 모델 호출이 먼저 읽고 Claude는 그 답을 받습니다. 페이지 원문의 지시가 그대로 전달되는 것을 줄입니다.
- **권장 습관**: 제안된 명령을 읽고 승인하기, 신뢰하지 않은 내용을 바로 파이프로 넘기지 않기, 중요한 파일 변경 확인하기, 외부 웹 서비스를 다룰 때는 VM 쓰기.

[⬆ 목차로 돌아가기](#목차)

---

## 10. 확인 범위

| 항목                                                     | 확인 방법                                                 |
|----------------------------------------------------------|-----------------------------------------------------------|
| 모드별 동작, 시작 모드 순서, `Shift+Tab` 순환, `-p` 동작 | 공식 문서 permission-modes 원문                           |
| 규칙 평가 순서, 도구별 지정자, 작업 폴더 키              | 공식 문서 permissions 원문                                |
| sandbox 대상·조건·자격증명 숨김·모드별 접속              | 공식 문서 sandboxing·sandbox-reference·sandbox-setup 원문 |
| 관리 설정 위치와 키, 우선순위                            | 공식 문서 managed-settings·settings 원문                  |
| hook 결정 값과 우선순위                                  | 공식 문서 hooks 요약 대조                                 |
| 보호 경로 목록                                           | 공식 문서 permission-modes 요약 대조(전체 목록 아님)      |
| 설정 예시의 실제 동작                                    | 미실행                                                    |

[⬆ 목차로 돌아가기](#목차)

---

## 함께 보기

- [Claude Code auto 모드 분류기](claude_code_auto_mode_classifier.md) — 분류기 판단 순서, 기본 차단·허용, `autoMode` 설정
- [Claude Code 권한 설정 가이드](claude_code_permissions_guide.md) — 상황별 설정 순서와 막혔을 때 원인 구분
- [Claude Code 설정 파일](claude_code_settings_guide.md) — 설정 층, 규칙 문법, deny·ask·allow 후보, hook 실패 동작
- [Claude Code 공통 개념](claude_code_concepts.md) — 권한 모드 요약

---

## 참고 자료

- Claude Code Docs: [Choose a permission mode](https://code.claude.com/docs/en/permission-modes.md) — ★★★☆☆ (확인일 2026-12-21)
- Claude Code Docs: [Configure permissions](https://code.claude.com/docs/en/permissions.md) — ★★★☆☆ (확인일 2026-12-14)
- Claude Code Docs: [Sandboxing](https://code.claude.com/docs/en/sandboxing.md) · [Sandbox reference](https://code.claude.com/docs/en/sandbox-reference.md) · [Set up sandboxing](https://code.claude.com/docs/en/sandbox-setup.md) — ★★★☆☆
- Claude Code Docs: [Managed settings](https://code.claude.com/docs/en/managed-settings.md) · [Settings](https://code.claude.com/docs/en/settings.md) — ★★★☆☆
- Claude Code Docs: [Hooks reference](https://code.claude.com/docs/en/hooks.md) · [Security](https://code.claude.com/docs/en/security.md) — ★★★☆☆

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

**마지막 업데이트**: 2026-12-21

© 2026 siasia86. Licensed under CC BY 4.0.
