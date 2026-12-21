# AWS 리전 코드와 약칭 전체 목록

AWS 리전 38개의 코드, 위치, 옵트인 필요 여부와 리소스 이름에 쓰는 약칭을 한 표로 정리합니다. 리전 코드와 위치 표기는 AWS가 정하지만, 약칭은 AWS 공식 표기가 아니라 업계 관례입니다. 약칭을 이름 규칙에 넣는 방법은 [AWS 리소스 약어와 이름 규칙](aws_naming_abbreviations.md)에 있습니다.

## 목차

| 섹션                                                                                                           |
|----------------------------------------------------------------------------------------------------------------|
| [1. 원본과 범위](#1-원본과-범위) / [2. 약칭 규칙](#2-약칭-규칙) / [3. 전체 표](#3-전체-표)                     |
| [4. 짧은 형식 겹침](#4-짧은-형식-겹침) / [5. 목록 갱신 방법](#5-목록-갱신-방법) / [6. 확인 범위](#6-확인-범위) |

---

## 1. 원본과 범위

| 항목      | 내용                                                                                                                  |
|-----------|-----------------------------------------------------------------------------------------------------------------------|
| 목록 원본 | AWS CLI 2.34.30에 들어 있는 botocore `endpoints.json`의 `partitions[].regions`(파일 날짜 2026-04-14, 추출 2026-12-17) |
| 공식 대조 | AWS 공식 문서 AWS Regions의 상용 리전 표(2026-12-17). 상용 34개가 원본과 같음                                         |
| 포함      | 상용(`aws`) 34개, 중국(`aws-cn`) 2개, GovCloud(`aws-us-gov`) 2개, 합계 38개                                           |
| 제외      | 격리 리전(`aws-iso`·`aws-iso-b`·`aws-iso-e`·`aws-iso-f`)과 유럽 주권 클라우드(`aws-eusc`). 일반 계정으로 쓸 수 없음   |
| 약칭      | AWS 공식 표기가 아닌 관례. 조직마다 다를 수 있음                                                                      |

- 🟡 옵트인이 "필요"인 리전은 계정에서 먼저 켜야 쓸 수 있습니다. 2019-03-20 이후 출시된 리전이 여기에 해당하며, 켜기 전에는 그 리전에 리소스를 만들 수 없습니다.
- 중국 리전과 GovCloud 리전은 상용 계정과 별개인 전용 계정이 필요하므로 옵트인 대상이 아닙니다.
- 위치(한국어)는 지명을 옮긴 것이며 AWS 한국어 콘솔의 표기와 다를 수 있습니다.
- [AWS 개요](aws_overview.md)의 리전 수 40개는 AWS 글로벌 인프라 페이지 기준이고, 이 표의 38개와 집계 범위가 다릅니다. 차이 2개가 어느 리전인지는 확인하지 못했습니다(미확인).

---

## 2. 약칭 규칙

리전 코드는 `<지역>-<방향>-<번호>` 구조입니다. 약칭은 이 세 부분을 줄여 붙입니다.

| 형식      | 만드는 방법                        | 예                         |
|-----------|------------------------------------|----------------------------|
| 긴 형식   | 지역 그대로 + 방향 약자 + 번호     | `ap-southeast-1` → `apse1` |
| 짧은 형식 | 지역 첫 글자 + 방향 첫 글자 + 번호 | `ap-southeast-1` → `as1`   |

| 방향      | 약자(긴 형식) | 첫 글자(짧은 형식) |
|-----------|---------------|--------------------|
| east      | `e`           | `e`                |
| west      | `w`           | `w`                |
| north     | `n`           | `n`                |
| south     | `s`           | `s`                |
| central   | `c`           | `c`                |
| northeast | `ne`          | `n`                |
| northwest | `nw`          | `n`                |
| southeast | `se`          | `s`                |

- GovCloud는 지역 부분이 `us-gov`이므로 긴 형식은 `usgov`(예: `usgove1`), 짧은 형식은 `ug`(예: `uge1`)를 씁니다.
- 긴 형식은 38개가 모두 다릅니다. 짧은 형식은 4종이 겹칩니다(4절).

---

## 3. 전체 표

| 구분     | 리전 코드        | 위치(AWS 표기)             | 위치(한국어)          | 옵트인    | 긴 형식   | 짧은 형식   |
|----------|------------------|----------------------------|-----------------------|-----------|-----------|-------------|
| 상용     | `af-south-1`     | Africa (Cape Town)         | 남아프리카 케이프타운 | 필요      | `afs1`    | `as1`(겹침) |
| 상용     | `ap-east-1`      | Asia Pacific (Hong Kong)   | 홍콩                  | 필요      | `ape1`    | `ae1`       |
| 상용     | `ap-east-2`      | Asia Pacific (Taipei)      | 타이베이              | 필요      | `ape2`    | `ae2`       |
| 상용     | `ap-northeast-1` | Asia Pacific (Tokyo)       | 도쿄                  | 불필요    | `apne1`   | `an1`       |
| 상용     | `ap-northeast-2` | Asia Pacific (Seoul)       | 서울                  | 불필요    | `apne2`   | `an2`       |
| 상용     | `ap-northeast-3` | Asia Pacific (Osaka)       | 오사카                | 불필요    | `apne3`   | `an3`       |
| 상용     | `ap-south-1`     | Asia Pacific (Mumbai)      | 뭄바이                | 불필요    | `aps1`    | `as1`(겹침) |
| 상용     | `ap-south-2`     | Asia Pacific (Hyderabad)   | 하이데라바드          | 필요      | `aps2`    | `as2`(겹침) |
| 상용     | `ap-southeast-1` | Asia Pacific (Singapore)   | 싱가포르              | 불필요    | `apse1`   | `as1`(겹침) |
| 상용     | `ap-southeast-2` | Asia Pacific (Sydney)      | 시드니                | 불필요    | `apse2`   | `as2`(겹침) |
| 상용     | `ap-southeast-3` | Asia Pacific (Jakarta)     | 자카르타              | 필요      | `apse3`   | `as3`       |
| 상용     | `ap-southeast-4` | Asia Pacific (Melbourne)   | 멜버른                | 필요      | `apse4`   | `as4`       |
| 상용     | `ap-southeast-5` | Asia Pacific (Malaysia)    | 말레이시아            | 필요      | `apse5`   | `as5`       |
| 상용     | `ap-southeast-6` | Asia Pacific (New Zealand) | 뉴질랜드              | 필요      | `apse6`   | `as6`       |
| 상용     | `ap-southeast-7` | Asia Pacific (Thailand)    | 태국                  | 필요      | `apse7`   | `as7`       |
| 상용     | `ca-central-1`   | Canada (Central)           | 캐나다 중부           | 불필요    | `cac1`    | `cc1`       |
| 상용     | `ca-west-1`      | Canada West (Calgary)      | 캘거리                | 필요      | `caw1`    | `cw1`       |
| 상용     | `eu-central-1`   | Europe (Frankfurt)         | 프랑크푸르트          | 불필요    | `euc1`    | `ec1`       |
| 상용     | `eu-central-2`   | Europe (Zurich)            | 취리히                | 필요      | `euc2`    | `ec2`       |
| 상용     | `eu-north-1`     | Europe (Stockholm)         | 스톡홀름              | 불필요    | `eun1`    | `en1`       |
| 상용     | `eu-south-1`     | Europe (Milan)             | 밀라노                | 필요      | `eus1`    | `es1`       |
| 상용     | `eu-south-2`     | Europe (Spain)             | 스페인                | 필요      | `eus2`    | `es2`       |
| 상용     | `eu-west-1`      | Europe (Ireland)           | 아일랜드              | 불필요    | `euw1`    | `ew1`       |
| 상용     | `eu-west-2`      | Europe (London)            | 런던                  | 불필요    | `euw2`    | `ew2`       |
| 상용     | `eu-west-3`      | Europe (Paris)             | 파리                  | 불필요    | `euw3`    | `ew3`       |
| 상용     | `il-central-1`   | Israel (Tel Aviv)          | 텔아비브              | 필요      | `ilc1`    | `ic1`       |
| 상용     | `me-central-1`   | Middle East (UAE)          | 아랍에미리트          | 필요      | `mec1`    | `mc1`(겹침) |
| 상용     | `me-south-1`     | Middle East (Bahrain)      | 바레인                | 필요      | `mes1`    | `ms1`       |
| 상용     | `mx-central-1`   | Mexico (Central)           | 멕시코 중부           | 필요      | `mxc1`    | `mc1`(겹침) |
| 상용     | `sa-east-1`      | South America (São Paulo)  | 상파울루              | 불필요    | `sae1`    | `se1`       |
| 상용     | `us-east-1`      | US East (N. Virginia)      | 버지니아 북부         | 불필요    | `use1`    | `ue1`       |
| 상용     | `us-east-2`      | US East (Ohio)             | 오하이오              | 불필요    | `use2`    | `ue2`       |
| 상용     | `us-west-1`      | US West (N. California)    | 캘리포니아 북부       | 불필요    | `usw1`    | `uw1`       |
| 상용     | `us-west-2`      | US West (Oregon)           | 오리건                | 불필요    | `usw2`    | `uw2`       |
| 중국     | `cn-north-1`     | China (Beijing)            | 베이징                | 해당 없음 | `cnn1`    | `cn1`(겹침) |
| 중국     | `cn-northwest-1` | China (Ningxia)            | 닝샤                  | 해당 없음 | `cnnw1`   | `cn1`(겹침) |
| GovCloud | `us-gov-east-1`  | AWS GovCloud (US-East)     | GovCloud 동부         | 해당 없음 | `usgove1` | `uge1`      |
| GovCloud | `us-gov-west-1`  | AWS GovCloud (US-West)     | GovCloud 서부         | 해당 없음 | `usgovw1` | `ugw1`      |

- 표는 구분 안에서 리전 코드 순입니다. 공식 문서는 위치 이름 순으로 정렬합니다.
- 각 리전의 가용 영역 수와 국가는 공식 문서 AWS Regions의 표에 있습니다.

---

## 4. 짧은 형식 겹침

| 짧은 형식 | 겹치는 리전                                  |
|-----------|----------------------------------------------|
| `as1`     | `af-south-1`, `ap-south-1`, `ap-southeast-1` |
| `as2`     | `ap-south-2`, `ap-southeast-2`               |
| `cn1`     | `cn-north-1`, `cn-northwest-1`               |
| `mc1`     | `me-central-1`, `mx-central-1`               |

- `eu-central-2`의 짧은 형식 `ec2`는 EC2 서비스 이름과 같아서, 리소스 이름 안에서 리전인지 서비스인지 헷갈릴 수 있습니다.
- 지금 쓰는 리전끼리 겹치지 않더라도, 새 리전을 쓰기 시작하면 겹칠 수 있습니다. 리전이 늘어날 수 있으면 긴 형식을 씁니다.
- 짧은 형식을 이미 쓰고 있다면, 겹치는 리전을 추가하기 전에 그 리전만 다른 약칭으로 정해 대응표에 적어 둡니다.

---

## 5. 목록 갱신 방법

새 리전이 생기면 같은 원본에서 다시 추출해 표를 고칩니다. AWS CLI를 새 버전으로 올리면 `endpoints.json`도 함께 바뀝니다.

```bash
# official AWS CLI v2 installer on Linux: list every Region in the bundled endpoints.json
F="$(dirname "$(readlink -f "$(command -v aws)")")/awscli/botocore/data/endpoints.json"
python3 -c '
import json, sys
for p in json.load(open(sys.argv[1]))["partitions"]:
    for code, info in sorted(p.get("regions", {}).items()):
        print(p["partition"], code, info.get("description", ""), sep="\t")
' "$F"
```

```bash
# with credentials: Regions visible to this account and their opt-in status
aws account list-regions \
  --query 'Regions[].[RegionName,RegionOptStatus]' --output text
```

- 첫 명령은 자격증명 없이 실행되며, 격리 리전까지 모든 파티션을 보여 줍니다. 이 문서의 범위는 `aws`·`aws-cn`·`aws-us-gov`입니다.
- 둘째 명령은 그 계정에서 켜진 리전(`ENABLED`, `ENABLED_BY_DEFAULT`)과 꺼진 리전(`DISABLED`)을 구분합니다.
- 새 리전을 추가하면 약칭이 기존 약칭과 겹치지 않는지 4절을 다시 확인합니다.

---

## 6. 확인 범위

| 항목                                    | 확인 방법                                                                                                                                          |
|-----------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------|
| 리전 코드 38개와 위치 표기              | AWS CLI 2.34.30 botocore `endpoints.json`(2026-12-17 추출)                                                                                         |
| 상용 34개, 옵트인 필요 여부             | AWS 공식 문서 AWS Regions의 표와 대조(2026-12-17). 위치 표기는 `sa-east-1`만 원본이 `Sao Paulo`, 공식 문서가 `São Paulo`이며 표는 공식 문서를 따름 |
| 긴 형식이 모두 다름, 짧은 형식 겹침 4종 | 2절 규칙으로 38개를 계산해 확인                                                                                                                    |
| 약칭                                    | 관례, AWS 공식 표기 아님                                                                                                                           |
| 위치(한국어)                            | 지명 번역, AWS 한국어 콘솔과 대조하지 않음                                                                                                         |

---

## 참고 자료

- AWS Global Infrastructure: [AWS Regions](https://docs.aws.amazon.com/global-infrastructure/latest/regions/aws-regions.html) — ★★★☆☆
- AWS Account Management: [Enable or disable a Region in your account](https://docs.aws.amazon.com/accounts/latest/reference/manage-acct-regions.html) — ★★★☆☆
- AWS CLI Command Reference: [account list-regions](https://docs.aws.amazon.com/cli/latest/reference/account/list-regions.html) — ★★★☆☆
- [AWS 리소스 약어와 이름 규칙](aws_naming_abbreviations.md) — 약칭을 이름 규칙에 넣는 방법
- [AWS 개요](aws_overview.md) — 리전, 계정 구조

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

**마지막 업데이트**: 2026-12-21

© 2026 siasia86. Licensed under CC BY 4.0.
