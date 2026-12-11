# 🔔 BellIndex — Programmable Indexes for Tokenized Stocks on Base

**Indexes used to be written by committees. Now they're code.**

BellIndex lets anyone compose a custom index of tokenized stocks on Base (NVDAc, MSFTc, AAPLc, TSLAc, COIN, AMZNc, GOOGLc, METAc, JPMc, XOMc, PGc, KOc), set the weights and the rebalance rule, backtest it deterministically, and sign the resulting index manifest with a Base wallet.

**Live app:** https://sdwous.github.io/bell-index/

## What it does

1. **Compose** — 12 tokenized-stock constituents with weight sliders, equal-weight and cap-weight-tilt helpers, a custom index name, rebalance rules (weekly / monthly / 5% drift band / buy-and-hold) and 90/180/365-day horizons.
2. **Backtest & risk** — a deterministic seeded simulation on a $10,000 paper basket: equity curve, total return, paper value, annualized volatility, max drawdown, Sharpe-like ratio, concentration (HHI) and composition bars. Same definition, same result, every time — fully reproducible.
3. **Presets** — AI Titans, MegaCap Core and Dividend-Style starting points, one click to load and remix.
4. **Index-as-code manifest** — the whole index is one portable JSON definition (constituents, weights, rebalance rule, methodology hash). Copy it or download it as `<name>.index.json`; fork it, version it, ship it.
5. **Sign & share** — sign the manifest hash with any Base wallet via `personal_sign` (no transaction, no custody), and download a shareable 1200×630 index card.
6. **Live context** — real Base mainnet block height (public RPC with fallback) next to NYSE open/closed status: the exchange sleeps, Base doesn't.

## Design principles

- **Paper-first, read-only.** BellIndex never executes trades, never holds funds, and enables no trading for US or any other users.
- **Deterministic.** The backtest engine is seeded per constituent, so an index definition always produces the identical curve and risk numbers — an index you can verify, not just view.
- **Portable.** The manifest is the product: a signed, hashable, forkable definition of an index, ready for any venue or agent to consume.
- **Zero dependencies.** One static HTML file, no build step, no tracking.

## Run locally

```bash
git clone https://github.com/sdwous/bell-index.git
cd bell-index
python3 -m http.server 8000   # then open http://localhost:8000
```

## Disclaimer

Backtests are deterministic simulations for index design and education — not investment advice and not a promise of returns. Tokenized-stock tickers are shown with the "c" suffix as traded on Base venues.

Built for **Stocks Maxxing on Base** — Programmable Stock Markets track.
