# Linux Server 리소스 사용률 (Resource Utilization) 모니터링

## 목차

| 섹션                                                                                                                                                                                         |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [1. CPU 사용률 모니터링](#1-cpu-사용률-모니터링) / [2. 메모리 사용률 모니터링](#2-메모리-사용률-모니터링) / [3. 디스크 I/O 모니터링](#3-디스크-io-모니터링)                                  |
| [4. 네트워크 사용률 모니터링](#4-네트워크-사용률-모니터링) / [5. 자동화 모니터링 스크립트](#5-자동화-모니터링-스크립트) / [6. 게임 서비스 특화 모니터링](#6-게임-서비스-특화-모니터링)       |
| [7. 시스템 안정성 모니터링](#7-시스템-안정성-모니터링) / [8. 알림 및 대응 방안](#8-알림-및-대응-방안) / [9. 모니터링 도구별 데이터 수집 방식 비교](#9-모니터링-도구별-데이터-수집-방식-비교) |


---

## 1. CPU 사용률 모니터링

### 실시간 모니터링
```bash
# 기본 패키지
top 
```
![top_기본](../../98_image/resource-utilization-monitoring/top.png)

```bash
# 기본 패키지
top    # 실행한 뒤 t 두 번, m 두 번 누름
```
![top+tt,mm](../../98_image/resource-utilization-monitoring/top_tt_mm.png)

```bash
# 설치 필요
htop
```
![htop](../../98_image/resource-utilization-monitoring/htop.png)

```bash
# 설치 필요
bashtop
```
![bashtop](../../98_image/resource-utilization-monitoring/bashtop.png)

### 단축키
- top, htop 은  P (CPU 사용률 순서 정렬) M (memory 순서 정렬) 단축키가 있습니다.

```bash
# 응용 명령 방법
top -p $(pgrep -d',' game_server)

# CPU 코어별 사용률
mpstat -P ALL 1

# top, htop, bashtop 은 **실시간 현황**
# CPU 코어별 **기록** (10분 단위, sysstat 수집이 켜져 있어야 함)
sar -P ALL

# 게임 프로세스 CPU 사용률
ps -eo pid,ppid,cmd,%mem,%cpu --sort=-%cpu | head -10
```

### 임계값 설정
- **정상**: CPU 사용률 < 70%
- **주의**: CPU 사용률 70-85%
- **위험**: CPU 사용률 > 85%

[⬆ 목차로 돌아가기](#목차)

---

## 2. 메모리 사용률 모니터링

### 메모리 상태 확인
```bash
# 전체 메모리 사용률
free -h
cat /proc/meminfo

# 게임 서버 메모리 사용량
sudo pmap -x $(pgrep game_server)
ps aux --sort=-%mem | head -10
```

### 임계값 설정
- **정상**: 메모리 사용률 < 80%
- **주의**: 메모리 사용률 80-90%
- **위험**: 메모리 사용률 > 90%

[⬆ 목차로 돌아가기](#목차)

---

## 3. 디스크 I/O 모니터링

### 디스크 사용률 및 성능
```bash
# 디스크 사용률
df -h
du -sch /game/logs/* | sort -hr

# I/O 성능 모니터링
# 처음 출력되는 수치는 현재 상태가 아닌, 부팅 이후의 누적 평균
iostat -x 1

# 첫 출력부터 실시간 값만 보려면 -y 옵션 사용
iostat -xy 1

# I/O 성능 모니터링
sudo iotop -o

``` 
- 기록을 남겨야 하는 상황일 때 사용 (zabbix와 조합하여 모니터링 등)
![iostat -x 1 1](../../98_image/resource-utilization-monitoring/iostat_x_1_1.png)

### nmon ★★★
- 실시간 확인은 nmon 이 tui 환경으로 가시성이 조금 더 좋습니다. 

```bash
# 설치 필요 
nmon

# 진입 후 
d  
```
![nmon disk io](../../98_image/resource-utilization-monitoring/nmon_disk_io.png)



### 임계값 설정
- **정상**: 디스크 사용률 < 80%, I/O Wait < 10%
- **주의**: 디스크 사용률 80-90%, I/O Wait 10-20%
- **위험**: 디스크 사용률 > 90%, I/O Wait > 20%

[⬆ 목차로 돌아가기](#목차)

---

## 4. 네트워크 사용률 모니터링

### 네트워크 트래픽 확인
```bash
# 네트워크 인터페이스 통계
sudo iftop -i eth0
sudo nethogs
ss -tuln | grep :게임포트

# 대역폭 사용률
vnstat -i eth0
```

### bmon ★★★
- 실시간 확인은 bmon 이 tui 환경으로 가시성이 조금 더 좋습니다.

```bash
# 설치 필요
bmon
```
![bmon](../../98_image/resource-utilization-monitoring/bmon.png)

### 임계값 설정
- **정상**: 대역폭 사용률 < 70%
- **주의**: 대역폭 사용률 70-85%
- **위험**: 대역폭 사용률 > 85%

[⬆ 목차로 돌아가기](#목차)

---

## 5. 자동화 모니터링 스크립트

### 리소스 모니터링 스크립트
```bash
#!/bin/bash
# resource_monitor.sh
# 필요 패키지: sysstat(mpstat·iostat), bc. /var/log에 기록하므로 root로 실행

LOG_FILE="/var/log/game_resource.log"
TIMESTAMP=$(date '+%Y-%m-%d %H:%M:%S')

# CPU 사용률 (mpstat 사용, 실시간 1초 측정)
CPU_USAGE=$(LC_ALL=C mpstat 1 1 | awk '/Average/ {printf "%.1f", 100-$NF}')

# 메모리 사용률 (available 기반)
MEM_USAGE=$(LC_ALL=C free | grep Mem | awk '{printf("%.2f", (1 - $7/$2) * 100.0)}')

# 스왑 사용률
SWAP_USAGE=$(LC_ALL=C free | grep Swap | awk '{if($2>0) printf("%.2f", ($3/$2)*100.0); else print "0"}')

# 디스크 사용률
DISK_USAGE=$(df -h / | awk 'NR==2 {print $5}' | cut -d'%' -f1)

# I/O Wait
IO_WAIT=$(LC_ALL=C iostat -c 1 2 | awk '/^ /{val=$4} END{printf "%.1f", val}')

# Load Average (1분)
LOAD_AVG=$(cat /proc/loadavg | awk '{print $1}')
CPU_CORES=$(nproc)

# 로그 기록
echo "$TIMESTAMP CPU:${CPU_USAGE}% MEM:${MEM_USAGE}% SWAP:${SWAP_USAGE}% DISK:${DISK_USAGE}% IO_WAIT:${IO_WAIT}% LOAD:${LOAD_AVG}/${CPU_CORES}cores" >> $LOG_FILE

# 알림 조건
if (( $(echo "$CPU_USAGE > 85" | bc -l) )); then
    echo "ALERT: High CPU usage: ${CPU_USAGE}%"
fi

if (( $(echo "$MEM_USAGE > 90" | bc -l) )); then
    echo "ALERT: High Memory usage: ${MEM_USAGE}%"
fi

if (( $(echo "$SWAP_USAGE > 10" | bc -l) )); then
    echo "ALERT: Swap usage detected: ${SWAP_USAGE}%"
fi

if (( $(echo "$IO_WAIT > 20" | bc -l) )); then
    echo "ALERT: High I/O Wait: ${IO_WAIT}%"
fi
```

- `LC_ALL=C`는 `mpstat`·`iostat`·`free` 출력을 영어와 소수점 `.`로 고정합니다. 한국어 등 다른 locale에서는 `Average` 줄이 `평균값:`으로, `free`의 `Mem:`이 `메모리:`로 바뀌어 `awk`·`grep` 패턴이 맞지 않습니다(ko_KR.UTF-8에서 확인).

[⬆ 목차로 돌아가기](#목차)

---

## 6. 게임 서비스 특화 모니터링

### 게임 서버 성능 지표
```bash
# 동시 접속자 수
ss -Htn state established '( sport = :게임포트 )' | wc -l
# netstat(net-tools)는 새 배포판에 기본 설치되지 않는 경우가 많음

# 게임 프로세스 상태
systemctl status game-server
journalctl -u game-server -f

```

### 주요 모니터링 포인트
- **동시 접속자 수**: 서버 용량 대비 접속률
- **응답 지연시간**: < 100ms (정상), > 500ms (위험)
- **패킷 손실률**: < 1% (정상), > 5% (위험)
- **메모리 누수**: 지속적인 메모리 증가 패턴 감지

[⬆ 목차로 돌아가기](#목차)

---

## 7. 시스템 안정성 모니터링

### swappiness 설정 가이드
- 게임 서버에서 스왑 발생 시 디스크 I/O 레이턴시가 직접적으로 게임 응답 지연에 영향을 줍니다.
```bash
# 현재 설정 확인
cat /proc/sys/vm/swappiness

# 게임/DB 서버 권장값: 1~10
sudo sysctl vm.swappiness=10

# 영구 적용
echo "vm.swappiness=10" | sudo tee -a /etc/sysctl.d/99-tuning.conf
sudo sysctl -p /etc/sysctl.d/99-tuning.conf
```

| 서버 용도         | 권장 swappiness |
|-------------------|-----------------|
| DB 서버           | 1~10            |
| 게임 서버         | 1~10            |
| 일반 애플리케이션 | 10~30           |
| 리눅스 기본값     | 60 (과도함)     |

### OOM Killer 로그 확인
- 게임 서버가 갑자기 종료된 경우 OOM Killer에 의한 강제 종료 여부를 확인합니다.
```bash
# OOM Killer 발생 확인
sudo dmesg | grep -i oom
sudo journalctl -k | grep -i "out of memory"

# 특정 프로세스의 OOM 점수 확인 (높을수록 먼저 종료 대상이 됨)
# (pgrep이 PID를 여러 개 돌려줄 수 있으므로 PID마다 처리합니다. -x는 이름이 정확히 같은 프로세스만 고릅니다)
for pid in $(pgrep -x game_server); do echo "$pid $(cat /proc/$pid/oom_score)"; done

# 게임 서버 프로세스를 OOM Killer 대상에서 보호
for pid in $(pgrep -x game_server); do echo -1000 | sudo tee /proc/$pid/oom_score_adj; done
```

- `/proc/<PID>/oom_score_adj` 값은 프로세스가 재시작되면 사라집니다. systemd 서비스라면 유닛에 `OOMScoreAdjust=`를 둡니다.
- `-1000`은 그 프로세스를 OOM Killer 대상에서 완전히 뺍니다. 메모리가 새는 프로세스에 주면 sshd 같은 다른 프로세스가 대신 종료될 수 있으므로 `-500`처럼 낮추는 정도부터 검토합니다.
- `/proc/$(pgrep 이름)/...` 형태는 `pgrep`이 PID를 여러 개 돌려주면 경로가 깨집니다. 위처럼 PID마다 반복하거나, 하나만 다루려면 `pgrep -o`(가장 오래된 프로세스) 등으로 고릅니다.

### 프로세스 File Descriptor 모니터링
- 게임 서버는 동시 접속자 수만큼 소켓 FD를 사용하므로 고갈에 주의해야 합니다.
```bash
# 게임 서버 프로세스의 FD 사용 현황 (PID마다)
for pid in $(pgrep -x game_server); do echo "$pid $(sudo ls /proc/$pid/fd | wc -l)"; done

# 프로세스별 FD 제한 확인
for pid in $(pgrep -x game_server); do echo "$pid $(grep 'open files' /proc/$pid/limits)"; done

# 시스템 전체 FD 사용 현황
cat /proc/sys/fs/file-nr
# 출력: 사용중 | 할당후미사용 | 최댓값
```

### TCP 커넥션 상태 분포
- TIME_WAIT 폭증, CLOSE_WAIT 누적 등 비정상 커넥션 상태를 감지합니다.
```bash
# TCP 상태별 카운트
ss -tan | awk 'NR>1 {print $1}' | sort | uniq -c | sort -rn

# TIME_WAIT 가 많으면 커널 파라미터 튜닝 검토
# CLOSE_WAIT 가 많으면 애플리케이션에서 소켓을 제대로 닫지 않는 것
```

| TCP 상태    | 정상 기준              | 비정상 시 원인                  |
|-------------|------------------------|---------------------------------|
| ESTABLISHED | 동접자 수와 비례       | -                               |
| TIME_WAIT   | 전체 커넥션의 20% 이하 | 짧은 커넥션 반복, 튜닝 필요     |
| CLOSE_WAIT  | 거의 0에 가까워야 함   | 애플리케이션 소켓 미해제 (버그) |

[⬆ 목차로 돌아가기](#목차)

---

## 8. 알림 및 대응 방안
- 서버를 하나씩 확인하기 어려우므로 Zabbix·Grafana 같은 중앙 모니터링 도구로 수집과 알림을 구성합니다.

### 대응 방안
- **CPU 과부하**: 프로세스 우선순위 조정, 스케일 아웃
- **메모리 부족**: 캐시 정리, 메모리 증설
- **디스크 포화**: 로그 정리, 스토리지 확장
- **네트워크 병목**: 트래픽 분산, 대역폭 증설

[⬆ 목차로 돌아가기](#목차)

---

## 9. 모니터링 도구별 데이터 수집 방식 비교

### 수집 방식 차이
- **sar**: 구간 평균값 (수집 간격 동안의 `/proc/stat` 등 누적 카운터 델타 계산)
- **zabbix**: 아이템마다 다름. `vm.memory.size` 같은 값은 수집 시점 값(스냅샷), `system.cpu.util`은 최근 1분 평균(기본 `avg1`), `net.if.in`에 Change per second 전처리를 쓰면 직전 수집 이후 구간의 초당 평균입니다. 아래 그림과 표의 zabbix는 수집 시점 값 아이템 기준입니다.

```
CPU: 30% 30% 30% 95% 95% 95% 30% 30% 30% 30%
     ^                                      ^
   10:00                                  10:10

sar    → 49.5% (구간 평균, 실제 부하를 반영)
zabbix → 30% (10:00에 수집했다면) 또는 95% (10:03에 수집했다면)
```

### 도구별 비교

| 항목           | sar (구간 평균)       | zabbix (시점 값 아이템)    |
|----------------|-----------------------|----------------------------|
| 수집 방식      | 구간 전체 평균        | 수집 시점 값               |
| 기본 수집 간격 | 10분                  | 설정에 따라 (1분/3분/5분)  |
| 구간 전체 부하 | ✅ 정확               | ❌ 수집 순간만 반영        |
| 순간 피크 감지 | ❌ 평균에 희석        | ✅ 수집 시점에 걸리면 감지 |
| 실제 체감 반영 | ✅ 더 가까움          | ❌ 수집 타이밍에 의존      |
| 주 용도        | 사후 분석/트렌드 확인 | 실시간 알림/모니터링       |

### 권장 운영 방식
- **실시간 알림**: zabbix (수집 간격을 짧게 설정)
- **사후 분석**: sar (구간 평균으로 전반적 부하 추이 파악)
- 둘 다 병행하는 것이 가장 효과적입니다.

### 참고
- zabbix agent의 `system.cpu.util` 아이템은 `/proc/stat` 델타로 계산한 평균을 반환하며, 기본 mode는 최근 1분 평균(`avg1`, 그 밖에 `avg5`·`avg15`)입니다. 수집 간격이 1분보다 길면 직전 수집~현재 수집 구간 전체가 아니라 마지막 1분(또는 지정한 5분·15분)만 반영되므로, 구간 전체 평균이 필요하면 mode와 수집 간격을 맞춥니다.
- sar에서 높은 수치가 기록되었다면 해당 구간 동안 지속적으로 부하가 높았다는 의미이므로, 스냅샷 대비 더 심각한 상황일 수 있습니다.


---

## 참고 자료

- Linux man pages: [man7.org](https://man7.org/linux/man-pages/) — ★★★☆☆
- Zabbix agent item keys (`system.cpu.util`·`net.if.in`·`vm.memory.size`): [zabbix.com/documentation](https://www.zabbix.com/documentation/current/en/manual/config/items/itemtypes/zabbix_agent) — ★★★☆☆
- Brendan Gregg - Linux Performance: [brendangregg.com](https://www.brendangregg.com/linuxperf.html) — ★★☆☆☆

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
