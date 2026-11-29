# armands-blog
Hugo blog for armands.blog (EN default in subdir, plus HU), theme "armands-blog" (a zzo fork); built output committed to `docs/`.

## Commands
- Build: `hugo` (latest Hugo extended + Dart Sass, CF build via `scripts/with-latest-hugo.sh`; `publishDir = "docs"`); dev: `hugo server`.
- Theme sync: `tools/sync-theme.sh` rsyncs theme from the GitLab fork hugo-theme-armands-blog (same as armands-blog-theme) into `themes/armands-blog/`.
- QA: `node visual/runner.mjs`, `node visual/audit.mjs`; `tools/axe-scan.sh`, `tools/contrast-audit.py`, `tools/alt-audit.py` (accessibility, see ACCESSIBILITY.md).
- Deploy: Cloudflare Worker (`wrangler.toml`, assets from `docs/`).

## Architecture
- `config/_default/{config,languages,params}.toml` + `menus.{en,hu}.toml`; posts in `content/`; `layouts/`, `i18n/`, `assets/` override the theme.
- `worker.js` handles 404 by Accept-Language.

## Gotchas
- Theme workflow: commit in armands-blog-theme (origin main) -> vendored copy here -> "Sync theme" commit. Do not edit `themes/armands-blog/` directly.
- Keep `docs/` and `public-visual/` as build artifacts; avoid reading them.
- Blog theme structure/menu is intentionally not unified with other sites.
- Shared ecosystem rules (armands-ui design layer, responsiveness, icons, CSP, visual tests) are in AGENTS.md (Hungarian); read it before UI changes.
