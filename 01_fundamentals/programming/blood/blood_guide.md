# Blood 가이드

기초를 익힌 뒤 프로젝트를 구성하고 운영할 때 필요한 내용입니다. 문법부터라면 [Blood 기초 가이드](blood_beginner_guide.md)를 먼저 봅니다.

> 확인일 2027-01-01, 기준 릴리스 v0.0.28. 공식 안내 문서를 근거로 정리했으며 **명령과 예제는 실행해 확인하지 않았습니다.**

## 목차

| 섹션                                                                                                                         |
|------------------------------------------------------------------------------------------------------------------------------|
| [1. 프로젝트 구성](#1-프로젝트-구성) / [2. 의존성과 권한](#2-의존성과-권한) / [3. 서비스 설계](#3-서비스-설계)               |
| [4. 동시성](#4-동시성) / [5. 테스트와 검증](#5-테스트와-검증) / [6. 코딩 에이전트와 함께 쓰기](#6-코딩-에이전트와-함께-쓰기) |
| [7. 버전 업그레이드](#7-버전-업그레이드) / [8. 운영 전 확인](#8-운영-전-확인)                                                |

---

## 1. 프로젝트 구성

| 파일              | 역할                                                 |
|-------------------|------------------------------------------------------|
| `package.blood`   | 패키지 하나의 이름·진입점·의존성. 필수 항목은 `name` |
| `workspace.blood` | 여러 패키지를 묶음. `members` 필수                   |
| `package.lock`    | 의존성 내용을 고정                                   |
| `foo_tests.blood` | `foo.blood` 옆에 두는 테스트                         |

```blood
Package {
    name: "app"
    entry: "app.main"
    deps: [
        Dep { name: "regex", source: .Blood }
    ]
    test_deps: [Dep { name: "verify", source: .Blood }]
    toolchain: "0.0.28"
}
```

- `pub fn main()`이 있으면 하나의 프로그램입니다. `blood run app.tools.main`처럼 골라 실행합니다.
- 프로젝트 없이 표준 라이브러리만 쓰는 스크립트는 `blood run script.blood -- 인수`로 실행합니다.
- 내보낼 항목에는 `pub`, 파일 안에서만 쓸 항목에는 `priv`를 적습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 2. 의존성과 권한

```bash
blood pkg search csv
```

```bash
blood pkg add csv --dry-run
```

```bash
blood pkg add csv
```

| 출처                           | 뜻                                             |
|--------------------------------|------------------------------------------------|
| `source: .Blood`               | 컴파일러와 같은 버전 tag의 공식 패키지         |
| `source: .Path { path: ".." }` | 같은 workspace의 폴더                          |
| `source: .Git { url, tag }`    | 외부 Git 저장소 (`tag`·`branch`·`rev` 중 하나) |

- 중앙 패키지 저장소가 없습니다. 라이브러리는 Git에 올리고 tag를 붙여 배포합니다.
- **권한(`caps`)**: 패키지가 쓸 수 있는 호스트 기능을 `.Fs .Net .Process .Env .Stdio .Tty .Clock .Random .Db .Scheduler`로 제한합니다. 내려받은 패키지는 적지 않으면 권한이 없습니다.
- 간접 의존성의 권한은 `Grant { via: [...], source, caps }`로 명시해야 하며, 없으면 `blood check`가 거부합니다.
- `allow_ffi: true`는 네이티브 코드를 프로그램의 모든 권한으로 실행하게 합니다. **권한 제한이 적용되는 샌드박스가 아닙니다.**

[⬆ 목차로 돌아가기](#목차)

---

## 3. 서비스 설계

직접 만든 기능도 `service`로 선언하면 테스트에서 바꿔 끼울 수 있습니다.

```blood
service Notifier {
    fn send(message: str) -> ()
}

layer Notifier.Silent: Notifier {
    fn send(message: str) -> () {}
}

fn alert(used_percent: u64) -> u64 needs { Notifier } {
    if used_percent >= 90 { Notifier.send("disk almost full") }
    used_percent
}

test "alert without a real notifier" {
    provide { Notifier.Silent } { assert alert(95) == 95 }
}
```

- `needs`에는 서비스만 적고, 구현(레이어)은 `main`이나 테스트의 `provide`에서 고릅니다.
- 여러 레이어를 `provide { A, B }`로 함께 연결하면 의존 순서를 정렬해 만들고 역순으로 정리합니다.
- `trait`과 `impl`은 서비스를 쓰지 않는 순수한 코드입니다. 외부 기능이 필요하면 `service`를 씁니다.
- 동적 디스패치(`dyn`)가 없으므로 `enum`, 제네릭, `service` 중에서 고릅니다.

[⬆ 목차로 돌아가기](#목차)

---

## 4. 동시성

작업 코드에는 `needs { std.tasks.Tasks }`를 적고 `main`이나 테스트에서 `std.tasks.PoolTasks`(운영체제 스레드)를 연결합니다.

| 구문                      | 동작                                                 |
|---------------------------|------------------------------------------------------|
| `scope { ... }`           | 범위 안의 작업이 모두 끝나야 빠져나감                |
| `fork { 식 }`             | 작업 시작. 결과 핸들은 반드시 처리하는 `linear` 타입 |
| `all { a(), b() }`        | 모두 실행. 하나가 실패하면 나머지를 취소             |
| `race { ... }`            | 먼저 끝난 결과를 쓰고 나머지를 취소                  |
| `race_ok { ... }`         | 처음 성공한 결과, 모두 실패하면 첫 오류              |
| `with_timeout(d) { ... }` | 시간이 지나면 취소하고 `std.tasks.Timeout`으로 실패  |
| `par_map`·`par_for`       | CPU 작업을 병렬 처리                                 |

- 테스트에서는 `std.tasks.Tasks.Deterministic`과 `blood test --engine vm`으로 가상 시간을 써 재현합니다.
- WebAssembly에서는 작업이 차례로 실행되므로 뒤 작업을 기다리는 `Channel.recv`는 끝나지 않습니다.
- 작업 사이의 공유는 `std.sync`의 `Channel`, `Mutex`, `Atomic`, `Shared`를 씁니다.

[⬆ 목차로 돌아가기](#목차)

---

## 5. 테스트와 검증

| 방법          | 명령 또는 구문                              | 쓰임                          |
|---------------|---------------------------------------------|-------------------------------|
| 선택 실행     | `blood test -k <글자>`, `--tag`, `--failed` | 필요한 것만                   |
| 입력 탐색     | `--seeds 0:100`, `--fuzz 30s`               | 넓은 입력, `--fuzz`는 VM 전용 |
| 실패 재현     | `--replay <토큰>`                           | 같은 입력으로 다시 실행       |
| 메모리·스레드 | `--asan`, `--tsan`                          | 실행 중 검사                  |
| 모델 검사     | `verify` 패키지                             | 유한 상태의 성질 확인         |
| 성능          | `blood bench`, `blood profile`              | 측정과 할당 확인              |

`requires`·`ensures`와 `where` 타입은 실행 중에 검사합니다. 테스트가 지나가지 않은 입력까지 보장하지 않습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 6. 코딩 에이전트와 함께 쓰기

공식 저장소는 에이전트용 `skills/blood/SKILL.md`를 제공합니다.

| 단계      | 할 일                                                                  |
|-----------|------------------------------------------------------------------------|
| 작성 전   | `blood pkg search`와 `blood map --sig 'std.*검색어*'`로 기존 기능 확인 |
| 반복      | 고치고 `blood test`                                                    |
| 마무리    | `blood check`, `blood lint`, 실행 파일이 필요하면 `blood build`        |
| 자동 처리 | `blood --json check`의 진단을 읽게 함                                  |

- 에이전트에게 설치를 맡길 때는 설치 스크립트 실행 전에 사람에게 확인받게 합니다.
- 언어가 빠르게 바뀌므로 에이전트가 학습한 내용보다 설치본의 `blood guide`를 우선하게 합니다.
- 받아 온 skill·안내 파일도 외부에서 온 지시문입니다. 저장소에 넣기 전에 내용을 읽습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 7. 버전 업그레이드

순서는 컴파일러 → 안내 확인 → lock 갱신 → 코드 변환 → 검사입니다.

```bash
blood update --check
```

```bash
blood pkg update --dry-run
```

```bash
blood rewrite --to X.Y.Z
```

```bash
blood rewrite --to X.Y.Z --apply
```

- `--apply` 없이 실행하면 바뀔 내용만 보여 줍니다. `--apply`는 Git 작업 트리가 깨끗해야 합니다.
- 설치본의 `UPGRADE.md`와 `api-diff.txt`를 먼저 읽습니다.
- `rewrite`는 Windows에서 지원하지 않습니다.
- 끝나면 `blood test`, `blood check`, `blood lint`를 실행합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 8. 운영 전 확인

| 항목              | 확인                                                                        |
|-------------------|-----------------------------------------------------------------------------|
| 버전 고정         | `toolchain`과 `package.lock`을 저장소에 넣었는가                            |
| 암호·TLS          | Blood 자체 구현은 감사 전. TLS는 앞단 프록시나 감사된 라이브러리에 맡겼는가 |
| 신뢰할 수 없는 키 | `Map` 대신 `std.SecureMap`을 썼는가                                         |
| 받은 저장소       | 함께 온 `.blood/` 폴더는 지우고 다시 만들었는가                             |
| 네이티브 코드     | `allow_ffi`를 준 패키지를 검토했는가                                        |
| 실패 종료         | trap은 빌드한 프로그램에서 101, 처리하지 않은 실패는 1로 종료               |

초기 시험판이므로 운영 서비스에는 권장하지 않습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- 패키지 안내: [docs/guide/packages.md](https://github.com/anomalyco/blood/blob/v0.0.28/docs/guide/packages.md) — ★★★☆☆
- 동시성 안내: [docs/guide/concurrency.md](https://github.com/anomalyco/blood/blob/v0.0.28/docs/guide/concurrency.md) — ★★★☆☆
- 테스트 안내: [docs/guide/testing.md](https://github.com/anomalyco/blood/blob/v0.0.28/docs/guide/testing.md) — ★★★☆☆
- 업그레이드 안내: [docs/guide/upgrading.md](https://github.com/anomalyco/blood/blob/v0.0.28/docs/guide/upgrading.md) — ★★★☆☆
- 에이전트용 skill: [skills/blood/SKILL.md](https://github.com/anomalyco/blood/blob/v0.0.28/skills/blood/SKILL.md) — ★★☆☆☆
- 보안 정책: [.github/SECURITY.md](https://github.com/anomalyco/blood/blob/v0.0.28/.github/SECURITY.md) — ★★★☆☆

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
