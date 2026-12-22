---
name: hyperv-io-contention-notes
description: Hyper-V 환경의 디스크 I/O 경합 원인·진단·완화 참조 노트. Storage Stack 구조, 가상 컨트롤러 유형, Storage QoS, 성능 카운터, noisy neighbor 패턴과 레거시 게스트(CentOS 5.x)의 LIS 지원 범위·경합 증상·완화 방법 정리.
tags:
  - hyper-v
  - storage
  - io-contention
  - storage-qos
  - performance
  - cluster
  - centos
  - legacy
last_checked: 2026-11-16
sources:
  - https://learn.microsoft.com/en-us/windows-server/storage/storage-qos/storage-qos-overview
  - https://learn.microsoft.com/en-us/windows-server/administration/performance-tuning/role/hyper-v-server/storage-io-performance
  - https://learn.microsoft.com/en-us/windows-server/administration/performance-tuning/role/hyper-v-server/detecting-virtualized-environment-bottlenecks
  - https://learn.microsoft.com/en-us/windows-server/failover-clustering/failover-cluster-csvs
  - https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/Supported-CentOS-and-Red-Hat-Enterprise-Linux-virtual-machines-on-Hyper-V
  - https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/plan/should-i-create-a-generation-1-or-2-virtual-machine-in-hyper-v
  - https://docs.kernel.org/admin-guide/blockdev/
  - https://www.microsoft.com/en-us/download/details.aspx?id=55106
---

# Hyper-V I/O 경합 참조 노트

## 1. Hyper-V Storage Stack 구조

### I/O 경로 4단계

> 출처: learn.microsoft.com/en-us/windows-server/administration/performance-tuning/role/hyper-v-server/storage-io-performance

```text
1. Guest storage stack        <- 게스트 OS 드라이버
2. Host virtualization layer  <- Hyper-V VSP/VSC
3. Host storage stack         <- 호스트 OS 파일시스템·드라이버
4. Physical disk              <- 실제 디스크 하드웨어
```

모든 VM의 I/O는 호스트 스토리지 스택을 공유합니다. VM 간 I/O 경합은 3단계(Host storage stack)와 4단계(Physical disk)에서 발생합니다.

### VSP / VSC 구조

```text
[Guest VM]
  VSC (Virtualization Service Client)   <- 게스트 측 드라이버 (Linux: storvsc)
       |  VMBus (고속 내부 버스)
  VSP (Virtualization Service Provider) <- 호스트 측 드라이버
       |
  Host Storage Stack (NTFS, ReFS, CSV, 드라이버)
       |
  Physical Disk (LUN / SSD / HDD)
```

IDE 에뮬레이션 경로는 VMBus 대신 디바이스 에뮬레이션을 거칩니다.

| 구성 요소 | 역할                                             |
|-----------|--------------------------------------------------|
| VSC       | 게스트 OS에서 I/O 요청 생성                      |
| VMBus     | 하이퍼바이저 내부 통신 채널 (에뮬레이션 없음)    |
| VSP       | 호스트에서 I/O 요청 처리 및 실제 스토리지로 전달 |

### I/O 격리 부재

- Hyper-V는 기본적으로 VM 간 I/O 격리를 제공하지 않습니다.
- Storage QoS를 설정하지 않으면 물리 디스크 IOPS를 먼저 요청한 VM이 먼저 소비합니다.
- 한 VM의 I/O 폭증 → 물리 디스크 큐 포화 → 다른 VM의 I/O latency 증가로 이어집니다.

---

## 2. 가상 컨트롤러 유형

> 출처: learn.microsoft.com/en-us/windows-server/administration/performance-tuning/role/hyper-v-server/storage-io-performance

| 컨트롤러           | 방식            | 성능 | 권장 용도               |
|--------------------|-----------------|------|-------------------------|
| **IDE**            | 에뮬레이션      | 낮음 | OS 디스크 (Gen 1 VM만)  |
| **SCSI (SAS)**     | 합성(Synthetic) | 높음 | 데이터 디스크 기본 권장 |
| **Virtual FC HBA** | 합성            | 높음 | SAN 연결 환경           |

🟡 SCSI 경로는 에뮬레이션하지 않으므로 IDE보다 성능이 높습니다. 단일 SCSI 컨트롤러에 최대 64개 디스크 연결 가능합니다.

- Generation 1 VM: IDE 컨트롤러(에뮬레이션) + SCSI 컨트롤러(synthetic)
- Generation 2 VM: SCSI만 사용 (IDE 없음)

### VHD 파일 유형별 성능

| 유형         | 설명                  | 성능                    | 권장            |
|--------------|-----------------------|-------------------------|-----------------|
| Fixed        | 미리 전체 용량 할당   | 높음                    | 운영 환경 권장  |
| Dynamic      | 사용량에 따라 증가    | 낮음 (확장 오버헤드)    | 개발/테스트     |
| Differencing | 부모 디스크 기반 차분 | 낮음 (체인 깊어질수록↓) | 체크포인트 용도 |

---

## 3. I/O 경합 원인 (Noisy Neighbor)

### 주요 원인

| 원인                   | 설명                                                |
|------------------------|-----------------------------------------------------|
| **Noisy neighbor VM**  | 특정 VM이 스토리지 대역폭 독점                      |
| 물리 디스크 과부하     | 여러 VM이 동일 LUN/디스크 공유                      |
| CSV coordinator 과부하 | redirected I/O 집중 시 coordinator 노드 병목        |
| VHD fragmentation      | Dynamic VHD 확장 반복으로 단편화 발생               |
| 스냅샷/체크포인트 체인 | differencing 디스크 체인이 길어질수록 I/O 지연 증가 |

### CSV I/O 경로 특이사항

```text
CSV Direct I/O (NTFS 볼륨)
  모든 노드가 직접 디스크 접근 -> 성능 최적

CSV Redirected I/O (ReFS 볼륨 또는 장애 상황)
  coordinator 노드 경유 -> 네트워크 트래픽 증가, 지연 증가
```

🟡 ReFS로 CSV 구성 시 항상 redirected mode로 동작합니다. 그래서 SAN 기반 CSV의 Hyper-V VM 스토리지에는 NTFS를 권장하고, S2D에서는 ReFS가 Microsoft 권장입니다.

---

## 4. Storage QoS

### 공식 정의

> "Storage QoS provides a way to centrally monitor and manage storage performance for virtual
> machines using Hyper-V and the Scale-Out File Server roles. The feature automatically
> improves storage resource fairness between multiple virtual machines."
> — learn.microsoft.com/en-us/windows-server/storage/storage-qos/storage-qos-overview

핵심 기능(공식 문서 명시):

- "Mitigate noisy neighbor issues" — 단일 VM의 스토리지 리소스 독점 방지
- 자동 fairness: 기본적으로 단일 VM이 전체 스토리지를 소비하지 못하도록 함
- 정책 기반 Min/Max IOPS 설정: normalized IOPS 단위

### 적용 버전 및 배포 시나리오

| 항목      | 내용                     |
|-----------|--------------------------|
| 도입 버전 | Windows Server 2016      |
| 에디션    | Datacenter (S2D 구성 시) |

| 시나리오                         | 요구사항                              |
|----------------------------------|---------------------------------------|
| Hyper-V + Scale-Out File Server  | SOFS 클러스터 + Hyper-V 컴퓨트 노드   |
| Hyper-V + Cluster Shared Volumes | Failover Cluster + Hyper-V 역할 + CSV |

### Normalized IOPS 개념

> "All of the storage usage is measured in Normalized IOPS. This is a count of the storage
> input/output operations per second. Any IO that is 8KB or smaller is considered as one
> normalized IO. Any IO that is larger than 8KB is treated as multiple normalized IOs.
> For example, a 256KB request is treated as 32 normalized IOPS."

```text
8KB 이하 I/O  = 1 normalized IOPS
256KB I/O     = 32 normalized IOPS (256 / 8 = 32)
```

I/O 크기가 달라도 공정하게 비교하기 위해 8KB 단위로 정규화합니다.

- 기본 단위 8KB는 변경할 수 있습니다: `Set-StorageQosPolicyStore -IOPSNormalizationSize 32KB` (스토리지 클러스터 전체에 적용, 확인은 `Get-StorageQosPolicyStore`)

### QoS Policy 속성

| 속성         | 설명                                           |
|--------------|------------------------------------------------|
| PolicyId     | 정책 고유 식별자 (자동 생성)                   |
| MinimumIOPS  | 보장 최소 normalized IOPS                      |
| MaximumIOPS  | 제한 최대 normalized IOPS (0 = 무제한)         |
| ParentPolicy | 상위 정책 참조                                 |
| PolicyType   | Dedicated (VM별 독립) / Aggregated (공유 합산) |

#### Policy 유형 비교

| 유형           | 공식 설명                                                                                               | 사용 예           |
|----------------|---------------------------------------------------------------------------------------------------------|-------------------|
| **Dedicated**  | "the maximum and minimum throughputs are managed for individual VHD/VHDx"                               | 중요 VM 보호      |
| **Aggregated** | "the specified MinimumIOPS MaximumIOPS and Bandwidth are shared among all flows assigned to the policy" | 동일 등급 VM 묶음 |

#### Flow Status 값

| Status                 | 공식 설명                                                           |
|------------------------|---------------------------------------------------------------------|
| Ok                     | No issues exist                                                     |
| InsufficientThroughput | A policy is applied, but the Minimum IOPS cannot be delivered       |
| UnknownPolicyId        | A policy was assigned to the VM but is missing from the file server |

### 주요 PowerShell 명령어

```powershell
# Storage QoS 리소스 상태 확인
Get-ClusterResource -Name "Storage Qos Resource"

# QoS 정책 목록 조회
Get-StorageQosPolicy

# 새 정책 생성 (최소 100, 최대 500 IOPS)
New-StorageQosPolicy -Name "StandardVM" -MinimumIops 100 -MaximumIops 500

# Dedicated 정책 생성 (중요 VM 최소 IOPS 보장)
New-StorageQosPolicy -Name "CriticalVM-Floor" -MinimumIops 500 -MaximumIops 5000 -PolicyType Dedicated

# 특정 VHD에 정책 적용
Set-VMHardDiskDrive -VMName "VM01" -ControllerNumber 0 -ControllerLocation 0 `
    -QoSPolicyID (Get-StorageQosPolicy -Name "StandardVM").PolicyId

# VM의 모든 디스크에 정책 적용
$policy = Get-StorageQosPolicy -Name "CriticalVM-Floor"
Get-VM "VM02" | Get-VMHardDiskDrive | Set-VMHardDiskDrive -QoSPolicyID $policy.PolicyId

# flow별 IOPS·상태 확인
Get-StorageQosFlow | Sort-Object -Property StorageNodeIOPS -Descending |
    Format-Table InitiatorName, FilePath, InitiatorIOPS, InitiatorLatency, StorageNodeIOPS, Status

# 정책 Min/Max와 flow 상태 함께 확인
Get-StorageQosFlow | Format-Table InitiatorName, MinimumIOPS, MaximumIOPS, StorageNodeIOPS, Status

# 볼륨별 확인
Get-StorageQosVolume | Format-Table MountPoint, IOPS, Latency, Status
```

---

## 5. 성능 카운터

> 출처: learn.microsoft.com/en-us/windows-server/administration/performance-tuning/role/hyper-v-server/detecting-virtualized-environment-bottlenecks

### 호스트 스토리지 병목 진단

| 카운터                                         | 임계 기준 | 의미           |
|------------------------------------------------|-----------|----------------|
| `PhysicalDisk(*)\Avg. Disk sec/Read`           | > 50ms    | 읽기 지연 높음 |
| `PhysicalDisk(*)\Avg. Disk sec/Write`          | > 50ms    | 쓰기 지연 높음 |
| `PhysicalDisk(*)\Avg. Disk Read Queue Length`  | 기준 없음 | 읽기 큐 적체   |
| `PhysicalDisk(*)\Avg. Disk Write Queue Length` | 기준 없음 | 쓰기 큐 적체   |
| `PhysicalDisk(*)\Disk Transfers/sec`           | 사양 대비 | 총 IOPS        |

출처 문서는 지연이 지속적으로 50ms를 넘으면 조치하라고 안내하며 큐 길이 카운터의 임계값은 제시하지 않습니다. `Disk Transfers/sec`는 출처 문서 목록에 없는 보조 카운터입니다(2026-11-16 확인).

### Hyper-V 가상 스토리지 카운터

| 카운터                                                   | 설명             |
|----------------------------------------------------------|------------------|
| `Hyper-V Virtual Storage Device(*)\Read Bytes/sec`       | VM별 읽기 처리량 |
| `Hyper-V Virtual Storage Device(*)\Write Bytes/sec`      | VM별 쓰기 처리량 |
| `Hyper-V Virtual Storage Device(*)\Read Operations/sec`  | VM별 읽기 IOPS   |
| `Hyper-V Virtual Storage Device(*)\Write Operations/sec` | VM별 쓰기 IOPS   |
| `Hyper-V Virtual Storage Device(*)\Latency`              | VM별 I/O 지연    |

### 명령어로 확인

```powershell
# 실시간 물리 디스크 큐 확인 (1초 간격, 5회)
Get-Counter "\PhysicalDisk(*)\Avg. Disk Queue Length" -SampleInterval 1 -MaxSamples 5

# VM별 스토리지 I/O 확인
Get-Counter "\Hyper-V Virtual Storage Device(*)\Read Operations/sec",
            "\Hyper-V Virtual Storage Device(*)\Write Operations/sec" `
    -SampleInterval 1 -MaxSamples 3

# VM별 누적 디스크 읽기/쓰기량 (Enable-VMResourceMetering으로 리소스 측정을 먼저 켜야 함)
Get-VM | Measure-VM | Select-Object VMName, AggregatedDiskDataRead, AggregatedDiskDataWritten
```

Storage QoS flow 모니터링은 [4. Storage QoS](#4-storage-qos)의 명령어를 사용합니다.

---

## 6. I/O 경합 완화 방법

| 방법                          | 설명                               | 효과                |
|-------------------------------|------------------------------------|---------------------|
| **Storage QoS 정책 적용**     | MaximumIOPS로 noisy neighbor 제한  | 직접적              |
| **VM을 다른 스토리지로 분산** | 부하 분산                          | 근본적              |
| **Fixed VHD 사용**            | Dynamic/Differencing 오버헤드 제거 | 성능 향상           |
| **SCSI 컨트롤러 사용**        | IDE 에뮬레이션 제거                | 지연 감소           |
| **스냅샷/체크포인트 제거**    | differencing 체인 단축             | 지연 감소           |
| **Tiered Storage Spaces**     | 핫 데이터 SSD 자동 배치            | 처리량 향상         |
| **CSV 재조정**                | coordinator 노드 부하 분산         | redirected I/O 감소 |
| **VM 이관**                   | 저부하 노드로 Live Migration       | 경합 회피           |

```powershell
# 스냅샷 보유 VM 목록 확인
Get-VM | Where-Object { (Get-VMSnapshot -VMName $_.Name).Count -gt 0 } |
    Select-Object Name, @{n='Snapshots';e={(Get-VMSnapshot -VMName $_.Name).Count}}

# VHD 유형 확인
Get-VM | Get-VMHardDiskDrive | ForEach-Object {
    $info = Get-VHD $_.Path
    [PSCustomObject]@{
        VM   = $_.VMName
        Path = $_.Path
        Type = $info.VhdType
        Size = "$([math]::Round($info.FileSize/1GB,1)) GB"
    }
}
```

---

## 7. 레거시 게스트: CentOS 5.x

### 지원 상태

- 2026-07-16 기준, Microsoft 공식 지원 매트릭스(Supported CentOS and RHEL VMs on Hyper-V)에서 CentOS/RHEL 5.x, 6.x 항목이 제거되었습니다.
- 현재 나열된 버전은 **7.x, 8.x, 9.x, 10.x** 입니다.
- 2026-11-09 확인: Microsoft Download Center의 LIS 4.3.5(2024-07-15 게시)는 RHEL/CentOS 5.2~5.11을 대상으로 안내하며 호스트는 Windows Server 2008 R2~2019입니다.
- CentOS 5.11은 Generation 1만 가능합니다. RHEL/CentOS 5.9부터는 Hyper-V 드라이버(`hv_vmbus`·`hv_storvsc`·`hv_netvsc` 등)가 커널에 들어 있어 LIS를 설치하지 않아도 synthetic 드라이버를 쓸 수 있습니다(게스트에서 `lsmod | grep hv_`로 확인). 내장 드라이버도 LIS도 없는 5.8 이하에서는 IDE 에뮬레이션 경로를 사용합니다.

### CentOS 5.11 기술 제약

| 항목                       | CentOS 5.11 상태                             | 최신 Linux (7.x+)   |
|----------------------------|----------------------------------------------|---------------------|
| 커널 버전                  | 2.6.18                                       | 3.10+ / 4.x+        |
| LIS (Integration Services) | 5.9+ 커널 내장, LIS 4.3.5 선택               | Built-in            |
| 디스크 드라이버            | storvsc (5.9+ 내장)                          | storvsc (synthetic) |
| 네트워크 드라이버          | netvsc (5.9+ 내장)                           | netvsc (synthetic)  |
| I/O scheduler              | CFQ (단일 큐)                                | blk-mq (멀티큐)     |
| Generation                 | 1만 가능                                     | 1 또는 2            |
| 동적 메모리                | Hot Add 미지원, Ballooning은 LIS 4.x(64비트) | 지원                |
| SCSI 부팅                  | 불가                                         | Generation 2 가능   |

### IDE 에뮬레이션과 synthetic 드라이버 비교

| 항목         | IDE 에뮬레이션             | storvsc (Synthetic)          |
|--------------|----------------------------|------------------------------|
| 경로         | 전체 디바이스 에뮬레이션   | VMBus 직접 통신              |
| CPU 오버헤드 | 높음 (trap 발생)           | 낮음 (hypercall)             |
| 큐 깊이      | 1 (단일 요청), 출처 미확인 | 64+ (병렬 처리), 출처 미확인 |
| 최대 IOPS    | ~5,000, 출처 미확인        | ~50,000+, 출처 미확인        |
| latency      | 높음                       | 낮음                         |

🟡 큐 깊이와 최대 IOPS 수치는 출처를 확인하지 못한 경험적 추정치입니다. 실제 값은 호스트 스토리지·드라이버 버전에 따라 달라지므로 비교 방향만 참고합니다.

### I/O 경합 시 증상

커널 메시지(dmesg):

```text
sd 0:0:0:0: timing out command, waited 30s
end_request: I/O error, dev sda, sector XXXXX
hda: lost interrupt
Buffer I/O error on device sda1, logical block XXXXX
EXT3-fs error (device sda1): ext3_journal_start_sb: Detected aborted journal
EXT3-fs (sda1): Remounting filesystem read-only
```

프로세스 상태:

```text
# ps aux 에서 D state 다수 발생
root    1234  0.0  0.0      0     0 ?   D    14:00   0:00 [flush-8:0]

# load average 급등 (CPU idle인데 load 높음)
top - 14:05:30 up 45 days, load average: 85.20, 42.10, 15.30
```

영향 체인:

```text
Host I/O saturation
    |
    v
Guest disk queue full (IDE: depth=1)
    |
    v
Guest kernel I/O timeout (30s default)
    |
    v
Filesystem remount read-only or kernel panic
```

### CentOS 5.x 완화 우선순위

[6. I/O 경합 완화 방법](#6-io-경합-완화-방법)의 일반 방법에 더해 레거시 게스트에서는 다음 순서를 고려합니다.

| 우선순위 | 방법             | 설명                                         | 효과  |
|----------|------------------|----------------------------------------------|-------|
| 1        | VHD 물리 분리    | CentOS VM의 VHD를 전용 물리 디스크/LUN 배치  | ★★★★★ |
| 2        | Storage QoS 적용 | Min IOPS 보장 정책 (SOFS/CSV 환경 필수)      | ★★★★☆ |
| 3        | Fixed VHD 사용   | Dynamic VHD → Fixed VHD (조각화 방지)        | ★★★☆☆ |
| 4        | I/O timeout 증가 | 게스트 내 `/sys/block/sda/device/timeout` 값 | ★★☆☆☆ |
| 5        | VM 이관          | I/O 부하 낮은 노드로 Live Migration          | ★★★☆☆ |
| 6        | OS 업그레이드    | CentOS 5 → Microsoft 지원 목록의 OS          | ★★★★★ |

### I/O timeout 조정 (게스트 내)

```bash
# 현재 timeout 확인 (기본 30초). 디스크가 sdX일 때만 해당하며 에뮬레이션 IDE(hdX)에는 이 파일이 없음
cat /sys/block/sda/device/timeout

# 임시 변경 (120초)
echo 120 > /sys/block/sda/device/timeout

# 영구 적용: /etc/rc.local 에 추가
echo 'echo 120 > /sys/block/sda/device/timeout' >> /etc/rc.local
```

🟡 timeout 증가는 근본 해결이 아닌 임시 조치입니다. I/O 대기 시간만 늘어나므로 애플리케이션 응답 지연은 그대로 발생합니다.

### 게스트 내 모니터링

```bash
# I/O 대기 확인
iostat -x 2
vmstat 2
cat /proc/diskstats

# D state 프로세스 확인
ps aux | awk '$8 ~ /D/'

# dmesg I/O 오류 확인
dmesg | grep -i "error\|timeout\|lost interrupt"
```
