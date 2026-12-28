# FreeRADIUS 개념

<!-- reference: _reference/freeradius_official_notes.md -->

FreeRADIUS는 RADIUS 프로토콜로 인증 요청을 받아 확인해 주는 오픈 소스 서버입니다. 이 문서는 RADIUS의 동작과 FreeRADIUS의 구조를 설명합니다. 설치는 [FreeRADIUS 설치](freeradius_install.md), 설정 조합은 [FreeRADIUS 가이드](freeradius_guide.md)를 봅니다.

## 목차

| 섹션                                                                                                             |
|------------------------------------------------------------------------------------------------------------------|
| [1. RADIUS가 하는 일](#1-radius가-하는-일) / [2. 역할과 흐름](#2-역할과-흐름) / [3. 패킷과 속성](#3-패킷과-속성) |
| [4. 인증 방식](#4-인증-방식) / [5. 구간 보호](#5-구간-보호) / [6. FreeRADIUS 구조](#6-freeradius-구조)           |
| [7. 버전](#7-버전) / [참고 자료](#참고-자료)                                                                     |

## 1. RADIUS가 하는 일

| 기능           | 뜻                 | 예                         |
|----------------|--------------------|----------------------------|
| Authentication | 누구인지 확인      | 아이디와 비밀번호, 인증서  |
| Authorization  | 무엇을 허용할지    | VLAN, 접속 시간, 거부 조건 |
| Accounting     | 언제 얼마나 썼는지 | 접속 시작·종료, 사용량     |

VPN 서버, 무선 AP, 스위치처럼 접속을 받는 장비가 각자 계정을 관리하지 않고 한 서버에 묻게 만드는 것이 목적입니다. 계정 추가·회수와 2단계 인증을 한곳에서 바꿀 수 있습니다.

[⬆ 목차로 돌아가기](#목차)

## 2. 역할과 흐름

```text
+-----------+        +-------------------+  Access-Request   +----------------+       +------------------+
| user      | -----> | NAS               | ----------------> | RADIUS server  | ----> | backend          |
| (client)  |        | (VPN, AP, switch) | <---------------- | (FreeRADIUS)   | <---- | files, PAM,      |
+-----------+        +-------------------+  Accept / Reject  +----------------+       | LDAP, SQL        |
                                                                                      +------------------+
```

| 용어          | 뜻                                                         |
|---------------|------------------------------------------------------------|
| NAS           | 사용자의 접속을 받는 장비. RADIUS에서는 이 장비가 "client" |
| RADIUS client | 서버에 등록한 NAS. 주소와 공유 비밀(shared secret)로 식별  |
| backend       | 비밀번호·계정이 실제로 있는 곳                             |

FreeRADIUS 설정의 `client`는 사용자 PC가 아니라 **NAS**입니다.

[⬆ 목차로 돌아가기](#목차)

## 3. 패킷과 속성

| 패킷                | 방향       | 뜻                              |
|---------------------|------------|---------------------------------|
| Access-Request      | NAS → 서버 | 인증 요청                       |
| Access-Accept       | 서버 → NAS | 허용. 권한 속성을 함께 보냄     |
| Access-Reject       | 서버 → NAS | 거부                            |
| Access-Challenge    | 서버 → NAS | 추가 입력 요구(NAS가 지원할 때) |
| Accounting-Request  | NAS → 서버 | 사용 기록                       |
| Accounting-Response | 서버 → NAS | 기록 수신 확인                  |

기본 포트는 인증 UDP 1812, accounting UDP 1813입니다. 패킷에는 `User-Name`, `User-Password`, `NAS-Identifier`, `Calling-Station-Id` 같은 **속성**이 담깁니다. 어떤 속성을 보내고 어떤 응답 속성을 따르는지는 NAS 제품마다 다릅니다.

[⬆ 목차로 돌아가기](#목차)

## 4. 인증 방식

| 방식      | NAS가 보내는 것              | 서버에 필요한 비밀번호 저장 형태 |
|-----------|------------------------------|----------------------------------|
| PAP       | 비밀번호(공유 비밀로 가림)   | 어떤 형태든 확인 가능            |
| CHAP      | challenge에 대한 응답        | 평문                             |
| MS-CHAPv2 | challenge에 대한 응답        | 평문 또는 NT hash                |
| EAP 계열  | EAP 대화(PEAP, TTLS, TLS 등) | 내부 방식에 따라 다름            |

PAM이나 OTP처럼 서버가 입력값 자체를 받아야 하는 backend는 PAP(또는 TTLS 안의 PAP)를 씁니다. 공식 호환표에는 PAM 항목이 없어, PAM에 PAP가 필요하다는 것은 PAM이 평문 비밀번호를 확인하는 구조에서 나온 판단입니다.

[⬆ 목차로 돌아가기](#목차)

## 5. 구간 보호

RADIUS/UDP는 패킷 전체를 암호화하지 않습니다. `User-Password`만 공유 비밀과 MD5로 가리고, 나머지 속성은 평문입니다.

| 위협                | 내용                                                            | 대응                                            |
|---------------------|-----------------------------------------------------------------|-------------------------------------------------|
| 도청·공유 비밀 추측 | 패킷을 모아 오프라인으로 시도                                   | 긴 무작위 공유 비밀, 관리망 안에서만 사용       |
| 응답 위조           | 2024년 공개된 BlastRADIUS처럼 `Access-Reject`를 `Accept`로 바꿈 | 양쪽에서 `Message-Authenticator` 요구           |
| 인터넷 통과         | UDP 그대로 노출                                                 | RADIUS/TLS(RadSec, 기본 TCP 2083) 또는 VPN 터널 |

`Message-Authenticator`는 패킷 전체를 공유 비밀로 서명한 속성입니다. FreeRADIUS만 갱신해서는 보호되지 않고, **NAS도 이 속성을 보내고 응답에서 검사**해야 합니다.

[⬆ 목차로 돌아가기](#목차)

## 6. FreeRADIUS 구조

| 위치(Ubuntu `/etc/freeradius/3.0/`, RHEL `/etc/raddb/`) | 내용                                  |
|---------------------------------------------------------|---------------------------------------|
| `radiusd.conf`                                          | 전체 설정, `security`, `log`          |
| `clients.conf`                                          | 접속을 허용하는 NAS                   |
| `mods-available/`, `mods-enabled/`                      | module(pap, pam, ldap, sql, eap 등)   |
| `sites-available/`, `sites-enabled/`                    | 가상 서버: 요청 처리 순서             |
| `mods-config/files/authorize`                           | `files` module의 사용자 파일(`users`) |

요청은 가상 서버의 구간을 순서대로 지납니다.

```text
  Access-Request
       |
       v
  authorize      -> find the user, pick Auth-Type
       |
       v
  authenticate   -> check the password with the chosen module
       |
       v
  post-auth      -> reply attributes, logging
       |
       v
  Access-Accept / Access-Reject
```

`Auth-Type`은 어느 module로 비밀번호를 확인할지 정하는 내부 값입니다. 보통은 module이 스스로 정하게 두고, PAM처럼 자동으로 정해지지 않는 경우에만 지정합니다.

[⬆ 목차로 돌아가기](#목차)

## 7. 버전

| 배포            | FreeRADIUS 판 | 확인일     |
|-----------------|---------------|------------|
| 공식 최신 3.2.x | 3.2.11        | 2026-12-28 |
| Ubuntu 24.04    | 3.2.5         | 2026-12-28 |
| Rocky Linux 10  | 3.2.8         | 2026-12-28 |
| Rocky Linux 9   | 3.0.27        | 2026-12-28 |

프로젝트는 3.2.11보다 낮은 3.2 판을 더 이상 권장하지 않으며 2026-11-25에 3.2.11 미만의 문제들을 공지했습니다. 배포판 패키지는 판 번호를 유지한 채 수정을 되가져올 수 있으므로, 쓰는 배포판의 보안 공지와 패키지 changelog를 확인합니다.

[⬆ 목차로 돌아가기](#목차)

## 참고 자료

- [FreeRADIUS 공식 참조 노트](../../_reference/freeradius_official_notes.md)
- [FreeRADIUS 설치](freeradius_install.md) / [FreeRADIUS 가이드](freeradius_guide.md)
- FreeRADIUS 문서: [freeradius.org/documentation](https://www.freeradius.org/documentation/) — ★★★☆☆
- 보안 공지: [freeradius.org/security](https://www.freeradius.org/security/) — ★★★☆☆
- 인증 방식 호환표: [deployingradius.com](http://deployingradius.com/documents/protocols/compatibility.html) — ★★☆☆☆
- RADIUS: [RFC 2865](https://www.rfc-editor.org/rfc/rfc2865), accounting: [RFC 2866](https://www.rfc-editor.org/rfc/rfc2866) — ★★★★☆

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
