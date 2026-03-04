# Client

The client is a **Next.js 14** (App Router) application written in TypeScript.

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
├── store/                  # Redux Toolkit (see State Management below)
│   ├── api/                # RTK Query endpoints (sessions, blocks, learningGoals)
│   ├── slices/             # sessionSlice, uiSlice
│   └── middleware/         # Logging middleware
│
├── types/
│   ├── domain/             # Hand-written domain types + enums
│   └── generated/          # Auto-generated from OpenAPI (do not edit)
│
└── styles/
    ├── globals.css         # Tailwind base + custom utilities
    ├── themes.css          # CSS variables (colors, dark/light theme)
    └── fonts.ts
```

---

## State Management

### Overview

ExplAIner uses three interconnected libraries for state:

| Library | Role |
|---------|------|
| **Redux** | Core store — holds the entire application state tree |
| **Redux Toolkit (RTK)** | Official toolset that simplifies Redux (less boilerplate, best practices) |
| **RTK Query** | Data fetching and caching add-on included in RTK — handles all server communication |
| **react-redux** | Bridge between the Redux store and React/Next.js components |

### Definitions

**Redux** = `store` + `reducers` + `actions`
- **store** — centralised state container that holds your entire application state tree
- **reducers** — specify how state changes in response to actions (pure functions)
- **actions** — trigger state changes (plain objects)

**Redux Toolkit (RTK)** = `store` + `slices` *(slices replace manual reducer/action writing)*
- **RTK slices** — simplified way to define reducers + actions in one file using `createSlice()`

**RTK Query** = `API endpoints` + auto-generated hooks for data fetching
- **RTK Query hooks** — handle data fetching, caching and state management without manual reducer/action code

**react-redux** = `Provider` + hooks to connect Redux to React
- **Provider** — React component that wraps the app to give all components access to the Redux store
- **useSelector(selector)** — extracts data from the store and subscribes to updates
- **useDispatch()** — returns the store's `dispatch` function to trigger actions from components

**Custom TypeScript hooks** (in `store/hooks.ts`):
- **`useAppSelector()`** — type-safe `useSelector` pre-configured with `RootState`
- **`useAppDispatch()`** — type-safe `useDispatch` pre-configured with `AppDispatch` (including thunk support)

### Basic Flow

```
1. Configure store (store.ts)
2. Wrap app with <Provider> (ReduxProvider.tsx)
3. Define slices for local state  OR  RTK Query endpoints for server data
4. Components dispatch actions  OR  use auto-generated RTK Query hooks
5. State updates → UI re-renders
```

### Slices

| Slice | Contents |
|-------|---------|
| `sessionSlice` | `topic`, `priorKnowledge`, `learningGoals`, `sessionId`, `currentBlockIndex`, `highestAlreadyViewedBlockIndex` |
| `uiSlice` | `toasts[]` |

### RTK Query Cache Tags

| Tag | Invalidated by |
|-----|---------------|
| `Session` | `createSession`, `submitFeedback`, `generateBlockSequence`, `generateSummaryBlock` |
| `Block` | `generateChatResponse`, `submitAnswer` |

---

## UI Screenshots

> 📷 _Placeholder for UI screenshots_

---

→ For the API endpoints the client calls, see [API](API). For how types are shared with the server, see [Server](Server).
