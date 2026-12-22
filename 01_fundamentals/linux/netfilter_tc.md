# netfilter / tc — 네트워크 제어
<!-- reference: _reference/linux_kernel_official_notes.md -->

Linux 패킷 필터링(netfilter/iptables)과 트래픽 제어(tc)를 정리합니다.

## 목차

| 섹션                                                                                             |
|--------------------------------------------------------------------------------------------------|
| [1. netfilter 개요](#1-netfilter-개요) / [2. iptables](#2-iptables) / [3. nftables](#3-nftables) |
| [4. tc — 트래픽 제어](#4-tc--트래픽-제어) / [5. 실무 예시](#5-실무-예시)                         |

---

## 1. netfilter 개요

커널 내 패킷 처리 프레임워크입니다. iptables/nftables는 netfilter 위에서 동작합니다. Cilium은 eBPF/XDP 기반으로 netfilter를 우회(bypass)하여 패킷을 처리합니다.

```
packet in
    │
    v
PREROUTING ──> (routing decision) ──> FORWARD ──> POSTROUTING ──> packet out
                    │
                    v
                 INPUT
                    │
                    v
               local process
                    │
                    v
                 OUTPUT
                    │
                    v
              POSTROUTING ──> packet out
```

### 체인과 테이블

| 테이블   | 용도           | 체인                                   |
|----------|----------------|----------------------------------------|
| `filter` | 패킷 허용/차단 | INPUT, FORWARD, OUTPUT                 |
| `nat`    | 주소 변환      | PREROUTING, INPUT, OUTPUT, POSTROUTING |
| `mangle` | 패킷 헤더 수정 | 모든 체인                              |
| `raw`    | 연결 추적 제외 | PREROUTING, OUTPUT                     |

[⬆ 목차로 돌아가기](#목차)

---

## 2. iptables

```bash
# 현재 규칙 확인
iptables -L -n -v
iptables -L -n -v -t nat

# 기본 정책 확인
iptables -L | grep policy

# 규칙 추가
iptables -A INPUT -p tcp --dport 22 -j ACCEPT
iptables -A INPUT -p tcp --dport 80 -j ACCEPT
iptables -A INPUT -j DROP   # 나머지 차단 (주의: 앞에 lo·ESTABLISHED,RELATED 허용 규칙이 없으면 응답 패킷까지 막혀 원격 접속이 끊길 수 있음)

# 규칙 삽입 (맨 앞)
iptables -I INPUT 1 -s 10.0.0.0/8 -j ACCEPT

# 규칙 삭제
iptables -D INPUT -p tcp --dport 80 -j ACCEPT
iptables -D INPUT 3   # 3번째 규칙 삭제

# 체인 초기화
iptables -F INPUT
iptables -F   # 전체 초기화 (기본 정책이 DROP이면 규칙만 지워져 원격 접속이 끊길 수 있음)
```

`iptables` 명령으로 넣은 규칙은 재부팅하면 사라집니다. 저장은 `iptables-save`로 하고, 부팅 때 불러오는 방법은 배포판마다 다릅니다(Debian 계열 `iptables-persistent`의 `/etc/iptables/rules.v4`, RHEL 계열 `iptables-services`의 `/etc/sysconfig/iptables`). 최근 배포판의 `iptables`는 nftables 위에서 동작하는 `iptables-nft`인 경우가 많으며 `iptables -V` 출력의 `(nf_tables)`·`(legacy)`로 구분합니다. 두 방식의 규칙을 섞어 쓰지 않습니다.

```bash
iptables -V
iptables-save > /etc/iptables/rules.v4   # Debian 계열 예
```

### NAT 설정

```bash
# SNAT — 내부 → 외부 (IP 마스커레이딩)
iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE

# DNAT — 포트 포워딩
iptables -t nat -A PREROUTING -p tcp --dport 8080 -j DNAT --to-destination 192.168.1.10:80

# IP 포워딩 활성화
echo 1 > /proc/sys/net/ipv4/ip_forward
```

### conntrack — 연결 상태 추적

```bash
# 현재 연결 상태 확인
conntrack -L
conntrack -L | grep ESTABLISHED | wc -l

# 특정 연결 삭제
conntrack -D -s 203.0.113.4

# conntrack 테이블 크기
cat /proc/sys/net/netfilter/nf_conntrack_max
cat /proc/sys/net/netfilter/nf_conntrack_count  # 현재 사용량
```

[⬆ 목차로 돌아가기](#목차)

---

## 3. nftables

iptables의 현대적 대안입니다. 배포판과 릴리스에 따라 기본 방화벽 백엔드가 다르므로 현재 규칙과 설치 상태를 확인합니다.

```bash
# 현재 규칙 확인
nft list ruleset

# 테이블/체인 생성
# 주의: policy drop 체인은 만든 즉시 적용되므로 SSH로 원격 작업 중이면 허용 규칙을 넣기 전에 접속이 끊길 수 있음
#       원격에서는 규칙 전체를 파일로 작성해 nft -f로 한 번에 적용하거나 policy accept로 만든 뒤 마지막에 drop으로 바꿈
nft add table inet filter
nft add chain inet filter input { type filter hook input priority 0 \; policy drop \; }

# 규칙 추가
nft add rule inet filter input iifname lo accept          # 없으면 127.0.0.1 통신(로컬 DNS 스텁 등)까지 막힘
# IPv6 이웃 탐색을 허용하지 않으면 inet 테이블의 drop 정책에서 IPv6 통신이 끊김
nft add rule inet filter input icmpv6 type { nd-neighbor-solicit, nd-neighbor-advert, nd-router-advert } accept
nft add rule inet filter input tcp dport 22 accept
nft add rule inet filter input tcp dport { 80, 443 } accept
nft add rule inet filter input ct state established,related accept

# 규칙 삭제
nft delete rule inet filter input handle <handle_id>

# 영구 저장 (다시 불러올 때 규칙이 중복되지 않도록 맨 앞에 flush ruleset)
# 파일 위치: Debian 계열 /etc/nftables.conf, RHEL 계열 /etc/sysconfig/nftables.conf (아래 명령은 Debian 경로, RHEL은 바꿔 씀)
echo 'flush ruleset' > /etc/nftables.conf
nft list ruleset >> /etc/nftables.conf
nft -c -f /etc/nftables.conf   # 적용하지 않고 문법만 검사
systemctl enable nftables
```

[⬆ 목차로 돌아가기](#목차)

---

## 4. tc — 트래픽 제어

네트워크 대역폭 제한, 지연 추가, 패킷 손실 시뮬레이션에 사용합니다.

### 기본 개념

```
egress queue (qdisc)
┌─────────────────────────────┐
│  root qdisc                 │
│  ├── class 1:1 (total 100M) │
│  │   ├── class 1:10 (web)   │
│  │   └── class 1:20 (db)    │
└─────────────────────────────┘
```

### 대역폭 제한 (TBF)

```bash
# eth0 packet out 10Mbps 제한
# burst(버퍼)는 최소 rate/HZ 바이트 필요. tc-tbf(8): 10mbit에 최소 약 10KB. 작으면 패킷이 버려져 설정 속도에 못 미침
tc qdisc add dev eth0 root tbf rate 10mbit burst 16kb latency 400ms

# 확인
tc qdisc show dev eth0

# 제거
tc qdisc del dev eth0 root

# 수신 제한 (IFB 사용)
modprobe ifb
ip link set ifb0 up
tc qdisc add dev eth0 ingress
tc filter add dev eth0 parent ffff: protocol ip u32 match u32 0 0 action mirred egress redirect dev ifb0
tc qdisc add dev ifb0 root tbf rate 10mbit burst 16kb latency 400ms

# 수신 제한 제거
tc qdisc del dev eth0 ingress
tc qdisc del dev ifb0 root
```

### 네트워크 장애 시뮬레이션 (netem)

```bash
# 아래 예는 각각 독립 예시. root qdisc가 이미 있으면 add가 "File exists"로 실패하므로
# 값을 바꿀 때는 add 대신 change 또는 replace를 씀

# 100ms 지연 추가
tc qdisc add dev eth0 root netem delay 100ms

# 지연 + 지터 (100ms ± 20ms)
tc qdisc add dev eth0 root netem delay 100ms 20ms

# 패킷 손실 1%
tc qdisc add dev eth0 root netem loss 1%

# 패킷 손상 0.1%
tc qdisc add dev eth0 root netem corrupt 0.1%

# 패킷 순서 뒤섞기
tc qdisc add dev eth0 root netem reorder 25% delay 10ms

# 복합 적용 (지연 + 손실)
tc qdisc add dev eth0 root netem delay 50ms loss 2%

# 제거
tc qdisc del dev eth0 root
```

### HTB — 계층적 대역폭 분배

```bash
# total 100Mbps, web 60Mbps guaranteed, db 40Mbps guaranteed
# default 30: 필터에 걸리지 않은 트래픽은 1:30으로 보냄. 1:30 class가 없으면 미분류 트래픽은 제한 없이 나감
tc qdisc add dev eth0 root handle 1: htb default 30
tc class add dev eth0 parent 1: classid 1:1 htb rate 100mbit
tc class add dev eth0 parent 1:1 classid 1:10 htb rate 60mbit ceil 100mbit
tc class add dev eth0 parent 1:1 classid 1:20 htb rate 40mbit ceil 100mbit

# 필터로 트래픽 분류
# dport는 나가는 패킷의 목적지 포트(상대 서버의 80·5432). 이 장비가 web·DB 서버라 응답을 제한하려면 sport로 바꿈
tc filter add dev eth0 parent 1: protocol ip prio 1 u32 \
  match ip dport 80 0xffff flowid 1:10
tc filter add dev eth0 parent 1: protocol ip prio 1 u32 \
  match ip dport 5432 0xffff flowid 1:20
```

[⬆ 목차로 돌아가기](#목차)

---

## 5. 실무 예시

### 백업 스크립트 네트워크 제한

```bash
# 백업 실행 전 대역폭 제한
# 주의: SSH를 포함한 eth0의 모든 송신이 제한되고, 중간에 중단하면 제한이 남음. rsync만 제한하려면 rsync --bwlimit=6m
tc qdisc add dev eth0 root tbf rate 50mbit burst 64kb latency 400ms
rsync -av /data/ backup@remote:/backup/
tc qdisc del dev eth0 root
```

### 네트워크 장애 테스트

```bash
# 스테이징 환경에서 네트워크 불안정 시뮬레이션
tc qdisc add dev eth0 root netem delay 200ms loss 5%
# 애플리케이션 동작 확인
tc qdisc del dev eth0 root
```

### conntrack 고갈 대응

```bash
# conntrack 테이블 고갈 확인
dmesg | grep "nf_conntrack: table full"

# 한도 증가
echo 1000000 > /proc/sys/net/netfilter/nf_conntrack_max
echo "net.netfilter.nf_conntrack_max = 1000000" > /etc/sysctl.d/90-conntrack.conf
# nf_conntrack 모듈이 sysctl 적용보다 늦게 적재되면 부팅 때 값이 빠질 수 있음 ([sysctl 문서 9절](./sysctl_kernel_parameters.md#9-장애-점검))

# 타임아웃 단축 (기본 432000초 = 5일). 아래는 1일(86400초) 예
# 주의: 이 시간 넘게 패킷이 없는 연결은 conntrack 항목이 지워져 NAT·상태 기반 방화벽에서 끊길 수 있음
#       NAT 장비의 확립된 TCP 유휴 시간은 RFC 5382 기준 2시간 4분(7440초) 이상
echo 86400 > /proc/sys/net/netfilter/nf_conntrack_tcp_timeout_established
```

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- Linux tc man page: [man7.org/linux/man-pages/man8/tc.8.html](https://man7.org/linux/man-pages/man8/tc.8.html) — ★★★☆☆
- tc-tbf(8) man page (burst 최소 크기): [man7.org/linux/man-pages/man8/tc-tbf.8.html](https://man7.org/linux/man-pages/man8/tc-tbf.8.html) — ★★★☆☆ (확인일 2026-11-16)
- netfilter: [netfilter.org/documentation](https://www.netfilter.org/documentation/) — ★★★☆☆
- Linux Kernel Docs nf_conntrack sysctl: [docs.kernel.org/networking/nf_conntrack-sysctl.html](https://docs.kernel.org/networking/nf_conntrack-sysctl.html) — ★★★☆☆
- Linux 커널 소스 sch_htb.c (기본 class가 없으면 direct 처리): [github.com/torvalds/linux](https://github.com/torvalds/linux/blob/master/net/sched/sch_htb.c) — ★★★☆☆
- [ebpf.md](ebpf.md)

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

**마지막 업데이트**: 2026-12-22

© 2026 siasia86. Licensed under CC BY 4.0.
