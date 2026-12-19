# BLUE TAPE TERMINAL™ (v2.5 LIVE)
### Institutional Financial Operating System & Live Quantitative Execution Cockpit
**Proprietary Intellectual Property of Ekene Onyiriuka • All Trade Secrets Reserved (TM 2026)**

![BLUE TAPE TERMINAL Logo](assets/logo.jpg)

---

## 1. Key Upgrades in v2.5 LIVE

1. **Verified Live Yahoo Finance & Nasdaq Market Data (Zero Fake/Stale Prices):**
   - **912 Live Equities Verified:** Every active equity has real Yahoo Finance 6-month OHLCV candlestick history, live market price, real market capitalization, and sector/industry metadata.
   - **146 Dead/Delisted Tickers Dropped:** Symbols unavailable or delisted on Yahoo Finance (such as `NKLA`, `WBA`, `DFS`, `HES`, `JNPR`, `XLNX`, `MULN`, etc.) were pruned cleanly from [universe_symbols.json](file:///C:/Users/Administrator/.gemini/antigravity/scratch/blue-tape-terminal/data/universe_symbols.json).
   - **Dynamic Real-Time Scoring:** Technical indicators, entry decisions, and **BTT Score™** update continuously when live quotes refresh — following all original Python engine rules while keeping proprietary formulas concealed from the UI.
   - **Zero Fake Random Drift:** Removed synthetic tick jitter; all prices reflect real Yahoo Finance feeds.

2. **Access Code Login:**
   - Each person enters their own access code once per browser. Without a valid code, the market data stays encrypted.
   - Setup, adding people and removing people: see [LOGIN_SETUP.md](LOGIN_SETUP.md).
3. **Always Sorted by Score + Sortable Column Headers:**
   - **Score-First Default:** Every filter chip (`All Equities`, `Mega-Cap`, `Large-Cap`, `Mid-Cap`, `Small-Cap`, `OK TO ENTER`, `Momentum Spike`, `Watch`) sorts results by **BTT Score™ descending** (highest score first).
   - **Clickable Sortable Headers:** Click any column header in both the **Universe Radar Table** and the **Registered Trader Hardware Registry** to sort ascending/descending (`▲`/`▼`).

---

## 2. Deploying to GitHub Pages (Static + Automated Daily YFinance Updates)

Extract [Blue_Tape_Terminal_GitHub_Pages.zip](file:///C:/Users/Administrator/.gemini/antigravity/scratch/Blue_Tape_Terminal_GitHub_Pages.zip) into the root of your GitHub repository and push:

- [index.html](file:///C:/Users/Administrator/.gemini/antigravity/scratch/blue-tape-terminal/index.html) — Complete hardened SPA terminal
- [.nojekyll](file:///C:/Users/Administrator/.gemini/antigravity/scratch/blue-tape-terminal/.nojekyll) — Prevents Jekyll processing on GitHub Pages
- [data/live_vault.json](file:///C:/Users/Administrator/.gemini/antigravity/scratch/blue-tape-terminal/data/live_vault.json) — External encrypted market vault fetched on GitHub Pages startup & **"Update Live Data"**
- [access-code-generator.html](access-code-generator.html): makes access codes on your computer
- [.github/workflows/update_market_data.yml](file:///C:/Users/Administrator/.gemini/antigravity/scratch/blue-tape-terminal/.github/workflows/update_market_data.yml) — Automated GitHub Actions workflow that runs Python `build_live_yfinance_universe.py` + `build_live_terminal_html.py` twice every weekday (and on manual workflow trigger) so your GitHub Pages terminal stays synced with Yahoo Finance automatically!

> **Note:** In **Settings > Pages**, set **Source** to **GitHub Actions** so each data update is published. See [LOGIN_SETUP.md](LOGIN_SETUP.md).
