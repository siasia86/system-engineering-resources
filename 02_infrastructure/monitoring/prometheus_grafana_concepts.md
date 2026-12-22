# Prometheus & Grafana
<!-- reference: _reference/prometheus_official_notes.md, _reference/grafana_official_notes.md -->

Prometheus와 Grafana로 메트릭 모니터링을 구성할 때 필요한 개념을 정리합니다. 아키텍처, 데이터 모델과 메트릭 유형, Pull 방식 수집, PromQL, recording·alerting rule, Alertmanager 라우팅, Grafana의 데이터 소스·대시보드·변수·알림, 장기 저장소, 카디널리티, 고가용성, 보안 기본을 다룹니다.

설치 명령, 설정 파일 전체 예시, systemd·패키지·Docker Compose·Helm 절차는 [Prometheus + Grafana 설치 가이드](prometheus_grafana_install.md)에 있습니다. 이 문서는 "왜 그렇게 동작하는가"를, 설치 가이드는 "어떻게 설치하고 운영하는가"를 맡습니다.

## 목차

| 섹션                                                         |
|--------------------------------------------------------------|
| [1. 개요](#1-개요)                                           |
| [2. 아키텍처](#2-아키텍처)                                   |
| [3. Prometheus 핵심 개념](#3-prometheus-핵심-개념)           |
| [4. 설치](#4-설치)                                           |
| [5. PromQL](#5-promql)                                       |
| [6. 알림 (Alertmanager)](#6-알림-alertmanager)               |
| [7. Grafana 대시보드](#7-grafana-대시보드)                   |
| [8. Exporter](#8-exporter)                                   |
| [9. K8s 모니터링](#9-k8s-모니터링)                           |
| [10. Tips](#10-tips)                                         |
| [11. 보존 기간과 장기 저장소](#11-보존-기간과-장기-저장소)   |
| [12. 카디널리티와 레이블 설계](#12-카디널리티와-레이블-설계) |
| [13. 고가용성 (HA)](#13-고가용성-ha)                         |
| [14. 보안 기본](#14-보안-기본)                               |

---

## 1. 개요

Prometheus는 오픈소스 시스템 모니터링·알림 도구이며, 메트릭을 시계열(time series) 데이터로 수집하고 저장합니다. Grafana는 Prometheus를 포함한 여러 데이터 소스의 메트릭·로그·트레이스를 조회하고 시각화하며 알림을 보내는 도구입니다.

```text
┌─────────────────────────────────────────────────────────────────────┐
│                  Monitoring Stack                                   │
│                                                                     │
│  Targets ──> Prometheus (collect/store) ──> Grafana (visualize)     │
│                    │                                                │
│                    └──> Alertmanager ──> Slack/PagerDuty            │
└─────────────────────────────────────────────────────────────────────┘
```

- **Pull 방식**: Prometheus가 주기적으로 대상의 `/metrics` 엔드포인트를 스크래핑합니다.
- **시계열 DB**: 메트릭 이름과 레이블로 식별되는 시계열을 로컬 TSDB에 저장합니다.
- **PromQL**: 시계열을 선택·집계·연산하는 쿼리 언어입니다. 대시보드, recording rule, alerting rule이 모두 PromQL을 씁니다.
- **역할 분리**: 수집·저장·규칙 평가는 Prometheus, 알림 묶기·라우팅·억제는 Alertmanager, 시각화는 Grafana가 맡습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 2. 아키텍처

```text
┌─────────────────────────────────────────────────────────────────┐
│                      Prometheus Stack                           │
│                                                                 │
│  ┌──────────────┐  scrape  ┌──────────────────────────────┐     │
│  │  Prometheus  │ <─────── │  Targets (/metrics)          │     │
│  │  Server      │          │  - Node Exporter             │     │
│  │              │          │  - App (instrumented)        │     │
│  │  TSDB        │          │  - MySQL Exporter            │     │
│  └──────────────┘          └──────────────────────────────┘     │
│         │   ^                                                   │
│         │   └── Service Discovery (static, file, k8s, cloud)    │
│         │                                                       │
│         ├──> Alertmanager ──> Slack / PagerDuty / Email         │
│         ├──> Remote Write ──> Long-term storage (Thanos, ...)   │
│         └──> Grafana ──> Dashboard / Alert                      │
└─────────────────────────────────────────────────────────────────┘
```

| 구성 요소             | 역할                                                                 |
|-----------------------|----------------------------------------------------------------------|
| Prometheus server     | 대상 발견, 스크래핑, TSDB 저장, PromQL 처리, 규칙 평가               |
| Exporter              | Prometheus 형식을 직접 내지 못하는 시스템의 상태를 `/metrics`로 노출 |
| 클라이언트 라이브러리 | 애플리케이션 코드 안에서 메트릭을 정의하고 노출(계측)                |
| Pushgateway           | 짧게 끝나는 배치 작업이 결과를 push해 두는 중간 저장소               |
| Service Discovery     | 정적 목록, 파일, Kubernetes, 클라우드 API 등에서 대상 목록을 얻음    |
| Alertmanager          | Prometheus가 보낸 알림을 묶고(grouping) 억제·침묵 후 수신자로 전달   |
| Grafana               | PromQL로 데이터를 조회해 대시보드로 시각화, 자체 알림 기능 제공      |

### Pull 모델

- Prometheus가 정해진 주기(`scrape_interval`)로 대상에 HTTP 요청을 보내 메트릭을 가져옵니다.
- 스크래핑이 실패하면 자동 메트릭 `up`이 `0`이 됩니다. 따라서 "대상이 응답하지 않음"을 별도 heartbeat 없이 감지할 수 있습니다.
- 대상 목록은 Prometheus 쪽 설정과 서비스 디스커버리가 관리하므로, 모니터링 대상이 수집 서버 주소를 알 필요가 없습니다.
- Push가 필요한 경우(짧은 배치 작업)는 Pushgateway를 씁니다. Pushgateway는 서비스 단위가 아닌 작업 단위 결과에 한정해 쓰는 것이 권장되며, 일반 서비스 메트릭을 Pushgateway로 모으면 `up` 기반 장애 감지가 사라지고 Pushgateway가 단일 장애 지점이 됩니다.

### Agent 모드와 Remote Write

- Prometheus는 수집한 샘플을 Remote Write 형식으로 외부 저장소에 보낼 수 있고, Remote Read로 다시 읽을 수 있습니다. Remote Read 프로토콜은 아직 안정 API로 간주되지 않습니다.
- Agent 모드는 로컬 쿼리·규칙 평가 없이 스크래핑과 Remote Write만 수행하는 경량 실행 방식입니다. 중앙 저장소로 메트릭을 전달만 하는 엣지·클러스터 수집기에 적합합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 3. Prometheus 핵심 개념

### 데이터 모델

시계열 하나는 **메트릭 이름 + 레이블 집합**으로 식별되고, 각 샘플은 **타임스탬프 + 값**입니다. 같은 메트릭 이름이라도 레이블 값 조합이 다르면 서로 다른 시계열입니다.

```text
<metric name>{<label name>="<label value>", ...}  <value>  [<timestamp>]

http_requests_total{method="GET", status="200", path="/api/users"} 1234
```

| 용어     | 설명                                                                 |
|----------|----------------------------------------------------------------------|
| Sample   | 한 시점의 값(float64 또는 native histogram)과 밀리초 단위 타임스탬프 |
| Target   | 스크래핑 대상 엔드포인트 하나 (예: `192.0.2.10:9100`)                |
| Job      | 같은 목적의 대상 묶음. 자동 레이블 `job`이 붙음                      |
| Instance | 대상 하나. 자동 레이블 `instance`(기본값은 `<host>:<port>`)가 붙음   |
| `up`     | 스크래핑 성공 시 `1`, 실패 시 `0`인 자동 생성 시계열                 |

### 메트릭 유형

| 유형      | 설명                                                                 | 예시                    |
|-----------|----------------------------------------------------------------------|-------------------------|
| Counter   | 단조 증가 값 (재시작 시 0으로 리셋). 감소할 수 있는 값에는 쓰지 않음 | HTTP 요청 수, 오류 수   |
| Gauge     | 임의로 증감하는 현재 값                                              | CPU 온도, 메모리 사용량 |
| Histogram | 관측값을 버킷별로 세고 합계·개수를 함께 기록. 서버에서 분위수 계산   | 응답 시간, 요청 크기    |
| Summary   | 관측값의 합계·개수와 함께 클라이언트가 슬라이딩 윈도우 분위수를 계산 | 응답 시간 p50/p95/p99   |

- **Counter**는 값 자체보다 증가율이 의미가 있으므로 `rate()`·`increase()`로 조회합니다.
- **Classic histogram**은 `_bucket{le="..."}`, `_sum`, `_count` 시계열로 노출됩니다. 버킷 경계가 같으면 여러 인스턴스를 합산한 뒤 `histogram_quantile()`로 분위수를 구할 수 있습니다.
- **Native histogram**은 버킷 전체를 하나의 복합 샘플로 저장하는 형식으로, classic histogram보다 효율적이고 서로 항상 합산할 수 있습니다. Prometheus v3.8.0부터 안정 기능이며, v3.9부터는 스크래핑하려면 `scrape_native_histograms: true`를 명시해야 합니다(기능 플래그는 효과 없음).
- **Summary**의 분위수는 각 클라이언트에서 계산된 값이므로, 여러 인스턴스의 분위수를 평균하는 것은 통계적으로 올바른 전체 분위수가 아닙니다. 여러 인스턴스를 합친 분위수가 필요하면 histogram을 씁니다.

### 레이블

```text
http_requests_total{method="GET", status="200", path="/api/users"} 1234
```

- 레이블로 메트릭을 다차원으로 분류하고, PromQL에서 필터·그룹화 기준으로 씁니다.
- `__`로 시작하는 레이블 이름은 내부용으로 예약되어 있습니다(예: `__address__`, `__metrics_path__`, `__meta_*`).
- 레이블 카디널리티(고유 값 수)가 높으면 시계열 수와 메모리 사용량이 급증합니다. 설계 기준은 [12. 카디널리티와 레이블 설계](#12-카디널리티와-레이블-설계)를 참고합니다.

### 메트릭 이름 규칙

- 이름은 `<namespace>_<name>_<unit>` 형태로 짓고 단위는 기본 단위(초, 바이트)를 씁니다. 예: `http_request_duration_seconds`, `node_memory_MemAvailable_bytes`.
- Counter는 `_total` 접미사를 붙입니다. 예: `http_requests_total`.
- 같은 메트릭 안에서 레이블만 달리해 나눌 수 있는 값은 이름을 따로 만들지 않고 레이블로 구분합니다.

### 스크래핑 설정 (prometheus.yml)

스크래핑 동작은 `prometheus.yml`의 `global`과 `scrape_configs`로 정합니다. 개념 수준의 핵심 항목은 다음과 같습니다. 파일 전체 예시는 [설치 가이드의 prometheus.yml 설정](prometheus_grafana_install.md#2-3-prometheusyml-설정)에 있습니다.

| 항목                     | 의미                                                                             |
|--------------------------|----------------------------------------------------------------------------------|
| `scrape_interval`        | 스크래핑 주기 (기본 1m, 실무에서는 15s~30s를 흔히 사용)                          |
| `evaluation_interval`    | recording·alerting rule 평가 주기                                                |
| `scrape_timeout`         | 스크래핑 요청 제한 시간 (`scrape_interval`보다 길 수 없음)                       |
| `job_name`               | 대상 묶음 이름. `job` 레이블 값이 됨                                             |
| `*_sd_configs`           | 대상 발견 방법 (`static_configs`, `file_sd_configs`, `kubernetes_sd_configs` 등) |
| `relabel_configs`        | 스크래핑 **전** 대상 레이블을 바꾸거나 대상을 걸러냄                             |
| `metric_relabel_configs` | 스크래핑 **후** 수집된 시계열의 레이블을 바꾸거나 버림                           |

```yaml
# relabel 개념 예시: 어노테이션이 있는 Pod만 남기고, 경로를 어노테이션 값으로 바꿉니다
relabel_configs:
  - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
    action: keep
    regex: "true"
  - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_path]
    action: replace
    target_label: __metrics_path__
    regex: (.+)
```

- 서비스 디스커버리가 붙여 주는 `__meta_*` 레이블은 relabel 단계에서만 쓸 수 있고, 저장 전에 제거됩니다.
- `metric_relabel_configs`의 `action: drop`은 불필요한 고카디널리티 시계열을 저장 전에 버리는 대표적인 방법입니다.

[⬆ 목차로 돌아가기](#목차)

---

## 4. 설치

설치 절차와 설정 파일 전체 예시는 [Prometheus + Grafana 설치 가이드](prometheus_grafana_install.md)로 옮겼습니다. 이 절에서는 배포 방식의 차이만 비교합니다.

| 방식                       | 적합한 환경         | 특징                                                         | 설치 가이드 위치                                                             |
|----------------------------|---------------------|--------------------------------------------------------------|------------------------------------------------------------------------------|
| 배포판 패키지 (APT 등)     | 빠른 시험           | 설치가 간단하지만 배포판 저장소 버전이 최신보다 늦을 수 있음 | [2-1](prometheus_grafana_install.md#2-1-ubuntu-apt)                          |
| 공식 바이너리 + systemd    | VM·물리 서버        | 버전을 직접 고정·갱신, 서비스 계정과 디렉터리를 직접 관리    | [2-2](prometheus_grafana_install.md#2-2-바이너리-설치-최신-버전)             |
| Docker Compose             | 로컬·소규모         | 구성 파일 하나로 전체 스택 실행, 볼륨으로 데이터 보존        | [7](prometheus_grafana_install.md#7-docker-compose로-구성)                   |
| Kubernetes (Operator/Helm) | Kubernetes 클러스터 | `ServiceMonitor` 등 CRD로 수집 대상을 선언적으로 관리        | [8](prometheus_grafana_install.md#8-kubernetes로-구성-kube-prometheus-stack) |

- 버전은 이미지 태그·바이너리 버전을 고정하고, 갱신 전에 각 프로젝트의 릴리스 노트를 확인합니다.
- Prometheus는 일반 릴리스와 별도로 LTS(장기 지원) 계열을 운영합니다. 현재 버전과 LTS 계열은 [prometheus.io/download](https://prometheus.io/download/)에서 확인합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 5. PromQL

### 데이터 유형

| 유형           | 설명                            | 예시                      |
|----------------|---------------------------------|---------------------------|
| Instant vector | 각 시계열의 한 시점 값          | `http_requests_total`     |
| Range vector   | 각 시계열의 일정 구간 샘플 목록 | `http_requests_total[5m]` |
| Scalar         | 숫자 하나                       | `4 * 3600`                |
| String         | 문자열 (현재 거의 쓰이지 않음)  | `"text"`                  |

그래프로 그릴 수 있는 것은 instant vector입니다. range vector는 `rate()` 같은 함수에 넣어 instant vector로 바꾼 뒤 그립니다.

### 기본 문법

```promql
# 메트릭 조회
http_requests_total

# 레이블 필터
http_requests_total{job="my-app", status="200"}
http_requests_total{status=~"5.."}        # 정규식 (5xx 에러)
http_requests_total{status!~"2.."}        # 부정 정규식

# 범위 벡터 (지난 5분)
http_requests_total[5m]

# 오프셋 (1시간 전 값)
http_requests_total offset 1h

# 서브쿼리 (최근 1시간 동안 5분 rate의 최댓값, 1분 간격)
max_over_time(rate(http_requests_total[5m])[1h:1m])
```

- 레이블 매처는 `=`, `!=`, `=~`, `!~` 네 가지이며, 정규식은 전체 일치(앞뒤 고정)로 평가됩니다.

### 주요 함수

```promql
# 초당 평균 증가율 (Counter용, 알림·완만한 Counter 그래프에 적합)
rate(http_requests_total[5m])

# 마지막 두 샘플 기준 순간 증가율 (변동이 큰 Counter 그래프용, 알림에는 부적합)
irate(http_requests_total[5m])

# 구간 동안의 증가량
increase(http_requests_total[1h])

# 집계
sum(rate(http_requests_total[5m]))
sum by (status) (rate(http_requests_total[5m]))
avg by (instance) (node_load5)
max(node_memory_MemAvailable_bytes)
topk(5, sum by (path) (rate(http_requests_total[5m])))

# 분위수 (Classic histogram: le 레이블을 by에 남겨야 함)
histogram_quantile(0.95, sum by (le) (rate(http_request_duration_seconds_bucket[5m])))

# 예측 (4시간 후 디스크 여유 공간)
predict_linear(node_filesystem_avail_bytes[1h], 4 * 3600)

# 타겟이 응답하지 않는지 확인
up == 0
```

핵심 규칙은 다음과 같습니다.

- `rate()`·`irate()`·`increase()`는 Counter에만 씁니다. Gauge에는 `delta()`, `deriv()`, `*_over_time()`을 씁니다.
- **집계보다 rate를 먼저** 적용합니다(`sum(rate(x[5m]))`). 반대로 하면 대상 재시작으로 인한 Counter 리셋을 감지하지 못합니다.
- `rate()`와 `increase()`는 Counter 리셋을 자동 보정하고 구간 끝으로 외삽(extrapolation)하므로, `increase()` 결과가 정수가 아닐 수 있습니다.
- range 구간은 스크래핑 주기의 최소 4배 정도로 잡아야 샘플 누락 시에도 값이 끊기지 않습니다. Grafana에서는 `$__rate_interval`을 쓰면 이 조건이 자동으로 맞춰집니다.
- 이항 연산(`/`, `*` 등)은 양쪽의 레이블 집합이 일치하는 시계열끼리 짝을 짓습니다. 레이블이 다르면 `on()`/`ignoring()`, 다대일 매칭에는 `group_left`/`group_right`를 씁니다.

### 실용 쿼리 예시

```promql
# CPU 사용률 (%)
100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

# 메모리 사용률 (%)
(1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100

# 디스크 사용률 (%)
(1 - node_filesystem_avail_bytes{fstype!="tmpfs"} / node_filesystem_size_bytes{fstype!="tmpfs"}) * 100

# 네트워크 수신 (bytes/s)
rate(node_network_receive_bytes_total{device!="lo"}[5m])

# HTTP 에러율 (%)
sum(rate(http_requests_total{status=~"5.."}[5m])) /
sum(rate(http_requests_total[5m])) * 100

# p95 응답 시간
histogram_quantile(0.95,
  sum by (le) (rate(http_request_duration_seconds_bucket[5m]))
)

# Pod 재시작 횟수
increase(kube_pod_container_status_restarts_total[1h])
```

[⬆ 목차로 돌아가기](#목차)

---

## 6. 알림 (Alertmanager)

Prometheus 알림은 두 단계로 나뉩니다. Prometheus가 **alerting rule**을 평가해 알림을 만들고, **Alertmanager**가 그 알림을 묶고 걸러서 수신자에게 보냅니다.

### Recording rule

자주 쓰거나 계산이 무거운 쿼리를 주기적으로 미리 계산해 새 시계열로 저장합니다. 대시보드와 alerting rule이 원본 대신 이 시계열을 조회하면 쿼리 부하가 줄어듭니다.

```yaml
groups:
  - name: http_recording
    rules:
      - record: job:http_requests:rate5m
        expr: sum by (job) (rate(http_requests_total[5m]))
```

- 이름은 관례적으로 `level:metric:operations` 형식을 씁니다(예: `job:http_requests:rate5m`).

### Alerting rule

```yaml
groups:
  - name: infrastructure
    rules:
      - alert: HighCPUUsage
        expr: |
          100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100) > 85
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High CPU usage on {{ $labels.instance }}"
          description: "CPU usage is {{ $value | humanize }}% for more than 5 minutes."
```

| 항목              | 의미                                                                               |
|-------------------|------------------------------------------------------------------------------------|
| `expr`            | 결과가 있는(비어 있지 않은) 시계열마다 알림 인스턴스가 하나씩 생김                 |
| `for`             | 조건이 이 시간 동안 계속 참일 때만 발생. 그 전에는 `pending` 상태                  |
| `keep_firing_for` | 조건이 사라진 뒤에도 지정 시간 동안 `firing` 유지 (일시적 해소로 인한 깜빡임 방지) |
| `labels`          | 알림에 붙는 레이블. Alertmanager 라우팅 기준(예: `severity`)으로 쓰임              |
| `annotations`     | 사람이 읽는 설명. `{{ $labels.x }}`, `{{ $value }}` 템플릿 사용 가능               |

- 알림 상태는 `inactive` → `pending`(`for` 대기 중) → `firing` 순서로 바뀝니다. Prometheus는 `firing` 알림을 Alertmanager로 반복 전송합니다.
- 실제 운영용 규칙 파일 예시는 [설치 가이드의 알림 설정](prometheus_grafana_install.md#6-알림-설정)에 있습니다.

### Alertmanager 라우팅

| 개념              | 설명                                                                                   |
|-------------------|----------------------------------------------------------------------------------------|
| Routing tree      | 루트 `route`에서 시작해 `matchers`가 맞는 하위 `routes`로 내려가며 `receiver` 결정     |
| Grouping          | `group_by` 레이블이 같은 알림을 한 통지로 묶음 (대규모 장애 때 알림 폭주 방지)         |
| `group_wait`      | 새 그룹의 첫 통지 전에 같은 그룹 알림을 더 모으는 대기 시간                            |
| `group_interval`  | 이미 통지한 그룹에 새 알림이 추가됐을 때 다음 통지까지의 간격                          |
| `repeat_interval` | 변화가 없는 그룹을 다시 통지하는 간격                                                  |
| Inhibition        | 특정 알림이 발생 중이면 관련 알림을 억제 (예: critical 발생 시 같은 대상 warning 억제) |
| Silence           | 일정 기간 동안 매처에 맞는 알림 통지를 중지 (Alertmanager 웹 UI·`amtool`로 설정)       |
| Receiver          | 실제 전달 대상 (Slack, PagerDuty, Email, Webhook 등)                                   |

```yaml
# 라우팅 개념 예시: 기본은 slack-default, severity="critical"은 slack-critical로 보냅니다
route:
  receiver: 'slack-default'
  group_by: ['alertname', 'severity']
  routes:
    - matchers:
        - severity="critical"
      receiver: 'slack-critical'
      repeat_interval: 1h

inhibit_rules:
  - source_matchers:
      - severity="critical"
    target_matchers:
      - severity="warning"
    equal: ['alertname', 'instance']
```

- 하위 route는 기본적으로 처음 일치한 route에서 멈춥니다. 여러 route에 동시에 보내려면 `continue: true`를 씁니다.
- 매처는 `matchers` 형식을 씁니다. 옛 `match`/`match_re`는 지원 중단(deprecated) 상태입니다.
- 수신자 설정을 포함한 `alertmanager.yml` 전체 예시는 [설치 가이드의 알림 설정](prometheus_grafana_install.md#6-알림-설정)에 있습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 7. Grafana 대시보드

### 데이터 소스

데이터 소스는 Grafana가 데이터를 조회하는 연결 설정입니다. Prometheus 데이터 소스는 PromQL로 조회하며, Loki(로그), Tempo(트레이스), Elasticsearch, MySQL·PostgreSQL, CloudWatch 등도 같은 대시보드에서 함께 쓸 수 있습니다.

- Prometheus 데이터 소스의 scrape interval(`timeInterval`)을 실제 `scrape_interval`과 맞추면 `$__rate_interval` 계산이 정확해집니다.

### 대시보드와 패널

| 개념           | 설명                                                                    |
|----------------|-------------------------------------------------------------------------|
| Dashboard      | 여러 패널을 배치한 화면. JSON 모델로 저장되며 export·import 가능        |
| Panel          | 쿼리 하나 이상과 시각화 하나(Time series, Stat, Gauge, Table 등)의 조합 |
| Row            | 패널을 묶어 접고 펼 수 있는 구획                                        |
| Time range     | 대시보드 전체의 조회 기간. 패널별로 덮어쓸 수 있음                      |
| Transformation | 쿼리 결과를 조인·계산·이름 변경 등으로 가공                             |

### 변수 (Variables)

변수를 쓰면 대시보드 하나로 여러 대상(서버, 네임스페이스, 데이터 소스)을 드롭다운으로 바꿔 볼 수 있습니다.

| 유형        | 설명                                       |
|-------------|--------------------------------------------|
| Query       | 데이터 소스 쿼리 결과로 값 목록 생성       |
| Custom      | 직접 정한 고정 값 목록                     |
| Text box    | 사용자가 자유롭게 입력                     |
| Constant    | 사용자가 바꿀 수 없는 재사용 값            |
| Data source | 같은 유형의 데이터 소스 인스턴스 사이 전환 |
| Interval    | 시간 그룹화·집계 간격 선택                 |

```promql
# Prometheus Query 변수 예시 (Label values 유형과 같은 결과를 내는 classic 문법)
label_values(node_uname_info, instance)

# 패널 쿼리에서 변수 사용
rate(node_network_receive_bytes_total{instance=~"$instance"}[$__rate_interval])
```

- `$__rate_interval`은 `rate()`·`increase()`용 Grafana 변수로, `max($__interval + scrape interval, 4 * scrape interval)`로 계산됩니다.
- 다중 선택 변수는 정규식으로 펼쳐지므로 레이블 매처에 `=~`를 씁니다.

### Grafana Alerting

Grafana는 Prometheus Alertmanager와 별개로 자체 알림 기능을 제공합니다.

| 구성 요소           | 설명                                                                                   |
|---------------------|----------------------------------------------------------------------------------------|
| Alert rule          | 쿼리·식·조건·평가 간격·대기 시간으로 이루어진 규칙. 여러 데이터 소스를 함께 쓸 수 있음 |
| Contact point       | 통지 내용과 전달 대상 (Email, Slack, Webhook 등)                                       |
| Notification policy | 레이블 매칭으로 알림을 contact point로 보내는 트리 (Default policy가 루트)             |
| Silence             | 일회성으로 통지를 중지. 규칙 평가는 계속됨                                             |
| Mute timing         | 저녁·주말처럼 반복되는 시간대에 통지를 중지                                            |

- Prometheus 규칙 + Alertmanager와 Grafana Alerting은 개념이 비슷하지만 설정 위치가 다릅니다. 한 조직 안에서 어느 쪽을 기준으로 할지 정해 두어야 중복 알림을 막을 수 있습니다.

### 프로비저닝과 공개 대시보드

- 데이터 소스·대시보드·알림 설정은 YAML 프로비저닝 파일로 코드화할 수 있습니다. 예시 파일은 [설치 가이드의 대시보드 구성](prometheus_grafana_install.md#5-대시보드-구성)에 있습니다.
- [Grafana 대시보드 갤러리](https://grafana.com/grafana/dashboards/)의 공개 대시보드는 ID로 가져올 수 있습니다. 자주 쓰는 ID 목록과 가져오기 절차도 설치 가이드에 있습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 8. Exporter

### 주요 Exporter

| Exporter          | 포트 | 용도                                           |
|-------------------|------|------------------------------------------------|
| node_exporter     | 9100 | 서버 OS 메트릭 (CPU, 메모리, 디스크, 네트워크) |
| mysqld_exporter   | 9104 | MySQL/MariaDB 메트릭                           |
| redis_exporter    | 9121 | Redis 메트릭                                   |
| nginx-exporter    | 9113 | NGINX 메트릭                                   |
| blackbox_exporter | 9115 | HTTP/TCP/ICMP 외부 프로브                      |
| process-exporter  | 9256 | 프로세스별 메트릭                              |

### 애플리케이션 계측 (Python 예시)

Exporter 대신 애플리케이션이 클라이언트 라이브러리로 메트릭을 직접 노출하는 방식을 계측(instrumentation)이라고 합니다.

```python
from prometheus_client import Counter, Histogram, Gauge, start_http_server
import time

# 메트릭 정의
REQUEST_COUNT = Counter(
    'http_requests_total',
    'Total HTTP requests',
    ['method', 'endpoint', 'status']
)

REQUEST_LATENCY = Histogram(
    'http_request_duration_seconds',
    'HTTP request latency',
    ['method', 'endpoint'],
    buckets=[0.01, 0.05, 0.1, 0.5, 1.0, 5.0]
)

ACTIVE_CONNECTIONS = Gauge(
    'active_connections',
    'Number of active connections'
)

# 메트릭 서버 시작 (포트 8000)
start_http_server(8000)

# 사용 예시
REQUEST_COUNT.labels(method='GET', endpoint='/api/users', status='200').inc()

with REQUEST_LATENCY.labels(method='GET', endpoint='/api/users').time():
    # 처리 로직
    time.sleep(0.1)
```

- `endpoint` 레이블에는 실제 URL(`/api/users/123`)이 아니라 경로 템플릿(`/api/users/{id}`)을 넣어 카디널리티를 제한합니다.

### Blackbox Exporter (외부 프로브)

Blackbox Exporter는 **multi-target exporter** 패턴을 씁니다. Prometheus가 `/probe?module=http_2xx&target=<URL>` 형태로 요청하면 Exporter가 그때 대상에 접속해 결과(`probe_success`, 응답 시간, TLS 인증서 만료 시각 등)를 돌려줍니다.

- Prometheus 설정에서는 relabel로 원래 대상 주소를 `__param_target`과 `instance`로 옮기고, 실제 스크래핑 주소(`__address__`)는 Exporter 주소로 바꿉니다.
- `blackbox.yml`과 스크래핑 설정 예시는 [설치 가이드의 실무 팁](prometheus_grafana_install.md#9-실무-팁)에 있습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 9. K8s 모니터링

### 구성 요소

| 구성 요소                 | 역할                                                                                                        |
|---------------------------|-------------------------------------------------------------------------------------------------------------|
| Prometheus Operator       | `Prometheus`, `Alertmanager`, `ServiceMonitor`, `PodMonitor`, `PrometheusRule` CRD로 스택을 선언적으로 관리 |
| kube-state-metrics        | Deployment·Pod·Node 등 Kubernetes 객체 상태를 메트릭으로 노출 (`kube_*`)                                    |
| kubelet / cAdvisor        | 컨테이너 CPU·메모리 등 리소스 사용량 노출 (`container_*`)                                                   |
| node_exporter (DaemonSet) | 각 노드의 OS 메트릭 노출 (`node_*`)                                                                         |

- kube-prometheus-stack Helm chart는 위 구성 요소와 Grafana·기본 대시보드·기본 알림 규칙을 함께 설치합니다. 설치 절차는 [설치 가이드](prometheus_grafana_install.md#8-kubernetes로-구성-kube-prometheus-stack)에 있습니다.
- Operator 환경에서는 수집 대상을 `prometheus.yml` 대신 `ServiceMonitor`·`PodMonitor` 리소스로 추가합니다.

### Pod 어노테이션으로 자동 스크래핑

```yaml
# Deployment의 Pod 템플릿에 어노테이션 추가
metadata:
  annotations:
    prometheus.io/scrape: "true"
    prometheus.io/port: "8080"
    prometheus.io/path: "/metrics"
```

- `prometheus.io/*` 어노테이션은 Prometheus 자체 기능이 아니라 널리 쓰이는 **관례**입니다. `kubernetes_sd_configs`의 relabel 규칙이 이 어노테이션을 읽도록 작성되어 있어야 동작합니다([3. Prometheus 핵심 개념](#3-prometheus-핵심-개념)의 relabel 예시 참고).
- Prometheus Operator는 기본적으로 이 어노테이션을 쓰지 않고 `ServiceMonitor`·`PodMonitor`를 씁니다.

### 주요 K8s 메트릭

```promql
# 노드별 CPU 사용률 (node 레이블이 붙도록 relabel된 경우)
100 - (avg by (node) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

# 네임스페이스별 메모리 사용량
sum by (namespace) (container_memory_working_set_bytes{container!=""})

# Pod 재시작 횟수 (1시간)
topk(10, increase(kube_pod_container_status_restarts_total[1h]))

# Deployment 가용 Pod 비율
kube_deployment_status_replicas_available / kube_deployment_spec_replicas

# PVC 사용률
(kubelet_volume_stats_used_bytes / kubelet_volume_stats_capacity_bytes) * 100
```

[⬆ 목차로 돌아가기](#목차)

---

## 10. Tips

### 데이터 보존 & 용량 계획

- 보존 기간 기본값은 15일이며, `--storage.tsdb.retention.time`(기간)과 `--storage.tsdb.retention.size`(크기)로 바꿉니다. 둘 다 지정하면 먼저 도달한 조건이 적용됩니다.
- 디스크 용량은 대략 `보존 기간(초) x 초당 수집 샘플 수 x 샘플당 바이트(압축 후 약 1~2바이트)`로 추정합니다. 현재 head block 통계는 TSDB 상태 API로 확인합니다(명령은 [설치 가이드의 실무 팁](prometheus_grafana_install.md#9-실무-팁) 참고).
- 자세한 저장 구조와 장기 저장소는 [11. 보존 기간과 장기 저장소](#11-보존-기간과-장기-저장소)를 참고합니다.

### 주의사항

🟡 레이블 카디널리티 관리: 사용자 ID, 요청 ID 등 고유 값이 많은 레이블은 메모리 폭증을 유발합니다. 레이블 값은 유한한 집합(status code, method, endpoint 템플릿 등)으로 제한합니다. 자세한 기준은 [12. 카디널리티와 레이블 설계](#12-카디널리티와-레이블-설계)에 있습니다.

🟡 Grafana 기본 admin 비밀번호를 반드시 변경합니다. 외부 접근 시 리버스 프록시(NGINX) + TLS를 적용합니다. 자세한 내용은 [14. 보안 기본](#14-보안-기본)에 있습니다.

🟡 Prometheus 로컬 저장소는 클러스터링·복제를 하지 않습니다. 대규모 환경이나 장기 보존이 필요하면 Thanos, Cortex, Grafana Mimir 같은 장기 저장·수평 확장 도구를 검토합니다([13. 고가용성 (HA)](#13-고가용성-ha) 참고).

🟡 `rate()` 구간이 너무 짧으면 그래프가 끊깁니다. range 구간은 스크래핑 주기의 4배 이상으로 잡습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 11. 보존 기간과 장기 저장소

### 로컬 TSDB 구조

- 수집한 샘플은 먼저 메모리의 head block에 쌓이고, 장애 대비로 WAL(write-ahead log)에 기록됩니다. 재시작 시 WAL을 재생해 head block을 복구합니다.
- head block은 2시간 단위 블록으로 디스크에 기록되고, 백그라운드 compaction이 작은 블록을 더 큰 블록으로 합칩니다.
- 보존 기간이 지난 블록은 통째로 삭제됩니다. 크기 기반 보존을 쓸 때는 compaction 여유 공간을 위해 `retention.size`를 할당 디스크의 80~85% 이하로 잡는 것이 권장됩니다.
- 로컬 저장소는 클러스터링·복제를 하지 않습니다. 디스크·노드 장애에 대비하려면 백업·이중화 구성이나 원격 저장소가 필요합니다.

### 장기 저장소 선택지

| 도구            | 수집 방식                                        | 특징                                                                                       |
|-----------------|--------------------------------------------------|--------------------------------------------------------------------------------------------|
| Thanos          | Sidecar(블록 업로드) 또는 Receiver(Remote Write) | 오브젝트 스토리지에 블록 저장, Querier로 전역 조회·HA 쌍 중복 제거, Compactor로 다운샘플링 |
| Cortex          | Remote Write                                     | 수평 확장, 고가용성, 멀티테넌트 장기 저장소                                                |
| Grafana Mimir   | Remote Write                                     | Prometheus TSDB 형식 블록을 오브젝트 스토리지에 저장, 테넌트 ID 헤더 기반 멀티테넌시       |
| VictoriaMetrics | Remote Write 등                                  | Prometheus 호환 쿼리를 지원하는 별도 시계열 DB                                             |

- 공통 구조는 "Prometheus(또는 Agent 모드)가 수집 → 오브젝트 스토리지(S3, GCS, Azure Blob 등)에 장기 보관 → PromQL 호환 쿼리 계층으로 조회"입니다.
- 로컬 보존은 짧게(예: 수일~2주) 두고, 장기 추세 조회는 장기 저장소에서 하는 구성이 일반적입니다.
- 다운샘플링(Thanos Compactor 등)을 쓰면 오래된 데이터를 저해상도로 유지해 장기 범위 쿼리 비용을 줄일 수 있습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 12. 카디널리티와 레이블 설계

카디널리티는 시계열의 고유 개수입니다. 메트릭 하나의 시계열 수는 각 레이블 값 개수의 곱이므로, 레이블 하나만 잘못 추가해도 시계열 수가 크게 늘어납니다.

```text
http_requests_total
  method(5) x status(10) x path 템플릿(50) x instance(20) = 50,000 시계열
  + user_id(100,000) 레이블 추가                           = 50억 시계열 (운영 불가)
```

| 레이블 후보                           | 판단 | 이유                                     |
|---------------------------------------|------|------------------------------------------|
| `method`, `status`                    | ✅   | 값의 종류가 적고 고정됨                  |
| `path` (템플릿 `/users/{id}`)         | ✅   | 경로 개수가 제한됨                       |
| `path` (실제 URL)                     | ❌   | ID·쿼리 문자열마다 새 시계열 생성        |
| `user_id`, `request_id`, `session_id` | ❌   | 값이 사실상 무한함. 로그·트레이스로 보냄 |
| 타임스탬프·오류 메시지 원문           | ❌   | 값이 계속 바뀜                           |

- 고유 식별자는 메트릭 대신 로그(Loki 등)나 트레이스(Tempo, Jaeger 등)에 기록합니다.
- 이미 수집 중인 고카디널리티 시계열은 `metric_relabel_configs`로 레이블을 지우거나 시계열을 버립니다.
- `scrape_configs`의 `sample_limit`, `label_limit` 등으로 대상 하나가 너무 많은 시계열을 내보낼 때 스크래핑을 실패시켜 서버를 보호할 수 있습니다.
- 시계열이 많은 메트릭은 TSDB 상태 API나 Prometheus 웹 UI의 TSDB Status 화면에서 확인합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 13. 고가용성 (HA)

### Prometheus

- Prometheus 자체에는 클러스터링 기능이 없습니다. 일반적인 HA는 **같은 설정의 Prometheus 두 대가 같은 대상을 각각 스크래핑**하는 구성입니다.
- 두 서버의 데이터는 스크래핑 시점이 달라 완전히 같지 않습니다. `external_labels`의 replica 레이블을 기준으로 Thanos Querier는 조회할 때, Mimir는 수신할 때(distributor의 HA tracker) 중복을 제거합니다.
- 두 서버 모두 알림을 보내고, 레이블이 완전히 같은 알림의 중복 통지는 Alertmanager가 제거합니다. `external_labels`는 알림에도 붙으므로 replica 레이블을 `alerting.alert_relabel_configs`에서 지워야 합니다. 지우지 않으면 서로 다른 알림으로 보고 두 번 통지합니다.

### Alertmanager

- Alertmanager는 `--cluster-*` 플래그로 여러 인스턴스를 클러스터로 묶을 수 있고, silence와 통지 상태를 인스턴스 사이에 공유합니다.
- Prometheus와 Alertmanager 사이에 로드밸런서를 두지 않습니다. 각 Prometheus가 **모든** Alertmanager 인스턴스 목록에 알림을 보내야 합니다.

### Grafana

- Grafana는 기본으로 SQLite에 설정을 저장합니다. 여러 인스턴스로 운영하려면 MySQL·PostgreSQL 같은 공유 데이터베이스를 쓰고 앞단에 로드밸런서를 둡니다.
- 대시보드·데이터 소스를 프로비저닝 파일로 관리하면 인스턴스를 다시 만들 때 같은 상태로 복구할 수 있습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 14. 보안 기본

- Prometheus, Alertmanager, Exporter의 HTTP 엔드포인트는 기본적으로 인증이 없습니다. 방화벽·보안 그룹으로 접근을 제한하고, 필요하면 `127.0.0.1`에만 바인딩한 뒤 리버스 프록시를 둡니다.
- Prometheus와 공식 Exporter는 `--web.config.file`로 TLS와 기본 인증(bcrypt 해시 비밀번호)을 설정할 수 있습니다. Prometheus 문서는 이 기능을 실험적(experimental)으로 표시합니다.
- `--web.enable-lifecycle`(HTTP로 reload·종료)과 `--web.enable-admin-api`(시계열 삭제·스냅샷)는 강력한 엔드포인트를 열므로 필요할 때만 켜고 접근을 제한합니다.
- 스크래핑 대상 인증 정보(`basic_auth`, `authorization`, TLS 인증서)는 설정 파일에 직접 쓰기보다 `*_file` 항목으로 별도 파일에서 읽도록 합니다.
- Grafana는 초기 계정 `admin`/`admin`의 비밀번호를 즉시 바꾸고, 공개 가입(`allow_sign_up`)을 끄며, 외부 노출 시 TLS와 SSO(OAuth, LDAP 등)를 적용합니다.
- Alertmanager의 Slack·PagerDuty URL과 키는 비밀 정보로 다루고 Git에 그대로 커밋하지 않습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- Prometheus Documentation: [prometheus.io/docs](https://prometheus.io/docs/introduction/overview/) — ★★★☆☆
- Prometheus Data Model: [prometheus.io/docs/concepts/data_model](https://prometheus.io/docs/concepts/data_model/) — ★★★☆☆
- Prometheus Metric Types: [prometheus.io/docs/concepts/metric_types](https://prometheus.io/docs/concepts/metric_types/) — ★★★☆☆ (확인일 2026-12-14)
- Prometheus Storage: [prometheus.io/docs/prometheus/latest/storage](https://prometheus.io/docs/prometheus/latest/storage/) — ★★★☆☆ (확인일 2026-12-14)
- Prometheus Query Functions: [prometheus.io/docs/prometheus/latest/querying/functions](https://prometheus.io/docs/prometheus/latest/querying/functions/) — ★★★☆☆ (확인일 2026-12-14)
- Native Histograms Specification: [prometheus.io/docs/specs/native_histograms](https://prometheus.io/docs/specs/native_histograms/) — ★★★☆☆ (확인일 2026-12-14)
- Prometheus HTTPS and Authentication: [prometheus.io/docs/prometheus/latest/configuration/https](https://prometheus.io/docs/prometheus/latest/configuration/https/) — ★★★☆☆ (확인일 2026-12-14)
- Alertmanager Overview: [prometheus.io/docs/alerting/latest/alertmanager](https://prometheus.io/docs/alerting/latest/alertmanager/) — ★★★☆☆ (확인일 2026-12-14)
- Alertmanager Configuration: [prometheus.io/docs/alerting/latest/configuration](https://prometheus.io/docs/alerting/latest/configuration/) — ★★★☆☆
- Prometheus Download (버전 확인): [prometheus.io/download](https://prometheus.io/download/) — ★★★☆☆ (확인일 2026-12-14)
- Grafana Documentation: [grafana.com/docs](https://grafana.com/docs/grafana/latest/) — ★★★☆☆
- Grafana Dashboard Variables: [grafana.com/docs/grafana/latest/dashboards/variables](https://grafana.com/docs/grafana/latest/dashboards/variables/) — ★★★☆☆ (확인일 2026-12-14)
- Grafana Prometheus Template Variables: [grafana.com/docs/grafana/latest/datasources/prometheus/template-variables](https://grafana.com/docs/grafana/latest/datasources/prometheus/template-variables/) — ★★★☆☆ (확인일 2026-12-14)
- Grafana Alerting Fundamentals: [grafana.com/docs/grafana/latest/alerting/fundamentals](https://grafana.com/docs/grafana/latest/alerting/fundamentals/) — ★★★☆☆ (확인일 2026-12-14)
- Grafana Dashboard Gallery: [grafana.com/grafana/dashboards](https://grafana.com/grafana/dashboards/) — ★★☆☆☆
- Thanos Quick Tutorial: [thanos.io/tip/thanos/quick-tutorial.md](https://thanos.io/tip/thanos/quick-tutorial.md/) — ★★★☆☆ (확인일 2026-12-14)
- Cortex Documentation: [cortexmetrics.io/docs](https://cortexmetrics.io/docs/) — ★★★☆☆ (확인일 2026-12-14)
- Grafana Mimir Architecture: [grafana.com/docs/mimir/latest/get-started/about-grafana-mimir-architecture](https://grafana.com/docs/mimir/latest/get-started/about-grafana-mimir-architecture/) — ★★★☆☆ (확인일 2026-12-14)
- PromQL Cheat Sheet: [promlabs.com/promql-cheat-sheet](https://promlabs.com/promql-cheat-sheet/) — ★★☆☆☆

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-05-10

**마지막 업데이트**: 2026-12-22

© 2026 siasia86. Licensed under CC BY 4.0.
