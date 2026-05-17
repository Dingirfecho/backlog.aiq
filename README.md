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

## Setup (one-time, ~30 minutes)

### 1. Create the Google Sheet

1. Copy `sample-data.csv` contents into a new Google Sheet.
2. **File → Share → Publish to web**.
3. Select the sheet → **Comma-separated values (.csv)** → **Publish**.
4. Copy the URL it gives you. It looks like:
   ```
   https://docs.google.com/spreadsheets/d/e/2PACX-1vXXXXXX/pub?output=csv
   ```
   Note: the sheet stays editable by you in Drive. Publishing only exposes a read-only CSV. Do not share the Drive edit link with clients.

### 2. Wire the URL into `index.html`

Open `index.html`, find this block near line ~155:

```js
const CONFIG = {
  csvUrl: 'https://docs.google.com/spreadsheets/d/PLACEHOLDER_SHEET_ID/pub?output=csv',
  defaultClient: null
};
```

Replace the URL with the one from step 1. Commit.

### 3. Deploy via GitHub Pages

1. Push to `https://github.com/Dingirfecho/backlog.aiq`.
2. **Settings → Pages → Source: Deploy from a branch → main → / (root)**.
3. The default URL will be `https://dingirfecho.github.io/backlog.aiq/`.

### 4. (Optional) Custom subdomain

1. Decide on a subdomain. The `CNAME` file in this repo is set to `backlog.ai-q.fit` — change it if you want something else.
2. In Namecheap (Domain List → ai-q.fit → Advanced DNS), add a CNAME record:
   ```
   Type:  CNAME
   Host:  backlog
   Value: dingirfecho.github.io.
   TTL:   Automatic
   ```
3. In **GitHub repo Settings → Pages**, set the custom domain to `backlog.ai-q.fit` and enable **Enforce HTTPS** once the cert provisions (5–15 min).

## Daily workflow

- Add a new client: pick a slug (e.g. `clientname-r4k8` — use a short random suffix to avoid guessing), add their first row in the sheet, and send them `https://backlog.ai-q.fit/?client=clientname-r4k8`.
- Update an item: edit the row in the sheet. The published CSV refreshes within ~5 minutes. Clients always see the latest.
- Add notes/owners/dates: update the row. No deploy needed.

## Local testing

Open `index.html` from a local server (not `file://`, since `fetch()` needs HTTP):

```bash
cd backlog.aiq
python -m http.server 8000
# then visit http://localhost:8000/?client=acme-x7k2
```

While `csvUrl` is still the `PLACEHOLDER_SHEET_ID`, the page loads `sample-data.csv` instead. This lets you preview the UI before connecting a real sheet.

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
