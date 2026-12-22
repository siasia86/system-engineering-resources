# CVE-2026-47561 · CVE-2026-47511 · CVE-2026-47500 — NVIDIA GPU 디스플레이 드라이버 커널 모드 계층
<!-- reference: _reference/cve_security_official_notes.md -->

NVIDIA GPU 디스플레이 드라이버(Linux·Windows)와 vGPU 소프트웨어의 커널 모드 계층 취약점 3건입니다. 2026-12 국내 보안 권고에서 함께 다뤄졌고, NVIDIA 공지 "Security Bulletin: GPU Display Driver - September 2026"(공지 번호 5861)에 포함되어 있습니다. 공식 레코드는 2026-12-08에 확인했고, 탐지 명령은 실행 시험을 하지 않았습니다.

## 목차

| 섹션                                                                                           |
|------------------------------------------------------------------------------------------------|
| [1. 개요](#1-개요) / [2. 취약점 상세](#2-취약점-상세) / [3. 영향 범위 확인](#3-영향-범위-확인) |
| [4. 대처 방안](#4-대처-방안) / [5. 사후 검증](#5-사후-검증) / [6. 미확인](#6-미확인)           |

---

## 1. 개요

| 항목      | CVE-2026-47561                       | CVE-2026-47511                         | CVE-2026-47500                        |
|-----------|--------------------------------------|----------------------------------------|---------------------------------------|
| 유형      | Out-of-Bounds Write (CWE-787)        | Out-of-Bounds Write (CWE-787)          | Use-After-Free (CWE-416)              |
| 원인      | ioctl 입력 버퍼 크기를 검증하지 않음 | 사용자가 범위 밖 쓰기를 일으킬 수 있음 | 오류 경로에서 참조 횟수 정리가 잘못됨 |
| 대상 OS   | Linux만                              | Linux (vGPU 게스트는 Windows 포함)     | Linux·Windows                         |
| CVSS v3.1 | 7.8 HIGH                             | 7.8 HIGH                               | 7.8 HIGH                              |

| 항목        | 공통 내용                                                                      |
|-------------|--------------------------------------------------------------------------------|
| 벡터        | `CVSS:3.1/AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` (NVIDIA PSIRT 산정)             |
| 공격 조건   | 로컬, 낮은 권한, 사용자 상호작용 불필요                                        |
| 영향        | 코드 실행, 권한 상승, 서비스 거부, 정보 유출, 데이터 변조                      |
| 등록 기관   | NVIDIA (CNA)                                                                   |
| 공개        | 2026-09-30 (NVIDIA 공지 1.0.0, CVE 레코드 게시)                                |
| NVD 상태    | Awaiting Analysis (NVD 자체 점수 없음, NVIDIA 점수만 표시)                     |
| CISA KEV    | 미등재 (2026-12-18판 카탈로그 기준)                                            |
| CISA SSVC   | Exploitation: none, Automatable: no, Technical Impact: total (2026-09-30 평가) |
| PoC         | 공개 확인 안 됨                                                                |
| Ubuntu 우선 | medium (Ubuntu CVE 추적 기준)                                                  |

🟡 **로컬 권한 상승형 취약점입니다.** 원격에서 바로 공격할 수는 없지만, GPU 장치(`/dev/nvidia*`)에 접근할 수 있는 일반 사용자·컨테이너 프로세스가 커널 권한을 얻는 데 쓸 수 있습니다. GPU를 여러 고객·작업이 함께 쓰는 클라우드, AI 학습·추론 서버, vGPU 환경에서 특히 중요합니다.

### 국내 권고와 사고 보도

- 한국인터넷진흥원(KISA)이 2026-12-07 보호나라에 위 3건의 보안 업데이트 권고를 냈다는 보도가 있습니다([데일리시큐 2026-12-07](https://www.dailysecu.com/news/articleView.html?idxno=210050)). 권고문 원문은 이 문서 작성 때 확인하지 못했습니다.
- 같은 보도는 국내 한 클라우드 사업자가 2026-12-06 GPU 드라이버 취약점을 악용한 침해 사고를 공지했다고 전합니다. **사고에 쓰인 CVE 번호는 공개되지 않았고**, 보도도 위 3건과의 직접 관련은 추가 확인이 필요하다고 적었습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 2. 취약점 상세

> 출처: [NVIDIA 공지 5861 원문(GitHub)](https://github.com/NVIDIA/product-security/tree/main/2026/5861) / [NVD CVE-2026-47561](https://nvd.nist.gov/vuln/detail/CVE-2026-47561) / [NVD CVE-2026-47511](https://nvd.nist.gov/vuln/detail/CVE-2026-47511) / [NVD CVE-2026-47500](https://nvd.nist.gov/vuln/detail/CVE-2026-47500)

세 건 모두 GPU 드라이버의 **커널 모드 계층**에서 생깁니다. 사용자 공간 프로그램은 `/dev/nvidia*` 장치 파일에 ioctl을 보내 드라이버와 통신하는데, 이 경계에서 입력 검증이나 객체 수명 관리가 잘못되면 커널 메모리가 손상됩니다.

| CVE            | 공식 설명 요약                                                                                                        |
|----------------|-----------------------------------------------------------------------------------------------------------------------|
| CVE-2026-47561 | Linux 드라이버가 ioctl 입력 버퍼 크기를 검증하지 않아, 권한 없는 호출자가 커널 메모리에 범위 밖 쓰기를 일으킬 수 있음 |
| CVE-2026-47511 | Windows·Linux 드라이버에서 사용자가 범위 밖 쓰기를 일으킬 수 있음(세부 원인은 공지에 없음)                            |
| CVE-2026-47500 | Windows·Linux 드라이버가 오류 경로에서 참조 횟수를 잘못 정리해, 해제된 메모리를 다시 쓰는 상태가 생김                 |

### NVIDIA 공지 5861의 범위

- 공지는 CVE 약 110건을 한 번에 다루며, 이 문서의 3건은 그 일부입니다. 같은 드라이버를 쓰면 나머지 CVE도 함께 해결되므로 **드라이버 버전 단위로 대응**합니다.
- 개정 이력: 1.0.0 2026-09-30 최초 공개, 2.0.0 2026-10-13(다른 CVE의 CVSS 정정), 3.0.0 2026-11-16, 4.0.0 2026-12-07(감사 표기 갱신). 보도에 나온 "11월 25일 갱신"은 공지 개정 이력에서 찾지 못했습니다.
- 공지에는 완화책(workaround)이 없고, 업데이트 설치만 안내합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 3. 영향 범위 확인

### 수정 버전 — Linux 드라이버 (세 CVE 공통)

| 분기 | 영향 범위            | 수정 버전  | 대상 제품                      |
|------|----------------------|------------|--------------------------------|
| R580 | 580.178.04 미만 전체 | 580.178.04 | GeForce, RTX·Quadro·NVS, Tesla |
| R595 | 595.91.07 미만 전체  | 595.91.07  | GeForce, RTX·Quadro·NVS, Tesla |
| R610 | 610.57.04 미만 전체  | 610.57.04  | GeForce, RTX·Quadro·NVS, Tesla |
| R615 | 615.71.09 미만 전체  | 615.71.09  | GeForce, RTX·Quadro·NVS, Tesla |

### 수정 버전 — Windows 드라이버 (CVE-2026-47500)

| 분기 | GeForce      | RTX·Quadro·NVS | Tesla  |
|------|--------------|----------------|--------|
| R580 | 582.78       | 582.78         | 596.86 |
| R595 | 해당 행 없음 | 596.86         | 596.86 |
| R610 | 610.60       | 610.88         | 610.88 |
| R615 | 616.56       | 616.92         | 616.92 |

- Windows GeForce R580은 Maxwell·Volta·Pascal 아키텍처 GPU만 영향을 받는다고 CVE 레코드에 적혀 있습니다.
- 공지 주석: PC 제조사가 610.60·596.71·582.67 버전을 배포할 수 있으며, 이 버전도 보안 업데이트를 포함합니다.
- CVE-2026-47511의 Windows 영향은 vGPU 게스트 드라이버 행에만 있습니다.

### 수정 버전 — vGPU 소프트웨어

| 구성 요소           | 플랫폼                               | 영향 버전(이하 전체) | 수정 버전                           | 해당 CVE     |
|---------------------|--------------------------------------|----------------------|-------------------------------------|--------------|
| 게스트 드라이버     | Linux                                | vGPU 19.5, 20.1      | 580.178.04 (19.6), 595.91.07 (20.2) | 세 건 모두   |
| 게스트 드라이버     | Windows                              | vGPU 19.5, 20.1      | 582.78 (19.6), 596.86 (20.2)        | 47511, 47500 |
| Virtual GPU Manager | XenServer, vSphere, RHEL KVM, Ubuntu | vGPU 19.5, 20.1      | 580.178.05 (19.6), 595.91.04 (20.2) | 47561, 47500 |
| Virtual GPU Manager | Azure Local, Windows Server          | vGPU 19.5, 20.1      | 582.78 (19.6), 596.84 (20.2)        | 47500        |

🟡 vGPU 환경은 **호스트의 Virtual GPU Manager와 각 게스트 드라이버를 모두** 올려야 합니다. 한쪽만 올리면 다른 쪽 취약점이 남습니다.

### 설치된 드라이버 버전 확인

```bash
# 1. 드라이버 판 (Linux·Windows 공통, nvidia-smi가 있을 때)
nvidia-smi --query-gpu=name,driver_version --format=csv,noheader

# 2. 로드된 커널 모듈 판 (Linux)
cat /proc/driver/nvidia/version
modinfo -F version nvidia 2>/dev/null

# 3. vGPU 호스트: Virtual GPU Manager 판과 활성 vGPU
nvidia-smi -q | grep -iE "driver version|vgpu"
nvidia-smi vgpu

# 4. GPU 장치 파일 권한 (누가 ioctl을 보낼 수 있는지)
ls -l /dev/nvidia*
```

| 결과                             | 판정         | 조치                                    |
|----------------------------------|--------------|-----------------------------------------|
| 분기별 수정 버전 미만            | ❌ 취약      | 해당 분기의 수정 버전 이상으로 업데이트 |
| 수정 버전 이상                   | ✅ 안전      | 정기 점검 유지                          |
| 표에 없는 옛 분기(예: R570 이하) | ❌ 취약 가능 | 공지 안내대로 최신 분기로 올림          |

🔵 vGPU 호스트는 위 Linux 드라이버 표가 아니라 vGPU 표의 Virtual GPU Manager 수정 버전으로 판정합니다(예: R595 분기 Manager 595.91.04는 일반 Linux 드라이버 기준 595.91.07보다 낮지만 수정 버전).

[⬆ 목차로 돌아가기](#목차)

---

## 4. 대처 방안

### 즉시 조치 — 드라이버 업데이트

> 출처: [NVIDIA 공지 5861](https://github.com/NVIDIA/product-security/tree/main/2026/5861) — "download and install this software update through the NVIDIA Driver Downloads page or, for the vGPU software and Cloud Gaming updates, through the NVIDIA Licensing Portal."

1. 사용 중인 분기를 확인하고, 같은 분기의 수정 버전 이상으로 올립니다. 분기를 바꾸면 CUDA·애플리케이션 호환성을 따로 확인해야 하므로 같은 분기 안에서 올리는 것이 안전합니다.
2. 배포판 패키지로 드라이버를 쓰면 배포판 보안 공지를 따릅니다([Ubuntu](https://ubuntu.com/security/CVE-2026-47561), [Debian](https://security-tracker.debian.org/tracker/CVE-2026-47561)).
3. vGPU는 NVIDIA Licensing Portal에서 vGPU 19.6 또는 20.2를 받아 호스트 Manager와 게스트 드라이버를 함께 올립니다.
4. 컨테이너 환경은 **호스트 드라이버**를 올려야 합니다. 컨테이너 이미지 안의 사용자 공간 라이브러리만 바꿔서는 커널 모듈이 바뀌지 않습니다.
5. 커널 모듈 교체가 끝나도록 GPU를 쓰는 프로세스를 멈추고 모듈을 다시 읽거나 재부팅합니다.
6. 다른 제품이 NVIDIA 드라이버 버전을 지정해 배포하는 경우(GPU 기반 RAID, 장비 일체형 소프트웨어 등)에는 드라이버만 따로 올리지 않습니다. 그 제품의 릴리스 노트에서 수정 버전을 지정한 새 버전을 찾아 함께 올립니다. 예시는 [GRAID SupremeRAID의 드라이버 버전 고정](../../02_infrastructure/monitoring/graid_supremeraid_server_check.md#nvidia-드라이버-버전-고정과-보안-공지-대응)을 봅니다.

### 업데이트 전 위험 줄이기 (일반 강화, NVIDIA 공지 출처 아님)

NVIDIA는 별도 완화책을 내지 않았습니다. 아래는 로컬 권한 상승형 커널 드라이버 취약점에 일반적으로 쓰는 노출 축소 방법입니다.

| 방법                     | 내용                                                                                      |
|--------------------------|-------------------------------------------------------------------------------------------|
| GPU 장치 접근 제한       | GPU가 필요 없는 사용자·컨테이너에 `/dev/nvidia*`를 노출하지 않음                          |
| 신뢰할 수 없는 작업 분리 | 외부 코드를 실행하는 작업(고객 컨테이너, 공개 노트북 등)은 GPU 노드를 따로 나눔           |
| 권한 있는 컨테이너 금지  | `--privileged`, 호스트 PID·장치 전체 공유를 쓰지 않음                                     |
| 이상 징후 감시           | 비정상 외부 통신, 예상하지 못한 root 프로세스, 커널 오류 로그(`dmesg`의 NVRM 메시지) 확인 |

[⬆ 목차로 돌아가기](#목차)

---

## 5. 사후 검증

```bash
# 1. 업데이트 후 드라이버 판이 수정 버전 이상인지 확인
nvidia-smi --query-gpu=driver_version --format=csv,noheader

# 2. 로드된 커널 모듈이 새 판인지 확인 (패키지만 바뀌고 모듈은 옛 판인 경우 방지)
cat /proc/driver/nvidia/version

# 3. vGPU 호스트·게스트 각각에서 판 확인
nvidia-smi -q | grep -i "driver version"
```

- 패키지 버전(`dpkg -l | grep nvidia`, `rpm -qa | grep nvidia`)과 `/proc/driver/nvidia/version`이 다르면 재부팅이나 모듈 재적재가 끝나지 않은 것입니다.
- 클러스터는 노드마다 버전을 모아 수정 버전 미만이 남지 않았는지 확인합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 6. 미확인

- KISA 보호나라 권고문 원문(번호·게시일): 보도로만 확인
- 국내 클라우드 침해 사고에 쓰인 CVE와 이 3건의 관련 여부
- CVE-2026-47511의 세부 원인(공지에 설명 없음)
- PoC·실제 악용 여부: 2026-12-21 확인 CISA KEV 미등재(2026-12-18판 카탈로그), CISA SSVC 평가 "none"(2026-09-30 시점)
- 이 문서의 탐지·검증 명령은 실제 GPU 서버에서 실행하지 않았습니다

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- NVIDIA: [Security Bulletin: GPU Display Driver - September 2026 (공지 5861, GitHub 원문)](https://github.com/NVIDIA/product-security/tree/main/2026/5861) — ★★★☆☆ (확인일 2026-12-08)
- NVIDIA: [Product Security](https://www.nvidia.com/security/) — ★★★☆☆ (확인일 2026-12-08)
- CVE.org: [CVE-2026-47561](https://www.cve.org/CVERecord?id=CVE-2026-47561), [CVE-2026-47511](https://www.cve.org/CVERecord?id=CVE-2026-47511), [CVE-2026-47500](https://www.cve.org/CVERecord?id=CVE-2026-47500) — ★★★☆☆ (확인일 2026-12-08)
- NVD: [CVE-2026-47561](https://nvd.nist.gov/vuln/detail/CVE-2026-47561), [CVE-2026-47511](https://nvd.nist.gov/vuln/detail/CVE-2026-47511), [CVE-2026-47500](https://nvd.nist.gov/vuln/detail/CVE-2026-47500) — ★★★☆☆ (확인일 2026-12-08)
- CISA: [Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) — ★★★☆☆ (확인일 2026-12-08, 3건 미등재)
- Ubuntu: [CVE-2026-47561](https://ubuntu.com/security/CVE-2026-47561), [CVE-2026-47500](https://ubuntu.com/security/CVE-2026-47500) — ★★★☆☆ (확인일 2026-12-08)
- Debian: [Security Tracker CVE-2026-47561](https://security-tracker.debian.org/tracker/CVE-2026-47561) — ★★★☆☆ (확인일 2026-12-08)
- 데일리시큐: [NHN클라우드 해킹에 악용된 GPU 드라이버 취약점…KISA, 엔비디아 취약점 3건 보안 업데이트 권고](https://www.dailysecu.com/news/articleView.html?idxno=210050) — ★★☆☆☆ (확인일 2026-12-08)

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-12-08

**마지막 업데이트**: 2026-12-22

© 2026 siasia86. Licensed under CC BY 4.0.
