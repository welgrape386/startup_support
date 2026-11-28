# startup_support

창업·스타트업 지원사업 맞춤 매칭 서비스

## 🔗 링크

- **서비스 데모**: https://startupsupport-sage.vercel.app
- **백엔드 API**: https://startup-support-cn3c.onrender.com
- **API 문서 (Swagger)**: https://startup-support-cn3c.onrender.com/docs
- **저장소**: https://github.com/welgrape386/startup_support

## 브랜치 구조

- `main`: 검증이 끝난 안정 버전만 합칩니다.
- `develop`: 프론트·백엔드 등을 합쳐서 시험하는 통합 브랜치
- `feature/frontend`: 프론트엔드 (React, Vite)
- `feature/backend`: 백엔드 (FastAPI)
- `backup/*`: 정리 전 원본 보관용 (수정 금지)

## 🛠 기술 스택

| 영역 | 기술 |
|------|------|
| 프론트엔드 | React, TypeScript, Vite |
| 백엔드 | Python, FastAPI |
| DB | SQLite (로컬) / PostgreSQL (Render) |
| 배포 | Vercel (프론트), Render (백엔드) |
| AI | 규칙 기반 자연어 추출, RAG 검색, LLM 자격조건 추출, 규칙 기반 판정 |

## 🚀 로컬 실행 방법

### 프론트엔드

```bash
cd frontend
npm install
npm run dev
```

브라우저에서 `http://localhost:5173` 접속

### 백엔드

```bash
cd backend
pip install -r requirements.txt
uvicorn app.local_demo:app --reload --port 8000
```

API 문서: `http://localhost:8000/docs`

### 환경변수 설정

`backend/.env` 파일 생성:

```
ANTHROPIC_API_KEY=your_key_here
DATABASE_URL=sqlite:///./data/startup_support.db
SAVE_DEMO_RUNS=0
```

## 📁 주요 디렉토리

```
backend/
  app/
    local_demo.py     # 메인 매칭 API (판정 연동)
    rag_search.py     # RAG 검색
    extract_rules.py  # 자연어 추출 (규칙 기반)
  data/
    conditions/       # 공고별 자격조건 JSON (62건)
judgment/
  proposal/
    rule_judge.py     # 자격조건 판정 엔진
extraction/           # 조건 추출 작업물
frontend/
  src/                # React 컴포넌트
```
