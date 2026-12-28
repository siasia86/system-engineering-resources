---
name: reference-index
description: _reference 디렉터리 인덱스. 기술별 공식 문서 참조 노트 위치와 버전 현황.
tags:
  - index
  - reference
  - directory
last_checked: 2026-12-22
sources:
  - self (이 파일이 인덱스 역할)
---

# _reference INDEX

문서 작성/검토 시 해당 기술의 참조 파일을 읽어 공식 권장사항을 확인합니다.

## 공통 reference note 정책

하나의 `_reference` 노트는 같은 기술·도메인을 다루는 여러 `.md` 문서에서 공통으로 참조합니다. 문서마다 동일한 공식 내용을 중복하여 별도 reference 파일로 만들지 않습니다.

- `_reference/INDEX.md`에는 공통 reference 노트를 한 번만 등록합니다.
- 각 본문 문서는 H1 바로 아래 `reference` HTML 주석으로 사용하는 공통 노트를 표시합니다.
- 한 문서가 여러 기술 영역을 다루면 여러 reference 파일을 함께 표시합니다.
- 공통 reference 노트의 사실 검증은 2회, 해당 노트를 참조하는 본문 문서 검증은 문서 규칙에 따라 별도로 수행합니다.
- 인덱스용 `README.md`는 기술 주장이 없으면 `N/A (문서 목록용 README)`로 기록하고 reference 생성을 생략합니다.

| 기술                                                      | 파일                                                        | 확인일 기준 버전                                                                                   | 확인일     |
|-----------------------------------------------------------|-------------------------------------------------------------|----------------------------------------------------------------------------------------------------|------------|
| POSIX ACL / setfacl                                       | `_reference/acl_setfacl_official_notes.md`                  | acl 2.4.0·setfacl·getfacl·Default ACL·mask                                                         | 2026-11-16 |
| Ansible                                                   | `_reference/ansible_official_notes.md`                      | 14.6.0 (core 2.21.6)                                                                               | 2026-11-16 |
| API Styles                                                | `_reference/api_styles_official_notes.md`                   | REST·GraphQL·gRPC·SOAP·WebSocket·Webhook·JSON-RPC·SSE                                              | 2026-08-21 |
| GraphQL                                                   | `_reference/graphql_official_notes.md`                      | September2025, GraphQL over HTTP draft                                                             | 2026-09-14 |
| gRPC                                                      | `_reference/grpc_official_notes.md`                         | v1.85.1, HTTP/2 RPC·streaming·deadline·status·TLS                                                  | 2026-11-09 |
| Protobuf                                                  | `_reference/protobuf_official_notes.md`                     | v36.2, Editions·schema·wire format·호환성                                                          | 2026-11-09 |
| REST API                                                  | `_reference/rest_api_official_notes.md`                     | RFC 9110·9457·5789, OpenAPI 3.2.1                                                                  | 2026-11-09 |
| AWS STS/IAM/S3/KMS                                        | `_reference/aws_sts_iam_s3_kms_official_notes.md`           | AssumeRole, session, cross-account 권한                                                            | 2026-08-13 |
| AWS Secrets Manager                                       | `_reference/aws_secrets_manager_official_notes.md`          | Secret lifecycle·Rotation·IAM                                                                      | 2026-08-19 |
| Ascender                                                  | `_reference/ascender_official_notes.md`                     | 25.7.1, Operator 설치 결함(#80·#85), 승인 권한, Vault 조회                                         | 2026-12-22 |
| ArgoCD                                                    | `_reference/argocd_official_notes.md`                       | v3.6.3, Helm 차트 10.20.0, 3.4→3.6 업그레이드, kind 시험                                           | 2026-11-27 |
| Chaos/FinOps                                              | `_reference/chaos_finops_official_notes.md`                 | principlesofchaos.org / finops.org                                                                 | 2026-11-16 |
| CPU 시스템 운영                                           | `_reference/cpu_system_engineering_official_notes.md`       | NUMA·스케줄링·가상화·CPU 호환성                                                                    | 2026-08-21 |
| Charset/Encoding                                          | `_reference/charset_encoding_official_notes.md`             | RFC 3629, Unicode 18.0                                                                             | 2026-11-09 |
| Claude Code                                               | `_reference/claude_code_official_notes.md`                  | v2.1.339·모델 5.6·Mythos·권한·설정·hook·확장·앱·Projects·사용량·클라우드·스킬·plugin               | 2026-12-28 |
| Codex CLI                                                 | `_reference/codex_cli_official_notes.md`                    | Skills 설정·plugin; v0.174.0                                                                       | 2026-12-08 |
| Gemini                                                    | `_reference/gemini_official_notes.md`                       | Gemini 4 라인업·가격·폐기, Interactions API·SDK 3.8.0, Gemini CLI v0.72.1, Argon 폐기              | 2026-12-08 |
| 에이전트 지침 파일                                        | `_reference/agent_instruction_files_official_notes.md`      | AGENTS.md·Codex·Claude Code 비교, 버전 표기 없음                                                   | 2026-11-13 |
| Agent Skills 규격                                         | `_reference/agent_skills_spec_official_notes.md`            | SKILL.md 필드·폴더·단계적 로딩, 버전 표기 없음                                                     | 2026-12-08 |
| Jev                                                       | `_reference/jev_official_notes.md`                          | jev-1.14.0·Choice·Score·Box·HTTP·오류 코드·Python SDK                                              | 2026-12-08 |
| CVE/Security                                              | `_reference/cve_security_official_notes.md`                 | NVD API 2.0, CISA KEV, NVIDIA 공지                                                                 | 2026-12-08 |
| Docker                                                    | `_reference/docker_official_notes.md`                       | Engine 29.9.3, Compose v5.7.1                                                                      | 2026-11-16 |
| Epsilon-Delta (Math)                                      | `_reference/epsilon_delta_math_notes.md`                    | Rudin Ch.4, Weierstrass                                                                            | 2026-11-16 |
| GitHub References                                         | `_reference/github_references.md`                           | Codex Skills·Harness/Loop·개발 절차·명세·탐색 목록                                                 | 2026-10-03 |
| Harness·Loop Engineering 1차 자료                         | `_reference/harness_loop_engineering_sources_notes.md`      | Hashimoto·OpenAI·Böckeler·LangChain·Anthropic·Osmani·Ralph 게시일·정의 대조                        | 2026-12-08 |
| HashiCorp Vault                                           | `_reference/hashicorp_vault_official_notes.md`              | KV·Database Dynamic Secret·라이선스                                                                | 2026-08-20 |
| OpenBao                                                   | `_reference/openbao_official_notes.md`                      | 라이선스·릴리스·Vault 차이·이전·Storage·Seal                                                       | 2026-12-21 |
| FreeRADIUS                                                | `_reference/freeradius_official_notes.md`                   | 3.2.11, 설정 기본값·Message-Authenticator·PAM                                                      | 2026-12-28 |
| GitLab CI/CD Variables                                    | `_reference/gitlab_ci_variables_official_notes.md`          | Protected·Masked·File·AWS OIDC                                                                     | 2026-08-19 |
| Gitleaks                                                  | `_reference/gitleaks_official_notes.md`                     | v8.30.1, 대형 이력 검사 시험                                                                       | 2026-11-26 |
| 로컬 자격증명 보호 저장                                   | `_reference/local_credential_storage_official_notes.md`     | DPAPI·자동 로그인·MySQL login path·systemd-creds·스크립트·에이전트 설정                            | 2026-12-01 |
| Trivy                                                     | `_reference/trivy_official_notes.md`                        | v0.76.2·GHSA-69fq 공급망 사고·action v0.36.0                                                       | 2026-11-10 |
| TLS 인증서 수명 주기                                      | `_reference/tls_cert_lifecycle_official_notes.md`           | BR v2.3.1·LE 45일·RFC 9773·blackbox v0.29.1                                                        | 2026-12-23 |
| Lynis                                                     | `_reference/lynis_official_notes.md`                        | 3.1.7·GPG 서명·프로필·보고서 형식·Hardening index                                                  | 2026-11-05 |
| Grafana                                                   | `_reference/grafana_official_notes.md`                      | v13.3.1                                                                                            | 2026-11-23 |
| Helm                                                      | `_reference/helm_official_notes.md`                         | v4.3.2                                                                                             | 2026-11-16 |
| ISMS-P                                                    | `_reference/isms_p_official_notes.md`                       | 고시 제2024-30호, isms-p.or.kr                                                                     | 2026-11-09 |
| Kubernetes                                                | `_reference/kubernetes_official_notes.md`                   | v1.37.2                                                                                            | 2026-11-16 |
| Linux Kernel                                              | `_reference/linux_kernel_official_notes.md`                 | namespace, cgroup, scheduler                                                                       | 2026-07-03 |
| Time Complexity / Algorithms                              | `_reference/time_complexity_official_notes.md`              | MIT OCW 6.006·Python 문서·Wiki, asymptotic·cost model                                              | 2026-09-14 |
| Merkle Tree / Git Objects                                 | `_reference/merkle_tree_official_notes.md`                  | RFC 9162·Git 객체 문서, inclusion proof·Merkle DAG                                                 | 2026-09-14 |
| Mobile Device Testing                                     | `_reference/mobile_device_testing_official_notes.md`        | DeviceFarmer·Appium·Maestro·AWS Device Farm·Test Lab                                               | 2026-11-09 |
| Software Testing                                          | `_reference/software_testing_official_notes.md`             | ISTQB CTFL v4.0·테스트 용어·설계·테스트 레벨                                                       | 2026-09-15 |
| Advanced Testing                                          | `_reference/advanced_testing_official_notes.md`             | Hypothesis·PIT·Property-based·Mutation Testing                                                     | 2026-09-15 |
| Game Testing                                              | `_reference/game_testing_official_notes.md`                 | Unity Test Framework·Firebase Game Loop                                                            | 2026-11-10 |
| Load Testing                                              | `_reference/load_testing_official_notes.md`                 | k6 테스트 유형·Google SRE Managing Load                                                            | 2026-09-15 |
| Web Testing                                               | `_reference/web_testing_official_notes.md`                  | RFC 9110·9111·nginx·HAProxy 3.2·Trace Context·OWASP                                                | 2026-11-09 |
| Lean                                                      | `_reference/lean_official_notes.md`                         | v4.35.0, theorem proving, Lake, Elan                                                               | 2026-11-09 |
| MySQL                                                     | `_reference/mysql_official_notes.md`                        | 8.4.13 LTS, 9.7.4 LTS                                                                              | 2026-11-16 |
| GRAID SupremeRAID                                         | `_reference/graid_supremeraid_official_notes.md`            | 2.1.0, 2.0.1 Update 262, LTS 1.7.2 (Linux)                                                         | 2026-12-14 |
| Networking                                                | `_reference/networking_official_notes.md`                   | BGP, DDoS, CDN, VPC                                                                                | 2026-11-09 |
| iperf3                                                    | `_reference/iperf3_official_notes.md`                       | 3.22, TCP·UDP·SCTP throughput                                                                      | 2026-11-09 |
| OpenZFS                                                   | `_reference/openzfs_official_notes.md`                      | COW·checksum·Snapshot·RAIDZ·복제·압축·암호화                                                       | 2026-09-21 |
| Platform Engineering                                      | `_reference/platform_engineering_official_notes.md`         | CNCF Platforms WP                                                                                  | 2026-11-16 |
| PostgreSQL                                                | `_reference/postgresql_official_notes.md`                   | 18.7 (EOL 2030-11)                                                                                 | 2026-11-16 |
| Prometheus                                                | `_reference/prometheus_official_notes.md`                   | v3.16.0 (LTS 3.13), Alertmanager 0.35.0, node_exporter 1.13.1                                      | 2026-11-23 |
| Protocol Error Codes                                      | `_reference/protocol_error_codes_official_notes.md`         | RFC 9110 / RFC 5321 / RFC 959                                                                      | 2026-11-09 |
| Rsync                                                     | `_reference/rsync_official_notes.md`                        | 3.5.2, daemon·SSH·TLS·rrsync 보안, 옵션 동작, lsyncd 설정                                          | 2026-12-28 |
| Restic                                                    | `_reference/restic_official_notes.md`                       | v0.19.1, Snapshot·암호화·중복 제거·S3·무결성 검사                                                  | 2026-11-09 |
| Backup Tools                                              | `_reference/backup_tools_official_notes.md`                 | rsnapshot·lsyncd·Bacula·Borg·Duplicity·Amanda·Bareos                                               | 2026-09-21 |
| SRE Operations                                            | `_reference/sre_operations_official_notes.md`               | Google SRE Book / ITIL v4                                                                          | 2026-12-21 |
| SpannerCG                                                 | `_reference/spannercg_official_notes.md`                    | 0.1.19·설치·저장 데이터·권한·비용·관리형 Spanner MCP 비교                                          | 2026-12-22 |
| Terraform                                                 | `_reference/terraform_official_notes.md`                    | v1.17.1, AWS Provider v6.72.0                                                                      | 2026-11-09 |
| VPN Protocol                                              | `_reference/vpn_protocol_official_notes.md`                 | RFC 7296 / WireGuard protocol                                                                      | 2026-11-10 |
| SoftEther VPN                                             | `_reference/softether_official_notes.md`                    | v4.44-9807-rtm (Stable), 5.2.5188 (개발)                                                           | 2026-11-16 |
| Web Server                                                | `_reference/web_server_official_notes.md`                   | Nginx 1.30.7, Apache 2.4.71, HAProxy 3.4.8 LTS                                                     | 2026-11-23 |
| Tomcat                                                    | `_reference/tomcat_official_notes.md`                       | 11.0.29, 10.1.62, 9.0.124                                                                          | 2026-11-23 |
| Caddy                                                     | `_reference/caddy_official_notes.md`                        | v2.11.9, 자동 HTTPS, Caddyfile                                                                     | 2026-11-23 |
| Varnish                                                   | `_reference/varnish_official_notes.md`                      | 8.0.2, VCL, 캐시 적중 확인                                                                         | 2026-11-23 |
| Squid                                                     | `_reference/squid_official_notes.md`                        | 7.8, http_access·acl                                                                               | 2026-11-23 |
| 리버스 프록시 (RFC 9110·7239)                             | `_reference/reverse_proxy_official_notes.md`                | Forwarded·X-Forwarded-*, Via                                                                       | 2026-11-23 |
| ufw·firewalld                                             | `_reference/ufw_firewalld_official_notes.md`                | ufw 0.36.2, firewalld 2.5.2                                                                        | 2026-11-23 |
| IIS                                                       | `_reference/iis_official_notes.md`                          | IIS 10, 설치·구조·로그                                                                             | 2026-11-23 |
| YAML Spec                                                 | `_reference/yaml_spec_notes.md`                             | 1.2 (1.1 호환)                                                                                     | 2026-11-09 |
| Zabbix                                                    | `_reference/zabbix_official_notes.md`                       | 8.0 LTS (2026-11-05, 8.0.0 컨테이너 확인), 7.4 Standard                                            | 2026-11-23 |
| Datadog                                                   | `_reference/datadog_official_notes.md`                      | Agent 7.85.5, 사이트·요금·보존 기간                                                                | 2026-11-23 |
| OpenTelemetry                                             | `_reference/opentelemetry_official_notes.md`                | Collector v0.166.0, Python SDK 1.45.2, 구성 요소 이름 밑줄 형식                                    | 2026-11-26 |
| Jaeger                                                    | `_reference/jaeger_official_notes.md`                       | v2.23.0, 마지막 v1.76.0, v1 HTTP 경로 제거(v2.21.0)                                                | 2026-11-26 |
| New Relic                                                 | `_reference/new_relic_official_notes.md`                    | 사용자·데이터량 요금, OTLP 엔드포인트·제한                                                         | 2026-11-26 |
| Dynatrace                                                 | `_reference/dynatrace_official_notes.md`                    | DPS 단가표, OneAgent·ActiveGate, OTLP(HTTP 전용)                                                   | 2026-11-26 |
| Elastic Stack (로그 수집)                                 | `_reference/elastic_stack_official_notes.md`                | 9.5.6, Filebeat data stream·ILM 기본값                                                             | 2026-11-23 |
| Grafana Loki                                              | `_reference/loki_official_notes.md`                         | Loki 3.7.10, Alloy v1.22.0, Promtail EOL                                                           | 2026-11-23 |
| Graylog                                                   | `_reference/graylog_official_notes.md`                      | 7.2.2, Data Node preflight                                                                         | 2026-11-23 |
| Splunk                                                    | `_reference/splunk_official_notes.md`                       | Enterprise 10.6.2.5, 요금 방식                                                                     | 2026-11-23 |
| Papertrail                                                | `_reference/papertrail_official_notes.md`                   | GB당 요금, 전송량 계산                                                                             | 2026-11-23 |
| OSI 모델                                                  | `_reference/osi_model_official_notes.md`                    | ITU-T X.200, RFC 1122                                                                              | 2026-11-23 |
| HTTP·HTTPS (RFC)                                          | `_reference/http_official_notes.md`                         | RFC 9110~9114, 9846, 6797                                                                          | 2026-11-23 |
| FTP·SFTP                                                  | `_reference/ftp_sftp_official_notes.md`                     | RFC 959·4217, vsftpd 3.0.5                                                                         | 2026-11-23 |
| OpenSSH                                                   | `_reference/openssh_official_notes.md`                      | 10.6p2, ssh_config·ProxyJump                                                                       | 2026-11-23 |
| 메일 프로토콜 (RFC)                                       | `_reference/mail_protocols_official_notes.md`               | RFC 5321·6409·8314·9051, Postfix 3.11.8                                                            | 2026-11-24 |
| 메일 인증 (SPF·DKIM·DMARC)                                | `_reference/email_authentication_official_notes.md`         | RFC 7208·6376·9989, RFC 6647                                                                       | 2026-11-24 |
| e4fsprogs (CentOS 5)                                      | `_reference/e4fsprogs_centos5_notes.md`                     | 1.41.12-4.el5_10, fsck.ext4                                                                        | 2026-07-22 |
| Hyper-V I/O 경합                                          | `_reference/hyperv_io_contention_notes.md`                  | Storage Stack·Storage QoS·성능 카운터·CentOS 5.x LIS                                               | 2026-11-16 |
| Hyper-V 버전 비교                                         | `_reference/hyperv_version_comparison_notes.md`             | Windows Server 2008·2008 R2·2012, CentOS 5.x 호환                                                  | 2026-11-16 |
| Android ADB                                               | `_reference/android_adb_official_notes.md`                  | platform-tools 37.0.1, logcat                                                                      | 2026-11-16 |
| Windows Server 2022 Monitoring                            | `_reference/windows_server_2022_monitoring_notes.md`        | Get-Counter, 카운터, 임계치                                                                        | 2026-11-16 |
| Linux Filesystem                                          | `_reference/linux_filesystem_official_notes.md`             | ext4, XFS, Btrfs, VFS                                                                              | 2026-11-09 |
| MinIO                                                     | `_reference/minio_official_notes.md`                        | AGPLv3·S3-compatible·Versioning·Object Lock·Replication                                            | 2026-11-09 |
| Storage Tools                                             | `_reference/storage_tools_official_notes.md`                | 15개 도구·공식 매뉴얼 범위                                                                         | 2026-11-09 |
| AI 코딩 도구                                              | `_reference/ai_coding_tools_official_notes.md`              | 가격·모델·벤치마크, Windsurf→Devin Desktop, Cursor→Grok Build                                      | 2026-12-08 |
| AI 에이전트 운영 도구                                     | `_reference/ai_agent_workspace_tools_official_notes.md`     | herdr·omp·Orca·pi·OpenCode·cmux·Zed·Paseo·T3 Code, Anthropic Agent SDK 구독 정책                   | 2026-12-08 |
| 게임 제작 agent skill                                     | `_reference/game_dev_agent_skills_official_notes.md`        | Unity·Unreal·Roblox 공식 도구, 커뮤니티 skill·MCP 저장소 28개                                      | 2026-12-08 |
| AI 업무 원형                                              | `_reference/ai_work_archetypes_notes.md`                    | Boris Cherny 제안·전재 대조·원문 직접 열람 제한                                                    | 2026-11-09 |
| Aside AI 브라우저                                         | `_reference/aside_browser_official_notes.md`                | v1.0.1125.1·플랫폼·요금·권한·데이터 처리·CLI·MCP                                                   | 2026-12-08 |
| ASD-STE100                                                | `_reference/asd_ste100_official_notes.md`                   | Issue 9 공식 설명·GitHub 5개·Codex 적용 근거                                                       | 2026-12-08 |
| Rust                                                      | `_reference/rust_official_notes.md`                         | 1.100.1, Edition 2024, 설치·도구, 주요 크레이트(2026-11-18)                                        | 2026-12-23 |
| uv (Python)                                               | `_reference/python_uv_official_notes.md`                    | 0.13.9, `--no-bin`, PEP 668, deadsnakes 비교                                                       | 2026-11-19 |
| Windows Server 에디션/라이선스                            | `_reference/windows_server_editions_licensing_notes.md`     | Standard vs Datacenter, KMS/MAK/AVMA                                                               | 2026-11-16 |
| Windows Server Concepts                                   | `_reference/windows_server_concepts_notes.md`               | Hyper-V, S2D, Failover Cluster, Shielded VM, SDN                                                   | 2026-11-09 |
| Windows 코드 서명                                         | `_reference/windows_code_signing_official_notes.md`         | Authenticode·SmartScreen·Artifact Signing·CSBR 3.11.0                                              | 2026-11-18 |
| SCVMM                                                     | `_reference/scvmm_official_notes.md`                        | System Center 2025, 호스트 관리·베어메탈·Arc                                                       | 2026-11-09 |
| SVN (Subversion)                                          | `_reference/svn_official_notes.md`                          | 1.15.0                                                                                             | 2026-11-09 |
| Git                                                       | `_reference/git_official_notes.md`                          | 2.56.1                                                                                             | 2026-11-16 |
| GitHub                                                    | `_reference/github_official_notes.md`                       | 2FA 의무화, SSH, rulesets, gh 2.105.0                                                              | 2026-11-23 |
| GitLab                                                    | `_reference/gitlab_official_notes.md`                       | CE 19.5.8·19.6.2, Runner 19.6.1, 메모리 16 GB 기준, Docker 설치                                    | 2026-11-26 |
| Jenkins                                                   | `_reference/jenkins_official_notes.md`                      | 2.580.3 LTS, Java 21·25, JCasC·백업 컨테이너 시험                                                  | 2026-11-26 |
| TeamCity                                                  | `_reference/teamcity_official_notes.md`                     | 2026.2, Professional 무료 한도, Kotlin DSL                                                         | 2026-11-26 |
| CircleCI                                                  | `_reference/circleci_official_notes.md`                     | SaaS, 크레딧 요금제, self-hosted runner                                                            | 2026-11-26 |
| Buildkite                                                 | `_reference/buildkite_official_notes.md`                    | SaaS 제어 + 자체 에이전트, agent v4.12.0                                                           | 2026-11-26 |
| Octopus Deploy                                            | `_reference/octopus_deploy_official_notes.md`               | Server 2026.3, 요금제, CD 개념                                                                     | 2026-11-26 |
| Bitbucket                                                 | `_reference/bitbucket_official_notes.md`                    | Cloud Free 5명, Standard·Premium, Data Center                                                      | 2026-11-23 |
| Nexus Repository                                          | `_reference/nexus_official_notes.md`                        | 3.98.3 CE, H2·PostgreSQL, Docker 설치                                                              | 2026-11-24 |
| JFrog Artifactory                                         | `_reference/artifactory_official_notes.md`                  | 7.173.21 (자체 관리), 요금 2026-11                                                                 | 2026-11-24 |
| Cloudsmith                                                | `_reference/cloudsmith_official_notes.md`                   | SaaS, 형식 34개, cloudsmith-cli 1.31.4                                                             | 2026-11-24 |
| eBPF / bpftrace                                           | `_reference/ebpf_bpftrace_official_notes.md`                | libbpf v1.8.0, bpftrace v0.27.1                                                                    | 2026-11-09 |
| Linux Process / Memory / IPC                              | `_reference/linux_process_official_notes.md`                | fork/exec/wait, mmap, OOM, pipe/shm/mq                                                             | 2026-11-09 |
| GDB                                                       | `_reference/gdb_official_notes.md`                          | 18.1, breakpoint/watchpoint/bt, ptrace attach                                                      | 2026-11-09 |
| strace                                                    | `_reference/strace_official_notes.md`                       | v7.3, syscall/signal 추적, -e trace 필터                                                           | 2026-11-16 |
| ltrace                                                    | `_reference/ltrace_official_notes.md`                       | 0.8.1, 동적 라이브러리 함수 추적                                                                   | 2026-11-09 |
| Valgrind                                                  | `_reference/valgrind_official_notes.md`                     | 3.28.0, Memcheck/Callgrind/Helgrind/Massif                                                         | 2026-11-16 |
| perf                                                      | `_reference/perf_official_notes.md`                         | stat/record/report/top/trace 서브커맨드                                                            | 2026-11-16 |
| 텍스트 처리 (grep·sed·awk·coreutils)                      | `_reference/text_processing_official_notes.md`              | grep 3.12·sed 4.10·gawk 5.4.2·coreutils 9.12                                                       | 2026-11-23 |
| Ubuntu·Debian                                             | `_reference/ubuntu_debian_official_notes.md`                | Ubuntu 26.04.1 LTS·24.04.5 LTS, Debian 13.8                                                        | 2026-11-23 |
| RHEL 계열 (RHEL·Rocky·Alma)                               | `_reference/rhel_family_official_notes.md`                  | RHEL 10.3, Rocky·Alma 10.3, dnf 4.20                                                               | 2026-11-23 |
| SUSE Linux (SLES·openSUSE)                                | `_reference/suse_linux_official_notes.md`                   | SLES 16.1, Leap 16.0, zypper 1.14                                                                  | 2026-11-23 |
| FreeBSD                                                   | `_reference/freebsd_official_notes.md`                      | 15.1, stable/15 지원 2029-12-31                                                                    | 2026-11-23 |
| OpenBSD                                                   | `_reference/openbsd_official_notes.md`                      | 8.0, 최근 두 릴리스 지원                                                                           | 2026-11-23 |
| NetBSD                                                    | `_reference/netbsd_official_notes.md`                       | 11.1, 11.x·10.x 지원                                                                               | 2026-11-23 |
| procps·htop                                               | `_reference/procps_official_notes.md`                       | procps-ng 4.0.7·htop 3.5.3                                                                         | 2026-11-23 |
| sysstat                                                   | `_reference/sysstat_official_notes.md`                      | 12.8.1                                                                                             | 2026-11-23 |
| Linux 네트워크 도구 (ip·ss·dig·curl·mtr·nmap)             | `_reference/linux_network_tools_official_notes.md`          | iproute2 7.3.0·curl 8.23.0·Nmap 7.993                                                              | 2026-11-23 |
| lsof                                                      | `_reference/lsof_official_notes.md`                         | 4.99.7, FD/TYPE 필드, -i/-p/-u/-a 필터                                                             | 2026-08-01 |
| iotop                                                     | `_reference/iotop_official_notes.md`                        | v1.33, I/O 모니터링, --only/--batch/--processes                                                    | 2026-11-09 |
| tcpdump                                                   | `_reference/tcpdump_official_notes.md`                      | 4.99.7, BPF 필터, -w pcap, -n/-nn/-X 옵션                                                          | 2026-11-09 |
| Bash Shell                                                | `_reference/bash_shell_official_notes.md`                   | 5.3, interactive/non-interactive, 리다이렉션, 엄격 모드·ShellCheck 0.11.0                          | 2026-11-23 |
| PowerShell                                                | `_reference/powershell_official_notes.md`                   | 7.7.0, LTS 7.6, 프로필·오류 처리                                                                   | 2026-11-23 |
| Vim                                                       | `_reference/vim_official_notes.md`                          | 9.2, Normal/Insert/Visual/Command 모드, 설정 파일 위치                                             | 2026-11-23 |
| nano                                                      | `_reference/nano_official_notes.md`                         | 9.3, 판별 단축키, nanorc                                                                           | 2026-11-23 |
| C# / .NET                                                 | `_reference/csharp_official_notes.md`                       | .NET 11 STS/C# 15, .NET 10 LTS, async/await, NRT, CLI                                              | 2026-11-16 |
| Blender                                                   | `_reference/blender_official_notes.md`                      | 5.3.0, LTS 5.2·4.5, bpy·압축판 컨테이너 확인                                                       | 2026-11-26 |
| Blender 게임 아트                                         | `_reference/blender_game_art_official_notes.md`             | 맵·아이템, 이펙트, 캐릭터 동작, Blender MCP·아트 skill·Sculta 17개, 쿼터뷰 렌더 도구               | 2026-12-08 |
| AI 2D 에셋 생성                                           | `_reference/ai_2d_asset_generation_official_notes.md`       | ComfyUI v0.47.0·InvokeAI v7.0.0, FLUX.1 schnell·Qwen-Image Apache-2.0                              | 2026-12-07 |
| SOPS                                                      | `_reference/sops_official_notes.md`                         | v3.13.3, age v1.3.2, `.sops.yaml` 설정 키, 기본 키 위치 함께 읽힘                                  | 2026-11-27 |
| Pulumi                                                    | `_reference/pulumi_official_notes.md`                       | v3.278.0, 자체 backend, 패스프레이즈 비밀값, 상태 파일 구조                                        | 2026-11-27 |
| Chef                                                      | `_reference/chef_official_notes.md`                         | Infra Client 19.5.19, 19 라이선스 키, Habitat 패키지 `chef-ice`                                    | 2026-11-27 |
| Puppet · OpenVox                                          | `_reference/puppet_openvox_official_notes.md`               | Puppet Core 25노드 무료(비상업 개발·시험용), OpenVox 9.5.0·8.34.0                                  | 2026-11-27 |
| Salt                                                      | `_reference/salt_official_notes.md`                         | 3008.5 LTS, 지원 주기 표, onedir 체크섬                                                            | 2026-11-27 |
| FluxCD                                                    | `_reference/fluxcd_official_notes.md`                       | v2.10.1, 컨트롤러 판, Kustomization 필드, kind 시험                                                | 2026-11-27 |
| Docker Swarm                                              | `_reference/docker_swarm_official_notes.md`                 | Engine v29.10.1, 포트·Raft·secret, dind 3노드 시험                                                 | 2026-11-27 |
| EKS · GKE · AKS · ECS/Fargate · OpenShift                 | `_reference/managed_container_platforms_official_notes.md`  | 요금·판 지원 정책, GKE 요금·AKS 금액 미확인                                                        | 2026-11-27 |
| Envoy                                                     | `_reference/envoy_official_notes.md`                        | v1.40.2, 12개월 지원, no_traffic_interval 60초 기본                                                | 2026-11-27 |
| Istio                                                     | `_reference/istio_official_notes.md`                        | 1.32.0, Kubernetes 1.33~1.37, ambient 단일 클러스터 운영 가능                                      | 2026-11-27 |
| Linkerd                                                   | `_reference/linkerd_official_notes.md`                      | edge-26.11.2, 안정 판은 벤더 배포, Rust 프록시                                                     | 2026-11-27 |
| Consul                                                    | `_reference/consul_official_notes.md`                       | v2.1.0, BSL 1.1, Envoy sidecar 메시                                                                | 2026-11-27 |
| Sealed Secrets                                            | `_reference/sealed_secrets_official_notes.md`               | v0.41.2, 범위, 30일 키 갱신·백업, kind 시험                                                        | 2026-11-27 |
| External Secrets Operator                                 | `_reference/external_secrets_official_notes.md`             | v2.15.0, 공급자 안정도, creationPolicy, 클라우드 CSI                                               | 2026-11-27 |
| AWS CDK                                                   | `_reference/aws_cdk_official_notes.md`                      | CLI 2.1149.0·라이브러리 2.278.0 판 분리, synth 시험                                                | 2026-11-27 |
| CloudFormation                                            | `_reference/cloudformation_official_notes.md`               | cfn-lint 1.61.0, 오류 코드 시험                                                                    | 2026-11-27 |
| 클라우드 사업자(AWS·Azure·GCP·DO·Alibaba·Hetzner)         | `_reference/cloud_providers_official_notes.md`              | 리전 수, 체험 조건, VM·트래픽 요금, 미확인 표시                                                    | 2026-11-27 |
| 서버리스 함수(Lambda·Azure Functions·Cloud Run functions) | `_reference/serverless_functions_official_notes.md`         | 무료 한도, 실행 제한, Linux Consumption 종료                                                       | 2026-11-27 |
| PaaS(Cloudflare·Vercel·Netlify·Render·Railway·Heroku)     | `_reference/paas_official_notes.md`                         | 무료 플랜 한도, 잠듦, 첫 유료 플랜                                                                 | 2026-11-27 |
| Go                                                        | `_reference/go_official_notes.md`                           | 1.27.4, 지원 정책, 정적·교차 빌드 시험                                                             | 2026-11-27 |
| Ruby                                                      | `_reference/ruby_official_notes.md`                         | 4.0.10, branches 상태, webrick 미포함                                                              | 2026-11-27 |
| Node.js                                                   | `_reference/nodejs_official_notes.md`                       | 26.13.1 Active LTS, 일정, node:test 시험                                                           | 2026-11-27 |
| Cloud Design Patterns                                     | `_reference/cloud_design_patterns_official_notes.md`        | Azure 카탈로그 44개, 기둥 표기, 2014년판 8개 영역                                                  | 2026-11-27 |
| Vagrant box 판 관리                                       | `_reference/vagrant_box_versioning_official_notes.md`       | 2.4.9, catalog·box_version, HCP Vagrant 종료, 컨테이너 시험                                        | 2026-11-27 |
| Packer manifest · HCP Packer                              | `_reference/packer_manifest_official_notes.md`              | 1.16.3, manifest·checksum 시험, 채널·revoke                                                        | 2026-11-27 |
| 컨테이너 이미지 승격(crane·skopeo·cosign·Syft·ECR)        | `_reference/container_image_promotion_official_notes.md`    | cosign v3.1.6 signing config, 서명 복사, GC 시험                                                   | 2026-11-27 |
| Harbor                                                    | `_reference/harbor_official_notes.md`                       | v2.16.0(2.15 계열 v2.15.5), 태그 불변·보존 규칙·GC                                                 | 2026-11-27 |
| 클라우드 이미지(Azure Gallery·AMI·GCP)·판 규칙            | `_reference/cloud_image_galleries_official_notes.md`        | 판 형식, latest 제외, 폐기 상태, SemVer·CalVer                                                     | 2026-11-27 |
| Windows sysprep                                           | `_reference/windows_sysprep_official_notes.md`              | 옵션·1001회 제한·로그·Store 앱 실패, 실행 미시험                                                   | 2026-11-28 |
| Windows 무인 설치 응답 파일                               | `_reference/windows_unattend_answer_file_official_notes.md` | 검색 순서·Panther 캐시·SetupComplete·제품 키                                                       | 2026-11-28 |


## 사용 규칙

- `.md` 파일 작성/수정 전 해당 기술의 참조 파일 존재 여부 확인
- 없으면 공식 홈페이지 스캔 후 생성 (`lynx -dump` 또는 GitHub/PyPI API)
- 있으면 `last_checked` 날짜 확인 — 6개월 이상 경과 시 재확인 권장
- 파일 경로: `_reference/{기술명}_official_notes.md`

## frontmatter 양식

```yaml
---
name: <kebab-case>
description: <한 줄 설명>
tags:
  - <keyword1>
  - <keyword2>
last_checked: YYYY-MM-DD
sources:
  - https://...
---
```

---

**작성일**: 2026-05-22

**마지막 업데이트**: 2026-12-28

© 2026 siasia86. Licensed under CC BY 4.0.
