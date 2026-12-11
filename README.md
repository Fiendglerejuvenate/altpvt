> 📡 **free trading signals — daily picks** · [open →](https://194-242-56-10.sslip.io/m/gh)

# Futures Psychology Game Analysis Assistant

A local web app: a futures analysis and trade-diagnosis tool built on the underlying logic of the **four-way capital psychology game** (industry / main force / speculators / retail).

> Fully rebuilt in 2026-09: all technical indicators, news feeds, and macro calendars were removed, and the app now focuses entirely on
> **retail psychology analysis + capital game inference + real-time diagnosis of your own trade records**.

## Core logic

Price is not a chart pattern — it is the outcome of a game among four groups of capital. The app relies only on the three raw elements — price, volume, and open interest — to infer:

- 🏭 **Industry (hedgers)**: selling hedges cap the market at highs, buying hedges support it at lows (inferred from price-cycle percentile)
- 🏦 **Main force (institutional capital)**: the eight-state combination of open interest × price (rising OI + rising price = new longs attacking / rising OI + falling price = shorts pressing / falling OI + rising price = short covering / falling OI + falling price = longs retreating…) — the hardest evidence there is
- ⚡ **Speculators (short-term hot money)**: intraday volume ratio + short-term momentum
- 🐑 **Retail (crowd psychology)**: based on 9 market-stage playbooks, infer "what they're thinking, what they'll do, and how high the trap index is"

The analysis always lands on one point: **see through retail illusions and go with the trend, with the direction of capital, with the current state of the product, and with sentiment.**

## Features

| Module | Content |
|---|---|
| Workbench | Watchlist game dashboard (open interest changes / capital direction / retail trap index), overseas market anchor, alert event stream, AI anti-illusion coach chat |
| Product game | Market-stage playbook, four-way game cards (the retail card includes psychological activity and likely actions), dangerous-behavior warnings, compliance conclusion, detailed capital evidence, AI in-depth interpretation |
| Trade diagnosis | Instant check the moment you log an entry (trading against capital direction / chasing moves / left-side bottom-fishing / oversized positions / overtrading / revenge trading exposed on the spot), 60-second position monitoring (holding a loser deeper = critical alert + Feishu push), behavior statistics (retail-mistake count) |
| Trading notes | Notes + Feishu sync + AI review of behavior patterns |
| Morning/night reports | Auto-generated psychology game briefings pushed to Feishu (including a "today's do-not-do list") |

## Quick start

```bash
# 1. Install dependencies (first time only)
pip install -r requirements.txt

# 2. Start
python app.py            # or just double-click start.bat

# 3. Open in your browser
# http://127.0.0.1:8300
```

- Data source: [AkShare](https://github.com/akfamily/akshare) + direct Sina market feed (about 3–5 seconds delay), covering the main continuous contracts of domestic exchanges
- Daily bars use the **main continuous contract** (open interest on a whole-market basis) to avoid roll-over contamination of capital inference
- AI: Zhipu GLM / DeepSeek / custom OpenAI-compatible endpoints, with automatic fallback across providers; keys are stored only in the local `config.json`

## Configuring AI

1. Click **「⚙ Settings」** in the top-right corner of the page
2. Choose a provider and enter the API Key (Zhipu <https://open.bigmodel.cn> / DeepSeek <https://platform.deepseek.com>)
3. The same dialog lets you configure risk-control parameters (account equity / risk per trade % / daily stop-loss line / daily entry limit / cooldown period) and Feishu push (App credentials + group bot Webhook)

## Service guardian

`guardian.bat` + `guardian_hidden.vbs` provide unattended operation: automatic restart on crash, launch at startup, and log rotation.
(Just put a shortcut to `guardian_hidden.vbs` in `shell:startup`.)

> ⚠️ This app is for research and learning only. None of the data or AI output constitutes investment advice. It has no order-placement capability; please trade through the proper channels of a futures broker.

---

### 📡 Follow

free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
