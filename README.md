# amOS Icons

Web-hosted copies of the custom Notion icons used across the Active Measures OS (amOS), so Markdown page templates can reference them by URL instead of by local file path.

## Using an icon

Link through jsDelivr, not `raw.githubusercontent.com`. GitHub's raw server labels SVGs as plain text, so many renderers won't show them in an `<img>` tag; jsDelivr serves them as `image/svg+xml`.

```html
<img src="https://cdn.jsdelivr.net/gh/mfulton89/amos-icons@main/icons/summary_red.svg" alt="summary_red" width="40px"/>
```

URL pattern: `https://cdn.jsdelivr.net/gh/mfulton89/amos-icons@main/icons/<name>.svg`

## Contents

- `icons/` — the full set, flat. Custom OS icons follow the `<name>_default.svg` / `<name>_red.svg` convention; outlet and institution logos use a bare slug (e.g. `rusi.svg`).

## Updating

Add or replace files in `icons/` and push to `main`. jsDelivr caches `@main` URLs for up to about 12 hours; to see a change sooner, purge the file at `https://purge.jsdelivr.net/gh/mfulton89/amos-icons@main/icons/<name>.svg`.

Third-party logos remain the property of their owners and are kept here only for private organizational use within the OS.
