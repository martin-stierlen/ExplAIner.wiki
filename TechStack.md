# Tech Stack

<img src="main.png" width="100" align="right" alt="Owlbert">

## Server

| Technology | Purpose |
|-----------|---------|
| **NestJS 11** | TypeScript framework — modular, scalable backend |
| **Prisma 7** | Type-safe ORM for PostgreSQL |
| **Anthropic Claude** (`claude-sonnet-4-5`) | LLM for content generation |
| **Zod + nestjs-zod** | Schema validation and OpenAPI type generation |
| **@nestjs/swagger** | Auto-generated OpenAPI/Swagger docs |
| **PostgreSQL 16** | Relational database |

## Client

| Technology | Purpose |
|-----------|---------|
| **Next.js 14** (App Router) | React framework with SSR/SSG |
| **TypeScript** | End-to-end type safety |
| **Redux Toolkit + RTK Query** | Global state + API data fetching |
| **Tailwind CSS** | Utility-first styling |
| **Radix UI** | Accessible component primitives |
| **openapi-typescript** | Auto-generates client types from server's OpenAPI spec |

## Infrastructure & Testing

| Technology | Purpose |
|-----------|---------|
| **Docker + Docker Compose** | Containerized dev and production environments |
| **Render** | Cloud deployment platform |
| **Jest** | Unit and integration tests (server) |
| **Playwright** | End-to-end tests |

## Type Safety Chain

One key design decision: types flow automatically from server to client.

```
server/domain/schemas/*.ts  (Zod schemas)
        ↓
@nestjs/swagger  →  /api/docs-json  (OpenAPI JSON)
        ↓
openapi-typescript  (client script: npm run generate:api-types)
        ↓
client/src/types/generated/api.types.ts  (auto-generated, do not edit)
        ↓
client/src/types/domain/*.ts  (re-exported as domain types)
```

---

→ See [Getting Started](GettingStarted) to run the project locally.
