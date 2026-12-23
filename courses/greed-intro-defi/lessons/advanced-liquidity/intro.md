## The Evolution of Liquidity in DeFi

Every trade on a decentralized exchange depends on liquidity -- the pool of assets available for swapping. How that liquidity is deployed determines capital efficiency, fee earnings for providers, and execution quality for traders. This lesson traces the evolution from standard AMMs through concentrated liquidity to dynamic liquidity models, all of which are live on Solana today.

![Three-panel comparison of AMM, CLMM, and DLMM liquidity curves](assets/v01-liquidity-models.webp)

## The Limitation of Traditional AMMs

Standard Automated Market Makers like Uniswap V2 use the constant-product formula: **x * y = k**. This means liquidity is spread uniformly across the entire price range, from zero to infinity.

The simplicity is appealing -- deposit two tokens in equal value, and the pool handles everything. No range selection, no monitoring, no rebalancing. But this passive model carries a significant cost: the vast majority of deposited capital sits in price ranges where trading never happens.

If SOL trades at $25, the liquidity allocated to the $0.01 range and the $10,000 range earns nothing. Only the thin slice around the current price is actively facilitating trades. The result is poor capital efficiency -- LPs earn fees on a small fraction of their deposit, and they bear impermanent loss on the full amount.

## Concentrated Liquidity: CLMMs

Concentrated Liquidity Market Makers were first introduced by Uniswap V3 and quickly adopted on Solana by Raydium and Orca Whirlpool. The core idea is straightforward: instead of spreading liquidity across the entire price curve, LPs choose a specific price range where their capital will be active.

A liquidity provider on a SOL/USDC pool might set a range of $20 to $30. All their capital is concentrated in that band, meaning it works much harder when the price is within range. The same dollar amount generates significantly more fees compared to a traditional AMM.

**The trade-off is active management.** If the price moves outside the LP's chosen range:

- The position stops earning fees entirely.
- The LP holds only one side of the pair (fully converted to the quote asset if price rose above the range, or to the base asset if it fell below).
- The LP must manually withdraw and reposition to start earning again.

### CLMM Strategies

The optimal strategy depends on the pair's volatility:

- **Stable pairs** (USDC/USDT): Very tight ranges work well. Price barely moves, so the risk of going out of range is low and fee efficiency is high.
- **Volatile pairs** (SOL/USDC): A narrower range generates higher fees when active but requires frequent adjustment as the price swings. A wider range earns less per trade but stays active longer with less management overhead.

Automation tools like Gamma, Arrakis, and Visor have emerged to help manage CLMM positions, automatically rebalancing when the price drifts. On Solana, some vault protocols offer similar automation for Raydium and Orca Whirlpool positions.

## Dynamic Liquidity: DLMMs

Dynamic Liquidity Market Makers take concentrated liquidity a step further by automating range management at the protocol level. Instead of relying on external tools or manual intervention, the protocol itself adjusts liquidity positions based on real-time market conditions.

The most prominent DLMM implementation on Solana is **Meteora**. Its dynamic liquidity pools aim to:

- **Keep liquidity active longer** by automatically repositioning as the price moves.
- **Reduce manual rebalancing** so LPs do not need to constantly monitor and adjust.
- **Improve capital efficiency** by ensuring deposited funds are always near the active trading price.
- **Adapt to volatility** by widening or narrowing the effective range based on market behavior.

For LPs who want the capital efficiency benefits of concentrated liquidity without the operational overhead of active management, DLMMs offer a middle ground. The automation is not free -- it involves protocol-level decisions about when and how to rebalance -- but it significantly lowers the barrier to efficient liquidity provision.

## Comparing the Three Models

**Standard AMMs** are the simplest model. Deposit and forget. Capital efficiency is low, but there is no management required. Best suited for long-tail pairs where simplicity matters more than optimization.

**CLMMs** offer dramatically better capital efficiency. The same deposit can earn multiples of what it would in a standard AMM, but only while the price stays in range. Active management is required, making them better suited for experienced LPs or those using automation tools.

**DLMMs** combine the efficiency gains of concentrated liquidity with automated range adjustment. They reduce the hands-on management that CLMMs demand while keeping capital productive. The trade-off is trusting the protocol's rebalancing logic and accepting the fees or costs associated with automated repositioning.

The trend in DeFi liquidity design is clear: from passive and inefficient toward dynamic and optimized. Each generation solves the previous model's main limitation while introducing new considerations.

## Where These Models Are Used Today

On Solana's DeFi ecosystem, all three models coexist:

- **Standard AMM:** Raydium's legacy pools and other traditional DEXs.
- **CLMM:** Raydium CLMM and Orca Whirlpool are the leading implementations, widely used for major trading pairs.
- **DLMM:** Meteora's dynamic pools represent the newest generation, gaining adoption for their automated approach.

The typical flow for providing liquidity on any of these platforms is similar: connect a wallet (Phantom, Solflare), select a trading pair, choose your range or strategy, and confirm the deposit transaction. For learners looking to experiment, Solana's Devnet provides a risk-free environment to try each model.

## Key Takeaways

- **Traditional AMMs** spread liquidity from zero to infinity, making them simple but capital-inefficient -- most deposited funds never earn fees.
- **CLMMs** let LPs concentrate capital in a chosen price range for dramatically higher efficiency, but positions require active monitoring and repositioning when the price moves outside the range.
- **DLMMs** automate range adjustment at the protocol level, keeping liquidity active with less manual intervention. Meteora is the leading DLMM on Solana.
- **The right model depends on context:** stable pairs benefit from tight CLMM ranges, volatile pairs may favor DLMMs or wider ranges, and long-tail pairs may still work best with standard AMMs.
- **Understanding liquidity design** helps you evaluate the true source of yield and the real risks behind any APY number.
