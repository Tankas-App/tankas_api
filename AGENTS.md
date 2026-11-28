# Tankas API

FastAPI backend for Tankas, an environmental-cleanup coordination platform. Issue reporting, cleanup groups, garbage collections, pledges, rewards, and gamification are exposed as a JSON API under `/api`.

## Stack

- Python + FastAPI, served by Uvicorn
- PostgreSQL via Supabase; asyncpg connection pool and raw SQL (no ORM)
- Pydantic v2 schemas for request/response models
- JWT auth (`python-jose`), bcrypt password hashing
- Cloudinary for images; YOLO / Google Vision for photo verification
- Paystack for payments

## Commands

```bash
# setup
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env   # fill in secrets locally; never commit .env

# run (http://localhost:8000, OpenAPI docs at /docs)
uvicorn main:app --reload

# container
docker compose up --build
```

There is no test suite or linter configured yet. Do not claim tests pass; state what you actually ran.

## Layout

- `main.py` — app creation, CORS, router registration
- `app/routes/` — HTTP layer only
- `app/services/` — business logic and SQL
- `app/schemas/` — Pydantic models
- `app/utils/` — AI, Cloudinary, JWT, EXIF, points, validation helpers
- `app/database.py` — asyncpg pool
- `migrations/` — hand-written SQL

## Conventions

- Keep routes thin: parse and validate, call a service, shape the response.
- All SQL goes through `get_connection()`; there is no ORM.
- Award points only through `PointsService.award_points()` so the activity ledger and leaderboard cache stay consistent.
- Status values are lowercase strings (`open`, `in_progress`, `verified`, …). Reuse the strings already used in the service you touch.
- Money is GHS. Collections pay GHS 2/kg and award 5 points/kg (see `CollectionsService`).
- Deployment files (`Dockerfile`, `docker-compose.yml`, `railway.json`, `render.yaml`) are production configuration: leave them alone unless the task is explicitly about deployment.
- The runtime target is Python 3.12 (the Docker image), even though the README says 3.9+.

## Agent skills

### Issue tracker

Issues and specs live in GitHub Issues (`Tankas-App/tankas_api`), managed with `gh`. See `docs/agents/issue-tracker.md`.

### Triage labels

Five canonical roles map to the default label names. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: `GLOSSARY.md` plus `docs/adr/` at the repo root. See `docs/agents/domain.md`.
