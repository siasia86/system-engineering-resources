# Claude Code 권한 설정 가이드
<!-- reference: _reference/claude_code_official_notes.md -->

Claude Code의 권한을 상황에 맞게 설정하는 순서를 정리합니다. 기본 모드 고정, 권한 규칙 추가, auto 모드 설정, sandbox, hook 검사, 조직 관리 설정, 비대화형 실행 순서로 다루고, 작업이 막혔을 때 어느 장치가 막았는지 구분하는 방법을 함께 적습니다. 각 장치의 동작 원리는 [권한 개념](claude_code_permissions_concepts.md)과 [auto 모드 분류기](claude_code_auto_mode_classifier.md)에 있습니다.

- 기준: 공식 문서 [Choose a permission mode](https://code.claude.com/docs/en/permission-modes.md), [Configure auto mode](https://code.claude.com/docs/en/auto-mode-config.md), [Configure permissions](https://code.claude.com/docs/en/permissions.md), [Set up sandboxing](https://code.claude.com/docs/en/sandbox-setup.md), [Hooks reference](https://code.claude.com/docs/en/hooks.md)(확인일 2026-12-14)
- 예제 시험: `claude auto-mode defaults`·`--help`만 Claude Code 2.1.323에서 실행했습니다. 설정 파일·hook·sandbox 예시는 사용자 설정을 바꾸므로 실행하지 않았습니다

## 목차

| 섹션                                                                                                               |
|--------------------------------------------------------------------------------------------------------------------|
| [1. 상황별 구성](#1-상황별-구성) / [2. 기본 모드 정하기](#2-기본-모드-정하기) / [3. 규칙 추가](#3-규칙-추가)       |
| [4. auto 모드 설정](#4-auto-모드-설정) / [5. sandbox 켜기](#5-sandbox-켜기) / [6. hook으로 검사](#6-hook으로-검사) |
| [7. 조직 관리 설정](#7-조직-관리-설정) / [8. 비대화형 실행](#8-비대화형-실행) / [9. 막혔을 때](#9-막혔을-때)       |
| [10. 확인 범위](#10-확인-범위)                                                                                     |

---

## 1. 상황별 구성

| 상황                        | 모드                | 더할 것                                                    |
|-----------------------------|---------------------|------------------------------------------------------------|
| 처음 쓰는 저장소, 운영 서버 | `default`           | 자격증명 읽기 deny                                         |
| 개인 개발, 긴 작업          | `auto`              | `autoMode.environment`에 신뢰 저장소·도메인, 위험 명령 ask |
| 검토하며 수정 반복          | `acceptEdits`       | 테스트·빌드 명령 좁은 allow                                |
| 변경 전 설계 검토           | `plan`              | 없음                                                       |
| CI·자동화                   | `dontAsk`           | 필요한 도구만 allow, `--bare` 또는 사용자 설정만 읽기      |
| 격리된 컨테이너·VM          | `bypassPermissions` | 네트워크 제한, 버리는 환경                                 |
| 회사 전체                   | 사용자 선택         | 관리 설정으로 deny·bypass 금지·hook 고정                   |

- 위험 작업이 일상인 업무(branch 정리, 파일 삭제, 인프라 시험)는 deny를 넓게 걸면 작업이 멈춥니다. 처음에는 ask로 두고, 한 번도 승인하지 않는 명령만 deny로 옮깁니다.
- 반드시 지켜야 하는 경계(예: 원격 push 금지)는 대화나 `CLAUDE.md`가 아니라 규칙이나 hook으로 둡니다. 대화 속 지시는 문맥 요약 때 사라질 수 있습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 2. 기본 모드 정하기

세션마다 정할 때는 시작 옵션을 씁니다.

```bash
claude --permission-mode default
claude --permission-mode plan
```

항상 같은 모드로 시작하려면 사용자 설정(`~/.claude/settings.json`)에 적습니다.

```json
{
  "permissions": {
    "defaultMode": "default"
  }
}
```

- 프로젝트 설정 파일에 `auto`나 `bypassPermissions`를 적으면 무시됩니다. 저장소가 스스로 확인을 끄지 못하게 하기 위한 것입니다.
- 아무 것도 정하지 않으면 터미널·VS Code 확장은 v2.1.283 이상에서 `auto`로 시작합니다(auto를 쓸 수 없는 세션은 Manual). 항상 확인 창을 보려면 위처럼 `"defaultMode": "default"`를 명시합니다. `claude -p`·SDK는 지정하지 않으면 `default`입니다.
- 세션 중에는 `Shift+Tab`으로 바꾸고, 상태 표시줄의 `⏸ manual mode on`, `⏵⏵ auto mode on` 같은 문구로 현재 모드를 확인합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 3. 규칙 추가

1. 세션에서 `/permissions`를 열어 지금 적용 중인 규칙과 그 규칙이 들어 있는 파일을 봅니다.
2. 규칙을 넣을 파일을 고릅니다. 모든 프로젝트는 `~/.claude/settings.json`, 이 저장소만은 `.claude/settings.local.json`(개인), 팀 공유는 `.claude/settings.json`입니다.
3. 아래처럼 적고 다음 도구 호출부터 적용되는지 `/permissions`에서 확인합니다.

```json
{
  "permissions": {
    "deny": [
      "Read(./.env)",
      "Read(./.env.*)",
      "Read(~/.ssh/**)"
    ],
    "ask": [
      "Bash(git push *)",
      "Bash(rm -rf *)"
    ],
    "allow": [
      "Bash(npm test)",
      "Bash(npm run build)"
    ]
  }
}
```

- 평가 순서는 deny → ask → allow입니다. 다른 층의 deny는 내 파일의 allow로 풀리지 않으므로, 막혀서 풀어야 하면 deny가 들어 있는 파일에서 지웁니다.
- auto 모드에서는 `Bash(*)`·`Bash(python*)` 같은 넓은 allow가 멈춥니다. allow는 `Bash(npm test)`처럼 좁게 씁니다.
- 업무별 deny·ask·allow 후보와 문법 함정은 [설정 파일 가이드](claude_code_settings_guide.md#5-deny와-ask-후보)에 있습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 4. auto 모드 설정

auto 모드의 규칙은 사용자 설정, 관리 설정, `--settings`에서만 읽습니다. 프로젝트 파일에 넣으면 무시됩니다.

1. 기본 규칙을 확인합니다.

```bash
claude auto-mode defaults                    # 기본 규칙 전체(JSON)
claude auto-mode defaults --label 'Git Push' # 이름이 Git Push로 시작하는 규칙
claude auto-mode config                      # 지금 적용되는 규칙
```

2. 신뢰 경계를 `~/.claude/settings.json`에 적습니다. `"$defaults"`를 넣어야 기본 항목이 유지됩니다.

```json
{
  "autoMode": {
    "environment": [
      "$defaults",
      "Trusted repo: github.com/example-org/* (source control for all company code)",
      "Trusted internal domains: *.corp.example.com",
      "Trusted cloud buckets: s3://example-build-artifacts"
    ],
    "soft_deny": [
      "$defaults",
      "Running database migrations against any host whose name contains 'prod'"
    ]
  }
}
```

3. 직접 쓴 규칙을 점검합니다.

```bash
claude auto-mode critique
```

4. 처음으로 되돌리려면 `claude auto-mode reset`을 씁니다. 사용자 설정의 `autoMode`만 지웁니다.

- 규칙은 명령 패턴이 아니라 문장으로 씁니다. 분류기가 "무엇을, 어디에, 왜"를 읽고 판단합니다.
- 세션 안에서는 `/permissions` → **Auto mode** 탭으로 보고, `/auto-mode-setup`으로 `environment` 초안을 만들 수 있습니다.
- 모든 쉘 명령을 분류기에 보내려면 `"classifyAllShell": true`를 `autoMode` 안에 둡니다. Bash allow 규칙이 auto에서 멈춥니다.
- 조직에서 auto를 끄려면 관리 설정에 `"disableAutoMode": "disable"`을 둡니다.

[⬆ 목차로 돌아가기](#목차)

---

## 5. sandbox 켜기

1. Linux·WSL2라면 필요한 패키지를 설치합니다. Ubuntu에서는 AppArmor가 bubblewrap을 막을 수 있습니다.

```bash
sudo apt-get install bubblewrap socat
```

2. 세션에서 `/sandbox`를 열고 **Mode** 탭에서 "Sandbox commands, with regular permissions"를 고릅니다. 설정은 프로젝트의 `.claude/settings.local.json`에 저장되고 `✓ Sandbox enabled with regular bash permissions`가 표시됩니다.
3. 접속할 도메인과 추가 쓰기 경로를 설정 파일에 적습니다.

```json
{
  "sandbox": {
    "enabled": true,
    "network": {
      "allowedDomains": ["registry.npmjs.org", "*.example.com"]
    },
    "filesystem": {
      "allowWrite": ["~/.cache/pip"]
    },
    "excludedCommands": ["docker compose *"]
  }
}
```

- `excludedCommands`의 명령은 sandbox 밖에서 실행됩니다. Docker처럼 sandbox 안에서 동작하지 않는 명령만 넣습니다.
- `sandbox.network.strictAllowlist`를 `true`로 두면 목록에 없는 호스트를 묻지 않고 거부합니다. `sandbox.allowUnsandboxedCommands`를 `false`로 두면 sandbox 밖 재시도를 막습니다.
- sandbox를 쓸 수 없을 때 시작을 거부하려면 `sandbox.failIfUnavailable`을 `true`로 둡니다.

[⬆ 목차로 돌아가기](#목차)

---

## 6. hook으로 검사

명령 글자 비교로 부족한 검사(예: 운영 환경 이름이 들어간 명령)는 `PreToolUse` hook으로 합니다. 아래는 개인 설정 예시입니다.

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          { "type": "command", "command": "~/.claude/hooks/block-prod.sh" }
        ]
      }
    ]
  }
}
```

```bash
#!/usr/bin/env bash
# ~/.claude/hooks/block-prod.sh : 'prod'가 들어간 kubectl·terraform 명령은 확인 창으로 보냄
set -euo pipefail
cmd=$(jq -r '.tool_input.command // ""')
if grep -Eq '(kubectl|terraform).*prod' <<<"$cmd"; then
  jq -n '{hookSpecificOutput: {hookEventName: "PreToolUse",
          permissionDecision: "ask",
          permissionDecisionReason: "운영 환경 대상 명령입니다"}}'
fi
exit 0
```

- 결정 값은 `allow`·`deny`·`ask`·`defer`입니다. `deny`는 이유를 Claude에게, `ask`는 이유를 확인 창에 보여 줍니다.
- hook 실행이 실패하거나 시간이 초과되면 기본으로 막지 않습니다. 막아야 하는 검사는 `onFailure: "block"`(v2.1.295 이상)을 더합니다.
- script에 실행 권한(`chmod +x`)과 `jq`가 필요합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 7. 조직 관리 설정

Linux 서버라면 `/etc/claude-code/managed-settings.json`에 둡니다(root 소유, 일반 사용자 쓰기 불가).

```json
{
  "permissions": {
    "deny": ["Read(./.env)", "Read(./secrets/**)"],
    "disableBypassPermissionsMode": "disable"
  },
  "allowManagedPermissionRulesOnly": true
}
```

- `allowManagedPermissionRulesOnly`를 켜면 사용자·프로젝트 파일의 규칙은 무시되고 관리 설정의 규칙만 적용됩니다. 개발자가 allow를 더할 수 없으므로, 필요한 allow도 관리 설정에 함께 넣습니다.
- 조직 hook만 실행하려면 `allowManagedHooksOnly`, auto를 끄려면 `disableAutoMode: "disable"`을 더합니다.
- 적용 확인: `/status`의 **Setting sources**에 관리 설정이 보이는지, `/permissions`에서 규칙 출처가 관리 설정인지 봅니다.

[⬆ 목차로 돌아가기](#목차)

---

## 8. 비대화형 실행

`claude -p`는 확인 창을 띄울 사람이 없습니다. 허용할 도구를 미리 정하고 나머지는 거부되게 합니다.

```bash
claude -p "테스트를 실행하고 실패 원인을 요약해 줘" \
  --permission-mode dontAsk \
  --allowedTools "Read" "Bash(npm test)"
```

- v2.1.302 이상에서 모드를 정하지 않은 `-p`는 `default`로 시작하고, 확인이 필요한 호출은 거부됩니다.
- `-p`는 폴더 신뢰 확인을 하지 않으므로 신뢰하지 않은 저장소에서는 `--bare`나 `--setting-sources user`로 저장소의 hook·설정을 읽지 않게 합니다.
- auto 모드로 `-p`를 돌리면 연속 차단 기준을 넘어도 멈추지 않고, 막힌 동작은 `PermissionRequest` hook이 허용할 때만 실행됩니다.

[⬆ 목차로 돌아가기](#목차)

---

## 9. 막혔을 때

먼저 어느 장치가 막았는지 메시지로 구분합니다.

| 메시지·현상                                      | 막은 장치                | 확인·조치                                                                     |
|--------------------------------------------------|--------------------------|-------------------------------------------------------------------------------|
| `Blocked by auto mode`, `Auto mode: [분류 이름]` | auto 분류기              | `/permissions` → Recently blocked, 지시를 구체적으로 다시, `autoMode` 조정    |
| 확인 창 없이 바로 거부, 규칙 이름이 보임         | deny 규칙                | `/permissions`에서 규칙과 출처 파일 확인                                      |
| hook이 준 이유 문장이 보임                       | `PreToolUse` hook        | 해당 hook script와 설정 확인, `claude --debug`                                |
| 확인 창 제목에 unsandboxed, 쓰기·접속 실패       | sandbox                  | `/sandbox`의 Config 탭, `allowWrite`·`allowedDomains`                         |
| 물어야 할 호출이 모두 거부                       | `dontAsk` 모드 또는 `-p` | `--allowedTools`나 allow 규칙 추가                                            |
| 모드 선택지가 없음                               | 관리 설정                | `/status`의 Setting sources, `disableAutoMode`·`disableBypassPermissionsMode` |

- **분류기 차단 이유의 이름**: 대괄호 안 이름은 기본 규칙 이름과 1:1로 맞지 않을 수 있습니다(예: `[Destructive or Unwanted Actions]`). 정확한 원인 규칙은 알려 주지 않으므로, 원인을 말할 때는 추정이라고 밝힙니다.
- **기본 허용 동작이 막힐 때**: `CLAUDE.md`나 이전 대화에 "말할 때만 하라" 같은 경계가 있으면, 기본 허용 동작도 그 지시가 없는 차례에는 막힐 수 있습니다. 이번 메시지에 그 동작을 직접 적어 다시 요청합니다.
- **연속 차단**: 3번 연속 또는 20번 차단되면 auto가 멈추고 확인 창 방식으로 바뀝니다. 확인 창에 뜬 동작을 승인하면 auto가 다시 이어집니다.

🟡 막힌 동작을 다른 명령 형태로 돌려 실행하게 하지 않습니다. 분류기 기본 규칙(Auto-Mode Bypass)은 이를 우회로 보고 막으며, 사람이 확인하고 직접 승인하는 것이 맞는 경로입니다.

[⬆ 목차로 돌아가기](#목차)

---

## 10. 확인 범위

| 항목                                                  | 확인 방법                                              |
|-------------------------------------------------------|--------------------------------------------------------|
| 모드 옵션, `defaultMode`, 프로젝트 파일 무시 조건     | 공식 문서 permission-modes 원문                        |
| `autoMode` 키와 읽는 층, `claude auto-mode` 하위 명령 | 공식 문서 auto-mode-config 원문, 로컬 2.1.323 `--help` |
| 규칙 평가 순서, 저장 위치                             | 공식 문서 permissions·settings 원문                    |
| sandbox 설치 패키지, `/sandbox` 탭, 설정 키           | 공식 문서 sandbox-setup·sandbox-reference 원문         |
| 관리 설정 위치와 예시 파일                            | 공식 문서 managed-settings 원문                        |
| hook 결정 값, `onFailure`                             | 공식 문서 hooks 요약 대조                              |
| 설정·hook·sandbox 예시의 실제 동작                    | 미실행                                                 |

[⬆ 목차로 돌아가기](#목차)

---

## 함께 보기

- [Claude Code 권한 개념](claude_code_permissions_concepts.md) — 결정 흐름, 모드, 규칙, 보호 경로, sandbox, 관리 설정
- [Claude Code auto 모드 분류기](claude_code_auto_mode_classifier.md) — 판단 순서, 기본 차단·허용, 사용자 의도
- [Claude Code 설정 파일](claude_code_settings_guide.md) — 설정 층과 우선순위, 규칙 후보, hook 배포

---

## 참고 자료

- Claude Code Docs: [Choose a permission mode](https://code.claude.com/docs/en/permission-modes.md) — ★★★☆☆ (확인일 2026-12-21)
- Claude Code Docs: [Configure auto mode](https://code.claude.com/docs/en/auto-mode-config.md) — ★★★☆☆ (확인일 2026-12-14)
- Claude Code Docs: [Configure permissions](https://code.claude.com/docs/en/permissions.md) — ★★★☆☆
- Claude Code Docs: [Set up sandboxing](https://code.claude.com/docs/en/sandbox-setup.md) · [Sandbox reference](https://code.claude.com/docs/en/sandbox-reference.md) — ★★★☆☆
- Claude Code Docs: [Managed settings](https://code.claude.com/docs/en/managed-settings.md) · [Hooks reference](https://code.claude.com/docs/en/hooks.md) — ★★★☆☆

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
