# Job Application Assistant (JAA)

An AI agent that tailors a master resume to a specific job description, renders an ATS-safe PDF, files it in Google Drive, logs the application, and sends a phone notification — in one command.

**Dashboard:** [job-agentic-ai.vercel.app](https://job-agentic-ai.vercel.app) (token-protected tracker UI)

## Architecture

A Python CLI (`jaa.py`) runs a sequential pipeline: an LLM (OpenAI or Gemini) rewrites the YAML master resume for the job description under a strict no-fabrication prompt, Jinja2 + WeasyPrint render the PDF, the Google Drive API (`drive.file` scope) stores it, and SQLite records the application. A FastAPI service exposes the tracker to a Next.js dashboard behind a bearer token.

```
jaa.py ─► TailorEngine (OpenAI / Gemini) ─► ResumeRenderer (Jinja2 → WeasyPrint PDF)
       ─► DriveClient (Google Drive)     ─► Tracker (SQLite) ─► Notifier (ntfy / WhatsApp)
api/ (FastAPI, bearer auth) ◄── dashboard/ (Next.js 15)
```

Design notes: [`architecture.md`](architecture.md) · [`design.md`](design.md) · [`security.md`](security.md) · [`PRD.md`](PRD.md) · [`Phases.md`](Phases.md)

## Highlights

- Switch LLM providers with one variable (`LLM_PROVIDER=openai|gemini`)
- Least-privilege Google Drive scope (`drive.file`): the app only sees files it created
- `--dry-run` mode tailors and renders locally without touching Drive or notifications
- Tracker REST API (`/api/applications`, `/api/stats`) with OpenAPI docs at `/api/docs`

## Setup

```bash
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env    # add your LLM key, Drive OAuth client path, DASHBOARD_TOKEN
```

Tailor a resume for a job:

```bash
python jaa.py --company "Acme" --role "Backend Engineer" --jd sample_jd.txt --dry-run
```

Run the tracker API and dashboard:

```bash
uvicorn api.main:app --reload          # http://localhost:8000/api/docs
cd dashboard && npm install && npm run dev
```

## Tests

```bash
pip install pytest httpx
pytest -q
```

## Tech stack

Python 3.11+, FastAPI, SQLite, Jinja2, WeasyPrint, Google Drive API, OpenAI / Gemini, Next.js 15, React 19, Tailwind CSS.
