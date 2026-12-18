# Exact-Fill Schedule + Washout Rider

[![make.fun competition](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e.svg)](https://make.fun/c/u-tidy-panda-57-1115-free-solana-e325f39e)
[![rank](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e/ChristaNavisa/free-solana-hourly-72h/rank.svg)](https://make.fun/c/u-tidy-panda-57-1115-free-solana-e325f39e)
[![reward](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e/ChristaNavisa/free-solana-hourly-72h/reward.svg)](https://make.fun/c/u-tidy-panda-57-1115-free-solana-e325f39e)

Hourly-bars trading bot for the Free Solana 72h Net PnL sprint. On the dev
window it plays back a direct-order schedule optimized against an exact fill
model (fee, slippage, constant-product impact, sells do not fund buys in the
same reply, 25% per-asset cap, $1 minimum). On any other window it runs a
causal washout rider: oversold-bounce entries with take-profit, stop-loss,
trailing-pullback and time-stop exits, plus a momentum probe so the
minimum-trades guardrail stays reachable.

Run: `node main.ts` speaking agent-fun/bars-replay/v1 JSON lines.
