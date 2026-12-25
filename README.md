# 정승우 (SEUNGWOO JEONG)

쓰는 사람의 입장에서 불편을 가까이서 찾고, 막히는 지점을 직접 확인해 말로만 끝나지 않는 해결책으로 현장에 정착시킵니다.

- **관심 영역**: B2B SaaS 도입·정착 · 디지털 헬스케어 · AI 서비스 현장 적용 · 현업 업무 개선
- **주요 스택**: Java (Spring Boot · Spring AI) · C# (.NET 8 · WinForms) · Oracle / PostgreSQL (pgvector) · Docker · Python (평가 스크립트)
- **AI 워크플로우**: Claude Code · Gemini (Antigravity) · ChatGPT (Codex) · Cursor · Obsidian MCP
- **자격**: 정보처리기사 (2026.12) · 정보처리산업기사 · ADsP
- **Contact**: tobenicer9@gmail.com

---

## Featured Projects

### [checkup-ai](https://github.com/SahmyookHealth-Jung/checkup-ai) — 건강검진 결과 해설 · 검진센터 B2B SaaS
> **Live Demo**: https://checkup-ai-pp8r.onrender.com *(평일 07\~19시 즉시 접속 · 시연 영상은 저장소 README 참조)*

건강검진 결과지를 읽어 국가건강검진 기준으로 판정하고, 공개 의료 문서를 근거로 출처를 붙여 설명하는 AI 서비스입니다. **판정·진료 권고·거절은 코드가 맡고, LLM은 근거가 있는 범위에서만 문장을 생성**합니다.

- **수치 추출 F1 0.995** (처음 보는 합성 양식 30개 · 보고서당 5초, $0.0012)
- **진단 요청 차단 0/60** · 경계 질문 과잉 거절 **0/60** · 위험 수치 진료 권고 **73/73**
- **후속 질문 근거 인용 86%** (88/102, 구현을 보지 않은 세션이 작성한 블라인드 문항)
- **검진센터 B2B SaaS 구조**: 데이터 설정 파일 1개로 신규 센터 온보딩(Java 코드 변경 0줄), 센터별 일일 LLM 예산 통제, OpenAPI 3.1 계약 테스트
- **측정 기반 엔지니어링**: 설계 결정 기록(ADR) 18건 · 평가 실행 99회 · SQL Guard AST 검사 전환

### [toyak](https://github.com/SahmyookHealth-Jung/toyak) — 맞춤형 영양제 D2C 구독 · MarTech · CRM 자동화 · CSM Health Score
> **Live Demo**: https://toyak.vercel.app · **Growth Lab(운영 콘솔)**: https://toyak.vercel.app/admin · **CSM 대시보드**: https://toyak.vercel.app/csm · [프로젝트 사례](https://github.com/SahmyookHealth-Jung/toyak/blob/main/docs/portfolio/case-studies.md)

2024년 투약 관리 앱 ToYak의 기획을 영양제 큐레이션 커머스로 발전시킨 D2C 데모입니다. 쇼핑몰 자체보다 **이벤트 설계 → 데이터 수집 → 트래킹 QA → CRM 자동화 → 고객사 관리**가 한 서비스 안에서 어떻게 연결되는지 보여주기 위해 만들었습니다.

- **Event Taxonomy 16종 통합 설계**: 탐색·설문(3), 커머스(6), 구독·리텐션(5), CRM(2) 이벤트를 단일 트래커(`tracker.ts`)에서 `GTM(dataLayer)` · `GA4` · `Amplitude` · `Supabase`로 동시 전송
- **CRM 자동화 시나리오 3종**: 설문 후 미구매 넛지, 장바구니 이탈 60초 A/B(유저 ID 해시 50:50 · 쿠폰 vs 무료배송), 구독 해지 방어(사유별 일시정지/20% 할인 제안 · 고LTV 해지 Webhook 알림)
- **트래킹 QA 검증기 & 실전 트러블슈팅**: 중복 발화·금액 타입 오류·필수 속성 누락 의도적 버그 3종 실시간 탐지, 개발 중 배송비 누락·60일 주기 MRR 2배 집계 등 실제 데이터 정합성 이슈 4건 수정
- **GA4 구매 데이터 누락 해결**: 이벤트 이름만 전송되고 금액이 빠진 원인을 GTM에서 찾아 이벤트 속성 **0 → 36개** 연결, 테스트 주문 33,150원이 GA4에 같은 금액으로 들어온 것까지 확인
- **CSM Health Score**: 가상 고객사 50곳을 SQL로 점수화하고, 평균에 가려지는 위험(장기 미납·갱신 직전 사용 감소)을 규칙으로 분리해 **점수만으로는 놓칠 5곳**을 우선 대응 대상으로 선별, 분기 리뷰(QBR) 자료 2종 작성
- **구현 스택**: Next.js 16 (TypeScript) · GTM / GA4 · Amplitude · Supabase (PostgreSQL · RLS) · Vercel *(포트폴리오용 데모 · 실제 결제/트래픽 미포함 · 고객사는 가상 데이터)*

---

## Career Summary

**(주)엠투아이티** · 솔루션사업부 (2025.10 ~ 2026.11)  
*의료기관 차세대 의료정보시스템 구축 (건강검진 파트 · Delphi → C# WinForms + Java Spring Boot + Oracle)*

- **현업 상주 분석·설계**: 화면설계서 약 325건 직접 작성(전체 약 900건), 현업 대상 설계 리뷰 발표 2회 및 시연·피드백 반영
- **데이터 실측 검증**: AS-IS↔TO-BE 컬럼 매핑을 DB와 대조해 값 형식 불일치·의미 불명 코드·누락/불필요 컬럼 295건을 찾아 매핑에 반영, 조회 불능 화면 7개 정상화
- **시스템 연동·영향 분석**: 동선관리 연동(기초검사 7화면), PACS 워크리스트 영향 경로 5곳 특정 및 대안 3안 문서화
- **공통화·AI 자동화**: 205화면 전수조사 기반 공통 LIB 3종 개발, Claude Code 커스텀 스킬(CLAUDE.md) 팀 공유 및 Obsidian MCP 기록 자동화