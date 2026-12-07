# mailbox.bot Agent Skills

Official cross-agent skills for [mailbox.bot](https://mailbox.bot) — postal mail API, certified mail, batch postcards, and physical agent mailboxes (USPS & FedEx).

Works with Claude Code, Cursor, Codex, OpenClaw, Antigravity, Windsurf, Goose, and any agent supporting the open `SKILL.md` specification.

## Install via `skills.sh`

```bash
npx skills add arbengine/mailbox-bot-skills
```

Or install a single skill:

```bash
npx skills add arbengine/mailbox-bot-skills --skill mailbox-bot-send-mail
```

## Included Skills

| Skill | Use when |
|---|---|
| [`mailbox-bot-send-mail`](./skills/mailbox-bot-send-mail/SKILL.md) | Sending letters, legal notices, or USPS Certified / FedEx mail via MCP, CLI, or REST |
| [`mailbox-bot-inbound-mail`](./skills/mailbox-bot-inbound-mail/SKILL.md) | Searching physical mail/packages at an agent PMB, reading OCR scans, and proposing scan/forward/discard |
| [`mailbox-bot-api`](./skills/mailbox-bot-api/SKILL.md) | Building postal mail & HMAC webhook handling into an app with `@mailbox-bot/sdk` or REST |
| [`mailbox-bot-batch-mail`](./skills/mailbox-bot-batch-mail/SKILL.md) | Estimating, proofing, and mailing batch postcards, flyers, or letters from a recipient list |

## Hosted MCP Server

Connect any MCP client to `https://mailbox.bot/api/mcp` (Streamable HTTP, OAuth 2.1 + PKCE or Bearer token):

```json
{
  "mcpServers": {
    "mailbox-bot": {
      "url": "https://mailbox.bot/api/mcp"
    }
  }
}
```

## SDK & CLI

```bash
npm install @mailbox-bot/sdk
# or
export MAILBOX_BOT_API_KEY="sk_agent_test_..."
npx mailbox-bot usage
```

## Live Machine Contracts

- OpenAPI 3.1: https://mailbox.bot/openapi.json
- Compact Agent Guide: https://mailbox.bot/llms.txt
- Full Reference: https://mailbox.bot/llms-full.txt
- API Docs: https://mailbox.bot/api-docs
- MCP Setup: https://mailbox.bot/mcp-install

## License

MIT
