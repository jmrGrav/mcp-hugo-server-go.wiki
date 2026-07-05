# Pitfalls Index

This page groups the known operational pitfalls for `mcp-hugo-server-go`.

## AgentReady and Discovery

- [[AgentReady Pitfalls]]
- [[Pitfall openid-configuration 404]]
- [[Pitfall Anonymous vs Authenticated Server]]

## OAuth and Client Interop

- [Pitfall invalid-scope disguised as 302](Pitfall-invalid-scope-disguised-as-302)
- [[Pitfall OAuth Client Max Scope]]
- [[Pitfall Redirect URI Exact Matching]]
- [[Pitfall Claude auth callback vs oauth callback]]

## Release Process

- [[Pitfall Release Tag Drift]]

## Current Scope Rule

Canonical advertised scopes:

```text
content.read
content.write
site.admin
```

Compatibility aliases:

```text
mcp          -> content.read
system.admin -> site.admin
```

If a page describes `system.admin` as an active standalone tier, treat that as stale documentation and fix it.

## Before Adding a New Pitfall

Each pitfall should include:

- symptom;
- root cause;
- exact reproduction or diagnostic command;
- fix;
- how to prevent recurrence;
- related issue or release link when available.

Do not include real tokens, client secrets, authorization codes, cookies, Cloudflare credentials, or private config dumps.
