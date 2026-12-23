## Introduction

After learning how to manage your wallets and sign safely in Lesson 1, it is time to explore what those wallets actually hold — digital assets. This lesson covers the fundamentals of digital assets on Solana, from fungible tokens and NFTs to the token standards that power them. You will learn how tokens are created, what gives them value, and how Solana's architecture (along with tools like Metaplex) shapes the way assets live and evolve on-chain.

## What Is a Digital Asset?

A digital asset is anything that exists only in digital form and comes with defined ownership and usage rights. On-chain, that includes fungible tokens (like SOL, USDC, or BONK), non-fungible tokens (NFTs), and tokenized representations of real-world assets (RWAs). These assets are programmable, borderless, and composable — they can be transferred peer-to-peer without intermediaries.

![Digital asset types on Solana from fungible tokens to RWAs](assets/v01-digital-asset-types.webp)

## Value and Utility

Not all tokens are created equal. Token value is driven by two forces:

- **Utility** — how a token is actually used. SOL has value because it powers transactions on Solana. A governance token has value because it grants voting power. An NFT might unlock access to a gated community or game.
- **Speculation** — buying something today in hopes that others will want it more tomorrow. Meme tokens and early-stage projects often derive most of their value from market sentiment.

Most tokens fall somewhere in between: utility gives the token structure, speculation gives it momentum. The most promising projects design tokens with real usage in mind — not just hype cycles.

## Token Standards on Solana

A token standard is a shared set of rules that tells wallets, apps, and programs how to create, manage, and interact with tokens. On Solana, the ecosystem evolved through several key standards.

### SPL Token Program

Solana's foundational token model is the **SPL Token Program** — the base layer for all fungible and non-fungible tokens. It defines how mint accounts, token accounts, authorities, and transfers work. Even NFTs were originally just SPL tokens with a supply of 1 and 0 decimals.

The SPL Token Program was intentionally minimal. It provided a lightweight interface but lacked features like metadata, royalties, or programmable behavior. In 2023, Solana introduced **Token-2022** (Token Extensions), which adds native support for optional features like interest-bearing tokens, transfer hooks, non-transferable assets, and confidential transfers.

### Metaplex

Metaplex launched in 2021 to fill a critical gap: the SPL Token Program did not support metadata. Metaplex built the **Token Metadata Program**, attaching rich structured metadata — names, images, creators, collections, and royalties — to any SPL token. Today, over 90% of fungible tokens and 99% of NFTs on Solana use Metaplex Token Metadata.

This ecosystem eventually enabled **Programmable NFTs** (pNFTs) with protocol-enforced royalties, **compressed NFTs** (cNFTs) for cost-efficient large-scale mints using Merkle trees, and **hybrid tokens** (MPL-404) that enable fungible-to-NFT swaps.

### Metaplex Core

In 2024, Metaplex introduced **Core** — a modern NFT standard that consolidates the traditional multi-account model (mint, metadata, edition) into a **single account per asset**. This dramatically reduces rent costs and simplifies development.

![Comparison of traditional multi-account NFT model versus Metaplex Core single-account model](assets/v02-metaplex-core-vs-traditional.webp)

Core uses a **plugin-based architecture** — need royalties? Add the royalty plugin. Need freeze delegates? Add that plugin. This modularity makes Core ideal for scalable apps, games, and tools that demand composability and cost-efficiency.

## Beyond Solana: SVM vs EVM

Ethereum pioneered token standards like ERC-20 (fungible) and ERC-721 (NFTs). Every EVM-compatible chain inherited these patterns. On Solana, the **SVM** (Solana Virtual Machine) processes transactions in parallel, dramatically increasing throughput compared to the EVM's sequential execution.

This architectural difference shapes everything — from how assets are managed to how fast and cheap transactions can be. EVM chains define asset behavior in individual smart contracts, while Solana uses shared programs (SPL Token, Metaplex) that define common behavior once for the entire ecosystem.

## The Future of Digital Assets

Token standards are becoming more expressive. On Solana, Core brings modular plugins and cheaper minting. On Ethereum, standards like ERC-6551 explore tokens that can own other assets. Real-world assets like real estate, treasuries, and carbon credits are moving on-chain. Communities use NFTs for membership, reputation, and gated access, while games blend fungible and non-fungible items in hybrid models.

## Key Takeaways

- **Digital assets** include fungible tokens, NFTs, and tokenized real-world assets — all programmable and composable on-chain.
- **SPL Token** is Solana's foundational token program; **Token-2022** extends it with optional features.
- **Metaplex** added metadata to SPL tokens and now powers the vast majority of Solana's digital asset ecosystem.
- **Metaplex Core** uses a single-account model with plugins, reducing cost and complexity for NFT creation.
- Token value comes from both **utility** (functional use) and **speculation** (market demand).
