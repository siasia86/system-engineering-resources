# AWS Network Firewall 가이드

AWS CLI로 AWS Network Firewall을 실제로 구성하는 실습 가이드입니다. 3~5절에는 같은 구성을 웹 콘솔로 만드는 단계와 화면도 함께 둡니다. Firewall Subnet과 Route Table 준비, Rule Group·Firewall Policy·Firewall 생성, CloudWatch Logs·S3 로깅, 동작 검증, 트러블슈팅, 삭제 순서, 운영 체크리스트를 단계별로 다룹니다.

구성 요소, 규칙 엔진의 평가 순서, 배포 모델, 대칭 라우팅, 비용·쿼터, 다른 보안 서비스와의 비교 같은 개념은 [AWS Network Firewall 개념 문서](../../02_infrastructure/cloud_aws/aws_network_firewall_concepts.md)를 먼저 참고합니다. 이 가이드는 Classic Network Firewall 정책(Stateless·Stateful 엔진)과 Routed firewall 방식을 기준으로 합니다.

## 목차

| 섹션                                                                 |
|----------------------------------------------------------------------|
| [1. 개요와 전체 순서](#1-개요와-전체-순서)                           |
| [2. VPC와 Firewall Subnet 준비](#2-vpc와-firewall-subnet-준비)       |
| [3. Rule Group 생성](#3-rule-group-생성)                             |
| [4. Firewall Policy 생성](#4-firewall-policy-생성)                   |
| [5. Firewall 생성과 Endpoint 확인](#5-firewall-생성과-endpoint-확인) |
| [6. Route Table 전환](#6-route-table-전환)                           |
| [7. 로깅 설정](#7-로깅-설정)                                         |
| [8. 고급 설정](#8-고급-설정)                                         |
| [9. 동작 검증](#9-동작-검증)                                         |
| [10. 트러블슈팅](#10-트러블슈팅)                                     |
| [11. 삭제 순서](#11-삭제-순서)                                       |
| [12. 운영 체크리스트](#12-운영-체크리스트)                           |

## 1. 개요와 전체 순서

이 가이드는 단일 AZ·Internet Gateway 구성에서 공인 IP를 가진 보호 대상 서브넷의 들어오고 나가는 트래픽을 Firewall로 검사합니다. 구성 그림은 [개념 문서의 트래픽 흐름](../../02_infrastructure/cloud_aws/aws_network_firewall_concepts.md#4-트래픽-흐름과-배포-모델)과 같습니다.

예시 값은 다음과 같습니다. 실제 환경 값으로 바꿔 사용합니다.

| 항목              | 예시 값                                                                            |
|-------------------|------------------------------------------------------------------------------------|
| 리전 / AZ         | `ap-northeast-2` / `ap-northeast-2a`                                               |
| 계정 ID           | `123456789012`                                                                     |
| VPC CIDR          | `10.0.0.0/16`                                                                      |
| Protected Subnet  | `10.0.1.0/24`                                                                      |
| Firewall Subnet   | `10.0.3.0/28`                                                                      |
| Firewall / Policy | `main-firewall` / `main-policy`                                                    |
| 리소스 ID         | `vpc-xxxxxxxx`, `subnet-xxxxxxxx`, `igw-xxxxxxxx`, `rtb-xxxxxxxx`, `vpce-xxxxxxxx` |

전체 순서는 다음과 같습니다.

```text
1. Firewall Subnet 생성 (AZ마다 1개, 전용)
2. Rule Group 생성 (Stateless / Stateful)
3. Firewall Policy 생성 (Rule Group 연결, 기본 동작 지정)
4. Firewall 생성 -> READY 대기 -> Endpoint ID 확인
5. Route Table 전환 (Firewall Subnet RT -> IGW Edge RT + Protected Subnet RT)
6. 로깅 설정 (7절, 6절 전환 전에 먼저 켜 두면 검증이 쉬움)
7. 동작 검증 (허용·차단 시험, 로그·지표 확인)
```

🟡 Firewall Endpoint는 만든 순간부터 시간 요금이 발생합니다. 시험이 끝나면 [11. 삭제 순서](#11-삭제-순서)대로 정리합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 2. VPC와 Firewall Subnet 준비

Firewall Subnet은 Firewall Endpoint 전용입니다. Endpoint는 자신이 있는 서브넷의 트래픽을 필터링하지 못하므로 다른 리소스를 두지 않습니다.

| 서브넷 유형      | 용도                                      | 권장 크기   |
|------------------|-------------------------------------------|-------------|
| Firewall Subnet  | Firewall Endpoint 전용                    | /28         |
| Protected Subnet | 보호 대상 리소스 (Firewall Endpoint 경유) | 기존 서브넷 |

```bash
aws ec2 create-subnet \
  --vpc-id vpc-xxxxxxxx \
  --cidr-block 10.0.3.0/28 \
  --availability-zone ap-northeast-2a \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=firewall-subnet-2a}]' \
  --region ap-northeast-2
```

현재 Route Table을 기록해 둡니다. 롤백할 때 이 결과로 원래 경로를 되돌립니다.

```bash
aws ec2 describe-route-tables \
  --filters "Name=vpc-id,Values=vpc-xxxxxxxx" \
  --query "RouteTables[].{Id:RouteTableId,Assoc:Associations[].[SubnetId,GatewayId],Routes:Routes[].[DestinationCidrBlock,GatewayId,NatGatewayId,TransitGatewayId,NetworkInterfaceId]}" \
  --output json \
  --region ap-northeast-2 > route-tables-before.json
```

🟡 멀티 AZ면 AZ마다 Firewall Subnet을 만들고 [8-3. 멀티 AZ 구성](#8-3-멀티-az-구성)을 함께 적용합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 3. Rule Group 생성

### 3-1. Stateless Rule Group

Stateless 규칙은 명확히 버릴 트래픽만 `aws:drop`으로 처리하고, 나머지는 `aws:forward_to_sfe`로 Stateful 엔진에 넘깁니다.

```bash
aws network-firewall create-rule-group \
  --rule-group-name "stateless-basic" \
  --type STATELESS \
  --capacity 100 \
  --rule-group '{
    "RulesSource": {
      "StatelessRulesAndCustomActions": {
        "StatelessRules": [
          {
            "Priority": 10,
            "RuleDefinition": {
              "MatchAttributes": {
                "Sources": [{"AddressDefinition": "198.51.100.0/24"}],
                "Destinations": [{"AddressDefinition": "0.0.0.0/0"}]
              },
              "Actions": ["aws:drop"]
            }
          },
          {
            "Priority": 100,
            "RuleDefinition": {
              "MatchAttributes": {
                "Sources": [{"AddressDefinition": "0.0.0.0/0"}],
                "Destinations": [{"AddressDefinition": "0.0.0.0/0"}]
              },
              "Actions": ["aws:forward_to_sfe"]
            }
          }
        ]
      }
    }
  }' \
  --region ap-northeast-2
```

🔴 Stateless 규칙에 "TCP 443 → `aws:pass`" 같은 규칙을 넣지 않습니다. `aws:pass`는 모든 검사를 그 자리에서 끝내므로 HTTPS 트래픽이 Stateful 엔진에 도달하지 못합니다. 그러면 3-2의 도메인 허용 목록, Suricata 규칙, 관리형 위협 시그니처가 HTTPS에 적용되지 않고 FLOW·ALERT 로그에도 남지 않습니다. 도메인 필터링이 필요한 트래픽은 반드시 `aws:forward_to_sfe`로 넘깁니다. 자세한 이유는 [개념 문서의 규칙 엔진 설명](../../02_infrastructure/cloud_aws/aws_network_firewall_concepts.md#3-규칙-엔진과-평가-순서)을 참고합니다.

🟡 위 Priority 100 규칙은 정책의 Stateless 기본 동작(`aws:forward_to_sfe`)과 같은 결과를 냅니다. 차단할 대역이 없다면 Stateless Rule Group을 만들지 않고 정책 기본 동작만으로 충분합니다.

### 3-2. Stateful Rule Group: 도메인 허용 목록

```bash
aws network-firewall create-rule-group \
  --rule-group-name "allow-domains" \
  --type STATEFUL \
  --capacity 100 \
  --rule-group '{
    "RulesSource": {
      "RulesSourceList": {
        "Targets": [".example.com", "api.example.org"],
        "TargetTypes": ["HTTP_HOST", "TLS_SNI"],
        "GeneratedRulesType": "ALLOWLIST"
      }
    }
  }' \
  --region ap-northeast-2
```

- `.example.com`처럼 점으로 시작하면 하위 도메인까지 포함합니다.
- ALLOWLIST는 HTTP·TLS 트래픽 중 목록에 없는 도메인을 차단하고 ALERT 로그를 남깁니다.
- 기본 평가 순서(Action order)에서는 HTTP·TLS가 아닌 트래픽(예: SSH, DNS)은 이 규칙과 무관하게 기본 허용됩니다. 그런 트래픽까지 기본 차단하려면 Strict order 정책과 Drop established 기본 동작을 씁니다.

### 3-3. Stateful Rule Group: Suricata 규칙

```bash
cat > suricata-rules.txt <<'EOF'
# PASS: VPN client range -> VPC
pass tcp 192.168.10.0/24 any -> 10.0.0.0/16 any (sid:1001; rev:1;)
pass icmp 192.168.10.0/24 any -> 10.0.0.0/16 any (sid:1002; rev:1;)

# DROP: block SSH from outside
drop tcp $EXTERNAL_NET any -> $HOME_NET 22 (msg:"Block SSH from outside"; sid:2001; rev:1;)

# ALERT: log RDP attempts
alert tcp any any -> any 3389 (msg:"RDP access detected"; sid:3001; rev:1;)
EOF

aws network-firewall create-rule-group \
  --rule-group-name "suricata-basic" \
  --type STATEFUL \
  --capacity 100 \
  --rules file://suricata-rules.txt \
  --region ap-northeast-2
```

- `sid`는 Rule Group 안에서 고유해야 합니다.
- `$HOME_NET` 기본값은 Firewall이 있는 VPC CIDR입니다. 중앙 검사 VPC처럼 보호 대상이 다른 VPC면 정책 변수로 바꿉니다.

### 3-4. Standard (5-tuple) 규칙 형식

Standard 규칙을 JSON으로 쓰면 다음과 같습니다. `RulesSource.StatefulRules` 배열에 넣습니다.

```json
{
  "Action": "PASS",
  "Header": {
    "Protocol": "TCP",
    "Source": "192.168.10.0/24",
    "SourcePort": "ANY",
    "Direction": "FORWARD",
    "Destination": "10.0.0.0/16",
    "DestinationPort": "ANY"
  },
  "RuleOptions": [{"Keyword": "sid", "Settings": ["1"]}]
}
```

🟡 Rule Group의 `--capacity`는 만든 뒤 바꿀 수 없습니다. 규칙 증가를 고려해 여유 있게 잡습니다.

### 3-5. 웹 콘솔: 도메인 허용 목록

3-2와 같은 Rule Group을 콘솔에서 만드는 방법입니다. 콘솔의 기본값은 CLI와 다른 곳이 있어 아래 표의 값으로 바꿉니다.

1. 콘솔 → **VPC** → 왼쪽 메뉴 **Network Firewall** 아래 **Network Firewall rule groups**(Network Firewall 규칙 그룹) → **Create Network Firewall rule group**(네트워크 방화벽 규칙 그룹 생성)
2. 규칙 그룹 설명: 이름 `allow-domains` 입력
3. 규칙 그룹 유형 선택: 아래 표대로 선택
4. 규칙 구성: 도메인, 프로토콜, 작업, 용량 입력
5. 검토 및 생성: 값을 확인하고 생성

| 항목           | 처음 화면 값             | 3-2와 맞추는 값                        |
|----------------|--------------------------|----------------------------------------|
| 규칙 그룹 버전 | **차세대 - 권장**        | **클래식**(4절 정책이 클래식 구성)     |
| 규칙 그룹 유형 | 방화벽 규칙 그룹(차세대) | 상태 저장 규칙 그룹                    |
| 규칙 그룹 형식 | 시각적 규칙 빌더         | **도메인 목록**                        |
| 규칙 평가 순서 | **엄격한 순서 - 권장**   | **작업 순서**(CLI 기본값 Action order) |
| 프로토콜       | HTTP, HTTPS              | HTTP, HTTPS(`HTTP_HOST`, `TLS_SNI`)    |
| 작업           | 허용                     | 허용(`ALLOWLIST`)                      |
| 용량           | 확장 여유 확보(100)      | 100                                    |

🟡 Rule Group의 규칙 평가 순서는 그 Rule Group을 쓰는 정책의 평가 순서와 같아야 합니다. 엄격한 순서 정책을 쓸 때만 Rule Group도 엄격한 순서로 만듭니다.

화면 예시: 한국어 콘솔 화면입니다. 빨간 테두리는 누르거나 확인할 항목이고, 계정 ID·리소스 이름·ID는 자리표시자로 가렸습니다. 콘솔 화면은 바뀔 수 있습니다(캡처일 2026-12-16).

→ **3단계** 규칙 그룹 버전

- 처음 열면 **차세대 - 권장**이 선택돼 있습니다. **클래식**을 누르면 전환 확인 창이 뜨고, 전환하면 마법사 단계와 선택칸이 바뀝니다.

![규칙 그룹 버전의 클래식 선택칸에 빨간 테두리](../../98_image/aws-network-firewall-guide/rule_group_version.png)

---

→ **3단계** 클래식으로 바꾼 뒤의 유형, 형식, 평가 순서

- **상태 저장 규칙 그룹**, 형식 **도메인 목록**, 평가 순서 **작업 순서**를 고릅니다.
- 안내 상자는 **Route 53으로 확인된 IP**를 쓰는 도메인 목록 규칙의 매칭 범위를 설명합니다. 그 검증을 켜지 않은 3-2 구성에는 해당하지 않습니다. 특정 프로토콜만 거르려면 표준 상태 저장 규칙 그룹을 씁니다.

![클래식, 상태 저장 규칙 그룹, 도메인 목록 형식, 작업 순서에 빨간 테두리](../../98_image/aws-network-firewall-guide/rule_group_classic_domain_list.png)

---

→ **4단계** 도메인 이름, CIDR 범위, 프로토콜, 작업

- 한 줄에 도메인 하나씩 `.example.com`, `api.example.org`를 넣습니다.
- **CIDR 범위**는 **기본값**(방화벽이 있는 VPC CIDR)을 둡니다. **프로토콜**은 HTTP와 HTTPS, **작업**은 **허용**입니다.

![도메인 이름 입력칸, CIDR 범위 기본값, HTTP와 HTTPS, 허용 작업에 빨간 테두리](../../98_image/aws-network-firewall-guide/rule_group_domain_names.png)

---

→ **4단계** 용량

- 규칙 2개에 최소 용량은 4로 나옵니다. **확장 여유 확보(100)**를 고르면 용량칸이 100이 됩니다. 용량은 생성 뒤 바꿀 수 없습니다.

![허용 작업, 확장 여유 확보 선택칸, 용량 100에 빨간 테두리](../../98_image/aws-network-firewall-guide/rule_group_capacity.png)

[⬆ 목차로 돌아가기](#목차)

---

## 4. Firewall Policy 생성

```bash
aws network-firewall create-firewall-policy \
  --firewall-policy-name "main-policy" \
  --firewall-policy '{
    "StatelessDefaultActions": ["aws:forward_to_sfe"],
    "StatelessFragmentDefaultActions": ["aws:forward_to_sfe"],
    "StatelessRuleGroupReferences": [
      {
        "ResourceArn": "arn:aws:network-firewall:ap-northeast-2:123456789012:stateless-rulegroup/stateless-basic",
        "Priority": 10
      }
    ],
    "StatefulRuleGroupReferences": [
      {"ResourceArn": "arn:aws:network-firewall:ap-northeast-2:123456789012:stateful-rulegroup/allow-domains"},
      {"ResourceArn": "arn:aws:network-firewall:ap-northeast-2:123456789012:stateful-rulegroup/suricata-basic"}
    ]
  }' \
  --region ap-northeast-2
```

| 설정                              | 값                   | 이유                                                        |
|-----------------------------------|----------------------|-------------------------------------------------------------|
| `StatelessDefaultActions`         | `aws:forward_to_sfe` | Stateless 규칙에 안 걸린 패킷도 Stateful 검사·로그 대상으로 |
| `StatelessFragmentDefaultActions` | `aws:forward_to_sfe` | UDP 조각 패킷도 Stateful로. 차단하려면 `aws:drop`           |
| `StatefulEngineOptions`           | 생략 (Action order)  | Strict order로 쓰려면 생성 시 지정. 나중에 바꿀 수 없음     |

Strict order로 기본 차단 정책을 만들 때는 다음 항목을 추가합니다. 이때 참조하는 Stateful Rule Group도 Strict order로 만들고(`StatefulRuleOptions`), 각 참조에 `Priority`를 지정해야 합니다.

```json
{
  "StatefulEngineOptions": {"RuleOrder": "STRICT_ORDER"},
  "StatefulDefaultActions": ["aws:drop_established", "aws:alert_established"]
}
```

생성 결과를 확인합니다.

```bash
aws network-firewall describe-firewall-policy \
  --firewall-policy-name "main-policy" \
  --region ap-northeast-2
```

### 4-1. 웹 콘솔

1. 콘솔 → **VPC** → 왼쪽 메뉴 **Network Firewall** 아래 **Firewall policies**(방화벽 정책) → **Create firewall policy**(방화벽 정책 생성)
2. 방화벽 정책 세부 정보: 정책 버전 **클래식**, 이름 `main-policy`
3. 트래픽 검사(선택): Route 53 IP 검증, TLS 검사 구성, TCP 유휴 타임아웃(이 가이드에서는 바꾸지 않음)
4. 규칙 그룹 추가: 평가 순서 **작업 순서**, 상태 저장·상태 비저장 Rule Group 추가, 상태 비저장 기본 작업 지정
5. 네트워크 및 암호화(선택), 검토 및 생성

→ **2단계** 정책 버전과 이름

- 정책도 처음에는 **차세대 - 권장**이 선택돼 있어 **클래식**으로 바꿉니다. 한 정책이나 방화벽 안에서 두 버전을 섞을 수 없습니다.
- **Active Threat Defense 활성화**는 처음 화면에서 체크돼 있었고 추가 요금이 붙습니다. CLI 예시처럼 쓰지 않으려면 체크를 풉니다.
- **스트림 예외 정책**은 콘솔에서 **거부**가 먼저 선택돼 있습니다. CLI 예시처럼 지정하지 않으면 API 기본값은 삭제(drop)이므로, 맞추려면 **삭제**를 고릅니다([Stream exception policy](https://docs.aws.amazon.com/network-firewall/latest/developerguide/stream-exception-policy.html)).

![클래식 정책 버전, 이름 main-policy, Active Threat Defense 체크 상자에 빨간 테두리](../../98_image/aws-network-firewall-guide/policy_classic_details.png)

---

→ **4단계** 평가 순서와 상태 저장 규칙 그룹

- 평가 순서는 **작업 순서**를 고릅니다. 이 선택은 정책을 만든 뒤 바꿀 수 없습니다.
- Active Threat Defense를 켜 둔 상태에서는 상태 저장 목록에 AWS 관리형 규칙 그룹(`AttackInfrastructureActionOrder`, 용량 15000)이 들어가 있습니다.
- **상태 저장 규칙 그룹 추가**로 `allow-domains`, `suricata-basic`을 더합니다.

![작업 순서, 관리형 규칙 그룹 행, 상태 저장 규칙 그룹 추가 단추에 빨간 테두리](../../98_image/aws-network-firewall-guide/policy_action_order.png)

---

→ **4단계** 상태 비저장 기본 작업

- **규칙 작업**은 **상태 저장 규칙 그룹으로 전달**(`aws:forward_to_sfe`)을 둡니다. 조각화된 패킷도 **모든 패킷에 대해 동일한 작업 사용**이면 같은 값입니다.
- 3-1의 `stateless-basic`을 쓰면 **상태 비저장 규칙 그룹 추가**로 더합니다.

![상태 저장 규칙 그룹으로 전달 선택칸과 상태 비저장 규칙 그룹 추가 단추에 빨간 테두리](../../98_image/aws-network-firewall-guide/policy_stateless_default.png)

[⬆ 목차로 돌아가기](#목차)

---

## 5. Firewall 생성과 Endpoint 확인

```bash
aws network-firewall create-firewall \
  --firewall-name "main-firewall" \
  --firewall-policy-arn "arn:aws:network-firewall:ap-northeast-2:123456789012:firewall-policy/main-policy" \
  --vpc-id vpc-xxxxxxxx \
  --subnet-mappings SubnetId=subnet-xxxxxxxx \
  --delete-protection \
  --region ap-northeast-2
```

상태가 `READY`가 될 때까지 기다립니다. 보통 수 분이 걸립니다.

```bash
aws network-firewall describe-firewall \
  --firewall-name "main-firewall" \
  --query "FirewallStatus.Status" \
  --output text \
  --region ap-northeast-2
```

AZ별 Endpoint ID를 확인합니다. 이 값을 Route Table의 대상으로 씁니다.

```bash
aws network-firewall describe-firewall \
  --firewall-name "main-firewall" \
  --query "FirewallStatus.SyncStates" \
  --region ap-northeast-2

# Endpoint ID만 출력
aws network-firewall describe-firewall \
  --firewall-name "main-firewall" \
  --query 'FirewallStatus.SyncStates.*.Attachment.EndpointId' \
  --output text \
  --region ap-northeast-2
```

### 5-1. 웹 콘솔

1. 콘솔 → **VPC** → 왼쪽 메뉴 **Network Firewall** 아래 **Firewalls**(방화벽) → **Create firewall**(방화벽 생성)
2. 방화벽 설명: 이름 `main-firewall` (생성 후 바꿀 수 없음)
3. 연결 유형: **VPC** 선택 → VPC 선택 → AZ마다 Firewall Subnet과 IP 주소 유형 지정
4. 고급 설정 구성(선택): 변경 방지, 트래픽 분석 모드, 고객 관리형 키, 로깅
5. 방화벽 정책 연결: 4절의 `main-policy` 선택
6. 태그(선택), 검토 및 생성

🟡 **방화벽 생성**을 누르는 순간부터 Endpoint 시간 요금이 붙습니다.

→ **3단계** VPC와 Firewall Subnet

- **방화벽 서브넷**에는 2절에서 만든 Firewall 전용 서브넷을 고릅니다. 보호 대상 서브넷을 고르지 않습니다.
- 서브넷의 IP 주소 유형은 생성 뒤 바꿀 수 없습니다.

![VPC 연결 유형, VPC 선택칸, 가용 영역·서브넷·IP 주소 유형 행에 빨간 테두리](../../98_image/aws-network-firewall-guide/firewall_vpc_subnet.png)

---

→ **4단계** 변경 방지

- **삭제 방지**와 **서브넷 변경 보호**가 기본으로 켜져 있습니다. API 문서는 이 둘과 **정책 변경 보호**(`FirewallPolicyChangeProtection`)가 생성 때 `TRUE`로 시작한다고 적습니다([CreateFirewall](https://docs.aws.amazon.com/network-firewall/latest/APIReference/API_CreateFirewall.html)). 지울 때는 [11-3](#11-3-firewall-삭제)처럼 보호를 먼저 끕니다.
- 같은 화면의 **로깅 구성**에서 7절 로깅을 함께 정할 수 있습니다.

![삭제 방지와 서브넷 변경 보호 체크 상자에 빨간 테두리](../../98_image/aws-network-firewall-guide/firewall_protection.png)

[⬆ 목차로 돌아가기](#목차)

---

## 6. Route Table 전환

🔵 전환 직후의 허용·차단을 로그로 확인하려면 [7. 로깅 설정](#7-로깅-설정)을 먼저 해 둡니다.

목표 Route Table은 다음과 같습니다.

```text
# IGW Route Table (Edge association, Ingress Routing)
Destination        Target
10.0.0.0/16   ->  local
10.0.1.0/24   ->  vpce-xxxxxxxx (Firewall Endpoint)   # Protected Subnet inbound

# Firewall Subnet Route Table
Destination        Target
10.0.0.0/16   ->  local
0.0.0.0/0     ->  igw-xxxxxxxx (Internet Gateway)

# Protected Subnet Route Table
Destination        Target
10.0.0.0/16   ->  local
0.0.0.0/0     ->  vpce-xxxxxxxx (Firewall Endpoint)
```

🔴 들어오는 경로(IGW Edge RT)와 나가는 경로(Protected Subnet RT)를 모두 같은 Endpoint로 바꿔야 대칭이 됩니다. 한쪽만 바꾸면 Stateful 엔진이 흐름 한쪽만 보게 되어 연결이 끊길 수 있습니다. 6-2와 6-3은 변경 시간대에 연달아 적용합니다.

### 6-1. Firewall Subnet Route Table

```bash
aws ec2 create-route-table --vpc-id vpc-xxxxxxxx --region ap-northeast-2
# 출력의 RouteTableId를 rtb-fw로 사용

aws ec2 create-route \
  --route-table-id rtb-fw \
  --destination-cidr-block 0.0.0.0/0 \
  --gateway-id igw-xxxxxxxx \
  --region ap-northeast-2

aws ec2 associate-route-table \
  --route-table-id rtb-fw \
  --subnet-id subnet-xxxxxxxx \
  --region ap-northeast-2
```

### 6-2. IGW Edge Route Table (들어오는 트래픽)

```bash
aws ec2 create-route-table --vpc-id vpc-xxxxxxxx --region ap-northeast-2
# 출력의 RouteTableId를 rtb-edge로 사용

aws ec2 create-route \
  --route-table-id rtb-edge \
  --destination-cidr-block 10.0.1.0/24 \
  --vpc-endpoint-id vpce-xxxxxxxx \
  --region ap-northeast-2

# Route Table을 Internet Gateway에 연결 (Edge association)
aws ec2 associate-route-table \
  --route-table-id rtb-edge \
  --gateway-id igw-xxxxxxxx \
  --region ap-northeast-2
```

### 6-3. Protected Subnet Route Table (나가는 트래픽)

```bash
# 기존 0.0.0.0/0 -> igw 경로를 Firewall Endpoint로 교체
aws ec2 replace-route \
  --route-table-id rtb-protected \
  --destination-cidr-block 0.0.0.0/0 \
  --vpc-endpoint-id vpce-xxxxxxxx \
  --region ap-northeast-2
```

롤백할 때는 6-3을 원래 IGW 경로로 `replace-route`하고, 6-2의 Edge association을 해제(`disassociate-route-table`)합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 7. 로깅 설정

로그는 Stateful 엔진으로 넘어간 트래픽만 기록합니다. `UpdateLoggingConfiguration`은 호출 한 번에 로그 대상(`LogDestinationConfig`) 하나만 추가·삭제·변경할 수 있으므로, 기존 설정을 유지한 채 하나씩 추가합니다. 여러 개를 한 번에 넣으면 `InvalidRequestException`이 발생합니다.

| 로그 유형 | 내용                           | 권장 대상                        |
|-----------|--------------------------------|----------------------------------|
| ALERT     | DROP·ALERT·REJECT 규칙 매칭    | CloudWatch Logs (빠른 조회·경보) |
| FLOW      | Stateful 엔진 전달 트래픽 흐름 | S3 (양이 많고 장기 보관)         |
| TLS       | TLS 검사 이벤트                | TLS 검사를 쓸 때만               |

### 7-1. ALERT 로그를 CloudWatch Logs로

```bash
aws logs create-log-group --log-group-name "/aws/network-firewall/alert" --region ap-northeast-2

aws network-firewall update-logging-configuration \
  --firewall-name "main-firewall" \
  --logging-configuration '{
    "LogDestinationConfigs": [
      {
        "LogType": "ALERT",
        "LogDestinationType": "CloudWatchLogs",
        "LogDestination": {"logGroup": "/aws/network-firewall/alert"}
      }
    ]
  }' \
  --region ap-northeast-2
```

### 7-2. FLOW 로그를 S3로 (ALERT 유지)

```bash
aws network-firewall update-logging-configuration \
  --firewall-name "main-firewall" \
  --logging-configuration '{
    "LogDestinationConfigs": [
      {
        "LogType": "ALERT",
        "LogDestinationType": "CloudWatchLogs",
        "LogDestination": {"logGroup": "/aws/network-firewall/alert"}
      },
      {
        "LogType": "FLOW",
        "LogDestinationType": "S3",
        "LogDestination": {"bucketName": "example-nfw-logs", "prefix": "flow"}
      }
    ]
  }' \
  --region ap-northeast-2
```

현재 설정을 확인합니다.

```bash
aws network-firewall describe-logging-configuration \
  --firewall-name "main-firewall" \
  --region ap-northeast-2
```

- 로그 대상에 쓰기 권한이 필요합니다. 필요한 IAM·버킷 정책은 공식 문서의 로깅 권한 항목을 확인합니다.
- `LogType`이나 `LogDestinationType`은 직접 바꿀 수 없습니다. 기존 항목을 삭제하는 호출과 새 항목을 추가하는 호출로 나눠서 바꿉니다.

[⬆ 목차로 돌아가기](#목차)

---

## 8. 고급 설정

### 8-1. AWS 관리형 규칙 그룹

별도 규칙 작성 없이 AWS가 관리하는 위협 시그니처를 사용합니다.

| 규칙 그룹                            | 설명              |
|--------------------------------------|-------------------|
| `ThreatSignaturesMalwareActionOrder` | 악성코드 시그니처 |
| `ThreatSignaturesBotnetActionOrder`  | 봇넷·C2 통신 탐지 |
| `MalwareDomainsActionOrder`          | 악성 도메인 차단  |

🟡 이름 끝의 `ActionOrder`·`StrictOrder`는 정책의 평가 순서에 맞춰 고릅니다. 4절의 정책은 기본(Action order)이므로 `ActionOrder`를 씁니다.

```bash
# update-firewall-policy는 정책 전체를 교체하므로 현재 정책과 UpdateToken을 먼저 조회
aws network-firewall describe-firewall-policy \
  --firewall-policy-name "main-policy" \
  --region ap-northeast-2

# 기존 설정을 유지한 채 관리형 규칙 그룹 추가
aws network-firewall update-firewall-policy \
  --firewall-policy-name "main-policy" \
  --update-token "<describe 결과의 UpdateToken>" \
  --firewall-policy '{
    "StatelessDefaultActions": ["aws:forward_to_sfe"],
    "StatelessFragmentDefaultActions": ["aws:forward_to_sfe"],
    "StatelessRuleGroupReferences": [
      {
        "ResourceArn": "arn:aws:network-firewall:ap-northeast-2:123456789012:stateless-rulegroup/stateless-basic",
        "Priority": 10
      }
    ],
    "StatefulRuleGroupReferences": [
      {"ResourceArn": "arn:aws:network-firewall:ap-northeast-2:123456789012:stateful-rulegroup/allow-domains"},
      {"ResourceArn": "arn:aws:network-firewall:ap-northeast-2:123456789012:stateful-rulegroup/suricata-basic"},
      {"ResourceArn": "arn:aws:network-firewall:ap-northeast-2:aws-managed:stateful-rulegroup/ThreatSignaturesMalwareActionOrder"}
    ]
  }' \
  --region ap-northeast-2
```

### 8-2. TLS 검사

TLS Inspection Configuration은 **새 Firewall Policy**에 추가한 뒤 그 정책을 Firewall에 연결하는 방식으로 적용합니다. 아웃바운드 검사는 ACM에 가져온 CA 인증서가 필요하고, 클라이언트가 그 CA를 신뢰해야 합니다.

```bash
aws network-firewall create-tls-inspection-configuration \
  --tls-inspection-configuration-name "tls-inspect" \
  --tls-inspection-configuration '{
    "ServerCertificateConfigurations": [
      {
        "CertificateAuthorityArn": "arn:aws:acm:ap-northeast-2:123456789012:certificate/xxxxxxxx",
        "Scopes": [
          {
            "Sources": [{"AddressDefinition": "10.0.1.0/24"}],
            "Destinations": [{"AddressDefinition": "0.0.0.0/0"}],
            "SourcePorts": [{"FromPort": 0, "ToPort": 65535}],
            "DestinationPorts": [{"FromPort": 443, "ToPort": 443}],
            "Protocols": [6]
          }
        ]
      }
    ]
  }' \
  --region ap-northeast-2
```

이후 `create-firewall-policy`의 정책 JSON에 `"TLSInspectionConfigurationArn"`을 넣어 새 정책을 만들고, `associate-firewall-policy`로 Firewall의 정책을 교체합니다. 정책 변경 보호가 켜져 있으면 교체가 거부되므로 먼저 끕니다.

```bash
aws network-firewall update-firewall-policy-change-protection \
  --firewall-name <firewall-name> \
  --no-firewall-policy-change-protection \
  --region ap-northeast-2

aws network-firewall associate-firewall-policy \
  --firewall-name <firewall-name> \
  --firewall-policy-arn <새 정책 ARN> \
  --region ap-northeast-2
```

교체한 뒤에는 `--firewall-policy-change-protection`으로 다시 켭니다. TLS 로그(`LogType: TLS`)는 이 설정이 있을 때만 기록됩니다.

### 8-3. 멀티 AZ 구성

```bash
# 서브넷 변경 보호는 생성 때 TRUE로 시작하므로 먼저 끔
aws network-firewall update-subnet-change-protection \
  --firewall-name "main-firewall" \
  --no-subnet-change-protection \
  --region ap-northeast-2

# AZ별 Firewall Subnet 생성 후 Firewall에 추가 (Endpoint가 아직 없는 AZ의 서브넷만 지정)
aws network-firewall associate-subnets \
  --firewall-name "main-firewall" \
  --subnet-mappings SubnetId=subnet-aaaaaaaa SubnetId=subnet-bbbbbbbb \
  --region ap-northeast-2

# 추가한 뒤 다시 켬
aws network-firewall update-subnet-change-protection \
  --firewall-name "main-firewall" \
  --subnet-change-protection \
  --region ap-northeast-2
```

🟡 AZ마다 Endpoint가 생깁니다. 각 AZ의 Protected Subnet RT와 IGW Edge RT 경로는 **같은 AZ의 Endpoint**를 가리키게 합니다. IGW Edge RT에는 AZ별 보호 서브넷 CIDR마다 그 AZ의 Endpoint로 가는 경로를 하나씩 둡니다.

Transit Gateway로 중앙 검사 VPC를 구성하면 Firewall Endpoint가 있는 VPC의 Transit Gateway attachment에 Appliance mode를 켭니다.

```bash
aws ec2 modify-transit-gateway-vpc-attachment \
  --transit-gateway-attachment-id tgw-attach-xxxxxxxx \
  --options ApplianceModeSupport=enable \
  --region ap-northeast-2
```

### 8-4. Terraform으로 관리

```hcl
resource "aws_networkfirewall_firewall" "main" {
  name                = "main-firewall"
  firewall_policy_arn = aws_networkfirewall_firewall_policy.main.arn
  vpc_id              = aws_vpc.main.id
  delete_protection   = true

  subnet_mapping {
    subnet_id = aws_subnet.firewall.id
  }
}

resource "aws_networkfirewall_firewall_policy" "main" {
  name = "main-policy"

  firewall_policy {
    stateless_default_actions          = ["aws:forward_to_sfe"]
    stateless_fragment_default_actions = ["aws:forward_to_sfe"]

    stateful_rule_group_reference {
      resource_arn = aws_networkfirewall_rule_group.stateful.arn
    }
  }
}

resource "aws_networkfirewall_rule_group" "stateful" {
  capacity = 100
  name     = "stateful-rules"
  type     = "STATEFUL"

  rule_group {
    rules_source {
      rules_string = <<-EOT
        pass tcp 192.168.10.0/24 any -> 10.0.0.0/16 any (sid:1001; rev:1;)
      EOT
    }
  }
}
```

[⬆ 목차로 돌아가기](#목차)

---

## 9. 동작 검증

### 9-1. Firewall 상태

```bash
# READY 이고 설정 동기화가 IN_SYNC 인지 확인
aws network-firewall describe-firewall \
  --firewall-name "main-firewall" \
  --query "FirewallStatus.[Status,ConfigurationSyncStateSummary]" \
  --output text \
  --region ap-northeast-2
```

### 9-2. 경로 확인

```bash
# 각 Route Table에서 Firewall Endpoint로 가는 경로 확인 (Endpoint ID는 GatewayId에 vpce-로 표시됨)
aws ec2 describe-route-tables \
  --filters "Name=vpc-id,Values=vpc-xxxxxxxx" \
  --query 'RouteTables[].[RouteTableId, Routes[?GatewayId && starts_with(GatewayId, `"vpce-"`)].[DestinationCidrBlock,GatewayId]]' \
  --region ap-northeast-2
```

### 9-3. 허용·차단 시험

보호 대상 서브넷의 인스턴스에서 시험합니다.

```bash
# 허용 목록 도메인: 응답 헤더가 와야 정상
curl -sS -o /dev/null -w "%{http_code}\n" --max-time 10 https://www.example.com

# 목록에 없는 도메인: 시간 초과 또는 연결 실패가 정상 (drop 이므로 응답 없음)
curl -sS -o /dev/null -w "%{http_code}\n" --max-time 10 https://www.example.net
```

### 9-4. 로그와 지표

```bash
# 차단 이벤트 (ALERT 로그)
aws logs filter-log-events \
  --log-group-name "/aws/network-firewall/alert" \
  --filter-pattern '{ $.event.alert.action = "blocked" }' \
  --region ap-northeast-2

# Stateful 엔진 차단 패킷 수 (최근 1시간)
aws cloudwatch get-metric-statistics \
  --namespace AWS/NetworkFirewall \
  --metric-name DroppedPackets \
  --dimensions Name=FirewallName,Value=main-firewall Name=AvailabilityZone,Value=ap-northeast-2a Name=Engine,Value=Stateful \
  --start-time "$(date -u -d '-1 hour' +%Y-%m-%dT%H:%M:%SZ)" \
  --end-time "$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
  --period 300 \
  --statistics Sum \
  --region ap-northeast-2
```

ALERT 로그 예시는 다음과 같습니다.

```json
{
  "firewall_name": "main-firewall",
  "availability_zone": "ap-northeast-2a",
  "event": {
    "timestamp": "2026-05-12T10:00:00Z",
    "flow_id": 123456789,
    "event_type": "alert",
    "src_ip": "203.0.113.50",
    "src_port": 54321,
    "dest_ip": "10.0.1.25",
    "dest_port": 22,
    "proto": "TCP",
    "alert": {
      "action": "blocked",
      "signature": "Block SSH from outside",
      "signature_id": 2001
    }
  }
}
```

[⬆ 목차로 돌아가기](#목차)

---

## 10. 트러블슈팅

### 도메인 허용 목록이 HTTPS에 적용되지 않음

- **증상**: 목록에 없는 도메인으로 HTTPS 접속이 되고 ALERT·FLOW 로그에도 남지 않음
- **원인**: Stateless 규칙이나 Stateless 기본 동작이 TCP 443을 `aws:pass`로 처리해 Stateful 엔진을 건너뜀
- **해결**: 해당 Stateless 규칙을 `aws:forward_to_sfe`로 바꾸거나 삭제하고, 정책 기본 동작을 `aws:forward_to_sfe`로 설정 ([3-1](#3-1-stateless-rule-group) 참고)

### 트래픽이 Firewall을 지나지 않음

- **증상**: 규칙과 무관하게 통신되고 로그가 비어 있음
- **원인**: Route Table이 Firewall Endpoint가 아닌 IGW·NAT를 직접 가리킴
- **해결**: Protected Subnet RT의 `0.0.0.0/0`과 IGW Edge RT의 보호 대상 CIDR을 Firewall Endpoint로 수정 (Firewall Subnet RT의 `0.0.0.0/0`은 IGW 유지)

### 연결이 간헐적으로 끊김

- **증상**: 일부 연결만 끊기거나 응답이 오지 않음
- **원인**: 비대칭 라우팅. 한 방향만 Endpoint를 지나거나 방향마다 다른 AZ Endpoint를 지남, 또는 Transit Gateway attachment에 Appliance mode가 꺼져 있음
- **해결**: 양방향 경로가 같은 AZ의 같은 Endpoint를 지나도록 RT를 맞추고, 중앙형이면 Appliance mode를 켬

### 연결 문제 추적

```bash
# 1. FLOW 로그에서 특정 출발지 트래픽 확인 (FLOW를 CloudWatch Logs로 보낸 경우)
aws logs filter-log-events \
  --log-group-name "/aws/network-firewall/flow" \
  --filter-pattern '{ $.event.src_ip = "10.0.1.25" }' \
  --region ap-northeast-2

# 2. ALERT 로그에서 차단 확인
aws logs filter-log-events \
  --log-group-name "/aws/network-firewall/alert" \
  --filter-pattern '{ $.event.alert.action = "blocked" }' \
  --region ap-northeast-2
```

### 규칙이 바로 적용되지 않음

- **증상**: 규칙 추가 후에도 차단·허용이 바뀌지 않음
- **원인**: Rule Group·정책 변경이 Endpoint에 동기화되는 데 시간이 걸림
- **해결**: `ConfigurationSyncStateSummary`가 `IN_SYNC`가 될 때까지 기다린 뒤 다시 시험

### 기본 차단 환경에서 특정 트래픽만 허용

```text
pass tcp 192.168.10.0/24 any -> 10.0.0.0/16 80 (sid:1001; rev:1;)
pass tcp 192.168.10.0/24 any -> 10.0.0.0/16 443 (sid:1002; rev:1;)
pass icmp 192.168.10.0/24 any -> 10.0.0.0/16 any (sid:1003; rev:1;)
```

Strict order와 Drop established 기본 동작을 쓰면 UDP·ICMP 같은 비연결형 프로토콜은 pass 규칙에 맞지 않는 한 모두 차단되므로(공식 문서: "For connectionless protocols, such as UDP and ICMP, the drop established action drops all packets") 필요한 경우 위처럼 명시적으로 허용합니다.

### 로깅 설정을 한 번에 바꿀 때 오류

- **증상**: `InvalidRequestException: Given logging configuration attempts to create/modify multiple log destination configs`
- **원인**: 한 호출에서 로그 대상을 두 개 이상 추가·삭제함
- **해결**: 로그 유형 수만큼 나눠서 하나씩 추가·삭제 ([11-2](#11-2-로깅-설정-제거) 참고)

### Route Table 삭제 시 DependencyViolation

- **증상**: `DependencyViolation: The routeTable 'rtb-xxxxxxxx' has dependencies and cannot be deleted.`
- **원인**: Route Table에 연결(association)이 남아 있음. IGW Edge association처럼 서브넷 삭제와 무관한 연결도 포함
- **해결**: 남은 association을 확인해 명시적으로 해제한 뒤 삭제

```bash
aws ec2 describe-route-tables \
  --route-table-ids rtb-xxxxxxxx \
  --query "RouteTables[0].Associations[].[RouteTableAssociationId,SubnetId,GatewayId]" \
  --output text \
  --region ap-northeast-2

aws ec2 disassociate-route-table --association-id rtbassoc-xxxxxxxx --region ap-northeast-2
aws ec2 delete-route-table --route-table-id rtb-xxxxxxxx --region ap-northeast-2
```

### VPC 삭제 시 DependencyViolation

- **증상**: `DependencyViolation: The vpc 'vpc-xxxxxxxx' has dependencies and cannot be deleted.`
- **원인**: Firewall과 NAT Gateway는 비동기로 삭제됨. 내부 리소스(Endpoint 등)가 정리되기 전에 VPC 삭제를 시도함
- **해결**: Firewall은 목록에서 사라질 때까지, NAT Gateway는 상태가 `deleted`가 될 때까지 기다린 뒤 진행

```bash
# 결과가 비어 있으면 Firewall 삭제 완료
aws network-firewall list-firewalls \
  --query "Firewalls[?FirewallName=='main-firewall']" \
  --output text \
  --region ap-northeast-2

# deleted 이면 NAT Gateway 삭제 완료
aws ec2 describe-nat-gateways \
  --nat-gateway-ids nat-xxxxxxxx \
  --query "NatGateways[0].State" \
  --output text \
  --region ap-northeast-2
```

### 오류 요약

| 오류                                                        | 원인                          | 해결                                      |
|-------------------------------------------------------------|-------------------------------|-------------------------------------------|
| Firewall 삭제 거부 (로깅 설정 잔존)                         | 로깅 설정이 남아 있음         | [11-2](#11-2-로깅-설정-제거) 후 재시도    |
| `InvalidRequestException: multiple log destination configs` | 로그 대상 동시 추가·제거 시도 | 한 번에 하나씩 순차 호출                  |
| `InvalidTokenException`                                     | 오래된 UpdateToken 사용       | describe로 최신 UpdateToken을 받아 재시도 |
| `InvalidRoute.NotFound`                                     | 경로가 이미 없음              | 무시하고 다음 단계 진행                   |
| `ResourceNotFoundException`                                 | 이미 삭제됨                   | 무시하고 다음 단계 진행                   |

로깅 설정을 비활성화하지 않은 Firewall은 삭제할 수 없습니다([Deleting a firewall](https://docs.aws.amazon.com/network-firewall/latest/developerguide/deleting-firewall.html)). 이때 반환되는 정확한 오류 메시지는 공식 문서에서 확인하지 못했습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 11. 삭제 순서

삭제는 생성의 역순입니다. 트래픽을 먼저 원래 경로로 되돌린 뒤 Firewall을 지웁니다.

```text
1. Route Table을 원래 경로로 복원 (Protected Subnet RT, IGW Edge association 해제)
2. 로깅 설정 제거 (로그 대상을 하나씩 줄임)
3. Delete protection 해제 -> Firewall 삭제 -> 목록에서 사라질 때까지 대기
4. Firewall Policy 삭제 (선택)
5. Rule Group 삭제 (선택)
6. (시험용 VPC 전체 정리 시) NAT GW 삭제 -> deleted 대기 -> EIP 해제
7. 서브넷 삭제 -> Route Table association 해제 -> Route Table 삭제
8. IGW detach -> 삭제 -> VPC 삭제
```

### 11-1. Route Table 복원

```bash
# Protected Subnet RT를 원래 IGW 경로로
aws ec2 replace-route \
  --route-table-id rtb-protected \
  --destination-cidr-block 0.0.0.0/0 \
  --gateway-id igw-xxxxxxxx \
  --region ap-northeast-2

# IGW Edge association 해제 후 Edge RT 삭제
aws ec2 disassociate-route-table --association-id rtbassoc-edge --region ap-northeast-2
aws ec2 delete-route-table --route-table-id rtb-edge --region ap-northeast-2
```

### 11-2. 로깅 설정 제거

🟡 빈 배열로 여러 로그 대상을 한 번에 지울 수 없습니다. 남은 대상이 하나일 때만 빈 배열로 마지막 대상을 지웁니다.

```bash
# ALERT + FLOW 에서 FLOW 제거
aws network-firewall update-logging-configuration \
  --firewall-name "main-firewall" \
  --logging-configuration '{
    "LogDestinationConfigs": [
      {
        "LogType": "ALERT",
        "LogDestinationType": "CloudWatchLogs",
        "LogDestination": {"logGroup": "/aws/network-firewall/alert"}
      }
    ]
  }' \
  --region ap-northeast-2

# 마지막 남은 ALERT 제거
aws network-firewall update-logging-configuration \
  --firewall-name "main-firewall" \
  --logging-configuration '{"LogDestinationConfigs": []}' \
  --region ap-northeast-2
```

### 11-3. Firewall 삭제

```bash
# Delete protection 확인 (true 이면 삭제 불가)
aws network-firewall describe-firewall \
  --firewall-name "main-firewall" \
  --query "Firewall.DeleteProtection" \
  --region ap-northeast-2

aws network-firewall update-firewall-delete-protection \
  --firewall-name "main-firewall" \
  --no-delete-protection \
  --region ap-northeast-2

aws network-firewall delete-firewall \
  --firewall-name "main-firewall" \
  --region ap-northeast-2
```

상태는 `DELETING`을 거쳐 사라집니다. 목록에서 사라졌는지는 [10절의 VPC DependencyViolation](#vpc-삭제-시-dependencyviolation) 명령으로 확인합니다.

### 11-4. Policy와 Rule Group 삭제 (선택)

```bash
aws network-firewall delete-firewall-policy \
  --firewall-policy-name "main-policy" \
  --region ap-northeast-2

aws network-firewall delete-rule-group \
  --rule-group-name "stateless-basic" \
  --type STATELESS \
  --region ap-northeast-2

aws network-firewall delete-rule-group \
  --rule-group-name "allow-domains" \
  --type STATEFUL \
  --region ap-northeast-2

aws network-firewall delete-rule-group \
  --rule-group-name "suricata-basic" \
  --type STATEFUL \
  --region ap-northeast-2
```

[⬆ 목차로 돌아가기](#목차)

---

## 12. 운영 체크리스트

### 구성 전

- [ ] AZ마다 전용 Firewall Subnet이 있고 다른 리소스가 없음
- [ ] 변경 전 Route Table을 저장함 (롤백용)
- [ ] 정책 평가 순서(Action·Strict)와 Rule Group 용량을 정함 (생성 후 변경 불가)
- [ ] 도메인 필터링·IPS 대상 트래픽이 Stateless 단계에서 `aws:forward_to_sfe`로 넘어감
- [ ] 관리형 규칙 그룹의 `ActionOrder`·`StrictOrder`가 정책 평가 순서와 맞음

### 전환 시

- [ ] Firewall `READY`, 설정 `IN_SYNC` 확인 후 경로 전환
- [ ] IGW Edge RT와 Protected Subnet RT를 같은 AZ Endpoint로 함께 바꿈 (대칭)
- [ ] 중앙형이면 Transit Gateway attachment의 Appliance mode 켬
- [ ] 허용·차단 시험과 ALERT 로그 확인

### 운영 중

- [ ] ALERT 로그와 `DroppedPackets` 지표에 경보 설정
- [ ] 규칙 변경은 describe → UpdateToken → update 순서로, 변경 후 `IN_SYNC` 확인
- [ ] 로그 보관 기간과 S3 수명 주기 정책 설정
- [ ] Delete protection 켜 둠
- [ ] AZ당 100 Gbps 한도와 쿼터 사용량 주기적 확인
- [ ] 사용하지 않는 시험용 Firewall은 삭제 (Endpoint 시간 요금)

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- AWS Network Firewall 개발자 가이드: [docs.aws.amazon.com/network-firewall](https://docs.aws.amazon.com/network-firewall/latest/developerguide/) — ★★★☆☆ (확인일 2026-12-14)
- 규칙 액션(Pass·Drop·Forward to stateful): [docs.aws.amazon.com/.../rule-action](https://docs.aws.amazon.com/network-firewall/latest/developerguide/rule-action.html) — ★★★☆☆ (확인일 2026-12-14)
- Network Firewall 규칙 엔진: [docs.aws.amazon.com/.../firewall-rules-engines](https://docs.aws.amazon.com/network-firewall/latest/developerguide/firewall-rules-engines.html) — ★★★☆☆ (확인일 2026-12-14)
- Suricata 규칙 평가 순서: [docs.aws.amazon.com/.../suricata-rule-evaluation-order](https://docs.aws.amazon.com/network-firewall/latest/developerguide/suricata-rule-evaluation-order.html) — ★★★☆☆ (확인일 2026-12-14)
- Firewall Policy 설정: [docs.aws.amazon.com/.../firewall-policy-settings](https://docs.aws.amazon.com/network-firewall/latest/developerguide/firewall-policy-settings.html) — ★★★☆☆ (확인일 2026-12-14)
- VPC Route Table 구성: [docs.aws.amazon.com/.../vpc-config-route-tables](https://docs.aws.amazon.com/network-firewall/latest/developerguide/vpc-config-route-tables.html) — ★★★☆☆ (확인일 2026-12-14)
- 단일 AZ IGW 구성의 Route Table: [docs.aws.amazon.com/.../arch-single-zone-igw](https://docs.aws.amazon.com/network-firewall/latest/developerguide/arch-single-zone-igw.html) — ★★★☆☆ (확인일 2026-11-16)
- Transit Gateway attachment와 Appliance mode: [docs.aws.amazon.com/.../vpc-config-tgw-multi-az](https://docs.aws.amazon.com/network-firewall/latest/developerguide/vpc-config-tgw-multi-az.html) — ★★★☆☆ (확인일 2026-12-14)
- 로깅: [docs.aws.amazon.com/.../firewall-logging](https://docs.aws.amazon.com/network-firewall/latest/developerguide/firewall-logging.html) — ★★★☆☆ (확인일 2026-12-14)
- UpdateLoggingConfiguration(한 번에 하나씩 변경): [docs.aws.amazon.com/.../API_UpdateLoggingConfiguration](https://docs.aws.amazon.com/network-firewall/latest/APIReference/API_UpdateLoggingConfiguration.html) — ★★★☆☆ (확인일 2026-12-14)
- LogDestinationConfig(대상별 키): [docs.aws.amazon.com/.../API_LogDestinationConfig](https://docs.aws.amazon.com/network-firewall/latest/APIReference/API_LogDestinationConfig.html) — ★★★☆☆ (확인일 2026-12-14)
- FirewallStatus: [docs.aws.amazon.com/.../API_FirewallStatus](https://docs.aws.amazon.com/network-firewall/latest/APIReference/API_FirewallStatus.html) — ★★★☆☆
- UpdateFirewallPolicy(UpdateToken 필수): [docs.aws.amazon.com/.../API_UpdateFirewallPolicy](https://docs.aws.amazon.com/network-firewall/latest/APIReference/API_UpdateFirewallPolicy.html) — ★★★☆☆
- CloudWatch 지표: [docs.aws.amazon.com/.../monitoring-cloudwatch](https://docs.aws.amazon.com/network-firewall/latest/developerguide/monitoring-cloudwatch.html) — ★★★☆☆ (확인일 2026-12-14)
- 위협 시그니처 관리형 규칙 그룹: [docs.aws.amazon.com/.../aws-managed-rule-groups-threat-signature](https://docs.aws.amazon.com/network-firewall/latest/developerguide/aws-managed-rule-groups-threat-signature.html) — ★★★☆☆
- TLS Inspection Configuration: [docs.aws.amazon.com/.../tls-inspection-configurations](https://docs.aws.amazon.com/network-firewall/latest/developerguide/tls-inspection-configurations.html) — ★★★☆☆ (확인일 2026-12-14)
- AWS CLI network-firewall 명령: [awscli.amazonaws.com](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/network-firewall/index.html) — ★★★☆☆
- Suricata Rule Language: [suricata.readthedocs.io](https://suricata.readthedocs.io/en/latest/rules/) — ★★★☆☆
- AWS Network Firewall Workshop: [catalog.workshops.aws](https://catalog.workshops.aws/networkfirewall) — ★★☆☆☆

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-05-12

**마지막 업데이트**: 2026-12-22

© 2026 siasia86. Licensed under CC BY 4.0.
