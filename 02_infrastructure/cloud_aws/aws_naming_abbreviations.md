# AWS 리소스 약어와 이름 규칙

클라우드 인프라에서 자주 쓰는 환경 약어, AWS 리소스 ID 접두사, 리전 약칭을 한곳에 모으고, 이를 조합한 이름 규칙의 예를 정리합니다. AWS가 정한 이름 표준은 없으며, 여기의 약어와 형식은 업계 관례와 공개 자료를 정리한 것입니다. 배포 환경 각각의 역할과 승격 흐름은 [배포 환경 이름과 역할](../../03_engineering/delivery/deployment_environments.md)에 있습니다.

## 목차

| 섹션                                                                                           |
|------------------------------------------------------------------------------------------------|
| [1. 개요](#1-개요) / [2. 환경 약어](#2-환경-약어) / [3. 리소스 ID 접두사](#3-리소스-id-접두사) |
| [4. 리전 코드와 약칭](#4-리전-코드와-약칭) / [5. 이름 규칙](#5-이름-규칙)                      |
| [6. 예시: VPC 피어링 이름](#6-예시-vpc-피어링-이름) / [7. 체크리스트](#7-체크리스트)           |
| [8. 확인 범위](#8-확인-범위)                                                                   |

---

## 1. 개요

| 항목        | 내용                                                                                |
|-------------|-------------------------------------------------------------------------------------|
| 대상        | AWS 리소스의 `Name` 태그, 리소스 이름(버킷·Role·로드 밸런서 등), 환경 태그 값       |
| AWS가 정함  | 리소스 ID 형식(`vpc-…`), 리전 코드(`ap-northeast-2`), 이름 길이·허용 문자           |
| 조직이 정함 | 환경 약어, 리전 약칭, 이름의 조합 순서와 구분자                                     |
| 핵심 원칙   | 한 번 정한 약어를 이름과 태그에 똑같이 쓰고, 이름에 다 담지 못하는 정보는 태그에 둠 |

AWS 태그 백서는 이름을 구조적으로 짓더라도 이름 하나에 담을 수 있는 정보가 적다고 설명합니다. 그래서 EC2의 `Name` 태그처럼 이름은 사람이 알아보는 용도로 두고, 비용·자동화·권한에 쓰는 정보는 태그로 나누어 둡니다. 같은 백서는 태그 체계를 정할 때 대소문자, 하이픈과 밑줄, 계층 표기를 미리 정하라고 권합니다.

- 리소스 ID는 AWS가 만들고 바꿀 수 없습니다. 이름(`Name` 태그)은 사람이 붙이며 중복될 수 있습니다. 자동화 스크립트는 이름이 아니라 ID나 태그로 대상을 찾습니다.
- 태그는 대소문자를 구분합니다. `Env=prd`와 `env=prd`는 다른 태그입니다.

---

## 2. 환경 약어

| 약어        | 원말                    | 성격                              | 주 사용자        | 데이터              | 안정성                  |
|-------------|-------------------------|-----------------------------------|------------------|---------------------|-------------------------|
| `sbx`       | sandbox                 | 자유롭게 만들고 지우는 실험 환경  | 개발·인프라      | 가짜 또는 없음      | 언제 지워도 됨          |
| `dev`       | development             | 공용 개발 환경                    | 개발자           | 가짜·샘플           | 자주 깨져도 됨          |
| `tst`       | test                    | 기능·통합 시험                    | 개발자, CI       | 시험용              | 시험 중에는 고정        |
| `qa`        | quality assurance       | 출시 전 품질 검증                 | QA               | 시험용(운영과 비슷) | 검증 기간에는 고정      |
| `uat`       | user acceptance test    | 현업·고객의 승인 확인             | 기획·현업·고객   | 운영과 비슷(가림)   | 운영에 가깝게           |
| `stg`       | staging                 | 운영과 같은 구성의 최종 배포 점검 | 인프라·개발 리드 | 운영 복제(가림)     | 운영 수준               |
| `prd`       | production              | 실사용 운영                       | 사용자·운영      | 실데이터            | 가장 높음, 승인 후 변경 |
| `dr`        | disaster recovery       | 운영 장애 때 넘겨받는 대기 환경   | 운영             | 운영 복제           | 운영 수준               |
| `shr`       | shared                  | 여러 환경이 함께 쓰는 공용 인프라 | 인프라           | 설정·공용 자료      | 높음                    |
| `ops`/`mgt` | operations / management | 모니터링·로그·배포·백업 도구 전용 | 인프라·운영      | 지표·로그           | 높음                    |

- 배포 흐름: `sbx` → `dev` → `tst` → `qa` → `uat` → `stg` → `prd`. `shr`·`ops`·`dr`은 흐름 밖에 둡니다.
- 모든 단계를 두지 않아도 됩니다. 규모에 맞게 고릅니다.

| 규모             | 조합                          |
|------------------|-------------------------------|
| 최소             | `dev` → `prd`                 |
| 일반             | `dev` → `stg` → `prd`         |
| 시험 분리        | `dev` → `tst` → `stg` → `prd` |
| 공용 인프라 분리 | 위 조합 + `shr` 또는 `ops`    |

AWS 태그 백서의 태그 체계 예시도 환경(SDLC 단계) 태그 값으로 `Prod`, `Dev`, `Test`, `Sandbox`를 듭니다. 이름은 조직마다 달라도 단계 구성은 비슷합니다.

**지킬 것**

- 같은 환경을 두 표기로 쓰지 않습니다. `prod`와 `prd`, `test`와 `tst`, `stage`와 `stg`가 섞이면 검색과 자동화 스크립트가 깨집니다.
- 길이를 세 글자로 맞추면 정렬과 검색이 쉽습니다. `qa`를 `qas`처럼 늘리는 조직도 있지만 흔하지 않습니다. 길이보다 한 표기로 통일하는 것이 더 중요합니다.
- 정한 약어를 리소스 이름과 환경 태그 값에 똑같이 씁니다(예: 이름 `prd-…`, 태그 `Environment=prd`).

---

## 3. 리소스 ID 접두사

AWS 리소스 ID는 리소스 종류를 나타내는 접두사, 하이픈, 16진수 문자열로 이루어집니다. 아래 접두사는 AWS CLI 명령 참조(`aws ec2 describe-…`)의 예시 출력에서 확인했습니다. AWS는 접두사의 글자 풀이를 따로 밝히지 않으므로 "읽는 법"은 관례입니다.

| 접두사        | 리소스                            | 읽는 법(관례)                |
|---------------|-----------------------------------|------------------------------|
| `vpc-`        | VPC                               | virtual private cloud        |
| `subnet-`     | 서브넷                            | subnet                       |
| `rtb-`        | 라우팅 테이블                     | route table                  |
| `acl-`        | 네트워크 ACL                      | access control list          |
| `igw-`        | 인터넷 게이트웨이                 | internet gateway             |
| `eigw-`       | 송신 전용 인터넷 게이트웨이(IPv6) | egress-only internet gateway |
| `nat-`        | NAT 게이트웨이                    | NAT gateway                  |
| `tgw-`        | 트랜짓 게이트웨이                 | transit gateway              |
| `tgw-attach-` | 트랜짓 게이트웨이 연결            | transit gateway attachment   |
| `pcx-`        | VPC 피어링 연결                   | peering connection           |
| `vpce-`       | VPC 엔드포인트                    | VPC endpoint                 |
| `pl-`         | 접두사 목록                       | prefix list                  |
| `dopt-`       | DHCP 옵션 세트                    | DHCP options                 |
| `vgw-`        | 가상 프라이빗 게이트웨이          | virtual private gateway      |
| `cgw-`        | 고객 게이트웨이                   | customer gateway             |
| `vpn-`        | Site-to-Site VPN 연결             | VPN connection               |
| `sg-`         | 보안 그룹                         | security group               |
| `sgr-`        | 보안 그룹 규칙                    | security group rule          |
| `eni-`        | 네트워크 인터페이스               | elastic network interface    |
| `eipalloc-`   | 탄력적 IP 할당                    | elastic IP allocation        |
| `i-`          | EC2 인스턴스                      | instance                     |
| `ami-`        | AMI                               | Amazon Machine Image         |
| `vol-`        | EBS 볼륨                          | volume                       |
| `snap-`       | EBS 스냅샷                        | snapshot                     |
| `lt-`         | 시작 템플릿                       | launch template              |
| `key-`        | 키 페어                           | key pair                     |

- 접두사 뒤 문자열은 예전 리소스는 8자리, 최근 리소스는 17자리가 많습니다. 길이를 가정한 스크립트는 두 길이를 모두 받아야 합니다.
- 이름에 접두사를 넣으면(예: `…-pcx-…`) 이름만 보고 종류를 알 수 있습니다. 다만 접두사를 ID와 헷갈리지 않도록 이름 맨 앞에는 두지 않는 편이 낫습니다(`pcx-prd-…`보다 `prd-pcx-…`).

---

## 4. 리전 코드와 약칭

리전 코드(`ap-northeast-2`)는 AWS가 정합니다. 이름에 그대로 넣으면 길어지므로 줄여 쓰는 경우가 많고, 줄이는 방식은 조직이 정합니다.

| 리전 코드        | 위치(AWS 표기)           | 약칭(긴 형식) | 약칭(짧은 형식) |
|------------------|--------------------------|---------------|-----------------|
| `us-east-1`      | US East (N. Virginia)    | `use1`        | `ue1`           |
| `us-east-2`      | US East (Ohio)           | `use2`        | `ue2`           |
| `us-west-2`      | US West (Oregon)         | `usw2`        | `uw2`           |
| `ap-northeast-1` | Asia Pacific (Tokyo)     | `apne1`       | `an1`           |
| `ap-northeast-2` | Asia Pacific (Seoul)     | `apne2`       | `an2`           |
| `ap-northeast-3` | Asia Pacific (Osaka)     | `apne3`       | `an3`           |
| `ap-southeast-1` | Asia Pacific (Singapore) | `apse1`       | `as1`           |
| `ap-southeast-2` | Asia Pacific (Sydney)    | `apse2`       | `as2`           |
| `ap-south-1`     | Asia Pacific (Mumbai)    | `aps1`        | `as1`(겹침)     |
| `eu-west-1`      | Europe (Ireland)         | `euw1`        | `ew1`           |
| `eu-central-1`   | Europe (Frankfurt)       | `euc1`        | `ec1`           |

- 리전 38개 전체의 코드와 약칭은 [AWS 리전 코드와 약칭 전체 목록](aws_region_codes.md)에 있습니다.
- 긴 형식은 리전 코드의 각 부분을 줄여 붙입니다(`ap` + `ne` + `2`). 짧은 형식은 앞글자만 남깁니다.
- 🟡 짧은 형식은 겹칠 수 있습니다. 표처럼 `ap-southeast-1`과 `ap-south-1`이 둘 다 `as1`이 됩니다. 앞으로 쓸 리전까지 고려해 겹치지 않는 형식을 고릅니다.
- 리전이 하나뿐이면 이름에서 리전을 빼고 태그로만 남겨도 됩니다. 리전 간 연결(피어링, 복제)이 있으면 이름에 넣는 편이 알아보기 쉽습니다.
- 가용 영역은 리전 약칭 뒤에 영역 문자를 붙이는 방식이 흔합니다(예: `apne2a`). 다만 영역 이름은 계정마다 실제 영역과 대응이 다르므로, 계정 간에 같은 영역을 맞출 때는 AZ ID(`apne2-az1` 형식)를 씁니다.

---

## 5. 이름 규칙

**구성 요소와 순서**

```
<env>-<service>[-<role>]-<resource>[-<region>][-<nn>]

prd-shop-web-alb-apne2
stg-shop-db-sg-apne2
prd-monitor-vpc-use1
dev-batch-ec2-apne2-01
```

| 요소         | 예                   | 설명                                                  |
|--------------|----------------------|-------------------------------------------------------|
| `<env>`      | `prd`, `stg`, `dev`  | 2절 환경 약어. 맨 앞에 두면 환경별로 정렬·검색이 쉬움 |
| `<service>`  | `shop`, `monitor`    | 서비스·시스템 이름                                    |
| `<role>`     | `web`, `db`, `batch` | 서비스 안의 역할                                      |
| `<resource>` | `alb`, `sg`, `vpc`   | 리소스 종류. 3절 접두사나 서비스 약칭                 |
| `<region>`   | `apne2`              | 4절 리전 약칭. 리전이 하나면 생략 가능                |
| `<nn>`       | `01`, `02`           | 같은 종류가 여럿일 때 두 자리 번호                    |

**글자 규칙**

- 소문자, 숫자, 하이픈(`-`)만 씁니다. S3 버킷 이름은 대문자와 밑줄을 허용하지 않으므로, 모든 리소스를 이 규칙에 맞추면 버킷에도 같은 이름 체계를 쓸 수 있습니다.
- 공백과 한글은 넣지 않습니다. 일부 리소스는 허용하지만 CLI·스크립트에서 따옴표 처리가 필요해집니다.
- 길이 제한이 짧은 리소스를 기준으로 줄입니다. 예를 들어 로드 밸런서와 대상 그룹 이름은 32자, S3 버킷은 63자, IAM Role은 64자까지입니다.
- 계정 ID, 개인 이름, 비밀 값은 이름에 넣지 않습니다. 이름은 콘솔·로그·청구서 곳곳에 노출됩니다.

**이름과 태그를 함께 쓰기**

| 태그 키       | 값 예                    | 용도                                   |
|---------------|--------------------------|----------------------------------------|
| `Name`        | `prd-shop-web-alb-apne2` | 콘솔 목록에 보이는 이름                |
| `Environment` | `prd`                    | 비용 집계, 권한 정책 조건, 일정 자동화 |
| `Service`     | `shop`                   | 서비스별 비용·검색                     |
| `Owner`       | `team-platform`          | 담당 팀 연락                           |

태그 키의 대소문자 형식(`Environment`, `environment`, `env`)도 하나로 정합니다. AWS Organizations 태그 정책으로 허용 키와 값을 강제할 수 있습니다.

---

## 6. 예시: VPC 피어링 이름

피어링 연결은 두 VPC를 잇기 때문에 이름에 양쪽을 모두 넣어야 합니다. 아래는 한 가지 형식의 예이며 AWS 공식 규칙이 아닙니다.

```
<env>-pcx-<hub-side>--<peer-side>
each side = <service>[-<role>]-<region>

prd-pcx-monitor-use1--shop-use1
prd-pcx-shared-apne2--shop-web-apne2
```

| 결정              | 내용                                                                                      |
|-------------------|-------------------------------------------------------------------------------------------|
| 두 측 구분자 `--` | 각 측 안에 이미 `-`가 있어 경계를 `--`로 나눔. 스크립트에서 `--`로 잘라 두 측을 얻기 쉬움 |
| 방향 없음         | `to`·`from`과 달리 요청·수락 방향을 뜻하지 않음. 방향은 `Side` 태그 등으로 따로 둠        |
| 앞에 둘 측        | 중심(공용) VPC를 앞에 둠. 둘 다 중심이 아니면 알파벳순                                    |
| 계정 간 연결      | 태그는 계정마다 따로 붙으므로 양쪽 계정에 같은 `Name` 태그를 붙임                         |

**다른 형식과 비교**

| 형식        | 예                       | 장점                               | 단점                                      |
|-------------|--------------------------|------------------------------------|-------------------------------------------|
| `--` 구분   | `prd-pcx-a-use1--b-use1` | 방향 없음, 기계적으로 나누기 쉬움  | `--`를 처음 보는 사람에게 낯섦            |
| `-to-` 구분 | `prd-a-to-b`             | 읽기 쉬움, 요청→수락 방향이 드러남 | 서비스 이름에 `to`가 있으면 나누기 어려움 |
| `-x-` 구분  | `prd-pcx-a-x-b`          | 짧음                               | 서비스 이름에 `x`가 있으면 헷갈림         |
| 밑줄 구분   | `prd-pcx-a_b`            | 경계가 눈에 띔                     | 소문자·하이픈만 쓰는 5절 규칙에서 벗어남  |

AWS Builder Center의 VPC 피어링 해설 글도 `demo-a-to-b`, `prod-to-shared-services` 같은 `-to-` 형식을 예로 듭니다. 어느 형식이든 하나를 정해 모든 피어링에 똑같이 쓰는 것이 핵심입니다.

---

## 7. 체크리스트

- [ ] 환경 약어 표를 정하고 같은 환경을 두 표기로 쓰지 않는다
- [ ] 리전 약칭 형식을 정하고, 쓸 리전끼리 약칭이 겹치지 않는지 확인했다
- [ ] 이름 구성 요소의 순서와 구분자를 문서로 남겼다
- [ ] 소문자·숫자·하이픈만 쓰고, 가장 짧은 길이 제한 안에 들어간다
- [ ] 이름에 계정 ID·개인 이름·비밀 값이 없다
- [ ] `Name`과 환경 태그 값이 같은 약어를 쓴다
- [ ] 태그 키의 대소문자 형식을 하나로 정했다
- [ ] 계정 간 연결은 양쪽 계정에 같은 `Name` 태그를 붙였다
- [ ] 자동화는 이름이 아니라 ID나 태그로 대상을 찾는다

---

## 8. 확인 범위

| 항목                                    | 확인 방법                                                             |
|-----------------------------------------|-----------------------------------------------------------------------|
| 리소스 ID 접두사 26개                   | AWS CLI 2.34 `aws ec2 describe-…` 명령 도움말의 예시 출력(2026-12-17) |
| 리전 코드와 위치 표기                   | AWS 공식 문서 AWS Regions(2026-12-17)                                 |
| 이름 하나에 담을 정보의 한계, 태그 체계 | AWS 태그 백서 원문(2026-12-17)                                        |
| `-to-` 형식 예                          | AWS Builder Center 글(2026-12-17)                                     |
| 환경·리전 약칭, `--` 형식               | 업계 관례 정리, 공식 표준 아님                                        |
| 접두사의 글자 풀이                      | 관례, AWS 문서에 풀이 없음                                            |

---

## 참고 자료

- AWS 백서: [Best Practices for Tagging AWS Resources](https://docs.aws.amazon.com/whitepapers/latest/tagging-best-practices/tagging-best-practices.html) — ★★★☆☆
- AWS 백서: [Defining and publishing a tagging schema](https://docs.aws.amazon.com/whitepapers/latest/tagging-best-practices/defining-and-publishing-a-tagging-schema.html) — ★★★☆☆
- AWS Resource Groups and Tag Editor: [Tagging your AWS resources](https://docs.aws.amazon.com/tag-editor/latest/userguide/tagging.html) — ★★★☆☆
- AWS Global Infrastructure: [AWS Regions](https://docs.aws.amazon.com/global-infrastructure/latest/regions/aws-regions.html) — ★★★☆☆
- AWS CLI Command Reference: [ec2](https://docs.aws.amazon.com/cli/latest/reference/ec2/) — ★★★☆☆
- Amazon VPC Peering: [Create a VPC peering connection](https://docs.aws.amazon.com/vpc/latest/peering/create-vpc-peering-connection.html) — ★★★☆☆
- AWS Builder Center: [VPC Peering on AWS Explained](https://builder.aws.com/content/3LkMGaKSCuHhcxJyVV3c4A904k1/vpc-peering-on-aws-explained-connect-two-vpcs-privately-with-the-console-and-cli) — ★★☆☆☆
- [배포 환경 이름과 역할](../../03_engineering/delivery/deployment_environments.md) — 환경별 역할, 승격 흐름
- [VPC Peering 개념](vpc_peering_concepts.md) — 피어링 연결의 상태와 제한 사항
- [S3 버킷 생성 옵션](s3_bucket_create_options.md) — 버킷 이름 규칙 제약

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-12-17

**마지막 업데이트**: 2026-12-17

© 2026 siasia86. Licensed under CC BY 4.0.
