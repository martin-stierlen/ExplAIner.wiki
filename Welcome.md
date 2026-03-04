<img src="waving.png" width="130" align="right" alt="Owlbert waving">

# Welcome to the ExplAIner Wiki 🦉

Welcome! This wiki documents everything you need to understand, run, and extend the ExplAIner project.

🌐 **Live app**: [explainer-app.de](https://www.explainer-app.de)

---

## Problem

Traditional digital learning tools offer static content — the same explanation, the same exercises, for every student regardless of what they already know or where they struggle. There is no targeted feedback loop, no adaptation to individual performance, and no pedagogically grounded progression. Students either coast through material they already know or get stuck without meaningful guidance.

---

## Solution

ExplAIner is an LLM-powered adaptive learning assistant that conducts personalized learning sessions grounded in established pedagogical frameworks. It generates content dynamically, adapts the learning path based on student performance, and guides the student from prior knowledge activation through structured inform-practice cycles to a final assessment.

### Session Flow

1. **Setup** — Student enters a topic + optional prior knowledge keywords. ExplAIner generates 3 learning goals at different Bloom's Taxonomy levels. Student picks one or writes a custom goal.
2. **Block Sequences** — Each cycle consists of:
   - **1 Inform block**: Structured explanation + interactive chat for follow-up questions
   - **3 Practice blocks**: Progressive multiple-choice questions designed using SOLO Taxonomy
3. **Adaptive Progression**:
   - All 3 practice questions correct → session ends with summary block
   - 1+ mistakes → new block sequence; the next Inform block addresses the specific misconceptions
   - After 2 failed sequences → student can switch to an easier learning goal
4. **Summary** — Recap of learned concepts, performance stats and connection to the achieved learning goal.

### Pedagogical Foundation

| Framework | Role in ExplAIner |
|-----------|------------------|
| **Bloom's Taxonomy** | Structures learning goals from basic recall (`Remember`) to higher-order thinking (`Create`) |
| **AVIVA Model** | 5-stage didactical model: Arrive → Prior Knowledge → **Inform** → **Practice** → Assess |
| **SOLO Taxonomy** | Orders practice questions from isolated facts (`Unistructural`) to integrated knowledge (`ExtendedAbstract`) |

---

## Wiki Pages

| Page | Description |
|------|-------------|
| [Quick Start](Quick-Start) | Installation and configuration |
| [Tech Stack](Tech-Stack) | Frameworks, libraries and tools |
| **System Architecture** | |
| → [System Architecture](System-Architecture) | Subsystem decomposition overview |
| → [Database](Database) | PostgreSQL schema and models |
| → [Server](Server) | Backend modules, services, LLM integration |
| → [API](API) | REST API endpoints (Swagger) |
| → [Client](Client) | Frontend structure and state management |
| **Infrastructure** | |
| → [Infrastructure](Infrastructure) | Docker environments and deployment |
| → [Environments](Environments) | Local development with Docker |
| → [CI/CD Pipeline](CICD-Pipeline) | Deployment with Render |
| [Contributor Guide](Contributor-Guide) | How to extend the project |
