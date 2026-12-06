# FLOWKIT Coin Finder

A lightweight Solana token-discovery dashboard prototype.

## Current prototype

- Searches DEX Screener's public pair-search endpoint.
- Filters Solana pairs to a $100k–$500k market-cap / FDV range.
- Displays liquidity, 1-hour volume, and 1-hour buys/sells when supplied by the API.
- Links to the DEX Screener pair and RugCheck for manual review.
- Does not connect to wallets, execute trades, or promise protection from rug pulls.

## Publish with GitHub Pages

1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select branch **main** and folder **/(root)**, then save.
4. Wait for GitHub Pages to publish the site.

The site should then be available at:
https://nvidiajensencoin-design.github.io/flowkit-coin-finder/

## Important limitations

This is a front-end prototype, not a continuously running scanner. It only searches when the user presses **Scan market**. It does not yet run scheduled background scans, send push notifications, inspect holder distribution / creator wallets / mint or freeze authority, or verify liquidity locks. Missing data must be treated as unknown, not safe.

Never enter a wallet seed phrase or private key into this project.
