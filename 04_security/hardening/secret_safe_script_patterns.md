# 스크립트의 비밀 값 처리
<!-- reference: _reference/local_credential_storage_official_notes.md -->

Bash·PowerShell 스크립트가 비밀번호·토큰을 다룰 때 명령줄 인자, 환경 변수, 명령 기록, 로그, 프로세스 목록에 값이 남지 않게 하는 방식과 피해야 할 방식을 정리합니다. man 페이지와 공식 문서 기준(2026-12-01 확인)이며, 예시는 형식만 확인했습니다. 값을 어디에 보관할지는 [로컬 자격증명 보호 저장 개요](local_credential_protected_storage.md)에서 다룹니다.

## 목차

| 섹션                                                                                          |
|-----------------------------------------------------------------------------------------------|
| [1. 값이 새는 경로](#1-값이-새는-경로) / [2. 피할 방식과 바꿀 방식](#2-피할-방식과-바꿀-방식) |
| [3. Bash 패턴](#3-bash-패턴) / [4. PowerShell 패턴](#4-powershell-패턴)                       |
| [5. CI에서의 마스킹](#5-ci에서의-마스킹) / [6. commit 전 검사](#6-commit-전-검사)             |
| [7. 노출되었을 때](#7-노출되었을-때) / [8. 점검표](#8-점검표)                                 |

---

## 1. 값이 새는 경로

| 경로           | 누가 볼 수 있나                                                  | 근거                                                                   |
|----------------|------------------------------------------------------------------|------------------------------------------------------------------------|
| 명령줄 인자    | Linux 기본 설정에서 다른 사용자도 `ps`·`/proc/<pid>/cmdline`으로 | proc(5) `hidepid=0`: "Everybody may access all /proc/pid directories." |
| Windows 명령줄 | 프로세스 조회(`Win32_Process.CommandLine`), 감사 이벤트 4688     | 정책 "Include command line in process creation events"를 켜면 기록     |
| 환경 변수      | 같은 사용자·root(`/proc/<pid>/environ`), 자식 프로세스 전체      | OWASP: "may be included in logs or system dumps"                       |
| 쉘 기록        | `~/.bash_history`, PSReadLine 기록 파일                          | 입력한 명령 그대로 저장                                                |
| 디버그 출력    | `set -x` 출력, `Start-Transcript`, Script Block Logging(4104)    | 확장된 값이 그대로 기록                                                |
| 임시 파일      | 권한이 넓게 만들어진 파일                                        | umask에 따름                                                           |

- curl 매뉴얼도 같은 점을 경고합니다: "On systems where it works, curl hides the given option argument from process listings. This is not enough to protect credentials ... as they still are visible for a moment before being cleared."
- Linux에서 `/proc`을 `hidepid=1` 이상으로 마운트하면 다른 사용자의 프로세스 명령줄을 볼 수 없게 됩니다. 다만 같은 사용자와 root는 계속 볼 수 있으므로, 인자로 넘기지 않는 것이 기본입니다.

[⬆ 목차로 돌아가기](#목차)

---

## 2. 피할 방식과 바꿀 방식

| 피할 방식                                    | 바꿀 방식                                                   |
|----------------------------------------------|-------------------------------------------------------------|
| `tool --password "$PW"`                      | 표준 입력(`--password-stdin`), 파일 경로(`--password-file`) |
| 쉘 시작 파일(`.bashrc`)에 비밀 값을 `export` | 필요한 명령에서만 보호 저장소에서 읽어 표준 입력으로 전달   |
| `echo "$TOKEN" \| tool`을 대화형으로 입력    | `read -rs`로 입력받거나 보호 저장소에서 바로 파이프         |
| 스크립트 안에 상수로 적기                    | 보호 저장소 이름만 적고 실행 시 조회                        |
| `set -x`를 켠 채 비밀 처리                   | 비밀 처리 구간만 `set +x`                                   |
| `> 파일`로 만든 뒤 `chmod`                   | `umask 077` 안에서 `mktemp`로 생성, 끝나면 `trap`으로 삭제  |

- 공식 근거: Docker "Using STDIN prevents the password from ending up in the shell's history, or log-files." / GitHub Actions "Avoid passing secrets between processes from the command line, whenever possible."
- 도구가 표준 입력·파일을 지원하지 않으면, 그 도구가 비밀 값을 어디서 읽는지(설정 파일, 전용 환경 변수) 문서를 확인하고 범위가 가장 좁은 방법을 씁니다.

[⬆ 목차로 돌아가기](#목차)

---

## 3. Bash 패턴

```bash
#!/usr/bin/env bash
set -euo pipefail

# 1) 사람에게 입력받기: 화면에 표시하지 않음 (-s), 백슬래시 해석 안 함 (-r)
read -rsp 'registry token: ' token; echo

# 2) 표준 입력으로 넘기기: 명령줄·기록에 남지 않음
printf '%s' "$token" | docker login -u ci-user --password-stdin registry.example.com
unset token

# 3) 보호 저장소에서 바로 파이프 (변수에 담지 않음)
pass show test/registry | docker login -u ci-user --password-stdin registry.example.com

# 4) curl: 인증 정보를 설정 파일 형식으로 표준 입력에 전달
api_user=ci-user   # 사용자 이름은 비밀이 아님
printf 'user = "%s:%s"\n' "$api_user" "$(pass show test/api)" | curl -sS -K - https://api.example.com/v1/items

# 5) 임시 파일이 꼭 필요하면 소유자 전용으로 만들고 반드시 지움
umask 077
tmp=$(mktemp)
trap 'rm -f "$tmp"' EXIT
```

- `printf`는 Bash 내장 명령이라 별도 프로세스가 생기지 않아 `ps`에 나타나지 않습니다. 외부 `echo`(`/bin/echo`)를 쓰지 않습니다.
- `set -x`는 "the expanded value ... and its expanded arguments"를 출력하므로 비밀 처리 구간 앞뒤로 `set +x`·`set -x`를 둡니다.
- 대화형 쉘에서 어쩔 수 없이 값을 입력하면 `HISTCONTROL=ignorespace`(또는 `ignoreboth`)를 켜고 명령 앞에 공백을 둡니다. 원문: "lines which begin with a space character are not saved in the history list."
- 값을 보관하는 쪽은 [Linux 자격증명 보호 저장](linux_credential_storage.md)을 함께 봅니다.
- `> 파일`로 만든 뒤 `chmod`하면 그 사이에 umask 기준 권한(보통 0644)으로 열려 있는 순간이 생깁니다. GNU `mktemp`는 "Files are created u+rw ... minus umask restrictions"(mktemp(1))로 처음부터 소유자 전용이며, `umask 077`은 그 뒤에 만드는 다른 파일까지 같은 기준을 적용합니다.
- `trap '...' EXIT`: Bash `help trap` 원문 "If a SIGNAL_SPEC is EXIT (0) ARG is executed on exit from the shell." `kill -9`처럼 잡을 수 없는 신호로 끝나면 실행되지 않으므로 임시 파일은 사용 직후에도 지웁니다.
- 4)의 curl 설정 형식에서 값에 `"`나 `\`가 들어 있으면 따옴표 안에서 이스케이프 문자로 해석됩니다(curl `-K` 설명). 이런 값이면 이스케이프해서 넘기거나 `--netrc-file` 같은 파일 방식을 씁니다.
- 🟡 here-string(`<<<`)이 임시 파일을 쓰는지는 Bash 버전에 따라 다르며 이번에 원문을 다시 확인하지 못했습니다. 비밀 값에는 위 예시처럼 파이프를 씁니다.

[⬆ 목차로 돌아가기](#목차)

---

## 4. PowerShell 패턴

```powershell
# 1) 입력받기: SecureString 또는 가려진 문자열(PowerShell 7.1+)
$cred  = Get-Credential -Message 'test DB 계정'
$token = Read-Host -Prompt 'token' -MaskInput

# 2) DPAPI로 저장해 둔 값을 읽기
$cred = Import-Clixml "$env:LOCALAPPDATA\myjob\test-db.cred.xml"

# 3) 명령에는 PSCredential 객체로 넘김 (문자열 인자 대신)
Invoke-Command -ComputerName testvm -Credential $cred -ScriptBlock { hostname }
```

| 남는 곳                 | 기본 동작                                                                    | 대응                                                       |
|-------------------------|------------------------------------------------------------------------------|------------------------------------------------------------|
| PSReadLine 기록 파일    | `password`, `asplaintext`, `token`, `apikey`, `secret`이 든 줄은 저장 안 함  | 그 밖의 패턴은 `Set-PSReadLineOption -AddToHistoryHandler` |
| `Start-Transcript`      | "all command that the user types and all output that appears on the console" | 비밀 처리 구간에서 transcript를 켜지 않음                  |
| Script Block Logging    | 처리한 스크립트 블록 내용을 이벤트 4104로 기록                               | 스크립트 안에 값을 두지 않음, Protected Event Logging 검토 |
| 이벤트 4688 명령줄 기록 | 정책을 켜면 프로세스 인자 기록                                               | 외부 프로그램에 값을 인자로 넘기지 않음                    |

- 공식 경고: "with script logging enabled, credentials or other sensitive data used by a script can be written to the event log."
- PSReadLine의 거르기는 기록 **파일**에 대한 것입니다. 🟡 현재 세션 메모리의 기록에도 적용되는지는 문서에 없습니다.
- 저장 방식은 [Windows DPAPI와 자격 증명 관리자](windows_dpapi_credential_manager.md)를 참고합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 5. CI에서의 마스킹

CI는 로그에서 등록된 비밀 값을 가리지만, 가리기가 실패하는 경우가 있습니다(GitHub Actions 공식 문서 기준).

- 구조화 데이터: "Structured data can cause secret redaction within logs to fail". JSON 하나에 여러 값을 넣지 말고 값마다 비밀을 따로 등록합니다.
- 파생 값: Base64 등으로 변환한 값은 다른 문자열이므로 가려지지 않습니다. "Registering secrets applies to any sort of transformation/encoding as well." 실행 중 만든 값은 `::add-mask::`로 등록합니다.
- fork에서 시작된 워크플로에는 비밀이 전달되지 않습니다(`GITHUB_TOKEN` 제외).
- 마스킹은 마지막 방어선입니다. 비밀을 출력하는 명령을 쓰지 않는 것이 먼저입니다. CI 변수 설계는 [시크릿 관리](secret_management.md) 4절을 참고합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 6. commit 전 검사

비밀이 저장소에 들어가는 것을 commit 단계에서 막습니다. 설치와 기본 사용법은 [gitleaks 가이드](gitleaks_guide.md)에 있습니다.

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.30.1
    hooks:
      - id: gitleaks          # entry: gitleaks git --pre-commit --redact --staged --verbose
```

- 최신 릴리스는 v8.30.1(2026-03-21)이며 README는 "Gitleaks is feature complete. ... Future releases will be security patches only."라고 적습니다.
- 예전 명령 `gitleaks protect --staged`·`detect`는 v8.19.0부터 deprecated입니다. 새 설정은 `gitleaks git`·`gitleaks dir`을 씁니다.
- 오탐 예외는 줄 끝 `gitleaks:allow` 주석이나 `.gitleaksignore`(지문 등록)로 하되, 예외 사유를 남깁니다.
- OWASP도 "Consider enabling secrets detection at the developer level to avoid checking secrets into code before commit/PR"를 권합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 7. 노출되었을 때

1. **값을 먼저 폐기·교체합니다.** GitHub 문서 원문: "Simply removing the secret from the codebase, pushing a new commit, or deleting and recreating the repository do not prevent the secret from being exploited."
2. 그 값을 쓰는 곳(보호 저장소, CI 변수, 설정 파일)을 새 값으로 바꿉니다.
3. 접근 기록에서 노출 시점 이후 사용 흔적을 확인합니다.
4. 기록·로그·백업에 남은 사본을 찾아 정리합니다. 이력 재작성은 값 교체를 대신하지 못하므로 교체 뒤에 판단합니다.
5. 같은 경로로 다시 새지 않도록 원인(인자 전달, 기록, 디버그 출력)을 고칩니다.

- OWASP: "Keys that were exposed should undergo immediate revocation."
- GitHub는 공개 저장소에 노출된 GitHub 개인 액세스 토큰을 자동 폐기합니다. 다른 서비스의 키는 각 공급자에서 직접 폐기합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 8. 점검표

- [ ] 스크립트에 비밀 값 상수, `--password <값>` 형태의 인자가 없다.
- [ ] 비밀은 표준 입력·파일 경로·자격 증명 객체로 넘긴다.
- [ ] 비밀 처리 구간에 `set -x`, `Start-Transcript`가 켜져 있지 않다.
- [ ] 임시 파일은 `umask 077`로 만들고 `trap`으로 지운다.
- [ ] 쉘 시작 파일과 CI 로그에 값이 출력되지 않는다.
- [ ] pre-commit에 gitleaks가 있고, 예외에는 사유가 있다.
- [ ] 노출 시 교체 절차와 담당자가 정해져 있다.

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- [_reference/local_credential_storage_official_notes.md](../../_reference/local_credential_storage_official_notes.md) — 공식 문구 대조 노트
- proc(5): [man7.org/linux/man-pages/man5/proc.5.html](https://man7.org/linux/man-pages/man5/proc.5.html) — ★★★★☆
- Bash Variables (HISTCONTROL): [gnu.org/software/bash/manual/html_node/Bash-Variables.html](https://www.gnu.org/software/bash/manual/html_node/Bash-Variables.html) — ★★★☆☆
- about_PSReadLine: [learn.microsoft.com/en-us/powershell/module/psreadline/about/about_psreadline](https://learn.microsoft.com/en-us/powershell/module/psreadline/about/about_psreadline) — ★★★☆☆
- about_Logging_Windows: [learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_logging_windows](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_logging_windows) — ★★★☆☆
- GitHub Actions secure use: [docs.github.com/en/actions/reference/security/secure-use](https://docs.github.com/en/actions/reference/security/secure-use) — ★★★☆☆
- OWASP Secrets Management Cheat Sheet: [cheatsheetseries.owasp.org](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html) — ★★★★☆
- Remediating a leaked secret: [docs.github.com/en/code-security/tutorials/remediate-leaked-secrets/remediating-a-leaked-secret](https://docs.github.com/en/code-security/tutorials/remediate-leaked-secrets/remediating-a-leaked-secret) — ★★★☆☆
- gitleaks: [github.com/gitleaks/gitleaks](https://github.com/gitleaks/gitleaks) — ★★★★☆

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-12-01

**마지막 업데이트**: 2026-12-22

© 2026 siasia86. Licensed under CC BY 4.0.
