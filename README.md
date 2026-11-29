<div align="center">

# 지원-Fit

### 문장 하나로 찾는, 내가 받을 수 있는 창업 지원사업

자연어 입력 → RAG 검색 → 규칙 기반 자격 판정까지.<br/>
공고마다 **신청 가능 여부**와 **원문 근거**를 함께 보여 주는 창업 지원사업 매칭 서비스

[서비스 데모](https://startupsupport-sage.vercel.app) · [API 문서](https://startup-support-cn3c.onrender.com/docs)

</div>

<br/>

## Overview

창업 지원사업의 자격 조건은 공고 본문과 첨부 파일에 흩어져 있습니다. 지원자는 공고를 하나씩 열어 나이·지역·업력·업종 조건을 직접 대조해야 하고, 포털의 필터 값은 본문과 어긋나는 경우가 많습니다.

**지원-Fit**은 사용자가 자기 상황을 한 문장으로 적으면, 관련 공고를 찾아 자격을 판정하고 그 근거를 원문에서 찾아 보여 줍니다.

```
"29살이고 마포구에서 디저트 카페를 준비하는 예비창업자예요.
 오픈하면 라이브커머스로도 판매해보고 싶어요."
```

| 🟢 신청 가능 | 🟡 조건부 | ⚪ 확인 필요 | 🔴 해당 안 됨 |
| --- | --- | --- | --- |
| 확인된 조건을 모두 충족 | 조건을 갖추면 신청 가능<br/>(예: 선정 후 사업자등록) | 정보가 부족해<br/>판단을 보류 | 필수 조건 미충족 |

<br/>

## Highlights

<table>
<tr>
<td align="center" width="25%"><h3>0.977</h3><sub>검색 Recall@20<br/>기준선 0.287</sub></td>
<td align="center" width="25%"><h3>0.906</h3><sub>자격 판정 정확도<br/>LLM 직접 판정 0.887</sub></td>
<td align="center" width="25%"><h3>0.074</h3><sub>False Red<br/>LLM 직접 판정 0.156</sub></td>
<td align="center" width="25%"><h3>₩0</h3><sub>판정 1건당 API 비용<br/>항상 같은 입력 → 같은 결과</sub></td>
</tr>
</table>
<br/>

## Why 지원-Fit

|  | 기존 방식 | 지원-Fit |
| --- | --- | --- |
| **탐색** | 키워드로 목록을 찾고 공고를 하나씩 열어 확인 | 문장 하나로 관련 공고 20건을 찾아 바로 판정 |
| **필터** | 포털 칸 값 기준 (본문과 다를 수 있음) | 공고 원문에서 추출한 조건 기준 |
| **판단** | AI 챗봇이 근거 없이 단정할 위험 | 규칙 엔진이 판정, 모든 판정에 원문 근거 |
| **불확실성** | 가능 / 불가 두 가지 | 조건부·확인 필요까지 네 단계로 구분하고 다음 행동을 안내 |

### Design Principles

> **LLM은 읽고, 코드는 판단한다.**

- **Deterministic judgment** — 날짜·나이·그리고/또는 조건은 Python 규칙 엔진이 계산합니다. 같은 입력에는 항상 같은 결과가 나오고, 오류는 조건 단위로 추적됩니다.
- **Evidence-first** — 판정마다 공고 원문 근거를 붙이고, 근거가 없으면 단정하지 않고 ⚪로 판정합니다.
- **Minimize False Green** — 받을 수 없는 공고를 "가능"으로 안내하는 오류를 핵심 지표로 관리합니다.

<br/>

## Features

- **자연어 입력과 실시간 인식** — 입력하는 동안 나이·창업 단계·지역·업종·원하는 지원을 인식하고, 빠진 정보를 바로 알려 줍니다.
- **신호등 판정** — 관련 공고 20건을 공고별로 판정해 🟢 → 🟡 → ⚪ → 🔴 순으로 보여 줍니다.
- **조건부 액션 가이드** — ‘🟡 조건부 가능’ 공고에는 신청하려면 무엇을 갖춰야 하는지 구체적으로 안내합니다.
- **조건별 체크리스트** — 공고 상세에서 조건마다 충족 여부, 지원 내용, 제출 서류, 원문 링크를 확인합니다.
- **정보 칩 수정 → 즉시 재판정** — 인식된 정보를 고치면 검색과 판정을 다시 실행합니다.
- **AI 3줄 요약** — 신청 가능 공고의 개수, 추천 공고와 혜택, 마감 임박 공고를 결과 상단에 요약합니다.

<br/>

## Architecture

```mermaid
flowchart LR
    subgraph Offline["Offline · 공고 준비"]
        direction TB
        A[기업마당 API<br/>스냅샷] --> B[원문 추출] --> C[LLM 조건 추출<br/>+ 근거 원문 대조]
    end

    subgraph Online["Online · 사용자 요청"]
        direction LR
        U([사용자 문장]) --> E[사용자 정보 추출<br/>Rule + LLM]
        E --> R[하이브리드 검색<br/>BM25 + bge-m3<br/>+ Rule rerank]
        R --> J[자격 판정<br/>Rule Engine]
        J --> T[조건 문구<br/>+ AI 3줄 요약]
        T --> UI([결과 화면])
    end

    C --> DB[(조건 JSON<br/>검색 색인)]
    DB --> R
    DB --> J
```

| Component | Approach | Why |
| --- | --- | --- |
| **User Extraction** | 규칙 + LLM (gpt-4.1-mini, 문장당 1회) | 정해진 표현은 규칙으로 일관되게, 의미 해석이 필요한 업종·원하는 지원만 LLM |
| **Retrieval** | BM25(Kiwi) + bge-m3, RRF 결합 → 지역 필터 → 규칙 rerank | 직접 표현과 우회 표현을 모두 잡고, API 비용 없이 빠르게 |
| **Eligibility Engine** | Python 규칙 엔진 | 재현 가능하고 설명 가능한 판정 |
| **Condition Text** | 템플릿 | 판정 결과와 조건 값만으로 생성해 지어낸 문구가 없음 |
| **AI Summary** | 서버 템플릿 + LLM | 숫자·선택·날짜는 서버, LLM은 혜택 문구 축약만 |
| **Condition Extraction** | LLM + 근거 원문 대조 + 사람 검수 | 자유 문장으로 흩어진 자격 조건을 스키마로 구조화 |

<details>
<summary><b>Key design decisions</b></summary>
<br/>

- **검색에서는 지역만:** 업력·사업자등록까지 검색에서 거르면 🟡로 안내할 기회가 사라지기 때문에 판정 단계로 넘겼습니다.
- **모델 reranker 대신 규칙 rerank 사용:** bge-reranker-v2-m3는 Recall@5가 0.410 → 0.396으로 떨어졌습니다. 우리 기준은 "비슷한 상황"이 아니라 "원하는 지원 종류"였기 때문입니다.
- **벡터 DB 없이 numpy로 계산:** 공고 59건, 문단 약 4천 개 규모라 FAISS가 필요하지 않았습니다.
- **사용자 추출에 규칙을 함께 활용:** 입력 중 미리보기를 API 없이 보여 주고, LLM 장애에도 동작합니다.

</details>
<br/>

## Benchmarks

> 모든 수치는 팀이 직접 측정하였습니다.

### Retrieval — 27 queries · 1,049 judged pairs

| Version | Change | Recall@5 | Recall@20 | MRR | nDCG@5 |
| --- | --- | --- | --- | --- | --- |
| v0 *(baseline)* | BM25 | 0.171 | 0.287 | 0.381 | 0.218 |
| v1 | bge-m3 | 0.191 | 0.369 | 0.597 | 0.291 |
| v1.5 | Hybrid | 0.196 | 0.357 | 0.477 | 0.261 |
| v2 | + Region filter | 0.304 | 0.642 | 0.639 | 0.388 |
| v2 | + Passage chunking | 0.304 | 0.757 | 0.534 | 0.346 |
| v2 → v3 | Corpus cleanup | 0.382 | 0.834 | 0.764 | 0.477 |
| **v3** | **+ Rule rerank** | **0.683** | **0.977** | **0.944** | **0.771** |

판정으로 넘기는 상위 20건의 정답 포함률(Recall@20)이 목표 0.90을 넘었습니다. 근거로 고른 문단이 자격 조건 문단인 비율은 @1 53.1%, @3 81.2%입니다 (무작위 25.0%, 56.3%).

### Eligibility — 160 pairs (8 queries × top-20 results)

| Method | Accuracy | Macro-F1 | False Green ↓ | False Red ↓ |
| --- | --- | --- | --- | --- |
| B0 · API 필드 필터 | 0.613 | 0.358 | 0.433 | 0.304 |
| B1 · LLM 직접 판정 | 0.887 | 0.850 | **0.000** | 0.156 |
| **Ours · LLM 조건 추출 + 규칙 판정** | **0.906** | **0.878** | 0.050 | **0.074** |

- **False Green**: 🟢로 안내했으나 실제로는 🟢가 아닌 비율
- **False Red**: 🔴로 판정했으나 실제로는 🔴가 아닌 비율 (🔴는 화면에서 숨겨져 기회를 놓침)

B1은 False Green이 없지만 애매하면 막는 경향 때문에 받을 수 있는 공고를 놓쳤습니다. 우리 방식은 정확도가 가장 높고 두 오류의 균형이 가장 좋습니다. 틀린 15쌍 중 13쌍은 조건 추출 단계의 오류였고, 판정 엔진 자체의 오류는 0건이었습니다. B1이 160쌍에 $1.95와 31분을 쓰는 동안, 판정 엔진은 API 비용 없이 같은 결과를 반복해서 냅니다.

<details>
<summary>개발 단계 점검 — 300 pairs (10 users × 30 announcements)</summary>
<br/>

| Method | Accuracy | Macro-F1 | False Green | False Red |
| --- | --- | --- | --- | --- |
| B0 | 0.640 | 0.343 | 0.552 | 0.019 |
| B1 | 0.940 | 0.905 | 0.000 | 0.023 |
| Ours (사람 검수 조건) | 1.000 | 1.000 | 0.000 | 0.000 |
| Ours (LLM 추출 조건) | 0.937 | 0.909 | 0.037 | – |

사람 검수 조건의 1.000은 판정 규칙과 같은 기준으로 정답을 만든 점검 결과로, 성능 지표로 보지 않습니다.

</details>

### User Extraction — 148 sentences

| All fields correct | Rule only | LLM only | **Rule + LLM** |
| --- | --- | --- | --- |
| Held-out 28 sentences | 18% | 79% | **79%** |
| All 148 sentences | 57% | – | 90% |
| Missing-info detection | 67% | – | 98% |

대표 수치는 개발 중 보지 않은 28문장 기준입니다. 항목별 정확도는 나이·거주지·사업자 형태·성별·특수자격 100%, 업종 93%, 원하는 지원 95%입니다. 추출 값으로 검색해도 Recall@20이 0.986으로 유지됩니다.

<details>
<summary>공고 안내정보 추출 · AI 3줄 요약</summary>
<br/>

**Announcement info extraction — 15 announcements**

| 중복지원 | 최대지원금 | 지원규모 | 제출서류 F1 | 우대사항 F1 |
| --- | --- | --- | --- | --- |
| 1.00 | 0.92 | 0.76 | 0.97 | 0.98 |

**AI summary — benefit phrase compression (gpt-4.1-mini, prompt v7)**

| Stage | Size | Pass rate | Accuracy / Key info / Brevity / Fluency (1–5) |
| --- | --- | --- | --- |
| 1 | 30 | 100% | 5.00 / 5.00 / 4.93 / 4.67 |
| 2 | 32 | 96.9% | 4.94 / 4.97 / 4.97 / 4.72 |
| 3 | 62 | 98.4% | 4.97 / 4.98 / 4.90 / 4.69 |

같은 30건 기준 통과율 76.7%(v1) → 100%(v7), 재실행 일치율 95.2%.

</details>
<br/>

## Data

|  |  |
| --- | --- |
| **Source** | 기업마당 공공데이터 API (크롤링 미사용) |
| **Snapshot** | 2026-10-16 · 1,477건 수집 → 조건 추출 범위 342건 (원문 확보 307건) |
| **Service scope** | 서울 18 + 전국 59 = 77건 → 신청 대상 아님 18건 제외 → **59건** |
| **Excluded** | 통합공고 4 · 원문 없음 7 · 신청 대상 아님 4 · 폐업 전용 3 |
| **Target users** | 서울에서 창업하는 예비창업자 · 창업 3년 이내 초기창업자 |

<br/>

## Getting Started

### Prerequisites

- Node.js (LTS)
- Python 3.10+

### 1. Backend

```bash
cd backend
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
pip install kiwipiepy rank_bm25                      # retrieval dependencies

cp .env.example .env
python -m scripts.bootstrap_deployment               # first run only: DB + data
uvicorn app.main:app --reload --port 8000
```

API 문서는 http://localhost:8000/docs 에서 확인할 수 있습니다.

> [!NOTE]
> 첫 검색 때 bge-m3 모델을 내려받으며, 요청당 약 2.4GB 메모리를 사용합니다. 메모리가 부족하면 `RAG_DISABLED=1`로 키워드 검색만 사용할 수 있습니다.

### 2. Frontend

```bash
npm install
npm run dev
```

http://localhost:5173 에 접속합니다. 개발 서버가 `/api`를 `localhost:8000`으로 프록시하므로 백엔드를 먼저 실행하세요.

### 3. Tests

```bash
npm run check:support                          # frontend logic
cd backend && python -m pytest -q              # backend
cd backend/ai_summary && python -m pytest -q   # AI summary (no API calls)
```

<details>
<summary>평가 재현 스크립트</summary>
<br/>

| Benchmark | Script |
| --- | --- |
| Retrieval | `rag/04_실험_시험+채점결과/eval_search.py` |
| User extraction | `user_extraction/eval/score.py` (`feature/AI-user-extraction`) |
| Eligibility | `judgment/` (B0 · B1 · proposal 결과 포함) |

</details>
<br/>

## Configuration

`backend/.env`

| Variable | Default | Description |
| --- | --- | --- |
| `DATABASE_URL` | `sqlite:///./data/startup_support.db` | 운영 환경은 PostgreSQL |
| `AI_MATCH_MODE` | `rules` | `rules` · `llm` · `off` — 사용자 정보 추출 방식 |
| `OPENAI_API_KEY` | – | `llm` 모드 · AI 요약에 필요 |
| `ENABLE_PUBLIC_LLM` | `false` | 공개 서버에서 LLM 호출 허용 여부 |
| `AI_SUMMARY_MODEL` | `gpt-4.1-mini` | AI 요약 모델 |
| `RAG_DISABLED` | – | `1`이면 키워드 검색만 사용 |
| `SEARCH_TOP_K` | `20` | 판정 대상 검색 결과 수 |
| `SAVE_DEMO_RUNS` | `0` | `1`이면 실행 결과 저장 |

> [!WARNING]
> API 키는 커밋하지 마세요. 서버 키에 `VITE_` 접두사를 붙이면 브라우저에 노출됩니다.

<br/>

## Project Structure

```
startup_support/
├── src/                  # Frontend — React · TypeScript · Vite · Tailwind
├── backend/
│   ├── app/              # FastAPI — API, 매칭 응답 조립, 조건 문구
│   ├── user_extraction/  # 사용자 정보 추출 (Rule + LLM)
│   ├── ai_summary/       # AI 3줄 요약
│   ├── data/             # 공고 데이터, 매핑 테이블, 조건 JSON
│   └── scripts/          # DB 적재 · 배포 초기화
├── judgment/             # 자격 판정 엔진 · 정답셋 · 비교 방식(B0/B1)
├── extraction/           # 공고 조건 추출 (프롬프트 · 정답셋 · 결과)
├── rag/                  # 검색 엔진 · 평가셋 · 실험 기록
└── vercel.json           # Frontend deployment
```

<br/>

## Roadmap

- 기본 모드(`rules`)에서 추출한 업종·업력을 판정 엔진에 전달
- 사용자 추출 → 판정까지 이어서 신호등 정확도 측정
- 대안조건·트랙 추출 보강으로 조건 추출 오류 감소
- 근거 문단 품질 개선 (현재 AI 채점 5점 중 3.07) — 복수 문단 제시
- 실제 사용자 문장 수집, 처음 보는 질문으로 재검증
- 공고 데이터 주기적 갱신과 대상 범위 확대
- 임베딩 API 또는 고메모리 서버로 배포 구조 개선

<details>
<summary>Known limitations</summary>
<br/>

- 평가 규모가 작아(검색 질문 27개, 판정 질문 8개) 0.03~0.04 차이는 질문 한두 개 수준입니다.
- 검색 rerank 규칙은 평가 질문을 보며 설계했습니다.
- 사용자 추출 정답셋은 2인 교차검수를 거치지 않았습니다.
- 판정 대상 공고는 2026-10-16 스냅샷의 59건으로 고정되어 있습니다.

</details>
<br/>

## Team

<div align="center">

**생성해조**

| 김나애 | 정예은 | 나주희 | 김민선 | 강민지 |
| :---: | :---: | :---: | :---: | :---: |
| RAG<br/>사용자 정보 추출 | 공고 조건 추출<br/>데이터 스키마 설계 | 자격 판정 엔진<br/>성능 평가 | 프론트엔드 · 백엔드<br/>배포 | AI 3줄 요약 |

</div>

<br/>

## Acknowledgements

- 공고 데이터: [기업마당](https://www.bizinfo.go.kr) 공공데이터 API
- 임베딩 모델: [BAAI/bge-m3](https://huggingface.co/BAAI/bge-m3)
- 형태소 분석: [Kiwi](https://github.com/bab2min/kiwipiepy)
