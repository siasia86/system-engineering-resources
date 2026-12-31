# Blood 설치 가이드

Blood를 설치하고 첫 프로젝트를 만들어 확인하는 문서입니다. 개념은 [Blood 개념](blood_concepts.md), 설치 뒤의 따라 하기는 [Blood 기초 가이드](blood_beginner_guide.md)를 봅니다.

> 확인일 2027-01-01, 기준 릴리스 v0.0.28. 설치 명령은 공식 문서와 설치 스크립트를 근거로 정리했으며 **직접 설치해 확인하지는 않았습니다.** 초기 시험판이므로 업무용 PC나 서버가 아닌 시험 환경에 먼저 설치합니다.

## 목차

| 단계 | 섹션                                                                                               |
|------|----------------------------------------------------------------------------------------------------|
| 준비 | [1. 지원 환경](#1-지원-환경)                                                                       |
| 설치 | [2. Linux·macOS](#2-linuxmacos) / [3. Windows](#3-windows) / [4. 설치 확인](#4-설치-확인)          |
| 운영 | [5. 버전 관리](#5-버전-관리) / [6. 캐시와 환경 변수](#6-캐시와-환경-변수) / [7. 편집기](#7-편집기) |
| 기타 | [8. 문제 해결](#8-문제-해결)                                                                       |

---

## 1. 지원 환경

| 환경                      | 필요한 것                                                          |
|---------------------------|--------------------------------------------------------------------|
| macOS 15+ (Apple Silicon) | Xcode Command Line Tools                                           |
| Linux x86-64              | glibc 2.27+, Clang 16+, Intel Haswell 또는 AMD Zen 이후 CPU        |
| Linux arm64               | glibc 2.27+, Clang 16+, AWS Graviton2 또는 Raspberry Pi 5 이후 CPU |
| Windows 10/11 x86-64      | 실험 지원. Clang 16+, `lld-link`, MSVC Build Tools, Windows SDK    |

- Intel Mac용 배포 파일은 없고 교차 컴파일 대상으로만 지원합니다.
- 오래된 CPU를 대상으로 빌드할 때는 `BLOOD_CPU=generic`을 설정합니다.
- WebAssembly를 빌드하려면 `wasm-ld`가 필요합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 2. Linux·macOS

### 준비

Clang 버전을 확인합니다. 16보다 낮으면 배포판의 새 Clang 패키지를 설치합니다.

```bash
clang --version
```

### 설치 스크립트

공식 README는 `curl ... | sh` 한 줄을 안내합니다. 받은 스크립트를 바로 실행하는 방식이므로 파일로 받아 읽은 뒤 실행하는 편이 낫습니다.

```bash
curl -fsSL https://blood-lang.org/install.sh -o blood-install.sh
```

```bash
less blood-install.sh
```

```bash
sh blood-install.sh --version 0.0.28
```

- 기본 설치 위치는 `~/.blood`입니다. 스크립트는 압축을 풀기 전에 `SHA256SUMS.txt`와 SHA-256을 대조합니다.
- `--version`을 빼면 최신 릴리스를 설치합니다. `--root DIR`로 위치를 바꿀 수 있지만 `blood` 명령의 버전 전환은 `~/.blood`를 읽습니다.

설치한 도구를 현재 shell에서 쓰려면 `PATH`에 더합니다. 계속 쓰려면 shell 설정 파일에 같은 줄을 넣습니다.

```bash
export PATH="$HOME/.blood/bin:$PATH"
```

[⬆ 목차로 돌아가기](#목차)

---

## 3. Windows

Windows 지원은 0.x 동안 실험 단계입니다. 먼저 MSVC Build Tools·Windows SDK·LLVM(Clang, `lld-link`)을 준비한 뒤, 저장소의 `tools/install/install.ps1`을 받아 내용을 확인하고 PowerShell에서 실행합니다.

```powershell
pwsh -File install.ps1
```

- 설치 위치는 `%LOCALAPPDATA%\Programs\Blood\`이며 `bin`이 `PATH`에 추가됩니다. 터미널을 새로 엽니다.
- Windows에서는 `blood update`와 버전 자동 내려받기가 아직 되지 않으므로 설치 스크립트를 다시 실행합니다.
- 자세한 준비 절차는 [Windows 안내](https://github.com/anomalyco/blood/blob/v0.0.28/docs/windows-bootstrap.md)를 봅니다.

[⬆ 목차로 돌아가기](#목차)

---

## 4. 설치 확인

```bash
blood --version
```

```bash
blood new hello && cd hello
```

```bash
blood test
```

```bash
blood run
```

`blood new`가 만든 프로젝트에서 테스트와 실행이 끝까지 되면 준비가 된 것입니다. `blood new`는 `--lib`(라이브러리), `--workspace`(여러 패키지) 옵션이 있습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 5. 버전 관리

| 명령                            | 하는 일                                        |
|---------------------------------|------------------------------------------------|
| `blood update --check`          | 새 버전 확인. 종료 코드 0 최신, 1 있음, 2 오류 |
| `blood update`                  | 최신 릴리스 설치 (Linux·macOS)                 |
| `blood toolchain use X.Y.Z`     | 프로젝트가 쓸 컴파일러 버전을 고정             |
| `blood toolchain install X.Y.Z` | 버전 내려받기                                  |
| `blood toolchain default X.Y.Z` | 기본 `blood`가 가리키는 버전 변경              |
| `blood toolchain list`          | 설치된 버전 목록                               |

- 프로젝트에 `toolchain: "X.Y.Z"`가 고정돼 있으면 `blood`가 그 버전으로 바꿔 실행하고, 없으면 내려받기 전에 묻습니다.
- 터미널이 없는 곳(CI, 에이전트)에서는 묻지 못해 실패합니다. 자동으로 받게 하려면 `BLOOD_TOOLCHAIN_AUTO=1`, 받지 않게 하려면 `BLOOD_OFFLINE=1`을 씁니다.
- `blood`는 사용 통계를 보내지 않고 스스로 업데이트를 확인하지 않는다고 안내합니다.

공식 제거 절차는 확인하지 못했습니다. 설치 파일은 `~/.blood`, 캐시는 `~/.cache/blood`에 있습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 6. 캐시와 환경 변수

| 항목              | 내용                                                                     |
|-------------------|--------------------------------------------------------------------------|
| 캐시 위치         | `~/.cache/blood` (Windows `%LOCALAPPDATA%\blood\cache`)                  |
| 캐시 정리         | `blood cache prune --dry-run`으로 먼저 확인                              |
| `BLOOD_TOOLCHAIN` | 프로젝트 고정 버전을 덮어씀. `local`이면 고정을 무시                     |
| `BLOOD_PKG_CACHE` | 패키지 캐시 위치                                                         |
| `BLOOD_CALLS`     | 설정하면 `~/.blood/calls.jsonl`에 명령 기록(호스트 이름 포함). 기본 꺼짐 |

[⬆ 목차로 돌아가기](#목차)

---

## 7. 편집기

| 편집기                           | 지원                                               |
|----------------------------------|----------------------------------------------------|
| VS Code·Cursor·Windsurf·VSCodium | 문법 강조, 괄호·주석. VS Code는 디버거 설정도 있음 |
| Zed                              | 문법 강조, 들여쓰기, 개요                          |
| Neovim                           | 문법 강조, 접기, 언어 서버                         |
| Sublime Text                     | 문법 강조                                          |

- 확장은 저장소의 `editors/` 폴더에서 설치합니다. 방법은 [편집기 안내](https://github.com/anomalyco/blood/blob/v0.0.28/editors/README.md)에 있습니다.
- 언어 서버 `blood lsp`는 진단·hover·정의 이동·symbol·접기를 지원합니다. 자동 완성·이름 바꾸기·참조 찾기는 아직 없습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 8. 문제 해결

| 증상                                 | 확인할 것                                                       |
|--------------------------------------|-----------------------------------------------------------------|
| `blood: command not found`           | `PATH`에 `~/.blood/bin`이 있는지                                |
| 링크 단계에서 Clang 오류             | Clang 16 이상인지, `BLOOD_CC`가 다른 컴파일러를 가리키지 않는지 |
| 오래된 CPU에서 실행 중 중단          | `BLOOD_CPU=generic`으로 다시 빌드                               |
| `check`·`test`·`build`가 종료 코드 2 | 현재 위치가 `package.blood`가 있는 프로젝트 안인지              |
| `blood test`가 종료 코드 2           | 선택 조건에 맞는 테스트가 있는지                                |
| 직접 푼 배포 파일이 거부됨           | 그룹·전체 쓰기 권한이 있으면 `chmod -R go-w <폴더>`             |

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- 공식 README(지원 환경·설치): [github.com/anomalyco/blood](https://github.com/anomalyco/blood/blob/v0.0.28/README.md) — ★★★☆☆
- 설치 스크립트: [tools/install/install.sh](https://github.com/anomalyco/blood/blob/v0.0.28/tools/install/install.sh) — ★★★☆☆
- 릴리스: [releases](https://github.com/anomalyco/blood/releases) — ★★★☆☆
- 빌드 대상: [docs/targets.md](https://github.com/anomalyco/blood/blob/v0.0.28/docs/targets.md) — ★★☆☆☆
- 패키지·버전 고정: [docs/guide/packages.md](https://github.com/anomalyco/blood/blob/v0.0.28/docs/guide/packages.md) — ★★☆☆☆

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
