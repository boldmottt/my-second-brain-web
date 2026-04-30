---
type: work
project: "Console Cockpit Mockup"
status: active
priority: P1
agent: Hermes (execute_pending)
created: 2026-04-28
updated: 2026-04-28
tags:
  - product-design
  - cockpit
  - mockup
  - design-research
---

# Reference Board — Console Cockpit Mockup 시각화 보드

## 목적

[[2026-04-28-console-cockpit-design-references]] 아젠다에서 승인된 6개 계열 18개 레퍼런스를
시각적으로 비교할 수 있는 HTML 보드를 생성한다.

## 사용 방법

1. `reference-board.html`을 브라우저에서 연다
2. 6개 계열별 카드가 그리드로 배치된다
3. 각 카드는 레퍼런스명, 핵심 특징, 평가 점수(7개 항목)를 표시
4. hover 시 상세 정보가展开된다

## 평가 점수 (7개 항목, 5점 척도)

| 기준 | 설명 |
|------|------|
| 상태 가시성 | 시스템 상태 한눈 파악 정도 |
| 실행 밀도 | 단위 면적당 실행 명령 수 |
| 오조작 방지 | 실수 시 복구 경로 명확성 |
| 물리 컨트롤 연동 | 하드웨어-소프트웨어 동기화 |
| 환경 내성 | 열악한 환경 가독성 |
| 태블릿 축소 적합성 | 큰 화면 → 태블릿 전환 유지 |
| 시각적 신뢰감 | 전문성, 안정성, 신뢰 디자인 |

## 6개 계열 요약

### 1. 미션 컨트롤 / 지휘실 UI
- NASA ISS, 해군 작전실, 공항 관제탑
- **강점:** 다중 시스템 동시 모니터링, 상황 인식
- **약점:** 대형 고정 설치 기반

### 2. 산업용 제어 패널 / SCADA
- 발전소, 철도 신호, 공장 자동화
- **강점:** 안전 우선 UI, 고밀도 실행
- **약점:** 시각적 심미성 부족

### 3. 자동차 콕핏 / 인포테인먼트
- BMW iDrive, Tesla, Mercedes MBUX
- **강점:** 물리+터치 하이브리드, 브랜드 이미지
- **약점:** 안전성보다 미관 우선 경향

### 4. 의료 장비 모니터링 UI
- 수술실, 중환자실, MRI 제어국
- **강점:** 경고 계층화, 안전 인터록
- **약점:** 고정 설치, 특수 장비 전용

### 5. 물리 컨트롤 연동 태블릿 UI
- 드론 조종기, 로봇 원격 조작, 선박 브리지
- **강점:** 물리+전자 통합, 휴대성
- **약점:** 고가 전문 장비

### 6. 항공기 MFD / HUD
- F-35, Boeing 787, 헬리콥터 HUD
- **강점:** 고밀도 상태 표시, 긴급 상황 처리
- **약점:** 극도로 특수화된 환경

---

*Decision Note: [[2026-04-28-console-cockpit-design-references]]*
*Criteria: [[design-reference-criteria]]*
