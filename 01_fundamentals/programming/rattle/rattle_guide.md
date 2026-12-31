# Rattle 가이드

첫 계약을 써 본 뒤 필요한 내용입니다. 처음이라면 [Rattle 기초 가이드](rattle_beginner_guide.md)를 먼저 봅니다.

> 확인일 2027-01-01, 기준 commit `3237c14`. 공식 안내 문서를 근거로 정리했으며 **명령과 예제는 실행해 확인하지 않았습니다.**

## 목차

| 섹션                                                                                                                                     |
|------------------------------------------------------------------------------------------------------------------------------------------|
| [1. Rust 방언에서 시작](#1-rust-방언에서-시작) / [2. Rust와 다른 타입 규칙](#2-rust와-다른-타입-규칙) / [3. 반복문 증명](#3-반복문-증명) |
| [4. 타입 불변식과 모델](#4-타입-불변식과-모델) / [5. unsafe·FFI·공리](#5-unsafeffi공리) / [6. 빠르게 반복하기](#6-빠르게-반복하기)       |
| [7. AI 모델과 함께 쓰기](#7-ai-모델과-함께-쓰기) / [8. 아직 없는 것](#8-아직-없는-것)                                                    |

---

## 1. Rust 방언에서 시작

`.rs` 파일이나 `#![dialect(Rust)]`를 쓰면 계약 없이 일반 Rust 코드의 메모리 안전부터 증명할 수 있습니다.

| 항목          | Rust 방언                       | 기본 Rattle                 |
|---------------|---------------------------------|-----------------------------|
| 오버플로·범위 | panic                           | 증명 의무                   |
| `f64`의 NaN   | 허용                            | 연산 결과가 NaN 아님을 증명 |
| 값의 버림     | 선언한 타입을 모두 버릴 수 있음 | `Drop`이 아니면 소비해야 함 |
| 기본 효과     | 대개 `#[unconfined]`            | 지정에 따름                 |

안전성만 증명합니다. panic하거나 끝나지 않거나 답이 틀릴 수는 있습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 2. Rust와 다른 타입 규칙

| 규칙                 | 내용                                                                                  |
|----------------------|---------------------------------------------------------------------------------------|
| 타입은 기본이 linear | 정확히 한 번 소비해야 함. 버리려면 `Drop` 또는 `Copy`                                 |
| 제네릭 인수도 linear | `T`를 버리는 코드는 `T: Drop` 경계 필요                                               |
| panic은 종료         | unwinding이 없어 소멸자가 실행되지 않고 `SIGILL`로 종료                               |
| 스택 오버플로        | 조용히 `SIGTRAP`으로 종료. 계약이 막지 않음                                           |
| 크기 없는 타입 없음  | `str`, `[T]`, `dyn Trait`는 타입이 아님. `&[T]`, `Box<dyn Trait>`는 라이브러리 구조체 |
| 잠금                 | `lock()`·`join()`에 `unwrap()` 불필요. 교착 방지를 증명하려면 잠금에 level 지정       |

[⬆ 목차로 돌아가기](#목차)

---

## 3. 반복문 증명

반복문에는 매 반복에서 성립하는 **불변식(invariant)** 을, 끝남을 증명하려면 줄어드는 **measure**를 `proofs/Invariants.antt`에 적습니다. 이름은 `for` 변수나 조건의 첫 변수를 따릅니다.

| 확인                                 | 이유                                              |
|--------------------------------------|---------------------------------------------------|
| 반복문은 불변식에 적은 것만 기억     | 범위(`low ≤ high`), 길이, 구조체 불변식도 적음    |
| `for x in` 형태가 가장 증명하기 쉬움 | 남은 원소 목록이 `x-iterator`로 제공              |
| `total` 코드의 `while`·`loop`        | measure 필요                                      |
| tactic은 귀납법을 하지 않음          | 명세에 대한 보조 정리를 직접 증명해 tactic에 더함 |

여러 goal이 같은 사실을 필요로 하면 본문에서 `prove! { 명제 };`로 한 번 적습니다. 실행되지 않고 계약의 일부도 아닙니다.

[⬆ 목차로 돌아가기](#목차)

---

## 4. 타입 불변식과 모델

타입에도 계약을 붙일 수 있습니다.

| 개념            | 뜻                                                          |
|-----------------|-------------------------------------------------------------|
| `ghost` 필드    | 증명에만 있는 필드. 값을 만들거나 바꾸면 조건을 증명해야 함 |
| 모델(`Model`)   | 계약에서 그 타입을 대신하는 수학적 값                       |
| `x.now`         | `&` 참조가 가리키는 값                                      |
| `x.old`·`x.new` | `&mut`의 호출 전 값과 빌림이 끝난 때의 값                   |

계약 안에서는 `u8`~`u64`가 자연수이고 `-`는 0에서 멈춥니다. `Vec`은 목록, `String`은 바이트 목록입니다.

[⬆ 목차로 돌아가기](#목차)

---

## 5. unsafe·FFI·공리

| 항목       | 내용                                                                                        |
|------------|---------------------------------------------------------------------------------------------|
| `unsafe`   | 빌림 검사만으로 부족한 곳의 표시. 논리에서 안전을 증명해야 함                               |
| raw 포인터 | separation logic으로 직접 증명. 작업량이 훨씬 큼                                            |
| 외부 함수  | 선언한 계약이 **공리**가 됨. 거짓 공리 하나로 메모리 안전까지 무효. 검증은 MIR까지만        |
| 공리       | 기본은 사용 불가. 배중률·선택 공리는 Bazel 파일에 명시하면 허용, 의존하는 crate도 명시 필요 |

검증이 끝나면 쓴 공리가 출력되고 `이름.verdict.axioms`에 기록됩니다. 결과를 검토할 때 이 파일을 먼저 봅니다.

[⬆ 목차로 돌아가기](#목차)

---

## 6. 빠르게 반복하기

| 방법                         | 특징                                           |
|------------------------------|------------------------------------------------|
| `bazel run //P:이름.dev`     | 바뀐 것만 다시 검사. `-- --only 접두어`로 좁힘 |
| `bazel build`                | 전체 판정. 완료 기준                           |
| `proved = False` (규칙 속성) | 증명 생략. 검증된 crate는 의존할 수 없음       |
| `rattle build --unproved`    | 증명 없이 빌드. `--incremental`·`--watch` 지원 |

증명을 생략한 빌드는 **안전한 코드에도 보장이 없습니다.** 배포 판단에 쓰지 않습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 7. AI 모델과 함께 쓰기

저장소의 `skills/rattle`, `skills/antt`는 Agent Skills 형식이라 도구의 skill 폴더에 복사해 씁니다. 받기 전에 내용을 읽습니다.

| 맡길 일          | 사람이 확인할 것                                    |
|------------------|-----------------------------------------------------|
| 코드와 증명 작성 | 계약과 `specs/`가 원하는 동작을 말하는지            |
| 열린 goal 해결   | 계약 약화, `requires` 강화, 증명 생략이 없는지 diff |
| 결과 보고        | `bazel build` 종료 코드와 공리 목록                 |

skill 문서도 통과를 위해 계약을 약하게 하거나 증명을 끄지 말라고 지시합니다. 그래도 **검토 대상은 AI의 설명이 아니라 계약과 판정 결과**입니다.

[⬆ 목차로 돌아가기](#목차)

---

## 8. 아직 없는 것

| 분류            | 내용                                                                           |
|-----------------|--------------------------------------------------------------------------------|
| 언어 기능       | `static mut`, `union`, `asm!`, 절차적 매크로, build script, 패키지 관리자 없음 |
| 표준 라이브러리 | 드문 메서드와 프로세스 시작이 없음. 기능 계약이 없는 부분이 많음               |
| 증명 생성       | 일부 안전한 코드의 증명을 만들지 못함. 큰 함수는 한도를 넘을 수 있음           |
| 디버그 정보     | 함수 이름만 있고 줄 정보와 unwind 표 없음                                      |
| 대상            | x86-64 Linux 외 없음                                                           |

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- 안내 문서: [rattle/docs/GUIDE.md](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md) — ★★★☆☆
- 참조 문서: [rattle/docs/REFERENCE.md](https://github.com/anthropics/rattle/blob/main/rattle/docs/REFERENCE.md) — ★★★☆☆
- 직접 증명: [rattle/docs/BY_HAND.md](https://github.com/anthropics/rattle/blob/main/rattle/docs/BY_HAND.md) — ★★☆☆☆
- Rust 방언: [rattle/tests/dialect/README.md](https://github.com/anthropics/rattle/blob/main/rattle/tests/dialect/README.md) — ★★☆☆☆
- AI용 skill: [skills](https://github.com/anthropics/rattle/tree/main/skills) — ★★☆☆☆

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
