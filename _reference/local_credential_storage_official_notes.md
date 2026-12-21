---
name: local-credential-storage-official-notes
description: 로컬 자격증명 보호 저장(Windows DPAPI·자격 증명 관리자·자동 로그인 LSA secret, MySQL login path, Linux systemd-creds·secret-tool·pass·keyctl, 스크립트 비밀 처리, 에이전트 자격증명 설정) 공식 문구 대조 노트
tags:
  - credential
  - dpapi
  - mysql
  - systemd
  - agent-security
last_checked: 2026-12-01
sources:
  - https://learn.microsoft.com/en-us/windows/win32/api/dpapi/nf-dpapi-cryptprotectdata
  - https://learn.microsoft.com/en-us/windows/win32/seccng/cng-dpapi-backup-keys-on-ad-domain-controllers
  - https://learn.microsoft.com/en-us/previous-versions/ms995355(v=msdn.10)
  - https://learn.microsoft.com/en-us/dotnet/api/system.security.cryptography.dataprotectionscope
  - https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/export-clixml
  - https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/convertto-securestring
  - https://learn.microsoft.com/en-us/dotnet/api/system.security.securestring
  - https://learn.microsoft.com/en-us/powershell/utility-modules/secretmanagement/overview
  - https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.secretstore/set-secretstoreconfiguration
  - https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/cmdkey
  - https://learn.microsoft.com/en-us/windows/security/identity-protection/credential-guard/considerations-known-issues
  - https://learn.microsoft.com/en-us/troubleshoot/windows-server/user-profiles-and-logon/turn-on-automatic-logon
  - https://learn.microsoft.com/en-us/sysinternals/downloads/autologon
  - https://learn.microsoft.com/en-us/windows/win32/api/ntsecapi/nf-ntsecapi-lsastoreprivatedata
  - https://learn.microsoft.com/en-us/windows/win32/secauthn/protecting-the-automatic-logon-password
  - https://learn.microsoft.com/en-us/windows-hardware/customize/desktop/unattend/microsoft-windows-shell-setup-autologon
  - https://dev.mysql.com/doc/refman/8.4/en/mysql-config-editor.html
  - https://dev.mysql.com/doc/refman/8.4/en/password-security-user.html
  - https://dev.mysql.com/doc/refman/8.4/en/option-files.html
  - https://dev.mysql.com/doc/refman/8.4/en/environment-variables.html
  - https://dev.mysql.com/doc/refman/8.4/en/socket-pluggable-authentication.html
  - https://dev.mysql.com/doc/mysql-shell/9.5/en/mysql-shell-pluggable-password-store.html
  - https://mariadb.com/kb/en/configuring-mariadb-with-option-files/
  - https://www.freedesktop.org/software/systemd/man/latest/systemd-creds.html
  - https://systemd.io/CREDENTIALS/
  - https://man.openbsd.org/ssh-add
  - https://manpages.debian.org/testing/libsecret-tools/secret-tool.1.en.html
  - https://www.passwordstore.org/
  - https://man7.org/linux/man-pages/man7/keyrings.7.html
  - https://git-scm.com/docs/git-credential-store
  - https://github.com/git-ecosystem/git-credential-manager/blob/main/docs/credstores.md
  - https://docs.docker.com/reference/cli/docker/login/
  - https://man7.org/linux/man-pages/man5/proc.5.html
  - https://man7.org/linux/man-pages/man5/proc_pid_environ.5.html
  - https://www.gnu.org/software/bash/manual/html_node/Bash-Variables.html
  - https://curl.se/docs/manpage.html
  - https://learn.microsoft.com/en-us/powershell/module/psreadline/about/about_psreadline
  - https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_logging_windows
  - https://docs.github.com/en/actions/reference/security/secure-use
  - https://docs.github.com/en/code-security/tutorials/remediate-leaked-secrets/remediating-a-leaked-secret
  - https://github.com/gitleaks/gitleaks
  - https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html
  - https://github.com/GenAI-Security-Project/GenAI-LLM-Top10/blob/main/2026/final/LLM03_ExcessiveAgency.md
  - https://code.claude.com/docs/en/permissions
  - https://code.claude.com/docs/en/sandboxing
  - https://learn.chatgpt.com/docs/config-file/config-advanced
  - https://modelcontextprotocol.io/specification/draft/basic/security_best_practices
---

# 로컬 자격증명 보호 저장 공식 자료 참조 노트

| 항목               | 내용                                                                               |
|--------------------|------------------------------------------------------------------------------------|
| 확인일             | 2026-12-01                                                                         |
| 버전               | MySQL 8.4 LTS·9.7, MySQL Shell 26.x, systemd 262, PowerShell 7.6, gitleaks v8.30.1 |
| 라이선스·인용 범위 | 각 공급자 저작물. 짧은 인용과 요약·링크만                                          |
| 실행 시험          | 없음. 이 저장소 환경(Linux)에서 Windows·MySQL·systemd 명령을 실행하지 않음         |

## 1. Windows DPAPI와 자격 증명 관리자

- CryptProtectData(갱신 2026-11-02): "Typically, only a user with the same logon credential as the user who encrypted the data can decrypt the data. In addition, the encryption and decryption usually must be done on the same computer." 로밍 프로필은 예외. `CRYPTPROTECT_LOCAL_MACHINE`은 그 컴퓨터의 모든 사용자가 복호화. `pPromptStruct` 흐름은 "deprecated and will be removed in April 2027".
- AD 백업 키(갱신 2025-04-15): 관리자 재설정이나 다른 장치에서의 재설정 뒤에는 이전 데이터를 새 키로 복호화할 수 없음. "anyone who has the DPAPI Backup keys for a domain will be able to decrypt DPAPI-encrypted data for any domain user." 백업 키는 도메인 생성 때 한 번 만들어지고 공식 교체 방법이 없음.
- 보관 문서(2001, XP 기준): "all applications running under the same user can access any protected data that they know about." 비밀번호를 직접 변경하면 MasterKey가 새 비밀번호로 다시 암호화됨. 알고리즘 세부는 현재 값으로 인용하지 않음.
- .NET DataProtectionScope: LocalMachine은 "Use this value only when you trust every account on a computer."
- Export-Clixml: 같은 사용자·같은 컴퓨터만 복호화. 비 Windows는 "plain text stored as a Unicode character array ... does not provide encryption".
- ConvertTo-SecureString: 키가 없으면 DPAPI. `-AsPlainText`는 "The plain text can show up in event logs and command history logs."
- SecureString: "We recommend that you don't use the SecureString class for new development on .NET (Core)". 비 Windows에서는 내부 저장을 암호화하지 않음.
- SecretManagement(2026-06-22): "Secret modules are feature complete and will no longer be actively developed ... The code repository has been archived." SecretManagement v1.1.2, SecretStore v1.0.6(둘 다 2022-01-27). SecretStore 기본값 Scope CurrentUser, Authentication Password, PasswordTimeout 900, Interaction Prompt. 자동화 방식은 "This is a Windows-only solution". CredMan 확장은 커뮤니티 확장.
- Credential Guard 고려사항(2026-04-23): 자격 증명 종류는 Windows·인증서·일반. "Generic credentials ... aren't protected since the applications require your clear-text password." 백업한 Windows 자격 증명은 복원 불가, TPM 초기화 시 삭제, Windows 11 22H2 이상 기본 활성.
- cmdkey: `/add`, `/generic`, `/user`, `/pass`, `/delete`, `/list`. `/pass`를 생략하면 입력을 요청.

## 2. Windows 자동 로그인

- KB(2026-02-19): `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon`의 `AutoAdminLogon`, `DefaultUserName`, `DefaultPassword`, `DefaultDomainName`. "the password is stored in the registry in plain text. The specific registry key that stores this value can be remotely read by the Authenticated Users group." 물리적으로 보호된 컴퓨터에서만 권장. 로그온 배너·EAS 비밀번호 제한·Shift 키·다른 사용자 로그온의 영향. Sysinternals로 설정하면 "stored in a Local Security Authority (LSA) secret instead of the Winlogon key."
- Sysinternals Autologon v3.10(2016-08-29): "Although the password is encrypted in the registry as an LSA secret, a user with administrative rights can easily retrieve and decrypt it." 자격을 검증하지 않음. 명령줄 `autologon user domain password`.
- LsaStorePrivateData: "not absolutely protected ... the key has a DACL that allows only the creator and administrators to read the data."
- Protecting the Automatic Logon Password: secret 이름은 "DefaultPassword". LSA secret이 없으면 Winlogon 키의 `DefaultPassword` 값을 씀.
- Unattend AutoLogon: 설치가 끝나면 응답 파일에서 자격이 지워짐, 출고 전 비활성화. `LogonCount`는 1이 더해지는 알려진 문제.

## 3. MySQL·MariaDB

- mysql_config_editor(8.4, 9.7 같은 문구): `set`/`print`/`remove`/`reset`, 기본 login path `client`. 파일은 Windows `%APPDATA%\MySQL`, 그 밖은 홈. 권한이 다른 사용자에게 열려 있으면 무시. "the obfuscation used is not likely to deter a determined attacker". login path는 다른 옵션 파일보다 우선, 명령줄보다는 낮음. `--no-defaults`여도 읽으며 `--no-login-paths`로 끔.
- 비밀번호 지침: 명령줄 `-p값`은 "visible to system status programs such as ps". 권장은 프롬프트 입력이나 보호된 옵션 파일(권한 400·600).
- `MYSQL_PWD`: "must be considered extremely insecure and should not be used", 8.4부터 deprecated.
- 옵션 파일: world-writable 파일은 Unix에서 무시. 나중에 읽은 파일이 우선.
- 인증: `caching_sha2_password` 기본. `mysql_native_password`는 8.4 기본 비활성, 9.0 제거. `auth_socket`은 Unix 소켓만.
- MySQL Shell 26.x: login path·macOS keychain·Windows API 저장소. `credentialStore.helper`(끄기 `<disabled>`), `savePasswords` 기본 `prompt`, 직접 입력한 비밀번호만 저장.
- MariaDB: login path "do not support this feature". `unix_socket` 인증.

## 4. Linux

- systemd-creds(v262): AES256-GCM, `--with-key` 기본 `auto`(TPM2 또는 root 전용 `/var/lib/systemd/credential.secret`). 250부터 제공. v262부터 TPM2 SRK에도 묶음. systemd.io: `$CREDENTIALS_DIRECTORY`, "Unlike environment variables the credential data is not propagated down the process tree", `SetCredentialEncrypted=`는 공개 unit 파일에 둬도 안전.
- ssh-add: `-t`(수명), `-c`(확인), `-x`/`-X`(잠금), `-D`. gpg-agent 캐시 기본 600초·최대 7200초.
- secret-tool 명령은 store·lookup·clear이며 값은 표준 입력으로도 받음. 헤드리스 제약은 GCM 문서(D-Bus 세션·잠금 해제 화면 필요).
- pass 1.7.4: 항목마다 GPG 암호화 파일, `-c`는 45초 뒤 클립보드 삭제.
- keyrings(7): 스왑되지 않는 커널 메모리, user 키 32,767바이트, 비root 200개·20,000바이트, persistent keyring 기본 3일.
- Git store: "store your passwords unencrypted on disk, protected only by filesystem permissions." cache 기본 900초. GCM은 Linux 기본 저장소 없음.
- Docker: credential store가 없으면 `config.json`에 Base64. `--password-stdin`은 "prevents the password from ending up in the shell's history, or log-files".

## 5. 스크립트

- proc(5) `hidepid`: 0 "Everybody may access all /proc/pid directories."(기본), 1 자기 것만, 2 다른 사용자 디렉토리 숨김. proc_pid_environ(5): 읽기는 ptrace 권한 검사.
- curl: 인자 숨김은 "not enough to protect credentials".
- bash: `HISTCONTROL=ignorespace`, `set -x`는 확장된 인자를 출력.
- PSReadLine: `password`, `asplaintext`, `token`, `apikey`, `secret`이 든 줄은 기록 파일에 저장 안 함.
- about_Logging_Windows: Script Block Logging 4104, "credentials or other sensitive data used by a script can be written to the event log."
- GitHub Actions: 명령줄로 비밀 전달 피하기, 구조화 데이터는 마스킹 실패 가능, `::add-mask::`, fork에는 비밀 미전달.
- 유출 대응: 코드에서 지우거나 저장소를 다시 만드는 것으로는 악용을 막지 못함.
- gitleaks v8.30.1(2026-03-21): "feature complete", 보안 패치만. pre-commit entry `gitleaks git --pre-commit --redact --staged --verbose`. `detect`·`protect`는 v8.19.0부터 deprecated.
- OWASP Secrets Management: "Keys that were exposed should undergo immediate revocation."

## 6. 에이전트 환경

- OWASP LLM03:2026 Excessive Agency(2025판 LLM06): 도구 권한 최소화("Limit the permissions that LLM tools are granted to other systems to the minimum necessary"), 고영향 행동에 사람 승인.
- Claude Code permissions: Read·Edit deny는 내장 도구와 분석 가능한 Bash 명령에 적용, "don't apply to arbitrary subprocesses". `.claudeignore`는 효과 없음.
- Claude Code sandboxing: 읽기 기본값이 "still allows reading credential files", 환경 변수는 "Inherited from Claude Code, including any secrets in its environment", "There is no built-in credential deny list".
- 갱신(2026-12-21): 위 두 줄의 인용 "don't apply to arbitrary subprocesses", "still allows reading credential files", "Inherited from Claude Code, including any secrets in its environment", "There is no built-in credential deny list"는 2026-12-21 현재 permissions·sandboxing·sandbox-reference 문서에서 삭제되었습니다. `.claudeignore` 효과 없음은 permissions 문서에 그대로 있습니다. 현재 문구는 다음과 같습니다.
  - permissions: Read·Edit deny는 내장 파일 도구와 분석 가능한 Bash 명령(`cat`·`head`·`tail`·`sed`·`tee`, redirection 대상)에 적용되며, "In Bash, some commands can still read or change a denied file."(이름을 대지 않고 읽는 명령, 간접으로 읽고 쓰는 subprocess 등).
  - sandbox-reference: 읽기는 "Most files you can read on the computer running Claude Code, including credential files such as `~/.npmrc` and `~/.kube/config`. Some common credential locations are hidden", 환경 변수는 "Claude Code's environment, including secrets such as `GITHUB_TOKEN` if you exported them". "On macOS, Linux, and WSL2, the sandbox hides these credential locations from sandboxed commands by default." "Requires Claude Code v2.1.341 or later." 숨김 위치는 `~/.ssh`(`known_hosts`·`allowed_signers`·`*.pub` 최대 100개 제외), `~/.aws`, `~/.config/gcloud`, `~/.azure` 등이며, 일부 Claude Desktop 세션은 이 위치를 읽을 수 있게 둡니다. 목록 전체는 `sandbox.credentials.preset`을 `"none"`으로 끕니다.
  - settings-reference·sandbox-setup: `sandbox.credentials.files`는 파일·폴더를 `"mode": "deny"`(읽기 차단) 또는 `"mask"`(Linux·WSL2에서 sentinel 사본, macOS에서는 읽기 불가)로 보호하고, `sandbox.credentials.envVars`는 환경 변수를 `deny`(제거) 또는 `mask`(세션별 sentinel 값, sandbox proxy가 나가는 요청에 실제 값을 대입)로 보호합니다. 예: `"files": [{"path": "~/.npmrc", "mode": "deny"}]`, `"envVars": [{"name": "GITHUB_TOKEN", "mode": "deny"}]`. 근거: https://code.claude.com/docs/en/permissions, https://code.claude.com/docs/en/sandbox-reference, https://code.claude.com/docs/en/settings-reference, https://code.claude.com/docs/en/sandbox-setup.
- Codex config-advanced: "`ignore_default_excludes` defaults to `true`, so Codex doesn't automatically remove variable names containing `KEY`, `SECRET`, or `TOKEN`." `inherit`는 `all`·`core`·`none`(기본값은 문서에 없음).
- MCP 보안 모범 사례(draft): "MCP servers MUST NOT accept any tokens that were not explicitly issued for the MCP server."

## 7. 미확인

- DPAPI MasterKey의 정확한 경로(공식 문서끼리 표기가 다름), 로컬 계정 관리자 재설정 시 데이터 손실의 공식 문장.
- 자격 증명 관리자의 저장 위치와 DPAPI 보호 여부의 공식 문장, Credential Locker와 Web Credentials의 동일성.
- Autologon `/accepteula`, `ForceAutoLogon`, `DevicePasswordLessBuildVersion`, `HKLM\SECURITY\Policy\Secrets` 경로.
- Unattend `PlainText=false`가 암호화인지 인코딩인지.
- `mysqldump`·MySQL Shell이 `.mylogin.cnf`를 읽는다는 명시 문장, GRANT 최소 권한 예시의 공식 근거.
- umask·tmpfs, bash `trap`·here-string 원문(gnu.org 조회 실패).
- PSReadLine 거르기가 세션 메모리 기록에도 적용되는지.
- MCP 확정 판 문구, Codex `inherit` 기본값.
