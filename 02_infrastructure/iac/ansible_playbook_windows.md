# Ansible Playbook Windows 가이드

## 목차

| 섹션                                                                                                     |
|----------------------------------------------------------------------------------------------------------|
| [1. 연결 설정](#1-연결-설정) / [2. 자주 쓰는 모듈](#2-자주-쓰는-모듈) / [3. Ad-hoc 명령](#3-ad-hoc-명령) |
| [4. Playbook 예시](#4-playbook-예시) / [5. 주의사항](#5-주의사항)                                        |

> 공통 필드는 [ansible_playbook_fields.md](ansible_playbook_fields.md) 참고

---

## 1. 연결 설정

### SSH 연결 (권장)

```ini
[windows]
win_host ansible_host=192.0.2.101

[windows:vars]
ansible_user=ansibleuser
ansible_connection=ssh
# Windows OpenSSH의 DefaultShell과 맞춤 (PowerShell로 바꾸지 않았으면 cmd)
ansible_shell_type=powershell
ansible_ssh_private_key_file=~/.ssh/id_ed25519
```

### WinRM 연결 (SSH 미사용 환경)

```ini
[windows]
win_host ansible_host=192.0.2.101

[windows:vars]
ansible_user=ansibleuser
ansible_password=SecurePassword123
ansible_connection=winrm
ansible_winrm_transport=ntlm
ansible_winrm_port=5985
ansible_winrm_scheme=http
```

> 🟡 `ansible_password` 평문은 테스트 환경 전용입니다. 운영 환경에서는 `ansible-vault encrypt_string` 사용.

### ansible.cfg

```ini
[defaults]
inventory = inventory_windows.ini
# SSH 연결 시험용. 운영은 True로 두고 host key를 known_hosts에 등록
host_key_checking = False

[privilege_escalation]
become = True
become_method = runas
# runas는 become_user 지정 필요 (기본값 root는 Windows에 없음)
become_user = SYSTEM
```

### WinRM HTTPS 연결 (운영 환경 권장)

```ini
[windows:vars]
ansible_connection=winrm
ansible_winrm_transport=ntlm
ansible_winrm_port=5986
ansible_winrm_scheme=https
ansible_winrm_server_cert_validation=validate
ansible_winrm_ca_trust_path=/etc/ansible/certs/winrm-ca.pem
# 시험용 자체 서명 인증서에만: ansible_winrm_server_cert_validation=ignore
```

> 🟡 `ignore`는 인증서 검증을 끄므로 시험용 자체 서명 인증서에만 씁니다. 운영에서는 WinRM 인증서를 발급한 CA의 PEM 파일을 `ansible_winrm_ca_trust_path`로 지정하고, 인증서 subject가 접속 호스트와 일치해야 합니다. 이 변수를 지정하지 않으면 certifi 패키지의 기본 CA 묶음을 씁니다.

---

## 2. 자주 쓰는 모듈

### 명령 실행

```yaml
# PowerShell 명령 실행 (파이프/변수 사용 가능)
- ansible.windows.win_shell: Get-Service | Where-Object {$_.Status -eq 'Running'}
  register: result

# 단순 명령 (파이프 불가)
- ansible.windows.win_command: ipconfig /all
  register: result

# UTF-8 출력 (한글 깨짐 방지)
- ansible.windows.win_shell: |
    chcp 65001 | Out-Null
    systeminfo
  register: result
```

### 패키지 관리

```yaml
# Windows Update (보안 업데이트)
- ansible.windows.win_updates:
    category_names:
      - SecurityUpdates
      - CriticalUpdates
    state: searched      # searched(탐지만) / installed(설치)
  register: update_result

# MSI/EXE 설치
- ansible.windows.win_package:
    path: C:\installers\app.msi
    state: present

# Chocolatey 패키지 (컬렉션 설치 필요: ansible-galaxy collection install chocolatey.chocolatey)
- chocolatey.chocolatey.win_chocolatey:
    name: googlechrome
    state: present
```

### 서비스 관리

```yaml
- ansible.windows.win_service:
    name: wuauserv
    state: started       # started / stopped / restarted
    start_mode: auto     # auto / manual / disabled
```

### 파일/디렉터리

```yaml
- ansible.windows.win_file:
    path: C:\myapp\logs
    state: directory     # directory / absent / touch

- ansible.windows.win_copy:
    src: files/config.ini
    dest: C:\myapp\config.ini

# Windows 대상에는 ansible.windows.win_template 사용 (ansible.builtin.template은 Linux·Unix 대상용)
- ansible.windows.win_template:
    src: templates/app.conf.j2
    dest: C:\myapp\app.conf
```

### 레지스트리

```yaml
- ansible.windows.win_regedit:
    path: HKLM:\SOFTWARE\MyApp
    name: Version
    data: "1.0.0"
    type: string
```

### 연결 테스트

```yaml
- ansible.windows.win_ping:
```

---

## 3. Ad-hoc 명령

> 🟡 `ansible -a` (command 모듈)는 Windows에서 동작하지 않습니다.
> `-m ansible.windows.win_shell`(또는 `win_command`)처럼 Windows 모듈을 명시해야 합니다.
> `$_` 같은 PowerShell 변수가 들어간 인자는 bash가 확장하지 않도록 작은따옴표로 감쌉니다.

```bash
# 연결 테스트
ansible windows -m ansible.windows.win_ping

# 명령 실행
ansible windows -m ansible.windows.win_shell -a "whoami"
ansible windows -m ansible.windows.win_shell -a "chcp 65001 | Out-Null; hostname"

# 실행 중인 서비스 목록
ansible windows -m ansible.windows.win_shell -a 'Get-Service | Where-Object {$_.Status -eq "Running"} | Select-Object Name'

# 보안 업데이트 확인 (state 기본값이 installed라 빼면 바로 설치됨. 설치는 playbook 권장)
ansible windows -m ansible.windows.win_updates -a "state=searched"

# 파일 복사
ansible windows -m ansible.windows.win_copy -a 'src=/tmp/test.txt dest=C:\\test.txt'
```

---

## 4. Playbook 예시

### Windows 상태 수집

```yaml
---
- name: Windows 상태 수집
  hosts: windows
  tasks:
    - name: OS 정보
      ansible.windows.win_shell: |
        chcp 65001 | Out-Null
        Get-CimInstance Win32_OperatingSystem | Format-List Caption, Version, TotalVisibleMemorySize
      register: result

    - name: 출력
      ansible.builtin.debug:
        msg: "{{ result.stdout_lines }}"
```

### 보안 업데이트 점검 및 설치

```yaml
---
- name: Windows 보안 업데이트
  hosts: windows
  tasks:
    - name: 미설치 보안 업데이트 확인
      ansible.windows.win_updates:
        category_names:
          - SecurityUpdates
          - CriticalUpdates
        state: searched
      register: update_result

    - name: 업데이트 목록 출력
      ansible.builtin.debug:
        msg: "{{ update_result.updates | length }}개 보안 업데이트 필요"

    - name: 업데이트 설치 (필요 시)
      ansible.windows.win_updates:
        category_names:
          - SecurityUpdates
          - CriticalUpdates
        state: installed
      when: update_result.updates | length > 0
      register: install_result

    - name: 재부팅 필요 여부 확인
      ansible.builtin.debug:
        msg: "재부팅 필요: {{ install_result.reboot_required | default(false) }}"
      when: install_result is defined
```

---

## 5. 주의사항

### UTF-8 출력 (한글 깨짐)

SSH 비대화형 세션에서 Windows 출력이 CP949로 나와 한글이 깨집니다.

```bash
# ad-hoc
ansible windows -m ansible.windows.win_shell -a "chcp 65001 | Out-Null; systeminfo"

# playbook
- ansible.windows.win_shell: |
    chcp 65001 | Out-Null
    systeminfo
```

### authorized_keys 인코딩 문제

키를 등록했는데 공개키 인증이 안 되면 파일 인코딩을 확인합니다. UTF-16이나 BOM이 붙은 파일은 sshd가 키를 읽지 못할 수 있습니다(CRLF 줄바꿈은 OpenSSH가 읽음).
`WriteAllText`로 LF 줄바꿈과 BOM 없는 UTF-8(`UTF8Encoding($false)`)을 지정해 저장합니다. `[System.Text.Encoding]::UTF8`은 BOM을 붙이므로 첫 줄 키가 BOM 바이트와 섞일 수 있습니다.

```powershell
# 파일 전체를 덮어씀. 남길 키를 모두 $keys에 넣음 (비어 있으면 등록된 키가 모두 지워짐)
$keys = @("ssh-ed25519 AAAA... user@host")
# 덮어쓰기 전에 기존 파일 백업
Copy-Item "C:\ProgramData\ssh\administrators_authorized_keys" "C:\ProgramData\ssh\administrators_authorized_keys.bak" -ErrorAction SilentlyContinue
[System.IO.File]::WriteAllText(
    "C:\ProgramData\ssh\administrators_authorized_keys",
    ($keys -join "`n") + "`n",
    (New-Object System.Text.UTF8Encoding $false)
)

# 권한이 넓으면 sshd가 키를 거부하므로 Administrators·SYSTEM만 남김
icacls.exe "C:\ProgramData\ssh\administrators_authorized_keys" /inheritance:r /grant "*S-1-5-32-544:F" /grant "SYSTEM:F"
```

### Administrators 그룹 계정 키 등록 위치

Administrators 그룹 계정은 `~/.ssh/authorized_keys`가 무시됩니다.

```text
# 일반 계정
C:\Users\<username>\.ssh\authorized_keys

# Administrators 그룹 계정 (ansibleuser 포함)
C:\ProgramData\ssh\administrators_authorized_keys
```

### Linux vs Windows 모듈 대응표

| 용도        | Linux                     | Windows                       |
|-------------|---------------------------|-------------------------------|
| 명령 실행   | `command`, `shell`        | `win_shell`, `win_command`    |
| 파일 관리   | `ansible.builtin.file`    | `ansible.windows.win_file`    |
| 패키지      | `ansible.builtin.package` | `ansible.windows.win_package` |
| 서비스      | `ansible.builtin.service` | `ansible.windows.win_service` |
| 연결 테스트 | `ansible.builtin.ping`    | `ansible.windows.win_ping`    |
| 업데이트    | `ansible.builtin.apt/dnf` | `ansible.windows.win_updates` |

---

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- Ansible Docs — Windows Guide: [docs.ansible.com](https://docs.ansible.com/ansible/latest/os_guide/windows_usage.html) — ★★★☆☆
- Ansible Docs — Windows Modules: [docs.ansible.com](https://docs.ansible.com/ansible/latest/collections/ansible/windows/) — ★★★☆☆
- Ansible Docs — Windows Remote Management (HTTPS 인증서 검증): [docs.ansible.com](https://docs.ansible.com/ansible/latest/os_guide/windows_winrm.html) — ★★★☆☆
- [windows_openssh_install.md](../../04_security/hardening/windows_openssh_install.md)

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-05-19

**마지막 업데이트**: 2026-12-22

© 2026 siasia86. Licensed under CC BY 4.0.
