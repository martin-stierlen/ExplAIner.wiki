<img src="waving.png" width="130" align="right" alt="Owlbert waving">

# ExplAIner Wiki 🦉

Welcome to the ExplAIner wiki!

ExplAIner is an LLM-based adaptive learning assistant grounded in three pedagogical frameworks: **Bloom's Taxonomy**, the **AVIVA Model**, and **SOLO Taxonomy**. It guides students through personalized learning sessions using an inform-practice cycle that adapts based on performance.

🌐 **Live app**: [explainer-app.de](https://www.explainer-app.de)

---

## Wiki Pages

| Page | What you'll find |
|------|-----------------|
| [Tech Stack](TechStack) | Frameworks, libraries and tools used |
| [Getting Started](GettingStarted) | How to run locally + environment configuration |
| [API Reference](API-Reference) | REST API endpoints (Swagger) |
| [Client Architecture](Client-Architecture) | Frontend structure, pages and state management |
| [Server Architecture](Server-Architecture) | Backend modules, services and LLM integration |
| [PostgreSQL Database](PostgreSQLDatabase) | Database schema and models |
| [CI/CD](CICD) | Deployment pipeline with Render |

---

## How ExplAIner Works

### Session Flow

1. **Setup** — Student enters a topic + optional prior knowledge; ExplAIner generates 3 learning goals at different Bloom's levels; student picks one (or writes a custom goal).
2. **Block Sequences** — Each cycle: **1 Inform block** (explanation + chat) + **3 Practice blocks** (progressive multiple-choice via SOLO Taxonomy).
3. **Adaptive Progression**:
   - All 3 practice questions correct → session ends with summary
   - 1+ mistakes → new block sequence; next Inform block addresses misconceptions
   - After 2 failed sequences → option to switch to an easier learning goal
4. **Summary** — Recap of concepts, performance stats and learning goal achievement.

### Pedagogical Foundation

- **Bloom's Taxonomy** — Structures learning goals from basic recall to higher-order thinking
- **AVIVA Model** — 5-stage model: Arrive → Prior Knowledge → Inform → Practice → Assess
- **SOLO Taxonomy** — Progressively builds understanding from isolated facts to integrated knowledge
