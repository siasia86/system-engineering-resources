# Prometheus + Grafana 설치 가이드

Prometheus, Node Exporter, Alertmanager, Grafana를 설치하고 설정 파일·알림 규칙·대시보드를 구성하는 절차를 정리합니다. 패키지·바이너리+systemd·Docker Compose·Kubernetes(Helm) 방식과 운영 팁, 트러블슈팅을 다룹니다.

아키텍처, 데이터 모델, PromQL, Alertmanager 라우팅, Grafana 개념, 장기 저장소, 카디널리티, 고가용성 같은 개념 설명은 [Prometheus & Grafana](prometheus_grafana_concepts.md) 문서에 있습니다.

## 목차

| 섹션                                                                                       |
|--------------------------------------------------------------------------------------------|
| [1. 개요](#1-개요)                                                                         |
| [2. Prometheus 설치](#2-prometheus-설치)                                                   |
| [3. Node Exporter 설치](#3-node-exporter-설치)                                             |
| [4. Grafana 설치](#4-grafana-설치)                                                         |
| [5. 대시보드 구성](#5-대시보드-구성)                                                       |
| [6. 알림 설정](#6-알림-설정)                                                               |
| [7. Docker Compose로 구성](#7-docker-compose로-구성)                                       |
| [8. Kubernetes로 구성 (kube-prometheus-stack)](#8-kubernetes로-구성-kube-prometheus-stack) |
| [9. 실무 팁](#9-실무-팁)                                                                   |
| [10. 트러블슈팅](#10-트러블슈팅)                                                           |

---

## 1. 개요

### 모니터링 스택 구조

```text
┌─────────────┐   scrape   ┌──────────────┐   query   ┌─────────────┐
│ Node        │ <───────── │  Prometheus  │ <───────  │   Grafana   │
│ Exporter    │            │  (TSDB)      │           │ (dashboard) │
└─────────────┘            └──────┬───────┘           └─────────────┘
                                  │ alert
                           ┌──────▼───────┐
                           │ Alertmanager │
                           └──────────────┘
```

### 컴포넌트 역할

| 컴포넌트      | 포트 | 역할                          |
|---------------|------|-------------------------------|
| Prometheus    | 9090 | 메트릭 수집 및 저장 (TSDB)    |
| Node Exporter | 9100 | 호스트 시스템 메트릭 노출     |
| Grafana       | 3000 | 메트릭 시각화 및 대시보드     |
| Alertmanager  | 9093 | 알림 라우팅 (Slack, Email 등) |

### 이 문서의 기준 버전 (확인일 2026-12-14)

| 컴포넌트              | 버전   | 확인 위치                                            |
|-----------------------|--------|------------------------------------------------------|
| Prometheus            | 3.17.0 | prometheus.io/download (LTS 계열: 3.13.7)            |
| Alertmanager          | 0.35.1 | prometheus.io/download                               |
| Node Exporter         | 1.13.1 | prometheus.io/download                               |
| Blackbox Exporter     | 0.30.0 | prometheus.io/download                               |
| Grafana               | 13.4.0 | github.com/grafana/grafana/releases                  |
| kube-prometheus-stack | 96.2.1 | github.com/prometheus-community/helm-charts/releases |

- 버전은 계속 바뀌므로 설치 전에 위 위치에서 다시 확인하고, 운영 환경에서는 이미지 태그·바이너리 버전을 고정합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 2. Prometheus 설치

### 2-1. Ubuntu (APT)

```bash
sudo apt update
sudo apt install prometheus -y
sudo systemctl enable --now prometheus
```

- 배포판 저장소의 `prometheus` 패키지는 공식 최신 버전보다 늦을 수 있습니다. 설치 후 `prometheus --version`으로 버전을 확인하고, 최신 기능이 필요하면 2-2 바이너리 설치를 씁니다.

### 2-2. 바이너리 설치 (최신 버전)

```bash
# 최신 버전 확인: https://prometheus.io/download/
PROM_VERSION="3.17.0"
wget https://github.com/prometheus/prometheus/releases/download/v${PROM_VERSION}/prometheus-${PROM_VERSION}.linux-amd64.tar.gz
tar xzf prometheus-${PROM_VERSION}.linux-amd64.tar.gz
sudo mv prometheus-${PROM_VERSION}.linux-amd64/prometheus /usr/local/bin/
sudo mv prometheus-${PROM_VERSION}.linux-amd64/promtool   /usr/local/bin/

# 서비스 계정과 디렉토리
sudo useradd -rs /bin/false prometheus
sudo mkdir -p /etc/prometheus/rules /var/lib/prometheus
sudo mv prometheus-${PROM_VERSION}.linux-amd64/prometheus.yml /etc/prometheus/

# systemd 서비스
sudo tee /etc/systemd/system/prometheus.service << 'EOF'
[Unit]
Description=Prometheus
After=network.target

[Service]
User=prometheus
ExecStart=/usr/local/bin/prometheus \
    --config.file=/etc/prometheus/prometheus.yml \
    --storage.tsdb.path=/var/lib/prometheus \
    --storage.tsdb.retention.time=30d \
    --web.listen-address=0.0.0.0:9090
ExecReload=/bin/kill -HUP $MAINPID
Restart=always

[Install]
WantedBy=multi-user.target
EOF

sudo chown -R prometheus:prometheus /etc/prometheus /var/lib/prometheus
sudo systemctl daemon-reload
sudo systemctl enable --now prometheus
```

- `--web.listen-address=0.0.0.0:9090`은 모든 인터페이스에 인증 없이 노출합니다. 방화벽으로 접근을 제한하거나 2-4의 TLS·기본 인증을 적용합니다.

### 2-3. prometheus.yml 설정

```yaml
# /etc/prometheus/prometheus.yml
global:
  scrape_interval: 15s       # 기본 스크래핑 주기
  evaluation_interval: 15s   # 규칙 평가 주기

alerting:
  alertmanagers:
    - static_configs:
        - targets: ['localhost:9093']

rule_files:
  - /etc/prometheus/rules/*.yml

scrape_configs:
  # Prometheus 자체 모니터링
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  # Node Exporter (instance 레이블은 기본으로 __address__ 값이 됩니다)
  - job_name: 'node'
    static_configs:
      - targets:
          - '10.0.1.11:9100'
          - '10.0.1.12:9100'
          - '10.0.1.13:9100'

  # 애플리케이션 (job별 주기·경로·추가 레이블 지정)
  - job_name: 'my-app'
    metrics_path: '/metrics'
    scrape_interval: 30s
    static_configs:
      - targets: ['my-app:8080']
        labels:
          env: production

  # Kubernetes Pod 자동 발견 (prometheus.io/* 어노테이션 관례)
  - job_name: 'kubernetes-pods'
    kubernetes_sd_configs:
      - role: pod
    relabel_configs:
      - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
        action: keep
        regex: "true"
      - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_path]
        action: replace
        target_label: __metrics_path__
        regex: (.+)
      - source_labels: [__address__, __meta_kubernetes_pod_annotation_prometheus_io_port]
        action: replace
        regex: ([^:]+)(?::\d+)?;(\d+)
        replacement: $1:$2
        target_label: __address__
      - source_labels: [__meta_kubernetes_namespace]
        target_label: namespace
      - source_labels: [__meta_kubernetes_pod_name]
        target_label: pod
```

```bash
# 설정 검증
promtool check config /etc/prometheus/prometheus.yml

# 설정 반영 (재시작 없이)
sudo systemctl reload prometheus        # ExecReload가 있는 경우
sudo kill -HUP $(pidof prometheus)      # 직접 신호 전송

# --web.enable-lifecycle로 실행한 경우 HTTP로 반영
curl -X POST http://localhost:9090/-/reload
```

- `kubernetes-pods` job은 Prometheus가 클러스터 안에서 Pod 조회 권한(RBAC)을 가진 경우에만 동작합니다. Prometheus Operator를 쓰면 이 job 대신 `ServiceMonitor`·`PodMonitor`를 씁니다(8절).

### 2-4. 웹 TLS·기본 인증 (선택)

Prometheus와 공식 Exporter는 `--web.config.file`로 TLS와 기본 인증을 설정할 수 있습니다. Prometheus 문서는 이 기능을 실험적(experimental)으로 표시합니다.

```yaml
# /etc/prometheus/web.yml
tls_server_config:
  cert_file: /etc/prometheus/tls/server.crt
  key_file: /etc/prometheus/tls/server.key
basic_auth_users:
  # 비밀번호는 bcrypt 해시로 저장합니다 (예: htpasswd -nBC 10 "" | tr -d ':\n' 로 생성)
  admin: <BCRYPT_HASH>
```

```bash
# 실행 옵션에 추가
--web.config.file=/etc/prometheus/web.yml

# 파일 검증 (promtool 지원 버전)
promtool check web-config /etc/prometheus/web.yml
```

- 웹 설정 파일은 요청마다 다시 읽으므로 인증서 교체 후 재시작이 필요 없습니다.
- 인증을 켜면 Grafana 데이터 소스와 다른 Prometheus의 스크래핑 설정에도 같은 인증 정보를 넣어야 합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 3. Node Exporter 설치

모니터링 대상 서버마다 설치합니다.

```bash
NODE_EXP_VERSION="1.13.1"
wget https://github.com/prometheus/node_exporter/releases/download/v${NODE_EXP_VERSION}/node_exporter-${NODE_EXP_VERSION}.linux-amd64.tar.gz
tar xzf node_exporter-${NODE_EXP_VERSION}.linux-amd64.tar.gz
sudo mv node_exporter-${NODE_EXP_VERSION}.linux-amd64/node_exporter /usr/local/bin/

sudo useradd -rs /bin/false node_exporter

sudo tee /etc/systemd/system/node_exporter.service << 'EOF'
[Unit]
Description=Node Exporter
After=network.target

[Service]
User=node_exporter
ExecStart=/usr/local/bin/node_exporter
Restart=always

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now node_exporter

# 메트릭 노출 확인
curl -s http://localhost:9100/metrics | head -5
```

[⬆ 목차로 돌아가기](#목차)

---

## 4. Grafana 설치

### 4-1. Ubuntu (공식 저장소)

```bash
sudo apt-get install -y apt-transport-https wget gnupg
sudo mkdir -p /etc/apt/keyrings
sudo wget -O /etc/apt/keyrings/grafana.asc https://apt.grafana.com/gpg-full.key
sudo chmod 644 /etc/apt/keyrings/grafana.asc

echo "deb [signed-by=/etc/apt/keyrings/grafana.asc] https://apt.grafana.com stable main" \
    | sudo tee -a /etc/apt/sources.list.d/grafana.list

sudo apt-get update
sudo apt-get install grafana -y
sudo systemctl enable --now grafana-server
```

### 4-2. Rocky Linux

```bash
sudo tee /etc/yum.repos.d/grafana.repo << 'EOF'
[grafana]
name=grafana
baseurl=https://rpm.grafana.com
repo_gpgcheck=1
enabled=1
gpgcheck=1
gpgkey=https://rpm.grafana.com/gpg.key
sslverify=1
EOF

sudo dnf install grafana -y
sudo systemctl enable --now grafana-server
```

### 4-3. 초기 접속

```text
URL: http://SERVER_IP:3000
초기 계정: admin / admin
→ 최초 로그인 시 패스워드 변경 화면이 나오며, 공식 문서 권고대로 바로 변경
```

[⬆ 목차로 돌아가기](#목차)

---

## 5. 대시보드 구성

### Prometheus 데이터 소스 추가

```text
Grafana → Connections → Data Sources → Add data source
→ Prometheus 선택
→ URL: http://localhost:9090
→ Save & Test
```

### 데이터 소스 프로비저닝

UI 대신 파일로 데이터 소스를 등록하면 Grafana를 다시 만들어도 같은 설정이 유지됩니다. 패키지 설치 기준 경로는 `/etc/grafana/provisioning/`입니다.

```yaml
# /etc/grafana/provisioning/datasources/prometheus.yaml
apiVersion: 1

datasources:
  - name: Prometheus
    type: prometheus
    url: http://localhost:9090   # Docker Compose에서는 http://prometheus:9090
    isDefault: true
    jsonData:
      timeInterval: 15s      # Prometheus scrape_interval과 맞춤
```

### 대시보드 프로비저닝

```yaml
# /etc/grafana/provisioning/dashboards/default.yaml
apiVersion: 1

providers:
  - name: 'default'
    orgId: 1
    folder: ''
    type: file
    disableDeletion: false
    updateIntervalSeconds: 30
    options:
      path: /etc/grafana/provisioning/dashboards   # 대시보드 JSON 파일을 두는 디렉토리
```

### 주요 PromQL 쿼리

```promql
# CPU 사용률 (%)
100 - (avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

# 메모리 사용률 (%)
(1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100

# 디스크 사용률 (%)
(1 - node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"}) * 100

# 네트워크 수신 (bytes/s)
rate(node_network_receive_bytes_total{device!="lo"}[5m])
```

쿼리 문법과 `rate()` 사용 규칙은 [개념 문서의 PromQL](prometheus_grafana_concepts.md#5-promql)을 참고합니다.

### 대시보드 임포트

```text
# grafana cli에는 대시보드 가져오기 명령이 없으므로 UI(또는 HTTP API)로 가져옵니다
Dashboards → New → Import → ID 입력(예: 1860) → Load → 데이터 소스 선택 → Import
```

| 대시보드                 | ID    | 용도                    |
|--------------------------|-------|-------------------------|
| Node Exporter Full       | 1860  | 서버 리소스 모니터링    |
| Prometheus 2.0 Overview  | 3662  | Prometheus 자체 상태    |
| Kubernetes Cluster       | 7249  | K8s 클러스터 개요       |
| Kubernetes Pod           | 6781  | Pod 상세 모니터링       |
| MySQL Overview           | 7362  | MySQL 모니터링          |
| Redis Dashboard          | 11835 | Redis 모니터링          |
| NGINX Ingress Controller | 9614  | Ingress 트래픽 모니터링 |

- 공개 대시보드는 작성자가 관리하므로 가져오기 전에 갤러리에서 최근 갱신일과 필요한 Exporter 버전을 확인합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 6. 알림 설정

규칙·라우팅의 의미는 [개념 문서의 알림 (Alertmanager)](prometheus_grafana_concepts.md#6-알림-alertmanager)을 참고합니다.

### alerting rules (노드)

```yaml
# /etc/prometheus/rules/node.yml
groups:
  - name: node_alerts
    rules:
      - alert: InstanceDown
        expr: up == 0
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "{{ $labels.job }}/{{ $labels.instance }} is down"

      - alert: HighCPU
        expr: 100 - (avg by(instance)(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100) > 80
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High CPU on {{ $labels.instance }}: {{ $value | printf \"%.1f\" }}%"

      - alert: LowDiskSpace
        expr: (1 - node_filesystem_avail_bytes{fstype!="tmpfs"} / node_filesystem_size_bytes{fstype!="tmpfs"}) * 100 > 85
        for: 10m
        labels:
          severity: critical
        annotations:
          summary: "Low disk on {{ $labels.instance }}: {{ $value | printf \"%.1f\" }}% used"
          description: "Disk usage is {{ $value | humanize }}% on {{ $labels.mountpoint }}."
```

### alerting rules (애플리케이션·Kubernetes)

```yaml
# /etc/prometheus/rules/app.yml
groups:
  - name: app_alerts
    interval: 1m
    rules:
      - alert: HighErrorRate
        expr: |
          sum(rate(http_requests_total{status=~"5.."}[5m])) /
          sum(rate(http_requests_total[5m])) * 100 > 5
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "High HTTP error rate"
          description: "Error rate is {{ $value | humanize }}%."

      - alert: PodCrashLooping
        expr: increase(kube_pod_container_status_restarts_total[1h]) > 5
        for: 0m
        labels:
          severity: critical
        annotations:
          summary: "Pod {{ $labels.namespace }}/{{ $labels.pod }} is crash looping"
```

```bash
# 규칙 파일 검증
promtool check rules /etc/prometheus/rules/*.yml
```

### Alertmanager (Slack 연동)

이 문서에는 Alertmanager의 패키지·바이너리 설치 절이 없습니다. 7절(Docker Compose)이나 8절(Helm)로 설치하거나 [다운로드 페이지](https://prometheus.io/download/)의 바이너리를 씁니다. 아래 `/etc/alertmanager/` 경로는 바이너리 설치를 가정한 예시입니다.

```yaml
# /etc/alertmanager/alertmanager.yml
global:
  slack_api_url: 'https://hooks.slack.com/services/<WEBHOOK_PATH>'
  resolve_timeout: 5m

route:
  group_by: ['alertname', 'severity']
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h
  receiver: 'slack-default'

  routes:
    - matchers:
        - severity="critical"
      receiver: 'slack-critical'
      repeat_interval: 1h

receivers:
  - name: 'slack-default'
    slack_configs:
      - channel: '#monitoring'
        title: '[{{ .Status | toUpper }}] {{ .GroupLabels.alertname }}'
        text: '{{ range .Alerts }}{{ .Annotations.summary }} {{ .Annotations.description }}{{ "\n" }}{{ end }}'
        send_resolved: true

  - name: 'slack-critical'
    slack_configs:
      - channel: '#alerts-critical'
        title: '[CRITICAL] {{ .GroupLabels.alertname }}'
        text: '{{ range .Alerts }}{{ .Annotations.summary }} {{ .Annotations.description }}{{ "\n" }}{{ end }}'
        send_resolved: true

inhibit_rules:
  - source_matchers:
      - severity="critical"
    target_matchers:
      - severity="warning"
    equal: ['alertname', 'instance']
```

```bash
# 설정 검증
amtool check-config /etc/alertmanager/alertmanager.yml
```

- Webhook URL은 비밀 정보입니다. Git에 커밋하지 말고 `slack_api_url_file`로 별도 파일에서 읽는 방식을 검토합니다.
- Slack 앱으로 만든 incoming webhook은 `channel` 값을 무시하고 webhook에 정해진 채널로 보냅니다. `#alerts-critical`처럼 채널을 나누려면 채널별 webhook을 만들어 receiver마다 `api_url`을 지정합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 7. Docker Compose로 구성

```yaml
# compose.yaml
services:
  prometheus:
    image: prom/prometheus:v3.17.0
    ports:
      - "127.0.0.1:9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - ./rules:/etc/prometheus/rules:ro
      - prometheus_data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.retention.time=30d'
      - '--web.enable-lifecycle'          # HTTP reload 허용 (외부 노출 시 제거 또는 접근 제한)
    restart: unless-stopped

  alertmanager:
    image: prom/alertmanager:v0.35.1
    ports:
      - "127.0.0.1:9093:9093"
    volumes:
      - ./alertmanager.yml:/etc/alertmanager/alertmanager.yml:ro
    restart: unless-stopped

  grafana:
    image: grafana/grafana:13.4.0
    ports:
      - "3000:3000"
    volumes:
      - grafana_data:/var/lib/grafana
      - ./grafana/provisioning:/etc/grafana/provisioning:ro
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=${GF_ADMIN_PASSWORD:?set GF_ADMIN_PASSWORD in .env}
      - GF_USERS_ALLOW_SIGN_UP=false
    restart: unless-stopped

  node_exporter:
    image: prom/node-exporter:v1.13.1
    ports:
      - "127.0.0.1:9100:9100"
    volumes:
      - /proc:/host/proc:ro
      - /sys:/host/sys:ro
      - /:/rootfs:ro
    command:
      - '--path.procfs=/host/proc'
      - '--path.sysfs=/host/sys'
      - '--path.rootfs=/rootfs'
      - '--collector.filesystem.mount-points-exclude=^/(sys|proc|dev|host|etc)($$|/)'
    restart: unless-stopped

volumes:
  prometheus_data:
  grafana_data:
```

```bash
# 같은 디렉토리의 .env 파일에 관리자 비밀번호를 둡니다 (Git에 커밋하지 않음)
echo 'GF_ADMIN_PASSWORD=<STRONG_PASSWORD>' > .env
chmod 600 .env

docker compose up -d
# Grafana: http://SERVER_IP:3000 (admin / .env의 비밀번호)
```

- 이 Compose의 `node_exporter`는 컨테이너 네트워크에서 실행되므로 `node_network_*` 값이 호스트가 아닌 컨테이너 인터페이스 값입니다. 호스트 지표가 필요하면 3절처럼 호스트에 직접 설치하거나 공식 README 방식(`--net=host --pid=host`, `/`를 `ro,rslave`로 마운트)을 씁니다.
- Compose 안에서 `prometheus.yml`의 Alertmanager 주소는 `alertmanager:9093`, Node Exporter 대상은 `node_exporter:9100`, Grafana 데이터 소스 URL은 `http://prometheus:9090`처럼 서비스 이름을 씁니다.
- `GF_SECURITY_ADMIN_PASSWORD`는 Grafana 데이터베이스가 처음 만들어질 때만 적용됩니다. 이후 변경은 UI나 `grafana cli admin reset-admin-password`로 합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 8. Kubernetes로 구성 (kube-prometheus-stack)

kube-prometheus-stack chart는 Prometheus Operator, Prometheus, Alertmanager, Grafana, kube-state-metrics, node_exporter와 기본 대시보드·알림 규칙을 함께 설치합니다.

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

# 버전 확인: helm search repo prometheus-community/kube-prometheus-stack --versions
```

설치하기 전에 아래 values 파일과 Grafana 관리자 Secret을 먼저 만듭니다.

```yaml
# values-monitoring.yaml
grafana:
  # 비밀번호는 values 파일에 직접 쓰지 않고 기존 Secret을 참조하는 방식을 권장합니다
  admin:
    existingSecret: grafana-admin
    userKey: admin-user
    passwordKey: admin-password
  persistence:
    enabled: true
    size: 10Gi

prometheus:
  prometheusSpec:
    retention: 30d
    storageSpec:
      volumeClaimTemplate:
        spec:
          storageClassName: gp3
          resources:
            requests:
              storage: 50Gi

alertmanager:
  alertmanagerSpec:
    storage:
      volumeClaimTemplate:
        spec:
          storageClassName: gp3
          resources:
            requests:
              storage: 5Gi
```

```bash
# Grafana 관리자 Secret 생성 (설치 전)
kubectl create namespace monitoring
kubectl -n monitoring create secret generic grafana-admin \
  --from-literal=admin-user=admin \
  --from-literal=admin-password='<STRONG_PASSWORD>'
```

values 파일과 Secret을 만든 뒤 설치합니다.

```bash
helm install kube-prometheus-stack prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --create-namespace \
  --version 96.2.1 \
  -f values-monitoring.yaml
```

- `storageClassName`은 클러스터에 있는 StorageClass 이름으로 바꿉니다(`gp3`는 AWS EBS 예시).
- chart의 major 버전이 바뀌면 CRD 갱신이 필요할 수 있으므로 업그레이드 전에 chart의 업그레이드 안내를 확인합니다.
- 애플리케이션 수집 대상은 `ServiceMonitor`로 추가합니다. 기본 설정에서는 chart의 release 레이블(`release: kube-prometheus-stack`)이 붙은 `ServiceMonitor`만 선택됩니다.

```yaml
# ServiceMonitor 예시
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: my-app
  namespace: monitoring
  labels:
    release: kube-prometheus-stack
spec:
  namespaceSelector:
    matchNames: ["default"]
  selector:
    matchLabels:
      app: my-app
  endpoints:
    - port: metrics        # Service의 포트 이름
      path: /metrics
      interval: 30s
```

[⬆ 목차로 돌아가기](#목차)

---

## 9. 실무 팁

### Tip 1: 데이터 보존 기간 설정

```bash
# 30일 보존 (기본 15일)
--storage.tsdb.retention.time=30d

# 용량 기준 보존 (할당 디스크의 80~85% 이하 권장)
--storage.tsdb.retention.size=50GB

# 현재 TSDB head 통계와 시계열이 많은 메트릭 확인
curl -s http://localhost:9090/api/v1/status/tsdb | jq '.data.headStats'
curl -s http://localhost:9090/api/v1/status/tsdb | jq '.data.seriesCountByMetricName'
```

### Tip 2: 스크랩 대상 동적 관리 (file_sd)

```yaml
# prometheus.yml
scrape_configs:
  - job_name: 'node'
    file_sd_configs:
      - files:
          - /etc/prometheus/targets/*.json
        refresh_interval: 30s
```

`/etc/prometheus/targets/servers.json` (JSON은 주석을 허용하지 않으므로 파일 이름은 블록 밖에 둡니다):

```json
[
  {
    "targets": ["10.0.1.11:9100", "10.0.1.12:9100"],
    "labels": {"env": "prod", "role": "web"}
  }
]
```

### Tip 3: Grafana 대시보드 백업

```bash
# 대시보드 JSON 내보내기 (UID는 대시보드 URL의 /d/<UID>/ 부분)
# 서비스 계정 토큰을 쓰면 관리자 비밀번호를 명령에 남기지 않아도 됩니다
curl -s -H "Authorization: Bearer ${GRAFANA_TOKEN}" \
    http://localhost:3000/api/dashboards/uid/<DASHBOARD_UID> \
    | jq '.dashboard' > dashboard_backup.json
```

### Tip 4: Blackbox Exporter로 외부 프로브

```yaml
# blackbox.yml
modules:
  http_2xx:
    prober: http
    timeout: 5s
    http:
      valid_http_versions: ["HTTP/1.1", "HTTP/2.0"]
      valid_status_codes: [200]
      follow_redirects: true
      tls_config:
        insecure_skip_verify: false

  tcp_connect:
    prober: tcp
    timeout: 5s
```

```yaml
# prometheus.yml - blackbox 스크래핑
- job_name: 'blackbox-http'
  metrics_path: /probe
  params:
    module: [http_2xx]
  static_configs:
    - targets:
        - https://app.example.com/health
        - https://api.example.com/health
  relabel_configs:
    - source_labels: [__address__]
      target_label: __param_target
    - source_labels: [__param_target]
      target_label: instance
    - target_label: __address__
      replacement: blackbox-exporter:9115
```

```promql
# 프로브 실패 대상
probe_success == 0

# TLS 인증서 만료까지 남은 일수
(probe_ssl_earliest_cert_expiry - time()) / 86400
```

[⬆ 목차로 돌아가기](#목차)

---

## 10. 트러블슈팅

| 증상                    | 원인                                | 해결 방법                                                                  |
|-------------------------|-------------------------------------|----------------------------------------------------------------------------|
| 대상 `DOWN` 상태        | Exporter 미실행 또는 방화벽         | `curl http://TARGET:9100/metrics` 확인                                     |
| Grafana 데이터 없음     | 데이터 소스 연결 실패               | Data Source → Test 확인                                                    |
| 알림 미발송             | Alertmanager 설정 오류              | `amtool check-config alertmanager.yml`                                     |
| 디스크 사용량 급증      | 보존 기간 과다                      | `retention.time` 또는 `retention.size` 조정                                |
| 메모리 사용량 급증      | 고카디널리티 레이블                 | TSDB 상태 API로 시계열 많은 메트릭 확인 후 `metric_relabel_configs`로 제거 |
| PromQL 쿼리 느림        | 범위 너무 넓음                      | 쿼리 범위 축소, recording rules 사용                                       |
| `ServiceMonitor` 무시됨 | Prometheus의 selector 레이블 불일치 | `release` 레이블과 네임스페이스 selector 확인                              |

```bash
# Prometheus 타겟 상태 확인
curl -s http://localhost:9090/api/v1/targets | jq '.data.activeTargets[] | {job: .labels.job, health, lastError}'

# 설정 검증
promtool check config /etc/prometheus/prometheus.yml
promtool check rules /etc/prometheus/rules/node.yml
```

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- Prometheus Documentation: [prometheus.io/docs](https://prometheus.io/docs/) — ★★★☆☆
- Prometheus Download (버전 확인): [prometheus.io/download](https://prometheus.io/download/) — ★★★☆☆ (확인일 2026-12-14)
- Prometheus HTTP API: [prometheus.io/docs/prometheus/latest/querying/api](https://prometheus.io/docs/prometheus/latest/querying/api/) — ★★★☆☆
- Prometheus HTTPS and Authentication: [prometheus.io/docs/prometheus/latest/configuration/https](https://prometheus.io/docs/prometheus/latest/configuration/https/) — ★★★☆☆ (확인일 2026-12-14)
- Prometheus Storage (보존 설정): [prometheus.io/docs/prometheus/latest/storage](https://prometheus.io/docs/prometheus/latest/storage/) — ★★★☆☆ (확인일 2026-12-14)
- Alertmanager Configuration: [prometheus.io/docs/alerting/latest/configuration](https://prometheus.io/docs/alerting/latest/configuration/) — ★★★☆☆
- Node Exporter: [github.com/prometheus/node_exporter](https://github.com/prometheus/node_exporter) — ★★★☆☆
- Grafana Documentation: [grafana.com/docs](https://grafana.com/docs/) — ★★★☆☆
- Grafana Sign in (초기 admin 비밀번호 변경 안내): [grafana.com/docs/grafana/latest/setup-grafana/sign-in-to-grafana](https://grafana.com/docs/grafana/latest/setup-grafana/sign-in-to-grafana/) — ★★★☆☆ (확인일 2026-12-21)
- Grafana Install on Debian/Ubuntu: [grafana.com/docs/grafana/latest/setup-grafana/installation/debian](https://grafana.com/docs/grafana/latest/setup-grafana/installation/debian/) — ★★★☆☆ (확인일 2026-12-14)
- Grafana Install on RHEL/Fedora: [grafana.com/docs/grafana/latest/setup-grafana/installation/redhat-rhel-fedora](https://grafana.com/docs/grafana/latest/setup-grafana/installation/redhat-rhel-fedora/) — ★★★☆☆ (확인일 2026-12-14)
- Grafana Releases: [github.com/grafana/grafana/releases](https://github.com/grafana/grafana/releases) — ★★★☆☆ (확인일 2026-12-14)
- Grafana Dashboard HTTP API: [grafana.com/docs/.../http-api/dashboard](https://grafana.com/docs/grafana/latest/developer-resources/api-reference/http-api/dashboard/) — ★★★☆☆
- Grafana CLI: [grafana.com/docs/grafana/latest/administration/cli](https://grafana.com/docs/grafana/latest/administration/cli/) — ★★★☆☆
- Grafana Dashboard Gallery: [grafana.com/grafana/dashboards](https://grafana.com/grafana/dashboards/) — ★★☆☆☆
- kube-prometheus-stack Releases: [github.com/prometheus-community/helm-charts/releases](https://github.com/prometheus-community/helm-charts/releases) — ★★★☆☆ (확인일 2026-12-14)

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-05-04

**마지막 업데이트**: 2026-12-22

© 2026 siasia86. Licensed under CC BY 4.0.
