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

| 섹션                                                                            |
|---------------------------------------------------------------------------------|
| [1. 판과 패키지](#1-판과-패키지) / [2. 설정 기본값](#2-설정-기본값)             |
| [3. 서비스 파일과 계정](#3-서비스-파일과-계정) / [4. PAM과 TOTP](#4-pam과-totp) |
| [5. 확인하지 못한 것](#5-확인하지-못한-것) / [참고 자료](#참고-자료)            |

## 1. 판과 패키지

| 항목           | 값                                                    | 확인일     |
|----------------|-------------------------------------------------------|------------|
| 최신 3.2.x     | 3.2.11 (`release_3_2_11`, 2026-11-26)                 | 2026-12-28 |
| Ubuntu 24.04   | 3.2.5+dfsg-3~ubuntu24.04.1                            | 2026-12-28 |
| Rocky Linux 10 | 3.2.8-2.el10                                          | 2026-12-28 |
| Rocky Linux 9  | 3.0.27-3.el9                                          | 2026-12-28 |
| 보안 공지      | 2026-11-25, 3.0.29·3.2.11 미만의 overflow·memory leak | 2026-12-28 |

## 2. 설정 기본값

v3.2.x branch 원본 기준입니다. 배포판 패키지의 값과 다를 수 있습니다.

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

출처: `debian/freeradius.service`, `debian/freeradius-common.postinst`, `redhat/radiusd.service`.

## 4. PAM과 TOTP

| 항목                 | 내용                                                                              |
|----------------------|-----------------------------------------------------------------------------------|
| `mods-available/pam` | `pam_auth = radiusd`. 메모리 누수를 이유로 PAM 인증을 권하지 않는다는 주석        |
| 기본 사이트          | `authenticate`의 `pam`은 주석 처리                                                |
| PAM 옵션             | `forward_pass` + `use_first_pass`. `pam_unix`와 함께 쓸 때 앞 module은 `required` |
| `rlm_totp`           | 3.2.x에 `mods-available/totp`가 있음. 설정 파일에서 재사용 방지 항목은 확인 못 함 |
| 호환표               | PAP는 모든 저장 형태, CHAP은 평문, MS-CHAP은 평문·NT hash. PAM 항목 없음          |

## 5. 확인하지 못한 것

- 설치·실행 시험 전체(Ubuntu·Rocky).
- Ubuntu 3.2.5 패키지의 `security` 절 기본값.
- RHEL 계열의 PAM OTP 구성과 SELinux 동작.

## 참고 자료

- 릴리스: [github.com/FreeRADIUS/freeradius-server/releases](https://github.com/FreeRADIUS/freeradius-server/releases) — ★★★☆☆
- 설정 원본: [github.com/FreeRADIUS/freeradius-server](https://github.com/FreeRADIUS/freeradius-server/tree/v3.2.x/raddb) — ★★★☆☆
- 보안 공지: [freeradius.org/security](https://www.freeradius.org/security/) — ★★★☆☆
- google-authenticator-libpam: [github.com/google/google-authenticator-libpam](https://github.com/google/google-authenticator-libpam) — ★★★☆☆

---

**작성일**: 2026-12-28

**마지막 업데이트**: 2026-12-28

© 2026 siasia86. Licensed under CC BY 4.0.
