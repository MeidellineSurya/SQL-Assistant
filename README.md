<div align="center">

# SQL-Assistant

**🗣️ Ask a PostgreSQL database a question in plain English and get back a safe SQL query, the results, a chart and an explanation 📊**

[![CI](https://github.com/MeidellineSurya/SQL-Assistant/actions/workflows/ci.yml/badge.svg)](https://github.com/MeidellineSurya/SQL-Assistant/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688?logo=fastapi&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)

</div>

---

## ⚡ In 30 seconds

SQL-Assistant is a full-stack web app for people who need answers from a database but don't write SQL. You connect a PostgreSQL database, type a question, and the app:

1. **Writes the SQL** with a large language model (Llama 3.3 70B via the Groq API), using the real tables and columns of *your* database
2. **Checks that the SQL is safe** before anything runs, so the AI can read your data but can never change or delete it
3. **Runs the query** and shows the results in a table
4. **Suggests and draws a chart** (bar, line, pie or scatter)
5. **Explains the query** in plain English, streamed to the screen as it's written

**What the project demonstrates:** full-stack development (TypeScript/React and Python), REST API design, relational data modelling with migrations, LLM integration with guardrails, authentication and security, Docker and CI.

<details>
<summary><b>Example</b> (illustrative)</summary>

> **Question:** *Who are our top 5 customers by total spend?*

```sql
SELECT c.name, SUM(o.amount) AS total_spent
FROM customers c
JOIN orders o ON o.customer_id = c.id
GROUP BY c.name
ORDER BY total_spent DESC
LIMIT 5;
```

The app checks the query, runs it read-only, shows the five rows, suggests a bar chart and explains that the query joins customers to their orders, totals each customer's spend and keeps the top five.

</details>

---

## 🛡️ Engineering highlights

### The AI's output is never trusted

The model writes the SQL, but three independent safety layers sit between it and the user's database:

| Layer | How it works | What it blocks |
|---|---|---|
| **1. Syntax-tree allowlist** | The SQL is parsed with [sqlglot](https://github.com/tobymao/sqlglot). Only a single `SELECT` / `UNION` / `INTERSECT` / `EXCEPT` is accepted, and the *whole* tree is searched for hidden writes | `DELETE`, `DROP`, stacked statements (`SELECT …; DROP …`), and writes hidden inside a CTE (`WITH x AS (INSERT …) SELECT …`) |
| **2. Read-only transaction** | Every query runs inside `SET TRANSACTION READ ONLY`, so PostgreSQL itself refuses writes | Anything layer 1 doesn't catch, e.g. `SELECT … FOR UPDATE` |
| **3. Resource limits** | 5-second `statement_timeout` and a 500-row cap (both configurable) | Runaway or oversized queries |

Users can edit the generated SQL before running it, and the server validates it again at execution time whatever the browser sent. The same rule applies to charts: the model picks which columns go on which axis, and the server rejects any column name that isn't in the actual result set before saving the chart.

### Handling other people's database credentials

- **Encrypted at rest.** Target-database passwords are encrypted with [Fernet](https://cryptography.io/en/latest/fernet/) (authenticated symmetric encryption). The key exists only in an environment variable.
- **Two separate databases.** The app's own PostgreSQL stores users, sessions and history. The user's *target* database is only ever connected to for a single request, with no connection pool, and the connection is disposed immediately. Idle connections holding someone's credentials never stay open.
- **Schema-aware prompts.** The target database's schema is read from `information_schema`, cached as JSONB and included in every prompt, so the model references columns that actually exist. Responses use Groq's JSON mode, so they're parsed as structured data instead of being scraped out of free text.

### Authentication and abuse protection

- Passwords hashed with **bcrypt**. Short-lived **JWT access tokens** (15 min) and **refresh tokens** (30 days) that are stored server-side and **rotated on every use**.
- Logging out revokes the refresh token, and **changing the password revokes every session** on every device.
- A **per-user sliding-window rate limit** is shared across all AI endpoints (10 requests per minute by default) and returns `429` with a `Retry-After` header.

### Other details worth a look

- **Streaming explanations** use Server-Sent Events. The frontend reads the stream with `fetch` + `ReadableStream` because the browser's built-in `EventSource` can't send the `Authorization` header the API requires.
- **Cursor (keyset) pagination** for query history keeps each page the same cost however far back you scroll, and stays stable while new rows are being added.
- **History is append-only.** Running an edited query creates a new history entry, so the original AI-generated SQL is always kept.
- **Thin routes, testable services.** HTTP handlers only translate requests and errors; the logic lives in a service layer, and database models (SQLAlchemy) are kept separate from API shapes (Pydantic).

---

## 🏗️ Architecture

```mermaid
flowchart LR
    UI["Next.js web app<br/>TypeScript · React · Recharts"]
    API["FastAPI backend<br/>routes → services"]
    LLM["Groq API<br/>Llama 3.3 70B"]
    APPDB[("App PostgreSQL<br/>users · sessions · encrypted credentials<br/>query history · charts")]
    TGT[("User's PostgreSQL<br/>database")]

    UI -->|"REST + SSE, JWT auth"| API
    API -->|"schema-aware prompts"| LLM
    API --> APPDB
    API -->|"validated SELECT only<br/>read-only · fresh connection per request"| TGT
```

| Layer | Technology |
|---|---|
| Frontend | Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4, Recharts |
| Backend | Python 3.12, FastAPI, SQLAlchemy 2, Alembic migrations, Pydantic 2 |
| Database | PostgreSQL 16 |
| AI | Groq API, `llama-3.3-70b-versatile` by default (configurable) |
| SQL analysis | sqlglot |
| Security | JWT (python-jose), bcrypt, Fernet (cryptography) |
| DevOps | Docker, Docker Compose, GitHub Actions. Deployed during development to Render (API) and Vercel (web app) |

---

## 🚀 Run it locally

**You need:** Docker, Node.js 20.9+ and a free [Groq API key](https://console.groq.com).

### 1. Start the backend (API + database)

```bash
git clone https://github.com/MeidellineSurya/SQL-Assistant.git
cd SQL-Assistant/backend
cp .env.example .env
```

Fill in three values in `backend/.env`:

```bash
JWT_SECRET_KEY=   # generate with: openssl rand -hex 32
FERNET_KEY=       # generate with: openssl rand -base64 32 | tr '+/' '-_'
GROQ_API_KEY=     # from https://console.groq.com
```

```bash
docker compose up --build
```

This starts PostgreSQL, runs the database migrations and serves the API at `http://localhost:8000`. Interactive API docs are at `http://localhost:8000/docs`.

### 2. Start the frontend

```bash
cd ../frontend
npm install
npm run dev
```

Open `http://localhost:3000` and register an account. The frontend calls `http://localhost:8000` by default; set `NEXT_PUBLIC_API_URL` to point it somewhere else.

### 3. Connect a database and ask a question

No database of your own handy? Point the app at its own database. On the **Connections** page, add:

| Field | Value |
|---|---|
| Host | `postgres` (the Docker Compose service name) |
| Port | `5432` |
| Database | `sql_assistant` |
| Username / Password | `postgres` / `postgres` |
| SSL mode | `disable` |

Refresh the connection's schema, then go to **Query** and ask something like *"How many queries have I run, grouped by whether they were valid?"*

> To reach a database running on your own machine from inside Docker, use `host.docker.internal` as the host instead of `localhost`.

---

## ✅ Testing and CI

GitHub Actions runs on every push and pull request to `main`:

- **Backend:** `ruff` linting and 13 `pytest` unit tests covering the SQL safety validator (including stacked-statement and write-in-CTE attacks), password hashing, credential encryption and JWT handling. The tests don't need a database.
- **Frontend:** TypeScript type-check (`tsc --noEmit`) and ESLint.

To run the backend checks locally:

```bash
cd backend
pip install -r requirements-dev.txt
ruff check . && pytest tests/ -v
```

---

## 📡 API overview

All endpoints are under `/api/v1`. Full request/response schemas are at `/docs` when the API is running.

| Area | Endpoints |
|---|---|
| Auth | `POST /auth/register` · `/auth/login` · `/auth/refresh` · `/auth/logout` · `/auth/change-password` · `GET /auth/me` |
| Connections | `GET/POST /connections` · `GET/PUT/DELETE /connections/{id}` · `POST /connections/{id}/test` · `POST /connections/{id}/schema` |
| SQL | `POST /sql/generate` · `/sql/validate` · `/sql/execute` · `/sql/explain` (streamed) |
| Charts | `POST /charts/suggest` · `/charts/generate` |
| History | `GET /history` (cursor-paginated) · `GET/DELETE /history/{id}` |

---

## 📁 Project structure

```
SQL-Assistant/
├── backend/
│   ├── app/
│   │   ├── api/v1/routes/   # thin HTTP handlers: auth, connections, sql, history, charts
│   │   ├── services/        # business logic: LLM calls, SQL validation and execution, charts
│   │   ├── models/          # SQLAlchemy tables
│   │   ├── schemas/         # Pydantic request/response models
│   │   └── core/            # config, DB session, JWT/bcrypt/Fernet, rate limiter
│   ├── alembic/             # database migrations
│   ├── tests/unit/          # pytest suite
│   ├── Dockerfile           # production image (non-root user, migrates on start)
│   └── docker-compose.yml   # API + PostgreSQL for local development
├── frontend/
│   ├── app/                 # pages: login, register, connections, query, history, settings
│   ├── components/          # query editor, results table, charts, explanation panel
│   ├── lib/                 # typed API client (including the stream reader), token storage
│   └── proxy.ts             # redirects signed-out users to /login
└── .github/workflows/ci.yml
```

---

## 🧭 Known limitations and next steps

- **PostgreSQL only.** Target databases must be PostgreSQL, and only the `public` schema is read. MySQL and SQLite support would be the next addition.
- **Unit tests only.** Integration tests against a real database and end-to-end browser tests aren't in CI yet.
- **Single-instance rate limiting.** The limiter keeps its counts in memory, which is correct for one server. Running several instances would need a shared store such as Redis.
- **Tokens in `localStorage`.** This is simple and works with streaming, but moving the refresh token to an `httpOnly` cookie would reduce exposure to XSS.

---

## 👤 Author

**Meidelline Surya**, Computer Science student at the University of Melbourne · [GitHub](https://github.com/MeidellineSurya)

The project was built in stages: auth → encrypted connections → AI SQL generation → safe execution → charts → CI and deployment → streaming and rate limiting. Each stage is a commit in the history.
