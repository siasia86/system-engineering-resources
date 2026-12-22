# 방화벽 - iptables / nftables

## 목차

| 섹션                                                                                                                         |
|------------------------------------------------------------------------------------------------------------------------------|
| [1. iptables 기초](#1-iptables-기초) / [2. iptables 실전 룰셋](#2-iptables-실전-룰셋) / [3. nftables 기초](#3-nftables-기초) |
| [4. nftables 실전 룰셋](#4-nftables-실전-룰셋) / [5. iptables vs nftables 비교](#5-iptables-vs-nftables-비교)                |

---

## 1. iptables 기초

### 체인 구조

```
Incoming packet
    │
    v
PREROUTING (nat)
    │
    ├─ to local process ──> INPUT ──> local process
    │
    └─ to forward ──> FORWARD ──> POSTROUTING ──> send
                                       ^
local process ──> OUTPUT ──────────────┘
```

수신 패킷은 PREROUTING을 지난 뒤 로컬 프로세스 대상이면 INPUT으로, 포워딩 대상이면 FORWARD → POSTROUTING으로 갑니다. 로컬 프로세스가 보내는 패킷은 OUTPUT을 지나 POSTROUTING으로 나갑니다.

### 기본 명령어

```bash
# 규칙 목록 (번호 포함)
sudo iptables -L -n -v --line-numbers

# 규칙 추가 (끝에)
sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT

# 규칙 삽입 (앞에)
sudo iptables -I INPUT 1 -p tcp --dport 22 -j ACCEPT

# 규칙 삭제 (번호로)
sudo iptables -D INPUT 3

# 체인 기본 정책 설정
sudo iptables -P INPUT DROP
sudo iptables -P FORWARD DROP
sudo iptables -P OUTPUT ACCEPT

# 규칙 저장 (Ubuntu, iptables-persistent 패키지)
sudo sh -c 'iptables-save > /etc/iptables/rules.v4'
```

[⬆ 목차로 돌아가기](#목차)

---

## 2. iptables 실전 룰셋

```bash
#!/bin/bash
# 기본 서버 방화벽 룰셋

IPT="sudo iptables"

# 기존 규칙 초기화
$IPT -F
$IPT -X
$IPT -Z

# 기본 정책: 모두 차단
$IPT -P INPUT DROP
$IPT -P FORWARD DROP
$IPT -P OUTPUT ACCEPT

# loopback 허용
$IPT -A INPUT -i lo -j ACCEPT

# 기존 연결 허용 (Stateful)
$IPT -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT

# ICMP (ping) 허용
$IPT -A INPUT -p icmp --icmp-type echo-request -m limit --limit 1/s -j ACCEPT

# SSH (Rate Limiting 포함)
$IPT -A INPUT -p tcp --dport 22 -m conntrack --ctstate NEW \
    -m recent --set --name SSH
$IPT -A INPUT -p tcp --dport 22 -m conntrack --ctstate NEW \
    -m recent --update --seconds 60 --hitcount 4 --name SSH -j DROP
$IPT -A INPUT -p tcp --dport 22 -j ACCEPT

# HTTP/HTTPS
$IPT -A INPUT -p tcp -m multiport --dports 80,443 -j ACCEPT

# 나머지 차단 및 로깅
$IPT -A INPUT -m limit --limit 5/min -j LOG --log-prefix "iptables-DROP: "
$IPT -A INPUT -j DROP
```

> 이 룰셋은 IPv4(`iptables`)에만 적용되며 IPv6는 `ip6tables` 또는 nftables `inet` 테이블로 따로 설정해야 합니다. 원격(SSH)으로 적용하면 초기화와 DROP 정책 사이에 접속이 끊길 수 있으므로 콘솔 접근을 확보하거나, 확인 응답이 없으면 이전 규칙으로 되돌리는 `iptables-apply`로 적용합니다. 위처럼 스크립트로 만든 룰셋은 파일 인자가 아니라 `-c`로 실행합니다(`sudo iptables-apply -c ./firewall.sh`, 스크립트에 실행 권한 필요). `-F`·`-X`와 `FORWARD` DROP은 Docker·libvirt·fail2ban 등이 만든 `filter` 테이블 규칙도 지우거나 막으므로, 이런 서비스가 있는 서버에는 그대로 적용하지 않습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 3. nftables 기초

iptables 후속. 단일 프레임워크로 IPv4/IPv6/ARP 통합 관리.

```bash
# 설치 및 활성화
sudo apt install nftables
sudo systemctl enable --now nftables

# 현재 규칙 확인
sudo nft list ruleset

# 규칙 파일 적용
sudo nft -f /etc/nftables.conf

# 규칙 저장 (재적용 때 기존 규칙과 겹치지 않도록 flush ruleset을 앞에 둠)
sudo sh -c 'echo "flush ruleset" > /etc/nftables.conf; nft list ruleset >> /etc/nftables.conf'
```

`nft list ruleset`은 커널의 전체 규칙을 출력하므로(nft(8)) Docker·libvirt 등이 실행 중에 만든 테이블(iptables-nft로 만든 규칙 포함)도 함께 저장됩니다. 저장한 파일에서 직접 관리하는 테이블만 남기고, 맨 앞의 `flush ruleset`은 다시 적용할 때 이런 도구의 규칙까지 지우므로 해당 서비스를 재시작해 규칙을 다시 만들게 합니다.

### 기본 구조

```nft
table <family> <name> {
    chain <name> {
        type <type> hook <hook> priority <priority>; policy <policy>;
        <rule>
    }
}
```

| 항목     | 값                                                            |
|----------|---------------------------------------------------------------|
| family   | `ip` / `ip6` / `inet` (IPv4+IPv6) / `arp`                     |
| type     | `filter` / `nat` / `route`                                    |
| hook     | `prerouting` / `input` / `forward` / `output` / `postrouting` |
| priority | 숫자 (낮을수록 먼저 처리), `filter`=0                         |

[⬆ 목차로 돌아가기](#목차)

---

## 4. nftables 실전 룰셋

```bash
# /etc/nftables.conf

flush ruleset

table inet filter {

    # 차단 IP 집합 (동적 관리)
    set blocklist {
        type ipv4_addr
        flags dynamic, timeout
        timeout 1h
    }

    chain input {
        type filter hook input priority filter; policy drop;

        # loopback
        iif lo accept

        # 기존 연결
        ct state established,related accept

        # blocklist 차단
        ip saddr @blocklist drop

        # ICMP
        ip protocol icmp icmp type echo-request limit rate 1/second accept

        # ICMPv6 neighbor discovery (inet 테이블에서 막으면 IPv6 연결이 끊김)
        icmpv6 type { nd-neighbor-solicit, nd-router-advert, nd-neighbor-advert } accept

        # SSH (brute-force 방어 — meter 사용, 버전 호환성 높음)
        tcp dport 22 ct state new meter ssh-meter { ip saddr limit rate over 3/minute } drop
        tcp dport 22 accept

        # HTTP/HTTPS
        tcp dport { 80, 443 } accept

        # 로깅 후 차단
        limit rate 5/minute log prefix "nft-DROP: "
        drop
    }

    chain forward {
        type filter hook forward priority filter; policy drop;
    }

    chain output {
        type filter hook output priority filter; policy accept;
    }
}
```

```bash
# 동적 blocklist 관리
sudo nft add element inet filter blocklist { 192.0.2.1 }
sudo nft delete element inet filter blocklist { 192.0.2.1 }
sudo nft list set inet filter blocklist
```

> `flush ruleset`은 이 파일의 테이블뿐 아니라 Docker, libvirt, fail2ban 등이 만든 테이블까지 모두 지웁니다. 이런 서비스가 있는 서버에서는 `flush ruleset` 대신 `table inet filter { ... }` 정의 앞에 `table inet filter`와 `delete table inet filter` 두 줄을 두어 자기 테이블만 다시 만들거나(`nft -c -f`로 문법 확인), 적용 후 해당 서비스를 다시 시작해 규칙을 복구합니다. 위 룰셋의 `blocklist`와 `meter`는 `ip saddr`만 다루므로 IPv6 출발지는 제한되지 않습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 5. iptables vs nftables 비교

| 구분         | iptables                  | nftables                       |
|--------------|---------------------------|--------------------------------|
| IPv4/IPv6    | 별도 명령어 (`ip6tables`) | `inet` family로 통합           |
| 성능         | 선형 탐색                 | 해시/집합 기반, 빠름           |
| 동적 집합    | ipset 별도 설치 필요      | 내장 (`set`, `map`)            |
| 문법         | 명령어 기반               | 선언형 설정 파일               |
| 커널 지원    | 2.4~                      | 3.13~ (권장 4.x~)              |
| 마이그레이션 | -                         | `iptables-translate` 변환 도구 |

```bash
# iptables 규칙을 nftables 문법으로 변환
iptables-translate -A INPUT -p tcp --dport 22 -j ACCEPT
# 출력(iptables 1.8.10): nft 'add rule ip filter INPUT tcp dport 22 counter accept'
```

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- nftables Wiki: [wiki.nftables.org](https://wiki.nftables.org/) — ★★★☆☆
- iptables man page: [netfilter.org](https://www.netfilter.org/documentation/) — ★★★☆☆
- nftables meters (rate limiting): [wiki.nftables.org/wiki-nftables/index.php/Meters](https://wiki.nftables.org/wiki-nftables/index.php/Meters) — ★★★☆☆
- Netfilter conntrack: [conntrack-tools.netfilter.org](https://conntrack-tools.netfilter.org/) — ★★★☆☆
- iptables 프로젝트(지원 커널 2.4 이상): [netfilter.org/projects/iptables](https://www.netfilter.org/projects/iptables/index.html) — ★★★☆☆
- nftables 룰셋 저장·복원: [Operations at ruleset level](https://wiki.nftables.org/wiki-nftables/index.php/Operations_at_ruleset_level) — ★★★☆☆
- iptables-apply(8)(원격 적용 후 미확인 시 자동 복원): [man7.org](https://man7.org/linux/man-pages/man8/iptables-apply.8.html) — ★★★☆☆
- nftables 워크스테이션 기본 룰셋(ICMPv6 neighbor discovery 허용): [wiki.nftables.org](https://wiki.nftables.org/wiki-nftables/index.php/Simple_ruleset_for_a_workstation) — ★★★☆☆ (확인일 2026-11-16)

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-05-03

**마지막 업데이트**: 2026-12-22

© 2026 siasia86. Licensed under CC BY 4.0.
