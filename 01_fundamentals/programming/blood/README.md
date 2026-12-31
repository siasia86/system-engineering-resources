# Blood 프로그래밍

Blood는 Anomaly(코딩 에이전트 OpenCode를 만든 곳)가 공개한 범용 컴파일 언어입니다. 네이티브 코드와 WebAssembly로 컴파일하고, 가비지 컬렉터 없이 컴파일 시점에 소유권을 검사합니다. 처음이라면 개념 → 설치 → 기초 가이드 순서로 읽습니다.
기준 버전: **v0.0.28** (2026-12-30 릴리스, 2027-01-01 확인)

> 1.0 전의 초기 시험판(pre-alpha)입니다. 하위 호환이 없이 크게 바뀔 수 있으므로 문서와 다르게 동작하면 `blood guide`와 공식 저장소를 먼저 확인합니다. 이 폴더의 명령과 예제는 공식 문서를 근거로 정리했으며 **직접 설치해 실행하지는 않았습니다.**

## 목차

| 섹션                                                                        |
|-----------------------------------------------------------------------------|
| [문서 목록](#문서-목록) / [학습 순서](#학습-순서) / [빠른 참조](#빠른-참조) |

---

## 문서 목록

- **[Blood 개념](blood_concepts.md)** — 무엇이고 어디에 쓰는지, 서비스와 실패 선언, 소유권, 한계, 선택 기준
- **[Blood 설치 가이드](blood_install.md)** — 지원 환경, 설치, 버전 고정, 편집기, 문제 해결
- **[Blood 기초 가이드](blood_beginner_guide.md)** — 디스크 사용률 점검 프로그램을 만들며 문법과 테스트 익히기
- **[Blood 가이드](blood_guide.md)** — 프로젝트 구성, 패키지와 권한, 동시성, 테스트, 코딩 에이전트와 쓰기, 업그레이드

[⬆ 목차로 돌아가기](#목차)

## 학습 순서

| 단계 | 문서        | 목표                                      |
|------|-------------|-------------------------------------------|
| 1    | 개념        | 지금 써도 되는 용도인지 판단              |
| 2    | 설치 가이드 | 시험 환경에 도구를 설치하고 새 프로젝트   |
| 3    | 기초 가이드 | 함수·오류·서비스 교체·테스트를 한 번 사용 |
| 4    | 가이드      | 의존성과 권한을 관리하며 프로젝트 운영    |

[⬆ 목차로 돌아가기](#목차)

## 빠른 참조

| 하고 싶은 일    | 명령                            |
|-----------------|---------------------------------|
| 설치            | [설치 가이드](blood_install.md) |
| 새 프로젝트     | `blood new <이름>`              |
| 검사만          | `blood check`                   |
| 테스트          | `blood test`                    |
| 실행            | `blood run`                     |
| 린트            | `blood lint`                    |
| 오프라인 안내문 | `blood guide <주제>`            |
| 패키지 찾기     | `blood pkg search <검색어>`     |
| 새 버전 확인    | `blood update --check`          |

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
