# 스킬 테스트 & 반복 개선 가이드

하네스에서 생성한 스킬의 품질을 검증하고 반복적으로 개선하는 방법론.

---

## 1. 테스트 프레임워크 개요

| 평가 유형 | 방법 | 적합한 스킬 |
|----------|------|-----------|
| **정성적** | 사용자가 산출물을 직접 리뷰 | 문체, 디자인, 창작물 등 주관적 품질 |
| **정량적** | assertion 기반 자동 채점 | 파일 생성, 데이터 추출, 코드 생성 등 |

핵심 루프: **작성 → 테스트 실행 → 평가 → 개선 → 재테스트**

---

## 2. 테스트 프롬프트 작성법

실제 사용자가 입력할 법한 구체적이고 자연스러운 문장으로 작성한다.

**나쁜 예:**
```
"PDF를 처리하라"
```

**좋은 예:**
```
"다운로드 폴더에 있는 'Q4_매출_최종_v2.xlsx'에서 C열(매출)과 D열(비용)을
사용해서 이익률(%) 열을 추가해줘."
```

**커버리지:** 핵심 사용 사례 1개 + 엣지 케이스 1개 + (선택) 복합 작업 1개

---

## 3. With-skill vs Baseline 비교 테스트

각 테스트 프롬프트에 대해 두 개의 서브에이전트를 **동시에** 스폰한다:

- **With-skill**: 스킬 적용, `_workspace/eval-{id}/with_skill/outputs/`
- **Baseline**: 스킬 없이 동일 프롬프트, `_workspace/eval-{id}/without_skill/outputs/`

---

## 4. Assertion 기반 채점

**좋은 assertion:**
- 객관적으로 참/거짓 판별 가능
- 스킬의 핵심 가치를 검증

**나쁜 assertion:**
- 스킬 유무와 무관하게 항상 통과 (예: "출력이 존재한다")
- 주관적 판단이 필요한 것

---

## 5. 반복 개선 루프

### 개선 원칙

1. **피드백을 일반화** — 테스트 예시에만 맞는 좁은 수정은 오버피팅
2. **무게를 벌지 않는 것은 제거** — 비생산적인 지시 삭제
3. **반복 작업은 번들링** — 모든 테스트에서 동일한 헬퍼가 생성되면 `scripts/`에 포함

### 종료 조건

- 사용자가 만족
- 피드백이 모두 비어 있음
- 의미 있는 개선이 더 이상 없음

---

## 6. Description 트리거 검증

20개 eval 쿼리 작성: should-trigger 10개 + should-NOT-trigger 10개

**Should-NOT-trigger 쿼리의 핵심:** Near-miss — 키워드가 유사하지만 다른 도구가 적합한 쿼리

---

## 7. 워크스페이스 구조

```
{skill-name}-workspace/
├── iteration-1/
│   ├── eval-descriptive-name-1/
│   │   ├── eval_metadata.json
│   │   ├── with_skill/
│   │   │   ├── outputs/
│   │   │   ├── timing.json
│   │   │   └── grading.json
│   │   └── without_skill/
│   │       ├── outputs/
│   │       ├── timing.json
│   │       └── grading.json
│   └── benchmark.json
├── iteration-2/
└── evals/
    └── evals.json
```

**규칙:**
- eval 디렉토리는 숫자가 아닌 **서술적 이름** 사용
- 각 iteration은 독립 디렉토리에 보존 (덮어쓰기 금지)
- `_workspace/`는 삭제하지 않음
