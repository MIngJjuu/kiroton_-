---
spec: teum
version: 1.0.0
---

# System Architecture

## High-Level Architecture

```
Mobile App (Next.js 14 / App Router)
│
▼
API Routes (REST)
│
├── /api/auth       → NextAuth / Cognito
├── /api/schedule   → ScheduleService
├── /api/recommend  → RecommendService → Bedrock
├── /api/feedback   → FeedbackService
└── /api/user       → UserService
│
▼
DynamoDB (Single Table Design)
```

## DynamoDB Single Table Design

### Primary Key Structure

- PK: `USER#{userId}`
- SK: varies by entity type

### Entity Patterns

```
USER PROFILE:
  PK: USER#{userId}
  SK: PROFILE
  GSI1PK: (none)
  attrs: preferences[], fatigue_baseline, notification_prefs, created_at

TIME BLOCK:
  PK: USER#{userId}
  SK: BLOCK#{blockId}
  GSI1PK: USER#{userId}#WEEK#{weekNumber}
  attrs: type, day_of_week, start_time, end_time, subject, recurrence

RECOMMENDATION:
  PK: USER#{userId}
  SK: REC#{timestamp}#{recId}
  GSI1PK: USER#{userId}#RECS
  attrs: action, reason, duration_estimate, status (pending/accepted/rejected), outcome_emoji, bedrock_input_snapshot

FEEDBACK LOG:
  PK: USER#{userId}
  SK: FEED#{timestamp}
  attrs: rec_id, response, outcome, action_type, fatigue_at_time
```

## Services

### RecommendService (core)

```typescript
// Bedrock prompt template
const buildPrompt = (context: RecommendContext): string => `
당신은 대학생의 회복을 돕는 AI입니다.
다음 상황에서 지금 가장 부담 없는 회복 행동 하나를 추천하세요.

현재 상황:
- 빈 시간: ${context.duration}분
- 시간대: ${context.timeOfDay}
- 날씨: ${context.weather}
- 피로도: ${context.fatigue}/3
- 선호 활동: ${context.preferences.join(', ')}
- 최근 거절한 활동: ${context.recentRejected.join(', ')}

규칙:
1. 반드시 행동 하나만 추천 (목록 금지)
2. 이유는 2문장 이내, 부드럽고 짧게
3. 죄책감 유발 금지
4. 생산성 언급 금지
5. 추천 행동은 ${context.duration}분 이내 완료 가능해야 함

응답 형식 (JSON only):
{
  "action": "행동명 (10자 이내)",
  "reason": "부드러운 이유 (30자 이내)",
  "duration_estimate": "예상 시간 (예: 15분)"
}
`;
```

### ScheduleService

- `computeFreeSlots(userId)`: returns sorted FreeSlot[]
- `detectCurrentOrNextFreeSlot()`: real-time detection
- `syncWeeklySchedule(blocks)`: idempotent upsert

### FeedbackService

- `recordFeedback(recId, response, outcome)`
- `updateUserWeights(userId)`: runs after every 10 feedbacks
  - recalculates action_type accept rates
  - updates USER#PROFILE.learned_weights

## Weather Integration

- Provider: Open-Meteo (https://api.open-meteo.com)
- No API key required
- Endpoint: `/v1/forecast?latitude=37.5&longitude=127.0&current=weathercode,temperature_2m&timezone=Asia/Seoul`
- Cache: 30-minute TTL in memory
- Fallback: "날씨 정보 없음" — still generate recommendation

## Push Notifications

- Trigger: 30 minutes before a detected free slot
- Message: "곧 틈이 생겨요. 잠깐 뭔가 해볼까요?"
- Max: 2 notifications per day
- Quiet hours: 22:00 — 09:00

## Frontend Structure (Next.js App Router)

```
src/
├── app/
│   ├── layout.tsx
│   ├── page.tsx                    (홈)
│   ├── onboarding/
│   │   ├── page.tsx
│   │   ├── schedule/page.tsx
│   │   ├── preference/page.tsx
│   │   └── fatigue/page.tsx
│   ├── schedule/
│   │   └── page.tsx
│   ├── recommend/
│   │   ├── page.tsx
│   │   └── history/page.tsx
│   ├── settings/
│   │   ├── page.tsx
│   │   └── preference/page.tsx
│   └── api/
│       ├── auth/route.ts
│       ├── schedule/route.ts
│       ├── recommend/route.ts
│       ├── feedback/route.ts
│       └── user/route.ts
├── components/
│   ├── FatigueSelector.tsx
│   ├── TimeBlockPicker.tsx
│   └── RecommendCard.tsx
├── hooks/
│   ├── useRecommendation.ts
│   ├── useSchedule.ts
│   └── useFatigue.ts
├── lib/
│   ├── api/
│   │   └── client.ts
│   ├── logger.ts
│   └── weather.ts
├── services/
│   ├── recommendService.ts
│   ├── scheduleService.ts
│   └── feedbackService.ts
├── store/
│   └── useStore.ts              (Zustand)
├── types/
│   ├── api.ts
│   ├── schedule.ts
│   ├── recommend.ts
│   └── user.ts
├── locales/
│   └── ko.json
└── theme/
    └── index.ts
```

## Design Tokens (theme/index.ts)

```typescript
export const theme = {
  colors: {
    bg: '#FAF8F5',
    surface: '#FFFFFF',
    primary: '#8B7355',
    text: '#2C2416',
    textSub: '#8B7355',
    border: '#E0D9CF',
    cardBg: '#F5F1EB',
    accept: '#4A7C59',
    reject: '#6B5F4E',
  },
  typography: {
    fontFamily: 'Pretendard',
    sizes: {
      xs: 11,
      sm: 13,
      md: 15,
      lg: 18,
      xl: 24,
      xxl: 32,
    },
    weights: {
      regular: '400',
      medium: '500',
      bold: '700',
    },
  },
  spacing: {
    xs: 4,
    sm: 8,
    md: 16,
    lg: 24,
    xl: 40,
  },
  radius: {
    sm: 8,
    md: 16,
    lg: 24,
    full: 999,
  },
  animation: {
    duration: {
      fast: 200,
      normal: 350,
      slow: 500,
    },
    easing: 'ease-out',
  },
};
```
