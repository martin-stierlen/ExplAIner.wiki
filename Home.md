# Welcome to ExplAIner 🦉

_Uuu whooo, Uuu whoooooo... Ah wait, Owlbert is talking to Owlberta again...🦉🦉 He will be back right away - in the meantime, feel free to browse through the official ExplAIner WIKI 📚 Here you will find everything you need to understand what ExplAIner is about, how it is designed and where to start, should you want to contribute! :)_

_Owlbert 🦉 put his heart into these pages and worked very hard to create the best WIKI possible! ❤️ So what are we waiting for - let's get started!_

_**The best way to get started is to check out the App yourself** - simply click [here](https://www.explainer-app.de/) and have fun!_

---

## The Problem

Traditional digital learning tools offer static content — the same explanation, the same exercises, for every student regardless of what they already know or where they struggle. There is no targeted feedback loop, no adaptation to individual performance, and no pedagogically grounded progression. Students either coast through material they already know or get stuck without meaningful guidance.

---

## The Solution

ExplAIner is an LLM-powered adaptive learning assistant that conducts personalized learning sessions grounded in established pedagogical frameworks. It generates content dynamically, adapts the learning path based on student performance, and guides the student from prior knowledge activation through structured inform-practice cycles to a final assessment.

### How ExplAIner Works (Session Flow)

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
| → [Environments](Environments) | Local development with Docker |
| → [CI/CD Pipeline](CICD-Pipeline) | Deployment with Render |
| [How To: Add a new Block Type](How-To-Add-a-new-Block-Type) | Example contribution walkthrough |
