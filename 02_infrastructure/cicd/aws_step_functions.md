# AWS Step Functions

## 목차

| 단계 | 섹션                                                                                                            |
|------|-----------------------------------------------------------------------------------------------------------------|
| 기본 | [1. 개요](#1-개요) / [2. 핵심 개념](#2-핵심-개념) / [3. 상태 유형](#3-상태-유형)                                |
| 실전 | [4. ASL 작성](#4-asl-작성) / [5. 실행 모드](#5-실행-모드) / [6. 오류 처리](#6-오류-처리)                        |
| 운영 | [7. 모니터링](#7-모니터링) / [8. 비용](#8-비용) / [9. Tips](#9-tips)                                            |
| 고급 | [10. 실전 패턴](#10-실전-패턴) / [11. CDK / Terraform](#11-cdk--terraform) / [12. 로컬 테스트](#12-로컬-테스트) |

---

## 1. 개요

AWS Step Functions는 AWS 서비스와 Lambda 등을 **시각적 워크플로**로 연결하는 서버리스 오케스트레이터.
코드 없이 분산 애플리케이션의 실행 순서, 분기, 병렬 처리, 재시도를 정의합니다.

```
┌──────────────────────────────────────────────────────┐
│                    State Machine                     │
│                                                      │
│  [Start] -> [Task] -> [Choice] -> [Task] -> [End]    │
│                          │                           │
│                          v                           │
│                       [Fail]                         │
└──────────────────────────────────────────────────────┘
```

- 상태 머신(State Machine): 워크플로 전체 정의
- 상태(State): 워크플로의 각 단계
- 실행(Execution): 상태 머신의 1회 실행 인스턴스

[⬆ 목차로 돌아가기](#목차)

---

## 2. 핵심 개념

### Amazon States Language (ASL)

워크플로를 JSON으로 정의하는 언어.

```json
{
  "Comment": "Simple example",
  "StartAt": "HelloWorld",
  "States": {
    "HelloWorld": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:ap-northeast-1:123456789012:function:hello",
      "End": true
    }
  }
}
```

### 실행 유형 비교

| 구분            | Standard               | Express                        |
|-----------------|------------------------|--------------------------------|
| 최대 실행 시간  | 1년                    | 5분                            |
| 실행 이력       | 90일 보관              | CloudWatch Logs만              |
| 과금 기준       | 상태 전환 횟수         | 실행 횟수 + 실행 시간          |
| 적합 용도       | 장기 비즈니스 프로세스 | 고빈도 단기 이벤트 처리        |
| 정확히 1회 실행 | 보장                   | 비동기 최소 1회, 동기 최대 1회 |

> 실행 보장은 [Choosing workflow type](https://docs.aws.amazon.com/step-functions/latest/dg/choosing-workflow-type.html) 기준입니다. 비동기 Express는 같은 실행이 두 번 이상 돌 수 있고, 동기 Express는 예외가 나도 다시 시작하지 않습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 3. 상태 유형

| 상태 유형  | 설명                                   | 주요 필드                         |
|------------|----------------------------------------|-----------------------------------|
| `Task`     | Lambda, ECS, SNS 등 작업 실행          | `Resource`, `TimeoutSeconds`      |
| `Choice`   | 조건 분기                              | `Choices`, `Default`              |
| `Parallel` | 여러 브랜치 병렬 실행                  | `Branches`                        |
| `Map`      | 배열 항목별 반복 실행                  | `ItemProcessor`, `MaxConcurrency` |
| `Wait`     | 지정 시간 또는 타임스탬프까지 대기     | `Seconds`, `Timestamp`            |
| `Pass`     | 입력을 출력으로 그대로 전달 (디버깅용) | `Result`, `ResultPath`            |
| `Succeed`  | 성공 종료                              | -                                 |
| `Fail`     | 실패 종료                              | `Error`, `Cause`                  |

[⬆ 목차로 돌아가기](#목차)

---

## 4. ASL 작성

### 데이터 흐름 제어

🔵 이 절의 예시는 JSONPath 문법(`InputPath`·`Parameters`·`$$.`)입니다. 상태 머신이나 상태의 `QueryLanguage`를 `JSONata`로 정하면 `Arguments`·`Output`으로 데이터를 다룹니다. 변수(`Assign`)는 두 문법 모두에서 쓸 수 있습니다. 필드 이름이 다르므로 콘솔·Workflow Studio에서 JSONata로 만든 예시를 이 절의 JSONPath 정의에 섞지 않습니다([Transforming data](https://docs.aws.amazon.com/step-functions/latest/dg/transforming-data.html)).

```json
{
  "Type": "Task",
  "Resource": "arn:aws:lambda:...",
  "InputPath": "$.order",
  "ResultPath": "$.processResult",
  "OutputPath": "$.processResult"
}
```

| 필드         | 역할                                 |
|--------------|--------------------------------------|
| `InputPath`  | 전체 입력 중 Task에 전달할 부분 선택 |
| `ResultPath` | Task 결과를 저장할 입력 내 경로      |
| `OutputPath` | 다음 상태로 전달할 출력 선택         |
| `Parameters` | 입력 재구성 (정적 값 + 동적 값 혼합) |

### Choice 상태 예시

```json
{
  "Type": "Choice",
  "Choices": [
    {
      "Variable": "$.status",
      "StringEquals": "approved",
      "Next": "ApproveOrder"
    },
    {
      "Variable": "$.amount",
      "NumericGreaterThan": 1000,
      "Next": "HighValueProcess"
    }
  ],
  "Default": "RejectOrder"
}
```

### Map 상태 예시 (배열 병렬 처리)

```json
{
  "Type": "Map",
  "ItemsPath": "$.items",
  "MaxConcurrency": 5,
  "ItemProcessor": {
    "StartAt": "ProcessItem",
    "States": {
      "ProcessItem": {
        "Type": "Task",
        "Resource": "arn:aws:lambda:...",
        "End": true
      }
    }
  }
}
```

[⬆ 목차로 돌아가기](#목차)

---

## 5. 실행 모드

### SDK Integration (권장)

Lambda 호출 없이 AWS 서비스를 직접 호출. 아래 예시는 최적화 통합(optimized integration)이며, 최적화 통합이 없는 API는 AWS SDK 통합(`arn:aws:states:::aws-sdk:<서비스>:<API>`)을 씁니다.

```json
{
  "Type": "Task",
  "Resource": "arn:aws:states:::dynamodb:putItem",
  "Parameters": {
    "TableName": "orders",
    "Item": {
      "orderId": { "S.$": "$.orderId" }
    }
  }
}
```

### 통합 패턴

| 패턴                    | 동작                     | 사용 시점                |
|-------------------------|--------------------------|--------------------------|
| Request-Response (기본) | 호출 후 즉시 다음 상태로 | 비동기 작업              |
| `.sync`                 | 작업 완료까지 대기       | ECS Task, Glue Job 등    |
| `.waitForTaskToken`     | 외부 시스템 콜백 대기    | 사람 승인, 외부 API 연동 |

🟡 Express 워크플로는 `.sync`·`.waitForTaskToken` 패턴을 지원하지 않습니다(Distributed Map·Activities도 미지원). 완료 대기나 콜백이 필요하면 Standard를 씁니다.

[⬆ 목차로 돌아가기](#목차)

---

## 6. 오류 처리

### Retry

```json
{
  "Type": "Task",
  "Resource": "arn:aws:lambda:...",
  "Retry": [
    {
      "ErrorEquals": ["Lambda.ServiceException", "Lambda.TooManyRequestsException"],
      "IntervalSeconds": 2,
      "MaxAttempts": 3,
      "BackoffRate": 2
    }
  ]
}
```

### Catch

```json
{
  "Catch": [
    {
      "ErrorEquals": ["States.TaskFailed"],
      "Next": "HandleError",
      "ResultPath": "$.error"
    },
    {
      "ErrorEquals": ["States.ALL"],
      "Next": "FallbackHandler"
    }
  ]
}
```

### 주요 내장 오류 코드

| 오류 코드                 | 발생 조건                         |
|---------------------------|-----------------------------------|
| `States.ALL`              | 모든 오류 (catch-all)             |
| `States.TaskFailed`       | Task 실행 실패                    |
| `States.Timeout`          | TimeoutSeconds 초과               |
| `States.HeartbeatTimeout` | HeartbeatSeconds 내 응답 없음     |
| `States.NoChoiceMatched`  | Choice에서 매칭 없고 Default 없음 |

[⬆ 목차로 돌아가기](#목차)

---

## 7. 모니터링

- 실행 이력: 콘솔에서 각 상태별 입출력 시각적 확인 가능
- CloudWatch Metrics: `ExecutionsStarted`, `ExecutionsFailed`, `ExecutionTime`
- X-Ray 연동: Lambda 포함 전체 실행 추적

```bash
# 실행 목록 조회
aws stepfunctions list-executions \
  --state-machine-arn arn:aws:states:ap-northeast-1:123456789012:stateMachine:MyMachine \
  --status-filter FAILED

# 실행 상세 조회
aws stepfunctions describe-execution \
  --execution-arn arn:aws:states:ap-northeast-1:123456789012:execution:MyMachine:exec-id
```

[⬆ 목차로 돌아가기](#목차)

---

## 8. 비용

| 항목      | Standard                   | Express                                                |
|-----------|----------------------------|--------------------------------------------------------|
| 무료 티어 | 월 4,000회 상태 전환       | 없음                                                   |
| 과금 단위 | 상태 전환 1,000회당 $0.025 | 요청 100만 회당 $1 + GB-시간당 $0.06(첫 1,000 GB-시간) |

> 미국 동부(버지니아 북부) 기준 요금입니다(확인일 2026-12-16). Express의 GB-시간 요금은 처음 1,000 GB-시간 $0.06, 다음 4,000 GB-시간 $0.03, 그 이상 $0.01642입니다(요금 페이지 예시 기준). 리전별 요금과 구간은 [요금 페이지](https://aws.amazon.com/step-functions/pricing/)에서 확인합니다.

> Standard와 Express 중 어느 쪽이 싼지는 상태 전환 수·실행 시간·메모리 사용량에 따라 달라집니다. 공식 문서는 고정 절감률을 제시하지 않으므로 [요금 페이지](https://aws.amazon.com/step-functions/pricing/)로 워크로드별로 계산합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 9. Tips

### 설계

- Lambda 체이닝 대신 Step Functions 사용: Lambda에서 다른 Lambda를 직접 호출하면 오류 처리와 재시도가 복잡해짐. Step Functions로 오케스트레이션 분리.
- Map의 `MaxConcurrency` 설정 필수: 기본값 0은 상한을 두지 않고 가능한 한 동시에 실행해 하위 서비스 throttling을 유발할 수 있음. 단 [Inline Map](https://docs.aws.amazon.com/step-functions/latest/dg/state-map-inline.html)은 최대 40개 반복만 동시에 실행하므로 그 이상은 Distributed Map을 사용.
- `ResultPath`로 원본 입력 보존: `"ResultPath": "$.taskResult"` 로 원본 입력과 결과를 함께 유지.

### 운영

- 실행 이름 지정: `--name` 옵션으로 의미 있는 이름 부여 → 콘솔 검색 용이.
- 타임아웃 반드시 설정: `TimeoutSeconds` 미설정 시 멈춘 Standard 실행이 최대 1년까지 열린 채 남음. Standard는 상태 전환 횟수로 과금되므로 대기 자체보다는 [열린 실행 수 할당량](https://docs.aws.amazon.com/step-functions/latest/dg/service-quotas.html)(계정·리전당, 초과 시 `ExecutionLimitExceeded`)을 차지하는 것이 문제.
- Express + SQS 조합: 고빈도 이벤트는 SQS로 버퍼링 후 Express로 처리.

### 디버깅

Pass 상태로 중간 데이터 확인:

```json
{
  "Type": "Pass",
  "Result": "debug checkpoint",
  "ResultPath": "$.debug",
  "Next": "NextState"
}
```

`$$.Execution.Name`, `$$.Execution.StartTime` 등 컨텍스트 객체(`$$.`로 접근) 활용 가능.

[⬆ 목차로 돌아가기](#목차)

---

## 10. 실전 패턴

### 패턴 1 — 배치 처리 (S3 파일 목록 병렬 처리)

```json
{
  "Comment": "S3 파일 병렬 처리",
  "StartAt": "ListFiles",
  "States": {
    "ListFiles": {
      "Type": "Task",
      "Resource": "arn:aws:states:::lambda:invoke",
      "Parameters": {
        "FunctionName": "list-s3-files",
        "Payload.$": "$"
      },
      "ResultSelector": {
        "files.$": "$.Payload.files"
      },
      "Next": "ProcessFiles"
    },
    "ProcessFiles": {
      "Type": "Map",
      "ItemsPath": "$.files",
      "MaxConcurrency": 10,
      "ItemProcessor": {
        "StartAt": "ProcessSingleFile",
        "States": {
          "ProcessSingleFile": {
            "Type": "Task",
            "Resource": "arn:aws:states:::lambda:invoke",
            "Parameters": {
              "FunctionName": "process-file",
              "Payload.$": "$"
            },
            "Retry": [
              {
                "ErrorEquals": ["Lambda.TooManyRequestsException"],
                "IntervalSeconds": 2,
                "MaxAttempts": 3,
                "BackoffRate": 2
              }
            ],
            "End": true
          }
        }
      },
      "Next": "Notify"
    },
    "Notify": {
      "Type": "Task",
      "Resource": "arn:aws:states:::sns:publish",
      "Parameters": {
        "TopicArn": "arn:aws:sns:ap-northeast-1:123456789012:batch-complete",
        "Message": "Batch processing complete"
      },
      "End": true
    }
  }
}
```

### 패턴 2 — 사람 승인 (Human Approval)

`.waitForTaskToken`으로 외부 승인을 기다립니다.

```json
{
  "StartAt": "RequestApproval",
  "States": {
    "RequestApproval": {
      "Type": "Task",
      "Resource": "arn:aws:states:::lambda:invoke.waitForTaskToken",
      "Parameters": {
        "FunctionName": "send-approval-email",
        "Payload": {
          "taskToken.$": "$$.Task.Token",
          "executionId.$": "$$.Execution.Name",
          "input.$": "$"
        }
      },
      "TimeoutSeconds": 86400,
      "Catch": [
        {
          "ErrorEquals": ["States.Timeout"],
          "Next": "ApprovalTimeout"
        }
      ],
      "Next": "CheckApproval"
    },
    "CheckApproval": {
      "Type": "Choice",
      "Choices": [
        {
          "Variable": "$.approved",
          "BooleanEquals": true,
          "Next": "Deploy"
        }
      ],
      "Default": "Rejected"
    },
    "Deploy": {
      "Type": "Task",
      "Resource": "arn:aws:states:::ecs:runTask.sync",
      "Parameters": {
        "Cluster": "prod-cluster",
        "TaskDefinition": "deploy-task",
        "LaunchType": "FARGATE",
        "NetworkConfiguration": {
          "AwsvpcConfiguration": {
            "Subnets": ["subnet-xxxxxxxx"],
            "SecurityGroups": ["sg-xxxxxxxx"]
          }
        }
      },
      "End": true
    },
    "Rejected":      { "Type": "Fail", "Error": "Rejected", "Cause": "Approval denied" },
    "ApprovalTimeout": { "Type": "Fail", "Error": "Timeout", "Cause": "No response within 24h" }
  }
}
```

```python
# 승인 Lambda에서 콜백 전송
import boto3

def send_callback(task_token: str, approved: bool):
    sf = boto3.client('stepfunctions')
    if approved:
        sf.send_task_success(
            taskToken=task_token,
            output='{"approved": true}'
        )
    else:
        # 거절도 성공 콜백으로 보내 CheckApproval의 Default(Rejected Fail 상태)로 보냄
        # send_task_failure를 쓰면 Catch에 그 오류 이름이 없어 승인 Task에서 바로 실패하고 Rejected 상태를 거치지 않음
        sf.send_task_success(
            taskToken=task_token,
            output='{"approved": false}'
        )
```

### 패턴 3 — Step Functions → Step Functions (중첩 실행)

```json
{
  "Type": "Task",
  "Resource": "arn:aws:states:::states:startExecution.sync",
  "Parameters": {
    "StateMachineArn": "arn:aws:states:ap-northeast-1:123456789012:stateMachine:SubWorkflow",
    "Input": {
      "orderId.$": "$.orderId"
    }
  },
  "ResultPath": "$.subResult",
  "Next": "NextState"
}
```

[⬆ 목차로 돌아가기](#목차)

---

## 11. CDK / Terraform

### AWS CDK (TypeScript)

```bash
npm install aws-cdk-lib constructs
```

```typescript
import * as cdk from 'aws-cdk-lib';
import * as logs from 'aws-cdk-lib/aws-logs';
import * as sfn from 'aws-cdk-lib/aws-stepfunctions';
import * as tasks from 'aws-cdk-lib/aws-stepfunctions-tasks';
import * as lambda from 'aws-cdk-lib/aws-lambda';

// Lambda Task
const processTask = new tasks.LambdaInvoke(this, 'ProcessTask', {
  lambdaFunction: myLambda,
  outputPath: '$.Payload',
  retryOnServiceExceptions: true,
});

// Choice
const choice = new sfn.Choice(this, 'CheckStatus')
  .when(sfn.Condition.stringEquals('$.status', 'approved'), deployTask)
  .otherwise(rejectTask);

// 오류 처리
processTask.addRetry({
  errors: ['Lambda.TooManyRequestsException'],
  interval: cdk.Duration.seconds(2),
  maxAttempts: 3,
  backoffRate: 2,
});

processTask.addCatch(errorHandler, {
  errors: ['States.ALL'],
  resultPath: '$.error',
});

// State Machine 정의
const stateMachine = new sfn.StateMachine(this, 'MyStateMachine', {
  definitionBody: sfn.DefinitionBody.fromChainable(processTask.next(choice)),
  timeout: cdk.Duration.hours(1),
  tracingEnabled: true,   // X-Ray
  logs: {
    destination: new logs.LogGroup(this, 'SfnLogs'),
    level: sfn.LogLevel.ALL,
  },
});
```

### Terraform

```hcl
# aws_lambda_function.processor와 aws_cloudwatch_log_group.sfn은 따로 정의해야 함
resource "aws_sfn_state_machine" "my_machine" {
  name     = "my-state-machine"
  role_arn = aws_iam_role.sfn_role.arn
  # 로그 권한 정책이 붙기 전에 만들면 생성이 실패할 수 있음
  depends_on = [aws_iam_role_policy.sfn_role]

  definition = jsonencode({
    Comment = "My workflow"
    StartAt = "ProcessTask"
    States = {
      ProcessTask = {
        Type     = "Task"
        Resource = "arn:aws:states:::lambda:invoke"
        Parameters = {
          FunctionName = aws_lambda_function.processor.arn
          "Payload.$"  = "$"
        }
        Retry = [{
          ErrorEquals  = ["Lambda.TooManyRequestsException"]
          IntervalSeconds = 2
          MaxAttempts  = 3
          BackoffRate  = 2
        }]
        End = true
      }
    }
  })

  logging_configuration {
    log_destination        = "${aws_cloudwatch_log_group.sfn.arn}:*"
    include_execution_data = true
    level                  = "ALL"
  }

  tracing_configuration {
    enabled = true
  }
}

resource "aws_iam_role" "sfn_role" {
  name = "sfn-execution-role"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Service = "states.amazonaws.com" }
      Action    = "sts:AssumeRole"
    }]
  })
}

# 실행 Role 권한: Lambda 호출, 로그 전달, X-Ray
resource "aws_iam_role_policy" "sfn_role" {
  role = aws_iam_role.sfn_role.id
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect   = "Allow"
        Action   = ["lambda:InvokeFunction"]
        Resource = [aws_lambda_function.processor.arn, "${aws_lambda_function.processor.arn}:*"]
      },
      {
        Effect = "Allow"
        Action = [
          "logs:CreateLogDelivery", "logs:CreateLogStream", "logs:GetLogDelivery", "logs:UpdateLogDelivery",
          "logs:DeleteLogDelivery", "logs:ListLogDeliveries", "logs:PutResourcePolicy",
          "logs:DescribeResourcePolicies", "logs:DescribeLogGroups", "logs:PutLogEvents"
        ]
        Resource = "*"
      },
      {
        Effect   = "Allow"
        Action   = ["xray:PutTraceSegments", "xray:PutTelemetryRecords", "xray:GetSamplingRules", "xray:GetSamplingTargets"]
        Resource = "*"
      }
    ]
  })
}
```

🔵 로그 전달 권한 목록은 [Logging using CloudWatch Logs](https://docs.aws.amazon.com/step-functions/latest/dg/cw-logs.html), 나머지는 상태 머신이 부르는 서비스에 맞춰 더합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 12. 로컬 테스트

### Step Functions Local (Docker)

AWS 비용 없이 로컬에서 State Machine을 실행합니다.

🟡 AWS 문서 기준 Step Functions Local은 기능 동등성을 제공하지 않으며 지원되지 않습니다(unsupported). 배포 전 단위 시험에는 TestState API를 우선 검토합니다. 새 기능일수록 Local에서 동작하지 않을 수 있으므로, Local에서 실패하면 TestState API나 실제 계정에서 다시 확인합니다.

```bash
# Docker로 실행
docker run -p 8083:8083 \
  -e AWS_DEFAULT_REGION=ap-northeast-1 \
  -e AWS_ACCESS_KEY_ID=local \
  -e AWS_SECRET_ACCESS_KEY=local \
  amazon/aws-stepfunctions-local
```

```bash
# 로컬 State Machine 생성
aws stepfunctions create-state-machine \
  --endpoint-url http://localhost:8083 \
  --name "TestMachine" \
  --definition file://my_state_machine.json \
  --role-arn "arn:aws:iam::123456789012:role/DummyRole"

# 실행
aws stepfunctions start-execution \
  --endpoint-url http://localhost:8083 \
  --state-machine-arn "arn:aws:states:ap-northeast-1:123456789012:stateMachine:TestMachine" \
  --name "exec-1" \
  --input '{"orderId": "ORD-001"}'

# 실행 결과 확인
aws stepfunctions describe-execution \
  --endpoint-url http://localhost:8083 \
  --execution-arn "arn:aws:states:ap-northeast-1:123456789012:execution:TestMachine:exec-1"
```

### Lambda Mock 연동

Step Functions Local에서 Lambda를 Mock으로 대체합니다. 아래 내용을 `MockConfigFile.json`으로 저장합니다(JSON은 주석을 허용하지 않음).

```json
{
  "StateMachines": {
    "TestMachine": {
      "TestCases": {
        "HappyPath": { "ProcessTask": "MockedProcessSuccess" },
        "ErrorPath": { "ProcessTask": "MockedProcessError" }
      }
    }
  },
  "MockedResponses": {
    "MockedProcessSuccess": {
      "0": {
        "Return": {
          "StatusCode": 200,
          "Payload": { "result": "success" }
        }
      }
    },
    "MockedProcessError": {
      "0": {
        "Throw": {
          "Error": "Lambda.ServiceException",
          "Cause": "Service unavailable"
        }
      }
    }
  }
}
```

```bash
# Mock 설정 파일과 함께 실행 (앞 컨테이너를 먼저 중지. 새 컨테이너에는 상태 머신이 없으므로 create-state-machine을 다시 실행)
docker run -p 8083:8083 \
  -e AWS_DEFAULT_REGION=ap-northeast-1 \
  -e AWS_ACCESS_KEY_ID=local \
  -e AWS_SECRET_ACCESS_KEY=local \
  -e SFN_MOCK_CONFIG=/MockConfigFile.json \
  -v "$(pwd)/MockConfigFile.json:/MockConfigFile.json" \
  amazon/aws-stepfunctions-local

# Mock 테스트 케이스 실행
aws stepfunctions start-execution \
  --endpoint-url http://localhost:8083 \
  --state-machine-arn "arn:aws:states:ap-northeast-1:123456789012:stateMachine:TestMachine#HappyPath" \
  --input '{}'
```

### ASL 문법 검증 (AWS CLI)

```bash
# AWS CLI로 정의 유효성 검사 (실제 배포 없이)
aws stepfunctions validate-state-machine-definition \
  --definition file://my_state_machine.json
```

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- AWS Step Functions Documentation: [docs.aws.amazon.com](https://docs.aws.amazon.com/step-functions/latest/dg/welcome.html) — ★★★☆☆
- AWS Step Functions Developer Guide: [State Machine Concepts](https://docs.aws.amazon.com/step-functions/latest/dg/concepts-amazon-states-language.html) — ★★★☆☆
- AWS Step Functions 요금: [aws.amazon.com/step-functions/pricing](https://aws.amazon.com/step-functions/pricing/) — ★★★☆☆
- Inline Map 상태: [Using Map state in Inline mode](https://docs.aws.amazon.com/step-functions/latest/dg/state-map-inline.html) — ★★★☆☆
- Step Functions Local mock 설정: [Using mocked service integrations](https://docs.aws.amazon.com/step-functions/latest/dg/sfn-local-test-sm-exec.html) — ★★★☆☆

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-04-27

**마지막 업데이트**: 2026-12-22

© 2026 siasia86. Licensed under CC BY 4.0.
