# SoftEther VPN Client 가이드

## 목차

| 섹션                                                                                                                                                 |
|------------------------------------------------------------------------------------------------------------------------------------------------------|
| [1. 개요](#1-개요) / [2. 설치 — Ubuntu](#2-설치--ubuntu) / [3. 설치 — Rocky Linux](#3-설치--rocky-linux)                                             |
| [4. VPN 연결 설정](#4-vpn-연결-설정) / [5. IP 할당 및 확인](#5-ip-할당-및-확인) / [6. systemd 서비스 등록](#6-systemd-서비스-등록)                   |
| [7. 주요 vpncmd 명령어](#7-주요-vpncmd-명령어) / [8. 트러블슈팅](#8-트러블슈팅) / [9. 타 VPN 클라이언트](#9-타-vpn-클라이언트로-softether-서버-접속) |

---

## 1. 개요

SoftEther VPN은 멀티 프로토콜을 지원하는 오픈소스 VPN 소프트웨어입니다.
이 문서는 Linux 클라이언트(`vpnclient`) 설치 및 연결 방법을 다룹니다.
연결한 뒤 Ubuntu·Rocky Linux 서버에서 작업하는 절차(OTP 계정, Split Tunnel, 방화벽)는 [SoftEther VPN 경유 Linux 서버 작업 가이드](./softether_vpn_linux_server_ops.md)에서 다룹니다.

| 항목      | 내용                                                |
|-----------|-----------------------------------------------------|
| 언어      | C                                                   |
| 라이선스  | Apache 2.0                                          |
| 최신 버전 | v4.44-9807-rtm (빌드 2025-04-16, 2026-12-21 확인)   |
| GitHub    | https://github.com/SoftEtherVPN/SoftEtherVPN_Stable |

### 동작 원리

SoftEther VPN은 커널 가상 NIC(TAP, `tun` 모듈)와 Virtual Hub(소프트웨어 스위치)를 결합하여 Ethernet over HTTPS 터널을 구성합니다.

```
Linux Host
┌──────────────────────────────────────────────────────────────────┐
│  App (curl, ssh, ...)                                            │
│       |                                                          │
│  Kernel Routing Table                                            │
│       |                                                          │
│  [vpn_vpn0] TAP NIC  <---- vpnclient daemon (Ethernet/HTTPS) ───>│
│                              (Ethernet over HTTPS)               │
└──────────────────────────────────────────────────────────────────┘
```

```
                                      |
                              SoftEther VPN Server
                     ┌───────────────────────────────────────┐
                     │  Virtual Hub (software L2 switch)     │
                     │  ┌────────────┐  ┌────────────┐       │
                     │  │   NIC 1    │  │   NIC 2    │       │
                     │  └────────────┘  └────────────┘       │
                     └───────────────────────────────────────┘
```

- vpnclient 데몬이 서버와 TCP(443/992/1194) 연결을 맺고 Ethernet 프레임을 캡슐화합니다.
- 커널에 `vpn_<nicname>` TAP 인터페이스가 생성되며, IP 할당 후 트래픽이 흐릅니다.
- Virtual Hub는 소프트웨어 L2 스위치로, 연결된 클라이언트 간 Ethernet 프레임을 교환합니다.

### 서버 지원 프로토콜 및 포트

SoftEther Server는 단일 프로세스로 여러 프로토콜을 동시에 수신합니다.

| 프로토콜          | 기본 포트     | 클라이언트                                |
|-------------------|---------------|-------------------------------------------|
| SoftEther SSL-VPN | TCP 443, 992  | vpnclient (본 문서)                       |
| OpenVPN           | TCP/UDP 1194  | OpenVPN 클라이언트                        |
| L2TP/IPsec        | UDP 500, 4500 | Windows/macOS/iOS 기본 (Android 12+ 불가) |
| MS-SSTP           | TCP 443       | Windows 기본 VPN 클라이언트               |
| EtherIP/IPsec     | UDP 500, 4500 | Cisco 라우터 등                           |
| 관리 (vpncmd)     | TCP 5555      | vpncmd 원격 관리                          |

🟡 992 포트는 IANA telnets(Telnet over TLS) 번호를 재활용합니다. 443이 차단된 방화벽 환경에서 대체 포트로 사용합니다.

### 바이너리 종류

| 바이너리    | 역할                     |
|-------------|--------------------------|
| `vpnserver` | VPN 서버                 |
| `vpnclient` | VPN 클라이언트 (본 문서) |
| `vpnbridge` | 브리지 모드              |
| `vpncmd`    | CLI 관리 도구            |

[⬆ 목차로 돌아가기](#목차)

## 2. 설치 — Ubuntu

### 의존성 설치

```bash
apt update
apt install -y gcc make libssl-dev libreadline-dev libncurses-dev wget
```

### 소스 다운로드 및 빌드

```bash
wget https://github.com/SoftEtherVPN/SoftEtherVPN_Stable/releases/download/v4.44-9807-rtm/softether-vpnclient-v4.44-9807-rtm-2025.04.16-linux-x64-64bit.tar.gz
tar xzf softether-vpnclient-*.tar.gz
cd vpnclient
make
```

> v4.44 배포본의 `make`는 `ReadMeFirst_License.txt` 내용을 출력한 뒤 입력 없이 바로 `vpnclient`·`vpncmd`를 만듭니다. 사용 전에 같은 디렉터리의 라이선스 문서를 읽습니다(로컬 v4.44 Build 9807 `Makefile`·`.install.sh` 확인, 2026-12-21).

### 설치 디렉터리 이동

```bash
mv ~/vpnclient /opt/vpnclient
```

[⬆ 목차로 돌아가기](#목차)

## 3. 설치 — Rocky Linux

### 의존성 설치

```bash
dnf install -y gcc make openssl-devel readline-devel ncurses-devel wget
```

### 소스 다운로드 및 빌드

```bash
wget https://github.com/SoftEtherVPN/SoftEtherVPN_Stable/releases/download/v4.44-9807-rtm/softether-vpnclient-v4.44-9807-rtm-2025.04.16-linux-x64-64bit.tar.gz
tar xzf softether-vpnclient-*.tar.gz
cd vpnclient
make
```

> v4.44 배포본의 `make`는 `ReadMeFirst_License.txt` 내용을 출력한 뒤 입력 없이 바로 `vpnclient`·`vpncmd`를 만듭니다. 사용 전에 같은 디렉터리의 라이선스 문서를 읽습니다(로컬 v4.44 Build 9807 `Makefile`·`.install.sh` 확인, 2026-12-21).

### 설치 디렉터리 이동

```bash
mv ~/vpnclient /opt/vpnclient
```

[⬆ 목차로 돌아가기](#목차)

## 4. VPN 연결 설정

### vpnclient 시작 및 vpncmd 진입

```bash
cd /opt/vpnclient
./vpnclient start
./vpncmd
```

```
1. Management of VPN Server or VPN Bridge
2. Management of VPN Client    ← 클라이언트 명령어 (AccountCreate, NicCreate 등)
3. Use of VPN Tools (certificate creation and Network Traffic Speed Test Tool)

Select 1, 2 or 3: 2

Hostname of IP Address of Destination: (Enter 생략 — 로컬 클라이언트 관리)
```

> `AccountCreate` 는 클라이언트에서 실행합니다.
> "이 클라이언트가 어느 서버에, 어떤 계정으로 접속할지" 를 로컬에 등록하는 명령어입니다.
> `/SERVER`, `/USERNAME` 은 서버에 미리 생성된 계정 정보를 클라이언트에 등록하는 것입니다.

### 가상 NIC 생성

```
VPN Client> NicCreate vpn0
```

### 계정 생성

```
VPN Client> AccountCreate myconn /SERVER:192.0.2.1:443 /HUB:VPN /USERNAME:Secureuser123 /NICNAME:vpn0
```

| 파라미터    | 설명                        |
|-------------|-----------------------------|
| `/SERVER`   | VPN 서버 주소:포트          |
| `/HUB`      | 연결할 Virtual Hub 이름     |
| `/USERNAME` | VPN 계정 사용자명           |
| `/NICNAME`  | 연결에 사용할 가상 NIC 이름 |

### 패스워드 설정

```
VPN Client> AccountPasswordSet myconn /PASSWORD:<PASSWORD> /TYPE:standard
```

> `/TYPE` 옵션: `standard` (일반) 또는 `radius` (RADIUS 인증)

### 연결

```
VPN Client> AccountConnect myconn
```

### 연결 상태 확인

```
VPN Client> AccountStatusGet myconn
```

### 인증 방식 4종

SoftEther 클라이언트는 아래 4가지 인증 방식을 지원합니다.

| 인증 방식         | 명령어                | TYPE 옵션  | 비고                            |
|-------------------|-----------------------|------------|---------------------------------|
| 패스워드          | `AccountPasswordSet`  | `standard` | 일반 사용자명 + 패스워드        |
| RADIUS            | `AccountPasswordSet`  | `radius`   | RADIUS 서버 위임, OTP 연동 가능 |
| 클라이언트 인증서 | `AccountCertSet`      | —          | X.509 인증서 + 개인 키 파일     |
| 익명              | `AccountAnonymousSet` | —          | 인증 없음, 테스트용             |

#### 패스워드 인증 (standard / radius)

```
VPN Client> AccountPasswordSet myconn /PASSWORD:<PASSWORD> /TYPE:standard
```

#### 클라이언트 인증서 인증

```
# X.509 인증서(.crt)와 Base64 개인 키(.key)를 vpnclient가 읽을 수 있는 경로에 배치
VPN Client> AccountCertSet myconn /LOADCERT:/etc/vpn/client.crt /LOADKEY:/etc/vpn/client.key
```

#### 서버 인증서 검증 활성화

서버 인증서를 검증하면 MITM 공격을 방어할 수 있습니다.

```
# 서버가 제시하는 인증서 자체를 등록 (루트 CA로 검증하려면 CertAdd)
VPN Client> AccountServerCertSet myconn /LOADCERT:/etc/vpn/server.crt

# 검증 활성화
VPN Client> AccountServerCertEnable myconn

# 검증 비활성화: 중간자 공격에 노출되므로 시험에만 사용 (자체 서명 서버도 인증서를 등록하면 검증 가능)
# VPN Client> AccountServerCertDisable myconn
```

### Proxy 경유 연결

방화벽이 직접 TCP 443 연결을 차단하는 경우 HTTP/SOCKS 프록시를 경유합니다.

#### HTTP Proxy

```
VPN Client> AccountProxyHttp myconn /SERVER:proxy.example.com:8080
```

#### SOCKS Proxy

```
VPN Client> AccountProxySocks myconn /SERVER:proxy.example.com:1080
```

#### Proxy 해제

```
VPN Client> AccountProxyNone myconn
```

### 재연결 설정

연결 끊김 시 자동 재시도 횟수와 간격을 설정합니다.

```
# NUM: 재시도 횟수 (999 = 무한, 0 = 재시도 안 함), INTERVAL: 재시도 간격(초)
VPN Client> AccountRetrySet myconn /NUM:999 /INTERVAL:15
```

[⬆ 목차로 돌아가기](#목차)

## 5. IP 할당 및 확인

### DHCP로 IP 할당

```bash
# Ubuntu 24.04 (dhcpcd-base 기본, dhclient 없음). 원격 서버는 기본 경로 주의
dhcpcd vpn_vpn0

# Rocky Linux 8·9 (Rocky 10은 dhclient 제거, 고정 IP 사용)
dhclient vpn_vpn0
```

> 가상 NIC 이름은 `vpn_` + NicCreate 시 지정한 이름. 예: `vpn_vpn0`

### 연결 확인

```bash
ip addr show vpn_vpn0
ping -c 3 192.168.30.1   # VPN 안쪽 주소로 확인 (SecureNAT 게이트웨이 예)
```

### Full Tunnel 라우팅

모든 트래픽(0.0.0.0/0)을 VPN을 통해 라우팅합니다.

```bash
# 기존 기본 경로 확인
ip route show default

# VPN 서버 IP(192.0.2.1)만 현재 게이트웨이로 유지 (VPN 연결 유지용)
GW=$(ip route show default | awk '/via/{print $3; exit}')
ip route add 192.0.2.1 via "$GW"

# 기본 경로를 VPN 안 게이트웨이로 변경 (192.168.30.1은 SecureNAT 기본값)
ip route del default
ip route add default via 192.168.30.1 dev vpn_vpn0
```

🟡 Full Tunnel 적용 시 VPN 서버 IP 경로를 먼저 추가하지 않으면 VPN 연결이 끊깁니다. SSH로 접속한 원격 서버는 작업자 원본 IP 경로도 먼저 고정해야 합니다([서버 작업 가이드 6절](./softether_vpn_linux_server_ops.md#6-라우팅)).

### Split Tunnel 라우팅

특정 대역만 VPN으로 라우팅하고 나머지는 기존 경로를 유지합니다.

```bash
# 사내망(10.0.0.0/8)만 VPN으로 라우팅. VPN NIC과 다른 대역은 VPN 안 게이트웨이를 지정
ip route add 10.0.0.0/8 via 192.168.30.1 dev vpn_vpn0

# 여러 대역 추가
ip route add 172.16.0.0/12 via 192.168.30.1 dev vpn_vpn0
ip route add 192.168.0.0/16 via 192.168.30.1 dev vpn_vpn0
```

### 라우팅 확인

```bash
ip route show
ip route get 10.0.0.1      # 10.0.0.1 패킷이 어느 인터페이스로 나가는지 확인
```

### 연결 해제

```
# vpncmd 에서
VPN Client> AccountDisconnect myconn

# Full Tunnel로 기본 경로를 바꿨다면 쉘에서 원복 (eth0·$GW는 바꾸기 전 값)
# ip route replace default via "$GW" dev eth0
```

[⬆ 목차로 돌아가기](#목차)

## 6. systemd 서비스 등록

부팅 시 자동 시작이 필요한 경우 설정합니다.

```bash
cat << 'UNIT' > /etc/systemd/system/vpnclient.service
[Unit]
Description=SoftEther VPN Client
After=network.target

[Service]
Type=forking
ExecStart=/opt/vpnclient/vpnclient start
ExecStop=/opt/vpnclient/vpnclient stop
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
UNIT

/opt/vpnclient/vpnclient stop   # 4절에서 손으로 띄운 프로세스가 있으면 먼저 중지 (VPN 연결이 끊김)
systemctl daemon-reload
systemctl enable --now vpnclient
```

### 상태 확인

```bash
systemctl status vpnclient
```

[⬆ 목차로 돌아가기](#목차)

## 7. 주요 vpncmd 명령어

```bash
cd /opt/vpnclient && ./vpncmd
# 진입 후 2 선택 → Hostname Enter 생략
```

### 명령어 목록

#### 가상 NIC 관리

| 명령어                 | 설명               |
|------------------------|--------------------|
| `NicCreate <name>`     | 가상 NIC 생성      |
| `NicList`              | 가상 NIC 목록 확인 |
| `NicDelete <name>`     | 가상 NIC 삭제      |
| `NicEnable <name>`     | 가상 NIC 활성화    |
| `NicDisable <name>`    | 가상 NIC 비활성화  |
| `NicGetSetting <name>` | 가상 NIC 설정 확인 |

#### 계정 관리

| 명령어                                  | 설명                   |
|-----------------------------------------|------------------------|
| `AccountCreate <name> ...`              | VPN 계정 생성          |
| `AccountList`                           | 계정 목록 확인         |
| `AccountGet <name>`                     | 계정 상세 확인         |
| `AccountSet <name> ...`                 | 계정 기본 정보 수정    |
| `AccountRename <name> /NEW:<new>`       | 계정 이름 변경         |
| `AccountDelete <name>`                  | 계정 삭제              |
| `AccountExport <name> /SAVEPATH:<path>` | 계정 설정 내보내기     |
| `AccountImport <path>`                  | 계정 설정 가져오기     |
| `AccountStartupSet <name>`              | 부팅 시 자동 연결 등록 |
| `AccountStartupRemove <name>`           | 자동 연결 해제         |

#### 인증 설정

| 명령어                                          | 설명                   |
|-------------------------------------------------|------------------------|
| `AccountPasswordSet <name> /PASSWORD:x /TYPE:y` | 패스워드 인증 설정     |
| `AccountAnonymousSet <name>`                    | 익명 인증 설정         |
| `AccountCertSet <name> /LOADCERT:x /LOADKEY:y`  | 클라이언트 인증서 설정 |
| `AccountCertGet <name>`                         | 클라이언트 인증서 확인 |
| `AccountUsernameSet <name> /USERNAME:x`         | 사용자명 변경          |

#### 서버 인증서 검증

| 명령어                                         | 설명                      |
|------------------------------------------------|---------------------------|
| `AccountServerCertEnable <name>`               | 서버 인증서 검증 활성화   |
| `AccountServerCertDisable <name>`              | 서버 인증서 검증 비활성화 |
| `AccountServerCertSet <name> /LOADCERT:<path>` | 서버 개별 인증서 등록     |
| `AccountServerCertGet <name>`                  | 서버 개별 인증서 확인     |
| `AccountServerCertDelete <name>`               | 서버 개별 인증서 삭제     |

#### 연결 제어

| 명령어                                      | 설명                  |
|---------------------------------------------|-----------------------|
| `AccountConnect <name>`                     | VPN 연결              |
| `AccountDisconnect <name>`                  | VPN 연결 해제         |
| `AccountStatusGet <name>`                   | 연결 상태 확인        |
| `AccountRetrySet <name> /NUM:n /INTERVAL:s` | 재연결 횟수·간격 설정 |

#### 프록시 설정

| 명령어                                           | 설명              |
|--------------------------------------------------|-------------------|
| `AccountProxyNone <name>`                        | 직접 연결 (기본)  |
| `AccountProxyHttp <name> /SERVER:<host>:<port>`  | HTTP 프록시 경유  |
| `AccountProxySocks <name> /SERVER:<host>:<port>` | SOCKS 프록시 경유 |

#### 기타

| 명령어         | 설명                |
|----------------|---------------------|
| `VersionGet`   | vpnclient 버전 확인 |
| `PasswordSet`  | 관리 비밀번호 설정  |
| `RemoteEnable` | 원격 관리 허용      |
| `KeepEnable`   | Keep-Alive 활성화   |

### 계정 생성 ~ 삭제 전체 흐름

#### 생성

```
# 가상 NIC 생성 (최초 1회)
VPN Client> NicCreate vpn0

# 계정 생성 (대화형)
VPN Client> AccountCreate my_vpn
Destination VPN Server Host Name and Port Number: vpn.example.com:443
Destination Virtual Hub Name: VPN
Connecting User Name: Secureuser123
Used Virtual Network Adapter Name: vpn0

# 또는 한 줄로
VPN Client> AccountCreate my_vpn /SERVER:vpn.example.com:443 /HUB:VPN /USERNAME:Secureuser123 /NICNAME:vpn0

# 패스워드 설정 (standard: 일반 / radius: RADIUS+OTP)
VPN Client> AccountPasswordSet my_vpn /PASSWORD:<PASSWORD><OTP> /TYPE:radius
```

#### 확인

```
VPN Client> AccountList
VPN Client> AccountGet my_vpn
```

#### 연결 / 해제

```
VPN Client> AccountConnect my_vpn
VPN Client> AccountStatusGet my_vpn
VPN Client> AccountDisconnect my_vpn
```

#### 수정 (서버 주소 변경 등)

```
# 접속 대상만 변경 (인증·서버 인증서·재시도 설정은 유지, 새 값은 다음 연결부터 적용)
VPN Client> AccountDisconnect my_vpn
VPN Client> AccountSet my_vpn /SERVER:new-server.example.com:443 /HUB:VPN
# OTP 계정은 새 코드로 패스워드를 다시 설정. 서버 인증서 검증을 켰다면 새 서버 인증서도 등록
VPN Client> AccountPasswordSet my_vpn /PASSWORD:<PASSWORD><OTP> /TYPE:radius
VPN Client> AccountConnect my_vpn
```

#### 삭제

```
# 연결 중이면 먼저 해제
VPN Client> AccountDisconnect my_vpn
VPN Client> AccountDelete my_vpn

# NIC 도 삭제할 경우
VPN Client> NicDelete vpn0
```

[⬆ 목차로 돌아가기](#목차)

## 8. 트러블슈팅

### vpnclient start 실패

```bash
# 프로세스 확인
ps aux | grep vpnclient

# 로그 확인
ls /opt/vpnclient/client_log/
```

### 가상 NIC 미생성 (vpn_vpn0 없음)

```bash
# 커널 tun 모듈 로드 확인
lsmod | grep tun

# 없으면 로드
modprobe tun
```

### DHCP IP 미할당

```bash
# 수동 IP 설정
ip addr add 10.0.0.100/24 dev vpn_vpn0
ip link set vpn_vpn0 up   # 10.0.0.0/24 경로는 커널이 자동으로 추가
```

### 인증 실패

```
VPN Client> AccountPasswordSet myconn /PASSWORD:<PASSWORD> /TYPE:standard
```

> 서버 인증 방식이 RADIUS 인 경우 `/TYPE:radius` 로 변경

### Google OTP (TOTP) 연동 서버 접속

서버가 RADIUS + Google Authenticator 인증을 사용하는 경우,
패스워드를 `고정패스워드 + OTP 6자리` 를 붙여서 입력합니다.

```
VPN Client> AccountPasswordSet my_vpn /PASSWORD:<PASSWORD><OTP> /TYPE:radius
```

> 예: 고정 패스워드 `<PASSWORD>`, OTP 6자리 `<OTP>` → `<PASSWORD><OTP>` (공백 없이 이어 붙임)

| 확인 항목     | 내용                                   |
|---------------|----------------------------------------|
| 인증 타입     | `/TYPE:radius`                         |
| 패스워드 형식 | `고정패스워드` + `OTP 6자리` 연속 입력 |
| OTP 유효시간  | 30초 — 만료 전 입력 필요               |

#### 전체 연결 흐름 (Google OTP 서버 기준)

```
# 1. 계정 등록 확인
VPN Client> AccountList

# 2. RADIUS 패스워드 설정 (고정패스워드 + OTP 6자리)
VPN Client> AccountPasswordSet my_vpn /PASSWORD:<PASSWORD><OTP> /TYPE:radius

# 3. 연결
VPN Client> AccountConnect my_vpn

# 4. 연결 상태 확인
VPN Client> AccountStatusGet my_vpn

# 5. vpncmd 종료 후 IP 할당 (Ubuntu 24.04는 dhcpcd, 5절 참고)
exit
dhcpcd vpn_vpn0            # Rocky Linux 8·9는 dhclient vpn_vpn0
ip addr show vpn_vpn0
```

🟡 정확한 패스워드 형식은 서버 관리자에게 확인합니다. 서버 설정에 따라 OTP 단독 입력 방식일 수 있습니다.

### 연결이 반복적으로 끊기는 경우

```
# 1. AccountStatusGet으로 연결 상태 확인
VPN Client> AccountStatusGet myconn

# 2. 재연결 설정 확인 — 무한 재시도 설정 (999 = 무한)
VPN Client> AccountRetrySet myconn /NUM:999 /INTERVAL:15

# 3. 인터넷 연결 유지(Keep Alive) 기능 활성화
VPN Client> KeepEnable
# 기본값 그대로 지정한 예 (keepalive.softether.org:80, udp, 50초)
VPN Client> KeepSet /HOST:keepalive.softether.org:80 /PROTOCOL:udp /INTERVAL:50
```

🔵 Keep Alive 기능은 지정한 호스트로 임의 내용의 패킷을 주기적으로 보내 NAT·회선의 유휴 끊김을 막는 기능이며 VPN 세션 자체의 재연결 설정과는 별개입니다. 대상을 바꿀 때는 해당 패킷을 받아도 되는 자체 관리 호스트를 지정하고, 공용 DNS처럼 이 용도로 제공되지 않는 제3자 서버는 대상으로 쓰지 않습니다.

### 방화벽이 443을 차단하는 경우

SoftEther Server의 리스너 포트 우선순위 순서로 시도합니다.

```
# 443 차단 → 992 시도 (기존 계정의 접속 대상만 변경, 새 값은 다음 연결부터 적용)
VPN Client> AccountDisconnect myconn
VPN Client> AccountSet myconn /SERVER:192.0.2.1:992 /HUB:VPN
VPN Client> AccountConnect myconn

# 992 차단 → 1194 시도
VPN Client> AccountDisconnect myconn
VPN Client> AccountSet myconn /SERVER:192.0.2.1:1194 /HUB:VPN
VPN Client> AccountConnect myconn
```

🟡 포트 변경은 서버가 해당 포트에 리스너를 열어 두고 있는 경우에만 동작합니다.

### 라우팅 충돌 (VPN 연결 후 인터넷 불통)

Full Tunnel 설정 시 VPN 서버 IP 경로를 미리 추가하지 않아 발생합니다.

```bash
# 현재 기본 경로 확인
ip route show default

# VPN 서버 IP 직접 경로 추가 (VPN 연결용)
GW=$(ip route show default | awk '/via/{print $3; exit}')
ip route add 192.0.2.1 via "$GW"

# 기본 경로를 VPN 안 게이트웨이로 변경 (원격 서버는 작업자 원본 IP 경로도 먼저 고정)
ip route del default
ip route add default via 192.168.30.1 dev vpn_vpn0
```

### vpncmd 접속 불가 (Connection refused)

```bash
# vpnclient 프로세스 확인
ps aux | grep vpnclient

# 재시작
cd /opt/vpnclient
./vpnclient stop
sleep 2
./vpnclient start

# 클라이언트 관리 포트(9930) 리스닝 확인
ss -tlnp | grep 9930
```

[⬆ 목차로 돌아가기](#목차)

---

## 9. 타 VPN 클라이언트로 SoftEther 서버 접속

SoftEther VPN Server는 vpnclient 외에도 OS 기본 VPN 클라이언트로 접속할 수 있습니다.

### L2TP/IPsec (Windows / macOS / iOS)

SoftEther Server에서 L2TP 활성화 후, 각 OS 기본 VPN 클라이언트로 접속합니다. Android 12 이상에는 내장 L2TP 클라이언트가 없으므로 OpenVPN 클라이언트 등 다른 방식을 씁니다.

| 항목              | 값                |
|-------------------|-------------------|
| VPN 종류          | L2TP/IPsec        |
| 서버 주소         | SoftEther 서버 IP |
| 사전 공유 키(PSK) | 서버 설정 값      |
| 사용자명          | VPN 계정 사용자명 |
| 패스워드          | VPN 계정 패스워드 |

```bash
# Linux strongSwan 예시 (L2TP/IPsec 중 IPsec 구간만)
apt install -y strongswan xl2tpd

# /etc/ipsec.conf (아래 명령은 ipsec.conf·ipsec.secrets를 덮어쓰므로 먼저 백업. IPsec 구간만이며 xl2tpd·PPP 설정은 별도)
cat << 'IPSEC' > /etc/ipsec.conf
conn softether-l2tp
  authby=secret
  auto=start
  keyexchange=ikev1
  left=%defaultroute
  right=192.0.2.1
  type=transport
  leftprotoport=17/1701
  rightprotoport=17/1701
  esp=aes128-sha1-modp1024!
  ike=aes128-sha1-modp1024!
  ikelifetime=8h
  keylife=1h
IPSEC

# /etc/ipsec.secrets
echo ': PSK "SecKey123"' > /etc/ipsec.secrets
```

> 위 예시는 `ipsec.conf`(stroke 플러그인·starter) 방식이라 strongSwan 5.9.x 기준입니다. 6.0부터 stroke 플러그인이 기본 빌드에서 빠져(`--enable-stroke`로 따로 켜야 함) 배포판 패키지가 이를 포함하지 않으면 `swanctl.conf`(vici) 방식으로 설정해야 합니다.

### OpenVPN 클라이언트로 접속

SoftEther Server에서 OpenVPN 구성 파일(.ovpn)을 받아 사용합니다.

```bash
apt install -y openvpn

# 서버 관리자에게 받은 .ovpn 파일로 연결
openvpn --config softether-server.ovpn --daemon

# 연결 상태 확인
ip addr show tun0
```

### 프로토콜별 접속 방법 비교

| 클라이언트          | 프로토콜       | 포트         | 장점                       | 단점                           |
|---------------------|----------------|--------------|----------------------------|--------------------------------|
| vpnclient (본 문서) | SoftEther 독자 | TCP 443/992  | 방화벽 우회, 고성능        | SoftEther 클라이언트 설치 필요 |
| OS 기본 VPN         | L2TP/IPsec     | UDP 500/4500 | 설치 불필요                | NAT 환경 제약                  |
| OpenVPN 클라이언트  | OpenVPN        | TCP/UDP 1194 | 오픈소스, 광범위한 OS 지원 | 클라이언트 설치 필요           |
| Windows 기본 VPN    | MS-SSTP        | TCP 443      | Windows 내장               | Windows 전용                   |

> 관련 프로토콜 상세: [vpn_protocol_concepts.md](./vpn_protocol_concepts.md)

[⬆ 목차로 돌아가기](#목차)

## 참고 자료

- SoftEther VPN: [softether.org](https://www.softether.org/) — ★★★☆☆
- GitHub Releases: [github.com/SoftEtherVPN](https://github.com/SoftEtherVPN/SoftEtherVPN_Stable/releases) — ★★★☆☆
- vpncmd VPN Client 명령 레퍼런스: [softether.org 6.5](https://www.softether.org/4-docs/1-manual/6._Command_Line_Management_Utility_Manual/6.5_VPN_Client_Management_Command_Reference) — ★★★☆☆
- strongSwan 6.0.0 출시 공지(stroke 플러그인 기본 비활성): [strongswan.org](https://strongswan.org/blog/2024/12/03/strongswan-6.0.0-released.html) — ★★★☆☆
- 클라이언트 관리 포트·로그 폴더 상수: [GlobalConst.h](https://github.com/SoftEtherVPN/SoftEtherVPN_Stable/blob/master/src/GlobalConst.h), [Cedar.h](https://github.com/SoftEtherVPN/SoftEtherVPN_Stable/blob/master/src/Cedar/Cedar.h) — ★★★☆☆

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-05-11

**마지막 업데이트**: 2026-12-22

© 2026 siasia86. Licensed under CC BY 4.0.
