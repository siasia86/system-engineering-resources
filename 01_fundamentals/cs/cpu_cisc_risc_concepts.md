# CPU 아키텍처: CISC vs RISC

CPU 명령어 집합 아키텍처(ISA)의 두 가지 설계 철학을 비교합니다.

## 목차

| 섹션                                                                                                                                                                  |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [1. CISC](#1-cisc) / [2. RISC](#2-risc) / [3. CISC vs RISC 비교](#3-cisc-vs-risc-비교)                                                                                |
| [4. 파이프라인 차이](#4-파이프라인-차이) / [5. 대표 프로세서](#5-대표-프로세서) / [6. 현대 CPU의 융합](#6-현대-cpu의-융합)                                            |
| [7. 서버/클라우드 환경에서의 선택](#7-서버클라우드-환경에서의-선택) / [8. 실무 Tip](#8-실무-tip) / [9. 비유로 이해하는 CISC vs RISC](#9-비유로-이해하는-cisc-vs-risc) |
| [10. 엔디언(Endianness)](#10-엔디언endianness) / [11. 캐시 구조 (L1/L2/L3)](#11-캐시-구조-l1l2l3) / [12. 명령어 실행 과정](#12-명령어-실행-과정)                      |
| [13. CISC/RISC 역사 타임라인](#13-ciscrisc-역사-타임라인)                                                                                                             |


---

## 1. CISC

### 개요

CISC(Complex Instruction Set Computer)는 하나의 명령어로 복잡한 연산을 수행하는 설계 방식입니다. 명령어 수가 많고, 명령어마다 길이와 실행 사이클이 다릅니다.

### 특징

| 항목        | 설명                                |
|-------------|-------------------------------------|
| 명령어 수   | 많음 (수백~수천 개)                 |
| 명령어 길이 | 가변 길이 (1~15 byte, x86 기준)     |
| 실행 사이클 | 명령어마다 다름 (1~수십 사이클)     |
| 메모리 접근 | 명령어 내에서 직접 메모리 연산 가능 |
| 레지스터 수 | 상대적으로 적음                     |
| 디코딩      | 복잡 (마이크로코드 사용)            |

### 동작 방식

```
CISC: one instruction does multiple operations

  ADD [mem_addr], reg
    |
    +-- 1. Fetch address from memory
    +-- 2. Load value from memory
    +-- 3. Add register value
    +-- 4. Store result back to memory
    +-- (1 instruction, multiple cycles)
```

- 하나의 명령어가 메모리 읽기 + 연산 + 메모리 쓰기를 모두 수행
- 컴파일러 부담이 적고, 코드 밀도가 높음
- 하드웨어 복잡도가 높음

### 대표 명령어 예시 — x86

```
; 메모리에서 직접 연산
ADD [EBX+ECX*4+8], EAX    ; mem[EBX+ECX*4+8] += EAX
REP MOVSB                  ; 문자열 복사 (반복 명령어)
ENTER 16, 0                ; 스택 프레임 생성 (복합 명령어)
```

[⬆ 목차로 돌아가기](#목차)

---

## 2. RISC

### 개요

RISC(Reduced Instruction Set Computer)는 단순하고 균일한 명령어로 빠른 실행을 추구하는 설계 방식입니다. 명령어 수가 적고, 대부분 1사이클에 실행됩니다.

### 특징

| 항목        | 설명                                                                                       |
|-------------|--------------------------------------------------------------------------------------------|
| 명령어 수   | 적음 (수십~수백 개)                                                                        |
| 명령어 길이 | 고정 길이 (4 byte, AArch64·RISC-V 기본 기준. ARM Thumb·RISC-V C 확장은 2 byte 명령어 혼용) |
| 실행 사이클 | 대부분 1사이클                                                                             |
| 메모리 접근 | Load/Store 명령어만 메모리 접근                                                            |
| 레지스터 수 | 많음 (대개 16~32개)                                                                        |
| 디코딩      | 단순 (하드와이어드)                                                                        |

### 동작 방식

```
RISC: one instruction does one operation (Load/Store architecture)

  LDR  R1, [R2]       ; 1. Load value from memory to register
  ADD  R1, R1, R3     ; 2. Add registers
  STR  R1, [R2]       ; 3. Store result back to memory
  (3 instructions, each 1 cycle)
```

- 메모리 접근과 연산을 분리 (Load/Store 아키텍처)
- 파이프라인 효율이 높음
- 컴파일러가 최적화를 담당

### 대표 명령어 예시 — ARM

```
LDR  R0, [R1]         ; 메모리에서 레지스터로 로드
ADD  R0, R0, R2       ; 레지스터 간 덧셈
STR  R0, [R1]         ; 레지스터에서 메모리로 저장
CMP  R0, #0           ; 비교
BEQ  label            ; 조건 분기
```

[⬆ 목차로 돌아가기](#목차)

---

## 3. CISC vs RISC 비교

| 항목          | CISC                    | RISC                      |
|---------------|-------------------------|---------------------------|
| 명령어 수     | 많음                    | 적음                      |
| 명령어 길이   | 가변                    | 고정                      |
| 실행 사이클   | 명령어마다 다름         | 대부분 1사이클            |
| 메모리 접근   | 명령어 내 직접 가능     | Load/Store만              |
| 레지스터      | 적음                    | 많음                      |
| 파이프라인    | 복잡 (가변 길이로 인해) | 단순 (고정 길이로 효율적) |
| 코드 크기     | 작음 (명령어 밀도 높음) | 큼 (명령어 수 많음)       |
| 전력 소모     | 높음                    | 낮음                      |
| 디코딩        | 마이크로코드            | 하드와이어드              |
| 컴파일러 부담 | 적음                    | 많음 (최적화 필요)        |
| 대표 ISA      | x86, x86-64             | ARM, RISC-V, MIPS, SPARC  |

[⬆ 목차로 돌아가기](#목차)

---

## 4. 파이프라인 차이

### RISC 파이프라인 (이상적)

```
Clock:    1     2     3     4     5     6     7
Inst 1:  [IF]  [ID]  [EX]  [MEM] [WB]
Inst 2:        [IF]  [ID]  [EX]  [MEM] [WB]
Inst 3:              [IF]  [ID]  [EX]  [MEM] [WB]

IF  = Instruction Fetch
ID  = Instruction Decode
EX  = Execute
MEM = Memory Access
WB  = Write Back
```

- 고정 길이 명령어 → 매 사이클 새 명령어 투입 가능
- 5단계 파이프라인이 가장 기본적인 형태

### CISC 파이프라인 (문제점)

```
Clock:    1     2     3     4     5     6     7     8
Inst 1:  [IF]  [IF]  [ID]  [ID]  [EX]  [MEM] [WB]
Inst 2:                    [IF]  [ID]  [EX]  [MEM] [WB]

--> variable length instructions cause pipeline stalls
--> decode stage takes multiple cycles
```

- 가변 길이 명령어 → Fetch/Decode 단계에서 지연 발생
- 현대 x86은 내부적으로 RISC 마이크로옵(micro-op)으로 변환하여 해결

### 파이프라인 해저드

| 해저드 유형   | 설명                                 | CISC 영향 | RISC 영향 |
|---------------|--------------------------------------|-----------|-----------|
| 구조적 해저드 | 하드웨어 자원 충돌                   | 🔴        | 🟡        |
| 데이터 해저드 | 이전 명령어 결과에 의존              | 🟡        | 🟡        |
| 제어 해저드   | 분기 명령어로 인한 파이프라인 플러시 | 🟡        | 🟡        |

[⬆ 목차로 돌아가기](#목차)

---

## 5. 대표 프로세서

### CISC 계열

| 프로세서       | 제조사    | 용도                     |
|----------------|-----------|--------------------------|
| x86 (i386~)    | Intel     | 데스크톱, 서버           |
| x86-64 (AMD64) | AMD/Intel | 데스크톱, 서버, 클라우드 |
| z/Architecture | IBM       | 메인프레임               |

### RISC 계열

| 프로세서       | 제조사     | 용도                                             |
|----------------|------------|--------------------------------------------------|
| ARM Cortex-A   | ARM        | 모바일, 임베디드                                 |
| ARM Neoverse   | ARM        | 서버, 클라우드                                   |
| Apple M 시리즈 | Apple      | 데스크톱, 노트북                                 |
| AWS Graviton   | AWS (ARM)  | 클라우드 서버                                    |
| RISC-V         | 오픈소스   | IoT, 임베디드, 연구                              |
| MIPS           | MIPS Tech  | 네트워크 장비, 임베디드 (MIPS사는 RISC-V로 전환) |
| SPARC          | Oracle/Sun | 레거시 서버 (단종 추세)                          |
| POWER          | IBM        | 서버, HPC                                        |

[⬆ 목차로 돌아가기](#목차)

---

## 6. 현대 CPU의 융합

### CISC 내부의 RISC화

현대 x86 CPU는 외부적으로 CISC 명령어를 받지만, 내부적으로 RISC 마이크로옵(micro-op)으로 변환하여 실행합니다.

```
x86 instruction (CISC)
        |
        v
  ┌───────────────┐
  │  Decoder      │  ──> CISC to micro-op translation
  └───────────────┘
        |
        v
  ┌───────────────┐
  │  micro-ops    │  ──> RISC-like execution
  │  (internal)   │
  └───────────────┘
        |
        v
  ┌───────────────┐
  │  Out-of-Order │  ──> superscalar pipeline
  │  Execution    │
  └───────────────┘
```

### RISC의 복잡화

ARM도 버전이 올라가면서 명령어가 추가되고, 마이크로아키텍처가 복잡해지고 있습니다.

| 세대          | 특징                                  |
|---------------|---------------------------------------|
| ARMv7 (32bit) | 단순 RISC, Thumb 명령어 (16bit 압축)  |
| ARMv8 (64bit) | AArch64 추가, SIMD/암호화 명령어 확장 |
| ARMv9         | SVE2 (벡터 연산), CCA (보안), AI 가속 |

### 결론

현대 CPU에서 CISC/RISC의 경계는 흐려졌습니다. 핵심 차이는 ISA(명령어 집합) 수준의 설계 철학이며, 실제 실행 엔진은 양쪽 모두 유사한 기법을 사용합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 7. 서버/클라우드 환경에서의 선택

### AWS 인스턴스 비교

| 항목          | x86 (Intel/AMD)          | ARM (Graviton)                                             |
|---------------|--------------------------|------------------------------------------------------------|
| 인스턴스 타입 | m5, m6i, m6a, c5, r5 등  | m6g, m7g, c6g, r6g 등                                      |
| 가격          | 기준                     | Intel 동급 대비 약 20% 저렴(AMD 대비 차이는 세대마다 다름) |
| 성능/와트     | 기준                     | 더 높음 (전력 효율 우수)                                   |
| 호환성        | 대부분의 소프트웨어 지원 | ARM 빌드 필요 (대부분 지원)                                |
| 적합 워크로드 | 레거시, Windows, 특수 SW | 웹서버, 컨테이너, 오픈소스                                 |

### 선택 기준

| 조건                        | 권장           |
|-----------------------------|----------------|
| 기존 x86 바이너리 호환 필요 | x86            |
| Windows Server 필수         | x86            |
| 비용 최적화 우선            | ARM (Graviton) |
| 컨테이너/마이크로서비스     | ARM (Graviton) |
| 높은 단일 스레드 성능 필요  | x86 (고클럭)   |
| 전력 효율 / 지속 가능성     | ARM            |

[⬆ 목차로 돌아가기](#목차)

---

## 8. 실무 Tip

### Tip 1 — ARM 호환성 확인

ARM 서버로 전환 시 소프트웨어 호환성을 먼저 확인합니다.

```bash
# Docker 이미지 멀티 아키텍처 확인
docker manifest inspect nginx:latest | grep architecture
```

### Tip 2 — 크로스 컴파일 활용

x86 환경에서 ARM 바이너리를 빌드할 수 있습니다.

```bash
# Go 크로스 컴파일
GOOS=linux GOARCH=arm64 go build -o app-arm64

# Docker 멀티 플랫폼 빌드 (classic 이미지 저장소면 docker-container 빌더 필요,
# 결과를 레지스트리에 올리려면 레지스트리 경로 태그와 --push 추가)
# x86 Docker Engine에서 arm64용 RUN 단계를 빌드하려면 QEMU(binfmt) 등록 또는 arm64 빌더 필요
docker buildx build --platform linux/amd64,linux/arm64 -t myapp:latest .
```

### Tip 3 — CPU 아키텍처 확인 명령어

| OS      | 명령어                          | 출력 예시              |
|---------|---------------------------------|------------------------|
| Linux   | `uname -m`                      | `x86_64` / `aarch64`   |
| Linux   | `lscpu`                         | Architecture 상세 정보 |
| Windows | `echo %PROCESSOR_ARCHITECTURE%` | `AMD64` / `ARM64`      |
| macOS   | `uname -m`                      | `arm64` (M 시리즈)     |

### Tip 4 — RISC-V 동향 주시

RISC-V는 오픈소스 ISA로, 라이선스 비용이 없어 IoT/임베디드에서 채택이 증가하고 있습니다. 서버 시장 진입은 아직 초기 단계이나 장기적으로 주목할 아키텍처입니다.

### Tip 5 — 성능 비교 시 주의사항

- 단순 클럭 속도 비교는 무의미 (IPC가 다름)
- 동일 워크로드 벤치마크로 비교해야 함
- 가격 대비 성능(price-performance)이 실무에서 가장 중요한 지표

[⬆ 목차로 돌아가기](#목차)

---

## 9. 비유로 이해하는 CISC vs RISC

🟢 비전공자/입문자도 직관적으로 이해 가능한 비유.

### 맥가이버 vs 전문가 팀

| 비유      | CISC (맥가이버)                   | RISC (전문가 팀)                |
|-----------|-----------------------------------|---------------------------------|
| 도구      | 만능 스위스 나이프 (하나로 다 함) | 전문 도구 세트 (각각 한 가지만) |
| 작업 방식 | 혼자서 복잡한 작업 수행           | 단순 작업을 빠르게 분업         |
| 속도      | 한 작업은 오래 걸림               | 각 작업은 빠름                  |
| 학습 비용 | 도구 사용법이 복잡                | 도구 사용법이 단순              |

### 식당 비유

```
CISC = Full-service restaurant
  Customer: "I want steak with salad and wine"
  Waiter:   handles everything in one trip
  --> 1 order, but takes long to prepare

RISC = Fast-food assembly line
  Station 1: grill patty
  Station 2: add lettuce
  Station 3: wrap burger
  Station 4: pour drink
  --> 4 steps, but each is fast (pipeline)
```

- CISC: 하나의 명령어가 여러 작업을 한 번에 처리 (풀서비스 레스토랑)
- RISC: 단순한 명령어를 파이프라인으로 빠르게 처리 (패스트푸드 조립 라인)

### 핵심 요약

| 관점        | CISC                    | RISC                  |
|-------------|-------------------------|-----------------------|
| 철학        | "하나로 다 하자"        | "단순하게, 빠르게"    |
| 복잡도      | 명령어가 복잡           | 하드웨어가 단순       |
| 최적화 주체 | 하드웨어 (마이크로코드) | 소프트웨어 (컴파일러) |

[⬆ 목차로 돌아가기](#목차)

---

## 10. 엔디언(Endianness)

🟡 CPU 아키텍처와 밀접하며, 네트워크/파일 처리 시 실무 이슈가 됩니다.

### 개념

멀티바이트 데이터를 메모리에 저장하는 바이트 순서(byte order).

| 방식               | 저장 순서                    | 대표 아키텍처                                        |
|--------------------|------------------------------|------------------------------------------------------|
| Big-Endian (BE)    | 상위 바이트 먼저 (MSB first) | SPARC, IBM z, POWER(AIX) (네트워크 표준과 같은 순서) |
| Little-Endian (LE) | 하위 바이트 먼저 (LSB first) | x86, ARM (기본), RISC-V                              |
| Bi-Endian          | 설정으로 전환 가능           | ARM, MIPS, POWER (Linux는 주로 `ppc64le`)            |

### 메모리 배치 예시

`0x12345678` 을 주소 `0x00` 부터 저장할 때:

```
Address:   0x00   0x01   0x02   0x03

Big-Endian:
           [0x12] [0x34] [0x56] [0x78]   MSB first

Little-Endian:
           [0x78] [0x56] [0x34] [0x12]   LSB first
```

### 실무에서 문제가 되는 경우

| 상황               | 문제                            | 해결                        |
|--------------------|---------------------------------|-----------------------------|
| 네트워크 통신      | 네트워크는 BE, 호스트는 LE      | `htonl()` / `ntohl()` 변환  |
| 바이너리 파일 교환 | 다른 엔디언 시스템 간 파일 공유 | 헤더에 엔디언 명시 (ELF 등) |
| 직렬화/역직렬화    | 바이트 순서 불일치              | 프로토콜에 엔디언 규약 정의 |

### 확인 명령어

```bash
# Linux - 엔디언 확인
lscpu | grep "Byte Order"

# Python - 시스템 엔디언 확인
python3 -c "import sys; print(sys.byteorder)"
```

[⬆ 목차로 돌아가기](#목차)

---

## 11. 캐시 구조 (L1/L2/L3)

🟡 성능 차이의 핵심 요인. CPU와 메모리 사이의 속도 격차를 해소합니다. 지연 시간은 세대/모델에 따라 다르며, 아래 수치는 업계 통상 범위입니다.

### 캐시 계층

```
  ┌───────┐
  │  CPU  │
  │ Core  │
  └───┬───┘
      │  ~1ns
  ┌───┴───┐
  │  L1   │  32~64 KB (per core)
  └───┬───┘
      │  ~3-5ns
  ┌───┴───┐
  │  L2   │  256 KB~2 MB (per core)
  └───┬───┘
      │  ~10-20ns
  ┌───┴───┐
  │  L3   │  MBs (shared LLC)
  └───┬───┘
      │  ~50-100ns
  ┌───┴───┐
  │  RAM  │  GB (main memory)
  └───────┘
```

그림의 연결선 옆 수치는 코어가 그 아래 계층까지 접근할 때의 지연 시간입니다. 예를 들어 L2와 L3 사이의 `~10-20ns`는 L3 접근 지연이며, 아래 표의 지연 시간 열과 같은 값입니다.

### 계층별 비교

| 캐시 | 용량                | 지연 시간 | 공유 범위      | 특징                   |
|------|---------------------|-----------|----------------|------------------------|
| L1-I | 32~64 KB            | ~1 ns     | 코어 전용      | 명령어 캐시            |
| L1-D | 32~64 KB            | ~1 ns     | 코어 전용      | 데이터 캐시            |
| L2   | 256 KB~2 MB         | 3~5 ns    | 코어 전용      | 통합 캐시              |
| L3   | 수 MB 이상 (제품별) | 10~20 ns  | 여러 코어 공유 | LLC (Last Level Cache) |
| RAM  | GB 단위             | 50~100 ns | 전체 시스템    | 메인 메모리            |

L3 용량은 제품마다 크게 다릅니다. 예를 들어 AMD Ryzen 9 9950X의 공식 사양은 L3 64 MB입니다([AMD 제품 페이지](https://www.amd.com/en/products/processors/desktops/ryzen/9000-series/amd-ryzen-9-9950x.html), 확인일 2026-12-21).

표의 지연 시간 범위는 측정 예와도 맞습니다. Intel Core i7-6700(Skylake, 4.0 GHz) 측정값은 L1 데이터 캐시 4~5 cycle(약 1.0~1.25 ns), L2 12 cycle(약 3 ns), L3 42 cycle(약 10.5 ns), RAM 42 cycle + 51 ns(약 62 ns)입니다([7-cpu.com Skylake](https://www.7-cpu.com/cpu/Skylake.html), 확인일 2026-12-21). ns 값은 cycle 수를 4.0 GHz로 나눈 환산값입니다.

### CISC vs RISC 캐시 차이

| 항목      | CISC (x86)                                           | RISC (ARM)                       |
|-----------|------------------------------------------------------|----------------------------------|
| L1 캐시   | 가변 길이 명령어 → 디코드 캐시 추가 (micro-op cache) | 고정 길이 → 단순 I-cache         |
| 캐시 효율 | 코드 밀도 높아 I-cache 적중률 양호                   | 코드 크기 커서 I-cache 미스 가능 |
| 전력      | 디코더 전력 부담, 디코드 캐시 적중 시 절감           | 단순 구조로 전력 효율 우수       |

### 캐시 확인 명령어

```bash
# Linux - 캐시 크기 확인
lscpu | grep -i cache

# Linux - 상세 캐시 정보
cat /sys/devices/system/cpu/cpu0/cache/index*/size
```

[⬆ 목차로 돌아가기](#목차)

---

## 12. 명령어 실행 과정

🟢 Fetch-Decode-Execute 사이클 시각화.

### 기본 사이클

```
  ┌─────────┐    ┌─────────┐    ┌─────────┐
  │  Fetch  │───>│ Decode  │───>│ Execute │
  └─────────┘    └─────────┘    └─────────┘
       │                              │
       │         ┌─────────┐          │
       │         │ Memory  │<─────────┘
       │         │ Access  │
       │         └────┬────┘
       │              │
       │         ┌────┴────┐
       │         │  Write  │
       │         │  Back   │
       │         └────┬────┘
       │              │
       └──────────────┘  (next instruction)
```

### 단계별 설명

| 단계           | 영문          | 동작                                                |
|----------------|---------------|-----------------------------------------------------|
| 1. 인출        | Fetch         | PC(Program Counter)가 가리키는 주소에서 명령어 읽기 |
| 2. 해독        | Decode        | 명령어를 해석하여 연산 종류, 피연산자 결정          |
| 3. 실행        | Execute       | ALU에서 연산 수행                                   |
| 4. 메모리 접근 | Memory Access | 필요 시 메모리 읽기/쓰기                            |
| 5. 쓰기        | Write Back    | 결과를 레지스터에 저장                              |

### CISC vs RISC 실행 비교

```
Example: A = B + C (B, C are in memory)

CISC, VAX-style (1 instruction, multiple cycles):
  Cycle 1:  Fetch  [ADDL3 B, C, A]
  Cycle 2:  Decode (complex, microcode lookup)
  Cycle 3:  Load B from memory
  Cycle 4:  Load C from memory
  Cycle 5:  Execute ADD
  Cycle 6:  Store result to A
  --> 1 instruction, 6 cycles

RISC (4 instructions, pipelined):
  Cycle:    1     2     3     4     5     6     7     8
  LDR R1:  [IF]  [ID]  [EX]  [MA]  [WB]
  LDR R2:        [IF]  [ID]  [EX]  [MA]  [WB]
  ADD R3:              [IF]  [ID]  [EX]  [MA]  [WB]
  STR R3:                    [IF]  [ID]  [EX]  [MA]  [WB]
  --> 4 instructions, completes in 8 cycles
  --> but throughput: 1 instruction per cycle (after pipeline fills)
```

CISC 예는 피연산자 3개를 모두 메모리에서 받을 수 있는 VAX의 `ADDL3` 형식입니다. x86의 `ADD`는 피연산자가 2개이고 그중 메모리 피연산자는 하나만 허용하므로, 같은 계산을 `mov eax, [B]` / `add eax, [C]` / `mov [A], eax`처럼 명령어 3개로 씁니다.

위 그림은 해저드를 생략한 이상적인 경우입니다. 실제 5단계 파이프라인에서는 `ADD`가 바로 앞 `LDR R2`의 결과를 쓰므로, 포워딩이 있어도 load-use 해저드로 1사이클 stall이 생겨 9사이클이 걸립니다.

[⬆ 목차로 돌아가기](#목차)

---

## 13. CISC/RISC 역사 타임라인

🔴 배경 지식. 필수는 아니지만 설계 철학의 흐름을 이해하는 데 도움이 됩니다.

| 연도  | 사건                                                 | 분류 |
|-------|------------------------------------------------------|------|
| 1964  | IBM System/360 — 최초의 범용 ISA, CISC의 원형        | CISC |
| 1971  | Intel 4004 — 최초의 상용 마이크로프로세서            | CISC |
| 1978  | Intel 8086 — x86 아키텍처의 시작                     | CISC |
| 1980  | Patterson & Ditzel, "RISC" 개념 논문 발표            | RISC |
| 1981  | Berkeley RISC-I 칩 설계·제작 (1980년 착수)           | RISC |
| 1981  | Stanford MIPS 프로젝트 시작 (Hennessy, 1981~1984)    | RISC |
| 1985  | ARM1 — Acorn RISC Machine 최초 칩                    | RISC |
| 1985  | Intel 80386 — 32bit x86 (IA-32)                      | CISC |
| 1993  | ARM610 — Apple Newton에 탑재                         | RISC |
| 1995  | Intel Pentium Pro — 내부 RISC 마이크로옵 변환 도입   | 융합 |
| 2003  | AMD64 (x86-64) — 64bit 확장                          | CISC |
| 2010  | RISC-V 프로젝트 시작 (UC Berkeley)                   | RISC |
| 2010  | ARM Cortex-A15 발표 — 서버 시장 진출 시도            | RISC |
| 2018  | AWS Graviton 1 — ARM 기반 클라우드 서버              | RISC |
| 2020  | Apple M1 — ARM 기반 데스크톱 전환                    | RISC |
| 2023  | AWS Graviton 4 발표 (GA 2024) — ARM 서버 경쟁력 입증 | RISC |
| 2024~ | RISC-V 서버 칩 등장 (SiFive 등), 생태계 확장 중      | RISC |

### 흐름 요약

```
1960s         1980s         1995          2020s
  |             |             |             |
  v             v             v             v
CISC 탄생 --> RISC 등장 --> CISC+RISC --> ARM/RISC-V
(IBM 360)   (Berkeley,    융합         서버 시장
             Stanford)   (Pentium Pro)  본격 진입
```

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- Patterson, David A. & Hennessy, John L. "Computer Organization and Design"
- Intel Software Developer's Manual: [Intel SDM](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html) — ★★★☆☆
- Intel 64 and IA-32 Architectures Optimization Reference Manual (Decoded ICache 절, 디코드 단계를 건너뛰어 전력 절감): [Intel Optimization](https://www.intel.com/content/www/us/en/developer/articles/technical/intel64-and-ia32-architectures-optimization.html) — ★★★☆☆ (확인일 2026-11-16)
- ARM Architecture Reference Manual: [ARM Developer Docs](https://developer.arm.com/documentation) — ★★★☆☆
- Arm AAPCS64 (범용 레지스터 31개) / AAPCS32 (코어 레지스터 16개): [aapcs64](https://github.com/ARM-software/abi-aa/blob/main/aapcs64/aapcs64.rst), [aapcs32](https://github.com/ARM-software/abi-aa/blob/main/aapcs32/aapcs32.rst) — ★★★☆☆
- RISC-V 비특권 명세 (RV32I 32개, RV32E 16개): [riscv-isa-manual](https://github.com/riscv/riscv-isa-manual) — ★★★☆☆
- IEEE Milestone: [First RISC Microprocessor, 1980-1982](https://ethw.org/Milestones:First_RISC_%28Reduced_Instruction-Set_Computing%29_Microprocessor_1980-1982) — ★★☆☆☆
- ARM Cortex-A15 발표 보도 (2010-09): [phys.org](https://phys.org/news/2010-09-arm-unveils-cortex-a15-mpcore-processor.html) — ★★☆☆☆

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-04-24

**마지막 업데이트**: 2026-12-22

© 2026 siasia86. Licensed under CC BY 4.0.
