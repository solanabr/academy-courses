## Introduction

Tokens are the building blocks of blockchain ecosystems, representing everything from digital currency to ownership rights in decentralized applications. But how exactly are they created? In this lesson, we explore the origins of token creation, how smart contracts power the process, and the two paths available to builders on Solana: the hands-on technical route and the streamlined no-code approach.

## From Casino Chips to Smart Contracts

The concept of tokens predates cryptocurrency by decades. In traditional systems, tokens have always represented value or access rights -- casino chips stand in for money at a table, subway tokens grant passage through a turnstile, and loyalty points track spending at a retailer. These real-world analogues demonstrate the core principle: a token is a portable, standardized unit that represents something else.

The digital transformation of tokens began with Bitcoin in 2009, but Bitcoin was designed as a decentralized currency, not a programmable token system. The real revolution came with Ethereum in 2015, which introduced **smart contracts** -- self-executing programs that live on the blockchain. Smart contracts made it possible to create programmable tokens, leading to the ERC-20 standard and the Initial Coin Offering (ICO) boom of 2017. Since then, tokens have evolved from simple fundraising instruments into the core components of decentralized ecosystems.

## How Tokens Are Created via Smart Contracts

Tokens are not mined like Bitcoin. They are created through smart contracts -- automated code that governs their supply, transfers, and functionality. When a developer creates a token, they deploy a smart contract that defines parameters such as:

- **Total supply** -- how many tokens will exist (for example, 1 billion units)
- **Name and symbol** -- the token's identity (like "USDC" for a stablecoin)
- **Minting and burning** -- whether the supply can increase or decrease over time
- **Special privileges** -- features like staking, governance voting, or transaction fees

All of these rules are encoded in the smart contract that governs the token. Once deployed, the contract enforces these rules automatically, without any central authority.

![Token creation flowchart](assets/v01-token-creation-flow.webp)

## Creating Tokens on Solana

On Solana, token creation is handled by dedicated on-chain programs rather than custom smart contracts deployed for each token.

### The Technical Path

For developers who want full control, Solana offers three key programs:

- **The Token Program** handles minting, supply management, and transfers. It is the core program that every SPL token is built on.
- **The Token Metadata Program** (originally by Metaplex) adds metadata like name, symbol, description, and image to a token.
- **Token-2022** is the upgraded standard that supports advanced features like transfer fees, transfer hooks, confidential transfers, and default account states.

Creating a token manually involves initializing a mint account, setting authorities (mint authority, freeze authority, and update authority) using the `spl-token` CLI, and uploading metadata through tools like the Metaplex CLI or the Umi framework. This path offers maximum flexibility but comes with more complexity. Many developers today use frameworks like Anchor or libraries like `@solana/spl-token` to streamline the process.

### The No-Code Path

The majority of tokens on Solana today are launched without writing a single line of code. No-code launchpads handle everything -- mint creation, tokenomics setup, and initial liquidity -- through a simple form interface:

- **pump.fun** offers instant launches with built-in bonding curves
- **Raydium LaunchLab** provides structured token launches with liquidity provisioning
- **Moonshot, dev.fun, boop.fun** and others support community-driven launches
- **Believe, letsbonk, and similar platforms** cater to meme and community tokens

These tools abstract away the technical complexity. A creator fills out a form, presses mint, and the token is live on Solana. Behind the scenes, launchpads use the same shared programs that a CLI developer can use directly: the Token Program or Token-2022. New pump.fun coins, for example, can be created with Token-2022.

## Three Categories of Tokens

Not all tokens serve the same purpose. Blockchain tokens are generally classified into three major categories.

### Fungible Tokens

Fungible tokens are interchangeable -- each unit holds the same value and function as any other of its kind. On Solana, these are built using the SPL Token Program or Token-2022. Examples include:

- **Stablecoins** like USDC and USDT, pegged to the US dollar
- **Governance tokens** like MPLX (Metaplex) and veJUP that allow holders to vote on protocol decisions
- **Utility tokens** like PYTH, used to pay for and secure real-world data feeds

### Non-Fungible Tokens (NFTs)

NFTs represent uniqueness. On Solana, they have evolved beyond simple digital art into a versatile tool for creators, gamers, and protocols. Two dominant formats exist today:

- **Core NFTs** offer full-featured, upgradable assets with programmable royalties via Metaplex Core
- **Compressed NFTs** are optimized for mass minting at extremely low cost via Bubblegum, storing metadata in off-chain Merkle trees with only a hash on-chain

NFTs on Solana appear in art collections, gaming ecosystems, community access passes, loyalty programs, and experiment tracking.

### Security and Asset-Backed Tokens

Some tokens go beyond digital-first use cases to represent real-world value. Projects like Helium Mobile use tokens to deliver telecom credits. Governance systems issue tokens reflecting voting rights and treasury control. Tools like Streamflow tokenize salaries, vesting schedules, and grant allocations. Token-2022's extensions -- transfer restrictions, default account states, and custom authority controls -- give builders the tools to align with regulatory requirements when needed.

## Tokens Power the Ecosystem

Tokens serve as the currency, collateral, access mechanism, and rules of engagement for every major application on Solana. In lending protocols, users deposit tokens to borrow and earn yield. In decentralized exchanges, tokens are pooled to enable trading. In governance platforms, tokens are distributed and voted with to shape the future of on-chain communities. In games, NFTs represent characters and items. In wallets, tokens show net worth. Everything starts and ends with tokens.

## Key Takeaways

- Tokens are created through **smart contracts** that define their supply, name, transferability, and special features.
- On Solana, the **Token Program** handles core functionality, the **Metadata Program** adds identity, and **Token-2022** enables advanced extensions.
- Tokens can be created through a **technical path** (CLI and frameworks) or a **no-code path** (launchpads), both using the same shared programs (the Token Program or Token-2022).
- Blockchain tokens fall into three categories: **fungible** (currencies, governance), **non-fungible** (unique digital assets), and **security/asset-backed** (real-world value representations).
- Understanding how tokens are created is foundational to navigating the Solana ecosystem as a user or builder.
