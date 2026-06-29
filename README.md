# AI Control & Human Security Tracker

> **Status: Proof of Concept (POC v0.1).** This is an early prototype intended to
> demonstrate the concept and data model. It is functional but not production-hardened —
> it ships with bundled sample data and is designed so that someone can pick it up,
> extend the dataset, and host it. Contributions and a production deployment are welcome.

A consolidated, source-cited record of frontier AI developers' published policies,
frameworks, and commitments relevant to **human security** and **meaningful human
control**.

This tracker **documents observable practices — it does not certify safety and does
not pass judgement.** It presents consolidated data: who has committed to what, with
links to the original sources, to support learning, accountability, and governance
discussions.

## Purpose

The tracker is built to help answer four questions:

1. **What loss-of-control (LOC) relevant risks are being monitored?**
2. **What human control mechanisms are in place** to prevent, detect, or respond?
3. **What evidence exists** that these mechanisms are operational?
4. **Where are gaps, ambiguities, or control-degradation risks** emerging?

It does not predict future outcomes — it documents observable, source-cited signals.

## What it shows

The UI has five views (tabs):

- **Overview** — loss-of-control (LOC) indicators: scheming, manipulation, deception,
  self-preservation, goal misgeneralization, drift, recursive self-improvement.
- **Developers** — frontier AI labs, their published safety frameworks, and the
  commitments mapped to them, each backed by cited evidence.
- **Controls** — operational control items across **deployment, safety, governance, and
  incident response**, with the developer commitments mapped to each.
- **Mapping Matrix** — LOC indicators cross-referenced against controls and indication
  types.
- **References** — research, frameworks, and observatories informing the tracker,
  grouped by mitigation theme.

Current sample dataset: **7 LOC indicators · 19 control items · 6 developers ·
11 commitments · ~35 references**. All counts grow as data is added.

## Tech stack

- **React 19** + **Vite 8** — a single-page app, no router, no backend.
- **Plain inline styles** (no UI framework) plus a small amount of scoped CSS.
- **Static & self-contained** — all data is bundled at build time; the production build
  is just static files. An optional Google Sheet mode (below) adds live data with no
  server.

Requires **Node 20+** (Vite 8).

## Develop

```bash
npm install
npm run dev      # local dev server (http://localhost:5173)
npm run build    # production build → dist/
npm run preview  # preview the production build
npm run lint     # eslint
```

## Project structure

```
src/
  App.jsx                  # the entire UI (tabs, views, styles, REFERENCES list)
  main.jsx                 # mount point
  index.css                # global resets
  sheet.js                 # optional Google Sheets live-data loader
  data/
    schema.ts              # the data model — types are load-bearing, read this first
    indicators.json        # LOC indicators
    control_items.json     # control items (Controls tab)
    developers.json        # developers + their frameworks
    commitments/*.json     # one file per developer; the tracker's atomic records
scripts/
  export-csv.mjs           # generate Google Sheet seed CSVs from the bundled JSON
.github/workflows/         # GitHub Pages deploy workflow
```

## Data model

The schema lives in [`src/data/schema.ts`](src/data/schema.ts) and is the best starting
point for anyone extending the data. Core entities:

| Entity | What it is |
|---|---|
| **LOCIndicator** | A loss-of-control risk being monitored (severity, definition, gaps). |
| **ControlItem** | A control mechanism, grouped into a `domain` (deployment / safety / governance / incident). |
| **Developer** | A frontier lab/deployer and its published `Framework`s. |
| **Commitment** | The atomic unit: *developer × control item*, with a claim, status, and cited evidence. |
| **Evidence** | A source-cited proof attached to a commitment (eval, red-team, monitoring, incident). |

Each commitment carries a **status** on a ladder of trust:

```
committed → implemented → evidenced → externally_audited        ( gap = no claim / contradicted )
```

`evidenced` and above require at least one `Evidence` entry with a working source URL.

## Data sources — bundled JSON vs. live Google Sheet

Content lives in two interchangeable places:

1. **Bundled JSON** in [`src/data/`](src/data/) — the default; ships with the build.
2. **A live Google Sheet** — optional; when configured, the site reads from it at
   runtime (no backend, no API key) and falls back to the bundled JSON if the sheet
   is unreachable. A status badge in the header shows the active source
   ("Bundled data" vs. "Live from Google Sheet").

The Google Sheet mode lets a **non-technical editor update content** (including the
Controls) without touching the code — changes appear on the next page load.

### Connecting a Google Sheet (optional)

1. Generate seed CSVs from the bundled data:
   ```bash
   npm run export-csv   # writes one CSV per tab into ./sheet-seed/
   ```
2. Create a Google Sheet with **6 tabs named exactly**: `Indicators`, `ControlItems`,
   `Developers`, `Frameworks`, `Commitments`, `Evidence`.
3. In each tab: **File → Import → Upload** the matching CSV → *Replace current sheet*.
4. **Share → Anyone with the link → Viewer.**
5. Copy the sheet ID from its URL
   (`https://docs.google.com/spreadsheets/d/`**`<ID>`**`/edit`) into `SHEET_ID` in
   [`src/sheet.js`](src/sheet.js).

Edit rows in the sheet, reload the site, and changes appear. List cells (e.g. a
commitment's indicators) use `|` between items.

> Note: `SHEET_ID` is read at build time. The *content* of the sheet is live, but
> pointing the app at a *different* sheet requires a rebuild.

## Deploy

### GitHub Pages (current)

A workflow at [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml) builds and
publishes on every push to `main`.

1. Push this project to a GitHub repository.
2. In the repo: **Settings → Pages → Build and deployment → Source: GitHub Actions**.
3. Push to `main` (or run the workflow manually). The site publishes to
   `https://<user>.github.io/<repo>/`.

The Vite `base` is relative (`./`), so the build works under any repo path or static
host without extra configuration.

### Any static host

Because the build is plain static files, `dist/` can also be served from Netlify,
Vercel, Cloudflare Pages, S3, or any web server.

### WordPress (planned)

The app is a self-contained static SPA, which makes it embeddable in WordPress. A
packaging path — a small plugin exposing an `[ai_control_tracker]` shortcode, with the
component's CSS scoped to its container — is planned but **not yet implemented**. Until
then, an iframe embed of the static build is the simplest option.

## Extending the tracker (for the next maintainer)

- **Add/edit content:** either edit the JSON in [`src/data/`](src/data/) directly, or use
  the Google Sheet workflow above. Keep `id`s stable — commitments reference developers,
  control items, and indicators by `id`.
- **Add a developer:** add an entry to `developers.json` and a
  `commitments/<developer>.json` file.
- **Read the schema first:** [`src/data/schema.ts`](src/data/schema.ts) documents every
  field and the status ladder.

## Known limitations (POC)

- Dataset is a small illustrative sample, not comprehensive.
- No automated source-link checking or freshness validation yet.
- No tests.
- References are maintained inline in `App.jsx` rather than in the data layer.
- WordPress packaging is not yet built (see above).

## Disclaimer

This tracker documents publicly observable practices and control-relevant signals. It
**does not certify safety, audit developers, or predict outcomes.** Always consult the
linked primary sources.
