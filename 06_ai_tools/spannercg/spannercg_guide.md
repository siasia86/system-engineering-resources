# SpannerCG 가이드
<!-- reference: _reference/spannercg_official_notes.md -->

SpannerCG를 팀에 도입할지 판단하고, 게시·갱신·보안·비용을 관리할 때 보는 문서입니다. 구조는 [SpannerCG 개념](spannercg_concepts.md), 처음 설치는 [SpannerCG 설치](spannercg_install.md)를 봅니다.

> 명령은 공식 문서와 v0.1.19 소스를 대조한 것이며 실행해 확인하지 않았습니다(확인일 2026-12-22).

## 목차

| 단계 | 섹션                                                                                                                 |
|------|----------------------------------------------------------------------------------------------------------------------|
| 판단 | [1. 도입 판단](#1-도입-판단) / [2. 효과 측정](#2-효과-측정)                                                          |
| 사용 | [3. 개발자 사용법](#3-개발자-사용법)                                                                                 |
| 운영 | [4. 저장소 게시와 갱신](#4-저장소-게시와-갱신) / [5. 모니터링과 정리](#5-모니터링과-정리) / [6. 판 올림](#6-판-올림) |
| 관리 | [7. 보안 점검](#7-보안-점검) / [8. 비용 관리](#8-비용-관리)                                                          |
| 참고 | [9. 관련 문서](#9-관련-문서)                                                                                         |

---

## 1. 도입 판단

| 상황                                        | 판단                                                   |
|---------------------------------------------|--------------------------------------------------------|
| 저장소가 여러 개이고 서로 호출함            | 적합. clone하지 않은 저장소까지 질문 가능              |
| 큰 저장소에서 agent가 탐색에 시간을 많이 씀 | 시험 후 판단([2절](#2-효과-측정))                      |
| 작은 저장소 하나를 혼자 작업                | 대개 불필요. 도구의 기본 검색으로 충분                 |
| 로컬에서만 code graph를 쓰고 싶음           | 원 프로젝트 codegraph(로컬 SQLite)나 Spanner Omni 검토 |
| 원본 코드를 클라우드에 두면 안 됨           | 원본 저장 끔으로 시험하되 심볼·docstring은 올라감      |
| 저장소마다 읽을 수 있는 사람이 다름         | 인스턴스 분리 비용까지 계산한 뒤 판단                  |
| Spanner DB를 조회·관리하는 agent가 필요     | SpannerCG가 아니라 관리형 Spanner MCP 서버             |

도입 전에 정할 것:

1. 색인할 저장소와 제외할 저장소
2. 원본 저장 여부(저장소별)
3. 읽기 권한을 받는 group과 게시하는 CI 계정
4. 월 비용 상한과 담당자
5. 중단 조건과 제거 절차

[⬆ 목차로 돌아가기](#목차)

---

## 2. 효과 측정

Google은 내부 A/B 시험에서 token 최대 50%, 도구 호출 최대 65% 감소를 보고했습니다. 모델·저장소·횟수가 공개되지 않았으므로 자기 저장소에서 확인합니다.

| 단계    | 할 일                                                        |
|---------|--------------------------------------------------------------|
| 1. 질문 | 실제로 자주 묻는 흐름·영향 범위 질문 10개와 정답을 먼저 적음 |
| 2. 기준 | SpannerCG를 끄고 새 세션에서 질문마다 실행                   |
| 3. 비교 | 같은 모델·effort로 SpannerCG를 켜고 새 세션에서 실행         |
| 4. 기록 | 정확도, 빠뜨린 caller, token, 도구 호출 수, 걸린 시간        |
| 5. 반복 | 질문마다 3회 이상. 한 번의 결과로 판단하지 않음              |
| 6. 비용 | 줄어든 token 비용과 Spanner 월 비용을 비교                   |

token이 줄어도 답이 틀리면 효과가 아닙니다. 특히 SCIP 없이 색인한 저장소는 caller 누락·오연결을 따로 봅니다.

[⬆ 목차로 돌아가기](#목차)

---

## 3. 개발자 사용법

### 잘 답하는 질문

- 흐름: "결제 요청이 DB까지 어떻게 가는가"
- 영향 범위: "`ReservationService.release`의 signature를 바꾸면 무엇이 깨지는가"
- 위치: "outbound webhook의 재시도는 어디서 처리하는가"
- 저장소 간: "`checkout-web`이 payments service의 어느 endpoint를 부르는가"

질문에 심볼·파일·저장소 이름을 넣을수록 결과가 좁아집니다. 설정 파일의 값이나 문서 내용을 찾는 일은 일반 검색이 낫습니다.

### CLI

| 명령                      | 용도                                        |
|---------------------------|---------------------------------------------|
| `spannercg repos`         | 게시된 저장소와 색인한 commit               |
| `spannercg explore "..."` | 질문 하나로 관련 코드와 호출 경로           |
| `spannercg query NAME`    | 이름으로 심볼 찾기                          |
| `spannercg node SYMBOL`   | 심볼 하나와 caller·callee                   |
| `spannercg impact SYMBOL` | 바꿨을 때 영향받는 심볼(기본 2단계)         |
| `spannercg affected FILE` | 바뀐 파일에 영향받는 test 파일              |
| `--repo NAME`             | 위 조회를 clone하지 않은 저장소에 대해 실행 |

```bash
spannercg explore "stock reservation release" --repo inventory
git diff --name-only | spannercg affected --stdin
```

### 최신성

공유 그래프는 마지막 게시 시점의 내용입니다. 답이 지금 코드와 다르면 `spannercg repos`의 commit을 확인하고 게시자에게 `sync`를 요청합니다. 고치기 직전에는 해당 파일을 직접 읽어 확인합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 4. 저장소 게시와 갱신

### 처음 게시

```bash
cd <REPO_DIR>
spannercg census                                   # 제외할 test fixture 확인
spannercg index --no-store-source --scip index.scip
git add spannercg.json && git commit -m "spannercg: onboard to shared graph"
```

- 저장소 ID는 Git origin 이름(`owner/repo`)이 기본값입니다.
- 원본 저장은 `--store-source` 또는 `--no-store-source`로 명시해 실수를 막습니다. `spannercg.json`의 `storeSource`에 적어 commit하면 이후에도 같게 적용됩니다.
- SCIP 파일은 언어별 도구로 build할 때 만듭니다. [SCIP build 방법](https://github.com/cloudspannerecosystem/spannercg/blob/main/docs/examples/scip-build-recipes/README.md)을 봅니다.

### CI에서 갱신

게시는 **깨끗한 checkout을 쓰는 CI 하나**로 모읍니다. 개발자 PC에서 게시하면 작업 중이거나 다른 branch의 내용이 공유 그래프에 올라갈 수 있습니다.

```bash
# main 병합 뒤 실행하는 CI job
export SPANNERCG_SPANNER_BACKEND=cloud
export SPANNERCG_SPANNER_PROJECT=<PROJECT_ID>
export SPANNERCG_SPANNER_INSTANCE=<INSTANCE_ID>
export SPANNERCG_REGISTRY_DATABASE=codegraph-registry

spannercg sync --scip index.scip
```

- 인증은 key 파일 대신 Workload Identity Federation을 씁니다. 공식 [Terraform 템플릿](https://github.com/cloudspannerecosystem/spannercg/tree/main/terraform)에 GitHub Actions·GitLab CI 예가 있습니다.
- SCIP로 게시한 저장소는 SCIP 없이 `sync`하면 거부됩니다. `--no-scip-guard`는 정확도가 떨어지는 것을 받아들일 때만 씁니다.
- CI 계정은 갱신만 하면 `roles/spanner.databaseUser`, 새 저장소를 만들면 `roles/spanner.databaseAdmin`이 필요합니다. Terraform으로 DB를 미리 만들면 CI에 admin을 주지 않아도 됩니다.

> 파일 감시가 꺼지는 환경(WSL2의 `/mnt` 등)에서는 설치기가 commit·merge·checkout마다 `spannercg sync`를 돌리는 Git hook을 권합니다. 게시 권한이 있는 계정의 PC에서는 이 hook을 넣지 않습니다(소스로 판단, 실행 확인 안 함).

[⬆ 목차로 돌아가기](#목차)

---

## 5. 모니터링과 정리

```bash
spannercg status                        # 저장소별 상태·규모·build 시각
spannercg status --repo <REPO_ID>       # 정확도(compiler-verified 비율)와 최근 실행
spannercg status --dashboard            # http://127.0.0.1:7317/
```

| 상태               | 뜻                     | 조치                |
|--------------------|------------------------|---------------------|
| `healthy`          | 마지막 build 성공      | -                   |
| `indexing`         | build 중               | 대기                |
| `stale`            | 오래됨                 | CI 확인 후 `sync`   |
| `failed`, `wedged` | 실패했거나 끝나지 않음 | 오류 확인 후 `sync` |
| `never`            | 등록만 되고 build 없음 | `index`             |

대시보드는 실행한 장비에서만 열립니다. 원격 서버에서 띄웠다면 SSH port forwarding(`ssh -L 7317:127.0.0.1:7317 <HOST>`)으로 봅니다.

저장소를 뺄 때:

```bash
spannercg drop-repo <REPO_ID>    # 지울 DB를 보여 주고 ID 입력을 요구
```

graph DB와 catalog 기록을 바로 지웁니다. 다시 `index`하면 만들 수 있지만 그동안 개발자는 답을 받지 못합니다. CI의 `--yes` 사용은 피합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 6. 판 올림

0.x 판이므로 저장 구조가 바뀔 수 있습니다. Terraform README에는 옛 판(0.1.6)이 게시한 그래프를 0.1.18로 `sync`했더니 **node와 edge가 모두 지워졌는데 명령은 성공으로 끝난** 시험 기록이 있습니다.

1. [CHANGELOG](https://github.com/cloudspannerecosystem/spannercg/blob/main/CHANGELOG.md)와 Terraform README의 upgrade 절을 읽습니다.
2. 별도 시험 저장소를 새 판으로 게시해 확인합니다.
3. CI의 판을 올리고 저장소마다 다시 게시합니다(`drop-repo` 뒤 `index`).
4. `spannercg status --repo <REPO_ID>`로 node·edge 수가 0이 아닌지, 이전과 비슷한지 확인합니다.
5. 개발자에게 같은 판을 안내합니다.

`spannercg upgrade`를 팀 PC에서 제각각 실행하지 않습니다. MCP 서버의 새 판 알림은 `SPANNERCG_NO_UPDATE_CHECK=1`로 끌 수 있습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 7. 보안 점검

| 점검 항목          | 확인할 것                                                                                 |
|--------------------|-------------------------------------------------------------------------------------------|
| 원본 저장          | 저장소별로 `storeSource`를 명시했는가                                                     |
| 설정 파일의 비밀값 | commit된 `.yaml`·`.properties`·`.tfvars`에 비밀값이 없는가. 있으면 먼저 교체              |
| 제외 pattern       | `spannercg.json`의 `exclude`에 민감한 폴더를 넣었는가                                     |
| 읽기 범위          | 인스턴스 읽기 권한자가 모든 저장소를 봐도 되는가                                          |
| 게시 권한          | CI 계정만 게시하는가. key 파일 없이 인증하는가                                            |
| 도구 자동 허용     | `mcp__spannercg__*` 허용을 의도한 것인가                                                  |
| 프롬프트 hook      | 질문마다 문맥이 자동 삽입되는 것을 의도한 것인가                                          |
| 그래프 내용의 신뢰 | 다른 저장소의 주석·docstring이 agent 문맥에 들어감. 지시문이 아니라 data로 취급           |
| 외부 통신          | Spanner 외에 GitHub 릴리스 조회(끌 수 있음)와 `npx`의 npm 내려받기. telemetry는 기본 꺼짐 |
| 삭제 방지          | catalog DB와 인스턴스에 삭제 방지를 두었는가                                              |

비밀값 검사는 색인 전에 [gitleaks](../../04_security/hardening/gitleaks_guide.md) 같은 도구로 합니다. 이미 게시했다면 `drop-repo`로 지우고 비밀값을 교체한 뒤 다시 게시합니다. 백업이 켜져 있으면 백업에도 남으므로 백업을 따로 삭제합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 8. 비용 관리

비용 표는 [설치 문서의 비용](spannercg_install.md#비용)에 있습니다. 기본 구성(1~3 node)은 compute만 월 약 $900에서 $2,700입니다(us-central1 계산값).

| 줄이는 방법          | 내용                                                                  |
|----------------------|-----------------------------------------------------------------------|
| processing unit 단위 | Terraform의 `autoscaling_min_processing_units`로 1 node 미만부터 시작 |
| 상한                 | autoscaling 최대값을 정하고 예산 알림을 설정                          |
| 백업 일정            | 다시 만들 수 있는 graph DB의 백업이 필요한지 정함                     |
| 원본 저장            | 필요한 저장소만 켬                                                    |
| 안 쓰는 저장소       | `drop-repo`                                                           |
| 시험 종료            | 인스턴스 삭제. DB만 지우면 compute 과금은 계속됨                      |

[⬆ 목차로 돌아가기](#목차)

---

## 9. 관련 문서

- [SpannerCG 개념](spannercg_concepts.md) — 구조, 도구, 저장 데이터
- [SpannerCG 설치](spannercg_install.md) — 세 가지 설치 경로와 제거
- [MCP 서버 도입·운영 점검](../../07_ai_transformation/mcp_server_adoption_checklist.md) — 도입 전 일반 점검
- [MCP gateway 가이드](../mcp_gateway_guide.md) — 여러 MCP 서버 통제

---

## 참고 자료

- 저장소 관리 가이드: [repo-management.md](https://github.com/cloudspannerecosystem/spannercg/blob/main/repo-management.md) — ★★★☆☆
- agent 사용 가이드: [using-spannercg.md](https://github.com/cloudspannerecosystem/spannercg/blob/main/using-spannercg.md) — ★★★☆☆
- Terraform 배포: [terraform/README.md](https://github.com/cloudspannerecosystem/spannercg/blob/main/terraform/README.md) — ★★★★☆
- Spanner 가격: [cloud.google.com/spanner/pricing](https://cloud.google.com/spanner/pricing) — ★★☆☆☆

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
