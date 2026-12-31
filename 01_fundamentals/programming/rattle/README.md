# Rattle 프로그래밍

Rattle은 Anthropic이 공개한 Rust 계열의 의존 타입(dependently-typed) 언어입니다. 함수에 계약(`requires`·`ensures`)을 적고, 빌드할 때 증명이 검사를 통과해야 실행 파일이 만들어집니다. 처음이라면 개념 → 설치 → 기초 가이드 순서로 읽습니다.
기준: 저장소 `anthropics/rattle`의 commit `3237c14` (2026-12-17, 릴리스 tag 없음, 2027-01-01 확인)

> **유지보수하지 않는 연구 공개본**이며 보안 감사를 받지 않았습니다. 공식 문서는 Rattle과 증명 검사기 AnTT 모두에 알려진 구멍이 있으므로 운영에 쓰지 말라고 적고 있습니다. 이 폴더의 명령과 예제는 공식 문서를 근거로 정리했으며 **직접 빌드해 실행하지는 않았습니다.**

R의 데이터 분석 GUI인 `rattle` 패키지와는 다른 것입니다.

## 목차

| 섹션                                                                        |
|-----------------------------------------------------------------------------|
| [문서 목록](#문서-목록) / [학습 순서](#학습-순서) / [빠른 참조](#빠른-참조) |

---

## 문서 목록

- **[Rattle 개념](rattle_concepts.md)** — 계약과 증명, 빌드가 보장하는 것과 믿어야 하는 것, 알려진 구멍, 선택 기준
- **[Rattle 설치 가이드](rattle_install.md)** — 요구 사양, 소스에서 빌드, AnTT만 빌드, 문제 해결
- **[Rattle 기초 가이드](rattle_beginner_guide.md)** — 첫 crate와 첫 계약, 열린 goal 읽기
- **[Rattle 가이드](rattle_guide.md)** — Rust 방언, 타입 규칙, 불변식과 증명, `unsafe`·FFI, AI 모델과 함께 쓰기

[⬆ 목차로 돌아가기](#목차)

## 학습 순서

| 단계 | 문서        | 목표                                          |
|------|-------------|-----------------------------------------------|
| 1    | 개념        | 증명이 무엇을 보장하고 무엇을 보장하지 않는지 |
| 2    | 설치 가이드 | 별도 시험 장비에서 컴파일러 빌드              |
| 3    | 기초 가이드 | 계약 하나를 쓰고 빌드로 검사                  |
| 4    | 가이드      | 반복문 불변식, 타입 불변식, 검토 방법         |

[⬆ 목차로 돌아가기](#목차)

## 빠른 참조

| 하고 싶은 일          | 명령                                    |
|-----------------------|-----------------------------------------|
| 컴파일러 빌드         | `./bootstrap.sh` (`rattle/`에서)        |
| 빌드와 검증           | `bazel build //:<이름>`                 |
| 바뀐 부분만 증명 검사 | `bazel run //<패키지>:<이름>.dev`       |
| 증명 없이 빌드        | `rattle build --unproved` (보장 없음)   |
| AnTT 검사             | `antt check src`                        |
| AI 모델용 안내        | 저장소의 `skills/rattle`, `skills/antt` |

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

**작성일**: 2027-01-01

**마지막 업데이트**: 2027-01-01

© 2026 siasia86. Licensed under CC BY 4.0.
