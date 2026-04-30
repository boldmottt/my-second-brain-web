---
type: learning
topic: "Rubric Labs DESIGN.md Curriculum"
status: active
source_url: "https://rubric.im/curriculum/design-md"
updated: 2026-04-29
tags:
  - learning
  - design-system
  - design-md
---

# Rubric Labs DESIGN.md 커리큘럼

## 한 줄 요약

`DESIGN.md`는 AI와 사람이 함께 읽는 디자인 시스템 원본 포맷이다. YAML 토큰은 규범, 마크다운 본문은 이유와 가드레일을 담는다.

## 학습 범위

- 메인 페이지
- `https://rubric.im/curriculum/design-md/1`
- `https://rubric.im/curriculum/design-md/2`
- `https://rubric.im/curriculum/design-md/3`
- `https://rubric.im/curriculum/design-md/4`
- `https://rubric.im/curriculum/design-md/5`
- `https://rubric.im/curriculum/design-md/6`
- `https://rubric.im/curriculum/design-md/7`
- `https://rubric.im/curriculum/design-md/8`
- `https://rubric.im/curriculum/design-md/9`
- `https://rubric.im/curriculum/design-md/10`
- `https://rubric.im/curriculum/design-md/11`
- `https://rubric.im/curriculum/design-md/12`
- `https://rubric.im/curriculum/design-md/13`
- `https://rubric.im/curriculum/design-md/14`
- `https://rubric.im/curriculum/design-md/15`
- `https://rubric.im/curriculum/design-md/16`
- `https://rubric.im/curriculum/design-md/17`
- `https://rubric.im/curriculum/design-md/18`
- `https://rubric.im/curriculum/design-md/19`
- `https://rubric.im/curriculum/design-md/20`
- `https://rubric.im/curriculum/design-md/21`
- `https://rubric.im/curriculum/design-md/22`
- `https://rubric.im/curriculum/design-md/23`
- `https://rubric.im/curriculum/design-md/24`
- `https://rubric.im/curriculum/design-md/25`
- `https://rubric.im/curriculum/design-md/26`
- `https://rubric.im/curriculum/design-md/27`
- `https://rubric.im/curriculum/design-md/28`

## 구조

1. 포맷 철학
2. 토큰 스키마
3. 섹션 구조
4. 실제 예시
5. CLI 명령
6. 린트 규칙
7. 확장성 정책
8. 최종 정리

## 핵심 원리

1. 토큰은 기계가 읽는 정답이다.
2. 본문은 사람이 읽는 이유와 적용 지침이다.
3. 값 형식은 좁게, 이름은 넓게 두는 편이 운영에 좋다.
4. 섹션 순서는 `Overview -> Colors -> Typography -> Layout -> Elevation & Depth -> Shapes -> Components -> Do's and Don'ts` 흐름을 따른다.
5. `lint`, `diff`, `export`, `spec`이 있어야 포맷이 실제 운영된다.
6. `broken-ref`는 치명 오류이고, 나머지 규칙은 경고나 정보로 보완한다.
7. 생태계 연동은 DTCG, Tailwind, Figma까지 열어 둔다.

## 챕터 메모

### 포맷 철학

- DESIGN.md는 self-contained plain text 디자인 시스템이다.
- YAML frontmatter와 Markdown body를 분리한다.
- 토큰이 우선이고 본문은 설명이다.

### 토큰 스키마

- `colors`는 hex만 허용한다.
- `spacing`과 `rounded`는 스케일 기반이다.
- `typography`는 의미 기반 레벨과 세부 속성으로 나뉜다.
- 참조 문법 `{path.to.token}`을 쓴다.

### 섹션 구조

- Overview는 브랜드 성격과 감정 톤을 적는다.
- Colors는 최소 primary를 반드시 둔다.
- Typography와 Layout은 위계와 간격을 정한다.
- Elevation과 Shapes는 깊이와 곡률 전략을 설명한다.
- Components는 자주 쓰는 컴포넌트의 variant와 상태를 고정한다.
- Do's and Don'ts는 실수를 막는 가드레일이다.

### 예시

- Atmospheric Glass: 화려한 배경 + 유리 렌즈 UI
- Paws & Paths: 오렌지와 블루의 역할 분리
- Totality Festival: 색이 서사를 담는 다크 글래스

### CLI

- `lint`: 파일 검사
- `diff`: 버전 비교
- `export`: Tailwind / DTCG로 변환
- `spec`: 스펙 본문 출력

### 린트

- `broken-ref`와 `missing-primary`를 먼저 본다.
- 대비 비율은 WCAG AA 기준을 따른다.
- 사용 안 하는 토큰과 누락 섹션을 잡는다.
- section order와 token summary는 운영 대시보드 성격이다.

### 확장성

- 낯선 입력은 보존하고, 모호함에는 엄격하다.
- 스펙 밖 내용도 무조건 버리기보다 경고/보존으로 처리한다.
- DESIGN.md는 기존 생태계와 양방향 연결을 노린다.

## 내 메모

이 포맷은 디자인 문서를 단순한 안내문이 아니라, AI 에이전트가 여러 세션에 걸쳐 같은 스타일을 유지하게 하는 운영 원본으로 본다.
실무에 적용할 때는 "토큰은 기계용 규범, 본문은 사람용 정책"이라는 분리를 유지하는 게 핵심이다.

## 챕터 노트

- [chapters.md](./chapters.md)
