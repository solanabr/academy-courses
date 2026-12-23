## Introduction

This lesson dives deeper into governance — not the government kind, but the frameworks, decisions, and dynamics that shape Decentralized Autonomous Organizations (DAOs). If you completed the governance lesson in Semester 1, you already know what DAOs are and how voting works. This time, we are going deeper into the philosophy, structure, and tensions of governance design itself.

At its core, a DAO is a group of people with a shared purpose making decisions together, transparently and on-chain. DAOs attempt to solve one of the oldest problems in human coordination: how to design an organization that makes decisions at scale without a CEO.

## The Three Cornerstones of Effective Governance

![Three pillars of DAO governance: sentiment, treasury, and engagement](assets/v01-governance-pillars.webp)

Strong governance rests on three interlocking pillars, as described by the Realms team:

- **Measuring Sentiment** — A DAO must sense the mood of its community. Whether through Snapshot polls, Discord reactions, or formal voting on platforms like Realms, reading the room matters. On Solana, projects like Helium and Dialect use governance to align upgrades with real-world user sentiment.
- **Treasury Management** — DAOs often control substantial treasuries, and how they deploy funds is central to their survival. Budgeting, grants, compensation, and investments all flow through this pillar. On Solana, DAOs like Jito, Drift, and Marinade coordinate emissions and protocol fees using Realms' treasury tools.
- **Stakeholder Engagement** — A DAO is only as strong as the people behind it. Cultivating participation, onboarding contributors, and ensuring clarity on how to get involved keeps the organization alive. Tools like VSR (Voter Stake Registry) and identity plugins like Civic help DAOs scale participation.

These three elements form a feedback loop: sentiment guides priorities, the treasury funds action, and engagement sustains momentum.

## Types of DAOs

DAOs are fluid entities that often perform multiple roles simultaneously. Common patterns include:

- **Protocol DAOs** — Govern decentralized protocols like DEXs, lending markets, and oracles. On Solana: Pyth, Drift, Jito, Jupiter, and Metaplex.
- **Social DAOs** — Form around identity and shared purpose. On Solana: MonkeDAO, BonkDAO, and IslandDAO.
- **Investment DAOs** — Pool capital and vote on deployments. Members collectively decide where funds go.
- **Grant DAOs** — Distribute funding to builders and ecosystem initiatives. On Solana: R.E.D. (Realms Ecosystem DAO).

## Governance Models

A governance model defines how voting power works and how influence is distributed:

- **Token-Weighted** — The default for most DAOs. Voting power is proportional to tokens held. Simple but susceptible to plutocracy where whales dominate.
- **Quadratic** — Each additional vote costs more, amplifying smaller holders while limiting whales. Requires sybil resistance to function properly.
- **Futarchy** — Decisions are made via prediction markets tied to measurable metrics like TVL or revenue. On Solana, MetaDAO is pioneering this approach.
- **Conviction Voting** — Voting power accumulates the longer a participant signals support. Prioritizes commitment over wealth or speed.

![Comparison of four governance models: token, quadratic, futarchy, and conviction](assets/v02-governance-models.webp)

## Rules and Bylaws

What truly defines a DAO over time is its rules — its constitution. The best rules create enough structure to protect the organization without suffocating it.

MonkeDAO exemplifies this with a tiered proposal process: proposals begin informally, move through community review (Lower TreeHouse Vote), and advance to on-chain voting (Upper TreeHouse Vote) with category-specific quorum thresholds. Metaplex DAO governs protocol upgrades and treasury spending through community-authored proposals (MIPs) using Realms infrastructure.

## Mitigating Bad Actors

DAOs face attack vectors from smart contract vulnerabilities to low voter participation. Safeguards include smart contract audits, security councils, legal wrappers, and delegation models where skilled contributors act on behalf of the broader community.

On Solana, Jito DAO demonstrates strong risk mitigation: a multi-sig-controlled treasury, robust community discussions before voting, and clear separation between trustless execution and human oversight.

## Key Takeaways

- Effective DAO governance rests on **measuring sentiment**, **treasury management**, and **stakeholder engagement**.
- **Token-weighted voting** is the simplest model but concentrates power. **Quadratic voting** and **futarchy** offer alternatives.
- Strong **bylaws** filter out bad actors while enabling participation.
- **Progressive decentralization** balances speed with community ownership.
- On Solana, **Realms** is the primary platform for DAO creation, voting, and treasury management.
