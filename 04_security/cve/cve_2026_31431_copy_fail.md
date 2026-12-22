# CVE-2026-31431 — Linux Kernel algif_aead (Copy Fail)

## 목차

| 섹션                                                                                           |
|------------------------------------------------------------------------------------------------|
| [1. 개요](#1-개요) / [2. 취약점 상세](#2-취약점-상세) / [3. 영향 범위 확인](#3-영향-범위-확인) |
| [4. 대처 방안](#4-대처-방안) / [5. 사후 검증](#5-사후-검증)                                    |

---

## 1. 개요

> 🟡 **CISA KEV 등재 (조치 기한 2026-05-15 경과)**. 실제 익스플로잇 확인됨. 즉시 패치 필요.

| 항목          | 내용                                                  |
|---------------|-------------------------------------------------------|
| CVE           | CVE-2026-31431                                        |
| 별칭          | **Copy Fail**                                         |
| 발견자        | Xint Code (xint.io / copy.fail)                       |
| CVSS          | 7.8 (HIGH, kernel.org CNA·Red Hat)                    |
| 공격 벡터     | LOCAL / LOW privilege / NO interaction                |
| CWE           | CWE-669 (Incorrect Resource Transfer Between Spheres) |
| 컴포넌트      | `crypto/algif_aead`                                   |
| 발표일        | 2026-04-22 (CVE 등재) / 2026-04-29 (상세 공개)        |
| CISA KEV 등재 | 2026-05-01                                            |
| 조치 기한     | **2026-05-15**                                        |
| PoC           | 공개됨 (copy.fail — 732바이트 Python 스크립트)        |
| 영향          | 비권한 로컬 사용자 → root 권한 상승                   |

> 동일 버그 클래스(page-cache write): [CVE-2026-43284](./cve_2026_43284_dirty_frag.md) / [CVE-2026-43500](./cve_2026_43500_dirty_frag.md) (**Dirty Frag**, 발견자: Hyunwoo Kim @v4bel) / [CVE-2026-46300](./cve_2026_46300_fragnesia.md) (**Fragnesia**, 발견자: William Bowling) / [CVE-2026-43503](./cve_2026_43503_dirty_clone.md) (**DirtyClone**, 발견자: JFrog + @v4bel)
> Copy Fail과 Dirty Frag는 **별개 연구자가 독립적으로 발견**한 별개 취약점입니다. 임시 완화 모듈도 다릅니다 (`algif_aead` vs `esp4/esp6/rxrpc`).

[⬆ 목차로 돌아가기](#목차)

---

## 2. 취약점 상세

> 출처: [NVD CVE-2026-31431](https://nvd.nist.gov/vuln/detail/CVE-2026-31431) / [커널 패치 커밋](https://git.kernel.org/stable/c/a664bf3d603dc3bdcf9ae47cc21e0daec706d7a5) / [Copy Fail PoC](https://copy.fail/) / [Xint 분석 글](https://xint.io/blog/copy-fail-linux-distributions) (확인일 2026-12-21)

2017년 `algif_aead`에 추가된 in-place 최적화(`72548b093ee3`)는 복호화 때 tag 영역 페이지를 복사하지 않고 `sg_chain()`으로 참조 연결한 뒤 `req->src = req->dst`로 설정합니다. 사용자가 읽을 수 있는 파일을 `splice()`로 pipe를 거쳐 AF_ALG 소켓에 넣으면 그 파일의 page cache 페이지가 쓰기 가능한 출력 scatterlist에 들어갑니다. 이때 `authencesn` 템플릿이 출력 경계 뒤(`dst[assoclen + cryptlen]`)에 4바이트 scratch 값을 쓰면서 **읽기 전용 파일의 page cache를 4바이트씩 덮어쓸 수 있어 권한 상승**이 가능합니다. 인증 실패로 `recvmsg()`가 오류를 돌려도 쓰기는 남고, 디스크 파일은 바뀌지 않아 디스크 기준 무결성 검사로는 드러나지 않습니다(Xint 분석 글). 수정 커밋은 `algif_aead`를 out-of-place 동작으로 되돌립니다.

```
page cache pages -> splice() -> AF_ALG (TX)
                                |
                                v
                      algif_aead decrypt (in-place)
                                |
                                v
                      page cache overwrite -> privilege escalation
```

- **패치 커밋**: `a664bf3d603d` (mainline, v7.0-rc7)
- **도입 버전**: kernel 4.14+

**취약 버전:**

| 브랜치 | 취약 범위       | 패치 버전     | RHEL/CentOS          | Ubuntu           | Amazon Linux        |
|--------|-----------------|---------------|----------------------|------------------|---------------------|
| 5.10.x | 4.14 ~ 5.10.253 | **5.10.254+** | RHEL 8 (백포트 확인) | 20.04 LTS (5.4)  | AL2 (core·5.4·5.10) |
| 5.15.x | 5.11 ~ 5.15.203 | **5.15.204+** | RHEL 9 (5.14 백포트) | 22.04 LTS (5.15) | AL2 (5.15 Extra)    |
| 6.1.x  | 5.16 ~ 6.1.169  | **6.1.170+**  | —                    | —                | AL2023 (6.1)        |
| 6.6.x  | 6.2 ~ 6.6.136   | **6.6.137+**  | —                    | —                | —                   |
| 6.12.x | 6.7 ~ 6.12.84   | **6.12.85+**  | RHEL 10              | **24.04 LTS** 🟡 | AL2023 (6.12)       |
| 6.18.x | 6.13 ~ 6.18.21  | **6.18.22+**  | —                    | 25.10 (6.17)     | AL2023 (6.18)       |
| 6.19.x | 6.19 ~ 6.19.11  | **6.19.12+**  | —                    | —                | —                   |

> RHEL/CentOS는 자체 백포트 패치를 적용하므로 upstream 버전과 다릅니다. `rpm -q --changelog kernel | grep CVE-2026-31431` 으로 패치 포함 여부를 직접 확인합니다.
> 배포판 열은 기본 커널 버전이 속한 범위입니다. Ubuntu 22.04 HWE(6.8)는 6.12.x 행, 24.04 HWE(6.17)는 6.18.x 행에 해당합니다. 7.0-rc1~rc6도 취약 범위입니다(NVD).

[⬆ 목차로 돌아가기](#목차)

---

## 3. 영향 범위 확인

### Ubuntu 24.04 실제 테스트 결과 (2026-05-13)

테스트 환경: Ubuntu 24.04.4 LTS / kernel `6.8.0-101-generic`

| 항목                | 결과      | 비고                                   |
|---------------------|-----------|----------------------------------------|
| 커널 버전           | ❌ 취약   | 6.8.0-101 — 6.12.x 브랜치 취약 범위    |
| CVE-2026-31431 패치 | 🟡 미확인 | `algif_aead` blacklist 적용으로 완화됨 |
| `algif_aead` 모듈   | ✅ 완화   | `/etc/modprobe.d/` blacklist 적용됨    |
| AppArmor            | ✅ 활성   | 완전히 차단하지 않음, 정책 확인 필요   |
| SELinux             | ❌ 비활성 | Ubuntu 기본값                          |

### 탐지 명령어

```bash
# 커널 버전 확인
uname -r

# 패치 적용 여부 (RHEL/CentOS)
rpm -q --changelog kernel | grep CVE-2026-31431 | head -3

# 패치 적용 여부 (Ubuntu)
apt-get changelog linux-image-$(uname -r) 2>/dev/null | grep CVE-2026-31431 | head -3

# 모듈 로드/blacklist 상태
lsmod | grep "^algif_aead"
grep "algif_aead" /etc/modprobe.d/*.conf 2>/dev/null

# AF_ALG(aead) 소켓 사용 여부 — lsmod 3번째 열(Used by)이 0보다 크면 사용 중
lsmod | grep "^algif_aead" | awk '{print "used:", $3}'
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

# 재부팅 후 버전 확인
uname -r
```

### 임시 완화 (패치 적용 전)

**Step 1. AF_ALG 소켓 사용 여부 확인**

```bash
lsmod | grep "^algif_aead"   # 3번째 열(Used by)이 0보다 크면 AF_ALG 소켓 사용 중
```

| 모듈         | 사용 중인 경우                       | 언로드 시 영향                      |
|--------------|--------------------------------------|-------------------------------------|
| `algif_aead` | OpenSSL / GnuTLS AF_ALG 엔진 사용 중 | 암호화 연산 실패, 애플리케이션 오류 |

**Step 2. 언로드 및 blacklist 등록**

`/etc/modprobe.d/`의 `install` 지시는 모듈로 빌드된 경우(`=m`)에만 효과가 있습니다. 커널에 내장된 경우(`=y`)에는 `rmmod`와 blacklist가 아무 효과가 없으므로 먼저 빌드 방식을 확인합니다.

```bash
grep CONFIG_CRYPTO_USER_API_AEAD /boot/config-$(uname -r)
# =m → 아래 명령으로 언로드·차단
# =y → 내장. blacklist 효과 없음 (아래 참고)
```

```bash
sudo rmmod algif_aead 2>/dev/null || true
echo "install algif_aead /bin/false" | sudo tee /etc/modprobe.d/disable-algif-aead.conf
```

내장(`=y`)인 경우에는 패치된 커널로 업데이트하는 것이 우선입니다. 그 전까지는 커널 부팅 인자 `initcall_blacklist=algif_aead_init`으로 해당 초기화 함수를 실행하지 않게 하거나(재부팅 필요, [kernel-parameters](https://docs.kernel.org/admin-guide/kernel-parameters.html); 이 인자는 `CONFIG_KALLSYMS`가 켜진 커널에서만 동작하며 꺼져 있으면 경고만 남기고 무시됩니다, `init/main.c`), seccomp 등으로 AF_ALG 소켓 생성을 막습니다(Xint 분석 글). 적용 방법은 배포판 보안 공지를 함께 확인합니다.

**Step 3. 결과 확인**

```bash
lsmod | grep "^algif_aead"
# 출력 없으면 정상 (=m인 경우만 의미 있음. =y 내장은 lsmod에 나오지 않음)
```

**패치 후 완화 해제:** 수정된 커널로 재부팅한 것을 확인한 뒤 `sudo rm /etc/modprobe.d/disable-algif-aead.conf`로 지웁니다.

### 배포판별 보안 공지

| 배포판       | 공지 URL                                                   |
|--------------|------------------------------------------------------------|
| RHEL/CentOS  | https://access.redhat.com/security/cve/CVE-2026-31431      |
| Ubuntu       | https://ubuntu.com/security/CVE-2026-31431                 |
| Debian       | https://security-tracker.debian.org/tracker/CVE-2026-31431 |
| Amazon Linux | https://alas.aws.amazon.com/                               |

[⬆ 목차로 돌아가기](#목차)

---

## 5. 사후 검증

```bash
# 패치 적용 후 커널 버전 확인
uname -r

# 모듈 상태 확인
lsmod | grep "^algif_aead"
# 출력 없으면 정상

# CISA KEV 최신 목록 확인
curl -s "https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json" \
  | python3 -c "
import sys,json
data=json.load(sys.stdin)
linux=[v for v in data['vulnerabilities'] if v.get('vendorProject','').lower()=='linux']
for v in sorted(linux,key=lambda x:x['dateAdded'],reverse=True)[:5]:
    print(v['cveID'], v['dateAdded'], v['dueDate'])
"
```

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- NVD CVE-2026-31431: [nvd.nist.gov](https://nvd.nist.gov/vuln/detail/CVE-2026-31431) — ★★★☆☆
- Copy Fail PoC: [copy.fail](https://copy.fail/) — ★★☆☆☆
- CISA KEV Catalog: [cisa.gov/known-exploited-vulnerabilities-catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) — ★★★☆☆
- Linux Kernel Patch: [git.kernel.org](https://git.kernel.org/stable/c/a664bf3d603dc3bdcf9ae47cc21e0daec706d7a5) — ★★★☆☆
- Copy Fail 공개 타임라인 (Xint): [xint.io/blog/copy-fail-linux-distributions](https://xint.io/blog/copy-fail-linux-distributions) — ★★☆☆☆
- Amazon Linux CVE-2026-31431: [explore.alas.aws.amazon.com](https://explore.alas.aws.amazon.com/CVE-2026-31431.html) — ★★★☆☆
- Ubuntu CVE-2026-31431: [ubuntu.com](https://ubuntu.com/security/CVE-2026-31431) — ★★★☆☆
- [cve_2026_43284_dirty_frag.md](./cve_2026_43284_dirty_frag.md) — CVE-2026-43284 (Dirty Frag / xfrm ESP)
- [cve_2026_43500_dirty_frag.md](./cve_2026_43500_dirty_frag.md) — CVE-2026-43500 (Dirty Frag / rxrpc)
- [cve_2026_46300_fragnesia.md](./cve_2026_46300_fragnesia.md) — CVE-2026-46300 (Fragnesia)
- [cve_2026_43503_dirty_clone.md](./cve_2026_43503_dirty_clone.md) — CVE-2026-43503 (DirtyClone)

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
