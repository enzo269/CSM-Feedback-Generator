# CSM Feedback Generator — BNL Ops · Seedtag

A single-page tool (Claude artifact) that turns one or more **CRM IDs** into a ready-to-post **campaign feedback for the CSM**: it reads delivery and KPIs from BigQuery, the booking from Jira, the performance internal report from Google Sheets and targeting insights from the data lake, then asks Claude to write a human, "real" feedback (not a data dump) that is posted as a Jira comment.

Owner: Enzo (Operations Market Lead BNL). Live artifact: https://claude.ai/artifact/5Fe2486gYwq4stpRzuacs8 (shared with the Seedtag org).

---

## 1. Features

| Tab | What it does |
|---|---|
| **Feedback** | CRM IDs (chips) · *Browse live campaigns* (all live BE+NL campaigns, filter by ops / CSM / "to watch") · feedback type (Auto / Mid-flight update / End-of-campaign report) · focus period (default whole flight) · extra KPI files (PNG, JPG, Excel, CSV — for tables: pick the columns, the calculation (sum / average / min / max / last), ratios (sum ÷ sum), an optional split column and a "how to read it" note; the page computes the figures exactly and sends only those; saved per report type as **file templates**, applied automatically to files with the same columns) · **BNL benchmark** per format on each card · free context · per-campaign cards (status + reason, KPI vs target, daily chart vs daily goal, projection & budget at risk, since-last-update deltas, flight insights) · generated feedback with styles **Factual** (default) / **Short** / **Detailed**, Edit/Preview, select-a-passage comment bubble (Fix + "Remember"), Learn from my edits, Regenerate, Copy, **Export PDF**, **Post as Jira comment** (with @mention of the CSM) · History (5 latest, "show all"; a saved feedback reopens editable, copyable, exportable and postable) |
| **Monday drafts** | Selection of CRM IDs to draft every Monday (add / remove) · list of drafts (flagged first, ops filter, delete one / posted / all) · click a draft → opens it in Feedback with refreshed figures |
| **My preferences** | Style rules applied to every feedback (toggle, edit by double-click, delete, add) · approved examples (feedbacks posted to Jira; the 3 latest are used as style models; deletable) |

### Feedback types
- **Mid-flight update** — concise, factual, **no recommendations**.
- **End-of-campaign report** — whole flight: final delivery vs booking, KPIs vs targets, evolution, **Where it performed** (bullets: Contexts / Publishers / Devices / Strategies), **Recommendations for next time**.
- **Auto** — end report if every selected campaign has ended, update otherwise.

### Styles
- **Factual** (default) — one bullet per metric "Metric: value vs target → verdict", then one conclusion sentence.
- **Short** — 1–2 sentences per campaign, max 2 figures.
- **Detailed** — a short narrative paragraph per campaign, max 5 figures, each interpreted.

---

## 2. Data sources

| Source | Connector (display name) | Used for |
|---|---|---|
| Semantic layer on BigQuery | `business-data-cube-mcp` → `run_query` | Direct & PMP delivery, pacing, KPIs, live campaigns, Buying Engine strategies |
| Jira | `Atlassian Rovo` → `searchJiraIssuesUsingJql`, `addCommentToJiraIssue` | Booking ticket (BNL), performance ticket (PT), KPIs, CSM, posting |
| Google Drive | `Google Drive` → `search_files` | Finding the performance internal report |
| Google Sheets | `Google Sheets` → `get_values` | Reading the internal report |
| Data lake (Trino) | `adx-data-toolbox` → `trino_query` | Contexts / publishers / devices (post-campaign analysis) |

Jira cloudId: `f27c696c-ab8c-4c73-896e-079ad4bb1763` (seedtag.atlassian.net).

### 2.1 Cubes (business-data-cube-mcp)
- `direct_product_line_delivery_tz` — **Direct** product line (CRM ID) per day: `salesforce_crm_id`, `product_line_name`, `am` (= CSM), `adops` (= ops), `advertiser`, `agency`, `product`, `payment_method`, `payment_value`, `booked_revenue`, `currency`, `first_kpi`, `first_kpi_value` (**fraction**, 0.006 = 0.6%), `start_dt`, `end_dt`, `days_left`, `salesforce_configured_units`, `units_accumulated`, `units_goal` (daily goal), `units_pacing_ratio` (pacing % to date), `ctr_accumulated` / `vw_accumulated` / `vtr_accumulated` (**already %**), `budget_at_risk`, measures `impressions`, `clicks`, `units_delivered`, `ctr`, `vtr`, `vw`.
  - ⚠️ `salesforce_units_delivered_ratio_projected` is a **month-end** projection — not used.
- `pmp_product_line_delivery_tz` — **PMP**: same idea with `salesforce_configured_impressions`, `impressions_accumulated`, `impressions_goal`, `impressions_pacing_ratio`, `adserver_*_accumulated`, `gross_revenue_spent_ratio`.
- `direct_flight_delivery_tz` — `external_execution_id` per CRM ID (to query the data lake).
- `buying_engine_deliveries_utc` — **strategies** (`strategy_name`) with impressions, clicks, viewable/measured, video starts/completions. Max **14 days per query** → the tool queries the flight in 14-day chunks (max 8).
- Delivery history window: **365 days** (`HISTORY_DAYS`), CRM IDs queried in batches of 10 (`CRM_BATCH`) to stay under the 5 000-row limit. For a flight that started earlier, cumulative totals and pacing still cover the whole flight; the daily chart and weekly insights start 365 days ago (flagged on the campaign card and in the prompt).
- Dates ("today", "yesterday") are computed in **Europe/Madrid**.
- **BNL benchmark**: one query per session on `direct_product_line_delivery_tz` grouped by `product`, BE+NL, last **90 days** (`BENCH_DAYS`), impression-weighted `ctr` / `vtr` / `vw`; formats under 300 000 impressions are ignored (`BENCH_MIN_IMPS`). Sent as `bnl_benchmark`; the feedback compares the main KPI to it in one clause when the gap is meaningful.

### 2.2 Jira
- **BNL AdOps - Bookings** (`project = BNL`): summary starts with the CRM ID (`293425 | …`).
  - `customfield_11704` CRM ID · `customfield_11781`/`11782` First KPI name/value · `customfield_11783`/`11784` Second KPI · `customfield_12217` CSM (user, `accountId` used for @mention) · `customfield_11759` booked impressions · `customfield_10901` start · `duedate` end · `customfield_12051` Ad Manager link.
- **Performance Traders** (`project = PT`): summary does **not** contain the CRM ID → search `cf[11704] ~ "<id>"`.
- Search used: `project in (BNL, PT) AND (summary ~ "\"<id>\"" OR cf[11704] ~ "<id>")`.

### 2.3 Performance internal report (Google Sheets)
- Performance campaigns on **DV360** are **not** in the cubes.
- File = spreadsheet whose title starts with `<PT key>__` (e.g. `PT-7965__Emirates__…`); ignore `PT-XXXX_REPORTING` / `_OPTIMIZATION`.
- Tabs read: `input_jira!A1:B10` (price type, price, dates, budget, KPI, KPI value), `dCPX!A1:S502` (Budget, Daily advertiser target, "Total pacing index", "Yesterday pacing" + label, Total row, daily rows: Impressions, Clicks, **Client's spent**, Client's CPC/CPM, KPI = visits, CPX = cost per visit), `metrics!A1:AB80` (tactics breakdown).
- **Never** use or show media cost / margin.

### 2.4 Targeting insights (data lake)
Table `st_datalakehouse.lab.post_campaign_analysis_view_v2`, filtered by `execution_id` (from `direct_flight_delivery_tz.external_execution_id`) and date. Aggregated by `result_context_categories_tier1` (context), domain of `canonical_url` (publisher), `device`.
- CTR = `ad_click / ad_impression` · VTR = `video_complete / video_play` · Viewability = `ad_view_1s50 / ad_view` (display) or `ad_view_2s50 / ad_view` (video).
- Only Seedtag-served campaigns (direct / Buying Engine). Not available for DV360 performance.

---

## 3. Business rules

- **Under pacing** = delivered below the daily goal for **N consecutive days** (default 3, setting).
- **To watch** = pacing < 95% or a KPI below target (performance: internal report says under/over pacing, or KPI off target).
- **Projection / budget at risk** = (delivered + days left × **average of the last 3 days**) / booked; budget at risk = booked revenue × (1 − projection).
- **Direct** never delivers above 100% of booking (projection capped at 100%). **PMP** can run ahead early and usually ends around **90–95% of the budget** (fees) — normal.
- **Buying Engine strategies are always given** when the campaign has some: one bullet per strategy (share of impressions + the metric of the first KPI: VTR, CTR or viewability), then one sentence on which carries the volume and which performs best. Mandatory in every type and tone, not affected by the preferences that leave out metrics.
- Mid-flight updates: **no recommendations**. End reports: recos from 3 levers only — (1) capitalise on what worked (strategies, contexts, publishers, devices), (2) add formats (video/CTV if display, display/CTV if video), (3) more budget next time **only** if delivery went fine. **Never recommend changing or adding creatives.**
- No signature (Jira shows the author). The feedback is written as `AUTHOR` (constant at the top of the script, "Enzo"). English. Jira markdown.
- Each data source can fail on its own: if BigQuery, Jira, a Gsheet or the data lake doesn't answer, the tool keeps going with the others and shows a warning (a CRM ID with no data because BigQuery was down is shown as **BIGQUERY DOWN**, not NO DATA).
- UI colours: Seedtag palette only (white, cream, coral, black, 5 greys). Statuses: on track = black, to watch = coral outline, under pacing = coral, not started = light grey, ended = dark grey.
- Default preferences: see `config/default-preferences.json`.

---

## 4. Artifact database (owner-only)

| Path | Content |
|---|---|
| `feedbacks/<id>` | History: `ts`, `crms`, `label`, `feedback`, `mode`, `jira` (per-CRM `key`, `url`, `csm`, `csmId`, so a reopened feedback can be posted with the @mention), `statuses`, `snap` (per-CRM snapshot used for "since last update"), `posted` |
| `examples/<id>` | Approved feedbacks (saved when posted) and hand-picked models (`manual: true`, added in My preferences): `ts`, `mode`, `crms`, `text` |
| `style/rules` | `{ rules: [{ text, on, ts }] }` — My preferences |
| `drafts/<batch>_<crm>` | Monday drafts: `ts`, `batch`, `crms`, `csm`, `ops`, `label`, `flag`, `status` (new/posted), `mode`, `text` |
| `config/watchlist` | `{ crms: [...] }` — campaigns to draft on Mondays |
| `filetemplates/<slug>` | How to read a type of extra KPI file: `name`, `sheetName`, `cols` (`{column: sum/avg/min/max/last}`), `ratios` (`[{name, num, den, pct}]`), `split`, `note`, `excl` (`[{col, op: contains/equals/blank, val}]`), `keepAuto` |

---

## 5. Publishing / editing the artifact

The page is one self-contained `index.html` (CSS + JS inline; libraries from cdnjs: SheetJS, html2canvas, jsPDF).

1. Edit `index.html`, commit and push to this repo.
2. Republish the file to the live artifact (https://claude.ai/artifact/5Fe2486gYwq4stpRzuacs8) from Claude with the Artifact tool, passing that URL so the link stays the same. The artifact is shared with the Seedtag org: viewers get the update immediately.
3. Capabilities are stored with the artifact and kept on republish. `config/capabilities.json` mirrors them; when adding a capability, publish with the new full declaration.
4. Connector names at the top of the script (`CUBE_SRV`, `JIRA_SRV`, `DRIVE_SRV`, `SHEETS_SRV`, `ADX_SRV`) must match the **display names** of the connectors in the viewer's Claude.

### Working with someone outside the Claude team
- An artifact can only be edited by people of the owner's Claude organization. A collaborator from another Claude team works through this repo: open a PR on `index.html`, then the owner republishes; or the collaborator publishes their **own copy** in their Claude (their own artifact, own database, own connectors).
- The connectors use the **viewer's** credentials: a collaborator needs access to the same data (Seedtag cube, Jira, Drive, data lake) and the same connector display names (or adapt the constants).

### Collaboration workflow
This repo is the single source of truth for the code. Each published artifact (the owner's, and any collaborator's copy) is a separate deployment with its **own database** (history, preferences, drafts): changes in one artifact never reach the repo or another artifact on their own.

1. **Never commit to `main` directly.** Create a branch, commit, open a pull request. Recommended: protect `main` (*Settings → Branches → Add rule → Require a pull request before merging*).
2. **Keep PRs small and merge them quickly** — almost everything lives in one `index.html`, so long-lived branches conflict. Say who is working on which part (prompt, data fetch, UI…).
3. **Pull/download the latest `main` before starting** a change.
4. **After a merge, each person republishes their own artifact** from `main` (same URL, same capabilities from `config/capabilities.json`). Nothing republishes automatically.
5. **Shared artifact (one URL, shared data):** only possible when both people are in the same Claude organization. The owner then shares the artifact with edit access, and the `db` rules in `config/capabilities.json` must be relaxed from `owner` to `admin` for the paths that should be shared.

---

## 6. Scheduled task (Monday drafts)
See `scheduled-task/monday-drafts-prompt.md`. Currently **disabled**.

## 7. Changelog

**2026-11-20**
- Prompt: removed contradictions (bullets vs paragraphs now follow the chosen style; metrics with no value or no target are left out).
- Data loading keeps going when a source fails (BigQuery, Jira, Gsheet, data lake) and shows the warnings after the results.
- Dates in Europe/Madrid instead of UTC; no more `NaN` projection on performance campaigns without spend; history window 180 → 365 days, with the limit shown in Settings and on the card.
- Targeting insights and Buying Engine strategies fetched in parallel.
- History: a saved feedback reopens editable, copyable, exportable and postable on its Jira tickets.
- Removed the Signature setting (author name is the `AUTHOR` constant).
- Seedtag palette only (no more green / amber / blue).
- Fix: strategies were never read — the UTC cube `buying_engine_deliveries_utc` appends a "Timezone: …" note after its JSON, which broke parsing; the note is now ignored.
- Buying Engine strategies are always given in the feedback (one bullet per strategy with share and KPI metric).
- PDF export: pages break between paragraphs, table rows and campaign cards (a card that fits on a page is never split); wide tables wrap; very long reports keep their end (resolution lowered instead of truncated).

**2026-12-27**
- Excel dates: date cells are stored as day counts (46374 = 18/12/2026); they are now read as dates, so a Date column can be used in "Split by", by day or by week, in time order (never cut to the 25 biggest groups).
- XPLN exports (`day`, `attention_rate_3s`, `impressions`) are set up on their own: attention 3s and attention time weighted by impressions, week by week.
- New calculation "Wtd avg" (average weighted by impressions) for rate columns, and units "% (×100)" and "seconds".
- Suggested viewability ratio uses Measured Ads (IAS's own definition), not "Eligible Ads For Viewability Measurement"; brand safety is suggested too.
- Free context = requests with top priority over the rules: "X from the IAS report only" removes our own figure for X everywhere, and an evolution asked for is given.
- What Claude couldn't do (figures missing from the files or images, images not sent) is listed under the feedback in "Not in the feedback"; it is never posted.
- "More budget" is only recommended for lines delivered in full that reached every KPI target.
- Figures covering several campaigns go in their own section, not inside the first campaign's.
- Regenerate always writes a new text (the answer was cached for 5 minutes).

**2026-12-07**
- PMP budget at risk is measured against the usual 90% finish (fees), not 100%: projected at 85% → 5% of the booking at risk, not 15%.
- Full logic review. Fixed:
  - Fixed-price performance (CPM / CPC): the internal report's dCPX tab (dynamic prices only) is no longer used — budget = delivered impressions or clicks × price, from BigQuery.
  - Monthly goal period: flight end from days_left_fluid (days_left stops at the month end).
  - A line projected short of the booking is never ON TRACK (it was when pacing to date was still ≥ 95%).
  - "Catching up" only for a line that is actually behind (pacing < 95%).
  - Start date passed with no delivery: NOT DELIVERING (was NOT STARTED, with the whole booking "at risk"); no projection before the first delivery.
  - Ended with the last days not loaded: "delivered so far", no under-delivered verdict or shortfall; data-freshness rule now applies to end reports too.
  - Ended at 99.95%+: 100% everywhere, no shortfall. Ended lines no longer list daily-goal / pacing reasons.
  - CTV: no CTR in strategies, daily data or focus averages, no comparison with the standard-video benchmark.
  - Belgium FR/NL PMP: a line on track on its own is TO WATCH when the shared budget is projected under 90%; combined projection no longer capped at 100%.
  - Jira KPI targets written as fractions ("0.7" for 70% VTR) are scaled; second KPI gets its real unit; no duplicate KPI row (first KPI "CTR" + auto "CTR").
  - Focus-period averages are impression-weighted and labelled as such (KPIs are whole-flight).
  - Client report numbers: "0,125" is 0.125, not 125. A file added with a single CRM in the run applies to it; with several, Claude uses it only for the matching campaign.
  - Internal report dates (dd/mm/yyyy) are converted before comparison; unicode minus in the pacing index kept; the sheet's KPI column is named after the KPI (not always "Visits").
  - Ended PMP: deal split only, no "N of N delivering".
- Performance lines with a monthly goal period: BigQuery gives the current month's dates, booking and pacing (a 19/11 → 04/12 line showed 01/12 → 31/12 with December's share only). The flight is now rebuilt: end = last day + days left, start = first delivered day, booked = booked revenue / unit price, pacing on a straight line.
- Catching up: a line below its daily goal for days but whose current pace (last 3 days) covers the units per day needed to finish is TO WATCH, not UNDER PACING; the feedback says "catching up (≈X/day vs Y/day needed)" instead of "behind".
- CTV is also detected from the line name (BigQuery often books CTV as "Standard Video"): no CTR on CTV, not even as a booked KPI.
- Client report files are called "the client's report" in the feedback (it's read by the CSM), never "your report".
- Lines with no daily goal in BigQuery (PMP floor deals): pacing is estimated on a straight line over the flight, so a line projected at 62% is TO WATCH instead of falling through to ON TRACK.
- PMP just under its daily goal with pacing and projection at 90%+ is no longer UNDER PACING: the card says "usual PMP fee gap" and the feedback explains it's the fees.
- Belgium FR / NL pairing now applies to PMP lines only (direct FR and NL lines have separate budgets and are judged on their own).
- Belgium FR / NL: back to one section per CRM ID (the prompt allowed merging both lines into one section); the combined pacing is a short clause in each line's delivery bullet.
- Performance campaigns without an internal report: figures now come from BigQuery (`performance_product_line_delivery_tz`) when the CRM ID is neither a direct nor a PMP line. Fixed CPC / CPM pace on clicks / impressions; dynamic prices (maxCPM, dCPC) pace on client spend in €. Budget at risk, projection, CTR and viewability as for direct. When an internal report exists it's still attached on top. Cost-per-visit / lead KPIs show their target (in €) but no actual, since visits aren't in BigQuery.
- "… currency" and "… number" KPI targets are no longer multiplied by 100 (a €2 cost per visit showed as 200%).

**2026-12-02**
- PMP lines running on several deals: the card and the feedback show how many deals are delivering, each deal's share of impressions, and which deal isn't delivering (no impressions in the last 3 days with data; for an ended flight, none at all). Source: `pmp_deal_delivery_tz`. A single deal is never mentioned.
- No comparison with the previous update in the feedback any more (the "Since last update" line stays on the card, for you only).
- Rule "+" button: always answers — "Rule added", an error with its code, a notice after 10 s if the database doesn't answer, or "type the rule first".

- Factual feedbacks tightened: no summary sentence or per-campaign opening line (the header carries the status), one Delivery bullet with delivered, pacing and projection together, a conclusion only when it adds something.
- Header status and text can't contradict each other; a campaign behind to date but projected to deliver in full (98% direct, 90% PMP) and with no KPI below target is now ON TRACK.
- Empty sections are dropped ("Where it performed" without targeting data, no "no data available" lines). Strategies left out when there is a single one; an even split is one line.
- "What we usually see" benchmark only for the main KPI, quoted once. No CTR on CTV.

**2026-12-01**
- Ended campaigns below 100% are no longer "on track": status shows one decimal (99.4%, never rounded up to 100%), the card says "under-delivered", the prompt gets the shortfall in units and a rule to say so.
- No day-by-day story in feedbacks: no first-day volume vs goal, no "on or above goal from <date>", no CTR trend over time. Cumulative figures only; the daily data only backs the end-report recommendations.

**2026-11-30**
- Messages (errors, confirmations) now show as a floating banner on every tab — before, they were added to the Feedback tab only, so a failed rule save on the Preferences tab was invisible. Adding a rule that already exists says so.
- Budget at risk only when money will really be left: none when a direct or performance campaign is projected at 98%+ (it will deliver in full) or a PMP at 90%+ (usual PMP finish). Claude doesn't mention budget at risk when there is none.
- Performance (direct) projections are capped at 100%, like direct.
- KPIs without a target: the feedback never mentions a missing target (no "no target set", no "vs —"); Factual tone writes just "Metric: value".
- Belgium FR / NL: the French and Dutch lines of one campaign (same order code, format, buying and flight; language read from the line name: FR, NL, BE FR, BE - NL, BENL…) are paired. The card shows combined delivery, pacing and projection; a line behind is shown ON TRACK · FR + NL when the pair is on track; Claude judges delivery on the combined figures (budgets are fluid).
- Extra files are now "Client report": the panel says so, report KPIs show "· client report" on the card, and Claude calls them "your report" / "the client report" and keeps them apart from our BigQuery figures.

**2026-11-27**
- Fix: the BigQuery connector cuts long answers (e.g. only the first 11 days of a flight, with a note asking for the next offset). Cube queries now fetch every page, so daily data, cumulative delivery, pacing and KPIs go up to yesterday again.
- Late BigQuery data: when the last day with delivery data is before yesterday (or before the end date of a flight that just ended), the campaign card shows a "Data only up to dd/mm" warning, the reason is listed under the status, and Claude is told not to call the campaign under-pacing on that basis.

**2026-11-25**
- Extra KPI files: the header row is now the widest mostly-text row in the first 40 lines, so CM360 / DV360 exports with report set-up lines above the columns (Date/Time Generated, Date Range, MRC Accredited Metrics, "Report Fields"…) are read correctly; those lines are listed as excluded set-up. Cleaned tables are cached, so the setup dialog stays fast on big reports (19 000 rows: ~25 ms per click instead of ~400 ms).

**2026-11-24**
- Fix "NO DATA" everywhere: the BigQuery (Cube) connector now answers in a columnar format `{"columns": [...], "rows": [[...]]}`; the page converts it back to rows (for every query tool). Cards showing NO DATA have a "What BigQuery answered" box for debugging.
- More tolerant reading of BigQuery answers: JSON wrapped in extra fields or text, and columns named "cube.member" instead of "cube__member", are now read instead of showing "No data". Raw answers are logged to the console ("cube answer") for debugging.
- A BigQuery answer that isn't rows (e.g. an access message from a colleague's connector) is now shown as an error instead of silently becoming "No data".
- Colleagues: when someone other than the owner opens the page, the feedback is written in their name (user capability, profile scope) and history / preferences are shown as Enzo-only instead of failing. Connector errors now say what to do (connector not connected, access declined, sign in again).
- France opened: "Browse live campaigns" now lists BNL + France (Country sold), with a Market column and an "All markets / BNL / France" filter. The benchmark is per market: BNL (Belgium + Netherlands, impression-weighted) or France, picked from the campaign's Country sold; the prompt field is now "market_benchmark". Jira lookup still only searches the BNL and PT projects.

**2026-11-23**
- "Fetching data for…" loader: the four team avatars pass a small chart to each other, each one hopping as it catches it (static with reduced motion).
- Buttons: lift on hover, press on click, clear keyboard focus ring, shimmer while a button is working (Generate, PDF, Fix…), small pop on "Copied ✓"; tabs, tone pills, column buttons and × also react on hover. All motion off with reduced motion.
- Under each generated feedback, a team avatar with a speech bubble in Spanish reminds to double-check the figures before sending (not included in the PDF).
- Design: team avatars (one embedded image sprite) in the header, on the empty state and as a hopping "Writing the feedback…" loader (static when reduced motion is on).
- Report KPIs (columns and ratios picked in the setup dialog) now appear in the campaign card's KPI table, marked "· report". Each one has a unit: number, € or % (× 100), saved in the template and sent to Claude with the figure. Fixed a "−NaN pts" gap when a KPI has no target.
- Writing: sentences no longer open with "One campaign" / "The campaign"; campaigns are referred to by advertiser or product name (artifact and Monday drafts).
- Extra KPI files (Excel/CSV): setup dialog (large window: per-column calculation buttons, suggested ratios CTR / viewability / VTR detected from the column names) with exact calculations done by the page (no more 25 000-character truncation when columns are picked), ratios, split by column, "how to read it" note, file templates saved in the DB and applied automatically. Semicolon CSVs and European number formats are read correctly. Without a picked column, the raw file is still sent (truncation now flagged).
- Extra KPI files: report set-up lines (DV360/CM360 footer: Report Time, Date Range, Group By, Filters…) and total rows (all dimension columns blank, or "Total") are excluded automatically — the DV360 total row used to double the sums. Excluded rows are listed in the setup window; extra "Exclude rows where <column> contains / is / is empty" filters, saved in the template (`excl`, `keepAuto`).
- BNL benchmark per format (last 90 days) on the campaign card and in the prompt.
- More human writing: sections vary their opening and structure, ideas are linked with natural connectors, a longer list of banned AI phrasing, and the feedback ends with one forward-looking line instead of a recap. Approved examples are now the voice reference (up to 5, followed over the style defaults), and you can paste hand-picked models in My preferences → Approved examples (`examples/<id>` with `manual: true`, used first). Same rules in the Monday drafts prompt.

**v1** — first version.

## 8. Repo layout
```
index.html                         the artifact page
config/capabilities.json           capability declaration (connectors, Claude, db rules, downloads)
config/default-preferences.json    style rules currently in My preferences
scheduled-task/monday-drafts-prompt.md
```
