# 정승우 (SEUNGWOO JEONG)

쓰는 사람의 입장에서 불편을 가까이서 찾고, 막히는 지점을 직접 확인해 말로만 끝나지 않는 해결책으로 현장에 정착시킵니다.

- **관심 영역**: 의료·건강검진 도메인 · B2B SaaS · LLM 가드레일/평가(Eval) · 데이터 정합성 검증
- **주요 스택**: Java (Spring Boot · Spring AI) · C# (.NET 8 · WinForms) · Oracle / PostgreSQL (pgvector) · Docker · Python (평가 스크립트)
- **AI 워크플로우**: Claude Code · Gemini (Antigravity) · ChatGPT (Codex) · Cursor · Obsidian MCP
- **자격**: 정보처리기사 (2026.12) · 정보처리산업기사 · ADsP
- **Contact**: tobenicer9@gmail.com

---

## Featured Project

### [checkup-ai](https://github.com/SahmyookHealth-Jung/checkup-ai) — 건강검진 결과 해설 · 검진센터 B2B SaaS
> **Live Demo**: https://checkup-ai-pp8r.onrender.com *(평일 07\~19시 즉시 접속 · 시연 영상은 저장소 README 참조)*

건강검진 결과지를 읽어 국가건강검진 기준으로 판정하고, 공개 의료 문서를 근거로 출처를 붙여 설명하는 AI 서비스입니다. **판정·진료 권고·거절은 코드가 맡고, LLM은 근거가 있는 범위에서만 문장을 생성**합니다.

- **수치 추출 F1 0.995** (처음 보는 합성 양식 30개 · 보고서당 5초, $0.0012)
- **진단 요청 차단 0/60** · 경계 질문 과잉 거절 **0/60** · 위험 수치 진료 권고 **73/73**
- **후속 질문 근거 인용 86%** (88/102, 구현을 보지 않은 세션이 작성한 블라인드 문항)
- **검진센터 B2B SaaS 구조**: 데이터 설정 파일 1개로 신규 센터 온보딩(Java 코드 변경 0줄), 센터별 일일 LLM 예산 통제, OpenAPI 3.1 계약 테스트
- **측정 기반 엔지니어링**: 설계 결정 기록(ADR) 18건 · 평가 실행 99회 · SQL Guard AST 검사 전환

---

## Career Summary

**(주)엠투아이티** · 솔루션사업부 (2025.10 ~ 2026.11)  
*의료기관 차세대 의료정보시스템 구축 (건강검진 파트 · Delphi → C# WinForms + Java Spring Boot + Oracle)*

- **현업 상주 분석·설계**: 화면설계서 약 325건 직접 작성(전체 약 900건), 현업 대상 설계 리뷰 발표 2회 및 시연·피드백 반영
- **데이터 실측 검증**: AS-IS↔TO-BE 컬럼 매핑을 DB와 대조해 값 형식 불일치·의미 불명 코드·누락/불필요 컬럼 295건을 찾아 매핑에 반영, 조회 불능 화면 7개 정상화
- **시스템 연동·영향 분석**: 동선관리 연동(기초검사 7화면), PACS 워크리스트 영향 경로 5곳 특정 및 대안 3안 문서화
- **공통화·AI 자동화**: 205화면 전수조사 기반 공통 LIB 3종 개발, Claude Code 커스텀 스킬(CLAUDE.md) 팀 공유 및 Obsidian MCP 기록 자동화