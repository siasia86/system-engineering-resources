# rsync 개념

<!-- reference: _reference/rsync_official_notes.md -->

rsync는 원본과 대상을 비교해 **달라진 파일, 달라진 부분만** 보내는 파일 동기화 도구입니다. 이 문서는 동작 원리와 판단 기준을 설명합니다. 옵션과 명령 조합은 [rsync 가이드](rsync_guide.md), 계정 제한·daemon·TLS 설정은 [rsync 보안·튜닝](../../04_security/hardening/rsync_security_tuning_guide.md)을 봅니다.

대상 버전: 2026-12-28 기준 최신 안정판은 3.5.2(2026-11-04)입니다. 배포판 패키지는 더 낮은 3.2.x인 경우가 많으므로 `rsync --version`으로 확인합니다. 본문의 동작 예시는 3.2.8에서 확인했습니다.

## 목차

| 섹션                                                                                                                 |
|----------------------------------------------------------------------------------------------------------------------|
| [1. 하는 일과 하지 않는 일](#1-하는-일과-하지-않는-일) / [2. 동작 과정](#2-동작-과정) / [3. 전송 방식](#3-전송-방식) |
| [4. 경로 해석](#4-경로-해석) / [5. 같은 파일 판정](#5-같은-파일-판정) / [6. 보존하는 속성](#6-보존하는-속성)         |
| [7. 삭제와 미러](#7-삭제와-미러) / [8. 미러와 백업의 차이](#8-미러와-백업의-차이) / [참고 자료](#참고-자료)          |

## 1. 하는 일과 하지 않는 일

| 구분            | 내용                                                                   |
|-----------------|------------------------------------------------------------------------|
| 하는 일         | 파일·디렉터리 복사, 변경분 전송, 권한·시각 보존, 대상의 여분 파일 삭제 |
| 혼자 안 하는 일 | 특정 시점의 일관성 보장, 실시간 감시, 암호화, 보관 기간 관리           |

- **일관성**: 전송 중에 바뀌는 파일은 섞인 상태로 복사될 수 있습니다. 데이터베이스는 전용 백업 도구나 파일시스템 스냅숏을 먼저 씁니다.
- **실시간 감시**: rsync는 실행할 때 한 번 비교합니다. 변경을 감시해 실행하려면 lsyncd 같은 도구가 필요합니다.
- **암호화**: SSH 같은 전송 계층이 담당합니다. rsync daemon 직접 연결은 평문입니다.

[⬆ 목차로 돌아가기](#목차)

## 2. 동작 과정

```text
  sender (source side)                    receiver (destination side)

  1. build file list  ------------------>  2. generator compares each entry
                                              (quick check: size + mtime)

                       <------------------  3. send block checksums of the
                                               old file (changed files only)

  4. find matching blocks, send
     literal data + block references ----> 5. rebuild into a temp file,
                                               then rename over the old file
```

### 델타 전송

대상에 이전 판 파일이 있으면 그 파일을 블록으로 나누어 checksum을 보냅니다. 원본 쪽은 새 파일에서 같은 블록을 찾아, 같은 부분은 "몇 번 블록"이라는 참조만, 다른 부분은 실제 데이터를 보냅니다. 바이트 위치가 밀려도 찾을 수 있도록 한 바이트씩 옮겨 가며 계산할 수 있는 rolling checksum을 씁니다.

| 상황                             | 델타 전송의 효과                                            |
|----------------------------------|-------------------------------------------------------------|
| 큰 파일의 일부만 바뀜            | 전송량이 크게 줄어듦                                        |
| 새 파일                          | 이전 판이 없으므로 전체 전송                                |
| 압축·암호화한 파일이 다시 생성됨 | 내용 대부분이 달라져 효과가 작음                            |
| 같은 장비 안의 복사              | 기본으로 끔(`--whole-file`). 계산 비용이 읽기·쓰기보다 불리 |

8,000,000바이트 파일 끝에 4바이트를 덧붙여 시험하면, 같은 장비의 기본 동작은 8,000,004바이트를 모두 보냈고 `--no-whole-file`은 2,436바이트만 새 데이터로 보냈습니다.

### 임시 파일과 교체

기본값은 임시 파일에 새 내용을 만든 뒤 이름을 바꾸어 교체합니다. 읽는 쪽은 옛 파일이나 새 파일 중 하나를 보게 됩니다. `--inplace`는 이 과정을 건너뛰고 대상 파일에 바로 쓰므로 중단되면 섞인 상태가 남습니다.

이 교체는 **파일 하나 단위**입니다. 여러 파일이 한 번에 바뀌어야 하는 배포는 별도 디렉터리에 만든 뒤 symlink를 바꾸는 방식이 필요합니다.

[⬆ 목차로 돌아가기](#목차)

## 3. 전송 방식

| 방식         | 형식                               | 암호화     | 쓰는 경우                       |
|--------------|------------------------------------|------------|---------------------------------|
| 로컬         | `rsync -a /src/ /dst/`             | 해당 없음  | 디스크·마운트 간 복사           |
| 원격 셸(SSH) | `rsync -a /src/ user@host:/dst/`   | SSH가 담당 | 서버 간 전송의 기본 선택        |
| rsync daemon | `rsync -a /src/ host::module/`     | 없음       | 사설망의 module 단위 공개       |
| daemon + TLS | `rsync-ssl -a /src/ host::module/` | TLS        | daemon을 유지하며 암호화가 필요 |

- 콜론 하나(`host:path`)는 원격 셸, 콜론 둘(`host::module`)이나 `rsync://`는 daemon입니다.
- 원격 셸 방식은 **양쪽에 rsync가 설치**되어 있어야 합니다.
- 원격에서 원격으로 직접 보내는 형식은 지원하지 않습니다. 한쪽 서버에서 실행합니다.

[⬆ 목차로 돌아가기](#목차)

## 4. 경로 해석

원본 경로 끝의 `/`가 결과를 바꿉니다.

```text
  rsync -a src  dst/     ->  dst/src/app/a.conf      (directory itself)
  rsync -a src/ dst/     ->  dst/app/a.conf          (contents only)
```

| 원본 표기 | 의미                                                                |
|-----------|---------------------------------------------------------------------|
| `src`     | 디렉터리 `src` 자체를 대상 아래에 만듦                              |
| `src/`    | `src` 안의 내용을 대상에 풀어 놓음                                  |
| `src/*`   | 셸이 항목 목록으로 바꿔 넘김. 숨김 파일이 빠지고 삭제 범위가 달라짐 |

`-R`(`--relative`)은 원본 경로를 대상에 그대로 재현합니다. 경로 중간의 `/./` 뒤부터만 재현합니다. `rsync -aR /data/./logs/old/y.log dst/`는 `dst/logs/old/y.log`를 만듭니다.

[⬆ 목차로 돌아가기](#목차)

## 5. 같은 파일 판정

기본 판정(quick check)은 **크기와 수정 시각**만 봅니다. 내용은 읽지 않습니다.

| 방식             | 판정 기준                        | 비용과 주의                                        |
|------------------|----------------------------------|----------------------------------------------------|
| 기본             | 크기 + 수정 시각(초 단위)        | 빠름. 크기·시각이 같고 내용만 다른 파일은 건너뜀   |
| `-c`             | 크기가 같으면 전체 checksum 비교 | 양쪽의 모든 파일을 읽으므로 느림                   |
| `--size-only`    | 크기만                           | 시각이 보존되지 않은 복사본을 처음 맞출 때         |
| `-u`             | 대상이 더 새로우면 건너뜀        | 양쪽에서 수정하는 환경의 충돌을 해결해 주지는 않음 |
| `--ignore-times` | 판정 없이 모두 처리              | 전체를 다시 확인할 때                              |

`-t`(`-a`에 포함) 없이 복사하면 대상의 수정 시각이 원본과 달라져 다음 실행에서 다시 전송 대상이 됩니다.

[⬆ 목차로 돌아가기](#목차)

## 6. 보존하는 속성

`-a`(archive)는 `-rlptgoD`의 묶음입니다.

| 글자 | 옵션                   | 보존·동작                   |
|------|------------------------|-----------------------------|
| `r`  | `--recursive`          | 하위 디렉터리 포함          |
| `l`  | `--links`              | symlink를 symlink로 복사    |
| `p`  | `--perms`              | 권한                        |
| `t`  | `--times`              | 수정 시각                   |
| `g`  | `--group`              | 그룹(권한이 있는 범위)      |
| `o`  | `--owner`              | 소유자(수신 쪽이 root일 때) |
| `D`  | `--devices --specials` | 장치 파일(root), 특수 파일  |

`-a`에 **들어 있지 않은 것**: `-H`(hard link), `-A`(ACL), `-X`(확장 속성), `-U`(접근 시각), `-N`(생성 시각). `-H` 없이 복사하면 hard link 두 개가 서로 다른 파일 두 개가 됩니다.

[⬆ 목차로 돌아가기](#목차)

## 7. 삭제와 미러

기본 동작은 **추가·갱신만** 합니다. 원본에서 지운 파일은 대상에 남습니다. `--delete`를 붙여야 대상의 여분 파일을 지웁니다.

- 삭제는 **동기화하는 디렉터리 안**에서만 일어납니다. 원본을 `src/*`로 주면 대상 최상위의 여분 파일은 지워지지 않습니다.
- 필터로 제외한 파일은 삭제에서도 보호됩니다. 함께 지우려면 `--delete-excluded`를 씁니다.
- 원본 경로가 없으면 오류(exit 23)가 나고 대상은 그대로입니다.
- 원본 디렉터리가 **있지만 비어 있으면** 대상 전체를 지웁니다. 마운트가 빠진 마운트 지점이 대표적인 사고 원인입니다.

[⬆ 목차로 돌아가기](#목차)

## 8. 미러와 백업의 차이

| 구분             | 미러(`--delete`)     | 스냅숏(`--link-dest`)                |
|------------------|----------------------|--------------------------------------|
| 보관하는 시점    | 마지막 실행 하나     | 실행할 때마다 하나                   |
| 실수로 지운 파일 | 다음 실행에서 사라짐 | 이전 스냅숏에 남음                   |
| 디스크 사용      | 원본과 비슷          | 바뀐 파일만 추가(나머지는 hard link) |

```text
  snap/2026-12-27/app/a.conf  ---+
                                 +--->  same inode (unchanged file, stored once)
  snap/2026-12-28/app/a.conf  ---+
  snap/2026-12-28/app/new.log  ------>  new inode  (changed or added file)
```

hard link는 같은 파일 하나를 가리키므로, 스냅숏 안의 파일을 직접 수정하면 다른 스냅숏의 내용도 바뀝니다. 스냅숏은 읽기 전용으로 다룹니다. 또한 같은 장비·같은 디스크의 스냅숏은 장비 고장에 대한 백업이 아닙니다.

[⬆ 목차로 돌아가기](#목차)

## 참고 자료

- [rsync 공식 참조 노트](../../_reference/rsync_official_notes.md)
- [rsync 가이드](rsync_guide.md)
- [백업 도구 비교](backup_tools_comparison.md)
- rsync Manual: [download.samba.org/pub/rsync/rsync.1](https://download.samba.org/pub/rsync/rsync.1) — ★★★☆☆
- rsync 알고리즘 기술 보고서: [rsync.samba.org/tech_report](https://rsync.samba.org/tech_report/) — ★★★☆☆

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
