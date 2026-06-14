# MarketPulse AI

Real-time public sentiment intelligence platform. A multi-agent pipeline collects posts from Reddit, Google News, and Google Trends for any topic, then runs them through sentiment analysis, trend extraction, summarization, insight generation, recommendations, and alerting — surfaced through both a Streamlit dashboard and a React/FastAPI web app.

## Features

- **Multi-source data collection** — Reddit (PRAW), Google News (RSS), and Google Trends, no paid API keys required for News/Trends
- **Multi-agent pipeline** (`agents/workflow.py`) — preprocess → sentiment analysis → trend/keyword extraction → summary → insights → recommendations → alerts
- **Sentiment classification** powered by a trained scikit-learn model (`models/model.pkl`, `models/vectorizer.pkl`) plus Gemini AI for summaries and insights
- **Two front ends**:
  - **Streamlit dashboard** (`dashboard/`) — multi-page app (Sentiment, Trends, Insights, Recommendations, Alerts, Post Explorer) with CSV/Excel export
  - **React + Vite + Tailwind dashboard** (`frontend/`) — Home, Sentiment, Trends, Insights, Recommendations, Alerts, and Post Explorer pages, with live pipeline progress, charts (Recharts), and animations (Framer Motion)
- **FastAPI backend** (`api/main.py`) — REST API consumed by the React frontend, with security headers and CORS configured for local dev

## Architecture

```
                ┌──────────────┐
  Reddit ──────▶│              │
  Google News ─▶│ source_manager│──▶ agents/workflow.py (pipeline)
  Google Trends▶│              │        │
                └──────────────┘        ▼
                                 preprocess → sentiment → trends
                                    → summary → insights
                                    → recommendations → alerts
                                          │
                        ┌─────────────────┴─────────────────┐
                        ▼                                    ▼
              Streamlit dashboard                  FastAPI (api/main.py)
              (dashboard/app.py +                       │
               dashboard/pages/*)                       ▼
                                              React + Vite frontend
                                              (frontend/src)
```

## Tech Stack

`Python` · `FastAPI` · `Streamlit` · `scikit-learn` · `Google Gemini API` · `PRAW (Reddit API)` · `pytrends` · `Plotly` · `React 18` · `Vite` · `Tailwind CSS` · `Recharts` · `Framer Motion` · `Zustand`

## Running locally

### 1. Backend / pipeline / Streamlit (Python)

```bash
pip install -r requirements.txt
cp .env.example .env   # fill in your Reddit + Gemini API credentials
```

- **Streamlit dashboard**: `streamlit run dashboard/app.py`
- **FastAPI backend** (for the React frontend): `uvicorn api.main:app --reload --port 8000`

### 2. React frontend

```bash
cd frontend
npm install
npm run dev   # http://localhost:5173
```

### Or run everything at once

```bash
python start.py
```

This starts the FastAPI backend on port 8000, the Vite dev server on port 5173, and opens the browser automatically.

## Environment Variables

Copy `.env.example` to `.env` and fill in:

| Variable | Description |
|---|---|
| `REDDIT_CLIENT_ID` | Reddit API app client ID |
| `REDDIT_CLIENT_SECRET` | Reddit API app secret |
| `REDDIT_USER_AGENT` | Reddit API user agent string |
| `GEMINI_API_KEY` | Google Gemini API key (used for AI-generated summaries/insights) |

Reddit and Google News/Trends sources work without keys; Gemini-powered summaries/insights/recommendations require a `GEMINI_API_KEY`.

## Project Structure

```
agents/       # Multi-agent pipeline (preprocess, sentiment, trend, summary, insight, recommendation, alert)
api/          # FastAPI app serving the React frontend
dashboard/    # Streamlit multi-page app
frontend/     # React + Vite + Tailwind + Recharts dashboard
models/       # Trained sentiment model + vectorizer
sources/      # Data source connectors (Reddit, Google News, Google Trends)
start.py      # Convenience launcher (backend + frontend)
```

## License

MIT
