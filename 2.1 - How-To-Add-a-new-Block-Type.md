
# Contributor Guide

## Example Contribution: Add a New Block Type

The following walks through every step needed to add a new block type (e.g. `Video`, `Flashcard`, ...) to the project.

---

### Server

**Step 1 — Create the block schema**

Create a new file `<name>-block.schema.ts` in:
```
server/src/domain/schemas/base/blocks/
```
It must extend `BaseBlockSchema`, just like the existing block schemas (`inform-block.schema.ts`, `practice-block.schema.ts`, `summary-block.schema.ts`).

```typescript
// Example: video-block.schema.ts
import { z } from 'zod';
import { BaseBlockSchema } from './base-block.schema';

export const VideoBlockSchema = BaseBlockSchema.extend({
  type: z.literal('Video'),
  videoUrl: z.string().url(),
  // ... add fields
});
```

**Step 2 — Create the database table**

Add a new Prisma model in `server/prisma/schema.prisma` that relates to the `blocks` table — the same pattern as `InformBlock`, `PracticeBlock`, `SummaryBlock` (1-to-1 with cascade delete via `blockId`).

**Step 3 — Add the generation logic**

*Option A — Extend the existing block-sequence flow* (if the new block fits inside the 1 Inform + N Practice pattern):

1. Service: `server/src/modules/blocks/services/generate-block-sequence.service.ts`
2. Chain: `server/src/modules/shared/llm/chains/generate-block-sequence.chain.ts`
3. Prompt: `server/src/modules/shared/llm/prompts/generate-block-sequence.prompt.ts`

*Option B — Create a new flow* (if the block needs its own endpoint):

Create a new endpoint + controller + service + chain + prompt, following the same structure as the existing block services.

---

### Client

**Step 1 — Regenerate API types**

After any server schema change, regenerate the client types (server must be running):
```bash
cd client && npm run generate:api-types
```
This updates `src/types/generated/api.types.ts` to reflect the new block type.

**Step 2 — Add RTK Query endpoint** *(only if a new endpoint was created in Option B)*

Add the corresponding RTK Query definition in:
```
client/src/store/api/blocksApi.ts
```
Follow the existing pattern — each endpoint is a `builder.query` or `builder.mutation` with request/response types and cache tags.

**Step 3 — Create the block component**

Create a new folder and component in:
```
client/src/components/blocks/<Name>Block/
```
Add a `<Name>Block.tsx` file as the main component. Split into multiple files if the block becomes complex (see `InformBlock/` for an example of a well-split component).
