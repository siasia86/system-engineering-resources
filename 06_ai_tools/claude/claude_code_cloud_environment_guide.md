# Claude Code 클라우드 작업 환경
<!-- reference: _reference/claude_code_official_notes.md -->

클라우드 세션은 내 컴퓨터가 아니라 Anthropic이 관리하는 가상 머신(VM)에서 도는 Claude Code 세션입니다. 컴퓨터를 꺼도 계속 일합니다. 이 문서는 시작하는 곳 → GitHub 연결 → 환경 설정 → 비밀값 → setup script → VM → 넘어오는 설정 → 세션 수명 → 제한 순서로 정리합니다.

- 기준: 공식 문서(확인일 2026-12-28). 화면 이름과 VM 사양은 바뀔 수 있습니다
- 예제 시험: 미실행. 클라우드 환경을 만들거나 세션을 실행하지 않았고 공식 문서와 대조했습니다

## 목차

| 섹션                                                                                       |
|--------------------------------------------------------------------------------------------|
| [1. 개념](#1-개념) / [2. 시작하기](#2-시작하기) / [3. GitHub 연결](#3-github-연결)         |
| [4. 환경과 네트워크](#4-환경과-네트워크) / [5. 환경 변수와 비밀값](#5-환경-변수와-비밀값)  |
| [6. setup script](#6-setup-script) / [7. VM 사양](#7-vm-사양)                              |
| [8. 넘어오는 설정](#8-넘어오는-설정) / [9. 세션 수명](#9-세션-수명) / [10. 제한](#10-제한) |

---

## 1. 개념

```text
[browser / desktop / mobile / CLI]
              |
              v
   +----------------------------+        +------------------+
   | cloud VM (per session)     |------->| GitHub proxy     |--> GitHub
   |  repo clone + Claude Code  |        +------------------+
   |  settings from environment |------->  allowed domains (network access level)
   +----------------------------+
```

| 구분      | 클라우드 세션                       | 내 컴퓨터의 세션      |
|-----------|-------------------------------------|-----------------------|
| 실행 위치 | Anthropic VM(또는 조직 self-hosted) | 내 컴퓨터             |
| 파일      | GitHub에서 clone한 저장소           | 로컬 폴더             |
| 설정      | 저장소와 클라우드 환경              | `~/.claude/`와 저장소 |
| 컴퓨터 끔 | 계속 실행                           | 멈춤                  |
| 비용      | 플랜 사용량 한도(VM 별도 요금 없음) | 플랜 한도 또는 종량제 |

- 사용 가능: Pro·Max·Ultra·Team, Claude Code가 포함된 좌석의 Enterprise. Team·Enterprise는 Owner가 클라우드 세션을 켜야 합니다.
- 여러 세션을 동시에 돌리면 같은 한도를 그만큼 빨리 씁니다([토큰 사용량 가이드](./claude_token_usage_guide.md)).

[⬆ 목차로 돌아가기](#목차)

---

## 2. 시작하기

| 시작하는 곳 | 방법                                                                  |
|-------------|-----------------------------------------------------------------------|
| 브라우저    | [claude.ai/code](https://claude.ai/code)                              |
| 데스크톱 앱 | 환경 선택에서 **Cloud** 아래의 환경 선택                              |
| 모바일      | Claude 앱의 **Code** 탭                                               |
| 터미널      | `claude --cloud "<할 일>"`                                            |
| 예약        | 예약 작업(scheduled tasks, research preview)이 클라우드 세션으로 실행 |

터미널에서는 다음과 같이 씁니다. `claude auth login`으로 로그인해 있어야 합니다.

```bash
claude --cloud "실패하는 테스트를 고치고 PR을 만들어 줘"
claude --teleport              # 클라우드 세션을 골라 터미널로 가져오기
```

- `--cloud`는 현재 폴더의 GitHub 원격을 현재 branch로 clone합니다. **먼저 push**합니다.
- `claude -p "<메시지>" --cloud <session-id>`로 실행 중인 세션에 후속 지시를 보냅니다.
- `--teleport`(세션 안에서는 `/teleport`, `/tp`)는 클라우드 → 터미널 한 방향입니다. 터미널 세션을 클라우드로 보낼 수는 없습니다.
- GitHub 저장소가 아니면 `CCR_FORCE_BUNDLE=1`로 로컬 저장소를 묶어 올립니다. 100MB 미만, 추적하지 않는 파일 제외, 결과를 push할 수 없습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 3. GitHub 연결

clone과 PR 생성에는 GitHub(또는 Team·Enterprise의 GitHub Enterprise Server)이 필요합니다.

| 방법         | 접근 범위                                     | 되는 것                   |
|--------------|-----------------------------------------------|---------------------------|
| GitHub App   | 공개 저장소 전체 + App을 설치한 비공개 저장소 | auto-fix, Projects 포함   |
| `/web-setup` | 내 `gh` 토큰이 접근할 수 있는 모든 저장소     | App이 필요한 기능은 안 됨 |

- 브라우저의 첫 설정은 GitHub App을 씁니다.
- `/web-setup`은 `gh` 토큰을 Anthropic에 보내 암호화해 저장합니다. 토큰의 권한 범위가 넓으면 그만큼 넓게 접근합니다.
- 연결 해제는 claude.ai의 connector 설정(`claude.ai/customize/connectors`)에서 합니다.

[⬆ 목차로 돌아가기](#목차)

---

## 4. 환경과 네트워크

**환경(environment)**은 여러 세션이 함께 쓰는 설정 묶음입니다. claude.ai/code의 환경 선택기에서 **Add environment**로 만들고, 항목의 설정 아이콘으로 고칩니다. CLI의 `/remote-env`는 기본 환경을 고릅니다.

| 항목                  | 내용                                |
|-----------------------|-------------------------------------|
| Network access        | 바깥 접속 허용 수준                 |
| Setup script          | 세션 VM을 준비하는 명령             |
| Environment variables | 세션에 넣을 환경 변수               |
| Network secrets       | VM에 두지 않고 요청에 붙이는 비밀값 |
| Who can use it        | 환경 공유 범위                      |

| 네트워크 수준 | 접속 가능한 곳                                                                              |
|---------------|---------------------------------------------------------------------------------------------|
| None          | 세션 네트워크로는 바깥 접속 없음                                                            |
| Limited       | 직접 지정한 도메인. **Allow package managers**를 켜면 기본 허용 목록 추가. **기본값**(켜짐) |
| Full          | 모든 도메인                                                                                 |

- 기본 허용 목록에는 GitHub·GitLab·Bitbucket, container registry, 클라우드 제공자, npm·PyPI·RubyGems·crates.io·Go·Maven/Gradle, Ubuntu 저장소 등이 들어 있습니다.
- **Allowed domains**는 한 줄에 하나씩 씁니다. 앞에 `*.`을 붙이면 모든 하위 도메인입니다. `*` 하나만 쓰면 Full과 같습니다.
- 예전의 "Trusted" 설정은 Allow package managers를 켠 Limited로 열립니다.
- None이어도 GitHub(전용 proxy), 내가 켠 MCP connector(Anthropic 서버 경유), network secret 대상, Claude Code 자신의 API 호출은 됩니다.

GitHub proxy의 규칙입니다. 실제 토큰은 VM에 들어오지 않습니다.

- branch 삭제와 tag 같은 branch 밖의 push는 거부합니다. **어느 branch를 갱신하는지는 제한하지 않으므로** `main` 보호는 GitHub의 branch protection으로 합니다.
- 세션에 열지 않은 저장소는 403이 됩니다.
- GraphQL은 거부합니다. `gh pr`·`gh issue`는 실패하므로 `gh api`를 씁니다.

[⬆ 목차로 돌아가기](#목차)

---

## 5. 환경 변수와 비밀값

환경 변수는 `.env` 형식으로 한 줄에 `KEY=value` 하나씩 씁니다. `#`이 들어가거나 여러 줄인 값은 따옴표로 묶습니다.

```text
DATABASE_URL=postgres://localhost:5432/myapp
LOG_LEVEL=debug
```

- 🟡 **환경을 쓰는 사람은 누구나 값을 읽을 수 있습니다.** 비밀값을 넣지 않습니다.
- 값은 세션을 만들 때와 VM이 시작할 때 읽습니다. 수정한 값은 VM이 다시 만들어진 뒤에 반영됩니다.
- `ANTHROPIC_API_KEY`는 Anthropic이 운영하는 환경에서 세션의 명령에 전달되지 않습니다.

비밀값은 **Network secrets**에 둡니다. 값은 VM 밖에 저장되고, 지정한 대상으로 나가는 요청에 header로 붙습니다(기본 `Authorization: Bearer`).

- 저장한 뒤에는 값을 다시 볼 수 없습니다.
- GitHub, `api.anthropic.com`, `registry.npmjs.org`·`pypi.org` 같은 패키지 저장소 요청에는 붙지 않습니다.
- self-hosted 환경과 고객 관리 암호화 키(CMEK) 조직에서는 쓸 수 없습니다.

[⬆ 목차로 돌아가기](#목차)

---

## 6. setup script

새 세션에서 Claude Code가 시작하기 **전에** 실행하는 Bash 스크립트입니다. Ubuntu 24.04에서 root로 실행됩니다.

```bash
#!/bin/bash
apt update && apt install -y shellcheck
```

- 종료 코드가 0이어야 합니다. 캐시되려면 약 5분 안에 끝나야 합니다. 파일로 올릴 때는 64KB까지입니다.
- 결과 파일 시스템은 캐시되어 다음 세션이 다시 씁니다. 스크립트나 허용 도메인이 바뀌거나 약 2일이 지나면 다시 만듭니다. 백그라운드 프로세스는 캐시되지 않습니다.
- 쉬던 VM을 복원할 때는 다시 실행하지 않습니다.

| 비교      | setup script                 | SessionStart hook          |
|-----------|------------------------------|----------------------------|
| 설정 위치 | 클라우드 환경 화면           | 설정 파일(`settings.json`) |
| 실행 시점 | Claude Code 시작 전, 새 세션 | 시작 후, 시작·재개마다     |
| 실행 장소 | 클라우드만                   | 로컬과 클라우드            |

클라우드에서만 실행할 hook은 `CLAUDE_CODE_REMOTE`를 확인합니다. 클라우드 VM에서만 `true`입니다.

```bash
#!/bin/bash
if [ "$CLAUDE_CODE_REMOTE" != "true" ]; then
  exit 0
fi
npm ci
```

[⬆ 목차로 돌아가기](#목차)

---

## 7. VM 사양

세션마다 새 VM입니다(Ubuntu 24.04, x86_64). 사양은 공식 문서가 "대략"이라고 밝힌 상한입니다.

| 항목         | 내용                                                                              |
|--------------|-----------------------------------------------------------------------------------|
| CPU·메모리   | 4 vCPU, 16 GB RAM                                                                 |
| 디스크       | 30 GB                                                                             |
| 언어         | Python 3, Node.js 22(기본)·24, Ruby 3.x, PHP 8.3, OpenJDK 21, Go, Rust, GCC·Clang |
| container    | docker, dockerd, docker compose                                                   |
| 데이터베이스 | PostgreSQL 16, Redis 7.0 (설치만 됨. 직접 시작)                                   |
| 도구         | git, gh, jq, yq, ripgrep, tmux, Chrome for Testing                                |
| 없는 것 예   | .NET SDK                                                                          |

설치된 버전은 Claude에게 `check-tools` 실행을 시켜 확인합니다. 데이터베이스는 다음과 같이 시작합니다.

```bash
service postgresql start
service redis-server start
```

[⬆ 목차로 돌아가기](#목차)

---

## 8. 넘어오는 설정

클라우드 세션은 **저장소에 commit한 것**을 읽고, 내 컴퓨터의 `~/.claude/`는 읽지 않습니다.

| 넘어옴 (저장소)                                                    | 넘어오지 않음 (내 컴퓨터)                                |
|--------------------------------------------------------------------|----------------------------------------------------------|
| `CLAUDE.md`, `.claude/rules/`                                      | `~/.claude/CLAUDE.md`                                    |
| `.claude/skills/`, `agents/`, `commands/`                          | `~/.claude/skills`·`agents`·`commands`, 사용자 plugin    |
| `.mcp.json`                                                        | `claude mcp add`로 넣은 local·user MCP 서버              |
| `.claude/settings.json`의 deny·ask 규칙과 hook(저장소 하나인 세션) | allow 규칙, `additionalDirectories`, AWS SSO 같은 로그인 |

- 조직의 server-managed settings는 세션 시작 때 받아옵니다. MDM 같은 기기 관리 설정은 닿지 않습니다.
- Projects의 스레드는 저장소 설정을 더 적게 읽습니다([Projects 3절](./claude_code_projects.md#3-구성)).

[⬆ 목차로 돌아가기](#목차)

---

## 9. 세션 수명

| 상황            | 동작                                                                         |
|-----------------|------------------------------------------------------------------------------|
| 몇 분 활동 없음 | VM이 일시 정지. 이후 회수될 수 있음(시점은 공개돼 있지 않음)                 |
| 회수 후 재개    | 대화와 MCP 작업 추적은 복원. **백그라운드 작업과 VM에만 있던 파일은 사라짐** |
| 보관            | 목록에서 숨김. 보관 목록에서 되돌릴 수 있음                                  |
| 삭제            | 되돌릴 수 없음                                                               |

- 남길 결과는 **commit하고 push**합니다.
- PR은 변경 카드의 **Create PR**로 만듭니다. auto-fix(CI 실패·리뷰 댓글 대응)는 GitHub App이 필요하며, Claude의 답 댓글은 내 GitHub 계정으로 올라갑니다.
- 공유: Team·Enterprise는 Private·Team, Pro·Max·Ultra는 Private·Public입니다. 공유를 멈추려면 Private으로 바꿉니다. **보관해도 링크는 닫히지 않습니다.**

[⬆ 목차로 돌아가기](#목차)

---

## 10. 제한

| 항목                       | 내용                                         |
|----------------------------|----------------------------------------------|
| 데이터 미보관(ZDR) 조직    | 클라우드 세션 기능과 `/web-setup` 사용 불가  |
| 고객 관리 암호화 키(CMEK)  | 클라우드 세션 시작 불가                      |
| Bedrock·Vertex 같은 제공자 | `--cloud` 사용 불가                          |
| GitHub 외 호스트           | bundle로 올릴 수 있으나 push 불가            |
| 다른 조직의 Console API 키 | None·Limited 환경에서 403(2026-12-14 주부터) |
| 접속 IP 허용 목록          | 확인한 공식 문서에 설명 없음                 |

[⬆ 목차로 돌아가기](#목차)

---

## 함께 보기

- [Claude Code 데스크톱 앱](./claude_code_desktop_guide.md) — Local·SSH·Cloud 실행 위치
- [Claude Code의 Projects](./claude_code_projects.md) — 클라우드 스레드 여러 개를 조정
- [Claude Code 설정 파일](./claude_code_settings_guide.md) — 설정 층과 hook
- [토큰 사용량 가이드](./claude_token_usage_guide.md) — 한도와 확인 방법

---

## 참고 자료

- [_reference/claude_code_official_notes.md](../../_reference/claude_code_official_notes.md) — 검증 근거 노트
- Claude Code on the web: [code.claude.com/docs/en/claude-code-on-the-web](https://code.claude.com/docs/en/claude-code-on-the-web) — ★★★☆☆ (확인일 2026-12-28)
- Web quickstart: [code.claude.com/docs/en/web-quickstart](https://code.claude.com/docs/en/web-quickstart) — ★★★☆☆ (확인일 2026-12-28)
- Cloud environments: [code.claude.com/docs/en/cloud-environments](https://code.claude.com/docs/en/cloud-environments) — ★★★☆☆ (확인일 2026-12-28)
- Share sessions: [code.claude.com/docs/en/share-sessions](https://code.claude.com/docs/en/share-sessions) — ★★★☆☆ (확인일 2026-12-28)

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-12-28

**마지막 업데이트**: 2026-12-28

© 2026 siasia86. Licensed under CC BY 4.0.
