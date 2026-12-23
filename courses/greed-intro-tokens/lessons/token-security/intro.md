## Introduction

By now you understand that tokens can be tools, rewards, votes, memes, and much more on-chain. But none of that matters if the token itself is insecure or unstable. As more protocols launch tokens, the complexity and creativity of their underlying contracts have grown, and so have the risks.

This lesson is about the sharp edges. We will walk through mutability, upgradeability, hidden logic, modern token standards, and the often-overlooked question: what happens when your token breaks or becomes exploitable?

![Mutable vs Immutable tradeoffs](assets/v01-mutable-vs-immutable.webp)

## Mutable vs Immutable Contracts

Mutability is not a bug. It is a feature, but a dangerous one.

A **mutable** token contract can have its metadata changed, its supply modified, or its logic upgraded after deployment. That flexibility is useful during development and allows teams to fix bugs or respond to exploits. However, it is also a massive attack surface. If a contract can be changed, the people who control it can alter the rules at any time, potentially draining funds or inflating supply without warning.

**Immutable** contracts, on the other hand, cannot be changed once deployed. They are often seen as safer and more decentralized because users can verify the code and trust that it will not change. The tradeoff is rigidity: if a critical bug is found after deployment, there is no way to fix it.

On Ethereum, projects like Uniswap v2 famously deployed immutable contracts with no upgrade path. The code is locked, and users trust the protocol because they can read and verify what it does. On Solana, programs are upgradeable by default unless the upgrade authority is explicitly removed. The Metaplex protocol lets creators mark an NFT's metadata as immutable to prevent post-mint tampering, but many tokens are still deployed with mutable metadata due to creator oversight or poor default settings.

The key insight is that mutability itself is not good or bad. What matters is who controls it, what safeguards exist around it, and whether the upgrade authority is transparent.

## Modern Token Standards

Today's tokens have moved well beyond basic ERC-20 and SPL designs. New standards address specific limitations and unlock new use cases:

- **ERC-4626** standardizes tokenized vaults for yield strategies. It defines a consistent interface for deposit, withdrawal, and share accounting, making it easier to build and compose yield-bearing protocols.
- **ERC-6551** turns NFTs into wallets with their own identity. An NFT can own other assets, sign transactions, and interact with protocols, opening up new models for gaming, identity, and composability.
- **Compressed NFTs** on Solana store metadata in an off-chain Merkle tree with only a cryptographic hash anchored on-chain. This drastically reduces minting costs and allows millions of NFTs to be created for fractions of a cent.
- **Account-bound tokens** are non-transferable but verifiable assets. They represent credentials, achievements, or identity that are tied to a specific account and cannot be sold or moved.

Each standard carries unique trade-offs. ERC-4626 optimizes yield farming but adds complexity. Compressed NFTs lower costs but rely on off-chain data availability. Account-bound tokens solve identity problems but sacrifice the liquidity that makes other tokens valuable. As developers push the edge, standards evolve, but users often cannot read the fine print, which is why education and clear documentation are essential.

## Tokenomics Design and Security

Creating a secure tokenomic model means understanding several interconnected variables:

- **Emission mechanics:** Are rewards inflationary, fixed, or emitted on a schedule? Overly generous emissions attract short-term yield farmers who dump tokens as soon as rewards slow down.
- **Stakeholder balance:** What percentage is reserved for the team, investors, and community? Heavy insider allocations with short vesting periods create selling pressure the moment tokens unlock.
- **Liquidity strategy:** Is there a plan to deepen liquidity over time, or will the token's trading depth collapse shortly after launch? Thin liquidity means high slippage and volatile prices.
- **Market pressure:** Does demand grow naturally with protocol usage, or are users only participating because of incentive programs?

Real-world examples illustrate these dynamics. The LOOKS token from LooksRare launched with aggressive yield incentives and a low initial market cap. It attracted massive attention but saw sharp sell-offs as early farmers exited. By contrast, tokens like JTO on Solana used progressive unlocks and staking utility to mitigate dumps and maintain a healthier price trajectory.

## Security Pitfalls

Some tokens are built to fail. Or worse, built to rug. Common token security flaws include:

- **Unrevoked mint authority:** On Solana, if the mint authority is never revoked after the initial token creation, the holder can mint unlimited new tokens at any time, diluting every existing holder.
- **Upgradable contracts without timelocks or multisigs:** If a single wallet controls the upgrade authority, one compromised key can rewrite the entire contract logic.
- **Hidden backdoors:** Some contracts include functions that let developers drain liquidity, pause transfers, or redirect fees. These are often buried in complex code that casual reviewers miss.
- **Bugs in rebase or fee-on-transfer logic:** Custom token mechanics like automatic rebasing or transfer fees can introduce subtle vulnerabilities that only surface under specific conditions.

Even basic features like pausing a token can be abused. A token with a pause function controlled by a single address gives that address the power to freeze all trading at any moment.

![Security checklist](assets/v02-security-checklist.webp)

## Best Practices for Token Security

Whether you are building a token or evaluating one as a user, the following practices represent the strongest defenses:

- **Revoke unnecessary authorities.** If a token does not need ongoing minting, revoke the mint authority. If metadata is finalized, mark it immutable. Remove every permission that is no longer needed.
- **Use multisigs for privileged operations.** Tools like Squads on Solana allow multiple signers to approve transactions, preventing a single compromised key from causing catastrophic damage.
- **Implement timelocks on upgrades.** A timelock introduces a delay between when an upgrade is proposed and when it takes effect, giving the community time to review and react.
- **Get an independent audit.** Firms like OtterSec and Halborn specialize in reviewing smart contract code. An audit is not a guarantee of safety, but it is an essential layer of verification.
- **Use battle-tested libraries.** On Ethereum, OpenZeppelin provides audited contract templates. On Solana, the SPL Token Program and Token-2022 provide well-tested foundations for token logic.

## Key Takeaways

- Mutability is a design choice, not a flaw. The risk depends on who controls the upgrade authority and what safeguards surround it.
- Modern token standards like ERC-4626, ERC-6551, compressed NFTs, and account-bound tokens solve real problems but introduce new trade-offs.
- Tokenomics design directly affects security. Poor emission schedules, insider-heavy allocations, and thin liquidity create conditions for failure.
- Unrevoked mint authority is one of the most common and easiest-to-check security risks on Solana.
- Layered defenses, including revoked authorities, multisigs, timelocks, audits, and immutable metadata, provide the strongest protection for token holders.
