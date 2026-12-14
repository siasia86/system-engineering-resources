# MCP 서버 도입·운영 점검

AX 환경에 MCP(Model Context Protocol) 서버를 연결하기 전과 운영 중에 확인할 항목을 정리한 방법 문서입니다. 특정 에이전트 도구의 설정법이 아니라 MCP 규격 2026-07-28 버전이 정한 전송·권한·도구 안전 요구를 점검 순서로 바꿨습니다. 도구별 연결 설정은 [Claude Code 확장 가이드](../06_ai_tools/claude/claude_code_extensions_guide.md) 7절, [Codex skill 설정 가이드](../06_ai_tools/codex/codex_skills_setup_guide.md) 5절에서 확인합니다. 프로토콜 구조와 인증 흐름은 [MCP 프로토콜 가이드](../06_ai_tools/mcp_protocol_guide.md), 여러 서버를 한 접속점으로 묶는 구성은 [MCP gateway 가이드](../06_ai_tools/mcp_gateway_guide.md)에서 다룹니다.

## 목차

| 섹션                                                                                                       |
|------------------------------------------------------------------------------------------------------------|
| [1. MCP 구조와 현재 버전](#1-mcp-구조와-현재-버전) / [2. 전송 방식 선택](#2-전송-방식-선택)                |
| [3. 도입 전 검토](#3-도입-전-검토) / [4. 인증과 권한 범위](#4-인증과-권한-범위)                            |
| [5. 도구 호출 안전](#5-도구-호출-안전) / [6. 위협별 방어 점검](#6-위협별-방어-점검)                        |
| [7. 운영과 버전 관리](#7-운영과-버전-관리) / [8. 점검표](#8-점검표) / [9. 한계와 미확인](#9-한계와-미확인) |

## 1. MCP 구조와 현재 버전

MCP는 LLM 응용과 외부 자료·도구를 잇는 공개 규약입니다. 메시지는 JSON-RPC 2.0(요청·응답을 JSON으로 주고받는 원격 호출 형식)을 씁니다.

| 역할         | 뜻                                        | AX 환경 예                           |
|--------------|-------------------------------------------|--------------------------------------|
| 호스트(host) | 연결을 시작하는 LLM 응용                  | 에이전트 CLI, IDE, 데스크톱 앱       |
| 클라이언트   | 호스트 안에서 서버 하나와 통신하는 연결부 | 호스트가 서버마다 하나씩 둠          |
| 서버(server) | 자료와 기능을 내주는 서비스               | 이슈 트래커, DB 조회, 사내 문서 검색 |

서버가 내주는 기능은 세 가지입니다.

| 기능      | 뜻                               | 누가 고르나            |
|-----------|----------------------------------|------------------------|
| Resources | 사용자·모델이 쓰는 자료와 문맥   | 응용이 정함            |
| Prompts   | 사용자가 고르는 정형 메시지·흐름 | 사용자                 |
| Tools     | 모델이 실행하는 함수             | 모델(사용자 확인 권장) |

버전 번호는 `YYYY-MM-DD` 형식이며 하위 호환이 깨지는 변경이 있던 날짜를 뜻합니다. 2026-12-14 확인 기준 현재(Current) 버전은 2026-07-28입니다. 이 버전에서 운영에 영향이 큰 변화는 다음과 같습니다.

- 프로토콜 수준 세션이 없어졌습니다(stateless). 요청마다 버전 번호와 클라이언트 기능을 `_meta`에 싣고, 연결 초기 `initialize` 절차 대신 `server/discover`로 서버 버전·기능을 조회할 수 있습니다.
- 서버가 클라이언트에게 직접 요청을 보내지 않고, 추가 입력이 필요하면 결과에 입력 요청을 담아 돌려줍니다(Multi Round-Trip Requests).
- Roots·Sampling·Logging 기능과 동적 클라이언트 등록(Dynamic Client Registration)이 폐지 예정(Deprecated)으로 바뀌었습니다. 제거는 2027-07-28 이후 첫 버전부터 가능합니다.
- 2024-11-05 버전의 HTTP+SSE 전송은 2025-03-26부터 폐지 예정입니다.

2025-11-25 또는 그 이전 버전을 구현한 서버·클라이언트와 섞어 쓸 때는 규격의 하위 호환 절차를 따라야 하므로, 도입할 서버가 어느 버전을 구현했는지 먼저 확인합니다.

[⬆ 목차로 돌아가기](#목차)

## 2. 전송 방식 선택

| 항목        | stdio                                         | Streamable HTTP                                 |
|-------------|-----------------------------------------------|-------------------------------------------------|
| 실행 위치   | 클라이언트가 서버를 하위 프로세스로 실행      | 서버가 독립 프로세스로 여러 클라이언트를 받음   |
| 메시지 통로 | 표준 입력·출력, 줄바꿈으로 메시지 구분        | 단일 MCP 끝점에 HTTP POST, 응답은 JSON 또는 SSE |
| 로그        | 서버는 stderr에 기록, stdout에는 MCP 메시지만 | 일반 HTTP 서버 로그                             |
| 취소        | `notifications/cancelled` 알림                | 해당 요청의 응답 스트림을 닫음                  |
| 접근 범위   | 실행한 클라이언트만 통신                      | 네트워크에 열려 있으면 누구나 접근 시도 가능    |
| 맞는 경우   | 개인 PC의 로컬 도구, 단일 사용자              | 팀 공용 서버, 원격 호스팅                       |

규격이 Streamable HTTP에 요구하는 보안 항목입니다.

- 서버는 모든 연결에서 `Origin` 헤더를 검사해야 합니다(MUST). 값이 있고 잘못됐으면 HTTP 403으로 거부합니다. DNS 재바인딩(DNS rebinding, 외부 웹 페이지가 로컬 서버에 접근하게 만드는 기법)을 막기 위한 것입니다.
- 로컬에서 돌릴 때는 모든 인터페이스(0.0.0.0)가 아니라 127.0.0.1에만 바인딩하는 것이 권장(SHOULD)입니다.
- 모든 연결에 인증을 두는 것이 권장(SHOULD)입니다.
- 요청마다 `MCP-Protocol-Version`, `Mcp-Method` 헤더가 필요하고, 도구 호출 등에는 `Mcp-Name`이 붙습니다. 서버는 헤더와 본문 값이 다르면 400과 `HeaderMismatch`(-32020)로 거부해야 합니다. 게이트웨이가 헤더로 경로를 정하고 서버가 본문으로 실행하는 어긋남을 막기 위한 규칙입니다.

로컬 HTTP 서버의 바인딩과 `Origin` 검사는 다음처럼 확인합니다. `<PORT>`는 서버 포트입니다.

```bash
# Listening address should be 127.0.0.1, not 0.0.0.0 or [::]
ss -ltnp | grep ':<PORT> '

# Valid 2026-07-28 request body and headers
BODY='{"jsonrpc":"2.0","id":1,"method":"server/discover","params":{"_meta":{"io.modelcontextprotocol/protocolVersion":"2026-07-28","io.modelcontextprotocol/clientInfo":{"name":"check","version":"0"},"io.modelcontextprotocol/clientCapabilities":{}}}}'
mcp_post() {
  curl -s -o /dev/null -w '%{http_code}\n' -X POST "http://127.0.0.1:<PORT>/mcp" \
    -H 'Content-Type: application/json' \
    -H 'Accept: application/json, text/event-stream' \
    -H 'MCP-Protocol-Version: 2026-07-28' \
    -H 'Mcp-Method: server/discover' \
    "$@" -d "$BODY"
}

# 1) Without Origin: expect 200 (the request itself is valid)
mcp_post

# 2) With a foreign Origin: expect 403
mcp_post -H 'Origin: https://example.com'
```

1번이 200이 아니면 요청 형식이나 인증 문제이므로 그것부터 해결합니다. 1번이 200인데 2번이 403이 아니면 `Origin` 검사가 빠졌거나 허용 목록이 넓은 것입니다. 헤더를 빼고 보내면 `Origin`과 상관없이 400(`HeaderMismatch` 등)이 나올 수 있어 판정이 흐려지므로 두 요청 모두 필수 헤더를 넣습니다. 인증이 걸린 서버는 두 요청에 같은 `Authorization` 헤더를 더합니다. 자기가 운영하는 서버에만 실행합니다.

[⬆ 목차로 돌아가기](#목차)

## 3. 도입 전 검토

외부에서 받은 MCP 서버는 사용자 권한으로 실행되는 코드입니다. 규격도 도구를 "임의 코드 실행"으로 다루라고 적습니다. [에이전트 보안 위협 점검](agent_security_risks.md)의 ASI04(공급망)·ASI02(도구 오용) 관점으로 봅니다.

| 확인 항목      | 보는 것                                   | 판단 기준                                    |
|----------------|-------------------------------------------|----------------------------------------------|
| 출처           | 공식 저장소·배포처, 관리 주체, 최근 갱신  | 관리 주체를 확인할 수 없으면 보류            |
| 실행 명령 전체 | 설정에 들어갈 명령과 인자 전부            | 잘리지 않은 전체 명령을 사람이 읽음          |
| 버전 고정      | 패키지 버전·커밋 해시                     | `latest`처럼 움직이는 참조는 쓰지 않음       |
| 요구 권한      | 파일 경로, 네트워크 대상, 자격 증명 종류  | 맡길 일에 필요한 것보다 넓으면 줄이거나 보류 |
| 도구 목록      | `tools/list` 결과의 이름·설명·입력 형식   | 삭제·쓰기 도구가 있는지, 필요 없는 도구는 끔 |
| 구현 버전      | 지원하는 MCP 버전 번호                    | 클라이언트와 공통 버전이 있는지              |
| 자료 반출      | 도구 결과가 어디로 가는지, 외부 전송 여부 | 사내 자료를 외부로 보내는 경로를 문서로 남김 |

규격은 한 번 눌러 로컬 서버를 설정하는 기능이 있는 클라이언트에 대해 실행 전 동의 화면(전체 명령 표시, 위험 표시, 명시적 승인, 취소 가능)을 요구합니다(MUST). 도구가 이런 화면을 주지 않으면 설정 파일을 직접 열어 같은 항목을 확인합니다.

🟡 `sudo`, 홈 디렉터리·SSH 키 경로, 외부로 보내는 네트워크 명령이 실행 명령에 섞여 있으면 도입하지 않고 원인을 확인합니다.

[⬆ 목차로 돌아가기](#목차)

## 4. 인증과 권한 범위

원격 MCP 서버는 OAuth 기반 권한 부여를 씁니다. 도입하는 쪽이 확인할 원칙입니다.

| 원칙                 | 규격 내용                                                                    | 점검 방법                                     |
|----------------------|------------------------------------------------------------------------------|-----------------------------------------------|
| 토큰 전달 금지       | 서버는 자기에게 발급되지 않은 토큰을 받으면 안 됨(MUST NOT)                  | 서버 문서에 토큰 대상(audience) 검증이 있는지 |
| 최소 범위(scope)     | 처음에는 읽기 위주의 작은 범위, 필요할 때 단계적으로 상향                    | 승인 화면의 범위 목록이 맡길 일과 맞는지      |
| 와일드카드 범위 회피 | `*`, `all`, `full-access` 같은 포괄 범위는 흔한 실수로 지목                  | 포괄 범위를 요구하면 보류                     |
| 상태 핸들 검증       | 장바구니 ID 같은 상태 핸들을 가졌다는 것만으로 인증으로 보면 안 됨(MUST NOT) | 핸들이 사용자에 묶여 검증되는지               |
| 상향 기록            | 범위 요청·부여 이벤트를 상관 ID와 함께 기록                                  | 서버 로그에서 상향 이력을 볼 수 있는지        |

자격 증명은 지침 파일·인계 파일·저장소에 넣지 않습니다. 환경 변수나 비밀 저장소로 넘기고, 사람 계정 대신 범위가 좁은 전용 토큰을 씁니다.

[⬆ 목차로 돌아가기](#목차)

## 5. 도구 호출 안전

규격은 도구 호출에 사람이 개입해 거부할 수 있어야 한다고 권합니다(SHOULD). 역할별 요구는 다음과 같습니다.

| 쪽         | 요구                                                                                          | 강도   |
|------------|-----------------------------------------------------------------------------------------------|--------|
| 서버       | 모든 입력 검증, 접근 제어, 호출 빈도 제한, 출력 정리                                          | MUST   |
| 클라이언트 | 민감한 작업 전 사용자 확인, 호출 전 입력 표시, 결과 검증 뒤 모델에 전달, 시간 제한, 감사 기록 | SHOULD |
| 호스트     | 도구 호출 전 사용자 동의, 사용자 자료를 서버에 넘기기 전 동의                                 | must   |

마지막 행의 소문자 must는 규격 개요의 원칙 문장 표기를 그대로 옮긴 것입니다.

도구 주석(annotation)은 참고만 합니다. `readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint`는 서버가 스스로 밝히는 힌트이며, 규격은 신뢰한 서버가 아니면 주석을 믿지 말라고 요구합니다(MUST). 따라서 "읽기 전용" 주석이 있어도 권한 설정에서 쓰기를 따로 막습니다.

AX 환경에서의 적용입니다.

- 삭제·배포·외부 전송 도구는 에이전트 도구의 권한 설정이나 호출 전 hook으로 사람 확인을 강제합니다.
- 서버가 여럿이면 도구 이름이 겹칠 수 있습니다(규격 예: 두 서버의 `search`). 서버 식별자를 접두어로 붙여 구분합니다.
- 도구 결과는 자료이지 지시가 아닙니다. 결과 안의 문장이 다른 행동을 요구해도 따르지 않는다는 규칙을 지침에 둡니다(ASI01).

[⬆ 목차로 돌아가기](#목차)

## 6. 위협별 방어 점검

규격의 Security Best Practices 문서가 다루는 위협과 도입·운영자가 확인할 방어 장치입니다. 공격 절차는 옮기지 않고 확인 항목만 둡니다.

| 위협                           | 생기는 자리                                          | 확인할 방어 장치                                                  |
|--------------------------------|------------------------------------------------------|-------------------------------------------------------------------|
| 혼동된 대리인(confused deputy) | 제3자 API를 대신 호출하는 프록시 서버                | 클라이언트별 동의 화면, redirect URI 정확 일치, state 값 1회 사용 |
| 토큰 전달(token passthrough)   | 받은 토큰을 그대로 하위 API에 넘기는 서버            | 토큰 대상 검증, 서버 전용 토큰 발급                               |
| SSRF                           | 서버가 준 OAuth 메타데이터 URL을 따라가는 클라이언트 | HTTPS 강제, 사설·링크로컬 대역 차단, 출구 프록시                  |
| 상태 핸들 탈취                 | 상태 ID를 인자로 받는 도구                           | 추측 불가한 난수 핸들, 사용자별 바인딩, 만료                      |
| 로컬 서버 침해                 | 내려받아 실행하는 로컬 서버                          | 실행 전 전체 명령 확인, 샌드박스·컨테이너, stdio 우선             |
| 인가 URL 악용                  | 서버가 준 인가 URL을 여는 클라이언트                 | `http`·`https` 외 스킴 거부, 쉘을 거치지 않고 URL 열기            |
| 넓은 범위 토큰 유출            | 포괄 범위를 처음부터 받은 토큰                       | 단계적 범위 상향, 범위 목록 최소화                                |

SSRF(Server-Side Request Forgery)는 프로그램이 공격자가 고른 내부 주소로 요청을 보내게 되는 문제입니다. 규격은 사설 IPv4(`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`), 루프백, 링크로컬(`169.254.0.0/16`, 클라우드 메타데이터 주소 포함), 사설 IPv6(`fc00::/7`, `fe80::/10`) 차단을 권하고, IP 검사를 직접 구현하지 말라고 적습니다(8진수·16진수 표기 등 우회 때문).

[⬆ 목차로 돌아가기](#목차)

## 7. 운영과 버전 관리

| 항목        | 방법                                                                                                |
|-------------|-----------------------------------------------------------------------------------------------------|
| 목록 관리   | 연결한 서버마다 출처·버전·전송·요구 권한·담당자·도입일을 한 표에 기록                               |
| 로그        | stdio 서버는 stderr를 수집. MCP Logging 기능은 폐지 예정이며 규격은 OpenTelemetry를 대안으로 제시   |
| 관측        | OpenTelemetry의 MCP 의미 규약(`mcp.method.name`, `mcp.client.operation.duration` 등)으로 호출 기록  |
| 갱신        | 버전을 올리기 전 변경 기록과 도구 목록 차이를 확인하고, 회귀 평가 과제를 돌림                       |
| 버전 전환   | 서버·클라이언트의 지원 버전을 확인. 2025-11-25 또는 그 이전 버전과는 하위 호환 절차가 필요          |
| 비정상 종료 | stdio 서버가 죽으면 클라이언트가 재시작하는 것이 권장. 진행 중 요청은 잃으므로 재시도 가능하게 설계 |
| 폐기        | 쓰지 않는 서버는 설정에서 지우고 발급한 토큰을 폐기                                                 |

도구 목록이 바뀌는지 주기적으로 확인합니다. 같은 버전으로 고정했는데도 `tools/list` 결과가 달라지면 원인을 확인할 때까지 해당 서버를 끕니다.

관측 속성과 감사 기록은 [에이전트 실행 관측과 감사 기록](agent_observability_audit.md), 서버 변경 뒤 회귀 확인은 [에이전트 평가 설계](agent_evaluation_design.md)에서 다룹니다.

[⬆ 목차로 돌아가기](#목차)

## 8. 점검표

도입 전:

- [ ] 서버 출처와 관리 주체를 확인했는가
- [ ] 설정에 들어갈 실행 명령 전체를 읽었는가
- [ ] 버전을 고정했는가
- [ ] 요구 권한·토큰 범위가 맡길 일에 맞게 좁은가
- [ ] 필요 없는 도구를 껐는가
- [ ] 클라이언트와 공통으로 지원하는 MCP 버전이 있는가
- [ ] 컨테이너·별도 사용자로 파일 시스템과 네트워크 접근 범위를 줄였는가
- [ ] 도구 목록을 MCP Inspector 등으로 직접 받아 쓰기·삭제 도구를 표시했는가
- [ ] 서버에 넘기는 자격증명이 읽기 전용 또는 최소 권한 계정인가

운영 중:

- [ ] 로컬 HTTP 서버가 127.0.0.1에만 바인딩되고 외부 `Origin`을 403으로 거부하는가
- [ ] 삭제·배포·외부 전송 도구에 사람 확인이 강제되는가
- [ ] 도구 주석이 아니라 권한 설정으로 쓰기를 통제하는가
- [ ] 원격 서버는 HTTPS와 OAuth를 쓰고 토큰 audience를 검증하는가
- [ ] 도구 호출과 범위 상향이 기록되고 보존 기간이 정해져 있는가
- [ ] 도구 호출에 횟수 제한과 시간 제한이 있는가
- [ ] 사양 버전과 SDK 버전을 기록하고 갱신 주기를 정했는가
- [ ] 서버 목록과 담당자가 최신인가
- [ ] 폐기한 서버의 토큰을 회수했는가

[⬆ 목차로 돌아가기](#목차)

## 9. 한계와 미확인

- 이 문서는 2026-07-28 버전 기준입니다. 이전 버전을 구현한 서버는 세션·초기화 절차가 다르므로 해당 버전 문서를 봅니다.
- 5절 표의 호스트 행 "must"는 규격 개요의 원칙 문장이며 RFC 2119 대문자 표기가 아닙니다. 강제 수준 해석은 구현마다 다를 수 있습니다.
- OAuth 인가 흐름(Protected Resource Metadata, `resource` 매개변수, PKCE)은 [MCP 프로토콜 가이드](../06_ai_tools/mcp_protocol_guide.md#5-인증과-권한)에 정리했습니다. 이 문서는 도입·운영자가 확인할 항목만 둡니다.
- 2절 점검 명령은 사양 원문의 `server/discover` 요청 예를 따랐으며, 실제 서버에 실행해 보지는 않았습니다.
- 2절의 점검 명령은 Linux `ss`·`curl` 기준이며, 서버 구현에 따라 `server/discover` 외 다른 요청으로 확인해야 할 수 있습니다.

[⬆ 목차로 돌아가기](#목차)

## 참고 자료

- MCP: [Specification 2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28) — ★★★☆☆ (확인일 2026-12-14)
- MCP: [Versioning](https://modelcontextprotocol.io/specification/versioning), [Deprecated features](https://modelcontextprotocol.io/specification/2026-07-28/deprecated) — ★★★☆☆ (Versioning 확인일 2026-12-14, Deprecated 2026-11-16)
- MCP: [Transports: stdio](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/stdio), [Streamable HTTP](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http) — ★★★☆☆ (Streamable HTTP 확인일 2026-12-14, stdio 2026-11-16)
- MCP: [Server Features: Tools](https://modelcontextprotocol.io/specification/2026-07-28/server/tools), [schema.ts](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/schema/2026-07-28/schema.ts) — ★★★☆☆ (확인일 2026-11-16)
- MCP: [Security Best Practices](https://modelcontextprotocol.io/specification/2026-07-28/basic/security_best_practices) — ★★★☆☆ (확인일 2026-12-14)
- MCP: [server/discover](https://modelcontextprotocol.io/specification/2026-07-28/server/discover) — ★★★☆☆ (확인일 2026-12-14)
- IETF: [RFC 9700 OAuth 2.0 Security Best Current Practice](https://datatracker.ietf.org/doc/html/rfc9700) — ★★★★☆ (확인일 2026-11-16)
- [에이전트 보안 위협 점검](agent_security_risks.md), [에이전트 설계 원칙](agent_design_principles.md), [MCP 프로토콜 가이드](../06_ai_tools/mcp_protocol_guide.md), [MCP gateway 가이드](../06_ai_tools/mcp_gateway_guide.md)

[⬆ 07 README로 돌아가기](README.md)

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-11-16

**마지막 업데이트**: 2026-12-14

© 2026 siasia86. Licensed under CC BY 4.0.
