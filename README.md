# HisobX

**A retail operations platform for small and medium-sized stores.**

HisobX brings core store workflows into one system: products, inventory, sales, customer debts, cash operations, expenses, reporting, and device sessions.

> **Project status:** Active development. The repository includes a NestJS backend and a React-based PWA client. Some client flows can use Mock Service Worker (MSW) for API routes that are still under development; mock responses should not be treated as completed backend functionality.

## Product areas

- **Store and user management:** store context, employee accounts, roles, and device sessions.
- **Authentication:** JWT-based sessions, OTP-related workflows, and protected API routes.
- **Catalog:** product categories and product management.
- **Inventory:** stock movements and inventory balances.
- **Sales:** sales records and sale items.
- **Customer accounts:** customer records, debts, and debt payments.
- **Cash and expenses:** cash transactions, expense categories, and expense records.
- **Reporting:** operational and financial reports.
- **Notifications:** in-app and Telegram notification modules.

## Architecture

The frontend and backend are separate applications. Their integration contract is an OpenAPI specification generated from the backend's Swagger documentation.

| Path | Responsibility | Main technologies |
| --- | --- | --- |
| `server/` | REST API and business logic | NestJS, TypeScript, Prisma, PostgreSQL, Redis |
| `client/` | Store-facing PWA | React, TypeScript, Vite |
| `docs/swagger.json` | OpenAPI contract snapshot | OpenAPI / Swagger |

### Request flow

```mermaid
flowchart LR
    User[Store user] --> Client[React PWA]
    Client -->|HTTP API / OpenAPI contract| API[NestJS API]
    API --> DB[(PostgreSQL)]
    API --> Cache[(Redis)]
```

## Technology stack

**Backend**
- Node.js and TypeScript
- NestJS 11
- PostgreSQL and Prisma
- Redis
- Swagger / OpenAPI
- JWT, Passport, validation pipes, and role guards

**Frontend**
- React 19, TypeScript, and Vite
- TanStack Query
- React Router
- React Hook Form and Zod
- Tailwind CSS and Radix UI
- i18next
- Vitest and Playwright

## API

The backend applies the global API prefix:

```text
/api/v1
```

When the backend is running, Swagger UI is available at:

```text
http://localhost:3000/api/v1/docs
```

The OpenAPI JSON endpoint is:

```text
http://localhost:3000/api/v1/docs-json
```

## Local development

### Requirements

- Node.js 20 or later
- pnpm
- PostgreSQL
- Redis

### Run the backend

```bash
cd server
cp .env.example .env
pnpm install
```

Configure the database, Redis, authentication, and other required environment variables in `server/.env`, then run:

```bash
pnpm prisma migrate deploy
pnpm start:dev
```

### Run the frontend

In a separate terminal:

```bash
cd client
cp .env.example .env
pnpm install
pnpm dev
```

Configure `VITE_API_URL` and `VITE_PROXY_TARGET` in `client/.env` so the client points to the backend running in your environment.

### API client generation

When backend endpoints change, refresh the OpenAPI snapshot and regenerate the frontend API client:

```bash
cd server
pnpm start:dev
```

In another terminal:

```bash
cd client
pnpm api:fetch
pnpm api:generate
```

Generated API files should not be edited manually.

## Quality checks

Run the available checks from the corresponding application directory:

| Command | Purpose |
| --- | --- |
| `pnpm build` | Production build |
| `pnpm typecheck` | TypeScript checks |
| `pnpm lint` | ESLint |
| `pnpm test` | Unit tests |
| `pnpm e2e` | Playwright end-to-end tests |

## Development notes

- The API is organized by business domains rather than placing all logic in a single module.
- The client consumes the backend through the generated OpenAPI contract.
- MSW can provide mock responses for selected routes while their backend implementation is in progress.
- Environment files should contain local values only. Never commit real credentials, tokens, or production secrets.

## Links

- [Repository](https://github.com/parviz003/HisobX)
- [Backend technical specification](./server/TZ.md)

---

Maintained by [Parviz Xolikov](https://github.com/parviz003).
