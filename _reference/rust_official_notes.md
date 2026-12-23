---
name: rust-official-notes
description: Rust 공식 문서 기반 핵심 사실, deprecated, breaking changes, 크레이트 버전 현황 정리. Rust 문서 작성/검토 시 참조.
tags:
  - rust
  - programming
  - systems-programming
  - cargo
  - crates
last_checked: 2026-12-23
sources:
  - https://doc.rust-lang.org/book/
  - https://doc.rust-lang.org/std/
  - https://doc.rust-lang.org/std/fs/fn.rename.html
  - https://doc.rust-lang.org/reference/
  - https://tokio.rs/tokio/tutorial
  - https://crates.io/
  - https://blog.rust-lang.org/releases/
  - https://doc.rust-lang.org/edition-guide/rust-2024/index.html
  - https://doc.rust-lang.org/cargo/reference/rust-version.html
  - https://blog.rust-lang.org/2026/11/12/Rust-1.100.0/
  - https://static.rust-lang.org/dist/channel-rust-stable.toml
  - https://rust-lang.org/tools/install/
  - https://rust-lang.github.io/rustup/installation/index.html
  - https://rust-lang.github.io/rustup/installation/windows-msvc.html
  - https://rust-lang.github.io/rustup/installation/other.html
  - https://rust-lang.github.io/rustup/concepts/profiles.html
  - https://forge.rust-lang.org/infra/other-installation-methods.html
  - https://doc.rust-lang.org/cargo/reference/profiles.html
  - https://rust-analyzer.github.io/book/installation.html
---

# Rust 공식 문서 참조 노트

## 1. 버전 현황 (확인일: 2026-11-18)

### Rust 릴리스

> 확인일: 2026-11-18 기준(공식 배포 manifest `channel-rust-stable.toml`과 릴리스 공지). Rust는 6주 릴리스 사이클로 업데이트됩니다. Stable 1.100.0은 2026-11-12에 공지되었습니다(2026-11-09 확인 당시 Stable은 2026-10-15 공지된 1.99.1, 2026-07-29 당시 1.97.1).

| 항목        | 버전    | 비고                                   |
|-------------|---------|----------------------------------------|
| Stable      | 1.100.0 | MSRV 기준 확인 필요                    |
| Edition     | 2024    | 현행 권장 (Rust 1.85+, cargo new 기본) |
| MSRV (예시) | 1.85    | Edition 2024=1.85+, LazyLock=1.80+     |

### 주요 크레이트 최신 안정 버전 (2026-11-18)

| 크레이트    | 최신 버전 | 주요 변경             |
|-------------|-----------|-----------------------|
| tokio       | 1.54.1    | 안정적, API 변경 없음 |
| serde       | 1.0.229   | 안정적                |
| reqwest     | 0.13.5    | 0.12→0.13 breaking    |
| axum        | 0.8.9     | 0.7→0.8 breaking      |
| clap        | 4.6.8     | derive 방식 표준화    |
| anyhow      | 1.0.104   | 안정적                |
| thiserror   | 2.0.21    | 2.x로 major bump      |
| signal-hook | 0.4.6     | 0.3→0.4 minor 변경    |
| nix         | 0.32.0    | 0.32 변경 미확인      |
| crossbeam   | 0.8.5     | MPMC (mpsc와 다름)    |
| regex       | 1.13.2    | 안정적                |
| chrono      | 0.4.45    | 안정적                |

## 2. 소유권 시스템 핵심 사실

### 스택/힙 타입

| 타입               | Copy | 위치 | 크기        |
|--------------------|------|------|-------------|
| i8~i128, u8~u128   | ✅   | 스택 | 고정        |
| f32, f64           | ✅   | 스택 | 4/8 bytes   |
| bool               | ✅   | 스택 | 1 byte      |
| char               | ✅   | 스택 | **4 bytes** |
| &T (불변 참조)     | ✅   | 스택 | 포인터 크기 |
| &mut T (가변 참조) | ❌   | 스택 | 포인터 크기 |
| String             | ❌   | 힙   | 가변        |
| Vec<T>             | ❌   | 힙   | 가변        |

> 출처: doc.rust-lang.org/std/primitive.char.html
> "char is always four bytes in size."

### char 4바이트 근거

```
char = Unicode scalar value (U+0000 ~ U+D7FF, U+E000 ~ U+10FFFF)
     = UTF-32 단일 코드 포인트
     = 항상 4바이트 고정 (ASCII도 4바이트로 저장)
```

### NLL (Non-Lexical Lifetime)

- Rust 2018 Edition 도입 (1.31), 모든 Edition에 전체 활성화는 **Rust 1.63**.
- 참조의 생존 범위를 블록이 아닌 **마지막 사용 시점**으로 계산.
- 결과: 같은 스코프 내에서 불변 참조 종료 후 가변 참조 허용.

```rust
let mut s = String::from("hello");
let r1 = &s;
println!("{}", r1); // r1 마지막 사용 (NLL: 여기서 생존 종료)
let r2 = &mut s;   // OK: r1이 더 이상 사용되지 않으므로
```

### 라이프타임 Elision Rules (3개)

| 규칙 | 조건                          | 동작                                |
|------|-------------------------------|-------------------------------------|
| 1    | 입력 참조마다 별도 라이프타임 | `fn f(x: &str, y: &str)` → `'a, 'b` |
| 2    | 입력 참조 1개                 | 출력 라이프타임 = 입력 라이프타임   |
| 3    | &self/&mut self 존재          | 출력 라이프타임 = self 라이프타임   |

> 출처: doc.rust-lang.org/reference/lifetime-elision.html

## 3. 동시성 핵심 사실

### 스레드 스택 크기

```
기본 스택: 2 MiB (Tier-1 플랫폼 기준, platform-dependent)
```

> 출처: doc.rust-lang.org/std/thread/index.html
> "Currently, it is 2 MiB on all Tier-1 platforms."

- 8MB라고 알려진 것은 **Linux pthread 기본값** (Rust 스레드가 아님).
- Rust의 `std::thread::spawn`은 2 MiB.
- `Builder::stack_size()`로 변경 가능.

### Tokio 태스크 메모리

```
태스크당: 단일 할당 + 64 bytes
```

> 출처: tokio.rs/tokio/tutorial/spawning
> "They require only a single allocation and 64 bytes of memory."

### tokio::join! vs tokio::spawn 차이

| 항목      | `tokio::join!`               | `tokio::spawn`              |
|-----------|------------------------------|-----------------------------|
| 실행 방식 | 동시성 (같은 태스크)         | 별도 태스크 (병렬 가능)     |
| 병렬 여부 | ❌ (단일 스레드 내 인터리빙) | ✅ (work-stealing 스케줄러) |
| 취소      | Err 발생해도 모두 완료 대기  | 독립적                      |
| 반환값    | 모두 완료 후 튜플 반환       | JoinHandle                  |

> 출처: docs.rs/tokio/latest/tokio/macro.join.html
> "concurrently on the same task... not in parallel"

### mpsc vs crossbeam 채널

| 항목 | `std::sync::mpsc`   | `crossbeam::channel`   |
|------|---------------------|------------------------|
| 패턴 | MPSC (단일 수신자)  | MPMC (다중 수신자)     |
| 버퍼 | bounded/unbounded   | bounded/unbounded 선택 |
| 클론 | sender만 clone 가능 | sender/receiver 모두   |
| 성능 | 표준                | 고성능 (lock-free)     |

## 4. 에러 처리 핵심 사실

### thiserror 2.x

- 1.x → 2.x: major version bump (2024).
- `#[from]` 속성으로 `From` 트레이트 자동 구현.
- `#[error("message {field}")]`로 Display 자동 구현.
- Cargo.toml: `thiserror = "2"` (대부분 호환, #[error] / #[from] 문법 동일)

> 출처: docs.rs/thiserror

### anyhow Context

```rust
use anyhow::{Context, Result};

// with_context: lazy 평가 (실패 시에만 메시지 생성)
let content = fs::read_to_string(path)
    .with_context(|| format!("Cannot read: {}", path))?;

// bail!: 즉시 Err 반환
anyhow::bail!("No servers found in {}", path);

// {:#}: 에러 체인 전체 출력
eprintln!("ERROR: {:#}", e);
```

## 5. 크레이트 Breaking Changes

### reqwest 0.12 → 0.13

- `ClientBuilder` API 일부 변경.
- TLS 백엔드 기본값 변경 (rustls 기본화 진행).
- `json()` feature는 동일하게 사용 가능.

```toml
reqwest = { version = "0.13", features = ["json"] }
```

### axum 0.7 → 0.8

- `axum::serve()` API는 0.7/0.8 모두 동일하게 사용 가능.
- `Router::with_state()` → `Router::route()` + `State` extractor 패턴 동일.
- Handler signature 일부 변경.
- 경로 매개변수 문법이 `/:id`·`/*path`에서 `/{id}`·`/{*path}`로 바뀌었고, 옛 문법은 panic을 일으킵니다.

```toml
axum = "0.8"
```

### signal-hook 0.3 → 0.4

- `Signals::new(&[SIGTERM])` → API 동일, 내부 구조 개선.
- `iterator::Signals` 경로 유지.

```toml
signal-hook = "0.4"
```

### nix 0.29 → 0.31

- feature 플래그 분리 강화.
- `nix = { version = "0.31", features = ["fs", "process", "signal"] }` 권장.

## 6. Cargo 주요 옵션

### profile.release 옵션

| 옵션            | 기본값   | 권장 (배포) | 효과             |
|-----------------|----------|-------------|------------------|
| `opt-level`     | 3        | 3           | 최대 최적화      |
| `lto`           | false    | true        | 10~20% 크기 감소 |
| `strip`         | none     | "symbols"   | 30~50% 크기 감소 |
| `codegen-units` | 16       | 1           | 최적화 개선      |
| `panic`         | "unwind" | "abort"     | 크기 감소        |

> 출처: doc.rust-lang.org/cargo/reference/profiles.html

### static 링크 (musl)

```bash
rustup target add x86_64-unknown-linux-musl
cargo build --release --target x86_64-unknown-linux-musl
# 결과: glibc 의존 없는 정적 바이너리
```

## 7. 표준 라이브러리 주요 사실

### fs::rename atomic 보장 조건

- **같은 파일시스템** 내에서만 atomic 보장 (POSIX rename(2) 기반).
- 다른 마운트 포인트 간 rename → `io::ErrorKind::CrossesDevices` 에러 (Rust 1.85에서 안정화).
- Windows: `MoveFileExW`(대체 경로 `SetFileInformationByHandle`) 기반. Windows 10 1607+에서 파일시스템이 FileRenameInfoEx를 지원하면 대상이 있을 때의 동작이 Unix와 같음. 공식 문서는 Windows의 atomic 여부를 밝히지 않음(2026-11-09 확인).

> 출처: doc.rust-lang.org/std/fs/fn.rename.html

### LazyLock (Rust 1.80+)

- `std::cell::LazyCell`의 thread-safe 버전.
- `lazy_static` 크레이트 대체 가능.
- `static` 변수에 사용하는 표준 방식.

```rust
use std::sync::LazyLock;
use regex::Regex;

static RE: LazyLock<Regex> = LazyLock::new(|| {
    Regex::new(r"\d+").unwrap()
});
```

## 8. 트레이트 핵심 사실

### impl Trait vs dyn Trait

| 항목          | `impl Trait` (정적) | `dyn Trait` (동적)    |
|---------------|---------------------|-----------------------|
| 디스패치      | 컴파일 타임         | 런타임 (vtable)       |
| 바이너리 크기 | 타입별 코드 복제    | 공유 코드             |
| 이종 컬렉션   | 불가                | `Vec<Box<dyn Trait>>` |
| object safety | 불필요              | Object-safe trait만   |

### Object Safety 조건

- 메서드가 `Sized` 바운드를 요구하지 않아야 함.
- 메서드가 제네릭 타입 매개변수를 사용하지 않아야 함.
- receiver 외 위치(반환 타입 등)에 `Self`를 쓰지 않아야 함 (`self: Box<Self>` 같은 receiver는 가능, `where Self: Sized` 메서드는 예외).

## 9. 버전별 주요 기능 추가

| Rust 버전 | 기능                               |
|-----------|------------------------------------|
| 1.65      | let-else, GAT (Generic Assoc Type) |
| 1.70      | OnceCell/OnceLock 안정화           |
| 1.75      | async fn in trait 안정화           |
| 1.80      | LazyLock, LazyCell 안정화          |
| 1.82      | `&raw const/mut` 안정화            |
| 1.85      | edition 2024 출시                  |
| 1.100     | `!` 타입·Allocator·DropGuard       |

1.100 상세(2026-11-12 공지): `!`(never) 타입을 어디서나 이름으로 쓸 수 있게 안정화, `std::alloc::Allocator` 트레이트, `core::mem::DropGuard`, unsafe 함수 `std::mem::conjure_zst`가 추가되었습니다. Cargo는 `.cargo/config.toml`의 `global-min-publish-age`로 최근 게시된 의존성 판을 해석에서 제외할 수 있습니다. nix 0.32.0은 crates.io에서 판만 확인했고 변경 내용은 미확인이며, [시스템 프로그래밍](../01_fundamentals/programming/rust/rust_system_programming.md) 예시는 `0.31`로 고정되어 있습니다.


## 10. 설치·도구 (확인일: 2026-12-23)

- 최신 stable은 1.100.1(2026-11-27 배포 목록). 1~9절의 크레이트 표는 2026-11-18 확인분입니다.
- 설치: Unix는 `sh.rustup.rs` 스크립트, Windows는 `rustup-init.exe`. MSVC 대상은 Visual Studio의 C++ 빌드 도구가 필요하며, 자동 설치되는 Community 판은 모든 용도에 무료가 아닙니다.
- profile: `minimal`은 `rustc`·`rust-std`·`cargo`, `default`는 `rust-docs`·`rustfmt`·`clippy` 추가.
- 패키지 관리자: Debian 13·Ubuntu 24.04부터 `apt install rustup`. rustup 프로젝트는 이 패키지들을 관리하지 않습니다.
- 인터넷이 없는 환경에는 rustup이 맞지 않으며 standalone 설치 파일을 씁니다.
- Cargo 기본값: `dev`는 `opt-level=0`·`overflow-checks=true`·`codegen-units=256`, `release`는 `opt-level=3`·`overflow-checks=false`·`codegen-units=16`.
- 공식 `rust:1.100-slim` 이미지(rustc 1.100.0)에는 `clippy`·`rustfmt` 구성 요소가 설치되어 있지 않았습니다(2026-12-23 로컬 이미지 확인).

문서 예제를 컴파일한 판(2026-12-23, rustc 1.100.0, 문서가 정한 판 범위에서 해석된 값):

| 크레이트 | 판      | 크레이트          | 판     |
|----------|---------|-------------------|--------|
| tokio    | 1.55.0  | axum              | 0.8.9  |
| serde    | 1.0.230 | reqwest           | 0.13.5 |
| clap     | 4.6.10  | hickory-resolver  | 0.26.4 |
| anyhow   | 1.0.105 | thiserror         | 2.0.23 |
| nix      | 0.31.4  | signal-hook       | 0.4.6  |
| chrono   | 0.4.46  | prometheus-client | 0.26.0 |
