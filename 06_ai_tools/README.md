# AI Tools

AI 코딩 도구와 agent의 사용법을 도구별로 정리합니다. Claude·Codex·Gemini·Kiro·Jev 같은 도구별 안내, agent 운영 도구, 게임 제작 agent skill을 다룹니다. 도구와 무관한 AX(AI 전환) 환경 구축은 [07_ai_transformation/](../07_ai_transformation/)에 있습니다. 2026-12-08에 `06_career/ai_tools/`에서 이 위치로 옮겼습니다.

## 구조

| 위치                                   | 설명                                                                             | 문서 수 |
|----------------------------------------|----------------------------------------------------------------------------------|---------|
| (이 폴더)                              | 공통 문서 — 도구 비교, harness·loop engineering, MCP, agent 운영 도구, 요청 양식 | 13      |
| [claude/](./claude/)                   | Claude Code 개념·설치·사용·데스크톱·설정·권한·확장·모델·토큰·클라우드·skill      | 15      |
| [codex/](./codex/)                     | Codex 개념·CLI·GUI·IDE·API·skill                                                 | 8       |
| [gemini/](./gemini/)                   | Gemini 개념·모델·CLI·API                                                         | 4       |
| [kiro/](./kiro/)                       | Kiro CLI 명령·설정·모델·lock                                                     | 3       |
| [jev/](./jev/)                         | Jev 개념과 사용                                                                  | 2       |
| [spannercg/](./spannercg/)             | Google SpannerCG(code graph MCP) 개념·설치·가이드                                | 3       |
| [agent_workspace/](./agent_workspace/) | herdr·Orca·Zed·Paseo·T3 Code·opencode 도구별 안내                                | 6       |
| [game_skills/](./game_skills/)         | 게임 제작 agent skill·MCP 조사                                                   | 7       |

## 주요 문서

- AI 공통: [ai_coding_tools_comparison.md](./ai_coding_tools_comparison.md) — 도구 비교, [harness_engineering.md](./harness_engineering.md) — 에이전트 환경·검증, [loop_engineering.md](./loop_engineering.md) — 제한된 반복 설계
- [ai_agent_workspace_tools.md](./ai_agent_workspace_tools.md) — herdr·omp·Orca와 pi·OpenCode·cmux 등 agent 운영 도구
- [ai_agent_workspace_tools_comparison.md](./ai_agent_workspace_tools_comparison.md) — herdr·Orca·Zed·Paseo·T3 Code·opencode 비교, Claude 구독과 실행 방식
- agent_workspace/: [herdr](./agent_workspace/herdr_guide.md), [Orca](./agent_workspace/orca_guide.md), [Zed 에이전트 기능](./agent_workspace/zed_agent_guide.md), [Paseo](./agent_workspace/paseo_guide.md), [T3 Code](./agent_workspace/t3_code_guide.md), [opencode](./agent_workspace/opencode_guide.md) — 도구별 안내
- game_skills/: [개요](./game_skills/game_dev_agent_skills_overview.md), [범용 묶음](./game_skills/game_studio_skill_bundles.md), [Godot](./game_skills/godot_agent_skills.md), [Unity·Unreal·Roblox·Defold](./game_skills/unity_unreal_roblox_defold_agent_skills.md), [에셋](./game_skills/game_asset_agent_skills.md), [웹 게임·기획](./game_skills/web_and_design_game_skills.md), [Blender MCP·아트 skill](./game_skills/blender_mcp_and_art_skills.md) — 게임 제작 agent skill·MCP 조사
- [ai_work_archetypes.md](./ai_work_archetypes.md) — Boris Cherny의 다섯 업무 원형·제품 단계별 조합·인프라 적용 예시
- [aside_browser_guide.md](./aside_browser_guide.md) — Aside AI 브라우저의 기능·요금·권한·데이터 처리·CLI·MCP
- [ai_development_request_template.md](./ai_development_request_template.md) — AI 개발 요청 양식(배경·환경·AS-IS/TO-BE·요구사항·테스트·배포)
- [ai_markdown_design_patterns.md](./ai_markdown_design_patterns.md) — 에이전트용 Markdown 패턴(4-파일, 3단계 로딩, 스킬 디렉터리, 토큰 효율)
- [agent_skills_cross_tool_portability.md](./agent_skills_cross_tool_portability.md) — 같은 skill을 Claude Code·Codex·Gemini CLI에서 함께 쓰기(경로, frontmatter 호환, 공통 배치, MCP 배포)
- [mcp_protocol_guide.md](./mcp_protocol_guide.md) — MCP 구조·전송·인증·보안 점검
- [mcp_gateway_guide.md](./mcp_gateway_guide.md) — MCP gateway 구성 방식·사양 요구·오픈소스와 관리형 비교·운영 점검
- spannercg/: [개념](./spannercg/spannercg_concepts.md), [설치](./spannercg/spannercg_install.md), [가이드](./spannercg/spannercg_guide.md) — 코드 그래프를 Spanner에 두고 MCP로 조회하는 SpannerCG
- [ai_generated_infra_code_review.md](./ai_generated_infra_code_review.md) — AI가 만든 인프라 코드의 자동 검사와 사람 검토 기준
- [claude/claude_code_concepts.md](./claude/claude_code_concepts.md) — Claude Code 구성 요소, 사용 환경, 권한 모드, 계정과 비용
- [claude/claude_code_cli_linux_guide.md](./claude/claude_code_cli_linux_guide.md) — Claude Code Linux 설치·인증·권한 규칙·비대화형 실행
- [claude/claude_code_basics_guide.md](./claude/claude_code_basics_guide.md) — 요청 작성, plan 모드, 파일 지정, 컨텍스트 관리, 세션 재개와 되돌리기
- [claude/claude_code_desktop_guide.md](./claude/claude_code_desktop_guide.md) — 데스크톱 앱 Code 탭, SSH 원격 세션, 세션·사이드바 정리
- [claude/claude_code_projects.md](./claude/claude_code_projects.md) — Projects: 스레드 조정, 공통 문맥, 내 컴퓨터 실행, 사용량, 제한
- [claude/claude_code_mode.md](./claude/claude_code_mode.md) — Code Mode 실험 기능, Code 탭·권한 모드와 이름 구분
- [claude/claude_code_extensions_guide.md](./claude/claude_code_extensions_guide.md) — CLAUDE.md·설정·Skills·Hooks·Subagents·MCP·Plugins
- [claude/claude_code_settings_guide.md](./claude/claude_code_settings_guide.md) — 설정 파일 층·우선순위, 공유와 개인 구분, 권한 규칙 문법, hook 실패 시 동작·배포 방식, Codex 대응
- [claude/claude_code_permissions_concepts.md](./claude/claude_code_permissions_concepts.md) — 권한 결정 흐름, 모드, 규칙, 보호 경로, 작업 폴더 경계, hook, sandbox, 관리 설정
- [claude/claude_code_auto_mode_classifier.md](./claude/claude_code_auto_mode_classifier.md) — auto 모드 분류기: 판단 순서, 기본 차단·허용, 사용자 의도, 막혔을 때, `autoMode` 설정
- [claude/claude_code_permissions_guide.md](./claude/claude_code_permissions_guide.md) — 상황별 권한 구성, 규칙·auto·sandbox·hook·관리 설정 순서, 막혔을 때 원인 구분
- [claude/claude_models_guide.md](./claude/claude_models_guide.md) — Claude 모델 라인업·가격·작업별 선택·폐기 일정·제한 제공 Mythos
- [claude/claude_token_usage_guide.md](./claude/claude_token_usage_guide.md) — 모델·effort별 토큰 사용량과 비용 계산 예, 구독 한도, 확인·절약 방법
- [claude/claude_code_cloud_environment_guide.md](./claude/claude_code_cloud_environment_guide.md) — 클라우드 세션 환경: 네트워크, 비밀값, setup script, VM 사양, 넘어오는 설정
- [claude/claude_skills_selection_guide.md](./claude/claude_skills_selection_guide.md) — 쓸 만한 스킬 고르기: 기본 제공·버전에 따라 다름·설치해야 씀 구분, 상황별 선택, 주의할 설정 변경 스킬
- [codex/codex_concepts.md](./codex/codex_concepts.md) — Codex 동작 원리, 수정 예시, 설정과 권한, 학습 순서
- [codex/codex_cli_linux_guide.md](./codex/codex_cli_linux_guide.md) — Codex CLI Linux 설치·인증·샌드박스·자동화
- [codex/codex_skills_setup_guide.md](./codex/codex_skills_setup_guide.md) — Codex skill 작성·설치·호출·비활성화와 참고 URL
- [codex/codex_skills_catalog.md](./codex/codex_skills_catalog.md) — 세션 제공 스킬 31개의 한 줄 설명·선택·호출 예시
- [codex/asd_ste100_codex_communication.md](./codex/asd_ste100_codex_communication.md) — 공식 표준·GitHub 후보·한국어 소통 적용 검토
- [codex/codex_gui_guide.md](./codex/codex_gui_guide.md) — ChatGPT 웹·데스크톱에서 Codex 작업 관리
- [codex/codex_ide_guide.md](./codex/codex_ide_guide.md) — IDE context 기반 수정·리뷰·위임
- [codex/codex_api_guide.md](./codex/codex_api_guide.md) — Codex SDK, app-server, CI 자동화
- [gemini/gemini_concepts.md](./gemini/gemini_concepts.md) — Gemini 앱·API·Gemini platform·CLI·Antigravity 구분, 데이터 정책, 계정과 비용
- [gemini/gemini_models_guide.md](./gemini/gemini_models_guide.md) — Gemini 4·3.x 라인업, 가격, 작업별 선택, thinking 단계, 폐기 일정
- [gemini/gemini_cli_linux_guide.md](./gemini/gemini_cli_linux_guide.md) — Gemini CLI 설치·인증·GEMINI.md·설정·정책·샌드박스·headless
- [gemini/gemini_api_guide.md](./gemini/gemini_api_guide.md) — Interactions API, Gen AI SDK, Gemini platform 전환, 한도·결제·보안
- [kiro/kiro_cli_command_reference.md](./kiro/kiro_cli_command_reference.md) — Kiro CLI 전체 명령어, 모델 선택(19절)
- [kiro/kiro_setup_guide.md](./kiro/kiro_setup_guide.md) — Kiro CLI 디렉터리 구조, Skill·Agent·Prompt·Hook 작성, 설정 검증
- [kiro/kiro_agent_lock.md](./kiro/kiro_agent_lock.md) — 협업 디렉터리 동시 작업 방지 lock 구현과 유사 오픈소스 비교
- [jev/jev_concepts.md](./jev/jev_concepts.md) — System One 모델, 질문 유형, 확률·신뢰도
- [jev/jev_guide.md](./jev/jev_guide.md) — Playground, HTTP API, Python SDK와 결과 분기

## 관련 섹션

- 도구와 무관한 AX 환경 구축: [07_ai_transformation/](../07_ai_transformation/)
- Blender·2D 생성 등 아트 도구: [08_art/](../08_art/)
- 커리어 로드맵·법률: [09_career/](../09_career/)

[⬆ 루트 README로 돌아가기](../README.md)

---

**작성일**: 2026-12-08

**마지막 업데이트**: 2026-12-28

© 2026 siasia86. Licensed under CC BY 4.0.
