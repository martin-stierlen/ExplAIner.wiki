# PostgreSQL Database

ExplAIner uses **PostgreSQL 16** accessed via **Prisma 7**. The schema is defined in `server/prisma/schema.prisma`.

There is one migration: `20260219120000_init_explainer_schema`.

---

## Enums

| Enum | Values |
|------|--------|
| `BloomsLevel` | `Remember`, `Understand`, `Apply`, `Analyze`, `Evaluate`, `Create` |
| `BlockType` | `Inform`, `Practice`, `Summary` |
| `MessageSender` | `User`, `Owlbert` |
| `SoloLevel` | `Unistructural`, `Multistructural`, `Relational`, `ExtendedAbstract` |

---

## Models

### `Session` → table `sessions`

| Column | Type | Notes |
|--------|------|-------|
| `id` | UUID PK | auto-generated |
| `topic` | String | learning topic entered by student |
| `learningGoal` | String | selected goal |
| `learningGoalBloomsLevel` | `BloomsLevel` | Bloom's level of the goal |
| `priorKnowledge` | String? | optional keywords |
| `totalBlocks` | Int | `>= 1` |
| `currentBlockIndex` | Int | `>= 0`, `< totalBlocks` |
| `userFeedback` | Int? | `1–5` star rating, set at end |
| `startedAt` | DateTime | auto `now()` |
| `completedAt` | DateTime? | set when session ends |

### `Block` → table `blocks`

| Column | Type | Notes |
|--------|------|-------|
| `id` | UUID PK | |
| `sessionId` | UUID FK → `sessions` | CASCADE delete |
| `orderIndex` | Int | `>= 0` |
| `alreadyViewed` | Boolean | default `false` |
| `type` | `BlockType` | discriminates the sub-type below |

Each block has exactly one sub-type row (1-to-1):

### `InformBlock` → table `inform_blocks`

| Column | Type | Notes |
|--------|------|-------|
| `blockId` | UUID PK/FK → `blocks` | CASCADE delete |
| `messages` | `InformBlockMessage[]` | ordered chat history |

### `InformBlockMessage` → table `inform_block_messages`

| Column | Type | Notes |
|--------|------|-------|
| `id` | UUID PK | |
| `informBlockId` | UUID FK | CASCADE delete |
| `message` | String | |
| `sender` | `MessageSender` | `User` or `Owlbert` |
| `timestamp` | DateTime | auto `now()` |

### `PracticeBlock` → table `practice_blocks`

| Column | Type | Notes |
|--------|------|-------|
| `blockId` | UUID PK/FK → `blocks` | CASCADE delete |
| `soloLevel` | `SoloLevel` | SOLO difficulty level |
| `question` | String | multiple-choice question |
| `answerOptions` | String[] | **exactly 4** options |
| `correctAnswerOptionIndices` | Int[] | subset of `[0,1,2,3]`, min 1 |
| `studentAnswerOptionIndices` | Int[] | subset of `[0,1,2,3]` |
| `studentAnswerIsCorrect` | Boolean? | set after submission |

### `SummaryBlock` → table `summary_blocks`

| Column | Type | Notes |
|--------|------|-------|
| `blockId` | UUID PK/FK → `blocks` | CASCADE delete |
| `sessionSummary` | String | AI-generated session recap |

---

## Key Constraints

- `sessions.user_feedback` must be `NULL` or between `1` and `5`
- `practice_blocks.answer_options` must have exactly **4** elements
- `correct_answer_option_indices` must be a subset of `[0,1,2,3]` with at least 1 element
- All block sub-types are linked via `blockId` with `CASCADE` delete — deleting a session removes all related data

---

→ For how the server accesses this schema, see [Server Architecture](Server-Architecture).
