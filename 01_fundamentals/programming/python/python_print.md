# Python print() 함수 가이드

## 목차

| 섹션                                             |
|--------------------------------------------------|
| [기본 사용법](#1-기본-사용법)                    |
| [주요 매개변수](#2-주요-매개변수)                |
| [실전 예제](#3-실전-예제)                        |
| [print vs logging](#4-print-vs-logging)          |
| [언제 무엇을 사용할까?](#5-언제-무엇을-사용할까) |


---

## 1. 기본 사용법

```python
print("Hello, World!")
print("a", "b", "c")  # a b c
```

[⬆ 목차로 돌아가기](#목차)

---

## 2. 주요 매개변수

### 1. sep - 구분자 (기본값: 공백)

```python
print("a", "b", "c")           # a b c
print("a", "b", "c", sep=",")  # a,b,c
print("a", "b", "c", sep="")   # abc
print("a", "b", "c", sep=" | ")  # a | b | c
```

### 2. end - 끝 문자 (기본값: \n)

```python
print("a")              # a\n (줄바꿈)
print("a", end="")      # a (줄바꿈 없음)
print("a", end=" ")     # a (공백으로 끝)

# 진행바 예제
for i in range(5):
    print(i, end=" ")  # 0 1 2 3 4
```

### 3. file - 출력 대상 (기본값: sys.stdout)

```python
# 파일에 출력
with open("log.txt", "w") as f:
    print("로그 메시지", file=f)

# 에러 출력
import sys
print("에러 메시지", file=sys.stderr)
```

### 4. flush - 버퍼 비우기 (기본값: False)

```python
# 즉시 출력
print("진행 중...", flush=True)

# 실시간 진행률 표시
for i in range(100):
    print(f"\r진행: {i}%", end="", flush=True)
```

표준 출력이 터미널이면 줄 단위로 비워지지만, 파이프·파일·`systemd`·`docker logs`·`nohup`처럼 터미널이 아니면 블록 단위로 버퍼링됩니다. 그래서 서비스로 실행하면 `print` 출력이 한참 뒤에 몰려 나오거나, 프로세스가 강제 종료될 때 사라질 수 있습니다. 표준 오류(`sys.stderr`)는 줄 단위로 비워집니다.

```bash
# 버퍼링 끄기 (둘 중 하나)
python3 -u script.py
PYTHONUNBUFFERED=1 python3 script.py   # 컨테이너 이미지에서 ENV로 자주 설정
```

[⬆ 목차로 돌아가기](#목차)

---

## 3. 실전 예제

### CSV 형식 출력
```python
print("이름", "나이", "직업", sep=",")
print("홍길동", "30", "개발자", sep=",")
```

값에 쉼표·따옴표·줄바꿈이 들어갈 수 있으면 `print`로 이어 붙이지 말고 따옴표 처리를 해 주는 `csv` 모듈을 씁니다.

```python
import csv
import sys

writer = csv.writer(sys.stdout)
writer.writerow(["이름", "메모"])
writer.writerow(["홍길동", "서울, 부산"])   # "서울, 부산"처럼 따옴표로 감쌈
```

### 진행 상황 표시
```python
import time

for i in range(10):
    print(f"\r처리 중: {i+1}/10", end="", flush=True)
    time.sleep(0.5)
print("\n완료!")
```

### 로그 파일 작성
```python
with open("app.log", "a") as f:
    print("2026-03-03", "작업 시작", sep=" | ", file=f)
    print("2026-03-03", "작업 완료", sep=" | ", file=f)
```

[⬆ 목차로 돌아가기](#목차)

---

## 4. print vs logging

### print 사용 (간단한 경우)
```python
print("디버그 정보")
with open("log.txt", "a") as f:
    print("로그", file=f)
```

### logging 사용 (실무 권장)
```python
import logging

logging.basicConfig(
    filename='app.log',
    level=logging.INFO,
    format='%(asctime)s - %(levelname)s - %(message)s'
)

logging.info("작업 시작")
logging.error("에러 발생")
```

[⬆ 목차로 돌아가기](#목차)

---

## 5. 언제 무엇을 사용할까?

- **print** - 간단한 스크립트, 디버깅, 테스트
- **logging** - 프로덕션 코드, 실무 프로젝트, 복잡한 로그 관리

---

## 참고 자료

- Python Documentation: [print()](https://docs.python.org/3/library/functions.html#print) — ★★★☆☆

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-03-11

**마지막 업데이트**: 2026-12-21

© 2026 siasia86. Licensed under CC BY 4.0.
