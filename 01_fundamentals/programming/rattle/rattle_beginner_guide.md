# Rattle 기초 가이드

작은 crate 하나를 만들고 계약을 붙여 빌드로 검사합니다. 빌드는 [Rattle 설치 가이드](rattle_install.md)를 먼저 끝냅니다. 원리는 [Rattle 개념](rattle_concepts.md)을 봅니다. Rust 문법을 알고 있다고 가정합니다.

> 확인일 2027-01-01, 기준 commit `3237c14`. 예제는 공식 안내 문서의 문법을 따라 새로 작성했으며 **빌드해 확인하지 않았습니다.**

## 목차

| 섹션                                                                                                                   |
|------------------------------------------------------------------------------------------------------------------------|
| [1. crate 구조](#1-crate-구조) / [2. 빌드 파일](#2-빌드-파일) / [3. 첫 계약](#3-첫-계약)                               |
| [4. 호출하는 쪽의 의무](#4-호출하는-쪽의-의무) / [5. 열린 goal 읽기](#5-열린-goal-읽기) / [6. 확인 습관](#6-확인-습관) |

---

## 1. crate 구조

| 경로          | 내용                                       |
|---------------|--------------------------------------------|
| `src/`        | 코드와 계약 (`.rt`)                        |
| `specs/`      | 계약이 쓰는 정의 (AnTT)                    |
| `proofs/`     | 증명 (AnTT)                                |
| `BUILD.bazel` | `rattle_library` 또는 `rattle_binary` 규칙 |

crate가 무엇을 약속하는지는 계약, `specs/`, 그것이 가져오는 정의, Bazel 파일만 읽으면 됩니다. 증명은 검사기가 확인합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 2. 빌드 파일

Rattle 저장소 밖에 `capacity` 폴더를 만듭니다. `<rattle 저장소>`는 받은 위치의 절대 경로로 바꿉니다. 저장소의 `rattle/tests/outside`가 같은 방식의 예입니다.

`MODULE.bazel`:

```text
bazel_dep(name = "rattle")
local_path_override(
    module_name = "rattle",
    path = "<rattle 저장소>/rattle",
)
```

`.bazelversion`:

```text
9.3.1
```

`BUILD.bazel`:

```text
load("@rattle//bazel:rules.bzl", "rattle_library")

rattle_library(
    name = "capacity",
    deps = ["@rattle//library/std"],
)
```

`proofs/Lib.antt` (남은 의무를 자동으로 시도할 기본 tactic):

```antt
pub from Rattle.core.specs.Lemmas.Auto use auto as default_tactic
```

[⬆ 목차로 돌아가기](#목차)

---

## 3. 첫 계약

`src/lib.rt`:

```rattle
#![targets("x86_64-linux")]

#[total]
pub fn remaining(capacity: u32, used: u32) -> u32
    requires { used ≤ capacity }
    ensures { result + used ≡ capacity }
{
    capacity - used
}
```

```bash
bazel build //:capacity
```

- `capacity - used`는 음수가 될 수 있으므로 증명 의무가 생기고, `requires`가 그 근거가 됩니다.
- `ensures`는 반환값과 `used`를 더하면 `capacity`라는 뜻입니다.
- 빌드는 검증까지 합니다. 통과하면 증명에 대해 아무것도 출력하지 않습니다(공리를 쓰면 출력).
- 첫 줄의 `targets`를 빼면 `usize`가 32비트일 때도 성립해야 합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 4. 호출하는 쪽의 의무

`requires`는 실행 중에 검사하지 않습니다. 호출하는 코드가 조건이 참임을 증명해야 합니다. `src/lib.rt`에 이어 붙입니다.

```rattle
#[total]
pub fn remaining_or_zero(capacity: u32, used: u32) -> u32 {
    if used <= capacity {
        remaining(capacity, used)
    } else {
        0
    }
}
```

- `if` 안에서는 `used <= capacity`가 알려진 사실이므로 호출 조건을 만족합니다.
- `if`를 빼고 `remaining`을 바로 부르면 열린 goal이 남아 빌드가 실패해야 합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 5. 열린 goal 읽기

증명하지 못한 의무는 **goal**로 출력됩니다. 각 goal에는 그 지점에서 쓸 수 있는 사실이 함께 나옵니다.

| 순서 | 할 일                                                                  |
|------|------------------------------------------------------------------------|
| 1    | 출력된 사실만으로 goal이 참인지 먼저 판단                              |
| 2    | 참이 아니면 코드나 불변식, 호출한 함수의 `ensures`를 고침              |
| 3    | 참인데 자동으로 안 풀리면 보조 정리를 만들거나 해당 goal의 증명을 작성 |
| 4    | 이름은 추측하지 않고 출력에서 복사                                     |

긴 출력은 다음처럼 먼저 걸러 봅니다.

```bash
bazel run //:capacity.dev 2>&1 | grep -E '^error|^    goal'
```

`.dev`는 바뀐 부분만 다시 검사해 빠르지만 판정을 내리지 않습니다. 끝났다고 보려면 `bazel build`가 성공해야 합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 6. 확인 습관

통과시키려고 다음을 하지 않습니다. 의도한 때에만 합니다.

- 계약을 약하게 고치기
- `requires`를 더 강하게 만들기
- `proved = False`, `--unproved`, `axioms` 더하기

계약이 너무 약해도 증명은 통과합니다. 결과의 모든 경우를 계약이 다루는지 읽고, **본문을 일부러 틀리게 고쳐 빌드가 거부하는지** 확인합니다. 예를 들어 `capacity - used`를 `capacity`로 바꾸면 `ensures`가 성립하지 않아야 합니다.

다음 단계는 [Rattle 가이드](rattle_guide.md)입니다.

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- 안내 문서: [rattle/docs/GUIDE.md](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md) — ★★★☆☆
- 외부 module 예: [rattle/tests/outside](https://github.com/anthropics/rattle/tree/main/rattle/tests/outside) — ★★☆☆☆
- 작성 안내: [skills/rattle/SKILL.md](https://github.com/anthropics/rattle/blob/main/skills/rattle/SKILL.md) — ★★☆☆☆
- AnTT primer: [antt/docs/primer.md](https://github.com/anthropics/rattle/blob/main/antt/docs/primer.md) — ★★☆☆☆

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
