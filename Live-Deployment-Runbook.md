# Live Deployment Runbook

This page is a short operator reminder for the current `www.arleo.eu` / `mcp.arleo.eu` deployment. It is intentionally practical and should not contain secrets.

## Host Responsibilities

| Hostname | Role |
| --- | --- |
| `www.arleo.eu` | Hugo public site and static AgentReady discovery files |
| `mcp.arleo.eu` | MCP Streamable HTTP endpoint and OAuth issuer |

Expected traffic path:

```text
Cloudflare
  -> host OpenResty
    -> www.arleo.eu -> Hugo VM Nginx -> Hugo static files
    -> mcp.arleo.eu -> Hugo VM mcp-hugo-server-go service on port 8088
```

## Important Paths

Repository-side reference examples:

```text
docs/examples/agent-ready/openresty-www.arleo.eu.conf
docs/examples/agent-ready/openresty-mcp.arleo.eu.conf
docs/examples/agent-ready/nginx-hugo-vm.conf
docs/examples/agent-ready/static/auth.md
docs/examples/agent-ready/static/.well-known/oauth-protected-resource
docs/examples/agent-ready/static/llms.txt
docs/examples/agent-ready/static/robots.txt
```

Live host paths to check before changing code — **on the operator host**, not
`hugo-vm` (OpenResty and CrowdSec run on the operator host itself; `hugo-vm`
is only the Hugo/MCP backend, see the "Common Mistake" section below):

```text
/etc/nginx/sites-enabled/www.arleo.eu      # note: mirrors /etc/openresty/sites-enabled/
/etc/nginx/sites-enabled/mcp.arleo.eu
/etc/nginx/sites-available/www.arleo.eu    # can drift from sites-enabled — check the
/etc/nginx/sites-available/mcp.arleo.eu    # loaded file, not just this one (2026-08-22)
```

Hugo VM (`ssh hugo-vm`) paths — the `mcp-hugo-server-go` config and the Hugo
static/build tree:

```text
/etc/mcp-hugo-server-go/config.yaml
/etc/mcp-hugo-server-go/oauth-clients.yaml
/etc/systemd/system/mcp-hugo-server-go.service
/home/jm/hugo-site/static/
/home/jm/hugo-site/static/auth.md
/home/jm/hugo-site/static/.well-known/
/home/jm/hugo-site/static/.well-known/ai-catalog.json
/var/www/hugo
/etc/nginx/sites-available/hugo
```

## Deployment Commands

Build and deploy the Go server from the repository:

```bash
bash deploy/deploy.sh
```

Then verify the service on the VM:

```bash
ssh hugo-vm 'systemctl status mcp-hugo-server-go --no-pager'
ssh hugo-vm 'journalctl -u mcp-hugo-server-go -n 80 --no-pager'
```

Rebuild Hugo static output after editing Hugo static files:

```bash
ssh hugo-vm 'sudo -u hugo-mcp sh -lc "cd /home/jm/hugo-site && hugo --destination /var/www/hugo --cleanDestinationDir"'
```

Before relying on that command, validate the real permissions:

```bash
ssh hugo-vm 'id hugo-mcp'
ssh hugo-vm 'stat -c "%U:%G %a %n" /home/jm/hugo-site/static /home/jm/hugo-site/public /var/www/hugo'
```

If rebuild fails with a filesystem error such as `chtimes ... operation not
permitted`, stop and fix ownership or publish the exact changed static files
intentionally. Do not report the build as successful.

This can also happen through the MCP server's own `build_site` tool, running
as a different system user (`mcp-hugo-server-go`, not `hugo-mcp`) — see
[[AgentReady Pitfalls]] § "A second, distinct cause of the same error" (#521)
for that specific diagnosis path, which is not fixed by the `ReadWritePaths`
check the tool's own error message suggests.

### Third occurrence: the weekly SRI/dependency cron job (2026-08-22)

`hugo-vm:/home/jm/scripts/check-sri-versions.sh` (a weekly Monday cron,
external to this repo — auto-bumps pinned CDN library versions in
`data/sri.yaml`/`assets/data/cdn/jsdelivr.yml`, rebuilds, deploys, purges
Cloudflare) and `hugo-vm:/home/jm/deploy.sh` both ran a bare `hugo` as user
`jm`. Once `build_site` had ever run once, `public/` became entirely owned
by `mcp-hugo-server-go`, so **every single weekly run failed** — both the
forward rebuild and its own rollback-rebuild attempt — leaving 9 BetterStack
incidents open for weeks with nothing pointing at the real cause (the
script's own diagnostic file, `/tmp/hugo-build.$$`, was `rm -f`'d
unconditionally right after the log line telling you to go read it).

Fix applied: both scripts now run their `hugo`/deploy steps via
`sudo -u mcp-hugo-server-go` instead of granting `jm` broader access to
`public/` — `jm` already had unrestricted passwordless sudo on this host, so
no new sudoers rule was needed. Also stopped deleting the diagnostic log on
failure. A live run after the fix applied both pending version bumps,
succeeded end to end, and auto-resolved all 9 stuck incidents in one pass.

This exposed a **second, independent bug**: `hugo --minify` (used by these
external scripts, never by `build_site` itself) produces HTML with unquoted
attributes by default, which `check_sri_versions`'s own regex doesn't parse
— see [[Pitfall SRI Minify Unquoted Attributes]] (#1252).

## Live Verification

```bash
curl -skD - https://www.arleo.eu/auth.md -o /tmp/www-auth.md
curl -skD - https://mcp.arleo.eu/auth.md -o /tmp/mcp-auth.md
curl -sk https://mcp.arleo.eu/.well-known/oauth-authorization-server | jq .
curl -sk https://mcp.arleo.eu/.well-known/oauth-protected-resource | jq .
curl -sk https://mcp.arleo.eu/.well-known/mcp/server-card.json | jq .
curl -sk https://www.arleo.eu/.well-known/oauth-protected-resource | jq '.scopes_supported'  # want ["read","write","admin"]
curl -sk https://www.arleo.eu/.well-known/ai-catalog.json | jq .                              # ARD manifest, want 200 not 403
SMOKE_LIVE=1 ./scripts/check-agent-ready.sh
SMOKE_LIVE=1 ./scripts/smoke-agent-interop.sh
```

## Cloudflare Cache

If the VM and origin are correct but live output is stale, purge only the affected public URLs.

Never print Cloudflare tokens or API responses containing secrets in logs, issues, wiki pages, CI output, or screenshots.

## Common Mistake

Do not debug only the Go process when `www.arleo.eu/auth.md` is wrong. That file can be served by the Hugo static site through OpenResty and Nginx. Check the Hugo VM source file first.

Also do not keep backup vhost files inside the active OpenResty include path.
`sites-enabled/*` treats `*.bak` files as live configuration if they remain in
that directory.

**OpenResty/CrowdSec run on the operator host, not `hugo-vm` (confirmed
again 2026-08-22)**: `hugo-vm` only runs a minimal `server_name _` nginx
catch-all with no `.well-known/` routing, WAF, or CrowdSec logic at all —
SSH-ing there to debug a discovery/redirect/WAF question is a dead end.
The real vhosts, the `.well-known/` allow/deny rules, CSP, and CrowdSec
AppSec fusion mode all live in `/etc/nginx/sites-available/` (and the
possibly-drifted `/etc/nginx/sites-enabled/`) **on the operator host
itself**. See [[AgentReady Pitfalls]] § "2026-08-22 Regression" for the
incident this caused (a hardcoded, stale `scopes_supported` literal in
OpenResty, plus a missing `ai-catalog.json` location block) and its fix.
