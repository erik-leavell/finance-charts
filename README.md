# Notion-embeddable finance dashboard cards

31 self-contained HTML chart cards mirroring the in-app finance dashboard, restyled with the graphy storytelling approach.

Each `*.html` file in this directory is standalone (inline CSS, ECharts loaded from CDN, no build step). Mirror of the public hosting at [erik-leavell/finance-charts](https://github.com/erik-leavell/finance-charts) (GitHub Pages).

## Embed workflow

Public URL pattern: `https://erik-leavell.github.io/finance-charts/<slug>.html`. In Notion, type `/embed` and paste. Tables below have the direct URL per card.

After changing copy or data, re-publish with `scripts/publish-charts.sh` (or push the updated `charts/*.html` to the [finance-charts](https://github.com/erik-leavell/finance-charts) repo).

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

All public URLs follow the pattern `https://erik-leavell.github.io/finance-charts/<slug>.html`. Click "Embed URL" to copy.

### Overview

| Story | Embed URL | Local preview |
| --- | --- | --- |
| Run rate composition: CARR vs UARR over 8 quarters | https://erik-leavell.github.io/finance-charts/overview-run-rate-composition.html | [preview](overview-run-rate-composition.html) |
| Cash balance line + burn bars, dual axis | https://erik-leavell.github.io/finance-charts/overview-cash-and-runway.html | [preview](overview-cash-and-runway.html) |
| NRR vs world-class 120% reference | https://erik-leavell.github.io/finance-charts/overview-nrr-trend.html | [preview](overview-nrr-trend.html) |
| Revenue efficiency per FTE | https://erik-leavell.github.io/finance-charts/overview-arr-per-head.html | [preview](overview-arr-per-head.html) |

### Finance

| Story | Embed URL | Local preview |
| --- | --- | --- |
| SaaS vs Usage revenue mix, 8 quarters | https://erik-leavell.github.io/finance-charts/finance-revenue-by-type.html | [preview](finance-revenue-by-type.html) |
| Cash + burn with $20M floor annotation | https://erik-leavell.github.io/finance-charts/finance-cash-and-burn.html | [preview](finance-cash-and-burn.html) |
| Margin curve crossing breakeven, approaching FY27 target | https://erik-leavell.github.io/finance-charts/finance-gross-margin-trend.html | [preview](finance-gross-margin-trend.html) |
| LTV:CAC with 3x reference line | https://erik-leavell.github.io/finance-charts/finance-ltv-cac.html | [preview](finance-ltv-cac.html) |
| Net vs gross retention spread | https://erik-leavell.github.io/finance-charts/finance-grr-nrr.html | [preview](finance-grr-nrr.html) |
| Top COGs vendors (AWS, Snowflake, Twilio) | https://erik-leavell.github.io/finance-charts/finance-cogs-vendors.html | [preview](finance-cogs-vendors.html) |
| Top OpEx vendors (Gusto, WeWork, Salesforce) | https://erik-leavell.github.io/finance-charts/finance-opex-vendors.html | [preview](finance-opex-vendors.html) |

### Sales

| Story | Embed URL | Local preview |
| --- | --- | --- |
| Pipeline by segment (Wealth, Banking, SMB, Benefits, Other) | https://erik-leavell.github.io/finance-charts/sales-pipeline-by-segment.html | [preview](sales-pipeline-by-segment.html) |
| Pipeline by stage (Stage 1 to Closing) | https://erik-leavell.github.io/finance-charts/sales-pipeline-by-stage.html | [preview](sales-pipeline-by-stage.html) |
| Revenue per partner, Chime concentration shrinking | https://erik-leavell.github.io/finance-charts/sales-revenue-per-partner.html | [preview](sales-revenue-per-partner.html) |
| FY26 $25M plan composition | https://erik-leavell.github.io/finance-charts/sales-revenue-plan-mix.html | [preview](sales-revenue-plan-mix.html) |
| Chime % vs Other partners over 5 quarters | https://erik-leavell.github.io/finance-charts/sales-concentration-trend.html | [preview](sales-concentration-trend.html) |

### Billings

| Story | Embed URL | Local preview |
| --- | --- | --- |
| Billings outpacing recognized revenue | https://erik-leavell.github.io/finance-charts/billings-vs-revenue.html | [preview](billings-vs-revenue.html) |
| AR aging buckets | https://erik-leavell.github.io/finance-charts/billings-ar-aging.html | [preview](billings-ar-aging.html) |
| SaaS vs Usage billings mix | https://erik-leavell.github.io/finance-charts/billings-by-type.html | [preview](billings-by-type.html) |
| Deferred revenue roll-forward | https://erik-leavell.github.io/finance-charts/billings-deferred-revenue-waterfall.html | [preview](billings-deferred-revenue-waterfall.html) |
| Invoice status (Paid / Outstanding / Overdue) | https://erik-leavell.github.io/finance-charts/billings-invoice-status.html | [preview](billings-invoice-status.html) |

### People

| Story | Embed URL | Local preview |
| --- | --- | --- |
| Hiring gap vs plan | https://erik-leavell.github.io/finance-charts/people-fte-plan-vs-actual.html | [preview](people-fte-plan-vs-actual.html) |
| Tax pro demand vs capacity, April peak | https://erik-leavell.github.io/finance-charts/people-tax-pro-capacity.html | [preview](people-tax-pro-capacity.html) |
| R&D-heavy headcount mix | https://erik-leavell.github.io/finance-charts/people-department-mix.html | [preview](people-department-mix.html) |
| Current vs FY26 plan by function | https://erik-leavell.github.io/finance-charts/people-hiring-by-function.html | [preview](people-hiring-by-function.html) |
| OpEx by category (People / S&M / Prof Svcs) | https://erik-leavell.github.io/finance-charts/people-opex-by-category.html | [preview](people-opex-by-category.html) |

### Support

| Story | Embed URL | Local preview |
| --- | --- | --- |
| AI resolution share trending to 90% target | https://erik-leavell.github.io/finance-charts/support-human-vs-ai-resolved.html | [preview](support-human-vs-ai-resolved.html) |
| april NPS past Netflix and TurboTax | https://erik-leavell.github.io/finance-charts/support-nps-trend.html | [preview](support-nps-trend.html) |
| Promoter themes (Easy, Fast, Free, Helpful) | https://erik-leavell.github.io/finance-charts/support-promoter-themes.html | [preview](support-promoter-themes.html) |
| Detractor themes (IRS-driven vs product) | https://erik-leavell.github.io/finance-charts/support-detractor-themes.html | [preview](support-detractor-themes.html) |
| Where new filers come from | https://erik-leavell.github.io/finance-charts/support-taxpayer-sources.html | [preview](support-taxpayer-sources.html) |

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
