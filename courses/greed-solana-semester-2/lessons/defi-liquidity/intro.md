## Introduction

This lesson takes DeFi deeper than Semester 1. While that semester focused on borrowing and lending, this one shifts to the heart of decentralized trading: liquidity. You will learn how liquidity pools power on-chain exchanges, how the evolution from order books to AMMs to CLMMs changed the game, and what it means to be a liquidity provider on Solana.

## From Order Books to AMMs

For most of financial history, markets ran on order books — lists of buy and sell offers that match when prices align. Order books power centralized exchanges and support familiar order types:

- **Market orders** execute immediately at the best available price, prioritizing speed.
- **Limit orders** set a maximum buy or minimum sell price, giving you price control.
- **Stop orders** trigger a trade when an asset hits a specific price threshold.

![Evolution of trading from order books through AMMs to CLMMs](assets/v01-trading-evolution.webp)

DeFi posed a challenge: how do you replicate order book trading in a trustless, on-chain environment? The answer was **Automated Market Makers (AMMs)**. Instead of matching buyers and sellers, AMMs use liquidity pools and pricing algorithms. Users deposit token pairs into a pool, and trades execute against that pool using a constant-product formula.

Bancor introduced this model in 2017, and Uniswap refined it in 2018 — making token swaps possible without a counterparty and letting anyone become a liquidity provider earning fees from trades.

## Concentrated Liquidity (CLMMs)

Traditional AMMs spread liquidity across the entire price range from zero to infinity, leaving most capital idle. **Concentrated Liquidity Market Makers (CLMMs)**, introduced in Uniswap V3, let LPs define a specific price range where their capital is active. This delivers:

- **More efficient capital use** — tighter spreads and better pricing
- **Higher returns for LPs** — concentrated positions earn more fees per dollar
- **Better depth for projects** — protocols bootstrap deep liquidity with less capital

On Solana, Orca launched Whirlpools (the first CLMM) in March 2022, followed by Raydium's CLMM later that year.

## Dynamic Liquidity (DLMMs)

Meteora introduced **Dynamic Liquidity Market Makers (DLMMs)** on Solana, adapted from Trader Joe's Liquidity Book. DLMMs organize liquidity into price bins. Trades inside one bin have no slippage, and the fee rises when the market is volatile. The bins you choose do not move with the price: if the price leaves them, you stop earning until it returns or you rebalance.

## Solana DeFi History

Solana's DeFi ecosystem started with Serum (a fully on-chain order book) and Raydium (the first AMM, integrated with Serum's order book). After Serum's collapse following the FTX fallout, OpenBook emerged as a community-led fork. Today, Solana's DeFi stack includes DEXs, yield optimizers, aggregators, and structured products — all building on top of each other.

## Understanding Yield

DeFi creates yield by turning liquidity into a productive asset. For AMM-based liquidity providers, yield comes from three sources:

- **Trading fees** — a small fee on each swap, distributed to LPs
- **Token incentives** — additional rewards (like RAY or ORCA emissions) to attract liquidity
- **LP token composability** — using your LP position token elsewhere in DeFi for additional returns

## Risks of Providing Liquidity

![Key risks for liquidity providers: impermanent loss, slippage, and price impact](assets/v02-lp-risks.webp)

**Impermanent loss** occurs when the price ratio of your pooled tokens changes. The pool's automated rebalancing leaves you with more of the cheaper token and less of the expensive one. It only locks in when you withdraw — if prices revert, the loss disappears.

**Slippage** is the difference between the expected and actual execution price. It eats into returns in low-liquidity pools or during volatile moves.

**Price impact** measures how much your trade moves the market. In shallow pools, even modest trades can shift prices significantly.

## Best Practices for LPs

- **Start with stablecoin pairs** — USDC-USDT prices usually stay close together, so tight CLMM ranges need less attention. The main risk is a depeg, when one of the coins loses its $1 value
- **Track your positions** — use Raydium's dashboard or Jupiter Portfolio to monitor range status and fee earnings
- **Check pool volume** — low-volume pools generate fewer fees and may leave your capital idle
- **Mind the protocol** — only LP through battle-tested, audited contracts
- **Revoke permissions** — periodically check which delegates can spend from your token accounts, and remove old ones with the `spl-token revoke` command

## Key Takeaways

- **AMMs** replaced order books with liquidity pools, letting anyone provide liquidity and earn fees.
- **CLMMs** let LPs concentrate capital in a specific price range for higher efficiency.
- **DLMMs** organize liquidity into price bins and raise fees when the market is volatile.
- **Impermanent loss** is the core risk for LPs — it increases when pooled token prices diverge.
- **Start simple**: stablecoin pairs and conservative ranges are a lower-risk entry point for new LPs, but they are not risk-free.
