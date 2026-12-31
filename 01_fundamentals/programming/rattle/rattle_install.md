# Rattle 설치 가이드

Rattle은 배포 실행 파일이 아니라 **소스에서 빌드**해 씁니다. 개념은 [Rattle 개념](rattle_concepts.md), 빌드 뒤의 따라 하기는 [Rattle 기초 가이드](rattle_beginner_guide.md)를 봅니다.

> 확인일 2027-01-01, 기준 commit `3237c14`. 요구 사양과 명령은 공식 README를 근거로 정리했으며 **직접 빌드해 확인하지는 않았습니다.** 업무용 PC나 운영 서버가 아닌 격리한 시험 장비를 씁니다.

## 목차

| 단계 | 섹션                                                                                                   |
|------|--------------------------------------------------------------------------------------------------------|
| 준비 | [1. 요구 사양](#1-요구-사양) / [2. 사전 확인](#2-사전-확인) / [3. 소스 받기](#3-소스-받기)             |
| 빌드 | [4. 컴파일러 빌드](#4-컴파일러-빌드) / [5. 동작 확인](#5-동작-확인) / [6. AnTT만 빌드](#6-antt만-빌드) |
| 기타 | [7. 제거와 cache](#7-제거와-cache) / [8. 문제 해결](#8-문제-해결)                                      |

---

## 1. 요구 사양

| 항목     | 필요한 것                                                             |
|----------|-----------------------------------------------------------------------|
| OS·CPU   | x86-64 Linux, AVX2 (위협 모델은 x86-64-v3 CPU를 가정)                 |
| 메모리   | 컴파일러 소스 빌드에 32 GiB (12코어 기준), 빌드 뒤 사용에 16 GiB      |
| 디스크   | 약 10 GB. 전체 테스트를 돌리려면 100 GB                               |
| 시간     | 컴파일러 빌드 4~6시간 (12코어, 32 GiB)                                |
| 도구     | gcc, `rustup`, Bazelisk(`bazel` 이름으로), Bash 4.4+, coreutils 8.31+ |
| 네트워크 | 빌드 중 의존성을 내려받음                                             |

[⬆ 목차로 돌아가기](#목차)

---

## 2. 사전 확인

```bash
uname -m
```

```bash
grep -m1 -o avx2 /proc/cpuinfo
```

```bash
free -g && df -h . && nproc
```

```bash
bash --version | head -1 && ls --version | head -1
```

`uname -m`이 `x86_64`이고 `avx2`가 출력돼야 합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 3. 소스 받기

```bash
git clone https://github.com/anthropics/rattle
```

컴파일러 빌드는 저장소의 `antt/`와 `x86-model/`도 함께 씁니다. 폴더 하나만 따로 복사하지 않습니다.

`rustup`은 [rustup.rs](https://rustup.rs), Bazelisk는 [bazel.build 안내](https://bazel.build/install/bazelisk)에 따라 설치합니다. Rust 설치는 [Rust 설치 가이드](../rust/rust_install.md)를 참고합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 4. 컴파일러 빌드

`rattle` 폴더에서 실행합니다.

```bash
cd rattle/rattle && (cd ../antt && rustup target add x86_64-unknown-linux-musl) && ./bootstrap.sh
```

| 단계           | 내용                                                               |
|----------------|--------------------------------------------------------------------|
| 1. AnTT 빌드   | Cargo로 증명 검사기를 빌드                                         |
| 2. 첫 컴파일러 | AnTT가 작은 컴파일러를 실행해 실제 컴파일러를 빌드                 |
| 3. 자체 빌드   | 스스로 네 번 다시 빌드하고 마지막 두 결과가 바이트까지 같은지 확인 |

- 결과는 `build/rattle`입니다.
- 정상 실행도 **한 시간 동안 출력이 없을 수 있고**, 일부 함수를 컴파일하지 않았다는 안내는 문제가 아니라고 설명합니다.
- 컴파일러나 논리를 고친 뒤에는 `./bootstrap.sh build/rattle`로 약 45분 만에 다시 빌드합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 5. 동작 확인

저장소의 `rattle/` 폴더에서 실행합니다.

```bash
echo hello | bazel run //tests/programs/cat
```

```bash
bazel test //tests/runner/stack:stack_test
```

- 첫 명령은 입력을 그대로 출력하는 프로그램을 증명하고 실행합니다.
- 첫 빌드는 논리와 표준 라이브러리를 검사하므로 12코어에서 약 5분 걸립니다.

전체 테스트는 선택입니다. 테스트가 **증명되지 않은 프로그램을 실행**하므로 sandbox에서 돌리라고 권합니다.

| 명령                                               | 시간(12코어) | 내용                          |
|----------------------------------------------------|--------------|-------------------------------|
| `bazel test --define checked=off //...`            | 약 90분      | 테스트와 논리·라이브러리 증명 |
| `bazel test //compiler:proved //compiler:verdicts` | 약 45분      | 컴파일러 자체 증명            |

[⬆ 목차로 돌아가기](#목차)

---

## 6. AnTT만 빌드

증명 언어만 시험한다면 컴파일러보다 훨씬 가볍습니다. Rust nightly(저장소의 `rust-toolchain.toml`에 고정)와 C 컴파일러가 필요하고, 약 15분과 메모리 9 GiB를 씁니다.

```bash
cd rattle/antt && cargo build --release -p antt -p antt-core
```

배우기는 [primer](https://github.com/anthropics/rattle/blob/main/antt/docs/primer.md)부터 시작합니다. 언어 서버는 `antt lsp`입니다.

[⬆ 목차로 돌아가기](#목차)

---

## 7. 제거와 cache

- 패키지로 설치한 것이 아니므로 별도 제거 명령은 확인하지 못했습니다. 받은 저장소 폴더와 Bazel·AnTT cache를 정리합니다.
- 받은 저장소의 빌드 파일은 빌드할 때 실행됩니다. 검사기는 적대적인 빌드 파일과 위조된 cache를 방어하지 않습니다.
- AnTT와 Bazel의 cache를 신뢰할 수 없는 사람·작업과 공유하지 않습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 8. 문제 해결

| 증상                         | 확인할 것                                       |
|------------------------------|-------------------------------------------------|
| 빌드 중 메모리 부족으로 중단 | 32 GiB가 있는지, 다른 작업을 줄였는지           |
| `bazel` 명령 없음            | Bazelisk를 `bazel` 이름으로 설치했는지          |
| musl 대상 오류               | `antt/` 안에서 `rustup target add`를 실행했는지 |
| 빌드가 멈춘 것처럼 보임      | 한 시간가량 조용할 수 있음. CPU 사용량 확인     |
| 고친 뒤에도 결과가 이상함    | 빌드 결과와 `.cache`를 지우고 다시 빌드         |

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- 빌드 안내: [rattle/README.md](https://github.com/anthropics/rattle/blob/main/rattle/README.md) — ★★★☆☆
- bootstrap 단계: [rattle/bootstrap/README.md](https://github.com/anthropics/rattle/blob/main/rattle/bootstrap/README.md) — ★★☆☆☆
- AnTT 빌드: [antt/README.md](https://github.com/anthropics/rattle/blob/main/antt/README.md) — ★★★☆☆
- Bazelisk: [bazel.build/install/bazelisk](https://bazel.build/install/bazelisk) — ★★☆☆☆

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2027-01-01

**마지막 업데이트**: 2027-01-01

© 2026 siasia86. Licensed under CC BY 4.0.
