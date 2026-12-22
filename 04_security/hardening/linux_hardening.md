# Linux 서버 보안 강화

## 목차

| 섹션                                                                                                                                                 |
|------------------------------------------------------------------------------------------------------------------------------------------------------|
| [1. sysctl 보안 파라미터](#1-sysctl-보안-파라미터) / [2. 불필요 서비스 제거](#2-불필요-서비스-제거) / [3. 파일 권한 및 umask](#3-파일-권한-및-umask) |
| [4. auditd 감사 로그](#4-auditd-감사-로그) / [5. PAM 및 계정 정책](#5-pam-및-계정-정책) / [6. SELinux / AppArmor](#6-selinux--apparmor)              |

---

## 1. sysctl 보안 파라미터

네트워크 및 커널 보안 파라미터. `/etc/sysctl.d/99-security.conf` 에 적용.

```bash
# 네트워크 보안
# SYN Flood 방어
net.ipv4.tcp_syncookies = 1
# IP Spoofing 방어 (1=strict, 비대칭 라우팅 환경은 2=loose)
# all과 인터페이스 값 중 큰 값이 적용되므로 인터페이스 값이 2면 loose로 동작
net.ipv4.conf.all.rp_filter = 1
net.ipv4.conf.default.rp_filter = 1
# ICMP redirect 거부: 포워딩하지 않는 호스트는 all 또는 인터페이스 값 중 하나만 1이어도
# 적용되므로 default(새 인터페이스)도 함께 0으로 설정
net.ipv4.conf.all.accept_redirects = 0
net.ipv4.conf.default.accept_redirects = 0
net.ipv4.conf.all.send_redirects = 0
net.ipv4.conf.default.send_redirects = 0
net.ipv4.conf.all.accept_source_route = 0
net.ipv4.icmp_echo_ignore_broadcasts = 1

# IPv6 비활성화 (사용하지 않는 경우)
net.ipv6.conf.all.disable_ipv6 = 1

# 커널 보안
# ASLR 활성화
kernel.randomize_va_space = 2
# 일반 사용자 dmesg 제한
kernel.dmesg_restrict = 1
# 커널 포인터 노출 제한
kernel.kptr_restrict = 2
# SUID 프로세스 core dump 비활성화
fs.suid_dumpable = 0
```

sysctl.d·sysctl.conf는 첫 비공백 문자가 `#`·`;`인 줄만 주석으로 처리하므로, 설명 주석은 값 뒤가 아니라 윗줄에 둡니다.

`default` 값은 설정 이후에 생기는 인터페이스에만 적용됩니다. 이미 올라와 있는 인터페이스는 `sysctl -a 2>/dev/null | grep -E '\.(accept|send)_redirects'`로 인터페이스별 값을 확인하고, 1로 남아 있으면 `net.ipv4.conf.<인터페이스>.accept_redirects = 0`처럼 따로 지정합니다. `rp_filter`도 `sysctl -a 2>/dev/null | grep '\.rp_filter'`로 확인해, strict가 필요한 인터페이스 값이 2이면 `net.ipv4.conf.<인터페이스>.rp_filter = 1`을 함께 지정합니다.

```bash
# 즉시 적용 (/etc/sysctl.d/ 하위 파일은 --system으로 적용)
sudo sysctl --system

# 확인
sudo sysctl net.ipv4.tcp_syncookies
```

[⬆ 목차로 돌아가기](#목차)

---

## 2. 불필요 서비스 제거

```bash
# 실행 중인 서비스 목록
systemctl list-units --type=service --state=running

# 불필요 서비스 비활성화 예시
# socket·path 유닛이 있는 서비스는 함께 꺼야 다시 기동되지 않음 (NFSv3를 쓰면 rpcbind는 유지)
sudo systemctl disable --now avahi-daemon.socket avahi-daemon.service
sudo systemctl disable --now cups.socket cups.path cups.service
sudo systemctl disable --now bluetooth
sudo systemctl disable --now rpcbind.socket rpcbind.service

# 설치된 불필요 패키지 제거 (Ubuntu)
sudo apt purge telnet rsh-client rsh-redone-client nis talk
```

[⬆ 목차로 돌아가기](#목차)

---

## 3. 파일 권한 및 umask

```bash
# umask 설정 (기본값 022 → 027 권장)
# /etc/profile 또는 /etc/bash.bashrc 에 추가
umask 027

# 중요 파일 권한 확인
stat /etc/passwd    # 644
stat /etc/shadow    # 640 또는 000
stat /etc/sudoers   # 440

# SUID/SGID 파일 목록 확인
find / \( -perm -4000 -o -perm -2000 \) -not -path "/proc/*" 2>/dev/null

# world-writable 파일 확인
find / -perm -002 -not -type l -not -path "/proc/*" -not -path "/sys/*" 2>/dev/null
```

[⬆ 목차로 돌아가기](#목차)

---

## 4. auditd 감사 로그

규칙 파일 구성·성능·조회의 자세한 내용은 [auditd 감사 규칙과 로그 조회 가이드](./auditd_rules_and_search_guide.md)를 봅니다.

```bash
# 설치
sudo apt install auditd audispd-plugins   # Ubuntu
sudo yum install audit                    # RHEL/CentOS

# 주요 감사 규칙 (/etc/audit/rules.d/audit.rules). 시스템 호출 줄은 64비트 예이며 32비트는 b32 규칙을 쌍으로 추가
-w /etc/passwd -p wa -k identity
-w /etc/shadow -p wa -k identity
-w /etc/sudoers -p wa -k sudoers
-w /var/log/auth.log -p wa -k auth_log
-a always,exit -F arch=b64 -S execve -k exec_commands
-a always,exit -F arch=b64 -S open,openat -F exit=-EACCES -k access_denied
```

```bash
# 적용 및 확인
sudo augenrules --load
sudo auditctl -l

# 로그 조회
sudo ausearch -k identity -ts today
sudo aureport --summary
```

[⬆ 목차로 돌아가기](#목차)

---

## 5. PAM 및 계정 정책

```bash
# 패스워드 정책 (/etc/security/pwquality.conf)
minlen = 12
minclass = 3        # 대/소문자, 숫자, 특수문자 중 3종류
maxrepeat = 3
# credit = -1은 해당 종류를 최소 1자 요구 (아래 4줄을 함께 쓰면 4종류 모두 필요)
dcredit = -1
ucredit = -1
lcredit = -1
ocredit = -1

# 계정 잠금 정책 (/etc/pam.d/common-auth, preauth는 pam_unix.so 앞, authfail·authsucc는 뒤)
auth required pam_faillock.so preauth silent deny=5 unlock_time=900
auth [success=1 default=ignore] pam_unix.so
auth [default=die] pam_faillock.so authfail deny=5 unlock_time=900
auth sufficient pam_faillock.so authsucc deny=5 unlock_time=900
# /etc/pam.d/common-account
account required pam_faillock.so

# 잠긴 계정 확인 및 해제
sudo faillock --user Secureuser123
sudo faillock --user Secureuser123 --reset
```

> 🟡 PAM 설정을 잘못 고치면 SSH·콘솔 로그인과 sudo가 막힐 수 있습니다. root 셸 하나를 열어 둔 채 새 세션으로 로그인을 시험합니다.
>
> Debian/Ubuntu의 `/etc/pam.d/common-*`는 `pam-auth-update`가 관리합니다. 관리 구간에 모듈을 직접 추가하면 이후 `pam-auth-update`가 그 파일을 로컬 수정으로 보고 갱신하지 않으며, `--force`로 실행하면 수정본을 `.pam-old`로 저장하고 덮어씁니다.
>
> RHEL 계열에는 `common-*`가 없고 PAM 파일을 `authselect`가 관리하므로, 위 `common-*` 줄 대신 `sudo authselect enable-feature with-faillock`로 켜고 `deny`·`unlock_time`은 `/etc/security/faillock.conf`에 적습니다.

```bash
# 신규 계정 기본값: 비밀번호 만료 후 90일이 지나면 계정 비활성화 (기존 계정은 chage -I)
sudo useradd -D -f 90

# 잠긴(L)·비밀번호 없는(NP) 계정 확인 (Debian·Ubuntu의 passwd 기준)
sudo passwd -S -a | awk '$2 != "P"'
```

[⬆ 목차로 돌아가기](#목차)

---

## 6. SELinux / AppArmor

### SELinux (RHEL/CentOS)

```bash
# 상태 확인
getenforce          # Enforcing / Permissive / Disabled
sestatus

# 모드 변경 (즉시)
sudo setenforce 1   # Enforcing
sudo setenforce 0   # Permissive (디버깅용)

# 영구 설정 (/etc/selinux/config)
SELINUX=enforcing

# 거부 로그 확인
sudo ausearch -m avc -ts today
sudo sealert -a /var/log/audit/audit.log
```

### AppArmor (Ubuntu/Debian)

```bash
# 상태 확인
sudo aa-status

# 프로파일 모드 변경
sudo aa-enforce /etc/apparmor.d/usr.sbin.nginx    # enforce
sudo aa-complain /etc/apparmor.d/usr.sbin.nginx   # complain (로그만)

# 거부 로그 확인
sudo journalctl -k | grep apparmor | grep DENIED
```

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- CIS Benchmarks: [cisecurity.org/cis-benchmarks](https://www.cisecurity.org/cis-benchmarks) — ★★★☆☆
- Linux Audit Documentation: [linux-audit.com/linux-audit-framework](https://linux-audit.com/linux-audit-framework/) — ★★☆☆☆
- NSA RHEL Hardening Guide: [media.defense.gov](https://media.defense.gov/) — ★★★☆☆
- Linux kernel sysctl 파라미터 레퍼런스: [kernel.org/doc/html/latest/admin-guide/sysctl](https://www.kernel.org/doc/html/latest/admin-guide/sysctl/) — ★★★☆☆
- Linux-PAM System Administrator's Guide 원본: [github.com/linux-pam/linux-pam](https://github.com/linux-pam/linux-pam/tree/master/doc/sag) — ★★★☆☆
- pam_faillock(8): [man7.org/linux/man-pages/man8/pam_faillock.8.html](https://man7.org/linux/man-pages/man8/pam_faillock.8.html) — ★★★☆☆
- pam-auth-update(8)(Ubuntu 24.04): [manpages.ubuntu.com](https://manpages.ubuntu.com/manpages/noble/man8/pam-auth-update.8.html) — ★★★☆☆
- sysctl.d(5): [man7.org/linux/man-pages/man5/sysctl.d.5.html](https://man7.org/linux/man-pages/man5/sysctl.d.5.html) — ★★★☆☆ (확인일 2026-11-16)
- useradd(8)·passwd(1): [useradd.8](https://man7.org/linux/man-pages/man8/useradd.8.html), [passwd.1](https://man7.org/linux/man-pages/man1/passwd.1.html) — ★★★☆☆
- open(2) glibc의 openat 사용: [man7.org/linux/man-pages/man2/open.2.html](https://man7.org/linux/man-pages/man2/open.2.html) — ★★★☆☆
- Red Hat SELinux Guide: [access.redhat.com/documentation/selinux](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/9/html/using_selinux/) — ★★★☆☆
- Ubuntu AppArmor Documentation: [ubuntu.com/server/docs/apparmor](https://ubuntu.com/server/docs/apparmor) — ★★★☆☆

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
