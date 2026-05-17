# AI-Q Client Backlog

Read-only client portal for tracking consulting initiatives. Backed by a single Google Sheet, deployed via GitHub Pages, styled to match the AI-Q Art Deco design system on [ai-q.fit](https://ai-q.fit).

## Architecture

```
Google Sheet (source of truth)
   │
   ▼  published as CSV
backlog/index.html (GitHub Pages)
   │
   ▼  filters by ?client=<slug>
Client sees their backlog
```

- **Source of truth**: one Google Sheet, one row per backlog item, one `client` column.
- **Deployment**: GitHub Pages from this repo's `main` branch.
- **Access**: clients receive an unguessable slug URL — e.g. `backlog.ai-q.fit/?client=acme-x7k2`. This is "security by obscurity", appropriate for read-only project status. Anyone with the link can view that client's items.

## Sheet schema

Columns (exact header names — case-insensitive, spaces become underscores):

| column        | required | values / format                                  |
| ------------- | -------- | ------------------------------------------------ |
| `id`          | yes      | Unique item code, e.g. `AIQ-001`                 |
| `client`      | yes      | Slug used in URL, e.g. `acme-x7k2`               |
| `client_name` | yes      | Display name shown in the header                 |
| `title`       | yes      | Item description                                 |
| `status`      | yes      | `todo` · `in-progress` · `review` · `done` · `blocked` |
| `priority`    | yes      | `high` · `medium` · `low`                        |
| `owner`       | no       | Free text                                        |
| `due_date`    | no       | ISO date, e.g. `2026-06-15`                      |
| `notes`       | no       | Free text                                        |

See `sample-data.csv` for a full example with two demo clients (`acme-x7k2` and `nordic-m3p9`).

## Setup (one-time, ~20 minutes)

### 1. Create the Google Sheet

1. Copy `sample-data.csv` contents into a new Google Sheet (or upload it via **File → Import → Replace spreadsheet**).
2. **File → Share → Share with others → General access → Anyone with the link → Viewer**. This is what the gviz endpoint needs to read the sheet. The sheet stays editable by you; viewers only get read access via the URL.
3. Copy the sheet ID from the editor URL — it's the long string between `/d/` and `/edit`:
   ```
   https://docs.google.com/spreadsheets/d/<THIS-IS-THE-ID>/edit#gid=0
   ```

### 2. Wire the URL into `index.html`

Open `index.html`, find the `CONFIG` block near line 137:

```js
const CONFIG = {
  csvUrl: 'https://docs.google.com/spreadsheets/d/<SHEET_ID>/gviz/tq?tqx=out:csv',
  defaultClient: null
};
```

Replace `<SHEET_ID>` with the ID from step 1. Why this endpoint and not `pub?output=csv`? Because gviz sends `Access-Control-Allow-Origin: *`, so the browser allows `fetch()` from any origin. The publish-to-web CSV does not, and breaks with a CORS error.

### 3. Deploy via GitHub Pages

1. Push to `https://github.com/Dingirfecho/backlog.aiq`.
2. **Settings → Pages → Source: Deploy from a branch → main → / (root)**.
3. Live at `https://dingirfecho.github.io/backlog.aiq/`.

## Daily workflow

- **Add a new client**: pick a slug (e.g. `acme-x7k2` — short random suffix avoids guessing), add their first row in the sheet, and send them `https://dingirfecho.github.io/backlog.aiq/?client=acme-x7k2`.
- **Update an item**: edit the row in the sheet. The gviz endpoint reflects changes within seconds (much faster than `pub?output=csv`, which can lag 5+ min). Clients see the latest on next page load.
- **Add notes/owners/dates**: update the row. No deploy needed.

## Local testing

Open `index.html` from a local server (not `file://`, since `fetch()` needs HTTP):

```bash
cd backlog.aiq
python -m http.server 8000
# then visit http://localhost:8000/?client=acme-x7k2
```

The page will fetch the live Google Sheet, so the data you see locally matches what clients see.

## Design

Bundles `deco.css` and `favicon.svg` directly — same Art Deco gold-on-ink system as ai-q.fit, but fully self-contained so the backlog page works even if the main site is offline. To keep them in sync, copy these two files from the `ai-q` repo whenever the design system changes.

## Why this exists (vs. commercial tools)

- A few clients, <50 items each → custom is faster and free.
- Read-only → no auth, no permissions, no sync conflicts to manage.
- One source of truth → editing happens in a familiar tool (Sheets), not in a separate admin UI.
- Branding → matches AI-Q, not Notion's or Linear's.

If the use case ever grows past read-only (comments, attachments, notifications, timelines), migrate to Linear or Height — that's where commercial earns its cost.

---

*Built for [AI-Q](https://ai-q.fit) by Dr. Federico Andino · [fedeandino.com](https://www.fedeandino.com)*
