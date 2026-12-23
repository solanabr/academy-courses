## Introduction

This lesson on perpetual futures is brought to you by Treggs, a seasoned voice in on-chain risk and trading. Formerly Head of Risk at Flash Trade, Treggs now works at Menace Finance and is building Seedplex. With experience across both centralized and decentralized markets, he brings clarity to one of the most powerful and misunderstood tools in crypto: perps.

You will learn what perpetual futures are, how they maintain price alignment without expiration dates, the difference between order book and oracle-based exchanges, and how leverage can be both a powerful tool and a serious risk.

## What Is a Perpetual Future?

A perpetual futures swap is a bet on the price of an asset — like Bitcoin or Solana — without actually owning the asset itself. This type of financial tool is called a **derivative**: its value is derived from the price of something else.

![How perpetual futures work: funding rate alignment between contract and spot price](assets/v01-perp-mechanics.webp)

Traditional futures contracts have an expiration date — at a set time, the contract settles at the real market price. Perpetual futures are different: **they never expire**. You can hold your position as long as your margin allows.

Without an expiration date, perpetuals use the **funding rate** to stay aligned with spot price:

- If the perp price is **above** spot, longs pay shorts
- If the perp price is **below** spot, shorts pay longs

This dynamic encourages traders to push the perpetual price back toward the actual market price. The funding rate is displayed as a positive or negative number on exchanges like Drift — positive means longs are paying shorts, negative means the reverse.

## Leverage: Power and Risk

The key difference from spot trading is **leverage**. Leverage amplifies the effect of price movements on your holdings:

- At **2x leverage**, a 10% price move creates a 20% change in portfolio value
- At **10x leverage**, a 10% move creates a 100% change — a full liquidation if the move goes against you
- At **100x leverage**, a 1% adverse move wipes out everything

Leverage makes perpetuals capital-efficient — you can take meaningful positions with less capital. But it demands respect. Start slow, use conservative leverage, and never risk more than you can afford to lose.

## Order Books vs Oracle-Based Pools

There are two main ways to trade perpetuals on-chain:

**Order Book (Peer-to-Peer)** — Traders place buy and sell offers on a public list. When a buyer and seller agree on a price, the trade executes. Decentralized examples include Hyperliquid and Drift. Order books offer more control and advanced order types but have a steeper learning curve and require sufficient counterparty liquidity.

**Oracle-Based Pools (Pool-to-Peer)** — Instead of matching with another trader, you trade against a shared liquidity pool. An oracle (a trusted data feed) provides the real-time market price. Examples include Flash Trade and Jupiter Perps. This model is simpler and guarantees execution at accurate pricing, but may carry higher holding costs through margin fees rather than funding rates.

## Liquidity and Market Makers

In order book trading, **market makers** keep the market active by continuously placing buy and sell orders, profiting from the small spread between them. Without market makers, finding a counterparty becomes difficult and prices become erratic.

In oracle-based pools, **anyone** can provide liquidity by depositing crypto into the shared pool. Liquidity providers earn fees from every trade but take on risk: if traders consistently profit against the pool, providers absorb losses. Historically, however, the aggregate trader tends to lose over time — Flash Trade's main pool has earned over $6.6 million from traders since inception.

## Portfolio Management Strategies

Perpetuals open up portfolio management strategies beyond simple buying and selling:

- **Hedging** — Short a perp to protect a long spot position against downside
- **Funding rate harvesting** — If the funding rate pays you to hold a position, sell spot and go long on the derivative instead, maintaining the same exposure while earning the funding premium
- **Capital efficiency** — Keep most assets in cold storage while using a small leveraged position for market exposure

## Key Takeaways

- **Perpetual futures** are derivatives that bet on asset prices without expiration dates.
- The **funding rate** keeps the perp price aligned with spot by transferring payments between longs and shorts.
- **Leverage** amplifies both gains and losses — use it conservatively.
- **Order book exchanges** match traders directly; **oracle-based pools** trade against shared liquidity with oracle pricing.
- Perpetuals enable advanced strategies like **hedging**, **funding rate harvesting**, and **capital-efficient exposure**.
