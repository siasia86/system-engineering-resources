---
name: claude-code-official-notes
description: Anthropic Claude 모델 라인업·가격과 Claude Code의 설치·인증·권한·설정·확장·비대화형 실행 공식 참조 노트
tags:
  - claude
  - claude-code
  - anthropic
  - ai-agent
  - cli
last_checked: 2026-12-28
sources:
  - https://code.claude.com/docs/llms.txt
  - https://code.claude.com/docs/en/overview.md
  - https://code.claude.com/docs/en/setup.md
  - https://code.claude.com/docs/en/authentication.md
  - https://code.claude.com/docs/en/platforms.md
  - https://code.claude.com/docs/en/permission-modes.md
  - https://code.claude.com/docs/en/settings.md
  - https://code.claude.com/docs/en/settings-reference.md
  - https://code.claude.com/docs/en/permissions.md
  - https://code.claude.com/docs/en/hooks.md
  - https://code.claude.com/docs/en/memory.md
  - https://code.claude.com/docs/en/skills.md
  - https://code.claude.com/docs/en/hooks-guide.md
  - https://code.claude.com/docs/en/sub-agents.md
  - https://code.claude.com/docs/en/mcp.md
  - https://code.claude.com/docs/en/headless.md
  - https://code.claude.com/docs/en/model-config.md
  - https://code.claude.com/docs/en/costs.md
  - https://platform.claude.com/docs/en/about-claude/models/overview.md
  - https://platform.claude.com/docs/en/about-claude/pricing.md
  - https://platform.claude.com/docs/en/about-claude/model-deprecations.md
  - https://platform.claude.com/docs/en/about-claude/models/choosing-a-model.md
  - https://platform.claude.com/docs/en/models/mythos-5-2/overview.md
  - https://www.anthropic.com/claude-fable-and-mythos-5-2
  - https://www.anthropic.com/news/claude-fable-5-mythos-5
  - https://www.anthropic.com/document/claude-fable-5-2-mythos-5-2-system-card
  - https://support.claude.com/en/articles/14604842
  - https://claude.com/pricing
  - https://code.claude.com/docs/en/quickstart.md
  - https://code.claude.com/docs/en/interactive-mode.md
  - https://code.claude.com/docs/en/common-workflows.md
  - https://code.claude.com/docs/en/best-practices.md
  - https://code.claude.com/docs/en/checkpointing.md
  - https://code.claude.com/docs/en/commands.md
  - https://code.claude.com/docs/en/plugins/install.md
  - https://github.com/anthropics/skills
  - https://github.com/anthropics/claude-plugins-official
  - https://code.claude.com/docs/en/desktop.md
  - https://code.claude.com/docs/en/claude-projects.md
  - https://code.claude.com/docs/en/desktop-linux.md
  - https://code.claude.com/docs/en/code-mode.md
  - https://code.claude.com/docs/en/cli-reference.md
  - https://github.com/anthropics/claude-code/releases
---

# Claude Code 공식 참조 노트

## 1. 버전 상태

- GitHub 최신 릴리스: `v2.1.339` (2026-12-07 게시, `gh api repos/anthropics/claude-code/releases/latest`, 확인일 2026-12-08).
- npm `@anthropic-ai/claude-code` dist-tags: `latest` 2.1.337, `stable` 2.1.332, `next` 2.1.339 (확인일 2026-12-08).
- 공식 문서의 설치 확인 예시 출력은 `2.1.211 (Claude Code)`이며, 이는 형식 예시입니다.
- CLI 도움말·실제 실행 대조는 하지 않았고 명령·옵션은 공식 문서 기준입니다.
- 문서에 버전 조건이 붙은 기능은 해당 버전을 함께 기록합니다. 예: 내장 기본 권한 모드 `auto`는 v2.1.283 이상.

## 2. 모델 라인업 (platform.claude.com, 확인일 2026-12-28)

| 모델              | API ID              | 입력 / 출력 (1M 토큰당)                 | 컨텍스트 | 최대 출력 | API 기본 effort | 지식 기준일 |
|-------------------|---------------------|-----------------------------------------|----------|-----------|-----------------|-------------|
| Claude Fable 5.2  | `claude-fable-5-2`  | $8 / $40                                | 1M       | 128K      | `high`          | 2026-06     |
| Claude Opus 5.6   | `claude-opus-5-6`   | $4 / $20                                | 1M       | 128K      | `medium`        | 2026-10     |
| Claude Sonnet 5.6 | `claude-sonnet-5-6` | $2 / $10                                | 1M       | 128K      | `medium`        | 2026-10     |
| Claude Haiku 5.5  | `claude-haiku-5-5`  | $0.10 / $0.50 (프롬프트 100K 토큰 이하) | 1M       | 128K      | `medium`        | 2026-06     |

- 공식 권장: 대부분의 작업은 Opus 5.6으로 시작하고, 어려운 추론·장시간 에이전트 작업이나 effort를 올린 Opus 5.6이 평가에서 부족하면 Fable 5.2.
- 캐시 쓰기(5분 / 1시간)·읽기(1M 토큰당): Fable 5.2 $10 / $16 / $0.20, Opus 5.6 $5 / $8 / $0.20, Sonnet 5.6 $2.50 / $4 / $0.10, Haiku 5.5 $0.125 / $0.20 / $0.01(100K 초과 $0.625 / $1 / $0.05, 입력 $0.50·출력 $2.50). Haiku의 프롬프트 길이는 캐시 토큰 포함, 요청마다 판정.
- Batch API 50% 할인. 4.6 이상은(Haiku 5.5 제외) 1M 전 구간 정가. `inference_geo: "us"`는 1.1배. 4.7 이상 새 tokenizer는 같은 텍스트에 약 30% 많은 토큰.
- fast mode: Fable 5.2 $16 / $80, Opus 5.6 $8 / $40, Opus 5 $10 / $50. Sonnet·Haiku 가격 없음.
- 도구 사용 시스템 프롬프트(auto/none): Opus·Sonnet 5.6 285, Haiku 5.5 286 토큰. 웹 검색 1,000회당 $10.
- effort: 답·도구 호출·생각 전체에 영향을 주는 신호. 생각 토큰은 출력으로 과금(표시 여부와 무관).
- Bedrock ID: `global.anthropic.claude-opus-5-6`·`claude-sonnet-5-6`·`claude-fable-5-2`, `anthropic.claude-haiku-5-5`. Google Cloud·Foundry·Claude Platform on AWS는 API ID.
- Claude Mythos: choosing-a-model 원문 "**Claude Mythos 5.2** (`claude-mythos-5-2`) offers the same capabilities only to organizations verified through Anthropic's verification programs, such as the Cyber Verification Program." 5.2 발표 원문 "Claude Fable and Claude Mythos are the same underlying model."
  - 판: 5.2(2026-11-09, $8 / $40, 지식 기준 2026-06), 5.1(2026-09-01, $10 / $50, 2026-06), 5(2026-06-09, $10 / $50, 2026-01). 사양·가격은 같은 판 Fable과 같음(1M, 128K, adaptive thinking 상시, API 기본 effort `high`). fast mode는 5.2만($16 / $80).
  - ID: Claude API·Google Cloud·Foundry는 `claude-mythos-5-2` 등, Bedrock은 `global.anthropic.claude-mythos-5-2`, `anthropic.claude-mythos-5-1`, `anthropic.claude-mythos-5`.
  - 종료 약속: 5.2 2027-11-09, 5.1 2027-09-01, 5 2027-06-09 이후. `claude-mythos-preview`(2026-04 Project Glasswing)는 2026-06-09 deprecated, 종료일 미발표.
  - 접근: CVP(사이버)·LSVP(생명과학). CVP 등급 Defense(조직·개인, Pro 이상·API)·Red Team(조직, 최대 75명, Enterprise·API)·Specialized(조직, 최대 25명, 미국 정부와 심사). Free 제외, 데이터 보관 필수(CVP 안내 2026-10-06 갱신본). 2026-12-15부터 Defense Access도 피싱 방지 MFA 필수, 고정·장기 API 키 불가. Mythos 등급 트래픽 30일 보관은 현재 CVP 안내에서 찾지 못해 미확인.
  - 시스템 카드(5.2): "Direct access to Claude Mythos 5.2 is limited to vetted individuals and organizations through our trusted access programs." CB-1 보호 적용.
  - Claude Code: model-config 문서에 Mythos 별칭·환경 변수 없음. 전체 ID 지정 가능 여부 미확인. Fable 안전 분류기가 막으면 자동 모델 전환.
- 이전 모델(Active): Fable 5.1·5, Opus 5.5·5, Opus 4.8·4.7·4.6, Sonnet 5.5·5, Sonnet 4.6, Haiku 4.5.
- 종료하지 않는 최소 날짜: Fable 5.2 2027-11-09, Opus·Sonnet 5.6 2027-12-21, Opus 5.5 2027-09-22, Sonnet 5.5 2027-09-28, Haiku 5.5 2027-10-07. 공개 모델은 종료 60일 전 고지.
- 폐기 일정: Opus 4.5(`claude-opus-4-5-20251101`) 2026-11-23 폐기 예고, 2027-01-22 종료 예정, 대체 `claude-opus-5-6`(보관 요건이 안 되면 `claude-opus-5-5`). Sonnet 4.5 2026-11-30 종료(Bedrock bedrock-runtime 예외), 대체 `claude-sonnet-5-6`. Opus 4.1·Sonnet 4·Opus 4 종료(일부 제공자 예외).

## 3. 구독과 비용 (claude.com/pricing, code.claude.com/costs)

- Claude Code는 모든 유료 플랜에 포함되며, 채팅과 사용량 한도를 공유합니다. 무료 플랜에는 포함되지 않습니다.
- 사용 가능 계정: Pro, Max, Ultra, Team, Enterprise, Claude Console(API 종량제). Bedrock·Google Cloud·Microsoft Foundry 같은 클라우드 제공자로도 사용할 수 있습니다.

| 플랜       | 가격                                                        | 사용량                     |
|------------|-------------------------------------------------------------|----------------------------|
| Pro        | 월 $20 (연간 결제 시 월 $17)                                | Free 대비 5시간당 5배 이상 |
| Max        | 월 $100 (월 $100 API 크레딧 포함)                           | Pro 대비 5배               |
| Ultra      | 월 $200 (월 $200 API 크레딧 포함)                           | 주간 기준 Pro 대비 10배    |
| Team       | Standard 좌석 $25 (연간 $20), Premium 좌석 $125 (연간 $100) | Premium은 Standard의 5배   |
| Enterprise | 좌석당 월 $20 + API 요금 기준 사용량                        | 연간 계약, 최소 20석       |

- 사용량 한도는 5시간 단위로 초기화되고, 유료 플랜에는 주간 한도가 추가됩니다. Ultra는 인증된 계정이면 5시간 한도 없이 주간 한도만 적용됩니다.
- 요금 페이지에는 Max 20배 단계가 없고 Max(5배) 위 단계가 Ultra입니다. Max·Ultra는 Fable을 주간 한도의 절반까지 포함하고, Pro는 Fable을 사용량 크레딧으로 씁니다(확인일 2026-12-08). setup 문서의 필요 계정은 Pro, Max, Ultra, Team, Enterprise, Console입니다.
- 기업 배포 평균 비용: 활성일 기준 개발자당 약 $13, 월 $150~250, 사용자 90%가 활성일당 $30 미만(costs 문서).

## 4. 설치와 업데이트 (setup)

- 지원 OS: macOS 13.0+, Windows 10 1809+ / Server 2019+, Ubuntu 20.04+, Debian 10+, Alpine 3.19+. RAM 4GB 이상, x64·ARM64.
- 권장 설치(native): `curl -fsSL https://claude.ai/install.sh | bash` (macOS·Linux·WSL). 자동 업데이트됩니다.
- 패키지 관리자: Homebrew `brew install --cask claude-code`(stable) 또는 `claude-code@latest`, WinGet `Anthropic.ClaudeCode`, apt·dnf·apk 저장소(`downloads.claude.ai/claude-code/{apt,rpm,apk}/{stable,latest}`). 패키지 관리자 설치는 기본적으로 자동 업데이트되지 않습니다.
- 저장소 서명 키 fingerprint: `31DDDE24DDFAB679F42D7BD2BAA929FF1A7ECACE`.
- npm 설치: `npm install -g @anthropic-ai/claude-code` (Node.js 18 이상).
- 확인: `claude --version`, 진단: `claude doctor`(세션 없이 읽기 전용 점검).
- 업데이트 채널: `autoUpdatesChannel`을 `latest`(기본) 또는 `stable`(약 1주 지연, 큰 회귀 제외)로 설정. `minimumVersion`으로 하한 고정. 자동 업데이트 끄기는 `DISABLE_AUTOUPDATER=1`, 모든 업데이트 차단은 `DISABLE_UPDATES`.
- native 설치는 `~/.local/bin/claude`를 `~/.local/share/claude/versions/` 안으로 연결하는 symlink로 관리합니다.

## 5. 인증 (authentication)

- 최초 실행 시 브라우저 로그인. `ANTHROPIC_API_KEY`가 있고 사용을 승인하면 로그인을 건너뜁니다.
- Linux 자격 증명 저장 위치: `~/.claude/.credentials.json` (파일 권한 `0600`). macOS는 Keychain, `CLAUDE_CONFIG_DIR` 지정 시 그 아래.
- 인증 우선순위(높은 순):
  1. 클라우드 제공자(`CLAUDE_CODE_USE_BEDROCK` / `_VERTEX` / `_FOUNDRY`)
  2. `ANTHROPIC_AUTH_TOKEN` (Bearer, LLM gateway용)
  3. `ANTHROPIC_API_KEY` (Console API 키)
  4. `apiKeyHelper` 스크립트 출력
  5. `CLAUDE_CODE_OAUTH_TOKEN` (`claude setup-token`으로 발급한 1년짜리 토큰, CI용)
  6. Anthropic profile·Workload Identity Federation 자격 증명
  7. `/login`으로 받은 구독 OAuth 자격 증명
- 구독 사용 중 `ANTHROPIC_API_KEY`가 설정돼 있으면 승인 후 API 키가 쓰입니다. `/status`로 현재 인증 방식을 확인합니다.

## 6. 권한 모드 (permission-modes)

| 모드                | 묻지 않고 실행하는 범위                                   | 용도                    |
|---------------------|-----------------------------------------------------------|-------------------------|
| `default` (Manual)  | 읽기만                                                    | 모든 작업 직접 검토     |
| `acceptEdits`       | 읽기, 파일 편집, `mkdir`·`touch`·`mv`·`cp` 등 파일 명령   | 검토하며 반복 수정      |
| `plan`              | 읽기 (+ auto 사용 가능 시 분류기가 승인한 명령)           | 변경 전 분석            |
| `auto`              | 전부, 별도 분류기(classifier) 모델이 백그라운드 안전 점검 | 장시간 작업             |
| `dontAsk`           | 작업 디렉터리 읽기와 사전 허용 도구만, 나머지는 거부      | 고정 허용 목록의 CI     |
| `bypassPermissions` | 전부                                                      | 격리된 컨테이너·VM 전용 |

- 시작 모드 결정 순서: `--permission-mode` 플래그 → 설정 파일 `permissions.defaultMode` → 내장 기본값.
- 내장 기본값: v2.1.283 이상의 대화형 터미널·VS Code 세션은 `auto`. `claude -p`는 feature flag를 받는 세션에서 `default`. 설정에서 `disableAutoMode`를 `"disable"`로 두면 `default`.
- auto 모드를 쓸 수 없는 조건이면 Manual로 시작합니다. 세션 중 `Shift+Tab`으로 모드를 순환합니다.

## 7. 설정과 지침 파일 (settings, memory)

- 설정 우선순위(높은 순): Managed settings → 명령행 `--settings` → `.claude/settings.local.json` → `.claude/settings.json` → `~/.claude/settings.json`. 목록 값은 덮어쓰지 않고 병합됩니다.
- `.claude/settings.local.json`은 Claude Code가 처음 쓸 때 전역 git exclude에 추가합니다.
- 지침 파일(CLAUDE.md) 위치:
  - 조직: Linux `/etc/claude-code/CLAUDE.md`
  - 사용자: `~/.claude/CLAUDE.md`
  - 프로젝트: `./CLAUDE.md` 또는 `./.claude/CLAUDE.md`
  - 개인 프로젝트용: `./CLAUDE.local.md` (`.gitignore` 대상)
- `AGENTS.md`: 작업 디렉터리나 상위에 `CLAUDE.md`·`.claude/CLAUDE.md`·`CLAUDE.local.md`가 없으면 `AGENTS.md`를 프로젝트 지침으로 읽습니다(v2.1.277 이상). 둘 다 있으면 `CLAUDE.md`만 읽고, `CLAUDE.md`에서 `AGENTS.md`를 import하면 함께 읽습니다.
- 설정 세부 (settings·settings-reference·permissions·hooks, 확인일 2026-12-08):
  - 권한 규칙은 deny → ask → allow 순서로 평가하고 처음 일치한 것이 결과입니다. 어느 층의 deny든 다른 층의 allow보다 앞섭니다.
  - 공유 `.claude/settings.json`의 `permissions.allow`·`additionalDirectories`·대부분의 `env`는 폴더 신뢰 수락 뒤 적용되고, deny·ask는 바로 적용됩니다. 공유 파일의 hook은 신뢰 전에도 실행됩니다.
  - `permissions.defaultMode`의 `auto`·`bypassPermissions`는 프로젝트·개인 프로젝트 파일에서 적용되지 않습니다(v2.1.257 이후).
  - Bash 규칙: `*`는 공백 포함 아무 글자. 끝의 ` *`는 인수 없는 명령도 일치. `:*`는 끝에 올 때만 ` *`와 같음. 연결 명령은 나눠 평가하고, deny·ask는 하위 쉘·명령 치환 안까지 적용. 명령 글자 비교라서 `git -C . push`, 절대 경로, `sh -c`는 막지 못함.
  - Read·Edit 경로: `//`는 절대 경로, `~/`는 홈, `/`는 설정 파일 기준(사용자 파일은 `~/.claude`), 상대 경로는 현재 폴더. `.claudeignore`는 효과 없음.
  - hook 종료 코드: 0은 결정 없음 또는 JSON 적용, 2는 차단, 그 밖의 코드·실행 실패·시간 초과는 차단하지 않는 오류로 작업이 진행됩니다. `onFailure: "block"`(v2.1.295 이상)이면 실패 시 차단합니다. 기본 `timeout`은 command hook 600초입니다.
  - `permissions.disableBypassPermissionsMode: "disable"`은 어느 파일에서나 적용됩니다. `includeCoAuthoredBy`는 v2.0.62부터 사용 중단 예정이며 `attribution`으로 대체됩니다. `cleanupPeriodDays` 기본값은 30입니다.
- Auto memory: Claude가 직접 기록하는 저장소별 메모리로, 세션마다 앞 200줄 또는 25KB까지 로드합니다.

## 8. 확장 기능

### Skills (skills)

- 위치: 조직(managed 디렉터리), 개인 `~/.claude/skills/<이름>/SKILL.md`, 프로젝트 `.claude/skills/<이름>/SKILL.md`, 하위 디렉터리, `--add-dir` 디렉터리, plugin, claude.ai 계정.
- 같은 이름이면 조직 > 개인 > 프로젝트 순으로 우선합니다.
- `.claude/commands/*.md`(이전 custom command 형식)는 skill로 통합되었으며 계속 동작합니다.
- [Agent Skills](https://agentskills.io) 공개 표준을 따르고 Claude Code 전용 frontmatter를 추가합니다. 주요 필드: `name`, `description`, `when_to_use`, `disable-model-invocation`, `user-invocable`, `allowed-tools`, `model`, `effort`, `context: fork`, `paths`.
- 명령 표에서 Purpose가 **Skill**인 행은 25개입니다(확인일 2026-12-08, artifact-capabilities, artifact-diagramming, batch, claude-api, claude-approvals, claude-in-chrome, code-review, dataviz, debug, design, design-sync, doctor, fewer-permission-prompts, loop, motion, run, run-skill-generator, ship, simplify, slides, steward, update-config, verify, whiteboard, workflow-authoring). `/init`·`/security-review`·`/schedule`은 Skill 표시가 없는 일반 명령이며, 데스크톱 앱 세션의 스킬 목록에는 보일 수 있습니다. `/claude-api` 하위 명령은 12개입니다.
- 판 조건 예: `/claude-approvals` v2.1.331 이상, `/design-sync` 게시 v2.1.329 이상, `/whiteboard`·`/motion` v2.1.323 이상, `/doctor prompt-audit` v2.1.283 이상, `/skill-doctor` v2.1.252 이상, `/workflow-authoring` v2.1.248 이상, git 저장소 밖 `/batch` v2.1.281 이상.
- 이름이 같을 때: 내 스킬이 기본 제공 스킬·내장 명령을 대신하지만 별칭은 원래 것을 실행합니다. `ship`·`ship-local`·`steward` 이름의 내 스킬은 `/ship`을 쓸 수 있는 곳에서 불러오지 않습니다.
- 계정 스킬은 터미널에서 `~/.claude/skills/synced/`로 동기화되고, 작업 중 약 10분·유휴 시 약 40분마다 확인합니다. API 키 전용·제3자 공급자·Claude apps gateway·bare 모드·`--safe-mode`에서는 동기화하지 않고, `ANTHROPIC_AUTH_TOKEN`·`CLAUDE_CODE_OAUTH_TOKEN`·`apiKeyHelper`가 있으면 자동 동기화가 꺼집니다.
- 공식 스킬 저장소 `anthropics/skills`는 스킬 폴더 19개이며 README가 "demonstration and educational purposes only"라고 밝힙니다. 공식 plugin 마켓 `anthropics/claude-plugins-official`의 목록 파일은 항목 316개, 저자 Anthropic 42개(언어 서버 plugin 12개 포함)이고(확인일 2026-12-08), 첫 대화형 실행 때 자동 등록되며 자동 갱신이 기본으로 켜져 있습니다. 문서: [쓸 만한 스킬 고르기](../06_ai_tools/claude/claude_skills_selection_guide.md).

### Hooks (hooks-guide)

- 이벤트 예: `SessionStart`, `UserPromptSubmit`, `PreToolUse`(차단 가능), `PermissionRequest`, `PostToolUse`, `PostToolUseFailure`, `Notification`, `SubagentStart`·`SubagentStop`, `Stop`, `PreCompact`·`PostCompact`, `ConfigChange`, `FileChanged`, `SessionEnd` 등 34종(hooks 문서 표 기준).
- hook 유형: `command`(쉘), `http`(URL로 POST), `mcp_tool`, `prompt`(단일 LLM 평가), `agent`(실험적).

### Subagents (sub-agents)

- 정의 위치(우선순위 순): managed settings → `--agents` 플래그 → `.claude/agents/` → `~/.claude/agents/` → plugin `agents/`.
- 필수 frontmatter: `name`, `description`. 선택: `tools`, `disallowedTools`, `model`(`sonnet`·`opus`·`haiku`·`fable`·전체 ID·`inherit`), `permissionMode`, `maxTurns`, `skills`, `mcpServers`, `memory`, `isolation: worktree` 등.

### MCP (mcp)

| scope   | 적용 범위     | 팀 공유        | 저장 위치                 |
|---------|---------------|----------------|---------------------------|
| local   | 현재 프로젝트 | 아니오         | `~/.claude.json`          |
| project | 현재 프로젝트 | 예 (버전 관리) | 프로젝트 루트 `.mcp.json` |
| user    | 모든 프로젝트 | 아니오         | `~/.claude.json`          |

- 추가: `claude mcp add --transport http <name> <url>`, `claude mcp add --transport stdio <name> -- <command>`. 관리: `claude mcp list|get|remove`.

### Plugins

- skill·subagent·hook·MCP 서버를 묶어 배포하는 단위입니다. plugin skill은 `/plugin-name:skill-name`으로 호출합니다.

## 9. 비대화형 실행 (headless)

- `claude -p "<prompt>"`: 비대화형 실행. `--allowedTools`, `--continue`, `--resume`, `--output-format text|json|stream-json`, `--json-schema` 지원.
- `--output-format json` 결과에는 `total_cost_usd`와 모델별 비용이 포함됩니다.
- `--bare`: hook·skill·subagent·plugin·MCP·auto memory·CLAUDE.md 자동 탐색을 건너뜁니다. 스크립트·SDK 호출 권장 모드이며 향후 `-p`의 기본값이 될 예정입니다. bare 모드는 구독 로그인을 쓰지 않으므로 `ANTHROPIC_API_KEY`가 필요합니다.
- 보안 주의: `--bare` 없이 `-p`를 실행하면 신뢰 확인 대화상자 없이 프로젝트 `.claude/settings.json`의 hook과 `.mcp.json` 서버가 실행됩니다.

## 10. 모델 설정 (model-config)

- 별칭: `default`, `best`, `fable`, `opus`, `sonnet`, `haiku`, `sonnet[1m]`, `opus[1m]`, `opusplan`(plan 모드는 opus, 실행은 sonnet).
- 별칭 대상(2026-12-28): Anthropic API에서 `opus` → Opus 5.6, `sonnet` → Sonnet 5.6, `haiku` → Haiku 5.5, `fable` → Fable 5.2. Claude Platform on AWS·Google Cloud·Bedrock·Foundry도 `opus`·`sonnet`은 5.6, `haiku`는 Haiku 4.5. Opus·Sonnet 5.6은 v2.1.354 이상.
- 기본 모델: Pro·Max·Ultra·Team·Anthropic API Opus 5.6, Enterprise Opus 5.5(조직이 허용하면 5.6), Foundry·`setup-token`(저장된 로그인 없음) Sonnet 5.6. Fable은 기본 모델 아님.
- effort 단계: Fable, Opus 4.7 이상, Sonnet 5 이상, Haiku 5.5는 `low`~`max`. Opus 4.6·Sonnet 4.6은 `xhigh` 없음. Claude Code 기본 effort는 Fable 5.2·Opus 5.5 이상·Sonnet 5.5 이상·Haiku 5.5가 `medium`, Opus 4.7이 `xhigh`, 그 밖은 `high`.
- 별칭 대상 고정: `ANTHROPIC_DEFAULT_{SONNET,OPUS,HAIKU,FABLE}_MODEL`.

## 11. 사용 환경 (platforms)

| 환경      | 용도                                   |
|-----------|----------------------------------------|
| CLI       | 터미널·스크립트·원격 서버, 전체 기능   |
| Desktop   | diff 검토, 병렬 세션, 예약 작업        |
| VS Code   | 편집기 안 inline diff                  |
| JetBrains | IntelliJ 계열 IDE 통합                 |
| Web       | 클라우드에서 장시간 작업               |
| Mobile    | 이동 중 작업 시작·확인, Remote Control |

- 연동: Chrome, GitHub Actions, GitLab CI/CD, Code Review, Slack, Claude Tag.
- Desktop 앱은 macOS·Windows를 지원하며 Linux는 beta(Ubuntu 22.04+·Debian 12+, x86_64·arm64, apt·.deb)입니다. 유료 구독이 필요하고 CLI를 따로 설치하지 않아도 됩니다.

- Projects (claude-projects, 확인일 2026-12-08): Pro·Max·Ultra·Team·Enterprise 공개 beta. Pro·Max·Ultra는 단계적 제공(대기 목록), Team·Enterprise는 Owner가 Cloud sessions → Chat and Cowork unified → Project coordinator를 켜야 하며 Enterprise Lite 좌석은 불가. 대화 하나가 스레드(기본 클라우드 세션)를 시작·추적하고 프로젝트 지침·메모리를 공유합니다. claude.ai/code·데스크톱 앱·모바일 앱에서만 쓰며 터미널 CLI·VS Code·JetBrains·Bedrock·Agent Platform·Foundry에서는 쓸 수 없습니다. 직접 시작한 로컬 세션은 프로젝트에 넣을 수 없고, 로컬 폴더 작업은 Remote Control(v2.1.302 이상, 데스크톱 앱 **Let your phone and claude.ai start sessions here**)로 연결한 폴더에서 **Work locally** 스레드로 실행합니다(auto 모드, 프로젝트 지침은 적용·메모리 파일은 미적용). 채팅·클라우드 세션은 **Move to project**로 옮길 수 있습니다(단계적 제공). 클라우드 sandbox를 다시 열지 못하면 새 clone에서 이어가 commit하지 않은 변경이 사라질 수 있습니다. 한 사용자 전용이며 공유할 수 없습니다. 코드 작업은 github.com 저장소와 Claude GitHub App·push 권한이 필요합니다. 프로젝트 지침 최대 16,000자, 업로드 1,000개·2GB·파일 480MB·폴더 10개, 클라우드 스레드는 저장소 `CLAUDE.md`·`.claude/rules/`·skill을 읽고 `.mcp.json`·settings의 hook·권한·`env`는 읽지 않음. 하루 스레드 상한과 새 프로젝트 기본 모델·effort는 현재 문서에 수치가 없어 미확인. 문서: [Projects](../06_ai_tools/claude/claude_code_projects.md).

- 갱신(2026-12-22): 현재 Projects 문서는 로컬 폴더 연결에 데스크톱 앱의 **Remote Control** 드롭다운을 **Continue and start new sessions** 또는 **Only start new sessions**로 두라고 안내합니다. 위 설정 이름은 2026-12-08 기준입니다(https://code.claude.com/docs/en/claude-projects).
- Code Mode (code-mode, 확인일 2026-12-08): 실험 기능, 기본 꺼짐. Claude가 여러 도구 호출을 담은 JavaScript를 쓰고 `REPL` 도구가 실행. 요구: v2.1.323 이상(클라우드 제공자 v2.1.331), 터미널 대화형 `claude`만(VS Code·데스크톱 앱·클라우드 세션 불가), 모델 Opus 5.5·Sonnet 5.5·Haiku 5.5·Fable 5.2, gateway·Claude for Government·HIPAA·ZDR 불가. 켜기 `CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1`(프로젝트 설정에서는 무시, 어디든 `0`이면 꺼짐, managed settings로 막기만 가능). auto 분류기는 코드 단위로 검토. 함께 쓸 때 OpenTelemetry 이벤트·지표 v2.1.329 이상, tracing v2.1.333 이상. 코드는 10분 제한, 백그라운드 최대 2시간. Remote Control·Chrome·computer use·connector 파일 전송과 함께 못 씀. 문서: [Code Mode](../06_ai_tools/claude/claude_code_mode.md). 실행 시험 없음.

### 클라우드 세션 (claude-code-on-the-web·web-quickstart·cloud-environments·share-sessions, 확인일 2026-12-28)

- 세션마다 새 VM(Ubuntu 24.04, x86_64, 상한 약 4 vCPU·16GB RAM·30GB 디스크). 별도 VM 요금 없이 플랜 한도 사용. Pro·Max·Ultra·Team·Claude Code 좌석의 Enterprise.
- 네트워크 수준 None·Limited(기본, Allow package managers 켜짐)·Full. 예전 Trusted는 Limited로 열림. GitHub는 전용 proxy(branch 삭제·branch 밖 push 거부, GraphQL 거부).
- 환경 변수는 환경 사용자 모두가 읽음. 비밀값은 network secrets. setup script는 시작 전 root 실행, 약 5분·64KB, 캐시 약 2일.
- 저장소의 `CLAUDE.md`·rules·skills·agents·commands·`.mcp.json`·deny/ask·hook(저장소 1개)은 적용, `~/.claude/`는 미적용.
- 유휴 VM은 일시 정지 뒤 회수될 수 있고 VM에만 있던 파일은 사라짐. ZDR·CMEK 조직 불가.

### 사용량 (costs·support 도움말, 확인일 2026-12-28)

- 기업 배포 평균: 활동일당 약 $13, 월 $150~250, 90%는 활동일당 $30 미만. agent team은 plan 모드에서 약 7배.
- 5시간 한도와 주간 한도. Max·Ultra는 Fable 주간 한도 별도. 모델·effort가 소비에 영향, Opus는 Sonnet보다 턴당 몇 배(비율 수치 없음).

## 12. 검증 기록

- 대조 방법: code.claude.com과 platform.claude.com 문서의 `.md` 원문을 내려받아 항목별로 대조하고, 판은 GitHub 릴리스 API와 npm 레지스트리, 공식 저장소 수치는 GitHub API(`anthropics/skills`, `anthropics/claude-plugins-official`의 목록 파일)로 확인합니다. 요금제는 claude.com/pricing 본문으로 확인합니다.
- 추가 대조(2026-12-28): models overview·pricing·effort·thinking·token-counting·context-windows·model-deprecations, model-config·costs·claude-code-on-the-web·web-quickstart·cloud-environments·share-sessions, support 도움말 3건(11647753·11145838·14552983). web-fetch 요약 도구로 읽었고 model-config 끝부분과 token-counting 끝부분은 원문 대조가 아닙니다. 클라우드 세션 실행 시험 없음.
- 최근 대조(2026-12-08): models overview·pricing·model-deprecations·choosing-a-model·Mythos 5.2 model page, CVP 안내, claude.com/pricing, setup·authentication·platforms·permission-modes·settings·settings-reference·permissions·hooks·memory·skills·hooks-guide·sub-agents·mcp·headless·model-config·costs·interactive-mode·common-workflows·checkpointing·commands·cli-reference·plugins(install·overview)·desktop·desktop-linux·claude-projects·code-mode.
- 사이드바 섹션 구성(Pinned·Routines·Sessions·사용자 그룹)은 공식 문서에 없어 데스크톱 앱 화면에서 관찰한 내용입니다.
- 미검증: 터미널 명령, 직접 설치·로그인, 단축키 동작, 권한 규칙 예시의 실제 일치 여부, Code Mode·스킬·plugin 실행은 하지 않았습니다.

## 13. 공식 자료

- Claude Code 문서 색인: https://code.claude.com/docs/llms.txt
- Advanced setup: https://code.claude.com/docs/en/setup
- Authentication: https://code.claude.com/docs/en/authentication
- Permission modes: https://code.claude.com/docs/en/permission-modes
- Settings: https://code.claude.com/docs/en/settings
- Settings reference: https://code.claude.com/docs/en/settings-reference
- Permissions: https://code.claude.com/docs/en/permissions
- Hooks reference: https://code.claude.com/docs/en/hooks
- Memory: https://code.claude.com/docs/en/memory
- Skills: https://code.claude.com/docs/en/skills
- Hooks guide: https://code.claude.com/docs/en/hooks-guide
- Subagents: https://code.claude.com/docs/en/sub-agents
- MCP: https://code.claude.com/docs/en/mcp
- Headless: https://code.claude.com/docs/en/headless
- Model configuration: https://code.claude.com/docs/en/model-config
- Models overview: https://platform.claude.com/docs/en/about-claude/models/overview
- Pricing (API): https://platform.claude.com/docs/en/about-claude/pricing
- Pricing (plans): https://claude.com/pricing
- Releases: https://github.com/anthropics/claude-code/releases
- Quickstart: https://code.claude.com/docs/en/quickstart
- Interactive mode: https://code.claude.com/docs/en/interactive-mode
- Common workflows: https://code.claude.com/docs/en/common-workflows
- Best practices: https://code.claude.com/docs/en/best-practices
- Checkpointing: https://code.claude.com/docs/en/checkpointing
- Commands: https://code.claude.com/docs/en/commands
- Desktop: https://code.claude.com/docs/en/desktop
- Projects: https://code.claude.com/docs/en/claude-projects
- Desktop on Linux: https://code.claude.com/docs/en/desktop-linux
- Code Mode: https://code.claude.com/docs/en/code-mode

---

**작성일**: 2026-10-14

**마지막 업데이트**: 2026-12-28

© 2026 siasia86. Licensed under CC BY 4.0.
