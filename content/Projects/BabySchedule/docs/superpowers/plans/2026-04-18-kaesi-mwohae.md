# 깨시뭐해 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 아기의 깨어있는 시간(깨시)마다 AI 활동 추천과 자유 대화를 제공하는 모바일 최적화 웹앱을 Next.js + Supabase + Claude API로 구축한다.

**Architecture:** Next.js App Router로 페이지와 API Routes를 단일 프로젝트에서 관리. Supabase로 인증·DB·실시간 동기화 처리. Claude API(claude-sonnet-4-6)로 활동 추천 및 대화 기능 제공. activity_cache 테이블로 같은 날 중복 API 호출 방지.

**Tech Stack:** Next.js 14 (App Router), TypeScript, Tailwind CSS, Supabase (Auth + PostgreSQL + Realtime), Anthropic SDK (@anthropic-ai/sdk), Jest + React Testing Library

---

## File Structure

```
깨시뭐해/                              # 프로젝트 루트
├── src/
│   ├── app/
│   │   ├── layout.tsx                 # Root layout (auth 감지)
│   │   ├── page.tsx                   # 오늘 화면 (메인)
│   │   ├── week/page.tsx              # 주간 뷰
│   │   ├── settings/page.tsx          # 설정 화면
│   │   ├── onboarding/page.tsx        # 최초 프로필 설정
│   │   └── api/
│   │       ├── activities/route.ts    # 활동 추천 API
│   │       ├── chat/route.ts          # AI 대화 API
│   │       └── import/route.ts        # BabyTime 파일 파싱 API
│   ├── components/
│   │   ├── wake-window-card/
│   │   │   ├── WakeWindowCard.tsx     # 깨시 카드 (활동 + 채팅 포함)
│   │   │   ├── ActivityList.tsx       # 활동 추천 목록
│   │   │   └── ChatBox.tsx            # 대화 입력 + 히스토리
│   │   ├── week/
│   │   │   ├── WeekTabs.tsx           # 날짜 탭 네비게이션
│   │   │   └── DaySchedule.tsx        # 날짜별 깨시 카드 목록
│   │   ├── settings/
│   │   │   ├── ProfileForm.tsx        # 아기 프로필 폼
│   │   │   ├── WakeWindowSettings.tsx # 깨시 횟수·시간 설정
│   │   │   └── BabyTimeImport.tsx     # BabyTime 파일 가져오기
│   │   └── ui/
│   │       ├── Button.tsx
│   │       └── Input.tsx
│   ├── lib/
│   │   ├── supabase/
│   │   │   ├── client.ts              # 브라우저용 Supabase 클라이언트
│   │   │   ├── server.ts              # 서버용 Supabase 클라이언트
│   │   │   └── types.ts               # DB 타입 정의
│   │   ├── claude/
│   │   │   ├── activities.ts          # 활동 추천 프롬프트 + 호출
│   │   │   └── chat.ts                # 대화 프롬프트 + 응답 타입 판별
│   │   ├── babytime/
│   │   │   └── parser.ts              # txt/csv 파일 파서
│   │   └── utils/
│   │       ├── age.ts                 # 생년월일 → 개월 수 계산
│   │       └── time.ts                # 시간 포맷 유틸리티
│   ├── hooks/
│   │   ├── useProfile.ts              # 아기 프로필 훅
│   │   ├── useWakeWindows.ts          # 깨시 설정 훅
│   │   └── useActivities.ts           # 활동 추천 + 캐시 훅
│   └── styles/
│       ├── globals.css
│       └── tokens.css
├── supabase/
│   └── migrations/
│       └── 001_initial_schema.sql     # DB 스키마
├── __tests__/
│   ├── lib/
│   │   ├── age.test.ts
│   │   ├── time.test.ts
│   │   ├── babytime-parser.test.ts
│   │   └── claude-chat.test.ts
│   └── components/
│       ├── ActivityList.test.tsx
│       └── WakeWindowCard.test.tsx
├── .env.local.example
├── jest.config.ts
└── package.json
```

---

## Task 1: 프로젝트 초기 세팅

**Files:**
- Create: `깨시뭐해/` (프로젝트 루트 전체)
- Create: `깨시뭐해/.env.local.example`
- Create: `깨시뭐해/jest.config.ts`

- [ ] **Step 1: Next.js 프로젝트 생성**

```bash
npx create-next-app@latest 깨시뭐해 \
  --typescript \
  --tailwind \
  --app \
  --src-dir \
  --import-alias "@/*" \
  --no-eslint
cd 깨시뭐해
```

- [ ] **Step 2: 필수 패키지 설치**

```bash
npm install @anthropic-ai/sdk @supabase/supabase-js @supabase/ssr
npm install -D jest jest-environment-jsdom @testing-library/react @testing-library/jest-dom @types/jest ts-jest
```

- [ ] **Step 3: jest.config.ts 작성**

```typescript
// jest.config.ts
import type { Config } from 'jest'

const config: Config = {
  testEnvironment: 'jsdom',
  setupFilesAfterFramework: ['<rootDir>/jest.setup.ts'],
  moduleNameMapper: {
    '^@/(.*)$': '<rootDir>/src/$1',
  },
  transform: {
    '^.+\\.tsx?$': ['ts-jest', { tsconfig: { jsx: 'react-jsx' } }],
  },
}

export default config
```

- [ ] **Step 4: jest.setup.ts 작성**

```typescript
// jest.setup.ts
import '@testing-library/jest-dom'
```

- [ ] **Step 5: .env.local.example 작성**

```bash
# .env.local.example
NEXT_PUBLIC_SUPABASE_URL=your-supabase-url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-supabase-anon-key
ANTHROPIC_API_KEY=your-anthropic-api-key
```

- [ ] **Step 6: 실제 .env.local 생성 후 값 입력**

```bash
cp .env.local.example .env.local
# .env.local 열어서 실제 키 입력
```

- [ ] **Step 7: 개발 서버 실행 확인**

```bash
npm run dev
# http://localhost:3000 브라우저에서 Next.js 기본 화면 확인
```

- [ ] **Step 8: 커밋**

```bash
git add .
git commit -m "chore: Next.js + Supabase + Claude 초기 세팅"
```

---

## Task 2: Supabase DB 스키마

**Files:**
- Create: `supabase/migrations/001_initial_schema.sql`
- Create: `src/lib/supabase/types.ts`

- [ ] **Step 1: 마이그레이션 파일 작성**

```sql
-- supabase/migrations/001_initial_schema.sql

-- 아기 프로필
create table profiles (
  id uuid primary key default gen_random_uuid(),
  owner_user_id uuid references auth.users not null,
  baby_name text not null,
  birth_date date not null,
  notes text,
  created_at timestamptz default now()
);

-- 프로필 멤버 (배우자 공유)
create table profile_members (
  profile_id uuid references profiles(id) on delete cascade not null,
  user_id uuid references auth.users not null,
  primary key (profile_id, user_id)
);

-- 깨시 설정
create table wake_windows (
  id uuid primary key default gen_random_uuid(),
  profile_id uuid references profiles(id) on delete cascade not null,
  window_index integer not null,        -- 0-based (0=깨시1)
  duration_minutes integer not null,
  start_time time,                      -- nullable, 선택 입력
  updated_at timestamptz default now(),
  unique (profile_id, window_index)
);

-- 활동 추천 캐시
create table activity_cache (
  id uuid primary key default gen_random_uuid(),
  profile_id uuid references profiles(id) on delete cascade not null,
  cache_date date not null,
  window_index integer not null,
  activities jsonb not null,            -- Activity[] JSON
  created_at timestamptz default now(),
  unique (profile_id, cache_date, window_index)
);

-- 배우자 초대
create table invitations (
  id uuid primary key default gen_random_uuid(),
  profile_id uuid references profiles(id) on delete cascade not null,
  token text unique not null,
  accepted_at timestamptz,
  created_at timestamptz default now()
);

-- RLS 활성화
alter table profiles enable row level security;
alter table profile_members enable row level security;
alter table wake_windows enable row level security;
alter table activity_cache enable row level security;
alter table invitations enable row level security;

-- RLS 정책: 본인 프로필 + 멤버로 추가된 프로필 접근 허용
create policy "profiles_access" on profiles
  for all using (
    owner_user_id = auth.uid()
    or id in (
      select profile_id from profile_members where user_id = auth.uid()
    )
  );

create policy "wake_windows_access" on wake_windows
  for all using (
    profile_id in (
      select id from profiles
      where owner_user_id = auth.uid()
         or id in (select profile_id from profile_members where user_id = auth.uid())
    )
  );

create policy "activity_cache_access" on activity_cache
  for all using (
    profile_id in (
      select id from profiles
      where owner_user_id = auth.uid()
         or id in (select profile_id from profile_members where user_id = auth.uid())
    )
  );

create policy "invitations_owner" on invitations
  for all using (
    profile_id in (select id from profiles where owner_user_id = auth.uid())
  );

create policy "profile_members_access" on profile_members
  for all using (user_id = auth.uid());
```

- [ ] **Step 2: Supabase 대시보드에서 SQL 실행**

Supabase 프로젝트 → SQL Editor → 위 SQL 붙여넣고 실행. 테이블 5개 생성 확인.

- [ ] **Step 3: DB 타입 정의 작성**

```typescript
// src/lib/supabase/types.ts

export interface Activity {
  name: string
  duration: string   // 예: "5분", "15분"
  effect: string     // 발달 효과 한 줄
}

export interface Profile {
  id: string
  owner_user_id: string
  baby_name: string
  birth_date: string  // ISO date string "YYYY-MM-DD"
  notes: string | null
  created_at: string
}

export interface WakeWindow {
  id: string
  profile_id: string
  window_index: number
  duration_minutes: number
  start_time: string | null  // "HH:MM" 형식 or null
  updated_at: string
}

export interface ActivityCache {
  id: string
  profile_id: string
  cache_date: string
  window_index: number
  activities: Activity[]
  created_at: string
}

export interface Invitation {
  id: string
  profile_id: string
  token: string
  accepted_at: string | null
  created_at: string
}

export interface ChatMessage {
  role: 'user' | 'assistant'
  content: string
}

export interface ChatResponse {
  type: 'answer' | 'update'
  content: string
  activities?: Activity[]
}
```

- [ ] **Step 4: 커밋**

```bash
git add supabase/ src/lib/supabase/types.ts
git commit -m "feat: Supabase DB 스키마 및 타입 정의"
```

---

## Task 3: Supabase 클라이언트 + 유틸리티 함수

**Files:**
- Create: `src/lib/supabase/client.ts`
- Create: `src/lib/supabase/server.ts`
- Create: `src/lib/utils/age.ts`
- Create: `src/lib/utils/time.ts`
- Create: `__tests__/lib/age.test.ts`
- Create: `__tests__/lib/time.test.ts`

- [ ] **Step 1: age.ts 테스트 작성**

```typescript
// __tests__/lib/age.test.ts
import { getAgeInMonths, getAgeLabel } from '@/lib/utils/age'

describe('getAgeInMonths', () => {
  it('3개월 아기를 정확히 계산한다', () => {
    const birthDate = new Date('2026-01-18')
    const today = new Date('2026-04-18')
    expect(getAgeInMonths(birthDate, today)).toBe(3)
  })

  it('0개월(신생아)을 계산한다', () => {
    const birthDate = new Date('2026-04-01')
    const today = new Date('2026-04-18')
    expect(getAgeInMonths(birthDate, today)).toBe(0)
  })

  it('11개월을 계산한다', () => {
    const birthDate = new Date('2025-05-18')
    const today = new Date('2026-04-18')
    expect(getAgeInMonths(birthDate, today)).toBe(11)
  })
})

describe('getAgeLabel', () => {
  it('0개월이면 "신생아"를 반환한다', () => {
    expect(getAgeLabel(0)).toBe('신생아 (0개월)')
  })

  it('3개월이면 "3개월"을 반환한다', () => {
    expect(getAgeLabel(3)).toBe('3개월')
  })
})
```

- [ ] **Step 2: 테스트 실행 — 실패 확인**

```bash
npx jest __tests__/lib/age.test.ts
# Expected: FAIL — getAgeInMonths not found
```

- [ ] **Step 3: age.ts 구현**

```typescript
// src/lib/utils/age.ts
export function getAgeInMonths(birthDate: Date, today: Date = new Date()): number {
  const years = today.getFullYear() - birthDate.getFullYear()
  const months = today.getMonth() - birthDate.getMonth()
  return years * 12 + months
}

export function getAgeLabel(ageMonths: number): string {
  if (ageMonths === 0) return '신생아 (0개월)'
  return `${ageMonths}개월`
}
```

- [ ] **Step 4: 테스트 통과 확인**

```bash
npx jest __tests__/lib/age.test.ts
# Expected: PASS (3 tests)
```

- [ ] **Step 5: time.ts 테스트 작성**

```typescript
// __tests__/lib/time.test.ts
import { formatDuration, formatTimeRange, parseTimeString } from '@/lib/utils/time'

describe('formatDuration', () => {
  it('30분을 "30분"으로 포맷한다', () => {
    expect(formatDuration(30)).toBe('30분')
  })

  it('90분을 "1시간 30분"으로 포맷한다', () => {
    expect(formatDuration(90)).toBe('1시간 30분')
  })

  it('60분을 "1시간"으로 포맷한다', () => {
    expect(formatDuration(60)).toBe('1시간')
  })

  it('180분을 "3시간"으로 포맷한다', () => {
    expect(formatDuration(180)).toBe('3시간')
  })
})

describe('formatTimeRange', () => {
  it('시작 시간과 분을 더해 범위 문자열을 반환한다', () => {
    expect(formatTimeRange('09:00', 90)).toBe('오전 9:00~10:30')
  })

  it('오후 시간을 올바르게 처리한다', () => {
    expect(formatTimeRange('13:00', 60)).toBe('오후 1:00~2:00')
  })
})

describe('parseTimeString', () => {
  it('"09:00"을 {hours: 9, minutes: 0}으로 파싱한다', () => {
    expect(parseTimeString('09:00')).toEqual({ hours: 9, minutes: 0 })
  })
})
```

- [ ] **Step 6: 테스트 실행 — 실패 확인**

```bash
npx jest __tests__/lib/time.test.ts
# Expected: FAIL
```

- [ ] **Step 7: time.ts 구현**

```typescript
// src/lib/utils/time.ts
export function formatDuration(minutes: number): string {
  const hours = Math.floor(minutes / 60)
  const mins = minutes % 60
  if (hours === 0) return `${mins}분`
  if (mins === 0) return `${hours}시간`
  return `${hours}시간 ${mins}분`
}

export function parseTimeString(timeStr: string): { hours: number; minutes: number } {
  const [hours, minutes] = timeStr.split(':').map(Number)
  return { hours, minutes }
}

export function formatTimeRange(startTime: string, durationMinutes: number): string {
  const { hours, minutes } = parseTimeString(startTime)
  const totalStartMins = hours * 60 + minutes
  const totalEndMins = totalStartMins + durationMinutes

  const endHours = Math.floor(totalEndMins / 60) % 24
  const endMins = totalEndMins % 60

  const formatTime = (h: number, m: number) => {
    const period = h < 12 ? '오전' : '오후'
    const displayHour = h % 12 || 12
    const displayMin = m === 0 ? '00' : String(m).padStart(2, '0')
    return `${period} ${displayHour}:${displayMin}`
  }

  return `${formatTime(hours, minutes)}~${formatTime(endHours, endMins).replace(/^오[전후] /, '')}`
}
```

- [ ] **Step 8: 테스트 통과 확인**

```bash
npx jest __tests__/lib/time.test.ts
# Expected: PASS (6 tests)
```

- [ ] **Step 9: Supabase 클라이언트 작성**

```typescript
// src/lib/supabase/client.ts
import { createBrowserClient } from '@supabase/ssr'

export function createClient() {
  return createBrowserClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!
  )
}
```

```typescript
// src/lib/supabase/server.ts
import { createServerClient } from '@supabase/ssr'
import { cookies } from 'next/headers'

export async function createClient() {
  const cookieStore = await cookies()
  return createServerClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
    {
      cookies: {
        getAll() { return cookieStore.getAll() },
        setAll(cookiesToSet) {
          cookiesToSet.forEach(({ name, value, options }) =>
            cookieStore.set(name, value, options)
          )
        },
      },
    }
  )
}
```

- [ ] **Step 10: 커밋**

```bash
git add src/lib/ __tests__/lib/
git commit -m "feat: 유틸리티 함수 + Supabase 클라이언트 (TDD)"
```

---

## Task 4: 인증 (Supabase Magic Link)

**Files:**
- Create: `src/app/login/page.tsx`
- Create: `src/app/auth/callback/route.ts`
- Modify: `src/app/layout.tsx`

- [ ] **Step 1: 로그인 페이지 작성**

```typescript
// src/app/login/page.tsx
'use client'
import { useState } from 'react'
import { createClient } from '@/lib/supabase/client'

export default function LoginPage() {
  const [email, setEmail] = useState('')
  const [sent, setSent] = useState(false)
  const supabase = createClient()

  async function handleLogin(e: React.FormEvent) {
    e.preventDefault()
    await supabase.auth.signInWithOtp({
      email,
      options: { emailRedirectTo: `${location.origin}/auth/callback` },
    })
    setSent(true)
  }

  if (sent) {
    return (
      <main className="min-h-screen flex flex-col items-center justify-center p-6">
        <h1 className="text-2xl font-bold mb-4">깨시뭐해</h1>
        <p className="text-gray-600 text-center">
          {email}로 로그인 링크를 보냈어요.<br />
          메일함을 확인해 주세요.
        </p>
      </main>
    )
  }

  return (
    <main className="min-h-screen flex flex-col items-center justify-center p-6">
      <h1 className="text-2xl font-bold mb-2">깨시뭐해</h1>
      <p className="text-gray-500 mb-8 text-sm">아기의 깨어있는 시간, 뭐하면 좋을까?</p>
      <form onSubmit={handleLogin} className="w-full max-w-sm flex flex-col gap-4">
        <input
          type="email"
          value={email}
          onChange={e => setEmail(e.target.value)}
          placeholder="이메일 주소 입력"
          required
          className="border border-gray-300 rounded-xl px-4 py-3 text-base w-full"
        />
        <button
          type="submit"
          className="bg-amber-400 text-white rounded-xl px-4 py-3 text-base font-semibold"
        >
          로그인 링크 받기
        </button>
      </form>
    </main>
  )
}
```

- [ ] **Step 2: Auth 콜백 라우트 작성**

```typescript
// src/app/auth/callback/route.ts
import { NextRequest, NextResponse } from 'next/server'
import { createClient } from '@/lib/supabase/server'

export async function GET(request: NextRequest) {
  const { searchParams } = new URL(request.url)
  const code = searchParams.get('code')
  const next = searchParams.get('next') ?? '/'

  if (code) {
    const supabase = await createClient()
    await supabase.auth.exchangeCodeForSession(code)
  }

  return NextResponse.redirect(new URL(next, request.url))
}
```

- [ ] **Step 3: Root layout에 인증 가드 추가**

```typescript
// src/app/layout.tsx
import type { Metadata } from 'next'
import { Inter } from 'next/font/google'
import './globals.css'

const inter = Inter({ subsets: ['latin'] })

export const metadata: Metadata = {
  title: '깨시뭐해',
  description: '아기의 깨어있는 시간, 뭐하면 좋을까?',
}

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="ko">
      <body className={`${inter.className} bg-amber-50 max-w-md mx-auto`}>
        {children}
      </body>
    </html>
  )
}
```

- [ ] **Step 4: 로그인 화면 브라우저 확인**

```bash
npm run dev
# http://localhost:3000/login 접속 → 이메일 입력폼 확인
```

- [ ] **Step 5: 커밋**

```bash
git add src/app/login/ src/app/auth/ src/app/layout.tsx
git commit -m "feat: Supabase magic link 인증"
```

---

## Task 5: 온보딩 — 프로필 + 깨시 설정

**Files:**
- Create: `src/app/onboarding/page.tsx`
- Create: `src/components/settings/ProfileForm.tsx`
- Create: `src/components/settings/WakeWindowSettings.tsx`

- [ ] **Step 1: WakeWindowSettings 컴포넌트 작성**

```typescript
// src/components/settings/WakeWindowSettings.tsx
'use client'
import { useState } from 'react'
import { WakeWindow } from '@/lib/supabase/types'
import { formatDuration } from '@/lib/utils/time'

interface WakeWindowDraft {
  duration_minutes: number
  start_time: string   // "" = 미입력
}

interface Props {
  value: WakeWindowDraft[]
  onChange: (windows: WakeWindowDraft[]) => void
}

export function WakeWindowSettings({ value, onChange }: Props) {
  function addWindow() {
    onChange([...value, { duration_minutes: 60, start_time: '' }])
  }

  function removeWindow() {
    if (value.length <= 1) return
    onChange(value.slice(0, -1))
  }

  function updateDuration(index: number, minutes: number) {
    const next = value.map((w, i) =>
      i === index ? { ...w, duration_minutes: minutes } : w
    )
    onChange(next)
  }

  function updateStartTime(index: number, time: string) {
    const next = value.map((w, i) =>
      i === index ? { ...w, start_time: time } : w
    )
    onChange(next)
  }

  return (
    <div className="flex flex-col gap-4">
      <div className="flex items-center gap-4">
        <span className="font-semibold">깨시 횟수</span>
        <button
          type="button"
          onClick={removeWindow}
          className="w-8 h-8 rounded-full bg-gray-200 text-lg font-bold"
        >
          −
        </button>
        <span className="text-lg font-bold">{value.length}회</span>
        <button
          type="button"
          onClick={addWindow}
          className="w-8 h-8 rounded-full bg-amber-400 text-white text-lg font-bold"
        >
          +
        </button>
      </div>

      {value.map((window, index) => (
        <div key={index} className="bg-white rounded-xl p-4 flex flex-col gap-3">
          <span className="font-semibold text-amber-600">깨시{index + 1}</span>

          <div>
            <label className="text-sm text-gray-500 mb-1 block">깨어있는 시간</label>
            <select
              value={window.duration_minutes}
              onChange={e => updateDuration(index, Number(e.target.value))}
              className="border border-gray-300 rounded-lg px-3 py-2 w-full"
            >
              {[15, 30, 45, 60, 75, 90, 120, 150, 180, 210, 240].map(m => (
                <option key={m} value={m}>{formatDuration(m)}</option>
              ))}
            </select>
          </div>

          <div>
            <label className="text-sm text-gray-500 mb-1 block">
              대략적인 시작 시간 <span className="text-gray-400">(선택)</span>
            </label>
            <input
              type="time"
              value={window.start_time}
              onChange={e => updateStartTime(index, e.target.value)}
              className="border border-gray-300 rounded-lg px-3 py-2 w-full"
            />
          </div>
        </div>
      ))}
    </div>
  )
}
```

- [ ] **Step 2: 온보딩 페이지 작성**

```typescript
// src/app/onboarding/page.tsx
'use client'
import { useState } from 'react'
import { useRouter } from 'next/navigation'
import { createClient } from '@/lib/supabase/client'
import { WakeWindowSettings } from '@/components/settings/WakeWindowSettings'

interface WakeWindowDraft {
  duration_minutes: number
  start_time: string
}

export default function OnboardingPage() {
  const router = useRouter()
  const [babyName, setBabyName] = useState('')
  const [birthDate, setBirthDate] = useState('')
  const [windows, setWindows] = useState<WakeWindowDraft[]>([
    { duration_minutes: 30, start_time: '' },
    { duration_minutes: 90, start_time: '' },
    { duration_minutes: 180, start_time: '' },
  ])
  const [saving, setSaving] = useState(false)

  async function handleSubmit(e: React.FormEvent) {
    e.preventDefault()
    setSaving(true)
    const supabase = createClient()
    const { data: { user } } = await supabase.auth.getUser()
    if (!user) return

    const { data: profile } = await supabase
      .from('profiles')
      .insert({ owner_user_id: user.id, baby_name: babyName, birth_date: birthDate })
      .select()
      .single()

    if (!profile) { setSaving(false); return }

    await supabase.from('wake_windows').insert(
      windows.map((w, i) => ({
        profile_id: profile.id,
        window_index: i,
        duration_minutes: w.duration_minutes,
        start_time: w.start_time || null,
      }))
    )

    router.push('/')
  }

  return (
    <main className="min-h-screen p-6">
      <h1 className="text-2xl font-bold mb-1">깨시뭐해</h1>
      <p className="text-gray-500 text-sm mb-8">아기 정보를 입력해 주세요</p>

      <form onSubmit={handleSubmit} className="flex flex-col gap-6">
        <div>
          <label className="text-sm text-gray-500 mb-1 block">아기 이름</label>
          <input
            value={babyName}
            onChange={e => setBabyName(e.target.value)}
            required
            className="border border-gray-300 rounded-xl px-4 py-3 w-full"
            placeholder="아기 이름"
          />
        </div>

        <div>
          <label className="text-sm text-gray-500 mb-1 block">생년월일</label>
          <input
            type="date"
            value={birthDate}
            onChange={e => setBirthDate(e.target.value)}
            required
            className="border border-gray-300 rounded-xl px-4 py-3 w-full"
          />
        </div>

        <WakeWindowSettings value={windows} onChange={setWindows} />

        <button
          type="submit"
          disabled={saving}
          className="bg-amber-400 text-white rounded-xl py-3 font-semibold mt-4"
        >
          {saving ? '저장 중...' : '시작하기'}
        </button>
      </form>
    </main>
  )
}
```

- [ ] **Step 3: 브라우저에서 /onboarding 확인**

```bash
# http://localhost:3000/onboarding
# 이름, 생년월일, 깨시 설정 후 제출
# Supabase profiles + wake_windows 테이블에 데이터 생성 확인
```

- [ ] **Step 4: 커밋**

```bash
git add src/app/onboarding/ src/components/settings/WakeWindowSettings.tsx
git commit -m "feat: 온보딩 프로필 + 깨시 설정"
```

---

## Task 6: Claude API — 활동 추천

**Files:**
- Create: `src/lib/claude/activities.ts`
- Create: `src/app/api/activities/route.ts`

- [ ] **Step 1: activities.ts 작성**

```typescript
// src/lib/claude/activities.ts
import Anthropic from '@anthropic-ai/sdk'
import { Activity } from '@/lib/supabase/types'

const client = new Anthropic()

interface ActivityRequest {
  ageMonths: number
  windowIndex: number      // 0-based
  durationMinutes: number
  date: string             // "YYYY-MM-DD", 매일 다른 추천을 위해
}

export async function generateActivities(req: ActivityRequest): Promise<Activity[]> {
  const { ageMonths, windowIndex, durationMinutes, date } = req

  const message = await client.messages.create({
    model: 'claude-sonnet-4-6',
    max_tokens: 500,
    system: `당신은 0~12개월 영아 발달 전문가입니다.
부모가 아기와 무엇을 하면 좋을지 실용적인 활동을 추천해 주세요.
항상 아래 JSON 배열 형식으로만 응답하세요. 다른 텍스트는 절대 포함하지 마세요.
[{"name":"활동명","duration":"XX분","effect":"발달 효과 한 줄"}]`,
    messages: [
      {
        role: 'user',
        content: `아기 나이: ${ageMonths}개월
깨시 번호: ${windowIndex + 1}번째 깨시 (하루 중 순서)
깨어있는 시간: ${durationMinutes}분
날짜 시드: ${date}

이 깨시에 맞는 활동 3가지를 추천해 주세요.`,
      },
    ],
  })

  const text = message.content[0].type === 'text' ? message.content[0].text : '[]'
  return JSON.parse(text) as Activity[]
}
```

- [ ] **Step 2: API Route 작성**

```typescript
// src/app/api/activities/route.ts
import { NextRequest, NextResponse } from 'next/server'
import { createClient } from '@/lib/supabase/server'
import { generateActivities } from '@/lib/claude/activities'

export async function POST(req: NextRequest) {
  const { profileId, windowIndex, durationMinutes, ageMonths, date } = await req.json()

  const supabase = await createClient()

  // 캐시 확인
  const { data: cached } = await supabase
    .from('activity_cache')
    .select('activities')
    .eq('profile_id', profileId)
    .eq('cache_date', date)
    .eq('window_index', windowIndex)
    .single()

  if (cached) {
    return NextResponse.json({ activities: cached.activities })
  }

  // Claude API 호출
  const activities = await generateActivities({ ageMonths, windowIndex, durationMinutes, date })

  // 캐시 저장
  await supabase.from('activity_cache').upsert({
    profile_id: profileId,
    cache_date: date,
    window_index: windowIndex,
    activities,
  })

  return NextResponse.json({ activities })
}
```

- [ ] **Step 3: API 동작 확인 (curl)**

```bash
curl -X POST http://localhost:3000/api/activities \
  -H "Content-Type: application/json" \
  -d '{
    "profileId": "<실제-profile-id>",
    "windowIndex": 0,
    "durationMinutes": 30,
    "ageMonths": 4,
    "date": "2026-04-18"
  }'
# 응답: {"activities": [{"name":"...","duration":"...","effect":"..."},...]}
```

- [ ] **Step 4: 커밋**

```bash
git add src/lib/claude/activities.ts src/app/api/activities/
git commit -m "feat: Claude API 활동 추천 (캐싱 포함)"
```

---

## Task 7: 깨시 카드 컴포넌트

**Files:**
- Create: `src/components/wake-window-card/ActivityList.tsx`
- Create: `src/components/wake-window-card/WakeWindowCard.tsx`
- Create: `__tests__/components/ActivityList.test.tsx`

- [ ] **Step 1: ActivityList 테스트 작성**

```typescript
// __tests__/components/ActivityList.test.tsx
import { render, screen } from '@testing-library/react'
import { ActivityList } from '@/components/wake-window-card/ActivityList'
import { Activity } from '@/lib/supabase/types'

const activities: Activity[] = [
  { name: '터미타임', duration: '5분', effect: '목 가누기 연습' },
  { name: '흑백 카드', duration: '5분', effect: '시각 자극' },
]

describe('ActivityList', () => {
  it('활동 이름을 렌더링한다', () => {
    render(<ActivityList activities={activities} loading={false} />)
    expect(screen.getByText('터미타임')).toBeInTheDocument()
    expect(screen.getByText('흑백 카드')).toBeInTheDocument()
  })

  it('로딩 중에 스켈레톤을 표시한다', () => {
    render(<ActivityList activities={[]} loading={true} />)
    expect(screen.getByTestId('activity-skeleton')).toBeInTheDocument()
  })

  it('소요 시간과 효과를 표시한다', () => {
    render(<ActivityList activities={activities} loading={false} />)
    expect(screen.getByText('5분')).toBeInTheDocument()
    expect(screen.getByText('목 가누기 연습')).toBeInTheDocument()
  })
})
```

- [ ] **Step 2: 테스트 실행 — 실패 확인**

```bash
npx jest __tests__/components/ActivityList.test.tsx
# Expected: FAIL
```

- [ ] **Step 3: ActivityList 구현**

```typescript
// src/components/wake-window-card/ActivityList.tsx
import { Activity } from '@/lib/supabase/types'

interface Props {
  activities: Activity[]
  loading: boolean
}

export function ActivityList({ activities, loading }: Props) {
  if (loading) {
    return (
      <div data-testid="activity-skeleton" className="flex flex-col gap-3">
        {[1, 2, 3].map(i => (
          <div key={i} className="h-16 bg-amber-100 rounded-lg animate-pulse" />
        ))}
      </div>
    )
  }

  return (
    <ol className="flex flex-col gap-3">
      {activities.map((activity, index) => (
        <li key={index} className="flex gap-3 items-start">
          <span className="text-amber-500 font-bold text-lg w-6 shrink-0">
            {index + 1}
          </span>
          <div>
            <div className="flex items-center gap-2">
              <span className="font-semibold">{activity.name}</span>
              <span className="text-xs text-gray-400 bg-gray-100 px-2 py-0.5 rounded-full">
                {activity.duration}
              </span>
            </div>
            <p className="text-sm text-gray-500 mt-0.5">{activity.effect}</p>
          </div>
        </li>
      ))}
    </ol>
  )
}
```

- [ ] **Step 4: 테스트 통과 확인**

```bash
npx jest __tests__/components/ActivityList.test.tsx
# Expected: PASS (3 tests)
```

- [ ] **Step 5: WakeWindowCard 작성**

```typescript
// src/components/wake-window-card/WakeWindowCard.tsx
'use client'
import { useState, useEffect } from 'react'
import { Activity, WakeWindow } from '@/lib/supabase/types'
import { ActivityList } from './ActivityList'
import { ChatBox } from './ChatBox'
import { formatDuration, formatTimeRange } from '@/lib/utils/time'

interface Props {
  windowIndex: number
  wakeWindow: WakeWindow
  profileId: string
  ageMonths: number
  date: string
}

export function WakeWindowCard({ windowIndex, wakeWindow, profileId, ageMonths, date }: Props) {
  const [activities, setActivities] = useState<Activity[]>([])
  const [loading, setLoading] = useState(true)

  useEffect(() => {
    async function fetchActivities() {
      setLoading(true)
      const res = await fetch('/api/activities', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          profileId,
          windowIndex,
          durationMinutes: wakeWindow.duration_minutes,
          ageMonths,
          date,
        }),
      })
      const data = await res.json()
      setActivities(data.activities)
      setLoading(false)
    }
    fetchActivities()
  }, [profileId, windowIndex, wakeWindow.duration_minutes, ageMonths, date])

  const timeRange = wakeWindow.start_time
    ? formatTimeRange(wakeWindow.start_time, wakeWindow.duration_minutes)
    : null

  return (
    <div className="bg-white rounded-2xl p-5 shadow-sm">
      <div className="flex items-center justify-between mb-4">
        <div>
          <span className="text-amber-500 font-bold text-sm">깨시{windowIndex + 1}</span>
          <span className="ml-2 text-gray-700 font-semibold">
            {formatDuration(wakeWindow.duration_minutes)}
          </span>
        </div>
        {timeRange && (
          <span className="text-xs text-gray-400">{timeRange}</span>
        )}
      </div>

      <p className="text-sm text-gray-500 mb-3">🎯 이렇게 놀아줘요</p>
      <ActivityList activities={activities} loading={loading} />

      <ChatBox
        windowIndex={windowIndex}
        profileId={profileId}
        ageMonths={ageMonths}
        durationMinutes={wakeWindow.duration_minutes}
        currentActivities={activities}
        onActivitiesUpdate={setActivities}
      />
    </div>
  )
}
```

- [ ] **Step 6: 커밋**

```bash
git add src/components/wake-window-card/ __tests__/components/
git commit -m "feat: 깨시 카드 컴포넌트 (TDD)"
```

---

## Task 8: AI 대화 기능 (ChatBox + API)

**Files:**
- Create: `src/lib/claude/chat.ts`
- Create: `src/app/api/chat/route.ts`
- Create: `src/components/wake-window-card/ChatBox.tsx`
- Create: `__tests__/lib/claude-chat.test.ts`

- [ ] **Step 1: chat.ts 테스트 작성 (응답 타입 판별)**

```typescript
// __tests__/lib/claude-chat.test.ts
import { detectResponseType } from '@/lib/claude/chat'

describe('detectResponseType', () => {
  it('활동 배열이 있으면 "update"를 반환한다', () => {
    const response = {
      type: 'update' as const,
      content: '외출 일정에 맞게 바꿨어요',
      activities: [{ name: '카페 관찰하기', duration: '30분', effect: '시각 자극' }],
    }
    expect(detectResponseType(response)).toBe('update')
  })

  it('활동 배열이 없으면 "answer"를 반환한다', () => {
    const response = {
      type: 'answer' as const,
      content: '터미타임 30분은 괜찮아요!',
    }
    expect(detectResponseType(response)).toBe('answer')
  })
})
```

- [ ] **Step 2: 테스트 실행 — 실패 확인**

```bash
npx jest __tests__/lib/claude-chat.test.ts
# Expected: FAIL
```

- [ ] **Step 3: chat.ts 구현**

```typescript
// src/lib/claude/chat.ts
import Anthropic from '@anthropic-ai/sdk'
import { Activity, ChatMessage, ChatResponse } from '@/lib/supabase/types'

const client = new Anthropic()

export function detectResponseType(response: ChatResponse): 'update' | 'answer' {
  return response.type
}

interface ChatRequest {
  ageMonths: number
  windowIndex: number
  durationMinutes: number
  currentActivities: Activity[]
  history: ChatMessage[]
  userMessage: string
}

export async function chat(req: ChatRequest): Promise<ChatResponse> {
  const { ageMonths, windowIndex, durationMinutes, currentActivities, history, userMessage } = req

  const systemPrompt = `당신은 0~12개월 영아 발달 전문가이자 육아 상담사입니다.
현재 아기 정보:
- 나이: ${ageMonths}개월
- 깨시${windowIndex + 1} (${durationMinutes}분)
- 현재 추천 활동: ${currentActivities.map(a => a.name).join(', ')}

사용자 질문/요청에 따라 두 가지 방식으로만 응답하세요:

1. 질문에 답변만 할 경우 (활동 변경 없음):
{"type":"answer","content":"답변 내용"}

2. 활동 추천을 바꿔야 할 경우 (외출, 컨디션 등 조건 변경):
{"type":"update","content":"변경 이유 한 문장","activities":[{"name":"활동명","duration":"XX분","effect":"효과"},...]}

JSON만 출력하세요. 다른 텍스트는 절대 포함하지 마세요.`

  const messages = [
    ...history.map(m => ({ role: m.role as 'user' | 'assistant', content: m.content })),
    { role: 'user' as const, content: userMessage },
  ]

  const response = await client.messages.create({
    model: 'claude-sonnet-4-6',
    max_tokens: 600,
    system: systemPrompt,
    messages,
  })

  const text = response.content[0].type === 'text' ? response.content[0].text : '{}'
  return JSON.parse(text) as ChatResponse
}
```

- [ ] **Step 4: 테스트 통과 확인**

```bash
npx jest __tests__/lib/claude-chat.test.ts
# Expected: PASS (2 tests)
```

- [ ] **Step 5: Chat API Route 작성**

```typescript
// src/app/api/chat/route.ts
import { NextRequest, NextResponse } from 'next/server'
import { chat } from '@/lib/claude/chat'

export async function POST(req: NextRequest) {
  const { ageMonths, windowIndex, durationMinutes, currentActivities, history, userMessage } =
    await req.json()

  const response = await chat({
    ageMonths,
    windowIndex,
    durationMinutes,
    currentActivities,
    history,
    userMessage,
  })

  return NextResponse.json(response)
}
```

- [ ] **Step 6: ChatBox 컴포넌트 작성**

```typescript
// src/components/wake-window-card/ChatBox.tsx
'use client'
import { useState } from 'react'
import { Activity, ChatMessage } from '@/lib/supabase/types'

interface Props {
  windowIndex: number
  profileId: string
  ageMonths: number
  durationMinutes: number
  currentActivities: Activity[]
  onActivitiesUpdate: (activities: Activity[]) => void
}

export function ChatBox({
  windowIndex, profileId, ageMonths, durationMinutes, currentActivities, onActivitiesUpdate,
}: Props) {
  const [input, setInput] = useState('')
  const [history, setHistory] = useState<ChatMessage[]>([])
  const [loading, setLoading] = useState(false)

  async function handleSend() {
    if (!input.trim() || loading) return

    const userMessage = input.trim()
    setInput('')
    setLoading(true)

    const newHistory: ChatMessage[] = [...history, { role: 'user', content: userMessage }]
    setHistory(newHistory)

    const res = await fetch('/api/chat', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        ageMonths,
        windowIndex,
        durationMinutes,
        currentActivities,
        history,
        userMessage,
      }),
    })

    const data = await res.json()

    setHistory([...newHistory, { role: 'assistant', content: data.content }])

    if (data.type === 'update' && data.activities) {
      onActivitiesUpdate(data.activities)
    }

    setLoading(false)
  }

  return (
    <div className="mt-5 border-t border-gray-100 pt-4">
      {history.length > 0 && (
        <div className="flex flex-col gap-2 mb-3 max-h-48 overflow-y-auto">
          {history.map((msg, i) => (
            <div
              key={i}
              className={`text-sm px-3 py-2 rounded-xl max-w-[85%] ${
                msg.role === 'user'
                  ? 'bg-amber-100 self-end'
                  : 'bg-gray-100 self-start'
              }`}
            >
              {msg.content}
            </div>
          ))}
          {loading && (
            <div className="bg-gray-100 text-sm px-3 py-2 rounded-xl self-start animate-pulse">
              생각 중...
            </div>
          )}
        </div>
      )}

      <div className="flex gap-2">
        <input
          value={input}
          onChange={e => setInput(e.target.value)}
          onKeyDown={e => e.key === 'Enter' && handleSend()}
          placeholder="궁금한 거 물어봐요"
          className="flex-1 border border-gray-200 rounded-xl px-3 py-2 text-sm"
        />
        <button
          onClick={handleSend}
          disabled={loading || !input.trim()}
          className="bg-amber-400 text-white rounded-xl px-4 py-2 text-sm font-semibold disabled:opacity-50"
        >
          전송
        </button>
      </div>
    </div>
  )
}
```

- [ ] **Step 7: 커밋**

```bash
git add src/lib/claude/chat.ts src/app/api/chat/ src/components/wake-window-card/ChatBox.tsx __tests__/lib/claude-chat.test.ts
git commit -m "feat: AI 대화 기능 (질문/조건변경 판별 + 활동 재추천)"
```

---

## Task 9: 오늘 화면 (메인)

**Files:**
- Create: `src/hooks/useProfile.ts`
- Create: `src/hooks/useWakeWindows.ts`
- Modify: `src/app/page.tsx`

- [ ] **Step 1: useProfile 훅 작성**

```typescript
// src/hooks/useProfile.ts
'use client'
import { useEffect, useState } from 'react'
import { createClient } from '@/lib/supabase/client'
import { Profile } from '@/lib/supabase/types'

export function useProfile() {
  const [profile, setProfile] = useState<Profile | null>(null)
  const [loading, setLoading] = useState(true)

  useEffect(() => {
    const supabase = createClient()
    supabase
      .from('profiles')
      .select('*')
      .limit(1)
      .single()
      .then(({ data }) => {
        setProfile(data)
        setLoading(false)
      })
  }, [])

  return { profile, loading }
}
```

- [ ] **Step 2: useWakeWindows 훅 작성**

```typescript
// src/hooks/useWakeWindows.ts
'use client'
import { useEffect, useState } from 'react'
import { createClient } from '@/lib/supabase/client'
import { WakeWindow } from '@/lib/supabase/types'

export function useWakeWindows(profileId: string | undefined) {
  const [wakeWindows, setWakeWindows] = useState<WakeWindow[]>([])
  const [loading, setLoading] = useState(true)

  useEffect(() => {
    if (!profileId) return
    const supabase = createClient()
    supabase
      .from('wake_windows')
      .select('*')
      .eq('profile_id', profileId)
      .order('window_index')
      .then(({ data }) => {
        setWakeWindows(data ?? [])
        setLoading(false)
      })
  }, [profileId])

  return { wakeWindows, loading }
}
```

- [ ] **Step 3: 오늘 화면 작성**

```typescript
// src/app/page.tsx
'use client'
import { useEffect } from 'react'
import { useRouter } from 'next/navigation'
import { createClient } from '@/lib/supabase/client'
import { useProfile } from '@/hooks/useProfile'
import { useWakeWindows } from '@/hooks/useWakeWindows'
import { WakeWindowCard } from '@/components/wake-window-card/WakeWindowCard'
import { getAgeInMonths } from '@/lib/utils/age'

export default function TodayPage() {
  const router = useRouter()
  const { profile, loading: profileLoading } = useProfile()
  const { wakeWindows, loading: windowsLoading } = useWakeWindows(profile?.id)

  useEffect(() => {
    const supabase = createClient()
    supabase.auth.getUser().then(({ data: { user } }) => {
      if (!user) router.push('/login')
    })
  }, [router])

  useEffect(() => {
    if (!profileLoading && !profile) {
      router.push('/onboarding')
    }
  }, [profile, profileLoading, router])

  if (profileLoading || windowsLoading) {
    return (
      <main className="min-h-screen p-6">
        <div className="h-8 bg-amber-200 rounded animate-pulse mb-8 w-32" />
        <div className="flex flex-col gap-4">
          {[1, 2, 3].map(i => (
            <div key={i} className="h-48 bg-white rounded-2xl animate-pulse" />
          ))}
        </div>
      </main>
    )
  }

  if (!profile) return null

  const today = new Date().toISOString().split('T')[0]
  const ageMonths = getAgeInMonths(new Date(profile.birth_date))

  return (
    <main className="min-h-screen p-6">
      <div className="flex items-center justify-between mb-6">
        <div>
          <h1 className="text-xl font-bold">깨시뭐해</h1>
          <p className="text-sm text-gray-500">{profile.baby_name} · {ageMonths}개월</p>
        </div>
        <button
          onClick={() => router.push('/settings')}
          className="text-gray-400 text-sm"
        >
          설정
        </button>
      </div>

      <div className="flex flex-col gap-4">
        {wakeWindows.map((ww, index) => (
          <WakeWindowCard
            key={ww.id}
            windowIndex={index}
            wakeWindow={ww}
            profileId={profile.id}
            ageMonths={ageMonths}
            date={today}
          />
        ))}
      </div>
    </main>
  )
}
```

- [ ] **Step 4: 전체 플로우 브라우저 확인**

```bash
# http://localhost:3000
# 1. /login → 이메일 입력 → 메일 확인 → 로그인
# 2. /onboarding → 프로필 + 깨시 설정
# 3. / → 깨시 카드 목록 + 활동 추천 로드 확인
# 4. ChatBox에서 질문 입력 → 응답 확인
# 5. "외출할 건데 바꿔줘" → 활동 카드 업데이트 확인
```

- [ ] **Step 5: 커밋**

```bash
git add src/app/page.tsx src/hooks/
git commit -m "feat: 오늘 화면 메인 (깨시 카드 + 인증 가드)"
```

---

## Task 10: 주간 뷰

**Files:**
- Create: `src/components/week/WeekTabs.tsx`
- Create: `src/app/week/page.tsx`

- [ ] **Step 1: WeekTabs 컴포넌트 작성**

```typescript
// src/components/week/WeekTabs.tsx
'use client'

interface Props {
  selectedDate: string   // "YYYY-MM-DD"
  onSelect: (date: string) => void
}

function getDates(): { date: string; label: string }[] {
  const dates = []
  for (let i = 1; i <= 6; i++) {
    const d = new Date()
    d.setDate(d.getDate() + i)
    const dateStr = d.toISOString().split('T')[0]
    const label = ['일', '월', '화', '수', '목', '금', '토'][d.getDay()]
    dates.push({ date: dateStr, label: `${d.getMonth() + 1}/${d.getDate()} (${label})` })
  }
  return dates
}

export function WeekTabs({ selectedDate, onSelect }: Props) {
  const dates = getDates()

  return (
    <div className="flex gap-2 overflow-x-auto pb-2">
      {dates.map(({ date, label }) => (
        <button
          key={date}
          onClick={() => onSelect(date)}
          className={`shrink-0 px-3 py-2 rounded-xl text-sm font-medium ${
            selectedDate === date
              ? 'bg-amber-400 text-white'
              : 'bg-white text-gray-600'
          }`}
        >
          {label}
        </button>
      ))}
    </div>
  )
}
```

- [ ] **Step 2: 주간 뷰 페이지 작성**

```typescript
// src/app/week/page.tsx
'use client'
import { useState } from 'react'
import { useRouter } from 'next/navigation'
import { useProfile } from '@/hooks/useProfile'
import { useWakeWindows } from '@/hooks/useWakeWindows'
import { WakeWindowCard } from '@/components/wake-window-card/WakeWindowCard'
import { WeekTabs } from '@/components/week/WeekTabs'
import { getAgeInMonths } from '@/lib/utils/age'

function getDefaultDate(): string {
  const d = new Date()
  d.setDate(d.getDate() + 1)
  return d.toISOString().split('T')[0]
}

export default function WeekPage() {
  const router = useRouter()
  const [selectedDate, setSelectedDate] = useState(getDefaultDate())
  const { profile, loading: profileLoading } = useProfile()
  const { wakeWindows, loading: windowsLoading } = useWakeWindows(profile?.id)

  if (profileLoading || windowsLoading) {
    return <main className="min-h-screen p-6"><p className="text-gray-400">불러오는 중...</p></main>
  }

  if (!profile) return null

  const ageMonths = getAgeInMonths(new Date(profile.birth_date))

  return (
    <main className="min-h-screen p-6">
      <div className="flex items-center justify-between mb-4">
        <h1 className="text-xl font-bold">이번 주 깨시</h1>
        <button onClick={() => router.push('/')} className="text-gray-400 text-sm">
          오늘로
        </button>
      </div>

      <WeekTabs selectedDate={selectedDate} onSelect={setSelectedDate} />

      <div className="flex flex-col gap-4 mt-4">
        {wakeWindows.map((ww, index) => (
          <WakeWindowCard
            key={`${selectedDate}-${index}`}
            windowIndex={index}
            wakeWindow={ww}
            profileId={profile.id}
            ageMonths={ageMonths}
            date={selectedDate}
          />
        ))}
      </div>
    </main>
  )
}
```

- [ ] **Step 3: 주간 뷰 브라우저 확인**

```bash
# http://localhost:3000/week
# 내일~6일 후 탭 전환 확인
# 각 날짜마다 다른 활동 추천 생성 확인
```

- [ ] **Step 4: 커밋**

```bash
git add src/app/week/ src/components/week/
git commit -m "feat: 주간 뷰 (6일 날짜 탭 + 깨시 카드)"
```

---

## Task 11: 설정 화면 + 배우자 공유

**Files:**
- Create: `src/app/settings/page.tsx`
- Create: `src/app/api/invite/route.ts`

- [ ] **Step 1: 초대 링크 API 작성**

```typescript
// src/app/api/invite/route.ts
import { NextRequest, NextResponse } from 'next/server'
import { createClient } from '@/lib/supabase/server'
import { randomUUID } from 'crypto'

export async function POST(req: NextRequest) {
  const { profileId } = await req.json()
  const supabase = await createClient()
  const token = randomUUID()

  await supabase.from('invitations').insert({ profile_id: profileId, token })

  const inviteUrl = `${req.nextUrl.origin}/join?token=${token}`
  return NextResponse.json({ inviteUrl })
}
```

- [ ] **Step 2: 초대 수락 페이지 작성**

```typescript
// src/app/join/page.tsx
'use client'
import { useEffect, useState } from 'react'
import { useSearchParams, useRouter } from 'next/navigation'
import { createClient } from '@/lib/supabase/client'

export default function JoinPage() {
  const params = useSearchParams()
  const router = useRouter()
  const token = params.get('token')
  const [status, setStatus] = useState<'loading' | 'success' | 'error'>('loading')

  useEffect(() => {
    if (!token) { setStatus('error'); return }
    const supabase = createClient()

    async function acceptInvite() {
      const { data: { user } } = await supabase.auth.getUser()
      if (!user) { router.push(`/login?next=/join?token=${token}`); return }

      const { data: invite } = await supabase
        .from('invitations')
        .select('profile_id, accepted_at')
        .eq('token', token)
        .single()

      if (!invite || invite.accepted_at) { setStatus('error'); return }

      await supabase.from('profile_members').upsert({
        profile_id: invite.profile_id,
        user_id: user.id,
      })

      await supabase.from('invitations').update({ accepted_at: new Date().toISOString() }).eq('token', token)

      setStatus('success')
      setTimeout(() => router.push('/'), 1500)
    }

    acceptInvite()
  }, [token, router])

  if (status === 'loading') return <main className="min-h-screen flex items-center justify-center"><p>초대 수락 중...</p></main>
  if (status === 'success') return <main className="min-h-screen flex items-center justify-center"><p>✅ 완료! 홈으로 이동 중...</p></main>
  return <main className="min-h-screen flex items-center justify-center"><p>❌ 유효하지 않은 초대 링크입니다.</p></main>
}
```

- [ ] **Step 3: 설정 화면 작성**

```typescript
// src/app/settings/page.tsx
'use client'
import { useState } from 'react'
import { useRouter } from 'next/navigation'
import { createClient } from '@/lib/supabase/client'
import { useProfile } from '@/hooks/useProfile'
import { useWakeWindows } from '@/hooks/useWakeWindows'
import { WakeWindowSettings } from '@/components/settings/WakeWindowSettings'
import { formatDuration } from '@/lib/utils/time'

export default function SettingsPage() {
  const router = useRouter()
  const { profile } = useProfile()
  const { wakeWindows } = useWakeWindows(profile?.id)
  const [inviteUrl, setInviteUrl] = useState<string | null>(null)
  const [saving, setSaving] = useState(false)

  const [windows, setWindows] = useState(() =>
    wakeWindows.map(w => ({
      duration_minutes: w.duration_minutes,
      start_time: w.start_time ?? '',
    }))
  )

  async function handleSaveWindows() {
    if (!profile) return
    setSaving(true)
    const supabase = createClient()

    await supabase.from('wake_windows').delete().eq('profile_id', profile.id)
    await supabase.from('wake_windows').insert(
      windows.map((w, i) => ({
        profile_id: profile.id,
        window_index: i,
        duration_minutes: w.duration_minutes,
        start_time: w.start_time || null,
      }))
    )
    setSaving(false)
    router.push('/')
  }

  async function handleCreateInvite() {
    if (!profile) return
    const res = await fetch('/api/invite', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ profileId: profile.id }),
    })
    const data = await res.json()
    setInviteUrl(data.inviteUrl)
    navigator.clipboard.writeText(data.inviteUrl)
  }

  async function handleLogout() {
    const supabase = createClient()
    await supabase.auth.signOut()
    router.push('/login')
  }

  return (
    <main className="min-h-screen p-6">
      <div className="flex items-center justify-between mb-6">
        <h1 className="text-xl font-bold">설정</h1>
        <button onClick={() => router.push('/')} className="text-gray-400 text-sm">닫기</button>
      </div>

      <section className="mb-8">
        <h2 className="font-semibold mb-3">깨시 설정</h2>
        <WakeWindowSettings value={windows} onChange={setWindows} />
        <button
          onClick={handleSaveWindows}
          disabled={saving}
          className="mt-4 w-full bg-amber-400 text-white rounded-xl py-3 font-semibold"
        >
          {saving ? '저장 중...' : '저장'}
        </button>
      </section>

      <section className="mb-8">
        <h2 className="font-semibold mb-3">배우자 공유</h2>
        <button
          onClick={handleCreateInvite}
          className="w-full border border-amber-400 text-amber-500 rounded-xl py-3 font-semibold"
        >
          초대 링크 생성 + 복사
        </button>
        {inviteUrl && (
          <p className="text-xs text-gray-400 mt-2 break-all">링크가 클립보드에 복사되었어요!</p>
        )}
      </section>

      <button onClick={handleLogout} className="text-gray-400 text-sm">로그아웃</button>
    </main>
  )
}
```

- [ ] **Step 4: 설정 + 공유 브라우저 확인**

```bash
# http://localhost:3000/settings
# 깨시 설정 변경 → 저장 → 메인 화면에서 반영 확인
# 초대 링크 생성 → 링크 복사 확인
# 다른 브라우저에서 초대 링크 접속 → 로그인 후 수락 → 같은 프로필 접근 확인
```

- [ ] **Step 5: 커밋**

```bash
git add src/app/settings/ src/app/join/ src/app/api/invite/
git commit -m "feat: 설정 화면 + 배우자 초대 링크"
```

---

## Task 12: BabyTime 파일 가져오기 (선택)

**Files:**
- Create: `src/lib/babytime/parser.ts`
- Create: `src/app/api/import/route.ts`
- Create: `src/components/settings/BabyTimeImport.tsx`
- Create: `__tests__/lib/babytime-parser.test.ts`

- [ ] **Step 1: 파서 테스트 작성**

```typescript
// __tests__/lib/babytime-parser.test.ts
import { parseBabyTimeCsv } from '@/lib/babytime/parser'

const csvSample = `날짜,수면 시작,수면 종료,수유 시작,수유 종료
2026-04-10,09:00,09:45,10:00,10:15
2026-04-10,11:30,13:00,13:15,13:30
2026-04-10,15:00,16:30,16:45,17:00`

describe('parseBabyTimeCsv', () => {
  it('수면 기록을 파싱한다', () => {
    const result = parseBabyTimeCsv(csvSample)
    expect(result.sleepRecords).toHaveLength(3)
    expect(result.sleepRecords[0]).toEqual({
      date: '2026-04-10',
      startTime: '09:00',
      endTime: '09:45',
      durationMinutes: 45,
    })
  })

  it('평균 깨시 횟수를 계산한다', () => {
    const result = parseBabyTimeCsv(csvSample)
    expect(result.avgWakeWindowCount).toBe(3)
  })
})
```

- [ ] **Step 2: 테스트 실행 — 실패 확인**

```bash
npx jest __tests__/lib/babytime-parser.test.ts
# Expected: FAIL
```

- [ ] **Step 3: parser.ts 구현**

```typescript
// src/lib/babytime/parser.ts
interface SleepRecord {
  date: string
  startTime: string
  endTime: string
  durationMinutes: number
}

interface ParseResult {
  sleepRecords: SleepRecord[]
  avgWakeWindowCount: number
  avgWakeWindowDurations: number[]  // 각 깨시 평균 시간 (분)
}

function timeToMinutes(time: string): number {
  const [h, m] = time.split(':').map(Number)
  return h * 60 + m
}

export function parseBabyTimeCsv(csvContent: string): ParseResult {
  const lines = csvContent.trim().split('\n')
  const dataLines = lines.slice(1).filter(l => l.trim())

  const sleepRecords: SleepRecord[] = dataLines
    .map(line => {
      const cols = line.split(',')
      if (!cols[1] || !cols[2]) return null
      const startTime = cols[1].trim()
      const endTime = cols[2].trim()
      return {
        date: cols[0].trim(),
        startTime,
        endTime,
        durationMinutes: timeToMinutes(endTime) - timeToMinutes(startTime),
      }
    })
    .filter((r): r is SleepRecord => r !== null && r.durationMinutes > 0)

  // 날짜별 깨시 횟수 계산 (수면 횟수 = 깨시 횟수로 근사)
  const byDate = sleepRecords.reduce((acc, r) => {
    acc[r.date] = (acc[r.date] ?? 0) + 1
    return acc
  }, {} as Record<string, number>)

  const counts = Object.values(byDate)
  const avgWakeWindowCount = Math.round(counts.reduce((a, b) => a + b, 0) / counts.length)

  return {
    sleepRecords,
    avgWakeWindowCount,
    avgWakeWindowDurations: [],   // 단순화: 고르게 분배
  }
}
```

- [ ] **Step 4: 테스트 통과 확인**

```bash
npx jest __tests__/lib/babytime-parser.test.ts
# Expected: PASS
```

- [ ] **Step 5: Import API Route 작성**

```typescript
// src/app/api/import/route.ts
import { NextRequest, NextResponse } from 'next/server'
import { parseBabyTimeCsv } from '@/lib/babytime/parser'

export async function POST(req: NextRequest) {
  const formData = await req.formData()
  const file = formData.get('file') as File | null
  if (!file) return NextResponse.json({ error: 'no file' }, { status: 400 })

  const text = await file.text()
  const result = parseBabyTimeCsv(text)

  return NextResponse.json({
    avgWakeWindowCount: result.avgWakeWindowCount,
    suggestion: `BabyTime 기록을 분석했어요. 하루 평균 ${result.avgWakeWindowCount}번의 깨시가 있어요.`,
  })
}
```

- [ ] **Step 6: BabyTimeImport 컴포넌트 작성**

```typescript
// src/components/settings/BabyTimeImport.tsx
'use client'
import { useState, useRef } from 'react'

interface Props {
  onSuggestion: (count: number) => void
}

export function BabyTimeImport({ onSuggestion }: Props) {
  const [result, setResult] = useState<string | null>(null)
  const inputRef = useRef<HTMLInputElement>(null)

  async function handleFile(e: React.ChangeEvent<HTMLInputElement>) {
    const file = e.target.files?.[0]
    if (!file) return

    const formData = new FormData()
    formData.append('file', file)

    const res = await fetch('/api/import', { method: 'POST', body: formData })
    const data = await res.json()
    setResult(data.suggestion)
    onSuggestion(data.avgWakeWindowCount)
  }

  return (
    <div className="bg-white rounded-xl p-4">
      <p className="text-sm text-gray-600 mb-3">
        BabyTime CSV 파일을 가져오면 깨시 설정을 자동으로 제안해 드려요.
      </p>
      <input
        ref={inputRef}
        type="file"
        accept=".csv,.txt"
        onChange={handleFile}
        className="hidden"
      />
      <button
        onClick={() => inputRef.current?.click()}
        className="border border-gray-300 rounded-xl px-4 py-2 text-sm w-full"
      >
        파일 선택 (CSV / TXT)
      </button>
      {result && (
        <p className="text-sm text-amber-600 mt-2">{result}</p>
      )}
    </div>
  )
}
```

- [ ] **Step 7: 커밋**

```bash
git add src/lib/babytime/ src/app/api/import/ src/components/settings/BabyTimeImport.tsx __tests__/lib/babytime-parser.test.ts
git commit -m "feat: BabyTime 파일 가져오기 + 깨시 설정 제안 (TDD)"
```

---

## Task 13: 하단 네비게이션 + 최종 통합

**Files:**
- Create: `src/components/ui/BottomNav.tsx`
- Modify: `src/app/layout.tsx`

- [ ] **Step 1: BottomNav 작성**

```typescript
// src/components/ui/BottomNav.tsx
'use client'
import Link from 'next/link'
import { usePathname } from 'next/navigation'

export function BottomNav() {
  const path = usePathname()
  const isHidden = ['/login', '/onboarding', '/join'].some(p => path.startsWith(p))
  if (isHidden) return null

  return (
    <nav className="fixed bottom-0 left-0 right-0 max-w-md mx-auto bg-white border-t border-gray-100 flex">
      <Link href="/" className={`flex-1 py-4 text-center text-sm ${path === '/' ? 'text-amber-500 font-semibold' : 'text-gray-400'}`}>
        오늘
      </Link>
      <Link href="/week" className={`flex-1 py-4 text-center text-sm ${path === '/week' ? 'text-amber-500 font-semibold' : 'text-gray-400'}`}>
        이번 주
      </Link>
      <Link href="/settings" className={`flex-1 py-4 text-center text-sm ${path === '/settings' ? 'text-amber-500 font-semibold' : 'text-gray-400'}`}>
        설정
      </Link>
    </nav>
  )
}
```

- [ ] **Step 2: layout.tsx에 BottomNav 추가**

```typescript
// src/app/layout.tsx
import type { Metadata } from 'next'
import { Inter } from 'next/font/google'
import { BottomNav } from '@/components/ui/BottomNav'
import './globals.css'

const inter = Inter({ subsets: ['latin'] })

export const metadata: Metadata = {
  title: '깨시뭐해',
  description: '아기의 깨어있는 시간, 뭐하면 좋을까?',
}

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="ko">
      <body className={`${inter.className} bg-amber-50 max-w-md mx-auto pb-16`}>
        {children}
        <BottomNav />
      </body>
    </html>
  )
}
```

- [ ] **Step 3: 전체 플로우 최종 확인**

```bash
# 1. /login → 이메일 로그인
# 2. /onboarding → 아기 정보 + 깨시 3개 설정
# 3. / → 깨시 카드 3개, 각 활동 3가지 로드
# 4. ChatBox에 "오늘 외출해" 입력 → 카드 활동 업데이트 확인
# 5. /week → 날짜 탭 전환, 날짜별 다른 활동 확인
# 6. /settings → 깨시 설정 변경 저장 확인
# 7. 초대 링크 생성 → 다른 기기/브라우저에서 수락 확인
```

- [ ] **Step 4: 전체 테스트 실행**

```bash
npx jest
# Expected: PASS (전체 테스트 통과)
```

- [ ] **Step 5: 최종 커밋**

```bash
git add src/components/ui/BottomNav.tsx src/app/layout.tsx
git commit -m "feat: 하단 네비게이션 + 전체 통합 완료"
```

---

## Task 14: Vercel 배포

- [ ] **Step 1: vercel.json 작성**

```json
// vercel.json
{
  "framework": "nextjs"
}
```

- [ ] **Step 2: Vercel 배포**

```bash
npx vercel
# 또는 GitHub 연결 후 자동 배포
```

- [ ] **Step 3: 환경변수 설정**

Vercel 대시보드 → Settings → Environment Variables:
- `NEXT_PUBLIC_SUPABASE_URL`
- `NEXT_PUBLIC_SUPABASE_ANON_KEY`
- `ANTHROPIC_API_KEY`

- [ ] **Step 4: Supabase Auth 리다이렉트 URL 추가**

Supabase 대시보드 → Authentication → URL Configuration:
- Site URL: `https://your-app.vercel.app`
- Redirect URLs에 `https://your-app.vercel.app/auth/callback` 추가

- [ ] **Step 5: 프로덕션 배포 확인**

```bash
# 배포된 URL에서 전체 플로우 재확인
# 로그인 → 온보딩 → 메인 → 채팅 → 주간 뷰
```

- [ ] **Step 6: 최종 커밋**

```bash
git add vercel.json
git commit -m "chore: Vercel 배포 설정"
```
