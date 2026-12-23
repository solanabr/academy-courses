## What Is DeFi?

Decentralized Finance, or DeFi, is one of the most transformative applications of blockchain technology. It reimagines traditional financial systems -- lending, borrowing, trading, and saving -- by replacing banks, brokers, and other intermediaries with smart contracts running on public blockchains like Solana and Ethereum.

In traditional finance (often called TradFi), every transaction passes through a middleman. When you swap currencies, a bank takes a cut. When you borrow, a lender sets the terms and decides who qualifies. DeFi removes that gatekeeper entirely. Instead, transparent, self-executing programs handle the logic, and anyone with an internet connection and a wallet can participate.

![TradFi vs DeFi comparison showing bank middleman versus smart contract direct access](assets/v01-tradfi-vs-defi.webp)

The result is a parallel financial system: permissionless, transparent, and accessible worldwide. Platforms like Orca and Raydium let users swap tokens on Solana, while protocols like Kamino enable lending and borrowing -- all without filling out an application or trusting a central institution.

## The Three Pillars of DeFi

### Liquidity Pools

In traditional markets, professional market makers maintain order books, quoting prices and profiting from the spread. DeFi replaces this model with **liquidity pools**: shared reserves of tokens locked in a smart contract.

Here is how it works. Users called **liquidity providers (LPs)** deposit equal values of two tokens -- for example, SOL and USDC -- into a pool. An algorithm called an **Automated Market Maker (AMM)** uses these reserves to price every trade. When someone swaps SOL for USDC, the AMM adjusts the pool balances and the price automatically. In return, LPs earn a share of every trading fee the pool generates.

Protocols like Raydium and Orca on Solana make this process straightforward: connect your wallet, choose a trading pair, deposit tokens, and start earning.

### Lending and Borrowing

DeFi lending protocols let users supply assets to earn interest or borrow against collateral they already hold. Unlike a bank loan, there is no credit check, no approval committee, and no waiting period. Protocols like Aave (on Ethereum) and Kamino (on Solana) use algorithmic interest rate models that adjust in real time based on supply and demand.

One of the most remarkable innovations in DeFi lending is the **flash loan**. A flash loan lets you borrow any amount without putting up collateral, provided you repay the entire sum within a single blockchain transaction. If repayment fails, the whole transaction reverts as if it never happened. Flash loans enable arbitrage, collateral swaps, and self-liquidation strategies that would be impossible in traditional finance.

### Stablecoins

Volatility is one of the biggest barriers to using crypto for everyday finance. Stablecoins solve this by pegging their value to a stable asset, typically the US dollar. USDC and USDT are backed by reserves held by centralized issuers, while DAI takes a more decentralized approach: it is minted through Sky (formerly MakerDAO), where users lock collateral in smart contracts to generate new DAI.

Stablecoins serve as the backbone of DeFi. They are the base currency for most liquidity pools, lending markets, and yield strategies, providing a reliable unit of account in an otherwise volatile ecosystem.

## DeFi and the Blockchain Ecosystem

### Smart Contracts

At the heart of every DeFi protocol is a **smart contract**: a program deployed on a blockchain that executes automatically when predefined conditions are met. On Ethereum, these are written in Solidity; on Solana, they are called "programs" and are typically built with Rust or Anchor.

Smart contracts handle deposits, calculate interest, execute trades, and enforce liquidation rules without human intervention. Because their code is public and verifiable, anyone can audit the logic. That said, bugs in smart contracts can lead to exploits, which is why professional security audits are a critical part of any serious DeFi protocol.

### Oracles

Smart contracts live on-chain and have no native way to access real-world data like asset prices or interest rates. **Oracles** bridge that gap. They are services that fetch external data and deliver it to smart contracts in a trustworthy format.

On Solana, **Pyth Network** provides high-frequency price feeds used by lending protocols to calculate collateralization ratios and trigger liquidations. On Ethereum, **Chainlink** fills a similar role. Without reliable oracles, DeFi protocols could not accurately value collateral, maintain stablecoin pegs, or settle derivatives.

### Token Standards

For DeFi protocols to interoperate seamlessly, tokens need to follow shared rules. On Ethereum, the **ERC-20** standard defines how fungible tokens behave -- transfer, approve, check balance -- so any ERC-20 token works with any ERC-20-compatible protocol. On Solana, the equivalent is the **SPL token standard**, which serves the same purpose across the Solana ecosystem.

NFTs follow their own standards: **ERC-721** on Ethereum and the **Metaplex** standard on Solana. These standards ensure that tokens, whether fungible or not, are compatible across wallets, DEXs, lending markets, and any other DeFi application.

## Challenges Ahead

DeFi is not without risk. Hacks and exploits of DeFi protocols have caused more than $9 billion in losses, according to DefiLlama (December 2026). Regulatory frameworks are still evolving, and the complexity of interacting protocols can expose users to risks they may not fully understand. As DeFi matures, security practices, formal verification, and clearer regulation will be essential to its long-term growth.

## Key Takeaways

- **DeFi replaces intermediaries with smart contracts**, enabling permissionless, transparent financial services on public blockchains.
- **Liquidity pools** let anyone become a market maker by depositing token pairs and earning trading fees.
- **Lending protocols** offer algorithmic interest rates and innovations like flash loans that have no TradFi equivalent.
- **Stablecoins** provide price stability and serve as the base currency across DeFi.
- **Oracles** (Pyth on Solana, Chainlink on Ethereum) supply the real-world data that DeFi protocols need to function accurately.
- **Token standards** (SPL on Solana, ERC-20 on Ethereum) ensure interoperability across the ecosystem.
