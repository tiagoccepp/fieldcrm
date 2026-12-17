# Constitution

1. **Multi-tenant isolation by default.** Every query scopes records to the authenticated user's organization; cross-tenant lookups return `404`.
2. **Offline mutations do not vanish.** Field writes persist to an offline outbox and sync with backoff when connectivity returns.
3. **Verified external boundaries.** Inbound Stripe and Twilio webhooks verify cryptographic signatures and deduplicate deliveries before mutating state.
4. **Shared contracts.** Status transitions, roles, and API payloads live once in `shared/` and are consumed by both `server/` and `web/`.
5. **Keyless testability.** AI follow-up drafting uses a mock seam unless `OPENAI_API_KEY` is configured.
