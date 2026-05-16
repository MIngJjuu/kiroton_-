---
spec: teum
version: 1.0.0
---

# Implementation Tasks

## PHASE 1: 프로젝트 초기화 (1일차)

### T-001: Next.js 프로젝트 세팅
- [ ] npx create-next-app@latest teum --typescript --tailwind --app --src-dir
- [ ] tailwind.config.ts에 디자인 토큰 적용
- [ ] .env.local 생성 (AWS 자격증명, 테이블명)
- [ ] src/lib/logger.ts 생성
- [ ] src/locales/ko.json 생성 (전체 카피 문자열)
- [ ] src/types/index.ts 생성 (User, TimeBlock, Recommendation 타입)

### T-002: AWS 연결 설정
- [ ] AWS SDK v3 설치
  (@aws-sdk/client-dynamodb, @aws-sdk/lib-dynamodb,
   @aws-sdk/client-bedrock-runtime)
- [ ] src/lib/aws/dynamodb.ts — DynamoDB 클라이언트 싱글톤
- [ ] src/lib/aws/bedrock.ts — Bedrock 클라이언트 싱글톤
- [ ] DynamoDB 테이블 수동 생성
  (AWS 콘솔에서 직접 — PK: pk, SK: sk, PAY_PER_REQUEST)

## PHASE 2: API Routes 구현 (2일차)

### T-003: 유저 API
- [ ] app/api/user/profile/route.ts (GET, PUT)
- [ ] app/api/user/delete/route.ts (DELETE)

### T-004: 스케줄 API
- [ ] app/api/schedule/blocks/route.ts (GET, POST)
- [ ] app/api/schedule/blocks/[id]/route.ts (DELETE)
- [ ] app/api/schedule/freeslots/route.ts (GET)
  — 블록 간 빈 시간 계산 로직 포함

### T-005: 추천 API
- [ ] app/api/recommend/current/route.ts (GET)
  — DynamoDB에서 유저 프로필 조회
  — 빈 시간 계산
  — Open-Meteo 날씨 조회 (fetch, 캐시 30분)
  — Bedrock 프롬프트 생성 및 호출
  — 추천 결과 DynamoDB 저장
  — 응답 반환

### T-006: 피드백 API
- [ ] app/api/feedback/[recId]/response/route.ts (POST)
- [ ] app/api/feedback/[recId]/outcome/route.ts (POST)
- [ ] app/api/feedback/history/route.ts (GET)

## PHASE 3: UI 구현 (3~4일차)

### T-007: 온보딩 화면
- [ ] app/onboarding/welcome/page.tsx
- [ ] app/onboarding/schedule/page.tsx
- [ ] app/onboarding/preference/page.tsx
- [ ] app/onboarding/fatigue/page.tsx

### T-008: 홈 화면
- [ ] app/(main)/home/page.tsx
- [ ] 시간대별 인사말 로직
- [ ] 빈 시간 배너 컴포넌트
- [ ] 피로도 빠른 업데이트 컴포넌트

### T-009: 추천 카드 컴포넌트
- [ ] src/components/RecommendCard.tsx
- [ ] 수락 애니메이션 (슬라이드 업)
- [ ] 거절 애니메이션 (우측 페이드)
- [ ] 스켈레톤 로딩 상태

### T-010: 체크인 화면
- [ ] src/components/CheckIn.tsx
- [ ] 이모지 3개 탭 인터랙션

### T-011: 기록 화면
- [ ] app/(main)/history/page.tsx
- [ ] 기간 필터 (이번 주 / 지난 30일)

### T-012: 설정 + 취향 수정
- [ ] app/(main)/settings/page.tsx
- [ ] app/(main)/settings/preference/page.tsx

## PHASE 4: 마무리 (5일차)

### T-013: 반응형 레이아웃 통일
- [ ] src/components/MobileFrame.tsx
  (max-w-[390px] mx-auto 래퍼)
- [ ] 모든 page.tsx에 MobileFrame 적용
- [ ] 브라우저 크기 무관하게 모바일 뷰 유지 확인

### T-014: 로컬 시연 최종 점검
- [ ] npm run dev 정상 실행 확인
- [ ] 온보딩 → 홈 → 추천 → 체크인 전체 흐름 확인
- [ ] Bedrock 실제 호출 확인 (또는 Mock 데이터로 대체)
- [ ] 시연 시나리오 5개 수동 테스트

### T-015: (선택) Vercel 배포
- [ ] vercel.json 생성
- [ ] 환경변수 Vercel에 등록
- [ ] vercel deploy 실행
