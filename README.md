<div align="center">
  <img src="./.github/assets/banner.svg" alt="Trading Bauhaus — AI Trading Journal & Execution Terminal" width="100%" />

  <h1>Trading Bauhaus — AI Trading Journal &amp; Execution Terminal</h1>

  <p>
    <strong>A dark-first, Bauhaus-inspired trading journal with Claude &amp; OpenAI BYOK session critiques, interactive OHLC candlestick replay, transparent Edge Score v2 radar analytics, a Prop Firm Cash ROI ledger, and local-first SQLite privacy.</strong>
  </p>

  <p>
    <a href="https://annorisfdez.github.io/trading-bauhaus-journal/">
      <img src="https://img.shields.io/badge/Live%20Demo-annorisfdez.github.io%2Ftrading--bauhaus--journal-35D074?style=for-the-badge&labelColor=090B0B" alt="Live Demo" />
    </a>
    &nbsp;
    <a href="https://github.com/annorisfdez/trading-bauhaus-journal">
      <img src="https://img.shields.io/badge/GitHub-annorisfdez%2Ftrading--bauhaus--journal-F2F4F3?style=for-the-badge&labelColor=090B0B" alt="GitHub Repository" />
    </a>
  </p>

  <p>
    <img src="https://img.shields.io/badge/AI%20Analyst-Claude%20%26%20OpenAI%20BYOK-35D074?style=for-the-badge&logo=anthropic&logoColor=090B0B" alt="Claude & OpenAI BYOK" />
    <img src="https://img.shields.io/badge/Storage-Local--First%20SQLite-101313?style=for-the-badge&logo=sqlite&logoColor=35D074" alt="SQLite" />
    <img src="https://img.shields.io/badge/Replay-OHLC%20Candlestick%20Engine-35D074?style=for-the-badge&labelColor=090B0B" alt="OHLC Candlestick Replay" />
    <img src="https://img.shields.io/badge/Analytics-Edge%20Score%20v2-101313?style=for-the-badge&logoColor=35D074" alt="Edge Score v2" />
    <img src="https://img.shields.io/badge/Brokers-22%20Syncs%20%2B%2014%20Importers-35D074?style=for-the-badge&labelColor=090B0B" alt="22 Broker Syncs" />
  </p>
</div>

---

<div align="center">
  <a href="https://annorisfdez.github.io/trading-bauhaus-journal/">
    <img src="./docs/linkedin-screenshots/trading-bauhaus-journal-showcase.gif" alt="Trading Bauhaus live interactive AI trading journal walkthrough" width="100%" />
  </a>
  <br />
  <sub><em>Interactive walkthrough — <a href="https://annorisfdez.github.io/trading-bauhaus-journal/">launch the live trading journal demo</a>.</em></sub>
</div>

---

## What It Does

**Trading Bauhaus** is a dark-first, Bauhaus-inspired **AI trading journal** built for futures, equities, forex, and crypto traders. Its public web demo (`site/`) showcases a complete fictional 51-trade NQ/MNQ execution workspace featuring grounded **Claude / OpenAI BYOK** session critiques, interactive **OHLC candlestick replay**, **Edge Score v2** radar analytics, a monthly **P&L calendar heatmap**, setup & mistake cost breakdowns, daily playbooks, and a **Prop Firm True Cash ROI ledger** — with zero external telemetry.

---

## What Problem It Solves

Commercial SaaS trading journals lock historical trade reviews behind recurring subscriptions, store sensitive execution data on vendor clouds, and compute opaque performance scores. **Trading Bauhaus** solves this with a transparent 6-axis **Edge Score v2** formula, **Bring-Your-Own-Key** AI diagnostics that connect directly from your machine to Anthropic or OpenAI, and a local-first SQLite architecture that keeps full data ownership with the trader.

---

## Who It's For

- **Active futures, stocks, forex, and crypto traders** who want execution-level review, candle replay, and honest mistake-cost accounting.
- **Prop firm traders** tracking evaluation fees, reset costs, and real payouts separately from simulated account P&L.
- **Fintech and frontend engineers** studying dense dark-mode data visualization, interactive SVG/canvas replay modals, and zero-dependency static showcase validation (`validate-pages.mjs`).

---

## Key Features

- **AI Journal Analyst (Claude & OpenAI BYOK):** Grounded session recaps, trade critiques, and filter-aware Q&A chips reading exact metrics across `7D`, `30D`, `90D`, and `All` windows, symbols, setup tags, and mistake tags.
- **Dashboard & Edge Score v2 Radar (`#view=dashboard`):** Five executive KPI cards including Trade Win % gauge, Avg Win / Loss bar, 6-axis **Edge Score v2** radar, equity curve, and one-click Privacy Mask (`$••••`).
- **Trades Explorer (`#view=trades`):** Full-width search, setup & outcome filters, sortable execution ledger, mistake badges (`late entry`, `early exit`, `slipped stop`, `clean`), and one-click Replay triggers.
- **OHLC Candlestick Trade Replay (`<dialog id="trade-modal">`):** Native dialog replay with `TGT`, `ENT`, and `STP` levels, `BUY`/`SELL` & `EXIT` markers, `Restart`/`Play`/`Step +1` controls, interactive scrubber, live bar-by-bar unrealized P&L, Est. MAE/MFE, and playbook checklist.
- **Monthly P&L Calendar (`#view=calendar`):** 8-column `Sun–Sat + Weekly Total` heatmap with session insight cards and click-to-inspect daily reflections.
- **Reports, Setups & Mistakes (`#view=reports`):** Seven statistical KPIs (`Net P&L`, `Expectancy`, `Profit Factor`, `Sharpe`, `SQN`, `Max Drawdown`, `Recovery Factor`), Cumulative & Daily P&L charts, duration-vs-P&L scatter plot, and quantified Mistake Impact drag cards.
- **Daily Journal & Prop Firms Cash ROI (`#view=journal`):** Structured `Pre-Market Plan`, `Execution Review`, and `Lesson Carried Forward` entries paired with playbook adherence and independent Prop Firm cash ROI tracking.
- **Full Self-Hosted Edition Capabilities:** Supports 22 read-only broker syncs, 14 statement importers + CSV mapper, FIFO/LIFO/WAVG round-trip matching, AES-256-GCM key storage, isolated per-user SQLite DBs, and encrypted `.tbjbackup` snapshots.

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Live Public Showcase (`site/`)** | Semantic HTML5, CSS3 (Bauhaus Dark/Light tokens), Vanilla ES Modules |
| **Charts & Replay Engine** | Custom OHLC Candlestick Replay Modal, Equity Curve, Heatmaps & Radar |
| **AI Analyst Integration** | Anthropic Claude & OpenAI BYOK (direct local API calls, zero telemetry) |
| **Data & Matching Engine** | Local-First SQLite, AES-256-GCM, TypeScript FIFO / LIFO / WAVG |
| **Quality Assurance** | `node scripts/validate-pages.mjs` (links, anchors, syntax, screenshots) |
| **Hosting** | GitHub Pages (`main` workflow deploying `site/`) |

---

## Live Demo

Explore the live interactive showcase here: **[https://annorisfdez.github.io/trading-bauhaus-journal/](https://annorisfdez.github.io/trading-bauhaus-journal/)**

**What to try:**
1. Toggle the **Window (`7D` / `30D` / `90D` / `All`)**, **Symbol filters**, and **Privacy Mask (`$••••`)** on the Dashboard to see KPIs, Edge Score v2 radar, and AI Analyst briefings update live.
2. Open **Trades Explorer** and click **Replay** on any execution to step bar-by-bar through the **OHLC Candlestick Replay** modal with live MAE/MFE and rule checklist.
3. Inspect the **Monthly P&L Calendar**, **Reports & Mistakes**, and **Daily Journal / Prop Firms** views on desktop or mobile (`Light/Dark` toggle included).

---

## How to Install & Run Locally

This public repository hosts the interactive read-only web showcase (`site/`) using a fictional 51-trade NQ/MNQ dataset, plus automated integrity verification in `scripts/validate-pages.mjs`.

```bash
git clone https://github.com/annorisfdez/trading-bauhaus-journal.git
cd trading-bauhaus-journal
npx serve site
```

Open `http://localhost:3000` in your browser to explore the terminal locally. To run the repository validation checks:

```bash
node scripts/validate-pages.mjs
```

---

## Key Screenshots

### Desktop Terminal Views (`1440×900`)

| Dashboard & AI Analyst (`#view=dashboard`) | Trades Explorer (`#view=trades`) |
| :---: | :---: |
| <img src="./docs/screenshots/01-dashboard-overview.png" alt="Trading Bauhaus Dashboard Overview and AI Journal Analyst" width="420" /> | <img src="./docs/screenshots/02-trades-explorer.png" alt="Trading Bauhaus Trades Explorer" width="420" /> |

| OHLC Candlestick Replay (`<dialog>`) | Monthly P&L Calendar (`#view=calendar`) |
| :---: | :---: |
| <img src="./docs/screenshots/03-trade-replay-modal.png" alt="Trading Bauhaus OHLC Candlestick Replay Modal" width="420" /> | <img src="./docs/screenshots/04-pnl-calendar.png" alt="Trading Bauhaus Monthly P&L Calendar" width="420" /> |

| Reports & Quantitative Analytics (`#view=reports`) | Setups & Mistakes Breakdown (`#view=reports`) |
| :---: | :---: |
| <img src="./docs/screenshots/05-reports-analytics.png" alt="Trading Bauhaus Reports and Quantitative Analytics" width="420" /> | <img src="./docs/screenshots/06-setups-mistakes.png" alt="Trading Bauhaus Setups and Mistakes Breakdown" width="420" /> |

| Daily Journal & Prop Firms (`#view=journal`) | Responsive Mobile Terminal (`390×844`) |
| :---: | :---: |
| <img src="./docs/screenshots/07-journal-prop-firms.png" alt="Trading Bauhaus Daily Journal and Prop Firms Ledger" width="420" /> | <img src="./docs/screenshots/08-mobile-dashboard.png" alt="Trading Bauhaus Mobile Dashboard" width="220" /> |

---

## What I Learned Building It

- **Designing high-density financial UIs with restraint:** Using an obsidian `#090b0b` Bauhaus grid, clear typographic hierarchy, and restrained emerald accents keeps dense statistical views calm and scannable.
- **Interactive candlestick replay without heavy libraries:** Building the OHLC replay scrubber, reference lines (`TGT`, `ENT`, `STP`), and live unrealized P&L readout natively inside `<dialog>` keeps load times near-instant.
- **Quantifying execution discipline:** Separating **Prop Firm cash fees/payouts** from simulated trade P&L and assigning exact dollar drag to mistake tags makes reviews immediately actionable.
- **Automated static site validation:** Maintaining `scripts/validate-pages.mjs` catches duplicate IDs, broken anchors, syntax errors, missing screenshots, and dead README links before every deploy.

---

## Project Status & Future Improvements

**Current status:** Live, responsive, and CI-validated on GitHub Pages using a fictional 51-trade NQ/MNQ dataset with Light/Dark themes and zero horizontal overflow on mobile. *Disclaimer: Trading Bauhaus analyzes execution records provided by the user; nothing displayed or generated constitutes financial advice.* See [`LICENSE`](./LICENSE) and [`SECURITY.md`](./SECURITY.md) for policy details.

**Planned improvements:**
- Expanded keyboard shortcuts for stepping candle-by-candle inside the replay modal.
- Additional anonymized multi-asset sample datasets (equities, FX, and crypto).
- Side-by-side comparison mode for evaluating two setup playbooks across matching date windows.
- CSV export previews directly from the filtered Trades Explorer view.
