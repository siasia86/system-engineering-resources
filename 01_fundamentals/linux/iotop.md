# iotop - I/O 모니터링 도구
<!-- reference: _reference/iotop_official_notes.md -->

## 목차

| 섹션                                                                                                       |
|------------------------------------------------------------------------------------------------------------|
| [1. iotop이란?](#1-iotop이란) / [2. 주요 기능](#2-주요-기능) / [3. 설치](#3-설치)                          |
| [4. 기본 사용법](#4-기본-사용법) / [5. 주요 옵션](#5-주요-옵션) / [6. 대화형 키](#6-대화형-키)             |
| [7. 실전 예제](#7-실전-예제) / [8. 배치 모드 활용](#8-배치-모드-활용) / [9. 실무 활용](#9-실무-활용)       |
| [10. 대안 도구](#10-대안-도구) / [11. 트러블슈팅](#11-트러블슈팅) / [12. 성능 고려사항](#12-성능-고려사항) |
| [13. 스크립트 예제](#13-스크립트-예제) / [14. 관련 도구](#14-관련-도구) / [15. 요약](#15-요약)             |

---

## 1. iotop이란?

**I/O Monitoring Tool** - 프로세스별 디스크 I/O 사용량을 실시간으로 모니터링하는 top과 유사한 도구입니다.

[⬆ 목차로 돌아가기](#목차)

---

## 2. 주요 기능

- 실시간 I/O 모니터링
- 프로세스별 읽기/쓰기 속도
- 누적 I/O 통계
- 스레드별 I/O 추적
- I/O 우선순위 표시

[⬆ 목차로 돌아가기](#목차)

---

## 3. 설치

```bash
# Ubuntu/Debian
sudo apt-get install iotop

# RHEL 계열 (Rocky·AlmaLinux·Fedora 포함, 옛 버전은 yum)
sudo dnf install iotop

# 버전 확인
iotop --version
```

[⬆ 목차로 돌아가기](#목차)

---

## 4. 기본 사용법

### 실행

```bash
# 기본 실행 (sudo 필요)
sudo iotop

# 배치 모드 (스크립트용)
sudo iotop -b

# 특정 횟수만
sudo iotop -b -n 5
```

**출력 예시:**
```
Total DISK READ:       2.50 M/s | Total DISK WRITE:       5.00 M/s
  TID  PRIO  USER     DISK READ  DISK WRITE  SWAPIN     IO>    COMMAND
 1234 be/4 root        0.00 B/s    2.50 M/s  0.00 %  5.00 % mysqld
 5678 be/4 user        2.50 M/s    0.00 B/s  0.00 %  2.00 % rsync
```

**컬럼 설명:**
- TID: 스레드 ID
- PRIO: I/O 우선순위
- USER: 사용자
- DISK READ: 읽기 속도
- DISK WRITE: 쓰기 속도
- SWAPIN: 스왑 인(swap-in) 대기 시간 비율
- IO>: I/O 대기 시간 비율 (`>`는 현재 정렬 컬럼)
- COMMAND: 명령어

SWAPIN·IO 값은 커널 지연 계정(delay accounting)이 꺼져 있으면 `?unavailable?`로 표시됩니다. 지연 계정은 부팅 시 기본으로 꺼져 있으며 `sysctl kernel.task_delayacct=1` 또는 부팅 옵션 `delayacct`로 켭니다.

배치 모드의 첫 표본은 iotop이 시작하며 기준값을 잰 직후라 측정 구간이 매우 짧아 대부분 0.00으로 나오고 실제 속도를 대표하지 않습니다. 값을 한 번만 볼 때도 `-n 2` 이상으로 실행하고 마지막 표본을 봅니다.

[⬆ 목차로 돌아가기](#목차)

---

## 5. 주요 옵션

### 표시 옵션

```bash
# 프로세스만 표시 (스레드 숨김)
sudo iotop -P

# 누적 I/O 표시
sudo iotop -a

# I/O 발생 프로세스만
sudo iotop -o

# 프로세스와 누적 I/O
sudo iotop -P -a
```

### 정렬 옵션

```bash
# 정렬용 명령행 옵션은 없음 — 대화형 화면에서 좌/우 화살표로 정렬 컬럼 변경, r로 순서 반전
# -k는 정렬이 아니라 단위를 킬로바이트로 고정하는 옵션 (스크립트 처리에 유용)
sudo iotop -o -k

# I/O 대기로 정렬 (기본값)
sudo iotop
```

### 업데이트 간격

```bash
# 1초마다 업데이트 (기본값)
sudo iotop

# 5초마다
sudo iotop -d 5

# 0.5초마다
sudo iotop -d 0.5
```

### 특정 프로세스

```bash
# 특정 PID만 (-p 값은 스레드 ID로 비교하므로 다중 스레드 프로세스는 주 스레드만 보임)
sudo iotop -p 1234

# 여러 PID
sudo iotop -p 1234 -p 5678

# 특정 사용자
sudo iotop -u username
```

[⬆ 목차로 돌아가기](#목차)

---

## 6. 대화형 키

```
좌/우 화살표: 정렬 컬럼 변경
r: 정렬 순서 반전
o: I/O 발생 프로세스만 토글
p: 프로세스/스레드 토글
a: 누적 I/O 토글
q: 종료
```

[⬆ 목차로 돌아가기](#목차)

---

## 7. 실전 예제

### 예제 1: I/O 병목 찾기

```bash
# I/O 발생 프로세스만 표시
sudo iotop -o

# 누적 I/O 표시 (정렬 컬럼은 화살표로 변경)
sudo iotop -o -a

# 출력:
# Total DISK READ:       10.00 M/s | Total DISK WRITE:       50.00 M/s
#   TID  PRIO  USER     DISK READ  DISK WRITE  SWAPIN     IO>    COMMAND
#  1234 be/4 mysql       5.00 M/s   45.00 M/s  0.00 % 80.00 % mysqld
```

### 예제 2: 특정 프로세스 모니터링

```bash
# 여러 프로세스 (nginx master·worker를 한 화면에)
# -p는 값을 하나만 받고 여러 개는 -p를 반복하므로, pgrep 구분자를 ' -p '로 지정
# (pgrep 결과가 없으면 -p에 값이 없어 iotop이 오류로 끝남)
sudo iotop -b -n 2 -p $(pgrep -d ' -p ' -x nginx)

# MySQL I/O 모니터링
# -p 값은 스레드 ID와 비교하므로 주 PID만 주면 주 스레드만 보임.
# mysqld처럼 다중 스레드 프로세스는 /proc/<PID>/task의 스레드 ID를 모두 넘김
args=(); for t in /proc/$(pgrep -o -x mysqld)/task/*; do args+=(-p "${t##*/}"); done
sudo iotop "${args[@]}"
```

### 예제 3: 로그 기록

```bash
# 배치 모드로 로그 저장
sudo iotop -b -n 60 -d 1 > iotop.log

# 타임스탬프 포함
while true; do
    echo "=== $(date) ==="
    sudo iotop -b -n 2 -o
    sleep 5
done > iotop_timestamped.log
```

### 예제 4: 높은 I/O 프로세스 찾기

```bash
# I/O 대기가 높은 프로세스
sudo iotop -b -n 2 -d 5 -o | awk '$1 ~ /^[0-9]+$/ && $10 > 50'  # $10 = IO% (지연 계정 활성화 시)

# 쓰기가 많은 프로세스
sudo iotop -b -k -n 2 -d 5 -o | sort -k6 -rn | head -10  # -k로 단위를 K/s로 통일
```

### 예제 5: 실시간 알림

```bash
#!/bin/bash
# io_alert.sh (bc 필요: sudo apt-get install bc)

THRESHOLD=100  # MB/s

while true; do
    WRITE=$(sudo iotop -b -k -n 2 -d 5 | awk '/^Total DISK/ {w=$10} END {printf "%.2f", w/1024}')  # 둘째 표본의 Total DISK WRITE (K/s → MB/s)
    
    if (( $(echo "$WRITE > $THRESHOLD" | bc -l) )); then
        echo "High I/O detected: ${WRITE} MB/s"
        # 알림 전송
    fi
    
    sleep 5
done
```

[⬆ 목차로 돌아가기](#목차)

---

## 8. 배치 모드 활용

### CSV 형식 출력

```bash
# 헤더 제외(-qqq), 단위 K/s(-k). $10(IO%)·$12(명령어)는 지연 계정 활성화 시 위치이며 꺼져 있으면 명령어가 $9
# 먼저 켜기: sudo sysctl kernel.task_delayacct=1
sudo iotop -b -k -qqq -n 2 -d 5 -P -o | awk '{print $1","$3","$4","$6","$10","$12}'

# 스크립트
#!/bin/bash
echo "Timestamp,TID,User,Read,Write,IO%,Command"
while true; do
    sudo iotop -b -k -qqq -n 2 -P -o | awk -v date="$(date +%s)" '{print date","$1","$3","$4","$6","$10","$12}'
    sleep 5
done > iotop.csv
```

### 통계 수집

```bash
# 1분간 평균 I/O (-k: K/s 단위 → /1024로 MB/s)
sudo iotop -b -k -n 60 -d 1 | awk '
/Total DISK READ/ {
    read += $4 / 1024;
    write += $10 / 1024;
    count++;
}
END {
    print "Avg Read:", read/count, "MB/s";
    print "Avg Write:", write/count, "MB/s";
}'
```

[⬆ 목차로 돌아가기](#목차)

---

## 9. 실무 활용

### 1. 성능 문제 진단

```bash
# 디스크 I/O 병목 확인
sudo iotop -o -a

# 특정 시간대 모니터링
sudo iotop -b -n 3600 -d 1 > iotop_$(date +%Y%m%d_%H%M).log
```

### 2. 데이터베이스 최적화

```bash
# MySQL I/O 패턴 분석
# 모든 스레드를 -p로 넘김 (7절 예제 2 참고). 실행 중 새로 생긴 스레드는 포함되지 않음
args=(); for t in /proc/$(pgrep -o -x mysqld)/task/*; do args+=(-p "${t##*/}"); done
sudo iotop "${args[@]}" -b -k -n 600 -d 1 > mysql_io.log

# 분석 (단위 K/s)
awk '/^Total DISK/ {n++} /mysqld/ {read+=$4; write+=$6} END {if (n) print "Avg Read:", read/n, "K/s", "Avg Write:", write/n, "K/s"}' mysql_io.log
```

### 3. 백업 모니터링

```bash
# rsync I/O 모니터링
sudo iotop -o -p $(pgrep -d ' -p ' -x rsync)   # rsync는 보통 프로세스가 여러 개

# 백업 스크립트에 통합
#!/bin/bash
# -p $$는 스크립트 쉘만 관찰하고 자식 rsync는 잡지 않으므로, 프로세스 단위(-P)·활동 중(-o) 출력에서 rsync 줄만 기록
sudo iotop -b -o -P -k -d 1 | grep --line-buffered rsync > backup_io.log &
IOTOP_PID=$!    # 파이프라인 마지막 grep의 PID. grep이 끝나면 iotop도 다음 출력 때 종료됨

rsync -av /source /dest

kill $IOTOP_PID
```

### 4. 용량 계획

```bash
# 일일 I/O 통계
sudo iotop -b -k -n 86400 -d 1 | awk '
/Total DISK WRITE/ {
    total += $10 / 1024;  # K/s × 1초 → MB
}
END {
    print "Total written today:", total, "MB";
}'
```

### 5. 알림 시스템

```bash
#!/bin/bash
# io_monitor.sh (bc와 mail 명령 필요)

THRESHOLD=500  # MB/s
EMAIL="user@example.com"

while true; do
    TOTAL_WRITE=$(sudo iotop -b -k -n 2 -d 5 | awk '/Total DISK WRITE/ {w=$10} END {printf "%.2f", w/1024}')  # 둘째 표본, K/s → MB/s
    
    if (( $(echo "$TOTAL_WRITE > $THRESHOLD" | bc -l) )); then
        echo "High I/O: $TOTAL_WRITE MB/s" | mail -s "I/O Alert" $EMAIL
        sudo iotop -b -n 10 > /tmp/iotop_alert_$(date +%s).log
    fi
    
    sleep 60
done
```

[⬆ 목차로 돌아가기](#목차)

---

## 10. 대안 도구

### iotop-c (C 버전)

```bash
# 더 빠른 C 구현
sudo apt-get install iotop-c
sudo iotop-c
```

### iostat

```bash
# 디바이스별 I/O 통계
iostat -x 1

# 확장 통계
iostat -xz 1
```

### dstat

```bash
# 통합 시스템 통계
dstat -d  # 디스크만
dstat -D sda,sdb  # 특정 디스크
```

[⬆ 목차로 돌아가기](#목차)

---

## 11. 트러블슈팅

### 문제 1: "CONFIG_TASK_IO_ACCOUNTING not enabled"

```bash
# 원인: 커널 설정 미지원
# 해결: 커널 재컴파일 또는 다른 도구 사용

# 대안
iostat -x 1
```

### 문제 2: "Permission denied"

```bash
# 해결: sudo 사용
sudo iotop

# 또는 권한 부여 (C 구현 iotop-c에만 해당)
# Ubuntu/Debian의 iotop 패키지는 Python 스크립트(/usr/sbin/iotop-py)이고
# 커널은 인터프리터 기준으로 권한을 계산하므로 setcap이 효과 없음 → sudo로 실행
# 확인: readlink -f "$(command -v iotop)" / dpkg -S /usr/sbin/iotop-py
# iotop-c 패키지(/usr/sbin/iotop-c)는 NET_ADMIN 부여로 일반 사용자 실행 가능
# 주의: 실행 가능한 모든 사용자가 다른 사용자 프로세스의 I/O 정보를 보게 됨
sudo setcap cap_net_admin=eip /usr/sbin/iotop-c
```

### 문제 3: 출력이 너무 빠름

```bash
# 업데이트 간격 증가
sudo iotop -d 5

# 또는 배치 모드
sudo iotop -b -n 10
```

[⬆ 목차로 돌아가기](#목차)

---

## 12. 성능 고려사항

```bash
# iotop 자체의 오버헤드는 대상 프로세스·옵션·수집 간격에 따라 달라짐
# 메모리와 I/O 사용량도 실행 환경에 따라 별도 측정

# 프로덕션 환경에서는 영향 측정 후 제한적으로 사용
```

[⬆ 목차로 돌아가기](#목차)

---

## 13. 스크립트 예제

### 자동 모니터링

```bash
#!/bin/bash
# auto_iotop.sh (/var/log에 쓰므로 sudo bash auto_iotop.sh 로 실행)

LOG_DIR="/var/log/iotop"
DURATION=3600  # 1시간

mkdir -p $LOG_DIR

while true; do
    TIMESTAMP=$(date +%Y%m%d_%H%M%S)
    LOG_FILE="$LOG_DIR/iotop_$TIMESTAMP.log"
    
    echo "Starting monitoring: $LOG_FILE"
    sudo iotop -b -k -n $DURATION -d 1 > $LOG_FILE    # -k: 리포트 계산을 위해 단위를 K/s로 고정
    
    # 7일 이상 된 로그 삭제
    find $LOG_DIR -name "iotop_*.log" -mtime +7 -delete
done
```

### 리포트 생성

```bash
#!/bin/bash
# iotop_report.sh

LOG_FILE=$1    # iotop -b -k 로 기록한 로그 (값이 K/s 단위여야 합산·정렬이 맞음)

echo "=== I/O Report ==="
echo ""
echo "Top I/O Processes:"
awk '$1 ~ /^[0-9]+$/ {print ($8 == "?unavailable?" ? $9 : $12), $4, $6}' $LOG_FILE | \
    sort -k2 -rn | head -10

echo ""
echo "Total I/O:"
awk '/Total DISK READ/ {read+=$4; write+=$10; count++} 
     END {print "Avg Read:", read/count, "K/s"; 
          print "Avg Write:", write/count, "K/s"}' $LOG_FILE
```

[⬆ 목차로 돌아가기](#목차)

---

## 14. 관련 도구

| 도구       | 용도               |
|------------|--------------------|
| **iotop**  | 프로세스별 I/O     |
| **iostat** | 디바이스별 I/O     |
| **dstat**  | 통합 시스템 통계   |
| **atop**   | 고급 시스템 모니터 |
| **nmon**   | 성능 모니터        |

[⬆ 목차로 돌아가기](#목차)

---

## 15. 요약

**iotop의 강점:**
- 실시간 I/O 모니터링
- 프로세스별 상세 정보
- 낮은 오버헤드
- 사용하기 쉬움

**주요 옵션:**
- `-o` - I/O 발생 프로세스만
- `-a` - 누적 I/O
- `-P` - 프로세스만
- `-b` - 배치 모드
- `-p` - 특정 PID

**언제 사용?**
- I/O 병목 찾기
- 디스크 성능 문제
- 프로세스 I/O 분석
- 용량 계획

---

## 참고 자료

- iotop GitHub: [iotop](https://github.com/Tomas-M/iotop) — ★★★☆☆
- Linux man pages - iotop: [man7.org](https://man7.org/linux/man-pages/man8/iotop.8.html) — ★★★☆☆
- Linux 커널 문서 - Delay accounting: [docs.kernel.org](https://docs.kernel.org/accounting/delay-accounting.html) — ★★★☆☆
- iotop-c man page (일반 사용자 실행과 NET_ADMIN): [GitHub](https://github.com/Tomas-M/iotop/blob/master/iotop.8) — ★★★☆☆
- Ubuntu 패키지 - iotop-c: [packages.ubuntu.com](https://packages.ubuntu.com/noble/iotop-c) — ★★★☆☆

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-03-25

**마지막 업데이트**: 2026-12-22

© 2026 siasia86. Licensed under CC BY 4.0.
