# BLUE TAPE TERMINAL™ (v2.4 Pro)
### Institutional Quantitative Financial Operating System
**Proprietary Intellectual Property of Ekene Onyiriuka • All Rights Reserved (TM 2026)**

---

## 🌐 Live Cloud Deployment
- **Live Website URL:** [https://elastic-star-r4qx4k5.shipstatic.com](https://elastic-star-r4qx4k5.shipstatic.com)
- **Local Server:** `http://localhost:8080` (run via `python server.py`)
- **Login setup:** [LOGIN_SETUP.md](LOGIN_SETUP.md)

---

## ⚡ Core Secret Sauce & Architectural Innovations

### 1. Vectorized Scoring Engine (Ranked 100% to 0%)
- Normalizes all technical and fundamental pillars into a unified **Blue Tape Score™ (0% – 100%)**:
  - **Technical Conviction (40%):** EMA20 > EMA50 trend alignment, Wilder's RSI (14) optimal corridor (40–65), Volume breakout (>1.5x 20-period average).
  - **Vectorized Quality (30%):** 3-Year Sales Growth rate (≥10% threshold), absolute Net Worth expansion, Balance sheet solvency and Debt-to-Equity safety.
  - **Macro Multiplier (15%):** Cyclical (1.25x), Sensitive (1.25x), Defensive (1.10x) harmonized with GDP and inflation regime.
  - **Momentum & Velocity (15%):** 10-day price momentum and volume multiple velocity.
- All ready-to-buy assets (`OK TO ENTER`) are ranked descending from **Highest Score to Lowest**.

### 2. Actionable Trader Recommendation Playbook
- **Top-Ranked Pick Desk:** Displays the topmost buy pick with clear, unambiguous instructions for order entry and execution.
- **Stop Loss (SL):** Detected from the most recent **30-minute low** (with dynamic fallbacks to 15m or 1d and explicit timeframe reporting, e.g. `30m low`).
- **Take Profit (TP):** Programmatically locked at **10 times SL distance** (1:10 Risk-to-Reward ratio).
- **1 Lot Risk Amount (USD):** Calculated per 1 standard equity lot (100 shares): `100 × SL Distance`.
- **Dynamic Account Sizing Calculator:** User inputs Account Equity and Max Risk %; terminal computes exact recommended shares and lot sizing.

### 3. Apple-Grade UI/UX & Bloomberg Functionality
- Cupertino Dark Glassmorphism: Frosted card backdrops (`backdrop-filter: blur(28px)`), luminous cyan accents (`#00F0FF`), electric blue highlights (`#007AFF`), and emerald green bull indicators (`#30D158`).
- High-density Bloomberg ticker ribbon across top header with real-time price changes.
- Responsive multi-device layout: Flawless experience on iPhone, iPad, Android tablets, Mac, Windows, and Ultra-Wide monitors.
- Interactive multi-layer canvas charting with EMA20, EMA50, Stop Loss dashed lines, and Take Profit levels.

### 4. UK Volatility Market Lock Window (14:00 – 15:30 Europe/London)
- Real-time London and UTC clocks with automated state monitoring.
- Prevents missing candle feed exceptions during high-volatility opening reconciliation intervals.
- 5-minute pre-lock amber warning banner.
- Full protective lock mode with countdown timer to 15:30 UK unlock, safely serving verified pre-cached records.

### 5. Access Code Login
- Each person has their own access code. The market data is encrypted with AES-256 and only a valid code unlocks it.
- Setup, adding people and removing people: see [LOGIN_SETUP.md](LOGIN_SETUP.md).
### 6. Single Scripting & Zero-Dependency Execution
- `index.html`: Completely self-contained master single-file web app. Includes all styles, scripts, pre-stored 57+ stock universe, base64 logo, and execution logic.
- `server.py`: Lightweight single-script Python HTTP server with hyperthreaded endpoints.

---

## 📁 Repository Structure
```
blue-tape-terminal/
├── index.html                 # Complete self-contained single-file web terminal
├── server.py                  # Single-script Python backend server (Port 8080)
├── build_universe_data.py     # Hyperthreaded scanner (30m low, 10x TP, Blue Tape Score)
├── deploy_to_surge.py         # Deployment script
├── generate_web_app.py        # Master build script
├── assets/
│   ├── logo.jpg               # Official Blue Tape Terminal™ brand logo
│   └── logo_b64.txt           # Base64 data URI of brand logo
├── data/
│   └── universe_cache.json    # Pre-stored 57-ticker institutional dataset
└── README.md                  # Complete technical documentation
```

---

## 🚀 How to Run Locally

### Run the Python Server
```bash
python server.py
```
Open `http://localhost:8080` in your web browser.

---

## ⚖️ Trademark & Proprietary Rights
* **Blue Tape Terminal™**, **Blue Tape Score™**, **Blue Tape Matrix™**, and the multi-engine routing logic are protected trade secrets and proprietary intellectual property of **Ekene Onyiriuka**.
* All rights reserved (TM 2026).
