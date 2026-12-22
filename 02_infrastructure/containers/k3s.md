# k3s
<!-- reference: _reference/kubernetes_official_notes.md -->

## 목차

| 섹션                                                                                             |
|--------------------------------------------------------------------------------------------------|
| [1. 개요](#1-개요) / [2. 아키텍처](#2-아키텍처) / [3. 핵심 개념](#3-핵심-개념)                   |
| [4. 설치](#4-설치) / [5. 주요 명령어](#5-주요-명령어) / [6. 네트워킹](#6-네트워킹)               |
| [7. 스토리지](#7-스토리지) / [8. 멀티 노드 클러스터](#8-멀티-노드-클러스터) / [9. Tips](#9-tips) |

---

## 1. 개요

k3s는 Rancher Labs(SUSE)가 개발한 경량 Kubernetes 배포판입니다. 단일 바이너리(~70MB)로 제공되며, 엣지/IoT/온프레미스 환경에 적합합니다.

```
┌──────────────────────────────────────────────────────────────────┐
│                     k3s vs k8s                                   │
│                                                                  │
│  k8s: etcd + kube-apiserver + kube-scheduler + ...               │
│  k3s: All-in-one single binary                                   │
│       SQLite (default) or etcd/PostgreSQL/MySQL                  │
│       Flannel CNI + Traefik Ingress + CoreDNS built-in           │
└──────────────────────────────────────────────────────────────────┘
```

- 표준 Kubernetes API 100% 호환
- 최소 사양: 서버 2코어·2GB RAM, 에이전트 1코어·512MB RAM
- 제거된 컴포넌트: 클라우드 프로바이더 드라이버, 레거시 API, alpha 기능

[⬆ 목차로 돌아가기](#목차)

---

## 2. 아키텍처

```
┌─────────────────────────────────────────────────────────────────┐
│                      k3s Architecture                           │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │                    Server (Control Plane)                │   │
│  │  kube-apiserver + kube-scheduler + kube-controller       │   │
│  │  + SQLite/etcd + Flannel + CoreDNS + Traefik             │   │
│  └──────────────────────────────────────────────────────────┘   │
│                            │                                    │
│              ┌─────────────┴─────────────┐                      │
│              v                           v                      │
│  ┌───────────────────┐       ┌───────────────────┐              │
│  │   Agent (Worker)  │       │   Agent (Worker)  │              │
│  │  kubelet + kube-  │       │  kubelet + kube-  │              │
│  │  proxy + Flannel  │       │  proxy + Flannel  │              │
│  └───────────────────┘       └───────────────────┘              │
└─────────────────────────────────────────────────────────────────┘
```

| 컴포넌트   | 설명                                        |
|------------|---------------------------------------------|
| k3s server | Control Plane + 내장 컴포넌트 통합 프로세스 |
| k3s agent  | Worker 노드 프로세스 (kubelet + kube-proxy) |
| SQLite     | 기본 데이터스토어 (단일 노드용)             |
| Flannel    | 기본 CNI (VXLAN)                            |
| Traefik    | 기본 Ingress Controller                     |
| local-path | 기본 StorageClass (hostPath 기반)           |

[⬆ 목차로 돌아가기](#목차)

---

## 3. 핵심 개념

| 개념            | k8s            | k3s                            |
|-----------------|----------------|--------------------------------|
| 데이터스토어    | etcd (필수)    | SQLite (기본) / etcd 선택 가능 |
| CNI             | 별도 설치      | Flannel 내장                   |
| Ingress         | 별도 설치      | Traefik 내장                   |
| StorageClass    | 별도 설치      | local-path-provisioner 내장    |
| 설치 방법       | kubeadm 등     | 단일 스크립트                  |
| kubeconfig 위치 | ~/.kube/config | /etc/rancher/k3s/k3s.yaml      |

[⬆ 목차로 돌아가기](#목차)

---

## 4. 설치

### Server (Control Plane) 설치

```bash
# 기본 설치 (최신 stable)
curl -sfL https://get.k3s.io | sh -

# 특정 버전 설치
curl -sfL https://get.k3s.io | INSTALL_K3S_VERSION=v1.37.2+k3s1 sh -

# Traefik 비활성화 (다른 Ingress 컨트롤러 사용 시, 모든 server 노드에 지정)
curl -sfL https://get.k3s.io | sh -s - --disable traefik

# 외부 데이터스토어 (HA 구성용)
curl -sfL https://get.k3s.io | sh -s - \
  --datastore-endpoint="postgres://k3s:<DB_PASSWORD>@192.0.2.1:5432/k3s"
```

명령 인자에 넣은 DB 비밀번호는 쉘 기록과 프로세스 목록에 남습니다. 운영에서는 `datastore-endpoint` 값을 권한을 제한한(`chmod 600`) `/etc/rancher/k3s/config.yaml`에 두는 방식을 권장합니다(9절의 설정 파일 예시 참고).

### Agent (Worker) 노드 추가

```bash
# Server에서 토큰 확인
sudo cat /var/lib/rancher/k3s/server/node-token

# Agent 노드에서 실행
curl -sfL https://get.k3s.io | K3S_URL=https://<SERVER_IP>:6443 \
  K3S_TOKEN=<NODE_TOKEN> sh -
```

### kubeconfig 설정

```bash
# root 외 사용자 접근
mkdir -p ~/.kube
sudo cp -i /etc/rancher/k3s/k3s.yaml ~/.kube/config   # 기존 config가 있으면 덮어쓰기 전에 물음
sudo chown $(id -u):$(id -g) ~/.kube/config
chmod 600 ~/.kube/config
# k3s에 딸린 kubectl은 KUBECONFIG가 없으면 /etc/rancher/k3s/k3s.yaml(root 전용)을 읽으므로 복사본을 지정
export KUBECONFIG=~/.kube/config
```

### 제거

```bash
# Server 제거
/usr/local/bin/k3s-uninstall.sh

# Agent 제거
/usr/local/bin/k3s-agent-uninstall.sh
```

[⬆ 목차로 돌아가기](#목차)

---

## 5. 주요 명령어

k3s는 kubectl을 내장하고 있어 `k3s kubectl` 또는 `kubectl`(kubeconfig 설정 후) 모두 사용 가능합니다.

```bash
# 노드 상태 확인
kubectl get nodes -o wide

# 전체 파드 확인
kubectl get pods -A

# k3s 서비스 상태
sudo systemctl status k3s
sudo systemctl status k3s-agent

# 로그 확인
sudo journalctl -u k3s -f
sudo journalctl -u k3s-agent -f

# 내장 컴포넌트 확인
kubectl get pods -n kube-system

# 클러스터 정보
kubectl cluster-info
kubectl get nodes --show-labels
```

[⬆ 목차로 돌아가기](#목차)

---

## 6. 네트워킹

### Flannel CNI

```bash
# Flannel 백엔드 변경 (설치 시 옵션)
curl -sfL https://get.k3s.io | sh -s - \
  --flannel-backend=wireguard-native   # 암호화 터널

# 기본 백엔드: vxlan
# 옵션: vxlan, wireguard-native, host-gw, none(CNI 직접 설치)
```

### Traefik Ingress

```yaml
# Ingress 예시
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: my-app
  annotations:
    traefik.ingress.kubernetes.io/router.entrypoints: web
spec:
  rules:
    - host: app.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: my-app-svc
                port:
                  number: 80
```

### MetalLB (온프레미스 LoadBalancer)

```bash
# k3s 기본 ServiceLB(klipper) 비활성화 후 MetalLB 사용
curl -sfL https://get.k3s.io | sh -s - --disable servicelb

kubectl apply -f https://raw.githubusercontent.com/metallb/metallb/v0.16.2/config/manifests/metallb-native.yaml
# 설치만으로는 외부 IP가 배정되지 않음: IPAddressPool과 L2Advertisement(또는 BGP 설정)를 만들어야 함
```

[⬆ 목차로 돌아가기](#목차)

---

## 7. 스토리지

### local-path-provisioner (기본)

```yaml
# PVC 예시 (기본 StorageClass 사용)
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: my-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 10Gi
  # storageClassName 생략 시 local-path 사용
```

```bash
# 기본 StorageClass 확인
kubectl get storageclass

# 데이터 저장 경로 (기본값)
ls /var/lib/rancher/k3s/storage/
```

### Longhorn (분산 스토리지)

```bash
# Longhorn 설치 (멀티 노드 환경)
# 설치 전: 모든 노드에 open-iscsi 필요 (Ubuntu: sudo apt install -y open-iscsi)
kubectl apply -f https://raw.githubusercontent.com/longhorn/longhorn/v1.12.2/deploy/longhorn.yaml

# longhorn StorageClass는 Longhorn Pod가 뜬 뒤 생김: 아래 명령에 나온 뒤에 진행
kubectl get storageclass longhorn
# 기본 StorageClass 변경
kubectl patch storageclass local-path -p '{"metadata":{"annotations":{"storageclass.kubernetes.io/is-default-class":"false"}}}'
kubectl patch storageclass longhorn -p '{"metadata":{"annotations":{"storageclass.kubernetes.io/is-default-class":"true"}}}'
# k3s를 재시작하면 내장 local-storage 매니페스트가 다시 적용돼 local-path도 다시 default가 됨
# 유지하려면 local-path PVC를 쓰지 않는 상태에서 config.yaml의 disable에 local-storage를 추가(모든 server 노드)
```

[⬆ 목차로 돌아가기](#목차)

---

## 8. 멀티 노드 클러스터

### HA 구성 (임베디드 etcd)

```bash
# 첫 번째 Server 노드 (클러스터 초기화)
curl -sfL https://get.k3s.io | sh -s - \
  --cluster-init \
  --tls-san <LOAD_BALANCER_IP>

# 두 번째, 세 번째 Server 노드
curl -sfL https://get.k3s.io | sh -s - \
  --server https://<FIRST_SERVER_IP>:6443 \
  --token <NODE_TOKEN> \
  --tls-san <LOAD_BALANCER_IP>

# Worker 노드
curl -sfL https://get.k3s.io | K3S_URL=https://<LOAD_BALANCER_IP>:6443 \
  K3S_TOKEN=<NODE_TOKEN> sh -
```

### 노드 구성 확인

```bash
kubectl get nodes -o wide
# NAME       STATUS   ROLES                AGE
# server-1   Ready    control-plane,etcd   10m
# server-2   Ready    control-plane,etcd   8m
# server-3   Ready    control-plane,etcd   6m
# worker-1   Ready    <none>               4m
```

- k3s v1.34.1+k3s1부터 `node-role.kubernetes.io/master` 라벨을 붙이지 않으므로 ROLES에 `master`가 나오지 않습니다. 그 이전 버전에서는 `control-plane,etcd,master`로 보입니다.

[⬆ 목차로 돌아가기](#목차)

---

## 9. Tips

### 자주 쓰는 패턴

```bash
# 특정 노드에 파드 스케줄링 방지
kubectl taint nodes <NODE_NAME> key=value:NoSchedule

# 노드 레이블 추가 (nodeSelector 활용)
kubectl label nodes <NODE_NAME> role=worker

# k3s 설정 파일로 관리 (/etc/rancher/k3s/config.yaml)
# 설치 후 옵션을 파일로 관리 가능
cat /etc/rancher/k3s/config.yaml
```

```yaml
# /etc/rancher/k3s/config.yaml 예시
disable:
  - traefik
tls-san:
  - 192.0.2.1
  - k3s.example.com
node-label:
  - "role=master"
# 외부 데이터스토어를 쓸 때 (--datastore-endpoint 대신, 설치 전에 이 파일에 적음)
# datastore-endpoint: "postgres://k3s:<DB_PASSWORD>@192.0.2.1:5432/k3s"
```

```bash
# 이미지 사전 로드 (에어갭 환경)
sudo k3s ctr images import my-image.tar

# 클러스터 백업 (SQLite) — 공식 문서: db 디렉터리 전체 + 서버 토큰 파일
sudo cp -a /var/lib/rancher/k3s/server/db ~/k3s-backup-db
sudo cp -a /var/lib/rancher/k3s/server/token ~/k3s-backup-token

# 클러스터 백업 (etcd) — 복원에는 server/token 값도 필요하므로 함께 보관
sudo k3s etcd-snapshot save --name k3s-snapshot
```

### 서비스 서버로 둘 때

단일 노드를 사내 서비스용으로 둘 때 확인하는 항목입니다.

**열린 포트.** 6443(API)·10250(kubelet)·8472/udp(Flannel VXLAN)는 노드 사이에서만 필요합니다. 바깥에서 443만 쓰면 네트워크 방화벽(보안 그룹 등)에서 443만 허용하고, **다른 서버에서** 22·80·6443·10250·NodePort(30000~32767)가 막히는지 확인합니다. ServiceLB와 NodePort는 iptables 규칙으로 트래픽을 넘기므로 호스트 방화벽 설정만 보고 막혔다고 판단하지 않습니다. k3s 공식 문서는 `ufw`를 끄도록 권하며, 켜 두면 6443과 Pod(`10.42.0.0/16`)·Service(`10.43.0.0/16`) 대역 허용이 필요합니다.

**Secret 저장 암호화.** 처음 설치할 때 켭니다. 이미 설치한 서버는 설정을 더한 뒤 다시 시작해야 합니다.

```yaml
# /etc/rancher/k3s/config.yaml
secrets-encryption: true
```

```bash
sudo k3s secrets-encrypt status      # Encryption Status: Enabled
```

**사설 레지스트리와 사설 CA.** `/etc/rancher/k3s/registries.yaml`에 적고 k3s를 다시 시작합니다. 이미지를 받는 모든 노드에 둡니다.

```yaml
# /etc/rancher/k3s/registries.yaml
mirrors:
  registry.example.com:
    endpoint:
      - "https://registry.example.com"
configs:
  registry.example.com:
    tls:
      ca_file: /etc/rancher/k3s/registry-ca.crt
```

**`kubectl apply`의 변경 판정.** 자동화 도구가 `configured` 출력으로 변경 여부를 정할 때, Secret에 `stringData`를 쓰면 값이 같아도 매번 `configured`가 나온 관찰이 있습니다(v1.37.4+k3s1). `data`(base64)를 쓰면 `unchanged`였습니다. 큰 정의는 `kubectl diff -f <파일>`로 먼저 비교합니다(차이가 있으면 종료 코드 1).

### 주의사항

🟡 단일 노드 SQLite 구성은 HA가 아닙니다. 프로덕션에서는 임베디드 etcd 또는 외부 데이터스토어를 사용합니다.

🟡 `/etc/rancher/k3s/k3s.yaml`은 클러스터 admin 자격증명을 포함합니다. 권한을 `600`으로 유지합니다.

🟡 k3s 업그레이드 전 etcd 스냅샷 또는 DB 백업을 먼저 수행합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 함께 보기

- [kind](./kind.md) — 시험·CI용 로컬 클러스터와의 차이

---

## 참고 자료

- k3s Documentation: [docs.k3s.io](https://docs.k3s.io/) — ★★★☆☆
- k3s GitHub: [github.com/k3s-io/k3s](https://github.com/k3s-io/k3s) — ★★★☆☆
- k3s Requirements: [docs.k3s.io/installation/requirements](https://docs.k3s.io/installation/requirements) — ★★★☆☆
- k3s Networking Services (Traefik 비활성화): [docs.k3s.io/networking/networking-services](https://docs.k3s.io/networking/networking-services) — ★★★☆☆
- k3s Backup and Restore: [docs.k3s.io/datastore/backup-restore](https://docs.k3s.io/datastore/backup-restore) — ★★★☆☆ (확인일 2026-11-16)
- k3s Secrets Encryption: [docs.k3s.io/security/secrets-encryption](https://docs.k3s.io/security/secrets-encryption) — ★★★☆☆ (확인일 2026-12-22)
- k3s Private Registry: [docs.k3s.io/installation/private-registry](https://docs.k3s.io/installation/private-registry) — ★★★☆☆ (확인일 2026-12-22)
- Longhorn Releases (1.12 안정판): [github.com/longhorn/longhorn](https://github.com/longhorn/longhorn#releases) — ★★★☆☆ (확인일 2026-11-16)
- [kubernetes_basic.md](./kubernetes_basic.md)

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
