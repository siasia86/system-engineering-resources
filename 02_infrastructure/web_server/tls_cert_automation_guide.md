# TLS 인증서 자동화 가이드
<!-- reference: _reference/tls_cert_lifecycle_official_notes.md -->

사내에서 운영하는 Linux Apache·nginx 웹 서버의 인증서를 발급·배포·갱신하는 방법을 정리합니다. 접속 이름이 **소유한 공개 도메인** 아래에 있는 경우를 중심으로 하며, 웹 서버를 인터넷에 열 필요는 없습니다. 만료 감시는 [TLS 인증서 만료 감시 가이드](../../04_security/hardening/tls_certificate_expiry_monitoring.md), HAProxy 내장 ACME는 [HAProxy ACME 가이드](haproxy_acme_guide.md)를 봅니다.

> 확인일 2026-12-23. 배포 스크립트는 `nginx:1.30` 컨테이너(nginx 1.30.7)에서 사설 CA 인증서로 시험했습니다. 실제 certbot 발급, SSH 배포, Route 53 정책은 실행하지 않았고, Apache는 설정 지시어 검사만 했습니다([12절](#12-시험-범위)).

## 목차

| 단계 | 섹션                                                                                                      |
|------|-----------------------------------------------------------------------------------------------------------|
| 선택 | [1. 왜 자동화인가](#1-왜-자동화인가) / [2. 방식 선택](#2-방식-선택) / [3. 구성](#3-구성)                  |
| 구축 | [4. DNS API 권한](#4-dns-api-권한) / [5. 발급 서버](#5-발급-서버) / [6. 웹 서버](#6-웹-서버)              |
| 구축 | [7. 배포 스크립트](#7-배포-스크립트) / [8. Apache·nginx 설정](#8-apachenginx-설정)                        |
| 운영 | [9. 구매한 인증서와 OpenBao](#9-구매한-인증서와-openbao) / [10. 여러 CA 함께 쓰기](#10-여러-ca-함께-쓰기) |
| 운영 | [11. 감시와 문제 해결](#11-감시와-문제-해결) / [12. 시험 범위](#12-시험-범위)                             |

---

## 1. 왜 자동화인가

공인 TLS 인증서의 최대 유효 기간이 줄고 있습니다.

| 발급일                  | 최대 유효 기간 |
|-------------------------|----------------|
| 2026-03-15 ~ 2027-03-14 | 200일          |
| 2027-03-15 ~ 2029-03-14 | 100일          |
| 2029-03-15 이후         | 47일           |

1년 상품을 구매해도 중간에 다시 발급받아 설치해야 합니다. 인증서가 여러 장이면 수동 작업은 곧 누락으로 이어집니다.

[⬆ 목차로 돌아가기](#목차)

---

## 2. 방식 선택

| 상황                                                   | 방식                             | 이유                                                       |
|--------------------------------------------------------|----------------------------------|------------------------------------------------------------|
| 소유한 공개 도메인 아래 이름, DNS를 API로 고칠 수 있음 | Let's Encrypt `dns-01` (이 문서) | CA 운영과 단말의 CA 배포가 없음                            |
| `.local`·`.internal` 같은 사내 전용 이름, 인터넷 차단  | 사설 CA(step-ca, OpenBao PKI)    | 공인 CA가 발급하지 않음. 모든 단말에 root 인증서 배포 필요 |
| Windows 도메인 PC와 IIS가 대부분                       | AD CS                            | 그룹 정책으로 CA 배포와 자동 등록                          |
| Kubernetes 안의 서비스                                 | cert-manager                     | 위 CA에 연결해 사용                                        |

OpenBao PKI는 자기 CA가 발급한 인증서를 다루는 사설 CA입니다. 인증서만 필요하고 공개 도메인을 쓴다면 도입할 이유가 적습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 3. 구성

```text
+------------------+   TXT record    +----------------+
|  issuer server   | --------------> |  public DNS    |
|  certbot         |                 +-------+--------+
|  DNS API key     |                         | verify
|                  | <---- certificate ----- | Let's Encrypt
+--------+---------+
         | scp + ssh (deploy hook)
         v
   web server 1, web server 2, ...   (private network)
```

| 방식                     | 장점                        | 단점                                |
|--------------------------|-----------------------------|-------------------------------------|
| 발급 서버 1대에서 배포   | DNS API 키가 한 곳에만 있음 | 배포 스크립트와 SSH 키 관리가 필요  |
| 웹 서버마다 certbot 실행 | 배포 단계가 없음            | 모든 웹 서버에 DNS 변경 권한이 생김 |

Let's Encrypt는 DNS API의 전체 권한을 웹 서버에 두는 것이 위험하다고 안내합니다. 이 문서는 첫 번째 방식을 씁니다.

- 인증은 DNS TXT 레코드로 하므로 웹 서버의 주소는 사내 DNS에만 있어도 됩니다.
- 발급된 인증서의 이름은 공개 기록(Certificate Transparency)에 남습니다. 이름을 숨겨야 하면 와일드카드를 검토하되, 개인 키를 여러 서버가 함께 쓰게 됩니다.
- 등록 도메인 하나에 7일마다 새 인증서 50장까지입니다. ACME 갱신 정보(ARI)를 쓰는 갱신은 이 제한에서 빠집니다. 처음 옮길 때 대상이 많으면 나눠 발급합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 4. DNS API 권한

발급 서버의 키는 인증에 쓰는 TXT 레코드만 바꿀 수 있게 좁힙니다. Route 53이면 zone과 레코드 이름, 타입을 조건으로 제한할 수 있습니다. 아래는 예시이며 `<ZONE_ID>`와 이름을 바꿉니다.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["route53:ListHostedZones", "route53:GetChange"],
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": "route53:ChangeResourceRecordSets",
      "Resource": "arn:aws:route53:::hostedzone/<ZONE_ID>",
      "Condition": {
        "ForAllValues:StringEquals": {
          "route53:ChangeResourceRecordSetsRecordTypes": ["TXT"],
          "route53:ChangeResourceRecordSetsNormalizedRecordNames": ["_acme-challenge.app.example.com"]
        }
      }
    }
  ]
}
```

- 다른 DNS 서비스는 그 서비스의 토큰 권한 범위를 확인합니다.
- 권한을 좁힐 수 없으면 `_acme-challenge` 이름을 CNAME으로 검증 전용 zone에 넘기는 방법이 있습니다. acme.sh는 `--challenge-alias`로 지원합니다. certbot은 쓰는 DNS 플러그인이 CNAME을 따라가는지 먼저 시험합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 5. 발급 서버

SSH 키를 만들고 배포 hook과 대상 목록을 둡니다.

```bash
sudo ssh-keygen -t ed25519 -f /root/.ssh/certdeploy -N ''
```

```bash
sudo install -D -m 755 push-cert.sh /etc/letsencrypt/renewal-hooks/deploy/push-cert.sh
```

```bash
sudo mkdir -p /etc/cert-push && echo web1.example.com | sudo tee -a /etc/cert-push/app.example.com.hosts
```

먼저 저장 없이 인증만 시험한 뒤 발급합니다. `<plugin>`은 DNS 서비스의 certbot 플러그인 이름(`route53`, `cloudflare` 등)입니다.

```bash
sudo certbot certonly --dry-run --dns-<plugin> -d app.example.com
```

```bash
sudo certbot certonly --dns-<plugin> -d app.example.com
```

- certbot 3.2.0부터 `renewal-hooks/deploy`의 스크립트는 `certonly`에서도 실행됩니다. 그보다 낮은 판은 `renew` 때만 실행되므로 첫 배포를 직접 실행합니다.
- 자동 갱신 예약이 있는지 `systemctl list-timers`로 확인합니다.

첫 배포 또는 다시 배포:

```bash
sudo env RENEWED_LINEAGE=/etc/letsencrypt/live/app.example.com /etc/letsencrypt/renewal-hooks/deploy/push-cert.sh
```

[⬆ 목차로 돌아가기](#목차)

---

## 6. 웹 서버

```bash
sudo useradd -m certdeploy
```

```bash
sudo install -d -o certdeploy -g certdeploy -m 700 /home/certdeploy/incoming /home/certdeploy/incoming/app.example.com
```

```bash
sudo install -m 755 install-cert /usr/local/sbin/install-cert
```

```bash
echo 'certdeploy ALL=(root) NOPASSWD: /usr/local/sbin/install-cert' | sudo tee /etc/sudoers.d/certdeploy && sudo chmod 440 /etc/sudoers.d/certdeploy && sudo visudo -cf /etc/sudoers.d/certdeploy
```

발급 서버의 `certdeploy.pub`을 `/home/certdeploy/.ssh/authorized_keys`에 넣고 접속 원본을 제한합니다.

```text
from="192.0.2.10",restrict ssh-ed25519 AAAA... certdeploy
```

발급 서버에서 `sudo ssh -i /root/.ssh/certdeploy certdeploy@web1.example.com true`를 한 번 실행해 호스트 키 지문을 확인하고 저장합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 7. 배포 스크립트

### push-cert.sh (발급 서버)

```bash
#!/usr/bin/env bash
# certbot deploy hook. 대상 서버 목록: /etc/cert-push/<인증서 이름>.hosts (한 줄에 하나)
set -euo pipefail
name=$(basename "${RENEWED_LINEAGE:?}")
list=/etc/cert-push/$name.hosts
[[ -f $list ]] || exit 0
ssh_opts=(-i /root/.ssh/certdeploy -o BatchMode=yes -o ConnectTimeout=10)
failed=0
while read -r host || [[ -n $host ]]; do
    [[ -z $host || $host == \#* ]] && continue
    if scp -q "${ssh_opts[@]}" "$RENEWED_LINEAGE"/{fullchain,privkey}.pem "certdeploy@$host:incoming/$name/" &&
       ssh -n "${ssh_opts[@]}" "certdeploy@$host" "sudo /usr/local/sbin/install-cert $name"; then
        echo "OK   $host"
    else
        echo "FAIL $host" >&2
        failed=1
    fi
done < "$list"
exit "$failed"
```

### install-cert (웹 서버)

```bash
#!/usr/bin/env bash
# 사용: install-cert <인증서 이름>   (웹 서버에서 root로 실행)
set -euo pipefail
name=${1:?usage: install-cert <name>}
[[ $name =~ ^[a-z0-9][a-z0-9.-]*$ ]] || { echo "bad name" >&2; exit 2; }
src=/home/certdeploy/incoming/$name
dst=/etc/ssl/acme/$name
tmp=$(mktemp -d)
trap 'rm -rf "$tmp"' EXIT

for f in fullchain.pem privkey.pem; do
    [[ -f $src/$f && ! -L $src/$f ]] || { echo "missing $f" >&2; exit 3; }
    cp "$src/$f" "$tmp/$f"
done

# 인증서와 개인 키가 짝인지, 만료가 임박하지 않았는지 확인
[[ "$(openssl x509 -in "$tmp/fullchain.pem" -noout -pubkey)" == "$(openssl pkey -in "$tmp/privkey.pem" -passin pass: -pubout)" ]] \
    || { echo "key does not match certificate, or key is encrypted" >&2; exit 4; }
openssl x509 -in "$tmp/fullchain.pem" -noout -checkend 86400 >/dev/null \
    || { echo "certificate expires within 1 day" >&2; exit 5; }

install -d -m 700 "$dst"
old=0
if [[ -f $dst/fullchain.pem ]]; then
    cp -p "$dst/fullchain.pem" "$tmp/old-fullchain.pem"
    cp -p "$dst/privkey.pem" "$tmp/old-privkey.pem"
    old=1
fi
install -m 644 "$tmp/fullchain.pem" "$dst/fullchain.pem"
install -m 600 "$tmp/privkey.pem" "$dst/privkey.pem"

# 실행 중인 웹 서버만 설정 검사 후 reload
services=()
for s in nginx apache2 httpd; do
    if systemctl is-active --quiet "$s"; then services+=("$s"); fi
done
for s in "${services[@]}"; do
    case $s in
        nginx)   test_cmd=(nginx -t) ;;
        apache2) test_cmd=(apache2ctl configtest) ;;
        httpd)   test_cmd=(apachectl configtest) ;;
    esac
    if ! "${test_cmd[@]}"; then
        if (( old )); then
            install -m 644 "$tmp/old-fullchain.pem" "$dst/fullchain.pem"
            install -m 600 "$tmp/old-privkey.pem" "$dst/privkey.pem"
        fi
        echo "$s config test failed (previous files restored: $old)" >&2
        exit 6
    fi
done
for s in "${services[@]}"; do
    systemctl reload "$s"
    echo "reloaded $s"
done
echo "installed $name"
```

| 동작            | 내용                                             |
|-----------------|--------------------------------------------------|
| 입력 확인       | 이름 형식, 심볼릭 링크 거부                      |
| 인증서 확인     | 개인 키와 짝인지, 24시간 안에 만료되지 않는지    |
| 교체와 되돌리기 | 설정 검사가 실패하면 이전 파일 복원(종료 코드 6) |
| 대상 서비스     | 실행 중인 nginx·apache2·httpd만 검사 후 reload   |

[⬆ 목차로 돌아가기](#목차)

---

## 8. Apache·nginx 설정

웹 서버 설정의 인증서 경로를 아래로 바꿉니다. `fullchain.pem`에는 서버 인증서와 중간 인증서가 차례로 들어 있습니다.

nginx:

```nginx
ssl_certificate     /etc/ssl/acme/app.example.com/fullchain.pem;
ssl_certificate_key /etc/ssl/acme/app.example.com/privkey.pem;
```

Apache 2.4.8 이상:

```apache
SSLCertificateFile    /etc/ssl/acme/app.example.com/fullchain.pem
SSLCertificateKeyFile /etc/ssl/acme/app.example.com/privkey.pem
```

- 설정을 바꾸기 전에 첫 배포를 끝내 파일이 있어야 합니다.
- RHEL 계열에서 파일이 있는데 읽지 못하면 SELinux context를 확인합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 9. 구매한 인증서와 OpenBao

Sectigo(Comodo) 등에서 구매한 인증서는 발급·갱신을 그 구매처에서 해야 합니다. OpenBao PKI는 이 인증서를 발급하거나 갱신하지 못합니다.

| 할 일          | OpenBao | 방법                          |
|----------------|---------|-------------------------------|
| 발급·갱신      | 안 됨   | 구매처(상품에 따라 ACME 제공) |
| 인증서·키 보관 | 가능    | KV v2(버전 이력, 접근 권한)   |
| 서버에 배포    | 가능    | OpenBao Agent 템플릿          |
| 만료 알림      | 없음    | 감시 도구                     |

몇 장뿐이면 보관만을 위해 OpenBao를 둘 필요는 없습니다. 7절의 스크립트로 배포할 수 있습니다. 인증서 이름 폴더(`/etc/purchased-certs/app.example.com/`)에 `fullchain.pem`과 `privkey.pem`을 만듭니다. 개인 키에 암호가 있으면 배포가 거부됩니다.

```bash
awk 1 app.example.com.crt app.example.com.ca-bundle > fullchain.pem
```

```bash
sudo env RENEWED_LINEAGE=/etc/purchased-certs/app.example.com /etc/letsencrypt/renewal-hooks/deploy/push-cert.sh
```

도메인 검증(DV) 인증서라면 만료 때 Let's Encrypt로 옮기는 것을 검토합니다. 조직 검증(OV·EV)이 필요하면 구매를 유지합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 10. 여러 CA 함께 쓰기

같은 도메인에 서버마다 다른 CA의 인증서를 써도 됩니다. 먼저 CAA 레코드를 확인합니다.

```bash
dig +short CAA example.com
```

- CAA가 없으면 어느 CA든 발급할 수 있습니다.
- CAA가 있으면 쓰는 CA를 모두 넣어야 합니다. 빠진 CA는 다음 발급이 거부됩니다.

```text
example.com.  CAA  0 issue "letsencrypt.org"
example.com.  CAA  0 issue "sectigo.com"
```

Sectigo는 `sectigo.com`을 씁니다. `comodoca.com`은 과도기 동안만 인정되는 값입니다.

같은 이름을 여러 서버가 함께 서비스하면서 CA가 다르면 다음을 확인합니다.

- 접속마다 다른 인증서가 보일 수 있습니다.
- 특정 인증서나 CA를 고정(pinning)한 클라이언트는 한쪽에서 실패합니다.
- 오래된 클라이언트는 양쪽 체인을 모두 시험합니다.
- 만료는 도메인이 아니라 **서버별로** 감시합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 11. 감시와 문제 해결

**certbot은 실패한 배포 hook을 다시 실행해 주지 않습니다.** 갱신은 성공하고 배포만 실패할 수 있으므로 서버가 실제로 내주는 인증서의 만료일을 감시합니다([만료 감시 가이드](../../04_security/hardening/tls_certificate_expiry_monitoring.md)).

```bash
echo | openssl s_client -connect web1.example.com:443 -servername app.example.com 2>/dev/null | openssl x509 -noout -enddate -serial
```

| 증상                                         | 확인할 것                                      |
|----------------------------------------------|------------------------------------------------|
| `FAIL <서버>`                                | SSH 접속, `incoming/<이름>` 폴더, sudo 설정    |
| `key does not match ... or key is encrypted` | 인증서와 키 파일의 짝, 키의 암호               |
| `config test failed`                         | 웹 서버 설정의 다른 오류(이전 파일은 복원됨)   |
| 파일은 바뀌었는데 옛 인증서가 보임           | 설정의 경로, 앞단 로드밸런서나 프록시의 인증서 |
| 발급이 거부됨                                | CAA 레코드, DNS API 권한, 발급 제한            |

[⬆ 목차로 돌아가기](#목차)

---

## 12. 시험 범위

| 항목                                                   | 결과                                 |
|--------------------------------------------------------|--------------------------------------|
| nginx 첫 설치, 갱신 뒤 새 인증서 제공, 체인 검증       | 확인(`nginx:1.30` 컨테이너, 사설 CA) |
| 설정 오류 시 이전 파일 복원, 키 불일치·암호화 키 거부  | 확인                                 |
| 만료 임박·심볼릭 링크·잘못된 이름 거부, 일부 서버 실패 | 확인(임시 인증서와 대역 명령)        |
| Apache 설정 지시어                                     | `httpd:2.4.71` 설정 검사만           |
| certbot 발급, DNS 플러그인, SSH 배포, Route 53 정책    | 실행하지 않음                        |

처음에는 시험 서버 한 대에서 `--dry-run`과 첫 배포를 확인한 뒤 옮깁니다.

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- certbot 사용 안내(hook): [eff-certbot.readthedocs.io](https://eff-certbot.readthedocs.io/en/stable/using.html) — ★★★☆☆
- Let's Encrypt challenge 종류: [letsencrypt.org](https://letsencrypt.org/docs/challenge-types/) — ★★★☆☆
- Let's Encrypt 발급 제한: [rate-limits](https://letsencrypt.org/docs/rate-limits/) — ★★★☆☆
- Let's Encrypt CAA: [docs/caa](https://letsencrypt.org/docs/caa/) — ★★★☆☆
- Route 53 조건 키: [docs.aws.amazon.com](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/specifying-conditions-route53.html) — ★★★☆☆
- certbot-dns-route53 권한: [certbot 저장소](https://github.com/certbot/certbot/tree/main/certbot-dns-route53) — ★★★☆☆
- acme.sh DNS alias: [wiki](https://github.com/acmesh-official/acme.sh/wiki/DNS-alias-mode) — ★★☆☆☆
- Sectigo CAA: [support.sectigo.com](https://support.sectigo.com/Com_KnowledgeDetailPage?Id=kA01N000000zFMO) — ★★☆☆☆
- CA/Browser Forum 유효 기간 일정: [Ballot SC-081v3](https://cabforum.org/2025/04/11/ballot-sc081v3-introduce-schedule-of-reducing-validity-and-data-reuse-periods/) — ★★★☆☆

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-12-23

**마지막 업데이트**: 2026-12-23

© 2026 siasia86. Licensed under CC BY 4.0.
