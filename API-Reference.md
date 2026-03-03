# API Reference

The server exposes a full **Swagger / OpenAPI** UI — the primary reference for all endpoints.

| Environment | Swagger UI | OpenAPI JSON |
|-------------|-----------|--------------|
| Local dev | http://localhost:3001/api/docs | http://localhost:3001/api/docs-json |
| Production | https://explainer-server.onrender.com/api/docs | https://explainer-server.onrender.com/api/docs-json |

All routes are prefixed with `/api`.

---

## Endpoint Overview

### Health
| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/health` | Health check |

### Learning Goals
| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/api/learning-goals` | Generate 3 learning goals (AI) from topic + optional prior knowledge |
| `POST` | `/api/learning-goals/easier` | Generate easier goals based on a previous session's context |

### Sessions
| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/api/sessions` | Create a new session |
| `GET` | `/api/sessions/:sessionId` | Get full session with all blocks (for client rehydration) |
| `DELETE` | `/api/sessions/:sessionId` | Delete session (cascades to blocks) |
| `PATCH` | `/api/sessions/:sessionId/current-block-index` | Update current block index + mark block as viewed |
| `POST` | `/api/sessions/:sessionId/continue` | Decide next action: `navigate \| next-sequence \| summary \| prompt-user` |
| `PUT` | `/api/sessions/:sessionId/feedback` | Submit 1–5 star rating |

### Blocks
| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/api/sessions/:sessionId/blocks/sequence` | Generate next block sequence (1 Inform + 3 Practice) |
| `POST` | `/api/sessions/:sessionId/blocks/summary` | Generate summary block |
| `GET` | `/api/sessions/:sessionId/blocks/:orderIndex` | Get a single block by order index |
| `POST` | `/api/sessions/:sessionId/blocks/:orderIndex/messages` | Send follow-up question → get Owlbert AI response |
| `PUT` | `/api/sessions/:sessionId/blocks/:orderIndex/student-answer` | Submit practice block answer |

---

## Client API Integration

The client uses **RTK Query** for all API calls. The API types are auto-generated from the OpenAPI spec:

```bash
# Regenerate types (server must be running)
cd client && npm run generate:api-types
```

This updates `client/src/types/generated/api.types.ts`. See [Client Architecture](Client-Architecture) for details.

---

→ For the database models behind these endpoints, see [PostgreSQL Database](PostgreSQLDatabase).
