# Rust 설치 가이드
<!-- reference: _reference/rust_official_notes.md -->

Linux·macOS·Windows에 Rust를 설치하고 첫 프로젝트를 실행해 확인하는 문서입니다. 개념은 [Rust 개념](rust_concepts.md), 설치 뒤의 따라 하기는 [Rust 기초 가이드](rust_beginner_guide.md)를 봅니다.

> 확인일 2026-12-23, 최신 stable 1.100.1. 설치 명령은 공식 문서를 근거로 정리했으며 OS에 직접 설치해 확인하지는 않았습니다. 프로젝트 빌드와 [8절](#8-컨테이너에서-쓰기)의 컨테이너 빌드는 공식 `rust:1.100-slim` 이미지(rustc 1.100.0)에서 확인했습니다.

## 목차

| 단계 | 섹션                                                                                                                   |
|------|------------------------------------------------------------------------------------------------------------------------|
| 준비 | [1. 설치 방법 고르기](#1-설치-방법-고르기)                                                                             |
| 설치 | [2. Linux·macOS·WSL](#2-linuxmacoswsl) / [3. Windows](#3-windows) / [4. 설치 확인](#4-설치-확인)                       |
| 선택 | [5. 설치 옵션](#5-설치-옵션) / [6. 패키지 관리자](#6-패키지-관리자) / [7. 프록시·미러·오프라인](#7-프록시미러오프라인) |
| 환경 | [8. 컨테이너에서 쓰기](#8-컨테이너에서-쓰기) / [9. 편집기](#9-편집기)                                                  |
| 운영 | [10. 버전 관리](#10-버전-관리) / [11. 제거](#11-제거) / [12. 문제 해결](#12-문제-해결)                                 |

---

## 1. 설치 방법 고르기

| 방법                 | 맞는 경우                     | 버전 관리            |
|----------------------|-------------------------------|----------------------|
| rustup (공식 권장)   | 개발용 PC. 대부분의 경우      | rustup으로 갱신·전환 |
| OS 패키지 관리자     | 배포판이 관리하는 방식이 필요 | 배포판 저장소를 따름 |
| standalone 설치 파일 | 인터넷이 없는 환경            | 직접 새 판을 설치    |
| 컨테이너 이미지      | 설치 없이 빌드만 하거나 CI    | 이미지 태그·digest   |

[⬆ 목차로 돌아가기](#목차)

---

## 2. Linux·macOS·WSL

### 준비: 링커

Rust는 결과물을 하나로 묶을 때 시스템의 링커를 씁니다. C 컴파일러를 설치하면 함께 생깁니다.

```bash
sudo apt-get update && sudo apt-get install -y build-essential curl   # Ubuntu·Debian
```

```bash
sudo dnf install -y gcc curl                                          # Fedora·RHEL 계열
```

```bash
xcode-select --install                                                # macOS
```

### rustup 설치

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

- 안내가 나오면 기본 설치(default)를 고릅니다. stable toolchain과 `rustfmt`, `clippy`, 로컬 문서가 설치됩니다.
- 받은 스크립트를 바로 실행하는 방식입니다. 먼저 내용을 보려면 파일로 받아 확인한 뒤 실행합니다.
- 도구는 `~/.cargo/bin`에 설치됩니다. 지금 열려 있는 shell에는 아래를 한 번 실행합니다.

```bash
. "$HOME/.cargo/env"
```

[⬆ 목차로 돌아가기](#목차)

---

## 3. Windows

1. [rust-lang.org/tools/install](https://rust-lang.org/tools/install/)에서 CPU에 맞는 `rustup-init.exe`(x64·ARM64 등)를 받아 실행합니다.
2. MSVC 빌드 도구가 없으면 설치를 안내합니다. 자동 설치는 Visual Studio Community를 설치하는데, 기업의 비공개 소프트웨어 개발 등에는 무료가 아닐 수 있으므로 조직의 라이선스를 먼저 확인합니다. Build Tools만 설치하는 방법은 [MSVC 준비 안내](https://rust-lang.github.io/rustup/installation/windows-msvc.html)에 있습니다.
3. 직접 설치할 때는 Visual Studio Installer에서 "Desktop development with C++" 작업을 고르면 필요한 구성 요소(MSVC 빌드 도구, Windows SDK)가 포함됩니다.
4. 설치 뒤 터미널을 새로 엽니다.

| ABI  | 대상 예                  | 고르는 기준                            |
|------|--------------------------|----------------------------------------|
| MSVC | `x86_64-pc-windows-msvc` | 기본값. Visual Studio로 만든 것과 연동 |
| GNU  | `x86_64-pc-windows-gnu`  | MinGW/MSYS2 도구로 만든 것과 연동      |

Windows Subsystem for Linux(WSL)를 쓰면 WSL 안에서는 [2절](#2-linuxmacoswsl)의 Linux 방법을 그대로 따릅니다.

[⬆ 목차로 돌아가기](#목차)

---

## 4. 설치 확인

```bash
rustc --version
```

```bash
cargo --version
```

첫 프로젝트를 만들어 빌드까지 확인합니다.

```bash
cargo new hello && cd hello && cargo run
```

마지막 줄에 `Hello, world!`가 나오면 compiler와 링커가 모두 동작하는 것입니다.

[⬆ 목차로 돌아가기](#목차)

---

## 5. 설치 옵션

`sh -s --` 뒤에 옵션을 줍니다. 자동화에서는 `-y`로 질문 없이 설치합니다.

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y --profile minimal
```

| 옵션                         | 뜻                                             |
|------------------------------|------------------------------------------------|
| `--profile minimal`          | `rustc`, `rust-std`, `cargo`만 설치            |
| `--profile default`          | 위에 `rust-docs`, `rustfmt`, `clippy` 추가     |
| `--default-toolchain <이름>` | 기본 toolchain 지정(`stable`, `nightly`, 버전) |
| `--no-modify-path`           | `PATH`를 바꾸지 않음                           |

설치 위치를 바꾸려면 설치 전에 `RUSTUP_HOME`(toolchain)과 `CARGO_HOME`(cargo 캐시와 실행 파일)을 지정합니다. 설치 뒤에도 같은 값을 계속 지정하고 `$CARGO_HOME/bin`을 `PATH`에 두어야 합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 6. 패키지 관리자

rustup 프로젝트가 관리하는 패키지는 아니므로 문제가 생기면 패키지 관리자 쪽에 문의합니다.

| 환경                              | 설치                        | 설치 뒤 할 일                            |
|-----------------------------------|-----------------------------|------------------------------------------|
| Debian 13 이상, Ubuntu 24.04 이상 | `sudo apt install rustup`   | `rustup default stable`                  |
| Homebrew                          | `brew install rustup`       | `$(brew --prefix rustup)/bin`을 `PATH`에 |
| DNF                               | 배포판의 rustup 패키지 설치 | `rustup-init` 실행                       |

배포판의 `rustc`·`cargo` 패키지를 직접 설치하면 버전이 배포판에 고정됩니다. 최신 판이나 특정 판이 필요하면 rustup을 씁니다. 두 방식을 함께 설치하면 `PATH` 순서에 따라 다른 판이 실행되므로 하나만 둡니다.

[⬆ 목차로 돌아가기](#목차)

---

## 7. 프록시·미러·오프라인

### 프록시

```bash
export https_proxy=http://proxy.example.com:8080
```

### 사내 미러

`RUSTUP_DIST_SERVER`로 toolchain을 받는 주소를, `RUSTUP_UPDATE_ROOT`로 rustup 자체 갱신 주소를 바꿉니다.

### 인터넷이 없는 환경

rustup은 필요할 때 내려받으므로 맞지 않습니다. 인터넷이 되는 곳에서 [standalone 설치 파일](https://forge.rust-lang.org/infra/other-installation-methods.html)(`.tar.xz`, `.msi`, `.pkg`)을 받아 옮깁니다. Rust 서명 키의 `.asc` 서명 파일이 함께 제공되므로 받아서 GPG로 확인합니다.

의존 크레이트는 별도입니다. 인터넷이 되는 곳에서 프로젝트 폴더에서 `cargo vendor`를 실행하면 의존성 소스를 `vendor` 폴더에 모읍니다. 명령이 출력하는 설정을 `.cargo/config.toml`에 넣고 폴더째 옮깁니다.

```bash
cargo vendor
```

[⬆ 목차로 돌아가기](#목차)

---

## 8. 컨테이너에서 쓰기

설치하지 않고 현재 폴더의 프로젝트를 빌드합니다.

```bash
docker run --rm --user "$(id -u):$(id -g)" -e CARGO_HOME=/tmp/cargo -v "$PWD":/app -w /app rust:1.100-slim cargo build --release
```

- `--user`를 주지 않으면 결과물이 root 소유로 만들어집니다.
- 의존성이 있으면 컨테이너를 지울 때 내려받은 캐시도 사라집니다. 자주 빌드하면 `CARGO_HOME`을 volume에 둡니다.
- 결과물은 이미지의 Linux·glibc 기준입니다. 더 오래된 배포판에서는 실행되지 않을 수 있습니다([가이드 5절](rust_guide.md#5-배포)).

[⬆ 목차로 돌아가기](#목차)

---

## 9. 편집기

[rust-analyzer](https://rust-analyzer.github.io/)가 자동 완성, 타입 표시, 정의 이동을 제공합니다.

- VS Code: 확장 `rust-lang.rust-analyzer`를 설치합니다. 언어 서버가 함께 들어 있습니다.
- 다른 편집기: rust-analyzer 실행 파일을 설치하고 LSP 설정을 합니다. rustup에서는 `rustup component add rust-analyzer`를 씁니다.
- 표준 라이브러리 소스가 필요합니다. 자동 설치되지 않으면 아래를 실행합니다.

```bash
rustup component add rust-src
```

[⬆ 목차로 돌아가기](#목차)

---

## 10. 버전 관리

| 하고 싶은 일                  | 명령                                  |
|-------------------------------|---------------------------------------|
| 최신 판으로 갱신              | `rustup update`                       |
| 지금 쓰는 toolchain 확인      | `rustup show`                         |
| 특정 판 설치                  | `rustup toolchain install 1.100.1`    |
| 한 번만 다른 판으로 실행      | `cargo +nightly build`                |
| 폴더에만 다른 판 지정         | `rustup override set stable`          |
| 구성 요소 추가                | `rustup component add rustfmt clippy` |
| 다른 플랫폼용 표준 라이브러리 | `rustup target add <target>`          |

프로젝트가 쓸 판은 저장소에 `rust-toolchain.toml`로 적어 두면 함께 작업하는 사람과 CI가 같은 판을 씁니다.

```toml
[toolchain]
channel = "1.100.1"
components = ["rustfmt", "clippy"]
```

[⬆ 목차로 돌아가기](#목차)

---

## 11. 제거

```bash
rustup self uninstall
```

패키지 관리자로 설치했다면 그 관리자로 지웁니다. Windows에서 따로 설치한 Visual Studio나 Build Tools는 남습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 12. 문제 해결

| 증상                               | 원인                                | 조치                                        |
|------------------------------------|-------------------------------------|---------------------------------------------|
| `rustc: command not found`         | `PATH` 미반영                       | 터미널을 새로 열거나 `. "$HOME/.cargo/env"` |
| ``error: linker `cc` not found``   | C 컴파일러·링커 없음                | [2절](#2-linuxmacoswsl)의 패키지 설치       |
| Windows에서 `link.exe`를 찾지 못함 | MSVC 빌드 도구 없음                 | [3절](#3-windows)의 C++ 작업 설치           |
| 내려받기가 실패하거나 시간 초과    | 프록시·방화벽                       | [7절](#7-프록시미러오프라인)                |
| 설치했는데 다른 버전이 실행됨      | 배포판 패키지와 중복                | `which -a rustc`로 경로 확인 후 하나만 남김 |
| 프로젝트에서만 다른 판이 실행됨    | `rust-toolchain.toml` 또는 override | `rustup show`로 확인                        |

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- 설치 안내: [rust-lang.org/tools/install](https://rust-lang.org/tools/install/) — ★★★☆☆
- rustup 문서: [rust-lang.github.io/rustup](https://rust-lang.github.io/rustup/installation/index.html) — ★★★☆☆
- 다른 설치 방법: [rustup installation/other](https://rust-lang.github.io/rustup/installation/other.html) — ★★★☆☆
- standalone 설치 파일: [forge.rust-lang.org](https://forge.rust-lang.org/infra/other-installation-methods.html) — ★★☆☆☆
- Book 설치 장: [doc.rust-lang.org/book](https://doc.rust-lang.org/book/ch01-01-installation.html) — ★★★☆☆
- rust-analyzer 설치: [rust-analyzer.github.io](https://rust-analyzer.github.io/book/installation.html) — ★★☆☆☆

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
