# Linux 자격증명 보호 저장
<!-- reference: _reference/local_credential_storage_official_notes.md -->

Linux PC·시험 VM에서 비밀번호·토큰·키를 평문 파일이나 환경 변수에 흩어 두지 않고, 파일 권한·키 에이전트·비밀 저장소·systemd credential로 보관하는 방법을 정리합니다. man 페이지와 공식 문서 기준(2026-12-01 확인)이며, 명령은 이 저장소 환경에서 실행하지 않아 미검증입니다. 선택 기준은 [로컬 자격증명 보호 저장 개요](local_credential_protected_storage.md), 서버·클라우드 비밀 관리는 [시크릿 관리](secret_management.md)에서 다룹니다.

## 목차

| 섹션                                                                                           |
|------------------------------------------------------------------------------------------------|
| [1. 방식 선택](#1-방식-선택) / [2. 파일 권한](#2-파일-권한) / [3. 키 에이전트](#3-키-에이전트) |
| [4. 데스크톱 비밀 저장소](#4-데스크톱-비밀-저장소) / [5. pass](#5-pass)                        |
| [6. systemd credential](#6-systemd-credential) / [7. 커널 keyring](#7-커널-keyring)            |
| [8. 도구별 자격증명 helper](#8-도구별-자격증명-helper) / [9. 점검표](#9-점검표)                |

---

## 1. 방식 선택

| 방식                          | 저장 형태                          | 맞는 환경                     | 남는 위험                               |
|-------------------------------|------------------------------------|-------------------------------|-----------------------------------------|
| 권한 600 파일                 | 평문, 소유자만 읽기                | 어디서나, 가장 단순           | 백업·복사·root에게 그대로 노출          |
| ssh-agent·gpg-agent           | 메모리의 개인 키                   | SSH·Git·GPG 서명              | 에이전트 소켓에 접근한 프로세스가 사용  |
| Secret Service(`secret-tool`) | 로그인 비밀번호로 잠긴 keyring     | 데스크톱 세션이 있는 PC       | 잠금 해제된 동안 같은 사용자 프로세스   |
| `pass`                        | 항목마다 GPG 암호화 파일           | 헤드리스 포함, 여러 항목 관리 | GPG 키와 에이전트 캐시 관리 필요        |
| systemd credential            | AES256-GCM 암호화, 서비스에만 전달 | systemd 서비스                | root와 해당 서비스 사용자               |
| 커널 keyring(`keyctl`)        | 커널 메모리(스왑 안 됨)            | 짧은 시간 쓰는 값             | 재부팅·만료 시 사라짐, 같은 사용자 접근 |

- 사람의 SSH 접속은 비밀번호 저장보다 키 인증으로 바꾸는 것이 먼저입니다([SSH](../../01_fundamentals/networking/ssh.md), [SSH 보안](ssh_security.md)).
- 서비스가 쓰는 값은 systemd credential(6절), 사람이 가끔 쓰는 값은 `pass`나 Secret Service가 맞습니다.
- 어떤 방식도 **같은 사용자 계정과 root**로부터 값을 지키지는 못합니다. 막는 것은 평문 파일 노출, commit 사고, 다른 사용자 계정의 접근입니다.

[⬆ 목차로 돌아가기](#목차)

---

## 2. 파일 권한

평문 파일을 써야 한다면 만들 때부터 권한을 좁힙니다. 만든 뒤 `chmod`하면 그 사이 다른 사용자가 읽을 수 있습니다.

```bash
# 방법 1: 처음부터 600으로 생성
install -d -m 700 ~/.config/myapp
install -m 600 /dev/null ~/.config/myapp/token   # 기존 파일이 있으면 빈 파일로 덮어씀

# 방법 2: 이 셸에서 만드는 파일을 소유자 전용으로
( umask 077; mkdir -p ~/.config/myapp && : > ~/.config/myapp/token )

# 확인
stat -c '%a %U %n' ~/.config/myapp/token     # 600 <사용자> ...
```

- 디렉터리도 700으로 두면 파일 이름까지 숨길 수 있습니다.
- 저장소 안에 두지 않습니다. 부득이하면 `.gitignore`에 넣고 [gitleaks](gitleaks_guide.md) pre-commit 검사로 막습니다.
- 백업·동기화(클라우드 드라이브) 대상 폴더에서 제외합니다. 백업에 들어간 평문은 원본을 지워도 남습니다.
- 🟡 umask와 tmpfs의 세부 동작은 이번에 공식 문서를 다시 확인하지 않았습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 3. 키 에이전트

`ssh-agent` 시작과 키 등록 같은 기본 사용법은 [SSH](../../01_fundamentals/networking/ssh.md)에 있습니다. 여기서는 노출 시간을 줄이는 옵션만 정리합니다.

```bash
ssh-add -t 1h ~/.ssh/id_ed25519   # 1시간 뒤 에이전트에서 자동 제거
ssh-add -c ~/.ssh/id_ed25519      # 키를 쓸 때마다 확인 요청
ssh-add -x                        # 비밀번호로 에이전트 잠금 (해제는 -X)
ssh-add -D                        # 올린 키 모두 제거
```

| 옵션 | man 페이지 설명                                                             |
|------|-----------------------------------------------------------------------------|
| `-t` | "Set a maximum lifetime when adding identities to an agent"                 |
| `-c` | 인증에 쓰기 전에 확인을 받음("subject to confirmation", `ssh-askpass` 필요) |
| `-x` | "Lock the agent with a password"                                            |

- 개인 키 자체에는 passphrase를 둡니다. 에이전트는 passphrase 입력을 한 번으로 줄이는 장치이지 대신하는 장치가 아닙니다.
- 에이전트 전달(`ForwardAgent`)은 원격 호스트의 root가 내 에이전트를 쓸 수 있게 합니다. 점프 호스트는 `ProxyJump`를 씁니다.
- `gpg-agent` 캐시 기본값: `--default-cache-ttl` 600초, `--max-cache-ttl` 7200초. `--enable-ssh-support`로 ssh-agent를 대신할 수 있습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 4. 데스크톱 비밀 저장소

GNOME Keyring·KWallet 같은 Secret Service 제공자는 로그인 비밀번호로 잠긴 keyring에 값을 둡니다. 명령줄은 `secret-tool`(libsecret)입니다.

```bash
# 저장: 값은 프롬프트나 표준 입력으로 받음 (명령줄 인자로 주지 않음)
secret-tool store --label='test db' service testdb user app_test

# 조회·삭제
secret-tool lookup service testdb user app_test
secret-tool clear  service testdb user app_test
```

- "A password to store can also be piped in via stdin". 값을 `echo`로 넘기면 쉘 기록에 남으므로 프롬프트 입력을 씁니다.
- 헤드리스 서버·SSH 세션의 제약: D-Bus 세션 버스와 Secret Service 제공자가 있어야 하고, 잠금 해제에 그래픽 화면이 필요할 수 있습니다. Git Credential Manager 문서는 "GCM cannot provision a D-Bus session or replace the provider's unlock prompts"라고 적습니다. 헤드리스에는 `pass`(5절)나 systemd credential(6절)이 더 맞습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 5. pass

`pass`는 항목마다 GPG로 암호화한 파일을 `~/.password-store`에 둡니다("each password lives inside of a gpg encrypted file").

```bash
pass init <GPG-키-ID>              # 저장소 초기화
pass insert test/db/app_test       # 프롬프트로 입력
pass show test/db/app_test         # 출력 (gpg-agent가 passphrase 요청)
pass -c test/db/app_test           # 클립보드로 복사, 45초 뒤 지움
pass git init                      # 변경 이력 관리(암호화된 파일만 기록)
```

- 스크립트에서는 값을 변수에 담지 않고 필요한 명령의 표준 입력으로 바로 넘깁니다. 예: `pass show test/registry | docker login -u <사용자> --password-stdin <레지스트리>`.
- `~/.password-store`를 원격 Git에 올려도 내용은 암호화되어 있지만, 항목 이름(파일 경로)은 드러납니다. 이름에 고객명·호스트명 같은 정보를 넣지 않습니다.
- GPG 개인 키를 잃으면 복구할 수 없습니다. 키 백업 절차를 먼저 정합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 6. systemd credential

systemd 250부터 서비스에 비밀 값을 환경 변수 대신 암호화된 credential로 넘길 수 있습니다. 값은 서비스 실행 시 `$CREDENTIALS_DIRECTORY`(unit 안에서는 `%d`, systemd 251부터) 아래 파일 하나로 놓이고, 그 서비스 사용자만 읽습니다.

```bash
# 값을 프롬프트로 받아 암호화하고, unit에 붙일 줄을 출력
sudo -v   # sudo 암호를 먼저 받아 값 입력 프롬프트와 겹치지 않게 함
systemd-ask-password -n | sudo systemd-creds encrypt --name=db-password -p - -
```

```ini
# /etc/systemd/system/myapp.service.d/credentials.conf
[Service]
SetCredentialEncrypted=db-password: \
        <base64-output-of-systemd-creds-encrypt>
# drop-in에서 ExecStart를 바꿀 때는 빈 값으로 먼저 비움
ExecStart=
ExecStart=/usr/local/bin/myapp --password-file=%d/db-password
```

- `<base64-output-of-systemd-creds-encrypt>` 자리에 위 명령이 출력한 Base64 문자열을 그대로 붙입니다. `SetCredentialEncrypted=`는 누구나 읽을 수 있는 unit 파일에 둬도 안전하다고 공식 문서가 설명합니다.
- 암호화 키(`--with-key`)는 기본 `auto`입니다. TPM2 장치가 있고 컨테이너가 아니면 TPM2 키를, `/var/lib/systemd/`가 영구 저장소에 있으면 root만 읽는 `/var/lib/systemd/credential.secret` host key를 쓰며, 둘 다 해당하면 **둘 다**에 묶입니다(systemd-creds(1)). 그래서 같은 값을 다른 서버나 재설치한 OS에서는 복호화할 수 없습니다.
- 환경 변수와 달리 "the credential data is not propagated down the process tree". 자식 프로세스로 퍼지지 않고 스왑되지 않는 메모리에 둡니다.
- 🟡 systemd v262부터 TPM2로 암호화한 credential을 TPM2 SRK에도 묶습니다. 이전 버전에서 만든 값과 호환이 달라질 수 있으므로 버전을 올릴 때 다시 암호화해 확인합니다.
- 프로그램이 파일 경로로 값을 받지 못하면 래퍼 스크립트에서 파일을 읽어 표준 입력으로 넘깁니다. 환경 변수로 바꾸면 이 방식의 장점이 사라집니다.

[⬆ 목차로 돌아가기](#목차)

---

## 7. 커널 keyring

`keyctl`은 값을 커널 메모리에 두고 만료 시간을 줄 수 있습니다. 한 로그인 세션 동안만 쓰는 토큰에 맞습니다.

```bash
# 화면에 표시하지 않고 받은 값을 표준 입력으로 사용자 keyring(@u)에 저장 (키 ID는 id에 담음)
read -rsp 'token: ' t; echo
id=$(printf '%s' "$t" | keyctl padd user test-token @u); unset t
keyctl timeout "$id" 3600          # 1시간 뒤 만료
keyctl pipe "$id" | some-cli --token-stdin
keyctl unlink "$id" @u
```

| 항목               | 내용                                                              |
|--------------------|-------------------------------------------------------------------|
| 저장 위치          | "unswappable kernel memory"                                       |
| 크기 제한          | user 키 32,767바이트, 비root 사용자 기본 200개·20,000바이트       |
| 수명               | 사용자 keyring은 커널에 그 UID 기록이 있는 동안, 재부팅 시 사라짐 |
| persistent keyring | `keyctl get_persistent`, 기본 만료 3일                            |

- 같은 사용자의 다른 프로세스가 읽을 수 있습니다. 비밀번호를 오래 보관하는 용도가 아닙니다.

[⬆ 목차로 돌아가기](#목차)

---

## 8. 도구별 자격증명 helper

| 도구   | 피할 방식                                            | 권장 방식                                                                            |
|--------|------------------------------------------------------|--------------------------------------------------------------------------------------|
| Git    | `credential.helper store`(평문 `~/.git-credentials`) | `cache`(메모리, 기본 900초), Git Credential Manager + secretservice·gpg              |
| Docker | 저장소 미설정(`~/.docker/config.json`에 Base64)      | `credsStore`를 `pass`·`secretservice`로 설정(`docker-credential-*` helper 설치 필요) |

- Git store 경고 원문: "Using this helper will store your passwords unencrypted on disk, protected only by filesystem permissions."
- Git Credential Manager는 "GCM comes without a default store on Linux"이므로 `credential.credentialStore`를 직접 정합니다. `plaintext`는 고르지 않습니다.
- Docker 원문: "If you don't configure a credential store, Docker stores credentials in the config.json file in a base64-encoded format." Base64는 암호화가 아닙니다.
- `docker login`은 `--password-stdin`을 씁니다. 공식 이유는 "prevents the password from ending up in the shell's history, or log-files"입니다. 스크립트 작성 원칙은 [스크립트의 비밀 값 처리](secret_safe_script_patterns.md)에 있습니다.
- HTTPS 토큰 대신 SSH 키로 Git에 접속하면 저장할 비밀번호 자체가 없어집니다.

[⬆ 목차로 돌아가기](#목차)

---

## 9. 점검표

- [ ] 홈 디렉터리에서 평문 비밀 파일을 찾아 권한 600 이하인지 확인했다(`find ~ -maxdepth 3 -name '.*cnf' -o -name '*.env'` 등).
- [ ] `~/.git-credentials`, `~/.docker/config.json`의 `auths` 평문 항목이 없다.
- [ ] 쉘 시작 파일(`~/.bashrc`, `~/.profile`)에 `export ..._PASSWORD=` 같은 값이 없다.
- [ ] 서비스는 환경 변수 대신 systemd credential이나 권한 제한 파일로 값을 받는다.
- [ ] ssh-agent에 올린 키에 수명(`-t`)을 두었고 `ForwardAgent`를 기본으로 켜지 않았다.
- [ ] 비밀 저장소·GPG 키의 백업과 분실 시 교체 절차를 정했다.
- [ ] 값이 노출되었으면 저장 위치를 고치는 것과 별도로 **값 자체를 교체**한다.

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- [_reference/local_credential_storage_official_notes.md](../../_reference/local_credential_storage_official_notes.md) — 공식 문구 대조 노트
- systemd-creds(1): [freedesktop.org/software/systemd/man/latest/systemd-creds.html](https://www.freedesktop.org/software/systemd/man/latest/systemd-creds.html) — ★★★★☆
- System and Service Credentials: [systemd.io/CREDENTIALS](https://systemd.io/CREDENTIALS/) — ★★★★☆
- ssh-add(1): [man.openbsd.org/ssh-add](https://man.openbsd.org/ssh-add) — ★★★☆☆
- secret-tool(1): [manpages.debian.org/testing/libsecret-tools/secret-tool.1.en.html](https://manpages.debian.org/testing/libsecret-tools/secret-tool.1.en.html) — ★★★☆☆
- pass: [passwordstore.org](https://www.passwordstore.org/) — ★★★☆☆
- keyrings(7): [man7.org/linux/man-pages/man7/keyrings.7.html](https://man7.org/linux/man-pages/man7/keyrings.7.html) — ★★★☆☆
- git-credential-store: [git-scm.com/docs/git-credential-store](https://git-scm.com/docs/git-credential-store) — ★★★☆☆
- docker login: [docs.docker.com/reference/cli/docker/login](https://docs.docker.com/reference/cli/docker/login/) — ★★★☆☆

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-12-01

**마지막 업데이트**: 2026-12-22

© 2026 siasia86. Licensed under CC BY 4.0.
