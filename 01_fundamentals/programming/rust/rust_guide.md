# Rust 가이드
<!-- reference: _reference/rust_official_notes.md -->

첫 프로그램을 만든 다음, 실제 프로젝트를 구성하고 의존성·품질·배포·갱신을 관리하는 방법을 정리합니다. 용도(명령행 도구, 서버, 라이브러리 등)에 상관없이 쓰는 내용입니다. 처음이라면 [Rust 기초 가이드](rust_beginner_guide.md)를 먼저 봅니다.

> 확인일 2026-12-23. `cargo new`·`build`·`test`·`install`·`package`와 빌드 설정은 공식 `rust:1.100-slim` 이미지(rustc 1.100.0)에서 외부 크레이트 없이 확인했습니다. 이 이미지에는 `rustfmt`·`clippy`가 없어 3절의 두 명령은 실행하지 않았고, 외부 크레이트를 받는 명령도 실행하지 않았습니다.

## 목차

| 단계 | 섹션                                                                                                                    |
|------|-------------------------------------------------------------------------------------------------------------------------|
| 구성 | [1. 프로젝트 구조](#1-프로젝트-구조) / [2. 의존성 관리](#2-의존성-관리) / [3. 품질 검사](#3-품질-검사)                  |
| 배포 | [4. 빌드 설정](#4-빌드-설정) / [5. 배포](#5-배포)                                                                       |
| 운영 | [6. 문제를 만났을 때](#6-문제를-만났을-때) / [7. 버전 올리기](#7-버전-올리기) / [8. CI](#8-ci) / [9. 점검표](#9-점검표) |

---

## 1. 프로젝트 구조

```bash
cargo new myapp          # 실행 파일
cargo new mylib --lib    # 라이브러리
```

```text
myapp/
├── Cargo.toml        # package manifest
├── Cargo.lock        # resolved dependency versions
├── src/
│   ├── main.rs       # binary entry point
│   ├── lib.rs        # library (logic to test and reuse)
│   └── bin/          # extra binaries
├── tests/            # integration tests (public API only)
├── examples/         # runnable examples
└── benches/          # benchmarks
```

- 실행 파일이라도 핵심 로직을 `lib.rs`에 두면 시험과 재사용이 쉽습니다. `main.rs`에는 인수 해석, 입출력, 종료 코드만 둡니다.
- 파일 하나가 커지면 모듈로 나눕니다. `mod config;`는 `src/config.rs`(또는 `src/config/mod.rs`)를 읽습니다.
- 여러 package를 함께 관리하면 workspace를 씁니다([크레이트 생태계](rust_crates_ecosystem.md)).

`tests/`의 파일은 라이브러리를 외부 사용자처럼 가져와 시험합니다.

```rust
// tests/cli.rs (기초 가이드의 todo_app 기준)
use todo_app::{Command, parse_command};

#[test]
fn list_is_parsed() {
    let args = vec!["list".to_string()];
    assert_eq!(parse_command(&args), Ok(Command::List));
}
```

[⬆ 목차로 돌아가기](#목차)

---

## 2. 의존성 관리

```bash
cargo add serde --features derive
```

```bash
cargo tree
```

```bash
cargo update
```

| 표기 (`Cargo.toml`) | 허용 범위             |
|---------------------|-----------------------|
| `"1.2"`             | 1.2.0 이상 2.0.0 미만 |
| `"0.8"`             | 0.8.0 이상 0.9.0 미만 |
| `"=1.2.3"`          | 그 판만               |

- `Cargo.lock`은 마지막으로 성공한 빌드의 정확한 판을 기록합니다. `cargo new`는 버전 관리에 포함하는 것을 기본으로 합니다. 라이브러리를 쓰는 쪽에는 라이브러리의 `Cargo.lock`이 적용되지 않습니다.
- `features`로 필요한 기능만 켜면 빌드 시간과 결과물이 줄어듭니다.
- 새 크레이트를 고를 때는 관리 상태, 최근 릴리스, 의존성 수, 라이선스를 확인합니다. 빌드 스크립트(`build.rs`)와 절차적 macro는 빌드할 때 코드를 실행하므로, 모르는 크레이트를 빌드하는 것은 그 코드를 실행하는 것과 같습니다.
- 알려진 취약점은 [RustSec](https://rustsec.org/) 자료를 쓰는 `cargo audit`(별도 설치)로 검사합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 3. 품질 검사

| 명령                                        | 확인하는 것                   |
|---------------------------------------------|-------------------------------|
| `cargo fmt --check`                         | 코드 모양이 표준과 같은지     |
| `cargo clippy --all-targets -- -D warnings` | 흔한 실수. 경고도 실패로 처리 |
| `cargo test`                                | 단위·통합·문서 시험           |
| `cargo doc --open`                          | 공개 API 문서 생성            |

`fmt`와 `clippy`가 없으면 `rustup component add rustfmt clippy`로 설치합니다.

`///` 주석은 API 문서가 되고, 그 안의 코드 블록은 `cargo test`에서 함께 실행됩니다. 예제가 오래되어 깨지는 것을 막아 줍니다.

```rust
/// 두 수를 더합니다.
///
/// ```
/// assert_eq!(myapp::add(2, 3), 5);
/// ```
pub fn add(a: i32, b: i32) -> i32 {
    a + b
}
```

[⬆ 목차로 돌아가기](#목차)

---

## 4. 빌드 설정

`cargo build`는 `dev`, `cargo build --release`는 `release` profile을 씁니다. 주요 기본값입니다.

| 설정              | dev      | release  |
|-------------------|----------|----------|
| `opt-level`       | 0        | 3        |
| `debug`           | true     | false    |
| `overflow-checks` | true     | false    |
| `lto`             | false    | false    |
| `codegen-units`   | 256      | 16       |
| `panic`           | "unwind" | "unwind" |

배포 파일을 줄이려면 `Cargo.toml`에 더합니다.

```toml
[profile.release]
lto = true          # 크레이트 사이 최적화
codegen-units = 1   # 최적화 우선(빌드는 느려짐)
strip = true        # 심볼 제거
panic = "abort"     # panic 시 되감지 않고 종료
```

- [기초 가이드](rust_beginner_guide.md)의 `todo_app`은 이 설정으로 479,312바이트에서 313,896바이트가 됐습니다(Linux x86_64 한 번의 측정). 줄어드는 정도는 프로그램마다 다릅니다.
- `panic = "abort"`는 panic을 잡아서 계속 도는 구조에는 맞지 않습니다.
- overflow를 release에서도 잡으려면 `overflow-checks = true`를 둡니다. 계산에서 의도를 드러내려면 `checked_add`, `saturating_add`, `wrapping_add`를 씁니다.

[⬆ 목차로 돌아가기](#목차)

---

## 5. 배포

### 실행 파일

| 방법                     | 용도                         |
|--------------------------|------------------------------|
| `cargo install --path .` | 내 PC에 설치(`~/.cargo/bin`) |
| `target/release/<이름>`  | 파일을 직접 복사해 배포      |

Linux 기본 대상의 실행 파일은 glibc에 의존합니다. 빌드한 곳보다 오래된 배포판에서는 실행되지 않을 수 있으므로, 지원할 가장 오래된 환경에서 빌드하거나 musl 대상으로 정적 링크합니다.

```bash
rustup target add x86_64-unknown-linux-musl
```

```bash
cargo build --release --target x86_64-unknown-linux-musl
```

### 다른 플랫폼용

`rustup target add`는 그 대상의 표준 라이브러리만 받습니다. 링커와 C 라이브러리는 대상에 맞는 것을 따로 준비해야 합니다. 대상별 지원 수준은 [Platform Support](https://doc.rust-lang.org/rustc/platform-support.html)에 있습니다. 컨테이너를 이용하는 방법은 [CLI 도구 개발](rust_cli_tools.md#7-크로스-컴파일)을 봅니다.

### 라이브러리를 crates.io에 공개

```bash
cargo publish --dry-run
```

- 먼저 `--dry-run`으로 묶이는 파일을 확인합니다. 비밀값이나 내부 파일이 들어가지 않았는지 봅니다(`cargo package --list`).
- `Cargo.toml`에 `description`과 `license`를 채웁니다.
- **공개한 판은 지울 수 없습니다.** `cargo yank`는 새 프로젝트가 그 판을 고르지 않게 할 뿐 코드를 삭제하지 않습니다. 비밀값이 올라갔다면 즉시 폐기하고 새로 발급합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 6. 문제를 만났을 때

| 상황               | 방법                                                      |
|--------------------|-----------------------------------------------------------|
| 컴파일 오류        | `rustc --explain <오류 번호>`                             |
| panic의 호출 경로  | `RUST_BACKTRACE=1 cargo run`                              |
| 값을 잠깐 확인     | `dbg!(value)` (값과 위치를 표준 오류로 출력)              |
| 빌드가 느림        | 개발 중에는 `cargo check`, `cargo build --timings`로 분석 |
| 실행이 느림        | 먼저 `--release`인지 확인한 뒤 profiler로 측정            |
| 빌드 상태가 이상함 | `cargo clean` 뒤 다시 빌드(`target` 폴더 삭제)            |

운영 중인 프로그램은 `unwrap()`으로 끝내기보다 `Result`를 돌려주고, 사용자에게 무엇을 하다가 실패했는지 알려 줍니다([오류 처리](rust_error_handling.md)).

[⬆ 목차로 돌아가기](#목차)

---

## 7. 버전 올리기

### toolchain과 MSRV

```bash
rustup update
```

```toml
[package]
rust-version = "1.85"   # 지원하는 가장 낮은 Rust 버전
```

`edition = "2024"`는 Rust 1.85 이상이 필요합니다. `rust-version`을 적었다면 CI에서 그 버전으로도 빌드해 약속이 지켜지는지 확인합니다.

### 에디션

```bash
cargo fix --edition
```

현재 에디션에서 자동으로 고칠 수 있는 부분을 바꿉니다. 그다음 `Cargo.toml`의 `edition`을 올리고 빌드와 시험을 다시 합니다. 모든 변경을 자동으로 고치지는 못하므로 남은 경고를 확인합니다. 실행 전에 commit해 두면 변경 내용을 비교할 수 있습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 8. CI

어느 CI 도구든 아래 순서를 그대로 씁니다. 판을 고정하려면 저장소에 [`rust-toolchain.toml`](rust_install.md#10-버전-관리)을 둡니다.

```bash
cargo fmt --check
```

```bash
cargo clippy --all-targets --locked -- -D warnings
```

```bash
cargo test --locked
```

```bash
cargo build --release --locked
```

- `--locked`는 `Cargo.lock`을 고쳐야 하는 상황이면 실패합니다. 검토하지 않은 판이 빌드에 들어오는 것을 막습니다.
- `~/.cargo`의 내려받기 캐시와 `target`을 CI 캐시에 두면 빌드 시간이 줄어듭니다.

[⬆ 목차로 돌아가기](#목차)

---

## 9. 점검표

| 점검                                      | 확인 방법                 |
|-------------------------------------------|---------------------------|
| 모양·lint·시험 통과                       | 3절의 명령                |
| `Cargo.lock`을 버전 관리에 포함           | `git ls-files Cargo.lock` |
| 의존성 취약점 확인                        | `cargo audit`             |
| `unsafe`를 쓰는 곳과 이유를 주석으로 남김 | `grep -rn unsafe src`     |
| 배포 대상 환경에서 실행 확인              | 대상과 같은 OS에서 실행   |
| 공개할 파일에 비밀값 없음                 | `cargo package --list`    |

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- Cargo Book: [doc.rust-lang.org/cargo](https://doc.rust-lang.org/cargo/) — ★★★☆☆
- Profiles: [cargo/reference/profiles](https://doc.rust-lang.org/cargo/reference/profiles.html) — ★★★☆☆
- Publishing: [cargo/reference/publishing](https://doc.rust-lang.org/cargo/reference/publishing.html) — ★★★☆☆
- Edition 이전: [edition-guide](https://doc.rust-lang.org/edition-guide/editions/transitioning-an-existing-project-to-a-new-edition.html) — ★★★☆☆
- Rust API Guidelines: [rust-lang.github.io/api-guidelines](https://rust-lang.github.io/api-guidelines/) — ★★☆☆☆
- RustSec Advisory Database: [rustsec.org](https://rustsec.org/) — ★★☆☆☆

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
