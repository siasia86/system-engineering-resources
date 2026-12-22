# Windows Server 핵심 개념

<!-- reference: _reference/windows_server_concepts_notes.md -->

Windows Server 운영에 필요한 핵심 기술 개념을 정리합니다. 서버 역할과 기능, 설치 옵션과 서비스 채널, 스토리지(NTFS·ReFS, Storage Spaces, S2D), 클러스터링, 보안 기능(Credential Guard, Shielded VM 등), 네트워크(DNS·DHCP·SDN), 가상화와 컨테이너, 업데이트와 Hotpatch, 원격 관리, Active Directory를 다룹니다.

에디션·코어 라이선스·CAL·AVMA 키·컨테이너 라이선스·평가판 전환·수명주기·Azure 혜택은 [windows_server_editions_licensing.md](./windows_server_editions_licensing.md)에서 다룹니다. 이 문서의 "에디션" 행은 기능을 쓸 수 있는 에디션만 짧게 표시합니다.

## 목차

| 섹션                                                                   |
|------------------------------------------------------------------------|
| [1. 서버 역할과 기능](#1-서버-역할과-기능)                             |
| [2. 설치 옵션과 서비스 채널](#2-설치-옵션과-서비스-채널)               |
| [3. 스토리지](#3-스토리지)                                             |
| [4. 클러스터링](#4-클러스터링)                                         |
| [5. 보안](#5-보안)                                                     |
| [6. 네트워크](#6-네트워크)                                             |
| [7. 가상화와 컨테이너](#7-가상화와-컨테이너)                           |
| [8. 업데이트와 Hotpatch](#8-업데이트와-hotpatch)                       |
| [9. 원격 관리](#9-원격-관리)                                           |
| [10. Active Directory (AD)](#10-active-directory-ad)                   |
| [11. Windows Server 2025 주요 변경](#11-windows-server-2025-주요-변경) |

---

## 전체 개념 인덱스

| 섹션       | 용어                                                                    |
|------------|-------------------------------------------------------------------------|
| 역할·기능  | [역할, 역할 서비스, 기능](#역할-역할-서비스-기능)                       |
| 설치·채널  | [Server Core vs Desktop Experience](#server-core-vs-desktop-experience) |
| 설치·채널  | [LTSC vs Annual Channel](#ltsc-vs-annual-channel)                       |
| 스토리지   | [NTFS vs ReFS](#ntfs-vs-refs)                                           |
| 스토리지   | [Storage Spaces](#storage-spaces)                                       |
| 스토리지   | [Storage Spaces Direct (S2D)](#storage-spaces-direct-s2d)               |
| 스토리지   | [Cluster Shared Volume (CSV)](#cluster-shared-volume-csv)               |
| 스토리지   | [Storage Replica](#storage-replica)                                     |
| 클러스터링 | [Failover Clustering](#failover-clustering)                             |
| 클러스터링 | [Quorum](#쿼럼-quorum-개념)                                             |
| 보안       | [vTPM](#vtpm-virtual-trusted-platform-module)                           |
| 보안       | [BitLocker](#bitlocker)                                                 |
| 보안       | [Secure Boot](#secure-boot)                                             |
| 보안       | [Credential Guard](#credential-guard)                                   |
| 보안       | [Shielded VM](#shielded-vm-보호된-가상-머신)                            |
| 보안       | [Host Guardian Service (HGS)](#host-guardian-service-hgs)               |
| 보안       | [SMB 보안 기본값](#smb-보안-기본값)                                     |
| 네트워크   | [DNS Server](#dns-server)                                               |
| 네트워크   | [DHCP Server](#dhcp-server)                                             |
| 네트워크   | [SDN](#sdn-software-defined-networking)                                 |
| 네트워크   | [Network Controller](#network-controller)                               |
| 네트워크   | [Software Load Balancer (SLB)](#software-load-balancer-slb)             |
| 네트워크   | [RAS Gateway](#ras-gateway)                                             |
| 가상화     | [Hyper-V 개요](#hyper-v-개요)                                           |
| 가상화     | [Generation 1 vs 2 VM](#generation-1-vs-generation-2-vm)                |
| 가상화     | [Hyper-V 컨테이너 격리 모드](#hyper-v-컨테이너-격리-모드)               |
| 가상화     | [AVMA](#avma-automatic-virtual-machine-activation)                      |
| 가상화     | [SDDC](#sddc-software-defined-datacenter)                               |
| 업데이트   | [업데이트 도구](#업데이트-도구)                                         |
| 업데이트   | [Hotpatch](#hotpatch)                                                   |
| 원격 관리  | [원격 관리 도구](#원격-관리-도구)                                       |
| AD         | [Forest / Domain / OU](#논리-구조)                                      |
| AD         | [Domain Controller / RODC / GC](#물리-구조)                             |
| AD         | [FSMO 5개 역할](#fsmo-flexible-single-master-operation-역할)            |
| AD         | [Kerberos / NTLM](#인증-프로토콜)                                       |
| AD         | [GPO](#gpo-group-policy-object)                                         |

[⬆ 목차로 돌아가기](#목차)

---

## 1. 서버 역할과 기능

### 역할, 역할 서비스, 기능

Windows Server는 설치 직후 최소 구성으로 시작하고, 필요한 서비스를 **역할(Role)**과 **기능(Feature)**으로 추가합니다.

| 구분                       | 의미                                      | 예                                                   |
|----------------------------|-------------------------------------------|------------------------------------------------------|
| 역할 (Role)                | 서버가 네트워크에 제공하는 주된 서비스    | AD DS, DNS Server, DHCP Server, Hyper-V, Web (IIS)   |
| 역할 서비스 (Role Service) | 역할 아래의 세부 구성 요소                | File Server, DFS Namespaces, Certification Authority |
| 기능 (Feature)             | 역할을 보조하거나 서버 자체에 더하는 기능 | Failover Clustering, BitLocker, Multipath I/O        |

#### 주요 역할

| 역할                                  | 용도                                      | 이 문서 위치                      |
|---------------------------------------|-------------------------------------------|-----------------------------------|
| Active Directory Domain Services      | 디렉터리·인증·정책 중앙 관리              | [10. AD](#10-active-directory-ad) |
| DNS Server                            | 이름 확인, AD DC 위치 확인                | [DNS Server](#dns-server)         |
| DHCP Server                           | IP 주소·옵션 자동 할당                    | [DHCP Server](#dhcp-server)       |
| File and Storage Services             | 파일 공유, DFS, 중복 제거, Storage Spaces | [3. 스토리지](#3-스토리지)        |
| Hyper-V                               | 서버 가상화                               | [Hyper-V 개요](#hyper-v-개요)     |
| Web Server (IIS)                      | 웹 애플리케이션 호스팅                    | [IIS](./iis.md)                   |
| Windows Server Update Services (WSUS) | 사내 업데이트 승인·배포                   | [업데이트 도구](#업데이트-도구)   |
| Active Directory Certificate Services | 사내 PKI(인증서 발급)                     | -                                 |
| Remote Desktop Services               | 원격 데스크톱 세션·앱 게시                | -                                 |

🟡 대부분의 역할은 Standard·Datacenter에서 모두 제공됩니다. 에디션별 차이가 있는 역할·기능은 [에디션 문서의 기능 비교](./windows_server_editions_licensing.md#기능-비교)를 참고합니다.

```powershell
# 설치 가능한 역할·기능 목록과 설치 상태
Get-WindowsFeature

# 역할 설치 (관리 도구 포함)
Install-WindowsFeature -Name DNS, DHCP -IncludeManagementTools

# 원격 서버에 설치
Install-WindowsFeature -Name Web-Server -ComputerName srv01.example.com
```

[⬆ 목차로 돌아가기](#목차)

---

## 2. 설치 옵션과 서비스 채널

### Server Core vs Desktop Experience

Windows Server 설치 시 선택하는 두 가지 설치 옵션입니다.

```text
Server Core                      Desktop Experience
  ┌──────────────────┐           ┌──────────────────────┐
  │  CLI only        │           │  GUI + CLI           │
  │  (PowerShell,    │           │  (Explorer, MMC,     │
  │   SConfig, SSH)  │           │   Server Manager...) │
  └──────────────────┘           └──────────────────────┘
  Attack surface ↓               Admin convenience ↑
  Memory usage ↓                 Install size ↑
  Update count ↓                 Reboot frequency ↑
```

| 항목        | Server Core                            | Desktop Experience    |
|-------------|----------------------------------------|-----------------------|
| GUI         | ❌                                     | ✅                    |
| 메모리 절약 | 수백 MB~수 GB (역할에 따라)            | 기준                  |
| 공격 표면   | 작음 (설치 구성 요소 적음)             | 큼                    |
| 로컬 관리   | SConfig, PowerShell (2022부터 기본 쉘) | 로컬 GUI + PowerShell |
| 원격 관리   | PowerShell 원격, WAC, SSH, RSAT        | 동일                  |
| MS 권장     | **권장** (보안·경량화)                 | 필요한 경우에만       |
| 전환        | 설치 후 전환 불가 (2016+, 재설치 필요) | 동일                  |

🟡 일부 기능(Remote Desktop Session Host·Gateway·Web Access, Internet Printing, Windows Search 등)은 Desktop Experience로 설치했을 때만 제공됩니다. 역할 계획 단계에서 설치 옵션을 먼저 정합니다.

🟡 Microsoft 공식 권장은 **Server Core**입니다. Desktop Experience는 GUI가 필요한 레거시 도구 호환이 필요한 경우에 선택합니다.

---

### LTSC vs Annual Channel

2023년 9월부터 Windows Server는 두 가지 서비스 채널로 배포됩니다.

| 항목       | Long-Term Servicing Channel (LTSC) | Annual Channel (AC)                           |
|------------|------------------------------------|-----------------------------------------------|
| 출시 주기  | 보통 2~3년 (2019, 2022, 2025)      | 보통 12개월 (예: version 23H2)                |
| 지원 기간  | Mainstream 5년 + Extended 5년      | Mainstream 18개월 + Extended 6개월            |
| 설치 옵션  | Server Core, Desktop Experience    | 컨테이너 호스트용 Server Core만               |
| 권장 용도  | 일반 서버, 인프라 역할, SDDC, HCI  | 빠른 기능 도입이 필요한 컨테이너 호스트       |
| 업그레이드 | 현재 위치 업그레이드 가능          | 다음 AC 릴리스는 클린 설치                    |
| 라이선스   | 모든 라이선스 프로그램             | Software Assurance 고객 등 (에디션 문서 참고) |

```powershell
# LTSC/AC 구분 (2022 이상). 제품 이름은 같으므로 OSDisplayVersion으로 구분
Get-ComputerInfo | Format-List WindowsProductName, OSDisplayVersion
# 예: Windows Server 2022 LTSC → 21H2, Annual Channel → 23H2
```

[⬆ 목차로 돌아가기](#목차)

---

## 3. 스토리지

### NTFS vs ReFS

| 항목                       | NTFS                                           | ReFS (Resilient File System)                                         |
|----------------------------|------------------------------------------------|----------------------------------------------------------------------|
| 성격                       | 범용 파일 시스템                               | 가용성·무결성·대용량 중심 파일 시스템                                |
| 최대 볼륨·파일 크기        | 8 PB (2019+, 클러스터 2 MB. 기본 4 KB는 16 TB) | 35 PB                                                                |
| 부팅 볼륨                  | ✅                                             | ❌                                                                   |
| 무결성                     | -                                              | 메타데이터 체크섬, 선택적 데이터 체크섬(integrity streams), scrubber |
| VM 작업 가속               | -                                              | Block clone, Sparse VDL (VHDX 생성·병합 가속)                        |
| 디스크 할당량·ODX·트랜잭션 | ✅                                             | ❌                                                                   |
| 데이터 중복 제거           | ✅                                             | ✅ (2019+)                                                           |
| 파일 시스템 암호화(EFS)    | ✅                                             | ✅ (2025만)                                                          |
| CSV Direct I/O             | ✅                                             | ❌ (redirected mode로 동작)                                          |

권장 배치:

| 환경                                    | 권장 파일 시스템 | 이유                                                                    |
|-----------------------------------------|------------------|-------------------------------------------------------------------------|
| OS·부팅 볼륨, 범용 파일 서버            | NTFS             | 범용·호환성, ReFS는 부팅 불가                                           |
| Storage Spaces Direct (가상화 워크로드) | **ReFS**         | Microsoft 권장: mirror-accelerated parity, block clone, 자동 복구       |
| Storage Spaces (공유 SAS, 아카이브)     | ReFS             | 미러·패리티 사본으로 손상 자동 복구. 공유 SAS 구성은 2019부터 개발 중단 |
| SAN 기반 CSV (Hyper-V VM 저장소)        | **NTFS**         | ReFS CSV는 Direct I/O를 쓰지 않음                                       |
| SAN에서 thin provisioning·TRIM·ODX 필요 | NTFS             | ReFS의 thin provisioning·TRIM은 Storage Spaces 전용이고 ODX는 미지원    |
| 백업 대상                               | ReFS             | Block clone으로 합성 전체 백업 가속                                     |

---

### Storage Spaces

물리 디스크 여러 개를 묶어 하나의 논리 볼륨으로 사용하는 소프트웨어 기반 스토리지 기능입니다.
별도의 하드웨어 RAID 컨트롤러 없이 Windows Server 자체에서 RAID와 유사한 기능을 제공합니다.

```text
[HDD 1] [HDD 2] [HDD 3] [SSD 1]
    └──────────┬──────────┘
          Storage Pool
               │
     ┌──────────────────┐
     │   Virtual Disk   │
     │ (Mirror / Parity)│
     └──────────────────┘
               │
          Volume (drive letter)
```

| 항목        | 내용                                                     |
|-------------|----------------------------------------------------------|
| 에디션      | Standard · Datacenter 모두 지원                          |
| 복원력      | Simple(RAID 0), Mirror(RAID 1/10), Parity(RAID 5/6)      |
| 디스크 유형 | HDD, SSD, NVMe 혼용 가능 (티어링으로 자동 배치)          |
| 관리 도구   | Windows Admin Center, PowerShell (`Get-StoragePool`)     |
| S2D와 차이  | Storage Spaces = 단일 서버용, S2D = 다중 서버 클러스터용 |

#### 복원력 유형

| 유형             | 최소 디스크 | 내용                                | 유효 용량 |
|------------------|-------------|-------------------------------------|-----------|
| Simple           | 1개         | 스트라이핑 (장애 보호 없음)         | 100%      |
| Two-way Mirror   | 2개         | 양방향 미러링, 1개 디스크 장애 허용 | ~50%      |
| Three-way Mirror | 5개         | 삼방향 미러링, 2개 디스크 장애 허용 | ~33%      |
| Single Parity    | 3개         | RAID 5 유사, 1개 디스크 장애 허용   | ~67%      |
| Dual Parity      | 7개         | RAID 6 유사, 2개 디스크 장애 허용   | 50~80%    |

---

### Storage Spaces Direct (S2D)

Storage Spaces를 **클러스터 전체**로 확장한 기능입니다. 각 서버의 내장 디스크를 클러스터 공유 스토리지로 사용해 별도의 SAN/NAS 없이 HCI(Hyper-Converged Infrastructure)를 구성합니다.

```text
┌──────────────────────────────────────────────────────────┐
│              S2D Cluster (4-node example)                │
│                                                          │
│  [Node 1]    [Node 2]    [Node 3]    [Node 4]            │
│  NVMe/SSD    NVMe/SSD    NVMe/SSD    NVMe/SSD            │
│  HDD x 4     HDD x 4     HDD x 4     HDD x 4             │
│      │           │           │           │               │
│      └──────────S2D Storage Pool─────────┘               │
│                       │                                  │
│              Cluster Shared Volume (CSV)                 │
│                       │                                  │
│         Hyper-V VMs use CSV as shared storage            │
└──────────────────────────────────────────────────────────┘
```

| 항목          | 내용                                                         |
|---------------|--------------------------------------------------------------|
| 에디션        | **Datacenter**, Datacenter: Azure Edition (Standard 불가)    |
| 최소 노드     | 2대 (권장 4대 이상)                                          |
| 캐시 계층     | NVMe/SSD → 캐시, HDD → 용량 계층 (자동 티어링)               |
| 파일 시스템   | **ReFS 권장** (mirror-accelerated parity는 S2D의 ReFS에서만) |
| 네트워크      | RDMA 지원 NIC 권장 (iWARP 또는 RoCE)                         |
| 외장 스토리지 | 불필요 (내장 디스크만 사용)                                  |
| 관리          | Windows Admin Center, PowerShell (`Enable-ClusterS2D`)       |
| 2025 추가     | Thin provisioned 볼륨, 고정→thin 변환                        |
| 사용 예       | Azure Local(구 Azure Stack HCI), 프라이빗 클라우드, VDI 환경 |

#### S2D 캐시 동작 방식

```text
쓰기 요청
    │
    ▼
[NVMe/SSD 캐시]  ← 빠른 임시 저장
    │
    ▼ (비동기 드레인)
[HDD 용량 계층]  ← 영구 저장

읽기 요청
    │
    ├── 캐시 히트 → [NVMe/SSD]에서 바로 반환
    └── 캐시 미스 → [HDD]에서 읽고 캐시에 올림
```

🟡 S2D는 Storage Spaces의 확장이므로 Mirror/Parity 복원력 유형이 동일하게 적용됩니다.

🟡 위 복원력 표의 Dual Parity "7개"는 단일 서버 Storage Spaces의 디스크 수 기준입니다. S2D의 Dual Parity는 fault domain(서버 노드) 4개 이상이 기준입니다.

🟡 Microsoft는 가상화 워크로드의 mirror-accelerated parity를 아카이브·백업 용도로만 권장하고, 랜덤 I/O가 많은 VM에는 three-way mirror를 권장합니다.

---

### Cluster Shared Volume (CSV)

Failover Cluster의 여러 노드가 **동시에 하나의 볼륨에 읽기/쓰기**할 수 있게 하는 클러스터 파일 시스템 계층입니다.

```text
일반 클러스터 볼륨
  → 소유 노드(Owner Node) 1대만 접근 가능
  → 다른 노드는 네트워크를 경유(redirected I/O)

CSV
  → 모든 노드가 직접 접근 가능 (direct I/O, NTFS 기준)
  → VM 라이브 마이그레이션 중에도 I/O 중단 없음
```

| 항목       | 내용                                                       |
|------------|------------------------------------------------------------|
| 에디션     | Standard · Datacenter 모두 지원 (Failover Cluster 포함 시) |
| 파일시스템 | NTFS 또는 ReFS 위에 구성                                   |
| 주요 용도  | Hyper-V VM 스토리지, Scale-Out File Server                 |
| 특징       | 노드 간 볼륨 소유권 이전 없이 Failover 가능                |
| S2D와 관계 | S2D 클러스터는 CSV를 기반으로 동작                         |

🟡 ReFS로 포맷한 CSV는 Storage Spaces·S2D·SAN 어디서든 Direct I/O를 쓰지 않고 **redirected mode**로 동작합니다. 그래서 **SAN 기반 CSV에는 NTFS**를 사용하고, **S2D에서는 ReFS가 Microsoft 권장**입니다(S2D는 ReFS의 block clone·자동 복구 이점이 더 큽니다).

---

### Storage Replica

서버 또는 클러스터 간 볼륨을 **블록 단위로 복제**하는 재해복구(DR) 기능입니다. 스토리지 벤더 독립적으로 동작합니다.

| 항목      | 내용                                                                                 |
|-----------|--------------------------------------------------------------------------------------|
| 에디션    | Standard: 1 partnership·1 resource group·단일 2TB 볼륨 제한 / **Datacenter: 무제한** |
| 복제 방식 | 동기(Synchronous): RPO=0, 비동기(Asynchronous): 지연 허용                            |
| 대상      | 서버↔서버, 클러스터↔클러스터, 사이트 간 DR                                           |
| 요구 사항 | 전용 로그 볼륨 필요, 별도 네트워크 권장                                              |
| 장애조치  | Storage Replica 자체는 자동 Failover 없음 → Failover Cluster 조합                    |
| 2025 추가 | 복제 데이터 압축, Enhanced Log(블록 복제 성능 개선)                                  |

```text
동기 복제 (Synchronous)
  쓰기 요청 → [원본] → 네트워크 → [복제본 확인] → 완료 응답
  RPO = 0 (데이터 손실 없음), 단 네트워크 지연이 성능에 영향

비동기 복제 (Asynchronous)
  쓰기 요청 → [원본] → 즉시 완료 응답
                 └──> 백그라운드로 [복제본]에 전송
  RPO > 0 (일부 데이터 손실 가능), 장거리 사이트 간 적합
```

[⬆ 목차로 돌아가기](#목차)

---

## 4. 클러스터링

### Failover Clustering

여러 서버(노드)가 클러스터를 구성해 한 노드 장애 시 다른 노드가 자동으로 역할을 이어받는 **고가용성(HA)** 기능입니다.

```text
정상 상태
  [Node A] Active ──서비스──> 클라이언트
  [Node B] Standby

Node A 장애 발생
  [Node A] X
  [Node B] Active ──서비스──> 클라이언트  (자동 failover)
```

| 항목       | 내용                                                                           |
|------------|--------------------------------------------------------------------------------|
| 에디션     | Standard · Datacenter 모두 지원                                                |
| 최소 노드  | 2대                                                                            |
| 쿼럼       | 클러스터 결정 투표 (노드 과반수 또는 디스크/파일 공유 감시)                    |
| 스토리지   | 공유 SAN/iSCSI 또는 S2D                                                        |
| 주요 역할  | Hyper-V, SQL Server, 파일 서버, DHCP                                           |
| S2D와 관계 | S2D는 Failover Cluster 위에서 동작 (스토리지 레이어)                           |
| 2025 추가  | Hyper-V 작업 그룹 클러스터(AD 도메인 미가입 노드)에서 라이브 마이그레이션 지원 |

#### 쿼럼 (Quorum) 개념

```text
쿼럼: 클러스터가 동작 결정을 내리는 데 필요한 "투표 과반수"

2노드 클러스터:
  Node A (1표) + Node B (1표) = 2표
  → 한 노드 장애 시 1표만 남음 (과반수 미달 → 클러스터 중단)
  → 해결: 파일 공유 감시(File Share Witness) 추가 → 3표 중 2표 확보

4노드 클러스터:
  Node A + B + C + D = 4표
  → 1개 노드 장애 시 3표 남음 (과반수 확보 → 클러스터 유지)
  → 2개 노드 동시 장애 시 2표 남음 (4표 중 2표는 과반수 미달 → 감시 추가 시 5표 중 3표 확보)
```

🟡 2노드 클러스터는 반드시 **쿼럼 감시(Witness)** 를 설정해야 합니다.

🟡 GPU partitioning(GPU-P) VM의 계획되지 않은 장애 대비(클러스터 HA)는 Datacenter가 필요합니다. Standard의 GPU-P는 독립 서버 간 계획된 라이브 마이그레이션까지입니다.

[⬆ 목차로 돌아가기](#목차)

---

## 5. 보안

### vTPM (Virtual Trusted Platform Module)

물리 서버의 TPM 칩을 가상 머신 내부에서 에뮬레이션하는 기능입니다. Shielded VM의 핵심 구성 요소입니다.

```text
물리 서버
  └── [Hyper-V 하이퍼바이저]
        └── [VM]
              └── vTPM  ← 물리 TPM처럼 동작하는 가상 칩
                    └── BitLocker 키 보관
                    └── 플랫폼 측정값(PCR) 저장
                    └── 보안 부팅 검증
```

| 항목     | 내용                                                        |
|----------|-------------------------------------------------------------|
| 에디션   | Standard · Datacenter 모두 지원 (Generation 2 VM에서만)     |
| 용도     | BitLocker 드라이브 암호화, Shielded VM, Windows Hello       |
| 물리 TPM | 호스트에 물리 TPM 2.0 불필요 (vTPM은 소프트웨어 에뮬레이션) |
| 키 보호  | VM 키 관리자(Key Protector)로 vTPM 키 암호화 보관           |

---

### BitLocker

드라이브 전체를 암호화하는 Windows 기본 제공 기능입니다. 서버에서는 OS 볼륨 및 데이터 볼륨 모두 암호화에 사용됩니다.

| 항목        | 내용                                                         |
|-------------|--------------------------------------------------------------|
| 암호화 방식 | AES-128 또는 AES-256 (XTS-AES 모드)                          |
| 키 보관     | TPM, TPM+PIN, TPM+USB, USB 키만, 암호                        |
| Shielded VM | VM 디스크 암호화에 BitLocker 사용 (vTPM이 키 보관)           |
| 관리        | `manage-bde`, PowerShell `Enable-BitLocker`, AD 키 백업 가능 |

```text
BitLocker 보호 흐름 (TPM 사용 시)
  부팅
    │
    ▼
  TPM이 부팅 측정값 확인
    │
    ├── 측정값 일치 → 볼륨 키 해제 → 정상 부팅
    └── 측정값 불일치 (디스크 이동/부팅 변조) → 복구 키 요구
```

---

### Secure Boot

UEFI 펌웨어 레벨에서 부팅 로더의 **디지털 서명을 검증**하는 보안 기능입니다. 승인되지 않은 OS나 부트킷(bootkit)이 로드되는 것을 차단합니다.

| 항목        | 내용                                    |
|-------------|-----------------------------------------|
| 동작 위치   | UEFI 펌웨어 (OS 로드 전 단계)           |
| VM 적용     | Generation 2 VM에서만 사용 가능         |
| Shielded VM | Secure Boot 활성화 필수 조건            |
| 서명 DB     | `db` (허용), `dbx` (차단) 목록으로 관리 |

---

### Credential Guard

가상화 기반 보안(VBS)으로 격리된 LSA 프로세스(`LSAIso.exe`)에 도메인 자격 증명을 보관해 Pass-the-Hash·Pass-the-Ticket 같은 자격 증명 탈취를 막는 기능입니다.

```text
일반 구성
  [LSASS 프로세스] ── NTLM 해시, Kerberos TGT 보관
        └── 관리자 권한 악성코드가 메모리 덤프로 탈취 가능

Credential Guard 구성
  [일반 OS]          [VBS 격리 영역]
  LSASS  ── RPC ──>  LSAIso (비밀 보관)
        └── 관리자 권한으로도 격리 영역 메모리 접근 불가
```

| 항목             | 내용                                                                            |
|------------------|---------------------------------------------------------------------------------|
| 보호 대상        | NTLM 암호 해시, Kerberos TGT, 도메인 자격 증명으로 저장된 앱 자격 증명          |
| 요구 사항        | VBS, Secure Boot (TPM·UEFI lock은 권장)                                         |
| VM에서 사용      | Generation 2 VM + 호스트 IOMMU 필요. 호스트 측 공격은 막지 못함                 |
| 2025 기본 활성화 | 요구 사항을 충족하는 **도메인 가입·비 DC** 서버에서 기본 활성화(UEFI lock 없음) |
| 도메인 컨트롤러  | 권장하지 않음 (보안 이점 없음, 호환성 문제 가능)                                |
| 깨지는 기능      | Kerberos DES, Kerberos 무제한 위임, TGT 추출, NTLMv1                            |

🟡 2025로 올리기 전에 Credential Guard를 명시적으로 비활성화한 서버는 업그레이드 후에도 비활성 상태를 유지합니다. 무제한 위임·NTLMv1에 의존하는 레거시 앱은 2025 배포 전에 시험합니다.

---

### Shielded VM (보호된 가상 머신)

악의적인 Hyper-V 관리자나 침해된 호스트로부터 VM을 보호하는 기능입니다. Shielded VM을 실행하는 호스트(Guarded Host)는 Datacenter 에디션이어야 합니다.

🟡 Microsoft의 제거·폐기 기능 목록(2026-11-16 갱신)은 Shielded VM이 Windows Server 2028(프리뷰)에서 제거된다고 적고 대안으로 Trusted VM을 안내합니다. 새로 도입하기 전에 확인합니다.

```text
일반 Hyper-V 환경
  호스트 관리자
    └── VM 디스크 파일 직접 접근 가능
    └── VM 메모리 덤프 가능
    └── VM 스냅샷 복사 가능

Shielded VM 환경
  호스트 관리자
    └── VM 디스크 → BitLocker 암호화 (접근 불가)
    └── VM 기동 → HGS 승인 필요
    └── 미승인 호스트에서 기동 시도 → 거부
```

#### Shielded VM 구성 요소

| 구성 요소                         | 역할                                                           |
|-----------------------------------|----------------------------------------------------------------|
| **Host Guardian Service (HGS)**   | 어떤 호스트가 신뢰할 수 있는지 증명·승인하는 서비스            |
| **Guarded Host**                  | HGS로부터 승인받아 Shielded VM을 실행할 수 있는 Hyper-V 호스트 |
| **Shielded VM**                   | vTPM + BitLocker + Secure Boot로 보호된 Generation 2 VM        |
| **Shielding Data File (.PDK)**    | VM 암호화 키, RDP 인증서, 관리자 암호 등을 암호화 보관         |
| **Template Disk (서명된 디스크)** | 신뢰할 수 있는 OS 디스크 (서명 검증으로 변조 감지)             |

#### 동작 흐름

```text
1. HGS 구성
   └── 신뢰할 수 있는 호스트 등록 (TPM 기반 또는 호스트 키 기반 증명)

2. Shielded VM 배포 요청
   └── 호스트 → HGS에 증명 요청
         ├── 증명 성공 → 키 해제 → VM 기동 허용
         └── 증명 실패 → VM 기동 거부

3. VM 실행 중
   └── 디스크: BitLocker 암호화 (vTPM 키 보관)
   └── 메모리: 덤프·디버거 접근 차단 (호스트 관리자 접근 불가)
```

| 항목      | 내용                                                                                 |
|-----------|--------------------------------------------------------------------------------------|
| 에디션    | Guarded Host(Host Guardian Hyper-V Support): Datacenter / HGS 서버 자체: 모든 에디션 |
| 전제 조건 | Generation 2 VM, HGS 인프라 구성 필요                                                |
| 증명 방식 | TPM 기반(권장), 호스트 키 기반(2019+), AD 기반(2019부터 deprecated)                  |
| 보호 대상 | 악의적 내부자, 침해된 패브릭, VM 도난                                                |

---

### Host Guardian Service (HGS)

Shielded VM 인프라의 핵심 서비스입니다. 호스트가 신뢰할 수 있는 상태인지 증명하고, 증명된 호스트에만 VM 복호화 키를 제공합니다.

```text
┌───────────────────────────────────────────────────────┐
│                    HGS Cluster                        │
│                                                       │
│  [Attestation Service]     [Key Protection Service]   │
│  Verify host health        Provide / deny VM keys     │
└───────────────────────────┬───────────────────────────┘
                            │
          ┌─────────────────┴─────────────────┐
          │                                   │
   [Guarded Host A]                   [Guarded Host B]
   Attestation OK -> VM start OK      Attestation FAIL -> VM blocked
```

| 항목      | 내용                                              |
|-----------|---------------------------------------------------|
| 구성      | 가용성을 위해 물리 서버 3대 클러스터 권장         |
| 독립 배치 | 별도 AD 포리스트에 배치 권장 (관리 도메인과 분리) |

#### 증명 모드

| 모드                    | 신뢰 근거                                | 상태                                    |
|-------------------------|------------------------------------------|-----------------------------------------|
| TPM-trusted             | TPM 2.0 측정값, 코드 무결성 정책, 기준선 | 가장 강한 보증, 권장                    |
| Host key                | 호스트별 키 쌍 등록                      | 2019+ (HGS v2 증명). TPM이 없을 때 대안 |
| Admin-trusted (AD 기반) | 신뢰 보안 그룹 멤버십                    | **2019부터 deprecated**, 향후 제거 가능 |

🟡 AD 기반 증명으로 시작한 환경은 TPM 2.0 호스트가 갖춰지면 TPM 증명으로, 불가능하면 호스트 키 증명으로 전환합니다.

---

### SMB 보안 기본값

Windows Server 2025는 파일 공유(SMB) 기본 보안을 강화했습니다.

| 항목               | 2025 동작                                                                 |
|--------------------|---------------------------------------------------------------------------|
| SMB 서명           | 모든 **아웃바운드** SMB 연결에 서명 필수가 기본 (이전: SYSVOL·NETLOGON만) |
| SMB over QUIC 서버 | Standard·Datacenter에서도 제공 (2022는 Azure Edition만)                   |
| 서명·암호화 감사   | 서명·암호화를 지원하지 않는 상대를 감사 이벤트로 식별                     |
| 대체 포트          | SMB 클라이언트가 445 외 TCP·QUIC·RDMA 포트로 연결 가능                    |

🟡 서명을 지원하지 않는 오래된 NAS·타사 SMB 장비는 2025 클라이언트에서 접속이 실패할 수 있습니다. 감사 이벤트로 먼저 식별합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 6. 네트워크

### DNS Server

이름을 IP 주소로 바꾸는 서비스로, AD DS 환경에서는 **도메인 컨트롤러 위치 확인**의 기반입니다. 새 AD 포리스트를 만들 때 함께 설치됩니다.

| 기능                   | 내용                                             |
|------------------------|--------------------------------------------------|
| AD 통합 영역           | 영역 데이터를 AD에 저장·복제, 보안 동적 업데이트 |
| 동적 업데이트          | 클라이언트 레코드 자동 등록·갱신                 |
| 전달자 / 조건부 전달자 | 외부 또는 특정 도메인 질의를 다른 DNS로 전달     |
| DNSSEC                 | 응답 서명으로 캐시 오염 방지                     |
| DNS 정책               | 클라이언트 IP·시간대 등 조건으로 응답 제어       |
| 독립 배치              | AD 없이 공개·사설 조회 영역 호스팅 가능          |

```powershell
# AD 통합 영역 생성 (도메인 내 모든 DC로 복제)
Add-DnsServerPrimaryZone -Name "corp.example.com" -ReplicationScope "Domain"

# 조건부 전달자
Add-DnsServerConditionalForwarderZone -Name "partner.example.net" -MasterServers 192.0.2.53

# DC 위치 확인용 SRV 레코드 조회
Resolve-DnsName -Type SRV _ldap._tcp.dc._msdcs.corp.example.com
```

---

### DHCP Server

IP 주소와 옵션(게이트웨이, DNS 등)을 클라이언트에 자동 할당합니다.

| 항목           | 내용                                                            |
|----------------|-----------------------------------------------------------------|
| 범위(Scope)    | 서브넷별 주소 풀, 제외 범위, 예약, 옵션                         |
| 정책 기반 할당 | vendor class·MAC 등 조건별로 주소 범위·옵션 할당                |
| DHCP 장애 조치 | **서버 2대**가 범위·임대 정보를 공유. **DHCPv4만** 지원         |
| 장애 조치 모드 | Load balance(기본, 50:50) / Hot standby(대기 서버 예약 5% 기본) |
| 통신           | 파트너 간 TCP 647, 두 서버 시간 차 1분 이내 필요                |
| DNS 연동       | 장애 조치 파트너가 DNS 동적 업데이트에 같은 자격 증명을 써야 함 |

```powershell
# 범위 생성
Add-DhcpServerv4Scope -Name "LAN" -StartRange 192.168.10.100 -EndRange 192.168.10.200 -SubnetMask 255.255.255.0

# 장애 조치 관계 구성 (Load balance 50:50)
Add-DhcpServerv4Failover -Name "dhcp-fo" -PartnerServer dhcp02.corp.example.com `
    -ScopeId 192.168.10.0 -LoadBalancePercent 50
```

🟡 장애 조치 범위의 설정을 바꾸면 파트너로 수동 복제(`Invoke-DhcpServerv4FailoverReplication`)해야 합니다. DHCP 서버가 다른 서브넷에 있으면 릴레이(ip helper)에 두 서버 주소를 모두 지정합니다.

---

### SDN (Software-Defined Networking)

네트워크 장비(스위치·라우터·방화벽)의 제어 로직을 소프트웨어로 분리하여 **중앙에서 프로그래밍 방식으로 관리**하는 개념입니다. Windows Server에서는 Network Controller, Software Load Balancer, RAS Gateway 세 가지 구성 요소로 구현합니다.

```text
전통적 네트워크                    SDN
  물리 스위치 A                  [Network Controller]
  → 장비별 CLI 설정               API (중앙 제어)
  물리 스위치 B                       │
  → 장비별 CLI 설정              ┌────┴────┐
  변경 시: 장비마다 직접 접속    vSwitch A  vSwitch B
                                 소프트웨어로 일괄 제어
```

| 항목      | 내용                                                                                |
|-----------|-------------------------------------------------------------------------------------|
| 에디션    | 제어 평면인 **Network Controller가 Datacenter 필요** → SDN 구성은 사실상 Datacenter |
| 주요 이점 | 네트워크 변경 자동화, 멀티테넌트 격리, 정책 일관성                                  |
| 2025 추가 | 태그 기반 NSG, 기본 네트워크 정책, SDN Multisite, L3 게이트웨이 성능 개선           |
| 사용 예   | 대규모 데이터센터, 호스팅 서비스, 프라이빗 클라우드                                 |

🟡 에디션 비교표에는 Software Load Balancer·Remote Access 기능이 Standard에도 ✅ 표시입니다. 그러나 SDN의 SLB·RAS Gateway는 Network Controller가 관리하므로 SDN 구성 전체로는 Datacenter가 필요합니다.

---

### Network Controller

SDN의 핵심 관리 구성 요소입니다. 데이터센터 내 가상·물리 네트워크 인프라를 중앙에서 구성·모니터링·자동화합니다.

```text
[관리자 / 오케스트레이터]
        │ REST API
        ▼
[Network Controller 클러스터]
        │
   ┌────┴────────────────────────┐
   │                             │
[Hyper-V vSwitch 정책]    [물리 네트워크 장비]
   │                             │
[VM 가상 네트워크]         [SDN 호환 스위치]
```

| 항목             | 내용                                                                   |
|------------------|------------------------------------------------------------------------|
| 에디션           | **Datacenter**, Datacenter: Azure Edition                              |
| 배포 (2025)      | 물리 호스트의 **Failover Cluster 역할**로 호스팅 가능 (VM 배포 불필요) |
| 배포 (2022 이하) | 전용 VM 클러스터 (HA를 위해 3 VM 권장)                                 |
| 관리 대상        | 가상 네트워크, ACL, QoS, vSwitch 정책, 물리 네트워크                   |
| 인터페이스       | REST API (Windows Admin Center, SCVMM, PowerShell)                     |

---

### Software Load Balancer (SLB)

하드웨어 로드밸런서 없이 소프트웨어로 트래픽을 분산하는 SDN 구성 요소입니다.

```text
외부 클라이언트
      │
      ▼
[SLB Multiplexer (MUX)]  ← VIP(가상 IP) 수신
      │
      ├──> VM 1 (DIP: 10.0.0.1)
      ├──> VM 2 (DIP: 10.0.0.2)
      └──> VM 3 (DIP: 10.0.0.3)
```

| 항목      | 내용                                              |
|-----------|---------------------------------------------------|
| 전제      | Network Controller (SDN 구성)                     |
| 지원 방식 | North-South (외부↔내부), East-West (내부 서버 간) |
| VIP       | 가상 IP (외부 노출), DIP: 실제 VM IP              |
| 프로토콜  | TCP, UDP                                          |

---

### RAS Gateway

SDN 환경에서 가상 네트워크와 물리 네트워크(또는 외부 네트워크) 간의 **게이트웨이 역할**을 하는 구성 요소입니다.

| 항목       | 내용                                                      |
|------------|-----------------------------------------------------------|
| 전제       | Network Controller (SDN 구성)                             |
| 기능       | Site-to-Site VPN, Point-to-Site VPN, GRE 터널, BGP 라우팅 |
| 멀티테넌트 | 테넌트별 격리된 VPN/라우팅 정책 지원                      |
| 사용 예    | 온프레미스 ↔ 클라우드 연결, 테넌트 간 네트워크 격리       |

[⬆ 목차로 돌아가기](#목차)

---

## 7. 가상화와 컨테이너

### Hyper-V 개요

Windows Server의 하이퍼바이저 역할입니다. 설치·가상 스위치·VM 운영 절차는 [Hyper-V](./hyper_v.md)에서 다룹니다.

| 항목                            | Windows Server 2025 기준                                       |
|---------------------------------|----------------------------------------------------------------|
| 호스트 최대                     | 메모리 4 PB(5-level paging 지원 호스트), 논리 프로세서 2,048개 |
| Generation 2 VM 최대            | 메모리 240 TB, 가상 프로세서 2,048개                           |
| GPU partitioning (GPU-P)        | 물리 GPU를 여러 VM에 분할 할당, GPU-P VM 라이브 마이그레이션   |
| Dynamic processor compatibility | 세대가 다른 CPU 호스트 간 라이브 마이그레이션 호환성 향상      |
| 작업 그룹 클러스터              | AD 미가입 노드 클러스터에서 라이브 마이그레이션                |

🟡 VM 수에 따른 라이선스(Standard 2개, Datacenter 무제한)는 [에디션 문서의 VM 수 제한](./windows_server_editions_licensing.md#vm-수-제한-핵심-차이)을 참고합니다.

---

### Generation 1 vs Generation 2 VM

Hyper-V에서 VM 생성 시 선택하는 두 가지 하드웨어 세대입니다. 생성 후 변경 불가입니다.

| 항목             | Generation 1                        | Generation 2                     |
|------------------|-------------------------------------|----------------------------------|
| 펌웨어           | BIOS (레거시)                       | **UEFI**                         |
| Secure Boot      | ❌                                  | ✅                               |
| vTPM             | ❌                                  | ✅                               |
| Shielded VM      | ❌ 불가                             | ✅ 필수 조건                     |
| Credential Guard | ❌ 불가                             | ✅ (호스트 IOMMU 필요)           |
| 부팅 디스크      | IDE 컨트롤러                        | SCSI 컨트롤러                    |
| 네트워크 부팅    | PXE (레거시 NIC)                    | PXE (합성 NIC)                   |
| 지원 OS          | 구형 포함 (2028 게스트는 Gen2 필수) | Windows Server 2012+, Linux 일부 |
| 권장 여부        | 구형 OS 필요 시                     | **신규 VM 기본 권장**            |

🟡 Generation 2 VM은 생성 후 Generation 1으로 변경 불가입니다. 신규 VM은 특별한 이유 없으면 Generation 2를 선택합니다.

---

### Hyper-V 컨테이너 격리 모드

Windows 컨테이너는 두 가지 격리 방식으로 실행됩니다.

```text
Process 격리 (기본)
  [호스트 OS 커널]
      ├── [컨테이너 A] (커널 공유)
      ├── [컨테이너 B] (커널 공유)
      └── [컨테이너 C] (커널 공유)
  가볍고 빠름, 커널 취약점이 모든 컨테이너에 영향

Hyper-V 격리
  [호스트 OS 커널]
      ├── [경량 VM] → [컨테이너 A] (전용 커널)
      ├── [경량 VM] → [컨테이너 B] (전용 커널)
      └── [경량 VM] → [컨테이너 C] (전용 커널)
  무겁지만 강한 격리, VM 수준 보안 경계
```

| 항목          | Process 격리          | Hyper-V 격리                                          |
|---------------|-----------------------|-------------------------------------------------------|
| 커널          | 호스트와 공유         | 전용 경량 VM 커널                                     |
| 성능 오버헤드 | 낮음                  | 높음 (VM 기동 시간 포함)                              |
| 보안 경계     | 프로세스 수준         | **VM 수준** (강한 격리)                               |
| 사용 시나리오 | 일반 앱 컨테이너화    | 멀티테넌트, 신뢰하지 않는 코드, 호스트와 다른 OS 버전 |
| 실행 명령     | `--isolation process` | `--isolation hyperv`                                  |

```bash
# Process 격리로 실행
docker run --isolation process mcr.microsoft.com/windows/servercore:ltsc2022

# Hyper-V 격리로 실행
docker run --isolation hyperv mcr.microsoft.com/windows/servercore:ltsc2022
```

🟡 에디션별 컨테이너 수 제한(Standard의 Hyper-V 격리 컨테이너 2개 등)과 그 이유는 [에디션 문서의 컨테이너 라이선스](./windows_server_editions_licensing.md#컨테이너-라이선스)를 참고합니다. Datacenter: Azure Edition은 에디션 비교표에서 Containers 기능이 ❌ 표시입니다.

### Windows 컨테이너 격리 구현 — Linux 대응 개념

Linux 컨테이너가 namespace + cgroups로 격리를 구현하듯, Windows 컨테이너도 동일한 역할을 하는 자체 구현체를 사용합니다.

#### Linux vs Windows 격리 기술 대응표

| 역할            | Linux                              | Windows (Process 격리)                   |
|-----------------|------------------------------------|------------------------------------------|
| 프로세스 격리   | PID namespace (`CLONE_NEWPID`)     | Job Object + Silo                        |
| 파일시스템 격리 | mount namespace + overlay FS       | Windows Container Isolation FS (WCIFS)   |
| 네트워크 격리   | network namespace (`CLONE_NEWNET`) | Host Networking Service (HNS)            |
| 사용자 격리     | user namespace (`CLONE_NEWUSER`)   | Object Manager namespace                 |
| 리소스 제한     | cgroups (v1/v2)                    | Job Object (CPU·메모리·프로세스 수 제한) |
| 레지스트리 격리 | 없음 (Linux 개념 아님)             | Registry namespace (Windows 고유)        |
| 루트 파일시스템 | union mount (overlay2)             | Layer Storage (계층형 이미지)            |

> 출처: learn.microsoft.com/en-us/virtualization/windowscontainers/manage-containers/hyperv-container
> "With process isolation, multiple container instances run concurrently on a given host
> with isolation provided through namespace, resource control, and other process isolation
> technologies. This is approximately the same as how Linux containers run."

#### Windows namespace 격리 대상 (Process 격리)

공식 문서에 명시된 격리 항목:

```text
격리되는 namespace
  ├── file system          (Linux: mount namespace)
  ├── registry             (Windows 고유)
  ├── network ports        (Linux: network namespace)
  ├── process/thread ID    (Linux: PID namespace)
  └── Object Manager namespace
```

#### Job Object — Windows의 cgroups 대응

> "A job object allows groups of processes to be managed as a unit.
> Examples include enforcing limits such as working set size and process priority
> or terminating all processes associated with a job."

```text
Linux cgroups               Windows Job Object
  ├── cpu (CPU 시간 제한)   ←→  CPU rate limit
  ├── memory (메모리 제한)  ←→  Working set size limit
  ├── pids (프로세스 수)    ←→  Active process limit
  └── blkio (I/O 제한)      ←→  I/O rate limit (SetIoRateControlInformationJobObject)
```

#### HNS (Host Networking Service)

Linux의 network namespace + veth pair에 대응하는 Windows 컨테이너 네트워크 구현체입니다.

```text
[컨테이너 A]     [컨테이너 B]
    │                │
  vNIC            vNIC        (각 컨테이너 전용 가상 NIC)
    │                │
    └──── HNS (가상 스위치) ────┘
                │
          호스트 물리 NIC
```

| 항목               | Linux                    | Windows                       |
|--------------------|--------------------------|-------------------------------|
| 네트워크 격리 구현 | network namespace + veth | HNS + vNIC                    |
| 관리 서비스        | 커널 내장                | Host Networking Service (HNS) |
| 연동 서비스        | containerd / runc        | Host Compute Service (HCS)    |

#### Hyper-V 격리 — 경량 VM 구조

Process 격리와 달리 각 컨테이너가 전용 경량 Hyper-V VM 안에서 실행됩니다. namespace/cgroups가 아닌 하드웨어 수준 격리입니다.

```text
Process isolation (namespace)          Hyper-V isolation (VM)
┌──────────────────────────────┐       ┌──────────────────────────────┐
│   Host Windows Kernel        │       │   Host Windows Kernel        │
│  ┌────────┐  ┌────────┐      │       │  ┌───────────────────────┐   │
│  │ App A  │  │ App B  │      │       │  │  Lightweight VM       │   │
│  │ (Silo) │  │ (Silo) │      │       │  │  ┌─────────────────┐  │   │
│  └────────┘  └────────┘      │       │  │  │ Dedicated Kernel│  │   │
│  shared kernel, ns isolation │       │  │  │  App A          │  │   │
└──────────────────────────────┘       │  │  └─────────────────┘  │   │
                                       │  └───────────────────────┘   │
                                       │  hardware-level isolation    │
                                       └──────────────────────────────┘
```

🟡 Windows Process 격리는 Linux 컨테이너와 동일한 원리(namespace + 리소스 제한)를 사용하지만, 구현체 이름이 다릅니다. Hyper-V 격리는 namespace가 아닌 VM으로 격리하므로 완전히 다른 접근법입니다.

---

### AVMA (Automatic Virtual Machine Activation)

활성화된 **Datacenter 호스트**(Hyper-V 역할)가 그 위의 Windows Server 게스트 VM을 **인터넷 연결 없이 자동으로 활성화**하는 기능입니다. 호스트와 게스트가 Hyper-V Data Exchange(KVP) 통합 서비스로 활성화 정보를 주고받습니다.

```text
[Datacenter 호스트] (활성화 완료)
      │  KVP (Data Exchange 통합 서비스)
      ├── [게스트 VM: Standard]    → AVMA 키 입력 시 자동 활성화
      ├── [게스트 VM: Datacenter]  → AVMA 키 입력 시 자동 활성화
      └── [게스트 VM: Essentials]  → AVMA 키 입력 시 자동 활성화
```

🟡 AVMA는 활성화 수단이며 게스트 VM의 라이선스 권리를 대신하지 않습니다. 호스트·게스트 버전 조건, 버전별 AVMA 키, 이벤트 ID는 [에디션 문서의 AVMA 상세](./windows_server_editions_licensing.md#avma-상세)를 참고합니다.

---

### SDDC (Software-Defined Datacenter)

컴퓨트·스토리지·네트워크를 모두 소프트웨어로 정의하고 자동화하는 데이터센터 아키텍처 개념입니다. 하나의 설치 기능이 아니라 Datacenter 에디션의 여러 기능을 조합해 구현합니다.

```text
┌─────────────────────────────────────────────────────────────┐
│                   SDDC (conceptual layout)                  │
│                                                             │
│  Compute layer       Storage layer      Network layer       │
│  ┌───────────────┐   ┌──────────────┐   ┌─────────────┐     │
│  │ Hyper-V       │   │ S2D          │   │ SDN         │     │
│  │ (run VMs)     │   │ (distributed │   │ (virtual    │     │
│  │               │   │  storage)    │   │  network)   │     │
│  └───────────────┘   └──────────────┘   └─────────────┘     │
│         │                  │                   │            │
│         └──────────────────┴───────────────────┘            │
│                       Failover Cluster                      │
│                    (HA orchestration)                       │
└─────────────────────────────────────────────────────────────┘
```

| 구성 요소        | 기능              | 에디션                |
|------------------|-------------------|-----------------------|
| Hyper-V          | 컴퓨트 가상화     | Standard · Datacenter |
| S2D              | 스토리지 가상화   | **Datacenter**        |
| SDN              | 네트워크 가상화   | **Datacenter**        |
| Failover Cluster | HA 오케스트레이션 | Standard · Datacenter |

🟡 SDDC 구현(S2D + SDN 포함)은 Datacenter 에디션이 필요합니다. Standard는 Hyper-V + Failover Cluster까지 구성할 수 있습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 8. 업데이트와 Hotpatch

### 업데이트 도구

| 도구                                  | 특징                                                                                             |
|---------------------------------------|--------------------------------------------------------------------------------------------------|
| Windows Update (단독)                 | 인터넷 연결 서버가 직접 받음                                                                     |
| Windows Server Update Services (WSUS) | 사내 승인·지연·그룹별 배포. Windows Server 역할로 제공 (신규 개발 중단, 2028에서 역할 제거 예정) |
| Microsoft Configuration Manager       | 가장 세밀한 제어(승인·대상·대역폭·배포 시간)                                                     |
| Azure Update Manager                  | Azure VM과 Azure Arc 연결 서버의 업데이트 평가·배포                                              |
| SConfig                               | Server Core 단일 서버의 업데이트 설정·설치                                                       |

🟡 월간 누적 업데이트(Cumulative Update)는 보안·비보안 수정을 함께 포함하며 보통 재부팅이 필요합니다. 재부팅을 줄이려면 아래 Hotpatch를 검토합니다.

---

### Hotpatch

재부팅 없이 보안 패치를 적용하는 기능입니다. 실행 중인 프로세스의 **메모리 코드를 직접 패치**하여 서비스 중단을 최소화합니다.

```text
Hotpatch 연간 주기 (예)
  1월     2월    3월    4월     5월    6월    7월     ...
  [기준선] [Hot]  [Hot]  [기준선] [Hot]  [Hot]  [기준선]
  재부팅   없음   없음   재부팅   없음   없음   재부팅

계획된 기준선(3개월마다): 최신 누적 업데이트 적용, 재부팅 필요
Hotpatch(그 다음 2개월): 기준선 위에 메모리 패치, 재부팅 불필요
계획되지 않은 기준선: Hotpatch로 낼 수 없는 긴급 수정 시 그 달의 Hotpatch를 대체(재부팅)
```

| 항목              | 내용                                                                                                         |
|-------------------|--------------------------------------------------------------------------------------------------------------|
| 대상 (Azure)      | Azure VM·Azure Local VM: **Datacenter: Azure Edition** 지정 이미지 (2025. 2022는 2026-10-13 종료, 아래 참고) |
| 대상 (온프레미스) | Azure Arc 연결 **2025 Standard·Datacenter** (Arc 포털에서 활성화)                                            |
| 패치 범위         | Windows 보안 업데이트 (일반 채널과 내용 동일)                                                                |
| 미포함            | 비보안 업데이트, .NET 업데이트, 드라이버·펌웨어 등 Windows 외 업데이트                                       |
| 재부팅            | 계획상 연 4회(기준선) + 계획되지 않은 기준선 + Hotpatch 미포함 업데이트                                      |
| 롤백              | 자동 롤백 없음. 최신 업데이트 제거 후 마지막 정상 기준선 설치(재부팅)                                        |
| 관리 도구         | Azure: 자동 VM 게스트 패치 / Arc: Azure Update Manager, Group Policy, SConfig                                |

🟡 Windows Server 2022 Datacenter: Azure Edition Core의 Hotpatch는 Lifecycle 페이지 기준 **Mainstream 지원 종료(2026-10-13)까지** 지원됩니다. 이 날짜가 지났으므로 2022는 Hotpatch 지원 대상에서 빠진 것으로 보고 기존 VM의 업데이트 방식을 확인합니다. Hotpatch 문서의 지원 이미지 표에는 2022 SKU가 아직 남아 있습니다(2026-12-21 확인). 새 배포는 2025를 기준으로 계획합니다.

🟡 Arc 기반 Hotpatch 비용과 Azure 혜택은 [에디션 문서의 Azure·하이브리드 혜택](./windows_server_editions_licensing.md#9-azure하이브리드-혜택)을 참고합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 9. 원격 관리

### 원격 관리 도구

| 도구                        | 방식                                  | 특징                                                                        |
|-----------------------------|---------------------------------------|-----------------------------------------------------------------------------|
| PowerShell 원격 (WinRM)     | WS-Management, HTTP 5985 / HTTPS 5986 | `Enter-PSSession`, `Invoke-Command`. 도메인 네트워크에서 기본 활성화        |
| Windows Admin Center (WAC)  | 브라우저 기반 게이트웨이              | 서버·클러스터·Hyper-V 관리. 추가 라이선스 비용 없음                         |
| OpenSSH Server              | SSH 22                                | 2025는 서버 구성 요소가 기본 설치(서비스는 Server Manager에서 활성화)       |
| RSAT / Server Manager / MMC | 관리 PC에서 원격 연결                 | AD·DNS·DHCP 등 역할별 관리 도구                                             |
| SConfig                     | 로컬 또는 RDP의 텍스트 메뉴           | 2022+ Server Core 로그인 시 자동 실행. 원격 PowerShell 세션에서는 사용 불가 |
| Remote Desktop (관리용)     | RDP 3389                              | NLA 사용 권장                                                               |
| Azure Arc                   | Arc 에이전트                          | Azure 포털에서 WAC, Update Manager, 정책 적용                               |

```powershell
# 원격 관리 활성화 상태 확인·구성
Test-WSMan -ComputerName srv01.example.com
Enable-PSRemoting -Force

# 원격 명령 실행
Invoke-Command -ComputerName srv01.example.com -ScriptBlock { Get-Service WinRM }

# 2025: OpenSSH 서버 서비스 시작
Start-Service sshd
Set-Service -Name sshd -StartupType Automatic

# Server Core: SConfig 자동 실행 끄기
Set-SConfig -AutoLaunch $False
```

🟡 작업 그룹(도메인 미가입) 서버를 PowerShell 원격으로 관리하려면 HTTPS 리스너 또는 `TrustedHosts` 설정이 필요합니다. `TrustedHosts`에 `*`를 넣는 구성은 피합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 10. Active Directory (AD)

Windows Server의 디렉터리 서비스입니다. 네트워크상의 사용자·컴퓨터·리소스를 중앙에서 인증·권한 부여·관리합니다.

> "AD DS stores information about objects on the network and makes this information easy
> for administrators and users to find and use."
> — learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview

### AD DS 구성 요소

#### 논리 구조

```text
Forest (최상위 보안 경계)
  └── Domain Tree
        └── Domain (보안/관리 단위)
              └── OU (Organizational Unit, 정책 적용 단위)
                    └── Object (사용자, 컴퓨터, 그룹 등)
```

| 구성 요소                    | 역할                                                          |
|------------------------------|---------------------------------------------------------------|
| **Forest**                   | AD의 최상위 보안·관리 경계. 동일 Schema와 Global Catalog 공유 |
| **Domain Tree**              | 연속된 DNS 네임스페이스를 가진 도메인 계층                    |
| **Domain**                   | 인증·정책의 기본 단위. 도메인 컨트롤러(DC)가 관리             |
| **OU (Organizational Unit)** | 도메인 내 객체 그룹. GPO 적용 단위                            |
| **Object**                   | 사용자, 컴퓨터, 그룹, 프린터 등 디렉터리에 저장되는 개체      |

#### 물리 구조

| 구성 요소                  | 역할                                                                             |
|----------------------------|----------------------------------------------------------------------------------|
| **Domain Controller (DC)** | AD DS 데이터베이스 호스팅·복제·인증 처리 서버                                    |
| **Read-Only DC (RODC)**    | 읽기 전용 DC. 지사·비신뢰 환경 배치용                                            |
| **Global Catalog (GC)**    | Forest 전체 객체의 부분 속성을 캐시. UPN 로그인·유니버설 그룹 멤버십 확인에 사용 |
| **Site**                   | 물리적 네트워크 위치 단위. 복제 트래픽 제어에 사용                               |

🟡 DC는 DNS로 서로를, 클라이언트는 DNS SRV 레코드로 DC를 찾습니다. AD 장애의 상당수는 DNS 구성 문제이므로 [DNS Server](#dns-server)를 함께 점검합니다.

🟡 평가판(Evaluation)으로 설치한 DC는 정식 버전으로 전환할 수 없습니다. 자세한 내용은 [에디션 문서의 에디션 전환](./windows_server_editions_licensing.md#8-에디션-전환)을 참고합니다.

---

### FSMO (Flexible Single Master Operation) 역할

AD DS는 일부 작업을 단일 DC에서만 처리합니다. 이 역할을 FSMO라고 합니다.

| 범위       | FSMO 역할             | 설명                                                          |
|------------|-----------------------|---------------------------------------------------------------|
| **Forest** | Schema Master         | Schema 수정 권한 (Forest에 1개)                               |
| **Forest** | Domain Naming Master  | 도메인 추가·제거 권한 (Forest에 1개)                          |
| **Domain** | PDC Emulator          | 시간 동기화 기준, 암호 변경 즉시 반영, 레거시 클라이언트 지원 |
| **Domain** | RID Master            | 도메인 내 객체 SID 생성을 위한 RID 풀 관리                    |
| **Domain** | Infrastructure Master | 도메인 간 객체 참조(phantom) 갱신                             |

🟡 FSMO 역할 5개 중 **PDC Emulator**가 가장 중요합니다. 장애 시 시간 동기화·암호 정책에 즉시 영향이 생깁니다.

---

### 인증 프로토콜

| 프로토콜     | 사용 환경                      | 특징                                                                          |
|--------------|--------------------------------|-------------------------------------------------------------------------------|
| **Kerberos** | 도메인 환경 (기본)             | 티켓 기반, 상호 인증, 안전                                                    |
| **NTLM**     | 워크그룹, 레거시, IP 직접 접속 | Challenge-Response, 서버 신원 미검증. deprecated 상태(NTLMv1은 2025에서 제거) |

```text
Kerberos 인증 흐름
  1. 클라이언트 → KDC(DC): AS-REQ (TGT 요청)
  2. KDC → 클라이언트: AS-REP (TGT 발급)
  3. 클라이언트 → KDC: TGS-REQ (서비스 티켓 요청)
  4. KDC → 클라이언트: TGS-REP (서비스 티켓 발급)
  5. 클라이언트 → 서버: AP-REQ (서비스 티켓 제시)
```

---

### GPO (Group Policy Object)

도메인·OU에 적용하는 정책 설정 모음입니다. 보안 설정, 소프트웨어 배포, 스크립트 실행 등을 중앙에서 제어합니다.

| 항목      | 내용                                                              |
|-----------|-------------------------------------------------------------------|
| 적용 순서 | Local → Site → Domain → OU (하위 OU가 상위 덮어씀)                |
| 적용 대상 | 사용자 계정 또는 컴퓨터 계정                                      |
| 갱신 주기 | 기본 90분 + 0~30분 랜덤 오프셋 (DC: 5분), 수동: `gpupdate /force` |
| 우선순위  | Block Inheritance, Enforced(No Override) 설정으로 조정            |

---

### Windows Server 2025의 AD DS 변경

| 항목                           | 내용                                                                                                     |
|--------------------------------|----------------------------------------------------------------------------------------------------------|
| 새 기능 수준                   | `DomainLevel 10` / `ForestLevel 10`. 32k 페이지 기능의 전제                                              |
| 32k 데이터베이스 페이지 (선택) | 새 DC는 32k 페이지 DB 가능(호환을 위해 8k 모드로 동작). 전환은 포리스트 단위로 모든 DC가 32k 지원해야 함 |
| 새 포리스트 최소 기능 수준     | Windows Server 2016 이상                                                                                 |
| LDAP 암호화 기본값             | 새 배포는 SASL 바인드 후 LDAP 서명(sealing)이 기본 요구                                                  |
| dMSA                           | 기존 서비스 계정을 delegated Managed Service Account로 이전 (무작위 관리 키)                             |
| Windows LAPS 개선              | 자동 계정 관리, 이미지 롤백 감지, 암호 구문(passphrase) 옵션                                             |

---

### 주요 명령어

```powershell
# DC 정보 확인
Get-ADDomainController -Filter *

# FSMO 역할 보유 DC 확인
netdom query fsmo

# AD 복제 상태 확인
repadmin /replsummary
repadmin /showrepl

# GPO 목록 확인
Get-GPO -All | Select-Object DisplayName, GpoStatus

# GPO 강제 갱신
gpupdate /force

# 사용자 계정 조회
Get-ADUser -Filter * | Select-Object Name, SamAccountName, Enabled

# 컴퓨터 계정 조회
Get-ADComputer -Filter * | Select-Object Name, OperatingSystem
```

[⬆ 목차로 돌아가기](#목차)

---

## 11. Windows Server 2025 주요 변경

2025 변경을 한곳에 모았습니다. 업그레이드 경로·Network ATC처럼 이 표에만 있는 항목도 있습니다. 에디션·라이선스 쪽 변경(PAYG, Arc Hotpatch 등)은 에디션 문서를 참고합니다.

| 영역       | 변경                                                                       | 관련 절                                         |
|------------|----------------------------------------------------------------------------|-------------------------------------------------|
| 업그레이드 | 2012 R2 이상에서 2025로 직접 현재 위치 업그레이드(최대 4개 버전)           | -                                               |
| 보안       | Credential Guard 기본 활성화(도메인 가입·비 DC, 요구 사항 충족 시)         | [Credential Guard](#credential-guard)           |
| 보안       | SMB 아웃바운드 서명 기본 필수, SMB over QUIC 전 에디션 제공                | [SMB 보안 기본값](#smb-보안-기본값)             |
| AD DS      | 기능 수준 10, 32k 페이지 DB, dMSA, LDAP 서명 기본값                        | [AD DS 변경](#windows-server-2025의-ad-ds-변경) |
| 스토리지   | ReFS 중복 제거·압축, ReFS EFS, NVMe 성능 최적화, S2D thin provisioning     | [NTFS vs ReFS](#ntfs-vs-refs)                   |
| 스토리지   | Storage Replica 압축·Enhanced Log                                          | [Storage Replica](#storage-replica)             |
| Hyper-V    | 호스트 4 PB·2,048 LP, Gen2 VM 240 TB·2,048 vCPU, GPU-P 라이브 마이그레이션 | [Hyper-V 개요](#hyper-v-개요)                   |
| 클러스터   | 작업 그룹 클러스터, Network ATC                                            | [Failover Clustering](#failover-clustering)     |
| 네트워크   | Network Controller를 Failover Cluster 역할로 호스팅, 태그 기반 NSG         | [Network Controller](#network-controller)       |
| 관리       | OpenSSH 서버 기본 설치, Azure Arc Setup 기본 포함                          | [원격 관리 도구](#원격-관리-도구)               |
| 업데이트   | Azure Arc 연결 온프레미스 서버의 Hotpatch                                  | [Hotpatch](#hotpatch)                           |

[⬆ 목차로 돌아가기](#목차)

---

## 함께 보기

- [Windows Server 에디션과 라이선스](./windows_server_editions_licensing.md) — 에디션, 코어 라이선스, CAL, AVMA 키, 컨테이너 라이선스, 수명주기, ESU, Azure 혜택
- [Hyper-V](./hyper_v.md) — Hyper-V 설치, 가상 스위치, VM 운영
- [IIS](./iis.md) — Web Server 역할

---

## 참고 자료

- Microsoft: [Comparison of Windows Server editions](https://learn.microsoft.com/en-us/windows-server/get-started/editions-comparison) — ★★★☆☆ (확인일 2026-12-14)
- Microsoft: [Locks and limits in Windows Server](https://learn.microsoft.com/en-us/windows-server/get-started/locks-limits) — ★★★☆☆ (확인일 2026-12-14)
- Microsoft: [What's new in Windows Server 2025](https://learn.microsoft.com/en-us/windows-server/get-started/whats-new-windows-server-2025) — ★★★☆☆ (확인일 2026-12-14)
- Microsoft: [Windows Server Servicing Channels](https://learn.microsoft.com/en-us/windows-server/get-started/servicing-channels-comparison) — ★★★☆☆ (확인일 2026-12-14)
- Microsoft: [Features removed or no longer developed in Windows Server](https://learn.microsoft.com/en-us/windows-server/get-started/removed-deprecated-features-windows-server) — ★★★☆☆ (확인일 2026-12-22)
- Microsoft: [Resilient File System (ReFS) overview](https://learn.microsoft.com/en-us/windows-server/storage/refs/refs-overview) — ★★★☆☆ (확인일 2026-12-14)
- Microsoft: [Storage Spaces Direct overview](https://learn.microsoft.com/en-us/windows-server/storage/storage-spaces/storage-spaces-direct-overview) — ★★★☆☆
- Microsoft: [Deploy Storage Spaces on a stand-alone server](https://learn.microsoft.com/en-us/windows-server/storage/storage-spaces/deploy-standalone-storage-spaces) — ★★★☆☆
- Microsoft: [Storage Spaces in Windows(Parity 2개 디스크 장애 보호에 7개 이상)](https://support.microsoft.com/en-us/windows/storage-spaces-in-windows-b6c8b540-b8d8-fb8a-e7ab-4a75ba11f9f2) — ★★★☆☆ (확인일 2026-11-16)
- Microsoft: [Failover Clustering overview](https://learn.microsoft.com/en-us/windows-server/failover-clustering/failover-clustering-overview) — ★★★☆☆
- Microsoft: [Credential Guard](https://learn.microsoft.com/en-us/windows/security/identity-protection/credential-guard/) — ★★★☆☆ (확인일 2026-12-14)
- Microsoft: [Guarded fabric and shielded VMs](https://learn.microsoft.com/en-us/windows-server/security/guarded-fabric-shielded-vm/guarded-fabric-and-shielded-vms) — ★★★☆☆
- Microsoft: [Initialize HGS using Admin-trusted attestation(AD 모드 2019부터 deprecated)](https://learn.microsoft.com/en-us/windows-server/security/guarded-fabric-shielded-vm/guarded-fabric-initialize-hgs-ad-mode) — ★★★☆☆ (확인일 2026-12-14)
- Microsoft: [Review HGS prerequisites(3노드 물리 클러스터)](https://learn.microsoft.com/en-us/windows-server/security/guarded-fabric-shielded-vm/guarded-fabric-prepare-for-hgs) — ★★★☆☆ (확인일 2026-11-16)
- Microsoft: [DNS in Windows and Windows Server](https://learn.microsoft.com/en-us/windows-server/networking/dns/dns-overview) — ★★★☆☆ (확인일 2026-12-14)
- Microsoft: [DHCP failover in Windows Server](https://learn.microsoft.com/en-us/windows-server/networking/technologies/dhcp/dhcp-failover) — ★★★☆☆ (확인일 2026-12-14)
- Microsoft: [Software Defined Networking](https://learn.microsoft.com/en-us/windows-server/networking/sdn/software-defined-networking) — ★★★☆☆
- Microsoft: [Hotpatch for Windows Server](https://learn.microsoft.com/en-us/windows-server/get-started/hotpatch) — ★★★☆☆ (확인일 2026-12-14)
- Microsoft: [Windows Server 2022 Lifecycle(Azure Edition Hotpatch 지원 기간)](https://learn.microsoft.com/en-us/lifecycle/products/windows-server-2022) — ★★★☆☆ (확인일 2026-12-14)
- Microsoft: [Automatic VM Activation](https://learn.microsoft.com/en-us/windows-server/get-started/automatic-vm-activation) — ★★★☆☆ (확인일 2026-12-14)
- Microsoft: [Server Core vs Desktop Experience](https://learn.microsoft.com/en-us/windows-server/get-started/install-options-server-core-desktop-experience) — ★★★☆☆
- Microsoft: [Configure Server Core with SConfig](https://learn.microsoft.com/en-us/windows-server/administration/server-core/server-core-sconfig) — ★★★☆☆ (확인일 2026-12-14)
- Microsoft: [Windows Admin Center overview](https://learn.microsoft.com/en-us/windows-server/manage/windows-admin-center/overview) — ★★★☆☆ (확인일 2026-12-14)
- Microsoft: [Group Policy processing](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-policy/group-policy-processing) — ★★★☆☆
- Microsoft: [AD DS Overview](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview) — ★★★☆☆
- Microsoft: [FSMO Role Placement](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/planning-operations-master-role-placement) — ★★★☆☆

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-07-29

**마지막 업데이트**: 2026-12-22

© 2026 siasia86. Licensed under CC BY 4.0.
