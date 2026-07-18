# Pitfall: Anonymous server vs authenticated server tool exposure

**Affects:** Scope boundary, tool visibility
**Category:** Architecture, Security

> **Updated for #450.** This page originally described a four-instance
> architecture (`anonServer`/`readServer`/`writeServer`/`siteAdminServer`,
> one MCP server per scope tier) that no longer exists in the code. Since
> #450 collapsed the scope model to two tiers (`read`/`write`), the server
> runs exactly **two** MCP server instances. The invariant below is rewritten
> to match; nothing about the *reasoning* changed, only the mechanism.

---

## The invariant

The server (`internal/server/server.go`) runs two MCP server instances:

| Instance | Reachable via | Tools registered |
|----------|---------------|-------------------|
| `publicServer` | no `Authorization` header, or any header at all | Anonymous tools + the full `read` tool set (ungated since #450 — see below) |
| `writeServer` | a valid bearer token for a registered OAuth client | Everything on `publicServer` plus every `write`-scoped tool (create/update/delete content, build, admin, diagnostics) |

**Since #450, tools that used to require `content.read` (e.g. `validate_site`, `validate_frontmatter`, `build_agent_context`) are ungated — they are registered on `publicServer` and answer with no `Authorization` header at all.** This is an intentional design decision (full read visibility, including drafts, requires no auth), not a regression — see `docs/mcp-contract.md` §6.12. Only **write** tools require a bearer token.

If a future change reintroduces a restricted "reader" tier that needs `content.read`-only tools hidden from fully anonymous callers, that would require re-adding a third server instance — this page should be updated again if that happens.

---

## Why it matters

`writeServer` — reachable only with a valid bearer token for a registered client — is where the ACL boundary lives now: the scope check gates `write`-tier tools specifically, not the general read surface. The scope ACL layer (`oauth.ScopePolicy.AllowRequest`) is the enforcement mechanism; the correct first defence is still registering each tool on the right server instance in `internal/server/server.go`.

---

## The test

`TestAnonymousServerExposesReadTools` in `internal/server/server_test.go` enforces the current (post-#450) invariant: it spins up a server with no `Authorization` header and asserts that the full read tool set — including tools formerly gated behind `content.read` (`validate_site`, `validate_frontmatter`, `build_agent_context`, `export_agent_context`, `get_broken_links`, `get_site_health`, `diff_page`, `search_content`, and more) — is present, while write-tier tools remain absent.

---

## Claude.ai UI label is not the same as OAuth scope

Claude.ai labels tools as "Outils en lecture seule" (read-only) based on the tool's `ReadOnlyHint` annotation — whether the tool modifies data. This is Claude.ai's own approval model and has nothing to do with OAuth scope.

Since #450, every read-only tool (`ReadOnlyHint=true`) is also fully ungated — the historical distinction ("read-only but still requires an OAuth token") that used to apply to tools like `validate_site`/`validate_frontmatter` no longer exists. They appear under "Outils en lecture seule" in Claude.ai for the same reason (their `ReadOnlyHint`), and they are also public with no auth at all.

---

## Diagnosis

To verify the current tool set from the command line:

```bash
# No Authorization header at all → should see the full read tool set
# (including validate_site, build_agent_context, etc. — ungated since #450)
curl -s https://mcp.arleo.eu/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}' | jq '[.result.tools[].name]'

# With a write-scoped token → should additionally see create_page/build_site/etc.
curl -s https://mcp.arleo.eu/mcp \
  -H "Authorization: Bearer $WRITE_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}' | jq '[.result.tools[].name]'
```
