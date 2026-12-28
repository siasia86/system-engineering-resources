# Security

보안 강화와 취약점 관리. 서버 하드닝, 클라우드 보안, CVE 분석, 웹 취약점을 다룹니다.

## 구조

| 디렉터리                   | 설명                                                                                                           | 문서 수 |
|----------------------------|----------------------------------------------------------------------------------------------------------------|---------|
| [hardening/](./hardening/) | 서버 강화 — iptables/nftables, SSH, 시크릿 관리, 로컬 보호 저장, gitleaks, AIDE, auditd, SELinux               | 32      |
| [cloud/](./cloud/)         | 클라우드 보안 — AWS Security, DDoS 방어, Network Firewall, Kubernetes 비밀값, AWS 키 관리(KMS·CloudHSM·ACM 등) | 10      |
| [cve/](./cve/)             | CVE 분석 — 2026년 Linux 커널·PHP·NVIDIA GPU 드라이버 취약점 (Dirty Frag 등)                                    | 9       |
| [web_cwe/](./web_cwe/)     | 웹 취약점 — CWE-22, CWE-78, CWE-200, CWE-434                                                                   | 4       |

## 주요 문서

- [ai_agent_sandbox_concepts.md](./hardening/ai_agent_sandbox_concepts.md) — 샌드박스·ACL·실행 승인과 원격 운영 안전장치
- [linux_hardening.md](./hardening/linux_hardening.md) — sysctl, 불필요 서비스 제거, 파일 권한·umask, auditd, PAM, SELinux·AppArmor
- [ssh_security.md](./hardening/ssh_security.md) — SSH 키 관리, 2FA, 포트 변경
- [ddos_defense_architecture.md](./cloud/ddos_defense_architecture.md) — 다층 DDoS 방어 아키텍처
- [aws_key_management/](./cloud/aws_key_management/README.md) — AWS KMS, 사용자 지정 키 저장소, CloudHSM, Payment Cryptography, ACM·Private CA 선택 기준
- [encryption_hashing_concepts.md](./hardening/encryption_hashing_concepts.md) — 암호화·해싱·HMAC·전자서명 차이와 인프라 위치별 선택 기준
- [infra_secrets_management.md](./hardening/infra_secrets_management.md) — 인프라 민감 정보를 무엇을 어디에 둘지: SSH 키·Ansible·Docker·Vagrant·TLS 인증서, 유출 대응
- [secret_management.md](./hardening/secret_management.md) — Ansible Vault, AWS Secrets Manager, HashiCorp Vault, GitLab CI 변수, AWS KMS 비교
- [openbao_guide.md](./hardening/openbao_guide.md) — OpenBao(Vault MPL 포크): Vault와 차이, 호환성, 설치, Storage·Seal, Vault에서 옮기기
- [openbao_concepts.md](./hardening/openbao_concepts.md) — OpenBao 고유 개념: Storage·Seal·OCI 플러그인·Namespaces·선언형 구성
- [openbao_install.md](./hardening/openbao_install.md) — 초보용 OpenBao 단일 서버 설치: 검증·TLS·초기화·Unseal·첫 Secret
- [freeradius_concepts.md](./hardening/freeradius_concepts.md) — RADIUS 역할·패킷·인증 방식·BlastRADIUS와 FreeRADIUS 구조
- [freeradius_install.md](./hardening/freeradius_install.md) — Ubuntu·Rocky 설치, 첫 radtest, 기본값 정리, 방화벽
- [freeradius_guide.md](./hardening/freeradius_guide.md) — NAS 등록, Message-Authenticator, 비밀번호+TOTP(PAM), 운영 점검
- [local_credential_protected_storage.md](./hardening/local_credential_protected_storage.md) — PC·시험 VM 보호 저장 개요: 평문·보호 저장·키 인증·Vault 비교
- [windows_dpapi_credential_manager.md](./hardening/windows_dpapi_credential_manager.md) — DPAPI, Export-Clixml, SecretManagement, 자격 증명 관리자
- [windows_autologon_lsa_secret.md](./hardening/windows_autologon_lsa_secret.md) — Windows 자동 로그인: 평문 레지스트리와 LSA secret, 확인·해제
- [linux_credential_storage.md](./hardening/linux_credential_storage.md) — 파일 권한, ssh-agent, secret-tool, pass, systemd-creds, keyctl
- [secret_safe_script_patterns.md](./hardening/secret_safe_script_patterns.md) — 스크립트의 비밀 값 처리: 인자·환경 변수·기록·로그, gitleaks
- [trivy_guide.md](./hardening/trivy_guide.md) — 이미지·IaC·호스트 취약점 스캔과 공급망 안전 설치
- [tls_certificate_expiry_monitoring.md](./hardening/tls_certificate_expiry_monitoring.md) — 인증서 만료 감시와 갱신 자동화 점검
- [lynis_audit_guide.md](./hardening/lynis_audit_guide.md) — Lynis 서버 감사, 역할별 프로필과 정기 점검·결과 비교
- [aide_file_integrity_monitoring.md](./hardening/aide_file_integrity_monitoring.md) — AIDE 파일 무결성 기준 DB·정기 점검·변경 승인
- [linux_intrusion_triage_checklist.md](./hardening/linux_intrusion_triage_checklist.md) — 침해 의심 서버 초동 점검과 격리 판단
- [windows_code_signing_guide.md](./hardening/windows_code_signing_guide.md) — Windows 실행 파일 코드 서명, SmartScreen·UAC·백신 오탐 대응
- [cve_2026_43284_dirty_frag.md](./cve/cve_2026_43284_dirty_frag.md) — CVE-2026-43284 분석

## 추천 학습 순서

`hardening (서버 기본)` → `cloud (클라우드 보안)` → `cve (취약점 분석)` → `web_cwe (웹 보안)`

## 전제 조건

[01_fundamentals/linux/](../01_fundamentals/linux/) 필수. 네트워크 기초 권장.

## 관련 섹션

- Linux 기초: [01_fundamentals/linux/](../01_fundamentals/linux/)
- 네트워크 지식: [01_fundamentals/networking/](../01_fundamentals/networking/)
- AWS 인프라: [02_infrastructure/cloud_aws/](../02_infrastructure/cloud_aws/)

[⬆ 루트 README로 돌아가기](../README.md)

---

**작성일**: 2026-07-07

**마지막 업데이트**: 2026-12-23

© 2026 siasia86. Licensed under CC BY 4.0.
