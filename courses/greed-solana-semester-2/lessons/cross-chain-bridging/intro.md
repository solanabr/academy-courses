## Introduction

Welcome to the final lesson of Semester 2 at GREED Academy. This lesson covers interoperability — how different blockchains communicate, share value, and connect their ecosystems. You will learn about Layer 2 scaling solutions, the differences between EVM and SVM architectures, how cross-chain bridges work, and the risks and opportunities that come with moving assets between chains.

## Why Interoperability Matters

Bitcoin was designed for peer-to-peer digital money — not smart contracts, dApps, or broader programmability. As new blockchains emerged to fill those gaps, it became clear that no single chain would dominate. Instead, these networks needed ways to connect and share value. That is interoperability: the ability for different blockchains to communicate and transfer assets.

![Blockchain interoperability landscape showing L1s, L2s, and bridges](assets/v01-interoperability-landscape.webp)

This ties directly to the **blockchain trilemma** — the tradeoff between scalability, security, and decentralization. Interoperability adds another dimension: how do chains connect without sacrificing security or decentralization?

## Layer 2 Scaling Solutions

Early Layer 1 blockchains like Ethereum could not scale for millions of users. High gas fees, congestion, and failed transactions were common. **Layer 2 solutions** process transactions on a separate chain and send results back to the main chain for settlement.

The blockchain stack:

- **Layer 0** — Shared infrastructure connecting blockchains (Cosmos, Polkadot)
- **Layer 1** — The base blockchain itself (Bitcoin, Solana, Ethereum)
- **Layer 2** — Scaling solutions built on top of L1 (Optimism, Arbitrum, zkSync)

There are two main L2 types:

- **Optimistic Rollups** (Optimism, Arbitrum) — Assume transactions are valid unless challenged
- **ZK-Rollups** (zkSync, Scroll, Starknet) — Use zero-knowledge proofs for instant verification

## EVM vs SVM

The **EVM** (Ethereum Virtual Machine) processes transactions sequentially and relies on L2s for scaling. Many chains (Avalanche, Polygon, BNB Chain) are EVM-compatible, making it easy for apps and users to move between them.

The **SVM** (Solana Virtual Machine) processes transactions in parallel, dramatically increasing throughput within a single layer. Solana was designed as a monolithic chain — built to handle high volume without needing L2s. But because the SVM is not EVM-compatible by default, cross-chain bridges are critical for connecting Solana to the rest of the ecosystem.

## The Cross-Chain Ecosystem

Several major protocols power cross-chain connectivity:

- **Wormhole** — Uses a network of "guardians" (trusted validators) who watch one chain and sign messages for another. When ETH is locked on Ethereum, guardians verify the event and a wrapped version is minted on Solana.
- **LayerZero** — Uses independent verifier networks (DVNs) to check each message and executors to deliver it. Each app can choose its own verifiers.
- **deBridge** — Combines data transfer with liquidity provisioning for capital-efficient cross-chain swaps and interactions.

Each protocol uses a different security model — guardians, verifier networks, or validators — and each comes with different tradeoffs between speed, decentralization, and risk.

## Benefits of Bridging

![Benefits and risks of cross-chain bridging](assets/v02-bridging-tradeoffs.webp)

- **Liquidity access** — Use assets from one chain on protocols native to another without selling and re-buying
- **Application diversity** — Access each chain's unique advantages without rebuilding everything
- **New opportunities** — Cross-chain arbitrage, multichain DAOs, and composability spanning L1s and L2s

## Risks of Bridging

- **Exploits and smart contract risk** — The Ronin Bridge hack ($600M) and Wormhole exploit ($320M) demonstrate the scale of potential losses. Bridge infrastructure is complex and difficult to audit.
- **Liquidity fragmentation** — Multiple bridges creating different wrapped versions of the same token split liquidity and confuse users.
- **Wrapped asset trust** — Bridged tokens are wrapped representations, not the original asset. If the bridge fails, your wrapped tokens may become worthless.

## Bridges vs Rollups

Rollups and bridges both move value across chains, but solve different problems:

- **Rollups** are **scaling solutions** — same ecosystem, different execution layer, anchored to the base chain's security
- **Bridges** are **interoperability solutions** — crossing into entirely separate ecosystems with different trust models

They are not mutually exclusive: bridges often connect rollups to each other or back to L1s.

## The Future of Interoperability

The industry is moving toward invisible bridging — where users do not need to think about which chain they are on. Projects like Circle's CCTP (burn-and-mint native USDC across chains), Chainlink CCIP (universal messaging), and LayerZero's OFT standard are working to abstract away complexity.

The future likely will not be one perfect solution — it will be many partial standards working together: rollups sharing common data layers, bridges using unified messaging formats, and apps becoming chain-agnostic.

## Key Takeaways

- **Layer 2 rollups** scale a single ecosystem; **bridges** connect separate blockchains.
- **EVM** chains share compatibility; **SVM** (Solana) processes in parallel but needs bridges to connect to EVM ecosystems.
- **Wormhole**, **LayerZero**, and **deBridge** use different security models for cross-chain transfers.
- **Bridge risks** include smart contract exploits, liquidity fragmentation, and wrapped asset trust.
- The future points toward **invisible interoperability** where chain complexity is abstracted away from users.
