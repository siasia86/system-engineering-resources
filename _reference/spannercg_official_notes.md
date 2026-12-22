---
name: spannercg-official-notes
description: Google SpannerCG(Spanner Code Graph MCP)의 릴리스·설치·권한·저장 데이터·에이전트 설정 변경·비용과 관리형 Spanner MCP 서버 비교의 공식 자료 검증 노트.
tags:
  - spannercg
  - spanner
  - mcp
  - code-graph
last_checked: 2026-12-22
sources:
  - https://cloud.google.com/blog/products/databases/cut-ai-coding-agent-token-costs-with-code-graphs-on-spanner
  - https://codelabs.developers.google.com/spannercg-code-graphs-ai-agents
  - https://github.com/cloudspannerecosystem/spannercg
  - https://github.com/cloudspannerecosystem/spannercg/tree/v0.1.19
  - https://registry.npmjs.org/@google-cloud%2fspannercg
  - https://docs.cloud.google.com/spanner/docs/use-spanner-mcp
  - https://cloud.google.com/spanner/pricing
  - https://docs.cloud.google.com/spanner/docs/editions-overview
  - https://docs.cloud.google.com/spanner/docs/backup
  - https://docs.cloud.google.com/spanner/docs/free-trial-instance
  - https://docs.cloud.google.com/spanner-omni/editions-overview
---

# SpannerCG 공식 자료 참조 노트

## 1. 정체와 릴리스

- "CG"는 Code Graph입니다. 저장소 설명: "Spanner Code Graph empowers coding agents with enterprise codebase context."
- Google Cloud 블로그 2026-12-19: 오픈소스 code graph indexer와 MCP 도구. Claude Code·Google Antigravity·OpenAI Codex와 연결.
- 저장소 `cloudspannerecosystem/spannercg`(2026-11-30 생성), 라이선스 MIT. colbymchenry/codegraph(MIT)에서 파생(README).
- npm `@google-cloud/spannercg` 최신 0.1.19(2026-12-16), 태그 v0.1.17~v0.1.19. 범위 없는 `spannercg` 패키지(0.1.6 이하)는 지원하지 않음(Terraform README).
- `engines.node`: `^22.16.0 || >=24.0.0`(package.json). CHANGELOG `Unreleased`는 `>=22.13.0`으로 적어 서로 다름. 배포 패키지 값을 따름.
- GA·preview·공식 지원 제품 여부: 블로그·codelab·저장소에서 명시를 찾지 못함(미확인).
- 블로그 수치: 내부 A/B 시험에서 token 최대 50% 감소, 도구 호출 최대 65% 감소. 모델·저장소 목록·반복 횟수는 밝히지 않음. 결과는 코드 구조·언어·모델에 따라 다르다고 적음.

## 2. 구성과 명령(v0.1.19 README·가이드·소스)

- 역할 둘: 플랫폼 팀(`setup`·`census`·`index`·`sync`·`drop-repo`), 개발자(`connect`·`install`·`repos`·`explore`).
- 인스턴스 하나에 catalog DB(`codegraph-registry` 기본값)와 저장소별 graph DB(`cg-<repo>`, 30자 제한).
- 저장소에 commit하는 것은 `spannercg.json`(repoId와 제외 pattern)뿐. 접속 좌표는 `~/.config/spannercg/config.json`.
- README 출력 예시의 catalog 이름 `spannercg-reg`는 예시이며 코드 기본값은 `codegraph-registry`.
- MCP 도구: 기본 `spannercg_explore`, 공유 인스턴스에 연결되면 `spannercg_list_repos` 추가. `SPANNERCG_MCP_TOOLS`로 `node`·`search`·`callers`·`callees`·`impact`·`files`·`status`를 더 켬(`src/mcp/tools.ts`).
- `--scip` 지원: TypeScript/JavaScript, Python, Java, Kotlin, C#, Go, Rust, Ruby, C/C++. 없으면 이름 맞추기로 참조를 해석.
- 그래프 관계 종류(`EDGE_KINDS`): contains, calls, imports, exports, extends, implements, references, type_of, returns, instantiates, overrides, decorates.
- graph DB 테이블: `files`, `file_contents`, `nodes`, `edges`, `unresolved_refs`, `name_segment_vocab`, `project_metadata`, `schema_versions`. 검색 색인 `nodes_search`, property graph `cg_graph`.
- catalog 테이블: `repos`, `registry_files`, `symbol_defs`, `symbol_refs`, `index_jobs`(90일 뒤 자동 삭제), `job_planned_files`, `job_events`.
- 대시보드 `status --dashboard`: `127.0.0.1:7317`에만 bind(`src/portal/dashboard.ts`).

## 3. 저장 데이터와 보안(v0.1.19 소스)

- 원본 본문 저장은 기본 꺼짐. 우선순위: `--store-source`/`--no-store-source` > `SPANNERCG_STORE_SOURCE` > `spannercg.json`의 `storeSource` > `false`(`src/db/spanner-config.ts`). 대화형 첫 색인은 물어봄.
- 원본을 끄고도 저장하는 것: 파일 경로·hash, 심볼 이름·정규화 이름, signature, docstring, decorator, 관계.
- 블로그의 "source code remains strictly within your perimeter"와 별개로, `--store-source`는 원본을 Spanner에 저장함.
- 색인 확장자에 `.yml`·`.yaml`·`.properties`·`.xml`·`.tf`·`.tfvars` 포함. Spring 설정은 노드에 키만 넣고 값은 넣지 않음(`src/resolution/frameworks/java.ts` 주석 #383). 원본 저장을 켜면 파일 본문 전체(값 포함)가 올라감. 1MiB 초과 파일은 색인 제외(`MAX_FILE_SIZE`). `.gitignore` 적용.
- telemetry: 기본 꺼짐, 전송 대상 없음(CHANGELOG).
- 업데이트 확인: MCP 서버가 GitHub 릴리스를 24시간 간격으로 조회. `SPANNERCG_NO_UPDATE_CHECK` 또는 `DO_NOT_TRACK`으로 끔(`src/upgrade/update-check.ts`).
- `spannercg install`(Claude Code): MCP 항목(global `~/.claude.json`, local `./.mcp.json`), 허용 목록 `mcp__spannercg__*`(`settings.json`), `UserPromptSubmit` hook `spannercg prompt-hook`, `CLAUDE.md`의 `SPANNERCG_START` 구간. `--yes`는 허용 목록과 hook을 모두 켬. `--no-permissions`는 허용 목록 생략, `SPANNERCG_NO_PROMPT_HOOK=1`은 hook 끔(`src/installer/`).
- Git hook: 파일 감시가 꺼지는 환경(WSL2 `/mnt` 등)에서 `post-commit`·`post-merge`·`post-checkout`에 `spannercg sync`를 넣도록 권함(`src/installer/index.ts`, `src/sync/git-hooks.ts`).
- `push`는 `index`·`sync` CLI에서만 호출하며 MCP 서버의 파일 감시는 호출하지 않음. connect만 한 clone(attach)은 읽기 전용(`src/index.ts`).
- Terraform 템플릿 IAM: 인스턴스 단위 `databaseReader`(개발자), `databaseUser`·`databaseAdmin`(게시자·CI). DB 단위 분리 구성은 문서에 없음(미확인).
- 관리 가이드: 게시 `roles/spanner.databaseUser`, DB 생성 `roles/spanner.databaseAdmin`. 읽기 `roles/spanner.databaseReader`.
- `setup`에 `--project`·`--instance`만 주면 connect(읽기 전용) 모드. 인스턴스 준비·catalog DB 생성은 `--provision` 필요(`src/setup/omni.ts` `validateSetupFlags`).
- `uninstall`(global)은 CLI 삭제 여부도 물음. `--keep-cli`로 남김. `uninit`은 `.spannercg/`와 Git hook을 지움.
- `connect`는 gcloud 계정 로그인과 ADC를 모두 확인(`src/setup/engineer.ts`, Terraform README).
- Terraform README: 0.1.6이 게시한 그래프에 0.1.18의 stateless `sync`를 실행해 모든 node·edge가 지워졌으나 종료는 성공이었다는 시험 기록. CLI 판을 바꾸면 저장소별로 다시 게시하고 확인.

## 4. 비용과 Spanner 조건

- Property graph와 검색 색인은 Enterprise edition 이상. Standard는 지원하지 않음.
- `spannercg setup`의 새 인스턴스: Enterprise, `regional-us-central1`, 1~3 node autoscaling, label `goog-packaged-solution=spannercg`(`src/setup/gcloud.ts`). 백업 일정 option은 지정하지 않음.
- 새 인스턴스는 기본 백업 일정이 자동으로 켜짐: DB마다 24시간 간격 full backup, 7일 보관. 인스턴스를 지우려면 백업을 먼저 모두 지워야 함(Backups overview).
- 가격(Enterprise, us-central1, 약정 없음): compute $1.23/node·시간(node = 1,000 processing unit), SSD $0.000410959/GiB·시간(가격 페이지 예시 $0.30/GiB·월), 백업 $0.000136986/GiB·시간. 최소 1시간 과금.
- codelab: Enterprise 100 processing unit 인스턴스를 `--default-backup-schedule-type=NONE`으로 만듦. 100 PU를 가장 작은 과금 단위로 설명.
- 무료 체험 인스턴스: Spanner Graph 포함, 90일, 10GB, DB 5개, 백업 없음, project당 1개.
- Spanner Omni Developer edition: 무료, 개인 용도의 비운영·비상업 workload. 4 vCPU 이하 단일 서버는 만료 없음, 그 밖은 90일 뒤 쓰기 중지. 운영 사용은 Commercial edition license 필요. 블로그의 "90일" 설명과 조건이 다르므로 editions 페이지를 따름.
- README Omni 실행 이미지: `us-docker.pkg.dev/spanner-omni/images/spanner-omni:2026.r4-lts.1`, `--network host` 필요(loopback에만 bind).

## 5. 관리형 Spanner remote MCP 서버(다른 제품)

- 주소 `https://spanner.googleapis.com/mcp`, Streamable HTTP, Spanner API를 켜면 함께 켜짐.
- 인증 OAuth 2.0 + IAM, API key 불가. 역할 `roles/mcp.toolUser`, `roles/spanner.admin`, OAuth client 생성 시 `roles/oauthconfig.editor`.
- 도구 예: `list_instances`, `list_databases`, `get_database_ddl`, `execute_sql`, `execute_sql_readonly`, `create_database`, `create_instance`, `commit`.
- 별도 읽기 전용 모드 설명 없음. IAM allow·deny 정책으로 제한.
- DB를 조회·관리하는 도구이며 코드 그래프를 만들지 않음.

## 6. 확인하지 않은 것

- 설치·색인·MCP 연결·비용을 실제로 실행해 확인하지 않았습니다. 명령은 문서와 소스 대조입니다.
- Git hook과 `sync`가 작업 branch 내용을 공유 그래프에 올리는지는 소스로만 판단했습니다.
- codelab 뒷부분(정리 절)은 도구의 요약본으로 확인했습니다.

---

**작성일**: 2026-12-22

**마지막 업데이트**: 2026-12-22

© 2026 siasia86. Licensed under CC BY 4.0.
