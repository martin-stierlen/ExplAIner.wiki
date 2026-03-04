# CI/CD Pipeline

ExplAIner is deployed to **[Render](https://render.com)** — a cloud platform that builds and deploys Docker containers directly from a GitHub branch. No server management needed.

Auto-deploys whenever a PR is merged into `main`.

---

## How To: Setup your own CI/CD Pipeline using Render
1. **Create a Render account** at [render.com](https://render.com) (free tier works)

2. **Connect your GitHub repo** in the Render dashboard

3. **Sync the Blueprint** — Render reads `render.yaml` at the project root and automatically creates 3 services:
   - `explainer-server`
   - `explainer-client`
   - `explainer-postgres`

4. **Add the API key manually** — the initial `explainer-server` deployment will fail because `ANTHROPIC_API_KEY` is a secret not stored in `render.yaml`:
   - Go to Render dashboard → click on `explainer-server`
   - Navigate to the **Environment** tab
   - Add `ANTHROPIC_API_KEY` (key + value)
   - Save → Render rebuilds and redeploys automatically

5. **Done** — everything works immediately. 🎂

6. **Optional - Custom DNS:** If you want to configure a custom domain, simply follow [Render's custom domain guide](https://render.com/docs/custom-domains).

---

