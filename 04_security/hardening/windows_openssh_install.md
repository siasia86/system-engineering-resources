# Windows OpenSSH Server 설치 가이드

## 목차

| 섹션                                                                                               |
|----------------------------------------------------------------------------------------------------|
| [1. 개요](#1-개요) / [2. 설치](#2-설치) / [3. 공개키 인증 설정](#3-공개키-인증-설정)               |
| [4. Ansible 연동](#4-ansible-연동) / [5. 보안 설정](#5-보안-설정) / [6. 트러블슈팅](#6-트러블슈팅) |

---

## 1. 개요

Windows Server 2019 / Windows 10(빌드 1809) 이상에서 OpenSSH Server를 선택적 기능으로 제공합니다(Windows Server 2025는 기본 설치).
Linux에서 `ssh` 명령으로 Windows에 접속하거나, Ansible WinRM 대신 SSH 연결로 사용할 수 있습니다.

| 항목      | 내용                                         |
|-----------|----------------------------------------------|
| 대상 OS   | Windows Server 2019/2022/2025, Windows 10/11 |
| 포트      | 22/tcp                                       |
| 인증 방식 | 공개키 (패스워드는 보안상 비활성화 권장)     |
| 주요 용도 | Ansible SSH 연결, 원격 관리, 파일 전송       |

> 🟡 `Administrator`를 포함한 Administrators 그룹 계정은 기본 `sshd_config`의 `Match Group administrators` 때문에 `~/.ssh/authorized_keys` 대신 `C:\ProgramData\ssh\administrators_authorized_keys`(Administrators·SYSTEM만 접근 허용)를 사용합니다.
> **별도 로컬 계정을 생성해서 Administrators 그룹에 추가하는 방식을 권장합니다.**

---

## 2. 설치

PowerShell(관리자)에서 실행합니다. Windows Server 2025는 OpenSSH Server가 기본 설치되어 있으므로 설치 명령은 건너뛰고 서비스 시작부터 진행합니다.

```powershell
# 설치
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0

# 서비스 시작 및 자동 시작 등록
Start-Service sshd
Set-Service -Name sshd -StartupType Automatic
```

설치 확인:

```powershell
Get-Service sshd
```

```
Status   Name   DisplayName
------   ----   -----------
Running  sshd   OpenSSH SSH Server
```

방화벽 규칙은 설치 시 자동 추가됩니다. 누락된 경우 수동 추가:

```powershell
New-NetFirewallRule -Name "OpenSSH-Server-In-TCP" `
  -DisplayName "OpenSSH Server (sshd)" `
  -Enabled True -Direction Inbound -Protocol TCP `
  -Action Allow -LocalPort 22
```

---

## 3. 공개키 인증 설정

### Step 1 — 전용 계정 생성

```powershell
$secureInput = Read-Host -Prompt "ansibleuser 계정 암호" -AsSecureString   # 화면에 표시하지 않고 입력
New-LocalUser -Name "ansibleuser" -Password $secureInput -PasswordNeverExpires
Add-LocalGroupMember -Group "Administrators" -Member "ansibleuser"
```

### Step 2 — sshd_config 수정

```powershell
# PubkeyAuthentication 활성화 (주석 해제)
(Get-Content "C:\ProgramData\ssh\sshd_config") `
  -replace '#PubkeyAuthentication yes', 'PubkeyAuthentication yes' |
  Set-Content "C:\ProgramData\ssh\sshd_config"
```

`sshd_config` 하단에 아래 두 줄이 **주석 없이** 있어야 합니다:

```
Match Group administrators
        AuthorizedKeysFile __PROGRAMDATA__/ssh/administrators_authorized_keys
```

주석이 있으면 제거:

```powershell
(Get-Content "C:\ProgramData\ssh\sshd_config") `
  -replace '#Match Group administrators', 'Match Group administrators' `
  -replace '#\s+AuthorizedKeysFile __PROGRAMDATA__', '        AuthorizedKeysFile __PROGRAMDATA__' |
  Set-Content "C:\ProgramData\ssh\sshd_config"
```

### Step 3 — 기본 쉘을 PowerShell로 설정

```powershell
New-ItemProperty -Path "HKLM:\SOFTWARE\OpenSSH" `
  -Name DefaultShell `
  -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" `
  -PropertyType String -Force
```

### Step 4 — 공개키 등록

Linux에서 공개키 확인:

```bash
cat ~/.ssh/id_ed25519.pub
```

> 🟡 Administrators 그룹 계정은 `~/.ssh/authorized_keys`가 무시됩니다.
> 반드시 `C:\ProgramData\ssh\administrators_authorized_keys`에 등록해야 합니다.

Windows에서 등록:

```powershell
# 키를 배열로 관리 — 키 추가 시 기존 키를 포함해서 전체 재작성
$keys = @(
    "ssh-ed25519 AAAA...key1 user1@host",
    "ssh-ed25519 AAAA...key2 user2@host"
)

# 줄바꿈은 LF로 저장 (CRLF도 OpenSSH가 읽음 — 인증 실패 원인은 UTF-16·BOM 인코딩)
$file = "C:\ProgramData\ssh\administrators_authorized_keys"
New-Item -Path "C:\ProgramData\ssh" -ItemType Directory -Force
# BOM 없는 UTF-8 사용 ([System.Text.Encoding]::UTF8은 BOM을 붙여 첫 줄 키를 읽지 못하게 함)
[System.IO.File]::WriteAllText($file, ($keys -join "`n") + "`n", (New-Object System.Text.UTF8Encoding $false))
# Administrators는 SID로 지정 (비영어 Windows에서도 그룹 이름 차이 없이 동작, SID 앞에 * 필요)
icacls $file /inheritance:r /grant "*S-1-5-32-544:F" /grant "SYSTEM:F"

Restart-Service sshd
```

### Step 5 — 접속 테스트

```bash
ssh ansibleuser@<Windows_IP>
```

---

## 4. Ansible 연동

WinRM 없이 SSH로 직접 연결합니다.

### inventory.ini

```ini
[windows]
win_host ansible_host=<Windows_IP>

[windows:vars]
ansible_user=ansibleuser
ansible_connection=ssh
ansible_shell_type=powershell
ansible_ssh_private_key_file=~/.ssh/id_ed25519
```

### 동작 확인

```bash
ansible windows -i inventory.ini -m ansible.windows.win_ping
```

### UTF-8 출력 (한글 깨짐 방지)

SSH 비대화형 세션에서 Windows 출력이 CP949로 나와 한글이 깨집니다.
명령 앞에 `chcp 65001`을 붙이면 UTF-8로 출력됩니다.

```bash
ssh ansibleuser@<Windows_IP> 'chcp 65001; systeminfo'
```

Ansible playbook에서는:

```yaml
- name: UTF-8 설정 후 명령 실행
  ansible.windows.win_shell: |
    chcp 65001 | Out-Null
    systeminfo
  register: result
```

### Playbook 예시

```yaml
- name: Windows 정보 수집
  hosts: windows
  tasks:
    - name: OS 버전 확인
      ansible.windows.win_shell: Get-CimInstance Win32_OperatingSystem | Select-Object Caption, Version | Format-List
      register: result

    - name: 출력
      ansible.builtin.debug:
        msg: "{{ result.stdout_lines }}"
```

---

## 5. 보안 설정

### 패스워드 인증 비활성화

`C:\ProgramData\ssh\sshd_config`:

```
PasswordAuthentication no
PubkeyAuthentication yes
```

🟡 이 두 줄은 파일 끝이 아니라 `Match Group administrators` 줄보다 **위**(전역 구간)에 둡니다. sshd_config(5)에 따르면 `Match` 아래 줄은 "until either another Match line or the end of the file" 그 조건에만 적용되므로, 파일 끝에 덧붙이면 Administrators 그룹 계정에만 적용되고 다른 계정은 비밀번호 인증이 그대로 남습니다. 적용 값은 `sshd.exe -T`로 확인합니다.

```powershell
sshd.exe -t   # 문법 확인
Restart-Service sshd
```

### 접속 허용 IP 제한

```powershell
Set-NetFirewallRule -Name "OpenSSH-Server-In-TCP" -RemoteAddress 192.0.2.10
```

---

## 6. 트러블슈팅

| 증상                                    | 원인                          | 조치                                       |
|-----------------------------------------|-------------------------------|--------------------------------------------|
| 공개키 인증 미시도 (패스워드 요구 등)   | `PubkeyAuthentication no`     | `yes`로 변경 (주석 처리 시 기본값 yes)     |
| 공개키 인증 실패 (`Administrator`)      | Administrators 그룹 규칙 적용 | `administrators_authorized_keys`에 등록    |
| 공개키 인증 실패                        | 파일 권한 과다                | `icacls`로 해당 계정/SYSTEM만 허용         |
| 공개키 인증 실패 (Administrators 그룹)  | `authorized_keys` 무시        | `administrators_authorized_keys`에 등록    |
| 공개키 인증 실패 (키 등록 후에도 안 됨) | UTF-16·BOM 인코딩             | `WriteAllText`로 BOM 없는 UTF-8 저장       |
| 접속 후 즉시 종료                       | DefaultShell 미설정           | `HKLM:\SOFTWARE\OpenSSH` DefaultShell 등록 |
| sshd 시작 실패                          | `sshd_config` 문법 오류       | `sshd.exe -t`로 오류 줄 확인 후 수정       |
| 출력 한글 깨짐                          | CP949 인코딩                  | 명령 앞에 `chcp 65001` 추가                |

### SSH 클라이언트 config 주의사항

```text
# 틀림 — .pub(공개키)을 지정하면 인증 불가
IdentityFile ~/.ssh/id_ed25519.pub

# 맞음 — 개인키 경로 지정
IdentityFile ~/.ssh/id_ed25519
```

들여쓰기는 의미가 없어 탭/스페이스를 섞어도 동작하지만, 읽기 쉽도록 한 가지로 맞춥니다.

```text
# 올바른 예
Host 192.0.2.*
    User ansibleuser
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes
```

### 디버그 모드로 원인 확인

```powershell
Stop-Service sshd
& "C:\Windows\System32\OpenSSH\sshd.exe" -d
```

접속 시도 후 콘솔 출력으로 원인을 확인합니다. 서비스를 멈추므로 SSH 세션이 아니라 콘솔·RDP에서 실행합니다. `sshd -d`는 연결 하나를 처리하면 끝나므로, 확인한 뒤 `Start-Service sshd`로 서비스를 다시 켭니다.

### 이벤트 로그 확인

```powershell
Get-WinEvent -LogName "OpenSSH/Operational" -MaxEvents 20 | Select TimeCreated, Message | Format-List
```

---

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- Microsoft Docs: [learn.microsoft.com/windows-server/administration/openssh](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_install_firstuse) — ★★★☆☆
- OpenSSH Server Configuration for Windows(`SyslogFacility`·미지원 옵션): [learn.microsoft.com](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh-server-configuration) — ★★★☆☆
- OpenSSH for Windows: [github.com/PowerShell/Win32-OpenSSH](https://github.com/PowerShell/Win32-OpenSSH) — ★★★☆☆
- .NET `Encoding.UTF8`(BOM 포함): [learn.microsoft.com](https://learn.microsoft.com/en-us/dotnet/api/system.text.encoding.utf8) — ★★★☆☆
- findstr(`/c:` 없는 공백은 여러 검색어 구분): [learn.microsoft.com](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/findstr) — ★★★☆☆
- Set-NetFirewallRule(`-Name`과 지역화되는 `-DisplayName`): [learn.microsoft.com](https://learn.microsoft.com/en-us/powershell/module/netsecurity/set-netfirewallrule) — ★★★☆☆
- Key-based authentication(관리자 계정 `administrators_authorized_keys`·ACL, `Add-Content` 예시): [learn.microsoft.com](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_keymanagement) — ★★★☆☆
- Win32-OpenSSH #2070(UTF-16 LE 키 파일 인증 실패, UTF-8 기대): [github.com/PowerShell/Win32-OpenSSH](https://github.com/PowerShell/Win32-OpenSSH/issues/2070) — ★★★☆☆
- sshd_config(5) `PubkeyAuthentication` 기본값 yes: [man.openbsd.org/sshd_config](https://man.openbsd.org/sshd_config) — ★★★☆☆

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-05-18

**마지막 업데이트**: 2026-12-22

© 2026 siasia86. Licensed under CC BY 4.0.
