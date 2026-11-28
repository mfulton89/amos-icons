# amOS Icons

Web-hosted copies of the custom icons used across the Active Measures OS (amOS). The repo exists so the Markdown copies of OS page templates can load their icons by URL instead of by a local file path. It is not where the icons are kept or edited.

## Where the icons live

| Location | Role |
| :-- | :-- |
| Google Drive ▸ Active Measures ▸ 4. System & Assets ▸ 4.3 – Covers & Images ▸ OS Icons | **Master.** The authoritative set. |
| Notion (custom emoji) | Uploaded copies, used on OS pages. |
| This repo (`icons/`) | Copy, served by URL for the Markdown templates. Never edited here first. |

If this repo is lost, rebuild it from the Drive folder.

## Using an icon

Link through jsDelivr, not `raw.githubusercontent.com`. GitHub's raw server labels SVGs as plain text, so many renderers won't show them in an `<img>` tag; jsDelivr serves them as `image/svg+xml`.

```html
<img src="https://cdn.jsdelivr.net/gh/mfulton89/amos-icons@main/icons/summary_red.svg" alt="summary_red" width="40px"/>
```

URL pattern: `https://cdn.jsdelivr.net/gh/mfulton89/amos-icons@main/icons/<name>.svg`

## Contents

- `icons/` — the full set, flat. Custom OS icons follow the `<name>_default.svg` / `<name>_red.svg` convention; outlet and institution logos use a bare slug (e.g. `rusi.svg`). Format spec: 280 × 280 px SVG, transparent background, single color, light/dark shift via an internal `@media (prefers-color-scheme: dark)` rule.

## Adding or changing an icon

1. File the SVG in the Drive master folder.
2. Upload it to Notion as a custom emoji.
3. Add it to `icons/` here and push to `main`.

Keep the filename identical in all three places. Never rename or delete an icon here once it is in use: every template that links to it breaks. Add a new file instead.

jsDelivr caches `@main` URLs for up to about 12 hours. To see a replaced file sooner, purge it at `https://purge.jsdelivr.net/gh/mfulton89/amos-icons@main/icons/<name>.svg`.

Third-party logos remain the property of their owners and are kept here only for private organizational use within the OS.
