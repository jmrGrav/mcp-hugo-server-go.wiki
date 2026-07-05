# OAuth Clients and Scopes

This page summarizes how OAuth client configuration should work for Claude, ChatGPT, and other MCP clients. It deliberately uses placeholders only.

## Canonical Scopes

The server advertises these canonical scopes:

```text
content.read
content.write
site.admin
```

The legacy `mcp` scope is accepted only as a deprecated compatibility alias for `content.read`. It should not be advertised as a recommended scope.

`system.admin` is no longer a separate advertised tier. It is accepted as a compatibility alias and normalizes to `site.admin`.

## Scope Tiers

| Tier | Meaning |
| --- | --- |
| anonymous | safe public discovery and limited read-only tools |
| `content.read` | authenticated read tools |
| `content.write` | read plus create/update/delete content tools |
| `site.admin` | read/write plus site build, management, integrity, and diagnostic tools |

## Host-Local Client Registry

OAuth clients can be imported from:

```text
/etc/mcp-hugo-server-go/oauth-clients.yaml
```

Example shape:

```yaml
clients:
  - id: claude-admin
    secret: REPLACE_WITH_A_LONG_RANDOM_SECRET
    scopes: ["read", "write", "admin"]
    redirect_uris:
      - "https://claude.ai/*"
    enabled: true

  - id: chatgpt-write
    secret: REPLACE_WITH_A_LONG_RANDOM_SECRET
    scopes: ["read", "write"]
    redirect_uris:
      - "https://chatgpt.com/connector/oauth/*"
    enabled: true
```

Rules:

- Keep this file outside the Git repository.
- Restrict permissions to the service user/root as appropriate.
- Never log or paste real client secrets.
- Import should upsert clients, not delete missing clients by default.
- Redirect URI patterns must be strict: HTTPS scheme, exact host, and exact path or explicit path-prefix pattern.

## Redirect URI Policy

Allowed examples:

```text
https://claude.ai/*
https://chatgpt.com/connector/oauth/*
```

Rejected examples:

```text
http://claude.ai/callback
https://claude.ai.evil.example/callback
https://evil.example/callback
```

## Dynamic Client Registration

Dynamic Client Registration can help clients such as Claude.ai and ChatGPT connect without manual pre-registration. It must still be bounded by server-side policy:

- Unknown clients must not get write/admin scopes by default.
- Known redirect URI patterns may define the maximum allowed scope.
- Requested scopes can be downscoped, but must never be escalated.
- DCR-created clients must be persisted if clients are expected to survive restarts.

## Debug Checklist

When Claude or ChatGPT authenticates but sees the wrong tools:

```bash
curl -sk https://mcp.arleo.eu/.well-known/oauth-authorization-server | jq .
curl -sk https://mcp.arleo.eu/.well-known/oauth-protected-resource | jq .
ssh hugo-vm 'journalctl -u mcp-hugo-server-go -n 120 --no-pager'
```

Look for:

- client ID
- granted scope
- redirect URI match result
- resource/audience value
- whether `tools/list` was called with or without `Authorization`

Do not log access tokens, refresh tokens, authorization codes, or client secrets.
