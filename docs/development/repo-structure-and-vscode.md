# Repo Structure & VS Code Environment

## Full tree

```
spotify-music-intelligence/
├── .github/
│   └── workflows/
│       ├── backend-ci.yml         # lint + test on push/PR
│       └── frontend-ci.yml
├── .vscode/
│   ├── settings.json
│   ├── extensions.json
│   ├── launch.json
│   └── tasks.json
├── backend/
│   ├── app/
│   │   ├── api/                   # thin route handlers only
│   │   │   ├── auth.py
│   │   │   ├── dna.py
│   │   │   ├── memory.py
│   │   │   ├── bubble.py
│   │   │   ├── playlists.py
│   │   │   ├── evolution.py
│   │   │   └── settings.py
│   │   ├── core/                  # config, security, session
│   │   ├── models/                # SQLAlchemy ORM models
│   │   ├── schemas/                # Pydantic request/response models
│   │   ├── services/               # orchestration/business logic
│   │   ├── analytics/              # Music DNA, Rediscovery, Bubble, Evolution math
│   │   ├── recommendations/        # Smart Playlist Generator
│   │   ├── spotify/                 # all Spotify API calls live here, nowhere else
│   │   └── jobs/                    # scheduled collection + monthly snapshot
│   ├── migrations/                  # Alembic
│   ├── tests/
│   │   ├── unit/
│   │   ├── integration/
│   │   ├── api/
│   │   └── analytics/
│   ├── pyproject.toml
│   └── .env.example
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/                   # dashboard, memory, bubble, playlists, evolution, settings
│   │   ├── layouts/
│   │   ├── hooks/
│   │   ├── services/                 # API client calls to backend
│   │   ├── lib/
│   │   ├── types/
│   │   ├── animations/
│   │   └── styles/
│   ├── tests/
│   │   ├── unit/
│   │   └── e2e/
│   ├── package.json
│   └── .env.example
├── data/                              # local dev fixtures/sample exports only, gitignored beyond examples
├── docs/
│   ├── product/                      # PRD, feature specs, roadmap, DoD
│   ├── data/                          # data availability matrix, schema
│   ├── architecture/                  # this doc set
│   ├── ml/                            # engine methodology deep-dives as they're built
│   ├── design/                        # design system
│   ├── development/                   # this file, workflow notes
│   └── decisions/                     # ADRs — one file per material decision made mid-build
├── .gitignore
├── .env.example
└── README.md
```

## What each top-level thing is for

- `.github/workflows` — CI: lint + type-check + tests on every push, kept fast and simple (no deploy automation until the app is stable).
- `.vscode/` — checked into the repo so the dev environment is reproducible, not personal.
- `backend/app/spotify/` — the single boundary where Spotify API changes get absorbed; if an endpoint shape changes again, this is the only place that should need edits.
- `backend/app/jobs/` — the collection poller and the monthly snapshot job; run via APScheduler in-process for v1 (see Architecture doc).
- `docs/decisions/` — lightweight ADRs (Architecture Decision Records) for anything that materially changed mid-build (e.g. "why we dropped audio-feature dependency," "why APScheduler over Celery") — keeps the reasoning history intact for future-you.

## VS Code setup

**Required extensions** (`.vscode/extensions.json`):
- Python (ms-python.python) — backend dev, debugging.
- Pylance — type checking against Pydantic/SQLAlchemy models.
- Ruff (charliermarsh.ruff) — fast lint + format, replaces separate flake8/black config.
- ES7+ React/Redux snippets — frontend productivity.
- ESLint + Prettier — frontend lint/format.
- Tailwind CSS IntelliSense (if Tailwind is adopted in the frontend build).

**Recommended**: GitLens (history/blame context), Thunder Client or the built-in REST client (manual endpoint testing alongside FastAPI's auto-generated docs), Even Better TOML (pyproject.toml editing).

**`.vscode/settings.json`** should pin: format-on-save for both Python (Ruff) and TS/JS (Prettier), Python interpreter path pointed at the backend's virtualenv, and ESLint auto-fix on save for the frontend.

**`.vscode/launch.json`** debugging configs: FastAPI (uvicorn with `--reload`, debugger attached), Vite dev server, and a pytest config for running/debugging individual test files.

**`.vscode/tasks.json`**: shortcuts for `backend: run dev server`, `backend: run tests`, `backend: alembic upgrade head`, `frontend: dev`, `frontend: build`, `frontend: test`.

**Environment variables**: `.env.example` at repo root documents every required var (Spotify client id/secret, redirect URI, DB URL, session secret, encryption key) with placeholder values — real `.env` files stay gitignored, loaded via `python-dotenv` (backend) and Vite's built-in `.env` handling (frontend), never committed.

## Git workflow

Conventional commits (`feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`), one logical change per commit, feature branches merged via PR even solo (keeps CI gating meaningful), `main` always deployable.
