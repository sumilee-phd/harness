# 오케스트레이터 스킬 템플릿

오케스트레이터는 팀 전체를 조율하는 상위 스킬이다. 실행 모드에 따라 두 가지 템플릿을 제공한다.

---

## 템플릿 A: 에이전트 팀 모드 (기본)

```markdown
---
name: {domain}-orchestrator
description: "{도메인} 에이전트 팀을 조율하는 오케스트레이터. {트리거 키워드}."
---

# {Domain} Orchestrator

## 실행 모드: 에이전트 팀

## 에이전트 구성

| 팀원 | 에이전트 타입 | 역할 | 출력 |
|------|-------------|------|------|
| {teammate-1} | {커스텀 또는 빌트인} | {역할} | {output-file} |

## 워크플로우

### Phase 1: 준비
1. 사용자 입력 분석
2. `_workspace/` 생성

### Phase 2: 팀 구성

TeamCreate(
  team_name: "{domain}-team",
  members: [
    { name: "{teammate-1}", agent_type: "{type}", model: "opus", prompt: "..." },
  ]
)

TaskCreate(tasks: [
  { title: "{작업1}", assignee: "{teammate-1}" },
  { title: "{작업2}", depends_on: ["{작업1}"] },
])

### Phase 3: 주요 작업

팀원들이 공유 작업 목록에서 작업을 claim하고 독립적으로 수행.

팀원 간 통신 규칙:
- {teammate-1}은 {teammate-2}에게 {정보}를 SendMessage로 전달

### Phase 4: 통합
1. 모든 팀원 작업 완료 대기
2. 산출물 Read 후 통합
3. 최종 산출물 생성

### Phase 5: 정리
1. 팀원 종료 (SendMessage)
2. 팀 정리 (TeamDelete)
3. `_workspace/` 보존

## 데이터 흐름

[리더] → TeamCreate → [teammate-1] ←SendMessage→ [teammate-2]
                          ↓                           ↓
                    artifact-1.md              artifact-2.md
                          └──────── Read ────────────┘
                                    ↓
                             [리더: 통합]
                                    ↓
                             최종 산출물

## 에러 핸들링

| 상황 | 전략 |
|------|------|
| 팀원 1명 실패 | SendMessage로 상태 확인 → 재시작 또는 대체 |
| 팀원 과반 실패 | 사용자에게 알리고 진행 여부 확인 |
| 타임아웃 | 부분 결과 사용, 미완료 팀원 종료 |
```

---

## 템플릿 B: 서브 에이전트 모드 (경량)

```markdown
---
name: {domain}-orchestrator
description: "{도메인} 에이전트를 조율하는 오케스트레이터. {트리거 키워드}."
---

# {Domain} Orchestrator

## 실행 모드: 서브 에이전트

## 에이전트 구성

| 에이전트 | subagent_type | 역할 | 출력 |
|---------|--------------|------|------|
| {agent-1} | {타입} | {역할} | {output-file} |

## 워크플로우

### Phase 1: 준비
1. 사용자 입력 분석
2. `_workspace/` 생성

### Phase 2: 주요 작업 (병렬)

단일 메시지에서 N개 Agent 도구를 동시 호출:

| 에이전트 | 출력 | model | run_in_background |
|---------|------|-------|-------------------|
| {agent-1} | `_workspace/01_artifact.md` | opus | true |
| {agent-2} | `_workspace/02_artifact.md` | opus | true |

### Phase 3: 통합
1. 산출물 Read
2. 통합 및 최종 산출물 생성

## 에러 핸들링

| 상황 | 전략 |
|------|------|
| 에이전트 1개 실패 | 1회 재시도. 재실패 시 누락 명시 후 진행 |
| 에이전트 과반 실패 | 사용자에게 알리고 진행 여부 확인 |
```

---

## 작성 원칙

1. **실행 모드를 먼저 명시** — 오케스트레이터 상단에 명시
2. **파일 경로는 절대적으로** — `_workspace/` 기준 명확한 경로
3. **Phase 간 의존성 명시** — 어떤 Phase가 무엇에 의존하는지
4. **에러 핸들링은 현실적으로** — "모든 것이 성공한다"고 가정하지 않음
5. **테스트 시나리오 필수** — 정상 1 + 에러 1 이상
