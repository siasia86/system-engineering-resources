# Windows DPAPI와 자격 증명 관리자
<!-- reference: _reference/local_credential_storage_official_notes.md -->

Windows에서 비밀번호·토큰을 평문 파일 대신 DPAPI(Data Protection API)와 자격 증명 관리자에 보관하고, PowerShell 스크립트가 한 번 저장한 값을 꺼내 쓰는 방법을 정리합니다. Microsoft Learn 공식 문서 기준(2026-12-01 확인)이며, 작성 환경에 Windows가 없어 명령은 실행하지 않았습니다(미검증). 선택 기준은 [로컬 자격증명 보호 저장 개요](local_credential_protected_storage.md)에서 다룹니다.

## 목차

| 섹션                                                                                                                  |
|-----------------------------------------------------------------------------------------------------------------------|
| [1. DPAPI 원리](#1-dpapi-원리) / [2. 복호화되지 않는 경우](#2-복호화되지-않는-경우)                                   |
| [3. PowerShell로 저장하고 꺼내 쓰기](#3-powershell로-저장하고-꺼내-쓰기) / [4. SecretManagement](#4-secretmanagement) |
| [5. 자격 증명 관리자](#5-자격-증명-관리자) / [6. 한계와 점검](#6-한계와-점검)                                         |

---

## 1. DPAPI 원리

DPAPI는 운영체제가 사용자 로그온 자격에서 만든 키로 데이터를 암호화합니다. 앱은 키를 직접 관리하지 않고 `CryptProtectData`·`CryptUnprotectData`만 부릅니다.

| 범위        | 복호화할 수 있는 주체                     | 공식 설명                                                                                            |
|-------------|-------------------------------------------|------------------------------------------------------------------------------------------------------|
| 사용자 범위 | 같은 사용자 로그온 자격, 보통 같은 컴퓨터 | "only a user with the same logon credential as the user who encrypted the data can decrypt the data" |
| 컴퓨터 범위 | 그 컴퓨터의 모든 사용자·프로세스          | "Any user on the computer ... can use CryptUnprotectData to decrypt the data"                        |

- 사용자 범위 키(MasterKey)는 사용자 비밀번호에서 만든 키로 암호화되어 사용자 프로필 아래(`Protect\<SID>`)에 저장됩니다. 🟡 정확한 경로는 공식 문서끼리 표기가 달라 단정하지 않습니다.
- 로밍 프로필이 있으면 다른 컴퓨터에서도 복호화될 수 있습니다.
- .NET에서는 `ProtectedData`(`DataProtectionScope.CurrentUser` / `LocalMachine`)로 씁니다. 컴퓨터 범위는 "Use this value only when you trust every account on a computer."
- 🔵 `CryptProtectData`의 prompt 기반 흐름(`pPromptStruct`)은 "deprecated and will be removed in April 2027"입니다. 새 코드에서 쓰지 않습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 2. 복호화되지 않는 경우

DPAPI는 "같은 사용자, 같은 컴퓨터"에 묶이므로 다음 경우 저장한 값을 다시 넣어야 합니다.

| 상황                              | 결과                                                     |
|-----------------------------------|----------------------------------------------------------|
| 다른 사용자 계정으로 실행         | 복호화 실패(예약 작업·서비스 계정 주의)                  |
| 파일을 다른 컴퓨터로 복사         | 복호화 실패(로밍 프로필 예외)                            |
| 관리자가 비밀번호를 **재설정**    | 이전 데이터 복호화 불가. 도메인은 DC의 백업 키로 복구    |
| 사용자가 비밀번호를 직접 **변경** | MasterKey가 새 비밀번호로 다시 암호화되어 계속 사용 가능 |
| Linux·macOS의 PowerShell          | DPAPI가 없어 암호화되지 않음(3절)                        |

- 공식 원문(도메인): "if their password is administratively reset or reset from another device, the previously encrypted data can no longer be decrypted using the new keys derived from the user's new password."
- 🟡 로컬 계정의 관리자 재설정도 같은 결과로 보지만, 공식 문장은 도메인 문서에만 있습니다.
- 그러므로 DPAPI로 저장한 값은 **원본이 아니라 사본**으로 다룹니다. 원본은 비밀번호 관리자나 중앙 저장소에 두고, 복호화가 안 되면 다시 넣는 절차를 정해 둡니다.

[⬆ 목차로 돌아가기](#목차)

---

## 3. PowerShell로 저장하고 꺼내 쓰기

### PSCredential을 파일로 (가장 단순)

```powershell
# 한 번: 실행할 계정으로 로그인한 상태에서 저장 (입력 창에서 받음)
$path = Join-Path $env:LOCALAPPDATA 'myjob\test-db.cred.xml'
New-Item -ItemType Directory -Force (Split-Path $path) | Out-Null
Get-Credential -Message 'test DB 계정' | Export-Clixml -Path $path

# 매번: 같은 계정·같은 컴퓨터에서 읽기
$cred = Import-Clixml -Path $path
Invoke-SomeTool -Credential $cred
```

- 공식 설명: "The encryption ensures that only your user account on only that computer can decrypt the contents of the credential object. The exported CLIXML file can't be used on a different computer or by a different user."
- **예약 작업·서비스로 돌릴 스크립트는 그 실행 계정으로 저장**해야 합니다. 관리자 계정으로 저장한 파일은 서비스 계정이 풀지 못합니다.
- 비 Windows 주의: "On non-Windows operating systems such as macOS and Linux, credentials are exported as a plain text stored as a Unicode character array. This provides some obfuscation but does not provide encryption."

### SecureString 문자열

```powershell
# 키 없이 변환하면 DPAPI 사용
Read-Host -AsSecureString -Prompt 'token' | ConvertFrom-SecureString | Set-Content $env:LOCALAPPDATA\myjob\token.txt
$secure = Get-Content $env:LOCALAPPDATA\myjob\token.txt | ConvertTo-SecureString
```

- `-Key`·`-SecureKey`를 주면 DPAPI 대신 AES 키로 암호화합니다. 이때 키를 어디 둘지가 다시 문제가 되므로, 다른 컴퓨터로 옮겨야 하는 경우가 아니면 키 없이 씁니다.
- `ConvertTo-SecureString -AsPlainText`는 원문이 "can show up in event logs and command history logs"이므로 스크립트에 평문을 넣는 용도로 쓰지 않습니다.
- .NET은 `SecureString`을 새 개발에 권장하지 않습니다("We recommend that you don't use the SecureString class for new development on .NET (Core)"). PowerShell 명령이 요구하는 형식으로만 쓰고, 보호는 DPAPI 저장이 담당한다고 이해합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 4. SecretManagement

`Microsoft.PowerShell.SecretManagement`(v1.1.2)와 로컬 저장소 `Microsoft.PowerShell.SecretStore`(v1.0.6)는 이름으로 비밀을 저장·조회하는 공통 명령을 줍니다.

```powershell
Install-Module Microsoft.PowerShell.SecretManagement, Microsoft.PowerShell.SecretStore -Scope CurrentUser
Register-SecretVault -Name SecretStore -ModuleName Microsoft.PowerShell.SecretStore -DefaultVault

Set-Secret -Name TestDbPassword          # 값은 프롬프트로 입력
$cred = Get-Secret -Name TestDbPassword  # SecureString으로 반환
```

| 설정(`Set-SecretStoreConfiguration`) | 기본값      | 비고                                                |
|--------------------------------------|-------------|-----------------------------------------------------|
| `Scope`                              | CurrentUser | "Only CurrentUser is currently supported."          |
| `Authentication`                     | Password    | `None`은 "shouldn't be used with important secrets" |
| `PasswordTimeout`                    | 900초       | 잠금 해제 유지 시간                                 |
| `Interaction`                        | Prompt      | 자동화는 `None` + `Unlock-SecretStore`              |

- 🟡 현재 상태: "The PowerShell team has decided that Secret modules are feature complete and will no longer be actively developed. The modules will continue to be supported for security and critical bug fixes. The code repository has been archived." 새로 도입할 때 이 점을 고려합니다.
- 자동화 예시는 저장소 비밀번호를 `Export-Clixml`(DPAPI)로 저장해 `Unlock-SecretStore`에 넘기는 방식이며, 공식 문서도 "This is a Windows-only solution"이라고 적습니다. 결국 3절 DPAPI 파일에 기대는 구조입니다.
- 자격 증명 관리자를 저장소로 쓰는 확장(`SecretManagement.JustinGrote.CredMan`)은 커뮤니티 확장이며 Microsoft 소유가 아닙니다.

[⬆ 목차로 돌아가기](#목차)

---

## 5. 자격 증명 관리자

자격 증명 관리자(Credential Manager)는 사용자별로 자격 증명을 보관하는 Windows 기능입니다. 제어판의 "자격 증명 관리자"나 `cmdkey`로 다룹니다.

```cmd
cmdkey /list
rem /pass 뒤에 값을 붙이지 않으면 비밀번호 입력을 요청
cmdkey /generic:test-api /user:svc_test /pass
rem Windows 자격 증명(SMB 등)
cmdkey /add:fileserver01 /user:DOMAIN\svc_test /pass
cmdkey /delete:test-api
```

- cmd에서 `::`·`rem`은 줄 맨 앞에서만 주석입니다. 명령 뒤에 붙이면 인자로 넘어가므로 주석은 따로 줄을 씁니다.
- 공식 설명: `/pass:<password>`는 "If `<password>` isn't supplied, it will be requested." 반면 `/pass` 자체를 빼면 비밀번호 없이 사용자 이름만 저장되고, 공식 예시대로 그 대상에 접근할 때마다 비밀번호를 묻습니다.

| 종류                      | 누가 읽나                              | Credential Guard |
|---------------------------|----------------------------------------|------------------|
| Windows(도메인) 자격 증명 | LSA 안의 코드만 읽기·쓰기, 앱은 쓰기만 | 보호됨           |
| 일반(Generic) 자격 증명   | 사용자 프로세스가 읽고 씀              | 보호 안 됨       |
| 인증서 기반               | 스마트 카드 등                         | -                |

- 공식 원문: "Generic credentials, such as user names and passwords that you use to sign in websites, aren't protected since the applications require your clear-text password."
- `cmdkey /pass:<값>`처럼 값을 명령줄에 쓰면 명령 기록과 프로세스 감사 로그(이벤트 4688 명령줄 기록)에 남을 수 있습니다. 값 없이 `/pass`만 써서 입력을 받습니다.
- Credential Guard가 켜진 PC(Windows 11 22H2 이상 기본)에서는 백업한 Windows 자격 증명을 복원할 수 없고, TPM을 초기화하면 저장된 Windows 자격 증명이 지워집니다.
- 🟡 자격 증명 관리자의 저장 파일 위치와 "DPAPI로 보호된다"는 공식 문장은 찾지 못했습니다. 사용자 단위로 운영체제가 보호한다고만 이해합니다.
- 앱(WinRT)용 Credential Locker(`PasswordVault`)는 Microsoft 계정으로 로밍되며 앱당 20개까지 저장합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 6. 한계와 점검

### 막는 것과 못 막는 것

| 막는 것                                           | 못 막는 것                                                                                                                              |
|---------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------|
| 스크립트·설정 파일에 평문이 남는 사고             | 같은 사용자로 실행되는 다른 프로세스("all applications running under the same user can access any protected data that they know about") |
| 파일이 다른 PC·다른 사용자에게 복사되었을 때 노출 | 그 사용자로 로그인한 세션을 가진 관리자·공격자                                                                                          |
| 저장소 commit·백업 검색으로 값이 드러나는 일      | 컴퓨터 범위로 저장한 값(그 PC의 모든 프로세스)                                                                                          |
|                                                   | 도메인 DPAPI 백업 키를 가진 사람("decrypt DPAPI-encrypted data for any domain user")                                                    |

### 점검표

- [ ] 저장은 실제로 실행할 계정으로 했다(예약 작업·서비스 계정 포함).
- [ ] 컴퓨터 범위(`LocalMachine`)를 쓰지 않았거나, 그 PC의 모든 계정을 신뢰한다.
- [ ] 스크립트·명령에 `-AsPlainText` 평문, `cmdkey /pass:<값>`이 없다.
- [ ] PowerShell 기록·transcript·Script Block Logging에 값이 남지 않는지 확인했다([스크립트의 비밀 값 처리](secret_safe_script_patterns.md)).
- [ ] 비밀번호 재설정·PC 교체 때 값을 다시 넣는 절차와 원본 위치가 정해져 있다.
- [ ] 값이 노출되었으면 저장 위치를 고치는 것과 별도로 값 자체를 교체한다.

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- [_reference/local_credential_storage_official_notes.md](../../_reference/local_credential_storage_official_notes.md) — 공식 문구 대조 노트
- CryptProtectData: [learn.microsoft.com/en-us/windows/win32/api/dpapi/nf-dpapi-cryptprotectdata](https://learn.microsoft.com/en-us/windows/win32/api/dpapi/nf-dpapi-cryptprotectdata) — ★★★★☆
- DPAPI backup keys on AD DCs: [learn.microsoft.com/en-us/windows/win32/seccng/cng-dpapi-backup-keys-on-ad-domain-controllers](https://learn.microsoft.com/en-us/windows/win32/seccng/cng-dpapi-backup-keys-on-ad-domain-controllers) — ★★★☆☆
- Export-Clixml: [learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/export-clixml](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/export-clixml) — ★★★★☆
- SecretManagement overview: [learn.microsoft.com/en-us/powershell/utility-modules/secretmanagement/overview](https://learn.microsoft.com/en-us/powershell/utility-modules/secretmanagement/overview) — ★★★☆☆
- cmdkey: [learn.microsoft.com/en-us/windows-server/administration/windows-commands/cmdkey](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/cmdkey) — ★★★☆☆
- Credential Guard considerations: [learn.microsoft.com/en-us/windows/security/identity-protection/credential-guard/considerations-known-issues](https://learn.microsoft.com/en-us/windows/security/identity-protection/credential-guard/considerations-known-issues) — ★★★☆☆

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
