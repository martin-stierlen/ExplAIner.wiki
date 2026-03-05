> For extending the project, see the [Contributor Guide](<2 - Contributor Guide/2.0 - Overview>).

---

**On this page** — everything you need to get ExplAIner running locally:

- [Installation](#installation) — install Docker, clone the repo, and start the app
- [Configuration](#configuration) — all environment variables explained

---

## Installation

Since Docker is amazing, ExplAIner runs entirely in Docker (also for local development, you will only need to start one docker-compose file Owlbert created for you 🦉) — piece of 🎂 - here is a quick step by step guide:

**Prerequisites:** Install [Docker Desktop](https://www.docker.com/products/docker-desktop/) (includes Docker Compose). Verify:
```bash
docker version
docker compose version
```

**1. Clone the repo**
```bash
git clone https://github.com/martin-stierlen/ExplAIner.git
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

**4. (Optional, but recommended!!) Setup Aliases**

Add the following to your `~/.zshrc` file to avoid typing the full command every time:
```bash
alias dc-dev="docker compose -f docker-compose.dev.yml --env-file .env.dev"
alias dc-prd="docker compose -f docker-compose.prd.yml --env-file .env.prd"
```

Now you can simply use:
```bash
dc-dev up --build   # start dev with fresh build
dc-dev up           # start dev
dc-dev down         # stop dev
(same for prd)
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











# Environments

ExplAIner has two local Docker environments — a development environment with hot-reload and a production environment that mirrors the Render deployment.

## Docker Compose Overview

| | `docker-compose.dev.yml` | `docker-compose.prd.yml` |
|-|--------------------------|--------------------------|
| **Purpose** | Local development | Mirror production locally |
| **Hot-reload** | ✅ Source code mounted as volumes | ❌ Self-contained images |
| **Client port** | 3000 | 4000 |
| **Server port** | 3001 | 4001 |
| **DB port** | 5432 | 5433 *(avoids dev conflict)* |
| **Network** | `explainer-network-dev` | `explainer-network-prd` |

---

## Workflow: Run Locally with Docker

**Prerequisites:** Install [Docker Desktop](https://www.docker.com/products/docker-desktop/).
Verify installation:
```bash
docker version
docker compose version
```

**Steps:**

1. Clone the repo:
   ```bash
   git clone <your-repo-url>
   ```
2. Navigate into the project:
   ```bash
   cd ExplAIner/
   ```
3. Create `.env.dev` at the root level and add all required variables (see [Quick Start → Configuration](<Quick Start#configuration>)).
4. Start the dev environment:
   ```bash
   docker compose -f docker-compose.dev.yml --env-file .env.dev up --build
   ```

Client available at http://localhost:3000, server at http://localhost:3001, Swagger at http://localhost:3001/api/docs.

**Stop:** `docker compose -f docker-compose.dev.yml down`

---

