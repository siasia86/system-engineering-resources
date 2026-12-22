# SpannerCG 개념
<!-- reference: _reference/spannercg_official_notes.md -->

SpannerCG(Spanner Code Graph)는 저장소의 코드를 심볼과 호출 관계의 그래프로 만들어 Google Cloud Spanner에 저장하고, AI 코딩 도구가 MCP(Model Context Protocol)로 조회하게 하는 Google의 오픈소스 도구입니다. 설치는 [SpannerCG 설치](spannercg_install.md), 운영과 도입 판단은 [SpannerCG 가이드](spannercg_guide.md)를 봅니다.

## 목차

| 단계 | 섹션                                                                                  |
|------|---------------------------------------------------------------------------------------|
| 기본 | [1. 개요](#1-개요) / [2. 이름이 비슷한 것과 구분](#2-이름이-비슷한-것과-구분)         |
| 구조 | [3. 전체 구조](#3-전체-구조) / [4. 코드 그래프](#4-코드-그래프)                       |
| 동작 | [5. MCP 도구](#5-mcp-도구) / [6. 저장 데이터와 접근 권한](#6-저장-데이터와-접근-권한) |
| 참고 | [7. 한계](#7-한계) / [8. 용어 정리](#8-용어-정리) / [9. 관련 문서](#9-관련-문서)      |

---

## 1. 개요

AI 코딩 도구는 코드를 이해하려고 검색과 파일 읽기를 여러 번 반복합니다. 저장소가 크면 그만큼 token과 시간이 늘고, 복제(clone)하지 않은 다른 저장소의 코드는 아예 보지 못합니다. SpannerCG는 코드 관계를 미리 색인해 두고 질문 한 번에 관련 심볼·호출 경로·영향 범위를 돌려주는 방식으로 이를 줄입니다.

| 항목           | 내용                                                                                       |
|----------------|--------------------------------------------------------------------------------------------|
| 공개           | 2026-12-19 Google Cloud 블로그에서 소개                                                    |
| 코드           | [cloudspannerecosystem/spannercg](https://github.com/cloudspannerecosystem/spannercg), MIT |
| 배포           | npm `@google-cloud/spannercg`, 확인 시점 최신 0.1.19                                       |
| 뿌리           | [colbymchenry/codegraph](https://github.com/colbymchenry/codegraph)에서 파생               |
| 저장 위치      | Cloud Spanner(팀 공유) 또는 Spanner Omni(PC 한 대의 컨테이너)                              |
| 지원 도구      | Claude Code, Codex, Antigravity, Gemini CLI, Cursor, Kiro, opencode 등                     |
| 제품 지원 상태 | GA·preview·공식 지원 여부를 공개 자료에서 확인하지 못했습니다                              |

> 판 번호가 0.x이고 공개된 지 얼마 되지 않았습니다. 명령과 저장 구조가 바뀔 수 있으므로 판을 고정해서 씁니다.

[⬆ 목차로 돌아가기](#목차)

---

## 2. 이름이 비슷한 것과 구분

Google의 Spanner MCP에는 서로 다른 것이 있습니다. "Spanner MCP"라고만 하면 대개 관리형 서버를 가리키므로 구분해서 씁니다.

| 항목      | SpannerCG                              | Spanner remote MCP 서버                                |
|-----------|----------------------------------------|--------------------------------------------------------|
| 하는 일   | 코드 그래프를 만들고 코드 질문에 답함  | Spanner 인스턴스·DB를 조회하고 관리함                  |
| 실행 위치 | 개발자 PC의 로컬 프로세스(stdio)       | Google이 운영하는 `https://spanner.googleapis.com/mcp` |
| 설치      | npm 패키지 또는 도구 plugin            | 설치 없음. Spanner API를 켜면 사용 가능                |
| 인증      | gcloud 로그인(ADC)                     | OAuth 2.0 + IAM                                        |
| 데이터    | 색인한 코드의 심볼·관계(선택하면 원본) | 사용자의 업무 DB                                       |
| 주 사용자 | 코드를 읽고 고치는 개발자·agent        | DB를 다루는 개발자·DBA·agent                           |

관리형 서버는 `execute_sql`, `create_database` 같은 DB 도구를 제공하며 코드 그래프를 만들지 않습니다. 자세한 내용은 [Spanner remote MCP 서버 문서](https://docs.cloud.google.com/spanner/docs/use-spanner-mcp)를 봅니다.

[⬆ 목차로 돌아가기](#목차)

---

## 3. 전체 구조

```text
+---- Platform team / CI ----+              +------------ Cloud Spanner instance -------------+
| repository checkout        |              |                                                 |
| spannercg index / sync     | ── write ──▶ |  codegraph-registry   (repo list, symbol links) |
| (tree-sitter + SCIP)       |              |  cg-<repo-a>          (nodes, edges, files)     |
+----------------------------+              |  cg-<repo-b>          (nodes, edges, files)     |
                                            +-------------------------------------------------+
                                                                    │
                                                                  read
                                                                    │
+------------------------------- Developer PC -----------------------------------------------+
| AI agent (Claude Code, Codex, ...) ◀── MCP (stdio) ──▶ spannercg serve --mcp               |
+--------------------------------------------------------------------------------------------+
```

역할은 둘로 나뉩니다.

| 역할      | 하는 일                              | 주 명령                                         |
|-----------|--------------------------------------|-------------------------------------------------|
| 플랫폼 팀 | 인스턴스를 만들고 저장소를 색인·갱신 | `setup`, `census`, `index`, `sync`, `drop-repo` |
| 개발자    | 게시된 그래프를 읽기만 함            | `connect`, `repos`, `explore`                   |

- 인스턴스 하나에 catalog DB 하나와 저장소마다 graph DB 하나가 생깁니다.
- 저장소에 commit하는 파일은 `spannercg.json`(저장소 ID와 제외 pattern)뿐입니다. project·instance 이름은 각 PC의 `~/.config/spannercg/config.json`이나 CI 환경 변수에 둡니다.
- 혼자 쓸 때는 Spanner Omni 컨테이너에 색인과 조회를 모두 둘 수 있습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 4. 코드 그래프

```text
  [handlePayment]
        │ calls
        v
  [PaymentService.charge] ── implements ──▶ [Charger]
        │ calls
        v
  [LedgerRepository.write]
```

- **Node**: 파일, class, function, method 같은 심볼
- **Edge**: 심볼 사이의 관계. `contains`, `calls`, `imports`, `exports`, `extends`, `implements`, `references`, `type_of`, `returns`, `instantiates`, `overrides`, `decorates`
- **파싱**: tree-sitter로 구조를 뽑고 파일을 넘나드는 참조를 해석합니다.
- **SCIP**: compiler가 만든 색인 파일을 `--scip`으로 넣으면 참조가 정확해집니다. 지원 언어는 TypeScript/JavaScript, Python, Java, Kotlin, C#, Go, Rust, Ruby, C/C++입니다. 넣지 않으면 이름을 맞춰 추정하므로 틀릴 수 있습니다.

Spanner에서는 `nodes`·`edges` 테이블 위에 property graph(`cg_graph`)와 전문 검색 색인을 만듭니다. 이 두 기능 때문에 **Enterprise edition 이상**이 필요합니다.

```bash
# 그래프를 직접 조회해 볼 때 (graph DB에 대해 실행, 읽기만 함)
gcloud spanner databases execute-sql <GRAPH_DB> --instance=<INSTANCE_ID> \
  --sql="SELECT kind, COUNT(*) AS n FROM nodes GROUP BY kind ORDER BY n DESC"
```

[⬆ 목차로 돌아가기](#목차)

---

## 5. MCP 도구

MCP 서버는 `spannercg serve --mcp`이며 표준 입출력(stdio)으로 통신합니다. agent에게 보이는 도구는 기본적으로 적습니다.

| 도구                   | 기본 노출          | 하는 일                                                      |
|------------------------|--------------------|--------------------------------------------------------------|
| `spannercg_explore`    | 예                 | 질문이나 심볼 이름을 받아 관련 코드·호출 경로·의존 대상 반환 |
| `spannercg_list_repos` | 공유 인스턴스일 때 | 인스턴스에 게시된 저장소 목록                                |
| `spannercg_node`       | 아니오             | 심볼 하나의 원본과 caller·callee                             |
| `spannercg_search`     | 아니오             | 심볼 검색                                                    |
| 그 밖                  | 아니오             | `callers`, `callees`, `impact`, `files`, `status`            |

숨긴 도구는 환경 변수 `SPANNERCG_MCP_TOOLS=explore,node,search`처럼 켭니다. CLI의 `query`, `node`, `callers`, `callees`, `impact`, `affected`는 MCP 설정과 관계없이 쓸 수 있습니다.

```bash
# agent 없이 터미널에서 같은 조회
spannercg explore "how does a payment request reach the database"
spannercg impact ReservationService.release
```

[⬆ 목차로 돌아가기](#목차)

---

## 6. 저장 데이터와 접근 권한

### Spanner에 올라가는 것

| 데이터                                           | 원본 저장 끔(기본) | 원본 저장 켬 |
|--------------------------------------------------|--------------------|--------------|
| 파일 경로, hash, 언어                            | 올라감             | 올라감       |
| 심볼 이름, signature, docstring, decorator, 관계 | 올라감             | 올라감       |
| 파일 본문 전체                                   | 올라가지 않음      | 올라감       |

- 원본 저장은 `--store-source` 옵션이나 `spannercg.json`의 `storeSource`로 켭니다. 첫 색인을 대화형으로 하면 물어봅니다.
- 끈 상태에서 clone한 저장소를 물으면 agent가 로컬 파일에서 원본을 읽습니다. clone하지 않은 저장소를 물으면 signature·위치·호출 관계만 받습니다.
- 색인 대상에는 코드뿐 아니라 `.yaml`, `.properties`, `.xml`, `.tf`, `.tfvars`도 있습니다. Spring 설정은 그래프 node에 키만 넣지만, 원본 저장을 켜면 **값이 들어 있는 파일 본문이 그대로 올라갑니다**.
- 원본을 끄더라도 docstring과 signature의 기본값에 적힌 민감한 값은 올라갈 수 있습니다.

### 누가 읽을 수 있는가

공식 Terraform 템플릿은 개발자에게 인스턴스 단위 `roles/spanner.databaseReader`를 줍니다. 이 경우 **그 인스턴스의 모든 저장소 그래프를 누구나 읽습니다**. 저장소 접근 권한(Git)과 그래프 읽기 권한은 따로 관리되므로, 접근 범위가 다른 저장소는 인스턴스를 나누는 것을 검토합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 7. 한계

| 항목             | 내용                                                                                         |
|------------------|----------------------------------------------------------------------------------------------|
| 최신성           | 그래프는 마지막으로 게시한 내용입니다. 작업 중인 변경은 공유 그래프에 없습니다               |
| 정확도           | SCIP 없이 색인하면 동명 심볼을 잘못 연결할 수 있습니다                                       |
| 효과 수치        | token 최대 50%, 도구 호출 최대 65% 감소는 Google 내부 시험 값이며 조건이 공개되지 않았습니다 |
| 비용             | 팀 공유 구성은 Spanner 인스턴스를 켜 두는 동안 계속 과금됩니다                               |
| 판 올림          | 저장 구조가 바뀌면 다시 게시해야 합니다                                                      |
| 적합하지 않은 것 | 코드 관계가 아닌 문서 검색, 업무 데이터 조회                                                 |

[⬆ 목차로 돌아가기](#목차)

---

## 8. 용어 정리

| 용어          | 설명                                                                 |
|---------------|----------------------------------------------------------------------|
| MCP           | AI 도구가 외부 도구·데이터를 부르는 표준 프로토콜                    |
| Code graph    | 심볼을 node, 호출·상속 같은 관계를 edge로 표현한 구조                |
| Spanner Graph | Spanner 테이블 위에 property graph를 정의해 GQL로 탐색하는 기능      |
| Spanner Omni  | 내 장비의 컨테이너로 돌리는 Spanner                                  |
| SCIP          | 코드의 정의·참조 위치를 담는 색인 형식                               |
| tree-sitter   | 여러 언어를 구문 트리로 바꾸는 parser                                |
| Blast radius  | 심볼을 바꿨을 때 영향을 받는 범위                                    |
| ADC           | Application Default Credentials, Google Cloud 라이브러리의 기본 인증 |

[⬆ 목차로 돌아가기](#목차)

---

## 9. 관련 문서

- [SpannerCG 설치](spannercg_install.md) — 로컬·Cloud Spanner·팀 접속 세 경로
- [SpannerCG 가이드](spannercg_guide.md) — 도입 판단, 운영, 보안 점검, 비용
- [MCP 프로토콜 가이드](../mcp_protocol_guide.md) — MCP 구조와 보안

---

## 참고 자료

- Google Cloud 블로그 — code graph로 token 비용 줄이기: [cloud.google.com/blog](https://cloud.google.com/blog/products/databases/cut-ai-coding-agent-token-costs-with-code-graphs-on-spanner) — ★★★☆☆
- SpannerCG 저장소와 README: [github.com/cloudspannerecosystem/spannercg](https://github.com/cloudspannerecosystem/spannercg) — ★★★☆☆
- Codelab: [codelabs.developers.google.com](https://codelabs.developers.google.com/spannercg-code-graphs-ai-agents) — ★★★☆☆
- Spanner edition 비교: [docs.cloud.google.com](https://docs.cloud.google.com/spanner/docs/editions-overview) — ★★☆☆☆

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
