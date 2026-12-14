# RDBMS 상세 설계와 검증 실무

재고가 한 개 남았을 때 두 요청이 동시에 도착하고, 성공한 요청의 응답까지 끊기면 무엇을 확인해야 할까요?
이 문서는 한 품목의 예약을 예로 들어 설계 규칙을 SQL과 장애 시험의 합격 기준으로 옮기는 방법을 설명합니다.

**적용 범위**는 관계형 데이터베이스의 공통 설계 원칙과 MySQL 8.4 InnoDB입니다.
SQL은 MySQL용 미실행 예제입니다. 수량과 결과는 시험 입력과 기대값이며 실측값은 없습니다.
공식 자료 확인일은 2026-12-13입니다.

## 목차

| 단계 | 섹션                                                                              |
|------|-----------------------------------------------------------------------------------|
| 설계 | [1. 관계와 무결성](#1-관계와-무결성) / [2. 자료형과 비교](#2-자료형과-비교)       |
| 처리 | [3. 예약과 재시도](#3-예약과-재시도) / [4. 실행 계획과 비용](#4-실행-계획과-비용) |
| 운영 | [5. 이관과 복구](#5-이관과-복구) / [6. 권한과 경계 시험](#6-권한과-경계-시험)     |
| 근거 | [참고 자료](#참고-자료)                                                           |

---

## 1. 관계와 무결성

**공통 원칙**은 한 행이 나타내는 사실과 그 사실을 유일하게 식별하는 값을 먼저 정하는 것입니다.
이 예제에서는 입고와 취소를 시험 중 중지하고, 요청 하나가 한 품목만 예약한다고 가정합니다.

| 관계           | 한 행의 의미                           | 결정 관계                                |
|----------------|----------------------------------------|------------------------------------------|
| stock          | 품목별 현재 가용 수량                  | 품목 번호 → 가용 수량                    |
| reservation    | 호출자별 요청 한 건의 입력과 최종 판정 | 호출자 번호와 요청 키 → 품목, 수량, 결과 |
| 품목 정보 확장 | 품목별 현재 이름                       | 품목 번호 → 이름                         |

품목 하나에는 예약이 없거나 여러 건 있을 수 있습니다. 예약에는 반드시 기존 품목 하나가 필요합니다.
품목 이름을 예약마다 복사하면 이름을 바꿀 때 일부 행만 갱신될 수 있습니다.
현재 이름은 품목 관계에서 조회합니다. 계약 당시 이름을 보존해야 하면 기록 시점과 변경 금지 규칙을 별도로 둡니다.
복수 품목으로 확장할 때는 요청 머리와 상세 행을 나누고 동일 품목의 중복을 합칠지 행 번호로 구분할지 정합니다.
자세한 분해 과정은 [정규화](rdbms_normalization.md), 결합 방식은 [JOIN](rdbms_join.md)을 참고합니다.

**MySQL 8.4 예제**에서는 기본 키로 요청 중복을 막고 외래 키로 품목 삭제를 제한합니다.

```sql
CREATE TABLE stock (
    item_id BIGINT NOT NULL PRIMARY KEY,
    available INT NOT NULL,
    CHECK (available >= 0)
) ENGINE=InnoDB;

CREATE TABLE reservation (
    caller_id BIGINT NOT NULL,
    request_key VARBINARY(64) NOT NULL,
    item_id BIGINT NOT NULL,
    qty INT NOT NULL,
    outcome VARCHAR(8) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    created_at DATETIME(6) NOT NULL,
    PRIMARY KEY (caller_id, request_key),
    FOREIGN KEY (item_id) REFERENCES stock(item_id) ON DELETE RESTRICT,
    CHECK (OCTET_LENGTH(request_key) > 0),
    CHECK (qty > 0),
    CHECK (outcome IN ('PENDING', 'ACCEPTED', 'REJECTED'))
) ENGINE=InnoDB;
```

기본 키는 같은 요청의 행 수를 제한합니다. 재고 차감까지 한 번만 일어나는지는 트랜잭션 경계에 달려 있습니다.
`PENDING`은 처리 도중에만 허용합니다. 커밋된 행에서 발견하면 처리 경로를 조사합니다.
다른 행의 합계와 재고 사이의 관계는 행 단위 검사로 보장할 수 없어 별도로 대조합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 2. 자료형과 비교

**공통 원칙**은 저장 범위, 누락 허용 여부, 두 값을 같다고 보는 규칙을 입력 단계와 DB에서 맞추는 것입니다.

| 대상      | 결정할 사항                      | 경계 시험                              |
|-----------|----------------------------------|----------------------------------------|
| 수량      | 정수 단위, 양수, 상한            | 0, 음수, 최댓값, 최댓값 초과           |
| 금액 확장 | 통화별 소수 자릿수와 반올림 시점 | 개별 반올림 합계와 총액 반올림 비교    |
| 시각      | UTC 기준과 소수 초 정밀도        | 날짜 경계, 같은 시각의 두 요청         |
| 이름      | 문자 집합과 정렬 규칙            | 대소문자, 악센트, 조합형 문자, 끝 공백 |
| 요청 키   | 호출자 안에서 바이트 단위 식별   | 빈 값, 64바이트, 65바이트, 끝 공백     |

**MySQL 8.4에서 확인할 차이**는 다음과 같습니다.

- 금액에는 정확한 고정소수점형을 검토합니다. 예를 들어 `DECIMAL(12,2)`는 정수부가 최대 10자리입니다. 초과 소수 자릿수의 처리 정책은 입력 전에 정합니다.
- `CHECK (qty > 0)`은 NULL에서 결과가 UNKNOWN이므로 검사만으로 누락을 막지 못합니다. 필수 열에는 `NOT NULL`을 함께 지정합니다. NULL 허용 열의 UNIQUE 인덱스에는 여러 NULL이 들어갈 수 있습니다.
- 선택 열의 누락은 `IS NULL`로 조회합니다. 미정과 0을 합쳐도 되는지 결정한 뒤 집계합니다. `COUNT(*)`와 `COUNT(선택열)`의 차이로 누락 건수를 확인합니다.
- 이름에는 `utf8mb4`와 업무에 맞는 정렬 규칙을 선택합니다. 문자형의 끝 공백 비교는 정렬 규칙의 패딩 속성에 따라 달라집니다. `VARBINARY`는 끝 공백도 구분합니다.
- 세션의 SQL 모드와 연결 문자 집합을 기록합니다. 잘림이나 변환 경고를 성공으로 처리하지 않도록 애플리케이션에서도 길이와 범위를 검사합니다. 예제의 `DATETIME(6)`에는 UTC로 변환한 값을 넣습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 3. 예약과 재시도

**공통 원칙**은 재시도해도 논리적 요청 하나의 효과가 한 번만 남도록 만드는 것입니다.
인증된 호출자에서 범위를 결정하고 첫 시도 전에 요청 키를 발급합니다. 응답을 받지 못해도 같은 키를 보냅니다.
서로 다른 키로 들어온 동일 입력까지 막아야 한다면 주문 번호처럼 별도의 업무상 유일 키가 필요합니다.

### 3.1. 처리 순서

다음은 MySQL 8.4용 애플리케이션 의사 코드입니다. 콜론으로 시작하는 이름은 바인딩할 값입니다.
같은 연결에서 실행하고 각 분기에서 다음 문장을 실행해도 되는지 확인합니다.

```text
START TRANSACTION
SELECT available FROM stock WHERE item_id = :item FOR UPDATE
  missing -> ROLLBACK, return UNKNOWN_ITEM
INSERT INTO reservation (caller_id, request_key, item_id, qty, outcome, created_at)
  VALUES (:caller, :key, :item, :qty, 'PENDING', UTC_TIMESTAMP(6))
  duplicate primary key -> ROLLBACK, resolve existing request
UPDATE stock SET available = available - :qty
  WHERE item_id = :item AND available >= :qty
  affected rows = 1 -> result = 'ACCEPTED'
  affected rows = 0 -> result = 'REJECTED'
UPDATE reservation SET outcome = :result
  WHERE caller_id = :caller AND request_key = :key AND outcome = 'PENDING'
  affected rows != 1 -> ROLLBACK, report error
COMMIT
```

잠금 읽기로 품목의 존재를 확인하고 같은 품목의 변경 순서를 정합니다. 수량이 양수이고 행이 잠겨 있으므로 조건부 갱신이 0행이면 수량 부족입니다.
거절도 저장하므로 이후 재입고되어도 같은 키는 거절을 반환합니다. 없는 품목은 이 예제에서 요청을 저장하지 않는 입력 오류입니다.
명시한 분기 외에 문장 오류가 발생하면 처리를 중단하고 남은 트랜잭션을 롤백합니다. 커밋 결과를 알 수 없는 경우는 아래 절차로 분리합니다.

### 3.2. 실패 지점별 판단

| 관측                | 해석                               | 처리                                |
|---------------------|------------------------------------|-------------------------------------|
| 요청 기본 키 중복   | 같은 키가 이미 존재                | 롤백 후 새 트랜잭션에서 원본 조회   |
| 교착 피해자로 선택  | InnoDB가 트랜잭션 전체 취소        | 같은 키로 처음부터 제한 재시도      |
| 잠금 대기 초과      | 기본 설정은 대기하던 문장만 취소   | 명시적으로 전체 롤백 후 재시도 판단 |
| 커밋 응답 유실      | 성공과 실패 모두 가능              | 쓰기 기준 서버에서 키로 결과 확인   |
| 외부 알림 응답 유실 | DB 결과와 전달 결과가 다를 수 있음 | 이벤트 식별자로 수신 측 중복 제거   |

조회한 원본의 품목과 수량이 같으면 저장된 최종 결과를 반환합니다. 다르면 키 충돌로 거절합니다.
응답 유실 뒤 지연된 복제본이나 오래된 스냅샷에서 보이지 않는다는 이유로 실패를 확정하지 않습니다.
쓰기 기준 서버가 확정되고 이전 쓰기와의 일관성이 보장되면 같은 키로 위 절차에 재진입합니다.
이전 커밋이 아직 진행 중이면 잠금이나 유일 키 검사에서 경합할 수 있습니다.
장애 전환으로 기록 유실 가능성이 있으면 자동 재처리를 멈추고 외부 처리 내역과 대조합니다.

여러 품목은 품목 번호 오름차순으로 잠그고 외부 호출은 잠금 구간에서 제외합니다.
재시도 횟수와 총 대기 시간을 제한하고 시도 사이에 임의 지연을 둡니다.
요청 이력은 지연 요청이 도착할 수 있는 기간까지 유지합니다.
외부 발송이 필요하면 발송 대기 행을 같은 트랜잭션에 넣고 별도 발송기가 처리합니다.
복구 후 이미 전달한 이벤트를 다시 발송해도 수신 측에서 같은 이벤트 번호의 효과를 한 번만 반영해야 합니다.

관련 개념은 [트랜잭션과 격리 수준](rdbms_transaction.md), [잠금과 교착](rdbms_lock.md)을 참고합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 4. 실행 계획과 비용

**공통 원칙**은 자주 실행하는 질문부터 정하고 같은 데이터로 읽기와 쓰기 비용을 함께 재는 것입니다.
요청 한 건의 결과는 기본 키로 찾을 수 있습니다. 반면 특정 호출자의 최근 승인 20건을 조회하면 시간순 정렬이 필요합니다.

### 4.1. MySQL 8.4 비교 예제

먼저 다음 조회의 계획을 기록합니다. 같은 시각의 행은 요청 키로 순서를 고정합니다.

```sql
EXPLAIN FORMAT=TREE
SELECT request_key, created_at, qty
FROM reservation
WHERE caller_id = 7 AND outcome = 'ACCEPTED'
ORDER BY created_at DESC, request_key DESC
LIMIT 20;
```

비교용 데이터 사본에만 다음 후보를 적용하고 같은 조회를 비교합니다.

```sql
CREATE INDEX ix_recent ON reservation
    (caller_id, outcome, created_at DESC, request_key DESC);

EXPLAIN ANALYZE
SELECT request_key, created_at, qty
FROM reservation
WHERE caller_id = 7 AND outcome = 'ACCEPTED'
ORDER BY created_at DESC, request_key DESC
LIMIT 20;
```

두 사본에서 각각 예상 계획과 실제 실행을 측정합니다. **EXPLAIN ANALYZE는 문장을 실제로 실행합니다.**
비용이 큰 조회는 격리한 환경에서 수행하고 변경문을 단순 계획 확인용으로 실행하지 않습니다.
동등 조건 두 열 뒤에 정렬 열을 배치하면 순서대로 읽다가 일찍 멈출 수 있습니다.
호출자 조건 없이 전체 승인 건을 찾는 경우에는 같은 탐색 효과를 가정할 수 없습니다.

### 4.2. 판단 기준

1. 두 결과의 키 목록과 순서가 같은지 먼저 확인합니다. 승인 비율이 낮은 호출자와 높은 호출자, 결과가 없는 호출자를 각각 시험합니다.
2. 예상 행 수와 실제 행 수를 비교합니다. 반복 실행되는 단계는 반복 횟수도 봅니다. 예를 들어 회당 10행을 500회 읽으면 약 5천 행을 처리합니다. 상위 단계 시간에는 하위 작업이 포함될 수 있어 단순 합산하지 않습니다.
3. 정렬 단계, 읽은 행 수, 첫 행과 마지막 행까지의 시간, 부하 시험의 95백분위 응답 시간을 비교합니다. 캐시가 비었을 때와 채워졌을 때를 구분합니다.
4. 같은 동시성으로 예약 생성과 결과 변경을 반복해 초당 처리량, 쓰기 지연, 잠금 대기, 인덱스 용량을 기록합니다. 결과 열이 바뀌면 후보 인덱스도 갱신됩니다.
5. 조회 빈도와 건당 절감 시간을 곱해 읽기 이득을 추정합니다. 쓰기 지연이나 저장 예산을 넘으면 후보를 보류합니다. 조회 열인 수량까지 추가할 때도 같은 기준을 적용합니다.

세부 판독법은 [인덱스](rdbms_index.md)와 [실행 계획](rdbms_explain.md)을 참고합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 5. 이관과 복구

### 5.1. 공통 이관 절차

예를 들어 기존 문자형 요청 키를 바이트 키로 바꾸면 이전 비교 규칙에서 같았던 값이 달라질 수 있습니다.
이전에 제거된 공백이나 변환 전 바이트는 현재 값만으로 복원할 수 없습니다.

| 단계           | 수행                                                                | 중단 기준                                  |
|----------------|---------------------------------------------------------------------|--------------------------------------------|
| 사전 분석      | 원본 인코딩, 변환 후 길이, 호출자별 키 충돌과 NULL 조사             | 변환 불가, 64바이트 초과, 소실된 원문 필요 |
| 확장           | 새 열 추가, 구버전 읽기 유지, 새 쓰기는 두 표현을 함께 저장         | 한쪽만 반영되거나 구버전 쓰기가 누락       |
| 과거 자료 채움 | 안정적인 기본 키 범위별 처리, 완료 경계 기록, 비어 있는 대상만 갱신 | 재시작 시 누락이나 최신 값 덮어쓰기        |
| 대조           | 동일 시점의 범위별 행 수, 키 차집합, 상태별 합계와 표본 원문 비교   | 총계가 같아도 키별 불일치 존재             |
| 전환           | 남은 변경분 반영 후 새 읽기와 유일성 제약 확인                      | 오류율, 잠금 대기, 지연이 사전 한도 초과   |
| 정리           | 복귀 가능 기간이 지나고 복구 시험이 끝난 뒤 옛 열 제거              | 구버전 소비자 또는 복귀 의존성 잔존        |

새 값이 옛 표현으로 손실 없이 돌아갈 때만 이전 읽기 경로로 복귀합니다.
그렇지 않으면 새 쓰기를 멈추고 변경분을 보존한 뒤 보정하거나 별도 복원본에서 재구성합니다.
MySQL 8.4에서는 온라인 DDL도 마지막에 배타적 메타데이터 잠금이 필요합니다.
장기 트랜잭션, 임시 공간, 실제 지원 알고리즘과 잠금 수준을 사전에 확인합니다.
상세 도구는 [스키마 이관](../operations/rdbms_schema_migration.md)을 참고합니다.

### 5.2. 백업과 시점 복구

**공통 원칙**은 허용 데이터 손실 시간(RPO)과 서비스 복구 목표 시간(RTO)을 먼저 정하는 것입니다.
복제본에도 잘못된 삭제가 전달될 수 있습니다. 독립 보관한 백업에서 실제로 복원 가능한지 확인합니다.

**MySQL 8.4 시험 절차**는 다음과 같습니다.

1. 일관된 전체 백업과 이에 대응하는 바이너리 로그 파일 및 위치를 함께 기록합니다. 로그 연속성, 보관 기간, 백업 무결성, 복호화 수단과 복원 권한을 확인합니다.
2. 시험 자료에 정상 예약 A, 잘못된 삭제 B, 후속 정상 예약 C를 순서대로 기록했다고 가정합니다. 시각과 시간대로 후보 구간을 좁히고 로그에서 B가 속한 트랜잭션의 시작 경계를 찾습니다.
3. 외부 발송과 쓰기 유입을 차단한 별도 환경에 전체 백업을 복원합니다. 백업에 이미 포함된 변경을 제외하고 로그를 파일 순서대로 B 직전까지 재생합니다. 중간 로그가 없으면 중단합니다.
4. A는 있고 B는 적용되지 않았으며 C도 아직 없는지 확인합니다. C를 살려야 하면 B에 의존하는 변경을 분리하고 검토한 정상 요청만 원래 키로 다시 처리합니다. 로그 재생과 업무 요청 재처리의 범위를 겹치지 않게 합니다.
5. 아래 검산과 권한 시험을 마친 뒤 최종 복원 시점과 복구 소요 시간을 목표와 비교합니다. 소요 시간에는 장애 판단, 자료 확보, 검증과 전환 시간도 포함합니다.

백업 방식은 [논리 백업](../operations/mysql_logical_backup.md), 로그 전달은 [복제](../operations/rdbms_replication.md)를 참고합니다.

### 5.3. 복구 결과 검산

초기 재고 10개인 품목 42에 입고와 취소가 없고 시험 이전 예약이 없다고 가정합니다.
재생이 끝난 동일 시점에서 아래 결과가 정확히 한 행이며 `balance`가 10이어야 합니다.

```sql
SELECT s.item_id, s.available,
       s.available + COALESCE(SUM(r.qty), 0) AS balance
FROM stock AS s
LEFT JOIN reservation AS r
  ON r.item_id = s.item_id AND r.outcome = 'ACCEPTED'
WHERE s.item_id = 42
GROUP BY s.item_id, s.available;
```

승인 조건을 JOIN에 두면 승인 건이 없어도 품목 행이 남습니다.
두 요청이 서로 바뀌면 합계만 같을 수 있으므로 원래 요청 목록과 키별 수량 및 결과도 비교합니다.
입고나 취소가 있다면 초기 수량에 입고와 취소 복원을 더하고 승인 수량을 빼서 현재고와 대조합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 6. 권한과 경계 시험

**공통 원칙**은 역할마다 허용할 작업과 반드시 거부할 작업을 함께 정하는 것입니다.

| 역할        | 허용 시험                                     | 거부 시험                                    |
|-------------|-----------------------------------------------|----------------------------------------------|
| 조회        | 필요한 열만 제공하는 뷰 조회                  | 원본 변경, 다른 범위의 내역 조회             |
| 예약 처리   | 품목 조회와 수량 변경, 요청 추가와 결과 갱신  | 요청 이력 삭제, 테이블 변경                  |
| 이관        | 승인한 대상의 구조 변경과 대조                | 다른 스키마 변경, 권한 재부여                |
| 백업과 복구 | 백업 읽기와 별도 복원 대상 쓰기를 역할별 분리 | 백업 역할로 원본 삭제, 복원 역할로 운영 쓰기 |

MySQL 8.4에서는 새 세션에서 `SHOW GRANTS`와 `SELECT CURRENT_ROLE()`로 부여한 권한과 활성 역할을 구분합니다.
열 변경 권한만으로 올바른 처리 순서를 강제할 수 없습니다. 직접 갱신을 막아야 한다면 검토한 [저장 프로시저](rdbms_procedure.md)에 실행 권한만 주는 방식을 검토합니다.
호출자별 접근 통제는 인증 정보와 조회 조건을 함께 시험합니다.

### 6.1. 두 연결로 시험하는 방법

각 시험은 독립된 초기 상태에서 시작합니다. 연결 A와 B의 격리 수준, 잠금 대기 설정, 시도 순서와 실제 오류를 기록합니다.
시험 종료 후 새 연결에서 커밋된 결과를 확인합니다.

| 입력과 진행 순서                                                       | 기대 결과                                          |
|------------------------------------------------------------------------|----------------------------------------------------|
| 재고 1개, A가 1개 차감 후 커밋 전 대기, 다른 키의 B가 1개 요청, A 커밋 | 승인 1건, 거절 1건, 잔량 0                         |
| 같은 조건에서 A 롤백                                                   | B 승인, A 이력 없음, 잔량 0                        |
| A와 B가 같은 키와 같은 입력으로 요청                                   | 결과 행 1개, 차감 1회, 동일 응답                   |
| 같은 키로 기존 수량을 바꿔 재요청                                      | 키 충돌, 이전 수량과 결과 유지                     |
| 다른 호출자가 같은 키 사용                                             | 호출자별 독립 처리, 타인 결과 미노출               |
| A와 B가 서로 다른 두 품목을 반대 순서로 잠금                           | 교착 탐지 시 피해자 전체 취소, 재시도 후 중복 없음 |
| A가 잠금을 유지해 B 대기 초과 유도                                     | B의 앞선 변경까지 명시적으로 취소                  |
| 차감 직후 커밋 전 연결 종료                                            | 롤백 완료 후 차감과 요청 행 모두 없음              |
| 커밋 성공 직후 응답만 누락                                             | 재조회로 원래 결과 반환, 추가 차감 없음            |
| 승인 없는 품목과 존재하지 않는 품목 비교                               | 검산 결과가 각각 한 행과 0행                       |
| 이관 중단 후 마지막 구간 재실행                                        | 누락과 중복 0건, 새 쓰기 보존                      |
| 백업 손상 또는 중간 로그 누락                                          | 전환 중단, 복원 가능 경계와 손실 범위 기록         |

교착 시험은 두 연결이 첫 잠금을 모두 획득한 뒤 상대 품목을 요청하도록 순서를 맞춥니다.
어느 연결이 피해자가 될지는 고정하지 않습니다. 잠금 대기 시험에서는 B가 별도 품목을 먼저 변경해 부분 반영 여부를 확인합니다.
실제 기록에는 서버 버전, 초기 자료, 입력, 기대값, 관측값, 판정, 미확인 사유를 남깁니다.
이 문서의 SQL, 동시성, 성능, 이관, 복구 및 권한 시험은 모두 미실행입니다.

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- [MySQL 8.4 검사 제약과 UNKNOWN](https://dev.mysql.com/doc/refman/8.4/en/create-table-check-constraints.html) — ★★★☆☆
- [MySQL 8.4 유일 인덱스와 NULL](https://dev.mysql.com/doc/refman/8.4/en/create-index.html) — ★★★☆☆
- [MySQL 8.4 고정소수점 자료형](https://dev.mysql.com/doc/refman/8.4/en/fixed-point-types.html) — ★★★☆☆
- [MySQL 8.4 문자와 바이트 비교](https://dev.mysql.com/doc/refman/8.4/en/charset-binary-collations.html) — ★★★☆☆
- [MySQL 8.4 잠금 읽기](https://dev.mysql.com/doc/refman/8.4/en/innodb-locking-reads.html) — ★★★☆☆
- [MySQL 8.4 교착 처리](https://dev.mysql.com/doc/refman/8.4/en/innodb-deadlocks-handling.html) — ★★★☆☆
- [MySQL 8.4 오류별 롤백 범위](https://dev.mysql.com/doc/refman/8.4/en/innodb-error-handling.html) — ★★★☆☆
- [MySQL 8.4 복합 인덱스](https://dev.mysql.com/doc/refman/8.4/en/multiple-column-indexes.html) — ★★★☆☆
- [MySQL 8.4 실행 계획과 실제 실행](https://dev.mysql.com/doc/refman/8.4/en/explain.html) — ★★★☆☆
- [MySQL 8.4 온라인 DDL 제한](https://dev.mysql.com/doc/refman/8.4/en/innodb-online-ddl-limitations.html) — ★★★☆☆
- [MySQL 8.4 바이너리 로그를 이용한 시점 복구](https://dev.mysql.com/doc/refman/8.4/en/point-in-time-recovery-binlog.html) — ★★★☆☆
- [MySQL 8.4 역할 활성화](https://dev.mysql.com/doc/refman/8.4/en/roles.html) — ★★★☆☆
- [Amazon Builders' Library 요청 키와 안전한 재시도](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/) — ★★★☆☆

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-12-13

**마지막 업데이트**: 2026-12-14

© 2026 siasia86. Licensed under CC BY 4.0.
