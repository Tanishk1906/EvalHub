# Project structure

| Folder | Purpose | Filled on |
|---|---|---|
| backend/app/api | FastAPI route handlers | Day 2+ |
| backend/app/core | config, security (JWT, hashing), dependencies | Day 3 |
| backend/app/models | SQLAlchemy models | Day 2 |
| backend/app/schemas | Pydantic request/response schemas | Day 2 |
| backend/app/services | judge, leaderboard, rate limit, hints | Day 5-12 |
| backend/worker | RQ worker that judges submissions | Day 7 |
| backend/alembic | database migrations | Day 2 |
| backend/tests | pytest tests | Day 2, 17 |
| db | schema.sql, queries.sql (Day 1 hand-written) | Day 1 |
| scripts | sandbox attack scripts, hint evaluation | Day 5, 12 |
| frontend | React + TypeScript + Vite app | Day 13 |
| .github/workflows | CI | Day 17 |
