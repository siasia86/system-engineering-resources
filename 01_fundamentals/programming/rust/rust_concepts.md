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

- 타입 검사와 빌림 검사(borrow check)를 통과하지 못하면 실행 파일이 만들어지지 않습니다.
- 결과물은 대상 플랫폼의 기계어입니다. 실행하는 쪽에 Rust를 설치하지 않아도 됩니다. 다만 Linux 기본 대상(`*-linux-gnu`)의 실행 파일은 glibc에 의존합니다([가이드 5절](rust_guide.md#5-배포)).
- 컴파일이 일을 많이 하는 만큼 빌드 시간은 긴 편입니다. 개발 중에는 `cargo check`로 검사만 해서 시간을 줄입니다.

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
