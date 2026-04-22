# Log

위키에 발생한 변경 사항(수집, 쿼리, 린트 등)을 시간순으로 기록하는 곳입니다.

## [2026-04-21] Initialized
- 위키 폴더 및 초기 구조 생성

## [2026-04-21] ingest | raw/assets Markdown batch
- `llm-wiki.md`의 지속 갱신형 위키 패턴에 맞춰 `wiki/schema.md`, `wiki/overview.md` 생성
- PDF를 제외하고 `raw/assets`의 Markdown 원천 18개를 `wiki/sources`에 출처별 요약 페이지로 인제스트
- 반복 개념을 `wiki/concepts`에 통합: 시장 구조, TAM-SAM-SOM, JTBD, AOS, Zero-Interaction, Value Proposition, GTM, 운영 OS, MVP, SRS, 문제정의, 신뢰 설계
- 페르소나 6개, 경쟁사 6개, 공공 정책 레일 1개를 `wiki/entities`에 개체 페이지로 분리
- `wiki/synthesis`에 전략 브리프, 증거 지도, 열린 질문과 모순 페이지 생성
- 제외한 로컬 PDF: `raw/assets/Smart_Question_Protocol.pdf`, `raw/assets/Intuitive_KNN_Logic.pdf`
