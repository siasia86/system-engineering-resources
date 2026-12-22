# SSH 보안

## 목차

| 섹션                                                                                                         |
|--------------------------------------------------------------------------------------------------------------|
| [1. sshd_config 강화](#1-sshd_config-강화) / [2. 키 기반 인증](#2-키-기반-인증) / [3. fail2ban](#3-fail2ban) |
| [4. 다중 인증 (MFA)](#4-다중-인증-mfa) / [5. SSH 점검 체크리스트](#5-ssh-점검-체크리스트)                    |

---

## 1. sshd_config 강화

`/etc/ssh/sshd_config` 주요 설정.

```bash
# 포트 변경 (기본 22 → 비표준 포트)
Port 2222

# 루트 로그인 금지
PermitRootLogin no

# 패스워드 인증 비활성화 (키 기반만 허용)
PasswordAuthentication no
# OpenSSH 8.7+ 키 이름. 구버전은 ChallengeResponseAuthentication no
KbdInteractiveAuthentication no
UsePAM yes

# 빈 패스워드 금지
PermitEmptyPasswords no

# X11 포워딩 비활성화
X11Forwarding no

# 허용 사용자/그룹 제한
AllowUsers deploy Secureuser123
# AllowGroups sshusers

# 응답 없는 클라이언트 연결 끊기 (300초 간격 × 2회 무응답 = 약 10분)
# 응답하는 클라이언트의 유휴 세션은 끊지 않음
ClientAliveInterval 300
ClientAliveCountMax 2

# 최대 인증 시도 횟수
MaxAuthTries 3

# 로그인 유예 시간
LoginGraceTime 30

# 강력한 암호화 알고리즘만 허용
# chacha20-poly1305는 Terrapin(CVE-2023-48795) 대상이므로 서버와 클라이언트 모두
# strict kex를 지원하는 판(OpenSSH 9.6+ 또는 배포판 보안 패치)이어야 함
Ciphers chacha20-poly1305@openssh.com,aes256-gcm@openssh.com
MACs hmac-sha2-512-etm@openssh.com,hmac-sha2-256-etm@openssh.com
# 양자 내성 키 교환: OpenSSH 9.0+ sntrup761x25519-sha512@openssh.com, 9.9+ mlkem768x25519-sha256(10.0부터 기본)
# 10.1부터 클라이언트는 양자 내성이 아닌 키 교환에 경고함
# KexAlgorithms를 지정하면 기본값(양자 내성 키 교환 포함)을 덮어쓰므로 기본값 유지를 권장
# 꼭 제한할 때만 아래 줄의 주석을 해제하고, 지원하는 양자 내성 알고리즘을 목록 앞에 추가
# KexAlgorithms curve25519-sha256,diffie-hellman-group16-sha512
```

🟡 reload 전에 접속이 끊기지 않는지 확인합니다. 2절의 공개 키 등록과 키 로그인 시험을 먼저 하고, 새 포트를 방화벽(SELinux 사용 시 `semanage port -a -t ssh_port_t -p tcp 2222` 포함)에서 허용하며, `AllowUsers`에 자신의 계정이 있는지 봅니다. 기존 세션을 닫지 않은 채 새 세션으로 로그인을 시험합니다.

```bash
# 설정 검증 및 재시작
sudo sshd -t
sudo systemctl reload sshd
# Ubuntu 24.04: 유닛 이름이 ssh.service(sshd.service 없음) → sudo systemctl reload ssh
# Ubuntu 24.04 소켓 활성화: Port·ListenAddress 변경 시 sudo systemctl daemon-reload 후 sudo systemctl restart ssh.socket
```

sshd_config는 대부분의 키워드에서 **처음 읽은 값**을 씁니다(sshd_config(5)). Ubuntu 기본 파일은 맨 위에 `Include /etc/ssh/sshd_config.d/*.conf`가 있으므로, 이 디렉터리의 파일(예: 클라우드 이미지에서 cloud-init이 만드는 `50-cloud-init.conf`의 `PasswordAuthentication`)이 본 파일의 같은 키워드보다 우선합니다. 강화 설정은 `/etc/ssh/sshd_config.d/` 안에 번호가 앞서는 파일로 두거나 기존 파일을 함께 고치고, 실제 적용 값은 `sudo sshd -T`로 확인합니다.

```bash
# 실제 적용 값 확인 (Include와 기본값까지 반영)
sudo sshd -T | grep -Ei '^(permitrootlogin|passwordauthentication|kbdinteractiveauthentication|ciphers|macs|kexalgorithms) '

# Match 블록까지 반영한 값 확인: -C로 접속 조건을 주지 않으면 Match 블록은 평가되지 않음(sshd(8))
sudo sshd -T -C user=alice,host=client.example.com,addr=192.0.2.10 | grep -i '^passwordauthentication '
```

[⬆ 목차로 돌아가기](#목차)

---

## 2. 키 기반 인증

```bash
# 클라이언트: 키 쌍 생성 (Ed25519 권장)
ssh-keygen -t ed25519 -C "user@example.com" -f ~/.ssh/id_ed25519

# 공개키를 서버에 복사
ssh-copy-id -i ~/.ssh/id_ed25519.pub Secureuser123@192.0.2.1

# 수동 등록 (ssh-copy-id 불가 시)
cat ~/.ssh/id_ed25519.pub | ssh Secureuser123@192.0.2.1 \
    "mkdir -p ~/.ssh && chmod 700 ~/.ssh && \
     cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

```bash
# 서버: authorized_keys 권한 확인
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys

# 특정 키에 명령어 제한 (authorized_keys 옵션)
command="/usr/local/bin/backup.sh",no-pty,no-x11-forwarding ssh-ed25519 AAAA...
```

### ~/.ssh/config (클라이언트)

```ssh-config
Host prod-bastion
    HostName 192.0.2.1
    User Secureuser123
    Port 2222
    IdentityFile ~/.ssh/id_ed25519
    ServerAliveInterval 60
```

[⬆ 목차로 돌아가기](#목차)

---

## 3. fail2ban

SSH brute-force 공격 자동 차단.

```bash
# 설치
sudo apt install fail2ban

# /etc/fail2ban/jail.local
[DEFAULT]
bantime  = 3600     ; 차단 시간 (초)
findtime = 600      ; 탐지 시간 윈도우
maxretry = 3        ; 최대 실패 횟수
banaction = nftables-multiport

[sshd]
enabled = true
port    = 2222
logpath = %(sshd_log)s
backend = %(sshd_backend)s
```

```bash
# 시작 및 상태 확인
sudo systemctl enable --now fail2ban
sudo fail2ban-client status sshd

# 수동 차단/해제
sudo fail2ban-client set sshd banip 192.0.2.1
sudo fail2ban-client set sshd unbanip 192.0.2.1

# 차단 목록 확인
sudo fail2ban-client status sshd | grep "Banned IP"
```

[⬆ 목차로 돌아가기](#목차)

---

## 4. 다중 인증 (MFA)

TOTP 기반 2FA (Google Authenticator).

```bash
# 설치
sudo apt install libpam-google-authenticator

# 사용자별 설정
google-authenticator
# → QR 코드 스캔 후 앱에 등록

# PAM 설정 (/etc/pam.d/sshd 상단에 추가)
auth required pam_google_authenticator.so

# sshd_config 수정: 기존 KbdInteractiveAuthentication no 줄(1절 설정·배포판 기본값)을 yes로 바꿈
# (아래에 덧붙이면 먼저 읽은 no가 적용돼 sshd -t가 실패함)
# OpenSSH 8.7+ 키 이름. 구버전은 ChallengeResponseAuthentication yes
KbdInteractiveAuthentication yes
AuthenticationMethods publickey,keyboard-interactive
```

sshd_config는 `#`로 시작하는 줄만 주석으로 처리하므로(sshd_config(5)), 설명 주석은 값 뒤가 아니라 윗줄에 둡니다.

🟡 Ubuntu 기본 `/etc/pam.d/sshd`는 `@include common-auth`(pam_unix)를 포함합니다. 위처럼 `pam_google_authenticator.so`만 상단에 추가하면 keyboard-interactive 단계에서 TOTP 코드와 함께 unix 패스워드도 요구됩니다. 공개 키+TOTP만 쓰려면 `/etc/pam.d/sshd`의 `@include common-auth` 줄을 주석 처리하고, 콘솔 등 다른 접속 경로를 남겨 둔 상태에서 새 세션으로 로그인을 시험합니다. `google-authenticator`를 실행하지 않은 사용자(자동화 계정 등)는 로그인이 실패하므로, 그런 계정은 `Match User <계정>` 블록에서 `AuthenticationMethods publickey`로 제외합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 5. SSH 점검 체크리스트

| 항목                   | 확인 명령어                                          |
|------------------------|------------------------------------------------------|
| 루트 로그인 비활성화   | `sudo sshd -T \| grep -i '^permitrootlogin '`        |
| 패스워드 인증 비활성화 | `sudo sshd -T \| grep -i '^passwordauthentication '` |
| 포트 변경 여부         | `ss -tlnp \| grep sshd`                              |
| authorized_keys 권한   | `stat ~/.ssh/authorized_keys`                        |
| fail2ban 동작 여부     | `sudo fail2ban-client status sshd`                   |
| 최근 로그인 실패 기록  | `sudo journalctl -u sshd \| grep Failed \| tail -20` |

> Ubuntu 24.04는 `ssh.socket`이 `ssh.service`를 시작하는 소켓 활성화를 쓰며, `sshd.service` 별칭은 `ssh.service`를 enable한 경우에만 생깁니다. 이때 로그는 `sudo journalctl -u ssh`, 수신 포트는 `systemctl status ssh.socket`으로 확인합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- OpenSSH Manual: [man.openbsd.org/sshd_config](https://man.openbsd.org/sshd_config) — ★★★☆☆
- fail2ban 공식 저장소·wiki: [github.com/fail2ban/fail2ban](https://github.com/fail2ban/fail2ban/wiki) — ★★★☆☆
- fail2ban jail.conf 주석 규칙(줄 끝 주석은 `;`): [github.com/fail2ban/fail2ban](https://github.com/fail2ban/fail2ban/blob/master/config/jail.conf) — ★★★☆☆
- Mozilla SSH Guidelines: [infosec.mozilla.org](https://infosec.mozilla.org/guidelines/openssh) — ★★★☆☆
- OpenSSH 8.7 릴리스 노트 (ChallengeResponseAuthentication deprecated): [openssh.org/txt/release-8.7](https://www.openssh.org/txt/release-8.7) — ★★★☆☆
- libpam-google-authenticator: [github.com/google/google-authenticator-libpam](https://github.com/google/google-authenticator-libpam) — ★★★☆☆
- OpenSSH 양자 내성 키 교환(9.0 sntrup761x25519, 9.9 mlkem768x25519, 10.0 기본, 10.1 경고): [openssh.org/pq.html](https://www.openssh.org/pq.html) — ★★★☆☆
- Ubuntu Server OpenSSH(`ssh.service` 유닛): [ubuntu.com/server/docs](https://ubuntu.com/server/docs/how-to/security/openssh-server/) — ★★★☆☆
- Ubuntu 소켓 활성화 Port 변경 후 daemon-reload(LP #2069041): [bugs.launchpad.net](https://bugs.launchpad.net/ubuntu/+source/openssh/+bug/2069041) — ★★★☆☆

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-05-03

**마지막 업데이트**: 2026-12-22

© 2026 siasia86. Licensed under CC BY 4.0.
