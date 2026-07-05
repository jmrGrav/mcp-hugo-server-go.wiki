# Client Compatibility

This page tracks client-facing expectations. Treat live client behavior as drift-prone and re-test before claiming support after OAuth or discovery changes.

## Current Client Targets

| Client | Expected behavior |
| --- | --- |
| Claude.ai custom connector | OAuth + MCP discovery; admin connector should see admin tools after authenticated reconnect |
| Claude Desktop | Connects to `https://mcp.arleo.eu/mcp` with MCP-compatible discovery |
| ChatGPT custom connector | OAuth flow and scoped tool access |
| MCP Inspector | Anonymous read-only MCP inspection |

## URLs to Configure

Use the MCP endpoint for MCP clients:

```text
https://mcp.arleo.eu/mcp
```

OAuth issuer:

```text
https://mcp.arleo.eu
```

Do not configure the MCP endpoint as `https://mcp.arleo.eu` unless a client explicitly expects the issuer/base URL. `/mcp` is the JSON-RPC MCP endpoint.

## Claude.ai Notes

If Claude connects but only shows anonymous/read-only tools:

1. Remove and recreate the connector to clear client-side cache.
2. Confirm the OAuth flow grants the intended scope.
3. Confirm `tools/list` is called with `Authorization: Bearer ...`.
4. Confirm `/mcp` responses include cache controls that prevent an anonymous tool list from being reused for an authenticated request.
5. Confirm admin tools are gated by the token scope, not by `client_id` alone.

Useful headers for `/mcp`:

```text
Cache-Control: no-store
Vary: Authorization
WWW-Authenticate: Bearer ...
```

## ChatGPT Notes

ChatGPT redirect URI handling is strict. Do not allow arbitrary redirect URIs to fix a client issue.

Expected policy:

- accepted: known HTTPS callbacks for ChatGPT
- rejected: HTTP, similar malicious hosts, unknown domains, wrong paths
- unknown DCR clients: no write/admin escalation

## Interop Smoke

Run:

```bash
SMOKE_LIVE=1 ./scripts/smoke-agent-interop.sh
```

Optional bearer-token checks should be provided via environment variables and must never be printed in logs:

```bash
READ_BEARER=REDACTED ADMIN_BEARER=REDACTED SMOKE_LIVE=1 ./scripts/smoke-agent-interop.sh
```

Before sharing output publicly, redact any bearer token, authorization code, client secret, or cookie.
