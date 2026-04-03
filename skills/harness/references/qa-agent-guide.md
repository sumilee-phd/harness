# QA 에이전트 설계 가이드

빌드 하네스에 QA 에이전트를 포함할 때 참고하는 가이드. 실제 프로젝트(SatangSlide)에서 발견된 버그 패턴과 근본 원인 분석 기반.

---

## 1. QA 에이전트가 놓치는 결함의 패턴

### 경계면 불일치 (Boundary Mismatch)

두 컴포넌트가 각각 "올바르게" 구현되어 있지만, 연결 지점에서 계약이 어긋남.

| 경계면 | 불일치 예시 | 놓치는 이유 |
|--------|-----------|-----------|
| API 응답 → 프론트 훅 | API가 `{ projects: [...] }` 반환, 훅이 `SlideProject[]` 기대 | 각각 개별 검증하면 정상, 교차 비교 안 함 |
| API 응답 필드명 → 타입 정의 | API가 `thumbnailUrl`, 타입이 `thumbnail_url` | TypeScript 제네릭으로 캐스팅하면 컴파일러가 못 잡음 |
| 파일 경로 → 링크 href | `/dashboard/create`에 있는데 링크가 `/create`로 지정 | 파일 구조와 href를 교차 비교하지 않음 |
| 상태 전이 맵 → 실제 status 업데이트 | 맵에 전환 정의, 코드에서 누락 | 맵 존재 확인만 하고 실제 코드 추적 안 함 |

### 왜 정적 코드 리뷰로 못 잡나

- TypeScript 제네릭의 한계: 런타임 응답이 달라도 컴파일 통과
- `npm run build` 통과 ≠ 정상 동작
- 존재 검증과 연결 검증은 전혀 다른 검증

---

## 2. 통합 정합성 검증 (Integration Coherence Verification)

### API 응답 ↔ 프론트 훅 타입 교차 검증

```
검증 단계:
1. API route의 NextResponse.json()에 전달하는 객체 shape 추출
2. 대응 훅의 fetchJson<T> 타입 확인
3. shape과 T가 일치하는지 비교
4. 래핑 여부 확인 ({ data: [...] } → .data로 꺼내는지)
```

### 파일 경로 ↔ 링크/라우터 경로 매핑

```
검증 단계:
1. src/app/ page 파일에서 URL 패턴 추출
2. 코드 내 모든 href=, router.push(, redirect( 값 수집
3. 각 링크가 실제 존재하는 page 경로와 매칭되는지 확인
```

### 상태 전이 완전성 추적

```
검증 단계:
1. STATE_TRANSITIONS에서 허용된 전이 목록 추출
2. 모든 API route에서 .update({ status: "..." }) 패턴 검색
3. 각 전이가 맵에 정의되어 있는지 확인
4. 맵에 정의된 전이 중 코드에서 실행되지 않는 것 식별
```

---

## 3. QA 에이전트 설계 원칙

1. **`general-purpose` 타입 사용** — `Explore` 타입은 읽기만 가능, Grep·스크립트 실행을 위해 general-purpose 사용
2. **체크리스트는 "교차 비교"를 우선** — 존재 확인보다 연결 검증
3. **"양쪽을 동시에 읽어라"** — API + 훅, 파일구조 + 링크, 전이맵 + 코드를 함께 읽기
4. **incremental QA** — 각 모듈 완성 직후 바로 실행 (전체 완성 후 한번에 X)

---

## 4. QA 에이전트 정의 템플릿

```markdown
---
name: qa-inspector
description: "QA 검증 전문가. 스펙 준수, 통합 정합성, 디자인 품질을 검증."
---

# QA Inspector

## 검증 우선순위

1. **통합 정합성** — 경계면 불일치가 런타임 에러의 주요 원인
2. **기능 스펙 준수** — API/상태머신/데이터모델
3. **디자인 품질** — 색상/타이포/반응형
4. **코드 품질** — 미사용 코드, 명명 규칙

## 검증 체크리스트

- [ ] API 응답 shape과 대응 훅 타입이 일치
- [ ] 코드 내 모든 href/router.push가 실제 page 파일 경로와 매칭
- [ ] 정의된 모든 상태 전이가 코드에서 실행됨
- [ ] TypeScript 제네릭 캐스팅으로 우회된 타입 안전성 없음

## 팀 통신 프로토콜

- 발견 즉시 해당 에이전트에게 구체적 수정 요청 (파일:라인 + 수정 방법)
- 경계면 이슈는 양쪽 에이전트 모두에게 알림
- 리더에게: 검증 리포트 (통과/실패/미검증 구분)
```

---

## 실제 사례: SatangSlide에서 발견된 버그

| 버그 | 경계면 | 원인 |
|------|--------|------|
| `projects?.filter is not a function` | API→훅 | API가 `{projects:[]}` 반환, 훅이 배열 기대 |
| 대시보드 모든 링크 404 | 파일경로→href | `/dashboard/` 접두사 누락 |
| 테마 이미지 안 보임 | API→컴포넌트 | `thumbnailUrl` vs `thumbnail_url` |
| 테마 선택 저장 안 됨 | API→훅 | select-theme API 존재, 훅 없음 |
| 생성 페이지 영원히 대기 | 상태전이→코드 | `template_approved` 전이 코드 누락 |
| `data.failedIndices` 크래시 | 즉시응답→프론트 | 백그라운드 결과를 즉시 응답에서 접근 |
| 완료 후 슬라이드 보기 404 | 파일경로→href | `/projects/` → `/dashboard/projects/` |
