# SearchHax

A research assistant that keeps the evidence behind its findings. You save a question; each research step searches, reads pages, extracts claims with exact quotes, and records why it continued or stopped. You can replay the steps, inspect the source behind each claim, and branch from an earlier checkpoint without changing the original investigation.

Built at SearchHack (November 2026). Parts of the code and docs use earlier names: FrontierGraph (the exploration backend), TraceFork (the GitHub repo) and Lantern (one investigation in the UI).

**Status:** works locally and as a private container. It is not ready for public use: there are no user accounts or per-user data isolation. See [the milestone tracker](docs/roadmap/MILESTONES.md).

## Parts

| Path | What it is |
|---|---|
| `exploration/` | FastAPI service: search, page fetching, claim extraction, provenance, checkpoints, budgets. Stores data in SQLite. |
| `focus/` | The controller that marks evidence consider, investigate or archive and decides when to stop. Also a small Streamlit demo. |
| `frontend/` | React app: stored investigations, trace, findings, comparison, 3D evidence view, knowledge corrections. |
| `shared/` | Data contracts used by both sides. |
| `searchhax/` | Tavily search and extraction adapter. |
| `design/` | The original interface prototype. Not the current app. |

Telem does broad discovery. Tavily is used for targeted follow-up and for pages Telem returns empty.

## Run it offline

Needs Python 3.12, Node 22 and pnpm. No API keys are needed for this section.

```bash
python3.12 -m venv exploration/.venv
exploration/.venv/bin/pip install -r exploration/requirements.txt -r focus/requirements.txt pytest-asyncio
exploration/.venv/bin/python -m exploration.cli story-c
```

`story-c` runs a fixed set of four local articles: one press release repeated by three outlets, and one conflicting amount.

To use the app, start the API and the frontend in two terminals:

```bash
PYTHONPATH=.:focus exploration/.venv/bin/uvicorn exploration.backend.main:app --port 8000
```

```bash
pnpm --dir frontend install --frozen-lockfile
pnpm --dir frontend dev
```

Open http://localhost:5173. Demo mode uses sample data in the browser. Live mode reads investigations from the API; to add the offline example to it:

```bash
curl -X POST http://127.0.0.1:8000/api/exploration/fixtures/story-c
```

## Run real research (costs money)

Copy `.env.example` to `.env` and fill in your own keys. `.env` is ignored by git. Then start the frontend with `VITE_ALLOW_BILLABLE_RESEARCH=true`. The app asks for confirmation before each billable action.

Each investigation is limited to 2 searches, 5 fetched pages and 10 LLM calls. The server enforces this. Setting `SEARCHHAX_ALLOW_BILLABLE=false` on the API blocks all billable routes. If it is unset, a locally started API allows them; the container setup defaults to blocked.

For Docker, see [the deployment guide](docs/deploy/DEPLOY.md).

## Test

```bash
PYTHONPATH=. exploration/.venv/bin/python -m pytest -m "not integration"
PYTHONPATH=. exploration/.venv/bin/python -m pytest qa/tests
pnpm --dir frontend test
pnpm --dir frontend build
```

The browser tests need a seeded database and both servers running; the `browser` job in `.github/workflows/ci.yml` has the exact steps. Tests marked `integration` call paid services and skip without keys.

## How to read the results

- A supported claim has recorded evidence behind it. It has not been proven true.
- The same page returned by two search providers is one source, not two. Repeated wire stories count as one origin.
- Novelty and relevance scores decide what to read next. They do not measure accuracy.
- The original question never changes. Branches store their own objective separately.

## Limits

- Live research has been run a few times, not evaluated at scale. The [offline comparison](docs/evaluation/EVALUATION.md) covers one story.
- Some live extractions failed on malformed model output. A fix is in place but has not been confirmed with a live run.
- The "Generate cited summary" button has been tested with a fake model only.
- Many live pages have an unknown origin, so source independence is rarely established.

## License

No license has been chosen, so the code is not licensed for reuse.
