# CLAUDE.md — AI Assistant Guide for KushCodes

This file provides context for AI assistants (such as Claude Code) working in this repository.

---

## Repository Overview

**KushCodes** is a static web asset repository containing a TradingView-powered market overview dashboard. It is a frontend-only project with no backend, build system, or package manager.

---

## Repository Structure

```
Kush-repo/
├── CLAUDE.md                        # This file
├── README.md                        # Project title
└── Market Overview w Charts.html   # Main (and only) application file
```

---

## File Descriptions

### `Market Overview w Charts.html`
The sole application file. It embeds a [TradingView Market Overview widget](https://www.tradingview.com/widget/market-overview/) via an external CDN script tag.

**Widget configuration (embedded JSON inside `<script>` tag):**

| Setting | Value |
|---|---|
| Theme | Dark |
| Date range | 12 months |
| Chart display | Enabled |
| Language | English |
| Dimensions | 100% width and height |
| Linked chart | TradingView chart `Bn4vRbMf` |

**Market tabs and tracked symbols:**

| Tab | Symbols |
|---|---|
| Forex | AUDCAD, GOLD (XAUUSD), AUDUSD, EURCAD, EURUSD, GBPJPY, GBPNZD |
| Crypto | BTC, BNB, DOGE, ETC, ETH, IOTA, LTC, VET, XLM, XRP, ZEC |
| Indicies | SPX500 (SPX), SPY, RUT, DXY |

**Color scheme:**
- Plot lines (growing and falling): `rgba(41, 98, 255, 1)` — blue
- Active symbol highlight: `rgba(0, 255, 0, 0.34)` — green
- Grid lines: transparent
- Background: dark (non-transparent)

### `README.md`
Contains only the project title `# KushCodes`. No further documentation.

---

## Technology Stack

- **HTML5** — single static file, no templating engine
- **JavaScript** — widget script loaded asynchronously from TradingView CDN
- **TradingView Embed Widget** — external dependency loaded from `https://s3.tradingview.com/external-embedding/embed-widget-market-overview.js`
- **No build tools, no package manager, no frameworks, no backend**

---

## Development Workflow

Since this is a static HTML project, there is no build or install step.

### Viewing locally
Open the HTML file directly in a browser:
```bash
open "Market Overview w Charts.html"        # macOS
xdg-open "Market Overview w Charts.html"   # Linux
start "Market Overview w Charts.html"      # Windows
```
An active internet connection is required — the TradingView widget script is fetched from an external CDN at runtime.

### Making changes
1. Edit `Market Overview w Charts.html` directly.
2. The widget configuration is a JSON object embedded inside the `<script>` tag (lines 6–131).
3. To add or remove symbols, update the `tabs[].symbols` array in the JSON.
4. To change visual styling, update the color/theme fields in the JSON config.

---

## Key Conventions

- **No minification or compilation** — the file is human-readable and should stay that way.
- **Widget config is JSON inside a script tag** — be careful with JSON syntax (no trailing commas, correct quoting).
- **External dependency** — the TradingView script is loaded from a CDN. Do not vendor or inline it.
- **File naming** — the HTML file name contains spaces; always quote the path when referencing it in shell commands.
- **Note:** The "Indicies" tab title has a typo (should be "Indices") — preserve this unless explicitly correcting it, as the TradingView widget may reference it by name.

---

## Git Branches

| Branch | Purpose |
|---|---|
| `master` | Primary branch |
| `main` (remote) | Remote default branch |
| `claude/*` | AI-generated feature/documentation branches |

When working as an AI assistant on this repo, develop on the designated `claude/` branch and push there.

---

## No Tests or CI/CD

There are no automated tests, linting, or CI/CD pipelines in this repository. Validation is manual (open in browser and verify visually).

---

## Adding New Assets

If adding new market overview pages or dashboard variants:
- Follow the same single-file HTML pattern.
- Use descriptive filenames (e.g., `Crypto Overview w Charts.html`).
- Embed the widget config directly in the script tag as JSON.
- Update this CLAUDE.md if the structure changes significantly.
