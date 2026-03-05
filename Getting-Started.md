> For extending the project, see the [Contributor Guide](<2.0 - Overview>).

---

**On this page** - everything you need to get ExplAIner running locally:

- [Installation](#installation) - install Docker, clone the repo, and start the app
- [Configuration](#configuration) - all environment variables explained

---

## Installation

Since Docker is amazing, ExplAIner runs entirely in Docker.
Owlbert 🦉 created two local Docker environments - one "dev" environment with hot-reload for local development, and one "prd" environment to verify locally everything works before deploying to production.
Everything is set-up, you will only need to start one docker-compose file to start either the "dev" or "prd" environment - piece of 🎂!
Here is a quick step by step guide: 

**Prerequisites:** Install [Docker Desktop](https://www.docker.com/products/docker-desktop/) and verify installation:
```bash
docker version
docker compose version
```

**Steps:**

1. Clone the repo:
   ```bash
   git clone https://github.com/martin-stierlen/ExplAIner.git
   ```
2. Navigate into the project:
   ```bash
   cd ExplAIner/
   ```
3. Configure env files
   - Create file `.env.dev` in root folder
   - Copy&Paste content of `.env.dev.example` into `.env.dev` and add all required variables
   - Create file `.env.prd` in root folder
   - Copy&Paste content of `.env.prd.example` into `.env.prd` and add all required variables
4. Start/Stop the dev environment for local development:
   ```bash
   docker compose -f docker-compose.dev.yml --env-file .env.dev up --build
   docker compose -f docker-compose.dev.yml down
   ```
   Start/Stop the prd environment for verify everything works before deploying: 
   ```bash
   docker compose -f docker-compose.prd.yml --env-file .env.prd up --build
   docker compose -f docker-compose.prd.yml down
   ```
5. (Optional, but recommended!) Setup Aliases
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

**Summary**
| | `docker-compose.dev.yml` | `docker-compose.prd.yml` |
|-|--------------------------|--------------------------|
| **Purpose** | Local development | Mirror production locally |
| **Hot-reload** | ✅ Source code mounted as volumes | ❌ Self-contained images |
| **Client port** | 3000 | 4000 |
| **Server port** | 3001 | 4001 |
| **DB port** | 5432 | 5433 |
| **Network** | `explainer-network-dev` | `explainer-network-prd` |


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