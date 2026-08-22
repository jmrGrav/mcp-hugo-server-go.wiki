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
- [[Pitfall ChatGPT Plus MCP Availability]]

## Release Process

- [[Pitfall Release Tag Drift]]

## Build and Tooling

- [[Pitfall SRI Minify Unquoted Attributes]]

## Current Scope Rule

Since #450 (extended by #1039/#1050), the server enforces exactly **three** canonical scopes:

```text
read
write
admin
```

`write` implies `read`. `admin` implies `write` (and therefore `read`) and additionally gates the four managed Hugo binary lifecycle tools (`stage_hugo_upgrade`, `activate_hugo`, `rollback_hugo`, `bootstrap_hugo`) — it is a separately-approved tier layered on top of `write`, not a restoration of the old `site.admin` tier; every other tool that used to require `site.admin` stays under `write`. Every other historical scope string (`content.read`, `content.write`, `site.admin`, `system.admin`, `mcp`, `reader`, and more) is accepted only as a compatibility alias for one of the three (`site.admin`/`system.admin` resolve to `admin`, not `write`) — see [[Scope and Tool Matrix]] and `docs/mcp-contract.md` §6.12 for the full alias table.

If a page describes `content.read`/`content.write`/`site.admin`/`system.admin` as active standalone tiers (rather than legacy aliases), treat that as stale documentation and fix it.

## Before Adding a New Pitfall

Each pitfall should include:

- symptom;
- root cause;
- exact reproduction or diagnostic command;
- fix;
- how to prevent recurrence;
- related issue or release link when available.

Do not include real tokens, client secrets, authorization codes, cookies, Cloudflare credentials, or private config dumps.
