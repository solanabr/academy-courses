## The Governance Paradox

A token gives you the right to vote. Whether you use it is a different question, and the answer reveals more about DAOs than any whitepaper.

DAOs are one of the most ambitious ideas in web3. Borderless organizations where anyone with a token has a say, where treasuries worth millions or billions are controlled by on-chain votes rather than executives, where the rules are transparent and the execution is automatic. That is the pitch. The reality is more complicated, and more interesting.

DAOs face a tension that no legacy organization has to solve: how do you give thousands of strangers meaningful control without making the system so open that one clever actor can buy the outcome, or so complicated that nobody participates?

This lesson walks through how governance wallets work, how Realms and Squads combine on Solana, what it actually feels like to vote in a DAO, and the paradox at the heart of it all.

## What Is a Governance Wallet?

A governance wallet is a non-custodial wallet that holds voting power in a DAO. The voting power itself is almost always tied to what the wallet owns, either fungible tokens (like JUP for Jupiter or MNDE for Marinade) or non-fungible ones (like a Solana Monkey Business NFT for MonkeDAO). Hold the token, hold the vote. Transfer the token, transfer the vote. The wallet is the bridge between ownership and participation.

![DAO governance flow from token holder through proposal and vote to on-chain execution](assets/v01-governance-flow.webp)

Governance wallets show up in three common forms:

- **Individual user wallets** hold tokens and cast votes directly. This is the most common setup for retail DAO members.
- **Multi-sig wallets** serve as the execution layer, the account that actually moves funds or changes parameters after a proposal passes, typically a Squads multi-sig on Solana or a Safe on Ethereum.
- **Programmatic wallets** handle automated governance actions like auto-execution of timelocked proposals or scripted treasury management.

On Solana, most DAO governance runs through Realms, an open-source governance platform built on the SPL Governance program. On Ethereum, many DAOs vote with tools like Snapshot. The specific tooling differs across chains, but the underlying logic is the same: your wallet holds tokens, the tokens carry weight, and that weight determines how much your vote counts.

## Realms: Solana's Governance Layer

Realms is where most Solana DAOs live. It creates a digital space (a "realm") where all governance activity for a given DAO happens on-chain. Every proposal, every vote, every executed transaction is recorded and visible. Nothing happens in a backroom because there is no backroom.

Inside a realm, token holders can do three core things:

- **Create proposals**, which are formal requests for the DAO to take some action.
- **Vote on active proposals**, with voting weight scaled to governance token holdings.
- **Delegate voting power** to another wallet, letting someone more active or more informed vote on their behalf.

Proposals range from the trivial to the consequential. Everything executes on-chain through smart contracts, and anything touching real value usually requires confirmation by a connected multi-sig before funds actually move. Projects like Marinade and MonkeDAO are among the most active communities with public voting histories on Realms.

## Multi-Sig Wallets in Governance

Governance is not just about casting votes. It is about executing the decisions those votes authorize. The pattern most Solana DAOs use works like this:

Token holders vote on a proposal inside Realms. When the proposal passes, the signers of the DAO's Squads multi-sig carry out the decision. They collect the required M-of-N signatures, and only after those signatures land does the actual transaction execute. In this setup the link between the vote and the signers is an agreement: by default, Squads does not check that a vote passed.

The separation of powers matters. Realms owns the political legitimacy, the record of what the community actually decided. Squads owns the execution, the keys that touch real assets. Splitting the two jobs makes the whole system more resilient.

A proposal that sneaks through a low-turnout vote can still be caught by multi-sig signers who refuse to execute an action they think is malicious. A single compromised signer still cannot move funds, because the multi-sig needs the other signatures. But if enough signers are compromised to reach the threshold, they can move funds without any vote. That is why large treasuries add a timelock.

## The Participation Problem

Here is the paradox at the center of DAO design. A governance system that is too technical shuts out most of its members. A governance system that is too simple becomes vulnerable to manipulation. Every DAO is trying to find a balance between those two failure modes, and most of them are struggling.

The numbers are sobering. Research on major DAOs consistently shows voter participation in the low single digits for most proposals. At Uniswap, one of the largest and most-watched DAOs in crypto, turnout often hovers around two to three percent. Across the broader ecosystem, academic studies estimate that fewer than ten percent of eligible token holders meaningfully participate in governance decisions. A widely cited 2022 Chainalysis report found that in the ten largest DAOs studied, less than one percent of holders controlled ninety percent of the voting power.

The reasons for low participation are familiar: wallet fatigue from approving yet another transaction, interfaces that assume technical fluency, proposals written in language only core contributors can parse, and the basic economic problem that voting costs time and attention while the benefits are diffuse and long-term.

When turnout is three percent, a well-organized group holding one or two percent of the supply can swing many of the votes they care about. A quorum, the minimum number of votes that a proposal needs, limits this only if it is set high enough. Whales can buy influence. Founders can push through self-serving proposals during low-attention periods. The system is democratic on paper and oligarchic in practice.

## Experimental Solutions

DAOs are trying several approaches to escape the participation trap:

**Vote delegation** lets token holders who will not vote themselves hand their weight to a delegate they trust, raising effective turnout without requiring everyone to stay engaged. The tradeoff is that it concentrates decision-making power in a few active delegates.

**Quadratic voting** reduces the power of large holders by making each additional vote cost more than the last. The total cost is the square of the number of votes: if one vote costs one token, four votes cost sixteen tokens. This tilts outcomes toward broad participation rather than concentrated wealth. The tradeoff is that it creates incentives to split holdings across multiple wallets to game the system.

**Reputation systems** try to tie voting power to demonstrated contribution rather than pure token ownership. The tradeoff is that they introduce subjective judgments about who deserves influence.

**Timelocks** buy time for the community to react if a suspicious proposal slips through a low-turnout vote. They do not solve the participation problem directly, but they limit the damage that can be done when participation fails.

None of these fully solve the problem. They each shift the tradeoff somewhere else. The governance paradox does not have a clean solution. It has a set of imperfect responses that each DAO has to calibrate for itself.

## How to Vote in a DAO on Solana

If you hold a governance token for any Solana DAO, voting is straightforward:

1. Visit realms.today and connect a wallet holding governance tokens for the DAO you want to participate in.
2. Navigate to the specific realm for that DAO. You can search on the Realms homepage or go directly to the DAO's URL.
3. Deposit your governance tokens into the realm if it asks you to. Most token-based realms need this before you can vote. The tokens stay yours, and you can withdraw them later.
4. Browse active proposals. Click on one to view details: what it asks the DAO to do, who submitted it, when voting closes, and how the current totals are trending.
5. Click Yes or No and sign the transaction in your wallet.
6. Your voting weight, scaled to the tokens you deposited, is recorded on-chain.

The entire process takes less than a minute. The design is deliberately simple because most people will never vote unless the process is this frictionless.

## Why This Matters

A governance token gives you direct, on-chain voting power you can exercise from anywhere in the world in under a minute, with no intermediary and no permission required. The barrier to participation is lower than anything that has existed before, which makes the low participation rates all the more important to understand.

Holding a governance token is a responsibility as much as it is an asset. The DAOs that survive will be the ones whose members actually show up. If you care about a project, vote on its proposals. If you do not have time to evaluate every proposal, delegate your tokens to someone you trust. The alternative is letting a small group of whales and insiders decide the direction of systems you supposedly co-own.

The wallets you have learned about across this course are powerful ownership tools. They hold value, carry identity, cast votes, sign contracts, and participate in organizations that exist entirely on-chain. What you do with that capability is up to you, but understanding it is the first step toward using it well.

## Key Takeaways

- **A governance wallet bridges ownership and participation.** Token holdings determine voting weight, and the wallet's cryptographic signature records votes on-chain.
- **Realms and Squads create separation of powers on Solana.** Realms handles community voting; Squads handles multi-sig execution of approved actions.
- **Low participation is the central problem of DAO governance.** When only a few percent of token holders vote, a small group of large holders can control outcomes.
- **Delegation, quadratic voting, and reputation systems are experimental solutions.** Each shifts the tradeoff rather than eliminating it.
- **Voting on Solana takes less than a minute through Realms.** The technical barrier is low; the challenge is building the habit of showing up.
