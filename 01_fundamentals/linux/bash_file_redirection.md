# Bash File Input/Output Redirections
<!-- reference: _reference/linux_kernel_official_notes.md, _reference/bash_shell_official_notes.md -->

## 목차

| 섹션                                                                                                                         |
|------------------------------------------------------------------------------------------------------------------------------|
| [1. 개요](#1-개요) / [2. File Descriptor 기본](#2-file-descriptor-기본) / [3. Output Redirection](#3-output-redirection)     |
| [4. Input Redirection](#4-input-redirection) / [5. 조합 패턴](#5-조합-패턴) / [6. Crontab 리다이렉션](#6-crontab-리다이렉션) |
| [7. 실무 예시](#7-실무-예시)                                                                                                 |

---

## 1. 개요

Bash에서 모든 프로세스는 File Descriptor(FD)를 통해 입출력을 처리합니다.
Redirection은 이 FD의 방향을 변경하여 파일, 파이프, 또는 다른 FD로 연결합니다.

---

## 2. File Descriptor 기본

| FD | 이름   | 풀 네임         | 기본 방향         | 용도      |
|----|--------|-----------------|-------------------|-----------|
| 0  | stdin  | Standard Input  | 키보드 → 프로세스 | 입력      |
| 1  | stdout | Standard Output | 프로세스 → 터미널 | 일반 출력 |
| 2  | stderr | Standard Error  | 프로세스 → 터미널 | 오류 출력 |

```
                ┌──────────────┐             
  keyboard ───> │ 0 (stdin)    │             
                │              │             
                │   Process    │             
                │              │             
                │ 1 (stdout) ──┼───> terminal
                │ 2 (stderr) ──┼───> terminal
                └──────────────┘             
```

---

## 3. Output Redirection

### `>` — stdout을 파일로 (덮어쓰기)

```bash
command > file.txt
```

```
                ┌──────────────┐                          
  keyboard ───> │ 0 (stdin)    │                          
                │              │                          
                │   Process    │                          
                │              │                          
                │ 1 (stdout) ──┼───> file.txt  (overwrite)
                │ 2 (stderr) ──┼───> terminal             
                └──────────────┘                          
```

### `>>` — stdout을 파일로 (추가)

```bash
command >> file.txt
```

```
                ┌──────────────┐                       
  keyboard ───> │ 0 (stdin)    │                       
                │              │                       
                │   Process    │                       
                │              │                       
                │ 1 (stdout) ──┼───> file.txt  (append)
                │ 2 (stderr) ──┼───> terminal          
                └──────────────┘                       
                                                       
  file.txt state:                                      
  before: [line1][line2]                               
  after:  [line1][line2][new output]                   
```

### `noclobber` — 덮어쓰기 방지

```bash
set -o noclobber
echo "test" > file.txt        # file.txt 이미 존재하면 에러
echo "test" >| file.txt       # noclobber 무시하고 강제 덮어쓰기
set +o noclobber              # 해제
```

### `2>` — stderr을 파일로

```bash
command 2> error.log
```

```
                ┌──────────────┐              
  keyboard ───> │ 0 (stdin)    │              
                │              │              
                │   Process    │              
                │              │              
                │ 1 (stdout) ──┼───> terminal 
                │ 2 (stderr) ──┼───> error.log
                └──────────────┘              
```

### `2>&1` — stderr을 stdout과 같은 곳으로

`&`는 **"다음 숫자를 파일명이 아닌 FD 번호로 해석하라"** 는 의미입니다.

```
2  >  &  1                                        
│  │  │  │                                        
│  │  │  └── FD number 1 (stdout)                 
│  │  └───── next number is an FD, not a file name
│  └──────── redirect operator                    
└─────────── FD to redirect (stderr)              
```

`&` 없으면 `1`은 FD가 아닌 파일명 `"1"`로 해석됩니다:

```bash
command 2> 1     # "1" 이라는 파일 생성 (FD 1이 아님)
command 2>&1     # FD 1(stdout)이 가리키는 곳으로 연결
```

```bash
command > output.log 2>&1
```

```
                ┌──────────────┐                                             
  keyboard ───> │ 0 (stdin)    │                                             
                │              │                                             
                │   Process    │                                             
                │              │                                             
                │ 1 (stdout) ──┼───> output.log                              
                │ 2 (stderr) ──┼──┘                                          
                └──────────────┘                                             
                                    2>&1 = "redirect FD2 to where FD1 points"
```

🟡 순서가 중요합니다:

```bash
# ✅ 올바른 순서: stdout을 파일로 → stderr을 stdout으로
command > file.log 2>&1

# ❌ 잘못된 순서: stderr을 stdout(터미널)으로 → stdout을 파일로
command 2>&1 > file.log    # stderr은 여전히 터미널로 출력
```

순서별 동작 다이어그램:

```
# command > file.log 2>&1 (correct order)

  Step 1: > file.log       Step 2: 2>&1
  FD1 ───> file.log        FD2 ───> (where FD1 points) ───> file.log

  Result:
  FD1 ───> file.log
  FD2 ───> file.log


# command 2>&1 > file.log (wrong order)

  Step 1: 2>&1             Step 2: > file.log
  FD2 ───> (FD1 = terminal)   FD1 ───> file.log

  Result:
  FD1 ───> file.log
  FD2 ───> terminal        <- stderr does not go to the file
```

### `&>` — stdout + stderr 모두 파일로 (bash 전용 단축)

```bash
command &> output.log       # > output.log 2>&1 과 동일
command &>> output.log      # bash 4.0+, >> output.log 2>&1 과 동일 (append)
```

🟡 POSIX sh에서는 사용 불가. dash 같은 sh는 오류 없이 `command &`(백그라운드 실행)와 `> output.log`(빈 파일 생성)로 해석하므로 출력이 파일에 남지 않습니다. 이식성이 필요하면 `> file 2>&1` 사용.

### `/dev/null`, `/dev/zero`, `/dev/urandom`

| 장치           | 용도                           |
|----------------|--------------------------------|
| `/dev/null`    | 블랙홀 (쓰면 버림, 읽으면 EOF) |
| `/dev/zero`    | 무한 null 바이트 출력          |
| `/dev/urandom` | 무한 랜덤 바이트 출력          |

```bash
# 출력 버리기
command > /dev/null 2>&1    # stdout + stderr 모두 버림
command &> /dev/null        # 동일 (bash 단축)

# 파일 비우기 (0바이트)
> file.txt                  # 가장 간단
cat /dev/null > file.txt    # 동일

# 1GB 더미 파일 생성
dd if=/dev/zero of=dummy bs=1M count=1024

# 랜덤 문자열 생성
tr -dc 'a-zA-Z0-9' < /dev/urandom | head -c 32
```

---

## 4. Input Redirection

### `<` — 파일을 stdin으로

```bash
command < input.txt
```

```
                ┌──────────────┐             
  input.txt ──> │ 0 (stdin)    │             
                │              │             
                │   Process    │             
                │              │             
                │ 1 (stdout) ──┼───> terminal
                │ 2 (stderr) ──┼───> terminal
                └──────────────┘             
```

### `<<` — Here Document

여러 줄 텍스트를 stdin으로 전달합니다. 구분자(delimiter)가 단독으로 나오는 줄까지를 입력으로 사용합니다.

```bash
cat << EOF
line 1
line 2
EOF
```

```
  "EOF" 구분자 사이 내용
  ──────────────────────> stdin → cat → terminal
```

**변수 치환:**

```bash
NAME="server01"
cat << EOF
hostname: ${NAME}
date: $(date +%Y-%m-%d)
EOF
# → hostname: server01
#   date: 2026-05-21
```

**변수 치환 비활성화 (`'EOF'` 또는 `\EOF`):**

```bash
cat << 'EOF'
hostname: ${NAME}    # 치환 안 됨, 그대로 출력
EOF
```

**들여쓰기 탭 제거 (`<<-`):**

```bash
if true; then
	cat <<- EOF
		들여쓰기 탭 제거됨 (탭 문자만, 스페이스는 유지)
	EOF
fi
```

**파일 생성 패턴 (실무):**

```bash
# 파일로 직접 저장
cat << EOF > /etc/nginx/conf.d/app.conf
server {
    listen 80;
    server_name example.com;
}
EOF

# tee로 root 권한 파일 생성 (기존 /etc/hosts 전체를 덮어씀, 추가만 하려면 tee -a)
cat << EOF | sudo tee /etc/hosts > /dev/null
127.0.0.1 localhost
192.168.1.1 server01
EOF
```

### `<<<` — Here String

문자열을 직접 stdin으로 전달합니다. 파이프 없이 단일 명령어에 문자열 입력 시 사용합니다.

```bash
grep "pattern" <<< "search in this string"

# 단어 수 세기
wc -w <<< "hello world foo"       # → 3

# base64 인코딩
base64 <<< "hello"                 # → aGVsbG8K

# 변수 내용을 stdin으로
data="192.168.1.1 server01"
awk '{print $2}' <<< "${data}"    # → server01
```

---

## 5. 조합 패턴

### `exec` — 현재 쉘의 FD 변경

```bash
exec >> /var/log/script.log 2>&1
# 이후 모든 stdout/stderr이 로그 파일로
echo "이 메시지는 파일로"
```

```
  exec 실행 전:                    exec 실행 후:
  FD1 ───> terminal                FD1 ───> /var/log/script.log
  FD2 ───> terminal                FD2 ───> /var/log/script.log
```

**터미널로 복원 (종료 방법):**

`exec`로 변경한 FD는 명시적으로 복원하거나 쉘을 종료해야 원래 상태로 돌아옵니다.

```bash
# 방법 1: 미리 백업 후 복원
exec 3>&1 4>&2              # 원래 stdout/stderr 백업
exec >> /var/log/script.log 2>&1

echo "파일로 출력"

exec 1>&3 2>&4              # 터미널로 복원
exec 3>&- 4>&-              # 백업 FD 닫기

echo "터미널로 출력"

# 방법 2: /dev/tty 로 직접 복원 (백업 없이)
exec >> /var/log/script.log 2>&1

echo "파일로 출력"

exec > /dev/tty 2>&1        # 터미널로 복원 (/dev/tty = 현재 터미널)

echo "터미널로 출력"

# 방법 3: 스크립트 전체에 적용 (복원 불필요)
# 스크립트 종료 시 자동으로 FD 닫힘
exec >> /var/log/script.log 2>&1
# ... 이후 모든 출력이 파일로 ...
```

🟡 `exec`로 변경한 FD는 **현재 쉘 세션 전체**에 영향을 줍니다. 스크립트 내에서만 사용하거나, 서브쉘 `( )`로 범위를 제한하는 것이 안전합니다.

```bash
# 서브쉘로 범위 제한
(
    exec >> /var/log/script.log 2>&1
    echo "파일로 출력"
)   # 서브쉘 종료 시 자동 복원
echo "터미널로 출력"
```

### FD 복제 및 복원

FD 0/1/2는 시스템 예약 FD이고, **FD 3 이상은 사용자가 자유롭게 사용할 수 있는 FD**입니다.

```
FD 0 — stdin   (시스템 예약)
FD 1 — stdout  (시스템 예약)
FD 2 — stderr  (시스템 예약)
FD 3 — 사용자 정의 (비어있음, 필요할 때 열어서 사용)
FD 4, 5, ... — 사용자 정의
```

FD3을 쓰는 이유는 stdout(FD1)을 파일로 바꾸기 전에 원래 터미널을 백업해두기 위해서입니다.
FD3이 아니어도 되며, 3 이상 아무 번호나 사용 가능합니다. 관례적으로 3부터 씁니다.

**FD 최대 번호:**

```bash
ulimit -n          # 프로세스당 최대 FD 수 (기본 1024)
                   # → FD 0 ~ 1023 사용 가능
```

| 환경                | 기본값                                                                               |
|---------------------|--------------------------------------------------------------------------------------|
| 일반 Linux 프로세스 | 1024 (soft limit)                                                                    |
| 서버 최적화 환경    | 65536 ~ 1048576                                                                      |
| 시스템 전체         | `/proc/sys/fs/file-max` (커널은 메모리 비례, systemd 240+는 부팅 때 최댓값으로 올림) |

실무에서는 FD 3~9 정도만 사용합니다. 번호가 클수록 파일/소켓 등 다른 용도로 이미 사용 중인 번호와 충돌할 수 있습니다.

현재 열린 FD 확인:

```bash
ls -la /proc/$$/fd
# 0 → /dev/pts/0  (터미널)
# 1 → /dev/pts/0
# 2 → /dev/pts/0
# 3 → (없음, 기본 상태)
```

```bash
exec 3>&1              # FD3에 원래 stdout 백업
exec > /tmp/out.log    # stdout을 파일로 변경
echo "파일로 출력"
exec 1>&3              # stdout 복원
exec 3>&-              # FD3 닫기
echo "터미널로 출력"
```

```
  Step 1: exec 3>&1        FD3 ───> terminal (backup)
  Step 2: exec > file      FD1 ───> file
  Step 3: exec 1>&3        FD1 ───> terminal (restore)
  Step 4: exec 3>&-        FD3 closed
```

1단계에서 터미널을 FD3에 백업하고, 3단계에서 FD1을 복원합니다. 4단계의 `3>&-`는 FD3을 닫습니다. 열린 FD는 명시적으로 닫아야 누수를 막을 수 있습니다.

### 파이프 + Redirection

파이프(`|`)는 왼쪽 명령어의 **stdout(FD1)만** 오른쪽 명령어의 stdin으로 연결합니다.
stderr(FD2)는 파이프를 통과하지 않고 터미널로 출력됩니다.

```
  ┌─────────┐              ┌─────────┐                         
  │ command │              │  grep   │                         
  │         │              │         │                         
  │ FD1 ────┼───pipe──────>│ FD0     │  stdout only            
  │ FD2 ────┼──────────────┼─────────┼──> terminal  (not piped)
  └─────────┘              └─────────┘                         
```

stderr도 파이프로 전달하려면 `2>&1`로 FD2를 FD1에 합쳐야 합니다:

```bash
command 2>&1 | grep "error"    # stderr도 파이프로 전달
command |& grep "error"        # 동일 (bash 4.0+ 단축)
```

```
  ┌─────────┐              ┌─────────┐                      
  │ command │              │  grep   │                      
  │         │              │         │                      
  │ FD1 ────┼──┐           │         │                      
  │ FD2 ────┼──┴──pipe────>│ FD0     │  stdout + stderr both
  └─────────┘  2>&1        └─────────┘                      
```

**파이프와 `$?` (exit code):**

파이프에서 `$?`는 **마지막 명령어**의 exit code입니다.

```bash
false | true
echo $?    # → 0 (true의 exit code, false 실패는 무시됨)

# 파이프 전체 exit code 확인
false | true
echo "${PIPESTATUS[@]}"    # → 1 0  (각 명령어 exit code)
```

**`pipefail` 옵션:**

```bash
set -o pipefail    # 파이프 중 하나라도 실패하면 전체 실패로 처리
false | true
echo $?            # → 1 (pipefail 없으면 0)
```

### `>(...)` — Process Substitution + tee (화면 + 파일 동시 출력)

`exec >> LOG 2>&1`은 파일에만 저장되어 화면 출력이 없습니다.
`>(tee -a LOG)`를 사용하면 파일 저장과 터미널 출력을 동시에 할 수 있습니다.

```bash
exec > >(tee -a "${LOG_FILE_01}") 2>&1
```

```
                ┌──────────────┐                                            
  keyboard ───> │ 0 (stdin)    │                                            
                │              │                                            
                │   Process    │                                            
                │              │     ┌─────────────┐                        
                │ 1 (stdout) ──┼────>│ tee -a log  ├──> LOG_FILE_01 (file)  
                │              │  │  │             ├──> terminal    (screen)
                │ 2 (stderr) ──┼──┘  └─────────────┘                        
                └──────────────┘                                            
                         2>&1 = stderr also to tee                          
```

| 패턴                             | 파일 저장 | 터미널 출력 |
|----------------------------------|-----------|-------------|
| `exec >> "${LOG}" 2>&1`          | ✅        | ❌          |
| `exec > >(tee -a "${LOG}") 2>&1` | ✅        | ✅          |

**`>(...)` 동작 원리:**

`tee`를 별도 프로세스로 실행하고 그 stdin을 받는 임시 FD(`/dev/fd/63` 등)를 생성합니다.
`>` 뒤에 파일 대신 프로세스를 연결하는 Process Substitution입니다.

**버퍼 문제와 `wait`:**

`tee`는 별도 프로세스로 실행되므로 스크립트 종료 시 버퍼가 flush되기 전에 종료될 수 있습니다.

```bash
# ❌ 마지막 출력이 잘릴 수 있음
exec > >(tee -a "${LOG_FILE_01}") 2>&1
echo "마지막 줄"
# 스크립트 종료 → tee가 flush 전에 종료될 수 있음

# ✅ tee로 가는 FD를 닫은 뒤 wait로 tee 완료 보장
exec 3>&1 4>&2      # 원래 stdout/stderr 백업
exec > >(tee -a "${LOG_FILE_01}") 2>&1
TEE_PID=$!          # 마지막 프로세스 치환(tee) PID 저장 (bash 4.4+)
# ... 작업 ...
exec 1>&3 2>&4 3>&- 4>&-   # FD를 복원해 tee에 EOF 전달 (생략하면 wait가 끝나지 않음)
wait "${TEE_PID}"   # tee가 모든 출력을 flush할 때까지 대기
```

**`wait` 명령어:**

| 사용법     | 동작                                         |
|------------|----------------------------------------------|
| `wait`     | 현재 쉘의 모든 백그라운드 프로세스 완료 대기 |
| `wait PID` | 특정 PID 프로세스 완료 대기                  |
| `wait $!`  | 마지막 백그라운드 프로세스 대기              |


---

## 6. Crontab 리다이렉션

### 기본 형식

```
min hour day month weekday command
```

### 출력 처리 패턴

```bash
# 모든 출력 버리기 (가장 흔함)
0 3 * * * /usr/local/bin/backup.sh > /dev/null 2>&1

# 에러만 메일로 받기 (stdout만 버림)
0 3 * * * /usr/local/bin/backup.sh > /dev/null

# 로그 파일에 기록 (덮어쓰기)
0 3 * * * /usr/local/bin/backup.sh > /var/log/backup.log 2>&1

# 로그 파일에 추가 (append)
*/10 * * * * /usr/local/bin/monitor.sh >> /var/log/monitor.log 2>&1

# stdout/stderr 분리
0 4 * * * /usr/local/bin/deploy.sh >> /var/log/deploy.log 2>> /var/log/deploy_error.log

# 날짜별 로그
0 3 * * * /usr/local/bin/backup.sh >> /var/log/backup_$(date +\%Y\%m\%d).log 2>&1
```

🟡 crontab에서 `%`는 개행으로 해석되므로 `\%`로 이스케이프 필요.

### 출력을 안 버리면?

cron은 명령의 stdout/stderr 출력이 있으면 `MAILTO`에 설정된 주소로 메일을 보냅니다. 미설정 시 crontab 소유자에게 발송합니다.

```bash
# 메일 수신 설정
MAILTO="admin@example.com"
0 3 * * * /usr/local/bin/backup.sh

# 메일 비활성화
MAILTO=""
0 3 * * * /usr/local/bin/backup.sh
```

---

## 7. 실무 예시

### 로그 파일에 stdout/stderr 모두 기록

```bash
LOG_FILE="/var/log/deploy.log"
exec >> "${LOG_FILE}" 2>&1
echo "deploy start"       # 파일로
ls /nonexist 2>&1         # 에러도 파일로
```

### 오류만 별도 파일로 분리

```bash
command > stdout.log 2> stderr.log
```

### 화면 출력 + 파일 동시 기록 (tee)

```bash
command 2>&1 | tee output.log          # 화면 + 파일
command 2>&1 | tee -a output.log       # 화면 + 파일 (추가)
```

### /dev/null 활용

```bash
# 성공 여부만 확인 (출력 불필요)
if command > /dev/null 2>&1; then
    echo "success"
fi

# stderr만 버리기
command 2>/dev/null
```

### 스크립트 전체 로깅 패턴

```bash
#!/bin/bash
LOG="/var/log/$(basename "$0" .sh).log"
exec >> "${LOG}" 2>&1

echo "$(date) script start"
apt-get update -qq
echo "$(date) script end"
```

---

## 참고 자료

- Bash One-Liners Explained Part III: [catonmat.net](https://catonmat.net/bash-one-liners-explained-part-three) — ★★☆☆☆
- Bash Manual — Redirections: [gnu.org](https://www.gnu.org/software/bash/manual/html_node/Redirections.html) — ★★★☆☆
- Advanced Bash-Scripting Guide: [tldp.org](https://tldp.org/LDP/abs/html/io-redirection.html) — ★★☆☆☆

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-05-21

**마지막 업데이트**: 2026-12-21

© 2026 siasia86. Licensed under CC BY 4.0.
