# Spec 001: Multi-Tenant Field CRM and Offline Outbox

Status: accepted
Verification: `npm run build`, `npm run test -w server`

## Requirements

- **AC-001.1** Authentication uses `scrypt` password hashes and opaque `httpOnly` session cookies; cross-organization resource requests return `404`.
- **AC-001.2** Job pipeline transitions follow the state machine declared in `shared/`.
- **AC-001.3** Stripe and Twilio webhook handlers validate request signatures and ignore replayed event IDs.
- **AC-001.4** Client writes taken offline queue in the local sync outbox and replay when online.
- **AC-001.5** Follow-up SMS drafting defaults to a deterministic mock seam when no LLM key is set.
