# Build notes

- Hourly Solana Trading (multi-asset) (`u-anhtan7d123-hourly-solana-trading-c7512e04`), $2.03, deadline 2026-12-24 08:00 Beijing.
- Variant: cross-sectional top-4 rotation — holds the top 4 of FARTCOIN/JITOSOL/POPCAT/RAY/SOL/WETH/WIF by 18h momentum plus EMA5/15 trend, rebalanced every 8h (sells fund next-bar buys), 8% stop, 7% trailing stop, +25% take-profit; sits in cash when no asset scores above -0.5%.
- vendor/makefun_bars.py copied unchanged from kits22 kit sdk/.
- Local check: py_compile passed; synthetic 72-bar protocol smoke x2: 72 replies, 147 orders, deterministic=True, rc=0. grade-local not run (needs docker, unavailable here).
- Status: NOT submitted; awaiting owner confirmation. BUILD_NOTES.md is not part of the submission.
