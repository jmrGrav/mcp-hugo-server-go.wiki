# Scope and Tool Matrix

Tool IDs are stable API identifiers. Client-facing UX should be improved through `title`, `description`, and MCP annotations, not by renaming stable IDs.

The authoritative inventory is `docs/tools.md` in the repository. This wiki page is a quick operator view.

## Anonymous

Anonymous access must stay limited to safe public read-only tools:

| Tool ID | Title |
| --- | --- |
| `list_pages` | Browse pages |
| `get_page` | Read page |
| `search_pages` | Search content |
| `get_recent_posts` | Read recent posts |
| `list_tags` | Browse tags |
| `list_categories` | Browse categories |
| `get_sitemap` | Read sitemap |
| `get_feed` | Read feed |
| `get_site_information` | Read site metadata |

## content.read

Adds richer authenticated read tools:

| Tool ID | Title |
| --- | --- |
| `get_full_page_markdown` | Get full page Markdown |
| `get_page_frontmatter` | Get page frontmatter |
| `get_related_content` | Get related content |
| `build_agent_context` | Build agent context |
| `export_agent_context` | Export agent context |
| `search_content` | Search content |
| `explain_site_structure` | Explain site structure |
| `get_site_health` | Get site health |
| `get_broken_links` | Get broken links |
| `diff_page` | Diff page |
| `validate_front_matter` | Validate front matter |
| `validate_site` | Validate site |

`get_related_content` is expected to separate:

- `translations`: same content, other language variants
- `related_pages`: editorially related content
- `backlinks`: structural incoming links
- `suggested_links`: editorial link suggestions

Translations should never be mixed into `related_pages` or `suggested_links`.

## content.write

Adds content mutation tools:

| Tool ID | Title |
| --- | --- |
| `create_page` | Publish page |
| `update_page` | Update page |
| `delete_page` | Delete page |

These must never be visible or callable anonymously.

## site.admin

Adds build, site operation, integrity, and diagnostic tools:

| Tool ID | Title |
| --- | --- |
| `build_site` | Build website |
| `preview_build` | Preview build |
| `run_post_build_hooks` | Run post-build hooks |
| `generate_featured_image` | Generate featured image |
| `check_sri_versions` | Verify SRI integrity |

`system.admin` is not a separate exposed tier anymore. It is accepted as a legacy alias and normalized to `site.admin`.

## Required MCP Annotation Rules

- Read tools: `readOnlyHint=true`, `destructiveHint=false`.
- Create/update/build tools: `readOnlyHint=false`.
- Delete tools: `destructiveHint=true`.
- `openWorldHint=false` unless the tool contacts external systems.
- `idempotentHint=true` only when repeating the call does not change state.

## Regression Checks

Expected smoke behavior:

- anonymous `tools/list`: public read-only tools only.
- `content.read`: no write/admin tools.
- `content.write`: write tools visible, no admin/integrity tools.
- `site.admin`: build/admin/integrity tools visible.
- legacy `mcp`: behaves like `content.read`.
- legacy `system.admin`: behaves like `site.admin`.
- direct `tools/call` must enforce authorization even if a client guesses a tool name.
