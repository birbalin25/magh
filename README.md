# Magh Bihu Celebration 2027 — Event Portal 🌾

A single-file, mobile-first web app that shows your event info live from a Google Sheet.
No backend, no build step, no app install, no sign-in for guests. Just share a link.

## What it does

- 6 sections: **Info · RSVP · Schedule · Venue · Food · Games**
- Reads everything **live from Google Sheets** (nothing hardcoded)
- **Auto-refreshes every 60s** + manual **Refresh** button
- Shows **last-updated** time, plus **loading** and **error** states
- Festive Assamese Bihu theme, fully responsive (phones, tablets, desktop)
- RSVP tab auto-totals families / guests / adults + kids

---

## Step 1 — Make the Google Sheet readable

The app reads the sheet with no login, so the sheet must be world-readable:

1. Open the sheet.
2. **Share** (top-right) → under *General access* pick **Anyone with the link** → role **Viewer**.
3. Done. (Viewer = read-only for the public; only you can edit.)

### Tab names must match

Each section maps to one **tab** (the worksheet names at the bottom of the sheet).
In `index.html` the `CONFIG.TABS` list expects these tab names by default:

| Section | Expected tab name     |
|---------|-----------------------|
| Info    | `General Information` |
| RSVP    | `Participants`        |
| Schedule| `Event Schedule`      |
| Venue   | `Venue`               |
| Food    | `Food Menu`           |
| Games   | `Games & Activities`  |

If your tabs are named differently, **either rename the tabs** to match, **or** edit the
`sheet:` value for that row in `CONFIG.TABS` (near the bottom of `index.html`).

### Column names (flexible)

Put a **header row** at the top of each tab. Column names are matched loosely
(case/spacing ignored), so these all work:

- **Participants:** `Family` (or Name) plus **any number of count columns** (age bands) and extras like `Phone` or `Paid`. How each column behaves in the RSVP tab is controlled by the **`RSVP Settings`** tab (see below). If that tab is absent, it falls back to simple `Family` / `Adults` / `Children` / `Total`.
- **Event Schedule:** `Time`, `Activity` (or Event), `Description`
- **Venue:** `Venue`/`Location`, `Address`, `Directions`, `Map` (optional Google Maps link)
- **Food Menu:** `Meal` (or Category — e.g. Breakfast/Lunch/Snacks/Dinner), `Item` (or Dish), `Description`
- **Games & Activities:** `Game` (or Activity), `Time`, `Description`
- **General Information:** `Title`, `Detail` (or Value/Description) — one row per note/announcement

Unrecognized tabs/columns fall back to a clean scrollable table, so nothing breaks.

### Customizing the RSVP tab (age bands, fees, payment) — all from the sheet

The `Participants` tab can have as many columns as you like. The **`RSVP Settings`** tab
decides what the RSVP section does with each one — edit it anytime in Google Sheets,
no redeploy needed. One row per column:

| Column | Label | Show | Type | Fee |
|--------|-------|------|------|-----|
| `Family` | Family | Yes | `name` | |
| `Adults` | Adults | Yes | `count` | 20 |
| `Teens (13+)` | Teens 13+ | Yes | `count` | 20 |
| `Children (5-12)` | Kids 5-12 | Yes | `count` | 10 |
| `Children (under 5)` | Under 5 | Yes | `count` | 0 |
| `Phone` | Phone | No | `text` | |
| `Paid` | Payment | Yes | `status` | |

- **Column** — must exactly match the header in the `Participants` tab.
- **Label** — what shows in the UI (rename freely without touching `Participants`).
- **Show** — `Yes`/`No`: display this column in the RSVP cards (use `No` to keep e.g. phone private).
- **Type**:
  - `name` — the family/title line
  - `count` — a headcount column; multiplied by **Fee** and added to each family's total
  - `status` — a payment state, shown as a green **Paid** / red **Not paid** pill
    (recognizes paid/yes/done vs not paid/unpaid/pending/due)
  - `text` — any other value, shown as a plain badge
- **Fee** — per-person fee for a `count` column (blank or `0` = free).

The totals row is derived automatically: **Families**, **Total guests**,
**Collected / Expected** (£/$ by `CONFIG.CURRENCY`), and **Paid** count.

**To change age cutoffs or fees:** just add/rename a column in `Participants` and its row
here, or edit the `Fee`. **To hide a column:** set `Show` to `No`.
Set the currency symbol via `CONFIG.CURRENCY` in `index.html`.

---

## Step 2 — Host on GitHub Pages (free, public URL)

1. Create a GitHub repo, e.g. `magh-bihu-2027` (Public).
2. Upload `index.html` (and this README) to the repo root.
   From this folder:
   ```bash
   git init
   git add index.html README.md
   git commit -m "Magh Bihu 2027 portal"
   git branch -M main
   git remote add origin https://github.com/<your-username>/magh-bihu-2027.git
   git push -u origin main
   ```
3. On GitHub: **Settings → Pages → Build and deployment**
   - Source: **Deploy from a branch**
   - Branch: **main**, folder **/ (root)** → **Save**
4. Wait ~1 minute. Your public URL will be:
   ```
   https://<your-username>.github.io/magh-bihu-2027/
   ```
5. Share that link over WhatsApp / SMS. It opens straight in any browser — no app, no login.

---

## Updating the event

Just edit the Google Sheet. Guests see changes within 60 seconds (or on manual Refresh).
No redeploy needed.

## Customizing

Everything configurable is in the `CONFIG` block near the bottom of `index.html`:
- `SHEET_ID` — your sheet id (already set)
- `REFRESH_MS` — auto-refresh interval (default 60000 = 60s)
- `TABS` — add/remove/reorder sections, change tab names, or pick a layout
  (`render`: `participants` | `schedule` | `venue` | `menu` | `cards` | `info` | `table`)

## Troubleshooting

- **"Can't reach the sheet"** → the sheet isn't shared as *Anyone with the link → Viewer*.
- **One tab shows an error** → the tab name in the sheet doesn't match `sheet:` in CONFIG.
- **Empty section** → add a header row and at least one data row to that tab.
