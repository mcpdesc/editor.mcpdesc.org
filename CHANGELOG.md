# Changelog

All notable changes to the hosting of the MCP Description Editor are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.6.0] - 2026-12-25

- Upgrade to editor 3.1.0 final and 0.9.1 support

## [0.5.0] - 2026-12-21

### Changed

- Upgraded the editor to 3.1.0-rc.1, adding preview support for MCP Description
  0.9.1 (validation selector 0.9.1-rc.2). The default remains mcpdesc 0.9.0.

## [0.4.1] - 2026-09-10

### Added

- Toolbar title link: `scripts/build.mjs` now also injects `data-title-url`,
  `data-title-url-target`, and `data-title-link-appearance` on the root element
  (host-configurable hook added in editor `2.2.2`), making the title link to
  `https://mcpdesc.org` (opens in a new tab, plain appearance). Overridable via
  `EDITOR_TITLE_URL`, `EDITOR_TITLE_URL_TARGET`, and
  `EDITOR_TITLE_LINK_APPEARANCE`.

### Changed

- Bump editor latest: 2.2.2

## [0.4.0] - 2026-09-09

### Added

- Build-time toolbar title injection: `scripts/build.mjs` sets the editor's
  `data-title` on the root element (host-configurable hook added in editor
  `2.2.1`), defaulting to `{mcpdesc} Live Editor` and overridable via the
  `EDITOR_TITLE` env var.

### Changed

- Bump editor latest: 2.2.1

## [0.3.2] - 2026-09-09

### Changed

- Bump editor latest: 2.2.0 (adds support for mcpdesc v0.8)

## [0.3.1] - 2026-09-07

### Changed

- Bump editor latest: 2.1.0

## [0.3.0] - 2026-09-07

### Changed

- Upgraded the consumed editor build to
  `@cisco_open/mcptoolkit-editor-dist@^2.0.0`, which supports mcpdesc v0.8.

## [0.2.0] - 2026-07-21

### Added

- `overlay/robots.txt` allowing all crawlers and AI bots (no `Sitemap:` entry —
  the editor is a single-page app).
- `overlay/llms.txt` describing the site for LLMs, with links to the live editor,
  the upstream editor source, the hosting repo, and related MCP resources.

## [0.1.1] - 2026-07-20

### Changed

- Updated the Plausible analytics injection to Plausible's current script snippet
  (an `async` site-specific `pa-*.js` script plus an inline `plausible.init()`),
  injected at the top of `<head>`.
- `PLAUSIBLE_SRC` now defaults to the site-specific hosted script
  (`https://plausible.io/js/pa-ui2MvTKAF9Y_RM1N1h2LS.js`).
- Allowed the inline init under the strict CSP via a build-computed SHA-256
  `script-src` hash, so no `'unsafe-inline'` is required.

### Removed

- Dropped the now-unused `PLAUSIBLE_DOMAIN` env var; the new script format
  identifies the site by its script file rather than a `data-domain` attribute.

## [0.1.0] - 2026-07-14

### Added

- Initial hosting scaffold for the MCP Description Editor at `editor.mcpdesc.org`.
- Build script (`scripts/build.mjs`) that consumes the published portable editor
  build `@cisco_open/mcptoolkit-editor-dist` (or a local `EDITOR_DIST_DIR`) and
  overlays hosting concerns.
- Security headers overlay (`overlay/_headers`) including a strict
  Content-Security-Policy, validated against the self-hosted editor + Plausible
  (editor mounts with zero CSP violations; no runtime CDN requests).
- Optional, build-time Plausible analytics injection (off by default).
- Optional manual Cloudflare Pages deploy workflow.

### Verified

- Built against `@cisco_open/mcptoolkit-editor-dist@1.1.0-rc.2`: the editor loads
  fully (Monaco, cards preview, validation) with **no CDN/external requests**, and
  survives the strict CSP.
