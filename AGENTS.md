# AGENTS.md

Working agreement for contributors and coding assistants.

## Workflow

1. Behavior changes start in `specs/`.
2. Add or update Vitest coverage in `server/` before or alongside implementation.
3. Keep `shared/` as the single source of truth for job states, roles, and API types.
4. Keep `docs/traceability.md` and `README.md` aligned with verified commands.

## Invariants

- Every tenant query is scoped by authenticated organization; cross-org access returns `404`.
- Passwords use `scrypt` and sessions use `httpOnly` opaque cookies.
- Stripe and Twilio webhooks verify signatures and enforce idempotency before state changes.
- Offline client writes queue durably in the outbox and replay in order when connectivity returns.
- No secrets in tracked files. `scripts/check_secrets.py` runs in CI.

## Verification

```text
npm ci
npm run build
npm run test -w server
python scripts/check_secrets.py
```
