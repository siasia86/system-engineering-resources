# Paseo 가이드
<!-- reference: _reference/ai_agent_workspace_tools_official_notes.md -->

Paseo는 내 컴퓨터에서 도는 데몬이 coding agent를 실행하고, 데스크톱·휴대폰·웹·CLI 화면이 그 데몬에 붙어 agent를 지켜보고 지시하는 도구입니다. 2026-12-08에 공식 저장소(`getpaseo/paseo`, v0.20.2)와 공식 문서를 확인한 조사 문서이며, 설치·실행해 본 결과는 아닙니다. 다른 도구와의 비교는 [에이전트 운영 도구 비교](../ai_agent_workspace_tools_comparison.md)를 참고합니다.

## 목차

| 섹션                                                                                                                      |
|---------------------------------------------------------------------------------------------------------------------------|
| [1. 개요와 기본 정보](#1-개요와-기본-정보) / [2. 주요 기능](#2-주요-기능) / [3. 설치와 시작](#3-설치와-시작)              |
| [4. Claude Code와 Codex를 함께 쓰는 방식](#4-claude-code와-codex를-함께-쓰는-방식) / [5. 원격과 휴대폰](#5-원격과-휴대폰) |
| [6. 제한과 미검증 항목](#6-제한과-미검증-항목) / [참고 자료](#참고-자료)                                                  |

---

## 1. 개요와 기본 정보

Paseo의 구조는 README의 한 문장으로 요약됩니다. "Paseo runs a local server called the daemon that manages your coding agents. Clients like the desktop app, mobile app, web app, and CLI connect to it." agent는 내 컴퓨터에서 돌고, 화면은 어디서든 붙습니다.

```text
[휴대폰 앱] [데스크톱 앱] [웹 화면] [paseo CLI]
       │          │           │          │
       └──────────┴─────┬─────┴──────────┘
                        │ (로컬 연결 또는 선택형 중계)
                 [Paseo 데몬]  127.0.0.1:6767
                        │
      [Claude Code] [Codex] [OpenCode] [Copilot] ...
```

| 항목           | 내용                                                                                                              |
|----------------|-------------------------------------------------------------------------------------------------------------------|
| 공식 저장소    | [`getpaseo/paseo`](https://github.com/getpaseo/paseo), 사이트 [paseo.sh](https://paseo.sh)                        |
| 라이선스       | Apache-2.0(제3자 구성 요소 제외). GitHub에는 NOASSERTION으로 표시됨                                               |
| 확인한 버전    | v0.20.2(2026-12-08). 2026-12-21 확인 최신 릴리스는 v0.22.1(2026-12-19)이며 그 변경은 다시 확인하지 않음           |
| 배포 파일      | Windows(x64·arm64) 설치 파일, macOS dmg·zip, Linux deb·rpm·AppImage·tar.gz, Android apk, iOS 앱                   |
| 지원 agent     | README 기준 Claude Code·Codex·Copilot·OpenCode·Pi·Antigravity·Muse Code·fx·Hoplite. Cursor·Gemini CLI도 실행 가능 |
| 계정·원격 수집 | "Paseo collects no telemetry, requires no account"                                                                |
| 확인일         | 2026-12-08                                                                                                        |

- 🔵 Windows 지원을 명시한 지원 목록은 찾지 못했습니다. 릴리스에 Windows 설치 파일이 있고 문제 해결 문서에 Windows 설명이 있다는 점까지만 확인했습니다.
- 🔵 저작권자는 개인 한 명이고, 커밋 대부분이 같은 개발자의 것입니다(GitHub 기여자 집계). 도입 전 유지 체계를 고려합니다.

[⬆ 목차로 돌아가기](#목차)

## 2. 주요 기능

| 기능            | 내용                                                                                       |
|-----------------|--------------------------------------------------------------------------------------------|
| 여러 화면       | 같은 데몬에 데스크톱·휴대폰·웹·CLI가 동시에 붙습니다. 데스크톱 앱은 데몬을 스스로 띄웁니다 |
| agent 사이 협업 | agent가 worktree를 만들고 다른 agent를 띄워 대화합니다. 공급자가 달라도 됩니다             |
| 넘기기          | `/paseo-handoff` skill로 "plan with Claude and then handoff to Codex" 같은 흐름을 만듭니다 |
| 조언·합의       | `/paseo-advisor`, `/paseo-committee` skill이 다른 agent의 의견을 받습니다                  |
| 웹 화면         | 데몬이 웹 UI를 직접 제공합니다                                                             |
| 확장            | plugin이 권한 확인에 답할 수 있다고 README에 적혀 있습니다                                 |

[⬆ 목차로 돌아가기](#목차)

## 3. 설치와 시작

```bash
# 데스크톱 앱: paseo.sh/download 또는 GitHub Releases에서 받음

# 서버(데몬)만 설치해 실행
npm install -g @getpaseo/cli
paseo

# 컨테이너(데몬과 웹 화면): 접속 비밀번호는 미리 환경 변수 PASEO_PASSWORD에 넣어 둠
# -p에 127.0.0.1을 붙여 이 PC에서만 접속 (README 예시의 -p 6767:6767은 모든 네트워크에 열림)
docker run -d --name paseo -p 127.0.0.1:6767:6767 \
  -e PASEO_PASSWORD \
  -v "$PWD/paseo-home:/home/paseo" -v "$PWD:/workspace" \
  ghcr.io/getpaseo/paseo:latest

# agent용 skill 추가
npx skills add getpaseo/paseo
```

- 🟡 미검증: 위 명령은 README를 따른 것이며(컨테이너의 게시 주소만 로컬로 좁힘) 실행하지 않았습니다.
- 데몬이 쓰는 agent CLI(예: `claude`, `codex`)는 먼저 설치하고 로그인해 둡니다. Paseo는 "your local installation and existing Claude account"를 씁니다.
- 컨테이너 이미지에는 agent CLI가 들어 있지 않으므로 Dockerfile로 이미지를 확장해 설치하고 인증합니다. 인증 정보는 `/home/paseo`(위 예시의 `paseo-home/`)에 남으므로 `$PWD`가 Git 저장소면 커밋 대상에서 뺍니다. Linux에서는 마운트 폴더를 uid 1000이 쓸 수 있어야 합니다.

[⬆ 목차로 돌아가기](#목차)

## 4. Claude Code와 Codex를 함께 쓰는 방식

| 항목             | 내용                                                                                                                          |
|------------------|-------------------------------------------------------------------------------------------------------------------------------|
| 실행 방식        | "Paseo runs Claude Code through the official `claude` CLI and the Claude Agent SDK". 서버가 Agent SDK로 로컬 `claude`를 띄움  |
| 로그인           | 기존 Claude Code 로그인을 그대로 씁니다. 만료되면 Claude Code CLI에서 다시 로그인합니다                                       |
| 구독 한도        | 문서: "counts against your normal Claude plan limits. It does not require a separate pool of Agent SDK credits"               |
| 권한 확인        | SDK의 권한 콜백으로 처리합니다. 우회 모드에서도 사용자 `permissions.ask` 규칙, 관리 정책, PreToolUse hook은 사용자에게 갑니다 |
| 공급자 간 넘기기 | Claude로 계획하고 Codex로 넘기는 흐름을 skill로 제공합니다                                                                    |

- 🟠 구독 처리: Agent SDK로 감싸는 방식이 구독 한도에 어떻게 잡히는지는 Anthropic 쪽 정책을 따릅니다. 위 문장은 Paseo 문서의 설명입니다. Anthropic 공식 문서와의 관계는 [비교 문서의 구독과 실행 방식 절](../ai_agent_workspace_tools_comparison.md#4-claude-구독과-실행-방식)에서 함께 봅니다.
- 🔵 권한 처리 내용은 문서가 아니라 저장소의 Claude 공급자 코드(`bypass-approval.ts`)에서 확인한 것입니다. 버전이 바뀌면 달라질 수 있습니다.

[⬆ 목차로 돌아가기](#목차)

## 5. 원격과 휴대폰

| 항목      | 내용                                                                                                             |
|-----------|------------------------------------------------------------------------------------------------------------------|
| 기본 상태 | 데몬은 `127.0.0.1:6767`에서 듣습니다. "Relay is off on new installations." 기기를 짝지을 때 중계를 켤지 묻습니다 |
| 중계      | 켜면 휴대폰과 데몬 사이를 중계 서버가 잇습니다. 중계 서버는 오픈소스(`getpaseo/paseo-relay`, Elixir)             |
| 암호화    | 중계 사용 시 "All traffic between your phone and daemon is end-to-end encrypted"(X25519·ChaCha20-Poly1305)       |
| 접속 제어 | "By default, anyone who can reach the daemon's listening address can connect." 비밀번호를 선택해 둘 수 있음      |

- 🟠 데몬의 듣는 주소를 `127.0.0.1` 밖으로 바꾸면, 기본값으로는 그 주소에 닿는 누구나 붙을 수 있습니다. 주소를 넓힐 때는 비밀번호를 설정하고 방화벽·VPN 안으로 제한합니다.
- 🟡 미검증: 중계 서버를 직접 운영하는 절차는 문서에서 찾지 못했습니다(저장소 이름만 확인).

[⬆ 목차로 돌아가기](#목차)

## 6. 제한과 미검증 항목

| 구분      | 내용                                                                             |
|-----------|----------------------------------------------------------------------------------|
| 🟡 미검증 | 설치·실행·휴대폰 연결을 직접 해 보지 않았습니다                                  |
| 🟡 미검증 | Windows에서 데몬이 정식 지원되는지(설치 파일은 있음)                             |
| 🟡 미검증 | Claude API 키 사용 가능 여부(Claude Code 공급자 문서에 언급 없음)                |
| 🟡 미검증 | 문서의 "CLI and the Claude Agent SDK"에서 두 경로가 각각 어떤 일을 맡는지        |
| 🔵 참고   | 버전 번호가 0.x이고 릴리스가 잦습니다. 명령·설정은 공식 문서에서 다시 확인합니다 |

[⬆ 목차로 돌아가기](#목차)

## 참고 자료

- Paseo: [GitHub](https://github.com/getpaseo/paseo), [문서](https://paseo.sh/docs) — ★★★☆☆ (확인일 2026-12-08)
- Paseo Claude Code 공급자: [paseo.sh/docs/supported-providers/claude-code](https://paseo.sh/docs/supported-providers/claude-code) — ★★★☆☆
- Paseo 보안: [paseo.sh/docs/security](https://paseo.sh/docs/security) — ★★★☆☆ (확인일 2026-12-08)
- Paseo 중계 서버: [GitHub](https://github.com/getpaseo/paseo-relay) — ★★★☆☆
- [공식 참조 노트](../../_reference/ai_agent_workspace_tools_official_notes.md)
- [에이전트 운영 도구 비교](../ai_agent_workspace_tools_comparison.md)

---

## 통계

![GitHub stars](https://img.shields.io/github/stars/siasia86/system-engineering-resources?style=social)
![GitHub forks](https://img.shields.io/github/forks/siasia86/system-engineering-resources?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/siasia86/system-engineering-resources?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/siasia86/system-engineering-resources)
![License](https://img.shields.io/github/license/siasia86/system-engineering-resources)
![Actions](https://img.shields.io/github/actions/workflow/status/siasia86/system-engineering-resources/update-date.yml)

---

**작성일**: 2026-12-02

**마지막 업데이트**: 2026-12-22

© 2026 siasia86. Licensed under CC BY 4.0.
