# VicOne Europe Review Dashboard

Private local dashboard for bi-weekly Europe team and leadership reviews.

## Files

- `index.html` — dashboard UI and interactions.
- `data.js` — **canonical data source**. Edit this file; all views reuse it.

## Use

Open `index.html` locally in a browser. No server, login, network connection or synchronization is required.

Add records to `data.js` using these fields where relevant:

```js
{
  name: "Account or project name",
  status: "On track | At risk | Blocked | Not started",
  classification: "confirmed | reported | proposal | unknown",
  summary: "Short current update",
  contact: "Only if source-backed; otherwise omit",
  nextAction: "Next action",
  owner: "Owner",
  date: "YYYY-MM-DD or explicit unknown",
  source: "File, note, CRM export or meeting date",
  reviewDate: "YYYY-MM-DD",
  notes: "Supporting detail",
  revisionHistory: "What changed and when"
}
```

Do not infer deal values, CRM stages, commitments or missing contacts. Keep research coverage in `campaigns` or `partnerships`; keep commercial/outreach records separate and source-backed.

## Tested interactions

The dashboard includes responsive CSS for desktop/mobile layouts, tab navigation, searchable/filterable cards, expandable supporting detail, focused Meeting view, previous/next buttons, keyboard navigation (`←`, `→`, `E`), TXT meeting brief export, JSON snapshot export and CSV action-list export.

## Review structure

The current visual system is adapted from the supplied `marketing-slide.zip` plugin: VicOne dark content background, Inter typography, red/purple gradient accents, muted blue secondary text, strong-statement section bars and translucent card treatment. The plugin is used as a visual reference; no slide-template pages are embedded into the HTML dashboard.

The dashboard still answers the CEO-review questions directly: What changed? What progressed? What is the future opportunity or consequence? What happens next? It separates internal commitments and working consensus from customer/commercial commitments, and includes a feedback slot for Max.

## Refresh workflow

The header includes **Refresh via Hermes**. When the dashboard is opened inside Hermes, the button sends a read-only refresh request for MyGraph (email, calendar and Teams) and HubSpot. Hermes must have the authorized VicOne-Pilot MCP connections available; the standalone GitHub Pages page cannot access MCP directly. The refresh request must update the existing `data.js`, preserve provenance/classifications, and avoid sending messages or changing CRM records.

No recurring heartbeat job is configured yet because this session is running under the default Hermes profile, while the requested MyGraph/HubSpot access is described as belonging to the VicOne-Pilot profile.
