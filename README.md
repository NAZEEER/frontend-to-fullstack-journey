# Frontend to Full Stack Journey

My learning record, from React on the front end to Python APIs on the back end.

Each folder is one stage. Finished projects get their own repository.

## What is here

| Folder | What it is | Stack |
|---|---|---|
| [`frontend-core`](frontend-core) | React practice: a product list with card and skeleton-loading components | React, Vite |
| [`fastapi-task-api`](fastapi-task-api) | A task API with input validation and 8 automated tests | Python, FastAPI, Pydantic, pytest |
| [`LEARNING_LOG.md`](LEARNING_LOG.md) | Notes on what I learned while building the API | |

## Run the task API

From the `fastapi-task-api` folder:

```powershell
py -m pip install -r requirements.txt
py -m pytest -q
py -m uvicorn main:app --reload
```

Then open http://127.0.0.1:8000/docs

## My other projects

- **Infinite Feed** (live): https://infinite-feed-8j9o.vercel.app
- **WatchList:** https://github.com/NAZEEER/watchlist
- **Job Tracker** (building now): React, FastAPI and a SQL database
