<div align="center">

<img src=".github/assets/banner.svg" alt="Trading Bauhaus — AI Trading Journal & Execution Terminal" width="100%" />

<br/>

# Trading Bauhaus · AI Trading Journal

**Claude & OpenAI BYOK AI Trading Analyst · OHLC Candle Replay · Open Edge Score v2 · 22 Broker Syncs · Local-First SQLite**

A dark-first, Bauhaus-inspired **AI trading journal** for futures, stocks, forex, and crypto traders. Audit every execution with grounded **Claude / OpenAI** session critiques, interactive **OHLC candlestick replay**, **Edge Score v2** radar analytics, a **Prop Firm Cash ROI ledger**, and **14 broker statement importers** — with zero monthly SaaS lock-in and zero third-party telemetry.

[![Launch Live Demo](https://img.shields.io/badge/%F0%9F%9A%80_LAUNCH_LIVE_DEMO-annorisfdez.github.io%2Ftrading--bauhaus--journal-35d074?style=for-the-badge&logo=githubpages&logoColor=090b0b&labelColor=090b0b)](https://annorisfdez.github.io/trading-bauhaus-journal/)
<br/>

[![AI Analyst](https://img.shields.io/badge/AI_Analyst-Claude_%26_OpenAI_BYOK-35d074?style=flat-square&logo=anthropic&logoColor=090b0b)](#ai-journal-analyst-claude--openai-byok)
[![SQLite](https://img.shields.io/badge/SQLite-Local--First_Privacy-101313?style=flat-square&logo=sqlite&logoColor=35d074)](#why-trading-bauhaus-vs-saas-trading-journals)
[![GitHub Pages](https://github.com/annorisfdez/trading-bauhaus-journal/actions/workflows/pages.yml/badge.svg)](https://github.com/annorisfdez/trading-bauhaus-journal/actions/workflows/pages.yml)

> **If Trading Bauhaus sharpens your execution review, give this repository a ⭐ Star on GitHub!**

<br/>

<a href="https://annorisfdez.github.io/trading-bauhaus-journal/">
  <img src="./docs/linkedin-screenshots/trading-bauhaus-journal-showcase.gif" alt="Trading Bauhaus — Live Interactive AI Trading Journal Walkthrough" width="100%" />
</a>

<sub><strong>Live Interactive Showcase</strong> — Real-time walkthrough of the <a href="https://annorisfdez.github.io/trading-bauhaus-journal/">Trading Bauhaus GitHub Pages demo</a>: AI Journal Analyst, Edge Score v2 Radar, Trades Explorer, OHLC Candlestick Replay, Monthly P&amp;L Calendar, Setups &amp; Mistakes, Daily Playbooks, and Prop Firm Cash ROI Ledger.</sub>

</div>

---

## 🔒 Public Preview vs. Full Self-Hosted Edition

> **Important Notice:** This public repository hosts the **interactive read-only web showcase (`site/`)** and visual documentation so you can test the entire UI live in your browser at **[annorisfdez.github.io/trading-bauhaus-journal](https://annorisfdez.github.io/trading-bauhaus-journal/)**.
>

---

## Why Trading Bauhaus vs. SaaS Trading Journals?

| Capability | **Trading Bauhaus AI** | TradeZella / Tradervue | Spreadsheets |
| :--- | :---: | :---: | :---: |
| **Monthly SaaS Subscription** | **$0/mo** (One-time SOL access) | \$29 – \$49 / month forever | Free |
| **AI Trading Analyst (Claude & OpenAI BYOK)** | **Built-in** (zero telemetry, your key) | Paid tier / cloud-hosted data | None |
| **OHLC Candlestick Trade Replay** | **Built-in** (step, play, scrub, MAE/MFE) | Higher-tier add-on | None |
| **Data Ownership & Privacy** | **100% Local SQLite + AES-256-GCM** | Vendor cloud servers | Local |
| **Broker Sync & Statement Importers** | **22 Broker Syncs + 14 Importers** | Broker-dependent | Manual |
| **Prop Firm True Cash ROI Ledger** | **Built-in** (fees, resets, payouts) | Limited / manual | Manual |
| **Auditable Math (`Edge Score v2`)** | **Transparent 6-axis formula** | Proprietary black box | Custom |

---

## AI Journal Analyst (Claude & OpenAI BYOK)

Modern traders don't need another generic chatbot — they need **grounded, execution-level diagnostics** tied directly to real fills, setups, and rule compliance:

- **Bring Your Own Key (Claude / OpenAI):** Connect your Anthropic (`ANTHROPIC_API_KEY`) or OpenAI (`OPENAI_API_KEY`) key directly inside your self-hosted instance. Requests go straight from your machine to your provider — **never** through third-party journal analytics servers.
- **Grounded Over Active Filters:** Every AI session recap, trade critique, and Q&A prompt reads exact metrics from your currently filtered window (`7D`, `30D`, `90D`, `All`), symbol (`NQ`, `MNQ`, equities, crypto, FX), setup tag, and mistake tags.
- **Actionable Execution Audits:** Instantly surface your highest-expectancy setup, exact dollar cost of `late entry` / `early exit` / `slipped stop` mistakes, trailing drawdown pressure, and playbook adherence rate.

```mermaid
flowchart LR
    BS["22 Broker Syncs"] --> EX["Normalized Executions (Deduped Fills)"]
    IM["14 Statement Importers + CSV Mapper"] --> EX
    EX --> RT["Round-Trip Engine (FIFO / LIFO / WAVG)"]
    RT --> D["Dashboard & Monthly P&L Calendar"]
    RT --> R["Reports & 6-Axis Edge Score v2"]
    RT --> TR["OHLC Candlestick Replay + MAE/MFE"]
    RT --> AI["Claude / OpenAI BYOK AI Analyst"]
    PC["Prop Firm Fees & Payouts"] --> PF["True Cash ROI Ledger"]
```

---

## Visual Walkthrough

Every screenshot below was captured directly from the live rendered interface (`1440×900` desktop and `390×844` `@2x` mobile):

### 1. Dashboard Overview & AI Journal Analyst (`#view=dashboard`)

<img src="docs/screenshots/01-dashboard-overview.png" alt="Trading Bauhaus interactive dashboard with AI Journal Analyst, filters, and 5 KPI cards including Edge Score v2 radar" width="100%" />

- **On Screen:** Obsidian `#090b0b` Bauhaus terminal with Window (`7D`, `30D`, `90D`, `All`) and Symbol filters, **AI Journal Analyst** briefing cards + interactive prompt chips, 5 executive KPI cards (including the **Trade Win %** gauge, **Avg Win / Loss** bar, and 6-axis **Edge Score v2** radar), live equity curve, and one-click **Privacy Mask (`$••••`)**.

---

### 2. Trades Explorer (`#view=trades`)

<img src="docs/screenshots/02-trades-explorer.png" alt="Trading Bauhaus Trades Explorer with search, setup filter, outcome chips, and sortable execution table" width="100%" />

- **On Screen:** Full-width search, setup & outcome filters, live matching KPIs (`Matching Trades`, `Net P&L`, `Win Rate`, `Avg Realized R`), sortable execution ledger with mistake tags (`late entry`, `early exit`, `slipped stop`, `clean`), and one-click **Replay** triggers.

---

### 3. Trade Detail & OHLC Candlestick Replay (`<dialog id="trade-modal">`)

<img src="docs/screenshots/03-trade-replay-modal.png" alt="Trading Bauhaus OHLC candlestick replay modal with TGT, ENT, and STP levels, scrubber, MAE/MFE, and playbook checklist" width="100%" />

- **On Screen:** Native `<dialog>` OHLC candlestick replay with `TGT`, `ENT`, and `STP` reference lines, `BUY`/`SELL` & `EXIT` markers, `Restart` / `Play` / `Step +1` controls, interactive bar scrubber, live bar-by-bar unrealized P&L, Est. MAE/MFE, Capture Efficiency, and playbook rule checklist.

---

### 4. Monthly P&L Calendar & Session Inspector (`#view=calendar`)

<img src="docs/screenshots/04-pnl-calendar.png" alt="Trading Bauhaus Monthly P&L Calendar heatmap with weekly totals and session insights" width="100%" />

- **On Screen:** 8-column `Sun–Sat + Weekly Total` heatmap with monthly insight cards (`Month Net P&L`, `Trading Days`, `Win Rate`, `Best Session`, `Top Weekday`) and click-to-inspect daily trades & reflections.

---

### 5. Reports & Quantitative Analytics (`#view=reports`)

<img src="docs/screenshots/05-reports-analytics.png" alt="Trading Bauhaus Reports view with seven statistical KPIs, Cumulative Net P&L curve, and Daily Net P&L bars" width="100%" />

- **On Screen:** Seven statistical KPI cards (`Net P&L`, `Expectancy`, `Profit Factor`, `Sharpe`, `SQN`, `Max Drawdown`, `Recovery Factor`), full-width Cumulative Net P&L curve, and zero-anchored Daily Net P&L bars.

---

### 6. Setups & Mistakes Breakdown (`#view=reports`)

<img src="docs/screenshots/06-setups-mistakes.png" alt="Trading Bauhaus Setups and Mistakes breakdown table and quantified Mistake Impact cards" width="100%" />

- **On Screen:** Setup Performance Breakdown table paired with quantified Mistake Impact cards showing exact dollar drag per mistake category, plus the **Trade Explorer** duration-vs-P&L scatter plot.

---

### 7. Daily Journal, Discipline Playbook & Prop Firms (`#view=journal`)

<img src="docs/screenshots/07-journal-prop-firms.png" alt="Trading Bauhaus Daily Journal with Pre-Market Plan, Execution Review, Lesson Carried Forward, and Playbook adherence" width="100%" />

- **On Screen:** Chronological session journal (`Pre-Market Plan`, `Execution Review`, `Lesson Carried Forward`), live playbook rule adherence percentages, and an independent **Prop Firms Cash ROI Ledger** separating evaluation/reset fees from payouts.

---

### 8. Responsive Mobile Terminal (`390×844 @2x`)

<img src="docs/screenshots/08-mobile-dashboard.png" alt="Trading Bauhaus mobile dashboard at 390x844 with zero horizontal overflow" width="100%" />

- **On Screen:** Sticky header with `Privacy`, `Light/Dark` theme toggle, accessible slide-over navigation drawer, horizontal workspace tabs, `44px` touch targets, and verified zero horizontal overflow.

---

## Core Capabilities Included in the Private Full Edition (`trading-bauhaus-journal-pro`)

| Module | What You Unlock |
| :--- | :--- |
| **Broker Sync (22 Providers)** | Read-only sync for Alpaca, Binance, Bybit, Coinbase, Kraken, OKX, Tradier, IBKR Flex, Hyperliquid, Questrade, Topstep, Trading212, Webull, Crypto.com, E\*TRADE, Public, Charles Schwab, TradeStation, tastytrade, Robinhood Crypto, Gemini, and KuCoin. |
| **14 Statement Importers** | Auto-detects TradeZella, Tradervue, TradingView, MetaTrader 4/5, ThinkorSwim, IBKR (Activity + Flex), NinjaTrader, Tradovate, TopstepX, Webull, DAS Trader, plus custom CSV column mapper & execution deduplication. |
| **Round-Trip Math Engine** | Pure TypeScript FIFO / LIFO / weighted-average matching, realized R multiples, drawdown curves, Sharpe/Sortino/SQN, and 6-axis **Edge Score v2**. |
| **BYOK AI Reflection** | Native **Anthropic Claude** & **OpenAI** integration running server-side on your own machine with AES-256-GCM encrypted key storage. |
| **Isolated Multi-User SQLite & Backups** | Separate SQLite database per user, 7-day one-time invite links, encrypted `.tbjbackup` snapshot/restore CLI, and ready-to-run `Docker Compose` + Caddy reverse-proxy templates. |

---

## Disclaimer, Policies & License

- **No Financial Advice:** Trading Bauhaus analyzes execution records you provide. Nothing computed or generated (including simulated demo briefings or AI critiques) is investment advice. All live demo figures use a fictional 51-trade NQ/MNQ dataset.
- **Commercial & Contribution-Gated License:** Owned 100% by **Trading Bauhaus (Annoris)** under `LicenseRef-TradingBauhaus-Commercial-1.0`. Unauthorized redistribution, resale, or public SaaS hosting is strictly prohibited. See [`LICENSE`](LICENSE), [Commercial License Guide](docs/commercial-license.md), [`SECURITY.md`](SECURITY.md), and [Screenshot Suite Guide](docs/screenshots/README.md).
