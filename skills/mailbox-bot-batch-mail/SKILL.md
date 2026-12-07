---
name: mailbox-bot-batch-mail
description: Estimate, proof, and send batch postcards, letters, and flyers to multiple US recipients through mailbox.bot, or verify physical address-verification codes.
---

# Send batch mail and postcards with mailbox.bot

Use batch mail when mailing one template to multiple US recipients (postcards from 1 recipient; letters and flyers from 10 recipients) or running physical address-verification mailers.

## Safe 4-step batch flow

1. **Estimate first (zero charge):** `POST /api/v1/batch-mail/estimate` (MCP `estimate_batch_mail` or `client.batchMail.estimate(...)`).
2. **Create draft (still zero charge):** `POST /api/v1/batch-mail` (MCP `create_batch_mail`) with a public `template_url` and inline recipients or a CSV URL.
3. **Inspect proof PDF:** `GET /api/v1/batch-mail/{id}/proof` (MCP `get_batch_mail_proof`). Show the `proof_url`, recipient count, and total cost to the human owner and wait for explicit approval.
4. **Confirm & queue:** `POST /api/v1/batch-mail/{id}/confirm` (or have the owner confirm and pay in the dashboard on a live OAuth connection).

## Useful operations

- **Paginate pieces:** `GET /api/v1/batch-mail/{id}/pieces`
- **Cancel before printing (full credit refund):** `DELETE /api/v1/batch-mail/{id}`
- **Verify address-verification code:** `POST /api/v1/batch-mail/verify`
- **Sandbox simulation:** `POST /api/v1/batch-mail/{id}/advance` steps a sandbox batch forward without printing or charging.

Full reference: https://mailbox.bot/api-docs/batch-and-postcards and https://mailbox.bot/openapi.json.
