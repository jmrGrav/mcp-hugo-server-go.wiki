# Release Checklist

Use this page as the high-level release gate. The repository file `docs/release-checklist.md` remains the source of truth for the exact command list.

## Local Verification

Run from the repository root — kept in sync with `docs/release-checklist.md`, the actual source of truth; if these two ever diverge, trust the repo file and update this page:

```bash
go test ./...
go test -race ./...
go vet ./...
staticcheck ./...
govulncheck ./...
gitleaks detect --no-banner --redact --source .
go test ./... -coverprofile=coverage.out
go tool cover -func=coverage.out | tail -n 1
go run ./cmd/check-changelog -version <tag>
go run ./cmd/check-readme-release
make check-changelog RELEASE_VERSION=<tag>
make check-readme-release
scripts/check-agent-ready.sh
SMOKE_LIVE=1 scripts/smoke-agent-interop.sh
```

`gofmt` is not a separate manual step here — CI's own `gofmt check` job gates every PR on it, so a release built from a green `main` is already clean. CI's coverage threshold stays intentionally lower than the desired real coverage buffer; do not raise or lower it as a substitute for meaningful tests. As of v1.9.2 a second, independent diff-coverage gate also requires each PR's own changed lines to individually clear 85%, so the aggregate floor can no longer be eroded by one under-tested PR balanced against already-well-covered files elsewhere.

## Live Agent Interop Gate

After staging or production deploy:

```bash
SMOKE_LIVE=1 ./scripts/check-agent-ready.sh
SMOKE_LIVE=1 ./scripts/smoke-agent-interop.sh
```

Then scan:

```text
https://isitagentready.com/www.arleo.eu
```

Expected:

- Overall score: `100` when reachable and fully compatible.
- API/Auth/MCP/Skill Discovery: `7/7`.
- `Auth.md agent registration`: pass.

## Before Tagging

Do not tag if:

- secret scans fail;
- CodeQL has open alerts for the release commit;
- `CHANGELOG.md` does not contain the release tag;
- anonymous clients can see write/admin tools;
- admin clients only see anonymous/read tools;
- `auth.md` lacks `agent_auth_metadata`;
- `identity_assertion.credential_types_supported` is missing;
- `/.well-known/oauth-authorization-server` or protected resource metadata returns 404;
- Cloudflare is serving stale discovery files.

## After Deploy

Verify:

```bash
curl -sk https://www.arleo.eu/auth.md | grep -E 'agent_auth_metadata|identity_assertion|credential_types_supported'
curl -sk https://mcp.arleo.eu/auth.md | grep -E 'agent_auth_metadata|identity_assertion|credential_types_supported'
curl -sk https://mcp.arleo.eu/.well-known/oauth-authorization-server | jq .
curl -sk https://mcp.arleo.eu/.well-known/oauth-protected-resource | jq .
curl -sk https://mcp.arleo.eu/.well-known/mcp/server-card.json | jq .
```

## Distribution Channels (npm / MCPB)

Since #782, a release is more than the production HTTP deploy above — see [[Installation Guide]] for the end-user-facing side of this.

- **GitHub Release binaries + `.mcpb` bundle**: fully automatic as part of `release.yml` — GoReleaser cross-compiles `darwin`/`linux`/`windows` binaries and attaches them, then a follow-up step packs and attaches a `.mcpb` bundle (using `.mcpbignore` at the repo root to keep it scoped correctly). Nothing to trigger separately.
- **npm (`@jmrgrav/mcp-hugo-server-go`) + its GitHub Packages mirror**: **not automatic, deliberately** — run `publish-npm.yml` manually (`gh workflow run publish-npm.yml -f version=vX.Y.Z`) after confirming the release's binaries actually landed (`gh release view vX.Y.Z --json assets`). The workflow itself re-verifies this and refuses to publish if any binary is missing, but check first anyway. Requires the `NPM_TOKEN` repo secret (an npm Automation token) to already be configured.
- Keep `manifest.json`'s and `npm/package.json`'s `version` fields in sync with each release tag alongside the `CHANGELOG.md` bump — `release.yml`'s `.mcpb`-packing step also patches `manifest.json`'s version as a safety net, but `npm/package.json` is not auto-patched, since `publish-npm.yml` refuses to publish if it doesn't already match the requested version.

## Documentation Updates

When a release changes public discovery, OAuth behavior, scopes, or tool exposure, update:

- `README.md`
- `docs/tools.md`
- `docs/operator-guide.md`
- `docs/client-compatibility.md`
- this wiki if operator behavior changes

## Security Reminder

Release notes must not contain:

- OAuth client secrets
- bearer tokens
- authorization codes
- Cloudflare tokens
- private cookies
- unredacted host-local config files
