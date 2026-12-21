# Windows 자동 로그인과 LSA secret
<!-- reference: _reference/local_credential_storage_official_notes.md -->

시험 VM·키오스크처럼 재부팅 뒤 사람 없이 데스크톱 세션이 필요한 경우의 Windows 자동 로그인을 정리합니다. 비밀번호를 레지스트리에 평문으로 두는 방식과 LSA secret에 암호화해 두는 방식의 차이, 설정·확인·해제, 남는 위험을 다룹니다. Microsoft 공식 문서 기준(2026-12-01 확인)이며, 작성 환경에 Windows가 없어 명령은 실행하지 않았습니다(미검증). 선택 기준은 [로컬 자격증명 보호 저장 개요](local_credential_protected_storage.md)에서 다룹니다.

## 목차

| 섹션                                                                                          |
|-----------------------------------------------------------------------------------------------|
| [1. 쓰는 조건](#1-쓰는-조건) / [2. 두 저장 방식](#2-두-저장-방식)                             |
| [3. Sysinternals Autologon으로 설정](#3-sysinternals-autologon으로-설정) / [4. 확인](#4-확인) |
| [5. 해제와 정리](#5-해제와-정리) / [6. 동작하지 않는 경우](#6-동작하지-않는-경우)             |
| [7. 무인 설치와의 관계](#7-무인-설치와의-관계) / [8. 남는 위험](#8-남는-위험)                 |

---

## 1. 쓰는 조건

자동 로그인은 "그 컴퓨터 앞에 앉은 사람은 누구나 그 계정"이 되게 하는 설정입니다. 공식 문서는 물리적으로 보호된 컴퓨터에서만 권합니다.

> "If you set a computer for autologon, anyone who can physically obtain access to the computer can gain access to all the computer's contents, including any networks it is connected to." — Turn on automatic logon in Windows

다음 조건을 모두 만족할 때만 씁니다.

- [ ] 시험 VM·전용 장비이며, 콘솔에 접근할 수 있는 사람이 정해져 있다.
- [ ] 자동 로그인 계정은 **전용 표준 사용자**다. 관리자, 개인 계정, Microsoft 계정, 도메인 관리 계정을 쓰지 않는다.
- [ ] 그 계정의 비밀번호를 다른 곳(다른 VM, 서비스, 사람 계정)에서 쓰지 않는다.
- [ ] 원격 레지스트리 접근을 신뢰할 수 없는 사용자에게 열지 않는다.
- [ ] 작업이 끝나면 해제하거나 VM을 폐기하는 절차가 있다.

데스크톱 세션이 꼭 필요하지 않은 자동화(예약 작업, 서비스, 원격 명령)라면 자동 로그인 없이 처리하는 편이 낫습니다. 원격 명령은 [Windows OpenSSH Server 설치](windows_openssh_install.md)의 키 인증을 참고합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 2. 두 저장 방식

| 항목              | 레지스트리 평문(`DefaultPassword` 값)                        | LSA secret(`DefaultPassword` secret)     |
|-------------------|--------------------------------------------------------------|------------------------------------------|
| 위치              | `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon` | LSA 비공개 데이터(`LsaStorePrivateData`) |
| 저장 형태         | 평문                                                         | 암호화                                   |
| 읽을 수 있는 주체 | "can be remotely read by the Authenticated Users group"      | 생성자와 관리자                          |
| 설정 도구         | 레지스트리 편집, 설치 응답 파일                              | Sysinternals Autologon                   |
| 판단              | 쓰지 않음                                                    | 시험 VM에서 쓸 수 있는 쪽                |

- Winlogon은 LSA secret을 먼저 찾고, 없으면 레지스트리 `DefaultPassword` 값을 씁니다("if Winlogon cannot find a password stored by the LsaStorePrivateData function, it will use the DefaultPassword value of the Winlogon key").
- LSA secret의 한계도 공식 문서에 적혀 있습니다: "The data stored by the LsaStorePrivateData function is not absolutely protected. However, the data is encrypted before being stored, and the key has a DACL that allows only the creator and administrators to read the data."
- 즉 LSA secret이 막는 것은 **일반 사용자와 원격 레지스트리 읽기**이고, 관리자 권한을 가진 사람은 막지 못합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 3. Sysinternals Autologon으로 설정

Sysinternals Autologon(v3.11, 2026-12-09 게시, 2026-12-21 확인)은 Windows 기본 자동 로그인을 설정하면서 비밀번호를 LSA secret에 둡니다.

1. Microsoft Learn의 Sysinternals 페이지에서 Autologon을 받고 서명을 확인합니다.
2. 관리자 권한으로 실행하고 사용자 이름, 도메인(로컬 계정은 컴퓨터 이름), 비밀번호를 화면에 입력한 뒤 **Enable**을 누릅니다.
3. 재부팅해 자동 로그인되는지 확인합니다.

- 공식 경고: "Although the password is encrypted in the registry as an LSA secret, a user with administrative rights can easily retrieve and decrypt it."
- 공식 설명: "Autologon does not verify the submitted credentials, nor does it verify that the specified user account is allowed to log on to the computer." 비밀번호를 틀리게 넣어도 설정은 되고 재부팅 때 실패합니다.
- 명령줄 형식(`autologon <user> <domain> <password>`)도 있지만 비밀번호가 명령 기록과 프로세스 감사 로그에 남을 수 있습니다. 시험 VM 이미지를 만드는 스크립트에서 쓴다면 값이 기록에 남지 않는지 [스크립트의 비밀 값 처리](secret_safe_script_patterns.md)의 기준으로 먼저 확인합니다. 🟡 `/accepteula` 옵션은 이 도구의 공식 페이지에 없어 확인하지 못했습니다.
- 레지스트리에 `DefaultPassword`를 직접 쓰는 방법(공식 KB의 방식)은 평문이므로 이 문서에서는 다루지 않습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 4. 확인

```powershell
# 자동 로그인 설정 상태 (비밀번호 값은 출력하지 않음)
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon' |
  Select-Object AutoAdminLogon, DefaultUserName, DefaultDomainName, AutoLogonCount

# 평문 DefaultPassword 값이 남아 있는지 (값 자체는 출력하지 않고 존재만 확인)
$p = (Get-Item 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon').GetValueNames() -contains 'DefaultPassword'
"평문 DefaultPassword 값 존재: $p"
```

- `AutoAdminLogon`이 `1`이고 `DefaultUserName`이 전용 계정이면 설정된 상태입니다.
- LSA secret 방식인데 평문 `DefaultPassword` 값이 남아 있으면, 예전에 레지스트리로 설정한 흔적입니다. 5절대로 지웁니다.

[⬆ 목차로 돌아가기](#목차)

---

## 5. 해제와 정리

```powershell
# 관리자 PowerShell
$k = 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon'
Set-ItemProperty $k -Name AutoAdminLogon -Value '0'
Remove-ItemProperty $k -Name DefaultPassword -ErrorAction SilentlyContinue
Remove-ItemProperty $k -Name AutoLogonCount  -ErrorAction SilentlyContinue
```

- Sysinternals Autologon을 다시 실행해 **Disable**을 누르면 LSA secret 쪽도 정리됩니다. 위 명령은 평문 값 정리용입니다.
- 한 번만 건너뛰려면 로그인할 때 Shift 키를 누르고 있습니다.
- 계정 비밀번호를 바꾸면 자동 로그인은 실패합니다. 다시 설정하거나, 해제 후 계정을 지웁니다.
- 해제했어도 그 비밀번호는 노출된 적이 있는 값으로 보고, 계정을 계속 쓸 경우 비밀번호를 바꿉니다.

[⬆ 목차로 돌아가기](#목차)

---

## 6. 동작하지 않는 경우

| 원인                                           | 공식 설명·조치                                                       |
|------------------------------------------------|----------------------------------------------------------------------|
| 로그온 배너(법적 고지)가 정책으로 설정됨       | 자동 로그인이 동작하지 않음. 시험 VM에서는 정책 적용 범위를 확인     |
| Exchange ActiveSync 비밀번호 제한              | Windows 8.1부터 의도된 동작으로 자동 로그인 안 됨                    |
| 다른 사용자가 콘솔에 로그인함                  | `DefaultUserName`이 바뀌어 다음 자동 로그인이 실패할 수 있음         |
| 비밀번호가 비어 있거나 없음                    | `DefaultPassword`가 없으면 Windows가 `AutoAdminLogon`을 0으로 되돌림 |
| 로그인할 때 Shift를 누름                       | 그 한 번 건너뜀                                                      |
| Microsoft 계정의 "Windows Hello 로그인만 허용" | 🟡 비밀번호 로그인이 꺼지므로 영향이 있을 수 있으나 공식 문장 없음   |

- 🟡 인터넷 자료에 흔한 `ForceAutoLogon`, `DevicePasswordLessBuildVersion` 레지스트리 값은 공식 문서에서 확인하지 못해 싣지 않습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 7. 무인 설치와의 관계

설치 응답 파일의 `Microsoft-Windows-Shell-Setup | AutoLogon`(`Username`, `Password`, `LogonCount`)도 자동 로그인을 켭니다.

- "AutoLogon credentials are deleted from the unattended installation answer file after Windows Setup is complete."
- "Make sure AutoLogon is disabled on computers that are delivered to customers."
- `LogonCount`는 0보다 크면 Windows가 1을 더하는 알려진 문제가 있어, 정확히 한 번만 하려면 첫 로그인 명령에서 `AutoLogonCount`를 0으로 설정합니다.
- 응답 파일의 `PlainText=false`는 숨김일 뿐 암호화라고 문서화되어 있지 않습니다. 응답 파일과 캐시 처리는 [골든 이미지와 sysprep](../../02_infrastructure/windows_server/windows_golden_image_sysprep.md)과 [응답 파일 참조 노트](../../_reference/windows_unattend_answer_file_official_notes.md)를 참고합니다.
- 설치 자동화(Ansible 등)로 자동 로그인을 설정하는 방법은 이 문서에서 다루지 않습니다. 변수 암호화는 [Ansible Vault](../../02_infrastructure/iac/ansible_vault.md)를 참고합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 8. 남는 위험

| 위험                                  | 줄이는 방법                                                 |
|---------------------------------------|-------------------------------------------------------------|
| 콘솔에 접근한 사람이 그 계정으로 사용 | 전용 표준 계정, 하이퍼바이저 콘솔 접근 제한, 화면 잠금 정책 |
| 관리자가 LSA secret을 복호화          | 같은 비밀번호를 다른 곳에서 쓰지 않음, 시험 VM 수명 제한    |
| 그 계정으로 연결된 네트워크 자원 노출 | 계정에 공유 폴더·운영 시스템 권한을 주지 않음               |
| VM 이미지·스냅숏에 설정이 남음        | 이미지로 배포하기 전 해제, 템플릿에는 넣지 않음             |
| 평문 값의 잔존                        | 4절 확인을 정기 점검에 넣음                                 |

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- [_reference/local_credential_storage_official_notes.md](../../_reference/local_credential_storage_official_notes.md) — 공식 문구 대조 노트
- Turn on automatic logon in Windows: [learn.microsoft.com/en-us/troubleshoot/windows-server/user-profiles-and-logon/turn-on-automatic-logon](https://learn.microsoft.com/en-us/troubleshoot/windows-server/user-profiles-and-logon/turn-on-automatic-logon) — ★★★★☆
- Sysinternals Autologon: [learn.microsoft.com/en-us/sysinternals/downloads/autologon](https://learn.microsoft.com/en-us/sysinternals/downloads/autologon) — ★★★★☆
- Protecting the Automatic Logon Password: [learn.microsoft.com/en-us/windows/win32/secauthn/protecting-the-automatic-logon-password](https://learn.microsoft.com/en-us/windows/win32/secauthn/protecting-the-automatic-logon-password) — ★★★☆☆
- LsaStorePrivateData: [learn.microsoft.com/en-us/windows/win32/api/ntsecapi/nf-ntsecapi-lsastoreprivatedata](https://learn.microsoft.com/en-us/windows/win32/api/ntsecapi/nf-ntsecapi-lsastoreprivatedata) — ★★★☆☆
- Unattend AutoLogon: [learn.microsoft.com/en-us/windows-hardware/customize/desktop/unattend/microsoft-windows-shell-setup-autologon](https://learn.microsoft.com/en-us/windows-hardware/customize/desktop/unattend/microsoft-windows-shell-setup-autologon) — ★★★☆☆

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

**마지막 업데이트**: 2026-12-21

© 2026 siasia86. Licensed under CC BY 4.0.
