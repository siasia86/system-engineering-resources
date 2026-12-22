# Infrastructure

인프라 구축과 운영 도구. 컨테이너, CI/CD 파이프라인, IaC, 모니터링, 클라우드, 스토리지, Windows Server를 다룹니다.

## 구조

| 디렉터리                             | 설명                                                                                                                                            | 문서 수 |
|--------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|---------|
| [containers/](./containers/)         | 컨테이너 — Docker, Compose, Swarm, Dockerfile, Podman, 런타임, Kubernetes, Helm, 관리형·메시 비교                                               | 21      |
| [cicd/](./cicd/)                     | CI/CD — ArgoCD, FluxCD, Ansible, Jenkins, GitHub Actions, GitLab CI, Airflow                                                                    | 25      |
| [iac/](./iac/)                       | Infrastructure as Code — Ansible, Terraform, Pulumi, CDK, SOPS, 설정 관리 비교                                                                  | 20      |
| [monitoring/](./monitoring/)         | 모니터링 — Prometheus, Grafana, Zabbix, OpenTelemetry, Jaeger, 시스템 메트릭                                                                    | 13      |
| [cloud_aws/](./cloud_aws/)           | AWS 클라우드 — 개요, 약어·이름 규칙, 리전 코드, 사업자·서버리스·PaaS 비교, VPC, VPC Endpoint, S3, S3 암호화, Network Firewall, CloudWatch, 백업 | 21      |
| [data_pipeline/](./data_pipeline/)   | 데이터 파이프라인 — Kafka, 로그 수집(100GB~100TB)                                                                                               | 8       |
| [web_server/](./web_server/)         | 웹 서버 — Nginx, Apache, HAProxy, Envoy, Caddy, Varnish, Squid, Tomcat 설치·개념·운영·이중화·ACME                                               | 14      |
| [storage/](./storage/)               | 스토리지 — 구조 설계, SSD 검수, 파일시스템, LVM, RAID, 백업, MinIO                                                                              | 8       |
| [windows_server/](./windows_server/) | Windows Server — 에디션, 핵심 개념, Hyper-V, SCVMM, IIS, 골든 이미지                                                                            | 6       |

## 주요 문서

- [container_architecture.md](./containers/container_architecture.md) — namespace/cgroup 기반 컨테이너 구조
- [ansible_basic_guide.md](./iac/ansible_basic_guide.md) — Ansible 설치, 인벤토리, playbook, 검증
- [prometheus_grafana_concepts.md](./monitoring/prometheus_grafana_concepts.md) — Prometheus + Grafana 아키텍처
- [kafka.md](./data_pipeline/kafka.md) — Kafka 클러스터 구성과 운영
- [argocd.md](./cicd/argocd.md) — GitOps 기반 배포
- [fluxcd.md](./cicd/fluxcd.md) — 컨트롤러 기반 GitOps, Argo CD 비교

## 추천 학습 순서

`containers (Docker)` → `iac (Ansible)` → `cicd (ArgoCD)` → `monitoring` → `cloud_aws`

## 전제 조건

[01_fundamentals/linux/](../01_fundamentals/linux/) 기본 명령어, 네트워크 기초.

## 관련 섹션

- 기초 Linux 지식: [01_fundamentals/linux/](../01_fundamentals/linux/)
- 운영 신뢰성: [03_engineering/reliability/](../03_engineering/reliability/)
- 클라우드 보안: [04_security/cloud/](../04_security/cloud/)

[⬆ 루트 README로 돌아가기](../README.md)

---

**작성일**: 2026-07-07

**마지막 업데이트**: 2026-12-22

© 2026 siasia86. Licensed under CC BY 4.0.
