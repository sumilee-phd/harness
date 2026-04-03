# Agent Team Examples

## 예시 1: 리서치 팀 (에이전트 팀 모드)

### 팀 아키텍처: 팬아웃/팬인

```
[리더/오케스트레이터]
    ├── TeamCreate(research-team)
    ├── TaskCreate(4개 조사 작업)
    ├── 팀원들이 자체 조율 (SendMessage)
    ├── 결과 수집 (Read)
    └── 종합 보고서 생성
```

### 에이전트 구성

| 팀원 | 역할 | 출력 |
|------|------|------|
| official-researcher | 공식 문서/블로그 | research_official.md |
| media-researcher | 미디어/투자 | research_media.md |
| community-researcher | 커뮤니티/SNS | research_community.md |
| background-researcher | 배경/경쟁/학술 | research_background.md |

### 팀 통신 패턴

```
official ──→ background  (관련 공식 발표 공유)
media ────→ background  (투자/인수 정보 공유)
community ─→ media      (커뮤니티 반응 중 미디어 관련 정보)
```

---

## 예시 2: SF 소설 집필 팀 (에이전트 팀 모드)

### 팀 아키텍처: 파이프라인 + 팬아웃

```
Phase 1 (병렬): worldbuilder + character-designer + plot-architect
  → 서로 SendMessage로 일관성 조율
Phase 2 (순차): prose-stylist (집필)
Phase 3 (병렬): science-consultant + continuity-manager (리뷰)
Phase 4 (순차): prose-stylist (수정)
```

### 핵심 포인트

Phase별로 팀을 재구성한다:
- Phase 1: 팀 구성 → 병렬 작업 → 팀 정리
- Phase 2: prose-stylist를 서브 에이전트로 호출 (단독 집필)
- Phase 3: 새 review-team 구성
- Phase 4: prose-stylist 서브 에이전트 재호출

---

## 예시 3: 웹툰 제작 팀 (서브 에이전트 모드)

### 팀 아키텍처: 생성-검증

> 생성-검증 패턴에서 에이전트가 2개뿐이고 통신보다 결과 전달이 핵심이므로 서브 에이전트가 적합.

```
Phase 1: Agent(webtoon-artist) → 패널 생성
Phase 2: Agent(webtoon-reviewer) → 검수
Phase 3: Agent(webtoon-artist) → 문제 패널 재생성 (최대 2회)
```

### 에러 핸들링

- REDO 판정 패널 → 최대 2회 루프 후 강제 PASS
- 전체 패널의 50% 이상이 REDO면 사용자에게 프롬프트 수정 제안

---

## 예시 4: 코드 리뷰 팀 (에이전트 팀 모드)

### 팀 아키텍처: 팬아웃/팬인 + 토론

```
[리더] → TeamCreate(review-team)
    ├── security-reviewer: 보안 취약점 점검
    ├── performance-reviewer: 성능 영향 분석
    └── test-reviewer: 테스트 커버리지 검증
```

### 팀 통신 패턴

```
security ──→ performance  ("SQL 쿼리 주입 가능, 성능 측면도 확인 필요")
performance ─→ test      ("N+1 쿼리 발견, 관련 테스트 있는지 확인 부탁")
test ───────→ security   ("인증 모듈 테스트 없음, 보안 우선순위 의견?")
```

리뷰어들이 **리더를 거치지 않고** 직접 소통하여 교차 영역 이슈를 빠르게 포착.

---

## 예시 5: 감독자 패턴 — 코드 마이그레이션 팀 (에이전트 팀 모드)

### 팀 아키텍처: 감독자

```
[supervisor/리더] → 파일 목록 분석 → 배치 할당
    ├→ [migrator-1] (batch A)
    ├→ [migrator-2] (batch B)
    └→ [migrator-3] (batch C)
```

### 동적 분배 로직

1. 전체 대상 파일 목록 수집
2. 복잡도 추정 (파일 크기, import 수, 의존성)
3. TaskCreate로 파일 배치를 작업으로 등록
4. 팀원들이 자체적으로 작업 claim
5. TaskUpdate로 완료 보고 시 동적 재할당

---

## 산출물 패턴 요약

### 에이전트 정의 파일
위치: `프로젝트/.claude/agents/{agent-name}.md`
필수 섹션: 핵심 역할, 작업 원칙, 입력/출력 프로토콜, 에러 핸들링, 협업
팀 모드 추가: **팀 통신 프로토콜**

### 스킬 파일
위치: `프로젝트/.claude/skills/{skill-name}/SKILL.md`

### 오케스트레이터
팀 전체를 조율하는 상위 스킬. 실행 모드를 반드시 명시.
템플릿: `references/orchestrator-template.md` 참조.
