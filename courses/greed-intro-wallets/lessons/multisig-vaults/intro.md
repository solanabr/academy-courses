## Beyond a Single Key

One key is a single point of failure. For individuals managing small balances, a well-secured single-signature wallet is often enough. But there is a level of crypto activity where that stops being true, no matter how careful the user is.

Treasuries holding millions of dollars. Protocols controlled by a small team. DAOs making on-chain decisions for thousands of token holders. Long-term holders with enough value that losing it would be life-changing. At that level, the tools change. What takes their place is an architecture: multiple signers, programmable rules, time delays, and stacked layers that back each other up when one of them fails.

This lesson covers how multi-signature wallets work, what tools like Squads and Realms do on Solana, how vaults extend the model further, and how all of these layers combine into something far stronger than any single piece on its own.

## Multi-Signature Fundamentals

A multi-signature wallet (multi-sig) replaces a single private key with a group of designated signers and a rule about how many of them must approve any transaction. The rule is called M-of-N. N is the total number of signers. M is the minimum number required to authorize an action.

A 3-of-5 multi-sig, for example, has five signers in total. Any three of them must co-sign before the transaction executes. No single person can move funds alone. No single compromised key leads to a loss.

![Multi-signature transaction flow showing proposal creation, signer approvals, and threshold execution](assets/v01-multisig-flow.webp)

The shift this creates is more philosophical than technical. A single-key wallet trusts one person not to be compromised, not to make mistakes, not to turn malicious. A multi-sig trusts that at least M of N signers remain honest and uncompromised at the moment a transaction is signed. The math of trust spreads across multiple people, devices, and locations instead of concentrating in one.

Multi-sig is not new. Bitcoin has supported it at the protocol level for over a decade. On Ethereum, Safe (formerly Gnosis Safe) made contract-based multi-sig the default for serious treasuries, now securing tens of billions of dollars across the network. On Solana, multi-sig is implemented through on-chain programs that handle signer management, proposal tracking, and transaction execution with the same low-latency profile Solana users expect.

## Solana's Multi-Sig Tools

Solana's architecture prioritizes low latency and high throughput. This matters for multi-sig because coordination overhead is already part of the friction. If every approval took thirty seconds and cost ten dollars in gas, most teams would avoid it. On Solana, a proposal, three approvals, and an execution can happen in under a minute for fractions of a cent.

Two tools dominate the space on Solana:

**Realms** is the governance layer for DAOs on Solana. Built on the SPL Governance program, it handles proposals, votes, and token-weighted or NFT-weighted governance. A treasury placed under Realms governance operates under explicit rules: voting thresholds, quorum requirements, timelocks, and configurable approval paths. Token holders create proposals, the community votes, and if the proposal passes the configured threshold, it triggers an on-chain action. Projects like Marinade and MonkeDAO use Realms to run their DAOs.

**Squads** is the multi-sig layer most Solana users interact with directly. It lets you create a shared wallet with multiple designated signers and a threshold rule. Every transaction becomes a proposal that eligible signers can approve or reject. Once the threshold is met, the transaction is approved, and a member can execute it. Until then, it sits pending.

Squads and Realms are designed to work together. A DAO typically uses Realms for the deliberation layer, where token holders vote on what should happen, and a Squads multi-sig for the execution layer, where a smaller group of trusted operators actually signs the transactions that carry out the approved proposal. Realms owns the politics. Squads owns the keys. By default, Squads does not check that a vote passed, so the DAO trusts its signers to act only on approved proposals.

## How Multi-Sig Works Under the Hood

The logic of a multi-sig program is straightforward. It stores three things and enforces one rule.

The **signer list** is the set of public keys authorized to participate. When the multi-sig is created, these keys are recorded on the program account. A key not on the list has no authority, no matter what it tries to sign.

The **threshold** is the number M in the M-of-N. It is recorded at creation and can only be changed through the multi-sig's own rules.

The **vote state** is a running record of which signers have approved the current pending transaction. Every time a recognized signer approves, the program checks their key against the signer list, records their vote, and counts the approvals.

The **threshold check** is the rule it enforces. When a signer approves, the program counts the total approvals. If the count is below the threshold, nothing happens yet. If the count meets or exceeds the threshold, the transaction is approved. On Squads, a member with permission then sends one more transaction to execute it. Each new proposal starts its own count.

## Vaults: Programmable Storage

A vault takes the multi-sig idea further by adding programmable rules to how assets are stored and released.

The most common vault feature is a **timelock**. When a transaction is approved, it does not execute immediately. It enters a waiting period, often 24 to 72 hours, during which the pending action is visible on-chain. If something looks wrong, the community, co-signers, or independent watchers have time to react, cancel, or raise alarms. For treasuries of meaningful size, that delay is often what turns a potential catastrophe into a contained scare.

Other vault designs enforce daily withdrawal limits, cap single-transaction sizes, or restrict destinations. Some vaults are deposit-only under normal conditions and require a separate governance action to unlock withdrawals. Each rule narrows what an attacker can accomplish even if they manage to pass a malicious transaction through the signing layer.

On Solana, vaults appear in several forms. Every Squads multi-sig has vaults that can hold tokens and NFTs. Teams with special needs build custom vault programs tailored to their treasury rules, sometimes gating withdrawals behind a Realms vote or a Squads approval.

## Layered Security Architecture

Serious security is never built on a single mechanism. It is built by layering multiple mechanisms that each protect against a different failure mode. The goal is that no single compromise can reach the assets, because every attack has to defeat multiple independent systems.

![Layered security architecture combining governance, execution, and constraint layers](assets/v02-layered-security.webp)

A fully layered setup typically combines three protections:

**Governance layer** (Realms): Records formal votes from a broader group of token holders. This is where the political legitimacy of an action is established. A malicious proposal that cannot get majority support dies here, before it ever reaches the signers.

**Execution layer** (Squads multi-sig): Handles the actual signing of transactions that carry out approved governance actions. Even if a governance vote is somehow manipulated, the multi-sig signers serve as a second line of review. A 3-of-5 multi-sig forces at least three independent signers to agree the action is legitimate.

**Constraint layer** (Vaults with timelocks): Adds a final delay or cap on what the execution layer can actually do. If the governance layer is tricked and the execution layer is compromised, the constraint layer still forces the malicious transaction into a waiting period where watchers have a chance to intervene.

The logic of the stack is that every layer catches the failures of the layers above it. If token holders are manipulated into passing a bad proposal, the multi-sig signers can refuse to execute. If the multi-sig signers are compromised, the timelock delays execution long enough for the community to intervene. No system is perfectly trustless, but the distance between "compromised signer" and "drained treasury" can be enormous when the architecture is built right.

## Why This Matters for Individuals

Most people reading this will not run a DAO treasury. But the same principles scale down.

If you hold a meaningful amount of crypto, a 2-of-3 Squads multi-sig with one key on a hardware wallet, one on your phone, and one in a secure backup location is dramatically safer than any single-key setup. Lose one key and you can still operate. Have one compromised and an attacker still cannot touch your funds.

Even if you never use a multi-sig yourself, understanding how these layers fit together changes how you evaluate the projects you interact with. When a protocol announces its treasury is controlled by a 5-of-9 multi-sig under Realms governance with a 48-hour timelock, you now know exactly what that means and how much protection it actually provides. When a project's treasury is controlled by a single key held by an anonymous founder, you know what that means too.

## Key Takeaways

- **Multi-sig replaces single points of failure.** An M-of-N wallet requires multiple signers to approve any transaction, so no single compromised key can drain funds.
- **Squads and Realms serve different roles.** Realms handles governance votes from token holders; Squads handles multi-sig execution of approved actions. Together they create separation of powers.
- **Vaults add programmable constraints.** Timelocks, withdrawal limits, and destination restrictions narrow what an attacker can accomplish even if they bypass the signing layer.
- **Layered security is the standard for serious treasuries.** Governance, execution, and constraint layers each catch the failures of the layers above them.
- **These principles scale down to individuals.** A personal 2-of-3 multi-sig is one of the highest-leverage security upgrades available for long-term holdings.
