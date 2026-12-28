# FreeRADIUS 가이드

<!-- reference: _reference/freeradius_official_notes.md -->

NAS 등록, 사용자 관리, `비밀번호 + TOTP` 2단계 인증, 운영 점검을 다룹니다. 설치는 [FreeRADIUS 설치](freeradius_install.md), 원리는 [FreeRADIUS 개념](freeradius_concepts.md)을 봅니다.

> Ubuntu 24.04 컨테이너(패키지 `3.2.5+dfsg-3~ubuntu24.04.4`)에서 1·2·4절의 설정과 `radtest` 결과, 3절의 hash 비밀번호·거부를 확인했습니다(2026-12-28). Rocky Linux 10 컨테이너(`3.2.8`)에서는 4절의 PAM+TOTP를 확인했습니다. systemd 서비스 아래 실행, SELinux, VLAN 속성, accounting은 **확인하지 않았습니다**. 시험 서버에서 확인한 뒤 적용합니다. 주소 `192.0.2.x`는 문서용 값입니다.

## 목차

| 섹션                                                                                                                   |
|------------------------------------------------------------------------------------------------------------------------|
| [1. NAS 등록](#1-nas-등록) / [2. Message-Authenticator](#2-message-authenticator) / [3. 사용자 파일](#3-사용자-파일)   |
| [4. 비밀번호와 TOTP](#4-비밀번호와-totp) / [5. 로그와 accounting](#5-로그와-accounting) / [6. 운영 점검](#6-운영-점검) |
| [7. 문제 해결](#7-문제-해결) / [참고 자료](#참고-자료)                                                                 |

## 1. NAS 등록

`clients.conf`에 NAS마다 블록을 만듭니다.

```text
client vpn-gw {
    ipaddr = 192.0.2.10
    secret = <NAS마다 다른 긴 무작위 비밀>
    require_message_authenticator = yes
}
```

- NAS마다 다른 비밀을 씁니다. 하나가 새도 다른 NAS에 영향이 없습니다.
- 대역(`192.0.2.0/24`) 등록은 그 대역의 모든 장비를 믿는 것이므로 필요할 때만 씁니다.
- 같은 주소의 블록을 둘 만들 수 없습니다. NAS가 같은 서버에 있으면 새 블록을 만들지 말고 기본 `localhost` 블록을 고칩니다.
- 비밀에는 ASCII 문자를 씁니다. 긴 비밀을 지원하지 않는 NAS가 있어 양쪽의 길이 제한을 확인합니다.

```bash
sudo freeradius -CX | tail -n 3
sudo systemctl restart freeradius
```

[⬆ 목차로 돌아가기](#목차)

## 2. Message-Authenticator

BlastRADIUS 대응 설정입니다. 전역 값은 `radiusd.conf`의 `security` 절에 있고 `client` 블록에서 덮어씁니다.

| 설정                            | 값     | `Message-Authenticator`가 없는 요청            |
|---------------------------------|--------|------------------------------------------------|
| `require_message_authenticator` | `yes`  | 버림                                           |
|                                 | `auto` | 그 NAS의 첫 요청을 보고 `yes` 또는 `no`로 바꿈 |
|                                 | `no`   | 받음                                           |
| `limit_proxy_state`             | `yes`  | `Proxy-State`가 있으면 버림, 없으면 받음       |
|                                 | `auto` | 첫 요청을 보고 정함                            |
|                                 | `no`   | 받음                                           |

- `require_message_authenticator = yes`이면 `limit_proxy_state`는 적용되지 않습니다.
- `auto`로 바뀐 값은 서버를 다시 시작하면 유지되지 않습니다. 확인이 끝나면 `yes`로 고정합니다.
- 3.2.x 원본의 전역 기본값은 `require_message_authenticator = yes`, `limit_proxy_state = auto`이지만 Ubuntu 24.04와 Rocky Linux 10 패키지는 **둘 다 `auto`**였습니다. 설치한 파일에서 확인합니다.
- `auto`는 속성 없는 첫 요청을 받고 로그에 `BlastRADIUS check` 경고를 남깁니다. `yes`로 버린 요청은 `-X` 출력에 `Receive - Insecure packet`으로 나옵니다.
- NAS가 이 속성을 보내지 않으면 `no`로 낮추기 전에 NAS 갱신·설정 변경을 먼저 검토합니다. 낮춘 상태는 응답 위조에 취약합니다.

```bash
grep -nE '^[[:space:]]*(require_message_authenticator|limit_proxy_state)' /etc/freeradius/3.0/radiusd.conf
```

[⬆ 목차로 돌아가기](#목차)

## 3. 사용자 파일

`mods-config/files/authorize`는 **위에서부터** 맞는 첫 항목을 적용합니다.

```text
# 비밀번호를 hash로 저장 (PAP에서 확인 가능)
alice   Crypt-Password := "<openssl passwd -6 결과>"

# 권한 속성을 함께 반환
bob     Crypt-Password := "<hash>"
        Tunnel-Type := VLAN,
        Tunnel-Medium-Type := IEEE-802,
        Tunnel-Private-Group-Id := "20"

# 거부
carol   Auth-Type := Reject
```

```bash
openssl passwd -6
```

- 응답 속성(VLAN 등)은 NAS가 지원할 때만 효과가 있습니다.
- CHAP·MS-CHAPv2는 hash로는 확인할 수 없는 조합이 있습니다([개념 4절](freeradius_concepts.md#4-인증-방식)).
- 사용자가 많거나 다른 시스템과 계정을 함께 쓰면 `ldap`·`sql` module을 검토합니다.

[⬆ 목차로 돌아가기](#목차)

## 4. 비밀번호와 TOTP

Linux 계정의 비밀번호와 Google Authenticator 호환 TOTP를 PAM으로 확인합니다. 사용자는 비밀번호 칸 하나에 `비밀번호` 뒤에 6자리 코드를 붙여 입력합니다. NAS가 **PAP**로 보내야 합니다.

> FreeRADIUS의 `pam` module 설정 파일은 메모리 누수 때문에 PAM을 인증에 쓰지 말 것을 권합니다. 쓴다면 메모리 사용량을 감시합니다. Ubuntu 24.04 패키지의 서비스 파일에는 `MemoryMax=2G`와 실패 시 재시작이 있습니다.

### 패키지와 module

```bash
sudo apt-get install -y libpam-google-authenticator
sudo ln -s ../mods-available/pam /etc/freeradius/3.0/mods-enabled/pam
```

### 설정

`sites-enabled/default`의 `authenticate` 절에서 `pam` 줄의 주석을 풉니다.

`mods-config/files/authorize`에 아래 줄을 넣습니다. 이 줄에 걸리기 전에 다른 항목이 맞으면 PAM을 쓰지 않습니다.

```text
DEFAULT Auth-Type := PAM
```

`/etc/pam.d/radiusd`는 원본을 복사해 두고 아래로 바꿉니다.

```text
auth    required  pam_google_authenticator.so forward_pass secret=/var/lib/freeradius/otp/${USER} user=freerad
auth    required  pam_unix.so use_first_pass
account required  pam_unix.so
```

| 항목                | 뜻                                                              |
|---------------------|-----------------------------------------------------------------|
| `forward_pass`      | 입력값에서 OTP를 떼고 남은 비밀번호를 다음 module로 넘김        |
| `secret=...${USER}` | 사용자별 비밀 파일. 서비스가 **써야** 하므로 설정 디렉터리 밖   |
| `user=freerad`      | 이 계정으로 비밀 파일을 읽고 씀                                 |
| `nullok` 없음       | 비밀 파일이 없는 계정은 거부. 2단계 인증을 강제하려면 넣지 않음 |

`pam_unix`가 다른 사용자의 비밀번호를 확인하려면 `freerad`가 `/etc/shadow`를 읽을 수 있어야 합니다. Debian 계열 패키지는 설치할 때 `freerad`를 `shadow` 그룹에 넣습니다. `id freerad`로 확인합니다. 이 서버가 침해되면 모든 계정의 hash가 노출되므로 **RADIUS 전용 서버**로 두는 것이 안전합니다.

### 사용자 등록

```bash
sudo useradd --system --shell /usr/sbin/nologin alice
sudo passwd alice
sudo install -d -o freerad -g freerad -m 700 /var/lib/freeradius/otp
sudo -u freerad google-authenticator -t -d -f -r 3 -R 30 -w 3 -s /var/lib/freeradius/otp/alice
```

- `-t` TOTP, `-d` 같은 코드 재사용 금지, `-r 3 -R 30` 30초에 3번, `-w 3` 앞뒤 코드 허용.
- 명령은 앱에 등록한 뒤 **표시되는 6자리 코드를 입력하라고 묻습니다**(`-f`를 줘도 물음). 사용자가 입력해 확인합니다. 터미널이 없는 자동화에서만 `-C`(확인 생략)를 씁니다.
- 화면의 QR 코드와 비상 코드는 본인에게만 전달하고 저장하지 않습니다.

### 확인

```bash
sudo freeradius -CX | tail -n 3
sudo systemctl restart freeradius
radtest alice '<비밀번호><OTP>' 127.0.0.1 0 '<localhost 공유 비밀>'
```

시험에서 아래 경우는 모두 `Access-Reject`였습니다.

| 경우                                               | 이유                            |
|----------------------------------------------------|---------------------------------|
| 성공한 코드를 다시 사용                            | `-d`                            |
| 틀린 코드, 틀린 비밀번호, 코드 없이 비밀번호만     | 두 요소 모두 필요               |
| 비밀 파일이 없는 계정                              | `nullok` 없음                   |
| 비밀 파일 디렉터리에 쓸 수 없음                    | PAM module이 파일을 갱신해야 함 |
| 30초에 3번을 넘긴 뒤의 올바른 값(31초 뒤에는 허용) | `-r 3 -R 30`                    |
| `usermod --lock --expiredate 1`로 잠근 계정        | PAM account 검사                |

### 해제와 되돌리기

| 상황          | 조치                                                                      |
|---------------|---------------------------------------------------------------------------|
| 계정 회수     | 비밀 파일 삭제 후 `sudo usermod --lock --expiredate 1 alice`              |
| 휴대폰 분실   | 비밀 파일을 다시 만들어 새 QR 전달                                        |
| 구성 되돌리기 | `DEFAULT` 줄과 `mods-enabled/pam` 링크 제거, PAM 원본 복원, 서비스 재시작 |

### RHEL 계열(Rocky Linux 10)

경로·계정·패키지가 다릅니다. PAM 설정 3줄은 `secret=`과 `user=`만 아래 값으로 바꿔 씁니다.

```bash
sudo dnf install -y epel-release
sudo dnf install -y google-authenticator
sudo ln -s ../mods-available/pam /etc/raddb/mods-enabled/pam
```

| 항목      | Ubuntu                        | Rocky Linux 10               |
|-----------|-------------------------------|------------------------------|
| module    | `libpam-google-authenticator` | `google-authenticator`(EPEL) |
| 설정 경로 | `/etc/freeradius/3.0/`        | `/etc/raddb/`                |
| 비밀 파일 | `/var/lib/freeradius/otp`     | `/var/lib/radiusd/otp`       |
| 계정      | `freerad`                     | `radiusd`                    |

`radiusd` 계정은 `/etc/shadow`를 읽지 못해, 위 구성만으로는 `pam_authenticate failed: Authentication service cannot retrieve authentication info`로 거부됩니다. 아래 두 방법은 컨테이너에서 인증에 성공했지만 각각 보안 비용이 있습니다. 바꾼 뒤에는 `radiusd`를 다시 시작합니다.

| 방법                      | 바꾸는 것                                                                                               | 비용                                                                                       |
|---------------------------|---------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|
| `shadow` 그룹에 읽기 허용 | `groupadd -r shadow`, `chgrp shadow /etc/shadow`, `chmod 040 /etc/shadow`, `usermod -aG shadow radiusd` | `radiusd`가 침해되면 모든 hash 노출. 패키지 갱신·점검 도구가 권한을 되돌릴 수 있음(미확인) |
| `radiusd`를 root로 실행   | `radiusd.conf`의 `user`·`group`을 `root`로                                                              | 데몬의 취약점이 곧 root 권한                                                               |

계정이 LDAP·AD에 있으면 SSSD를 거치는 PAM이나 LDAP module을 먼저 검토합니다(시험하지 않음). SELinux가 enforcing인 호스트의 동작은 컨테이너라 확인하지 못했습니다.

[⬆ 목차로 돌아가기](#목차)

## 5. 로그와 accounting

`radiusd.conf`의 `log` 절입니다.

```text
auth = yes
auth_badpass = no
auth_goodpass = no
```

- `auth = yes`는 허용·거부를 기록합니다.
- `auth_badpass`·`auth_goodpass`를 켜면 **비밀번호가 로그에 남습니다**. 켜지 않습니다.
- accounting은 NAS가 보낼 때만 쌓입니다. 기본 사이트는 `radacct/` 아래 상세 파일로 기록합니다. NAS가 보내지 않으면 NAS 자체 로그로 접속 시간을 봅니다.
- `-X` 출력에는 비밀번호가 보일 수 있습니다. 공유하기 전에 가립니다.

[⬆ 목차로 돌아가기](#목차)

## 6. 운영 점검

| 점검           | 내용                                                              |
|----------------|-------------------------------------------------------------------|
| 노출 범위      | UDP 1812·1813을 NAS 주소에만 허용. 인터넷 구간은 RadSec이나 VPN   |
| 공유 비밀      | NAS마다 다른 값, 시험용 `testing123` 없음                         |
| 응답 위조 대응 | NAS와 서버 모두 `Message-Authenticator` 요구                      |
| 시간           | NTP 동기화. TOTP는 시각이 어긋나면 실패                           |
| 가용성         | RADIUS가 멈추면 모든 로그인이 실패. 두 번째 서버나 비상 경로를 둠 |
| 갱신           | 배포판 보안 공지 확인, 갱신 전 설정 백업과 `-CX` 검사             |
| 백업           | 설정 디렉터리와 OTP 비밀 파일. 백업본도 비밀 자료로 보호          |

**두 번째 서버를 둘 때의 주의.** NAS에 따라 첫 서버가 **거절해도** 다음 서버에 다시 묻습니다(SoftEther VPN 4.44에서 확인). 한쪽에서만 계정을 잠그면 다른 쪽에서 허용되므로 계정·잠금·회수를 모든 서버에 같이 적용합니다. TOTP의 재사용 금지와 횟수 제한은 비밀 파일에 기록되므로 서버마다 파일이 따로면 공유되지 않습니다. 사용하는 NAS에서 거절 뒤의 동작을 확인합니다.

[⬆ 목차로 돌아가기](#목차)

## 7. 문제 해결

| 증상                                            | 원인 후보와 확인                                                             |
|-------------------------------------------------|------------------------------------------------------------------------------|
| NAS에서 시간 초과, 서버 로그에 요청 있음        | `Message-Authenticator` 요구로 버림, 공유 비밀 불일치                        |
| `radtest`는 되는데 NAS에서 거부                 | NAS가 CHAP·MS-CHAPv2로 보냄, 사용자 이름에 realm이 붙음                      |
| `-X`에서는 되는데 서비스에서는 거부             | 비밀 파일이 읽기 전용 경로에 있음, 파일 소유자·권한                          |
| PAM 인증이 항상 실패                            | `id freerad`에 `shadow` 없음, `DEFAULT Auth-Type := PAM` 위치, OTP 시각      |
| 코드가 맞는데 가끔 실패                         | 같은 코드 재사용, 30초에 3번 제한, 시각 차이                                 |
| Rocky에서 `cannot retrieve authentication info` | `radiusd`가 `/etc/shadow`를 읽지 못함([4절](#4-비밀번호와-totp)의 RHEL 계열) |
| 시작 실패                                       | `sudo freeradius -CX`의 파일·줄, 같은 주소의 `client` 중복                   |

[⬆ 목차로 돌아가기](#목차)

## 참고 자료

- [FreeRADIUS 공식 참조 노트](../../_reference/freeradius_official_notes.md)
- [FreeRADIUS 개념](freeradius_concepts.md) / [FreeRADIUS 설치](freeradius_install.md)
- [SoftEther VPN Server 가이드](../../01_fundamentals/networking/softether_vpn_server_guide.md)
- 설정 원본: [github.com/FreeRADIUS/freeradius-server](https://github.com/FreeRADIUS/freeradius-server/tree/v3.2.x/raddb) — ★★★☆☆
- google-authenticator-libpam: [github.com/google/google-authenticator-libpam](https://github.com/google/google-authenticator-libpam) — ★★★☆☆
- BlastRADIUS 안내: [freeradius.org/security](https://www.freeradius.org/security/) — ★★★☆☆

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-12-28

**마지막 업데이트**: 2026-12-28

© 2026 siasia86. Licensed under CC BY 4.0.
