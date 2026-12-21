# 배포 환경 이름과 역할 (dev · stage · prod)

예전에는 dev, qa, live로 부르던 배포 환경을 요즘은 dev, stage(staging), prod(production)로 부르는 경우가 많습니다. 이 문서는 두 이름 체계의 대응, 각 환경의 역할과 차이, 함께 쓰이는 환경 이름, 이름 규칙과 운영 주의점을 정리합니다.

## 목차

| 섹션                                                                                           |
|------------------------------------------------------------------------------------------------|
| [1. 개요](#1-개요) / [2. 이름 대응](#2-이름-대응) / [3. 이름이 바뀐 배경](#3-이름이-바뀐-배경) |
| [4. 환경별 역할](#4-환경별-역할) / [5. 함께 쓰이는 환경 이름](#5-함께-쓰이는-환경-이름)        |
| [6. 이름 규칙](#6-이름-규칙) / [7. 요즘 흐름](#7-요즘-흐름) / [8. 운영 주의점](#8-운영-주의점) |
| [9. 체크리스트](#9-체크리스트) / [10. 트러블슈팅](#10-트러블슈팅)                              |

## 1. 개요

| 항목      | 값                                                                                                                                                |
|-----------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| 목적      | 변경을 실제 사용자에게 내보내기 전에 단계별로 확인하고, 단계마다 위험과 권한을 분리함                                                             |
| 기본 구조 | `local` → `dev` → `stage` → `prod`. 같은 빌드 결과물을 순서대로 승격(promotion)함                                                                 |
| 출처      | The Twelve-Factor App(Config, Dev/prod parity), AWS 백서 "Organizing Your AWS Environment", Microsoft Learn Azure Deployment Environments         |
| 연관 문서 | [Progressive Delivery](./progressive_delivery.md), [Feature Flag 관리](./feature_flag_management.md), [Change Management](./change_management.md) |

환경 이름은 표준 규격이 정한 것이 아니라 업계 관례입니다. 조직마다 이름과 단계 수가 다르므로, 이름보다 각 단계가 무엇을 확인하는지를 먼저 정하는 것이 중요합니다.

[⬆ 목차로 돌아가기](#목차)

## 2. 이름 대응

| 예전 이름         | 요즘 이름                      | 짧은 표기   | 의미                                  |
|-------------------|--------------------------------|-------------|---------------------------------------|
| local             | local                          | `local`     | 개발자 PC                             |
| dev               | dev / development              | `dev`       | 개발 중인 코드를 합쳐 보는 곳         |
| test, qa          | test / qa (남기는 조직도 있음) | `tst`, `qa` | 기능 시험                             |
| qa, uat, pre-live | stage / staging / pre-prod     | `stg`       | 운영과 같은 설정으로 하는 마지막 점검 |
| live, real, 운영  | prod / production              | `prd`       | 실제 사용자가 쓰는 서비스             |

- `live`는 "지금 켜져 있다"는 뜻으로도 읽혀 모호하기 때문에, 운영이라는 뜻이 분명한 `production`을 많이 씁니다.
- 게임 업계에서는 지금도 "라이브 서버", "라이브 서비스", "라이브 운영"이라는 말을 널리 씁니다.
- `qa`가 사라졌다기보다, 사람이 하던 기능 시험이 CI 자동 시험으로 옮겨 가면서 별도 환경이 줄고 남은 수동 점검이 stage로 합쳐진 경우가 많습니다.

[⬆ 목차로 돌아가기](#목차)

## 3. 이름이 바뀐 배경

| 변화               | 내용                                                                                                                 |
|--------------------|----------------------------------------------------------------------------------------------------------------------|
| 배포 자동화(CI/CD) | 사람이 서버마다 파일을 올리던 방식에서, 같은 빌드 결과물(컨테이너 이미지 등)을 단계별로 승격하는 방식으로 바뀜       |
| 코드와 설정의 분리 | 환경은 "설정값만 다른 같은 배포"가 됨. 12-Factor는 config를 배포마다 달라지는 모든 것으로 정의함                     |
| 시험 자동화        | 단위·통합 시험이 CI에서 자동으로 돌아, 사람이 시험만 하는 QA 서버의 필요가 줄어듦                                    |
| 클라우드·IaC 관례  | 클라우드 계정, Terraform workspace, Kubernetes namespace, Helm values 파일 이름에 `dev`·`staging`·`prod`가 널리 쓰임 |

12-Factor App의 Config 절은 config를 "배포(staging, production, developer environments 등)마다 달라질 수 있는 모든 것"으로 정의하고, 코드는 배포마다 바뀌지 않아야 한다고 설명합니다. 환경 이름이 `staging`, `production`으로 정착한 데에는 이런 설계 원칙의 영향이 큽니다.

[⬆ 목차로 돌아가기](#목차)

## 4. 환경별 역할

| 환경    | 목적                                        | 데이터                                      | 배포 시점               | 운영과 닮은 정도              |
|---------|---------------------------------------------|---------------------------------------------|-------------------------|-------------------------------|
| local   | 개인 개발·디버깅                            | 가짜 데이터                                 | 수시                    | 낮음                          |
| dev     | 여러 사람의 코드를 합쳐 확인                | 시험 데이터                                 | main에 합칠 때마다 자동 | 낮음~중간                     |
| qa/test | 기능 시험, 시험 담당자 검증                 | 시험 시나리오 데이터                        | 시험 주기마다           | 중간                          |
| stage   | 출시 전 마지막 점검, 성능·마이그레이션 확인 | 가린(마스킹한) 운영 데이터 또는 유사 데이터 | 출시 후보마다           | 높음(구성·버전을 운영과 맞춤) |
| prod    | 실제 서비스                                 | 실제 데이터                                 | 승인 후 출시            | 기준                          |

### QA와 stage의 차이

| 구분      | QA (test)                          | stage (staging)                                      |
|-----------|------------------------------------|------------------------------------------------------|
| 묻는 질문 | 기능이 요구대로 동작하는가         | 운영에 올려도 되는가                                 |
| 변경 빈도 | 잦음, 일부러 망가뜨리는 시험도 함  | 출시 후보 단위로만 바뀜                              |
| 구성      | 비용을 줄이려고 작게 구성하기도 함 | OS·DB 버전, 네트워크, 설정을 운영과 최대한 같게 맞춤 |
| 주 사용자 | 시험 담당자, 개발자                | 출시 담당자, 운영자, 현업 승인자                     |

### 승격 흐름

```text
+--------+    +--------+    +---------+    +--------+
| local  | -> |  dev   | -> |  stage  | -> |  prod  |
+--------+    +--------+    +---------+    +--------+
self check    auto deploy   candidate      approved
              CI tests      manual check   gradual roll
```

같은 결과물(이미지 태그·해시)을 단계마다 다시 빌드하지 않고 그대로 옮기는 것이 핵심입니다. 단계마다 다시 빌드하면 stage에서 확인한 것과 prod에 올라간 것이 달라질 수 있습니다.

[⬆ 목차로 돌아가기](#목차)

## 5. 함께 쓰이는 환경 이름

| 이름                       | 쓰임                                                                     |
|----------------------------|--------------------------------------------------------------------------|
| UAT (User Acceptance Test) | 발주처나 현업이 직접 받아들일지 판단하는 환경. SI·금융에서 많이 씀       |
| pre-prod                   | stage와 같은 뜻으로 쓰거나, stage 다음의 운영 직전 단계로 따로 둠        |
| sandbox                    | 외부 개발자용 시험 환경(결제 API의 시험 모드 등), 자유롭게 실험하는 공간 |
| preview / ephemeral        | PR마다 잠깐 만들었다 지우는 임시 환경                                    |
| perf / load                | 부하 시험 전용                                                           |
| DR                         | 재해 복구용 대기 환경                                                    |
| canary                     | 운영 안에서 일부 사용자에게만 새 버전을 먼저 내보내는 단계               |
| PTR / 테스트 서버          | 게임에서 사용자에게 공개하는 시험 서버                                   |

Microsoft Learn의 Azure Deployment Environments 소개도 환경 유형의 예로 sandbox, testing, staging, production을 들고, CI/CD 설명에서는 development, testing, staging, preproduction, production을 나열합니다. 이름은 조직마다 달라도 단계의 구성은 비슷합니다. 이 서비스는 2027-02-22 종료 예정이라고 같은 페이지에 안내되어 있습니다(확인일 2026-12-08).

[⬆ 목차로 돌아가기](#목차)

## 6. 이름 규칙

| 규칙                         | 예시                                 | 이유                                       |
|------------------------------|--------------------------------------|--------------------------------------------|
| 세 글자로 길이 맞춤          | `dev` / `stg` / `prd`                | 자원 이름에 넣었을 때 정렬·검색이 쉬움     |
| 자원 이름에 같은 자리로 넣음 | `shop-prd-db01`, `shop-stg-vpc`      | 이름만 보고 환경을 알 수 있음              |
| 태그·라벨에도 같은 값        | `env=prd`, `environment: production` | 비용 집계·권한 정책·모니터링 필터에 씀     |
| 한 체계로 통일               | `staging`·`stage`·`stg` 중 하나만 씀 | 섞이면 자동화 스크립트와 검색이 깨짐       |
| 약어와 전체 이름 대응표 유지 | `prd` = `production`                 | 도구마다 요구하는 표기가 다를 때 변환 기준 |

[⬆ 목차로 돌아가기](#목차)

## 7. 요즘 흐름

| 흐름                    | 내용                                                                                                      |
|-------------------------|-----------------------------------------------------------------------------------------------------------|
| 환경 간 일치(parity)    | 12-Factor는 시간·사람·도구의 차이를 줄여 development, staging, production을 최대한 비슷하게 두라고 권함   |
| 같은 종류의 의존 서비스 | DB·큐·캐시 같은 backing service는 모든 배포에서 같은 종류와 버전을 쓰라고 권함(12-Factor Dev/prod parity) |
| 환경별 계정 분리        | 클라우드 계정·프로젝트를 운영과 비운영으로 나누어 보안 통제와 사고 영향 범위를 분리함                     |
| PR별 임시 환경          | 오래 유지하는 공용 stage 대신 PR마다 환경을 만들고 합친 뒤 지움                                           |
| 운영 내 점진 배포       | feature flag, canary, blue-green으로 운영에서 조금씩 내보내고 바로 되돌림. 무거운 stage 의존이 줄어듦     |

AWS 백서 "Organizing Your AWS Environment"의 다중 계정 장점 절은 같은 워크로드라도 비운영과 운영 환경에 서로 다른 보안·운영 통제를 적용하는 것이 흔하다고 설명하고, 계정 단위 격리로 사고 영향 범위를 제한하고 민감한 데이터의 경계를 나눌 수 있다고 정리합니다.

운영 내 점진 배포의 세부는 [Progressive Delivery](./progressive_delivery.md)와 [Feature Flag 관리](./feature_flag_management.md)를 참고합니다.

[⬆ 목차로 돌아가기](#목차)

## 8. 운영 주의점

| 항목           | 주의점                                                                                     |
|----------------|--------------------------------------------------------------------------------------------|
| 운영 데이터    | 하위 환경에 그대로 복사하지 않음. 개인정보·결제 정보는 가리거나 합성 데이터로 대신함       |
| 자격 증명      | 환경마다 따로 발급함. stage 자격 증명으로 prod에 접근할 수 없어야 함                       |
| 외부 연동      | stage가 실제 결제·문자·메일 발송 서비스에 연결되지 않게 시험 모드나 가짜 엔드포인트를 씀   |
| 현재 환경 표시 | 관리 화면 배너 색, 쉘 프롬프트 색으로 지금 어느 환경인지 바로 보이게 함(예: prod는 빨간색) |
| 비용           | 하위 환경은 크기를 줄이거나 업무 시간 외에 끔. 임시 환경은 수명을 정해 자동 삭제           |
| 설정 차이 기록 | 환경마다 다른 설정값은 한곳(values 파일, 변수 저장소)에 모아 차이를 비교할 수 있게 함      |

[⬆ 목차로 돌아가기](#목차)

## 9. 체크리스트

- [ ] 단계별로 무엇을 확인하는지(기능, 성능, 승인)를 문서로 정했다
- [ ] 환경 이름과 약어를 한 체계로 정하고 대응표를 남겼다
- [ ] 같은 빌드 결과물을 다시 빌드하지 않고 승격한다
- [ ] 환경별로 자격 증명과 접근 권한이 분리되어 있다
- [ ] 하위 환경에 가리지 않은 운영 데이터가 없다
- [ ] stage의 OS·DB·미들웨어 버전이 prod와 같다
- [ ] 자원 이름과 태그에 환경 값이 같은 규칙으로 들어간다
- [ ] 화면과 터미널에서 현재 환경을 바로 알아볼 수 있다

[⬆ 목차로 돌아가기](#목차)

## 10. 트러블슈팅

| 증상                                    | 흔한 원인                                        | 대응                                                       |
|-----------------------------------------|--------------------------------------------------|------------------------------------------------------------|
| stage에서는 되는데 prod에서 실패        | 버전·설정·데이터 규모 차이, 단계마다 다시 빌드함 | 결과물 해시 비교, 설정 차이 비교, stage 구성을 prod와 맞춤 |
| 시험 중 실제 사용자에게 메일·문자 발송  | 하위 환경이 실제 외부 서비스 키를 씀             | 환경별 키 분리, 시험 모드·가짜 엔드포인트 사용             |
| 자동화 스크립트가 일부 자원을 못 찾음   | `stage`·`staging`·`stg`가 섞여 있음              | 이름 규칙 통일, 태그 값 정리                               |
| 공용 stage를 여러 팀이 동시에 써서 충돌 | 환경 하나에 여러 출시 후보가 올라감              | 배포 예약·잠금, PR별 임시 환경 도입                        |
| prod에서 실수로 명령 실행               | 터미널·콘솔에서 환경 구분이 안 됨, 권한이 넓음   | 환경 표시 색, prod 접근 시 별도 권한 상승 절차             |

[⬆ 목차로 돌아가기](#목차)

## 참고 자료

- The Twelve-Factor App: [III. Config](https://12factor.net/config) — ★★★☆☆ (확인일 2026-12-08)
- The Twelve-Factor App: [X. Dev/prod parity](https://12factor.net/dev-prod-parity) — ★★★☆☆ (확인일 2026-12-08)
- AWS Whitepaper: [Benefits of using multiple AWS accounts](https://docs.aws.amazon.com/whitepapers/latest/organizing-your-aws-environment/benefits-of-using-multiple-aws-accounts.html) — ★★★★☆ (확인일 2026-12-08)
- Microsoft Learn: [What is Azure Deployment Environments?](https://learn.microsoft.com/en-us/azure/deployment-environments/overview-what-is-azure-deployment-environments) — ★★★☆☆ (확인일 2026-12-08, 2027-02-22 서비스 종료 예정)

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-12-08

**마지막 업데이트**: 2026-12-21

© 2026 siasia86. Licensed under CC BY 4.0.
