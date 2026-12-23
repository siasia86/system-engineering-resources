# Ascender 가이드
<!-- reference: _reference/ascender_official_notes.md -->

Ascender의 개념, 첫 작업 실행, 승인 절차와 외부 비밀값 저장소 연결을 다룹니다. 설치는 [Ascender 설치 가이드](ascender_install.md)를 따라 합니다.

> 기준 판은 25.7.1(확인일 2026-12-22)입니다. 동작 관찰은 k3s 단일 노드 시험 환경에서 받은 것이며, 화면 메뉴 이름은 확인하지 않았습니다.

## 목차

| 섹션                                                                                                              |
|-------------------------------------------------------------------------------------------------------------------|
| [1. 개요](#1-개요) / [2. 핵심 개념](#2-핵심-개념) / [3. 첫 작업 실행](#3-첫-작업-실행)                            |
| [4. 승인을 건너뛰지 못하게 하기](#4-승인을-건너뛰지-못하게-하기) / [5. 외부 비밀값 저장소](#5-외부-비밀값-저장소) |
| [6. 운영 주의](#6-운영-주의) / [함께 보기](#함께-보기)                                                            |

---

## 1. 개요

Ascender는 CIQ가 관리하는 Apache-2.0 프로젝트로, AWX를 바탕으로 Ansible 실행을 웹 화면·REST API·작업 엔진으로 제공합니다. 명령줄 `ansible-playbook`을 사람마다 실행하는 대신 다음을 한곳에서 관리합니다.

- 누가 어떤 playbook을 어떤 대상에 실행할 수 있는지(RBAC)
- 접속 키·비밀번호를 사용자에게 보여 주지 않고 실행에만 사용
- 실행 기록, 예약 실행, 여러 작업을 잇는 workflow와 승인

| 구성 요소             | 역할                                 |
|-----------------------|--------------------------------------|
| web                   | 화면과 REST API(`/api/v2/`)          |
| task                  | 작업 예약·배분                       |
| Execution Environment | playbook이 실행되는 컨테이너 이미지  |
| PostgreSQL            | 설정, 암호화한 자격증명, 실행 기록   |
| Operator              | Kubernetes에서 위 구성을 만들고 유지 |

[⬆ 목차로 돌아가기](#목차)

---

## 2. 핵심 개념

| 객체                  | 뜻                                                              |
|-----------------------|-----------------------------------------------------------------|
| Organization          | 사용자·팀·자원을 묶는 최상위 단위. 설치 직후 `Default`가 있음   |
| Inventory             | 대상 host와 group, 변수                                         |
| Credential            | 접속 키·비밀번호·token. 종류(Machine, Source Control 등)가 있음 |
| Project               | playbook 저장소(Git 등). 동기화해야 내용을 앎                   |
| Job Template          | Project의 playbook + Inventory + Credential + 실행 옵션         |
| Workflow Job Template | 여러 template과 승인 단계를 순서로 연결                         |
| Job                   | template을 실행한 한 번의 기록                                  |

```text
Project (Git) ──┐
Inventory ──────┼──▶ Job Template ──▶ Job (in an Execution Environment)
Credential ─────┘          ▲
                           │
        Workflow Job Template (approval ──▶ job template)
```

[⬆ 목차로 돌아가기](#목차)

---

## 3. 첫 작업 실행

아래 순서로 만듭니다. 앞 객체가 있어야 다음 객체를 고를 수 있습니다.

1. **Credential (Source Control)**: Git 저장소를 읽을 SSH 개인 키
2. **Project**: SCM 유형 Git, 저장소 URL, 위 자격증명. 저장한 뒤 **첫 동기화가 성공할 때까지** 기다립니다.
3. **Inventory와 Host**: 대상 서버 등록
4. **Credential (Machine)**: 대상에 접속할 사용자와 키
5. **Job Template**: Project·Inventory·Credential을 고르고 playbook 선택
6. 실행(Launch)하고 Job 출력을 확인

playbook 목록은 동기화 때 알게 되므로, 첫 동기화가 끝나기 전에는 Job Template을 만들 수 없습니다.

### Git 저장소 연결

- 서버 전용 키를 만들어 저장소의 **읽기 전용 deploy key**로 등록합니다. 등록한 뒤 읽기가 되고 push가 거부되는지 확인합니다.
- SSH 22번이 막힌 망에서 GitHub를 쓰면 443번 주소를 씁니다.

```text
ssh://git@ssh.github.com:443/<owner>/<repo>.git
```

[⬆ 목차로 돌아가기](#목차)

---

## 4. 승인을 건너뛰지 못하게 하기

workflow에 승인 단계를 넣어도, 실행하는 사람이 그 안의 Job Template을 직접 실행할 권한이 있으면 승인을 건너뛸 수 있습니다.

| 대상                  | 요청하는 팀      | 승인하는 팀   |
|-----------------------|------------------|---------------|
| Workflow Job Template | 실행(Execute)    | 승인(Approve) |
| 운영 Job Template     | 권한을 주지 않음 | 필요 없음     |

- 승인 역할이 있는 사용자 외에 시스템 관리자(superuser)와 그 workflow의 관리자도 승인할 수 있습니다. 관리자 권한을 가진 사람을 요청 팀에 두지 않습니다.
- Organization 단위의 실행(Execute) 역할은 그 조직의 모든 Job Template 실행을 허용하므로 요청 팀에 주지 않습니다.
- 확인: 요청 팀 계정으로 운영 Job Template을 직접 실행해 `403`이 나오는지 시험합니다. 승인 권한이 없는 계정의 승인·거부도 `403`이어야 합니다.
- 시험 관찰: 승인 전에는 운영 작업이 실행되지 않았고, 승인하면 실행돼 성공했습니다. 거부하면 실행되지 않고 workflow가 `failed`로 끝났습니다.

```bash
curl --cacert tls.crt -u <requester> -X POST -o /dev/null -w '%{http_code}\n' \
  https://ascender.example.com/api/v2/job_templates/<id>/launch/     # 403이어야 함
```

[⬆ 목차로 돌아가기](#목차)

---

## 5. 외부 비밀값 저장소

SSH 개인 키를 Ascender DB에 넣지 않고 실행할 때 비밀값 저장소에서 꺼내 올 수 있습니다. 기본 제공 자격증명 종류 **HashiCorp Vault Secret Lookup**을 씁니다. [OpenBao](../../04_security/hardening/openbao_guide.md)의 KV v2와 AppRole 조합에서 동작한 관찰이 있습니다.

```text
Job start ──▶ Vault Secret Lookup credential ──AppRole login──▶ OpenBao
                                              ◀── KV v2 value ──
          ──▶ Machine credential (SSH private key field) ──SSH──▶ target
```

### OpenBao 쪽

읽기 정책은 필요한 경로만 허용합니다. KV v2는 정책 경로에 `data/`가 들어갑니다.

```hcl
path "secret/data/ansible/*" {
  capabilities = ["read"]
}
```

### Ascender 쪽

1. Credential 종류 `HashiCorp Vault Secret Lookup`을 만듭니다.

| 입력              | 값                            |
|-------------------|-------------------------------|
| Server URL        | `https://<OpenBao 주소>:8200` |
| CA Certificate    | 사설 CA를 쓰면 CA 인증서      |
| AppRole role_id   | 발급한 role_id                |
| AppRole secret_id | 발급한 secret_id              |
| Path to Auth      | 비우면 `approle`              |
| API Version       | `v2`                          |

2. Machine 자격증명의 SSH 개인 키 입력에서 외부 조회를 고르고 위 자격증명과 `Name of Secret Backend`(예: `secret`), `Path to Secret`, `Key Name`을 지정합니다.
3. 작업을 실행해 접속이 되는지 확인합니다.

`secret_id`를 교체하면 새 값을 자격증명에 넣기 전까지 작업이 시작 전에 `error`로 끝나고 기록에 400이 남으며, 새 값을 넣으면 성공한 관찰이 있습니다. 옛 값을 폐기하기 전에 자격증명 갱신 순서를 정합니다.

secret_id 교체와 로그인 주소 제한의 주의점은 [OpenBao 가이드의 운영 확인](../../04_security/hardening/openbao_guide.md#11-운영에서-확인할-것)을 봅니다. 비밀값 저장소가 봉인되었거나 닿지 않으면 작업이 시작되지 않습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 6. 운영 주의

| 항목       | 내용                                                                                             |
|------------|--------------------------------------------------------------------------------------------------|
| 암호화 키  | `<이름>-secret-key` Secret이 없으면 DB의 자격증명을 읽을 수 없음. DB와 함께 보관                 |
| 백업·복원  | [설치 가이드 9절](ascender_install.md#9-백업). 25.7.1 복원에는 열린 문제가 있어 복원 시험이 먼저 |
| 업그레이드 | Operator 판이 Ascender 판을 정함. 올리기 전에 백업하고 릴리스의 알려진 문제를 확인               |
| 접근 범위  | 모든 대상의 접속 권한이 모이는 서버이므로 443 접속 주소와 관리자 계정을 좁힘                     |

### 시험 대상을 컨테이너로 둘 때

SSH 대상 컨테이너의 `authorized_keys`를 ConfigMap **폴더째** 마운트하면 폴더 권한이 넓어(`777`) sshd의 `StrictModes`가 키를 거부한 관찰이 있습니다. `StrictModes`를 끄지 말고 `subPath`로 파일만 마운트해 폴더를 `755`로 둡니다.

```yaml
volumeMounts:
  - name: authorized-keys
    mountPath: /home/<user>/.ssh/authorized_keys
    subPath: authorized_keys
    readOnly: true
```

`subPath`로 마운트한 파일은 ConfigMap을 바꿔도 갱신되지 않으므로 키를 바꾸면 Pod를 다시 만듭니다.

[⬆ 목차로 돌아가기](#목차)

---

## 함께 보기

- [Ascender 설치 가이드](ascender_install.md) — k3s 단일 서버 설치
- [Ansible 설치와 팀 운영](../iac/ansible_install_and_team_operation.md) — 명령줄 Ansible의 팀 운영
- [OpenBao 가이드](../../04_security/hardening/openbao_guide.md) — 비밀값 저장소
- [k3s](../containers/k3s.md) — 설치 기반

---

## 참고 자료

- Ascender 저장소: [github.com/ctrliq/ascender](https://github.com/ctrliq/ascender) — ★★★☆☆
- 승인 권한 검사 코드: [ascender/main/access.py](https://github.com/ctrliq/ascender/blob/25.7.1/ascender/main/access.py) — ★★★☆☆
- Vault 조회 플러그인: [credential_plugins/hashivault.py](https://github.com/ctrliq/ascender/blob/25.7.1/ascender/main/credential_plugins/hashivault.py) — ★★★☆☆
- GitHub 문서: [Using SSH over the HTTPS port](https://docs.github.com/en/authentication/troubleshooting-ssh/using-ssh-over-the-https-port) — ★★★☆☆
- Kubernetes ConfigMap: [kubernetes.io/docs/concepts/configuration/configmap](https://kubernetes.io/docs/concepts/configuration/configmap/) — ★★★☆☆

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-12-22

**마지막 업데이트**: 2026-12-23

© 2026 siasia86. Licensed under CC BY 4.0.
