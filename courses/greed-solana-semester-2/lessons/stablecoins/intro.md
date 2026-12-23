## Introduction

This lesson on stablecoins is brought to you by Maurice, a long-time Solana builder, artist, and former Head of Growth at Lulo. Active in crypto since the early Bitcoin days, Maurice has helped grow some of Solana's most recognizable projects, including MonkeDAO and the Build With MonkeDAO Grant Program. In this lesson, he breaks down how stablecoins work, why they matter, and how they power the on-chain economy.

Stablecoins — also known as digital dollars — represent one of the most significant innovations in blockchain technology. They solve the fundamental challenge of crypto volatility by pegging their value to a stable external asset, most commonly the U.S. dollar. The global stablecoin market was worth about $280 billion in December 2026, demonstrating their central role in the digital economy.

## What Are Stablecoins?

Stablecoins are cryptocurrencies designed to maintain a stable value by pegging their price to an external reference asset — the U.S. dollar, the Euro, gold, or other financial instruments. They provide consistent purchasing power in contrast to volatile assets like Bitcoin and SOL, making them ideal for everyday transactions, cross-border payments, and as a store of value.

![Stablecoin types: fiat-backed, crypto-backed, commodity-backed, and algorithmic](assets/v01-stablecoin-types.webp)

Stablecoins have become the bridge between traditional finance and DeFi. They let users participate in on-chain finance without exposure to crypto's extreme price volatility. Their stability comes from various collateralization mechanisms, each with different tradeoffs.

## The Stablecoin Trilemma

Every stablecoin issuer navigates a fundamental tradeoff called the **stablecoin trilemma**: the tension between **stability**, **decentralization**, and **capital efficiency**. No stablecoin can perfectly maximize all three:

- **Fiat-backed** (USDC, USDT) — high stability and capital efficiency, but centralized around an issuer
- **Crypto-collateralized** (USDS/DAI) — more decentralized, but requires over-collateralization (typically 150%+), reducing capital efficiency
- **Algorithmic** (UST) — capital-efficient and potentially decentralized, but stability risk is highest

## Types of Stablecoins

### Fiat-Collateralized

Fiat-backed stablecoins are backed by traditional currencies held in bank accounts and liquid instruments. For every token in circulation, the issuer holds an equivalent amount in reserve. Holders can redeem tokens for the underlying currency at a 1:1 ratio.

The two dominant examples are **USDT** (Tether, about $170 billion in December 2026) and **USDC** (Circle, about $69 billion). Both are over-collateralized — Tether is the 19th largest holder of U.S. Treasuries globally. On Solana, USDC is the largest stablecoin, with about 47% of the market in December 2026.

### Crypto-Collateralized

Crypto-backed stablecoins use cryptocurrency deposited into smart contracts as collateral. Sky Protocol's **USDS** (formerly MakerDAO's DAI) requires users to deposit crypto at 150%+ collateralization ratios. The collateral can be verified in real-time on the blockchain — a transparency advantage over fiat-backed systems.

### Commodity-Backed

These stablecoins derive stability from physical assets, primarily gold. **PAXG** (Pax Gold) and **XAUT** (Tether Gold) represent ownership of specific gold bars stored in audited vaults. Gold-backed tokens were worth about $5 billion in December 2026.

### Algorithmic

Algorithmic stablecoins attempt to maintain stability through programmatic supply adjustments rather than traditional collateral. The collapse of **TerraUSD (UST)** in May 2022 — resulting in over $60 billion in losses — demonstrated that mathematical models alone cannot guarantee stability under extreme stress. Ethena's **USDe** is sometimes put in this group, but it works in a different way. It is a synthetic dollar, backed by crypto and hedged with short futures positions. Its main risks are the hedge, the exchanges that hold it, and long periods of negative funding rates.

## Where Are the Reserves?

![How stablecoin reserves and redemption mechanisms work](assets/v02-stablecoin-reserves.webp)

For fiat-backed stablecoins, reserves should be held in segregated accounts at regulated financial institutions. The US GENIUS Act, signed into law on 18 July 2025, takes effect on 18 January 2027. It requires US issuers to hold reserves in high-quality liquid assets and to publish a monthly reserve report that an accounting firm examines.

For crypto-backed stablecoins like USDS, collateral is held in transparent smart contracts auditable in real-time. For commodity-backed tokens, physical backing is verified through third-party audits and unique serial number systems.

## Stablecoins on Solana

Solana hosts a diverse stablecoin ecosystem:

- **USDC** — Circle's dollar stablecoin, the largest on Solana
- **USDT** — Tether's dollar stablecoin, the largest globally
- **PYUSD** — PayPal's regulated USD stablecoin
- **USDS** — Sky Protocol's decentralized overcollateralized stablecoin
- **EURC** — Circle's Euro-backed stablecoin
- **BRZ** — Brazilian real-backed stablecoin for emerging markets

## Key Takeaways

- **Stablecoins** maintain a stable value by pegging to external assets, solving crypto's volatility problem.
- The **stablecoin trilemma** means no coin perfectly achieves stability, decentralization, and capital efficiency.
- **Fiat-backed stablecoins** (USDC, USDT) hold more than 90% of the market (December 2026) due to their simplicity and regulatory compliance.
- The **TerraUSD collapse** demonstrated the risks of purely algorithmic approaches.
- Stablecoins are especially valuable in **emerging markets**, providing dollar-denominated access without traditional banking.
