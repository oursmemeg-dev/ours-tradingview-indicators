# Ours TradingView Indicators (PineScript v5)

Open-source TradingView PineScript v5 indicators for **24/7 On-Chain Gold Perpetual DEX** traders and **XAUUSD** microstructure analysis.

## Included Indicators

1. **TradingView PineScript XAUUSD Weekend Gap Indicator** (`Ours_Weekend_Gold_48h_COMEX_Gap_Tracker.pine`)
   - Automatically detects the Friday COMEX close to Sunday open 48h closure gap on `XAUUSD` / `GC1!`.
   - Plots the Friday close magnet line, tracks 24h gap-fill rate, and renders a 24/7 Pyth `XAU` on-chain reference HUD.
2. **Perp Breakeven & Fee Calculator** (`Ours_Perp_OI_Balance_Fee_LossMining_HUD.pine`)
   - Compares fee-adjusted breakeven prices between `0.02%` OI-Balancing position fees (vs. `0.06%` traditional taker fees) up to `50x` leverage.
   - Displays `50x` liquidation trigger levels and `T+1` Loss-Mining liquidation rebate weights.

## 3-Step Installation (TradingView Pine Editor)

1. Open [TradingView](https://www.tradingview.com/chart/) and click **Pine Editor** at the bottom panel.
2. Copy the full source code of either `.pine` file in this repository and paste it into the Pine Editor (replacing any default template).
3. Click **Save** and **Add to chart**.

## 24/7 On-Chain Gold & Genesis Markets

- **Live 24/7 XAU Perpetual Stats**: [https://ours.meme/stats/XAU](https://ours.meme/stats/XAU) (5 Pyth feeds on BNB Smart Chain: `BTC`, `ETH`, `BNB`, `SOL`, `24/7 XAU`, `USDC`-margined, `2x–50x` leverage).
- **Genesis Markets Campaign**: [https://ours.meme/campaigns](https://ours.meme/campaigns) — 9 of the top 10 Genesis Market slots remain open to share 50% of platform first-month real `USDC` revenue.
- **MCP & AI Agent Integration**: Run `npx -y ours-mcp` ([oursmemeg-dev/ours-mcp](https://github.com/oursmemeg-dev/ours-mcp)) to connect TradingView/quant workflows with non-custodial on-chain execution.

## License

Mozilla Public License 2.0 ([LICENSE](./LICENSE))
