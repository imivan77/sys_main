# AGENTS.md

Single-file offline wiki app ("SysWiki"). All HTML, CSS, and JS live in `index.html` (~1200 lines). No package.json, build step, dependencies, tests, or linter.

## Run / verify
- Open `index.html` in a browser, or serve statically (e.g. `python3 -m http.server`).
- There is no test suite or lint/typecheck command. Verify changes manually in a browser.

## Storage (browser-local, no server)
- IndexedDB `syswiki` (version 1), object stores `pages` and `files`. Pages have `id`, `title`, `category`, `tags`, `content`, `updatedAt`.
- localStorage keys: `syswiki.theme`, `syswiki.name`, `syswiki.hidePreview`.

## Architecture notes
- Custom Markdown renderer (`renderMarkdown`, `inline`) — do not assume `marked`/`DOMPurify`; everything is hand-rolled.
- Wiki-link syntax: `[[Title]]` and `[[Title|alias]]`. Broken links render red/strikethrough and route to `#/new/<title>`.
- Hash routing in `handleRoute()`: `#/page/<id>`, `#/page/<id>/edit`, `#/new/<title>`. `go(id)` sets the hash.
- Page ids are slugs (`slugify()`); title→page resolution uses the `titleIndex` Map. Home page id is `start-here` (seeded by `seed()` on first load when there are no pages).
- Attachments (images/files) are stored in the `files` IndexedDB store and referenced in Markdown as `file:<id>`.

## Code conventions
- ES5-style code (`var`, `function`) despite using `async`/`await` and `Promise`. Match this style.
- Files are organized by `/* ===== section name ===== */` comment dividers; keep new code in a matching section.
- `init()` (bottom of the script) is the entrypoint: opens DB, caches DOM elements (`cacheEls`, `$()`), loads pages, seeds if empty, binds events, routes.
