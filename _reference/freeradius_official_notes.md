---
name: freeradius-official-notes
description: FreeRADIUS 3.2.x 판·패키지·설정 기본값·Message-Authenticator·PAM 검증 노트
last_checked: 2026-12-28
sources:
  - https://api.github.com/repos/FreeRADIUS/freeradius-server/releases/latest
  - https://github.com/FreeRADIUS/freeradius-server/tree/v3.2.x/raddb
  - https://github.com/FreeRADIUS/freeradius-server/tree/v3.2.x/debian
  - https://github.com/FreeRADIUS/freeradius-server/tree/v3.2.x/redhat
  - https://www.freeradius.org/security/
  - https://packages.ubuntu.com/noble/freeradius
  - https://dl.rockylinux.org/pub/rocky/
  - http://deployingradius.com/documents/protocols/compatibility.html
  - https://github.com/google/google-authenticator-libpam
---

# FreeRADIUS 공식 참조 노트

## 목차

| 섹션                                                                                                |
|-----------------------------------------------------------------------------------------------------|
| [1. 판과 패키지](#1-판과-패키지) / [2. 설정 기본값](#2-설정-기본값)                                 |
| [3. 서비스 파일과 계정](#3-서비스-파일과-계정) / [4. PAM과 TOTP](#4-pam과-totp)                     |
| [5. 확인하지 못한 것](#5-확인하지-못한-것) / [6. 실행 확인](#6-실행-확인) / [참고 자료](#참고-자료) |

## 1. 판과 패키지

| 항목           | 값                                                    | 확인일     |
|----------------|-------------------------------------------------------|------------|
| 최신 3.2.x     | 3.2.11 (`release_3_2_11`, 2026-11-26)                 | 2026-12-28 |
| Ubuntu 24.04   | 3.2.5+dfsg-3~ubuntu24.04.4(설치 시점)                 | 2026-12-28 |
| Rocky Linux 10 | 3.2.8-2.el10                                          | 2026-12-28 |
| Rocky Linux 9  | 3.0.27-3.el9                                          | 2026-12-28 |
| 보안 공지      | 2026-11-25, 3.0.29·3.2.11 미만의 overflow·memory leak | 2026-12-28 |

## 2. 설정 기본값

v3.2.x branch 원본 기준입니다. Ubuntu 24.04 패키지는 `require_message_authenticator`와 `limit_proxy_state`가 모두 `auto`였습니다.

| 항목                            | 내용                                                                                             |
|---------------------------------|--------------------------------------------------------------------------------------------------|
| 포트                            | `port = 0`(`/etc/services`의 1812·1813)                                                          |
| 기본 client                     | `localhost`(127.0.0.1)·`localhost_ipv6`, secret `testing123`                                     |
| `require_message_authenticator` | `yes`. `client` 블록에서 덮어씀                                                                  |
| `limit_proxy_state`             | `auto`. `require_message_authenticator`가 `yes`면 무시                                           |
| `log`                           | `auth = no`, `auth_badpass = no`, `auth_goodpass = no`                                           |
| 응답                            | TLS가 아니면 Access-Accept·Reject에 `Message-Authenticator`를 넣음(`rad_encode` 조건, 요약 확인) |
| `auto` 판정                     | `listen.c`의 `blastradius_checks()`: 첫 요청을 보고 `yes`/`no` 결정                              |

## 3. 서비스 파일과 계정

| 항목         | Debian                                          | Red Hat                           |
|--------------|-------------------------------------------------|-----------------------------------|
| 계정         | `freerad` (`freerad`를 `shadow`에 추가)         | `radiusd`                         |
| 읽기 전용    | `ReadOnlyDirectories=/etc/freeradius/`          | `ReadOnlyDirectories=/etc/raddb/` |
| 시작 전 검사 | `-Cx -lstdout`                                  | `-Cx -lstdout`                    |
| 기타         | `NoNewPrivileges`, `PrivateTmp`, `MemoryMax=2G` | 같음                              |

출처: `debian/freeradius.service`, `debian/freeradius-common.postinst`, `redhat/radiusd.service`. 프로젝트 원본 기준이며 배포판 패키지는 다를 수 있습니다(6절).

## 4. PAM과 TOTP

| 항목                 | 내용                                                                              |
|----------------------|-----------------------------------------------------------------------------------|
| `mods-available/pam` | `pam_auth = radiusd`. 메모리 누수를 이유로 PAM 인증을 권하지 않는다는 주석        |
| 기본 사이트          | `authenticate`의 `pam`은 주석 처리                                                |
| PAM 옵션             | `forward_pass` + `use_first_pass`. `pam_unix`와 함께 쓸 때 앞 module은 `required` |
| `rlm_totp`           | 3.2.x에 `mods-available/totp`가 있음. 설정 파일에서 재사용 방지 항목은 확인 못 함 |
| 호환표               | PAP는 모든 저장 형태, CHAP은 평문, MS-CHAP은 평문·NT hash. PAM 항목 없음          |

## 5. 확인하지 못한 것

- systemd 서비스 아래 실행, 방화벽, accounting, VLAN 속성.
- Rocky Linux·RHEL의 SELinux 동작, Rocky 9의 3.0.x 구성.

## 6. 실행 확인

2026-12-28에 Ubuntu 24.04와 Rocky Linux 10.2 컨테이너(systemd 없음)에서 서비스 계정으로 `-X` 실행해 확인했습니다. 표시가 없는 행은 Ubuntu 결과입니다.

| 항목                    | 결과                                                                        |
|-------------------------|-----------------------------------------------------------------------------|
| 패키지 값               | `security` 두 값 `auto`, `user = freerad`, `freerad`는 `shadow` 그룹        |
| 서비스 파일             | `ReadOnlyDirectories=/etc/freeradius/`                                      |
| 설치 절차               | `testing123`·hash 비밀번호 `Accept`, `Auth-Type := Reject` 거부             |
| 같은 주소의 client 2개  | `-CX`에서 `Failed to add duplicate client`                                  |
| PAM + TOTP              | 정상 값 `Accept`. 재사용·틀린 값·파일 없음·쓰기 불가·횟수 초과 거부         |
| `google-authenticator`  | `-f`가 있어도 확인 코드를 물음. `-C`로 생략                                 |
| `Message-Authenticator` | `yes` 또는 `limit_proxy_state = yes`에서 속성 없는 요청을 버림              |
| Rocky 10 설치 직후      | EAP `server.pem`이 없어 `-XC` 실패. `radiusd`로 `bootstrap` 실행 뒤 통과    |
| Rocky 10 서비스 파일    | `ReadOnlyDirectories` 없음. `ExecStartPre=/usr/sbin/radiusd -C`             |
| Rocky 10 PAM + TOTP     | `radiusd`는 `pam_unix` 실패. `shadow` 그룹 읽기 또는 root 실행이면 `Accept` |
| 거절 뒤의 두 번째 서버  | SoftEther VPN 4.44는 첫 서버의 `Reject` 뒤 다음 서버에 다시 물음            |

## 참고 자료

- 릴리스: [github.com/FreeRADIUS/freeradius-server/releases](https://github.com/FreeRADIUS/freeradius-server/releases) — ★★★☆☆
- 설정 원본: [github.com/FreeRADIUS/freeradius-server](https://github.com/FreeRADIUS/freeradius-server/tree/v3.2.x/raddb) — ★★★☆☆
- 보안 공지: [freeradius.org/security](https://www.freeradius.org/security/) — ★★★☆☆
- google-authenticator-libpam: [github.com/google/google-authenticator-libpam](https://github.com/google/google-authenticator-libpam) — ★★★☆☆

---

**작성일**: 2026-12-28

**마지막 업데이트**: 2026-12-28

© 2026 siasia86. Licensed under CC BY 4.0.
