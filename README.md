# Talking Rabbitt — AI-Powered Business Intelligence Dashboard

Upload a business dataset (CSV / Excel) and get instant KPIs, forecasts, anomaly
detection, AI insights, and a conversational analyst — all grounded in your
actual numbers. A **FastAPI** multi-agent backend does the analysis; a **Next.js
15 / React 19 / TypeScript** frontend renders it.

> This is a working, deployable foundation that implements the core of the spec
> end-to-end. See **Roadmap** for the enterprise pieces (auth, Postgres, Celery,
> Prophet/SHAP) that are scaffolded for you to extend.

---

## Quick start (Docker — recommended)

```bash
cp .env.example .env          # optional: add an LLM key
docker compose up --build
```

- Frontend → http://localhost:3000
- API docs (Swagger) → http://localhost:8000/docs

## Quick start (local, no Docker)

**Backend**
```bash
cd backend
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python smoke_test.py           # optional: validates the whole pipeline
uvicorn app.main:app --reload  # http://localhost:8000
```

**Frontend** (in a second terminal)
```bash
cd frontend
npm install
cp .env.local.example .env.local
npm run dev                    # http://localhost:3000
```

No LLM key is required — the AI chat runs in a grounded offline mode. Add an
`OPENAI_API_KEY`, `GEMINI_API_KEY` or `ANTHROPIC_API_KEY` to enable full
natural-language answers.

---

## Architecture

```
Frontend (Next.js)  ──►  FastAPI Coordinator (app/main.py)
                              │
     ┌────────────────────────┼────────────────────────────┐
     ▼            ▼            ▼            ▼                ▼
  Ingestion   Analytics    Forecasting  Anomaly        Insight +
 (ingestion)  (analytics) (forecasting) (anomaly)   Recommendation
                                                       (insights)
                              │
                     Conversational AI (llm.py)  ·  Reports (reports.py)
```

Each agent is an independent module. Datasets are referenced by id after upload
and held in an in-memory store (`store.py`) with TTL eviction — swap this for
Redis/Postgres in production without touching the agents.

### How column detection works
The ingestion agent infers each column's **business role** (date, revenue,
sales, profit, customer, region, product, category, discount, campaign, …) from
name heuristics plus content checks — so it works on arbitrary datasets with no
hardcoded schema. Every downstream metric keys off these inferred roles.

---

## API reference

| Method | Endpoint | Purpose |
|--------|----------|---------|
| `GET`  | `/api/health` | Status + active LLM provider |
| `POST` | `/api/upload` | Upload CSV/Excel → returns `dataset_id`, schema, preview |
| `GET`  | `/api/datasets` | List active datasets |
| `GET`  | `/api/datasets/{id}/preview` | First N rows |
| `GET`  | `/api/datasets/{id}/analysis` | KPIs, timeseries, breakdowns, correlations |
| `GET`  | `/api/datasets/{id}/insights` | Insights + recommendations |
| `GET`  | `/api/datasets/{id}/anomalies` | Isolation Forest + z-score + IQR |
| `POST` | `/api/forecast` | `{dataset_id, horizon_days}` → best-model forecast + leaderboard |
| `POST` | `/api/chat` | `{dataset_id, question, history}` → grounded answer |
| `GET`  | `/api/datasets/{id}/report/{excel\|pdf}` | Download report |
| `DELETE` | `/api/datasets/{id}` | Remove a dataset |

Interactive docs are auto-generated at `/docs`.

---

## Deployment

- **Backend** → Render, Railway, Fly.io or any Docker host. It runs pandas /
  scikit-learn workloads, so it is **not** suited to Vercel serverless functions.
  Start command: `uvicorn app.main:app --host 0.0.0.0 --port $PORT`.
- **Frontend** → Vercel / Netlify (set `NEXT_PUBLIC_API_URL` to your backend URL),
  or the included standalone Docker image.
- Set `CORS_ORIGINS` on the backend to your deployed frontend origin.

---

## Configuration

| Variable | Default | Notes |
|----------|---------|-------|
| `CORS_ORIGINS` | `http://localhost:3000` | Comma-separated allowed origins |
| `MAX_UPLOAD_MB` | `50` | Upload size cap |
| `LLM_PROVIDER` | `auto` | `auto` \| `openai` \| `gemini` \| `anthropic` |
| `OPENAI_API_KEY` / `GEMINI_API_KEY` / `ANTHROPIC_API_KEY` | — | Any one enables full chat |
| `NEXT_PUBLIC_API_URL` | `http://localhost:8000` | Frontend → backend URL |

### Optional heavy models
XGBoost, LightGBM, Prophet and SHAP are listed (commented) in
`backend/requirements.txt`. Uncomment to add them to the forecasting pool; the
code detects and uses them automatically, and degrades gracefully if absent.

---

## Roadmap (spec items scaffolded for extension)

The prompt describes a full enterprise platform. This foundation implements the
core loop and the analytical agents. To reach the complete spec, add:

- **Auth** (Clerk / Auth.js) and role-based access — endpoints are ready to wrap.
- **Persistence**: replace `store.py` with Postgres + Prisma/SQLAlchemy; add Redis cache.
- **Background workers** (Celery / RQ) for heavy forecasting/SHAP on 100k+ rows,
  so requests never block.
- **Streaming chat** via SSE/WebSocket (the chat endpoint returns a full message today).
- **Explainability**: wire SHAP feature importance into the forecast/recommendation views.
- **Text-to-SQL & multi-dataset joins** (a natural next agent).

---

## Project layout

```
talking-rabbitt/
├─ backend/
│  ├─ app/
│  │  ├─ main.py          # FastAPI coordinator + routes
│  │  ├─ ingestion.py     # parse, clean, type + role detection
│  │  ├─ analytics.py     # KPIs, timeseries, breakdowns, EDA
│  │  ├─ forecasting.py   # multi-model forecast + auto-selection
│  │  ├─ anomaly.py       # IsolationForest + z-score + IQR
│  │  ├─ insights.py      # grounded insights + recommendations
│  │  ├─ llm.py           # OpenAI/Gemini/Anthropic + offline fallback
│  │  ├─ reports.py       # Excel + PDF export
│  │  └─ store.py         # in-memory dataset store (TTL)
│  ├─ requirements.txt
│  ├─ smoke_test.py       # end-to-end synthetic validation
│  └─ Dockerfile
├─ frontend/
│  ├─ app/                # landing + dashboard (App Router)
│  ├─ components/         # KPI cards, charts, upload, chat, forecast, anomalies
│  ├─ lib/api.ts          # typed API client
│  └─ Dockerfile
├─ docker-compose.yml
└─ .env.example
```
