# 🆕 도메인 만들기 버튼 설정서

아래는 Notion UI에서 `Template button`으로 설정하는 방법입니다.

## 1) 버튼 만들기

`AI HUB` 루트 페이지에서:

1. `/template` 입력
2. 버튼 이름을 `🆕 도메인 만들기` 로 변경
3. 템플릿 편집 화면에서 아래 구조를 그대로 구성

---

## 2) 버튼 클릭 시 생성될 구조

`📁 [새 도메인 이름]`

- `🧠 Domain Context` (페이지)
- `📋 Quick Paste Block` (페이지)
- `📝 Session Logs` (인라인 DB)
- `🔄 Handoff Board` (인라인 DB)
- `📌 Active Tasks` (인라인 DB)
- `📖 Decision Log` (인라인 DB)
- `💡 Idea Inbox` (인라인 DB)
- `📂 Reference` (페이지)

---

## 3) 페이지 본문 템플릿

### 🧠 Domain Context

```text
⚠️ 이 문서는 1~2페이지 이내로 유지합니다. 2주 이상 업데이트하지 않았으면 다음 세션에서 현행화부터 수행합니다.

# [새 도메인 이름] — Domain Context
최종 업데이트: [YYYY-MM-DD]

## 이 도메인은?
[이 프로젝트의 한 줄 설명]

## 현재 상태
- 단계: [예: MVP 개발 중]
- 목표: [예: 2026년 6월 출시]
- 기술 스택: [예: Next.js, Supabase]

## 핵심 맥락
[타겟 유저, 핵심 기능, 디자인 시스템, DB 구조 등]

## 현재 가장 중요한 것
1. [우선순위 1]
2. [우선순위 2]
```

### 📋 Quick Paste Block (코드 블록)

```text
당신은 나의 AI 어시스턴트입니다.
아래 정보를 읽고 현재 상황을 파악한 뒤 작업을 시작하세요.

## Global Context
[Global Master Context 내용]

## Domain Context
[이 도메인의 Domain Context 내용]

## 현재 Handoff 대기 항목
[Handoff Board 대기 항목]

위 정보를 바탕으로:
1. 현재 상황을 1~2줄로 요약
2. 이어서 진행할 작업을 제안
```

### 📂 Reference

```text
📎 이 도메인 관련 정적 자료 보관소입니다. 문서, 링크, 파일, 경쟁사 분석, 디자인 시안 등을 저장하세요.

## 문서
## 링크 모음
## 디자인/이미지
```

---

## 4) 데이터베이스 속성 템플릿

### 📝 Session Logs

- `Task Title` (Title)
- `Date` (Date)
- `AI Model` (Select): `Claude Opus`, `Claude Sonnet`, `Claude Code`, `GPT-4o`, `GPT-o1`, `GPT-o3`, `Gemini Pro`, `기타`
- `Platform` (Select): `Web Chat`, `API`, `Claude Code`, `Cursor`, `기타`
- `Summary` (Text)
- `Key Output` (URL)
- `Open Items` (Text)
- `Next Action` (Text)
- `Handoff Note` (Text)
- `Record Worth` (Checkbox)

권장 뷰:
- `최신순` 테이블, `Date` 내림차순 정렬

### 🔄 Handoff Board

- `Task` (Title)
- `Status` (Status): `🟡 대기`, `🟠 진행 중`, `🟢 인수 완료`
- `담당 AI` (Select): `Claude Opus`, `Claude Code`, `GPT-4o`, `미정`
- `선행 조건` (Text)
- `참고 자료` (Text)
- `예상 작업 범위` (Text)
- `시작일` (Date)

권장 뷰:
- `칸반 보드` (Board), `Status` 기준 그룹

### 📌 Active Tasks

- `Task` (Title)
- `Status` (Select): `대기`, `진행 중`, `완료`, `보류`
- `Priority` (Select): `★★★`, `★★☆`, `★☆☆`
- `Assignee` (Select): `나`, `Claude`, `GPT`, `Claude Code`, `미정`
- `Due` (Date)
- `Notes` (Text)
- `Related Session` (Relation -> Session Logs)
- `Related Decision` (Relation -> Decision Log)

### 📖 Decision Log

- `Decision` (Title)
- `Date` (Date)
- `Options Considered` (Text)
- `Chosen` (Text)
- `Reason` (Text)
- `AI Model` (Select): `Claude Opus`, `Claude Code`, `GPT-4o`, `Gemini`, `기타`
- `Status` (Select): `유효`, `번복됨`, `재검토 필요`

### 💡 Idea Inbox

- `Idea` (Title)
- `Date` (Date)
- `Source` (Select): `세션 중`, `일상에서`, `리서치 중`, `기타`
- `Status` (Select): `미분류`, `→ Active Tasks 승격`, `폐기`

---

## 5) 운용 규칙

- 버튼으로 새 도메인을 만들면, 생성 직후 도메인 이름을 실제 이름으로 변경
- `Quick Paste Block`은 세션 시작 전에 최신 상태로 갱신
- `Handoff Board` 대기 항목은 3개 이내 유지
- 완료된 작업은 `Active Tasks`/`Decision Log`로 정리
