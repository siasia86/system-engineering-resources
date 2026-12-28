# FreeRADIUS 설치

<!-- reference: _reference/freeradius_official_notes.md -->

처음 설치하는 사람이 Linux 서버에 FreeRADIUS를 설치하고 `radtest`로 `Access-Accept`를 받을 때까지 따라 하는 문서입니다. 원리는 [FreeRADIUS 개념](freeradius_concepts.md), NAS 등록·2단계 인증은 [FreeRADIUS 가이드](freeradius_guide.md)를 봅니다.

> Ubuntu 24.04 컨테이너(패키지 `3.2.5+dfsg-3~ubuntu24.04.4`)와 Rocky Linux 10 컨테이너(`3.2.8`)에서 2절의 패키지 설치와 4절의 시험 사용자·`radtest`를 실행해 확인했습니다(2026-12-28). systemd 서비스 제어, 방화벽, 제거, Rocky 9는 **확인하지 않았습니다**. 버려도 되는 시험 VM에서 먼저 따라 합니다. 공유 비밀과 비밀번호의 `<...>`는 실제 값으로 바꿉니다.

## 목차

| 섹션                                                                                                          |
|---------------------------------------------------------------------------------------------------------------|
| [1. 준비물](#1-준비물) / [2. 설치](#2-설치) / [3. 배포판별 위치](#3-배포판별-위치) / [4. 첫 시험](#4-첫-시험) |
| [5. 기본값 정리](#5-기본값-정리) / [6. 방화벽](#6-방화벽) / [7. 문제 해결](#7-문제-해결) / [8. 제거](#8-제거) |
| [참고 자료](#참고-자료)                                                                                       |

## 1. 준비물

| 항목     | 기준                                                                     |
|----------|--------------------------------------------------------------------------|
| OS       | Ubuntu 24.04(3.2.5) 또는 Rocky Linux 10(3.2.8). Rocky 9는 3.0.x          |
| 권한     | `sudo`                                                                   |
| 시간     | NTP 동기화(`timedatectl`). OTP와 로그 대조에 필요                        |
| 네트워크 | NAS에서 UDP 1812(accounting을 쓰면 1813)에 닿을 것. 인터넷에는 열지 않음 |

[⬆ 목차로 돌아가기](#목차)

## 2. 설치

### Ubuntu

```bash
sudo apt-get update
sudo apt-get install -y freeradius freeradius-utils
freeradius -v | head -n 3
systemctl status freeradius --no-pager
```

패키지를 설치하면 서비스가 바로 시작됩니다.

### Rocky Linux

```bash
sudo dnf install -y freeradius freeradius-utils
radiusd -v | head -n 3
sudo -u radiusd /etc/raddb/certs/bootstrap
sudo radiusd -XC | tail -n 3
sudo systemctl enable --now radiusd
```

Rocky Linux 10 패키지는 EAP용 시험 인증서를 만들어 두지 않아, `bootstrap`을 실행하기 전에는 `radiusd -XC`가 `server.pem`이 없다며 실패했습니다. `bootstrap` 중 `.cnf` 파일의 `chmod` 경고는 결과에 영향이 없었습니다. 이 인증서는 시험용이므로 EAP를 운영에 쓰면 실제 인증서로 바꿉니다. 그 밖의 시작 실패는 `sudo radiusd -X`의 마지막 오류를 봅니다.

[⬆ 목차로 돌아가기](#목차)

## 3. 배포판별 위치

| 항목      | Ubuntu                 | Rocky·RHEL         |
|-----------|------------------------|--------------------|
| 설정      | `/etc/freeradius/3.0/` | `/etc/raddb/`      |
| 서비스    | `freeradius`           | `radiusd`          |
| 실행 명령 | `freeradius`           | `radiusd`          |
| 실행 계정 | `freerad`              | `radiusd`          |
| 로그      | `/var/log/freeradius/` | `/var/log/radius/` |

Ubuntu 24.04 패키지의 서비스 파일은 설정 디렉터리를 **읽기 전용**으로 묶습니다(Rocky 10 패키지의 서비스 파일에는 그 설정이 없었습니다). 서비스가 실행 중에 써야 하는 파일(OTP 비밀 파일 등)은 어느 배포판이든 설정 디렉터리 밖에 둡니다.

[⬆ 목차로 돌아가기](#목차)

## 4. 첫 시험

아래는 Ubuntu 경로입니다. Rocky는 3절의 위치와 명령으로 바꿉니다.

### 시험 사용자 추가

`/etc/freeradius/3.0/mods-config/files/authorize`의 **맨 위**에 넣습니다.

```text
testuser Cleartext-Password := "<시험 비밀번호>"
```

### 설정 검사와 시험

```bash
sudo freeradius -CX | tail -n 3
sudo systemctl restart freeradius
radtest testuser '<시험 비밀번호>' 127.0.0.1 0 testing123
```

`testing123`은 `clients.conf`의 `localhost` client에 처음부터 들어 있는 시험용 공유 비밀입니다. 응답에 `Access-Accept`가 있으면 설치가 된 것입니다.

안 되면 서비스를 멈추고 앞에서 보이게 실행한 뒤 다른 창에서 `radtest`를 다시 합니다.

```bash
sudo systemctl stop freeradius
sudo freeradius -X
```

`Ctrl+C`로 끝내고 `sudo systemctl start freeradius`로 되돌립니다. `-X`는 root로 실행되어 서비스의 파일 제한을 받지 않으므로, `-X`에서 되고 서비스에서 안 되면 권한·경로 문제를 봅니다.

[⬆ 목차로 돌아가기](#목차)

## 5. 기본값 정리

시험이 끝나면 바로 정리합니다.

1. `testuser` 줄을 지웁니다.
2. `clients.conf`의 `localhost`·`localhost_ipv6`에 있는 `testing123`을 새 비밀로 바꿉니다. 로컬 NAS나 시험에 쓰지 않으면 블록을 주석 처리합니다.

```bash
openssl rand -base64 30
```

```bash
sudo freeradius -CX | tail -n 3
sudo systemctl restart freeradius
```

공유 비밀과 비밀번호를 명령줄에 직접 쓰면 shell 기록과 프로세스 목록에 남습니다. `radtest`는 시험 계정으로만 씁니다.

[⬆ 목차로 돌아가기](#목차)

## 6. 방화벽

NAS가 다른 장비일 때만 엽니다. `192.0.2.10`은 NAS의 주소 예시입니다.

```bash
sudo ufw allow from 192.0.2.10 to any port 1812 proto udp
```

```bash
sudo firewall-cmd --permanent --add-rich-rule='rule family=ipv4 source address=192.0.2.10 port port=1812 protocol=udp accept'
sudo firewall-cmd --reload
```

accounting을 쓰면 1813도 같은 방식으로 엽니다. 방화벽과 `clients.conf` 양쪽에 NAS 주소를 좁게 적습니다.

[⬆ 목차로 돌아가기](#목차)

## 7. 문제 해결

| 증상                            | 확인할 것                                                                                            |
|---------------------------------|------------------------------------------------------------------------------------------------------|
| `radtest`가 응답 없이 시간 초과 | 서비스 상태, 포트(`sudo ss -lunp`), NAS 주소가 `clients.conf`에 있는지                               |
| 요청을 받았는데 버림            | 공유 비밀, `require_message_authenticator` 설정과 NAS의 지원                                         |
| `Access-Reject`                 | `-X` 출력에서 사용자를 찾았는지, 어느 `Auth-Type`을 골랐는지                                         |
| 설정을 고친 뒤 시작 실패        | `sudo freeradius -CX`가 알려 주는 파일과 줄                                                          |
| Rocky에서 `server.pem` 없음     | [2절](#2-설치)의 `bootstrap` 실행                                                                    |
| client를 추가했더니 시작 실패   | `Failed to add duplicate client`: 같은 주소의 블록이 둘. 기본 `localhost`(127.0.0.1)와 겹치는지 확인 |

[⬆ 목차로 돌아가기](#목차)

## 8. 제거

설정과 인증서를 남길지 먼저 정합니다. `purge`는 설정까지 지웁니다.

```bash
sudo apt-get remove freeradius freeradius-utils
```

```bash
sudo dnf remove freeradius freeradius-utils
```

[⬆ 목차로 돌아가기](#목차)

## 참고 자료

- [FreeRADIUS 공식 참조 노트](../../_reference/freeradius_official_notes.md)
- [FreeRADIUS 개념](freeradius_concepts.md) / [FreeRADIUS 가이드](freeradius_guide.md)
- Ubuntu 패키지: [packages.ubuntu.com/noble/freeradius](https://packages.ubuntu.com/noble/freeradius) — ★★★☆☆
- 설정 원본: [github.com/FreeRADIUS/freeradius-server](https://github.com/FreeRADIUS/freeradius-server/tree/v3.2.x/raddb) — ★★★☆☆
- `radtest`: [freeradius.org/radiusd/man/radtest.html](https://freeradius.org/radiusd/man/radtest.html) — ★★★☆☆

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
