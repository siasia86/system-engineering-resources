# Ascender 개념
<!-- reference: _reference/ascender_official_notes.md -->

Ascender가 무엇이고 어떤 부분으로 이루어지며 언제 쓰면 좋은지 정리합니다. 따라 하며 쓰는 방법은 [Ascender 가이드](ascender_guide.md), 설치는 [Ascender 설치 가이드](ascender_install.md)를 봅니다.

> 기준 판은 25.7.1(확인일 2026-12-23)입니다.

## 목차

| 단계 | 섹션                                                                                                             |
|------|------------------------------------------------------------------------------------------------------------------|
| 소개 | [1. 개요](#1-개요) / [2. 왜 쓰나](#2-왜-쓰나)                                                                    |
| 구조 | [3. 구성 요소](#3-구성-요소) / [4. 핵심 객체](#4-핵심-객체) / [5. 작업이 실행되는 흐름](#5-작업이-실행되는-흐름) |
| 관리 | [6. 권한](#6-권한) / [7. 비밀값을 다루는 방식](#7-비밀값을-다루는-방식)                                          |
| 판단 | [8. 언제 쓰나](#8-언제-쓰나) / [9. 용어 정리](#9-용어-정리) / [10. 함께 보기](#10-함께-보기)                     |

---

## 1. 개요

Ascender는 CIQ가 관리하는 Apache-2.0 프로젝트로, AWX를 바탕으로 Ansible 실행을 **웹 화면, REST API, 작업 엔진**으로 제공합니다. AWX는 Red Hat Ansible Automation Platform의 컨트롤러가 나온 상위(upstream) 프로젝트입니다.

Ascender가 Ansible을 대신하는 것은 아닙니다. playbook은 그대로 Git에 두고, **누가 어떤 playbook을 어떤 대상에 실행하는지**를 관리합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 2. 왜 쓰나

| 항목             | 터미널에서 Ansible                | Ascender                                          |
|------------------|-----------------------------------|---------------------------------------------------|
| 실행             | 담당자 PC나 서버에서 명령         | 웹 화면이나 API                                   |
| 접속 키·비밀번호 | 실행하는 사람이 가지고 있음       | 중앙에 저장, 사용자에게 보이지 않고 실행에만 사용 |
| 권한             | 키를 가진 사람은 모두 실행 가능   | 조직·팀·사용자별로 제한                           |
| 실행 기록        | 따로 남겨야 함                    | 작업마다 자동 저장                                |
| 예약·승인        | cron, 별도 절차                   | 예약 실행, workflow 승인 단계                     |
| 실행 환경        | 각자 설치한 Ansible·collection 판 | Execution Environment 이미지로 고정               |

[⬆ 목차로 돌아가기](#목차)

---

## 3. 구성 요소

```text
+--------------+      +------------------------------ Kubernetes (k3s) ---+
| user         |      |                                                   |
| (web / API)  | ---> |  web  ----->  task  ----->  execution environment | ---> target servers
+--------------+      |   |             |            (runs playbook)      |      (SSH / WinRM)
                      |   +----> PostgreSQL <---+                         |
                      |                                                   |
                      |  operator (creates and maintains the above)       |
                      +---------------------------------------------------+
                                          |
                                          +----> Git repository (playbooks)
```

| 구성 요소             | 역할                                            |
|-----------------------|-------------------------------------------------|
| web                   | 화면과 REST API(`/api/v2/`)                     |
| task                  | 작업 예약과 배분                                |
| Execution Environment | playbook이 실행되는 컨테이너 이미지             |
| PostgreSQL            | 설정, 암호화한 자격증명, 실행 기록              |
| Operator              | Kubernetes에서 위 구성을 만들고 유지하는 관리자 |

Operator 방식이므로 설치하려면 Kubernetes가 필요합니다. 서버 한 대라면 k3s를 씁니다.

[⬆ 목차로 돌아가기](#목차)

---

## 4. 핵심 객체

| 객체                  | 뜻                                                              |
|-----------------------|-----------------------------------------------------------------|
| Organization          | 사용자·팀·자원을 묶는 최상위 단위. 설치 직후 `Default`가 있음   |
| Team, User            | 권한을 받는 대상                                                |
| Inventory             | 대상 host와 group, 변수                                         |
| Credential            | 접속 키·비밀번호·token. 종류(Machine, Source Control 등)가 있음 |
| Project               | playbook 저장소(Git 등). 동기화해야 내용을 앎                   |
| Job Template          | Project의 playbook + Inventory + Credential + 실행 옵션         |
| Workflow Job Template | 여러 template과 승인 단계를 순서로 연결                         |
| Schedule              | template을 정해진 시각에 실행하는 설정                          |
| Job                   | template을 실행한 한 번의 기록                                  |

```text
Project (Git) ──┐
Inventory ──────┼──▶ Job Template ──▶ Job
Credential ─────┘          ▲
                           │
        Workflow Job Template (approval ──▶ job template)
```

Job Template은 "무엇을, 어디에, 어떤 자격으로"를 미리 묶어 둔 것입니다. 사용자는 이 묶음을 실행할 권한만 받고, 안에 든 키는 보지 못합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 5. 작업이 실행되는 흐름

| 순서 | 일어나는 일                                                  |
|------|--------------------------------------------------------------|
| 1    | 사용자가 화면이나 API로 Job Template을 실행(Launch)          |
| 2    | 권한을 확인하고 Job을 만들어 대기열에 둠                     |
| 3    | task가 실행할 곳을 정하고 Execution Environment를 띄움       |
| 4    | Project의 playbook, Inventory, Credential을 실행 환경에 전달 |
| 5    | `ansible-playbook`이 대상에 접속해 실행                      |
| 6    | 출력과 결과(`successful`, `failed`, `error`)를 저장          |

`failed`는 playbook이 실행됐지만 task가 실패한 것이고, `error`는 실행을 시작하지 못한 경우입니다.

[⬆ 목차로 돌아가기](#목차)

---

## 6. 권한

권한은 **대상 객체 + 역할**을 사용자나 팀에 주는 방식입니다.

| 역할의 예 | 할 수 있는 일                           |
|-----------|-----------------------------------------|
| Admin     | 객체 수정과 삭제, 권한 부여             |
| Execute   | template 실행                           |
| Approve   | workflow의 승인 단계를 승인·거부        |
| Read      | 조회                                    |
| Use       | 자격증명·inventory 등을 template에 연결 |

- 조직 단위로 준 역할은 그 조직의 모든 객체에 적용됩니다. 범위가 넓으므로 조심합니다.
- 시스템 관리자(superuser)는 모든 것을 할 수 있습니다. 일상 작업 계정과 나눕니다.

[⬆ 목차로 돌아가기](#목차)

---

## 7. 비밀값을 다루는 방식

| 방식            | 저장 위치            | 특징                                                         |
|-----------------|----------------------|--------------------------------------------------------------|
| 내장 Credential | Ascender DB에 암호화 | 설정이 간단. 암호화 키(`secret_key`)를 잃으면 읽을 수 없음   |
| 외부 조회       | OpenBao·Vault 등     | DB에 값이 없고 실행할 때 가져옴. 저장소가 멈추면 작업도 멈춤 |

어느 방식이든 Ascender 서버에는 대상 서버들의 접속 권한이 모입니다. 접속할 수 있는 사람과 관리자 계정을 좁히고 백업을 보호합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 8. 언제 쓰나

| 잘 맞는 경우                                 | 아직 필요 없는 경우                      |
|----------------------------------------------|------------------------------------------|
| playbook을 여러 사람이 실행                  | 혼자 가끔 실행                           |
| 운영 담당이 아닌 사람에게 정해진 작업만 맡김 | 실행하는 사람이 모두 접속 키를 가져야 함 |
| 운영 서버 키를 나눠 주고 싶지 않음           | Kubernetes를 운영할 여력이 없음          |
| 배포·점검에 승인과 기록이 필요               | CI 도구의 job으로 충분                   |

Ascender를 두면 서버, Kubernetes, DB 백업, 판 갱신이 관리 대상에 더해집니다. 얻는 통제와 기록이 그 부담보다 큰지 따져 봅니다.

[⬆ 목차로 돌아가기](#목차)

---

## 9. 용어 정리

| 용어                  | 정의                                                     |
|-----------------------|----------------------------------------------------------|
| AWX                   | Ansible 웹 UI·API의 상위 오픈소스 프로젝트               |
| Execution Environment | Ansible과 collection, 의존 패키지를 담은 컨테이너 이미지 |
| Operator              | Kubernetes에서 응용의 설치·운영을 자동화하는 controller  |
| RBAC                  | 역할로 권한을 관리하는 방식(Role-Based Access Control)   |
| deploy key            | Git 저장소 하나에만 접근하도록 등록하는 SSH 키           |

[⬆ 목차로 돌아가기](#목차)

---

## 10. 함께 보기

- [Ascender 가이드](ascender_guide.md) — 첫 작업, 권한, 승인, 비밀값 연결, 운영
- [Ascender 설치 가이드](ascender_install.md) — k3s 단일 서버 설치
- [Ansible 설치와 팀 운영](../iac/ansible_install_and_team_operation.md) — 명령줄 Ansible의 팀 운영
- [OpenBao 가이드](../../04_security/hardening/openbao_guide.md) — 비밀값 저장소

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- Ascender 저장소: [github.com/ctrliq/ascender](https://github.com/ctrliq/ascender) — ★★★☆☆
- Ascender Operator: [github.com/ctrliq/ascender-operator](https://github.com/ctrliq/ascender-operator) — ★★★☆☆
- AWX: [github.com/ansible/awx](https://github.com/ansible/awx) — ★★★☆☆

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-12-23

**마지막 업데이트**: 2026-12-23

© 2026 siasia86. Licensed under CC BY 4.0.
