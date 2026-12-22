# Windows Server 에디션과 라이선스

<!-- reference: _reference/windows_server_editions_licensing_notes.md -->

Windows Server 2022·2025의 에디션 종류, Standard vs Datacenter 차이, 코어 라이선스와 비용, CAL·External Connector, 볼륨 라이선스와 Software Assurance, 활성화(KMS·MAK·AVMA), 평가판과 에디션 전환, Azure·하이브리드 혜택, 수명주기와 ESU를 정리합니다.

기능 자체의 개념(S2D, Shielded VM, SDN, Hotpatch 동작, Server Core 등)은 [windows_server_key_concepts.md](./windows_server_key_concepts.md)에서 다룹니다. 라이선스 조건은 계약 프로그램과 시점에 따라 달라지므로 실제 구매·준수 판단은 Microsoft Product Terms와 판매 파트너 확인을 기준으로 합니다.

## 목차

| 섹션                                                                                                          |
|---------------------------------------------------------------------------------------------------------------|
| [1. 에디션 종류](#1-에디션-종류)                                                                              |
| [2. Standard vs Datacenter](#2-standard-vs-datacenter)                                                        |
| [3. 코어 라이선스와 비용](#3-코어-라이선스와-비용)                                                            |
| [4. CAL과 External Connector](#4-cal과-external-connector)                                                    |
| [5. 볼륨 라이선스와 Software Assurance](#5-볼륨-라이선스와-software-assurance)                                |
| [6. 활성화 방식](#6-활성화-방식)                                                                              |
| [7. 키 유무에 따른 동작](#7-키-유무에-따른-동작)                                                              |
| [8. 에디션 전환](#8-에디션-전환)                                                                              |
| [9. Azure·하이브리드 혜택](#9-azure하이브리드-혜택)                                                           |
| [10. 수명주기](#10-수명주기)                                                                                  |
| [11. 수명주기 종료 후 — ESU (Extended Security Updates)](#11-수명주기-종료-후--esu-extended-security-updates) |
| [12. 확인 명령어](#12-확인-명령어)                                                                            |

---

## 1. 에디션 종류

Windows Server 2022/2025 LTSC는 다음 에디션으로 제공됩니다(Lifecycle 페이지 기준: Datacenter, Datacenter: Azure Edition, Essentials, Standard).

| 에디션                        | 대상 환경                   | 특징                                                                                                                                              |
|-------------------------------|-----------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| **Standard**                  | 비가상화 또는 저밀도 가상화 | 라이선스한 서버당 **Windows Server VM(OSE) 2개** 권리. S2D·Network Controller·Guarded Host 미포함                                                 |
| **Datacenter**                | 고밀도 가상화, SDDC 환경    | VM 무제한, Storage Spaces Direct·Shielded VM 호스트·Network Controller(SDN) 포함                                                                  |
| **Datacenter: Azure Edition** | Azure IaaS, Azure Local VM  | Hotpatch, Azure Extended Networking(2025), SMB over QUIC(2022에서는 이 에디션 전용). KMS 호스트 불가(Azure가 활성화), 기능 비교표상 Containers ❌ |
| **Essentials**                | 소규모 사업장               | **OEM 전용**. 최대 25사용자·50디바이스, 단일 소켓 서버에서 최대 10코어·VM 1개를 서버 라이선스로 포함                                              |

🟡 Standard와 Datacenter는 **동일한 설치 미디어**에서 설치하며, 설치 시 선택한 에디션과 입력한 키로 결정됩니다. Standard → Datacenter는 설치 후에도 전환할 수 있습니다([8. 에디션 전환](#8-에디션-전환)).

🟡 별도로 컨테이너 호스트용 **Annual Channel**(Server Core만, Datacenter 활성화 키, Software Assurance 고객 대상)이 있습니다. 채널 개념은 [개념 문서의 LTSC vs Annual Channel](./windows_server_key_concepts.md#ltsc-vs-annual-channel)을 참고합니다.

### 에디션별 핵심 차이 한 줄 요약

| 에디션                        | 언제 선택하는가                                            |
|-------------------------------|------------------------------------------------------------|
| **Standard**                  | VM 10개 이하, SDDC 기능 불필요, 비용 절감 우선             |
| **Datacenter**                | VM 11개 이상, HCI(S2D), Shielded VM, SDN, AVMA 호스트 필요 |
| **Datacenter: Azure Edition** | Azure·Azure Local에서 Hotpatch 등 Azure 전용 기능 필요     |
| **Essentials**                | 25명 이하 소규모, OEM 서버와 함께 구매, CAL 관리 단순화    |

[⬆ 목차로 돌아가기](#목차)

---

## 2. Standard vs Datacenter

### VM 수 제한 (핵심 차이)

| 항목                                     | Standard                                 | Datacenter     |
|------------------------------------------|------------------------------------------|----------------|
| Windows Server 게스트 VM (라이선스 포함) | **2개** + Hyper-V 호스트 1개             | **무제한**     |
| VM 추가 방법                             | 서버 코어 전체를 다시 라이선스(stacking) | 추가 비용 없음 |

```text
Standard 라이선스 1세트(서버 전체 코어) = 서버 1대 + Windows Server 게스트 VM 2개
Standard 라이선스 2세트(같은 서버에 중복 적용) = 서버 1대 + Windows Server 게스트 VM 4개
Datacenter 라이선스 1세트 = 서버 1대 + Windows Server 게스트 VM 무제한

Linux VM, Windows Client 등 비-Windows Server OS는 이 카운트에 포함되지 않음
```

### 컨테이너 라이선스

| 항목                                   | Standard   | Datacenter | Datacenter: Azure Edition  |
|----------------------------------------|------------|------------|----------------------------|
| Windows Server 컨테이너 (Process 격리) | **무제한** | 무제한     | 기능 비교표상 ❌ (주 참고) |
| Hyper-V 격리 컨테이너                  | **2개**    | 무제한     | 기능 비교표상 ❌ (주 참고) |

🟡 Standard에서 **Hyper-V 격리 컨테이너가 2개 제한**인 이유: 각 컨테이너가 전용 경량 VM을 가지므로 VM(OSE) 2개 권리와 같은 몫으로 셉니다(VM 2개 또는 Hyper-V 컨테이너 2개). 격리 방식 자체의 차이는 [개념 문서의 Hyper-V 컨테이너 격리 모드](./windows_server_key_concepts.md#hyper-v-컨테이너-격리-모드)를 참고합니다.

🟡 Datacenter: Azure Edition은 에디션 비교표에서 Containers 기능이 ❌ 표시이지만, locks and limits 표에는 컨테이너 무제한으로 적혀 있어 공식 문서끼리 표기가 다릅니다. 이 에디션에서 컨테이너를 쓸 계획이면 배포 전에 확인합니다.

🟡 VM 단위 라이선스([3. 코어 라이선스와 비용](#3-코어-라이선스와-비용))를 쓰면 VM 1개의 OSE에서 Hyper-V 컨테이너 1개 또는 Process 격리 컨테이너 여러 개를 실행할 수 있습니다.

### 기능 비교

Windows Server 2025 에디션 비교표 기준입니다. 2022와 다른 항목은 비고에 적습니다.

| 기능                               | Standard | Datacenter | 비고                                                                       |
|------------------------------------|----------|------------|----------------------------------------------------------------------------|
| Hyper-V                            | ✅       | ✅         |                                                                            |
| Failover Clustering                | ✅       | ✅         |                                                                            |
| Storage Spaces                     | ✅       | ✅         |                                                                            |
| Storage Spaces Direct (S2D)        | ❌       | ✅         | HCI 클러스터                                                               |
| Storage Replica                    | ✅ 제한  | ✅         | Standard: 1 partnership·1 resource group·단일 2TB 볼륨                     |
| Host Guardian Hyper-V Support      | ❌       | ✅         | Shielded VM 실행 호스트(Guarded Host). HGS 서버 자체는 두 에디션 모두 가능 |
| AVMA 호스트                        | ❌       | ✅         | Standard는 Datacenter 호스트 위의 게스트로만 AVMA 사용                     |
| Network Controller (SDN)           | ❌       | ✅         | SDN 제어 평면                                                              |
| Software-defined Datacenter (SDDC) | ❌       | ✅         | S2D + SDN 조합                                                             |
| GPU partitioning                   | ✅ 제한  | ✅         | 2025. Standard는 독립 서버용, 클러스터 HA는 Datacenter                     |
| SMB over QUIC (서버)               | ✅       | ✅         | 2025부터. 2022는 Azure Edition만                                           |
| Hotpatching                        | ✅ Arc   | ✅ Arc     | 2025: Azure Arc 연결 시. 2022: Azure Edition만                             |
| KMS 호스트                         | ✅       | ✅         | Azure Edition은 불가                                                       |

### 관련 기능 개념

> S2D, Shielded VM, Network Controller(SDN), SDDC, Failover Cluster, Hotpatch, Generation 2 VM 등의 개념은
> [windows_server_key_concepts.md](./windows_server_key_concepts.md)를 참고합니다.

🟡 Shielded VM은 Windows Server 2028(프리뷰)의 제거 기능 목록에 있습니다. Shielded VM 때문에 Datacenter를 고를 때는 [개념 문서의 Shielded VM](./windows_server_key_concepts.md#shielded-vm-보호된-가상-머신)을 먼저 확인합니다.

### 선택 기준

```text
VM을 많이 운영하는가?
  │
  ├── VM 11개 이상 → Datacenter (비용 효율: Standard 6세트 = $7,056 > DC $6,771)
  │
  ├── VM 3~10개   → 상황별 선택
  │   - 비용만 고려: Standard (Standard 5세트 = $5,880 < DC $6,771)
  │   - 기능 필요 (S2D, Shielded VM, SDN, AVMA 호스트): Datacenter
  │   - 관리 편의 (VM 무제한, 증설 시 재계산 불필요): Datacenter
  │
  └── VM 0~2개 → Standard (Datacenter의 약 1/5.8 가격, $1,176 vs $6,771)
```

🟡 순수 비용 기준: VM **11개 이상**이면 Datacenter가 효율적입니다(16코어 서버, [3. 코어 라이선스와 비용](#3-코어-라이선스와-비용) 비교표 참고). 코어 수가 많은 서버도 두 에디션이 같은 비율로 늘어나므로 손익분기 VM 수는 같습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 3. 코어 라이선스와 비용

### 공식 MSRP (Windows Server 2025, 16코어 라이선스)

| 에디션        | Suggested MSRP        | 코어당 단가 | 비율              |
|---------------|-----------------------|-------------|-------------------|
| Standard      | $1,176                | ~$73.5/core | 기준              |
| Datacenter    | $6,771                | ~$423/core  | Standard × 5.76배 |
| Pay-as-you-go | $33.58/CPU core/month | -           | Azure Arc 경유    |

> 출처: microsoft.com/en-us/windows-server/pricing (확인일 2026-12-14)
> USD 기준, 국가별로 다를 수 있음. 실제 구매가는 계약 프로그램·파트너에 따라 다름. CAL 가격은 해당 페이지에 없음.

### 라이선스 모델 (물리 코어 기준)

| 항목             | 내용                                                                         |
|------------------|------------------------------------------------------------------------------|
| 기준             | Per Core — 서버의 **모든 물리 코어**를 라이선스                              |
| 최소 코어 수     | **프로세서(CPU)당 최소 8코어**, **서버 전체 최소 16코어**                    |
| 16코어 미만 서버 | 물리 코어가 10개라도 **최소 16코어 분** 구매 의무                            |
| 판매 단위        | 2-pack (코어 2개) 또는 16-pack (코어 16개)                                   |
| CAL              | 서버에 접속하는 사용자·디바이스마다 **별도 CAL 필요** (Essentials·PAYG 제외) |

```text
예: 2소켓 x 12코어 서버 (물리 코어 24개)
  → 소켓당 최소 8코어 충족, 서버 최소 16코어 충족
  → 24코어 라이선스 필요 (16-pack 1개 + 2-pack 4개 등)
  → Standard로 VM 4개가 필요하면 24코어 x 2세트 = 48코어 라이선스
```

### VM 단위 라이선스 (Licensing by virtual machine)

| 항목 | 내용                                                                                   |
|------|----------------------------------------------------------------------------------------|
| 조건 | 구독 라이선스 또는 **활성 Software Assurance**가 있는 라이선스                         |
| 계산 | VM에 할당한 가상 코어 수만큼, **VM당 최소 8코어·고객당 최소 16코어**                   |
| 용도 | 호스트 전체를 라이선스하기 어려운 환경(타사 하이퍼바이저, 일부 VM만 Windows Server 등) |

### VM 수에 따른 비용 비교 (16코어 서버, 물리 코어 라이선스)

| VM 수   | Standard 세트 수 | Standard 총비용 | Datacenter 비용 | 결과                |
|---------|------------------|-----------------|-----------------|---------------------|
| 1~2개   | 1                | $1,176          | $6,771          | Standard 유리       |
| 3~4개   | 2                | $2,352          | $6,771          | Standard 유리       |
| 5~6개   | 3                | $3,528          | $6,771          | Standard 유리       |
| 7~8개   | 4                | $4,704          | $6,771          | Standard 유리       |
| 9~10개  | 5                | $5,880          | $6,771          | Standard 유리       |
| 11~12개 | 6                | $7,056          | $6,771          | **Datacenter 유리** |

🟡 VM 11개 이상이면 Datacenter가 비용 효율적입니다. CAL 비용은 두 에디션이 같으므로 비교에서 제외했습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 4. CAL과 External Connector

CAL(Client Access License)은 Windows Server에 **접속하는 권한**에 대한 라이선스입니다. 서버 코어 라이선스와 별개로 구매합니다.

```text
서버 라이선스 (Per Core)   → 서버를 운영할 권한
CAL                        → 그 서버에 접속할 권한

= 두 가지 모두 필요
```

### CAL 종류

| 종류                   | 기준                      | 적합한 경우                                           |
|------------------------|---------------------------|-------------------------------------------------------|
| **User CAL**           | 접속 사용자 1명당         | 여러 디바이스 사용 직원 (노트북 + 모바일 + 데스크톱)  |
| **Device CAL**         | 접속 디바이스 1대당       | 공유 PC (교대 근무, 매장 단말 등 1대에 여러 명 사용)  |
| **External Connector** | 접속 대상 물리 서버 1대당 | 파트너사·고객 등 외부 사용자 대량 접속                |
| **Additive CAL**       | Base CAL에 추가           | Remote Desktop Services(RDS CAL), AD RMS 등 고급 기능 |

🟡 User CAL과 Device CAL 중 **수가 적은 쪽**을 선택하면 비용을 줄일 수 있습니다. 직원과 상주 계약자는 CAL이 필요하고, 외부 사용자는 CAL 또는 External Connector를 사용합니다.

### User CAL vs Device CAL 선택 기준

```text
직원 50명, 디바이스 80대
  → User CAL 50개 < Device CAL 80개 → User CAL 선택

직원 100명, 디바이스 30대 (공장 단말, 3교대 근무)
  → User CAL 100개 > Device CAL 30개 → Device CAL 선택

외부 파트너 수백 명이 접속
  → External Connector 1개 (서버당) vs CAL 수백 개 → External Connector 고려
```

### CAL이 필요 없는 경우

| 상황                                  | 이유                                            |
|---------------------------------------|-------------------------------------------------|
| Essentials 에디션                     | 서버 라이선스에 포함 (25사용자·50디바이스 한도) |
| 인터넷 공개 서버 (익명·미인증 접속)   | 불특정 다수 익명 접속은 CAL 불필요              |
| Azure VM (Azure 요금에 라이선스 포함) | Azure 라이선스 모델 적용                        |
| Azure Arc Pay-as-you-go               | 표준 기능 CAL 불필요 (RDS CAL은 여전히 필요)    |

### External Connector 상세

외부 사용자(파트너, 고객 등)가 서버에 접속하는 경우 개인별 CAL 대신 **접속 대상 물리 서버 1대당 External Connector 1개**로 외부 접속을 허용합니다.

| 항목        | CAL 방식           | External Connector          |
|-------------|--------------------|-----------------------------|
| 비용 기준   | 사용자/디바이스 수 | 물리 서버 수                |
| 외부 사용자 | 1명당 1 CAL        | 서버 1대당 1 EC (인원 무관) |
| 내부 사용자 | 포함               | 별도 CAL 필요               |
| 적합 상황   | 소규모 외부 접속   | 대규모 외부 접속            |

🟡 External Connector는 외부 사용자(비직원)에 대한 접속 권한만 포함합니다. 내부 직원 접속에는 별도 CAL이 여전히 필요합니다.

### 사례

```text
사내 파일 서버, AD, 프린트 서버에 직원 50명이 접속
  → Windows Server 라이선스 (Per Core) + CAL 50개 필요

인터넷에 공개된 웹 서버 (불특정 다수 익명 접속)
  → Windows Server 라이선스만 필요 (CAL 불필요)

파트너사 직원 수백 명이 접속하는 서버
  → CAL 수백 개 대신 External Connector 라이선스 1개 (물리 서버당) 선택 고려

직원 20명이 RDS로 원격 데스크톱 사용
  → Windows Server CAL 20개 + RDS CAL 20개
```

[⬆ 목차로 돌아가기](#목차)

---

## 5. 볼륨 라이선스와 Software Assurance

### Volume License 유형

기업 대량 구매를 위한 라이선스 계약 방식입니다. KMS·MAK 키와 Software Assurance가 이 경로로 제공됩니다.

| 유형                          | 대상                   | 계약 기간 | 특징                                                      |
|-------------------------------|------------------------|-----------|-----------------------------------------------------------|
| **EA (Enterprise Agreement)** | 대기업 (500 디바이스+) | 3년       | 전사 통일 라이선스, 할인율 높음, SA 포함                  |
| **EAS (EA Subscription)**     | EA와 동일              | 3년       | 구독형 EA, 계약 종료 시 사용권 없음                       |
| **Open Value**                | 중소기업               | 3년       | SA 포함, 최초 주문 최소 5개 라이선스                      |
| **Open Value Subscription**   | 중소기업               | 3년       | 구독형 Open Value                                         |
| **Open License**              | 소규모                 | 2년       | 2021-12-31 판매 종료 (CSP로 이전)                         |
| **Select Plus**               | 대기업 (부서별)        | 없음      | 사용량 기반, 부서별 유연 구매. 현재 신규 판매 여부 미확인 |
| **MPSA**                      | 중대기업               | 없음      | 단일 계약으로 여러 MS 제품 통합                           |
| **CSP**                       | 규모 무관              | 구독      | 파트너를 통한 월·연 단위 구독                             |

🟡 Volume License 경로의 ESU 구매는 **활성 Software Assurance(EA·EAS·SCE·EES 등) 또는 구독 라이선스(CSP 포함)**가 있어야 합니다([11. ESU](#11-수명주기-종료-후--esu-extended-security-updates)).

### Software Assurance (SA)

Volume License와 함께 구매하는 **유지보수·혜택 패키지**입니다. 라이선스 자체와 별도로 구매합니다.

| 혜택                    | 내용                                                                         |
|-------------------------|------------------------------------------------------------------------------|
| 새 버전 권리            | SA 유효 기간 중 출시된 신버전으로 업그레이드                                 |
| Step-up                 | Standard → Datacenter 등 상위 에디션으로 차액 전환                           |
| 재해복구 권리           | DR용 백업 인스턴스 권리                                                      |
| Flexible Virtualization | 조건을 충족하는 타사 호스팅·클라우드에서 라이선스 사용                       |
| VM 단위 라이선스        | [VM 단위 라이선스](#vm-단위-라이선스-licensing-by-virtual-machine) 사용 자격 |
| Azure Hybrid Benefit    | 온프레미스 코어 라이선스로 Azure VM 비용 절감                                |
| Annual Channel          | 컨테이너 호스트용 AC 릴리스 사용                                             |
| Azure Arc 관리 기능     | Windows Server Management enabled by Azure Arc 혜택                          |
| 배포 계획·교육          | 배포 계획 서비스, 교육 바우처 (프로그램에 따라 다름)                         |

🟡 SA 없이 새 버전으로 업그레이드하려면 신규 라이선스를 구매해야 합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 6. 활성화 방식

### 활성화 방식 비교

| 방식          | 설명                                              | 대상                     | 인터넷                  |
|---------------|---------------------------------------------------|--------------------------|-------------------------|
| **KMS**       | 사내 KMS 호스트 경유 활성화, 180일 유효·자동 갱신 | 기업 볼륨 라이선스       | 불필요                  |
| **MAK**       | Microsoft에 직접 활성화, 횟수 제한 있음           | 볼륨, 격리 환경          | 필요 (전화 활성화 가능) |
| **AVMA**      | Datacenter 호스트가 게스트 VM 자동 활성화         | Hyper-V 게스트           | 불필요                  |
| Retail Key    | 단일 키, 단일 서버 활성화                         | 소매 구매                | 필요                    |
| OEM Key       | 제조사 하드웨어에 포함                            | 서버 구매 번들           | 필요                    |
| Azure         | Azure가 자동 활성화                               | Azure VM, Azure Edition  | -                       |
| Pay-as-you-go | Azure Arc 구독으로 라이선스                       | 2025 Standard·Datacenter | 필요                    |

### KMS 상세

KMS는 사내 네트워크 내 KMS 호스트를 통해 활성화하는 기업용 방식입니다.

| 항목                | 내용                                    |
|---------------------|-----------------------------------------|
| 임계값 (서버)       | **5대 이상** 요청 시 활성화             |
| 임계값 (클라이언트) | **25대 이상**                           |
| 유효 기간           | **180일** (자동 갱신)                   |
| 갱신 주기           | **7일마다** KMS 호스트 재연결 시도      |
| KMS 호스트          | 전용 서버 불필요, 기존 서버와 공존 가능 |
| Annual Channel      | 직전 LTSC의 KMS 호스트 키(CSVLK) 사용   |

```cmd
:: KMS 서버 수동 지정
slmgr /skms <KMS서버주소:포트>
slmgr /ato

:: KMS 서버 확인
slmgr /dli
```

### AVMA 상세

활성화된 Hyper-V 호스트가 **Datacenter 에디션**이면 그 위의 Windows Server 게스트 VM을 인터넷 없이 자동 활성화합니다. 기능 개념은 [개념 문서의 AVMA](./windows_server_key_concepts.md#avma-automatic-virtual-machine-activation)를 참고합니다.

| 항목                 | 내용                                                                            |
|----------------------|---------------------------------------------------------------------------------|
| 호스트 요구          | **Datacenter 에디션** + Hyper-V 역할, 호스트 활성화 완료                        |
| 게스트 에디션        | 대상 버전의 Datacenter·Standard·Essentials 모두 가능                            |
| 게스트 버전          | 호스트 버전 이하 (예: 2025 호스트 → 2025·2022·2019·2016·2012 R2 게스트)         |
| 통합 서비스          | VM의 Data Exchange(KVP) 통합 서비스 활성화 필요 (새 VM은 기본 활성화)           |
| 인터넷               | 불필요 (오프라인 환경 가능)                                                     |
| Failover Cluster     | 게스트가 어느 노드에서 실행되든 활성화를 유지하려면 모든 노드가 활성화되어야 함 |
| 다른 하이퍼바이저    | 지원 안 함 (Hyper-V 전용)                                                       |
| Standard 호스트      | ❌ AVMA 호스트 불가                                                             |
| Pay-as-you-go 호스트 | ❌ AVMA 미제공 (VM마다 별도 라이선스)                                           |

```text
Datacenter 호스트 (활성화 완료)
  └── 게스트 VM (Standard/Datacenter/Essentials) + AVMA 키 → 자동 활성화
```

#### AVMA 키

게스트에서 `slmgr /ipk <AVMA키>`로 입력하거나 무인 설치 응답 파일에 넣습니다.

> 출처: learn.microsoft.com/en-us/windows-server/get-started/automatic-vm-activation (확인일 2026-12-14)

| 게스트 버전 | 게스트 에디션             | AVMA 키                       |
|-------------|---------------------------|-------------------------------|
| 2025        | Datacenter                | YQB4H-NKHHJ-Q6K4R-4VMY6-VCH67 |
| 2025        | Datacenter: Azure Edition | 6NMQ9-T38WF-6MFGM-QYGYM-88J4F |
| 2025        | Standard                  | WWVGQ-PNHV9-B89P4-8GGM9-9HPQ4 |
| 2022        | Datacenter                | W3GNR-8DDXR-2TFRP-H8P33-DV9BG |
| 2022        | Datacenter: Azure Edition | F7TB6-YKN8Y-FCC6R-KQ484-VMK3J |
| 2022        | Standard                  | YDFWN-MJ9JR-3DYRK-FXXRW-78VHK |
| 2019        | Datacenter                | H3RNG-8C32Q-Q8FRX-6TDXV-WMBMW |
| 2019        | Standard                  | TNK62-RXVTB-4P47B-2D623-4GF74 |
| 2019        | Essentials                | 2CTP7-NHT64-BP62M-FV6GG-HFV28 |
| 2016        | Datacenter                | TMJ3Y-NTRTM-FJYXT-T22BY-CWG3J |
| 2016        | Standard                  | C3RCX-M6NRP-6CXC9-TW2F2-4RHYD |
| 2016        | Essentials                | B4YNW-62DX9-W8V6M-82649-MHBKQ |

🟡 AVMA 키는 Microsoft가 공개한 활성화용 일반 키이며, 게스트 VM의 라이선스 권리(Datacenter 호스트의 VM 무제한 권리 등)는 별도로 갖춰야 합니다.

🟡 AVMA 요청 기록은 호스트의 **Application 로그 이벤트 ID 12310**, VM의 **이벤트 ID 12309**에 남습니다. AVMA 키를 다른 키(Retail·OEM·VL)로 바꾸면 KVP 데이터를 정리합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 7. 키 유무에 따른 동작

### 설치 유형별 비교

| 유형              | 방법                      | 유효 기간 | 비고                                                 |
|-------------------|---------------------------|-----------|------------------------------------------------------|
| **정품 키 입력**  | 설치 중 또는 `slmgr /ipk` | 영구      | 없음                                                 |
| **평가판 (Eval)** | Evaluation 미디어 사용    | **180일** | 미활성화 시 바탕화면 우측 하단에 남은 평가 기간 표시 |
| **키 입력 없음**  | 설치 중 키 생략           | **30일**  | Unlicensed state (Initial Grace Period)              |

### 키 없음 / 미활성화 상태 (Unlicensed state)

키 없이 설치하거나 30일 유예 기간(Initial Grace Period) 이후 활성화하지 않으면
**Unlicensed state**가 됩니다.

공식 문서 (`activation-slmgr-vbs-options`, `upgrade-conversion-options`) 에서 확인된 내용:

| 현상      | 내용                                                      |
|-----------|-----------------------------------------------------------|
| 알림 표시 | 바탕화면 우측 하단에 활성화 알림 표시 (Notification mode) |
| 서버 기능 | 핵심 서버 역할은 동작 (Hyper-V, Failover Cluster 등)      |

🟡 Windows Server 2008 이후 Reduced Functionality Mode(RFM)는 폐지됐습니다.
배경화면 강제 변경·개인 설정 제한 등의 상세 동작은 공식 문서에 명시되지 않습니다.
운영 환경에서는 라이선스 준수가 필수입니다.

### 평가판 연장 (rearm)

```cmd
:: 평가판 유예 기간 리셋 (최대 5회, 총 ~3년)
slmgr /rearm
:: 재부팅 후 180일 재시작

:: 남은 rearm 횟수 확인
slmgr /dlv
```

🟡 rearm은 시험·검증 환경의 기간 연장용입니다. 운영 전환은 [8. 에디션 전환](#8-에디션-전환)의 정식 전환 절차를 따릅니다.

[⬆ 목차로 돌아가기](#목차)

---

## 8. 에디션 전환

### 전환 가능 방향

| 전환 방향                          | 가능 여부 | 방법                                           |
|------------------------------------|-----------|------------------------------------------------|
| Evaluation Standard → Standard     | ✅        | `DISM /Set-Edition` + 정품 키                  |
| Evaluation Standard → Datacenter   | ✅        | `DISM /Set-Edition` + 정품 키                  |
| Evaluation Datacenter → Datacenter | ✅        | `DISM /Set-Edition` + 정품 키                  |
| Evaluation Datacenter → Standard   | ❌        | 재설치                                         |
| Evaluation(DC 역할 설치) → 정식    | ❌        | 정식 버전 DC 추가 → FSMO 이전 → 평가판 DC 강등 |
| Standard → Datacenter              | ✅        | `DISM /Set-Edition` + Datacenter 키            |
| **Datacenter → Standard**          | ❌        | **재설치 필요**                                |
| Essentials → 정식 Standard 등      | ✅        | `slmgr /ipk` (Retail·VL·OEM 키)                |
| Retail ↔ VL ↔ OEM (같은 에디션)    | ✅        | `slmgr /ipk` (평가판은 먼저 Retail로 전환)     |
| Core ↔ Desktop Experience          | ❌        | 재설치 필요 (2016부터)                         |

🟡 `DISM /online /Get-TargetEditions`에 원하는 대상이 없으면 전환할 수 없으며 재설치해야 합니다. 2016부터는 Desktop Experience 평가판을 Core 정식 버전으로 바꿀 수 없습니다.

### 평가판 → 정식 전환

```cmd
:: 1. 현재 에디션 확인 (평가판이면 이름에 Eval 포함, 예: ServerDatacenterEval)
DISM /online /Get-CurrentEdition

:: 2. 전환 가능한 대상 에디션 확인
DISM /online /Get-TargetEditions

:: 3. (선택) 사용 조건 저장 후 검토
DISM /online /Set-Edition:ServerStandard /GetEula:C:\license.rtf

:: 4. 전환 (재부팅 필요)
DISM /online /Set-Edition:ServerStandard /ProductKey:<정품 키> /AcceptEula

:: 5. 활성화와 확인
slmgr /ato
slmgr /dli
```

### Standard → Datacenter 업그레이드

```cmd
:: 1. 현재 에디션 확인 (예: ServerStandard)
DISM /online /Get-CurrentEdition

:: 2. 업그레이드 가능 에디션 확인
DISM /online /Get-TargetEditions

:: 3. Datacenter로 전환 (재부팅 필요)
DISM /online /Set-Edition:ServerDatacenter /ProductKey:<Datacenter키> /AcceptEula

:: 4. 전환 확인
DISM /online /Get-CurrentEdition
```

🟡 설치 옵션(Server Core·Desktop Experience) 비교는 [개념 문서의 Server Core vs Desktop Experience](./windows_server_key_concepts.md#server-core-vs-desktop-experience)를 참고합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 9. Azure·하이브리드 혜택

| 혜택·옵션                                      | 조건                                                                     | 내용                                                                            |
|------------------------------------------------|--------------------------------------------------------------------------|---------------------------------------------------------------------------------|
| Azure Hybrid Benefit (Windows Server)          | 활성 SA 또는 적격 구독 라이선스의 코어 라이선스                          | Azure VM의 Windows Server 라이선스 비용 절감. **VM당 최소 8코어 라이선스** 할당 |
| Pay-as-you-go (Azure Arc)                      | 2025 Standard·Datacenter, Arc 에이전트 1.47+, 미활성화 상태, 인터넷 연결 | 코어·월 단위 과금($33.58/core/month). 두 에디션 같은 가격                       |
| Hotpatch (Azure Arc)                           | 2025 Standard·Datacenter, Arc 연결                                       | Hotpatch 문서 기준 추가 비용 없이 제공(확인일 2026-12-14)                       |
| Windows Server Management enabled by Azure Arc | 활성 SA 또는 구독 라이선스                                               | Azure Update Manager, WAC in Azure, Best Practices Assessment 등                |
| ESU (Azure)                                    | Azure VM 등 Azure 대상                                                   | 2012/R2 ESU 무료 제공(종료), 2016 ESU는 Azure에서도 유료                        |
| ESU enabled by Azure Arc                       | Arc 연결 온프레미스·타 클라우드 서버                                     | 월 과금, 키 관리 불필요                                                         |

### Pay-as-you-go 주의 사항

| 항목         | 내용                                                                             |
|--------------|----------------------------------------------------------------------------------|
| CAL          | 표준 기능에는 CAL 불필요, **RDS CAL은 필요**                                     |
| 가상화 권리  | 해당 장치에만 적용. 같은 서버의 VM 권리 없음, **AVMA 사용 불가**                 |
| 설치 중 선택 | Retail 미디어에서만 설치 화면 선택 가능. Eval·VL 미디어는 설치 후 Arc에서 활성화 |
| 과금         | 장치를 끄거나 해제해도 PAYG를 비활성화하기 전까지 과금 계속                      |
| 시험         | 활성화 후 7일 무료                                                               |

🟡 Azure Hybrid Benefit으로 실행하는 워크로드는 SA 또는 구독 라이선스 기간 안에서만 실행할 수 있습니다. 만료 전에 갱신하거나 혜택을 해제합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 10. 수명주기

Windows Server LTSC는 Fixed Lifecycle Policy(Mainstream 5년 + Extended 5년)를 따릅니다. Annual Channel 릴리스는 출시 후 24개월(Mainstream 18개월 + Extended 6개월) 지원됩니다.

| 버전                | GA         | Mainstream 종료 | Extended 종료 | 현황 (2026-12-14)  |
|---------------------|------------|-----------------|---------------|--------------------|
| Windows Server 2016 | 2016-10-15 | 2022-01-11      | 2027-01-12    | Extended 지원 중   |
| Windows Server 2019 | 2018-11-13 | 2024-01-09      | 2029-01-09    | Extended 지원 중   |
| Windows Server 2022 | 2021-08-18 | 2026-10-13      | 2031-10-14    | Extended 지원 중   |
| Windows Server 2025 | 2024-11-01 | 2029-11-13      | 2034-11-14    | Mainstream 지원 중 |

> Lifecycle 페이지는 종료 시각을 태평양 시간(PT) 기준 다음 날 06:59:59로 표기합니다(예: 2022 Mainstream 종료 10/14/2026 6:59:59 AM PT). 위 표는 마지막 지원일 기준입니다.

🟡 Windows Server 2022는 **2026-10-13에 Mainstream 지원이 종료**됐습니다. Extended 지원 종료(2031-10-14)까지 보안 업데이트는 계속 제공되지만 비보안 개선은 제공되지 않습니다. 2022 Azure Edition의 Hotpatch 지원도 Mainstream 종료까지였습니다. 신규 구축은 2025를 권장합니다.

🟡 Windows Server 2016은 2027-01-12에 Extended 지원이 종료됩니다. 계속 운영하려면 업그레이드 또는 ESU를 계획합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 11. 수명주기 종료 후 — ESU (Extended Security Updates)

Extended Security Updates는 Extended 지원 종료 후에도 보안 패치를 계속 받을 수 있는 유료 프로그램입니다. 제품 수명주기를 늘리지 않으며, 마이그레이션까지의 임시 수단입니다.

### ESU 제공 내용

| 항목        | 내용                                                         |
|-------------|--------------------------------------------------------------|
| 포함        | Critical·Important 등급 보안 업데이트                        |
| 미포함      | 기능 업데이트, 요청형 비보안 수정, 설계 변경, 일반 기술 지원 |
| 최대 기간   | Extended 지원 종료 후 **최대 3년** (Year 1~3)                |
| Azure VM    | 2012/R2 **무료**(자동 적용), 2016 **유료**                   |
| On-premises | **유료** (Commercial Licensing 또는 Azure Arc 경유)          |

### 적용 버전 (확인일 2026-12-14)

| 버전                   | Extended 종료 | ESU Year 1 | ESU Year 2 | ESU Year 3 | 현황              |
|------------------------|---------------|------------|------------|------------|-------------------|
| Windows Server 2012    | 2023-10-10    | 2024-10-08 | 2025-10-14 | 2026-10-13 | ESU 종료          |
| Windows Server 2012 R2 | 2023-10-10    | 2024-10-08 | 2025-10-14 | 2026-10-13 | ESU 종료          |
| Windows Server 2016    | 2027-01-12    | 2028-01-11 | 2029-01-09 | 2030-01-08 | ESU 시작 전       |
| Windows Server 2019    | 2029-01-09    | 미발표     | 미발표     | 미발표     | ESU FAQ 표에 없음 |

🟡 2012/2012 R2는 ESU Year 3가 2026-10-13에 끝나 더 이상 보안 업데이트를 받을 수 없습니다. 아직 남아 있다면 즉시 업그레이드·이전 대상입니다.

🟡 2016 ESU는 Azure에서도 유료입니다. 2019 ESU 일정은 ESU FAQ 표에 아직 없습니다.

### ESU 비용 구조 (On-premises, Commercial Licensing)

| 연도   | 비용                                 | 비고                                  |
|--------|--------------------------------------|---------------------------------------|
| Year 1 | 전체 라이선스 가격의 **100%** (연간) | 예: Standard 16코어 기준 연간 ~$1,176 |
| Year 2 | 동일 (100%)                          | Year 1 구매 필수 선행                 |
| Year 3 | 동일 (100%)                          | Year 2 구매 필수 선행                 |

🟡 "전체 라이선스 가격"은 License-only 구매 가격이며 L+SA 계약의 라이선스 부분이 아닙니다. 3년 합산 시 OS 라이선스 비용의 **3배**가 추가로 들므로 대부분의 경우 상위 버전 업그레이드가 더 경제적입니다.

> 출처: learn.microsoft.com/en-us/lifecycle/faq/extended-security-updates
> "Year 1: 100% of full license price annually"

### ESU 획득 방법

| 방법                        | 비용 | 조건                                                                            |
|-----------------------------|------|---------------------------------------------------------------------------------|
| Azure VM으로 마이그레이션   | 무료 | 2012/R2는 자동 적용 (2016은 유료)                                               |
| Azure Arc 연동 (on-prem)    | 유료 | Arc 에이전트, 월 과금. vCore(VM당 최소 8) 또는 pCore(서버당 최소 16)            |
| Commercial Licensing (연간) | 유료 | 활성 SA(EA·EAS·SCE·EES 등), 구독 라이선스(CSP 포함), 또는 SPLA License-Included |

🟡 ESU 대상 서버에 접속하는 CAL·External Connector에도 활성 SA(또는 동등한 구독)가 필요합니다.

### SE 판단 기준

```text
Extended 지원 종료 임박?
  │
  ├── Azure VM으로 이전 가능? → 2012/R2는 ESU 무료, 2016은 유료
  │
  ├── On-premises 유지 필요?
  │     └── ESU 비용 vs 업그레이드 비용 비교
  │         - ESU 3년: OS 라이선스 비용 × 3
  │         - 업그레이드: 신규 라이선스 1회 (SA 보유 시 새 버전 권리)
  │         → 대부분 업그레이드가 경제적
  │
  └── 즉시 업그레이드 불가? → ESU Year 1 구매 + 마이그레이션 계획 수립
```

[⬆ 목차로 돌아가기](#목차)

---

## 12. 확인 명령어

### 라이선스 상태 확인

```cmd
:: 에디션 및 버전
winver
systeminfo | findstr /b "OS"

:: 라이선스 기본 정보
slmgr /dli

:: 라이선스 상세 (만료일 포함)
slmgr /dlv

:: 라이선스 만료 날짜
slmgr /xpr
```

### 활성화

```cmd
:: 키 입력
slmgr /ipk <ProductKey>

:: 온라인 활성화
slmgr /ato

:: KMS 서버 지정
slmgr /skms <KMS서버:포트>
slmgr /ato
```

### 에디션 확인

```powershell
# PowerShell
Get-WindowsEdition -Online
(Get-CimInstance Win32_OperatingSystem).Caption

# LTSC / Annual Channel 구분 (2022 이상)
Get-ComputerInfo | Format-List WindowsProductName, OSDisplayVersion

# DISM
DISM /online /Get-CurrentEdition
```

### Hyper-V VM 라이선스 확인

```powershell
# VM 목록 및 상태 (VM 수 → Standard 세트 수 계산 근거)
Get-VM | Select-Object Name, State, Version

# AVMA에 필요한 Data Exchange(KVP) 통합 서비스 상태
# 서비스 이름은 OS 표시 언어를 따름. 결과가 없으면 -Name을 빼고 전체 목록에서 확인
Get-VM | Get-VMIntegrationService -Name "Key-Value Pair Exchange" |
    Select-Object VMName, Enabled

# AVMA 요청 기록 (호스트: Application 로그 이벤트 ID 12310)
Get-WinEvent -FilterHashtable @{LogName = 'Application'; Id = 12310} -MaxEvents 5 |
    Format-List TimeCreated, Message

# 게스트 VM 안에서 확인 (이벤트 ID 12309)
Get-WinEvent -FilterHashtable @{LogName = 'Application'; Id = 12309} -MaxEvents 5 |
    Format-List TimeCreated, Message
```

🟡 AVMA 이벤트는 Microsoft 문서에 "Application 로그"로 안내되어 있습니다. 이벤트 원본(Provider) 이름은 문서에 명시되지 않아 ID로 필터링합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- Microsoft: [Windows Server Pricing](https://www.microsoft.com/en-us/windows-server/pricing) — ★★★☆☆ (확인일 2026-12-14)
- Microsoft: [Windows Server 2025 licensing guidance](https://www.microsoft.com/licensing/guidance/Windows-Server-2025) — ★★★☆☆ (확인일 2026-12-14)
- Microsoft: [Comparison of Windows Server editions](https://learn.microsoft.com/en-us/windows-server/get-started/editions-comparison) — ★★★☆☆ (확인일 2026-12-14)
- Microsoft: [Locks and limits in Windows Server](https://learn.microsoft.com/en-us/windows-server/get-started/locks-limits) — ★★★☆☆ (확인일 2026-12-14)
- Microsoft: [Client Access Licenses](https://www.microsoft.com/en-us/licensing/product-licensing/client-access-license) — ★★★☆☆
- Microsoft: [Volume Licensing overview](https://www.microsoft.com/en-us/licensing/how-to-buy/how-to-buy) — ★★★☆☆
- Microsoft: [Open Value 프로그램 약관(최초 주문 최소 5개 라이선스)](https://www.microsoft.com/licensing/terms/product/ProgramAgreementSupplementalTerms/OVOVS) — ★★★☆☆ (확인일 2026-11-16)
- Microsoft: [MPSA(non-expiring agreement)](https://www.microsoft.com/en-us/licensing/mpsa/default) — ★★★☆☆ (확인일 2026-11-16)
- Microsoft: [KMS Activation Planning](https://learn.microsoft.com/en-us/windows-server/get-started/kms-activation-planning) — ★★★☆☆
- Microsoft: [Automatic Virtual Machine Activation](https://learn.microsoft.com/en-us/windows-server/get-started/automatic-vm-activation) — ★★★☆☆ (확인일 2026-12-14)
- Microsoft: [Convert Windows Server editions and license types](https://learn.microsoft.com/en-us/windows-server/get-started/upgrade-conversion-options) — ★★★☆☆ (확인일 2026-12-14)
- Microsoft: [Windows Server Pay-as-you-go with Azure Arc](https://learn.microsoft.com/en-us/windows-server/get-started/windows-server-pay-as-you-go) — ★★★☆☆ (확인일 2026-12-14)
- Microsoft: [Azure Hybrid Benefit for Windows VMs](https://learn.microsoft.com/en-us/azure/virtual-machines/windows/hybrid-use-benefit-licensing) — ★★★☆☆ (확인일 2026-12-14)
- Microsoft: [Hotpatch for Windows Server](https://learn.microsoft.com/en-us/windows-server/get-started/hotpatch) — ★★★☆☆ (확인일 2026-12-14)
- Microsoft: [Windows Server Servicing Channels](https://learn.microsoft.com/en-us/windows-server/get-started/servicing-channels-comparison) — ★★★☆☆ (확인일 2026-12-14)
- Microsoft: [Lifecycle — Windows Server 2016](https://learn.microsoft.com/en-us/lifecycle/products/windows-server-2016) — ★★★☆☆ (확인일 2026-12-14)
- Microsoft: [Lifecycle — Windows Server 2019](https://learn.microsoft.com/en-us/lifecycle/products/windows-server-2019) — ★★★☆☆ (확인일 2026-12-14)
- Microsoft: [Lifecycle — Windows Server 2022](https://learn.microsoft.com/en-us/lifecycle/products/windows-server-2022) — ★★★☆☆ (확인일 2026-12-14)
- Microsoft: [Lifecycle — Windows Server 2025](https://learn.microsoft.com/en-us/lifecycle/products/windows-server-2025) — ★★★☆☆ (확인일 2026-12-14)
- Microsoft: [ESU FAQ](https://learn.microsoft.com/en-us/lifecycle/faq/extended-security-updates) — ★★★☆☆ (확인일 2026-12-14)
- Microsoft: [Server Core vs Desktop Experience](https://learn.microsoft.com/en-us/windows-server/get-started/install-options-server-core-desktop-experience) — ★★★☆☆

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
