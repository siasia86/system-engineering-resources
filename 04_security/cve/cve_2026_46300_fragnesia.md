# CVE-2026-46300 — Linux Kernel XFRM ESP-in-TCP (Fragnesia)

## 목차

| 섹션                                                                                           |
|------------------------------------------------------------------------------------------------|
| [1. 개요](#1-개요) / [2. 취약점 상세](#2-취약점-상세) / [3. 영향 범위 확인](#3-영향-범위-확인) |
| [4. 대처 방안](#4-대처-방안) / [5. 사후 검증](#5-사후-검증)                                    |

---

## 1. 개요

| 항목      | 내용                                               |
|-----------|----------------------------------------------------|
| CVE       | CVE-2026-46300                                     |
| 별칭      | **Fragnesia**                                      |
| CVSS      | 7.8 (HIGH, NVD·kernel.org CNA)                     |
| 공격 벡터 | LOCAL / LOW privilege / NO race condition          |
| 컴포넌트  | `skb_try_coalesce()` — ESP-in-TCP(`espintcp`) 경로 |
| 발견자    | William Bowling, V12 team                          |
| 발표일    | 2026-05-13                                         |
| NVD 등재  | ✅ 2026-05-23                                      |
| CISA KEV  | ✅ 2026-10-28 등재 (조치 기한 2026-10-31)          |
| PoC       | ✅ 공개됨 (단일 명령어로 root 획득)                |
| 영향      | 비권한 로컬 사용자 → root 권한 상승                |

> Dirty Frag(CVE-2026-43284/43500)와 **별개 버그**입니다. 동일한 XFRM/ESP 클래스이며 임시 완화 방법은 동일합니다.

> 🟡 **Dirty Frag 완화(`dirtyfrag.conf`)를 이미 적용한 경우 추가 조치 불필요.** 동일한 `esp4`/`esp6`/`rxrpc` blacklist가 Fragnesia도 차단합니다.

> 동일 계열 취약점: [CVE-2026-31431](./cve_2026_31431_copy_fail.md) (CISA KEV) / [CVE-2026-43284](./cve_2026_43284_dirty_frag.md) (xfrm/ESP) / [CVE-2026-43500](./cve_2026_43500_dirty_frag.md) (rxrpc) / [CVE-2026-43503](./cve_2026_43503_dirty_clone.md) (DirtyClone)

[⬆ 목차로 돌아가기](#목차)

---

## 2. 취약점 상세

> 출처: [CVE.org CVE-2026-46300](https://www.cve.org/CVERecord?id=CVE-2026-46300) / [NVD CVE-2026-46300](https://nvd.nist.gov/vuln/detail/CVE-2026-46300) / [커널 패치 커밋](https://git.kernel.org/stable/c/f84eca5817390257cef78013d0112481c503b4a3) / [CloudLinux Blog](https://blog.cloudlinux.com/fragnesia-mitigation-and-kernel-update)

TCP 소켓이 `espintcp` ULP 모드로 전환되기 전에 `splice(2)` / `sendfile(2)`로 파일 페이지가 수신 큐에 이미 적재된 경우, 커널이 해당 파일 페이지를 ESP 암호문으로 간주하여 **in-place 복호화**를 수행합니다.

AES-GCM 키스트림이 캐시된 파일 페이지에 XOR되며, IV nonce를 제어하면 **임의 파일의 page cache에 1바이트씩 결정론적 쓰기 프리미티브**를 획득합니다.

```
splice(2)/sendfile(2) → TCP recv queue (file pages queued)
                               ↓
          TCP socket → switch to espintcp ULP
                               ↓
          kernel treats file pages as ESP ciphertext
                               ↓
          AES-GCM in-place decrypt (IV nonce controlled)
                               ↓
          page cache 1-byte arbitrary write primitive
                               ↓
          overwrite /usr/bin/su page cache → root
```

**공개 PoC 동작:**
- 192바이트 position-independent ELF stub을 `/usr/bin/su` page cache에 기록
- 다음 `su` 호출 시 root로 실행
- Race condition 불필요 — 단일 명령어로 root 획득

**Dirty Frag 버그 클래스 전체 구조:**

```
Bug class: skb/page shared frag in-place decrypt → page cache write primitive

CVE-2026-31431   algif_aead (Copy Fail)      — Xint Code        (2026-04-22)
CVE-2026-43284   xfrm/ESP (esp4, esp6)       — @v4bel           (2026-05-07)
CVE-2026-43500   rxrpc                       — @v4bel           (2026-05-07)
CVE-2026-46300   XFRM ESP-in-TCP (Fragnesia) — William Bowling  (2026-05-13)
CVE-2026-43503   skbuff clone (DirtyClone)   — JFrog + @v4bel   (2026-05-23)
```

**주요 특징:**
- Race condition 불필요 — 결정론적 익스플로잇
- 디스크 파일 무변경 → 캐시에서 밀려나거나 재부팅한 뒤에는 AIDE/Tripwire 등 파일 무결성 도구로 찾을 수 없음(변조된 page가 캐시에 있는 동안에는 `read()`가 page cache를 읽으므로 해시 불일치로 탐지 가능, [Copy Fail FAQ](https://copy.fail/) 기준 동일 원리)
- 재부팅 시 page cache 초기화 → 익스플로잇 흔적 소멸
- AppArmor 비권한 user namespace 제한은 **부분적** 완화만 제공

[⬆ 목차로 돌아가기](#목차)

---

## 3. 영향 범위 확인

### 영향 배포판

| 배포판 / 버전        | 영향 여부    | 패치 버전                             |
|----------------------|--------------|---------------------------------------|
| AlmaLinux 9          | ✅ 영향 있음 | `kernel-5.14.0-611.54.5.el9_7` 이상   |
| AlmaLinux 10         | ✅ 영향 있음 | `kernel-6.12.0-124.56.3.el10_1` 이상  |
| Ubuntu Noble (24.04) | ✅ 영향 있음 | `linux 6.8.0-124.124` 이상            |
| Debian 12            | ✅ 영향 있음 | `linux 6.1.174-1` 이상 (DSA-6306-1)   |
| RHEL 8               | ✅ 영향 있음 | `kernel-4.18.0-553.125.1.el8_10` 이상 |
| RHEL 9               | ✅ 영향 있음 | `kernel-5.14.0-687.10.1.el9_8` 이상   |
| RHEL 10              | ✅ 영향 있음 | `kernel-6.12.0-211.16.1.el10_2` 이상  |
| Amazon Linux         | ✅ 영향 있음 | ALAS2-2026-3307·ALAS2023-2026-1710 등 |

> upstream 수정 버전(kernel.org CVE 기록): 5.10.257 / 5.15.208 / 6.1.174 / 6.6.141 / 6.12.91 / 6.18.33 / 7.0.10 / v7.1-rc5. 도입 커밋은 `cef401de7be8`(3.9)이고 mainline 수정 커밋은 `f84eca581739`입니다.

### 탐지 명령어

```bash
uname -r

# 모듈 상태 및 blacklist 확인
lsmod | grep -E "^esp4|^esp6|^rxrpc"
cat /etc/modprobe.d/dirtyfrag.conf 2>/dev/null || echo "blacklist 없음"

# XFRM netlink 소켓 생성 시험 — 참고용(소켓 생성 가능 여부만 확인)
# 소켓 생성은 비권한 사용자도 보통 성공하며, XFRM 요청 처리에는 CAP_NET_ADMIN이 필요합니다.
# xfrm_user 모듈이 로드되지 않은 시스템에서는 이 시험이 모듈을 자동 로드할 수 있습니다.
python3 -c "
import socket
s=socket.socket(socket.AF_NETLINK,socket.SOCK_RAW,socket.NETLINK_XFRM)
print('XFRM: 소켓 생성 가능 (참고용)')
s.close()
" 2>/dev/null || echo "XFRM: 소켓 생성 실패 (참고용)"

# 실제 판단은 커널 판·패치 여부(uname -r, 위 영향 배포판 표)와 비권한 user namespace 설정으로 합니다.
sysctl kernel.unprivileged_userns_clone 2>/dev/null               # 1 = 비권한 userns 허용 (일부 배포판 커널)
sysctl kernel.apparmor_restrict_unprivileged_userns 2>/dev/null   # 1 = AppArmor가 비권한 userns 제한 (Ubuntu)
sysctl user.max_user_namespaces                                   # 0 = userns 생성 불가
```

[⬆ 목차로 돌아가기](#목차)

---

## 4. 대처 방안

### 즉시 패치 (근본 대응)

```bash
# Ubuntu / Debian
sudo apt update && sudo apt dist-upgrade -y && sudo reboot

# RHEL / CentOS / Amazon Linux 2
sudo yum update kernel -y && sudo reboot

# Amazon Linux 2023: 저장소가 릴리스 버전에 고정되므로 --releasever=latest를 붙임
# 커널 6.12·6.18을 쓰면 패키지 이름이 kernel6.12·kernel6.18
sudo dnf update kernel --releasever=latest -y && sudo reboot
```

### 임시 완화 (패치 적용 전)

> 출처: CloudLinux Blog — [Fragnesia Mitigation and Kernel Update](https://blog.cloudlinux.com/fragnesia-mitigation-and-kernel-update) (2026-05-13)

**Dirty Frag 완화를 이미 적용한 경우 추가 조치 불필요.** `dirtyfrag.conf`가 존재하면 Fragnesia도 차단됩니다.

```bash
# 적용 여부 확인
cat /etc/modprobe.d/dirtyfrag.conf 2>/dev/null || echo "미적용 — 아래 명령어 실행 필요"
```

**미적용 시 — Step 1. IPsec VPN 사용 여부 확인**

```bash
ip xfrm state list
ip xfrm policy list
```

| 모듈            | 사용 중인 경우         | 언로드 시 영향           |
|-----------------|------------------------|--------------------------|
| `esp4` / `esp6` | IPsec VPN 터널 활성    | 기존 VPN 세션 즉시 끊김  |
| `rxrpc`         | AFS 클라이언트 사용 중 | AFS 파일시스템 접근 불가 |

🟡 IPsec / strongSwan / Libreswan 터널을 종단하는 호스트에는 이 완화를 적용하지 않습니다.

**미적용 시 — Step 2. blacklist 등록 + 언로드 (원문)**

```bash
# ---- 원문 권장 ---- #
sudo sh -c "printf 'install esp4 /bin/false\ninstall esp6 /bin/false\ninstall rxrpc /bin/false\n' > /etc/modprobe.d/dirtyfrag.conf; rmmod esp4 esp6 rxrpc 2>/dev/null; true"
# ---- 원문 끝 ---- #
```

**Step 3. page cache 초기화 (완화 적용 후 필수)**

완화 적용 전 이미 익스플로잇이 실행됐을 가능성에 대비하여 page cache를 초기화합니다.

```bash
sudo sh -c "echo 3 > /proc/sys/vm/drop_caches"
```

**패치 후 완화 해제**

```bash
# 공유 파일이므로 CVE-2026-43284·43500·46300·43503이 모두 수정된 커널인지 확인한 뒤 삭제
sudo rm /etc/modprobe.d/dirtyfrag.conf
```

[⬆ 목차로 돌아가기](#목차)

---

## 5. 사후 검증

```bash
# 커널 버전 확인
uname -r

# 모듈 언로드 확인
lsmod | grep -E "^esp4|^esp6|^rxrpc"
# 출력 없으면 정상

# 최근 바뀐 SUID 파일 확인 (보조 점검)
# page cache만 변조하면 디스크 파일의 mtime이 바뀌지 않으므로 이 검사로는 찾지 못함
find / -perm -4000 -newer /etc/passwd 2>/dev/null

# 핵심 바이너리 무결성 확인 (패키지에 기록된 해시와 비교, page cache 변조도 읽기 결과로 드러남)
sudo dpkg --verify sudo bash util-linux 2>/dev/null        # Ubuntu/Debian (/usr/bin/su = util-linux)
sudo rpm -V sudo bash coreutils util-linux 2>/dev/null     # RHEL/CentOS

# NVD 등재 확인
curl -s "https://services.nvd.nist.gov/rest/json/cves/2.0?cveId=CVE-2026-46300" \
  | python3 -c "import sys,json; d=json.load(sys.stdin); print('NVD results:', d['totalResults'])"
```

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- CloudLinux Blog: [blog.cloudlinux.com/fragnesia-mitigation-and-kernel-update](https://blog.cloudlinux.com/fragnesia-mitigation-and-kernel-update) — ★★☆☆☆
- 보안뉴스 기사: [boannews.com](https://m.boannews.com/html/detail.html?idx=143652) — ★★☆☆☆
- NVD CVE-2026-46300: [nvd.nist.gov](https://nvd.nist.gov/vuln/detail/CVE-2026-46300) — ★★★☆☆
- CVE.org: [cve.org](https://www.cve.org/CVERecord?id=CVE-2026-46300) — ★★★☆☆
- Linux Kernel Patch: [git.kernel.org](https://git.kernel.org/stable/c/f84eca5817390257cef78013d0112481c503b4a3) — ★★★☆☆
- CISA KEV CVE-2026-46300: [cisa.gov](https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-46300) — ★★★☆☆
- Red Hat CVE-2026-46300: [access.redhat.com](https://access.redhat.com/security/cve/CVE-2026-46300) — ★★★☆☆
- Ubuntu CVE-2026-46300: [ubuntu.com](https://ubuntu.com/security/CVE-2026-46300) — ★★★☆☆
- Debian CVE-2026-46300: [security-tracker.debian.org](https://security-tracker.debian.org/tracker/CVE-2026-46300) — ★★★☆☆
- Amazon Linux CVE-2026-46300: [explore.alas.aws.amazon.com](https://explore.alas.aws.amazon.com/CVE-2026-46300.html) — ★★★☆☆
- AppArmor 비권한 user namespace 제한: [gitlab.com/apparmor/apparmor/-/wikis/unprivileged_userns_restriction](https://gitlab.com/apparmor/apparmor/-/wikis/unprivileged_userns_restriction) — ★★★☆☆
- namespaces(7) `/proc/sys/user` 한도: [man7.org](https://man7.org/linux/man-pages/man7/namespaces.7.html) — ★★★☆☆
- [cve_2026_43284_dirty_frag.md](./cve_2026_43284_dirty_frag.md) — CVE-2026-43284 (xfrm/ESP)
- [cve_2026_43500_dirty_frag.md](./cve_2026_43500_dirty_frag.md) — CVE-2026-43500 (rxrpc)
- [cve_2026_43503_dirty_clone.md](./cve_2026_43503_dirty_clone.md) — CVE-2026-43503 (DirtyClone)
- [cve_2026_31431_copy_fail.md](./cve_2026_31431_copy_fail.md) — CVE-2026-31431 (CISA KEV)

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-05-18

**마지막 업데이트**: 2026-12-22

© 2026 siasia86. Licensed under CC BY 4.0.
