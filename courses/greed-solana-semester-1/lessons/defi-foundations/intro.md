## Introduction

For centuries, financial systems have been dominated by intermediaries: banks, brokers, and institutions that control access to financial services and profit from that control. When you deposit money in a bank, it does not sit idle -- the bank lends it out, invests it, and passes only a fraction of the return back to you. Decentralized Finance, or DeFi, offers an alternative.

In this lesson, you will learn what DeFi is, how it emerged, the major protocol types that make up the ecosystem, and how DeFi works specifically on Solana.

## The Road to DeFi

The 2008 financial crisis shattered trust in traditional banking. Millions lost homes, jobs, and savings while the institutions responsible faced few consequences. In early 2009, the Bitcoin genesis block was mined -- a direct response to these failures. Bitcoin's whitepaper outlined a vision for decentralized, trustless finance.

![DeFi ecosystem overview from TradFi to onchain finance](assets/v01-defi-ecosystem.webp)

DeFi as we know it became possible in 2015 when Ethereum launched smart contracts. MakerDAO, one of the earliest DeFi projects, created DAI -- a decentralized stablecoin backed by collateral and pegged to the US Dollar. From there, an explosion of protocols followed: decentralized exchanges like Uniswap, lending platforms like Aave and Compound, and derivatives platforms like Synthetix.

## What Makes DeFi Different

DeFi replaces traditional intermediaries with smart contracts. These automated programs allow lending, borrowing, trading, and earning interest in a trustless environment. The key advantages are:

- **No intermediaries** -- You interact directly with protocols, retaining full control over your assets.
- **Global and permissionless** -- Anyone with an internet connection can participate, regardless of location or status.
- **Transparent** -- All transactions, interest rates, and protocol rules are visible on-chain.
- **Competitive rates** -- Interest rates are set by market dynamics rather than opaque institutional decisions.

## Major Types of DeFi Protocols

The DeFi ecosystem contains several categories of protocols, each serving a distinct financial function:

- **Stablecoins** -- Tokens pegged to fiat currencies that provide price stability for trading and lending. Examples include USDC (backed by cash and Treasury reserves) and DAI (backed by collateral locked in smart contracts).
- **Decentralized Exchanges (DEXs)** -- Platforms for trading tokens without centralized intermediaries. AMM-based DEXs like Raydium and Orca use liquidity pools, while order-book DEXs like OpenBook match buyers and sellers directly.
- **Lending and Borrowing** -- Protocols like Kamino and Save (formerly Solend) let you deposit assets to earn interest or borrow against collateral.
- **Yield Farming and Aggregation** -- Platforms like Lulo aggregate yield across multiple protocols to optimize returns.
- **Liquid Staking** -- Covered in the Staking and Validators lesson: protocols that issue tradeable tokens representing staked SOL.
- **Derivatives and Prediction Markets** -- Platforms for trading futures, options, and event outcomes.

## DeFi on Solana

Solana's high speed and low fees make it an attractive chain for DeFi. Key protocols include:

- **Jupiter** -- The leading DEX aggregator, routing swaps across multiple platforms for the best rates.
- **Raydium** -- A major DEX built on liquidity pools. It also offers perpetuals.
- **Orca** -- A user-friendly DEX popular with newcomers.
- **Kamino Finance** -- Automated yield optimization for liquidity providers.
- **Marinade Finance** -- Liquid staking with mSOL, usable across DeFi while earning staking rewards.

## Borrowing and Lending: A Closer Look

Borrowing and lending are central pillars of DeFi. Users deposit assets as collateral and borrow other tokens against them -- similar to what banks do, but fully automated and transparent.

Key concepts to understand:

- **APY vs APR** -- APY includes compounding; APR does not. A platform advertising 20% APY compounded daily translates to roughly 18.18% APR. Always check which metric is being used.
- **Liquidation risk** -- If the value of your collateral falls below the protocol's threshold, it is automatically sold to repay your loan. This is called liquidation, and it happens fast during market swings. Unlike a margin call from a broker, it usually gives you no extra time to add funds.
- **Smart contract risk** -- All DeFi protocols carry the risk of bugs or vulnerabilities in their code that could lead to loss of funds.
- **Variable vs fixed rates** -- Most DeFi rates are variable, fluctuating with market conditions. Fixed-rate options exist but are less common.

## Key Takeaways

- **DeFi** replaces traditional financial intermediaries with smart contracts, enabling trustless, permissionless finance.
- Major protocol types include **stablecoins, DEXs, lending platforms, yield aggregators**, and **derivatives**.
- Solana's speed and low fees power a growing DeFi ecosystem led by **Jupiter, Raydium, Kamino**, and others.
- Always distinguish **APY from APR** and understand **liquidation risk** before borrowing.
- DeFi is powerful but carries real risks: smart contract vulnerabilities, market volatility, and misleading yield metrics.
