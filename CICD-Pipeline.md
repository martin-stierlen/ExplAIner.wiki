# CI/CD Pipeline

ExplAIner is deployed to **[Render](https://render.com)** — a cloud platform that builds and deploys Docker containers directly from a GitHub branch. No server management needed.

Auto-deploys whenever a PR is merged into `main` (region: Frankfurt).

---

## Workflow: Deploy to Render

1. **Create a Render account** at [render.com](https://render.com) (free tier works)

2. **Connect your GitHub repo** in the Render dashboard

3. **Sync the Blueprint** — Render reads `render.yaml` at the project root and automatically creates 3 services:
   - `explainer-server` (NestJS API)
   - `explainer-client` (Next.js frontend)
   - `explainer-postgres` (managed PostgreSQL database)

4. **Add the API key manually** — the initial `explainer-server` deployment will fail because `ANTHROPIC_API_KEY` is a secret not stored in `render.yaml`:
   - Go to Render dashboard → click on `explainer-server`
   - Navigate to the **Environment** tab
   - Add `ANTHROPIC_API_KEY` (key + value)
   - Save → Render rebuilds and redeploys automatically

5. **Done** — everything works immediately. 🎂

6. **Optional:** Configure a custom domain — follow [Render's custom domain guide](https://render.com/docs/custom-domains).

---

## render.yaml Explained

The `render.yaml` Blueprint at the project root defines all three services declaratively:

```yaml
services:
  - name: explainer-server     # NestJS API
    runtime: docker
    dockerfilePath: ./server/Dockerfile.prd
    envVars:
      - key: DATABASE_URL      # auto-injected from explainer-postgres
        fromDatabase: ...
      - key: ANTHROPIC_MODEL
        value: claude-sonnet-4-5-20250929
      # ANTHROPIC_API_KEY must be added manually (sensitive)

  - name: explainer-client     # Next.js frontend
    runtime: docker
    dockerfilePath: ./client/Dockerfile.prd
    envVars:
      - key: NEXT_PUBLIC_API_URL
        value: https://explainer-server.onrender.com

databases:
  - name: explainer-postgres   # Managed PostgreSQL
    plan: basic-256mb
```

`DATABASE_URL` is auto-injected from the managed database — no manual copy-paste needed. All other non-secret variables are defined in `render.yaml` and applied automatically on every deploy.

---

→ For running locally instead, see [Environments](Environments).
