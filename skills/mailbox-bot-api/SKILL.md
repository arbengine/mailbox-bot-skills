---
name: mailbox-bot-api
description: Integrate mailbox.bot postal mail sending, physical inbound mail reads, Sandbox testing, and HMAC-SHA256 webhook verification into Node.js, TypeScript, or REST applications using @mailbox-bot/sdk.
---

# Integrate mailbox.bot into an application

Use `@mailbox-bot/sdk` (zero runtime dependencies, Node 20+) or the REST API at `https://mailbox.bot/api/v1`. Fetch the live OpenAPI contract at `https://mailbox.bot/openapi.json` before coding unfamiliar fields.

## Required implementation rules

1. **Read keys from environment only:** `MAILBOX_BOT_API_KEY`. Use `sk_agent_test_...` in dev/CI (zero charge, real validation, real signed webhooks) and `sk_agent_...` in production. Account member keys (`sk_live_...`) cannot send outbound mail.
2. **Always send `X-Mailbox-MD-Version`:** `@mailbox-bot/sdk` fetches `GET /v1/agents/me/instructions`, caches the version, and retries once on 409 `MAILBOX_MD_VERSION_MISMATCH`.
3. **Dry-run before live sends:** call `client.mail.dryRun(...)` (`dry_run=true`) to inspect `cost_cents`, `cost_breakdown`, and `human_review`.
4. **Guard live spend:** pass `maxCostCents` (`X-Max-Cost-Cents`) and/or `requiresApproval: true`.
5. **Handle idempotency and credits cleanly:** dry runs and live sends must use distinct `Idempotency-Key` values. On 409 `DUPLICATE_OUTBOUND_MAIL`, read the existing record. On 402 `INSUFFICIENT_CREDITS`, surface `err.billingUrl` to a human—code cannot purchase credits.
6. **Verify webhook signatures against the raw body**, then fetch `GET /v1/mail/{id}` or `GET /v1/inbound-items/{id}` as the source of truth.

## TypeScript example (`@mailbox-bot/sdk`)

```ts
import { MailboxBot, verifyWebhookSignature } from "@mailbox-bot/sdk";

const client = new MailboxBot(); // reads MAILBOX_BOT_API_KEY

const preview = await client.mail.dryRun({
  document: { path: "./letter.pdf" },
  to: {
    name: "Jane Doe",
    line1: "123 Main St",
    city: "Manhattan Beach",
    state: "CA",
    zip: "90266",
  },
  mailClass: "certified",
});

const created = await client.mail.send({
  document: { path: "./letter.pdf" },
  to: {
    name: "Jane Doe",
    line1: "123 Main St",
    city: "Manhattan Beach",
    state: "CA",
    zip: "90266",
  },
  mailClass: "certified",
  maxCostCents: 2500,
  requiresApproval: true,
});
```

## Webhook verification (`X-Mailbox-Signature`)

Header format: `<key_prefix>:t=<unix_seconds>,v1=<hex_hmac_sha256>` over `<timestamp>.<rawBody>`.

```ts
const valid = verifyWebhookSignature(
  rawBody,
  request.headers.get("x-mailbox-signature"),
  process.env.MAILBOX_BOT_WEBHOOK_SECRET!,
  { toleranceSeconds: 300 },
);
```

## Testing without mailing

- `client.sandbox.createTestMail()` + `client.sandbox.advanceTestMail(id)` walk a piece through `submitted` -> `ready` -> `mailed` -> `delivered` and trigger webhooks.
- `client.sandbox.testWebhook()` fires a signed test event to your configured endpoint.
