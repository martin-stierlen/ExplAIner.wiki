# Getting Started

## Installation

ExplAIner runs entirely in Docker — no local Node.js or Postgres setup required.

**Prerequisites:** Install [Docker Desktop](https://www.docker.com/products/docker-desktop/) (includes Docker Compose). Verify with:
```bash
docker version
docker compose version
```

### 1. Clone the repo
```bash
git clone <your-repo-url>
cd ExplAIner/
```

### 2. Create your `.env` file

Create `.env.dev` at the project root (see [Configuration](#configuration) below for all variables).

### 3. Start

There are two local environments:

**Development** — hot-reload, source code mounted as volumes:
```bash
docker compose -f docker-compose.dev.yml --env-file .env.dev up --build
```

**Production** — self-contained images, mirrors the Render deployment:
```bash
docker compose -f docker-compose.prd.yml --env-file .env.prd up --build
```

| Environment | Client | Server | Database |
|-------------|--------|--------|----------|
| Development | http://localhost:3000 | http://localhost:3001 | localhost:5432 |
| Production  | http://localhost:4000 | http://localhost:4001 | localhost:5433 |

> **Tip:** Add shell aliases to `~/.zshrc` for convenience:
> ```bash
> alias dc-dev="docker compose -f docker-compose.dev.yml --env-file .env.dev"
> alias dc-prd="docker compose -f docker-compose.prd.yml --env-file .env.prd"
> ```
> Then use `dc-dev up --build`, `dc-dev down`, `dc-prd logs -f`, etc.

**Stop:**
```bash
docker compose -f docker-compose.dev.yml down
```

---

## Configuration

### Server environment variables

| Variable | Description | Example |
|----------|-------------|---------|
| `DATABASE_URL` | Prisma connection string | `postgresql://user:pw@db:5432/explainer` |
| `NODE_ENV` | Environment | `development` |
| `PORT` | Server port | `3001` |
| `CLIENT_URL` | Allowed CORS origin | `http://localhost:3000` |
| `ANTHROPIC_API_KEY` | **Secret** — Anthropic API key | `sk-ant-...` |
| `ANTHROPIC_MODEL` | Claude model identifier | `claude-sonnet-4-5-20250929` |

### Client environment variables

| Variable | Description | Example |
|----------|-------------|---------|
| `NEXT_PUBLIC_API_URL` | Backend base URL (baked into Next.js build) | `http://localhost:3001` |
| `NODE_ENV` | Environment | `development` |

### Docker Postgres variables

| Variable | Description |
|----------|-------------|
| `DB_USER` | Postgres username |
| `DB_PASSWORD` | Postgres password |
| `DB_NAME` | Database name |

> The `DATABASE_URL` must match `DB_USER`, `DB_PASSWORD`, and `DB_NAME`.

---

→ For cloud deployment, see [CI/CD](CICD). For the full API, see [API Reference](API-Reference).
