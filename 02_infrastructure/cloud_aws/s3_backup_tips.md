# EC2 → S3 백업 운영 팁

EC2에서 S3로 백업할 때 비용·성능·보안·무결성 측면의 운영 팁을 정리합니다.

## 목차

| 섹션                                                                                               |
|----------------------------------------------------------------------------------------------------|
| [1. 비용 최적화](#1-비용-최적화) / [2. 전송 성능](#2-전송-성능) / [3. 무결성 검증](#3-무결성-검증) |
| [4. 보안 강화](#4-보안-강화) / [5. 모니터링](#5-모니터링) / [6. 운영 편의](#6-운영-편의)           |
| [7. DB 백업 특이사항](#7-db-백업-특이사항) / [8. 우선순위 추천](#8-우선순위-추천)                  |

---

## 1. 비용 최적화

### Storage Class 선택

| Class                | 최소 보관 | 검색 비용 | 용도                                |
|----------------------|-----------|-----------|-------------------------------------|
| STANDARD             | 없음      | 없음      | 즉시 접근 필요 (7일 이내 삭제 가능) |
| STANDARD_IA          | 30일      | GB당 과금 | 30일+ 보관, 가끔 접근               |
| Glacier Instant      | 90일      | GB당 과금 | 90일+ 보관, 밀리초 검색             |
| Glacier Flexible     | 90일      | 요청+GB당 | 90일+ 보관, 수 분~수 시간 검색      |
| Glacier Deep Archive | 180일     | 요청+GB당 | 180일+ 보관, 12~48시간 검색         |

Glacier Flexible·Deep Archive는 복원 요청 건수와 복원한 GB 양에 모두 과금되며, 단가는 복원 속도(Expedited·Standard·Bulk)에 따라 다릅니다.

### Lifecycle 전환 예시

```bash
aws s3api put-bucket-lifecycle-configuration \
  --bucket my-backup-bucket \
  --lifecycle-configuration '{
    "Rules": [
      {
        "ID": "backup-tiering",
        "Status": "Enabled",
        "Filter": {"Prefix": ""},
        "Transitions": [
          {"Days": 30, "StorageClass": "STANDARD_IA"},
          {"Days": 90, "StorageClass": "GLACIER"}
        ],
        "NoncurrentVersionExpiration": {"NoncurrentDays": 90},
        "AbortIncompleteMultipartUpload": {"DaysAfterInitiation": 7}
      }
    ]
  }'
```

- `NoncurrentVersionExpiration`: 버전 관리를 켠 버킷에서 덮어쓰거나 지운 이전 버전을 정한 날짜 뒤에 지웁니다. 이 규칙이 없으면 이전 버전이 계속 쌓여 비용이 늘어납니다. Object Lock 보존 기간 안의 버전은 지워지지 않습니다.
- `AbortIncompleteMultipartUpload`: 중간에 실패한 멀티파트 업로드의 조각을 정리합니다. 조각은 목록에 보이지 않지만 저장 비용이 붙습니다.
- `put-bucket-lifecycle-configuration`은 버킷의 기존 수명 주기 규칙 전체를 바꿉니다. `aws s3api get-bucket-lifecycle-configuration`으로 확인하고 기존 규칙을 합쳐 적용합니다.
- 128KB보다 작은 객체는 기본적으로 다른 Storage Class로 전환되지 않습니다. 작은 파일이 많다면 묶어서(tar) 올립니다.

### 압축 효과

| 데이터 유형                   | zstd 압축률 | 추가 압축 의미 |
|-------------------------------|-------------|----------------|
| 텍스트 로그                   | 80~95%      | ✅ 필수        |
| JSON/CSV                      | 70~90%      | ✅ 권장        |
| MSSQL .bak (비압축)           | 50~80%      | ✅ 권장        |
| MSSQL .bak (WITH COMPRESSION) | 1~5%        | ❌ 불필요      |
| 이미지/동영상                 | 0~5%        | ❌ 불필요      |
| tar.gz/zip                    | 0~3%        | ❌ 불필요      |

### Multipart Upload

```bash
# 기본값: 8MB 이상 파일을 8MB 파트로 자동 분할
# 파트 크기 조정: 대용량 파일 시 파트 수 제한(10,000) 대비
aws configure set default.s3.multipart_threshold 100MB
aws configure set default.s3.multipart_chunksize 64MB
```

---

## 2. 전송 성능

### S3 Gateway Endpoint (필수)

같은 리전 EC2 → S3 통신을 VPC 내부 경로로 변경합니다. NAT Gateway 비용 제거 + 성능 향상.

```bash
# VPC Endpoint 생성
aws ec2 create-vpc-endpoint \
  --vpc-id vpc-12345678 \
  --service-name com.amazonaws.ap-northeast-2.s3 \
  --route-table-ids <RTB-ID>

# 비용 비교 (1TB 전송/월)
# NAT Gateway: 약 $59 (서울 처리 비용 $0.059/GB, 시간당 $0.059 별도, 같은 리전 S3 전송 요금은 없음)
#   (AWS Price List API AmazonEC2 ap-northeast-2, 2026-12-19 게시본, 2026-12-21 확인)
# Gateway Endpoint: $0
```

- 보안 그룹 아웃바운드를 기본값(모든 트래픽 허용)에서 좁혔다면 S3 접두사 목록(`com.amazonaws.<리전>.s3`, `pl-...`)으로 가는 443을 허용해야 합니다. 없으면 Endpoint가 있어도 연결 시간 초과로 `upload failed`가 납니다.
- Gateway Endpoint는 만든 VPC 안에서만 쓰입니다. 피어링 VPC, VPN·Direct Connect로 연결된 온프레미스, Transit Gateway 너머에서는 쓸 수 없습니다([Gateway endpoints for Amazon S3](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html)).

### 병렬 전송 설정

```bash
# 동시 요청 수 (업로드·다운로드 공통 설정, 기본 10)
aws configure set default.s3.max_concurrent_requests 20

# sync 시 스레드 수 증가 효과
# 파일 수 많고 개별 크기 작을 때 효과적
```

### Transfer Acceleration

```bash
# 리전 간 전송 시 CloudFront edge 활용
aws s3api put-bucket-accelerate-configuration \
  --bucket my-backup-bucket \
  --accelerate-configuration Status=Enabled

# 사용
aws s3 cp file.tar.zst s3://my-backup-bucket/backup/ --endpoint-url https://s3-accelerate.amazonaws.com
```

🟡 같은 리전의 VPC 안에서 올리면 Gateway Endpoint가 더 빠르고 무료입니다. Transfer Acceleration은 클라이언트와 버킷 사이 거리가 먼 전송(대륙 간 정기 대량 전송, 전 세계에서 한 버킷으로 올리는 경우, 인터넷 대역폭을 다 쓰지 못하는 경우)을 위한 기능입니다([AWS 문서](https://docs.aws.amazon.com/AmazonS3/latest/userguide/transfer-acceleration.html), 확인일 2026-12-21).

---

## 3. 무결성 검증

### 업로드 시 체크섬

```bash
# SHA256 체크섬 포함 업로드 (S3가 검증 + 저장)
aws s3 cp file.tar.zst s3://my-backup-bucket/backup/ \
  --checksum-algorithm SHA256

# 업로드 후 확인
aws s3api head-object \
  --bucket my-backup-bucket \
  --key backup/file.tar.zst \
  --checksum-mode ENABLED
```

- 알고리즘을 지정하지 않고 SDK·CLI도 계산하지 않으면 S3가 `CRC64NVME` 체크섬을 기본으로 씁니다.
- 멀티파트로 올린 객체의 SHA256은 파트별 체크섬을 합친 composite 값(`값-파트수`)이라, 로컬 `sha256sum` 결과와 직접 비교할 수 없습니다. 파일 전체 값을 비교하려면 CRC 계열(full object 체크섬 지원)을 쓰거나, 로컬 해시를 객체 메타데이터(`--metadata sha256=...`)로 함께 올려 대조합니다.

### ETag 비교

```bash
# 단일 파트 업로드: ETag == MD5
LOCAL_MD5=$(md5sum file.tar.zst | awk '{print $1}')
REMOTE_ETAG=$(aws s3api head-object \
  --bucket my-backup-bucket \
  --key backup/file.tar.zst \
  --query 'ETag' --output text | tr -d '"')

if [ "$LOCAL_MD5" = "$REMOTE_ETAG" ]; then
  echo "OK: checksum match"
else
  echo "ERROR: checksum mismatch"
fi
```

🟡 ETag가 MD5와 같은 경우는 SSE-S3(또는 암호화 없음)로 한 번에 올린 객체뿐입니다. 멀티파트 업로드(`etag-N` 형식)와 SSE-KMS·SSE-C로 암호화한 객체의 ETag는 MD5가 아니므로 위 비교가 항상 실패합니다. 이때는 `--checksum-algorithm`을 씁니다.

### 정기 복원 테스트

```bash
# 월 1회: 가장 최근 백업 다운로드 → 무결성 확인
# --output text는 페이지(1,000개)마다 --query를 적용하므로 정렬은 sort로 전체에 대해 수행
KEY=$(aws s3api list-objects-v2 --bucket my-backup-bucket --prefix backup/ \
  --query 'Contents[].[LastModified,Key]' --output text | sort | tail -n 1 | cut -f2)
mkdir -p /tmp/restore_test/
aws s3 cp "s3://my-backup-bucket/$KEY" /tmp/restore_test/latest.tar.zst
tar -I zstd -tf /tmp/restore_test/latest.tar.zst > /dev/null && echo "OK" || echo "CORRUPT"
rm -rf /tmp/restore_test/
```

- 복원 테스트는 `s3:ListBucket`·`s3:GetObject`(SSE-KMS면 `kms:Decrypt`)가 필요합니다. 업로더 권한을 `PutObject`로 줄였다면 업로드 서버가 아니라 읽기 전용 검증 role(별도 서버나 백업 계정 쪽)에서 실행합니다.
- 압축 목록 확인은 파일이 깨지지 않았는지만 봅니다. 실제 복원 가능 여부는 [7. DB 백업 특이사항](#7-db-백업-특이사항)처럼 복원까지 해 봐야 압니다.

---

## 4. 보안 강화

### IMDSv2 강제 (SSRF 방지)

EC2 메타데이터 서비스 v1을 비활성화하여 SSRF 공격으로 Instance Profile 토큰 탈취를 방지합니다.

```bash
# 기존 인스턴스에 IMDSv2 강제 적용
aws ec2 modify-instance-metadata-options \
  --instance-id i-1234567890abcdef0 \
  --http-tokens required \
  --http-endpoint enabled
```

### S3 버킷 암호화

2023년 1월 5일부터 S3는 새로 올리는 객체를 SSE-S3로 자동 암호화합니다(추가 비용 없음). 그전에 올린 객체는 자동으로 암호화되지 않습니다. 키 접근 기록과 키 단위 권한 분리가 필요하면 SSE-KMS를 씁니다.

```bash
# SSE-S3 (2023-01-05 이후 기본값, 명시적으로 지정하는 예)
aws s3api put-bucket-encryption \
  --bucket my-backup-bucket \
  --server-side-encryption-configuration '{
    "Rules": [
      {
        "ApplyServerSideEncryptionByDefault": {
          "SSEAlgorithm": "AES256"
        }
      }
    ]
  }'

# SSE-KMS (키 정책으로 접근 분리 + CloudTrail에 키 사용 기록, Bucket Key로 KMS 요청 비용 절감)
aws s3api put-bucket-encryption \
  --bucket my-backup-bucket \
  --server-side-encryption-configuration '{
    "Rules": [
      {
        "ApplyServerSideEncryptionByDefault": {
          "SSEAlgorithm": "aws:kms",
          "KMSMasterKeyID": "arn:aws:kms:ap-northeast-2:123456789012:key/key-id"
        },
        "BucketKeyEnabled": true
      }
    ]
  }'
```

🟡 KMS 키를 비활성화하거나 삭제하면 그 키로 암호화한 백업은 복호화할 수 없어 복구가 불가능해집니다. 백업용 키는 삭제 권한(`kms:ScheduleKeyDeletion`)을 관리자 role로만 제한하고, 계정 간 백업에서는 백업 계정(버킷 소유 계정)이 키를 소유하게 합니다.

### VPC Endpoint Policy (특정 버킷만 허용)

```bash
aws ec2 modify-vpc-endpoint \
  --vpc-endpoint-id <VPCE-ID> \
  --policy-document '{
    "Version": "2012-10-17",
    "Statement": [
      {
        "Effect": "Allow",
        "Principal": "*",
        "Action": ["s3:GetObject", "s3:PutObject", "s3:ListBucket"],
        "Resource": [
          "arn:aws:s3:::my-backup-bucket",
          "arn:aws:s3:::my-backup-bucket/*"
        ]
      }
    ]
  }'
```

🟡 Endpoint 정책에서 버킷 하나만 허용하면, 같은 VPC의 다른 서버가 쓰는 S3 접근(다른 버킷, OS 패키지 저장소·에이전트 설치 파일처럼 AWS가 소유한 버킷)도 이 Endpoint에서 함께 막힙니다. 허용할 버킷을 먼저 정리하거나, 버킷 소유 계정 단위로 제한하는 방식([버킷 정책 가이드 5절](s3_cross_account_bucket_policy_upload_guide.md#5-a계정-vpc-endpoint-정책-선택))을 검토합니다.

### Bucket Policy (VPC 외부 접근 거부)

🟡 아래 정책은 지정 VPC의 S3 Gateway Endpoint를 거치지 않는 모든 요청을 거부합니다. 콘솔·VPC 밖의 관리자 CLI 요청도 막히므로 버킷 정책 수정·삭제까지 못 하게 될 수 있습니다. 적용 전에 관리용 역할을 예외 조건(`aws:PrincipalArn` 등)으로 두거나, 계정 root 사용자로 버킷 정책을 삭제하는 복구 경로를 확인합니다.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyNonVPC",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": [
        "arn:aws:s3:::my-backup-bucket",
        "arn:aws:s3:::my-backup-bucket/*"
      ],
      "Condition": {
        "StringNotEquals": {
          "aws:sourceVpc": "vpc-12345678"
        }
      }
    }
  ]
}
```

### 업로더 권한과 삭제·변조 방지

백업 서버가 침해되면 공격자는 그 서버의 권한으로 백업도 지우려 합니다. 업로드 주체와 삭제·정리 주체를 나눕니다.

| 항목             | 설정                                                                                               |
|------------------|----------------------------------------------------------------------------------------------------|
| 업로더 권한      | `s3:PutObject`만 줍니다. `DeleteObject`·`PutBucketPolicy`·`PutLifecycleConfiguration` 제외         |
| 오래된 백업 정리 | 업로더가 아니라 버킷 Lifecycle 규칙이 맡습니다                                                     |
| 덮어쓰기 대비    | 버전 관리를 켜고, 파일 이름에 날짜·시각을 넣어 같은 키에 덮어쓰지 않게 합니다                      |
| 삭제 방지        | [S3 Object Lock](s3_object_lock.md)으로 보존 기간 동안 삭제를 막습니다                             |
| 계정 분리        | 백업 버킷을 별도 계정에 둡니다([버킷 정책 가이드](s3_cross_account_bucket_policy_upload_guide.md)) |

🟡 업로더에게 `PutObject`만 주면 `aws s3 sync`(목록 조회에 `s3:ListBucket` 필요)와 `head-object` 비교(`s3:GetObject` 필요)는 실패합니다. 이 명령이 필요하면 해당 권한만 더하고 `DeleteObject`는 계속 빼 둡니다.

---

## 5. 모니터링

### CloudWatch S3 Metrics

```bash
# 버킷 크기 추이 확인 (일 단위, 1주일)
aws cloudwatch get-metric-statistics \
  --namespace AWS/S3 \
  --metric-name BucketSizeBytes \
  --dimensions Name=BucketName,Value=my-backup-bucket Name=StorageType,Value=StandardStorage \
  --start-time $(date -u -d '7 days ago' +%Y-%m-%dT%H:%M:%S) \
  --end-time $(date -u +%Y-%m-%dT%H:%M:%S) \
  --period 86400 \
  --statistics Average \
  --output table
```

### EventBridge 알림 (업로드 이벤트 감지)

```bash
# S3 이벤트를 EventBridge로 전송 → 규칙에서 SNS 알림 (객체 생성 등 성공 이벤트만 발생, 실패한 업로드는 이벤트 없음)
aws s3api get-bucket-notification-configuration --bucket my-backup-bucket   # 기존 설정 먼저 확인
aws s3api put-bucket-notification-configuration \
  --bucket my-backup-bucket \
  --notification-configuration '{
    "EventBridgeConfiguration": {}
  }'
```

🟡 `put-bucket-notification-configuration`은 버킷의 알림 설정 전체를 바꿉니다. 이미 SNS·SQS·Lambda 알림이 있다면 위 명령으로 사라지므로, 조회한 기존 설정에 `EventBridgeConfiguration`을 더한 JSON으로 적용합니다.

🟡 이벤트 알림은 "올라온 것"만 알려 줍니다. 백업이 아예 멈추면 이벤트가 없으므로, 정해진 시간 안에 새 객체가 없을 때 알리는 장치(예: 업로드 성공 시 CloudWatch 사용자 지표를 보내고 "데이터 없음"을 경보로 처리)를 따로 둡니다.

### backup.status 모니터링

```bash
# 백업 스크립트가 종료 상태를 backup.status에 남긴다고 가정한 예. Zabbix/Prometheus에서 수집
# 0=정상, 1~8=에러 (코드의 뜻은 스크립트에서 정함)
cat /path/to/logs/backup.status

# 간단 알림 (cron으로 체크)
STATUS=$(cat /path/to/logs/backup.status 2>/dev/null || echo "9")
if [ "$STATUS" != "0" ]; then
  echo "BACKUP ALERT: status=$STATUS" | mail -s "Backup Failed" admin@example.com
fi
```

### S3 Storage Lens

계정 전체 S3 사용량·비용 대시보드입니다. 기본 대시보드(`default-account-dashboard`)는 미리 구성되어 있고 무료 지표로 버킷별 용량 추이를 확인할 수 있습니다. prefix 단위 집계(Prefix aggregation)는 추가 요금이 드는 고급(advanced) 지표에서 제공됩니다([Understanding Amazon S3 Storage Lens](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage_lens_basics_metrics_recommendations.html)).

---

## 6. 운영 편의

### Prefix 설계

```
s3://backup-bucket/
  └── {product_name}/
      └── {year}/
          └── {server_ip}-{hostname}/
              └── {filename}.tar.zst

Example:
  game-server/2026/192.0.2.50-web01/access_log_20260701_3files.tar.zst
```

| 설계 원칙      | 이유                                     |
|----------------|------------------------------------------|
| product 최상위 | 서비스별 비용 분리, IAM 정책 prefix 제한 |
| year 2단계     | Lifecycle Rule prefix 적용, 연도별 조회  |
| server 3단계   | 장애 시 특정 서버 데이터 빠른 복원       |
| 파일명에 날짜  | ls 정렬 시 시계열 확인                   |

### 태그 기반 관리

```bash
aws s3api put-object-tagging \
  --bucket my-backup-bucket \
  --key game-server/2026/192.0.2.50-web01/data.tar.zst \
  --tagging '{
    "TagSet": [
      {"Key": "backup-source", "Value": "i-1234567890abcdef0"},
      {"Key": "retention", "Value": "30d"},
      {"Key": "environment", "Value": "production"}
    ]
  }'

# 객체 태그 활용: Lifecycle 규칙 필터, 태그 조건 접근 제어, S3 analytics·CloudWatch 지표 필터
# 비용 분석: 비용 배분 태그는 버킷에만 붙으므로 Cost Explorer는 버킷 태그로 나눔
```

비용 배분 태그는 버킷에만 붙일 수 있으므로 객체 태그로는 비용을 나눌 수 없습니다. 비용을 나누려면 버킷에 태그를 달고 Billing 콘솔에서 비용 배분 태그로 활성화합니다([Using cost allocation S3 bucket tags](https://docs.aws.amazon.com/AmazonS3/latest/userguide/CostAllocTagging.html), [Tagging your objects](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-tagging.html)).

### 실패 시 재시도 패턴

```python
import logging
import subprocess
import time

logger = logging.getLogger(__name__)
BUCKET = "my-backup-bucket"


def upload_with_retry(local_path, s3_key, retries=2, backoff=5, timeout=3600):
    """Exponential backoff retry."""
    cmd = ["aws", "s3", "cp", local_path, f"s3://{BUCKET}/{s3_key}"]
    for attempt in range(retries + 1):
        try:
            result = subprocess.run(cmd, capture_output=True, text=True, timeout=timeout)
            if result.returncode == 0:
                return True
        except subprocess.TimeoutExpired:
            logger.warning("upload timed out")
        if attempt < retries:
            wait = backoff * (2 ** attempt)  # 5, 10, ... (retries 횟수만큼)
            logger.warning(f"retry {attempt+1}/{retries} in {wait}s")
            time.sleep(wait)
    return False
```

---

## 7. DB 백업 특이사항

### MSSQL .bak 파일

| 백업 옵션          | 파일 상태   | 추가 압축(tar.zst) | 추천                |
|--------------------|-------------|--------------------|---------------------|
| `WITH COMPRESSION` | 이미 압축됨 | ❌ (1~5% 추가)     | 그대로 업로드       |
| 압축 없음 (기본)   | 비압축      | ✅ (50~80% 감소)   | zstd 압축 후 업로드 |
| Express Edition    | 압축 미지원 | ✅ 필수            | zstd 압축 후 업로드 |

#### 압축 여부 확인 (SQL)

```sql
SELECT
    bs.database_name,
    bs.backup_size / 1024 / 1024 AS original_mb,
    bs.compressed_backup_size / 1024 / 1024 AS compressed_mb,
    CASE
      WHEN bs.compressed_backup_size < bs.backup_size THEN 'COMPRESSED'
      ELSE 'UNCOMPRESSED'
    END AS status
FROM msdb.dbo.backupset bs
ORDER BY bs.backup_finish_date DESC;
```

#### config 분기 예시

```toml
# 가상의 백업 스크립트 설정 예 (AWS CLI 설정이 아님)
# MSSQL WITH COMPRESSION 사용 시: 압축 skip, 바로 업로드
FILE_EXTENSIONS = [".bak"]
UPLOAD_EXTENSIONS = [".bak"]

# MSSQL 비압축 시: zstd 압축 후 업로드 (위 두 줄 대신 사용)
# FILE_EXTENSIONS = [".bak"]
# UPLOAD_EXTENSIONS = [".tar.zst"]
```

### MySQL/PostgreSQL

| DB         | 백업 명령               | 출력               | 추가 압축 |
|------------|-------------------------|--------------------|-----------|
| MySQL      | `mysqldump`             | 텍스트 SQL         | ✅ 80~95% |
| MySQL      | `xtrabackup --compress` | 이미 압축          | ❌        |
| PostgreSQL | `pg_dump -Fc`           | 커스텀 포맷 (압축) | ❌        |
| PostgreSQL | `pg_dump -Fp`           | 텍스트 SQL         | ✅ 80~95% |
| PostgreSQL | `pg_basebackup`         | 바이너리 (비압축)  | ✅ 40~60% |

### 공통 주의사항

| 항목                | 내용                                                                                   |
|---------------------|----------------------------------------------------------------------------------------|
| 백업 중 업로드 금지 | .bak/.sql 작성 완료 후 업로드 (stability wait)                                         |
| 파일 잠금 체크      | 프로세스가 사용 중인 파일 skip                                                         |
| 대용량 단일 파일    | 단일 PUT 5GB, 객체 최대 48.8 TiB(2026-12-21 S3 사용 설명서), 5GB 초과는 Multipart 필수 |
| 복원 테스트         | 월 1회 다운로드 → 실제 복원 → 데이터 정합성 확인                                       |

### 무결성 검증 방법 (DB별)

#### MSSQL

```sql
-- 1. 빠른 검증 (복원 없이, 매일 자동)
-- WITH CHECKSUM 검증은 백업도 WITH CHECKSUM으로 만든 경우에만 됨 (아니면 오류)
RESTORE VERIFYONLY
FROM DISK = 'D:\backup\game_db_20260701.bak'
WITH CHECKSUM;
-- "The backup set on file 1 is valid."

-- 2. 정밀 검증 (별도 DB로 복원, 월 1회)
RESTORE DATABASE [game_db_verify]
FROM DISK = 'D:\backup\game_db_20260701.bak'
WITH MOVE 'game_db' TO 'D:\verify\game_db.mdf',
     MOVE 'game_db_log' TO 'D:\verify\game_db_log.ldf',
     RECOVERY, REPLACE;

DBCC CHECKDB ([game_db_verify]) WITH NO_INFOMSGS;
-- NO_INFOMSGS이므로 오류가 없으면 메시지 없이 끝남

DROP DATABASE [game_db_verify];
```

#### MySQL

```bash
# 1. xtrabackup 검증 (바이너리 백업, 매일 자동)
# --compress로 만든 백업은 아래 복사 뒤 prepare 전에: xtrabackup --decompress --target-dir=/backup/xtra_verify/
# prepare는 백업 파일을 바꿔 이후 증분을 적용할 수 없게 하므로 복사본에서 실행 (복사본만큼의 디스크 여유 필요)
rm -rf /backup/xtra_verify      # 검증 전용 경로. 지난 검증 파일이 섞이지 않게 비움
cp -a /backup/xtra_20260701 /backup/xtra_verify
xtrabackup --prepare --target-dir=/backup/xtra_verify/
# "completed OK!"

# 2. mysqldump 검증 (SQL 복원, 월 1회). 운영 서버가 아닌 검증 서버에서 실행
# --databases·--all-databases 덤프는 파일 안의 USE 문 때문에 원래 DB 이름에 덮어씀
mysql -e "CREATE DATABASE game_db_verify;"
mysql game_db_verify < /backup/game_db_20260701.sql
mysqlcheck --check --databases game_db_verify
# game_db_verify.users     OK
mysql -e "DROP DATABASE game_db_verify;"
```

#### 검증 수준 비교

| DB         | 방법                               | 소요 시간       | 검증 수준          | 빈도   |
|------------|------------------------------------|-----------------|--------------------|--------|
| MSSQL      | `RESTORE VERIFYONLY WITH CHECKSUM` | 수 분           | 파일 구조 + 체크섬 | 매일   |
| MSSQL      | `RESTORE` + `DBCC CHECKDB`         | 수십 분~수 시간 | 데이터 일관성      | 월 1회 |
| MySQL      | `xtrabackup --prepare`             | 수 분           | 바이너리 일관성    | 매일   |
| MySQL      | 복원 + `mysqlcheck`                | 수십 분         | 테이블 일관성      | 월 1회 |
| PostgreSQL | `pg_restore --list` (목록 확인)    | 수 초           | 아카이브 구조      | 매일   |
| PostgreSQL | 복원 + `pg_catalog` 조회           | 수십 분         | 데이터 일관성      | 월 1회 |

### 검증 서버 구성

Live DB 서버에서 검증하면 성능 영향 + 사고 위험이 있으므로 별도 서버를 사용합니다.

#### 구성 옵션

| 옵션                       | 비용   | 속도              | 자동화    | 보안                |
|----------------------------|--------|-------------------|-----------|---------------------|
| 같은 리전 EC2 (월 2h 가동) | ~$8/월 | 빠름 (S3 전송 $0) | ✅ 스케줄 | IAM Role (키 없음)  |
| 사무실 PC                  | $0     | 회선 의존         | 수동      | 자격 증명 저장 필요 |

#### EC2 방식 흐름

```bash
# 1. EventBridge → EC2 시작 (월 1회)
aws ec2 start-instances --instance-ids i-verify-server

# 2. SSM Run Command로 검증 실행
#    S3 다운로드 → RESTORE VERIFYONLY → RESTORE DATABASE → DBCC CHECKDB → 알림

# 3. EC2 중지
aws ec2 stop-instances --instance-ids i-verify-server
```

#### 사무실 PC 방식 주의점

| 항목          | 내용                                                                                                                                                         |
|---------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|
| S3 전송 비용  | $0.126/GB (서울 리전 인터넷 송신 첫 10TB, 2026-12-21 AWS Price List API 기준)                                                                                |
| 손익 분기     | 월 약 63GB($8 ÷ $0.126) 이상이면 EC2가 저렴. 단가는 계정 전체 무료 송신 한도(global free tier)를 넘은 부분에 붙으므로, 한도가 남아 있으면 분기점은 더 올라감 |
| 다운로드 시간 | 100Mbps 회선 → 50GB에 ~70분                                                                                                                                  |
| 자격 증명     | SSO 임시 토큰 또는 STS AssumeRole 권장                                                                                                                       |
| 적합 상황     | 백업 < 약 60GB, 수동 월 1회 검증 OK                                                                                                                          |

🟡 `RESTORE VERIFYONLY`는 Live 서버에서 실행해도 부하가 낮습니다 (디스크 읽기만). 정밀 검증(`DBCC CHECKDB`)만 별도 서버에서 실행하면 충분합니다.

---

## 8. 우선순위 추천

| 순위 | 항목                    | 이유                                     | 난이도 |
|------|-------------------------|------------------------------------------|--------|
| 1    | S3 Gateway Endpoint     | NAT 비용 $0 + 성능 향상 (같은 리전 필수) | 낮음   |
| 2    | IMDSv2 강제             | SSRF 방지 (명령어 한 줄)                 | 낮음   |
| 3    | 업로더 삭제 권한 제외   | 서버 침해 시 백업 삭제 방지              | 낮음   |
| 4    | Lifecycle 전환          | 30d IA → 90d Glacier (비용 50%+ 절감)    | 낮음   |
| 5    | 체크섬 검증             | 무결성 보장 (--checksum-algorithm 추가)  | 낮음   |
| 6    | 누락 감지 알림          | 멈춘 백업·비용 폭증 조기 감지            | 중간   |
| 7    | 버전 관리 + Object Lock | 덮어쓰기·랜섬웨어 대비                   | 중간   |
| 8    | 정기 복원 테스트        | 백업 유효성 입증 (감사 대응)             | 중간   |

---

## 참고 자료

- AWS S3 User Guide: [docs.aws.amazon.com/AmazonS3/latest/userguide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/) — ★★★☆☆
- AWS S3 Pricing: [aws.amazon.com/s3/pricing](https://aws.amazon.com/s3/pricing/) — ★★★☆☆
- AWS CLI S3 설정: [s3-config](https://docs.aws.amazon.com/cli/latest/topic/s3-config.html) — ★★★☆☆
- AWS S3 객체 업로드 한도: [upload-objects](https://docs.aws.amazon.com/AmazonS3/latest/userguide/upload-objects.html) — ★★★☆☆
- AWS S3 EventBridge 이벤트 유형: [EventBridge](https://docs.aws.amazon.com/AmazonS3/latest/userguide/EventBridge.html) — ★★★☆☆
- Amazon VPC 요금(NAT Gateway): [aws.amazon.com/vpc/pricing](https://aws.amazon.com/vpc/pricing/) — ★★★☆☆
- AWS S3 체크섬과 무결성 확인: [checking-object-integrity](https://docs.aws.amazon.com/AmazonS3/latest/userguide/checking-object-integrity.html) — ★★★☆☆
- AWS S3 기본 암호화 FAQ: [default-encryption-faq](https://docs.aws.amazon.com/AmazonS3/latest/userguide/default-encryption-faq.html) — ★★★☆☆
- AWS S3 Lifecycle 전환 고려 사항: [lifecycle-transition-general-considerations](https://docs.aws.amazon.com/AmazonS3/latest/userguide/lifecycle-transition-general-considerations.html) — ★★★☆☆
- [s3_object_lock.md](s3_object_lock.md)
- [STS AssumeRole 설정 가이드](sts_assume_role.md)
- [버킷 정책으로 다른 계정 S3에 업로드하는 가이드](s3_cross_account_bucket_policy_upload_guide.md)

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-07-01

**마지막 업데이트**: 2026-12-22

© 2026 siasia86. Licensed under CC BY 4.0.
