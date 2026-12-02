# AI Transformation

AX(AI 전환) 환경 구축 참고 자료를 모읍니다. 특정 AI 도구에 묶이지 않는 환경 구성·운영 방법을 다룹니다.

## 나누는 기준

| 위치                                          | 다루는 내용                     |
|-----------------------------------------------|---------------------------------|
| 이 폴더                                       | 도구와 무관한 AX 환경 구축 방법 |
| [06_career/ai_tools/](../06_career/ai_tools/) | 특정 AI 도구의 사용법           |
| [_reference/](../_reference/)                 | 공식 원문 정리                  |

## 문서 목록

| 문서                                                           | 내용                                        | 확인일     |
|----------------------------------------------------------------|---------------------------------------------|------------|
| [에이전트 설계 원칙](agent_design_principles.md)               | 작업 형태 선택, 지침 수준, 문맥 예산, 도구  | 2026-11-13 |
| [에이전트 보안 위협 점검](agent_security_risks.md)             | OWASP 에이전트 위협 10개와 AX 환경 점검     | 2026-11-13 |
| [에이전트 환경의 자격증명 취급](agent_credential_handling.md)  | 값 비노출 구조, 승인과 비노출, 노출 시 교체 | 2026-12-01 |
| [에이전트 평가 설계](agent_evaluation_design.md)               | 과제·채점기·pass^k·회귀 평가 운영           | 2026-11-16 |
| [MCP 서버 도입·운영 점검](mcp_server_adoption_checklist.md)    | 전송·권한·도구 안전 점검                    | 2026-11-16 |
| [에이전트 실행 관측과 감사 기록](agent_observability_audit.md) | OpenTelemetry GenAI 규약, 감사 기록         | 2026-11-16 |

공식 원문 정리:

- [에이전트 지침 파일 노트](../_reference/agent_instruction_files_official_notes.md) — AGENTS.md·Codex·Claude Code 지침 파일 비교(확인일 2026-11-13)
- [Agent Skills 규격 노트](../_reference/agent_skills_spec_official_notes.md) — SKILL.md 필드·폴더·단계적 로딩(확인일 2026-11-13)

## 관련 문서

- [harness_engineering.md](../06_career/ai_tools/harness_engineering.md) — 에이전트 환경·검증·상태 전달
- [ai_agent_workspace_tools_comparison.md](../06_career/ai_tools/ai_agent_workspace_tools_comparison.md) — 에이전트 여러 개를 돌리고 원격으로 보는 도구 여섯 비교
- [loop_engineering.md](../06_career/ai_tools/loop_engineering.md) — 목표·피드백·정지 조건을 둔 반복 설계
- [ai_work_archetypes.md](../06_career/ai_tools/ai_work_archetypes.md) — AI 시대 다섯 업무 원형과 팀 구성
- [ai_markdown_design_patterns.md](../06_career/ai_tools/ai_markdown_design_patterns.md) — 에이전트용 Markdown 패턴
- [ai_development_request_template.md](../06_career/ai_tools/ai_development_request_template.md) — AI 개발 요청 양식

## 관련 섹션

- 커리어·AI 도구: [06_career/](../06_career/)
- 공식 참고 문서: [_reference/INDEX.md](../_reference/INDEX.md)

[⬆ 루트 README로 돌아가기](../README.md)

---

**작성일**: 2026-11-12

**마지막 업데이트**: 2026-12-02

© 2026 siasia86. Licensed under CC BY 4.0.
