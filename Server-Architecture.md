# Server Architecture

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
├── common/                 # Cross-cutting: health check, interceptors, decorators, utils
├── config/                 # Env var validation (Joi), configuration factory
│
├── domain/
│   ├── didactical-frameworks/  # Bloom's, AVIVA, SOLO definitions
│   └── schemas/                # Zod schemas (single source of truth for types + OpenAPI)
│       ├── base/               # Session, Block, InformBlock, PracticeBlock, SummaryBlock
│       ├── dto/                # Request/response DTOs for each endpoint
│       └── llm-parser/         # Schemas for structured LLM output parsing
│
└── modules/
    ├── learning-goals/     # Generate learning goals + easier alternatives
    ├── sessions/           # Create, get, delete, continue, feedback
    ├── blocks/             # Generate sequences, summary, chat, answer submission
    └── shared/
        ├── database/       # Prisma repositories (sessions, blocks)
        └── llm/            # Anthropic SDK wrapper, parser, chains, prompts
```

## Module Overview

| Module | Responsibility |
|--------|---------------|
| `LearningGoalsModule` | AI-generates 3 learning goals or easier alternatives |
| `SessionsModule` | Session lifecycle: create, navigate, continue logic, feedback |
| `BlocksModule` | Block generation (sequences, summary), chat responses, answer evaluation |
| `LlmModule` (shared) | Anthropic SDK wrapper + Zod-based structured output parser |
| `DatabaseModule` (shared) | Prisma repositories for sessions and blocks |

## LLM Integration

Each use case has a dedicated **chain** and **prompt**:

```
modules/shared/llm/
├── llm.service.ts          # callClaude() + createParser()
├── llm.parser.ts           # Zod-based structured output parser with retry
├── chains/                 # One chain per LLM use case
└── prompts/                # Corresponding prompt builders
```

The `LlmParser` validates structured JSON responses from Claude against Zod schemas, with automatic retry on parse failure.

## Schema → Type Flow

Zod schemas in `domain/schemas/` are the single source of truth:
- `nestjs-zod` converts them to NestJS DTOs + OpenAPI decorators automatically
- The client generates TypeScript types from the resulting OpenAPI spec

---

→ For the database models, see [PostgreSQL Database](PostgreSQLDatabase). For the full endpoint list, see [API Reference](API-Reference).
