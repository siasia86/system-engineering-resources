# 컨테이너 런타임 (Container Runtime)

## 목차

| 섹션                                                                                                   |
|--------------------------------------------------------------------------------------------------------|
| [1. 개요](#1-개요) / [2. CRI와 아키텍처](#2-cri와-아키텍처) / [3. cgroup 드라이버](#3-cgroup-드라이버) |
| [4. 런타임 종류](#4-런타임-종류) / [5. 사전 설정](#5-사전-설정) / [6. 런타임 비교](#6-런타임-비교)     |

---

## 1. 개요

컨테이너 런타임은 컨테이너를 실제로 실행하는 소프트웨어입니다.
Kubernetes는 각 노드에 컨테이너 런타임이 설치되어 있어야 Pod를 실행할 수 있습니다.

```
┌─────────────────────────────────────────────┐
│                  kubelet                    │
│                     │                       │
│              CRI (gRPC socket)              │
│                     │                       │
│         ┌───────────┴───────────┐           │
│         │   Container Runtime   │           │
│         │  (containerd / CRI-O) │           │
│         └───────────┬───────────┘           │
│                     │                       │
│              OCI Runtime (runc)             │
│                     │                       │
│              Linux Kernel (cgroup/namespace)│
└─────────────────────────────────────────────┘
```

### 용어 정리

| 용어 | 설명                                                                   |
|------|------------------------------------------------------------------------|
| CRI  | Container Runtime Interface — kubelet과 런타임 간 gRPC 표준 인터페이스 |
| OCI  | Open Container Initiative — 컨테이너 이미지/런타임 표준 규격           |
| runc | OCI 표준 구현체, 실제 컨테이너 프로세스를 생성하는 저수준 런타임       |
| shim | containerd와 컨테이너 사이의 중간 프로세스 (containerd-shim 등)        |

[⬆ 목차로 돌아가기](#목차)

---

## 2. CRI와 아키텍처

Kubernetes v1.24부터 dockershim이 제거됐습니다.
Docker Engine을 사용하려면 `cri-dockerd` 어댑터가 별도로 필요합니다.

```
Kubernetes v1.24 이전          Kubernetes v1.24 이후
─────────────────────          ─────────────────────
kubelet                        kubelet
  └── dockershim (내장)          └── CRI socket
        └── Docker Engine              ├── containerd  (/run/containerd/containerd.sock)
              └── runc                 ├── CRI-O       (/var/run/crio/crio.sock)
                                       └── cri-dockerd (/run/cri-dockerd.sock)
                                             └── Docker Engine
```

### CRI 버전 요구사항

- Kubernetes v1.26+ → CRI API **v1** 필수
- CRI v1 미지원 런타임은 kubelet이 노드 등록 거부

[⬆ 목차로 돌아가기](#목차)

---

## 3. cgroup 드라이버

cgroup(control group)은 프로세스의 CPU/메모리 등 자원을 제한하는 Linux 커널 기능입니다.
kubelet과 컨테이너 런타임은 **반드시 동일한 cgroup 드라이버**를 사용해야 합니다.

### 드라이버 비교

| 드라이버   | 설명                                          | 권장 여부                   |
|------------|-----------------------------------------------|-----------------------------|
| `cgroupfs` | kubelet이 cgroup 파일시스템을 직접 조작       | ❌ systemd 환경에서 비권장  |
| `systemd`  | systemd가 cgroup 관리, kubelet은 systemd 경유 | ✅ 권장 (systemd init 환경) |

systemd를 init으로 사용하는 배포판(Ubuntu, RHEL 등)에서 `cgroupfs`를 쓰면
cgroup 관리자가 2개(systemd + kubelet)가 되어 리소스 압박 시 노드 불안정 발생합니다.

### cgroup v2

cgroup v2 환경에서는 `systemd` 드라이버를 씁니다(Kubernetes 공식 권장).

```bash
# cgroup v2 여부 확인
stat -fc %T /sys/fs/cgroup/
# 출력: cgroup2fs → v2 / tmpfs → v1
```

### kubelet cgroup 드라이버 설정

```yaml
# KubeletConfiguration
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration
cgroupDriver: systemd
```

🟡 kubeadm v1.22+는 `cgroupDriver` 미설정 시 자동으로 `systemd`로 설정합니다.

🟡 containerd 1.x는 RuntimeConfig CRI RPC를 지원하지 않습니다. Kubernetes 공식 블로그(2025-09)는 containerd v1.y를 지원하는 마지막 버전을 v1.35로 안내했지만, 이 RPC가 없는 런타임을 위한 kubelet의 대체 동작 제거는 v1.38로 연기됐다가 v1.38에서도 제거되지 않고 그 뒤의 버전으로 다시 연기됐습니다(v1.38 변경 내역은 `kubelet_cri_losing_support` 지표의 제거 예정 버전을 1.39.0으로 바꿈). 제거 전에 containerd를 v2.0 이상으로 올리고, 이 지표로 대상 노드를 미리 찾습니다([Kubernetes 블로그](https://kubernetes.io/blog/2025/09/12/kubernetes-v1-34-cri-cgroup-driver-lookup-now-ga/), [Kubernetes 1.38 CHANGELOG](https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG/CHANGELOG-1.38.md), 확인일 2026-12-22). 이 RPC를 지원하는 런타임(containerd 2.0 이상, CRI-O 1.28 이상)에서는 kubelet이 cgroup driver를 런타임에서 자동으로 알아내므로, 런타임 설정(`SystemdCgroup` 등)이 기준이 됩니다([Container Runtimes](https://kubernetes.io/docs/setup/production-environment/container-runtimes/)).

[⬆ 목차로 돌아가기](#목차)

---

## 4. 런타임 종류

### containerd

Kubernetes 환경에서 가장 널리 사용되는 런타임입니다. Docker Engine 내부에서도 사용됩니다.

```bash
# 설치 후 설정 파일 위치
/etc/containerd/config.toml

# 기본 설정 생성
containerd config default | sudo tee /etc/containerd/config.toml

# CRI 플러그인 활성화 확인 (disabled_plugins에 "cri" 없어야 함)
grep disabled_plugins /etc/containerd/config.toml
```

#### systemd cgroup 드라이버 설정

```toml
# containerd 2.x
[plugins.'io.containerd.cri.v1.runtime'.containerd.runtimes.runc]
  [plugins.'io.containerd.cri.v1.runtime'.containerd.runtimes.runc.options]
    SystemdCgroup = true

# containerd 1.x
[plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc]
  [plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc.options]
    SystemdCgroup = true
```

```bash
sudo systemctl restart containerd
```

#### sandbox(pause) 이미지 변경

```toml
# containerd 2.x
[plugins.'io.containerd.cri.v1.images'.pinned_images]
  sandbox = "registry.k8s.io/pause:3.10"

# containerd 1.x
[plugins."io.containerd.grpc.v1.cri"]
  sandbox_image = "registry.k8s.io/pause:3.10"
```

- CRI 소켓: `/run/containerd/containerd.sock`

### CRI-O

Kubernetes 전용으로 설계된 경량 런타임입니다. Red Hat 계열(OpenShift)에서 주로 사용합니다.

```bash
# 설정 파일
/etc/crio/crio.conf
/etc/crio/crio.conf.d/  # drop-in 디렉토리
```

#### cgroup 드라이버 설정 (cgroupfs로 변경 시)

```toml
# /etc/crio/crio.conf.d/02-cgroup-manager.conf
[crio.runtime]
conmon_cgroup = "pod"
cgroup_manager = "cgroupfs"
```

🟡 cgroupfs 사용 시 `conmon_cgroup = "pod"` 함께 설정 필요합니다.

```bash
# cgroup 드라이버 변경은 재시작해야 반영
sudo systemctl restart crio
```

#### sandbox 이미지 변경

```toml
[crio.image]
pause_image = "registry.k8s.io/pause:3.10"
```

```bash
# pause_image 변경은 reload로 반영 (재시작 불필요)
sudo systemctl reload crio
```

- CRI 소켓: `/var/run/crio/crio.sock`

### Docker Engine (cri-dockerd)

v1.24 이후 직접 지원이 제거됐습니다. `cri-dockerd` 어댑터를 통해 사용 가능합니다.

```bash
# 설치 순서
# 1. Docker Engine 설치
# 2. cri-dockerd 설치 (https://github.com/Mirantis/cri-dockerd)
```

- CRI 소켓: `/run/cri-dockerd.sock`

### Mirantis Container Runtime (MCR)

구 Docker Enterprise Edition의 상용 후속 제품입니다. `cri-dockerd` 컴포넌트를 포함합니다.

- CRI 소켓: `cri-docker.socket` systemd unit으로 확인

[⬆ 목차로 돌아가기](#목차)

---

## 5. 사전 설정

Kubernetes 노드 공통 사전 설정입니다.

```bash
# IPv4 패킷 포워딩 활성화
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.ipv4.ip_forward = 1
EOF
sudo sysctl --system

# 확인
sysctl net.ipv4.ip_forward
# 출력: net.ipv4.ip_forward = 1
```

[⬆ 목차로 돌아가기](#목차)

---

## 6. 런타임 비교

| 항목            | containerd                        | CRI-O                     | Docker + cri-dockerd     |
|-----------------|-----------------------------------|---------------------------|--------------------------|
| 주요 사용처     | 범용 (EKS, GKE, AKS)              | OpenShift, RHEL 계열      | 레거시 환경 마이그레이션 |
| 경량성          | ★★★★☆                             | ★★★★★                     | ★★★☆☆                    |
| Kubernetes 전용 | 아니오 (Docker 내장)              | 예                        | 아니오                   |
| cgroup 기본값   | cgroupfs (설정 필요)              | systemd                   | v1 cgroupfs / v2 systemd |
| CRI 소켓        | `/run/containerd/containerd.sock` | `/var/run/crio/crio.sock` | `/run/cri-dockerd.sock`  |
| 공식 권장       | ✅                                | ✅                        | 🟡 어댑터 필요           |

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- Kubernetes Docs: [kubernetes.io/docs/setup/production-environment/container-runtimes](https://kubernetes.io/docs/setup/production-environment/container-runtimes/) — ★★★☆☆
- containerd: [containerd.io/docs/getting-started](https://containerd.io/docs/getting-started/) — ★★★☆☆
- CRI-O: [cri-o.io](https://cri-o.io/) — ★★★☆☆
- cri-dockerd: [github.com/Mirantis/cri-dockerd](https://github.com/Mirantis/cri-dockerd) — ★★★☆☆
- containerd CRI 설정: [github.com/containerd/containerd/docs/cri/config.md](https://github.com/containerd/containerd/blob/main/docs/cri/config.md) — ★★★☆☆
- dockerd 기본 cgroup 드라이버: [docs.docker.com/reference/cli/dockerd](https://docs.docker.com/reference/cli/dockerd/) — ★★★☆☆

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-05-26

**마지막 업데이트**: 2026-12-22

© 2026 siasia86. Licensed under CC BY 4.0.
