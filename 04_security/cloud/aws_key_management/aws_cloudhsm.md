# AWS CloudHSM 개념과 운영 가이드

AWS CloudHSM은 고객 VPC 안에 단일 테넌트 하드웨어 보안 모듈(HSM)을 두고, 키와 HSM 사용자를 고객이 직접 관리하는 서비스입니다. 이 문서는 클러스터 모드와 HSM 유형, 가용 영역(AZ)에 걸친 클러스터 구조, HSM 사용자, Client SDK 통합, 사용 사례, 백업, CLI 예시, 비용, AWS KMS와의 차이를 정리합니다. KMS 자체의 개념은 [AWS KMS 개념](aws_kms_concepts.md), CloudHSM을 KMS 키 저장소로 쓰는 방법은 [AWS KMS 사용자 지정 키 저장소](aws_kms_custom_key_stores.md)에 있습니다.

## 목차

| 섹션                                                                                                                                                  |
|-------------------------------------------------------------------------------------------------------------------------------------------------------|
| [1. 개요](#1-개요) / [2. 클러스터 모드와 HSM 유형](#2-클러스터-모드와-hsm-유형) / [3. 클러스터 구조와 고가용성](#3-클러스터-구조와-고가용성)          |
| [4. HSM 사용자와 키 접근](#4-hsm-사용자와-키-접근) / [5. Client SDK와 통합](#5-client-sdk와-통합) / [6. 사용 사례](#6-사용-사례) / [7. 백업](#7-백업) |
| [8. CLI로 클러스터 만들고 지우기](#8-cli로-클러스터-만들고-지우기) / [9. 초기화와 활성화 개요](#9-초기화와-활성화-개요) / [10. 비용](#10-비용)        |
| [11. AWS KMS와 비교](#11-aws-kms와-비교) / [12. 확인 체크리스트](#12-확인-체크리스트) / [13. 확인 범위](#13-확인-범위)                                |

---

## 1. 개요

HSM은 암호 연산을 처리하고 키를 안전하게 보관하는 전용 장치입니다. CloudHSM은 이 HSM을 클러스터 단위로 제공하며, AWS는 하드웨어·백업·장애 교체를 맡고 고객은 HSM 사용자와 키를 맡습니다.

### 구성 요소

| 구성 요소           | 위치                  | 역할                                                    |
|---------------------|-----------------------|---------------------------------------------------------|
| 클러스터            | 고객 VPC              | 같은 리전의 HSM 묶음. 서비스가 HSM 간 동기화를 맡습니다 |
| HSM                 | 클러스터 서브넷(AZ별) | 키 보관과 암호 연산. 서브넷에 ENI로 연결됩니다          |
| 클라이언트 인스턴스 | 고객 VPC              | Client SDK와 CloudHSM CLI를 실행하는 EC2                |
| HSM 사용자          | HSM 안                | admin·CU·AU. IAM 사용자와 별개입니다                    |
| 백업                | 서비스 관리 S3        | 사용자·키·정책의 암호화 사본                            |

### 구성도

```
+--------------------------------------------------------------+
| VPC (region R)                                               |
|                                                              |
| +------------------------+    +------------------------+     |
| | AZ-a private subnet    |    | AZ-b private subnet    |     |
| | HSM 1 (ENI)            |    | HSM 2 (ENI)            |     |
| +-----------+------------+    +-----------+------------+     |
|             |  <--> sync by service       |                  |
|             +--------------+--------------+                  |
|                            |                                 |
| +--------------------------+---------------------------+     |
| | client instance (EC2): Client SDK 5, CloudHSM CLI    |     |
| +------------------------------------------------------+     |
+--------------------------------------------------------------+
        |
        v  encrypted backups
   service-controlled S3 (same region)
```

**원문 인용과 풀이**

> "AWS has no access to any keys or data inside your CloudHSM Cluster"
> — [AWS CloudHSM FAQs](https://aws.amazon.com/cloudhsm/faqs/)

AWS는 클러스터 안의 키와 데이터에 접근하지 못합니다. 같은 FAQ는 자격증명을 잃으면 AWS도 키를 복구할 수 없다고 안내하므로, HSM 사용자 비밀번호 보관이 고객의 책임이 됩니다.

> "you have more responsibility than if you used a managed AWS service"
> — [What is AWS CloudHSM?](https://docs.aws.amazon.com/cloudhsm/latest/userguide/introduction.html) (일부 발췌)

데이터 영역이 종단 간 암호화되어 AWS에 보이지 않는 대신, 사용자 관리와 키 관리를 고객이 직접 맡습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 2. 클러스터 모드와 HSM 유형

클러스터는 FIPS 모드와 non-FIPS 모드 중 하나로 만듭니다. FIPS 모드에서는 FIPS 검증 키와 알고리즘만 쓸 수 있고, non-FIPS 모드는 CloudHSM이 지원하는 모든 키와 알고리즘을 씁니다.

> "either FIPS 140-2 level-3 or FIPS 140-3 level-3 validated"
> — [What is AWS CloudHSM?](https://docs.aws.amazon.com/cloudhsm/latest/userguide/introduction.html) (일부 발췌)

FIPS 140 Level 3 검증은 FIPS 모드 클러스터에 해당합니다. HSM 유형에 따라 FIPS 140-2 또는 FIPS 140-3입니다.

| 항목             | `hsm1.medium`           | `hsm2m.medium`                 |
|------------------|-------------------------|--------------------------------|
| 클러스터 모드    | FIPS만                  | FIPS, non-FIPS                 |
| 인증             | FIPS 140-2 등           | FIPS 140-3 등                  |
| 키 용량          | 클러스터당 3,300        | 전체 16,666(비대칭 최대 3,333) |
| Client SDK       | 3.1.0 이상              | 5.9.0 이상                     |
| 새 클러스터 생성 | 불가                    | 가능                           |
| 백업 호환        | hsm1·hsm2m(FIPS)로 복원 | hsm2m로만 복원                 |

한 클러스터에는 한 유형의 HSM만 둘 수 있습니다. 두 유형 모두 PCI DSS, PCI PIN, SOC2, PCI-3DS 준수가 함께 표기되어 있습니다.

### hsm1.medium 지원 종료

공식 지원 중단 안내는 `hsm1.medium`의 지원 종료일을 2026년 3월 31일로 둡니다. 2025년 4월부터 새 `hsm1.medium` 클러스터를 만들 수 없고, 2026년 1월부터 기존 클러스터를 `hsm2m.medium`으로 자동 이전하기 시작한다고 안내합니다. 이전에는 Client SDK 5 최신 버전으로 올려야 합니다. 이 문서 작성일(2026-12-15) 기준 자동 이전의 완료 여부는 미확인입니다.

[⬆ 목차로 돌아가기](#목차)

---

## 3. 클러스터 구조와 고가용성

클러스터 안 한 HSM에서 한 작업은 서비스가 나머지 HSM에 자동으로 맞춰 줍니다. 클러스터는 HSM 1~28대로 만들 수 있고, 기본 한도는 리전별 계정당 HSM 6대입니다. `create-cluster`의 서브넷은 같은 VPC 안에서 AZ당 하나만 지정합니다.

> "at least two HSMs in two different Availability Zones for any production workload"
> — [AWS CloudHSM FAQs](https://aws.amazon.com/cloudhsm/faqs/) (일부 발췌)

운영 환경에는 서로 다른 AZ에 HSM을 최소 2대 둡니다. HSM이 1대뿐이면 마지막 백업 이후 만든 키를 장애 때 잃을 수 있다고 FAQ가 안내합니다.

| 권장                                      | 근거                          |
|-------------------------------------------|-------------------------------|
| 운영 환경은 서로 다른 AZ에 HSM 2대 이상   | FAQ                           |
| 피크 필요 대수 + 1대                      | 모범 사례(유지보수 교체 대비) |
| HSM을 가능한 많은 AZ에 분산               | 모범 사례(3대면 3개 AZ)       |
| 새로 만든 키의 내구성이 중요하면 3대 이상 | 모범 사례                     |
| HSM과 클라이언트를 프라이빗 서브넷에 배치 | 모범 사례                     |
| 클라이언트와 mTLS 설정(`hsm2m.medium`)    | 모범 사례(권장)               |

AWS는 예정된 유지보수나 문제 감지 때 HSM을 교체할 수 있습니다. 교체되는 HSM에서 진행 중이던 작업은 실패할 수 있으므로 애플리케이션에 재시도를 둡니다.

[⬆ 목차로 돌아가기](#목차)

---

## 4. HSM 사용자와 키 접근

HSM 사용자는 IAM 사용자와 다릅니다. IAM은 클러스터와 HSM 같은 AWS 리소스를 만들고 지우는 권한을, HSM 사용자는 HSM 안의 사용자·키 작업 권한을 정합니다. 아래는 CloudHSM CLI 기준 이름이며, 옛 도구(CMU)에서는 admin을 CO(crypto officer)라고 부릅니다.

| 사용자 유형        | 하는 일                                          |
|--------------------|--------------------------------------------------|
| unactivated admin  | 활성화 전 첫 HSM에만 있는 임시 사용자            |
| admin(CO)          | 사용자 생성·삭제, 비밀번호 변경 등 사용자 관리   |
| crypto user(CU)    | 키 생성·삭제·공유·가져오기·내보내기, 암호화·서명 |
| appliance user(AU) | HSM 간 복제·동기화. AWS가 사용하며 권한이 제한됨 |

> "AWS cannot view or modify your users or keys"
> — [HSM user types for CloudHSM CLI](https://docs.aws.amazon.com/cloudhsm/latest/userguide/understanding-users.html) (일부 발췌)

AU가 있어도 AWS는 사용자와 키를 보거나 바꿀 수 없고, 그 키로 암호 연산도 하지 못합니다. 키를 쓰는 애플리케이션은 CU 자격증명으로 로그인합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 5. Client SDK와 통합

애플리케이션은 Client SDK로 HSM에 암호 연산을 넘깁니다. 현재 주 버전은 Client SDK 5이고, 이전 계열은 Client SDK 3입니다.

| 구성 요소              | 쓰는 곳                                         |
|------------------------|-------------------------------------------------|
| PKCS #11 라이브러리    | PKCS #11 v2.40 표준 API를 쓰는 애플리케이션     |
| OpenSSL Dynamic Engine | OpenSSL API(engine)를 쓰는 웹 서버 등           |
| OpenSSL Provider       | OpenSSL Provider API를 쓰는 애플리케이션        |
| JCE provider           | Java(JCA/JCE) 애플리케이션                      |
| KSP·CNG provider       | Windows 애플리케이션(Windows 클라이언트에 포함) |
| CloudHSM CLI           | 클러스터 활성화, 사용자·키 관리 명령줄 도구     |

PKCS #11, JCE, CNG, KSP를 쓰는 기존 PKI는 애플리케이션 변경을 줄여 옮길 수 있다고 공식 문서가 안내합니다. 지원 OS와 버전은 Client SDK 5 지원 플랫폼 문서에서 확인합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 6. 사용 사례

| 사용 사례                  | 공식 문서의 통합 안내                                |
|----------------------------|------------------------------------------------------|
| SSL/TLS 오프로드           | 웹 서버의 TLS 개인 키 연산을 HSM으로 넘김            |
| 데이터베이스 TDE           | Oracle TDE 마스터 키를 HSM에 보관                    |
| 발급 CA 개인 키            | Windows Server CA 통합 안내 있음                     |
| 코드 서명                  | Microsoft SignTool, Java Keytool·Jarsigner 안내 있음 |
| KMS 사용자 지정 키 저장소  | KMS 키 자료를 CloudHSM 클러스터에 생성               |
| 서명·검증, HMAC·CMAC, 난수 | 일반 용도 HSM 기능                                   |

> "AWS CloudHSM key stores support only AES symmetric encryption keys"
> — [AWS CloudHSM key stores](https://docs.aws.amazon.com/kms/latest/developerguide/keystore-cloudhsm.html) (일부 발췌)

KMS 키 저장소로 쓸 때는 대칭 AES 키만 만들 수 있고, 클러스터에 서로 다른 AZ의 활성 HSM이 2대 이상 있어야 합니다. 비대칭·HMAC 키, 가져온 키 자료, 자동 교체, 다중 리전 키는 지원하지 않습니다. 자세한 구성은 [AWS KMS 사용자 지정 키 저장소](aws_kms_custom_key_stores.md)를 봅니다.

[⬆ 목차로 돌아가기](#목차)

---

## 7. 백업

서비스는 클러스터를 최소 24시간마다 백업합니다. 백업에는 사용자(CO·CU·AU), 키 자료와 인증서, HSM 설정과 정책이 암호화되어 들어갑니다. 백업을 직접 지시할 수는 없지만 클러스터 활성화, HSM 추가, HSM 제거 때 백업이 만들어집니다.

> "backups cannot be decrypted by AWS"
> — [AWS CloudHSM cluster backups](https://docs.aws.amazon.com/cloudhsm/latest/userguide/backups.html) (일부 발췌)

HSM이 데이터를 암호화한 뒤 내보내므로 평문으로 나가지 않습니다. 백업은 클러스터와 같은 리전의 서비스 관리 S3 버킷에 저장됩니다.

| 항목           | 내용                                                   |
|----------------|--------------------------------------------------------|
| 보관 기간      | 클러스터 생성 때 정함(`DAYS`, 7~379)                   |
| 다른 리전      | 백업을 다른 리전으로 복사 가능                         |
| 복원           | `create-cluster --source-backup-id`로 새 클러스터 생성 |
| 백업 보관 요금 | 없음(FAQ)                                              |

새 HSM을 추가하면 서비스가 최신 백업을 그 HSM에 복원합니다. 그래서 HSM을 모두 지웠다가 필요할 때 다시 만드는 운영이 가능합니다([10. 비용](#10-비용)).

[⬆ 목차로 돌아가기](#목차)

---

## 8. CLI로 클러스터 만들고 지우기

명령 형식은 AWS CLI 참조(`cloudhsmv2`)와 대조했습니다. 실제 계정에서 실행하지는 않았습니다.

### 자리표시자

| 자리표시자            | 뜻                                 | 예                     |
|-----------------------|------------------------------------|------------------------|
| `<리전>`              | 클러스터를 둘 리전                 | `us-east-1`            |
| `subnet-xxxxxxxx`     | AZ마다 하나씩 고른 프라이빗 서브넷 | 콘솔이나 CLI 조회 결과 |
| `cluster-xxxxxxxxxxx` | 클러스터 ID                        | `create-cluster` 결과  |
| `hsm-xxxxxxxxxxx`     | HSM ID                             | `create-hsm` 결과      |
| `<AZ>`                | HSM을 둘 가용 영역                 | `us-east-1a`           |

### 클러스터 생성

```bash
aws cloudhsmv2 create-cluster \
  --hsm-type hsm2m.medium \
  --mode FIPS \
  --subnet-ids subnet-xxxxxxxx subnet-yyyyyyyy \
  --backup-retention-policy Type=DAYS,Value=90 \
  --region <리전>
```

`--hsm-type`과 `--subnet-ids`는 필수입니다. `--mode`는 `FIPS` 또는 `NON_FIPS`이며, 생략했을 때의 기본값은 미확인입니다. 백업에서 복원하려면 `--source-backup-id`를 더합니다.

### 상태 조회

```bash
aws cloudhsmv2 describe-clusters \
  --filters clusterIds=cluster-xxxxxxxxxxx \
  --query 'Clusters[].{Id:ClusterId,State:State,Hsms:Hsms[].HsmId}' \
  --region <리전>
```

`--filters`의 키는 `clusterIds`, `vpcIds`, `states`입니다. 클러스터 상태는 `UNINITIALIZED` → `INITIALIZED` → `ACTIVE` 순서로 바뀝니다.

### HSM 추가

```bash
aws cloudhsmv2 create-hsm \
  --cluster-id cluster-xxxxxxxxxxx \
  --availability-zone <AZ> \
  --region <리전>
```

🟡 초기화 전(`UNINITIALIZED`) 클러스터에는 HSM을 1대만 만듭니다. 첫 HSM을 만든 뒤 [9절](#9-초기화와-활성화-개요)대로 초기화·활성화하고, 그다음 같은 명령을 AZ마다 한 번씩 실행해 HSM을 서로 다른 AZ에 둡니다. `--ip-address`를 생략하면 그 AZ 서브넷에서 주소가 정해집니다.

### HSM과 클러스터 삭제

```bash
aws cloudhsmv2 delete-hsm \
  --cluster-id cluster-xxxxxxxxxxx \
  --hsm-id hsm-xxxxxxxxxxx \
  --region <리전>

aws cloudhsmv2 delete-cluster \
  --cluster-id cluster-xxxxxxxxxxx \
  --region <리전>
```

`delete-hsm`은 `--hsm-id`, `--eni-id`, `--eni-ip` 중 하나로 HSM을 지정합니다. 클러스터를 지우려면 먼저 HSM을 모두 지워야 합니다. 🟠 클러스터 삭제 전에는 남길 백업과 보관 기간을 확인합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 9. 초기화와 활성화 개요

새 클러스터는 고객이 서명한 인증서로 초기화한 뒤 CloudHSM CLI로 활성화해야 씁니다. 클러스터 CSR은 첫 HSM([8절](#8-cli로-클러스터-만들고-지우기))이 만드므로 HSM을 먼저 만듭니다. 클라이언트 EC2에는 클러스터 보안 그룹(`cloudhsm-cluster-<클러스터 ID>-sg`, TCP 2223~2225 허용)을 연결해야 HSM에 접속합니다. 이 절은 흐름만 정리하며, 명령의 세부 옵션은 공식 시작 안내를 따릅니다.

| 순서 | 단계                   | 도구                                    | 확인         |
|------|------------------------|-----------------------------------------|--------------|
| 1    | 클러스터 CSR 받기      | `describe-clusters`(`ClusterCsr`)       | ✅ 공식 문서 |
| 2    | 루트 CA 개인 키 만들기 | 신뢰할 수 있는 HSM 또는 OpenSSL(시험용) | ✅ 공식 문서 |
| 3    | CSR 서명               | 자체 서명 루트 CA 또는 중간 CA 체인     | ✅ 공식 문서 |
| 4    | 클러스터 초기화        | `initialize-cluster`                    | ✅ 공식 문서 |
| 5    | CloudHSM CLI 설치·설정 | 클라이언트 EC2                          | ✅ 공식 문서 |
| 6    | 클러스터 활성화        | CloudHSM CLI `cluster activate`         | ✅ 공식 문서 |
| 7    | mTLS 설정              | 클라이언트·HSM(권장)                    | ✅ 공식 문서 |
| -    | 위 절차의 실제 실행    | -                                       | 🟡 미실행    |

```bash
aws cloudhsmv2 initialize-cluster \
  --cluster-id cluster-xxxxxxxxxxx \
  --signed-cert file://cluster-xxxxxxxxxxx_CustomerHsmCertificate.crt \
  --trust-anchor file://customerRootCA.crt
```

운영 클러스터의 루트 CA 키는 신뢰할 수 있는 난수원으로, 오프라인 HSM 같은 안전한 곳에서 만들도록 공식 문서가 권장합니다. 중간 CA 체인으로 서명했다면 `--trust-anchor`에 `customerRootCA.crt` 대신 체인 파일(`chainCA.crt`)을 넘깁니다.

활성화 전에는 발급 인증서(`customerRootCA.crt` 또는 `chainCA.crt`)를 클러스터에 접속하는 모든 EC2 클라이언트의 기본 위치(Linux `/opt/cloudhsm/etc/`)에 복사하고, `/opt/cloudhsm/etc/cloudhsm-cli.cfg`의 인증서 파일 이름이 복사한 파일과 같은지 확인합니다. `cluster activate`를 실행하면 `unactivated-admin` 역할의 admin이 새 비밀번호를 정하고 `admin` 역할이 됩니다.

```bash
sudo /opt/cloudhsm/bin/configure-cli -a <HSM ENI IP>   # 부트스트랩: HSM 1대의 IP(describe-clusters의 Hsms[].EniIp)
/opt/cloudhsm/bin/cloudhsm-cli interactive
aws-cloudhsm > user list          # admin의 role이 unactivated-admin인지 확인
aws-cloudhsm > cluster activate   # 초기 admin 비밀번호 입력·확인
aws-cloudhsm > user list          # role이 admin으로 바뀌었는지 확인
aws-cloudhsm > quit
```

정한 비밀번호는 비밀번호 기록지에 적어 안전한 곳과 오프사이트에 보관하도록 공식 문서가 권장합니다([클러스터 활성화](https://docs.aws.amazon.com/cloudhsm/latest/userguide/activate-cluster.html), 확인일 2026-12-21).

[⬆ 목차로 돌아가기](#목차)

---

## 10. 비용

| 항목                     | 요금                                               |
|--------------------------|----------------------------------------------------|
| 선불 비용                | 없음                                               |
| HSM                      | HSM마다 시간당 요금(부분 시간 포함), 리전별로 다름 |
| HSM이 없는 클러스터      | 과금 안 함                                         |
| 자동 백업 보관           | 과금 안 함                                         |
| KMS 키 저장소로 쓸 때    | CloudHSM 요금 + KMS 키·요청 요금                   |
| HSM 네트워크 데이터 전송 | 별도 과금                                          |

요금표·FAQ 확인일: 2026-12-21.

**원문 인용과 풀이**

> "you pay an hourly fee for each HSM you launch"
> — [AWS CloudHSM pricing](https://aws.amazon.com/cloudhsm/pricing/) (일부 발췌)

HSM을 만든 때부터 지울 때까지 HSM 대수만큼 시간당 요금이 붙습니다. 요금표 페이지 본문에는 리전별 금액이 없고 요금 계산기로 안내합니다.

> "the hourly fee, which varies by region"
> — [AWS CloudHSM FAQs](https://aws.amazon.com/cloudhsm/faqs/) (일부 발췌)

같은 문장은 요금이 HSM 사용량과 무관하다고 이어집니다. 쓰지 않아도 HSM이 있으면 요금이 나갑니다.

> "nor are you billed for our automatic storage of encrypted backups"
> — [AWS CloudHSM FAQs](https://aws.amazon.com/cloudhsm/faqs/) (일부 발췌)

HSM이 0대인 클러스터와 자동 백업 보관에는 요금이 없습니다. 같은 FAQ 답은 HSM과 주고받는 네트워크 데이터 전송 요금은 따로 붙는다고 덧붙입니다. 월말에만 코드 서명을 하는 식의 작업은 필요할 때 HSM을 만들고 끝나면 지워 비용을 줄일 수 있다고 모범 사례 문서가 안내합니다. 새 HSM에는 최신 백업이 복원됩니다.

> "If using AWS CloudHSM, standard AWS CloudHSM charges apply."
> — [AWS KMS pricing](https://aws.amazon.com/kms/pricing/)

KMS 사용자 지정 키 저장소로 쓰면 KMS 키 요금(키당 월 $1, 시간 단위 계산)에 CloudHSM 요금이 더해집니다. KMS 요금표의 계산 예시는 `us-east-1`의 HSM 2대를 HSM당 시간당 $1.60로 계산하지만, HSM 유형은 적혀 있지 않으므로 실제 금액은 요금 계산기로 확인합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 11. AWS KMS와 비교

| 관점            | AWS KMS                  | AWS CloudHSM                    |
|-----------------|--------------------------|---------------------------------|
| 운영 주체       | AWS 관리형 서비스        | HSM은 AWS, 사용자·키는 고객     |
| HSM             | AWS가 관리하는 HSM       | 고객 전용 단일 테넌트 HSM       |
| 기본 비용       | 키당 월 요금 + 요청 요금 | HSM 대수 × 시간당 요금          |
| 키 접근 제어    | IAM·키 정책              | HSM 사용자(CU) 자격증명         |
| AWS 서비스 통합 | 많은 서비스가 직접 지원  | 직접 통합은 키 저장소 경유      |
| 표준 API        | KMS API                  | PKCS #11, JCE, OpenSSL, KSP·CNG |
| 자격증명 분실   | 해당 없음(IAM으로 접근)  | AWS도 키 복구 불가              |
| 고가용성        | 서비스가 제공            | 고객이 AZ별 HSM 대수 설계       |

> "consider using AWS Key Management Service"
> — [What is AWS CloudHSM?](https://docs.aws.amazon.com/cloudhsm/latest/userguide/introduction.html) (일부 발췌)

공식 문서는 HSM을 직접 운영할 필요가 없으면 KMS를 검토하라고 안내합니다. 단일 테넌트 HSM이 규정상 필요하거나, PKCS #11·JCE 같은 표준 API로 직접 암호 연산을 해야 할 때 CloudHSM을 고릅니다. AWS 서비스 통합과 단일 테넌트 HSM이 모두 필요하면 CloudHSM 키 저장소가 중간 선택지입니다. KMS의 키 유형과 권한 구조는 [AWS KMS 개념](aws_kms_concepts.md)을 봅니다.

[⬆ 목차로 돌아가기](#목차)

---

## 12. 확인 체크리스트

| # | 항목                             | 확인 방법                                      |
|---|----------------------------------|------------------------------------------------|
| 1 | 클러스터 상태가 `ACTIVE`         | `describe-clusters`                            |
| 2 | HSM이 서로 다른 AZ에 2대 이상    | `describe-clusters`(`Hsms[].AvailabilityZone`) |
| 3 | HSM 유형이 `hsm2m.medium`        | `describe-clusters`(`HsmType`)                 |
| 4 | 클러스터 모드가 요구사항과 맞음  | `describe-clusters`(`Mode`)                    |
| 5 | 백업 보관 기간                   | `describe-clusters`(`BackupRetentionPolicy`)   |
| 6 | admin·CU 비밀번호 안전 보관      | 비밀번호 기록지, 오프사이트 사본               |
| 7 | 루트 CA 키 안전 보관             | 오프라인 HSM 등                                |
| 8 | Client SDK 5 버전                | 클라이언트 버전 확인 명령                      |
| 9 | HSM·클라이언트가 프라이빗 서브넷 | 서브넷 라우트 테이블                           |

[⬆ 목차로 돌아가기](#목차)

---

## 13. 확인 범위

아래 AWS 공식 문서에서 이 문서의 내용과 인용문을 대조했습니다(마지막 대조 2026-12-15, 9·10절은 2026-12-21). CLI 명령과 초기화 절차는 실제 계정에서 실행해 보지 않았습니다.

| 내용                                                  | 확인 결과                       |
|-------------------------------------------------------|---------------------------------|
| 단일 테넌트, FIPS 모드의 FIPS 140-2·140-3 Level 3     | 공식 문서 원문 확인             |
| FIPS·non-FIPS 모드, `hsm1.medium`·`hsm2m.medium` 차이 | 공식 문서 원문 확인             |
| `hsm1.medium` 지원 종료 일정                          | 공식 문서 원문 확인             |
| 자동 이전의 현재 완료 여부                            | 미확인                          |
| 클러스터 1~28대, 기본 한도 6대                        | 공식 문서 원문 확인             |
| 운영 환경 서로 다른 AZ에 2대 이상                     | FAQ 원문 확인                   |
| +1 여유, AZ 분산, 새 키 내구성 3대                    | 모범 사례 원문 확인             |
| AWS가 키·사용자에 접근 불가                           | 공식 문서·FAQ 원문 확인         |
| HSM 사용자 유형(CloudHSM CLI 기준)                    | 공식 문서 원문 확인             |
| Client SDK 5 구성 요소                                | 공식 문서 원문 확인             |
| 사용 사례와 서드파티 통합 목록                        | 공식 문서 원문 확인             |
| 백업 주기·암호화·저장 위치                            | 공식 문서 원문 확인             |
| 백업 보관 7~379일                                     | CLI 참조 원문 확인              |
| `cloudhsmv2` 명령 형식                                | CLI 참조 원문 확인              |
| `create-cluster --mode` 생략 시 기본값                | 미확인                          |
| 초기화·활성화 단계                                    | 공식 문서 원문 확인(실행 안 함) |
| HSM 시간당·리전별 요금, 백업 무료                     | 요금표·FAQ 원문 확인            |
| 리전별 HSM 시간당 금액                                | 미확인(요금 계산기에서 확인)    |
| KMS 요금 예시 $1.60의 HSM 유형(리전은 us-east-1)      | 미확인                          |
| KMS 키 저장소 요건(AES만, 활성 HSM 2대)               | KMS 공식 문서 원문 확인         |

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- What is AWS CloudHSM: [docs.aws.amazon.com](https://docs.aws.amazon.com/cloudhsm/latest/userguide/introduction.html) — ★★★☆☆
- CloudHSM HSM 유형: [docs.aws.amazon.com](https://docs.aws.amazon.com/cloudhsm/latest/userguide/hsm-types.html) — ★★★☆☆
- CloudHSM 클러스터: [docs.aws.amazon.com](https://docs.aws.amazon.com/cloudhsm/latest/userguide/clusters.html) — ★★★☆☆
- CloudHSM 클러스터 모범 사례: [docs.aws.amazon.com](https://docs.aws.amazon.com/cloudhsm/latest/userguide/bp-cluster-management.html) — ★★★☆☆
- CloudHSM 지원 중단 안내: [docs.aws.amazon.com](https://docs.aws.amazon.com/cloudhsm/latest/userguide/compliance-dep-notif.html) — ★★★☆☆
- CloudHSM HSM 사용자 유형: [docs.aws.amazon.com](https://docs.aws.amazon.com/cloudhsm/latest/userguide/understanding-users.html) — ★★★☆☆
- CloudHSM Client SDK: [docs.aws.amazon.com](https://docs.aws.amazon.com/cloudhsm/latest/userguide/use-hsm.html) — ★★★☆☆
- CloudHSM 사용 사례: [docs.aws.amazon.com](https://docs.aws.amazon.com/cloudhsm/latest/userguide/use-cases.html) — ★★★☆☆
- CloudHSM 서드파티 통합: [docs.aws.amazon.com](https://docs.aws.amazon.com/cloudhsm/latest/userguide/third-party-applications.html) — ★★★☆☆
- CloudHSM 백업: [docs.aws.amazon.com](https://docs.aws.amazon.com/cloudhsm/latest/userguide/backups.html) — ★★★☆☆
- CloudHSM 백업 관리: [docs.aws.amazon.com](https://docs.aws.amazon.com/cloudhsm/latest/userguide/manage-backups.html) — ★★★☆☆
- CloudHSM 시작하기: [docs.aws.amazon.com](https://docs.aws.amazon.com/cloudhsm/latest/userguide/getting-started.html) — ★★★☆☆
- CloudHSM 클러스터 초기화: [docs.aws.amazon.com](https://docs.aws.amazon.com/cloudhsm/latest/userguide/initialize-cluster.html) — ★★★☆☆
- CloudHSM 클러스터 활성화: [docs.aws.amazon.com](https://docs.aws.amazon.com/cloudhsm/latest/userguide/activate-cluster.html) — ★★★☆☆
- AWS CLI cloudhsmv2: [docs.aws.amazon.com](https://docs.aws.amazon.com/cli/latest/reference/cloudhsmv2/) — ★★★☆☆
- KMS CloudHSM 키 저장소: [docs.aws.amazon.com](https://docs.aws.amazon.com/kms/latest/developerguide/keystore-cloudhsm.html) — ★★★☆☆
- AWS CloudHSM 요금: [aws.amazon.com](https://aws.amazon.com/cloudhsm/pricing/) — ★★★☆☆
- AWS CloudHSM FAQ: [aws.amazon.com](https://aws.amazon.com/cloudhsm/faqs/) — ★★★☆☆
- AWS KMS 요금: [aws.amazon.com](https://aws.amazon.com/kms/pricing/) — ★★★☆☆
- [AWS KMS 개념](aws_kms_concepts.md)
- [AWS KMS 사용자 지정 키 저장소](aws_kms_custom_key_stores.md)

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-12-15

**마지막 업데이트**: 2026-12-22

© 2026 siasia86. Licensed under CC BY 4.0.
