# Server

The server is a **NestJS 11** application written in TypeScript, following a one-service-per-use-case pattern.

## Subsystem Decomposition

> 📷 _Placeholder for subsystem decomposition diagram_

---

## Directory Structure

```
server/src/
├── main.ts                 # Bootstrap: Swagger, CORS, ZodValidationPipe, port
├── app.module.ts           # Root module
│
├── common/                 # Cross-cutting concerns: health check, interceptors, logging
├── config/                 # Env var validation (Joi), configuration factory
│
├── domain/
│   ├── didactical-frameworks/  # Bloom's, AVIVA, SOLO definitions
│   └── schemas/                # Zod schemas — single source of truth for types + OpenAPI
│       ├── base/               # Session, Block, InformBlock, PracticeBlock, SummaryBlock
│       ├── dto/                # Request/response DTOs for each endpoint
│       └── llm-parser/         # Schemas for structured LLM output parsing
│
└── modules/
    ├── learning-goals/     # Generate learning goals + easier alternatives
    ├── sessions/           # Session lifecycle: create, navigate, continue, feedback
    ├── blocks/             # Block generation (sequences, summary), chat, answer submission
    └── shared/
        ├── database/       # Prisma repositories (sessions, blocks)
        └── llm/            # Anthropic SDK wrapper, parser, chains, prompts
```

---

## Module Overview

| Module | Responsibility |
|--------|---------------|
| `LearningGoalsModule` | AI-generates 3 learning goals or easier alternatives |
| `SessionsModule` | Session lifecycle: create, navigate, continue logic, feedback |
| `BlocksModule` | Block generation (sequences, summary), chat responses, answer evaluation |
| `LlmModule` (shared) | Anthropic SDK wrapper + Zod-based structured output parser |
| `DatabaseModule` (shared) | Prisma repositories for sessions and blocks |

---

## Basic Request Flow

Every feature follows the same pattern:

```
HTTP Request
    → Controller         (validates input DTO, calls service)
    → Service            (orchestrates business logic, DB ops)
        → Chain          (builds LLM call: selects prompt, calls LLM, parses output)
            → Prompt     (constructs the final prompt string)
            → LlmService (calls Anthropic SDK)
            → LlmParser  (validates structured JSON response against Zod schema, retries on failure)
    → Repository         (Prisma DB access)
    → Response DTO
```

Example — generating a block sequence:
1. `POST /api/sessions/:id/blocks/sequence` hits `BlocksController`
2. Controller calls `GenerateBlockSequenceService`
3. Service detects mode (`INITIAL` vs `SUBSEQUENT`), fetches session, calls `GenerateBlockSequenceChain`
4. Chain builds the prompt (with wrong answers if `SUBSEQUENT`), calls Claude, parses structured output
5. Service persists 1 Inform + 3 Practice blocks atomically, returns the DTOs

---

## LLM Integration

Each use case has its own **chain** and **prompt** file:

```
modules/shared/llm/
├── llm.service.ts      # Anthropic SDK wrapper — callClaude()
├── llm.parser.ts       # Zod-based structured output parser with retry on parse failure
├── chains/             # One chain per LLM use case (orchestrates prompt + call + parse)
└── prompts/            # Corresponding prompt builders
```

LLM use cases:

| Chain | Purpose |
|-------|---------|
| `generate-block-sequence` | Generate 1 Inform + 3 Practice blocks |
| `generate-chat-response` | Answer a student follow-up question in an Inform block |
| `generate-learning-goals` | Suggest 3 learning goals for a topic |
| `generate-easier-learning-goals` | Suggest easier goals when student struggles |
| `generate-session-summary` | Create end-of-session summary |

---

## Schema → Type Flow

Zod schemas in `domain/schemas/` are the single source of truth for types on both sides:

```
server/domain/schemas/*.ts  (Zod schemas)
    ↓  nestjs-zod auto-converts to NestJS DTOs + OpenAPI decorators
@nestjs/swagger  →  /api/docs-json  (OpenAPI JSON spec)
    ↓  client script: npm run generate:api-types
client/src/types/generated/api.types.ts  (auto-generated — do not edit)
    ↓
client/src/types/domain/*.ts  (re-exported as domain types)
```

---

→ For all available endpoints, see [API](<System Architecture/5 - API>). For the database schema, see [Database](<System Architecture/3 - Database>).
