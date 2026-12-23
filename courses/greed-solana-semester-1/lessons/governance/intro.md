## Introduction

In 2016, 3.6 million ETH -- worth billions of dollars at later prices -- were drained from The DAO because of a single smart contract bug. That hack revealed both the promise and the risk of on-chain governance, and it ultimately led to the Ethereum hard fork that split the chain into Ethereum and Ethereum Classic.

Governance is how groups of people make collective decisions. In web3, that means voting on proposals, managing treasuries, and setting protocol parameters -- all transparently recorded on-chain. In this lesson, you will learn what DAOs are, how on-chain governance works on Solana, and how to participate in a DAO yourself.

## What Is a DAO?

A Decentralized Autonomous Organization (DAO) is an organizational structure unique to blockchain. Instead of bylaws enforced by lawyers, a DAO is governed by smart contracts. Members participate in decision-making through on-chain voting, and approved proposals are executed automatically by the contract code.

![DAO governance flow from proposal to execution](assets/v01-dao-governance-flow.webp)

The key properties of a DAO are transparency (every vote is public and verifiable), trustlessness (no single party can alter the outcome), and automation (approved actions execute without manual intervention).

Not every community that calls itself a DAO actually is one. A Telegram group or Discord server is not a DAO. A true DAO requires on-chain governance structures, verifiable voting, and smart contracts that enforce its rules.

## On-Chain Governance vs Traditional Systems

On-chain governance is fundamentally different from any traditional voting system. Every decision is recorded immutably on the blockchain. Votes cannot be stolen, suppressed, or fabricated by a centralized authority.

Various governance models exist across the ecosystem:

- **Token-based voting** -- Voting power is proportional to the number of governance tokens held.
- **Delegated voting** -- Token holders delegate their voting power to trusted representatives.
- **NFT voting** -- Ownership of specific NFTs grants voting rights.
- **Quadratic voting** -- Voting power scales sublinearly with token count, promoting fairer representation.

## Governance on Solana: SPL-Governance and Realms

Solana's governance framework centers on the **SPL-Governance** program, developed by Solana Labs. It provides the smart contract infrastructure for creating and managing DAOs, while **Realms** serves as the primary user interface.

![Solana governance stack showing SPL-Governance and Realms](assets/v02-solana-governance-stack.webp)

Key features of SPL-Governance include:

- **Account structure** -- DAOs have native treasuries, governance accounts, and proposal accounts, each with specific roles and configurations.
- **Token locking** -- Members lock governance tokens to gain voting power.
- **Proposal lifecycle** -- Proposals move from draft to voting to execution. Votes can be changed before the voting period ends.
- **Multi-signature control** -- Critical actions can require multiple signers for added security.
- **Plugin system** -- Extensions like the Voter Stake Registry (VSR) allow customized voting power calculations and multi-token support.

Realms provides step-by-step wizards for creating Community Token DAOs, NFT Community DAOs, and Multisig DAOs. Its interface lets members deposit tokens, review proposals, cast votes, and manage treasury operations.

## Real-World DAOs on Solana

Several notable Solana projects use DAO governance:

- **Metaplex** -- The digital asset protocol manages its development through MPLX token holders who vote on protocol proposals.
- **Mango Markets** -- Uses its DAO for protocol upgrades and treasury management.
- **Marinade Finance** -- Employs a DAO to decide on staking parameters and reward distributions.
- **OpenBook** -- Manages protocol upgrades and fee structures through decentralized governance.

The DAO tooling ecosystem on Solana also includes **Squads** (multi-sig wallets), **Dialect** (smart messaging for DAO communications), and **Streamflow** (token vesting and payroll).

## How to Participate

Joining a DAO on Solana through Realms involves a few straightforward steps:

1. **Get the governance token** -- Purchase or earn the token used by the DAO you want to join.
2. **Connect your wallet** -- Visit the DAO's Realms page and connect your Solana wallet.
3. **Deposit tokens** -- Lock your governance tokens in Realms to gain voting power.
4. **Review and vote** -- Read proposals carefully, then cast your vote and confirm the transaction.
5. **Verify on-chain** -- Every vote is recorded on-chain and can be found through any Solana explorer.

## Key Takeaways

- A **DAO** is an on-chain organization governed by smart contracts and community votes, not a chat group.
- On-chain governance is **transparent, trustless, and tamper-proof** -- every vote is permanently recorded.
- Solana uses **SPL-Governance** (the program) and **Realms** (the interface) for DAO creation and management.
- To participate, you must **hold and deposit governance tokens** to gain voting power.
- DAOs on Solana remain early-stage, but projects like Metaplex, Mango, and Marinade demonstrate real, active governance.
