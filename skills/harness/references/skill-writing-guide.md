# 스킬 작성 가이드

하네스에서 생성하는 스킬의 품질을 높이기 위한 상세 작성 가이드.

---

## 1. Description 작성 패턴

Description은 스킬의 유일한 트리거 메커니즘이다.

### 작성 원칙

1. **스킬이 하는 일** + **구체적 트리거 상황**을 모두 기술
2. 경계 조건 명시 (유사하지만 트리거하면 안 되는 경우)
3. 약간 "pushy"하게 — Claude가 트리거를 보수적으로 판단하는 경향을 보상

### 좋은 예시

```yaml
description: "PDF 파일 읽기, 텍스트/테이블 추출, 병합, 분할, 회전, 워터마크,
  암호화/복호화, OCR 등 모든 PDF 작업을 수행. .pdf 파일을 언급하거나
  PDF 산출물을 요청하면 반드시 이 스킬을 사용할 것."
```

### 나쁜 예시

- `"데이터를 처리하는 스킬"` — 너무 모호
- `"PDF 관련 작업"` — 구체적 동작 나열 없음

---

## 2. 본문 작성 스타일

### Why-First 원칙

LLM은 이유를 이해하면 엣지 케이스에서도 올바르게 판단한다.

**나쁜 예:**
```
ALWAYS use pdfplumber. NEVER use PyPDF2.
```

**좋은 예:**
```
테이블 추출에는 pdfplumber를 사용한다. PyPDF2는 테이블의 행/열 구조를
보존하지 못하기 때문이다. pdfplumber는 셀 경계를 인식하여 구조화된 데이터를 반환한다.
```

### 일반화 원칙

특정 예시에만 맞는 좁은 수정 대신 **원리 수준에서 일반화**한다.

**오버피팅 수정:**
```
"Q4 매출" 열이 있으면 숫자로 변환하라.
```

**일반화된 수정:**
```
열 이름에 "매출", "금액", "수량" 등 수치를 암시하는 키워드가 있으면
해당 열을 숫자 타입으로 변환한다.
```

### 명령형 어조

"~합니다", "~할 수 있습니다" 대신 "~한다", "~하라" 형태를 사용한다.

---

## 3. Progressive Disclosure 패턴

### 패턴 1: 도메인별 분리

```
bigquery-skill/
├── SKILL.md (개요 + 도메인 선택 가이드)
└── references/
    ├── finance.md
    ├── sales.md
    └── product.md
```

### 패턴 2: 조건부 상세

```markdown
## 문서 생성
docx-js로 새 문서를 생성한다. → [DOCX-JS.md](references/docx-js.md) 참조.

## 추적 변경이 필요하면
[REDLINING.md](references/redlining.md) 참조
```

---

## 4. 데이터 스키마 표준

### eval_metadata.json

```json
{
  "eval_id": 0,
  "eval_name": "descriptive-name-here",
  "prompt": "사용자의 작업 프롬프트",
  "assertions": [
    "산출물에 X가 포함되어 있다"
  ]
}
```

### grading.json

```json
{
  "expectations": [
    {
      "text": "산출물에 '서울'이 포함됨",
      "passed": true,
      "evidence": "3번째 단계에서 확인"
    }
  ],
  "summary": {
    "passed": 2,
    "failed": 1,
    "total": 3,
    "pass_rate": 0.67
  }
}
```

**필드명 주의:** `text`, `passed`, `evidence`를 정확히 사용한다.

### timing.json

```json
{
  "total_tokens": 84852,
  "duration_ms": 23332,
  "total_duration_seconds": 23.3
}
```

---

## 5. 스킬에 포함하지 않을 것

- README.md, CHANGELOG.md 등 부가 문서
- 스킬 생성 과정의 메타 정보
- 사용자 대상 설명서 (스킬은 AI 에이전트를 위한 지시서)
- 이미 Claude가 알고 있는 일반적 지식
