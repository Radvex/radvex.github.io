# RADVEX — Solana Intelligence Terminal

RADVEX is an experimental Solana token-discovery and market-monitoring dashboard. It is designed to surface early activity and monitor possible consolidation breakouts while keeping every trade manual.

## What is in the prototype

- **Early Radar:** discovers candidate Solana pairs from public DEX Screener and GeckoTerminal feeds, with a default market-cap range of $10k–$150k.
- **Breakout Radar:** tracks candidates in a separate $150k–$2M range and looks for consolidation patterns using locally collected observations.
- Refreshes discovery data every 15 seconds while the page remains open.
- Optional browser notifications, subject to browser permission and the page remaining open.
- Displays market activity such as liquidity, volume, buys/sells, pair age and heuristic scores.
- Provides links to DEX Screener, FOMO, RugCheck and Solscan for manual research.
- Includes token detail views and charts when third-party market data is available.

## Risk and data limitations

RADVEX is a research prototype, not a trading bot, broker, security audit or investment adviser. Scores are experimental heuristics based on available market activity; they are not probabilities, predictions or guarantees. A high score does not mean a token is safe.

Public discovery feeds are incomplete and may omit newly launched tokens. Promotional DEX listings are not evidence of quality. Holder concentration, creator-wallet relationships, authority status and liquidity-lock information may be unavailable or incomplete; missing information must be treated as **unknown**, never as safe.

Breakout history is stored in the browser's local storage. It is not shared across devices and can be lost if site data is cleared. Scanning stops when the page is closed. Continuous background scanning and reliable push notifications would require backend infrastructure.

RADVEX does not connect to wallets, request seed phrases or private keys, or execute trades.

## Publish with GitHub Pages

1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select branch **main** and folder **/(root)**, then save.
4. Wait for GitHub Pages to publish the site.

Current hosted address:
https://nvidiajensencoin-design.github.io/flowkit-coin-finder/

The repository slug and GitHub Pages address have intentionally been left unchanged so the existing site link keeps working. A custom domain can be connected separately later.
