# 이지아 | 서비스 기획 · AI Builder

무엇을 더할지보다 무엇이 필요한지 먼저 고민하는 이지아입니다.
문제를 정의하고, AI 도구로 빠르게 만들어 사용자와 함께 검증합니다.

## 🚀 Projects

### 🎬 [뚝딱쇼츠](https://github.com/blog-to-shorts/whiteboard-shorts) · 스마트동스쿨 기업 실무 프로젝트 인턴십
`2026.10 ~ 2026.11` · PL, 요구사항 기반 기술 설계, 1차 MVP 개발, 배포

블로그 URL을 넣으면 대본, 음성, 그림, 드로잉 영상을 자동으로 만들어 30~60초 세로 숏폼으로 완성하는 AI 파이프라인 MVP
- 기업 요구사항을 분석해 기술 구상안을 작성하고, 단계별 AI 파이프라인을 설계
- 음성을 먼저 만들어 영상 길이를 확정하는 구조로, 비용의 88%를 차지하는 그림의 재생성을 방지
- 배포까지 완료해 실제 동작하는 서비스로 시연하고, 기업으로부터 상용화 가능성을 높게 평가받음
- `OpenAI (gpt-5.4-mini · gpt-image-2)` `ElevenLabs` `whiteboard-animator` `Remotion` `FFmpeg` `FastAPI` `React` `Railway` `Vercel`

### 🚗 [차곡카](https://chagokcar-theta.vercel.app) · 개인 프로젝트
`2026.08 ~ 2026.09` · 기획, 개발 및 배포, 사용자 테스트 분석 · [GitHub](https://github.com/iridescentzia/chagokcar)

사고 싶은 차와 목표 선수금을 정하면, 매월 모을 금액이나 걸리는 기간과 취득세 · 공채를 포함한 총 구매비용을 계산해 주는 서비스
- 차량 구매 과정의 여러 문제 중 '구매 전 선수금 마련'을 핵심 문제로 재정의 (설문 10명 중 8명이 필요한 월 저축액을 계산해 본 적 없음)
- V1 사용자 테스트에서 나온 한계를 바탕으로 계산 방식과 비용 정보를 넓힌 V2로 개선
- V2 참여자 10명 전원이 구매 필요자금을 더 구체적으로 파악할 수 있다고 응답
- `React` `TypeScript` `Vercel`

### 🫐 [베리셀렉트](https://github.com/iridescentzia/BerryPing-berryselect_overview) · KB 해커톤 우수상
`2025.08 ~ 2025.09` · 팀장, 기획·화면 설계, 홈 대시보드·AI 소비 리포트·알림 기능 풀스택 개발

결제할 가맹점과 금액을 입력하면, 사용자가 가진 카드 · 멤버십 · 통신사 혜택 중 가장 유리한 조합을 추천하고 카드사 앱으로 바로 연결해 주는 서비스
- Claude로 HTML 프로토타입을 만들고 Figma로 구체화해, 개발 중 화면 수정 없이 일관된 UI로 구현
- 절감 금액 · 잔여 예산 · 추천 사용률을 한눈에 보여 주는 홈 대시보드와, 월별 소비를 OpenAI API로 요약하는 AI 소비 리포트 구현
- 현업 심사위원에게 서비스 필요성과 완성도를 인정받아 본선 20팀 중 우수상 수상
- `Spring Boot` `JPA` `MySQL` `React` `TypeScript` `OpenAI API` `Kakao API`

### 📖 독서 iOS 앱 · 팀 사이드 프로젝트 (진행 중)
`2026.12 ~ 진행 중` · 기획, 시스템 설계, 백엔드 개발, iOS Apple 로그인 개발

출시를 목표로 개발 중인 앱 (출시 전이라 서비스 세부 내용은 비공개)
- 독서 · Apple 로그인 기능명세서와 정책정의서 작성, 예외 상황까지 정의
- 별도 서버 없이 Supabase로 백엔드와 인앱 결제 연동을 설계 · 개발
- 개인정보 관련 법률을 확인해 이용 로그 익명화 · 6개월 뒤 삭제 기준을 설계에 반영
- `Supabase` `PostgreSQL` `Edge Functions` `SwiftUI` `RevenueCat` `Python`

### ✈️ [N빵트립](https://github.com/iridescentzia/team3-nbtrip) · KB IT's Your Life 최종 프로젝트
`2025.07 ~ 2025.08` · 기획, 정산 상태 처리·다건 송금 풀스택 개발, CI/CD 구축

여행 중 QR 결제로 경비를 자동 기록하고, 자동 상계와 다건 송금으로 그룹 정산을 한 번에 처리하는 서비스
- 다건 송금을 건별 트랜잭션으로 나눠, 일부가 실패해도 실패한 건만 다시 처리하도록 설계
- 소액 우선 송금 정책으로 미정산 건과 리마인드 알림을 줄이고, 상계 계산 과정을 단계별로 설명하는 안내 페이지로 정산 신뢰도를 높임
- CI/CD를 구축해, 기획부터 개발 · 배포까지 서비스의 전 과정을 경험
- `Spring` `MyBatis` `MySQL` `Vue.js` `Docker` `GitHub Actions` `AWS (EC2 · ECR)` `Nginx`

## 🏆 수상 · 수료

- **스마트동스쿨 인턴십 수료** (2026.11) · 뚝딱쇼츠
- **KB 해커톤 우수상** (2025.09) · 본선 20팀 중 · 베리셀렉트
- **인천대학교 SW 성과 발표회 우수상** (2024.12) · 10개 팀 중 · Orange3 기반 청소년 비행행동 예측

## 📚 교육 · 활동

- **코멘토 서비스 기획 직무부트캠프** (2026.05 ~ 2026.06) · 벤치마킹, 문제 정의, Figma 프로토타입 기반 서비스 기획 실습
- **KB IT's Your Life 6기** (2025.03 ~ 2025.08) · Spring · Vue.js 웹 서비스 개발, 가계부 웹 서비스 '잔액을 지켜토' · 여행 경비 정산 서비스 'N빵트립' 팀 프로젝트 진행
- **LG Aimers 5기** (2024.07 ~ 2024.08) · ML/DL 이론 교육

## 🛠 Tools
`Claude Code` `OpenAI API` `Figma` `Notion` `React` `TypeScript` `Vue.js` `Spring` `MyBatis` `FastAPI` `Supabase` `MySQL` `PostgreSQL` `SwiftUI` `Python` `Docker` `Vercel` `Railway`
