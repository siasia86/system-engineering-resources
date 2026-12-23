# Ascender 가이드
<!-- reference: _reference/ascender_official_notes.md -->

설치를 마친 Ascender에서 첫 작업을 실행하고, 권한과 승인 절차를 만들고, 비밀값 저장소를 연결해 운영하는 방법입니다. 용어와 구조는 [Ascender 개념](ascender_concepts.md), 설치는 [Ascender 설치 가이드](ascender_install.md)를 먼저 봅니다.

> 기준 판은 25.7.1(확인일 2026-12-23)입니다. 동작 관찰은 k3s 단일 노드 시험 환경에서 받은 것이며, 화면 메뉴 이름은 확인하지 않았습니다. 예제 playbook은 로컬에서 문법 검사와 localhost 실행만 했습니다.

## 목차

| 단계 | 섹션                                                                                               |
|------|----------------------------------------------------------------------------------------------------|
| 시작 | [1. 시작 전에](#1-시작-전에) / [2. 첫 작업 실행](#2-첫-작업-실행) / [3. API로 실행](#3-api로-실행) |
| 통제 | [4. 팀과 권한](#4-팀과-권한) / [5. 승인을 건너뛰지 못하게 하기](#5-승인을-건너뛰지-못하게-하기)    |
| 연결 | [6. 외부 비밀값 저장소](#6-외부-비밀값-저장소)                                                     |
| 운영 | [7. 운영 주의](#7-운영-주의) / [8. 문제 해결](#8-문제-해결) / [함께 보기](#함께-보기)              |

---

## 1. 시작 전에

| 준비       | 확인                                              |
|------------|---------------------------------------------------|
| Ascender   | `https://<접속 이름>`에 관리자 로그인             |
| Git 저장소 | playbook이 있는 저장소와 읽기 전용 키             |
| 대상 서버  | SSH로 접속할 사용자와 키, Python                  |
| 네트워크   | Ascender에서 Git 저장소와 대상 서버로 나가는 연결 |

처음에는 대상 1대와 아래의 확인용 playbook으로 시작합니다.

```text
repo/
└── ping.yml
```

```yaml
- name: connection check
  hosts: all
  gather_facts: false
  tasks:
    - name: ping
      ansible.builtin.ping:
```

[⬆ 목차로 돌아가기](#목차)

---

## 2. 첫 작업 실행

앞 객체가 있어야 다음 객체를 고를 수 있으므로 아래 순서로 만듭니다.

| 순서 | 만드는 것                   | 입력할 것                                                   |
|------|-----------------------------|-------------------------------------------------------------|
| 1    | Credential (Source Control) | Git 저장소를 읽을 SSH 개인 키                               |
| 2    | Project                     | SCM 유형 Git, 저장소 URL, 1번 자격증명                      |
| 3    | Inventory와 Host            | 대상 서버 이름 또는 주소                                    |
| 4    | Credential (Machine)        | 대상에 접속할 사용자와 키                                   |
| 5    | Job Template                | Project, Inventory, Credential을 고르고 playbook `ping.yml` |
| 6    | 실행(Launch)                | Job 출력에서 `ok=1`, `failed=0` 확인                        |

2번 Project는 저장한 뒤 **첫 동기화가 성공할 때까지** 기다립니다. playbook 목록은 동기화 때 알게 되므로, 끝나기 전에는 Job Template을 만들 수 없습니다.

### Git 저장소 연결

- 서버 전용 키를 만들어 저장소의 **읽기 전용 deploy key**로 등록합니다. 등록한 뒤 읽기는 되고 push는 거부되는지 확인합니다.
- SSH 22번이 막힌 망에서 GitHub를 쓰면 443번 주소를 씁니다.

```text
ssh://git@ssh.github.com:443/<owner>/<repo>.git
```

[⬆ 목차로 돌아가기](#목차)

---

## 3. API로 실행

화면에서 하는 일은 API로도 할 수 있습니다. `<id>`는 객체의 번호입니다. 아래 명령은 비밀번호를 물어봅니다.

```bash
curl --cacert tls.crt -u <user> -X POST https://ascender.example.com/api/v2/job_templates/<id>/launch/
```

응답의 `job` 번호로 상태와 출력을 봅니다.

```bash
curl --cacert tls.crt -u <user> https://ascender.example.com/api/v2/jobs/<job>/
```

```bash
curl --cacert tls.crt -u <user> "https://ascender.example.com/api/v2/jobs/<job>/stdout/?format=txt"
```

- 자체 서명 인증서는 `--cacert`로 지정합니다. `-k`로 검증을 끄지 않습니다.
- CI에서 부를 때는 그 작업만 실행할 수 있는 전용 계정을 만들고, 비밀번호 대신 만료되는 token을 씁니다.

[⬆ 목차로 돌아가기](#목차)

---

## 4. 팀과 권한

역할을 사람에게 바로 주지 말고 팀에 줍니다.

| 팀 예     | 주는 권한                                                  |
|-----------|------------------------------------------------------------|
| 플랫폼    | Project, Inventory, Credential, Job Template의 관리(Admin) |
| 요청·실행 | 정해진 template의 실행(Execute)                            |
| 승인      | workflow의 승인(Approve)                                   |
| 조회      | 결과 조회(Read)                                            |

1. 팀과 사용자를 만듭니다.
2. template마다 팀의 역할을 지정합니다. 조직 전체에 주는 역할은 피합니다.
3. 팀 계정으로 로그인해 **보이는 것과 실행되는 것이 의도와 같은지** 확인합니다.
4. 관리자 계정은 평소 작업에 쓰지 않습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 5. 승인을 건너뛰지 못하게 하기

workflow에 승인 단계를 넣어도, 실행하는 사람이 그 안의 Job Template을 직접 실행할 권한이 있으면 승인을 건너뛸 수 있습니다.

| 대상                  | 요청하는 팀      | 승인하는 팀   |
|-----------------------|------------------|---------------|
| Workflow Job Template | 실행(Execute)    | 승인(Approve) |
| 운영 Job Template     | 권한을 주지 않음 | 필요 없음     |

- 승인 역할이 있는 사용자 외에 시스템 관리자와 그 workflow의 관리자도 승인할 수 있습니다. 관리자 권한을 가진 사람을 요청 팀에 두지 않습니다.
- Organization 단위의 실행 역할은 그 조직의 모든 Job Template 실행을 허용하므로 요청 팀에 주지 않습니다.
- 시험 관찰: 승인 전에는 운영 작업이 실행되지 않았고, 승인하면 실행돼 성공했습니다. 거부하면 실행되지 않고 workflow가 `failed`로 끝났습니다.

요청 팀 계정으로 운영 Job Template을 직접 실행해 `403`이 나오는지 시험합니다. 승인 권한이 없는 계정의 승인·거부도 `403`이어야 합니다.

```bash
curl --cacert tls.crt -u <requester> -X POST -o /dev/null -w '%{http_code}\n' \
  https://ascender.example.com/api/v2/job_templates/<id>/launch/     # 403이어야 함
```

[⬆ 목차로 돌아가기](#목차)

---

## 6. 외부 비밀값 저장소

SSH 개인 키를 Ascender DB에 넣지 않고 실행할 때 비밀값 저장소에서 가져올 수 있습니다. 기본 제공 자격증명 종류 **HashiCorp Vault Secret Lookup**을 씁니다. [OpenBao](../../04_security/hardening/openbao_guide.md)의 KV v2와 AppRole 조합에서 동작한 관찰이 있습니다.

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

`secret_id`를 교체하면 새 값을 자격증명에 넣기 전까지 작업이 시작 전에 `error`로 끝나고 기록에 400이 남으며, 새 값을 넣으면 성공한 관찰이 있습니다. 옛 값을 폐기하기 전에 자격증명 갱신 순서를 정합니다. 로그인 주소 제한의 주의점은 [OpenBao 가이드의 운영 확인](../../04_security/hardening/openbao_guide.md#11-운영에서-확인할-것)을 봅니다.

[⬆ 목차로 돌아가기](#목차)

---

## 7. 운영 주의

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

## 8. 문제 해결

| 증상                              | 먼저 볼 것                                                              |
|-----------------------------------|-------------------------------------------------------------------------|
| Project 동기화 실패               | 저장소 URL, deploy key, 22번 차단 여부([2절](#git-저장소-연결))         |
| Job Template에 playbook이 안 보임 | Project 첫 동기화가 끝났는지                                            |
| 대상 접속 `Permission denied`     | Machine 자격증명의 사용자·키, 대상의 `authorized_keys`와 권한           |
| 작업이 대기 상태에서 안 움직임    | task Pod 상태, 실행 환경 이미지를 받을 수 있는지                        |
| 실행이 `403`                      | 그 객체의 Execute 역할                                                  |
| 시작 전에 `error`, 기록에 400     | 외부 저장소의 `secret_id`([6절](#6-외부-비밀값-저장소))                 |
| 작업이 시작되지 않음(외부 저장소) | 저장소가 봉인됐거나 네트워크가 닿지 않음                                |
| 브라우저 로그인 `403`(CSRF)       | [설치 가이드 7절](ascender_install.md#7-ascender-배포)의 신뢰 출처 설정 |

[⬆ 목차로 돌아가기](#목차)

---

## 함께 보기

- [Ascender 개념](ascender_concepts.md) — 구조, 객체, 권한, 선택 기준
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
