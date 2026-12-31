# Blood 기초 가이드

디스크 사용률을 점검하는 작은 프로그램을 만들며 함수·타입·오류·서비스 교체·테스트를 익힙니다. 설치는 [Blood 설치 가이드](blood_install.md), 원리는 [Blood 개념](blood_concepts.md)을 봅니다.

> 확인일 2027-01-01, 기준 릴리스 v0.0.28. 예제는 공식 안내 문서의 문법을 따라 새로 작성했으며 **컴파일해 확인하지 않았습니다.** 오류가 나면 `blood guide language`와 `blood guide traps`를 확인합니다.

## 목차

| 섹션                                                                                                                       |
|----------------------------------------------------------------------------------------------------------------------------|
| [1. 프로젝트 만들기](#1-프로젝트-만들기) / [2. 함수와 테스트](#2-함수와-테스트) / [3. 열거형과 match](#3-열거형과-match)   |
| [4. 실패 처리](#4-실패-처리) / [5. 화면 출력](#5-화면-출력) / [6. 파일을 바꿔 끼우는 테스트](#6-파일을-바꿔-끼우는-테스트) |
| [7. 만든 입력으로 시험](#7-만든-입력으로-시험) / [8. 마무리 검사](#8-마무리-검사)                                          |

---

## 1. 프로젝트 만들기

```bash
blood new diskcheck && cd diskcheck
```

```bash
blood test
```

이 문서의 코드는 `main.blood` 끝에 차례로 붙이고 `blood test`로 확인합니다. 기본 규칙은 다음과 같습니다.

- 문장 끝에 `;`를 적지 않고 주석은 `//`만 씁니다.
- `let`으로 만든 변수는 바꿀 수 있습니다.
- 정수 타입은 `u64`, `i64`처럼 크기를 밝혀 씁니다.
- 테스트 이름과 함수 이름은 겹치지 않게 합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 2. 함수와 테스트

구조체 하나와 사용률을 계산하는 함수를 만듭니다.

```blood
struct Disk { name: str, used: u64, total: u64 }

fn percent(d: Disk) -> u64 { d.used * 100 / d.total }

test "percent of a disk" {
    let d = Disk { name: "root", used: 85, total: 100 }
    assert percent(d) == 85
}
```

- 마지막 식이 반환값입니다.
- `d: Disk`는 읽기 빌림이라 호출한 쪽의 값이 그대로 남습니다.
- `total`이 0이면 0으로 나누기에서 실행이 멈춥니다(trap). 4절에서 오류로 바꿉니다.

[⬆ 목차로 돌아가기](#목차)

---

## 3. 열거형과 match

```blood
@derive(Copy, Eq, Show) enum Level { Normal, Warn, Critical }

fn level(d: Disk) -> Level {
    match percent(d) {
        p if p >= 90 => .Critical,
        p if p >= 80 => .Warn,
        _ => .Normal,
    }
}

test "level of a disk" {
    let d = Disk { name: "root", used: 85, total: 100 }
    assert level(d) is .Warn
}
```

- 타입이 정해진 자리에서는 `.Warn`처럼 앞의 이름을 줄여 씁니다.
- `match`는 모든 경우를 다뤄야 합니다. 빠뜨리면 컴파일 오류입니다.
- `@derive`는 비교(`Eq`)나 출력(`Show`)에 필요한 코드를 만듭니다.

[⬆ 목차로 돌아가기](#목차)

---

## 4. 실패 처리

함수가 실패할 수 있으면 `fails`에 오류 타입을 적습니다.

```blood
@derive(Copy, Show) struct EmptyDisk {}

fn checked_percent(d: Disk) -> u64 fails { EmptyDisk } {
    if d.total == 0 { fail EmptyDisk {} } else { percent(d) }
}

test "zero total falls back" {
    let d = Disk { name: "empty", used: 0, total: 0 }
    assert (checked_percent(d) ?? 0) == 0
}
```

| 쓰는 법                        | 뜻                        |
|--------------------------------|---------------------------|
| `f()?`                         | 실패를 호출한 쪽으로 넘김 |
| `f() ?? 값`                    | 실패하면 기본값           |
| `f() catch { E { .. } => 값 }` | 오류 타입별로 처리        |

`?`·`??`·`catch` 없이 실패할 수 있는 함수를 부르면 컴파일되지 않습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 5. 화면 출력

화면에 쓰는 것도 서비스입니다. `main.blood`에 이미 있는 `main` 함수를 아래처럼 바꿉니다.

```blood
pub fn main() needs { std.sys.Stdio } fails { std.sys.IoError } {
    let d = Disk { name: "root", used: 85, total: 100 }
    std.sys.Stdio.write_out("${d.name}: ${percent(d)}% ${level(d)}\n")?
}
```

```bash
blood run
```

- `"$name"`은 변수 하나, `"${...}"`는 필드나 식을 넣을 때 씁니다. `"$d.name"`은 `$d` 뒤에 글자 `.name`이 붙은 것으로 읽힙니다.
- 열거형을 출력하면 `Level.Warn`처럼 타입 이름까지 나옵니다.

[⬆ 목차로 돌아가기](#목차)

---

## 6. 파일을 바꿔 끼우는 테스트

파일에서 호스트 목록을 읽는 함수를 만들고, 테스트에서는 메모리 파일 시스템을 연결합니다.

```blood
fn host_count() -> u64 needs { std.sys.Fs } fails { std.sys.IoError, std.Malformed } {
    let text = std.sys.Fs.read_text("hosts.txt")?
    let count: u64 = 0
    for line in text.lines() {
        if !line.trim().is_empty() { count += 1 }
    }
    count
}

test "count hosts without touching the disk" {
    provide { std.sys.MemFs } {
        std.sys.write_text("hosts.txt", "web1\nweb2\n\ndb1\n")?
        assert host_count()? == 3
    }
}
```

- `needs { std.sys.Fs }`는 이 함수가 파일 시스템을 쓴다는 선언입니다.
- `provide { std.sys.MemFs }` 안에서는 실제 디스크에 아무것도 만들지 않습니다.
- 테스트에서는 `fails`를 따로 적지 않아도 `?`를 쓸 수 있습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 7. 만든 입력으로 시험

값을 직접 고르는 대신 여러 입력을 만들어 성질을 확인합니다.

```blood
test "percent never exceeds 100" (seed: u64, mut random: std.Tape) {
    let total = random.pick(1000) + 1
    let used = random.pick(total + 1)
    let d = Disk { name: "any", used, total }
    assert percent(d) <= 100
}
```

- `seed`를 받는 테스트는 기본으로 seed 0~7을 실행합니다.
- 실패하면 입력을 작게 줄이고 다시 실행할 `--replay` 명령을 알려 줍니다.
- 더 넓게 보려면 `blood test --seeds 0:100`을 씁니다.

[⬆ 목차로 돌아가기](#목차)

---

## 8. 마무리 검사

```bash
blood check
```

```bash
blood lint
```

```bash
blood test
```

```bash
blood build diskcheck.main -o ./diskcheck-bin
```

- `check`는 타입·소유권·서비스 선언을 검사합니다.
- `lint`가 고칠 수 있는 항목은 `blood lint --fix --dry-run`으로 먼저 확인합니다.
- `build`의 대상 이름은 `<패키지>.main` 형식입니다.

다음 단계는 [Blood 가이드](blood_guide.md)입니다.

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- 언어 안내: [docs/guide/language.md](https://github.com/anomalyco/blood/blob/v0.0.28/docs/guide/language.md) — ★★★☆☆
- 효과·오류 안내: [docs/guide/effects.md](https://github.com/anomalyco/blood/blob/v0.0.28/docs/guide/effects.md) — ★★★☆☆
- 테스트 안내: [docs/guide/testing.md](https://github.com/anomalyco/blood/blob/v0.0.28/docs/guide/testing.md) — ★★★☆☆
- 자주 걸리는 문제: [docs/guide/traps.md](https://github.com/anomalyco/blood/blob/v0.0.28/docs/guide/traps.md) — ★★☆☆☆
- CI가 컴파일하는 안내 예제: [examples_tests.blood](https://github.com/anomalyco/blood/blob/v0.0.28/docs/guide/examples_tests.blood) — ★★☆☆☆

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
