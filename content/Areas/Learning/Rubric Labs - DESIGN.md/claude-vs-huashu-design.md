---
type: learning
topic: "Claude 디자인 워크플로우 vs Huashu-Design 스킬 비교"
status: active
updated: 2026-04-29
tags:
  - learning
  - design-system
  - workflow
  - huashu-design
  - claude
---

# Claude 디자인 워크플로우 vs Huashu-Design

이 메모는 [`claude-design-workflow.md`](./claude-design-workflow.md)와 `huashu-design` 스킬을 비교해, 둘을 어떻게 같이 써야 하는지 정리한 내부 노트다.

## 한줄 결론

- `claude-design-workflow.md`는 디자인 작업의 **상위 프로세스**
- `huashu-design`은 시각 결과물을 만드는 **하위 실행 규칙**
- 둘을 같이 쓰면 브리핑, 레퍼런스, DESIGN.md, 프로토타입, 검증까지 한 흐름으로 이어진다

## 공통점

- 둘 다 **방향 없이 시작하지 말라**고 말한다
- 둘 다 **레퍼런스 우선**을 강하게 요구한다
- 둘 다 **토큰과 규칙을 먼저 고정**한 뒤 구현하라고 한다
- 둘 다 **AI가 평균값으로 미끄러지는 것**을 경계한다
- 둘 다 **검증 가능성**을 중요하게 본다

## 차이점

### 1) 추상도

- `claude-design-workflow.md`는 브리핑부터 handoff까지의 큰 흐름을 잡는다
- `huashu-design`은 실제로 무엇을 모으고, 무엇을 검증하고, 어떤 자산을 써야 하는지까지 내린다
- 전자는 설계도, 후자는 작업 지침서에 가깝다

### 2) 적용 대상

- `claude-design-workflow.md`는 범용 디자인 작업에 맞다
- `huashu-design`은 HTML 기반의 고정밀 시각 산출물에 더 가깝다
- 슬라이드, 애니메이션, App mockup, 고해상도 프로토타입에서 `huashu-design`의 규율이 더 강하게 작동한다

### 3) 강제력

- `claude-design-workflow.md`는 단계와 철학을 정리한다
- `huashu-design`은 사실 검증, 브랜드 자산 확보, 품질 기준까지 더 강하게 묶는다
- 특히 `huashu-design`은 브랜드 작업에서 logo, product image, UI screenshot 같은 실제 자산을 거의 필수로 본다

### 4) 실패 방지 방식

- `claude-design-workflow.md`는 방향 없는 시작, 레퍼런스 부재, 토큰 미작성 같은 큰 실패를 막는다
- `huashu-design`은 generic output, 잘못된 브랜드 해석, 낮은 품질의 대체 소재 사용을 막는다

## 서로 보완하는 방식

### Claude 워크플로우가 앞단에서 하는 일

- 작업 목표를 정리한다
- 금지 패턴을 명시한다
- 레퍼런스를 수집한다
- DESIGN.md를 먼저 쓴다
- 토큰과 본문을 분리한다

### Huashu-Design이 뒤단에서 하는 일

- 실제 자산을 확보한다
- 필요하면 사실을 재검증한다
- HTML 기반 고정밀 시안으로 옮긴다
- 슬라이드나 애니메이션 같은 결과물에 맞게 표현 언어를 조절한다
- 작업 중간에 품질이 평균값으로 떨어지는 걸 막는다

## 실무적으로는 이렇게 쓰는 게 좋다

1. `claude-design-workflow.md`로 작업의 순서와 기준을 정한다
2. 레퍼런스와 DESIGN.md를 먼저 고정한다
3. `huashu-design`으로 실제 시각 산출물을 만든다
4. 브랜드 작업이면 로고, 제품 이미지, UI 캡처를 먼저 확보한다
5. 마지막에 검증과 diff를 본다

## 내 해석

- `claude-design-workflow.md`는 **팀의 운영 방식**
- `huashu-design`은 **강한 제작 철학**
- 둘의 관계는 경쟁이 아니라 층위가 다르다
- Claude 쪽은 작업을 잘 시작하게 만들고, Huashu 쪽은 결과물이 흔한 웹 템플릿처럼 무너지는 걸 막는다
- 그래서 둘을 합치면 “설계가 있는 제작”이 된다

## 주의점

- `huashu-design`은 매우 강한 규칙이 있어서, 모든 작업에 무조건 적용하면 과해질 수 있다
- 반대로 `claude-design-workflow.md`만 쓰면 실행 단계에서 디테일이 약해질 수 있다
- 브랜드가 명확하고 결과물이 시각적으로 중요하면 `huashu-design` 비중을 높인다
- 문서 정리나 일반 UI 규칙 설계는 `claude-design-workflow.md` 중심이 더 낫다

## 추천 사용 기준

- 기획과 방향 합의: `claude-design-workflow.md`
- 참고 이미지 해석: `huashu-design`
- 고정밀 프로토타입 제작: `huashu-design`
- DESIGN.md 작성 및 팀 합의: `claude-design-workflow.md`
- 브랜드 자산 확인이 필요한 실제 제작: `huashu-design`

