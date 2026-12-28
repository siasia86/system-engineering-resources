# rsync 가이드: 옵션과 조합

<!-- reference: _reference/rsync_official_notes.md -->

rsync 옵션을 뜻별로 정리하고, 상황별 조합과 lsyncd 연동 설정을 안내합니다. 동작 원리는 [rsync 개념](rsync_concepts.md), 계정 제한·daemon·TLS 설정은 [rsync 보안·튜닝](../../04_security/hardening/rsync_security_tuning_guide.md)을 봅니다.

대상 버전: 옵션 동작은 rsync 3.2.8의 설명서와 로컬 실행으로 확인했습니다(2026-12-28). 최신 안정판은 3.5.2입니다. lsyncd 설정은 2.3.1의 설명서·소스를 확인했고 **실행 시험은 하지 않았습니다**. 예시의 `192.0.2.x`와 계정·경로는 문서용 값입니다.

## 목차

| 섹션                                                                                                                                 |
|--------------------------------------------------------------------------------------------------------------------------------------|
| [1. 실행 전 원칙](#1-실행-전-원칙) / [2. 옵션 설명](#2-옵션-설명) / [3. 상황별 조합](#3-상황별-조합)                                 |
| [4. 필터 규칙](#4-필터-규칙) / [5. 부하 줄이기와 동시 실행 제한](#5-부하-줄이기와-동시-실행-제한) / [6. lsyncd 연동](#6-lsyncd-연동) |
| [7. 종료 코드와 문제 해결](#7-종료-코드와-문제-해결) / [참고 자료](#참고-자료)                                                       |

## 1. 실행 전 원칙

1. 원본 끝의 `/`를 확인합니다. `src/`는 내용, `src`는 디렉터리 자체입니다.
2. 처음 쓰는 조합은 `-n -i`(실제로 바꾸지 않고 변경 목록만 출력)로 먼저 봅니다.
3. `--delete`가 있으면 목록의 `*deleting` 줄을 확인한 뒤 실행합니다.

```bash
rsync -a -n -i /srv/app/ backup@192.0.2.10:/srv/backup/app/
```

```text
>f+++++++++ app/new          # 새 파일 전송
>f..t...... logs/x.log       # 수정 시각이 달라 갱신
>fc........ app/a.conf       # checksum이 다름 (-c 사용 시)
*deleting   extra.txt        # 대상에서 삭제
```

첫 글자는 처리 종류(`<` 보냄, `>` 받음, `c` 생성, `h` hard link, `.` 속성만), 둘째 글자는 파일 종류(`f` 파일, `d` 디렉터리, `L` symlink)입니다. 뒤 글자는 달라진 속성입니다(`c` checksum, `s` 크기, `t` 시각, `p` 권한, `o` 소유자, `g` 그룹).

[⬆ 목차로 돌아가기](#목차)

## 2. 옵션 설명

### 복사 범위와 속성

| 옵션                 | 설명                                        | 주의                                    |
|----------------------|---------------------------------------------|-----------------------------------------|
| `-a`, `--archive`    | `-rlptgoD` 묶음. 대부분의 복사에 시작점     | `-H`·`-A`·`-X`는 따로                   |
| `-r`                 | 하위 디렉터리 포함                          | `--files-from` 사용 시 `-a`와 별도 필요 |
| `-H`                 | hard link 유지                              | 파일이 많으면 메모리 사용 증가          |
| `-A`, `-X`           | ACL, 확장 속성 보존                         | 양쪽 파일시스템 지원 필요               |
| `-x`                 | 다른 파일시스템으로 넘어가지 않음           | 마운트된 디렉터리 안은 복사 안 됨       |
| `-S`, `--sparse`     | sparse 파일의 빈 영역을 보존                | VM 디스크 이미지에서 확인               |
| `-L`, `--copy-links` | symlink 대신 가리키는 파일을 복사           | 복사 범위 밖의 파일이 들어올 수 있음    |
| `--numeric-ids`      | 이름 대신 UID·GID 숫자 유지                 | 양쪽 계정 체계가 다를 때                |
| `--chmod=D750,F640`  | 대상의 권한을 지정(`D` 디렉터리, `F` 파일)  | 원본 권한과 다르게 둘 때                |
| `--chown=user:group` | 대상의 소유자·그룹 지정                     | 소유자 변경은 수신 쪽 root 필요         |
| `-R`, `--relative`   | 원본 경로 구조를 재현                       | `/./`로 시작 지점 지정                  |
| `--mkpath`           | 대상의 없는 상위 디렉터리를 만듦(3.2.3부터) | 없으면 exit 11                          |

### 비교 방식

| 옵션                | 설명                           | 주의                                  |
|---------------------|--------------------------------|---------------------------------------|
| (기본)              | 크기와 수정 시각 비교          | 내용만 다른 경우 놓칠 수 있음         |
| `-c`, `--checksum`  | 전체 checksum 비교             | 디스크 읽기가 크게 늘어남             |
| `--size-only`       | 크기만 비교                    | 크기가 같은 변경은 놓침               |
| `-u`, `--update`    | 대상이 더 새로우면 건너뜀      | 시계가 다른 장비 간에는 판단이 어긋남 |
| `--ignore-existing` | 대상에 있는 파일은 손대지 않음 | 새 파일만 추가                        |
| `--existing`        | 대상에 있는 파일만 갱신        | 새 파일은 만들지 않음                 |
| `--modify-window=N` | 시각 차이를 N초까지 같게 봄    | FAT 계열은 `--modify-window=1`        |

### 삭제와 보존

| 옵션                    | 설명                                | 주의                                       |
|-------------------------|-------------------------------------|--------------------------------------------|
| `--delete`              | 원본에 없는 대상 파일 삭제          | 원본이 비어 있으면 전부 삭제               |
| `--delete-delay`        | 전송 중 찾아 두고 끝난 뒤 삭제      | 갱신과 삭제 시점을 가깝게 둘 때            |
| `--delete-after`        | 전송이 끝난 뒤 검사하고 삭제        | 전송이 중간에 실패하면 삭제 전에 끝남      |
| `--delete-excluded`     | 제외 규칙에 걸린 대상 파일도 삭제   | 보호하려던 파일이 지워질 수 있음           |
| `--max-delete=N`        | N개까지만 삭제하고 exit 25          | N개는 지워진 뒤 멈춤                       |
| `--ignore-errors`       | 읽기 오류가 있어도 삭제 진행        | 안전장치를 끄므로 평소에는 쓰지 않음       |
| `-b`, `--backup`        | 덮어쓰거나 지우기 전에 옛 파일 보관 | `--backup-dir` 없으면 같은 자리에 `~` 접미 |
| `--backup-dir=DIR`      | 옛 파일을 옮길 디렉터리             | 대상 밖 경로를 권장                        |
| `--link-dest=DIR`       | DIR과 같은 파일은 hard link         | 상대 경로는 **대상 디렉터리** 기준         |
| `--remove-source-files` | 전송한 원본 파일 삭제(이동)         | 디렉터리는 남음                            |

### 전송과 성능

| 옵션                    | 설명                                      | 주의                                           |
|-------------------------|-------------------------------------------|------------------------------------------------|
| `-z`, `--compress`      | 전송 중 압축                              | CPU를 씀. 빠른 LAN·이미 압축된 데이터에는 불리 |
| `--compress-choice=ALG` | `zstd`, `lz4`, `zlibx`, `zlib`, `none`    | 양쪽 지원 필요(`rsync --version`)              |
| `--compress-level=N`    | 압축 수준. zstd 기본 3, zlib 기본 6       | 높일수록 CPU 증가                              |
| `--bwlimit=RATE`        | 전송 속도 제한. 단위 없으면 KiB/s         | `50m`은 초당 50 MiB                            |
| `-W`, `--whole-file`    | 델타 계산 없이 전체 전송                  | 로컬 복사는 이미 기본값                        |
| `--no-whole-file`       | 로컬 복사에서도 델타 전송                 | 보통 더 느림                                   |
| `--inplace`             | 대상 파일에 바로 씀                       | 중단 시 파일이 섞인 상태로 남음                |
| `--append-verify`       | 늘어난 뒷부분만 보내고 전체 checksum 확인 | 덧붙이기만 하는 파일 전용                      |
| `--fsync`               | 파일마다 디스크에 기록 확정               | 느려짐. 3.2.4부터                              |

`--skip-compress`는 현재 어떤 압축 방식도 파일별 수준 변경을 지원하지 않아 **효과가 없습니다**(rsync 설명서의 안내). 이미 압축된 데이터가 대부분이면 `-z`를 빼는 것이 확실합니다.

### 중단 대비와 노출 시점

| 옵션                | 중단됐을 때                                       | 용도                           |
|---------------------|---------------------------------------------------|--------------------------------|
| (기본)              | 받던 파일의 임시 조각을 버림                      | 작은 파일                      |
| `--partial`         | 받던 조각을 **대상 파일 이름으로** 남김           | 재실행하면 이어받음            |
| `--partial-dir=DIR` | 조각을 별도 디렉터리에 남김                       | 덜 받은 파일이 보이면 안 될 때 |
| `--delay-updates`   | 조각을 `.~tmp~`에 두고, 교체는 마지막에 몰아서 함 | 배포처럼 교체 시점을 모을 때   |
| `--timeout=SEC`     | 데이터가 SEC초 동안 없으면 종료(exit 30)          | 멈춘 연결 정리. 기본 0(무제한) |
| `--stop-after=MINS` | 지정 시간이 지나면 중지(3.2.3부터)                | 백업 허용 시간대 지키기        |

`-P`는 `--partial --progress`의 줄임입니다. 시험에서 6,000,000바이트 파일을 `--bwlimit=1m`으로 보내다 중단하면 기본 동작은 아무것도 남기지 않았고, `--partial`은 2,097,152바이트 조각을 `big`이라는 이름으로 남겼습니다.

### 출력과 원격

| 옵션                | 설명                       | 주의                                      |
|---------------------|----------------------------|-------------------------------------------|
| `-n`, `--dry-run`   | 실제로 바꾸지 않음         | 전송량 측정에는 쓸 수 없음                |
| `-i`                | 항목별 변경 내용 표시      | 1절의 표기                                |
| `-v`, `-h`          | 자세히, 사람이 읽는 단위   |                                           |
| `--stats`           | 끝난 뒤 전송 통계          |                                           |
| `--info=progress2`  | 전체 진행률 한 줄          | `--progress`는 파일마다 출력              |
| `--log-file=FILE`   | 로그 파일에 기록           | 파일 회전은 logrotate 등으로 따로         |
| `--out-format=FMT`  | 출력 형식 지정(`%i %n %l`) |                                           |
| `-e "ssh ..."`      | 원격 셸과 옵션 지정        | 포트는 `-e "ssh -p 2222"`                 |
| `--rsync-path=CMD`  | 원격에서 실행할 rsync 명령 | `sudo rsync`는 root 권한을 주는 것과 같음 |
| `--password-file=F` | daemon 인증 비밀번호 파일  | SSH 인증에는 쓰지 않음. 파일 권한 제한    |

[⬆ 목차로 돌아가기](#목차)

## 3. 상황별 조합

| 상황                 | 조합                                            |
|----------------------|-------------------------------------------------|
| 변경 내용 미리 보기  | `-a -n -i`                                      |
| 일반 서버 간 복사    | `-a --partial-dir=.rsync-partial --timeout=300` |
| 삭제까지 맞춤        | `-a --delete-delay --max-delete=100`            |
| 날짜별 스냅숏        | `-a --delete --link-dest=../latest`             |
| 바뀐 옛 파일 보관    | `-a --delete -b --backup-dir=...`               |
| 느린 회선            | `-a -z --compress-choice=zstd --bwlimit=10m`    |
| 빠른 LAN·로컬 디스크 | `-a` (압축 없음)                                |
| 시스템 디렉터리 이전 | `-aHAX -x --numeric-ids`                        |

### 원격 백업 (push와 pull)

```bash
rsync -a --partial-dir=.rsync-partial --timeout=300 \
    -e 'ssh -o BatchMode=yes -o StrictHostKeyChecking=yes' \
    /srv/app/ backup@192.0.2.10:/srv/backup/app/
```

```bash
rsync -a --partial-dir=.rsync-partial --timeout=300 \
    -e 'ssh -o BatchMode=yes -o StrictHostKeyChecking=yes' \
    backup@192.0.2.20:/srv/app/ /srv/backup/app/
```

`BatchMode=yes`는 비밀번호를 물으며 멈추는 대신 실패하게 합니다. 전용 키와 `rrsync` 제한은 [보안 가이드의 SSH 제한 전송](../../04_security/hardening/rsync_security_tuning_guide.md#3-ssh-제한-전송)을 따릅니다.

### 삭제까지 맞추는 미러

```bash
mountpoint -q /mnt/source && \
rsync -a --delete-delay --max-delete=100 -n -i /mnt/source/ /srv/mirror/
```

목록을 확인한 뒤 `-n`을 빼고 실행합니다. `mountpoint` 검사는 마운트가 빠져 빈 디렉터리를 원본으로 삼는 사고를 막습니다. 마운트 지점이 아닌 원본은 `test -e /srv/app/.sync-ok`처럼 표식 파일을 검사합니다.

### 날짜별 스냅숏

```bash
#!/bin/bash
set -euo pipefail
src=/srv/app/
base=/backup/app
today=$(date +%F_%H%M%S)

mkdir -p "$base"
rsync -a --delete --link-dest=../latest "$src" "$base/$today.partial/"
mv "$base/$today.partial" "$base/$today"
ln -sfn "$today" "$base/latest"
```

첫 실행은 `latest`가 없어 경고를 내고 전체를 복사합니다. 성공한 뒤에만 이름을 바꾸므로, 중간에 실패한 결과는 `.partial`로 남아 구분됩니다. 오래된 스냅숏 삭제는 보관 정책에 따라 별도로 합니다.

### 바뀐 옛 파일 보관

```bash
rsync -a --delete -b --backup-dir="/srv/backup/old/$(date +%F)" \
    /srv/app/ /srv/backup/current/
```

덮어쓰거나 지워지는 파일만 `old/날짜/`로 옮깁니다. 백업 디렉터리는 대상(`current/`) 밖에 둡니다.

### 대용량 파일과 불안정한 회선

```bash
for i in 1 2 3 4 5; do
    rsync -a --partial-dir=.rsync-partial --timeout=60 \
        /data/images/ backup@192.0.2.10:/data/images/ && break
    sleep 30
done
```

재실행하면 `.rsync-partial`의 조각을 바탕으로 이어받고, 성공하면 조각을 지웁니다. 5회 모두 실패했는지는 마지막 종료 코드로 확인해 알림에 연결합니다.

### 느린 회선(WAN)

```bash
rsync -a -z --compress-choice=zstd --bwlimit=10m --partial-dir=.rsync-partial \
    --info=progress2 /srv/logs/ backup@192.0.2.10:/srv/logs/
```

압축 효과는 텍스트·로그에서 크고, 이미지·동영상·압축 파일에서는 거의 없습니다. 같은 데이터로 `--stats`의 전송 바이트와 걸린 시간을 비교해 정합니다.

### 배포: 교체 시점 모으기

```bash
rsync -a --delete-delay --delay-updates /build/site/ /var/www/site/
```

파일 교체와 삭제를 마지막에 몰아서 합니다. 전체가 한 번에 바뀌는 것은 아니므로, 그런 보장이 필요하면 새 디렉터리에 복사한 뒤 symlink를 바꿉니다.

### 선택한 파일만

```bash
rsync -am --include='*/' --include='*.log' --exclude='*' /var/log/app/ /backup/log/
```

```bash
rsync -a -r --files-from=list.txt /srv/app/ /backup/app/
```

`--files-from`의 경로는 원본 기준 상대 경로입니다. 목록에 디렉터리가 있으면 `-a`만으로는 안을 복사하지 않으므로 `-r`을 따로 씁니다.

### 이동(원본 삭제)

```bash
rsync -a --remove-source-files /var/spool/export/ backup@192.0.2.10:/data/export/
find /var/spool/export -mindepth 1 -type d -empty -delete
```

쓰는 중인 파일이 있는 디렉터리에는 쓰지 않습니다. 다 만든 파일만 옮기도록 만드는 쪽에서 이름 규칙(`.tmp` 후 rename)을 둡니다.

[⬆ 목차로 돌아가기](#목차)

## 4. 필터 규칙

규칙은 **적은 순서대로** 검사하고 처음 맞는 규칙이 적용됩니다.

| 패턴        | 맞는 대상                                       |
|-------------|-------------------------------------------------|
| `*.log`     | 어느 깊이든 이름이 `.log`로 끝나는 것           |
| `logs/`     | 어느 깊이든 `logs` 디렉터리(안의 내용 포함)     |
| `/logs/`    | 전송 최상위의 `logs`만                          |
| `/logs/*`   | 최상위 `logs`의 내용. 빈 `logs` 디렉터리는 남음 |
| `/logs/***` | 최상위 `logs`와 그 내용 전부                    |
| `**/cache/` | `**`는 `/`를 포함해 여러 단계에 맞음            |

맨 앞의 `/`는 파일시스템 루트가 아니라 **전송의 최상위**를 뜻합니다.

특정 확장자만 고를 때는 순서가 중요합니다.

```text
--include='*/'      # 1. 디렉터리는 모두 들어가 본다
--include='*.log'   # 2. 원하는 파일
--exclude='*'       # 3. 나머지 제외
-m                  # 빈 디렉터리 제거
```

`--exclude='*'`를 먼저 쓰면 아무것도 복사되지 않습니다. 규칙이 많으면 파일로 둡니다.

```bash
rsync -a --exclude-from=/etc/rsync/exclude.txt /srv/app/ /backup/app/
```

[⬆ 목차로 돌아가기](#목차)

## 5. 부하 줄이기와 동시 실행 제한

운영 서버에서 백업이 서비스에 영향을 줄 때 조정합니다.

| 부담       | 조정                                                 |
|------------|------------------------------------------------------|
| CPU        | `-z`와 `-c`를 쓰지 않음, `nice`로 우선순위 낮춤      |
| 디스크 I/O | `ionice`로 낮춤(I/O 스케줄러가 지원할 때), `-c` 제외 |
| 네트워크   | `--bwlimit`                                          |
| 중복 실행  | `flock`으로 한 번에 하나만                           |

`rsync` 명령에는 동시 실행 수를 제한하는 옵션이 없습니다. cron·timer로 실행할 때 `flock`을 씁니다.

```bash
flock -n /run/lock/app-sync.lock \
    nice -n 19 ionice -c 3 \
    rsync -a --bwlimit=20m /srv/app/ backup@192.0.2.10:/srv/backup/app/
```

앞 실행이 끝나지 않았으면 `flock -n`은 바로 exit 1로 끝납니다. exit 1은 rsync의 사용법 오류와 겹치므로, 구분하려면 `-E 99`로 다른 코드를 지정합니다.

[⬆ 목차로 돌아가기](#목차)

## 6. lsyncd 연동

lsyncd는 파일 변경 이벤트를 모아 rsync를 실행합니다. `maxProcesses`와 `compress`는 rsync 명령 옵션이 아니라 lsyncd 설정입니다.

```lua
settings {
    logfile      = "/var/log/lsyncd/lsyncd.log",
    statusFile   = "/var/log/lsyncd/lsyncd.status",
    maxProcesses = 1,        -- sync 전체에서 동시에 도는 프로세스 수
}

sync {
    default.rsync,
    source = "/srv/app/",
    target = "backup@192.0.2.10:/srv/backup/app/",
    delay  = 15,             -- 이벤트를 모으는 시간(초)
    delete = false,          -- 기본값 true: 대상 파일을 지움
    exclude = { "*.tmp", ".rsync-partial/" },
    rsync = {
        archive  = true,
        compress = false,
        bwlimit  = 20480,    -- KiB/s
        rsh      = "ssh -o BatchMode=yes -o StrictHostKeyChecking=yes",
        _extra   = { "--partial-dir=.rsync-partial", "--timeout=300" },
    },
}
```

### 설정 설명

| 설정                    | 기본값         | 설명                                                         |
|-------------------------|----------------|--------------------------------------------------------------|
| `settings.maxProcesses` | 미확인         | 모든 `sync`를 합친 동시 프로세스 상한                        |
| `sync`의 `maxProcesses` | 1              | 그 `sync` 하나의 상한                                        |
| `delay`                 | 15(rsync 계열) | 이벤트를 모았다가 실행. 작을수록 빨리, 자주 실행             |
| `maxDelays`             | 1000           | 쌓인 이벤트가 이 수를 넘으면 `delay` 전에 실행               |
| `delete`                | `true`         | `true`·`false`·`'startup'`·`'running'`                       |
| `rsync.compress`        | 설정 안 함(끔) | `true`면 `-z`                                                |
| `rsync.archive`         | 설정 안 함(끔) | 기본은 `links`·`times`만. 권한·소유자 보존이 필요하면 `true` |
| `rsync._extra`          | 없음           | 전용 항목이 없는 옵션 전달. `partial`은 전용 항목이 없음     |

`delete` 값의 의미는 다음과 같습니다.

| 값          | 시작할 때 전체 동기화 | 실행 중 삭제 반영 |
|-------------|-----------------------|-------------------|
| `true`      | 여분 파일 삭제        | 삭제              |
| `false`     | 삭제 안 함            | 삭제 안 함        |
| `'startup'` | 여분 파일 삭제        | 삭제 안 함        |
| `'running'` | 삭제 안 함            | 삭제              |

### 질문이 많은 두 설정

| 설정               | 효과                        | 알아 둘 점                                                                                        |
|--------------------|-----------------------------|---------------------------------------------------------------------------------------------------|
| `maxProcesses = 1` | rsync를 한 번에 하나만 실행 | `sync` 하나면 이미 기본값. `sync`가 여러 개일 때 `settings`에 두면 전체를 하나로 묶음             |
| `compress = false` | 압축에 쓰는 CPU를 줄임      | lsyncd의 rsync 기본 설정에 압축은 없음. 적어 두면 의도가 드러남. 느린 회선이면 전송 시간이 늘어남 |

동시 실행을 1개로 묶으면 큰 파일 하나가 전송되는 동안 다음 변경은 기다립니다. 지연이 허용 범위인지 status 파일과 로그로 확인합니다.

### 주의

- **`delete` 기본값이 `true`입니다.** 생략하면 시작할 때 대상에만 있는 파일을 지웁니다. 처음에는 `false`로 두고 결과를 확인합니다.
- 실행 중 삭제에는 lsyncd가 `--ignore-errors`를 함께 붙입니다(2.3.1 소스). rsync의 읽기 오류 안전장치가 꺼집니다.
- 원본 마운트가 빠진 상태로 시작하면 빈 디렉터리를 기준으로 동기화합니다. 서비스 유닛에 마운트 의존성(`RequiresMountsFor=`)을 둡니다.
- 제외 규칙은 `sync`의 `exclude`·`excludeFrom`에 씁니다. lsyncd가 자체 include·exclude 규칙을 붙이므로 `_extra`에 필터를 넣지 않습니다.
- `default.rsyncssh`는 이름 변경을 원격 `mv`로 처리합니다. `maxProcesses`는 1이어야 합니다.

설정 시험은 빈 시험 대상에 대해 전면 실행으로 합니다. 설정 파일 경로는 배포판마다 다릅니다.

```bash
lsyncd -nodaemon /etc/lsyncd/lsyncd.conf.lua
```

[⬆ 목차로 돌아가기](#목차)

## 7. 종료 코드와 문제 해결

| 코드 | 의미                              | 먼저 볼 것                          |
|------|-----------------------------------|-------------------------------------|
| 0    | 성공                              |                                     |
| 1    | 문법·사용법 오류                  | 옵션 이름, 버전 지원 여부           |
| 2    | 프로토콜 비호환                   | 양쪽 버전                           |
| 5    | daemon 프로토콜 시작 실패         | module 이름, 인증, daemon 로그      |
| 10   | 소켓 I/O 오류                     | 방화벽, 포트, 연결 끊김             |
| 11   | 파일 I/O 오류                     | 디스크 여유, 대상 상위 디렉터리     |
| 12   | 프로토콜 데이터 흐름 오류         | SSH 접속 실패, 원격에 rsync 없음    |
| 20   | SIGINT·SIGUSR1 수신               | 누가 중지했는지                     |
| 23   | 일부 전송 실패                    | 권한, 없는 경로. 앞의 오류 메시지   |
| 24   | 전송 중 원본 파일이 사라짐        | 로그 회전·임시 파일. 정상일 수 있음 |
| 25   | `--max-delete` 한도에서 삭제 중지 | 삭제 대상이 왜 많은지               |
| 30   | 데이터 송수신 시간 초과           | 회선, `--timeout` 값                |
| 35   | daemon 연결 대기 시간 초과        | `--contimeout`, daemon 상태         |

| 증상                                 | 원인과 조치                                                       |
|--------------------------------------|-------------------------------------------------------------------|
| 매번 모든 파일을 다시 보냄           | `-t` 누락, 대상 파일시스템의 시각 정밀도. `-a`, `--modify-window` |
| 대상에 `src/src`처럼 한 단계 더 생김 | 원본 끝의 `/` 누락                                                |
| `--delete`인데 파일이 남음           | 원본을 `src/*`로 지정, 또는 제외 규칙에 걸림                      |
| `--link-dest`가 link하지 않음        | 상대 경로 기준, 권한·소유자 차이, 다른 파일시스템                 |
| SSH 접속은 되는데 exit 12            | 원격 셸 시작 파일이 출력을 냄, 원격에 rsync 없음                  |

[⬆ 목차로 돌아가기](#목차)

## 참고 자료

- [rsync 공식 참조 노트](../../_reference/rsync_official_notes.md)
- [rsync 개념](rsync_concepts.md)
- [rsync 보안·튜닝](../../04_security/hardening/rsync_security_tuning_guide.md)
- [백업 도구 비교](backup_tools_comparison.md)
- rsync Manual: [download.samba.org/pub/rsync/rsync.1](https://download.samba.org/pub/rsync/rsync.1) — ★★★☆☆
- lsyncd 설정 문서: [lsyncd.github.io/lsyncd](https://lsyncd.github.io/lsyncd/manual/config/layer4/) — ★★★☆☆
- lsyncd 소스: [github.com/lsyncd/lsyncd](https://github.com/lsyncd/lsyncd) — ★★★☆☆

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-12-28

**마지막 업데이트**: 2026-12-28

© 2026 siasia86. Licensed under CC BY 4.0.
