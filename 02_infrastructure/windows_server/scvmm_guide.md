# SCVMM (System Center Virtual Machine Manager) 가이드

SCVMM은 Microsoft의 엔터프라이즈급 VM 중앙 관리 플랫폼입니다.
여러 Hyper-V 호스트에 분산된 VM을 한 곳에서 프로비저닝, 모니터링, 관리합니다.

🟡 이 문서는 **VMM 2022 / VMM 2025** 기준으로 작성되었습니다. 버전별 차이가 있는 항목은 해당 섹션에 명시합니다.

## 목차

| 섹션                                                                        |
|-----------------------------------------------------------------------------|
| [1. 개요](#1-개요) / [2. 아키텍처](#2-아키텍처) / [3. 설치](#3-설치)        |
| [4. Hyper-V 호스트 관리](#4-hyper-v-호스트-관리) / [5. VM 관리](#5-vm-관리) |
| [6. 네트워크 및 스토리지](#6-네트워크-및-스토리지) / [7. 자동화](#7-자동화) |
| [8. 모니터링](#8-모니터링) / [9. 타 도구 비교](#9-타-도구-비교)             |

---

## 1. 개요

### SCVMM이란?

Microsoft System Center 제품군의 인프라 관리 컴포넌트입니다.
단일 콘솔에서 Hyper-V 호스트, 물리 서버, 스토리지, 네트워크를 통합 관리합니다.

```
SCVMM 없음 — 서버마다 개별 접속
  관리자 → Hyper-V Host A 직접 접속 → VM 생성
  관리자 → Hyper-V Host B 직접 접속 → VM 생성
  관리자 → Hyper-V Host C 직접 접속 → VM 생성

SCVMM 있음 — 중앙 콘솔에서 통합 관리
  관리자 → SCVMM 콘솔
              ├─→ Hyper-V Host A
              ├─→ Hyper-V Host B
              └─→ Hyper-V Host C
```

### System Center 제품군 내 위치

| 제품      | 약자  | 역할                           |
|-----------|-------|--------------------------------|
| **VMM**   | SCVMM | VM/인프라 관리                 |
| **SCOM**  | SCOM  | 모니터링 (Operations Manager)  |
| **SCCM**  | SCCM  | 엔드포인트 관리 (ConfigMgr)    |
| **SCDPM** | DPM   | 백업/복구                      |
| **SCO**   | SCO   | 워크플로 자동화 (Orchestrator) |

### 주요 기능

| 기능                    | 설명                                              |
|-------------------------|---------------------------------------------------|
| **VM 프로비저닝**       | 템플릿 기반 VM 대량 생성                          |
| **라이브 마이그레이션** | 서비스 중단 없이 VM을 다른 호스트로 이동          |
| **패브릭 관리**         | 호스트, 네트워크, 스토리지 통합 관리              |
| **베어메탈 배포**       | 물리 서버에 OS 배포 후 Hyper-V 호스트로 자동 등록 |
| **프라이빗 클라우드**   | 셀프서비스 포털 구성                              |
| **SDN 관리**            | 소프트웨어 정의 네트워크 구성                     |
| **역할 기반 접근**      | 팀별 권한 분리 (관리자/운영자/셀프서비스)         |
| **PowerShell 연동**     | 모든 작업 자동화 가능                             |

### 관리 가능한 대상

| 대상                   | 지원 수준                |
|------------------------|--------------------------|
| Hyper-V 호스트         | ✅ 완전 지원             |
| VMware ESXi            | 🟡 제한적 (vCenter 경유) |
| Citrix XenServer       | ❌ 미지원                |
| 물리 서버 (Bare Metal) | ✅ OS 배포까지           |
| SAN/NAS 스토리지       | ✅ 완전 지원             |
| 가상 네트워크/SDN      | ✅ 완전 지원             |
| KVM/Proxmox            | ❌ 미지원                |
| Docker/Kubernetes      | ❌ Azure Arc 별도 필요   |

[⬆ 목차로 돌아가기](#목차)

---

## 2. 아키텍처

### 구성 요소

```
┌──────────────────────────────────────────────────────────┐
│                      SCVMM Components                    │
│                                                          │
│  SCVMM Server          - core management server          │
│  SCVMM Console         - admin GUI (installable on PC)   │
│  SCVMM DB (SQL Server) - state/config store              │
│  VMM Agent             - installed on each Hyper-V host  │
└──────────────────────────────────────────────────────────┘
         │
         ├─→ Hyper-V Host 01 (VMM Agent)
         │     └─→ VM, VM, VM
         ├─→ Hyper-V Host 02 (VMM Agent)
         │     └─→ VM, VM
         └─→ Hyper-V Host 03 (VMM Agent)
               └─→ VM, VM, VM
```

### 통신 포트

Microsoft Learn 공식 문서(Identify VMM ports and protocols) 기준입니다.

| 포트        | 방향                                                | 용도                      |
|-------------|-----------------------------------------------------|---------------------------|
| 8100        | 콘솔 → VMM 서버                                     | HTTP (WCF)                |
| 8101        | 콘솔 → VMM 서버                                     | HTTPS (WCF)               |
| 8102        | 콘솔 → VMM 서버                                     | Net.TCP (WCF)             |
| 80          | VMM 서버 → VMM Agent                                | WinRM                     |
| 135         | VMM 서버 → VMM Agent                                | RPC                       |
| 139         | VMM 서버 → VMM Agent                                | NetBIOS                   |
| 445         | VMM 서버 → VMM Agent                                | SMB (TCP)                 |
| 443         | VMM 서버 → VMM Agent                                | HTTPS, BITS 데이터 채널   |
| 5985        | VMM 서버 → VMM Agent                                | WinRM 제어 채널           |
| 5986        | VMM 서버 → VMM Agent                                | WinRM SSL 제어 채널       |
| 1433        | VMM 서버 → 원격 SQL Server                          | TDS (SQL Server listener) |
| 22          | VMM 서버 → VMware ESXi                              | SFTP                      |
| 443         | VMM 서버 → VMware ESXi                              | HTTPS                     |
| 443         | VMM 서버 → BMC (베어메탈)                           | SMASH over WS-Management  |
| 623         | VMM 서버 → BMC (베어메탈)                           | IPMI                      |
| 8102        | VMM 서버 → WDS PXE provider                         | WCF                       |
| 8101        | VMM 서버 → Windows PE agent                         | WCF 제어 채널             |
| 8103        | VMM 서버 → Windows PE agent                         | WCF, time sync            |
| 49152~65535 | VMM 서버 ↔ Hyper-V 호스트/파일 서버/라이브러리 서버 | 동적 포트 범위            |

🟡 같은 포트(443, 8101, 8102)가 통신 상대에 따라 다른 용도로 재사용됩니다. 방화벽 규칙은 통신 방향(콘솔·서버·Agent·SQL·BMC)별로 구분해서 적용합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 3. 설치

### 사전 요구사항

| 항목        | 요구사항                                                                                                  |
|-------------|-----------------------------------------------------------------------------------------------------------|
| OS          | VMM 2022: Windows Server 2022 / VMM 2025: Windows Server 2025 (Hyper-V를 실행하는 서버에는 설치하지 않음) |
| CPU         | VMM 서버 최소 8코어 2GHz, 권장 16코어 2.66GHz                                                             |
| RAM         | VMM 서버 최소 4GB, 권장 16GB / SQL Server 별도 서버 시 최소 8GB, 권장 16GB                                |
| 디스크      | VMM 서버 최소 4GB, 권장 10GB / VMM DB 최소 50GB, 권장 200GB                                               |
| 컴퓨터 이름 | 15자 이하 (NetBIOS 제한, 초과 시 설치 실패)                                                               |
| SQL Server  | VMM 2022: 2016/2017/2019/2022(UR1부터) / VMM 2025: 2019/2022/2025 지원                                    |
| Windows ADK | VMM 설치 전 설치 (Windows PE Add-on 별도 설치)                                                            |
| 도메인      | Active Directory 도메인 가입 필수                                                                         |
| 서비스 계정 | 도메인 계정 또는 gMSA 권장 (로컬 계정은 고가용성 구성 불가)                                               |

### 설치 순서

```
1. Active Directory 도메인 구성
        │
        v
2. SQL Server 설치
        │
        v
3. Windows ADK 설치
        │
        v
4. 서비스 계정 생성 (AD)
        │
        v
5. SCVMM 서버 설치
        │
        v
6. SCVMM 콘솔 설치 (관리자 PC)
        │
        v
7. Hyper-V 호스트 등록
```

### 2단계: SQL Server 준비

```powershell
# SQL Server 설치 후 방화벽 포트 허용
New-NetFirewallRule `
    -DisplayName "SQL Server" `
    -Direction Inbound `
    -Protocol TCP `
    -LocalPort 1433 `
    -Action Allow

# SQL Server Browser — named instance 사용 시에만 필요
# 기본 인스턴스(MSSQLSERVER) 사용 시 고정 포트 1433을 직접 사용하므로 생략 가능
# Set-Service -Name SQLBrowser -StartupType Automatic
# Start-Service SQLBrowser
```

### 3단계: Windows ADK 설치

```powershell
# ADK 다운로드 후 무인 설치 (Deployment Tools)
.\adksetup.exe /quiet /norestart /features OptionId.DeploymentTools

# Windows PE는 ADK와 별도인 Add-on 설치 파일로 설치
.\adkwinpesetup.exe /quiet /norestart /features OptionId.WindowsPreinstallationEnvironment
```

### 4단계: 서비스 계정 생성

```powershell
# 도메인 컨트롤러에서 실행
Import-Module ActiveDirectory

New-ADUser `
    -Name "svc-scvmm" `
    -SamAccountName "svc-scvmm" `
    -AccountPassword (Read-Host -AsSecureString "svc-scvmm password") `
    -PasswordNeverExpires $true `
    -Enabled $true

# SCVMM 서버에서 실행: 로컬 관리자 그룹에 추가
Add-LocalGroupMember -Group "Administrators" -Member "DOMAIN\svc-scvmm"
```

### 5단계: SCVMM 서버 무인 설치

설치 미디어의 응답 파일 `VMServer.ini`를 편집한 후 설치합니다. 서비스 계정 암호는 INI가 아니라 setup.exe 인자로 전달합니다.

```ini
[OPTIONS]
CompanyName=MyCompany
CreateNewSqlDatabase=1
SqlInstanceName=MSSQLSERVER
SqlMachineName=sql-server.example.com
SqlDatabaseName=VirtualManagerDB
IndigoTcpPort=8100
IndigoHTTPSPort=8101
IndigoNETTCPPort=8102
IndigoHTTPPort=8103
WSManTcpPort=5985
BitsTcpPort=443
VmmServiceLocalAccount=0
ProgramFiles=C:\Program Files\Microsoft System Center\Virtual Machine Manager
```

```powershell
# 무인 설치 실행
.\setup.exe /server /i /f C:\Temp\VMServer.ini `
    /VmmServiceDomain DOMAIN `
    /VmmServiceUserName svc-scvmm `
    /VmmServiceUserPassword <SERVICE_ACCOUNT_PASSWORD> `
    /IACCEPTSCEULA
```

### 6단계: 콘솔 설치 (관리자 PC)

```powershell
# 콘솔만 설치
.\setup.exe /client /i /IACCEPTSCEULA /f C:\Temp\VMClient.ini
```

### 방화벽 규칙 일괄 등록

```powershell
# VMM 서버에서는 8100~8103, Hyper-V 호스트(Agent)에서는 443·5985·5986만 남겨 실행 (2절 통신 포트의 방향 기준)
$ports = @(8100, 8101, 8102, 8103, 443, 5985, 5986)
foreach ($port in $ports) {
    New-NetFirewallRule `
        -DisplayName "SCVMM Port $port" `
        -Direction Inbound `
        -Protocol TCP `
        -LocalPort $port `
        -Action Allow
}
```

### 설치 확인

```powershell
# SCVMM 서비스 상태 확인
Get-Service -Name SCVMMService

# SCVMM 서버 연결 테스트
Get-SCVMMServer -ComputerName "scvmm-server.example.com"
```

🟡 도메인 가입과 SQL Server 준비가 선행되지 않으면 설치가 실패합니다. 순서를 반드시 지킵니다.

[⬆ 목차로 돌아가기](#목차)

---

## 4. Hyper-V 호스트 관리

### 호스트 등록

```powershell
Import-Module VirtualMachineManager

# SCVMM 서버 연결
$vmmServer = Get-SCVMMServer -ComputerName "scvmm-server.example.com"

# 자격증명 설정
$credential = Get-SCRunAsAccount -Name "HyperV-Admin"

# Hyper-V 호스트 추가
Add-SCVMHost `
    -ComputerName "hyperv-host01.example.com" `
    -Credential $credential `
    -VMHostGroup (Get-SCVMHostGroup -Name "All Hosts")

# 호스트 전체 목록 확인
Get-SCVMHost | Select-Object Name, OperatingSystem, LogicalCPUCount, AvailableMemory
```

### 베어메탈 물리 서버 배포

빈 물리 서버에 OS를 배포하고 Hyper-V 호스트로 자동 등록합니다.

🟡 이 절차의 PXE 부팅은 WDS(Windows Deployment Services)를 씁니다. WDS 서버 역할과 WDS의 PXE 기능은 Windows Server 2028(프리뷰)부터 deprecated이므로 새로 구성할 때 확인합니다.

```
Empty physical server
  │
  └─→ SCVMM PXE boot
        │
        ├─→ OS image deploy (Windows Server 2022)
        ├─→ Hyper-V role auto install
        ├─→ Network config
        └─→ Register as Hyper-V host
```

```powershell
# 베어메탈 서버를 Hyper-V 호스트로 프로비저닝
# 대상 서버에 OS를 새로 설치하므로 기존 디스크 데이터가 지워짐. BMC 주소를 확인하고 실행
# (사전 조건: VMM에 PXE 서버 추가, 호스트 프로필 생성)
$bmcAccount  = Get-SCRunAsAccount -Name "BMC-Admin"
$computer    = Find-SCComputer -BMCAddress "192.0.2.100" -BMCRunAsAccount $bmcAccount -BMCProtocol "IPMI"
$hostProfile = Get-SCVMHostProfile -Name "HyperV-Profile"

New-SCVMHost `
    -ComputerName "hyperv-host03" `
    -VMHostProfile $hostProfile `
    -SMBiosGuid $computer.SMBIOSGUID `
    -BMCAddress $computer.BMCAddress `
    -BMCRunAsAccount $bmcAccount `
    -BMCProtocol "IPMI"
```

### 라이브 마이그레이션

서비스 중단 없이 VM을 다른 호스트로 이동합니다.

```powershell
# VM을 다른 호스트로 이동
# -Path 없는 아래 형태는 클러스터 노드 사이 라이브 마이그레이션 등에 해당. 네트워크 전송 방식이면 -Path 지정 필요
Move-SCVirtualMachine `
    -VM (Get-SCVirtualMachine -Name "web-server-01") `
    -VMHost (Get-SCVMHost -ComputerName "hyperv-host02.example.com")
```

[⬆ 목차로 돌아가기](#목차)

---

## 5. VM 관리

### 템플릿 기반 VM 생성

```powershell
# 템플릿 및 호스트 조회
$template = Get-SCVMTemplate -Name "WS2022-Template"
$vmhost   = Get-SCVMHost -ComputerName "hyperv-host01.example.com"

# VM 생성
New-SCVirtualMachine `
    -Name "web-server-01" `
    -VMTemplate $template `
    -VMHost $vmhost `
    -Path "C:\VMs"

# VM 시작
Start-SCVirtualMachine -VM (Get-SCVirtualMachine -Name "web-server-01")
```

### VM 기본 관리

```powershell
# VM 전체 목록
Get-SCVirtualMachine | Select-Object Name, Status, HostName

# VM 시작/재시작/중지 (-VM에는 VM 개체를 넘김)
$vm = Get-SCVirtualMachine -Name "web-server-01"
Start-SCVirtualMachine -VM $vm
Reset-SCVirtualMachine -VM $vm    # 실행 중인 VM을 강제로 껐다 켬. 정상 재부팅은 Stop -Shutdown 후 Start
Stop-SCVirtualMachine  -VM $vm -Shutdown    # 게스트 OS를 통한 정상 종료 (강제 전원 끄기는 -Force)

# VM 스냅샷 생성
New-SCVMCheckpoint -VM $vm -Name "before-patch"

# 스냅샷 복원 (Get-SCVMCheckpoint에는 -Name이 없어 이름으로 거름)
$checkpoint = Get-SCVMCheckpoint -VM $vm |
    Where-Object { $_.Name -eq "before-patch" }
Restore-SCVMCheckpoint -VMCheckpoint $checkpoint

# VM 삭제 (디스크 파일까지 지워지므로 필요할 때만 따로 실행. 파일을 남기려면 -SkipFileRemoval)
# Remove-SCVirtualMachine -VM $vm
```

### VMware 연동 (제한적)

```powershell
# VMware vCenter 연결
$vcenterAccount = Get-SCRunAsAccount -Name "vCenter-Admin"
Add-SCVirtualizationManager `
    -ComputerName "vcenter.example.com" `
    -Credential $vcenterAccount `
    -TCPPort 443

# VMware(ESXi) 호스트의 VM 조회
Get-SCVMHost | Where-Object { $_.VirtualizationPlatform -like "VMware*" } |
    ForEach-Object { $_.VMs }
```

| 기능                 | Hyper-V | VMware ESXi |
|----------------------|---------|-------------|
| VM 생성/삭제         | ✅      | ✅          |
| VM 시작/중지         | ✅      | ✅          |
| 라이브 마이그레이션  | ✅      | 🟡 제한적   |
| 모니터링             | ✅      | ✅          |
| V2V 변환 (VMware→HV) | ✅      | -           |

[⬆ 목차로 돌아가기](#목차)

---

## 6. 네트워크 및 스토리지

### 가상 네트워크 관리

```powershell
# 논리 네트워크 생성
New-SCLogicalNetwork -Name "Production-Network"

# VM 네트워크 생성
New-SCVMNetwork `
    -Name "VM-Production" `
    -LogicalNetwork (Get-SCLogicalNetwork -Name "Production-Network")

# 가상 스위치 생성 (호스트의 물리 NIC에 연결)
$vmhost      = Get-SCVMHost -ComputerName "hyperv-host01.example.com"
$hostAdapter = Get-SCVMHostNetworkAdapter -VMHost $vmhost -Name "Ethernet"
New-SCVirtualNetwork `
    -Name "ExternalSwitch" `
    -VMHost $vmhost `
    -VMHostNetworkAdapters $hostAdapter
```

### 스토리지 관리

```powershell
# 스토리지 공급자 등록 (iSCSI/FC SAN, SMI-S CIM-XML 공급자)
$storageAccount = Get-SCRunAsAccount -Name "Storage-Admin"
Add-SCStorageProvider `
    -Name "SAN-Storage" `
    -NetworkDeviceName "https://san-storage.example.com" `
    -TCPPort 5989 `
    -RunAsAccount $storageAccount

# 스토리지 풀 조회
Get-SCStoragePool

# 논리 디스크 생성 (크기는 MB 단위)
New-SCStorageLogicalUnit `
    -StoragePool (Get-SCStoragePool -Name "Pool-01") `
    -Name "LUN-web-01" `
    -DiskSizeMB 102400
```

[⬆ 목차로 돌아가기](#목차)

---

## 7. 자동화

### PowerShell 기본 패턴

```powershell
# SCVMM 모듈 로드 및 연결
Import-Module VirtualMachineManager
$vmmServer = Get-SCVMMServer -ComputerName "scvmm-server.example.com"

# VM 일괄 생성 예시
$hosts    = Get-SCVMHost | Where-Object { $_.AvailableMemory -gt 4096 }
$template = Get-SCVMTemplate -Name "WS2022-Template"

# $Host는 PowerShell 상수 자동 변수이므로 반복 변수 이름으로 쓰지 않음
foreach ($targetHost in $hosts) {
    $vmName = "auto-vm-$($targetHost.Name)"
    New-SCVirtualMachine `
        -Name $vmName `
        -VMTemplate $template `
        -VMHost $targetHost `
        -Path "C:\VMs"
    Write-Output "Created: $vmName on $($targetHost.Name)"
}
```

### Ansible WinRM 연동

SCVMM 없이 Ansible로 Hyper-V를 직접 관리하는 패턴입니다.

```ini
# inventory.ini
[hyperv_hosts]
hyperv-host01.example.com
hyperv-host02.example.com

[hyperv_hosts:vars]
ansible_connection=winrm
ansible_winrm_transport=ntlm
ansible_port=5985
# 계정은 ansible_user·ansible_password(Ansible Vault 권장)로 지정
# 제어 노드에는 pywinrm과 ansible.windows 컬렉션이 필요
```

```yaml
# playbook: create_vm.yml
- name: Hyper-V VM 생성
  hosts: hyperv_hosts
  tasks:
    # community.windows에는 Hyper-V VM 모듈이 없어 Hyper-V cmdlet을 실행
    - name: VM 생성
      ansible.windows.win_powershell:
        script: |
          if (-not (Get-VM -Name web-server-01 -ErrorAction SilentlyContinue)) {
            New-VM -Name web-server-01 -MemoryStartupBytes 2GB -Generation 2
            Set-VMProcessor -VMName web-server-01 -Count 2
          }
```

### Terraform Hyper-V provider

```hcl
terraform {
  required_providers {
    hyperv = {
      source  = "taliesins/hyperv"
      version = "1.2.1"
    }
  }
}

# 접속 정보는 HYPERV_HOST·HYPERV_USER·HYPERV_PASSWORD 환경 변수나 provider "hyperv" 블록으로 지정
# (기본값은 127.0.0.1:5986 HTTPS)
resource "hyperv_machine_instance" "web_server" {
  name                 = "web-server-01"
  generation           = 2
  processor_count      = 2
  dynamic_memory       = true
  memory_startup_bytes = 2147483648 # 2GB
  memory_maximum_bytes = 4294967296 # 4GB

  network_adaptors {
    name        = "eth0"
    switch_name = "ExternalSwitch"
  }

  # disk.vhdx는 미리 있어야 함 (hyperv_vhd 리소스 등으로 생성)
  hard_disk_drives {
    path = "C:\\VMs\\web-server-01\\disk.vhdx"
  }
}
```

[⬆ 목차로 돌아가기](#목차)

---

## 8. 모니터링

### 기본 상태 확인

```powershell
# 호스트 리소스 현황
Get-SCVMHost | Select-Object Name, CPUUtilization, AvailableMemory, OverallState

# VM 상태 전체 조회
Get-SCVirtualMachine | Select-Object Name, Status, HostName, CPUCount, Memory

# 비정상 VM 필터링
Get-SCVirtualMachine | Where-Object { $_.Status -ne "Running" }

# 호스트별 VM 수
Get-SCVMHost | ForEach-Object {
    $vmCount = (Get-SCVirtualMachine -VMHost $_).Count
    [PSCustomObject]@{
        Host    = $_.Name
        VMCount = $vmCount
        MemFree = "$($_.AvailableMemory) MB"
    }
}
```

### SCOM 연동

```
SCVMM + SCOM 조합
  SCVMM → 프로비저닝/관리
  SCOM  → 성능 모니터링/알림
```

```powershell
# SCOM 연결 구성 (VMM 관리 서버에 Operations Manager 콘솔 설치 필요)
$vmmCredential = Get-Credential
New-SCOpsMgrConnection `
    -OpsMgrServer "scom-server.example.com" `
    -UseVMMServerServiceAccount `
    -VMMServerCredential $vmmCredential
```

[⬆ 목차로 돌아가기](#목차)

---

## 9. 타 도구 비교

### SCVMM vs vCenter vs Proxmox

| 항목          | SCVMM                         | vCenter (VMware)         | Proxmox         |
|---------------|-------------------------------|--------------------------|-----------------|
| 하이퍼바이저  | Hyper-V 전용 (ESXi 제한 지원) | ESXi 전용                | KVM/LXC         |
| 비용          | 유료 (System Center 라이선스) | 유료 (고가)              | 무료 (커뮤니티) |
| 주요 고객     | Microsoft 엔터프라이즈        | 대기업 표준              | 중소기업/학습   |
| GUI           | Windows 콘솔                  | 웹 UI                    | 웹 UI           |
| 자동화        | PowerShell / REST API         | PowerCLI / REST API      | API / Terraform |
| 베어메탈 배포 | ✅                            | ✅ (vSphere Auto Deploy) | 🟡 제한적       |
| SDN 관리      | ✅                            | ✅ (NSX)                 | 🟡 제한적       |

### SCVMM vs Kubernetes

| 항목          | SCVMM                | Kubernetes              |
|---------------|----------------------|-------------------------|
| 관리 대상     | VM (가상 머신)       | 컨테이너                |
| 워크로드      | 레거시 앱, MSSQL, AD | 마이크로서비스, 신규 앱 |
| 자동 스케일링 | 🟡 제한적            | ✅                      |
| 자동 복구     | 🟡 클러스터링 별도   | ✅ Self-healing         |
| 현업 추세     | 레거시 유지          | 신규 프로젝트 표준      |

> 현업 대기업/금융 환경은 **SCVMM으로 레거시 VM 유지 + Kubernetes로 신규 서비스 도입**하는 혼용 구조가 일반적입니다.

### Azure Arc 확장

온프레미스 SCVMM을 Azure 포털에서 관리할 수 있습니다.

```
SCVMM + Azure Arc
  │
  ├─→ On-premises Hyper-V VM → Azure portal management
  ├─→ Azure Policy apply
  └─→ Azure Monitor integration
```

[⬆ 목차로 돌아가기](#목차)

---

## 함께 보기

- [Hyper-V](./hyper_v.md) — 단일 호스트의 설치와 VM 운영

---

## 참고 자료

- Microsoft Learn: [learn.microsoft.com/system-center/vmm](https://learn.microsoft.com/en-us/system-center/vmm/) — ★★★☆☆
- Microsoft Evaluation Center: [microsoft.com/evalcenter](https://www.microsoft.com/en-us/evalcenter/download-system-center-2025) — ★★★☆☆
- Microsoft Learn: [VMM system requirements](https://learn.microsoft.com/en-us/system-center/vmm/system-requirements?view=sc-vmm-2025) — ★★★☆☆
- Microsoft Learn: [Install VMM (command line)](https://learn.microsoft.com/en-us/system-center/vmm/install?view=sc-vmm-2025) — ★★★☆☆
- Microsoft Learn: [Install the VMM console](https://learn.microsoft.com/en-us/system-center/vmm/install-console?view=sc-vmm-2025) — ★★★☆☆
- Microsoft Learn: [Identify VMM ports and protocols](https://learn.microsoft.com/en-us/system-center/vmm/plan-ports-protocols?view=sc-vmm-2025) — ★★★☆☆
- Microsoft Learn: [New-SCOpsMgrConnection](https://learn.microsoft.com/en-us/powershell/module/virtualmachinemanager/new-scopsmgrconnection?view=systemcenter-ps-2025) — ★★★☆☆
- Microsoft Learn: [Add-SCVirtualizationManager](https://learn.microsoft.com/en-us/powershell/module/virtualmachinemanager/add-scvirtualizationmanager?view=systemcenter-ps-2025) — ★★★☆☆
- Microsoft Learn: [New-SCVMHost](https://learn.microsoft.com/en-us/powershell/module/virtualmachinemanager/new-scvmhost?view=systemcenter-ps-2025) — ★★★☆☆ (확인일 2026-11-16)
- Microsoft Learn: [Get-SCVMCheckpoint](https://learn.microsoft.com/en-us/powershell/module/virtualmachinemanager/get-scvmcheckpoint?view=systemcenter-ps-2025) — ★★★☆☆ (확인일 2026-11-16)
- Microsoft Learn: [New-SCVirtualNetwork](https://learn.microsoft.com/en-us/powershell/module/virtualmachinemanager/new-scvirtualnetwork?view=systemcenter-ps-2025) — ★★★☆☆ (확인일 2026-11-16)
- Microsoft Learn: [Set up VMware servers in the VMM compute fabric](https://learn.microsoft.com/en-us/system-center/vmm/manage-vmware-hosts?view=sc-vmm-2025) — ★★★☆☆ (확인일 2026-11-16)
- Terraform Registry: [taliesins/hyperv](https://registry.terraform.io/providers/taliesins/hyperv/latest/docs/resources/machine_instance) — ★★★☆☆
- [windows_server_key_concepts.md](./windows_server_key_concepts.md)

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-08-21

**마지막 업데이트**: 2026-12-22

© 2026 siasia86. Licensed under CC BY 4.0.
