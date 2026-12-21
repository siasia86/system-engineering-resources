# 코드 커버리지 (Code Coverage)

## 목차

| 섹션                                                                                     |
|------------------------------------------------------------------------------------------|
| [1. 개요](#1-개요) / [2. 커버리지 유형](#2-커버리지-유형) / [3. 측정 방법](#3-측정-방법) |
| [4. 예시](#4-예시) / [5. 실전 가이드](#5-실전-가이드)                                    |

[⬆ 목차로 돌아가기](#목차)

## 1. 개요

코드 커버리지는 테스트가 소스 코드의 어느 부분을 실행했는지 측정하는 화이트박스 테스트 지표입니다.

| 항목          | 내용                                  |
|---------------|---------------------------------------|
| 분류          | 화이트박스 테스트 기법                |
| 핵심 아이디어 | 실행된 코드 비율로 테스트 충분성 판단 |
| 목적          | 테스트되지 않은 코드 영역 식별        |
| 한계          | 100% 커버리지 ≠ 버그 없음             |

[⬆ 목차로 돌아가기](#목차)

## 2. 커버리지 유형

### 구문 커버리지 (Statement Coverage)

모든 실행 가능한 코드 라인이 최소 1회 실행되었는지 측정합니다.

```python
def calculate(x, y):
    result = x + y        # 라인 1
    if result > 100:      # 라인 2
        result = 100      # 라인 3
    return result         # 라인 4
```

- `calculate(50, 60)` → 라인 1,2,3,4 실행 → 구문 커버리지 100%
- `calculate(10, 20)` → 라인 1,2,4 실행 → 구문 커버리지 75%

### 분기 커버리지 (Branch Coverage)

모든 조건문의 True/False 분기가 최소 1회 실행되었는지 측정합니다.

```python
def calculate(x, y):
    result = x + y
    if result > 100:       # 분기: True / False
        result = 100
    return result
```

- TC1: `calculate(50, 60)` → if True ✅
- TC2: `calculate(10, 20)` → if False ✅
- 분기 커버리지 100% (2개 TC 필요)

### 조건 커버리지 (Condition Coverage)

복합 조건 내 각 개별 조건이 True/False를 모두 가졌는지 측정합니다.

```python
if age >= 18 and has_id:    # 조건1: age>=18, 조건2: has_id
    allow_entry()
```

| TC  | age>=18 | has_id | 복합 결과 |
|-----|---------|--------|-----------|
| TC1 | True    | True   | True      |
| TC2 | False   | False  | False     |

조건 커버리지 100% (각 조건이 T/F 모두 경험)입니다. 다만 조건 커버리지는 분기 커버리지를 보장하지 않습니다. `(True, False)`, `(False, True)` 두 TC만으로도 조건 커버리지는 100%이지만 복합 결과가 모두 False이므로 True 분기를 실행하지 못합니다.

### MC/DC (Modified Condition/Decision Coverage)

각 조건이 독립적으로 결과에 영향을 미치는지 검증합니다. 안전 필수 시스템 중 항공 분야에서는 소프트웨어 인증 기준 DO-178C가 Level A(가장 높은 등급) 소프트웨어에 MC/DC 달성을 요구합니다.

```python
if A and B:
```

| TC  | A     | B     | 결과  | 검증            |
|-----|-------|-------|-------|-----------------|
| TC1 | True  | True  | True  |                 |
| TC2 | False | True  | False | A가 결과에 영향 |
| TC3 | True  | False | False | B가 결과에 영향 |

3개 TC로 MC/DC 달성 (전수 4개 대비 1개 감소).

[⬆ 목차로 돌아가기](#목차)

## 3. 측정 방법

### 커버리지 수준 비교

```
MC/DC ⊃ 분기 커버리지 ⊃ 구문 커버리지

MC/DC 100% → 분기 100% 보장
분기 100% → 구문 100% 보장
구문 100% → 분기 100% 보장하지 않음
```

### 강도 순서

| 수준               | 강도      | 요구 사항                  |
|--------------------|-----------|----------------------------|
| 구문 커버리지      | 낮음      | 모든 라인 실행             |
| 분기 커버리지      | 중간      | 모든 분기 T/F 실행         |
| 조건 커버리지      | 중간      | 각 조건 T/F 경험           |
| 조건/분기 커버리지 | 높음      | 조건 + 분기 동시 만족      |
| MC/DC              | 가장 높음 | 각 조건의 독립적 영향 검증 |

[⬆ 목차로 돌아가기](#목차)

## 4. 예시

### 예시: 할인 계산

```python
def get_discount(age, is_member):
    if age < 18 or is_member:     # 분기 1
        discount = 20
    elif age >= 65:                # 분기 2
        discount = 15
    else:                          # 분기 3
        discount = 0
    return discount
```

#### 구문 커버리지 100% 달성

| TC  | age | is_member | 경로   |
|-----|-----|-----------|--------|
| TC1 | 15  | False     | 분기 1 |
| TC2 | 70  | False     | 분기 2 |
| TC3 | 30  | False     | 분기 3 |

#### 조건 커버리지 100% 달성

위 3개 TC는 두 결정문(`if`, `elif`)의 True/False를 모두 실행하므로 분기 커버리지도 100%입니다. `is_member`가 True인 경우는 없으므로 조건 커버리지 100%를 위해 다음 TC를 추가합니다:

| TC  | age | is_member | 분기 1 조건  |
|-----|-----|-----------|--------------|
| TC4 | 30  | True      | or 우측 True |

[⬆ 목차로 돌아가기](#목차)

## 5. 실전 가이드

### 권장 커버리지 목표

| 프로젝트 유형    | 권장 목표 | 비고               |
|------------------|-----------|--------------------|
| 일반 웹 서비스   | 70~80%    | 비즈니스 로직 중심 |
| 라이브러리/SDK   | 90%+      | 공개 API 전체 커버 |
| 안전 필수 시스템 | MC/DC     | DO-178C Level A 등 |
| 인프라 스크립트  | 60~70%    | 핵심 경로 위주     |

### 커버리지가 높아도 부족한 경우

- 경계값 미검증 (라인은 실행했지만 경계 입력 미사용)
- 예외 경로 미검증 (try 블록만 실행, except 미실행)
- 동시성 문제 (단일 스레드에서만 테스트)
- 환경 의존 코드 (특정 OS에서만 실행되는 분기)

### 커버리지 도구

| 언어   | 도구                        |
|--------|-----------------------------|
| Python | `coverage.py`, `pytest-cov` |
| Java   | JaCoCo, Cobertura           |
| Go     | `go test -cover`            |
| C/C++  | gcov, lcov                  |
| JS/TS  | Istanbul (nyc), c8          |

> `coverage.py`는 기본으로 구문 커버리지만 측정합니다. 분기 커버리지는 `coverage run --branch`(pytest-cov는 `--cov-branch`)로 켭니다. 이 도구들의 분기 커버리지는 조건 커버리지나 MC/DC를 측정하지 않습니다.

> Cobertura의 마지막 릴리스는 2.1.1(2015-02, Maven Central 기준)입니다.

[⬆ 목차로 돌아가기](#목차)

## 참고 자료

- ISTQB Foundation Level Syllabus — ★★★☆☆
- DO-178C: Software Considerations in Airborne Systems — ★★★★☆
- NASA Langley, A Practical Approach to Modified Condition/Decision Coverage (DO-178B Level A의 MC/DC 요구): [ntrs.nasa.gov](https://ntrs.nasa.gov/api/citations/20040086014/downloads/20040086014.pdf) — ★★★☆☆
- Research on Software Test Coverage Analysis Methods Under DO-178C (MC/DC는 Level A 적용): [atlantis-press.com](https://www.atlantis-press.com/article/125994983.pdf) — ★★☆☆☆
- Cobertura 릴리스 목록 (마지막 2.1.1): [repo1.maven.org](https://repo1.maven.org/maven2/net/sourceforge/cobertura/cobertura/) — ★★★☆☆
- [Python 테스트 실습](../../../programming/python/python_testing.md)

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-05-08

**마지막 업데이트**: 2026-12-21

© 2026 siasia86. Licensed under CC BY 4.0.
