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

- **Participants:** `Family` (or Name), `Adults`, `Children` (or Kids), `Total` (optional — auto-summed if missing)
- **Event Schedule:** `Time`, `Activity` (or Event), `Description`
- **Venue:** `Venue`/`Location`, `Address`, `Directions`, `Map` (optional Google Maps link)
- **Food Menu:** `Meal` (or Category — e.g. Breakfast/Lunch/Snacks/Dinner), `Item` (or Dish), `Description`
- **Games & Activities:** `Game` (or Activity), `Time`, `Description`
- **General Information:** `Title`, `Detail` (or Value/Description) — one row per note/announcement

Unrecognized tabs/columns fall back to a clean scrollable table, so nothing breaks.

### Payment status in the RSVP tab

Add a payment column to `Participants` named `Paid` (or `Paid ?`, `Payment`, `Status`).
Each family then shows a small icon pill next to its total:

- ✓ **Paid** (green) — cell says `Paid`, `Yes`, `Done`, `Settled`, `Full`
- ◐ **Partial** (amber) — cell says `Partially paid`, `Partial`, `Advance`, `Deposit`
- ✕ **Not paid** (red) — cell says `Not Paid`, `Unpaid`, `Pending`, `Due`

**Turn it on/off from the sheet** with the **`Settings`** tab (a simple key/value list):

| Setting | Value |
|---------|-------|
| Show Payment | Yes |

Set `Show Payment` to `No` to hide the badge for everyone — no redeploy needed.
(If the `Settings` tab is missing, it uses `CONFIG.SHOW_PAYMENT` in `index.html`.)

### Header wording

The title area is editable from the **`Settings`** tab too:

| Setting | Value | Controls |
|---------|-------|----------|
| Title | Magh Bihu | main heading text |
| Year | 2027 | the gold year next to the title (blank = hide) |
| Subtitle | Bhogali Bihu — Harvest Celebration | the line under the title |
| Header Icons | 🌾🪔🐃 | the emoji row above the title |

Defaults live in `CONFIG.HERO_*` in `index.html`.

### Footer wording

The two footer lines are also editable from the **`Settings`** tab:

| Setting | Value | Controls |
|---------|-------|----------|
| Footer | Lahe lahe • Made with love for our community | the tagline line |
| Footer Note | Data from Google Sheets | the small line before the year |
| Footer Year | 2027 | the year (leave blank to show the current year) |

Change the `Value` cells to whatever you want. Defaults live in `CONFIG.FOOTER_*`
in `index.html` if the rows/tab are absent.

> Note: display **cannot** be controlled by cell/column color — the public Google
> Sheets feed the portal reads returns only values, not formatting. Use the
> `Settings` toggle instead.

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
