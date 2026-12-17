# FieldCRM

Offline-first mini-CRM for home-service businesses. Includes multi-tenant authentication, a jobs kanban pipeline, customer records, AI-drafted SMS follow-ups, revenue analytics, verified Stripe/Twilio webhooks, and a durable offline outbox so field technicians keep working without signal.

- Live demo: https://fieldcrm-60xk.onrender.com (demo account: `luis@blueridge.example` / `Demo1234!`; free tier sleeps after 15 min idle)
- Walkthrough video: `demo/demo-kanban.webm`
- Screenshots: `screenshots/` (desktop `1440px` and responsive `390px`/`768px`)

All seeded data belongs to a fictional company (Blue Ridge Window Cleaning, Denver CO).

## Running locally

```bash
docker compose up -d            # PostgreSQL 16
npm ci && npm run build
npm run seed -w server          # demo org, users, jobs
npm run dev:server              # :8100 API
npm run dev:web                 # :5174 web app
```

## Architecture

| Layer | Implementation |
|---|---|
| Web | React 18, TypeScript, Vite, Tailwind CSS v4 |
| API | Node 22, Express 5, TypeScript |
| Storage | PostgreSQL 16 + Drizzle ORM (`DATABASE_URL`, Neon-compatible) |
| Auth | `scrypt` password hashing, opaque `httpOnly` cookies, strict per-org isolation |
| AI drafting | OpenAI-compatible seam, deterministic mock by default (`docs/PROVIDERS.md`) |
| Webhooks | Stripe and Twilio signature verification + idempotency |
| Mobile shell | Capacitor configuration (`docs/MOBILE.md`) |

Specifications live in [specs/001-offline-crm-and-auth.md](specs/001-offline-crm-and-auth.md) and invariants in [docs/constitution.md](docs/constitution.md).

## Verification

```bash
npm run build
npm run test -w server
python scripts/check_secrets.py
```

## Known limits

- Rate limiting is in-memory for single-process deployment (use Redis sliding windows for multi-node).
- Dispatcher screens refresh on poll/action rather than over WebSockets.
- Stripe and Twilio integrations are verified webhook handlers with fixtures (no live billing or SMS).
- Capacitor shell is configured; native iOS/Android builds are untested.

## Repository layout

```text
specs/        behavior specification (001)
server/       Express API, Drizzle schema, migrations, Vitest suite (32 tests)
web/          React console (kanban, customers, follow-ups, stats, sync drawer)
shared/       job state machine, roles, shared API types
docs/         constitution, traceability, API, architecture, security, deploy notes
scripts/      secret scanner
```

MIT License. See [LICENSE](LICENSE).
