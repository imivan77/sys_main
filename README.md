# SysWiki

A single-file offline wiki for system documentation. All HTML, CSS, and JavaScript live in `index.html` — no build step, dependencies, or server required.

## Run

Open `index.html` in a browser, or serve it statically:

```bash
python3 -m http.server
```

Data is stored locally in your browser (IndexedDB + localStorage); nothing is sent to a server.

## Multiple databases

Open the same file with a `?db=` query parameter to use a separate, isolated wiki:

- `index.html?db=work` → database `syswiki-work`
- `index.html?db=personal` → database `syswiki-personal`
- `index.html` (no parameter) → default database `syswiki`

Each database gets its own pages, attachments, and wiki name, and is seeded with starter pages on first open. Bookmark each URL to switch between wikis. The `db` value is slugified, so `?db=My Wiki` becomes `syswiki-my-wiki`.

Theme and editor-pane preferences are shared across all wikis; the wiki name is stored per database.
