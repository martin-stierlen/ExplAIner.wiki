# System Architecture

This section documents the architecture of ExplAIner across all subsystems.

## Tech Stack

### Server

**Node.js**
JavaScript runtime for server-side execution.

**NestJS** using **TypeScript**
Web application framework for Node.js. Handles the server-side API (endpoints, HTTP requests, routing, dependency injection, ...).

**Prisma** (v7.2.0)
ORM (Object-Relational Mapping) for type-safe database access.

**PostgreSQL**
Relational database.

---

### Client

**Next.js** (v14, stable) using **TypeScript**
React framework.

**App Router**
Latest and recommended routing strategy, using the `app/` directory. File-system based router — URLs map directly to the folder structure.

**Radix UI + Tailwind CSS**
Radix UI for accessible component primitives. Tailwind CSS for utility-first styling.

**Redux Toolkit**
Persistent state management across the application.

**RTK Query**
Handles client-side API — data fetching and caching. Included in Redux Toolkit. See [Client](<System Architecture/6 - Client>) for details.

---

### CI/CD

**GitHub**
Version control.

**Docker (Compose)**
Containerisation for local dev and production environments.

**Render**
Deployment platform. See [CI/CD Pipeline](<Contributor Guide/4 - How-To-Deploy-to-Render>).

---

### Documentation

**OpenAPI / Swagger UI**
API specification and interactive documentation. Auto-generated from server Zod schemas via `@nestjs/swagger`.
See [API](<System Architecture/5 - API>) for links.

---

## Subsystem Decomposition

> 📷 _Placeholder for subsystem decomposition diagram_
