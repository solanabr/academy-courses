## Yield Farming: Putting Capital to Work

Yield farming is the practice of deploying tokens into DeFi protocols — liquidity pools, lending markets, or automated vaults — to earn returns. Rather than simply holding tokens and waiting for price appreciation, yield farmers actively move capital to wherever it generates the highest fees, interest, or reward tokens.

The concept gained mainstream traction during "DeFi Summer" in 2020, when Compound introduced its COMP governance token as an incentive for lenders and borrowers. That sparked a wave of protocols offering token rewards to attract liquidity, and users began migrating capital across platforms to chase the best yields.

On Solana, yield farming often takes the form of automated vault strategies. Platforms like Kamino and Meteora deploy user deposits across pools, lending markets, and hedging positions, optimizing returns without requiring manual intervention. Tools like DeFi Llama help users compare yields across protocols and chains.

Common yield farming strategies include:

- **Supplying tokens to liquidity pools** and earning a share of trading fees
- **Staking LP tokens** to earn additional reward tokens on top of trading fees
- **Lending assets** through protocols and earning interest from borrowers
- **Looping**: borrowing against deposited collateral, then re-depositing the borrowed funds to amplify exposure

Each strategy carries its own risk profile. Higher advertised APYs often come with higher complexity, more dependencies, and greater exposure to the risks covered below.

## Slippage: Why You Get Less Than You Expect

Slippage is the difference between the price you see when you initiate a trade and the price you actually receive when the trade executes. It is one of the most common — and most misunderstood — costs in DeFi trading.

Three factors drive slippage:

- **Liquidity depth**: Shallow pools move more in price with each trade. A pool with $100,000 in total liquidity handles a $1,000 trade very differently than a pool with $10,000,000.
- **Trade size**: Larger trades consume more of the available liquidity at the current price, pushing execution into worse price levels.
- **Confirmation speed**: Between the moment you submit a transaction and the moment it executes, the market may move. On Solana, with near-instant finality, this window is narrow. On slower chains, it can be significant.

DEXes like Raydium and Jupiter allow you to set a **slippage tolerance** — a maximum percentage the price can move before your trade automatically cancels. Setting it too tight causes failed transactions; setting it too loose means accepting worse prices.

Slippage is especially noticeable in low-liquidity pools, narrow CLMM ranges, or during periods of high volatility when many trades compete for the same liquidity.

## Price Impact: When You Move the Market

Price impact is related to slippage but distinct. While slippage includes external market movement, price impact measures specifically how **your trade** changes the pool price due to its size relative to the available liquidity.

AMMs use mathematical formulas to determine prices. The most common is the constant product formula:

**x * y = k**

Where x and y are the quantities of two tokens in the pool and k is a constant. When you buy token x, you add token y to the pool and remove token x. The formula forces the price to adjust to maintain the constant k.

The practical effect: if you trade $5,000 into a pool that holds only $10,000 of total liquidity, your trade alone moves the price dramatically. The first dollar of your trade executes near the displayed price, but each subsequent dollar executes at a progressively worse price as the pool rebalances.

Price impact is most significant in:

- **Shallow or newly created pools** with limited total liquidity
- **Large trades** relative to pool size
- **Exotic pairs** where liquidity is naturally thin

Before executing a large swap, always check the estimated price impact displayed by the DEX interface. If it exceeds a few percent, consider splitting the trade into smaller pieces or finding deeper liquidity on an aggregator like Jupiter.

## Impermanent Loss: The Hidden Cost of Providing Liquidity

Impermanent loss is the difference in value between providing liquidity to an AMM pool and simply holding the same tokens in your wallet. It is called "impermanent" because the loss only becomes permanent if you withdraw at a point when prices have diverged from your entry.

![Impermanent loss comparison showing holding tokens versus providing liquidity](assets/v01-impermanent-loss.webp)

Here is a concrete example:

- You deposit **1 ETH and 2,000 USDC** into a pool when ETH is priced at $2,000. Your total position is worth $4,000.
- ETH rises to **$4,000**. The AMM automatically rebalances: it sells ETH and buys USDC along the way to keep the pool balanced according to the constant product formula.
- When you withdraw, you receive approximately **0.707 ETH and 2,828 USDC**, worth about **$5,657**.
- Had you simply **held** the original 1 ETH and 2,000 USDC, you would have **$6,000**.

The $343 difference is impermanent loss. The AMM mechanically sold your appreciating asset (ETH) as it rose, leaving you with less of it than you started with.

Strategies to manage impermanent loss include:

- **Choosing lower-volatility pairs** (like stablecoin pairs) where prices move in tandem
- **Offsetting with trading fees** — if the pool generates enough fees, they can exceed the impermanent loss
- **Choosing ranges with care** in CLMMs and DLMMs: a tight range earns more fees while it is active, but it makes impermanent loss larger, not smaller
- **Monitoring positions** actively and withdrawing if divergence becomes too large

## Why These Concepts Matter

Yield farming, slippage, price impact, and impermanent loss are not abstract concepts — they are the mechanics that determine whether a DeFi strategy actually makes money. A vault advertising 50% APY means little if impermanent loss eats 30% of the principal. A swap at an attractive price means nothing if slippage costs another 5%.

Understanding these forces helps you distinguish strategies that genuinely compound value from those that bleed it despite flashy headline numbers.

## Key Takeaways

- **Yield farming** is deploying capital into DeFi protocols to earn fees, interest, or reward tokens — not just holding and hoping.
- **Slippage** is the gap between expected and actual trade price, driven by liquidity depth, trade size, and execution speed.
- **Price impact** is specifically how your trade moves the pool price, determined by the constant product formula and your trade's size relative to pool liquidity.
- **Impermanent loss** occurs when AMM rebalancing leaves you with less of the appreciating token than simply holding would have.
- Always check slippage tolerance and estimated price impact before executing trades, especially in shallow pools.
- High APY numbers mean nothing without accounting for the costs and risks underneath them.
