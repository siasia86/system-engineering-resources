# CVE-2026-43500 — Linux Kernel rxrpc (Dirty Frag)

## 목차

| 섹션                                                                                           |
|------------------------------------------------------------------------------------------------|
| [1. 개요](#1-개요) / [2. 취약점 상세](#2-취약점-상세) / [3. 영향 범위 확인](#3-영향-범위-확인) |
| [4. 대처 방안](#4-대처-방안) / [5. 사후 검증](#5-사후-검증)                                    |

---

## 1. 개요

| 항목      | 내용                                   |
|-----------|----------------------------------------|
| CVE       | CVE-2026-43500                         |
| 별칭      | Dirty Frag / Copy Fail 2               |
| CVSS      | 7.8 (HIGH, NVD)                        |
| 공격 벡터 | LOCAL / LOW privilege / NO interaction |
| 컴포넌트  | `net/rxrpc` — `rxrpc` 모듈             |
| 발견자    | Hyunwoo Kim (@v4bel)                   |
| 공개일    | 2026-05-07 (엠바고 파기로 조기 공개)   |
| 발표일    | 2026-05-11                             |
| 도입 커밋 | `d0d5c0cd1e71` (2019년 8월, v5.3)      |
| 패치 커밋 | `aa54b1d27fe0` (2026-05-10)            |
| CISA KEV  | ❌                                     |
| PoC       | 공개됨                                 |
| 영향      | 비권한 로컬 사용자 → root 권한 상승    |

🟡 **공개된 Dirty Frag PoC는 CVE-2026-43284 (xfrm/ESP) + CVE-2026-43500 (rxrpc) 두 경로를 체인으로 사용합니다.**

- CVE-2026-43284 단독: user namespace 생성 권한이 필요하며, Ubuntu AppArmor가 비권한 user namespace 생성을 막으면 트리거 불가
- CVE-2026-43500 단독: `rxrpc` 모듈이 기본 미로드인 배포판에서 동작 안 함
- **두 CVE 체인**: 서로의 제약을 보완 → 대부분 배포판에서 안정적 root 획득

따라서 임시 완화 시 **`esp4`, `esp6`, `rxrpc` 세 모듈을 모두 차단**해야 합니다. 하나만 차단하면 나머지 경로로 우회 가능합니다.

CVE-2026-31431 (`algif_aead`)은 동일한 skb shared frag in-place 복호화 버그 클래스이지만 **독립적인 별개 경로**이며 별도 완화가 필요합니다. → [cve_2026_31431_copy_fail.md](./cve_2026_31431_copy_fail.md)

> 동일 계열 취약점: [CVE-2026-31431](./cve_2026_31431_copy_fail.md) (CISA KEV) / [CVE-2026-43284](./cve_2026_43284_dirty_frag.md) (xfrm/ESP) / [CVE-2026-46300](./cve_2026_46300_fragnesia.md) (Fragnesia) / [CVE-2026-43503](./cve_2026_43503_dirty_clone.md) (DirtyClone)

[⬆ 목차로 돌아가기](#목차)

---

## 2. 취약점 상세

> 출처: [NVD CVE-2026-43500](https://nvd.nist.gov/vuln/detail/CVE-2026-43500) / [커널 패치 커밋](https://git.kernel.org/stable/c/aa54b1d27fe0) / [Dirty Frag PoC (V4bel)](https://github.com/V4bel/dirtyfrag)

`rxrpc` DATA/RESPONSE 패킷 처리 시 `skb_cloned()` 체크만 수행하고 `skb_has_frag_list()` / `skb_has_shared_frag()` 는 체크하지 않습니다. `splice()` 루프백 벡터 등으로 외부 소유 frag 페이지가 AEAD/skcipher SGL에 직접 바인딩되어 **in-place 복호화**가 수행됩니다.

```
splice() → rxrpc socket → shared frag pages
                               ↓
                  bound directly to AEAD/skcipher SGL
                               ↓
                  in-place decrypt → page cache write → privilege escalation
```

**패치 내용:** `skb_has_frag_list()` 또는 `skb_has_shared_frag()` 가 true일 때도 unshare 처리하도록 gate 확장.

**취약 버전:**

| 브랜치 | 취약 범위    | 패치 버전    | RHEL/CentOS              | Ubuntu      | Amazon Linux        |
|--------|--------------|--------------|--------------------------|-------------|---------------------|
| ~6.18  | ~ 6.18.28    | **6.18.29+** | 영향 없음 (Red Hat 판정) | 20.04~25.10 | AL2 (core·5.4·5.10) |
| 6.19.x | 6.19 ~ 7.0.5 | **7.0.6+**   | —                        | 26.04 LTS   | —                   |

> kernel.org CVE 기록은 5.3부터 영향, 6.1.194·6.6.140·6.12.88·6.18.29·7.0.6에서 수정으로 기재합니다(NVD CPE는 6.18.29 미만 전체로 기재). 발견자 README는 시작점을 `2dc334f1a63a`(2023년 6월, MSG_SPLICE_PAGES 전환)로 기재합니다. Red Hat은 RHEL 6~10을 영향 없음으로, Amazon Linux는 AL2 5.15 Extra와 AL2023을 영향 없음으로 판정했습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 3. 영향 범위 확인

### Ubuntu 24.04 실제 테스트 결과 (2026-05-14)

테스트 환경: Ubuntu 24.04.4 LTS / kernel `6.8.0-101-generic`

**PoC 빌드 테스트:**

> 발견자 공개 자료(V4bel)로 재현 시험을 수행한 기록입니다. 이 저장소는 방어 목적 자료라 재현 명령은 싣지 않습니다.

| 항목                | 결과          | 비고                                                |
|---------------------|---------------|-----------------------------------------------------|
| PoC 빌드            | ✅ 성공       | `exp` 바이너리 생성 (62,320 bytes)                  |
| 커널 버전           | ❌ 취약       | 6.8.0-101 — ~6.18 취약 범위                         |
| CVE-2026-43500 패치 | ❌ 미적용     | upstream 패치 2026-05-10, 배포판 백포트 진행 중     |
| `rxrpc` 모듈        | ❌ **로드됨** | `rxrpc 438272 0` — used_by 없음, 언로드 가능        |
| AF_RXRPC 소켓       | 🟡 판정 무효  | 당시 검사가 34(AF_ISDN)로 소켓을 만들어 재확인 필요 |
| AFS 마운트          | ✅ 없음       | AFS 파일시스템 미사용                               |
| blacklist           | ❌ 없음       | `/etc/modprobe.d/` dirtyfrag 설정 없음              |

**결론: rxrpc 모듈 로드됨 — 즉시 blacklist 등록 및 언로드 필요**

> PoC 실행은 수행하지 않았습니다. 실행 시 `/usr/bin/su` page cache를 덮어씁니다. 실행 후 반드시 `echo 3 | sudo tee /proc/sys/vm/drop_caches`(root 권한 필요) 또는 재부팅이 필요합니다.

**원문 테스트 완료 배포판 (github.com/V4bel/dirtyfrag):**

| 배포판              | 커널 버전                     |
|---------------------|-------------------------------|
| Ubuntu 24.04.4      | 6.17.0-23-generic             |
| RHEL 10.1           | 6.12.0-124.49.1.el10_1.x86_64 |
| CentOS Stream 10    | 6.12.0-224.el10.x86_64        |
| AlmaLinux 10        | 6.12.0-124.52.3.el10_1.x86_64 |
| openSUSE Tumbleweed | 7.0.2-1-default               |
| Fedora 44           | 6.19.14-300.fc44.x86_64       |

🟡 **Copy Fail 완화(`algif_aead` blacklist)를 적용해도 Dirty Frag는 여전히 취약합니다.** rxrpc 경로는 `algif_aead` 모듈과 무관하게 동작합니다.

### 탐지 명령어

```bash
uname -r
lsmod | grep "^rxrpc"
grep "rxrpc" /etc/modprobe.d/*.conf 2>/dev/null

# AF_RXRPC 소켓 생성 시험 — 참고용(소켓 생성 가능 여부만 확인)
# 패치된 커널에서도 소켓은 생성될 수 있으므로 취약 판정 근거로 쓰지 않습니다.
# 주의: rxrpc가 로드되지 않은 시스템에서는 이 시험이 rxrpc 모듈을 자동 로드할 수 있습니다.
#       위 lsmod·blacklist 결과를 먼저 확인하고, 미로드이면서 blacklist가 없으면 실행하지 않습니다.
python3 -c "
import socket
s=socket.socket(33,socket.SOCK_DGRAM,socket.AF_INET)  # 33 = AF_RXRPC, 셋째 인자는 전송 계열(PF_INET)
print('AF_RXRPC: 소켓 생성 가능 (참고용)')
s.close()
" 2>/dev/null || echo "AF_RXRPC: 소켓 생성 실패 (참고용)"

# DirtyFrag-Detector 실행
# main 주소는 내용이 바뀔 수 있으므로 커밋 해시로 고정해 받고, 내용을 읽은 뒤 실행합니다.
curl -fsSO https://raw.githubusercontent.com/liamromanis101/DirtyFrag-Detector/d3839b54354744dba86e6be7b7e107ea1422398e/dirty_frag_detect.py
less dirty_frag_detect.py   # 실행 전 내용 확인
python3 dirty_frag_detect.py
rm -f dirty_frag_detect.py
```

[⬆ 목차로 돌아가기](#목차)

---

## 4. 대처 방안

### 즉시 패치

```bash
# RHEL / CentOS / Amazon Linux 2
sudo yum update kernel -y && sudo reboot

# Amazon Linux 2023: 저장소가 릴리스 버전에 고정되므로 --releasever=latest를 붙임
# 커널 6.12·6.18을 쓰면 패키지 이름이 kernel6.12·kernel6.18
sudo dnf update kernel --releasever=latest -y && sudo reboot

# Ubuntu / Debian
sudo apt update && sudo apt dist-upgrade -y && sudo reboot
```

### 임시 완화 (패치 적용 전)

> 출처: [github.com/liamromanis101/DirtyFrag-Detector](https://github.com/liamromanis101/DirtyFrag-Detector) — Fixing it 섹션

**Step 1. 모듈 사용 여부 사전 확인**

```bash
mount | grep afs
ip xfrm state list        # Step 2는 esp4·esp6도 함께 차단하므로 IPsec 사용 여부도 확인
ip xfrm policy list
lsmod | grep "^rxrpc"
```

| 모듈            | 사용 중인 경우                       | 언로드 시 영향                     |
|-----------------|--------------------------------------|------------------------------------|
| `rxrpc`         | AFS 마운트 포인트 사용 중            | AFS 파일시스템 접근 불가, I/O 오류 |
| `esp4` / `esp6` | IPsec VPN 터널 활성 (커널 패치 우선) | 기존 VPN 세션 즉시 끊김, 패킷 드롭 |

🟡 IPsec 터널을 종단하는 호스트에서는 Step 2를 그대로 실행하지 않습니다([CVE-2026-43284 문서의 주의](./cve_2026_43284_dirty_frag.md#4-대처-방안) 참고). 아래 명령은 `esp4`·`esp6`도 차단합니다.

**Step 2. blacklist 등록 + 언로드**

> 출처: [github.com/liamromanis101/DirtyFrag-Detector](https://github.com/liamromanis101/DirtyFrag-Detector) — Fixing it 섹션

```bash
# ---- 원문 (DirtyFrag-Detector 권장) ---- #
sudo sh -c 'printf "install esp4 /bin/false\ninstall esp6 /bin/false\ninstall rxrpc /bin/false\n" \
  > /etc/modprobe.d/dirtyfrag.conf'

sudo rmmod esp4 esp6 rxrpc 2>/dev/null || true

echo 3 | sudo tee /proc/sys/vm/drop_caches > /dev/null
# ---- 원문 끝 ---- #
```

> 원문이 `esp4`, `esp6`, `rxrpc` 세 모듈을 모두 차단합니다. CVE-2026-43500 단독 차단 시 CVE-2026-43284 (xfrm/ESP) 경로로 우회 가능하므로 반드시 세 모듈을 함께 차단해야 합니다.

모듈이 사용 중이면 `rmmod` 가 실패합니다:

```bash
# 의존 모듈 확인 후 재부팅
cat /proc/modules | grep "^rxrpc " | awk '{print "used by:", $4}'
# → 재부팅 후 blacklist 적용 상태로 부팅
```

**Step 3. 결과 확인**

```bash
lsmod | grep "^rxrpc"
# 출력 없으면 정상
```

**패치 후 완화 해제:** `dirtyfrag.conf`는 CVE-2026-43284·43500·46300·43503 네 건을 함께 막으므로, 네 건이 모두 수정된 커널로 재부팅한 것을 확인한 뒤 `sudo rm /etc/modprobe.d/dirtyfrag.conf`로 지웁니다.

[⬆ 목차로 돌아가기](#목차)

---

## 5. 사후 검증

```bash
uname -r
lsmod | grep "^rxrpc"

# 커밋 고정 주소로 받아 내용을 확인한 뒤 실행합니다(3절 탐지 명령어와 같은 이유).
curl -fsSO https://raw.githubusercontent.com/liamromanis101/DirtyFrag-Detector/d3839b54354744dba86e6be7b7e107ea1422398e/dirty_frag_detect.py
less dirty_frag_detect.py   # 실행 전 내용 확인
python3 dirty_frag_detect.py
rm -f dirty_frag_detect.py
```

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- NVD CVE-2026-43500: [nvd.nist.gov](https://nvd.nist.gov/vuln/detail/CVE-2026-43500) — ★★★☆☆
- Dirty Frag 원본 (V4bel): [github.com/V4bel/dirtyfrag](https://github.com/V4bel/dirtyfrag) — ★★★☆☆
- DirtyFrag-Detector: [github.com/liamromanis101/DirtyFrag-Detector](https://github.com/liamromanis101/DirtyFrag-Detector) — ★★☆☆☆
- Linux Kernel Patch: [git.kernel.org](https://git.kernel.org/stable/c/aa54b1d27fe0) — ★★★☆☆
- CVE.org CVE-2026-43500 (kernel.org 영향 버전): [cve.org](https://www.cve.org/CVERecord?id=CVE-2026-43500) — ★★★☆☆
- Red Hat CVE-2026-43500: [access.redhat.com](https://access.redhat.com/security/cve/CVE-2026-43500) — ★★★☆☆
- Amazon Linux CVE-2026-43500: [explore.alas.aws.amazon.com](https://explore.alas.aws.amazon.com/CVE-2026-43500.html) — ★★★☆☆
- [cve_2026_31431_copy_fail.md](./cve_2026_31431_copy_fail.md) — CVE-2026-31431 (CISA KEV)
- [cve_2026_43284_dirty_frag.md](./cve_2026_43284_dirty_frag.md) — CVE-2026-43284 (xfrm/ESP)
- [cve_2026_46300_fragnesia.md](./cve_2026_46300_fragnesia.md) — CVE-2026-46300 (Fragnesia)

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-05-13

**마지막 업데이트**: 2026-12-22

© 2026 siasia86. Licensed under CC BY 4.0.
