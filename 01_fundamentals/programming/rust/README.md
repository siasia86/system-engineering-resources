# Rust 프로그래밍

Rust를 처음 접하는 사람부터 프로젝트를 운영하는 사람까지 쓰는 학습·참조 자료입니다. 처음이라면 개념 → 설치 → 기초 가이드 순서로 읽습니다.
기준 버전: **Rust 1.100 / Edition 2024** (2026-12-23 확인: 최신 안정판 1.100.1. 1.100.0까지의 정리는 [공식 참조 노트](../../../_reference/rust_official_notes.md))

## 목차

| 섹션                                                                        |
|-----------------------------------------------------------------------------|
| [문서 목록](#문서-목록) / [학습 순서](#학습-순서) / [빠른 참조](#빠른-참조) |

---

## 문서 목록

### 시작
- **[Rust 개념](rust_concepts.md)** — 무엇이고 어디에 쓰는지, 실행되기까지, 안전성의 원리와 한계, 도구 구성, 선택 기준
- **[Rust 설치 가이드](rust_install.md)** — Linux·macOS·Windows, 옵션, 프록시·오프라인, 컨테이너, 편집기, 문제 해결
- **[Rust 기초 가이드](rust_beginner_guide.md)** — 할 일 목록 프로그램을 처음부터 만들며 익히기, 컴파일 오류 읽기
- **[Rust 가이드](rust_guide.md)** — 프로젝트 구조, 의존성, 품질 검사, 빌드 설정, 배포, CI
- **[Rust 기초 문법](rust_basics.md)** — 변수·타입·문자열·제어문·함수·구조체·열거형·컬렉션·모듈, bash·python 비교

### 핵심 개념
- **[Rust 핵심 개념](rust_key_concepts.md)** — 소유권 모델, 타입·메모리 모델, 컴파일러 보증, 에디션, Cargo, unsafe
- **[소유권과 빌림](rust_ownership_borrowing.md)** — Ownership, Borrowing, Lifetime
- **[오류 처리](rust_error_handling.md)** — Result, Option, `?` 연산자, thiserror·anyhow
- **[트레이트와 제네릭](rust_traits_generics.md)** — Trait, Generic, impl Trait, dyn Trait

### 시스템·동시성
- **[시스템 프로그래밍](rust_system_programming.md)** — 파일 I/O, 프로세스, 시그널, 환경 변수, FFI
- **[동시성](rust_concurrency.md)** — 스레드, 채널, 동기화, async/await

### 네트워크·생태계
- **[네트워크 프로그래밍](rust_networking.md)** — TCP/UDP, HTTP 클라이언트·서버, DNS
- **[크레이트 생태계](rust_crates_ecosystem.md)** — 실무 핵심 크레이트, Cargo 활용

### 배경별 안내
- **[bash·python 사용자를 위한 Rust 전환 가이드](rust_for_bash_python_se.md)** — 언제 Rust를 쓰는지, 도구·작업 대응표, 세 언어 비교 예제, 첫 4주 계획
- **[SE를 위한 Rust 학습 로드맵](../rust_roadmap_for_se.md)** — 인프라 업무 기준의 Phase 1~4 학습 경로

### 실전
- **[CLI 도구 개발](rust_cli_tools.md)** — clap, 바이너리 배포, 크로스 컴파일
- **[테스트](rust_testing.md)** — 단위·통합 테스트, 모킹, CLI·비동기 테스트
- **[실전 예제](rust_practical_examples.md)** — 파일·로그·서버 작업 예제 모음

[⬆ 목차로 돌아가기](#목차)

## 학습 순서

| 단계 | 문서                                                    | 목표                      |
|------|---------------------------------------------------------|---------------------------|
| 1    | 개념 → 설치 가이드 → 기초 가이드                        | 작은 프로그램 하나를 완성 |
| 2    | 기초 문법 → 소유권과 빌림 → 핵심 개념                   | 컴파일 오류를 스스로 고침 |
| 3    | 오류 처리 → 트레이트와 제네릭 → 테스트 → Rust 가이드    | 프로젝트를 구성하고 관리  |
| 4    | 시스템 프로그래밍 → 동시성 → 네트워크 → 크레이트 생태계 | 분야별 기능을 사용        |
| 5    | CLI 도구 개발 → 실전 예제                               | 배포할 도구를 만듦        |

[⬆ 목차로 돌아가기](#목차)

## 빠른 참조

| 하고 싶은 일     | 명령                                         |
|------------------|----------------------------------------------|
| 설치             | [Rust 설치 가이드](rust_install.md) (rustup) |
| 새 프로젝트      | `cargo new <이름>`                           |
| 컴파일 검사만    | `cargo check`                                |
| 실행 (인수 전달) | `cargo run -- <인수>`                        |
| 배포 빌드        | `cargo build --release`                      |
| 린트·포맷        | `cargo clippy`, `cargo fmt`                  |
| 테스트           | `cargo test`                                 |
| 의존성 추가      | `cargo add <크레이트>`                       |
| 툴체인 갱신      | `rustup update`                              |

[⬆ 목차로 돌아가기](#목차)

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-11-18

**마지막 업데이트**: 2026-12-23

© 2026 siasia86. Licensed under CC BY 4.0.
