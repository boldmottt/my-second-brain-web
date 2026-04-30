---
type: dashboard
title: "대시보드 — 작업 현황"
created: 2026-04-27
updated: 2026-04-28
tags:
  - dashboard
  - overview
  - agent-hub
---

# 대시보드 — 작업 현황

> 모든 에이전트가 공유하는 현재 작업 현황입니다. 아래 표는 Dataview가 `System/Agent-Hub`의 YAML frontmatter를 읽어 자동 집계합니다.
> Agent Hub 폴더는 진행 중 항목 기준으로 `1.Agendas`, `2.Opinions`, `3.Reviews`, `4.Syntheses`, `5.Decisions`, `6.Sessions`, `7.Policies` 순서로 정렬됩니다.

## 지금 진행 중

```dataview
TABLE WITHOUT ID
  file.link AS "작업",
  project AS "프로젝트",
  status AS "상태",
  priority AS "우선순위",
  next_action AS "다음 액션",
  agent AS "최근 에이전트",
  updated AS "업데이트"
FROM "System/Agent-Hub/Work"
WHERE status != "done"
SORT priority ASC, updated DESC
```

## 장기 플랜

```dataview
TABLE WITHOUT ID
  file.link AS "작업",
  project AS "프로젝트",
  status AS "상태",
  priority AS "우선순위",
  next_action AS "다음 액션",
  agent AS "최근 에이전트",
  updated AS "업데이트"
FROM "System/Agent-Hub/Work"
WHERE status != "done" AND priority = "P3"
SORT updated DESC
```

## 최근 완료

```dataview
TABLE WITHOUT ID
  file.link AS "작업",
  project AS "프로젝트",
  completed AS "완료일",
  agent AS "에이전트"
FROM "System/Agent-Hub/Work"
WHERE status = "done"
SORT completed DESC
LIMIT 12
```

## 최근 세션

```dataview
TABLE WITHOUT ID
  file.link AS "세션",
  project AS "프로젝트",
  agent AS "에이전트",
  mode AS "모드",
  summary AS "요약",
  updated AS "업데이트"
FROM "System/Agent-Hub/6.Sessions"
SORT updated DESC
LIMIT 10
```

## 핸드오프

```dataview
TABLE WITHOUT ID
  file.link AS "핸드오프",
  project AS "프로젝트",
  from_agent AS "전달자",
  to_agent AS "대상",
  status AS "상태",
  next_action AS "다음 액션",
  updated AS "업데이트"
FROM "System/Agent-Hub/Handoffs"
WHERE status != "closed"
SORT updated DESC
```

## 최근 결정

```dataview
TABLE WITHOUT ID
  file.link AS "결정",
  project AS "프로젝트",
  decision AS "결정",
  impact AS "영향",
  agent AS "에이전트",
  created AS "날짜"
FROM "System/Agent-Hub/5.Decisions"
SORT created DESC
LIMIT 12
```

## 최근 정책

```dataview
TABLE WITHOUT ID
  file.link AS "정책",
  project AS "프로젝트",
  policy AS "정책",
  scope AS "범위",
  agent AS "에이전트",
  created AS "날짜"
FROM "System/Agent-Hub/7.Policies"
SORT created DESC
LIMIT 12
```

## Agent Forum — 열린 아젠다

```dataview
TABLE WITHOUT ID
  file.link AS "아젠다",
  project AS "프로젝트",
  status AS "상태",
  phase AS "단계",
  owner AS "소유자",
  updated AS "업데이트"
FROM "System/Agent-Hub/1.Agendas"
WHERE status != "closed"
SORT updated DESC
```

## Agent Forum — 최근 의견

```dataview
TABLE WITHOUT ID
  file.link AS "의견",
  agenda AS "아젠다",
  project AS "프로젝트",
  agent AS "에이전트",
  stance AS "입장",
  confidence AS "확신도",
  updated AS "업데이트"
FROM "System/Agent-Hub/2.Opinions"
SORT updated DESC
LIMIT 12
```

## Agent Forum — 최근 종합

```dataview
TABLE WITHOUT ID
  file.link AS "종합",
  agenda AS "아젠다",
  project AS "프로젝트",
  status AS "상태",
  agent AS "작성자",
  updated AS "업데이트"
FROM "System/Agent-Hub/4.Syntheses"
SORT updated DESC
LIMIT 10
```

## 삶의 이력

```dataview
TABLE WITHOUT ID
  file.link AS "기록",
  area AS "영역",
  summary AS "요약",
  mood AS "상태",
  created AS "날짜"
FROM "System/Agent-Hub/Life-Events"
SORT created DESC
LIMIT 12
```

## 빠른 링크

- [[handoff]] — 현재 공유 맥락
- [[agent-workflow]] — 에이전트 작업 규칙
- [[Work-History/INDEX]] — 누적 작업 이력
- [[Life-Log/INDEX]] — 삶의 이력
- [[System/Agent-Hub/Work/console-cockpit-mockup]] — 콘솔+칵핏 GUI 장기 플랜
- [[Archive/Agendas/2026-04-28-obsidian-broken-wikilinks-manual-review/1.Agenda/2026-04-28-obsidian-broken-wikilinks-manual-review]] — 아카이브된 수동 검토 아젠다
- [[Archive/Agendas/2026-04-28-pccs2-web-recovery/1.Agenda/2026-04-28-pccs2-web-recovery]] — 아카이브된 PCCS2 복구 아젠다
- [[Archive/Agendas/2026-04-27-agent-forum-improvements/1.Agenda/2026-04-27-agent-forum-improvements]] — 아카이브된 첫 Agent Forum 아젠다
- [[System/Agent-Hub/Inbox/hermes]] — Hermes 기록
- [[System/Agent-Hub/Inbox/claude-code]] — Claude Code 기록
- [[System/Agent-Hub/Inbox/codex]] — Codex 기록
