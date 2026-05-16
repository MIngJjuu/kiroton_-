---
inclusion: always
---

# 틈 — Tech Stack

## Frontend
- Next.js 14 (App Router), TypeScript strict mode
- Tailwind CSS
- 모바일 뷰: max-w-[390px] mx-auto (iPhone 14 Pro 기준)

## Backend
- Next.js API Routes (app/api/** 구조)
- AWS SDK v3 (@aws-sdk/client-dynamodb, @aws-sdk/client-bedrock-runtime)
- 별도 Lambda/CDK 없음 — API Route가 서버 역할 수행

## AWS 서비스 (SDK로 직접 연결)
- Amazon DynamoDB: 데이터 저장
- Amazon Bedrock (Claude Haiku): 추천 생성
- AWS Cognito: 인증 (MVP에서는 단순화 — 로컬 세션으로 대체 가능)

## 환경변수 (.env.local)
- AWS_REGION
- AWS_ACCESS_KEY_ID
- AWS_SECRET_ACCESS_KEY
- DYNAMODB_TABLE_NAME
- BEDROCK_MODEL_ID

## 배포 (선택, 영상 촬영 후)
- Vercel (Next.js 최적화, 환경변수 설정만 하면 됨)

## 절대 금지
- any 타입
- 한국어 문자열 하드코딩 (locales/ko.json 사용)
- console.log (lib/logger.ts 사용)
- AWS CDK, CloudFormation, SAM (이 프로젝트에서 불필요)
