# ccusage-dashboard

A single-command browser dashboard for [ccusage](https://github.com/ryoppippi/ccusage) — visualize your Claude Code usage with interactive charts.

![screenshot](https://github.com/user-attachments/assets/placeholder.png)

## Features

- **KPI Cards** — Total cost, tokens, daily average, top model
- **Daily Cost Trend** — Bar chart + 7-day moving average
- **Daily Token Breakdown** — Stacked bar with absolute/percentage toggle
- **Model Cost Distribution** — Donut chart with center total
- **Monthly Comparison** — Grouped bars with dual Y-axis (cost + tokens)
- **Top 20 Sessions** — Table sorted by cost with progress bars and model badges

## Requirements

- [ccusage](https://github.com/ryoppippi/ccusage) (`npm i -g ccusage` or use via `npx`)
- A modern browser
- No other dependencies (Chart.js loaded from CDN)

## Usage

```bash
bash generate.sh
```

This will:
1. Fetch daily / monthly / session data via `npx ccusage --json`
2. Generate a self-contained `index.html` (data + CSS + JS all inlined)
3. Open it in your default browser

Re-run anytime to refresh data.

## Tech Stack

- **Shell** — `generate.sh` with heredoc-based HTML generation
- **Chart.js 4.x** — All charts (CDN, no install needed)
- **Dark theme** — `#0f1117` background, designed for comfortable viewing

## License

MIT
