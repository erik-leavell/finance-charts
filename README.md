# Notion-embeddable finance dashboard cards

31 self-contained HTML chart cards mirroring the in-app finance dashboard, restyled with the graphy storytelling approach.

Each `*.html` file in this directory is standalone (inline CSS, ECharts loaded from CDN, no build step). Drop them in a Gist, push to GitHub Pages, or host anywhere static. Copy the raw HTML URL and paste it into Notion via `/embed`.

## Embed workflow

1. Pick a card from the table below.
2. Push `charts/` to a GitHub Pages-enabled repo, or paste the file into a Gist and view raw.
3. Copy the raw HTML URL.
4. In Notion: type `/embed`, paste the URL.

## What "graphy thought process" means here

Every card follows the same commentary structure:

1. **Headline number** at the top (the single number that matters most), with a trend arrow and a comparison value.
2. **Insight-led title** with a `==highlighted phrase==` rendered as a colored chip. The eye lands on the highlight first.
3. **Subtitle** carrying the period, baseline, and unit context (what the title can't).
4. **Annotation callouts** on the chart only where they drive the story (peak, trough, inflection, named event). Max three per chart.
5. **Reference lines** for targets, benchmarks, or floors (FY27 plan, 100% retention, 3x LTV:CAC bar).
6. **Caption** below the chart with one to two sentences of "so what" framing, also using `==highlights==`.
7. **Source** in the footer, always.

The data shapes match the in-app cards today, just restyled. To wire live data, edit the dict literals in [scripts/build-graphy-cards.py](../scripts/build-graphy-cards.py) and re-run `python3 scripts/build-graphy-cards.py`.

## Cards

### Overview

| Slug | Type | Story |
| --- | --- | --- |
| [overview-run-rate-composition](overview-run-rate-composition.html) | area-stacked | Run rate composition: CARR vs UARR over 8 quarters |
| [overview-cash-and-runway](overview-cash-and-runway.html) | combo | Cash balance line + burn bars, dual axis |
| [overview-nrr-trend](overview-nrr-trend.html) | line | NRR vs world-class 120% reference |
| [overview-arr-per-head](overview-arr-per-head.html) | line | Revenue efficiency per FTE |

### Finance

| Slug | Type | Story |
| --- | --- | --- |
| [finance-revenue-by-type](finance-revenue-by-type.html) | column | SaaS vs Usage revenue mix, 8 quarters |
| [finance-cash-and-burn](finance-cash-and-burn.html) | combo | Cash + burn with $20M floor annotation |
| [finance-gross-margin-trend](finance-gross-margin-trend.html) | line | Margin curve crossing breakeven and approaching FY27 target |
| [finance-ltv-cac](finance-ltv-cac.html) | column | LTV:CAC with 3x reference line |
| [finance-grr-nrr](finance-grr-nrr.html) | line | Net vs gross retention spread |
| [finance-cogs-vendors](finance-cogs-vendors.html) | bar | AWS, Snowflake, Twilio... |
| [finance-opex-vendors](finance-opex-vendors.html) | bar | Gusto, WeWork, Salesforce... |

### Sales

| Slug | Type | Story |
| --- | --- | --- |
| [sales-pipeline-by-segment](sales-pipeline-by-segment.html) | donut | Wealth, Banking, SMB, Benefits, Other |
| [sales-pipeline-by-stage](sales-pipeline-by-stage.html) | bar | Stage 1 to Closing |
| [sales-revenue-per-partner](sales-revenue-per-partner.html) | bar | Chime concentration shrinking |
| [sales-revenue-plan-mix](sales-revenue-plan-mix.html) | donut | FY26 $25M plan composition |
| [sales-concentration-trend](sales-concentration-trend.html) | area-stacked | Chime % vs Other partners over 5 quarters |

### Billings

| Slug | Type | Story |
| --- | --- | --- |
| [billings-vs-revenue](billings-vs-revenue.html) | column | Billings outpacing recognized revenue |
| [billings-ar-aging](billings-ar-aging.html) | column | AR aging buckets |
| [billings-by-type](billings-by-type.html) | donut | SaaS vs Usage billings mix |
| [billings-deferred-revenue-waterfall](billings-deferred-revenue-waterfall.html) | waterfall | DR roll-forward |
| [billings-invoice-status](billings-invoice-status.html) | column | Paid / outstanding / overdue |

### People

| Slug | Type | Story |
| --- | --- | --- |
| [people-fte-plan-vs-actual](people-fte-plan-vs-actual.html) | column | Hiring gap vs plan |
| [people-tax-pro-capacity](people-tax-pro-capacity.html) | line | Demand vs capacity, April peak |
| [people-department-mix](people-department-mix.html) | donut | R&D-heavy headcount mix |
| [people-hiring-by-function](people-hiring-by-function.html) | bar | Current vs FY26 plan by function |
| [people-opex-by-category](people-opex-by-category.html) | column | People / S&M / Prof Svcs |

### Support

| Slug | Type | Story |
| --- | --- | --- |
| [support-human-vs-ai-resolved](support-human-vs-ai-resolved.html) | area-stacked | AI resolution share trending to 90% target |
| [support-nps-trend](support-nps-trend.html) | line | april NPS past Netflix and TurboTax |
| [support-promoter-themes](support-promoter-themes.html) | bar | Easy, Fast, Free, Helpful |
| [support-detractor-themes](support-detractor-themes.html) | bar | IRS-driven (refund timing) vs product-driven (state coverage) |
| [support-taxpayer-sources](support-taxpayer-sources.html) | donut | Where new filers come from |

## Re-rendering

```bash
python3 scripts/build-graphy-cards.py
```

Outputs to `./charts/`. Edit dict literals in the script to swap data sources, change copy, or add cards.

## Wiring live data

The script today uses the dashboard's fallback values. To plug in live data:

- **Finance metrics**: replace the literal data lists with results from `useDrivetrainFinance()` (or a server-side equivalent that calls Drivetrain).
- **Billings**: replace literals with `/api/billings/campfire` payload fields.
- **Vendor lists**: pull from Ramp via the existing MCP integration or the Ramp Developer API.

The headline number `value` fields should also be updated dynamically. Trend strings (`+30% QoQ`, `-13% QoQ`) compute from current-vs-prior period values.
