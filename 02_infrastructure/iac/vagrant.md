# Vagrant

> 10절의 A·B 서버 구성, 경로, VM 이름은 구성 예시입니다. 자기 환경에 맞게 바꿉니다.

## 목차

| 섹션                                                                                     |
|------------------------------------------------------------------------------------------|
| [1. 개요](#1-개요) / [2. 아키텍처](#2-아키텍처) / [3. 핵심 개념](#3-핵심-개념)           |
| [4. 설치](#4-설치) / [5. 주요 명령어](#5-주요-명령어) / [6. Vagrantfile](#6-vagrantfile) |
| [7. 프로비저닝](#7-프로비저닝) / [8. 멀티 머신](#8-멀티-머신) / [9. Tips](#9-tips)       |
| [10. Ansible + Hyper-V 구성](#10-ansible--hyper-v-구성)                                  |

---

## 1. 개요

VM을 코드로 정의하고 자동으로 생성·관리하는 도구입니다. HashiCorp에서 개발했으며 VirtualBox, VMware, Hyper-V 등 다양한 하이퍼바이저를 지원합니다.

```
┌─────────────────────────────────────────────────────────────┐
│                     Vagrant Flow                            │
│                                                             │
│  Vagrantfile ──> vagrant up ──> VM create + provisioning    │
│                                                             │
│  Provider: VirtualBox / VMware / Hyper-V / libvirt          │
│  Provisioner: shell / Ansible / Chef / Puppet               │
└─────────────────────────────────────────────────────────────┘
```

Docker 대비 독립적인 OS 환경을 제공하므로 systemd, 커널 모듈, Windows Guest 등 컨테이너로 재현하기 어려운 환경에 적합합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 2. 아키텍처

```
┌─────────────────────────────────────────────────────────────┐
│                      Host Machine                           │
│                                                             │
│  vagrant CLI ──> Vagrant Core                               │
│                      │                                      │
│              ┌───────┴────────┐                             │
│              v                v                             │
│         Provider           Provisioner                      │
│     (VirtualBox/VMware)  (shell/Ansible)                    │
│              │                                              │
│              v                                              │
│    ┌───────────────────────┐                                │
│    │  Guest VM (full OS)   │                                │
│    │  - independent kernel │                                │
│    │  - systemd running    │                                │
│    └───────────────────────┘                                │
└─────────────────────────────────────────────────────────────┘
```

[⬆ 목차로 돌아가기](#목차)

---

## 3. 핵심 개념

| 개념          | 설명                                          |
|---------------|-----------------------------------------------|
| Box           | VM 베이스 이미지 (Vagrant Cloud에서 배포)     |
| Vagrantfile   | VM 정의 파일 (Ruby DSL)                       |
| Provider      | VM을 실제로 실행하는 하이퍼바이저             |
| Provisioner   | VM 생성 후 자동 설정 도구 (shell, Ansible 등) |
| Synced Folder | 호스트-게스트 간 공유 디렉터리                |

🟡 공개 box를 내려받던 HCP Vagrant Registry(옛 Vagrant Cloud)는 2026-12-31에 운영을 마칩니다. 이 문서의 `ubuntu/jammy64`·`bento/...` 같은 이름으로 내려받는 방식은 그 뒤 동작하지 않을 수 있으므로 box를 직접 호스팅하는 방법은 [VM 이미지 버전 관리](./vm_image_versioning.md)를 봅니다.

[⬆ 목차로 돌아가기](#목차)

---

## 4. 설치

```bash
# Ubuntu
wget -O - https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor --yes -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt update && sudo apt install vagrant virtualbox
```

```bash
vagrant --version
```

[⬆ 목차로 돌아가기](#목차)

---

## 5. 주요 명령어

```bash
vagrant up                  # VM 생성 + 부팅 + 프로비저닝
vagrant halt                # VM 종료
vagrant suspend             # VM 일시 중지 (상태 저장)
vagrant resume              # 일시 중지 해제
vagrant reload              # 재시작 (Vagrantfile 변경 반영)
vagrant reload --provision  # 재시작 + 프로비저닝 재실행
vagrant destroy             # VM 삭제
vagrant destroy -f          # 확인 없이 삭제
vagrant ssh                 # SSH 접속
vagrant ssh <name>          # 멀티 머신 시 이름 지정
vagrant status              # VM 상태 확인
vagrant box list            # 로컬 box 목록
vagrant box add ubuntu/jammy64  # box 다운로드
```

[⬆ 목차로 돌아가기](#목차)

---

## 6. Vagrantfile

### 기본 구조

```ruby
Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/jammy64"
  config.vm.hostname = "dev-server"

  # 네트워크
  config.vm.network "private_network", ip: "192.168.56.10"
  config.vm.network "forwarded_port", guest: 80, host: 8080

  # 공유 폴더
  config.vm.synced_folder "./src", "/var/www/html"

  # 리소스
  config.vm.provider "virtualbox" do |v|
    v.memory = 2048
    v.cpus   = 2
    v.name   = "dev-server"
  end
end
```

### 주요 Box

| OS                  | Box 이름                                      |
|---------------------|-----------------------------------------------|
| Ubuntu 22.04        | `ubuntu/jammy64`                              |
| Ubuntu 24.04        | `bento/ubuntu-24.04`                          |
| Rocky Linux 9       | `rockylinux/9`                                |
| Amazon Linux 2023   | `bento/amazonlinux-2023`                      |
| Windows Server 2022 | `gusztavvargadr/windows-server-2022-standard` |

[⬆ 목차로 돌아가기](#목차)

---

## 7. 프로비저닝

### Shell

```ruby
config.vm.provision "shell", inline: <<-SHELL
  apt-get update
  apt-get install -y nginx
  systemctl enable nginx
SHELL
```

### Ansible

```ruby
config.vm.provision "ansible" do |ansible|
  ansible.playbook = "playbook.yml"
  ansible.inventory_path = "inventory"   # 직접 만든 inventory가 있을 때만. 빼면 Vagrant가 자동 생성
  ansible.verbose = "v"
end
```

### 프로비저닝 재실행

```bash
vagrant provision           # 실행 중인 VM에 프로비저닝만 재실행
vagrant up --provision      # up 시 강제 프로비저닝
```

[⬆ 목차로 돌아가기](#목차)

---

## 8. 멀티 머신

Ansible 멀티 OS 테스트 환경 예시입니다.

```ruby
Vagrant.configure("2") do |config|

  {
    "ubuntu24"  => { box: "bento/ubuntu-24.04",                          ip: "192.168.56.12" },
    "rocky9"    => { box: "rockylinux/9",                                ip: "192.168.56.13" },
    "win2022"   => { box: "gusztavvargadr/windows-server-2022-standard", ip: "192.168.56.20" },
    "ubuntu22"  => { box: "ubuntu/jammy64",                              ip: "192.168.56.11" },  # 마지막에 정의
  }.each do |name, cfg|
    config.vm.define name do |node|
      node.vm.box      = cfg[:box]
      node.vm.hostname = name
      node.vm.network "private_network", ip: cfg[:ip]

      node.vm.provider "virtualbox" do |v|
        v.memory = 1024
        v.cpus   = 1
      end

      # Windows는 WinRM, Linux는 SSH
      if name.start_with?("win")
        node.vm.communicator = "winrm"
      end

      # 마지막 머신(ubuntu22)에서 Ansible로 전체 머신 일괄 프로비저닝
      if name == "ubuntu22"
        node.vm.provision "ansible" do |ansible|
          ansible.playbook = "site.yml"
          ansible.limit    = "all"
        end
      end
    end
  end

end
```

```bash
vagrant up                  # 전체 VM 생성
vagrant up ubuntu22         # 특정 VM만 생성
vagrant ssh rocky9          # 특정 VM 접속
vagrant destroy -f          # 전체 삭제
```

[⬆ 목차로 돌아가기](#목차)

---

## 9. Tips

```bash
# VM 스냅샷 (provider 지원 필요 — VirtualBox, Hyper-V 등)
vagrant snapshot save   baseline
vagrant snapshot restore baseline
vagrant snapshot list

# box 업데이트
vagrant box update

# SSH 설정 확인 (ansible inventory 작성 시 활용)
vagrant ssh-config
```

공유 폴더 없이 빠른 기동이 필요하면 Vagrantfile에 추가합니다.

```ruby
config.vm.synced_folder ".", "/vagrant", disabled: true
```

🟡 Windows Guest 사용 시 라이선스가 필요합니다. `gusztavvargadr` box는 평가판(180일)입니다.

[⬆ 목차로 돌아가기](#목차)

---

## 10. Ansible + Hyper-V 구성

Linux 대상 Ansible 테스트는 Docker(Molecule)로 수행하고, Windows 대상만 Vagrant + Hyper-V를 사용합니다.

### 구성 다이어그램

```
┌─────────────────────────────────────────────────────────────────────────┐
│  A Server (Linux) — Ansible Control Node                                │
│                                                                         │
│  /opt/ansible/                                                          │
│  ├── playbooks/windows.yml                                              │
│  ├── inventory/windows_hosts                                            │
│  └── roles/                                                             │
│                                                                         │
│  ansible-playbook -i inventory/windows_hosts playbooks/windows.yml      │
│         │              │              │                                 │
└─────────┼──────────────┼──────────────┼─────────────────────────────────┘
          │ WinRM:5985   │ WinRM:5985   │ WinRM:5985
          v              v              v
┌─────────────────────────────────────────────────────────────────────────┐
│  B Server (Windows + Hyper-V) — VM Host                                 │
│                                                                         │
│  Vagrant installed (choco install vagrant)                              │
│  Vagrantfile: C:\vagrant\ansible-test\Vagrantfile                       │
│                                                                         │
│  vagrant up  ──>  Hyper-V  ──>  VM create                               │
│                                                                         │
│  ┌───────────────┐  ┌───────────────┐  ┌───────────────┐                │
│  │  win2019 VM   │  │  win2022 VM   │  │  win2025 VM   │                │
│  │  DHCP IP      │  │  DHCP IP      │  │  DHCP IP      │                │
│  │  WinRM:5985   │  │  WinRM:5985   │  │  WinRM:5985   │                │
│  └───────────────┘  └───────────────┘  └───────────────┘                │
└─────────────────────────────────────────────────────────────────────────┘
```

### 운영 흐름

1. B 서버(Windows)에서 `vagrant up` 실행 → Hyper-V VM 생성 (VM은 External 가상 스위치에 연결. Default Switch는 B 서버 안의 NAT라 A 서버에서 접속할 수 없음)
2. VM IP 확인 (`Get-VM | Get-VMNetworkAdapter | Select VMName, IPAddresses`)
3. A 서버(Linux) inventory에 IP 등록
4. A 서버에서 `ansible-playbook` 실행 → WinRM으로 VM 프로비저닝 (A 서버 Ansible의 Python에 `pywinrm` 설치 필요)

### B 서버 설치 (PowerShell 관리자)

```powershell
# Hyper-V 활성화 (재부팅 필요)
# Windows Server는 대신 Install-WindowsFeature -Name Hyper-V -IncludeManagementTools -Restart (Get-VM 모듈 포함)
Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V -All

# Vagrant 설치
choco install vagrant -y

# 확인
vagrant --version
Get-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V
```

### A 서버 inventory 예시

```ini
[windows]
win2019 ansible_host=192.0.2.11
win2022 ansible_host=192.0.2.12
win2025 ansible_host=192.0.2.13

[windows:vars]
ansible_user=vagrant
ansible_password=vagrant
ansible_connection=winrm
ansible_winrm_transport=ntlm
ansible_winrm_port=5985
ansible_winrm_scheme=http
```

🟡 위 inventory는 격리된 시험 VM용입니다(box 기본 계정 `vagrant`/`vagrant`, HTTP 5985의 NTLM). 시험망 밖에서는 HTTPS(5986)를 쓰고 비밀번호는 [Ansible Vault](./ansible_vault.md) 등으로 inventory 밖에 둡니다.

### 역할 분담

| 대상                          | 도구              | 실행 위치        |
|-------------------------------|-------------------|------------------|
| Linux (Ubuntu, Rocky, AL2023) | Molecule + Docker | A 서버 (Linux)   |
| Windows (2019, 2022, 2025)    | Vagrant + Hyper-V | B 서버 (Windows) |

[⬆ 목차로 돌아가기](#목차)

---

## 함께 보기

- [Hyper-V](../windows_server/hyper_v.md) — Hyper-V 설치, 가상 스위치, VM 운영
- [VM 이미지 버전 관리](./vm_image_versioning.md) — box 버전 고정·갱신, catalog 직접 호스팅(HCP Vagrant는 2026-12-31 운영 종료)

---

## 참고 자료

- Vagrant Documentation: [developer.hashicorp.com/vagrant/docs](https://developer.hashicorp.com/vagrant/docs) — ★★★☆☆
- Vagrant Cloud (Box 검색, 2026-12-31 운영 종료 예정): [portal.cloud.hashicorp.com/vagrant/discover](https://portal.cloud.hashicorp.com/vagrant/discover) — ★★★☆☆
- Vagrant snapshot 명령: [developer.hashicorp.com/vagrant/docs/cli/snapshot](https://developer.hashicorp.com/vagrant/docs/cli/snapshot) — ★★★☆☆
- Vagrant Ansible Provisioner (병렬 실행 예시): [developer.hashicorp.com/vagrant/docs/provisioning/ansible](https://developer.hashicorp.com/vagrant/docs/provisioning/ansible) — ★★★☆☆
- Amazon Linux 2 FAQ (2026-06-30 지원 종료): [aws.amazon.com/amazon-linux-2/faqs](https://aws.amazon.com/amazon-linux-2/faqs/) — ★★★☆☆

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-05-15

**마지막 업데이트**: 2026-12-22

© 2026 siasia86. Licensed under CC BY 4.0.
