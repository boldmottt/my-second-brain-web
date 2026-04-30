---
type: learning
topic: "Claude 디자인 작업 순서 — 규칙·철학·하네스"
status: active
updated: 2026-04-29
tags:
  - learning
  - design-system
  - claude
  - workflow
  - harness
---

# Claude 디자인 작업 순서 — 규칙·철학·하네스

> 이 메모는 Claude(AI)와 함께 디자인 작업을 할 때 적용되는 전체 프로세스를 정리한 내부 참고 문서다.
> 단순한 절차 목록이 아니라, 각 단계의 **왜(철학)**, **무엇을(규칙)**, **어떻게(하네스)**를 함께 담는다.

---

## 전체 흐름 요약

```
1. 브리핑 & 방향 정의
      ↓
2. 레퍼런스 수집
      ↓
3. DESIGN.md 작성 (토큰 → 본문)
      ↓
4. 컴포넌트 구현 (토큰 → 컴포넌트 → 페이지)
      ↓
5. 검증 (lint → contrast → visual → a11y)
      ↓
6. 내보내기 & 인계 (export → handoff)
```

각 단계는 순서를 건너뛸 수 없다. 이전 단계의 산출물이 다음 단계의 입력이 된다.

---

## Phase 1. 브리핑 & 방향 정의

### 무엇을 하는가

Claude에게 작업을 시작하기 전에 아래를 명확히 정한다:

- 이 제품/화면이 **누구를 위한 것인가** (대상 사용자)
- **어떤 감정이나 인상**을 주어야 하는가 (분위기, 톤)
- 참고할 수 없는 패턴은 무엇인가 (금지 패턴)
- 완료 기준은 무엇인가 (done criteria)

### 규칙

- **방향 없이 코딩 시작 금지.** Claude에게 "시작해"만 주면 기본 Tailwind 템플릿이 나온다.
- 방향은 **최소 4개 속성**으로 정의한다: 분위기, 색 방향, 타이포 인상, 레이아웃 밀도.
- "심플하고 미니멀"은 방향이 아니다. 구체적인 스타일 키워드를 써야 한다.
  - ❌ 심플하고 모던한 느낌
  - ✅ 스위스 그리드 기반 + 차가운 회색 팔레트 + 고밀도 타이포 + 강한 여백 대비
- 금지 패턴은 **행동 단위**로 명시한다.
  - ❌ 촌스럽지 않게
  - ✅ 그라디언트 블롭 배경 사용 금지 / 기본 shadcn Card 그대로 사용 금지

### 철학

**Anti-Template Policy**: 방향 없이 시작하면 Claude는 학습 데이터에서 가장 자주 본 패턴을 재현한다. 그 패턴은 대부분 일반적인 SaaS 대시보드 템플릿이다. Claude를 독창적으로 쓰려면 인간이 방향을 먼저 정해야 한다.

**Direction Before Execution**: Claude에게 "어떻게"보다 "무엇처럼"을 먼저 알려주는 것이 더 중요하다. 도구 사용 순서보다 목적지가 먼저다.

### 하네스

```
/brainstorm  →  방향 후보 3개 이상을 생성
/plan        →  선택한 방향을 작업 단계로 분해
```

Claude Code에서 브리핑 단계는 `superpowers:brainstorming` 스킬을 통해 구조화된다:
- 아이디어를 먼저 확산시킨 다음(diverge)
- 기준을 두고 좁힌다(converge)
- 브레인스토밍 결과를 Plan으로 고정한다

**브리핑 프롬프트 템플릿:**
```
이 화면의 대상 사용자: [설명]
전달하려는 감정/인상: [설명]
참고 레퍼런스 방향: [설명]
금지 패턴: [명시]
완료 기준: [구체적 조건]
```

---

## Phase 2. 레퍼런스 수집

### 무엇을 하는가

작업 전에 **실제 레퍼런스를 확보**한다. Claude가 스스로 레퍼런스를 만들게 두지 않는다.

- Dribbble, Awwwards, Mobbin 등에서 방향에 맞는 화면 캡처
- 경쟁 제품 또는 동일 카테고리 제품의 실제 화면
- 색, 타이포, 레이아웃 패턴을 각각 1-3개씩 구분해 확보

### 규칙

- 레퍼런스는 **최소 3개**, 카테고리별로 분류한다.
  - 색 방향 레퍼런스
  - 레이아웃/구성 레퍼런스
  - 타이포/텍스트 스타일 레퍼런스
- Claude에게 레퍼런스를 넘길 때는 **무엇을 참고할지 범위를 지정**한다.
  - ❌ 이 이미지처럼 만들어줘
  - ✅ 이 화면의 색 팔레트와 여백 밀도만 참고해줘. 레이아웃 구조는 다르게.
- 레퍼런스가 없으면 Claude는 평균을 재현한다. 레퍼런스가 있어야 방향이 고정된다.

### 철학

**Garbage In, Garbage Out**: 입력이 일반적이면 출력도 일반적이다. Claude의 출력 품질은 입력의 구체성과 직접 비례한다.

**Taste is Transferable**: 좋은 디자인 감각을 가진 사람이 구체적인 레퍼런스를 넘기면 Claude는 그 감각을 재현 가능한 규칙으로 변환할 수 있다. 감각은 학습되지 않지만, 레퍼런스로 표현된 감각은 전달 가능하다.

### 하네스

```
WebSearch   →  "awwwards dashboard glassmorphism 2025" 등으로 레퍼런스 탐색
WebFetch    →  특정 URL의 디자인 스타일 분석 요청
```

Claude Code 레퍼런스 수집 하네스:
- `frontend-design` 스킬 실행 전에 레퍼런스 URL을 context로 제공
- 이미지 파일을 직접 첨부하면 Claude가 시각 분석 가능
- `huashu-design` 스킬은 레퍼런스로부터 디자인 언어를 추출하는 데 최적화되어 있음

---

## Phase 3. DESIGN.md 작성

### 무엇을 하는가

실제 구현 전에 **DESIGN.md 파일을 먼저 작성**한다. 이것이 모든 구현의 단일 진실 원천(Single Source of Truth)이 된다.

작성 순서:
1. YAML frontmatter (토큰 — 기계가 읽는 규범)
2. Overview 섹션 (브랜드 분위기, 감정 톤)
3. Colors 섹션 (팔레트 + 역할 정의)
4. Typography 섹션 (계층 + 서체 + 리듬)
5. Layout 섹션 (그리드 + 간격 단위)
6. Elevation & Shapes (깊이 + 모서리)
7. Components 섹션 (상태별 variant)
8. Do's and Don'ts (가드레일)

### 규칙

**토큰 작성 규칙:**
- 색 값은 hex 또는 oklch만 허용. rgb(), rgba()는 금지.
- 간격(spacing)은 4px 단위 스케일 기반 (`4, 8, 12, 16, 24, 32, 48, 64...`).
- 타이포 크기는 `clamp()` 또는 rem 기반 스케일.
- 모든 토큰은 역할 이름으로 명명 (`color-primary`, `color-text-muted`, `space-section`).
- 숫자만 다른 토큰 이름은 금지 (`color-1`, `color-2` → 의미 없음).
- 참조 문법 `{path.to.token}` 을 적극 활용.

**본문 작성 규칙:**
- 각 섹션은 **왜 이 결정인가**를 반드시 포함.
- 토큰 값과 본문 설명이 모순되면 **토큰이 우선**.
- 금지 규칙은 행동 기준으로 작성 ("~하지 않는다" 형식).
- 예외가 있으면 이유를 본문에 명시.

**섹션 순서는 고정:**
```
Overview → Colors → Typography → Layout
→ Elevation & Depth → Shapes
→ Components → Do's and Don'ts
```

### 철학

**Tokens First**: 토큰이 없으면 구현이 없다. 토큰을 정하는 것은 단순한 값 입력이 아니라 시스템의 경계를 정하는 설계 행위다.

**Prose is Policy, Tokens are Law**: 본문은 의도와 이유를 설명하지만, 실제 판단 기준은 항상 토큰이다. 본문이 "조금 더 밝게"라고 써 있어도 토큰의 hex 값이 기준이다.

**Document the Why, Not the What**: DESIGN.md에서 "무엇"은 토큰이 말한다. 사람이 써야 하는 것은 "왜 이 값인가"다.

### 하네스

Claude Code에서 DESIGN.md 작성을 지원하는 하네스:

```
frontend-design 스킬   →  DESIGN.md 초안 생성 + 토큰 제안
huashu-design 스킬    →  레퍼런스 기반 스타일 언어 추출
```

**DESIGN.md 생성 프롬프트 패턴:**
```
다음 조건으로 DESIGN.md를 작성해줘:
- 브랜드 톤: [설명]
- 색 방향: [레퍼런스 또는 키워드]
- 타이포 인상: [설명]
- 금지 패턴: [목록]
- 섹션 순서: Overview → Colors → Typography → Layout → Elevation → Shapes → Components → Do's and Don'ts
토큰은 YAML frontmatter에, 설명은 본문에 분리해줘.
```

**자동 검증 훅 (PostToolUse):**
```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "command": "design-md lint \"$FILE_PATH\"",
        "description": "DESIGN.md 저장 시 자동 lint"
      }
    ]
  }
}
```

---

## Phase 4. 컴포넌트 구현

### 무엇을 하는가

DESIGN.md의 토큰을 실제 CSS Custom Properties 또는 Tailwind 토큰으로 변환한 뒤, 컴포넌트를 구현한다.

구현 순서:
1. **토큰 → CSS/JS 변수** (DESIGN.md export)
2. **원자 컴포넌트** (Button, Input, Badge, Card 등)
3. **복합 컴포넌트** (Form, Modal, Navigation 등)
4. **페이지 레이아웃** (Section, Page, Route 등)

### 규칙

**구현 계층 규칙:**
- 토큰 없이 하드코딩 금지. `color: #3b82f6` 대신 `color: var(--color-primary)`.
- 컴포넌트는 `default`, `hover`, `focus`, `disabled`, `loading`, `error` 상태를 모두 설계.
- 상태 전환에 `transition` 은 compositor 친화 속성만 사용:
  - ✅ `transform`, `opacity`, `clip-path`, `filter`
  - ❌ `width`, `height`, `margin`, `padding`, `font-size`
- 컴포넌트 파일 크기 최대 800줄. 초과 시 분리.
- 스타일은 컴포넌트와 같은 디렉토리에 위치.

**CSS 작성 규칙:**
```css
/* 올바른 예: 토큰 참조 */
.button-primary {
  background-color: var(--color-primary);
  color: var(--color-text-on-primary);
  border-radius: var(--radius-button);
  padding: var(--space-2) var(--space-4);
  transition: opacity var(--duration-fast) var(--ease-out-expo);
}

/* 금지: 하드코딩 */
.button-primary {
  background-color: #6366f1;  /* ❌ */
  border-radius: 6px;          /* ❌ */
}
```

**컴포넌트 파일 구조:**
```
src/components/
└── button/
    ├── Button.tsx        # 로직 + 마크업
    ├── button.css        # 스타일
    └── Button.test.tsx   # 테스트
```

### 철학

**Token-Driven Development**: 컴포넌트는 토큰의 구현체다. 컴포넌트가 토큰을 벗어나는 순간 단일 소스 원칙이 깨진다.

**State is a Contract**: 컴포넌트의 모든 상태는 DESIGN.md의 variant 정의와 1:1 계약이다. 코드에서 새 상태를 추가하려면 먼저 DESIGN.md를 수정해야 한다.

**Semantic HTML First**: 시각적 출력보다 구조적 의미가 먼저다. `<div>` 스택으로 만든 버튼은 `<button>`으로 만든 버튼보다 항상 나쁘다.

### 하네스

Claude Code에서 컴포넌트 구현을 지원하는 하네스:

```
frontend-design 스킬   →  컴포넌트 구현 가이드라인 + 코드 생성
gan-build 스킬        →  GAN 패턴: Generator가 구현, Evaluator가 평가
```

**GAN 디자인 하네스 (gan-design):**

GAN은 Generative Adversarial Network의 약자로, Claude Code에서는 두 에이전트가 협력하는 패턴을 의미한다:

```
[Generator 에이전트]          [Evaluator 에이전트]
- 컴포넌트 구현               - 구현 결과 평가
- DESIGN.md 기준 적용         - 루브릭 기준 점수 산출
- 반복 개선                   - 구체적 피드백 제공
        ↑_________________________↓
           피드백 루프 (반복)
```

**gan-design 실행 방법:**
```bash
# 1. 스펙 정의
/gan-design "로그인 폼 컴포넌트를 DESIGN.md 기준으로 구현"

# 2. Generator가 구현 생성
# 3. Evaluator가 루브릭 기준으로 평가
# 4. 점수가 기준치 미달이면 Generator가 재구현
# 5. 기준 통과 시 완료
```

**PostToolUse 자동 검증 훅:**
```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "command": "pnpm prettier --write \"$FILE_PATH\"",
        "description": "포맷 자동 적용"
      },
      {
        "matcher": "Write|Edit",
        "command": "pnpm eslint --fix \"$FILE_PATH\"",
        "description": "린트 자동 적용"
      },
      {
        "matcher": "Write|Edit",
        "command": "pnpm stylelint --fix \"$FILE_PATH\"",
        "description": "CSS 린트 자동 적용"
      }
    ]
  }
}
```

---

## Phase 5. 검증

### 무엇을 하는가

구현 완료 후 아래 순서대로 검증한다:

```
1. DESIGN.md lint       → 토큰 유효성, 참조 오류, 섹션 완결성
2. 대비 비율 검사       → WCAG AA 기준 충족 여부
3. 시각 회귀 테스트     → 이전 버전 대비 의도치 않은 변경 감지
4. 접근성 검사          → 키보드 탐색, 스크린 리더, ARIA
5. 성능 검사            → LCP, CLS, INP 기준 충족 여부
6. 크로스 브라우저 확인 → Chrome, Firefox, Safari
```

### 규칙

**DESIGN.md lint 규칙 우선순위:**
```
CRITICAL (즉시 중단):
  - broken-ref: 끊어진 토큰 참조
  - missing-primary: colors.primary 누락

ERROR (수정 후 진행):
  - orphaned-tokens: 미사용 토큰
  - missing-typography: 타이포 계층 누락
  - section-order: 섹션 순서 오류

WARNING (경고, 진행 가능):
  - contrast-ratio: WCAG 기준 미달
  - missing-sections: 선택 섹션 누락
  - token-summary: 요약 불일치
```

**대비 비율 기준:**
| 텍스트 유형 | 최소 대비 비율 | 권장 |
|---|---|---|
| 일반 텍스트 (16px+) | 4.5:1 (AA) | 7:1 (AAA) |
| 대형 텍스트 (18px+ 또는 굵은 14px+) | 3:1 (AA) | 4.5:1 (AAA) |
| UI 컴포넌트 경계 | 3:1 (AA) | - |

**시각 회귀 테스트 브레이크포인트:**
- 320px (최소 모바일)
- 375px (일반 모바일)
- 768px (태블릿)
- 1024px (작은 데스크톱)
- 1440px (일반 데스크톱)

**Core Web Vitals 기준:**
| 지표 | 목표 | 최대 |
|---|---|---|
| LCP | < 2.5s | < 4s |
| INP | < 200ms | < 500ms |
| CLS | < 0.1 | < 0.25 |
| FCP | < 1.5s | < 3s |

### 철학

**Validation is Documentation**: 검증 통과 기록은 그 자체가 문서다. "이 컴포넌트는 WCAG AA를 충족한다"는 주장은 테스트 결과로만 증명된다.

**Fail Fast, Fail Loud**: 검증은 조용히 넘어가지 않는다. CRITICAL 오류가 있으면 즉시 멈춘다. 경고를 무시하면 누적된 부채가 된다.

**Test the Product, Not the Code**: 타입 체크와 유닛 테스트는 코드의 정확성을 확인하지만, 제품의 시각적 품질은 시각 회귀 테스트만 확인할 수 있다.

### 하네스

```
e2e 스킬              →  E2E 테스트 생성 + 시각 회귀 실행
verify 스킬           →  전체 검증 파이프라인 실행
quality-gate 스킬     →  품질 기준 통과 여부 판정
```

**E2E 테스트 하네스 (Playwright):**
```typescript
// 시각 회귀 테스트
test('button component states', async ({ page }) => {
  await page.goto('/components/button');

  // 각 브레이크포인트에서 스크린샷
  for (const width of [320, 768, 1024, 1440]) {
    await page.setViewportSize({ width, height: 900 });
    await expect(page).toHaveScreenshot(`button-${width}.png`);
  }
});

// 접근성 검사
test('button accessibility', async ({ page }) => {
  await page.goto('/components/button');
  const results = await new AxeBuilder({ page }).analyze();
  expect(results.violations).toEqual([]);
});
```

**자동 검증 Stop 훅:**
```json
{
  "hooks": {
    "Stop": [
      {
        "command": "pnpm build && pnpm test",
        "description": "세션 종료 시 빌드 + 테스트 최종 확인"
      }
    ]
  }
}
```

---

## Phase 6. 내보내기 & 인계

### 무엇을 하는가

검증 완료된 DESIGN.md를 다른 도구와 팀에 전달 가능한 형태로 변환한다.

내보내기 대상:
- **토큰 JSON** (DTCG 형식) → 개발 도구 소비
- **Tailwind Config** → 프론트엔드 프레임워크
- **Figma Variables** → 디자인 툴
- **스펙 문서** → 팀 공유 + 리뷰

### 규칙

**내보내기 원칙:**
- 원본 DESIGN.md는 항상 유지하고 export는 파생 산출물이다.
- 파생 파일은 직접 수정하지 않는다. 수정은 항상 원본에서.
- export 결과물에 버전 또는 날짜를 포함한다.
- 두 소비처(예: Tailwind + DTCG)의 export가 같은 원본에서 나왔음을 추적 가능하게 한다.

**Figma 인계 체크리스트:**
- [ ] 모든 색상 토큰이 Figma Variables로 등록되어 있는가
- [ ] 타이포그래피 스타일이 Text Styles로 등록되어 있는가
- [ ] 컴포넌트의 모든 variant가 Figma Component Properties로 반영되어 있는가
- [ ] Do's and Don'ts가 팀 노트 또는 Confluence에 공유되었는가

**개발 인계 체크리스트:**
- [ ] `tokens.json` (DTCG 형식) 생성 및 공유
- [ ] `tailwind.config.js` 또는 CSS Custom Properties 파일 생성
- [ ] 컴포넌트 Storybook 페이지 생성
- [ ] DESIGN.md 최신 버전 접근 경로 공유

### 철학

**The Source is the Truth, Exports are Shadows**: export 파일은 원본의 그림자다. 그림자를 수정하지 않고 원본을 수정해야 한다. 원본이 바뀌면 그림자는 자동으로 바뀐다.

**Handoff is Design**: 인계는 디자인 프로세스의 마지막이 아니라 중간 단계다. 개발자가 DESIGN.md를 이해하고 토큰을 직접 참조할 수 있어야 설계가 완성된다.

**Reproducibility Proves Ownership**: 같은 원본에서 항상 같은 결과가 나와야 한다. 재현 불가능한 export는 신뢰할 수 없다.

### 하네스

```
design-md export tailwind   →  tailwind.config.js 생성
design-md export dtcg       →  tokens.json (DTCG) 생성
design-md spec              →  사람이 읽는 스펙 문서 출력
design-md diff v1 v2        →  두 버전 간 변경사항 비교
```

**Claude Code에서 export 프롬프트 패턴:**
```
DESIGN.md를 아래 형식으로 내보내줘:
1. CSS Custom Properties (src/styles/tokens.css)
2. Tailwind extend config (tailwind.config.js)
3. TypeScript 타입 정의 (src/types/design.ts)
원본 DESIGN.md는 수정하지 말고 파생 파일만 생성해줘.
```

---

## 전체 하네스 구조 요약

### Claude Code 스킬 매핑

| 단계 | 주요 스킬 | 보조 스킬 |
|---|---|---|
| 1. 브리핑 & 방향 | `superpowers:brainstorming` | `plan` |
| 2. 레퍼런스 수집 | `frontend-design` | `huashu-design` |
| 3. DESIGN.md 작성 | `frontend-design` | `huashu-design` |
| 4. 컴포넌트 구현 | `gan-design` → `gan-build` | `tdd-workflow` |
| 5. 검증 | `e2e` → `verify` | `quality-gate` |
| 6. 내보내기 & 인계 | `update-docs` | `checkpoint` |

### 에이전트 오케스트레이션

복잡한 디자인 작업에서는 단일 Claude가 아니라 여러 에이전트가 병렬로 작동한다:

```
[Orchestrator Claude]
    ├── [Generator Agent]     ← 컴포넌트 구현
    ├── [Evaluator Agent]     ← 시각 품질 평가
    ├── [Security Reviewer]   ← 접근성 + 보안 검증
    └── [Performance Agent]   ← Core Web Vitals 측정
```

**병렬 에이전트 실행 패턴:**
```
작업: 버튼 컴포넌트 구현 완료 후 동시에:
  에이전트 1: code-reviewer → 코드 품질 검토
  에이전트 2: e2e-runner → 시각 회귀 테스트 실행
  에이전트 3: performance-optimizer → 렌더링 성능 분석
  모두 완료 후 → 결과 통합 → 수정 or 완료 판정
```

### 훅 전체 설정 (권장)

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Write",
        "command": "node -e \"let d='';process.stdin.on('data',c=>d+=c);process.stdin.on('end',()=>{const i=JSON.parse(d);const c=i.tool_input?.content||'';const lines=c.split('\\n').length;if(lines>800){console.error('[Hook] BLOCKED: '+lines+' lines. Split into smaller modules.');process.exit(2)}console.log(d)})\"",
        "description": "800줄 초과 쓰기 차단"
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "command": "pnpm prettier --write \"$FILE_PATH\" 2>/dev/null || true",
        "description": "포맷 자동 적용"
      },
      {
        "matcher": "Write|Edit",
        "command": "pnpm eslint --fix \"$FILE_PATH\" 2>/dev/null || true",
        "description": "JS/TS 린트 자동 적용"
      },
      {
        "matcher": "Write|Edit",
        "command": "pnpm stylelint --fix \"$FILE_PATH\" 2>/dev/null || true",
        "description": "CSS 린트 자동 적용"
      }
    ],
    "Stop": [
      {
        "command": "pnpm build 2>&1 | tail -20",
        "description": "세션 종료 시 프로덕션 빌드 검증"
      }
    ]
  }
}
```

---

## 자주 발생하는 실패 패턴과 대응

### 실패 1: 방향 없이 시작

**증상:** Claude가 기본 shadcn 템플릿 같은 결과물을 냄.
**원인:** 브리핑 없이 "로그인 페이지 만들어줘"만 전달.
**대응:** Phase 1로 돌아가서 방향 4개 속성을 명확히 정의.

### 실패 2: 토큰 없이 하드코딩

**증상:** 색 변경 시 여러 파일을 수동으로 찾아가야 함.
**원인:** DESIGN.md 작성 없이 바로 컴포넌트 구현.
**대응:** Phase 3로 돌아가서 DESIGN.md를 먼저 작성하고 export로 CSS 변수 생성.

### 실패 3: 상태 미설계

**증상:** 버튼 hover 시 어색함, disabled 상태 없음, 로딩 상태 없음.
**원인:** Components 섹션에서 default 상태만 정의.
**대응:** DESIGN.md Components 섹션에 모든 variant 추가 후 재구현.

### 실패 4: 검증 생략

**증상:** 출시 후 대비 비율 불합격, 키보드 탐색 불가 민원.
**원인:** Phase 5를 "나중에 하지"로 미룸.
**대응:** Phase 4 구현 직후 바로 Phase 5 실행. 검증은 선택이 아님.

### 실패 5: 원본 외 수정

**증상:** Tailwind 설정과 DESIGN.md 토큰이 달라짐.
**원인:** export 파일 직접 수정.
**대응:** export 파일 삭제 후 DESIGN.md 수정 → 재export.

---

## 핵심 원칙 요약

```
1. 방향 없이 시작하지 않는다.
2. 레퍼런스 없이 Claude에게 미적 판단을 맡기지 않는다.
3. DESIGN.md는 구현 전에 작성한다.
4. 토큰이 없으면 구현하지 않는다.
5. 모든 컴포넌트는 모든 상태를 설계한다.
6. 검증은 완료 후가 아니라 구현 직후 한다.
7. 원본만 수정하고 파생 파일은 재생성한다.
8. 하네스는 사람의 판단을 대체하지 않는다. 실행을 가속할 뿐이다.
```
