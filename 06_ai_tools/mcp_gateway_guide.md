# MCP gateway 서버 구성과 운영 점검

MCP gateway는 여러 MCP 클라이언트와 여러 MCP 서버 사이에 놓여 접속점·인증·권한·기록을 한곳으로 모으는 중계 서버입니다. 이 문서는 gateway가 맡는 일, 사양이 중간 장비에 요구하는 규칙, 공개 제품과 관리형 서비스의 차이, 도입 전 점검 항목을 정리합니다. 프로토콜 구조와 인증 흐름 자체는 [MCP 프로토콜 가이드](mcp_protocol_guide.md), 개별 서버 도입 점검은 [MCP 서버 도입·운영 점검](../07_ai_transformation/mcp_server_adoption_checklist.md)를 봅니다.

## 목차

| 섹션                                                                                                                       |
|----------------------------------------------------------------------------------------------------------------------------|
| [1. 개요](#1-개요) / [2. 구성 방식](#2-구성-방식) / [3. 사양이 중간 장비에 요구하는 것](#3-사양이-중간-장비에-요구하는-것) |
| [4. 오픈소스 gateway](#4-오픈소스-gateway) / [5. 관리형 서비스](#5-관리형-서비스) / [6. 고르는 기준](#6-고르는-기준)       |
| [7. 최소 구성 예](#7-최소-구성-예) / [8. 운영 점검표](#8-운영-점검표) / [9. 미확인](#9-미확인)                             |

---

## 1. 개요

클라이언트마다 서버를 따로 등록하면 클라이언트 M개와 서버 N개 사이에 설정·자격증명·권한이 M×N 조합으로 흩어집니다. gateway는 이를 클라이언트 → gateway → 서버의 두 구간으로 나눕니다.

| 목적        | gateway가 맡는 일                                                             |
|-------------|-------------------------------------------------------------------------------|
| 접속점 통합 | 여러 서버의 도구를 하나의 MCP 엔드포인트로 묶어 노출                          |
| 전송 변환   | 로컬 실행용 stdio 서버를 원격에서 쓸 수 있는 Streamable HTTP로 변환           |
| 인증 집중   | 클라이언트 인증(OAuth·JWT·API key)과 하위 서버용 자격증명을 gateway에서 관리  |
| 권한 제어   | 사용자·그룹별로 보이는 도구와 호출할 수 있는 도구를 허용 목록으로 제한        |
| 기록·제한   | 도구 호출 감사 기록, OpenTelemetry 추적, 호출 횟수 제한, 민감 데이터 검사     |
| 격리        | 하위 서버를 컨테이너·샌드박스로 실행하고 네트워크·파일 접근을 제한            |
| API 변환    | 기존 REST·OpenAPI·gRPC API를 MCP 도구로 바꿔 노출(서버를 새로 만들지 않는 길) |

MCP 사양은 "gateway"라는 독립 구성 요소를 정의하지 않습니다. 대신 보안 권고에서 제3자 API에 단일 OAuth 클라이언트로 접속하는 서버를 "MCP Proxy Server"로 부르고, Streamable HTTP 전송 사양에서 부하 분산기·gateway·관측 도구를 "intermediaries"로 언급합니다(3절). 공식 커뮤니티에는 sidecar·proxy·gateway가 제각각 늘어나는 문제를 다루는 Interceptors 작업 그룹이 있습니다(확인일 2026-12-14).

[⬆ 목차로 돌아가기](#목차)

---

## 2. 구성 방식

```text
  MCP clients                 MCP gateway                     upstream
 +-------------+      +------------------------------+     +----------------+
 | IDE agent   |----->| inbound auth (OAuth/JWT/key) |---->| remote MCP     |
 | CLI agent   | HTTP | tool filter / RBAC           |HTTP | server         |
 | chat app    |----->| name prefix (aggregation)    |     +----------------+
 +-------------+      | audit log / tracing / limits |---->| stdio server   |
                      | outbound credentials         |stdio| (container)    |
                      +------------------------------+     +----------------+
                                     |                ---->| REST / OpenAPI |
                                     v                     | (converted)    |
                              registry / catalog           +----------------+
```

실제 제품은 아래 방식 중 몇 가지를 함께 제공합니다.

| 방식            | 동작                                                  | 대표 예                                         |
|-----------------|-------------------------------------------------------|-------------------------------------------------|
| 전송 브리지     | stdio 서버 하나 또는 여러 개를 HTTP로 노출, 또는 반대 | mcp-proxy, ContextForge `mcpgateway.translate`  |
| 집계(가상 서버) | 여러 서버의 도구를 이름 접두사로 구분해 하나로 노출   | agentgateway, Docker MCP Gateway, AgentCore     |
| 통과 프록시     | 기존 MCP 서버 앞에서 인증·정책·기록만 추가            | Azure API Management, Agent Router, Kong plugin |
| API 변환        | REST·OpenAPI·Lambda 같은 기존 API를 MCP 도구로 바꿈   | AgentCore Gateway, Apigee, ContextForge, Unla   |
| 실행 관리       | 하위 서버를 컨테이너·Pod로 띄우고 수명주기를 관리     | Docker MCP Gateway, Microsoft MCP Gateway       |

gateway를 두면 클라이언트는 gateway 하나만 신뢰하면 되지만, gateway가 모든 도구 호출과 자격증명을 보게 됩니다. gateway가 뚫리면 묶인 서버 전체가 함께 노출되므로 gateway 자체를 가장 높은 등급의 자산으로 관리합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 3. 사양이 중간 장비에 요구하는 것

아래는 MCP `2026-07-28` 버전 사양에서 gateway 설계에 직접 걸리는 규칙입니다(확인일 2026-12-14). MUST·SHOULD는 사양 원문의 요구 수준입니다.

| 영역           | 사양 내용                                                                                                                                                     | gateway 설계에 주는 뜻                                                                |
|----------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------|
| 프록시 동의    | 제3자 API에 접속하는 MCP proxy server는 클라이언트별 동의(per-client consent)를 구현해야 함(MUST)                                                             | 사용자별로 승인한 `client_id`를 저장하고 제3자 인가 전에 확인                         |
| 토큰 전달 금지 | 서버는 자기에게 발급되지 않은 토큰을 받거나 다른 곳으로 넘기면 안 됨(MUST NOT), 토큰의 audience를 검증해야 함(MUST)                                           | 클라이언트 토큰을 하위 서버로 그대로 넘기지 않고 따로 발급                            |
| stdio 프록시   | stdio 전송을 중계하는 proxy 서비스는 추가 보안 통제를 두어야 함(SHOULD)                                                                                       | 실행 명령 허용 목록, 샌드박스, 실행 기록                                              |
| 세션 없음      | `Mcp-Session-Id`와 `initialize`가 없어지고, 서버는 관련 요청이 같은 연결·프로세스를 다시 쓰기를 요구하지 않아야 함(SHOULD NOT)                                | sticky session 없이 수평 확장 가능. 옛 버전 서버와 섞이면 예외                        |
| 헤더 복사      | 본문 일부를 `Mcp-Method`·`Mcp-Name` 같은 HTTP 헤더로 복사해 중간 장비가 본문을 파싱하지 않고 라우팅·검사하게 함                                               | 헤더로 정책을 걸면 버전 헤더를 확인하고, 헤더·본문 검증이 없는 옛 버전은 거부(SHOULD) |
| 모르는 헤더    | 인식하지 못한 `Mcp-Param-{Name}` 헤더는 그대로 전달해야 함(MUST)                                                                                              | gateway가 임의로 헤더를 지우지 않음                                                   |
| 캐시 범위      | 목록 결과의 `cacheScope`가 `private`이면 다중 사용자 gateway 같은 공유 캐시가 다른 사용자에게 내주면 안 됨(MUST NOT)                                          | 캐시 키에 사용자·권한을 포함                                                          |
| 도구 목록      | `tools/list`는 연결마다 달라지면 안 되지만 요청에 실린 권한에 따라 달라질 수 있음(MAY)                                                                        | 권한별로 걸러진 목록을 돌려주는 설계가 사양과 맞음                                    |
| 이름 충돌      | 여러 서버의 도구를 모으는 클라이언트·proxy는 충돌을 만날 수 있으며 서버 식별자 접두사 같은 구분 방법을 구현해야 함(SHOULD), `serverInfo.name`은 고유하지 않음 | 접두사는 gateway가 관리하는 고유 ID로 붙이고, 이름은 128자·`A-Za-z0-9_-.` 범위 유지   |

이름 접두사 형식은 표준이 없어 제품마다 다릅니다. 예를 들어 AWS AgentCore Gateway는 `대상이름___도구이름`(밑줄 3개), Cloudflare MCP Server Portals는 `서버ID_원래이름`(첫 밑줄 기준 분리)을 씁니다. 클라이언트 쪽 프롬프트나 허용 규칙이 도구 이름에 의존하면 gateway를 바꿀 때 함께 고쳐야 합니다.

🟡 주의: 클라이언트·서버가 아직 `2025-11-25` 또는 그 이전 버전이면 세션 헤더가 남아 있어 부하 분산에 sticky session이 필요할 수 있습니다. gateway가 두 버전을 함께 받는지, 버전을 변환하는지는 제품 문서로 확인합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 4. 오픈소스 gateway

GitHub API와 각 README로 확인한 값입니다(확인일 2026-12-14, 별 수는 근사치). 2026-12-22에 GitHub 릴리스 API로 다시 조회해 mcp-proxy 버전만 바꿨습니다.

| 프로젝트               | 라이선스   | 최신 버전(날짜)                   | 언어       | 특징                                                                                                                           |
|------------------------|------------|-----------------------------------|------------|--------------------------------------------------------------------------------------------------------------------------------|
| agentgateway           | Apache-2.0 | v1.8.1 (2026-12-01)               | Rust       | Linux Foundation 프로젝트. MCP·A2A·LLM 트래픽, stdio·HTTP 연합, JWT·API key·OAuth, CEL 기반 RBAC, OTel, Kubernetes Gateway API |
| IBM ContextForge       | Apache-2.0 | v1.1.3 (2026-12-09)               | Python     | MCP·REST·gRPC를 묶는 registry 겸 proxy, REST·gRPC를 가상 MCP 서버로 변환, 관리 UI, Helm                                        |
| Docker MCP Gateway     | MIT        | v0.44.3 (2026-10-26, 시험판 표시) | Go         | `docker mcp` CLI plugin. 서버별 컨테이너 격리, 비밀 검사, 이미지 서명 검증, 도구 켜고 끄기                                     |
| Agent Router           | Apache-2.0 | v1.3.0 (2026-11-18)               | Go         | 옛 Envoy AI Gateway. Envoy 기반, `MCPRoute`로 집계·도구 필터·OAuth, CEL 권한                                                   |
| Microsoft MCP Gateway  | MIT        | v1.0.1 (2026-11-16)               | C#         | Kubernetes용 reverse proxy와 서버 수명주기 관리, Entra ID 인증과 앱 역할 RBAC                                                  |
| mcp-proxy (sparfenyuk) | MIT        | v0.15.3 (2026-12-21)              | Python     | stdio ↔ Streamable HTTP·SSE 전송 브리지, 이름 붙인 서버 여러 개 노출                                                           |
| Unla (AmoyLab)         | MIT        | v0.10.0 (2026-08-04)              | TypeScript | 기존 MCP 서버와 REST API를 코드 수정 없이 MCP로 노출, 관리 UI                                                                  |

알아 둘 점은 다음과 같습니다.

- Envoy AI Gateway는 Agent Router로 이름이 바뀌어 Agentic AI Foundation 프로젝트가 되었습니다. README는 CRD·`aigw` CLI·Helm chart·이미지 이름은 그대로라고 적습니다. MCP 지원은 v0.4.0(2025-11-07)에 들어왔고 v1.0.0(2026-06-23)이 첫 정식 버전입니다.
- Docker MCP Gateway의 GitHub 릴리스는 모두 시험판(prerelease)으로 표시되어 "latest release" API로는 나오지 않습니다. Docker Desktop의 MCP Toolkit이 이 plugin을 씁니다.
- Microsoft MCP Gateway v1.0.x는 README상 `2026-07-28` 버전 클라이언트가 필요한 호환성 변경을 담고 있습니다.
- Kong의 MCP plugin(`ai-mcp-proxy`, `ai-mcp-oauth2`)은 공식 문서상 AI Gateway Enterprise 전용이고 Kong Gateway 3.12부터 제공됩니다. 오픈소스 Kong에는 없습니다.
- MetaMCP(metatool-ai/metamcp)는 2026-12 기준 저장소가 보관(archived) 상태라 새로 도입할 대상에서 뺐습니다.
- 공식 MCP 클라이언트 지원 표의 "Platforms and gateways" 항목에는 agentgateway, ToolHive, Archestra가 올라 있습니다. 이 표는 확장 기능 지원을 보여 주며 gateway 품질 평가가 아닙니다.

[⬆ 목차로 돌아가기](#목차)

---

## 5. 관리형 서비스

클라우드 API 관리 제품이 MCP를 받아들이는 방식은 크게 "기존 API를 MCP로 변환"과 "기존 MCP 서버 앞의 통과 프록시"로 나뉩니다(확인일 2026-12-14).

| 서비스                        | 상태                        | 주요 기능                                                                                           | 인증                                                                    |
|-------------------------------|-----------------------------|-----------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------|
| AWS Bedrock AgentCore Gateway | AgentCore 정식 출시 2025-10 | OpenAPI·Smithy·Lambda·API Gateway를 MCP 도구로 변환, 기존 MCP 서버를 묶는 집계, 의미 기반 도구 검색 | 들어오는 쪽 JWT 또는 IAM, 나가는 쪽 IAM 역할·OAuth                      |
| Azure API Management          | 정식 출시 2025-11           | REST API를 MCP 서버로 노출, 기존 MCP 서버 통과. 도구만 지원하고 resources·prompts는 미지원          | `validate-jwt`(Entra ID 등)·구독 키, 하위는 키·OAuth                    |
| Cloudflare MCP Server Portals | 정식 출시 2026-09-24        | 여러 서버를 `/mcp` 하나로 통합, 도구 끄기·허용 목록·별칭, 검색·실행 두 도구로 줄이는 Code Mode, DLP | Cloudflare Access 정책, 하위 서버는 사용자별 OAuth 또는 관리자 자격증명 |
| Google Apigee (MCP in Apigee) | 정식 출시 2026-03-31        | OpenAPI 3.0 기반 API 프록시를 MCP 도구로 노출, API hub 자동 등록, `2026-07-28` 버전 지원            | OAuth 2.1·OIDC, Protected Resource Metadata                             |

- 요금은 각 서비스 요금 페이지를 확인합니다. 이 문서는 요금을 확인하지 않았습니다.
- Cloudflare 문서는 portal 주소 대신 하위 서버 주소로 직접 접속하면 portal 정책을 우회할 수 있다고 경고합니다. 하위 서버는 portal 경유 요청만 받게 막습니다. 다른 관리형 서비스도 같은 원칙이 적용됩니다.
- GitHub Copilot은 기업 관리 설정으로 MCP 서버 허용 목록을 둘 수 있고, Azure API Center 같은 사내 registry 주소를 지정하는 기능은 공개 미리보기입니다. gateway와 함께 "등록된 서버만 쓰게 하는" 통제로 씁니다.

### registry와의 관계

공식 MCP Registry(`registry.modelcontextprotocol.io`)는 공개 MCP 서버의 메타데이터(`server.json`)를 모으는 목록입니다. 공식 문서는 아직 미리보기 단계로 호환성 변경이나 데이터 초기화가 있을 수 있고, 호스트 애플리케이션이 직접 소비하라고 만든 것이 아니며, 비공개 서버는 다루지 않는다고 적습니다. 같은 OpenAPI 명세를 구현한 사내 registry를 두고 gateway가 그 목록을 허용 목록·catalog로 쓰는 구성이 일반적입니다.

연결 전에 서버를 알아보는 방법으로 Server Cards 확장(SEP-2127, Final)이 있습니다. 권장 위치는 `<Streamable HTTP 주소>/server-card`이고 도구 목록은 일부러 담지 않습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 6. 고르는 기준

```text
도구 몇 개를 한 PC에서 원격 클라이언트와 나눠 쓰려 함
  -> 전송 브리지(mcp-proxy) 또는 Docker MCP Gateway

팀·조직의 여러 클라이언트가 같은 서버 묶음을 써야 함
  +-- 이미 Kubernetes·Envoy 기반 ingress가 있음 -> agentgateway, Agent Router
  +-- 관리 UI와 REST·gRPC 변환이 필요함        -> ContextForge
  +-- 이미 쓰는 클라우드 API 관리 제품이 있음  -> 그 제품의 MCP 기능(5절)

기존 REST API를 MCP로 열어야 함
  -> API 변환 기능(AgentCore, Azure APIM, Apigee, ContextForge, Unla)
```

| 확인 항목     | 질문                                                                            |
|---------------|---------------------------------------------------------------------------------|
| 사양 버전     | 클라이언트·서버가 쓰는 버전(`2025-11-25`, `2026-07-28`)을 gateway가 모두 받는가 |
| 전송          | stdio 서버를 직접 실행하는가, 원격 HTTP 서버만 중계하는가                       |
| 인증          | 들어오는 인증 방식과 사내 IdP 연동, 하위 서버용 자격증명 보관 위치              |
| 권한          | 사용자·그룹별 도구 필터와 `tools/list` 결과 필터를 모두 지원하는가              |
| 기록          | 호출자·도구·인자·결과 크기를 남기는가, 인자에 섞인 민감 정보를 가리는가         |
| 격리          | 하위 서버를 컨테이너·샌드박스로 실행하는가, 네트워크 egress를 제한하는가        |
| 운영 형태     | 단일 바이너리·컨테이너·Kubernetes·관리형 중 무엇이며 고가용성 구성이 가능한가   |
| 프로젝트 상태 | 라이선스, 최근 릴리스, 보관 여부, 상용 전용 기능 여부                           |

[⬆ 목차로 돌아가기](#목차)

---

## 7. 최소 구성 예

아래 명령은 각 프로젝트 README에 있는 형태이며 이 문서에서 실행하지 않았습니다. 설치 전에 README와 릴리스 노트에서 현재 버전의 옵션을 확인합니다.

### stdio 서버 하나를 HTTP로 노출 (mcp-proxy)

```bash
uv tool install mcp-proxy

# 기본 바인드 주소는 127.0.0.1, 기본 서버는 루트 경로에 노출(Streamable HTTP는 /mcp, SSE는 /sse)
mcp-proxy --port=8080 uvx mcp-server-fetch

# 이름 붙인 서버 여러 개는 /servers/<이름>/ 아래에 노출(Streamable HTTP는 /servers/<이름>/mcp)
mcp-proxy --port=8080 --named-server fetch 'uvx mcp-server-fetch' --named-server fetch2 'uvx mcp-server-fetch'
```

`0.0.0.0` 같은 전체 주소로 열려면 `--allowed-host`로 클라이언트가 쓸 Host 값을 지정해야 합니다. mcp-proxy는 기본 상태에서 클라이언트를 인증하지 않습니다. `MCP_PROXY_AUTH_TOKEN`(또는 `--auth-bearer-token`)으로 공유 Bearer 토큰을 요구할 수 있지만 사용자 구분이나 MCP OAuth는 아니므로, 외부에 열 때는 토큰을 켜고 TLS와 인증을 거는 reverse proxy 뒤에 둡니다.

### 여러 서버를 컨테이너로 묶기 (Docker MCP Gateway)

```bash
docker mcp gateway run --port 8080 --transport streaming
```

`streaming` 전송은 Bearer 토큰을 요구합니다. `MCP_GATEWAY_AUTH_TOKEN`으로 정하거나, 비워 두면 시작 로그에 나오는 토큰을 클라이언트의 `Authorization: Bearer` 헤더에 넣습니다. Docker Desktop 없이 쓰는 방법과 profile·catalog 지정은 README의 안내를 따릅니다.

### stdio 서버를 ContextForge로 연결

```bash
# 먼저 설치: pip install mcp-contextforge-gateway (가상 환경 권장)
python3 -m mcpgateway.translate --stdio "uvx mcp-server-git" --expose-streamable-http --port 9000   # 접속 경로 /mcp
```

ContextForge 본체는 JWT 서명 키와 인증 정보 암호화 키를 환경변수로 넣지 않으면 시작하지 않습니다. 키는 비밀 저장소에서 주입하고 설정 파일에 적지 않습니다.

### 클라이언트에서 gateway 등록

gateway 주소 하나만 등록하면 묶인 도구 전체를 씁니다.

```bash
# Claude Code
claude mcp add --transport http my-gateway https://gateway.example.com/mcp

# Codex
codex mcp add my-gateway --url https://gateway.example.com/mcp
```

Gemini CLI는 `settings.json`의 `mcpServers`에 `httpUrl`로 등록합니다.

```json
{ "mcpServers": { "my-gateway": { "httpUrl": "https://gateway.example.com/mcp" } } }
```

[⬆ 목차로 돌아가기](#목차)

---

## 8. 운영 점검표

### 인증과 자격증명

- [ ] 외부에 여는 gateway는 모든 요청에 클라이언트 인증을 요구한다
- [ ] 클라이언트 토큰을 하위 서버로 그대로 넘기지 않고, 하위 서버용 자격증명은 gateway가 따로 보관한다
- [ ] 제3자 API용 단일 OAuth 클라이언트를 쓰면 사용자별 동의 기록과 `redirect_uri` 정확 일치 검사를 둔다
- [ ] 서명 키·하위 서버 비밀은 비밀 저장소에서 주입하고 교체 절차가 있다

### 권한과 노출

- [ ] 사용자·그룹별 도구 허용 목록이 있고 `tools/list` 결과도 같은 기준으로 걸러진다
- [ ] 쓰기·삭제 도구는 기본 비활성이고 필요한 그룹에만 연다
- [ ] 하위 서버는 gateway 경유 요청만 받도록 네트워크로 막혀 있다(직접 접속 우회 차단)
- [ ] 도구 이름 접두사 규칙을 정했고 클라이언트 쪽 허용 규칙과 맞춰 두었다

### 실행과 격리

- [ ] stdio 서버 실행 명령은 허용 목록으로만 실행된다
- [ ] 하위 서버는 컨테이너·샌드박스에서 최소 권한으로 돌고 egress가 제한된다
- [ ] 서버 이미지·패키지의 출처와 버전을 고정하고 갱신 절차가 있다

### 기록과 가용성

- [ ] 호출자·도구·시각·결과 상태를 남기고, 인자의 민감 정보는 가린다
- [ ] 호출 횟수 제한과 응답 시간 제한이 있다
- [ ] gateway 장애 시 영향 범위(묶인 서버 전체)를 알고 이중화 또는 복구 절차가 있다
- [ ] 사양 버전이 바뀔 때 gateway와 하위 서버의 지원 버전을 함께 확인한다

도구 결과에 섞인 지시문(간접 프롬프트 주입)은 gateway를 둔다고 사라지지 않습니다. 관련 위험은 [AI 에이전트 보안 위험](../07_ai_transformation/agent_security_risks.md)을 함께 봅니다.

[⬆ 목차로 돌아가기](#목차)

---

## 9. 미확인

- 공식 커뮤니티의 Gateways 관심 그룹은 다른 작업 그룹 페이지에서 언급만 확인했고 독립 소개 페이지는 확인하지 못했습니다.
- AWS AgentCore Gateway 단독의 정식 출시일, Cloudflare MCP Server Portals의 요금제 조건, Apigee의 기존 MCP 서버 통과 지원 여부는 확인하지 못했습니다.
- Azure API Management의 정식 출시 공지는 Microsoft 원문이 아니라 공지 모음 사이트에서만 확인했습니다.
- Docker MCP Gateway의 OpenTelemetry 지원 내용, Agent Router의 MCP 전용 단독 실행 명령은 README에서 확인하지 못했습니다.
- 공식 MCP Registry v0.1 API의 동결 시점은 공식 원문으로 확인하지 못했습니다.
- 어떤 제품도 설치·실행해 보지 않았습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 참고 자료

- MCP: [Security Best Practices](https://modelcontextprotocol.io/specification/2026-07-28/basic/security_best_practices) — ★★★☆☆ (확인일 2026-12-14)
- MCP: [Authorization](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization) — ★★★☆☆ (확인일 2026-12-14)
- MCP: [Streamable HTTP](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http) — ★★★☆☆ (확인일 2026-12-14)
- MCP: [Server Features: Tools](https://modelcontextprotocol.io/specification/2026-07-28/server/tools) — ★★★☆☆ (확인일 2026-12-14)
- MCP: [Key Changes 2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28/changelog) — ★★★☆☆ (확인일 2026-12-14)
- MCP: [SEP-2549 TTL for list results](https://modelcontextprotocol.io/seps/2549-TTL-for-list-results), [SEP-2127 Server Cards](https://modelcontextprotocol.io/seps/2127-mcp-server-cards) — ★★★☆☆ (확인일 2026-12-14)
- MCP: [Interceptors Working Group](https://modelcontextprotocol.io/community/working-groups/interceptors), [Client matrix](https://modelcontextprotocol.io/extensions/client-matrix), [MCP Registry](https://modelcontextprotocol.io/registry/about) — ★★★☆☆ (확인일 2026-12-14)
- GitHub: [agentgateway](https://github.com/agentgateway/agentgateway), [IBM ContextForge](https://github.com/IBM/mcp-context-forge), [Docker MCP Gateway](https://github.com/docker/mcp-gateway), [Agent Router](https://github.com/theagentrouter/agent-router), [Microsoft MCP Gateway](https://github.com/microsoft/mcp-gateway), [mcp-proxy](https://github.com/sparfenyuk/mcp-proxy), [Unla](https://github.com/AmoyLab/Unla) — ★★★☆☆ (확인일 2026-12-14)
- Kong: [AI MCP Proxy plugin](https://developer.konghq.com/plugins/ai-mcp-proxy/) — ★★★☆☆ (확인일 2026-12-14)
- AWS: [Amazon Bedrock AgentCore Gateway](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway.html) — ★★★☆☆ (확인일 2026-12-14)
- Microsoft: [MCP server support in Azure API Management](https://learn.microsoft.com/en-us/azure/api-management/mcp-server-overview) — ★★★☆☆ (확인일 2026-12-14)
- Cloudflare: [MCP server portals](https://developers.cloudflare.com/cloudflare-one/access-controls/ai-controls/mcp-portals/) — ★★★☆☆ (확인일 2026-12-14)
- Google Cloud: [MCP in Apigee overview](https://docs.cloud.google.com/apigee/docs/api-platform/apigee-mcp/apigee-mcp-overview) — ★★★☆☆ (확인일 2026-12-14)
- GitHub Docs: [Configure MCP server access](https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-mcp-usage/configure-mcp-server-access) — ★★★☆☆ (확인일 2026-12-14)
- 관련 문서: [MCP 프로토콜 가이드](mcp_protocol_guide.md), [MCP 서버 도입·운영 점검](../07_ai_transformation/mcp_server_adoption_checklist.md), [도구 간 skill 공유](agent_skills_cross_tool_portability.md), [Reverse Proxy](../02_infrastructure/web_server/reverse_proxy.md)

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-12-14

**마지막 업데이트**: 2026-12-22

© 2026 siasia86. Licensed under CC BY 4.0.
