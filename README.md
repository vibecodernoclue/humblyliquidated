# humblyliquidated
Liquidation reality check. People think they understand leverage. They don’t.
# Liquidation Reality Check 🧨

A small, opinionated web app that shows how little price movement it actually takes to liquidate a leveraged crypto position.

No charts. No APIs. Just math and uncomfortable clarity.

## What it does

- Merge laddered entries into a single position
- Approximate liquidation price (cross or isolated)
- Show distance to liquidation in % and $
- Explain risk in plain language

## Why

Most traders understand leverage.
Very few understand liquidation risk.

This tool exists to close that gap.

## Disclaimer

This app uses simplified, educational approximations.
Real exchanges apply maintenance margin, fees, and funding that may move liquidation slightly.

Do not trade based solely on this tool.

## Run locally

```bash
npm install
npm run dev
