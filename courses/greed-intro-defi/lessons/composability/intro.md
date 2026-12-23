## What is Composability?

In DeFi, individual protocols each serve a specific role: one handles token swaps, another manages lending, another provides liquidity pools. But the real power of decentralized finance emerges when these protocols start working together. Composability is the ability of one protocol to interact with and build on top of another, permissionlessly and on-chain, without needing any special integration or approval.

Think of it this way: a lending protocol does not need to ask a DEX for permission to accept its LP tokens as collateral. It simply reads the token standard, verifies the value through an oracle, and executes. This openness is what transforms DeFi from a collection of isolated tools into an interconnected financial system.

## The Money Legos Metaphor

Composability is often described using the metaphor of "money Legos" — a term popularized in the Ethereum community. Each DeFi protocol is like a building block. On its own, a single block has limited utility. But when you snap blocks together, you can build increasingly complex and powerful structures.

![Money Legos diagram showing DeFi protocols stacking together as building blocks](assets/v01-money-legos.webp)

On Solana, the ecosystem of composable protocols is rich. At the base layer, you have SPL token standards that ensure every asset behaves consistently. On top of that sit liquidity pools (Raydium, Orca), lending markets (Kamino), aggregators (Jupiter), and automated vaults — each building on the layer beneath it.

## Simple vs Advanced Composability

**Simple composability** follows a straightforward chain of inputs and outputs. For example:

1. You deposit USDC into a lending protocol like Kamino.
2. You receive a yield-bearing receipt token in return.
3. You take that receipt token and use it as collateral in another protocol, or deposit it into a vault for additional yield.

The output of one protocol becomes the input of another. Each step is a distinct action, but they link together seamlessly.

**Advanced composability** takes this further. Consider an automated vault that:

- Deposits tokens into a liquidity pool
- Stakes the resulting LP tokens for additional incentive rewards
- Auto-claims those rewards at regular intervals
- Reinvests the rewards back into the pool to compound returns

Protocols like Meteora on Solana use dynamic liquidity strategies that handle this entire flow automatically. The user deposits once; the vault manages the composable stack behind the scenes.

## How Protocols Link Together

The technical foundation of composability is straightforward: smart contracts expose standardized functions. Functions like `deposit()`, `borrow()`, `swap()`, and `claimRewards()` are callable by any other smart contract on the same blockchain. No permissions, no APIs, no handshake agreements — just one program invoking another's public interface.

This matters because interactions happen **atomically**. On Solana, a single transaction can bundle multiple program calls: deposit tokens into a pool, stake the LP receipt, claim pending rewards, and reinvest — all in one atomic operation. If any step fails, the entire transaction reverts. There is no intermediate state where your tokens are stuck between protocols.

This atomicity is what makes DeFi composability fundamentally different from traditional financial integrations, where each step involves a separate system, a separate settlement window, and a separate failure point.

## Oracles and Shared Data

Composability extends beyond token flows — it applies to data as well. Oracles are services that feed real-world information, particularly asset prices, into smart contracts. This data is shared across the entire ecosystem.

On Solana, Pyth Network and Switchboard are the dominant oracle providers. A single Pyth price feed for SOL/USD might be consumed by:

- A lending protocol to determine collateral values and liquidation thresholds
- A stablecoin system to maintain its peg
- A derivatives platform to settle positions
- A vault to calculate its net asset value

Many protocols depend on the same oracle feeds. This shared infrastructure accelerates development — a new protocol does not need to build its own pricing system — but it also means that a single data source can influence a large portion of the DeFi stack.

## Token Standards as Building Blocks

Composability also depends on standardized token formats. On Ethereum, ERC-20 tokens and the ERC-4626 vault standard define how assets behave. On Solana, SPL tokens and program-owned accounts serve the same role.

Standardization means that protocols do not need to understand what an asset represents — only how it behaves. An LP token from Raydium, a vault share from Kamino, and a yield-bearing receipt from a lending market are all SPL tokens. Any protocol that accepts SPL tokens can work with all of them. This creates the conditions for nested systems: vaults inside vaults, strategies built on strategies, each layer treating the layer below as a standard building block.

## Risks of Composability

Composability accelerates innovation, but it also means that risk is shared across the stack. When you trust a vault, you are not just trusting that vault's smart contract — you are trusting every protocol it interacts with, every oracle it reads from, and every token standard it depends on.

If a base-layer protocol has a vulnerability, every protocol built on top of it is exposed. If an oracle feeds incorrect price data, every lending market, vault, and liquidation engine that consumes that data can malfunction. These are **cascading failures**, and they are the defining risk of composable systems.

Understanding composability is not just about seeing how protocols connect — it is about understanding where risk lives in the dependency chain.

## Key Takeaways

- **Composability** means DeFi protocols can interact permissionlessly, with the output of one becoming the input of another.
- The **money Legos** metaphor captures how standardized building blocks snap together to form complex financial systems.
- **Atomic transactions** on Solana allow multiple protocol interactions to execute in a single operation — all succeed or all fail.
- **Oracles** like Pyth and Switchboard provide shared price data that many protocols depend on.
- **Token standards** (SPL on Solana) ensure that any protocol can accept and work with any compliant asset.
- The primary risk is **cascading failure**: a vulnerability in one layer can ripple through every protocol built on top of it.
