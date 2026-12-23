# Rust 개념
<!-- reference: _reference/rust_official_notes.md -->

Rust가 무엇이고 어떤 문제를 푸는지, 어떤 도구로 이루어지며 언제 고르면 좋은지를 처음 접하는 사람 기준으로 정리합니다. 특정 직군이나 분야를 전제하지 않습니다. 설치는 [Rust 설치 가이드](rust_install.md), 따라 하기는 [Rust 기초 가이드](rust_beginner_guide.md), 문법과 내부 동작의 깊은 설명은 [Rust 핵심 개념](rust_key_concepts.md)을 봅니다.

## 목차

| 단계 | 섹션                                                                                                       |
|------|------------------------------------------------------------------------------------------------------------|
| 소개 | [1. Rust란](#1-rust란) / [2. 어디에 쓰나](#2-어디에-쓰나) / [3. 실행되기까지](#3-실행되기까지)             |
| 핵심 | [4. 안전성의 원리](#4-안전성의-원리) / [5. 보증하지 않는 것](#5-보증하지-않는-것)                          |
| 환경 | [6. 도구 구성](#6-도구-구성) / [7. 버전과 에디션](#7-버전과-에디션)                                        |
| 판단 | [8. 언제 고르나](#8-언제-고르나) / [9. 용어 정리](#9-용어-정리) / [10. 다음에 읽을 것](#10-다음에-읽을-것) |

---

## 1. Rust란

Rust는 컴파일 언어이자 정적 타입 언어입니다. 가비지 컬렉터(GC) 없이 메모리를 안전하게 관리하는 것이 가장 큰 특징이며, 공식 사이트는 성능·신뢰성·생산성을 내세웁니다.

| 목표   | 뜻                                                                         |
|--------|----------------------------------------------------------------------------|
| 성능   | 기계어로 컴파일하고 GC에 의한 멈춤이 없음                                  |
| 신뢰성 | 메모리 오류와 데이터 경쟁의 상당 부분을 컴파일 단계에서 거부               |
| 생산성 | 빌드·의존성·시험·문서를 `cargo` 하나로 다루고 컴파일 오류가 고칠 곳을 안내 |

메모리를 다루는 방식은 크게 셋으로 나뉩니다.

| 방식        | 예                           | 해제 시점을 정하는 주체 | 대가                                  |
|-------------|------------------------------|-------------------------|---------------------------------------|
| 직접 관리   | C, C++                       | 프로그래머              | 해제 누락·이중 해제·해제 뒤 사용 위험 |
| GC          | Java, Go, Python, JavaScript | 실행 중의 수집기        | 실행 중 비용과 지연                   |
| 소유권 규칙 | Rust                         | 컴파일러(규칙을 검사)   | 규칙을 배우는 시간                    |

[⬆ 목차로 돌아가기](#목차)

---

## 2. 어디에 쓰나

| 분야              | 예                                           |
|-------------------|----------------------------------------------|
| 명령행 도구       | 파일·로그 처리 도구, 개발 도구               |
| 서버·네트워크     | 웹 API, 프록시, 메시지 처리                  |
| 시스템 소프트웨어 | 운영체제 구성 요소, 드라이버, 런타임         |
| 임베디드          | 마이크로컨트롤러 펌웨어(`no_std`)            |
| WebAssembly       | 브라우저나 sandbox에서 도는 모듈             |
| 다른 언어의 확장  | Python·Node.js 등에서 호출하는 네이티브 모듈 |
| 게임·그래픽       | 엔진 구성 요소, 도구                         |

Linux 커널 문서에도 Rust 항목이 따로 있어, 커널의 일부를 Rust로 작성하는 경로가 있습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 3. 실행되기까지

```text
+------------+      +-------------------------------+      +----------+
|  main.rs   | ---> |             rustc             | ---> |  binary  |
|  (source)  |      |  parse -> type check          |      |  (native |
+------------+      |        -> borrow check        |      |   code)  |
                    |        -> LLVM code gen       |      +----------+
                    |        -> link                |
                    +-------------------------------+
```

| 단계             | 하는 일                                 | 여기서 걸리는 오류 예          |
|------------------|-----------------------------------------|--------------------------------|
| 1. parse         | 글자를 읽어 문법 구조(트리)로 바꿈      | 세미콜론이나 괄호 누락         |
| 2. type check    | 값의 타입이 맞는지 확인                 | 숫자 자리에 문자열을 넣음      |
| 3. borrow check  | 소유권과 빌림 규칙을 지켰는지 확인      | 소유권을 넘긴 변수를 다시 사용 |
| 4. LLVM code gen | CPU가 이해하는 기계어로 번역하고 최적화 | 거의 없음                      |
| 5. link          | 번역된 조각과 라이브러리를 하나로 묶음  | 필요한 라이브러리를 찾지 못함  |

그림과 표는 흐름을 이해하기 위한 요약입니다. 실제 컴파일러는 매크로 확장과 이름 해석을 하고, `HIR`·`MIR`이라는 중간 표현을 거치며 위 검사를 진행합니다. 앞 단계의 오류가 있으면 뒤 단계의 오류는 아직 보이지 않을 수 있으므로, 하나를 고치면 새 오류가 나오는 일이 자연스럽습니다.

### main.rs: 소스 파일

사람이 작성한 텍스트 파일입니다. 컴퓨터의 CPU는 이 글자를 바로 실행하지 못합니다. 보통은 `cargo build`가 컴파일러 `rustc`를 불러 주며, 파일 하나라면 `rustc main.rs`로 직접 부를 수도 있습니다.

### 1. parse: 문법 읽기

글자를 `let`, `a`, `=`, `1` 같은 낱말(token)로 자른 뒤, 낱말의 관계를 나타내는 트리(AST, 추상 구문 트리)를 만듭니다. 이 단계는 뜻을 따지지 않고 문장의 모양이 문법에 맞는지만 봅니다.

```rust
fn main() {
    let a = 1
    let b = 2;
}
```

```text
error: expected `;`, found keyword `let`
 --> main.rs:2:14
  |
2 |     let a = 1
  |              ^ help: add `;` here
3 |     let b = 2;
  |     --- unexpected token
```

### 2. type check: 타입 확인

각 값의 타입을 정하고, 정해진 타입끼리 맞는지 확인합니다. `let total = 5;`처럼 타입을 적지 않아도 컴파일러가 쓰임새를 보고 추론합니다. 어떤 타입이 어떤 동작(trait)을 제공하는지도 여기서 확인합니다.

```rust
fn main() {
    let count: i32 = "3";
}
```

```text
error[E0308]: mismatched types
 --> main.rs:2:22
  |
2 |     let count: i32 = "3";
  |                ---   ^^^ expected `i32`, found `&str`
  |                |
  |                expected due to this
```

Rust는 문자열을 숫자로 알아서 바꾸지 않습니다. 바꾸려면 `"3".parse::<i32>()`처럼 코드로 적고, 실패할 수 있으므로 결과를 처리합니다.

### 3. borrow check: 소유권과 빌림 확인

코드를 실행 순서가 드러나는 중간 표현(`MIR`)으로 바꾼 뒤, 값이 어디로 옮겨졌고 어디에서 빌려 쓰는지를 따라갑니다. 이미 넘겨준 값을 다시 쓰거나, 읽는 중인 값을 고치면 거부합니다. 컴파일할 때만 하는 검사라 실행 속도에는 비용이 없습니다.

```rust
fn main() {
    let a = String::from("hi");
    let b = a;               // 소유권이 b로 옮겨짐
    println!("{a} {b}");     // a는 더 쓸 수 없음
}
```

```text
error[E0382]: borrow of moved value: `a`
 --> main.rs:4:16
  |
2 |     let a = String::from("hi");
  |         - move occurs because `a` has type `String`, which does not implement the `Copy` trait
3 |     let b = a;
  |             - value moved here
4 |     println!("{a} {b}");
  |                ^ value borrowed here after move
```

원리는 [4절](#4-안전성의-원리)과 [소유권과 빌림](rust_ownership_borrowing.md)에서 설명합니다.

### 4. LLVM code gen: 기계어 만들기

여기까지 통과한 코드를 `LLVM IR`이라는 낮은 수준의 표현으로 바꾸고, LLVM이 최적화해 대상 CPU의 기계어(object 파일)를 만듭니다. LLVM은 C·C++ 컴파일러인 Clang도 쓰는 컴파일 도구 모음입니다.

- 제네릭 코드는 실제로 쓰인 타입마다 따로 만들어집니다(단형화, monomorphization). 실행은 빠르지만 빌드 시간과 파일 크기가 늘 수 있습니다.
- `cargo build`는 최적화를 거의 하지 않아 빨리 끝나고, `cargo build --release`는 오래 걸리는 대신 실행이 빠른 코드를 만듭니다.
- 코드의 잘못은 대부분 앞 단계에서 걸립니다. 여기서 `internal compiler error`가 나오면 컴파일러 결함일 가능성이 큽니다.

### 5. link: 하나로 묶기

object 파일과 표준 라이브러리, 외부 라이브러리를 묶어 실행 파일 하나를 만듭니다. 이 작업은 링커가 하며, Linux에서는 `rustc`가 `cc`를 불러 링커를 실행합니다. 그래서 C 컴파일러가 없는 시스템에서는 ``error: linker `cc` not found``가 납니다([설치 가이드 12절](rust_install.md#12-문제-해결)).

이름만 선언하고 실제 코드는 어디에도 없는 함수를 부르면, 앞의 검사는 모두 통과하고 여기서 실패합니다.

```rust
unsafe extern "C" {
    fn not_there() -> i32;
}

fn main() {
    println!("{}", unsafe { not_there() });
}
```

```text
error: linking with `cc` failed: exit status: 1
  |
  = note: rust-lld: error: undefined symbol: not_there
```

### binary: 실행 파일

결과물은 대상 플랫폼의 기계어입니다. 실행하는 쪽에 Rust를 설치하지 않아도 됩니다. 다만 Linux 기본 대상(`*-linux-gnu`)의 실행 파일은 glibc에 의존하며([가이드 5절](rust_guide.md#5-배포)), 다른 OS나 CPU에서는 그대로 실행되지 않습니다.

### 직접 확인하기

`--emit`을 주면 중간 산출물을 파일로 남깁니다.

```bash
rustc --edition 2024 -O --emit=mir,llvm-ir,obj,link main.rs
```

| 파일       | 내용                       |
|------------|----------------------------|
| `main.mir` | 빌림 검사에 쓰는 중간 표현 |
| `main.ll`  | LLVM IR                    |
| `main.o`   | 링크하기 전의 기계어       |
| `main`     | 실행 파일                  |

컴파일이 여러 일을 하므로 빌드 시간은 긴 편입니다. 개발 중에는 `cargo check`를 쓰면 1~3단계의 검사만 하고 4·5단계를 건너뛰어 빠릅니다. 대신 위의 링크 오류처럼 뒤 단계에서만 나오는 오류는 `cargo build`를 해야 보입니다.

[⬆ 목차로 돌아가기](#목차)

---

## 4. 안전성의 원리

### 소유권과 빌림

모든 값에는 소유자가 하나 있고, 소유자가 범위를 벗어나면 값이 해제됩니다. 소유권을 넘기지 않고 잠깐 쓰려면 참조를 빌립니다. 빌림은 "읽기 전용 여러 개" 또는 "쓰기 가능 하나" 중 하나만 허용합니다.

```rust
fn length(text: &str) -> usize {
    text.chars().count() // 빌려서 읽기만 한다
}

fn main() {
    let mut name = String::from("Rust"); // name이 소유자
    println!("{}", length(&name));       // 빌려줌: 소유권은 그대로
    name.push_str(" 입문");              // 빌림이 끝난 뒤 수정
    println!("{name}");
}
```

### null 대신 Option, 예외 대신 Result

값이 없을 수 있으면 타입이 `Option<T>`이고, 실패할 수 있으면 `Result<T, E>`입니다. 처리하지 않고 안의 값을 꺼낼 수 없으므로 "없는 경우"와 "실패한 경우"를 빠뜨리기 어렵습니다.

```rust
fn divide(a: i32, b: i32) -> Result<i32, String> {
    a.checked_div(b).ok_or_else(|| format!("{a}를 {b}로 나눌 수 없습니다"))
}

fn main() {
    match divide(10, 0) {
        Ok(value) => println!("{value}"),
        Err(message) => println!("{message}"),
    }
}
```

### 스레드 사이의 안전

스레드로 넘기거나 함께 쓸 수 있는 타입인지를 `Send`·`Sync` 트레이트로 표시하고 컴파일러가 검사합니다. `Mutex` 같은 잠금이나 원자(atomic) 타입 없이 여러 스레드가 같은 값을 고치는 코드는 컴파일되지 않습니다. 자세한 내용은 [동시성](rust_concurrency.md)을 봅니다.

[⬆ 목차로 돌아가기](#목차)

---

## 5. 보증하지 않는 것

컴파일이 된다고 프로그램이 옳은 것은 아닙니다.

| 항목                | 설명                                                                 |
|---------------------|----------------------------------------------------------------------|
| 논리 오류           | 계산식이나 업무 규칙의 실수는 시험으로 잡아야 함                     |
| 교착 상태(deadlock) | 잠금 순서가 어긋나면 안전한 코드에서도 멈출 수 있음                  |
| 메모리 누수         | 참조 계수의 순환 등으로 생길 수 있으며 안전성 위반으로 보지 않음     |
| panic               | 범위 밖 접근, `unwrap` 실패는 실행 중에 프로그램(스레드)을 중단시킴  |
| 정수 overflow       | 기본 설정에서 debug 빌드는 panic, release 빌드는 값이 한 바퀴 돌아감 |
| `unsafe` 블록       | 컴파일러가 확인할 수 없는 조건을 작성자가 책임짐                     |
| 의존성의 취약점     | 외부 크레이트의 결함은 언어가 막아 주지 않음                         |

[⬆ 목차로 돌아가기](#목차)

---

## 6. 도구 구성

| 도구          | 하는 일                                          |
|---------------|--------------------------------------------------|
| rustup        | Rust toolchain 설치·갱신·전환                    |
| rustc         | 컴파일러                                         |
| cargo         | 프로젝트 생성, 빌드, 의존성, 시험, 문서, 배포    |
| rustfmt       | 코드 모양 맞추기(`cargo fmt`)                    |
| Clippy        | 실수와 개선점을 알려 주는 linter(`cargo clippy`) |
| rustdoc       | 주석에서 API 문서 생성(`cargo doc`)              |
| rust-analyzer | 편집기의 자동 완성·타입 표시(LSP 서버)           |
| crates.io     | 공개 패키지(크레이트) 저장소                     |

`cargo`로 만든 프로젝트는 `Cargo.toml`에 이름·버전·의존성을 적고, 실제로 선택된 의존성 버전은 `Cargo.lock`에 기록합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 7. 버전과 에디션

### 릴리스 채널

| 채널    | 특징                                         |
|---------|----------------------------------------------|
| stable  | 6주마다 새 판. 일반적으로 쓰는 채널          |
| beta    | 다음 stable 후보                             |
| nightly | 매일 빌드. 불안정 기능을 켜서 시험할 수 있음 |

2026-12-23 확인한 최신 stable은 1.100.1입니다.

### 에디션

에디션(2015·2018·2021·2024)은 이전 코드를 깨뜨리는 문법 변화를 골라서 적용하는 장치입니다.

- 크레이트마다 `Cargo.toml`의 `edition`으로 고릅니다. `cargo new`는 최신 stable 에디션을 씁니다.
- 에디션이 다른 크레이트끼리도 함께 빌드됩니다.
- 새 컴파일러는 이전 에디션 코드도 계속 빌드하므로, 에디션을 올리는 시점은 프로젝트가 정합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 8. 언제 고르나

| 잘 맞는 경우                                   | 다른 선택을 검토할 경우                       |
|------------------------------------------------|-----------------------------------------------|
| 실행 속도·메모리 사용량·시작 시간이 중요       | 몇 줄짜리 일회성 자동화(shell, Python)        |
| 오래 도는 프로그램에서 메모리 오류를 줄여야 함 | 빠른 시제품과 잦은 구조 변경이 우선           |
| 실행 파일 하나로 배포하고 싶음                 | 팀에 익숙한 언어로 충분히 해결되는 업무       |
| C·C++ 수준의 제어가 필요                       | 필요한 라이브러리가 다른 언어 생태계에만 성숙 |
| 다른 언어의 느린 부분만 교체                   | 학습 시간을 낼 수 없음                        |

처음에는 소유권·빌림 때문에 컴파일 오류를 자주 만납니다. 오류 메시지에 원인 위치와 고치는 방법이 함께 나오므로, [기초 가이드 8절](rust_beginner_guide.md#8-컴파일-오류-읽기)처럼 메시지를 읽는 습관이 도움이 됩니다.

[⬆ 목차로 돌아가기](#목차)

---

## 9. 용어 정리

| 용어           | 뜻                                                           |
|----------------|--------------------------------------------------------------|
| crate          | 컴파일의 단위. 실행 파일(binary) 또는 라이브러리             |
| package        | `Cargo.toml` 하나가 다루는 묶음. 크레이트를 하나 이상 가짐   |
| module         | 크레이트 안에서 이름과 공개 범위를 나누는 단위               |
| trait          | 타입이 제공해야 하는 동작의 약속                             |
| generic        | 타입을 매개변수로 받는 코드                                  |
| macro          | 컴파일 때 코드를 만들어 내는 장치. `println!`처럼 `!`가 붙음 |
| borrow checker | 참조의 규칙을 검사하는 컴파일러 부분                         |
| lifetime       | 참조가 유효한 범위                                           |
| toolchain      | 특정 채널·버전의 compiler와 도구 묶음                        |
| target         | 결과물이 실행될 플랫폼(예: `x86_64-unknown-linux-gnu`)       |
| MSRV           | 패키지가 지원하는 가장 낮은 Rust 버전                        |

[⬆ 목차로 돌아가기](#목차)

---

## 10. 다음에 읽을 것

| 순서 | 문서                                       | 얻는 것                          |
|------|--------------------------------------------|----------------------------------|
| 1    | [Rust 설치 가이드](rust_install.md)        | 개발 환경                        |
| 2    | [Rust 기초 가이드](rust_beginner_guide.md) | 작은 프로그램 하나를 끝까지 작성 |
| 3    | [Rust 가이드](rust_guide.md)               | 프로젝트 관리·품질·배포          |
| 4    | [주제별 문서 목록](README.md#문서-목록)    | 소유권, 오류 처리, 동시성 등     |

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- Rust 공식 사이트: [rust-lang.org](https://rust-lang.org/) — ★★★☆☆
- The Rust Programming Language: [doc.rust-lang.org/book](https://doc.rust-lang.org/book/) — ★★★☆☆
- Edition Guide: [doc.rust-lang.org/edition-guide](https://doc.rust-lang.org/edition-guide/editions/) — ★★★☆☆
- 컴파일 단계: [Rust Compiler Development Guide](https://rustc-dev-guide.rust-lang.org/overview.html) — ★★★☆☆
- 릴리스 채널: [Book appendix G](https://doc.rust-lang.org/book/appendix-07-nightly-rust.html) — ★★★☆☆
- Linux 커널의 Rust 문서: [docs.kernel.org/rust](https://docs.kernel.org/rust/index.html) — ★★☆☆☆

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-12-23

**마지막 업데이트**: 2026-12-23

© 2026 siasia86. Licensed under CC BY 4.0.
