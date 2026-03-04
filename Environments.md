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
3. Create `.env.dev` at the root level and add all required variables (see [Quick Start → Configuration](Quick-Start#configuration)).
4. Start the dev environment:
   ```bash
   docker compose -f docker-compose.dev.yml --env-file .env.dev up --build
   ```

Client available at http://localhost:3000, server at http://localhost:3001, Swagger at http://localhost:3001/api/docs.

**Stop:** `docker compose -f docker-compose.dev.yml down`

---

→ For cloud deployment, see [CI/CD Pipeline](CICD-Pipeline).
