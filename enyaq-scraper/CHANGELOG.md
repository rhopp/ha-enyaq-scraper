# Changelog

## 1.4.0

- New **mobile alerts** for matching new Enyaq listings: year ≥
  `alert_enyaq_min_year` (default 2024), price ≤ `alert_enyaq_max_price`
  (default 1 050 000 CZK), optional mileage limit.
- Push is sent through the HA Companion `notify.mobile_app_*` service; each
  listing alerts once (`listing_alerts` dedupe table). Failed pushes retry on
  the next scrape.
- New add-on options: `alert_enabled`, `alert_mobile_service`,
  `alert_enyaq_min_year`, `alert_enyaq_max_price`, `alert_enyaq_max_mileage`.
- Default mobile service is set to `notify.mobile_app_pixel_8_pro` (change it
  in Configuration if your device service differs).

## 1.3.0

- New **AI chat side panel**: floating bubble bottom-right opens a chat drawer on
  every page, with streamed answers and clickable citations to listings/reports.
- The assistant uses bounded read-only tools (`search_listings`, `get_listing`,
  `list_reports`, `get_report`, `market_summary`, `compare_listings`) and never
  gets raw SQL. Citations are validated server-side.
- New `chat_model` setting, default **DeepSeek Flash Latest**
  (`~deepseek/deepseek-flash-latest`), plus `chat_max_tokens` (1200).
- Chat threads are persisted in `chat_sessions` / `chat_messages`.
- "Ask about this report/listing" context prefill is planned for 1.3.1.

## 1.2.1

- Fix "Internal server error" when opening a report that has a previous report:
  `previous.items` was resolving to the Python dict `.items` method in Jinja.
  Reports now show the previous picks' outcome correctly.

## 1.2.0

- New **Reports** tab with a browsable history of periodic market reports.
- Report generation every `report_interval_days` (default 3) at `report_time`
  (default 05:30): market changes since the previous report, price drops,
  cohort medians, and best active offers for Škoda Enyaq and Tesla Model Y in
  non-overlapping ≤600k / 600–700k / 700k–1M CZK bands.
- LLM summary compares the active listings and picks the best option per
  vehicle/band with reasoning; deterministic picks remain if the LLM is
  unavailable.
- New add-on options `report_time` and `report_interval_days`.
- Fix add-on description to say Tesla Model Y (was Model 3).

## 1.1.3

- Second monitored vehicle is **Tesla Model Y** (not Model 3).
  `enabled_vehicles` now defaults to `enyaq,tesla_modely`.

## 1.1.2

- Fix Bazoš pagination after the site changed its page size (20 -> 40 items):
  derive the `crp` step from the first page so offsets stay page-aligned.

## 1.1.1

- Multi-vehicle support: monitor **Škoda Enyaq and Tesla Model 3**.
- New add-on option `enabled_vehicles` (comma-separated keys; default
  `enyaq,tesla_model3`).
- Tesla is scraped from Bazoš and Sauto only (never Škoda Plus).
- Dashboard gains a **Vehicle** filter; branding is now "EV Market Monitor".
- Delta engine is scoped per vehicle, so a Tesla run can never mark Enyaq
  listings as removed.
- Per-vehicle run summary in the persistent notification.

## 1.0.5

- Listing **Details now opens in a popup** (ESC / backdrop / × to close).
- Market page: **expanded filtering** (category, min/max price, min/max year,
  min/max mileage, min SoH, min battery, variant, body, drivetrain, exterior
  trim, design selection, option package, software epoch, heat pump, VAT,
  battery replaced, and feature checkboxes) and **new sorts** (power, SoH,
  battery).
- Fix Bazoš **mileage parsing**: dotted thousands (`48.234 km`), `tkm`/`tis`,
  sanity bounds, and ignore "dojezd/range" mentions.

## 1.0.4

- New per-listing **Details** page (`/listing/{id}`): shows the raw listings row, extracted attributes, options, provenance, derived metrics, full price history, and the captured source text. Linked from the market cards and compare view.

## 1.0.3

- Fix: enrichment aborted the whole batch when OpenRouter returned an empty
  response (`content: null`); now such a response skips just that listing, and
  per-listing failures never abort the run.
- Faster LLM calls: reasoning disabled (effort=minimal) and output token cap,
  with a tighter per-call timeout.

## 1.0.2

- Dashboard: sortable + paginated market list, price-history charts, and a new
  **Changes** overview page (new / price-changed / removed by timeframe).
- New **Compare** page (`/compare`): side-by-side comparison of 2–4 cars with
  normalized attributes (variant, trim, design selection, option package,
  battery, drivetrain, SoH, options) and derived metrics (EUR→CZK price,
  price/1,000 km, % vs same-variant median).
- Listing enrichment (deterministic + derived Enyaq specs), with optional LLM
  extraction via OpenRouter for residual fields.
- New `openrouter_api_key` option (masked) to enable LLM enrichment; leave
  empty for deterministic-only.
- Fix: Home Assistant persistent notifications from the *scheduled* run
  (cron did not inherit the container environment, so `SUPERVISOR_TOKEN` was
  missing and timestamps were UTC).

## 1.0.1

- Fix `init: false` (s6-overlay requires `/init` as PID 1).
- Add `homeassistant_api: true` so persistent notifications work.

## 1.0.0

- Initial release.
- Scrapers: Bazoš.cz (category search + pagination), Sauto.cz (Playwright),
  Škoda Plus (GraphQL).
- SQLite storage with delta engine (new / price change / removed).
- Web dashboard via Home Assistant Ingress.
- Daily scheduled scrape with configurable time.
- Home Assistant persistent notification after each run.
