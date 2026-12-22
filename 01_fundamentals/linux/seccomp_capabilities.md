# Seccomp / Capabilities — 컨테이너 보안
<!-- reference: _reference/linux_kernel_official_notes.md -->

Linux Capabilities와 Seccomp을 이용한 권한 최소화 및 시스템 콜 제한을 정리합니다.

## 목차

| 섹션                                                                                             |
|--------------------------------------------------------------------------------------------------|
| [1. Capabilities](#1-capabilities) / [2. Seccomp](#2-seccomp) / [3. Docker 적용](#3-docker-적용) |
| [4. 확인 및 디버깅](#4-확인-및-디버깅) / [5. 실무 TIP](#5-실무-tip)                              |

---

## 1. Capabilities

root 권한을 세분화한 단위입니다. 프로세스에 필요한 권한만 부여합니다.

### 주요 Capability

| Capability             | 의미                             |
|------------------------|----------------------------------|
| `CAP_NET_BIND_SERVICE` | 1024 미만 포트 바인딩            |
| `CAP_NET_ADMIN`        | 네트워크 설정 변경               |
| `CAP_SYS_ADMIN`        | 마운트, namespace 등 시스템 관리 |
| `CAP_SYS_PTRACE`       | 다른 프로세스 추적 (strace 등)   |
| `CAP_CHOWN`            | 파일 소유자 변경                 |
| `CAP_KILL`             | 다른 프로세스에 시그널 전송      |
| `CAP_DAC_OVERRIDE`     | 파일 권한 무시                   |
| `CAP_SYS_TIME`         | 시스템 시간 변경                 |

```bash
# 현재 프로세스 capability 확인
cat /proc/$$/status | grep Cap
# CapInh: 0000000000000000  <- 상속 가능
# CapPrm: 0000000000000000  <- 허용됨
# CapEff: 0000000000000000  <- 현재 유효
# CapBnd: 000001ffffffffff  <- 바운딩 셋

# 16진수 → 이름 변환
capsh --decode=000001ffffffffff

# 파일에 부여된 capability
getcap /usr/bin/ping
# /usr/bin/ping cap_net_raw=ep

# 파일 capability 설정
sudo setcap cap_net_bind_service=ep /usr/bin/myapp

# 제거
sudo setcap -r /usr/bin/myapp
```

### Capability 셋 종류

| 셋          | 설명                                            |
|-------------|-------------------------------------------------|
| Effective   | 현재 실제로 사용 중인 capability                |
| Permitted   | 가질 수 있는 최대 capability                    |
| Inheritable | exec() 후 자식에게 상속 가능한 capability       |
| Bounding    | 절대 초과할 수 없는 상한선                      |
| Ambient     | 비특권 프로세스가 exec() 후 유지하는 capability |

[⬆ 목차로 돌아가기](#목차)

---

## 2. Seccomp

프로세스가 사용할 수 있는 시스템 콜을 화이트리스트/블랙리스트로 제한합니다.

### 동작 방식

```
process -> syscall
                │
                v
         seccomp filter check
                │
        ┌───────┴───────┐
     allow             deny
        │               │
        v               v
   kernel exec      SIGKILL / SIGSYS / errno
```

### 모드

| 모드                  | 설명                              |
|-----------------------|-----------------------------------|
| `SECCOMP_MODE_STRICT` | read/write/exit/sigreturn 만 허용 |
| `SECCOMP_MODE_FILTER` | BPF 필터로 세밀하게 제어          |

```bash
# 프로세스 seccomp 상태 확인
cat /proc/<pid>/status | grep Seccomp
# Seccomp: 2
# 0=비활성, 1=strict, 2=filter

# 시스템 콜 번호 확인 (ausyscall은 auditd 패키지, RHEL 계열은 audit)
ausyscall --dump | grep openat
```

### Docker 기본 seccomp 프로파일

Docker는 기본적으로 300여 개 시스템 콜 중 위험한 약 44개를 차단합니다.

```bash
# 기본 프로파일은 dockerd에 내장되어 있어 파일로 없음 (--seccomp-profile 기본값 builtin)
# 원본 JSON은 moby/profiles 저장소에서 확인
curl -s https://raw.githubusercontent.com/moby/profiles/main/seccomp/default.json | head -30

# seccomp 비활성화 (테스트용, 운영 금지)
docker run --security-opt seccomp=unconfined ubuntu
```

[⬆ 목차로 돌아가기](#목차)

---

## 3. Docker 적용

### Capability 제어

```bash
# 모든 capability 제거 후 필요한 것만 추가 (구조 예시)
# 공식 nginx 이미지는 root로 시작해 worker 사용자로 바꾸고 캐시 디렉터리 소유자를 바꾸므로
# NET_BIND_SERVICE만으로는 기동에 실패할 수 있음. 오류를 보고 CHOWN·SETUID·SETGID 등을 더함
docker run --cap-drop=ALL --cap-add=NET_BIND_SERVICE nginx

# 특정 capability 추가 (ubuntu 이미지에는 strace가 없으므로 strace가 든 이미지를 씀)
docker run --cap-add=SYS_PTRACE <strace가 설치된 이미지> strace ls

# docker-compose.yml
# services:
#   app:
#     cap_drop:
#       - ALL
#     cap_add:
#       - NET_BIND_SERVICE
#       - CHOWN
```

### 커스텀 Seccomp 프로파일

프로파일은 허용 목록(allowlist) 방식입니다. `defaultAction`으로 목록에 없는 시스템 콜을 거부하고 `syscalls`에 적은 것만 허용합니다. 아래는 구조를 보여 주는 최소 예시입니다.

```json
{
  "defaultAction": "SCMP_ACT_ERRNO",
  "syscalls": [
    {
      "names": ["read", "write", "openat", "close", "newfstatat", "exit_group"],
      "action": "SCMP_ACT_ALLOW"
    }
  ]
}
```

🟡 이 목록만으로는 `execve`·`mmap`·`brk` 같은 프로세스 시작에 필요한 시스템 콜이 없어 `ubuntu` 같은 일반 이미지가 기동하지 않습니다. 또 `open`·`stat`처럼 x86_64에만 있고 arm64에는 없는 시스템 콜이 있으므로 이름은 대상 아키텍처 기준으로 고릅니다. 실제 프로파일은 Docker 기본 프로파일([moby/profiles default.json](https://github.com/moby/profiles/blob/main/seccomp/default.json))을 복사한 뒤 필요 없는 항목을 줄이는 방식으로 만들고, 적용 후 동작을 시험합니다.

```bash
docker run --security-opt seccomp=/path/to/profile.json <image>
```

### Kubernetes 적용

```yaml
# Pod securityContext
spec:
  securityContext:
    seccompProfile:
      type: RuntimeDefault   # 기본 seccomp 프로파일
  containers:
  - name: app
    securityContext:
      capabilities:
        drop: ["ALL"]
        add: ["NET_BIND_SERVICE"]
      allowPrivilegeEscalation: false
      readOnlyRootFilesystem: true
```

[⬆ 목차로 돌아가기](#목차)

---

## 4. 확인 및 디버깅

```bash
# seccomp으로 차단된 시스템 콜 확인
# (커널 로그에는 SECCOMP 문자열이 아니라 type=1326으로 남음. auditd가 있으면 ausearch -m SECCOMP)
# ERRNO 동작(Docker 기본 프로파일의 거부 방식)은 필터가 로그를 요청하지 않으면 기록되지 않음
dmesg | grep "type=1326"
# audit: type=1326 ... syscall=xxx

# strace로 어떤 시스템 콜 사용하는지 확인 (-o로 앱 출력과 분리)
strace -c -o summary.txt ./myapp; head -20 summary.txt

# 필요한 시스템 콜 목록 추출 (프로파일 생성용). -f와 -o를 함께 쓰면 줄 앞에 PID가 붙음
strace -f -o trace.log ./myapp
grep -oP '^(\d+ +)?\K[a-z0-9_]+(?=\()' trace.log | sort -u

# capability 부족으로 실패하는 경우
strace ./myapp 2>&1 | grep "EPERM\|EACCES"
```

[⬆ 목차로 돌아가기](#목차)

---

## 5. 실무 TIP

| 상황              | 권장 설정                                                      |
|-------------------|----------------------------------------------------------------|
| 웹 서버 (nginx)   | `cap_drop=ALL`, `cap_add=NET_BIND_SERVICE,CHOWN,SETUID,SETGID` |
| 모니터링 에이전트 | `cap_add=SYS_PTRACE,DAC_READ_SEARCH`                           |
| 네트워크 도구     | `cap_add=NET_ADMIN,NET_RAW`                                    |
| 일반 앱           | `cap_drop=ALL`, seccomp=RuntimeDefault                         |

🟡 `CAP_SYS_ADMIN`은 거의 모든 권한을 포함합니다. 꼭 필요한 경우가 아니면 부여하지 않습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- Linux man pages — capabilities: [man7.org/linux/man-pages/man7/capabilities.7.html](https://man7.org/linux/man-pages/man7/capabilities.7.html) — ★★★☆☆
- Docker seccomp: [docs.docker.com/engine/security/seccomp](https://docs.docker.com/engine/security/seccomp/) — ★★★☆☆
- dockerd `--seccomp-profile` (기본값 builtin): [docs.docker.com/reference/cli/dockerd](https://docs.docker.com/reference/cli/dockerd/) — ★★★☆☆
- [namespace_concepts.md](namespace_concepts.md)

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-05-21

**마지막 업데이트**: 2026-12-22

© 2026 siasia86. Licensed under CC BY 4.0.
