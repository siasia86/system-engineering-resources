# OpenBao 설치 가이드
<!-- reference: _reference/openbao_official_notes.md -->

처음 OpenBao를 설치하는 사람이 Linux 서버 한 대에 설치하고, 첫 Secret을 넣고 읽을 때까지 따라 하는 문서입니다. 개념은 [OpenBao 개념](openbao_concepts.md), Vault와의 차이는 [OpenBao 가이드](openbao_guide.md)를 봅니다.

> 이 문서의 명령은 공식 문서와 v2.7.4 패키지 원본(설정 파일·systemd unit·설치 스크립트)을 대조해 썼습니다(확인일 2026-12-21). 같은 순서(검증 → 패키지 설치 → SAN 인증서 → 서비스 시작)를 자동화한 설치 스크립트로 아래 x86_64 시험 VM에서 서비스 기동과 `bao status`(Initialized false·Sealed true)까지 확인했습니다(2026-12-21~22). 7절 이후(초기화·Unseal·Secret)와 SAN 없는 기본 인증서의 접속 실패는 실행해 확인하지 않았습니다. 처음에는 버려도 되는 시험 VM에서 따라 합니다.
>
> - 설치·서비스 기동: Rocky Linux 9.8·10.2, Ubuntu 22.04·24.04·26.04
> - 방화벽(6절과 같은 명령): Ubuntu 24.04(ufw)와 Rocky Linux 10.2(firewalld)에서 허용한 대역은 응답, 대역 밖은 차단. Rocky Linux 9.8(firewalld)은 규칙 추가까지
> - SELinux Enforcing: Rocky Linux 9.8에서 AVC 거부 0건. 서비스 프로세스는 `unconfined_service_t`로 실행되므로 전용 정책으로 격리되지는 않음
> - 시험하지 않음: Debian, Fedora, RHEL과 그 밖의 호환 배포판

## 목차

| 단계 | 섹션                                                                                                                                       |
|------|--------------------------------------------------------------------------------------------------------------------------------------------|
| 준비 | [1. 완성 모습](#1-완성-모습) / [2. 준비물](#2-준비물)                                                                                      |
| 설치 | [3. 패키지 받기와 검증](#3-패키지-받기와-검증) / [4. 패키지 설치](#4-패키지-설치) / [5. TLS 인증서 다시 만들기](#5-tls-인증서-다시-만들기) |
| 기동 | [6. 설정 확인과 서비스 시작](#6-설정-확인과-서비스-시작) / [7. 초기화와 Unseal](#7-초기화와-unseal)                                        |
| 사용 | [8. 첫 Secret 넣고 읽기](#8-첫-secret-넣고-읽기) / [9. 마무리 보안 작업](#9-마무리-보안-작업)                                              |
| 운영 | [10. 재시작했을 때](#10-재시작했을-때) / [11. 문제 해결](#11-문제-해결) / [12. 제거](#12-제거) / [13. 다음 단계](#13-다음-단계)            |

---

## 1. 완성 모습

```text
+--------------------------- Linux server ---------------------------+
|                                                                    |
|  systemd: openbao.service (user: openbao)                          |
|      │                                                             |
|      v                                                             |
|  /usr/bin/bao server -config=/etc/openbao/openbao.hcl              |
|      │                                                             |
|      ├── listener tcp 0.0.0.0:8200 (TLS: /opt/openbao/tls/)        |
|      ├── storage pebbledb (/opt/openbao/data)                      |
|      └── seal shamir (key shares kept by operators)                |
|                                                                    |
+--------------------------------------------------------------------+
```

| 항목   | 값                                            |
|--------|-----------------------------------------------|
| 판     | OpenBao 2.7.4                                 |
| 저장소 | PebbleDB (패키지 기본값, 서버 한 대, HA 없음) |
| Seal   | Shamir (기본값)                               |
| 주소   | `https://<서버 IP>:8200`                      |

> PebbleDB는 서버 한 대용입니다. 서버 여러 대로 HA를 구성하려면 [13. 다음 단계](#13-다음-단계)의 Raft·PostgreSQL을 봅니다.

[⬆ 목차로 돌아가기](#목차)

---

## 2. 준비물

| 항목      | 기준                                                                      |
|-----------|---------------------------------------------------------------------------|
| OS        | Ubuntu·Debian(deb) 또는 Rocky·RHEL·Fedora(rpm), x86_64                    |
| 권한      | `sudo` 가능한 계정                                                        |
| 도구      | `curl`, `sha256sum`, `gpg`, `openssl`                                     |
| 네트워크  | GitHub 릴리스에서 파일을 받을 수 있음. 다른 PC에서 접속하면 TCP 8200 허용 |
| 보관 장소 | Unseal Key와 root token을 나눠 보관할 장소(비밀번호 관리자 등)            |

```bash
# 도구 확인
which curl sha256sum gpg openssl

# 없을 때 (Rocky 10 최소 설치에는 gpg·openssl이 없었음)
sudo dnf install -y curl gnupg2 openssl                  # Rocky/RHEL
sudo apt install -y ca-certificates curl gpg openssl     # Ubuntu/Debian

uname -m        # x86_64 이어야 이 문서의 amd64 파일과 맞음
```

[⬆ 목차로 돌아가기](#목차)

---

## 3. 패키지 받기와 검증

작업용 빈 폴더에서 받습니다.

```bash
mkdir -p ~/openbao-install && cd ~/openbao-install

VERSION=2.7.4
BASE=https://github.com/openbao/openbao/releases/download/v${VERSION}

# Ubuntu/Debian
PKG=openbao_${VERSION}_linux_amd64.deb
# Rocky/RHEL/Fedora 이면 위 줄 대신
# PKG=openbao_${VERSION}_linux_amd64.rpm

curl -fLO "${BASE}/${PKG}"
curl -fLO "${BASE}/checksums.txt"
curl -fLO "${BASE}/checksums.txt.gpgsig"
```

### 체크섬 확인

```bash
sha256sum --ignore-missing --check checksums.txt
```

받은 파일 이름 옆에 `OK`가 나오면 됩니다. `FAILED`가 나오면 설치하지 말고 다시 받습니다.

### 서명 확인

체크섬 파일 자체가 OpenBao가 만든 것인지 GPG 서명으로 확인합니다.

```bash
curl -fLO https://openbao.org/assets/openbao-gpg-pub-20240618.asc
gpg --import openbao-gpg-pub-20240618.asc
gpg --verify checksums.txt.gpgsig checksums.txt
```

- `Good signature from "OpenBao ..."`가 나오면 됩니다.
- `This key is not certified with a trusted signature!` 경고는 이 키를 직접 신뢰 표시하지 않아서 나오는 정상 경고입니다.
- 공식 문서의 기본 키 지문은 `66D1 5FDD 8728 7219 C8E1 5478 D200 CD70 2853 E6D0`입니다. 출력의 `Primary key fingerprint`와 같은지 봅니다.

[⬆ 목차로 돌아가기](#목차)

---

## 4. 패키지 설치

```bash
# Ubuntu/Debian
sudo apt install ./openbao_2.7.4_linux_amd64.deb

# Rocky/RHEL/Fedora
sudo dnf install ./openbao_2.7.4_linux_amd64.rpm
```

패키지가 자동으로 하는 일:

| 일                   | 결과                                                            |
|----------------------|-----------------------------------------------------------------|
| 실행 파일            | `/usr/bin/bao`                                                  |
| 서비스 계정          | 로그인할 수 없는 시스템 계정 `openbao`                          |
| 설정 파일            | `/etc/openbao/openbao.hcl`, `/etc/openbao/openbao.env`          |
| systemd unit         | `/usr/lib/systemd/system/openbao.service`                       |
| 데이터 폴더          | `/opt/openbao/data`                                             |
| 자체 서명 TLS 인증서 | `/opt/openbao/tls/tls.crt`, `tls.key` (3년, 이미 있으면 건너뜀) |

```bash
bao version            # OpenBao v2.7.4 ... 가 나오면 설치 성공
id openbao             # 서비스 계정 확인
```

[⬆ 목차로 돌아가기](#목차)

---

## 5. TLS 인증서 다시 만들기

패키지가 만든 인증서는 `CN=OpenBao`만 있고 IP·호스트 이름(SAN)이 없습니다. 이 상태로 `https://127.0.0.1:8200`에 접속하면 인증서 이름 검사에서 실패할 수 있습니다. 처음부터 접속할 이름을 넣어 다시 만듭니다.

```bash
# 서버의 IP와 호스트 이름 확인
hostname -I
hostname -f

# <SERVER_IP>, <SERVER_FQDN> 을 위 값으로 바꿔서 실행
sudo openssl req -x509 -newkey rsa:4096 -sha256 -days 825 -nodes \
  -keyout /opt/openbao/tls/tls.key \
  -out /opt/openbao/tls/tls.crt \
  -subj "/O=OpenBao/CN=<SERVER_FQDN>" \
  -addext "subjectAltName=IP:127.0.0.1,IP:<SERVER_IP>,DNS:localhost,DNS:<SERVER_FQDN>"

# 권한을 패키지 기본값과 같게
sudo chown openbao:openbao /opt/openbao/tls/tls.key /opt/openbao/tls/tls.crt
sudo chmod 600 /opt/openbao/tls/tls.key /opt/openbao/tls/tls.crt

# SAN이 들어갔는지 확인
sudo openssl x509 -in /opt/openbao/tls/tls.crt -noout -ext subjectAltName
```

- 자체 서명 인증서는 시험·내부용입니다. 운영에서는 사내 CA나 공인 인증서로 바꿉니다.
- 클라이언트가 이 인증서를 믿도록 `BAO_CACERT`에 인증서 파일을 지정합니다(7절). `BAO_SKIP_VERIFY`로 검사를 끄지 않습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 6. 설정 확인과 서비스 시작

### 설정 파일 확인

```bash
sudo cat /etc/openbao/openbao.hcl
```

패키지 기본 설정은 다음과 같습니다. 바꾸지 않고 그대로 씁니다.

```hcl
ui = true

storage "pebbledb" {
  path = "/opt/openbao/data"
}

listener "tcp" {
  address       = "0.0.0.0:8200"
  tls_cert_file = "/opt/openbao/tls/tls.crt"
  tls_key_file  = "/opt/openbao/tls/tls.key"
}
```

| 줄                   | 뜻                                                                        |
|----------------------|---------------------------------------------------------------------------|
| `ui = true`          | 브라우저 화면(`https://<서버>:8200/ui`)을 켬                              |
| `storage "pebbledb"` | 데이터를 `/opt/openbao/data`에 저장                                       |
| `address = 0.0.0.0`  | 모든 네트워크 카드에서 접속을 받음. 이 서버에서만 쓰려면 `127.0.0.1:8200` |

### 서비스 시작

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now openbao
sudo systemctl status openbao --no-pager
```

`active (running)`이면 됩니다. 아직 Sealed 상태라 Secret을 쓸 수는 없습니다.

```bash
# swap 차단 설정 확인 (공식 문서의 설치 후 보안 권고)
systemctl cat openbao | grep MemorySwapMax     # MemorySwapMax=0
```

### 방화벽 (다른 PC에서 접속할 때만)

```bash
# Ubuntu (ufw)
sudo ufw allow from <관리 PC 대역> to any port 8200 proto tcp

# Rocky/RHEL (firewalld)
sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="<관리 PC 대역>" port port="8200" protocol="tcp" accept'
sudo firewall-cmd --reload
```

8200 포트는 필요한 대역에만 엽니다. 인터넷 전체에 열지 않습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 7. 초기화와 Unseal

### 접속 환경 설정

```bash
export BAO_ADDR=https://127.0.0.1:8200

# 인증서 파일은 openbao 계정만 읽을 수 있으므로, 작업 계정이 읽을 사본을 둠
sudo install -m 644 /opt/openbao/tls/tls.crt ~/openbao-ca.crt
sudo chown "$USER" ~/openbao-ca.crt
export BAO_CACERT=~/openbao-ca.crt

bao status
```

`Initialized false`, `Sealed true`가 보이면 정상입니다.

### 초기화

초기화는 서버마다 **한 번만** 합니다. 이때 Unseal Key와 root token이 **딱 한 번** 화면에 나옵니다.

```bash
bao operator init -key-shares=5 -key-threshold=3
```

```text
Unseal Key 1: <unseal-key-1>
Unseal Key 2: <unseal-key-2>
Unseal Key 3: <unseal-key-3>
Unseal Key 4: <unseal-key-4>
Unseal Key 5: <unseal-key-5>

Initial Root Token: <root-token>
```

| 값             | 처리                                                                                   |
|----------------|----------------------------------------------------------------------------------------|
| Unseal Key 5개 | 서로 다른 사람·장소에 나눠 보관. 3개를 모아야 Unseal. 3개 넘게 잃으면 데이터 복구 불가 |
| Root Token     | 첫 설정에만 쓰고 9절에서 폐기                                                          |

> 이 출력을 파일로 저장하거나 채팅·메일·티켓에 붙여 넣지 않습니다. 시험 서버라도 습관을 들입니다. 화면 기록이 남는 터미널이라면 `clear`와 기록 정리도 합니다.

### Unseal

Unseal Key를 서로 다른 3개 넣습니다. 키는 명령 인자로 쓰지 않고, 명령이 물어볼 때 입력합니다(화면에 표시되지 않음).

```bash
bao operator unseal     # Unseal Key 1 입력
bao operator unseal     # Unseal Key 2 입력
bao operator unseal     # Unseal Key 3 입력

bao status              # Sealed false 확인
```

[⬆ 목차로 돌아가기](#목차)

---

## 8. 첫 Secret 넣고 읽기

```bash
# root token으로 로그인 (물어볼 때 입력)
bao login

# KV v2 Secret Engine을 secret/ 경로에 켜기 (운영 서버는 기본으로 켜져 있지 않음)
bao secrets enable -path=secret kv-v2

# 값 넣기: 값은 '-'로 표준 입력에서 받아 셸 기록에 남기지 않음
# 터미널에서 Enter·Ctrl+D로 직접 넣으면 값이 화면에 보이고 줄바꿈까지 저장되므로 read로 받아 넘김
read -rsp 'Password: ' PW; echo; printf '%s' "$PW" | bao kv put -mount=secret myapp/db password=-; unset PW

# 읽기
bao kv get -mount=secret myapp/db
bao kv get -mount=secret -field=password myapp/db
```

브라우저에서 `https://<SERVER_IP>:8200/ui`로 접속해 같은 값을 볼 수 있습니다. 자체 서명 인증서라 브라우저 경고가 나옵니다.

[⬆ 목차로 돌아가기](#목차)

---

## 9. 마무리 보안 작업

root token은 모든 권한을 가집니다. 일상 작업용 관리자 계정을 만든 뒤 root token을 폐기합니다.

```bash
# 1) 관리자 Policy (예시: 시험용으로 넓게 줌. 운영에서는 필요한 경로만)
bao policy write admin - <<'EOF'
path "*" {
  capabilities = ["create", "read", "update", "patch", "delete", "list", "sudo"]
}
EOF

# 2) userpass 인증과 관리자 계정
bao auth enable userpass
read -rsp 'Password: ' PW; echo; printf '%s' "$PW" | bao write auth/userpass/users/<admin-user> password=- policies=admin; unset PW

# 3) 새 계정으로 로그인되는지 먼저 확인 (-no-store: 저장된 root token 로그인을 덮어쓰지 않음)
bao login -method=userpass -no-store username=<admin-user>

# 4) 3)이 성공하면 지금 로그인한 root token을 폐기하고 새 계정으로 로그인 (token을 명령 인자로 쓰지 않음)
bao token revoke -self
bao login -method=userpass username=<admin-user>
```

- root token이 다시 필요하면 Unseal Key 보유자들이 `bao operator generate-root`로 새로 만듭니다.
- Audit 기록을 켭니다. v2.3.2부터 API로 Audit Device를 만드는 기능은 기본으로 꺼져 있으므로 설정 파일에 선언합니다([Audit 설정](https://openbao.org/docs/configuration/audit/)).
- `/opt/openbao/data`를 정기 백업합니다. 백업 데이터는 암호화되어 있지만 Unseal Key와 같은 곳에 두지 않습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 10. 재시작했을 때

서버나 서비스가 다시 시작되면 OpenBao는 **Sealed 상태로** 올라옵니다. 데이터는 남아 있지만 Unseal 전에는 아무 요청도 처리하지 않습니다.

```bash
sudo systemctl restart openbao
bao status                 # Sealed true
bao operator unseal        # 3번 (서로 다른 키)
```

재시작마다 사람이 Unseal하기 어렵다면 자동 Unseal(Transit, KMS 플러그인 등)을 검토합니다([OpenBao 개념](openbao_concepts.md#4-seal-체계)).

[⬆ 목차로 돌아가기](#목차)

---

## 11. 문제 해결

| 증상                                                                                         | 원인과 조치                                                                                |
|----------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|
| `x509: certificate is not valid for any names` / `cannot validate certificate for 127.0.0.1` | 인증서에 SAN이 없음. 5절대로 다시 만들고 `BAO_CACERT` 사본도 새로 복사                     |
| `x509: certificate signed by unknown authority`                                              | `BAO_CACERT`를 지정하지 않음. 7절의 환경 변수 확인                                         |
| `connection refused`                                                                         | 서비스가 멈춤. `sudo systemctl status openbao`, `sudo journalctl -u openbao -n 50`         |
| 서비스가 바로 멈춤, 로그에 `permission denied`                                               | 인증서·데이터 폴더 소유자가 `openbao`가 아님. `sudo chown -R openbao:openbao /opt/openbao` |
| 요청마다 sealed 관련 오류                                                                    | 재시작 후 Unseal 안 함. `bao status`로 확인하고 10절대로 Unseal                            |
| `permission denied` (bao 명령)                                                               | 로그인 Token의 Policy에 그 경로 권한이 없음. `bao token lookup`으로 Policy 확인            |
| `bao: command not found`                                                                     | 설치 실패. 4절 다시 확인, `ls -l /usr/bin/bao`                                             |

```bash
# 서버 로그 보기
sudo journalctl -u openbao -f
```

[⬆ 목차로 돌아가기](#목차)

---

## 12. 제거

시험이 끝나 지울 때만 합니다. 데이터 폴더를 지우면 저장한 Secret은 복구할 수 없습니다.

```bash
sudo systemctl disable --now openbao

# Ubuntu/Debian
sudo apt remove openbao
# Rocky/RHEL/Fedora
sudo dnf remove openbao

# 데이터·인증서·설정까지 지울 때 (되돌릴 수 없음)
sudo rm -rf /opt/openbao /etc/openbao
```

[⬆ 목차로 돌아가기](#목차)

---

## 13. 다음 단계

| 하고 싶은 것                    | 볼 곳                                                                                                                                                                          |
|---------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 서버 여러 대로 HA               | Raft: [Integrated Storage](https://openbao.org/docs/configuration/storage/raft/), PostgreSQL: [PostgreSQL Storage](https://openbao.org/docs/configuration/storage/postgresql/) |
| 재시작 때 자동 Unseal           | [Seal 설정](https://openbao.org/docs/configuration/seal/), [OpenBao 개념](openbao_concepts.md#4-seal-체계)                                                                     |
| Kubernetes에 설치               | [OpenBao 가이드](openbao_guide.md#kubernetes-helm)                                                                                                                             |
| 애플리케이션·CI에서 Secret 읽기 | AppRole·JWT Auth, [시크릿 관리](secret_management.md)                                                                                                                          |
| Vault에서 옮기기                | [OpenBao 가이드](openbao_guide.md#8-vault에서-옮기기)                                                                                                                          |

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- OpenBao 설치(검증·설치 후 보안): [openbao.org/docs/install](https://openbao.org/docs/install/) — ★★★☆☆
- v2.7.4 릴리스 파일: [github.com/openbao/openbao/releases/tag/v2.7.4](https://github.com/openbao/openbao/releases/tag/v2.7.4) — ★★★☆☆
- 패키지 구성(nfpm, 설정 파일, systemd unit, 설치 스크립트): [github.com/openbao/openbao/tree/v2.7.4/.release](https://github.com/openbao/openbao/tree/v2.7.4/.release) — ★★★☆☆
- PebbleDB Storage: [openbao.org/docs/configuration/storage/pebbledb](https://openbao.org/docs/configuration/storage/pebbledb/) — ★★★☆☆
- `bao operator init`: [openbao.org/docs/commands/operator/init](https://openbao.org/docs/commands/operator/init/) — ★★★☆☆
- 환경 변수(`BAO_ADDR`, `BAO_CACERT` 등): [openbao.org/docs/commands](https://openbao.org/docs/commands/) — ★★★☆☆
- Audit 설정: [openbao.org/docs/configuration/audit](https://openbao.org/docs/configuration/audit/) — ★★★☆☆

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-12-21

**마지막 업데이트**: 2026-12-22

© 2026 siasia86. Licensed under CC BY 4.0.
