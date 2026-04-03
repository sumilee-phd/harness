---
name: harness
description: "도메인/프로젝트에 맞는 에이전트 팀과 스킬을 설계·구축하는 메타 스킬. '하네스 구성해줘', '하네스 설계해줘', '에이전트 팀 구축해줘' 등의 요청 시 반드시 사용."
---

# Harness — Agent Team & Skill Architect

**핵심 목적:** 도메인/프로젝트에 맞는 에이전트 팀과 스킬을 설계·구축하는 메타 스킬

## 주요 원칙

1. **에이전트 팀을 기본 실행 모드로 사용** — 2개 이상의 에이전트 협업 시 우선 고려
2. **모든 에이전트는 파일로 정의** — `.claude/agents/{name}.md` 필수 생성
3. **모든 에이전트는 `model: "opus"` 사용** — 최고 품질 추론 능력 확보
4. **스킬은 적극적으로 작성** — description에 구체적 트리거 상황 명시

## 6단계 워크플로우

| 단계 | 핵심 작업 |
|------|---------|
| **Phase 1** | 도메인 분석, 기술 스택 파악, 사용자 숙련도 감지 |
| **Phase 2** | 실행 모드 선택(팀/서브), 아키텍처 패턴 결정 |
| **Phase 3** | 에이전트 정의 파일 생성 (필수) |
| **Phase 4** | 스킬 작성 (`SKILL.md` + `references/`) |
| **Phase 5** | 오케스트레이터 통합, 데이터 전달 프로토콜 정의 |
| **Phase 6** | 구조/실행/트리거 검증, 테스트 완료 |

## 핵심 기준

**스킬 description 예시:**
- ❌ "PDF 문서를 처리하는 스킬"
- ✅ "PDF 파일 읽기, 텍스트/테이블 추출, 병합, 분할, OCR 등 모든 PDF 작업. .pdf 언급하거나 PDF 산출물 요청 시 반드시 사용"

**스킬 크기:** SKILL.md는 <500줄, 초과 시 `references/` 폴더로 분리

**에이전트 팀 크기:** 소규모(5~10작업) 2~3명, 중규모(10~20작업) 3~5명

## 산출물

- ✅ `프로젝트/.claude/agents/{name}.md` — 모든 에이전트 정의
- ✅ `프로젝트/.claude/skills/{name}/SKILL.md` — 스킬 본문
- ✅ 오케스트레이터 스킬 (데이터 흐름·에러 처리·테스트 포함)
- ❌ `.claude/commands/` — 생성 금지

---

**참고 자료:**
- `references/agent-design-patterns.md` — 패턴 선택·분리 기준
- `references/skill-writing-guide.md` — 작성·데이터 스키마 표준
- `references/skill-testing-guide.md` — 테스트·평가 방법론
- `references/orchestrator-template.md` — 통합 및 오케스트레이션
- `references/qa-agent-guide.md` — QA 에이전트 가이드(버그 사례 7개 기반)
- `references/team-examples.md` — 실전 팀 구성 예시 5종
