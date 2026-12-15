# Webhook Studio

[![Webhook Studio MCP connector](https://glama.ai/mcp/connectors/com.webhook-studio/webhooks/badges/score.svg)](https://glama.ai/mcp/connectors/com.webhook-studio/webhooks)

**Capture and debug a failing webhook, from your agent or your browser.** Get a real endpoint with
no sign-up, see the headers and raw body of what a provider sent, and replay it to your handler.
With a free account, check signatures, forward to your app, and generate types from the payloads
you actually received.

**App:** https://webhook-studio.com · **Docs:** https://webhook-studio.com/docs ·
**For agents (llms.txt):** https://webhook-studio.com/llms.txt

## What it does

- **Debug:** you get an endpoint with no sign-up, plus a live inbox showing each request's full
  headers and raw body. With a free account and your provider's secret, turn on signature
  verification and each request also shows whether its signature checked out, and why if it didn't.
- **Route:** with a free account, forward events to your app, all of them or only those that match AND/OR conditions on
  body fields, headers or the signature result. Each delivery attempt is recorded with its request
  and response.
- **Learn:** with a free account, every event updates the shape we've learned for that event type.
  You can generate TypeScript, Zod or JSON Schema from it, where optional fields are the ones
  really missing from some of your traffic. You can also see which fields changed between two
  versions. Keyless endpoints and sample events don't teach shapes.

How it compares with other tools: https://webhook-studio.com/pricing#compare

## Use it from your AI tools (MCP)

Webhook Studio is a remote MCP server (Streamable HTTP). Add one URL:

```bash
claude mcp add --transport http webhook-studio https://webhook-studio.com/mcp
```

Setup for other clients (Cursor, VS Code, Claude Desktop and more) is at
https://webhook-studio.com/docs/mcp. A generic config:

```json
{
  "mcpServers": {
    "webhook-studio": { "url": "https://webhook-studio.com/mcp" }
  }
}
```

**No key needed to start.** `create_bucket` with no key makes a 3-day endpoint (up to 200 events).
It returns a token for that endpoint's read, replay and sample tools. To get permanent
endpoints, forwarding, verification and schemas, add a free API key from your dashboard as
`"headers": { "Authorization": "Bearer ws_live_…" }`.

Listed in the official MCP Registry as
[`com.webhook-studio/webhooks`](https://registry.modelcontextprotocol.io/v0/servers?search=webhook-studio).
The manifest is [`server.json`](./server.json) in this repo.

## Tools (20)

| Tools | What they're for |
|---|---|
| `create_bucket` · `list_buckets` · `get_bucket` · `delete_bucket` | Create and manage endpoints |
| `get_handoff_link` | Let a person watch the inbox you're working in |
| `latest_event` · `list_events` · `get_event` · `wait_for_event` | Read captured webhooks, or wait for the next one |
| `list_samples` · `send_sample_webhook` | Get a provider-shaped test webhook without a provider account |
| `replay_event` | Re-send a captured webhook to your handler at a public URL or through a tunnel |
| `forward_bucket` · `list_deliveries` | Forward webhooks to your app and see why deliveries failed |
| `configure_verification` | Check signatures with your provider's secret (Stripe, GitHub, Shopify, Clerk, Resend) |
| `list_schemas` · `get_schema` · `diff_schema` · `generate_types` · `find_correlation_keys` | Learned shapes, types and field changes (needs an API key) |

Each tool maps onto a `/v1` REST route, so the [API reference](https://webhook-studio.com/docs/api)
doubles as the tool reference.

## Keyless in one call (no MCP client needed)

```bash
curl -X POST https://webhook-studio.com/api/start
# → { ingest_url, inbox_url, api_token: "ws_anon_…", expires_in_days: 3, ... }
```

Point the provider at `ingest_url`, and open `inbox_url` to watch requests arrive. Use `api_token`
to read and replay over `/v1` or `/mcp`. **About replay:** our servers can't reach `localhost`, so
replay to a public URL or a tunnel, or read the request and POST it to `localhost` yourself.
Full agent guide: https://webhook-studio.com/llms.txt

## Provider guides

Test URLs and signature-verification snippets for each provider:
[Stripe](https://webhook-studio.com/webhooks/stripe) ·
[GitHub](https://webhook-studio.com/webhooks/github) ·
[Shopify](https://webhook-studio.com/webhooks/shopify) ·
[Clerk](https://webhook-studio.com/webhooks/clerk) ·
[Resend](https://webhook-studio.com/webhooks/resend)

## Support and security

- **Questions and bugs:** open an issue in this repo.
- **Security reports:** security@webhook-studio.com.

## License

Documentation and examples in this repo are [MIT](./LICENSE). The hosted product is proprietary.
