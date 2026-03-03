# Client Architecture

The client is a **Next.js 14** application (App Router) written in TypeScript.

## Subsystem Decomposition

> 📷 _Placeholder for subsystem decomposition diagram_

---

## Directory Structure

```
client/src/
├── app/                    # Next.js App Router pages
│   ├── (landing)/          # Landing page — topic + prior knowledge input
│   ├── learning-goal/      # Learning goal selection
│   ├── session/[sessionId] # Main session view (block rendering + navigation)
│   └── impressum/          # Legal notice
│
├── components/
│   ├── blocks/
│   │   ├── InformBlock/    # Explanation content + follow-up chat
│   │   ├── PracticeBlock/  # Multiple-choice questions + feedback
│   │   └── SummaryBlock/   # Session recap, stats, rating
│   ├── learning-goals/     # Goal selection cards
│   ├── learning-topic/     # Topic + prior knowledge input fields
│   ├── session/            # Block navigation + dialogs (end session, easier goal)
│   └── shared/             # Navbar, Toast, LoadingScreen
│
├── store/                  # Redux Toolkit
│   ├── api/                # RTK Query endpoints (sessions, blocks, learningGoals)
│   ├── slices/             # sessionSlice, uiSlice
│   └── middleware/         # Logging middleware
│
├── types/
│   ├── domain/             # Hand-written domain types + enums
│   └── generated/          # Auto-generated from OpenAPI (do not edit)
│
└── styles/
    ├── globals.css         # Tailwind base, custom utilities
    ├── themes.css          # CSS variables (colors, dark/light theme)
    └── fonts.ts
```

## State Management

Redux Toolkit manages two slices:

| Slice | Contents |
|-------|---------|
| `sessionSlice` | `topic`, `priorKnowledge`, `learningGoals`, `sessionId`, `currentBlockIndex`, `highestAlreadyViewedBlockIndex` |
| `uiSlice` | `toasts[]` |

All server communication goes through **RTK Query** (defined in `store/api/`). Cache tags (`Session`, `Block`) handle automatic invalidation.

## Type Generation

Client types are auto-generated from the server's OpenAPI spec:
```bash
npm run generate:api-types   # server must be running on :3001
```
See the [API Reference](API-Reference) for the OpenAPI endpoint.

---

→ For the backend counterpart, see [Server Architecture](Server-Architecture).
