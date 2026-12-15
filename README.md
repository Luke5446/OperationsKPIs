# Tibard & Oliver Harvey — Operations KPIs

A single-page board dashboard (`index.html`, Chart.js) for Tibard Ltd. It is password-gated: the
Google Sheet URL it reads is encrypted in the page and only decrypts with the password.

## Where each figure comes from

| Figure | Source | From |
|---|---|---|
| Stock valuation, OTIF, orders despatched, late orders, DPD | **KPI Data sheet** (typed each month) | always |
| On-shore production £ | **KPI Data sheet** (typed) to Sep 2026; from Oct 2026 the garments completed on the **production planner** × the Sage standard cost list pasted on the planner's KPI tab (`stdCosts` in its `data.json`); a finishing-only works order at its code's cost + £1 (the home code carries the bought-in cost since the BULK codes were retired, 27 Nov 2026) | Oct 2026 |
| Garments made (OH / Tibard), works orders raised and completed | **Production planner** `data.json` | Sep 2026 |
| Fabric cut (metres and £), fabric completed £, fabric in WIP, each month as at its **last working day** and frozen there | **Cutting log** `cutlog.json` + production planner; `data/fabric-snapshots.json` once frozen | Oct 2026 |
| Fabric cut before Oct 2026 | KPI Data sheet rows `Fabric Cut Metres` / `Fabric Cost of Usage £` | Apr 2025 – Sep 2026 |
| Clockwork stock bought in, USD, before Sep 2026 | KPI Data sheet (typed; the metric `Off-Shore Production £` was always entered in USD) | — |
| Clockwork stock bought in, USD, containers and units | **Stock planner** `data.json`, `bookedPOs` whose ref starts `C` (container) or `AF` (airfreight), by booked-in date. A `valueUSD` put on the container in the stock planner wins; otherwise each garment is valued at `data/clockwork-prices.json` (USD per garment from the Container Order Template's Data tab) | Sep 2026 |

The cutover months are in `FEED_FROM` near the top of the script. Before a cutover, and whenever a
feed cannot be fetched, the sheet figure is shown and the header badge says which feed is down.

### Feeds

The planner apps publish their state into public GitHub repos; the dashboard reads the GitHub Pages
copy first and `raw.githubusercontent.com` as a fallback. No token is needed.

- `https://luke5446.github.io/Tibard-Productionplan/data.json` — works orders (`WOs`, `completedWOs`) and the
  Sage standard cost list (`stdCosts.costs`, £ per code, pasted on the planner's KPI tab from its
  `sage/80-standard-costs.sql`; `stdCosts.finishAdd` is the £ added to the code's cost for a
  finishing-only works order; a BULK cost still on the list stands in when the home cost is missing). A completed code missing from the list is shown on the tile and in the
  detail table as having no standard cost and is not valued. While the list is empty the sheet figure is shown.
- `https://luke5446.github.io/Tibard-Cutlog/cutlog.json` — the cutting room log
- `https://luke5446.github.io/Tibard-Stock-Planner/data.json` — containers (`bookedPOs`)
- `https://luke5446.github.io/Tibard-Productionplan/index.html` — only for the planner's fabric cost
  list (`FABRIC_PRICES`, standard £ per metre). `data/fabric-prices.json` is a dated snapshot used
  when the page cannot be fetched; `data/fabric-price-overrides.json` adds £/m for codes the list
  lacks (the 25mm webbing), with exact codes winning and prefix rules only filling gaps.
- `data/clockwork-prices.json` — Clockwork USD per garment. Update it when Clockwork sends new
  prices (it is the Data tab of the container order template). A code missing from it is listed
  on the tile and in the detail table as unpriced.

### How the planner figures are worked out

- **Brand** of a garment: a special make uses its Sage company; otherwise a product code starting
  `OH` is Oliver Harvey and everything else (Tibard codes and customer-branded codes) is Tibard.
- **On-shore production £** (from Oct 2026) = each works order line completed in the month: its qty ×
  the Sage standard cost of its code; a line flagged `finishing` on the planner (a Clockwork container garment
  finished in-house) × its code's cost + £1 (a `BULK` cost stands in when the home cost is missing). It is not frozen, so re-rolling the cost list restates
  past months.
- **Works orders completed** = distinct works order refs with a completion in the month; a works
  order with lines of both brands counts once, under the brand of most of its garments.
  **Raised** = distinct refs by the day they entered the planner (`createdAt`, stamped from 7 Sep 2026;
  before that the planned start date, then the print date).
- **Fabric cut** = cut-log lines marked cut in the month (the cutting room's metres where typed,
  else the standard) × the planner's price per metre.
- **Fabric completed** = the planner's own write-off: on every line completed in the month, the
  cutting room's metres (else standard) × the price frozen on the record, mesh and contrast extras
  included.
- **Fabric in WIP** as at a day = lines marked cut on or before that day whose works order was not
  completed by then, valued the same way; plus, while they are still live, works orders printed
  before the log began, taken as cut at standard — as the planner's KPIs tab does. A count of works
  orders the log never had is shown when any exist; a works order split off one that is on the log is
  not counted, as its cloth was cut with the parent.
- **Month end = the last working day** (Monday to Friday, England's bank holidays excluded). The
  month in progress shows figures to date; a closed month shows them as at its last working day.

### Freezing the month

`tools/snapshot-fabric.js` runs every weekday at 10:30 UTC through the `Freeze month-end fabric KPIs`
workflow (`.github/workflows/fabric-snapshot.yml`). The first run after a month's last working day
works out that month's fabric cut, completed and WIP as at that day and commits them to
`data/fabric-snapshots.json`. For the next five working days the month is **settling** (the tile says
"closing"): each run re-takes it, so a cut marked late with its date put back, or a completion booked
on the real day, still lands in the month. After that it is **final** (the tile says "frozen") and the
dashboard shows the stored figures for good, however the feeds change. A mark recorded after its
month was made final is counted in the month it was recorded in, so nothing is lost. To redo a month,
run the workflow by hand with the month in its box, or locally: `node tools/snapshot-fabric.js 2026-10`
(a month still open is refused). A frozen month still shows when a feed is down.

A cut or completion dated on a month-end weekend (after the last working day) belongs to the next
month, so every line is in exactly one month.

The feed maths lives in `kpi-feeds.js`, used by both the page and the freeze job, so the two cannot
disagree.

## Tiles

Click a headline tile (or press Enter on it) to jump to its chart. To come back, click the chart
itself (with a mouse; on a phone a tap shows the tooltip instead), its heading or the **↑ Tile**
button, or any row of its group in the month detail table: the page scrolls back up to the tile the
chart was reached from and flashes it, so there is no scrolling up and down.

## Adding a month to the sheet

Rows are `Date, Brand, Area, Metric, Value` with `Date` as `YYYY-MM`. Values typed by hand each
month: on-shore production £ per brand (to Sep 2026 only), stock valuation, OTIF, orders despatched, late orders, DPD,
and Clockwork USD per brand (`Off-Shore Production £`, or the clearer `Clockwork Stock Bought In USD`).

## Changes

- 2026-12-15 · OTIF panel: when the selected month is before the log began (e.g. Nov 2026 while the log started 14 Dec), the panel now shows the current month's figures with a note instead of an empty box, and the "Open now" line always shows.
- 2026-12-14 · **OTIF from the Order tracker** (`kpi-feeds.js` v1.6). A new panel in Service & stock reads the tracker's `otif-log.json` (published by its editor PC with the daily paste, tracker v2.26): OTIF per brand for the selected month measured against the promised date each order was first seen with, why late orders were late (the tracker's own reasons, share of late orders), how many late orders had the goods on the shelf on the due day (stores / picking), NHSP vs other customers, embroidery vs plain, OTIF by lead-time band, and the orders late right now. The Group OTIF tile shows the log's figure for a month the sheet has no OTIF for yet. NHSP accounts are listed in `data/otif-customers.json` (any account starting NHS counts too). Monthly history before the log began stays on the sheet.
- 2026-11-06 · On-shore production £ valued from the planner's completed garments × the Sage standard cost list the planner publishes (pasted on its KPI tab), from Oct 2026; a finishing-only works order at its BULK code's cost + £1. Sheet figure kept before that and while the list is empty.
- 2026-11-06 · The month shown first is the last closed month (October in November), not the last month typed in the sheet. `kpi-feeds.js` carries a version in its script tag so a deploy is not masked by the browser's cached copy. The on-shore tile says when a month from Oct 2026 is still on the sheet figure.
