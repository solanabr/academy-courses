## Liquidity Pools and Decentralized Exchanges

Liquidity pools are the engine that powers decentralized exchanges (DEXs) like Raydium, Orca, Uniswap, SushiSwap, and Curve Finance. In traditional finance, centralized exchanges use order books where buyers and sellers place limit orders and a matching engine pairs them. DEXs replace this entire mechanism with **liquidity pools** and **Automated Market Makers (AMMs)**.

A liquidity pool is a pair of tokens -- say SOL and USDC -- locked in a smart contract. Anyone can deposit tokens into the pool and become a **liquidity provider (LP)**. In return, LPs earn a share of the trading fees generated every time someone swaps one token for the other.

The process is straightforward: connect your wallet (Phantom, Solflare, or similar), select the trading pair you want to provide liquidity for, approve the deposit transaction, and start earning from the pool's trading volume.

![Comparison of AMM, CLMM, and DLMM liquidity distribution models](assets/v01-amm-clmm-dlmm.webp)

## AMMs: Automated Market Makers

The standard AMM model, popularized by Uniswap V2 and SushiSwap, uses a simple but powerful formula: **x * y = k** (the constant product formula). This means the product of the two token reserves must always stay constant. When someone buys token A, the reserve of A decreases and the reserve of B increases, and the price adjusts accordingly.

The key characteristic of standard AMMs is that **liquidity is spread across the entire price range**, from zero to infinity. This makes them extremely simple and passive -- once you deposit, there is nothing to manage. However, this simplicity comes at a cost: capital inefficiency. Because trading activity clusters around the current market price, most of the liquidity in a standard AMM sits idle, earning no fees. Only a small fraction of the pool is actually being used at any given time.

## CLMMs: Concentrated Liquidity Market Makers

Concentrated Liquidity Market Makers were introduced by Uniswap V3 and quickly adopted on Solana by **Raydium** and **Orca** (through Orca Whirlpool). CLMMs address the capital inefficiency problem by letting LPs choose a **specific price range** where their liquidity is active.

Instead of spreading your capital from zero to infinity, you define a range -- for example, you might provide SOL/USDC liquidity between $140 and $180. Within that range, your capital works much harder than it would in a standard AMM, earning significantly higher fees per dollar deposited.

The trade-off is that CLMMs require **active management**:

- If the price moves outside your chosen range, your liquidity stops earning fees entirely
- Your position becomes fully composed of one token (the less valuable one relative to the range)
- You need to monitor the market and rebalance your position when the price drifts

**Choosing a strategy matters.** For stable pairs like USDC/USDT, tight ranges work well because the price rarely deviates. For volatile pairs like SOL/USDC, the choice is harder: a narrow range earns higher fees during calm markets but requires frequent adjustment, while a wider range is more forgiving but dilutes returns.

## DLMMs: Dynamic Liquidity Market Makers

Dynamic Liquidity Market Makers take the CLMM concept further by adding **price bins and dynamic fees**. The most prominent implementation is **Meteora** on Solana.

A DLMM splits the price range into small steps called bins. You choose which bins to fill and how to spread your tokens across them. Trades inside one bin happen at a fixed price, so they have no slippage. The dynamic part is the fee: it rises when the market gets volatile, which pays LPs more for the extra risk.

A DLMM does not move your liquidity for you. If the price leaves the bins you chose, you stop earning fees until the price returns or you rebalance, the same as in a CLMM. Some vaults and tools can rebalance for you, but that is a separate service with its own risks.

## Comparing the Three Models

Understanding the progression from AMMs to CLMMs to DLMMs helps you choose the right tool:

- **AMM (Standard)** -- Simple, fully passive, no management required. Capital inefficient because liquidity is spread across all prices. Best for LPs who want a set-and-forget approach.
- **CLMM (Concentrated)** -- Capital efficient, range-based positioning, significantly higher fees per dollar. Requires active monitoring and rebalancing. Best for LPs who can manage their positions.
- **DLMM (Dynamic)** -- Capital efficient, with liquidity placed in price bins and fees that rise with volatility. Still needs monitoring and rebalancing. Best for LPs who want fine control over where their liquidity sits.

## DeFi vs Traditional Banking

DeFi often pays more than a basic savings account. A typical savings account at a traditional bank offers 0.01% to 0.50% annual interest. In December 2026, the main stablecoin pools on Aave, a large lending protocol, paid about 3% to 4% a year. Other pools pay more, usually with more risk. These rates move every day, so check the current rate before you deposit.

Why the gap? Traditional banks carry enormous overhead: physical branches, employees, regulatory compliance, and a chain of intermediaries that each takes a cut. DeFi protocols are lean smart contracts. They connect depositors directly to the economic activity generating returns, with no middlemen skimming from the spread. Part of the gap also pays for risk: a bank deposit is usually insured, and a DeFi deposit is not.

Beyond yield, DeFi offers transparency -- you can verify every transaction on-chain through explorers like Solscan or Etherscan. There are no geographic restrictions, no credit checks, and fees are dramatically lower, especially on high-throughput chains like Solana and Layer 2 networks like Arbitrum.

## Key Takeaways

- **Liquidity pools** replace order books: LPs deposit token pairs into smart contracts and earn trading fees.
- **Standard AMMs** are simple and passive but capital inefficient, spreading liquidity from zero to infinity.
- **CLMMs** (Raydium, Orca) let LPs concentrate capital in specific price ranges for higher fee earnings, at the cost of active management.
- **DLMMs** (Meteora on Solana) place liquidity in price bins and raise fees when the market is volatile. You still have to rebalance when the price leaves your bins.
- DeFi can offer higher yields than a basic savings account by eliminating intermediary overhead, but these higher returns carry risks that bank deposits do not.
