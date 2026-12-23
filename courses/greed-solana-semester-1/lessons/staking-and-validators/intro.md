## Introduction

Staking is one of the most important activities you can perform on Solana. By delegating your SOL to a validator, you help secure the network, participate in its operation, and earn rewards in return. In this lesson, you will learn how staking works, what validators do, and how to make informed decisions about where to delegate your tokens.

## What Is Staking?

Solana is a proof-of-stake (PoS) blockchain. Instead of miners competing to solve puzzles (as in proof-of-work), validators are selected to propose and confirm blocks based on how much SOL is staked with them. Staking means locking your SOL in a special account and delegating it to a validator you trust. In return, you earn rewards proportional to your stake and the validator's performance.

Staking matters because it lets you support the network without running your own node. You contribute to Solana's security and decentralization while earning passive income on your tokens.

![Staking and validator architecture on Solana](assets/v01-staking-architecture.webp)

## Network Nodes

Solana has two main types of nodes:

- **Consensus Validators** verify transactions, propose new blocks, and vote in the consensus process. The more SOL delegated to a validator, the more weight their vote carries. These nodes are what keep the network decentralized and secure.
- **RPC Nodes** respond to queries from developers and users but do not participate in consensus. They are the bridge between applications and the blockchain.

Validators earn revenue in three ways: commission on inflation rewards distributed each epoch, commission on MEV (Maximum Extractable Value) captured by specialized clients like Jito, and block rewards from transaction base fees and priority fees. As of December 2026, about 640 validators run on Solana, with a "superminority" of 18 controlling over one-third of total stake.

## Native Staking vs Liquid Staking

There are two main ways to stake on Solana:

**Native Staking** is the straightforward approach. You create a stake account, delegate it to a validator, and earn rewards that auto-compound at the end of each epoch (about 26 hours in December 2026). Your wallet owns the stake account directly, and you can split it, merge it, or move it to another validator. To move it, you deactivate the stake, wait for the epoch to end, and then delegate again. Native staking carries minimal risk -- the worst that happens is lower rewards if your validator underperforms.

![Native staking vs liquid staking comparison](assets/v02-staking-types.webp)

**Liquid Staking** works through stake pools. Instead of a stake account, you receive an SPL token (a "liquid staking token" or LST) that represents your share of the pool. LSTs like mSOL, jitoSOL, or bSOL can be used across DeFi protocols while still accruing staking rewards. The trade-off is a small additional smart contract risk and the pool's fee structure.

## Choosing a Validator

Picking the right validator is one of the most consequential decisions you make as a staker. Here is what to evaluate:

- **Performance** -- Look for high uptime and low skip rates. Reliable validators maximize your rewards.
- **Commission** -- Validators charge a percentage of your rewards. Use tools like StakeView or Validators.app to compare real yield after fees.
- **Decentralization** -- Avoid validators in the superminority. Spreading stake to smaller, reliable validators strengthens the network.
- **Values** -- Support validators that contribute to the ecosystem, whether through governance participation, open-source tooling, community education, or infrastructure development.

Avoid staking through centralized exchanges when possible. They concentrate stake and reduce your control over your delegation.

## How to Stake and Unstake

Most Solana wallets (Phantom, Solflare, Backpack) have built-in staking interfaces. The process is simple: navigate to the staking section, search for your chosen validator, enter the amount, and confirm the transaction. Your stake activates at the next epoch boundary.

To unstake, select your stake account, click "Unstake," and confirm. Your SOL becomes withdrawable after the current epoch ends -- typically within about a day. There is no slashing penalty for unstaking.

You can also check your stake account details on explorers like Solscan or Solana Explorer, where you can see activation epoch, current rewards, and the authorities attached to your account.

## Key Takeaways

- **Staking** means delegating SOL to a validator to earn rewards and support network security.
- **Consensus validators** produce blocks and vote; **RPC nodes** serve data to applications.
- **Native staking** is the simplest and safest option; **liquid staking** adds DeFi flexibility at the cost of small additional risk.
- Choose validators based on **performance, commission, decentralization impact, and values**.
- Unstaking takes effect at the **next epoch boundary**, within about a day, with no penalty.
