# CI/CD

ExplAIner is deployed to **[Render](https://render.com)** using a Blueprint (`render.yaml` at the project root). Render builds and deploys directly from the `main` branch (region: Frankfurt).

## Deployed Services

| Service | Type | Source |
|---------|------|--------|
| `explainer-server` | Web service (Docker) | `server/Dockerfile.prd` |
| `explainer-client` | Web service (Docker) | `client/Dockerfile.prd` |
| `explainer-postgres` | PostgreSQL DB | Managed by Render (`basic-256mb`) |

---

## Deploy to Render

1. **Create a Render account** at [render.com](https://render.com) (free tier works)
2. **Connect your GitHub repo** in the Render dashboard
3. **Sync the Blueprint** — Render reads `render.yaml` and auto-creates all 3 services
4. **Add the API key manually** — the initial `explainer-server` deployment will fail because `ANTHROPIC_API_KEY` is a secret and not in `render.yaml`:
   - Go to the Render dashboard → click `explainer-server`
   - Navigate to the **Environment** tab
   - Add `ANTHROPIC_API_KEY` with your Anthropic key
   - Save → Render will rebuild and redeploy automatically
5. **Done** — all services are live. 🎂

> **Optional:** Configure a custom domain by following [Render's custom domain guide](https://render.com/docs/custom-domains). The live app uses [explainer-app.de](https://www.explainer-app.de).

---

## Environment Variables on Render

Render injects these variables automatically from `render.yaml` or the linked database:

| Variable | Value |
|----------|-------|
| `DATABASE_URL` | Auto-injected from `explainer-postgres` |
| `NODE_ENV` | `production` |
| `PORT` | `3001` (server) / `3000` (client) |
| `CLIENT_URL` | `https://www.explainer-app.de` |
| `NEXT_PUBLIC_API_URL` | `https://explainer-server.onrender.com` |
| `ANTHROPIC_MODEL` | `claude-sonnet-4-5-20250929` |
| `ANTHROPIC_API_KEY` | ⚠️ Must be added manually in the dashboard |

---

→ For running locally instead, see [Getting Started](GettingStarted).
