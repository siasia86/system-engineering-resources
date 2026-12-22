# SpannerCG 설치
<!-- reference: _reference/spannercg_official_notes.md -->

처음 쓰는 사람이 SpannerCG를 설치해 AI 코딩 도구에서 코드 질문 한 번을 성공시킬 때까지 따라 하는 문서입니다. 개념은 [SpannerCG 개념](spannercg_concepts.md), 운영은 [SpannerCG 가이드](spannercg_guide.md)를 봅니다.

> 이 문서의 명령은 공식 README·codelab·v0.1.19 소스를 대조해 썼고 **실행해 확인하지 않았습니다**(확인일 2026-12-22). 처음에는 버려도 되는 환경과 공개 저장소로 시험합니다.

## 목차

| 단계 | 섹션                                                                                                                                                                                                      |
|------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 준비 | [1. 경로 고르기](#1-경로-고르기) / [2. 준비물](#2-준비물) / [3. CLI 설치](#3-cli-설치)                                                                                                                    |
| 설치 | [4. 경로 A: 로컬 Spanner Omni](#4-경로-a-로컬-spanner-omni) / [5. 경로 B: Cloud Spanner 새로 만들기](#5-경로-b-cloud-spanner-새로-만들기) / [6. 경로 C: 팀 인스턴스에 접속](#6-경로-c-팀-인스턴스에-접속) |
| 연결 | [7. AI 도구 연결](#7-ai-도구-연결) / [8. 확인](#8-확인)                                                                                                                                                   |
| 정리 | [9. 문제 해결](#9-문제-해결) / [10. 제거와 과금 중지](#10-제거와-과금-중지)                                                                                                                               |

---

## 1. 경로 고르기

| 경로 | 상황                                | 비용                | 필요한 것                        |
|------|-------------------------------------|---------------------|----------------------------------|
| A    | 혼자 시험해 보기                    | 없음(라이선스 조건) | Docker                           |
| B    | 팀이 함께 쓸 인스턴스를 처음 만들기 | Spanner 과금        | Google Cloud project, billing    |
| C    | 팀이 이미 만든 인스턴스를 읽기만    | 추가 인스턴스 없음  | project·instance 이름, 읽기 역할 |

- 경로 A의 Spanner Omni Developer edition은 **개인 용도의 비운영·비상업** 사용에 무료입니다. 회사 업무에 쓰기 전에 [Omni edition 조건](https://docs.cloud.google.com/spanner-omni/editions-overview)을 확인합니다.
- 경로 B는 켜 두는 동안 과금됩니다. [5절의 비용](#비용)을 먼저 읽습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 2. 준비물

| 항목    | A(Omni)                                           | B(Cloud)                   | C(접속)       |
|---------|---------------------------------------------------|----------------------------|---------------|
| Node.js | 22.16 이상의 22.x 또는 24 이상                    | 같음                       | 같음          |
| Git     | 필요                                              | 필요                       | 필요          |
| gcloud  | 불필요                                            | 필요                       | 필요          |
| Docker  | 필요(Linux x86_64 또는 Apple Silicon macOS 14.7+) | 불필요                     | 불필요        |
| 자원    | RAM 4GB 이상(권장 16GB), 여유 디스크              | -                          | -             |
| 권한    | 로컬 Docker 실행                                  | Spanner 생성 권한, billing | 인스턴스 읽기 |

```bash
node --version     # v22.16.0 이상 또는 v24 이상
git --version
docker --version   # 경로 A
gcloud --version   # 경로 B, C
```

[⬆ 목차로 돌아가기](#목차)

---

## 3. CLI 설치

```bash
# 판을 고정해 설치
npm install -g @google-cloud/spannercg@0.1.19
spannercg --version
```

- 팀은 모두 같은 판을 씁니다. 게시하는 쪽과 읽는 쪽의 판이 크게 다르면 저장 구조가 맞지 않을 수 있습니다.
- `spannercg`(범위 없는 이름)는 옛 패키지입니다. 반드시 `@google-cloud/spannercg`를 설치합니다.
- `npm install -g`가 권한 오류를 내면 `sudo`를 붙이지 말고 [nvm](https://github.com/nvm-sh/nvm) 같은 사용자 영역 Node.js를 씁니다.
- 7절에서 plugin 방식을 쓰는 개발자는 전역 설치 없이 `npx`로도 됩니다.

[⬆ 목차로 돌아가기](#목차)

---

## 4. 경로 A: 로컬 Spanner Omni

### 컨테이너 실행

```bash
docker run -d --name spannercg-omni --network host --cpus=4 -v spannercg-omni:/spanner \
  us-docker.pkg.dev/spanner-omni/images/spanner-omni:2026.r4-lts.1 start-single-server

docker ps --filter name=spannercg-omni
```

| 옵션              | 이유                                                               |
|-------------------|--------------------------------------------------------------------|
| `--network host`  | Omni가 `127.0.0.1:15000`에만 열리므로 `-p` 포트 연결로는 닿지 않음 |
| `--cpus=4`        | vCPU당 RAM 4GB 권장. 메모리가 부족하면 `--cpus=2`                  |
| `-v ...:/spanner` | 빼면 컨테이너를 다시 만들 때 색인이 사라짐                         |

macOS의 Docker Desktop은 4.34 이상에서 host networking을 켜야 합니다.

### 설정과 색인

```bash
# 로컬 backend 설정 (옵션을 주면 agent 연결은 묻지 않음, 7절에서 연결)
spannercg setup --backend omni

# 색인할 저장소에서
cd <REPO_DIR>
spannercg census          # 색인 대상과 제외 권장 확인
spannercg index           # 대화형이면 원본 저장 여부를 물음
```

- 혼자 로컬에서 쓰면 원본 저장이 필요 없습니다. 로컬 clone의 파일을 직접 읽기 때문입니다.
- 다른 폴더에서 이 저장소를 묻고 원본까지 받으려면 `spannercg index --store-source`로 색인합니다.
- `index`는 `spannercg.json`을 만들고 `.spannercg/` 작업 폴더를 씁니다. 공개 저장소의 시험 clone이 아니면 commit 대상인지 확인합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 5. 경로 B: Cloud Spanner 새로 만들기

### 비용

Enterprise edition, `us-central1`, 약정 없는 가격입니다(2026-12-22 확인). 월 값은 730시간으로 계산한 참고치입니다.

| 구성                                      | compute 시간당 | 월 compute(계산값) |
|-------------------------------------------|----------------|--------------------|
| 100 processing unit(시험용, codelab 방식) | $0.123         | 약 $90             |
| 1 node(`setup` 기본의 최소)               | $1.23          | 약 $900            |
| 3 node(`setup` 기본의 최대)               | $3.69          | 약 $2,700          |

- storage(SSD 약 $0.30/GiB·월)와 백업이 따로 붙습니다. 최신 값은 [가격표](https://cloud.google.com/spanner/pricing)를 봅니다.
- 새 인스턴스는 **기본 백업 일정이 켜져** DB마다 하루 한 번 full backup을 7일 보관합니다.
- 처음이라면 [무료 체험 인스턴스](https://docs.cloud.google.com/spanner/docs/free-trial-instance)(90일, 10GB, DB 5개)도 Spanner Graph를 지원합니다. SpannerCG와 함께 동작하는지는 확인하지 않았습니다.

### 로그인과 API

```bash
# 두 로그인이 모두 필요
gcloud auth login
gcloud auth application-default login

gcloud config set project <PROJECT_ID>
gcloud services enable spanner.googleapis.com
```

필요한 역할: 인스턴스 생성은 `roles/spanner.admin`, API 활성화는 `roles/serviceusage.serviceUsageAdmin`, 색인은 `roles/spanner.databaseAdmin`입니다.

### 인스턴스 만들기

**방법 1. 작은 시험 인스턴스를 직접 만들기(권장)**

```bash
gcloud spanner instances create <INSTANCE_ID> \
  --config=regional-us-central1 \
  --description="spannercg trial" \
  --edition=ENTERPRISE \
  --processing-units=100 \
  --default-backup-schedule-type=NONE

# 만든 인스턴스를 SpannerCG에 연결하고 catalog DB를 준비
spannercg setup --provision --project <PROJECT_ID> --instance <INSTANCE_ID>
```

`--provision`을 빼면 `setup`이 읽기 전용 접속(connect)으로 동작해 catalog DB를 만들지 않습니다.

`--default-backup-schedule-type=NONE`은 시험용 설정입니다. 색인은 원본에서 다시 만들 수 있으므로 백업이 꼭 필요하지 않지만, 운영 정책에 맞춰 정합니다.

**방법 2. `setup` wizard에 맡기기**

```bash
spannercg setup
```

wizard의 권장 선택은 `spanner-code-knowledge`라는 Enterprise 인스턴스를 **1~3 node autoscaling**으로 만듭니다. 위 표의 1 node 이상 비용이 바로 발생합니다.

### 색인

```bash
cd <REPO_DIR>
spannercg census
spannercg index
```

`index`가 저장소 ID를 확인받고 원본 저장 여부를 묻습니다. 원본 저장을 고르기 전에 [저장 데이터](spannercg_concepts.md#6-저장-데이터와-접근-권한)를 확인합니다. 팀에 공유하려면 생성된 `spannercg.json`을 commit합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 6. 경로 C: 팀 인스턴스에 접속

플랫폼 팀에서 project ID, instance ID, (기본값이 아니면) catalog DB 이름을 받고, 인스턴스의 `roles/spanner.databaseReader`를 부여받습니다.

```bash
gcloud auth login
gcloud auth application-default login

spannercg connect --project <PROJECT_ID> --instance <INSTANCE_ID>
# catalog DB 이름이 codegraph-registry가 아니면: --registry-db <REGISTRY_DB>

spannercg repos    # 게시된 저장소 목록이 나오면 성공
```

접속 정보는 `~/.config/spannercg/config.json`에 저장됩니다. 자격증명은 gcloud에 남고 이 파일에는 좌표만 들어갑니다.

[⬆ 목차로 돌아가기](#목차)

---

## 7. AI 도구 연결

**plugin**과 **`spannercg install`** 가운데 하나만 씁니다. 둘 다 하면 MCP 서버가 두 개 뜹니다.

### 방법 1. plugin

```bash
# Claude Code
claude plugin marketplace add cloudspannerecosystem/spannercg
claude plugin install spannercg@spannercg

# Codex
codex plugin marketplace add cloudspannerecosystem/spannercg
codex plugin add spannercg@spannercg

# Antigravity
agy plugin install https://github.com/cloudspannerecosystem/spannercg/plugin
```

plugin은 MCP 서버(`npx -y @google-cloud/spannercg@0.1.19 serve --mcp`)와 skill·규칙을 함께 넣습니다. sandbox에서 도구를 돌리는 Codex는 먼저 터미널에서 `npx -y @google-cloud/spannercg@0.1.19 connect`를 실행합니다.

### 방법 2. 설치기

설치기는 Claude Code에 다음 네 가지를 씁니다. 무엇이 바뀌는지 알고 고릅니다.

| 바뀌는 것               | 내용                                                   | 끄는 방법                                    |
|-------------------------|--------------------------------------------------------|----------------------------------------------|
| MCP 서버 항목           | global `~/.claude.json`, local `./.mcp.json`           | 설치하지 않음                                |
| 도구 자동 허용          | `settings.json`에 `mcp__spannercg__*`                  | `--no-permissions`                           |
| `UserPromptSubmit` hook | 구조 질문에 `spannercg prompt-hook`이 문맥을 자동 삽입 | 질문에 No, 또는 `SPANNERCG_NO_PROMPT_HOOK=1` |
| `CLAUDE.md` 안내 구간   | `<!-- SPANNERCG_START -->` 블록                        | `spannercg uninstall`                        |

```bash
# 현재 프로젝트에만, 자동 허용 없이. hook 질문에는 직접 답함
cd <REPO_DIR>
spannercg install --target claude --location local --no-permissions

# 파일을 건드리지 않고 설정 예시만 출력해 직접 붙여 넣기
spannercg install --print-config claude
```

`--yes`는 질문 없이 자동 허용과 hook을 모두 켜므로 처음 설치에는 쓰지 않습니다. 직접 설정할 때의 MCP 항목은 다음과 같습니다.

```json
{
  "mcpServers": {
    "spannercg": {
      "type": "stdio",
      "command": "spannercg",
      "args": ["serve", "--mcp"]
    }
  }
}
```

`--location local`은 저장소 안에 `.mcp.json`과 `.claude/` 파일을 만듭니다. commit 대상인지 확인합니다. 설정을 바꾼 뒤에는 AI 도구 세션을 다시 시작합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 8. 확인

순서대로 확인하면 어디서 막혔는지 알 수 있습니다.

```bash
# 1) 인스턴스에 닿는가
spannercg repos

# 2) 그래프가 답하는가
spannercg explore "how does the request reach the database"
```

3) AI 도구를 색인한 저장소에서 열고 흐름을 묻습니다. 도구 호출에 `spannercg_explore`가 보이면 성공입니다. Claude Code에서는 `/mcp`에 서버가 연결로 나옵니다. 처음에 쓰지 않으면 "use spannercg"라고 한 번 말합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 9. 문제 해결

| 증상                                              | 조치                                                               |
|---------------------------------------------------|--------------------------------------------------------------------|
| `No Google Cloud credentials found`               | `gcloud auth login`과 `gcloud auth application-default login` 실행 |
| `This account cannot access Spanner instance`     | 인스턴스 역할 확인(읽기 `databaseReader`, 게시 `databaseUser`)     |
| `requires Enterprise`                             | Standard 인스턴스는 쓸 수 없음. Enterprise 인스턴스를 고름         |
| `Could not connect to local Spanner Omni`         | `docker ps` 확인, `docker start spannercg-omni`                    |
| 컨테이너를 다시 만든 뒤 `Database "…" is missing` | `-v` 없이 만든 경우. `setup --backend omni`와 `index`를 다시 실행  |
| `already has remote codebase knowledge`           | 갱신은 `spannercg sync`, 새로 만들기는 `drop-repo` 뒤 `index`      |
| agent가 도구를 부르지 않음                        | 세션 재시작, `spannercg install` 설정 상태나 plugin 활성화 확인    |
| `stale lock`                                      | 다른 색인이 없는지 확인한 뒤 `spannercg unlock`                    |

[⬆ 목차로 돌아가기](#목차)

---

## 10. 제거와 과금 중지

### 도구 설정 제거

```bash
cd <REPO_DIR> && spannercg uninit            # 프로젝트의 .spannercg/와 Git hook 제거
spannercg uninstall --keep-cli               # agent 설정만 제거
npm uninstall -g @google-cloud/spannercg     # CLI 제거

# plugin으로 설치했다면
claude plugin uninstall spannercg@spannercg
```

### 로컬 Omni 제거

```bash
docker rm -f spannercg-omni
docker volume rm spannercg-omni              # 색인 데이터가 지워짐
```

### Cloud Spanner 과금 중지

`drop-repo`는 저장소 하나의 DB를 지울 뿐이며 **인스턴스 compute 과금은 계속됩니다**. 과금을 멈추려면 인스턴스를 지웁니다. 되돌릴 수 없으므로 project와 instance 이름을 다시 확인하고, 다른 DB가 함께 있는 인스턴스는 지우지 않습니다.

```bash
# 남은 DB와 백업 확인
gcloud spanner databases list --instance=<INSTANCE_ID>
gcloud spanner backups list --instance=<INSTANCE_ID>

# 백업이 있으면 먼저 하나씩 삭제
gcloud spanner backups delete <BACKUP_ID> --instance=<INSTANCE_ID>

gcloud spanner instances delete <INSTANCE_ID>
```

Terraform으로 만들었다면 삭제 방지가 켜져 있습니다. `deletion_protection = false`를 적용한 뒤 `terraform destroy`로 지웁니다.

[⬆ 목차로 돌아가기](#목차)

---

## 관련 문서

- [SpannerCG 개념](spannercg_concepts.md)
- [SpannerCG 가이드](spannercg_guide.md)
- [MCP 프로토콜 가이드](../mcp_protocol_guide.md)

---

## 참고 자료

- README 시작하기: [github.com/cloudspannerecosystem/spannercg](https://github.com/cloudspannerecosystem/spannercg#get-started) — ★★★☆☆
- Codelab: [codelabs.developers.google.com](https://codelabs.developers.google.com/spannercg-code-graphs-ai-agents) — ★★★☆☆
- Spanner 인스턴스 만들기: [docs.cloud.google.com](https://docs.cloud.google.com/spanner/docs/create-manage-instances) — ★★☆☆☆
- Spanner 백업: [docs.cloud.google.com](https://docs.cloud.google.com/spanner/docs/backup) — ★★☆☆☆
- Spanner Omni 설정: [docs.cloud.google.com](https://docs.cloud.google.com/spanner-omni/setup) — ★★★☆☆

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-12-22

**마지막 업데이트**: 2026-12-22

© 2026 siasia86. Licensed under CC BY 4.0.
