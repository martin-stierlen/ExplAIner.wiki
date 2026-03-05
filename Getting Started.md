> For extending the project, see the [Contributor Guide](<4.1 - How-To-Add-a-new-Block-Type>).

---

**On this page** — everything you need to get ExplAIner running locally:

- [Installation](#installation) — clone the repo, configure Docker, and start the app
- [Configuration](#configuration) — all environment variables explained

---

## Installation

ExplAIner runs entirely in Docker — no local Node.js or Postgres setup required.

**Prerequisites:** Install [Docker Desktop](https://www.docker.com/products/docker-desktop/) (includes Docker Compose). Verify:
```bash
docker version
docker compose version
```

**1. Clone the repo**
```bash
git clone <your-repo-url>
cd ExplAIner/
```

**2. Create your `.env` file** at the project root (see [Configuration](#configuration) below).

**3. Start**

There are two local environments:

| | Command | Client | Server | DB |
|-|---------|--------|--------|-----|
| **Dev** (hot-reload) | `docker compose -f docker-compose.dev.yml --env-file .env.dev up --build` | :3000 | :3001 | :5432 |
| **Prd** (production images) | `docker compose -f docker-compose.prd.yml --env-file .env.prd up --build` | :4000 | :4001 | :5433 |

**Stop:** `docker compose -f docker-compose.dev.yml down`

### Setup Aliases (Recommended)

Add to `~/.zshrc` to avoid typing the full command every time:
```bash
alias dc-dev="docker compose -f docker-compose.dev.yml --env-file .env.dev"
alias dc-prd="docker compose -f docker-compose.prd.yml --env-file .env.prd"
```

Then use:
```bash
dc-dev up --build   # start dev
dc-dev down         # stop dev
dc-prd logs -f      # stream prd logs
```

## Configuration

**Server**

| Variable | Description | Example |
|----------|-------------|---------|
| `DATABASE_URL` | Prisma connection string | `postgresql://user:pw@db:5432/explainer` |
| `NODE_ENV` | Environment | `development` |
| `PORT` | Server port | `3001` |
| `CLIENT_URL` | Allowed CORS origin | `http://localhost:3000` |
| `ANTHROPIC_API_KEY` | **Secret** — Anthropic API key | `sk-ant-...` |
| `ANTHROPIC_MODEL` | Claude model identifier | `claude-sonnet-4-5-20250929` |

**Client**

| Variable | Description | Example |
|----------|-------------|---------|
| `NEXT_PUBLIC_API_URL` | Backend base URL (baked into Next.js build) | `http://localhost:3001` |
| `NODE_ENV` | Environment | `development` |

**Database**

| Variable | Description |
|----------|-------------|
| `DB_USER` | Postgres username |
| `DB_PASSWORD` | Postgres password |
| `DB_NAME` | Database name |

> `DATABASE_URL` must match `DB_USER`, `DB_PASSWORD`, and `DB_NAME`.
