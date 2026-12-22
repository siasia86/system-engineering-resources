# Ansible 설치 및 팀 운영 가이드

## 목차

| 섹션                                                                                                                                               |
|----------------------------------------------------------------------------------------------------------------------------------------------------|
| [1. 개요](#1-개요) / [2. Ubuntu 설치](#2-ubuntu-설치) / [3. Rocky Linux 10 설치](#3-rocky-linux-10-설치)                                           |
| [4. 공통 초기 설정](#4-공통-초기-설정) / [5. 설치 검증](#5-설치-검증) / [6. 디렉터리 구조 (권장)](#6-디렉터리-구조-권장)                           |
| [7. 트러블슈팅](#7-트러블슈팅) / [8. 보안 권장 사항](#8-보안-권장-사항) / [9. 설치 방법 비교](#9-설치-방법-비교)                                   |
| [10. 팀 공동 사용 구성](#10-팀-공동-사용-구성) / [11. 실행 권한 제어](#11-실행-권한-제어) / [12. 감사 로그 및 Git 운영](#12-감사-로그-및-git-운영) |
| [13. 확장: AWX (Ansible Tower 오픈소스)](#13-확장-awx-ansible-tower-오픈소스)                                                                      |

---

## 1. 개요

### Ansible 이란
- 에이전트 없이 SSH 기반으로 다수의 서버를 관리하는 오픈소스 자동화 도구
- YAML 기반 Playbook 으로 인프라를 코드로 관리 (IaC)
- Red Hat 에서 개발/관리

### 아키텍처

```
┌─────────────────────┐         SSH         ┌─────────────────────┐
│   Control Node      │────────────────────>│   Managed Node 1    │
│   (Ansible)         │────────────────────>│   Managed Node 2    │
│                     │────────────────────>│   Managed Node 3    │
└─────────────────────┘                     └─────────────────────┘
  - ansible install                           - Python 3 only
  - Playbook write/run                        - No agent required
  - Inventory manage                          - SSH access allowed
```

### 시스템 요구사항

| 항목     | Control Node (메인)     | Managed Node (대상)   |
|----------|-------------------------|-----------------------|
| Python   | 3.12~3.14 (core 2.21)   | 3.9~3.14 (core 2.21)  |
| OS       | Linux / macOS           | Linux / Windows       |
| 디스크   | 약 300MB 이상           | 최소 설치             |
| 네트워크 | SSH (22/tcp) 아웃바운드 | SSH (22/tcp) 인바운드 |
| 권한     | sudo 권한 필요          | sudo 권한 필요        |

[⬆ 목차로 돌아가기](#목차)

---

## 2. Ubuntu 설치

### 2-1. 시스템 업데이트

```bash
sudo apt update && sudo apt upgrade -y
```

### 2-2. 설치 방법 A: APT (PPA)

```bash
# Ansible 공식 PPA 추가
sudo apt install software-properties-common -y
sudo add-apt-repository --yes --update ppa:ansible/ansible

# Ansible 설치
sudo apt install ansible -y
```

### 2-3. 설치 방법 B: pip

```bash
# pip 설치
sudo apt install python3-pip python3-venv -y

# 가상환경 생성 (권장)
python3 -m venv ~/ansible-venv
source ~/ansible-venv/bin/activate

# Ansible 설치
pip install ansible

# 쉘 시작 시 자동 활성화 (선택)
echo 'source ~/ansible-venv/bin/activate' >> ~/.bashrc
```

### 2-4. 설치 확인

```bash
ansible --version
which ansible
```

[⬆ 목차로 돌아가기](#목차)

---

## 3. Rocky Linux 10 설치

### 3-1. 시스템 업데이트

```bash
sudo dnf update -y
```

### 3-2. 설치 방법 A: DNF (AppStream)

```bash
# Rocky Linux 10 AppStream 저장소에는 ansible-core 만 포함 (전체 ansible 패키지 없음)
sudo dnf install ansible-core -y

# 컬렉션까지 포함한 전체 ansible 패키지가 필요하면 아래 pip 방식 사용
```

### 3-3. 설치 방법 B: pip

```bash
# pip 설치
sudo dnf install python3-pip -y

# 가상환경 생성 (권장)
python3 -m venv ~/ansible-venv
source ~/ansible-venv/bin/activate

# Ansible 설치
pip install ansible

# 쉘 시작 시 자동 활성화 (선택)
echo 'source ~/ansible-venv/bin/activate' >> ~/.bashrc
```

### 3-4. 설치 확인

```bash
ansible --version
which ansible
```

[⬆ 목차로 돌아가기](#목차)

---

## 4. 공통 초기 설정

### 4-1. ansible 전용 사용자 생성 (Linux 컨트롤 노드)

```bash
# Control Node
sudo useradd -m -s /bin/bash ansible

# Managed Node (모든 대상 서버에서 실행)
sudo useradd -m -s /bin/bash ansible
echo "ansible ALL=(ALL) NOPASSWD: ALL" | sudo tee /etc/sudoers.d/ansible
sudo chmod 440 /etc/sudoers.d/ansible
```

🟡 Managed Node에서 패스워드를 설정하지 않습니다. SSH 키 인증만 사용하며, 패스워드 인증은 `/etc/ssh/sshd_config`에서 비활성화합니다.

### 4-2. SSH 키 생성 및 배포

```bash
# Control Node 에서 실행
sudo su - ansible                       # ansible 계정은 비밀번호가 없으므로 sudo로 전환
ssh-keygen -t ed25519 -C "ansible-control" -N ""

# Managed Node 로 키 배포
# 4-1처럼 ansible 계정에 비밀번호가 없으면 ssh-copy-id ansible@... 는 로그인할 수 없어 실패하므로,
# sudo 가 되는 기존 관리자 계정으로 공개키를 넣음 (새로 만든 계정 기준: authorized_keys 를 덮어씀)
# ansible 계정에서 관리자 계정으로 로그인할 수단(비밀번호 또는 키)이 있어야 함. 관리자 키만 받는 서버라면 id_ed25519.pub을 복사해 그 키가 있는 계정에서 실행(파일 경로도 바꿈)
ADMIN=ubuntu   # 환경의 관리자 계정으로 바꿈
for host in 10.0.1.11 10.0.1.12 10.0.2.21; do
    scp ~/.ssh/id_ed25519.pub "$ADMIN@$host:/tmp/ansible.pub"
    ssh -t "$ADMIN@$host" 'sudo install -d -m 700 -o ansible -g ansible /home/ansible/.ssh && sudo install -m 600 -o ansible -g ansible /tmp/ansible.pub /home/ansible/.ssh/authorized_keys && rm /tmp/ansible.pub'
done

# 접속 테스트
ssh ansible@<managed-node-ip>
```

🟡 RHEL 계열(Rocky, Amazon Linux) 컨테이너 시험 환경에서는 `pam_sepermit.so`, `pam_nologin.so` 등이 SELinux 없는 환경에서 SSH 접속을 차단할 수 있습니다. `pam_nologin.so`는 `/etc/nologin`이나 `/run/nologin`(`/var/run/nologin`)이 있으면 root 외 사용자의 로그인을 막으므로 이 파일부터 확인합니다. 그래도 접속되지 않을 때에만 일회용 시험 컨테이너에서 원본을 백업한 뒤 `/etc/pam.d/sshd`와 `/etc/pam.d/sudo`를 최소 설정으로 교체하고, 시험 후 원복합니다:

```bash
# 1) 원인 확인: 파일이 있으면 pam_nologin이 root 외 로그인을 막음
ls -l /etc/nologin /run/nologin
# 시험 컨테이너에 남아 있는 경우에만 삭제
sudo rm -f /run/nologin

# 2) 일회용 시험 컨테이너 전용: 원본 백업 후 최소 설정으로 교체
sudo cp -a /etc/pam.d/sshd /etc/pam.d/sshd.orig
sudo cp -a /etc/pam.d/sudo /etc/pam.d/sudo.orig
printf '#%%PAM-1.0\nauth     sufficient   pam_unix.so\naccount  required     pam_permit.so\nsession  sufficient   pam_unix.so\n' | sudo tee /etc/pam.d/sshd
printf '#%%PAM-1.0\nauth     sufficient   pam_unix.so\naccount  required     pam_permit.so\nsession  sufficient   pam_unix.so\n' | sudo tee /etc/pam.d/sudo

# 3) 시험 후 원복
sudo cp -a /etc/pam.d/sshd.orig /etc/pam.d/sshd
sudo cp -a /etc/pam.d/sudo.orig /etc/pam.d/sudo
```

🟡 위 최소 설정은 `account` 단계를 항상 허용하는 `pam_permit.so`로 바꾸므로 계정 만료 같은 계정 검사가 이루어지지 않고, 원래 파일의 `pam_nologin.so`·`pam_limits.so` 등 다른 검사도 함께 빠집니다. 일회용 시험 컨테이너에만 쓰고 실제 서버나 배포용 이미지(Dockerfile 등)에는 넣지 않습니다.

### 4-3. ansible.cfg 설정

```bash
sudo mkdir -p /etc/ansible
sudo vi /etc/ansible/ansible.cfg
# log_path 파일은 실행 계정(ansible)이 쓸 수 있어야 함
sudo touch /var/log/ansible.log && sudo chown ansible: /var/log/ansible.log
```

```ini
[defaults]
inventory = /etc/ansible/hosts
remote_user = ansible
host_key_checking = True
log_path = /var/log/ansible.log
forks = 10
interpreter_python = auto

[privilege_escalation]
become = True
become_method = sudo
become_user = root
become_ask_pass = False

[ssh_connection]
pipelining = True
ssh_args = -o ControlMaster=auto -o ControlPersist=600s
```

#### 주요 설정 항목 설명

**[defaults]**

| 항목                 | 값                     | 설명                                                                                                          |
|----------------------|------------------------|---------------------------------------------------------------------------------------------------------------|
| `inventory`          | `/etc/ansible/hosts`   | 기본 inventory 파일 경로. `-i` 옵션으로 덮어쓸 수 있습니다.                                                   |
| `remote_user`        | `ansible`              | SSH 접속 시 사용할 원격 계정. 각 호스트에 동일 계정이 있어야 합니다.                                          |
| `host_key_checking`  | `True`                 | SSH host key 확인. 새 호스트는 fingerprint를 확인한 뒤 `known_hosts`에 등록합니다(10-3 참고).                 |
| `log_path`           | `/var/log/ansible.log` | 실행 로그 저장 경로. 실행 계정에 쓰기 권한이 없으면 기록되지 않으므로 파일을 미리 만들어 소유자를 지정합니다. |
| `forks`              | `10`                   | 동시 접속 호스트 수. 호스트가 많을수록 높게 설정하면 속도가 향상됩니다.                                       |
| `interpreter_python` | `auto`                 | 원격 호스트에서 Python 자동 탐색. 경로가 다른 호스트는 inventory에서 개별 지정합니다.                         |

**[privilege_escalation]**

| 항목              | 값      | 설명                                                                            |
|-------------------|---------|---------------------------------------------------------------------------------|
| `become`          | `True`  | 권한 상승 기본 활성화. playbook에서 `become: false`로 개별 비활성화 가능합니다. |
| `become_method`   | `sudo`  | 권한 상승 방법. `sudo` / `su` / `pbrun` 등 선택 가능합니다.                     |
| `become_user`     | `root`  | 상승할 대상 계정.                                                               |
| `become_ask_pass` | `False` | sudo 패스워드 입력 생략. `NOPASSWD` sudoers 설정이 필요합니다.                  |

**[ssh_connection]**

| 항목                  | 값     | 설명                                                                                                |
|-----------------------|--------|-----------------------------------------------------------------------------------------------------|
| `pipelining`          | `True` | 모듈 파일 전송 없이 실행해 SSH 작업 수 감소. 속도가 향상되나 `requiretty` sudoers 설정과 충돌 가능. |
| `ControlMaster=auto`  | -      | SSH 연결 다중화. 동일 호스트 재접속 시 기존 연결 재사용합니다.                                      |
| `ControlPersist=600s` | -      | 마지막 접속 후 10분간 연결 유지. 연속 playbook 실행 시 SSH 재연결 없이 속도가 향상됩니다.           |

🟡 `ansible.cfg` 우선순위: `ANSIBLE_CONFIG` 환경변수 → 현재 디렉터리 → 홈 디렉터리 → `/etc/ansible/ansible.cfg` 순으로 적용됩니다. 프로젝트별 설정이 필요하면 프로젝트 디렉터리에 별도 `ansible.cfg`를 생성합니다.

### 4-4. Inventory 파일 설정

```bash
sudo vi /etc/ansible/hosts
```

```ini
[webservers]
prd-app-web-01 ansible_host=10.0.1.11
prd-app-web-02 ansible_host=10.0.1.12

[dbservers]
prd-db-mysql-01 ansible_host=10.0.2.21
prd-db-mysql-02 ansible_host=10.0.2.22

[gameservers]
prd-app-game-01 ansible_host=10.0.3.31
prd-app-game-02 ansible_host=10.0.3.32
prd-app-game-03 ansible_host=10.0.3.33
prd-app-game-04 ansible_host=10.0.3.34

[production:children]
webservers
dbservers
gameservers

# ansible_python_interpreter 개별 지정 예시 (ansible.cfg auto 설정 덮어씀)
# 우선순위: inventory 변수 > ansible.cfg
# 주의: 대상 Python 2.7·3.6은 ansible-core 2.16까지만 지원 (2.17부터 3.7+, 2.20부터 3.9+)
# [legacy]
# old-host ansible_host=10.0.2.1 ansible_python_interpreter=/usr/bin/python2
#
# [rhel7:vars]
# ansible_python_interpreter=/usr/bin/python3.6
#
# [custom]
# host1 ansible_host=10.0.3.1 ansible_python_interpreter=/usr/local/bin/python3.11
```

#### Inventory 주요 문법

| 문법        | 예시                                            | 설명                    |
|-------------|-------------------------------------------------|-------------------------|
| 호스트 변수 | `host1 ansible_host=10.0.1.1`                   | 호스트별 개별 변수 지정 |
| 그룹        | `[webservers]`                                  | 호스트 묶음             |
| 그룹 변수   | `[webservers:vars]`                             | 그룹 전체에 변수 적용   |
| 중첩 그룹   | `[production:children]`                         | 그룹을 묶는 상위 그룹   |
| 포트 지정   | `host1 ansible_host=10.0.1.1 ansible_port=2222` | 기본 22 외 포트 사용 시 |
| 연결 방식   | `ansible_connection=ssh\|docker\|local`         | SSH 외 연결 방식 지정   |

🟡 inventory 파일은 환경별(dev/qa/stg/prd)로 분리 관리를 권장합니다. 하나의 파일에 모든 환경을 넣으면 실수로 운영 서버에 실행할 위험이 있습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 5. 설치 검증

### 5-1. 연결 테스트

```bash
# 4-2의 SSH 키를 가진 ansible 계정에서 실행. pip(venv)로 설치했다면 이 계정에도 같은 방법으로 설치
# 전체 호스트 ping
ansible all -m ping

# 특정 그룹만
ansible webservers -m ping

# 특정 호스트만
ansible prd-app-web-01 -m ping
```

### 5-2. Ad-hoc 명령 테스트

Ad-hoc 명령은 playbook 없이 단일 모듈을 즉시 실행합니다. 빠른 상태 확인이나 일회성 작업에 사용합니다.

```bash
# 전체 서버 uptime 확인
ansible all -a "uptime"

# 게임 서버 디스크 확인
ansible gameservers -a "df -h"

# 웹 서버 nginx 상태 확인
ansible webservers -m systemd -a "name=nginx"
```

| 옵션      | 설명                                    |
|-----------|-----------------------------------------|
| `-m`      | 모듈 지정 (생략 시 `command` 모듈 사용) |
| `-a`      | 모듈 인자                               |
| `-b`      | become (sudo) 활성화                    |
| `-i`      | inventory 파일 지정                     |
| `--limit` | 실행 대상 호스트/그룹 제한              |
| `-f`      | 동시 실행 수 (forks)                    |

### 5-3. 정상 출력 예시

```
prd-app-web-01 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

[⬆ 목차로 돌아가기](#목차)

---

## 6. 디렉터리 구조 (권장)

```
/etc/ansible/
├── ansible.cfg
├── hosts
└── playbooks/

~/ansible-projects/
├── ansible.cfg              # 프로젝트별 설정 (우선 적용)
├── inventory/
│   ├── dev
│   ├── qa
│   ├── stg
│   ├── prd
│   ├── group_vars/
│   │   ├── all.yml
│   │   ├── webservers.yml
│   │   ├── dbservers.yml
│   │   └── gameservers.yml
│   └── host_vars/
│       └── prd-db-mysql-01.yml
├── roles/
│   ├── common/
│   ├── webserver/
│   ├── database/
│   └── gameserver/
└── playbooks/
    ├── site.yml
    ├── deploy.yml
    └── maintenance.yml
```

### 디렉터리 역할 설명

| 디렉터리/파일                 | 역할                       |
|-------------------------------|----------------------------|
| `inventory/dev\|qa\|stg\|prd` | 환경별 inventory 파일 분리 |
| `group_vars/all.yml`          | 전체 호스트 공통 변수      |
| `group_vars/webservers.yml`   | webservers 그룹 전용 변수  |
| `host_vars/hostname.yml`      | 특정 호스트 전용 변수      |
| `roles/`                      | 재사용 가능한 task 묶음    |
| `playbooks/site.yml`          | 전체 인프라 적용 진입점    |

🟡 `group_vars/`, `host_vars/`는 inventory 파일 또는 playbook 파일과 **같은 디렉터리**에 있어야 자동으로 로드됩니다. 그래서 위 구조는 `inventory/` 아래에 둡니다. 이 위치의 변수는 모든 환경 파일이 함께 읽으므로, 환경마다 값이 다르면 `inventory/dev/`처럼 환경별 디렉터리로 나눕니다.

[⬆ 목차로 돌아가기](#목차)

---

## 7. 트러블슈팅

| 증상                          | 원인                          | 해결 방법                                                        |
|-------------------------------|-------------------------------|------------------------------------------------------------------|
| Host key verification failed  | SSH 호스트 키 불일치          | 재설치 등 정당한 키 변경인지 확인한 뒤 `ssh-keygen -R <host>`    |
| Permission denied (publickey) | SSH 키 미배포 또는 권한 문제  | 공개키 재등록(4-2), 키 파일 권한 600 확인                        |
| sudo: a password is required  | passwordless sudo 미설정      | `/etc/sudoers.d/ansible` 설정 확인                               |
| python: command not found     | Managed Node 에 Python 미설치 | `sudo dnf install python3 -y` 또는 `sudo apt install python3 -y` |
| No hosts matched              | Inventory 호스트명 오타       | `ansible-inventory --list` 로 확인                               |
| Connection timed out          | 네트워크/방화벽 차단          | SSH 포트 (22) 방화벽 허용 확인                                   |

### 디버깅 명령

```bash
# 상세 로그 출력 (-v ~ -vvvv)
ansible all -m ping -vvv

# Inventory 파싱 확인
ansible-inventory --list
ansible-inventory --graph

# 설정 확인
ansible-config dump
```

[⬆ 목차로 돌아가기](#목차)

---

## 8. 보안 권장 사항

### Ansible Vault (민감 정보 암호화)

패스워드, API 키, DB 접속 정보 등 민감 데이터를 암호화하여 Git에 안전하게 저장합니다.

```bash
# 파일 암호화
ansible-vault encrypt vars/secrets.yml

# 암호화된 파일로 Playbook 실행
ansible-playbook playbook.yml --ask-vault-pass

# 파일 내용 확인
ansible-vault view vars/secrets.yml

# 파일 수정
ansible-vault edit vars/secrets.yml
```

vault password를 매번 입력하지 않으려면 파일로 관리합니다:

```bash
# vault password 파일 생성 (Git 제외 필수)
(umask 077; cat > ~/.ansible_vault_pass)   # 비밀번호 한 줄 입력 후 Enter, Ctrl-D (쉘 기록에 남지 않음)
chmod 600 ~/.ansible_vault_pass

# ansible.cfg에 등록
# vault_password_file = ~/.ansible_vault_pass
```

🟡 vault 비밀번호 파일은 절대 Git에 커밋하지 않습니다. `.gitignore`에 추가합니다.

### 보안 체크리스트

- [ ] ansible 전용 사용자 생성 (root 직접 사용 금지)
- [ ] SSH 키 인증만 허용 (패스워드 인증 비활성화)
- [ ] SSH 키 파일 권한 600 설정
- [ ] passwordless sudo 는 ansible 사용자만 허용
- [ ] ansible.cfg, inventory 파일 권한 제한 (640)
- [ ] Ansible Vault 로 민감 정보 암호화
- [ ] 로그 파일 (/var/log/ansible.log) 권한 제한 및 보관
- [ ] SSH 키 정기 교체 (연 1회 이상)

[⬆ 목차로 돌아가기](#목차)

---

## 9. 설치 방법 비교

| 항목        | APT/DNF (패키지 매니저) | pip (Python 패키지)      |
|-------------|-------------------------|--------------------------|
| 설치 난이도 | 쉬움                    | 보통                     |
| 버전 관리   | OS 저장소 버전에 의존   | 최신 버전 즉시 사용 가능 |
| 업데이트    | `apt/dnf upgrade`       | `pip install --upgrade`  |
| 다중 버전   | 불가                    | venv 로 버전별 분리 가능 |
| 의존성 관리 | 자동                    | 수동 (venv 권장)         |
| 작성자 권장 | 테스트/개발 환경        | 프로덕션 환경            |

🟡 pip 설치 시 반드시 가상환경(venv) 사용을 권장합니다. 시스템 Python 패키지와 충돌을 방지합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 10. 팀 공동 사용 구성

### 운영 방식 비교

| 항목         | 공용 Control Node              | Git + 로컬 실행        |
|--------------|--------------------------------|------------------------|
| 초기 구축    | 서버 1대 설정                  | 팀원별 환경 설정       |
| SSH 키 관리  | 서버 1곳에서 관리              | 팀원별 키 관리         |
| 변경 통제    | 래퍼 스크립트 / 파일 권한      | Git PR 리뷰            |
| 감사 추적    | 서버 로그 집중                 | Git 커밋 이력          |
| 환경 일관성  | ✅ 동일 환경 보장              | 🟡 버전 차이 가능      |
| 장애 포인트  | Control Node 장애 시 전원 불가 | 개인 PC 독립적         |
| ISMS 대응    | ✅ 접근 통제 용이              | 🟡 개인 PC 통제 어려움 |
| 권장 팀 규모 | 2~10명                         | 10명 이상              |

🟡 10명 이하 인프라 팀이라면 **공용 Control Node + Git 병행**이 가장 실용적입니다.

### 아키텍처

```
┌──────────────────┐
│  Control Node    │
│  (Shared Server) │
│                  │
│  ansible-admin ──┼── Admin (config/role)
│  user-kim    ────┼── Member A
│  user-park   ────┼── Member B
│  user-lee    ────┼── Member C
└──────────────────┘
         |
         | SSH (ansible service account)
         v
┌──────────────────┐
│  Managed Nodes   │
└──────────────────┘
```

### 10-1. 공용 그룹 및 계정 생성

```bash
# 공용 그룹 생성
sudo groupadd ansible-team

# 팀원별 계정 생성
sudo useradd -m -s /bin/bash -G ansible-team user-kim
sudo useradd -m -s /bin/bash -G ansible-team user-park
sudo useradd -m -s /bin/bash -G ansible-team user-lee

# 관리자 계정
sudo useradd -m -s /bin/bash -G ansible-team ansible-admin
```

### 10-2. 공용 프로젝트 디렉터리

```bash
sudo mkdir -p /opt/ansible
sudo chown ansible-admin:ansible-team /opt/ansible
sudo chmod 2775 /opt/ansible   # setgid 로 그룹 상속
```

```
/opt/ansible/                          # 공용 (ansible-team 그룹)
├── ansible.cfg
├── inventory/
│   ├── dev
│   ├── qa
│   ├── stg
│   ├── prd
│   ├── group_vars/                    # inventory 옆에 두어야 로드됨
│   │   ├── all.yml
│   │   ├── webservers.yml
│   │   ├── dbservers.yml
│   │   └── gameservers.yml
│   └── host_vars/
├── roles/                             # 공용 역할
│   ├── common/
│   ├── webserver/
│   └── gameserver/
├── playbooks/                         # 공용 Playbook
│   ├── deploy.yml
│   └── maintenance.yml
└── .git/                              # Git 으로 변경 이력 관리
```

### 10-3. 공용 ansible.cfg

```ini
[defaults]
inventory = /opt/ansible/inventory/prd
remote_user = ansible
host_key_checking = True
log_path = /var/log/ansible/ansible.log
forks = 10
roles_path = /opt/ansible/roles
interpreter_python = auto
display_args_to_stdout = True

[privilege_escalation]
become = True
become_method = sudo
become_user = root
become_ask_pass = False

[ssh_connection]
pipelining = True
ssh_args = -o ControlMaster=auto -o ControlPersist=600s
```

운영 inventory는 `host_key_checking = True`로 두고, 새 호스트의 host key는 콘솔 등 별도 경로로 fingerprint를 확인한 뒤 `known_hosts`에 등록합니다. 확인 없이 `False`로 두면 중간자 공격을 받은 호스트에도 그대로 접속합니다.

### 10-4. SSH 키 관리

```bash
# 방법 A: 공용 SSH 키 (간단, 감사 추적 약함)
# /opt/ansible/.ssh/ 에 공용 키 배치, ansible-team 그룹 읽기 허용

# 방법 B: 개인 SSH 키 (권장, 감사 추적 가능)
# 각 팀원이 자기 키로 접속, Managed Node 에 각자 키 등록
ssh-keygen -t ed25519 -C "user-kim@control"   # 개인 키는 passphrase 지정
# 공개키(~/.ssh/id_ed25519.pub)는 접속 권한이 있는 관리자가 Managed Node 의
# /home/ansible/.ssh/authorized_keys 에 한 줄씩 추가 (ansible 계정은 비밀번호가 없어 ssh-copy-id 불가)
```

| 방식    | 장점           | 단점                   | ISMS 적합성 |
|---------|----------------|------------------------|-------------|
| 공용 키 | 관리 간편      | 누가 실행했는지 불명확 | ❌          |
| 개인 키 | 감사 추적 가능 | 키 배포 번거로움       | ✅          |

[⬆ 목차로 돌아가기](#목차)

---

## 11. 실행 권한 제어

### 11-1. 환경별 실행 권한 래퍼 스크립트

```bash
#!/bin/bash
# /opt/ansible/bin/run-playbook.sh

ALLOWED_PRD_USERS="ansible-admin user-kim"
CURRENT_USER=$(whoami)
# -i·--inventory·--inventory=·절대경로 어느 형식이든 인자에 prd·stg 경로가 보이면 제한 대상
ENV=$(printf '%s\n' "$@" | grep -oE '(^|[/=_.-])(prd|stg)([/_.-]|$)' | grep -oE 'prd|stg' | head -n1)

if [[ -n "$ENV" ]]; then
    if [[ " $ALLOWED_PRD_USERS " != *" $CURRENT_USER "* ]]; then   # grep -w는 '-'를 단어 경계로 봐 admin·kim 같은 이름도 통과시킴
        echo "❌ $CURRENT_USER 은 $ENV 환경 실행 권한이 없습니다."
        exit 1
    fi
fi

echo "$(date '+%Y-%m-%d %H:%M:%S') [$CURRENT_USER] ansible-playbook $@" >> /var/log/ansible/audit.log
ansible-playbook "$@"
```

```bash
# 실행 권한 설정
sudo chmod 755 /opt/ansible/bin/run-playbook.sh

# 사용 예시
/opt/ansible/bin/run-playbook.sh -i inventory/prd playbooks/deploy.yml
```

🟡 래퍼는 보조 통제입니다. `-i` 없이 `ansible.cfg`의 기본 inventory를 쓰거나 `ansible-playbook`을 직접 실행하면 우회되므로, prd·stg inventory와 vault 비밀번호 파일의 파일 권한(그룹 소유·`640` 등)으로 실제 접근을 막습니다.

### 11-2. 환경별 권한 매트릭스

| 역할          | dev | qa | stg | prd |
|---------------|-----|----|-----|-----|
| ansible-admin | ✅  | ✅ | ✅  | ✅  |
| user-kim      | ✅  | ✅ | ✅  | ✅  |
| user-park     | ✅  | ✅ | ❌  | ❌  |
| user-lee      | ✅  | ✅ | ❌  | ❌  |

[⬆ 목차로 돌아가기](#목차)

---

## 12. 감사 로그 및 Git 운영

### 12-1. 감사 로그 설정

```bash
# 로그 디렉터리 생성
sudo mkdir -p /var/log/ansible
sudo chown ansible-admin:ansible-team /var/log/ansible
sudo chmod 2775 /var/log/ansible
# 처음 만든 사람만 쓰게 되지 않도록 로그 파일을 미리 그룹 쓰기 가능으로 생성
sudo touch /var/log/ansible/ansible.log /var/log/ansible/audit.log
sudo chown ansible-admin:ansible-team /var/log/ansible/ansible.log /var/log/ansible/audit.log
sudo chmod 664 /var/log/ansible/ansible.log /var/log/ansible/audit.log
```

로그 기록 형식.
```
2026-03-24 15:00:00 [user-kim] ansible-playbook -i inventory/prd playbooks/deploy.yml
2026-03-24 15:10:00 [user-park] ansible-playbook -i inventory/dev playbooks/test.yml
```

### 12-2. Git 운영 규칙

```bash
# 초기 Git 설정
cd /opt/ansible
git init -b main --shared=group                # 팀 그룹이 저장소에 쓸 수 있게
printf '.ssh/\n*.retry\n' >> .gitignore         # 10-4 공용 SSH 키 같은 비밀 파일 제외
# 소유자가 아닌 팀원은 한 번 실행: git config --global --add safe.directory /opt/ansible
git add .
git commit -m "initial ansible project"

# 원격 저장소 연결 (GitLab/GitHub)
git remote add origin <repository-url>
git push -u origin main
```

### Git 워크플로

```
팀원 작업 → git pull → 수정 → git commit → git push → (prd 는 PR 리뷰 후 merge)
```

| 환경    | 브랜치 전략                         | 리뷰 필요 여부 |
|---------|-------------------------------------|----------------|
| dev/qa  | main 에서 직접 작업 가능            | 선택           |
| stg/prd | feature 브랜치 → PR → 리뷰 후 merge | 필수           |

[⬆ 목차로 돌아가기](#목차)

---

## 13. 확장: AWX (Ansible Tower 오픈소스)

팀 규모가 커지거나 웹 UI 기반 관리가 필요하면 AWX 도입을 검토합니다.

| 항목          | CLI (현재 방식)           | AWX (웹 UI)                    |
|---------------|---------------------------|--------------------------------|
| 실행 방식     | 터미널에서 명령 실행      | 웹 브라우저에서 버튼 클릭      |
| 권한 관리     | 래퍼 스크립트 / 파일 권한 | RBAC (역할 기반 접근 제어)     |
| 실행 이력     | 로그 파일                 | 웹 UI 에서 조회                |
| 승인 프로세스 | 수동                      | 워크플로 내장                  |
| 스케줄링      | cron                      | 내장 스케줄러                  |
| 도입 시점     | 즉시                      | 팀 10명 이상 또는 ISMS 요구 시 |

🟡 AWX 저장소는 2024-07-02 릴리스 이후 대규모 리팩터링으로 새 릴리스를 중단한 상태입니다. 도입 전 AWX README에서 현재 상태를 확인합니다.

---

## 함께 보기

- [Ansible 기초 가이드](./ansible_basic_guide.md) — 인벤토리, playbook, 검증
- [ansible-lint](./ansible_lint.md) — 팀 공용 저장소의 정적 검사와 CI
- [Jinja2](./jinja2.md) — 템플릿 문법과 `template` 모듈

---

## 참고 자료

- Ansible Documentation: [docs.ansible.com](https://docs.ansible.com/) — ★★★☆☆
- Ansible Installation Guide: [Installing Ansible](https://docs.ansible.com/ansible/latest/installation_guide/index.html) — ★★★☆☆
- ansible-core Support Matrix: [Releases and maintenance](https://docs.ansible.com/ansible/latest/reference_appendices/release_and_maintenance.html) — ★★★☆☆
- Ansible Inventory (group_vars 위치): [How to build your inventory](https://docs.ansible.com/ansible/latest/inventory_guide/intro_inventory.html) — ★★★☆☆
- Rocky Linux 10 AppStream 패키지 목록: [dl.rockylinux.org](https://dl.rockylinux.org/pub/rocky/10/AppStream/x86_64/os/Packages/a/) — ★★★☆☆
- AWX README: [github.com/ansible/awx](https://github.com/ansible/awx) — ★★★☆☆
- pam_nologin(8) (nologin 파일 조건): [man7.org](https://man7.org/linux/man-pages/man8/pam_nologin.8.html) — ★★★☆☆
- pam_permit(8) (항상 허용, 사용 주의): [man7.org](https://man7.org/linux/man-pages/man8/pam_permit.8.html) — ★★★☆☆

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-03-24

**마지막 업데이트**: 2026-12-22

© 2026 siasia86. Licensed under CC BY 4.0.
