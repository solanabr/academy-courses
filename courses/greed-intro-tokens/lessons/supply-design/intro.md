## Introduction

What happens when a token never runs out? What happens when it slowly disappears?

Welcome to the push-pull of supply design: inflation versus deflation. A token's supply curve is one of the most important variables in any ecosystem. Too much supply growth and you get runaway dilution. Too little and you might choke off growth. Somewhere in between lies the design space that every protocol must navigate.

This lesson explores how protocols choose to grow or shrink their token supply over time, and why those choices shape everything from governance participation to market stability to long-term protocol sustainability.

![Supply design spectrum](assets/v01-supply-design-spectrum.webp)

## Infinite Supply Is Not Lazy Design

Tokens like ETH, SOL, and DOGE technically have no capped supply. They keep issuing new tokens to reward validators or miners and maintain network security. The pattern differs: SOL inflation falls each year, ETH issuance moves with the total amount staked, and DOGE adds about 5 billion coins a year. None of them has a fixed ceiling.

Why would a protocol choose this model? Because capped systems like Bitcoin face a fundamental tension. Once all 21 million BTC are mined, there are no more block rewards. Network security then depends entirely on transaction fees being sufficient to incentivize miners. If fees are too low, security degrades.

Ethereum addressed this by paying validators with newly minted ETH, balancing security costs against issuance. The introduction of EIP-1559 added a burn component to every transaction, creating a dynamic where ETH can be net-deflationary during high-usage periods while still maintaining validator incentives through emissions.

Solana operates on a similar principle. Its emissions schedule started at about 8% annual inflation. The rate falls by 15% each year toward a long-term rate of 1.5%. In December 2026 it is about 3.5%. This design assumes that demand for SOL as a gas and staking asset will keep pace with supply growth over time.

Infinite supply, then, is not inflation for its own sake. It is a deliberate mechanism for aligning long-term security incentives with protocol sustainability.

## Deflation, Burns, and Scarcity Loops

On the other side of the spectrum, token supply can also shrink. This is where burn mechanics enter the picture. Burns permanently remove tokens from circulation, reducing total supply.

Some protocols burn a portion of transaction fees. Ethereum's EIP-1559 burns the base fee of every transaction, which has resulted in periods where more ETH is burned than minted, making the token temporarily net-deflationary. Other protocols burn on transfers or require users to burn tokens to unlock specific features.

One of the more dramatic examples was BOMB, a token that automatically burned 1% of every transaction. While the mechanic was attention-grabbing, the underlying utility did not match the deflation. Without real demand, the shrinking supply simply meant fewer tokens existed with no one to hold them, and the project faded.

BONK on Solana includes dynamic supply logic that aims to reward stakers while keeping a portion of tokens burned. Shiba Inu (SHIB) runs ongoing community burn campaigns to tighten supply. These projects illustrate the concept of a "scarcity loop": the more users interact with a protocol, the fewer tokens exist. If demand grows faster than supply shrinks, prices rise. If not, the protocol becomes a ghost town.

The key takeaway is straightforward: deflation only works when real utility persists. Burns without usage are just a countdown to irrelevance.

## Depreciation Models: Beyond Simple Burns

Beyond discrete burn events, some tokens implement programmed depreciation, a continuous mechanism that changes token value or balances over time.

**Time-based decay** involves tokens that expire or reduce in value the longer they are held. This model incentivizes active participation rather than passive holding, forcing token holders to engage with the protocol or lose value.

**Negative rebasing** algorithmically adjusts wallet balances to target a price peg. Ampleforth (AMPL) pioneered this approach with its elastic supply. During periods of high demand, wallet balances increased. During low demand, balances shrank. The effect was confusing to most users, but it broke new ground in supply design by creating a token whose quantity, not just price, responds to market conditions.

**Usage-based decay** means that interacting with the protocol consumes tokens that are not recirculated. Some gaming protocols implement this model by destroying in-game assets with use, mimicking real-world wear and tear. This creates a continuous sink that drives ongoing demand for new tokens.

**Token streaming** is often mentioned next to these models, but it is not depreciation. It changes when tokens arrive, not what they are worth. Protocols like Sablier vest tokens in real time rather than at fixed cliff dates. Tokens "flow" from sender to receiver continuously, creating a live view of ownership rather than a binary locked-or-unlocked state. This model brings temporal precision to token distribution that traditional vesting schedules cannot match.

Depreciation is not just a novelty mechanism. It can be a strategic design choice that shapes holder behavior, protocol engagement, and economic sustainability in ways that static supply models cannot.

## How Protocols Decide

There is no perfect supply model. Each approach carries fundamental trade-offs:

- **Fixed cap** tokens create scarcity and FOMO but eventually lose the ability to fund ongoing incentives. Once emissions stop, the protocol must survive on fees alone.
- **Infinite supply** supports long-term growth and security funding but can scare investors who fear perpetual dilution. The design bet is that usage growth outpaces emission.
- **Deflationary** models sound attractive on paper but require persistent utility to justify shrinking supply. Without it, deflation accelerates abandonment rather than preventing it.
- **Depreciation** adds economic realism and incentivizes active participation but risks confusing users and driving churn among holders who do not understand the mechanics.

The best designs balance four pillars:

- **User incentives:** rewards, fairness, and clarity in how tokens are earned and used.
- **Security:** validators, operators, or stakers are compensated sufficiently to keep the network safe.
- **Governance alignment:** holders have genuine reasons to stay involved and vote on protocol decisions.
- **Long-term utility:** the token serves a real purpose within the ecosystem beyond speculation.

Designing supply is not about what looks elegant in a whitepaper. It is about building something that survives real market conditions, changing user behavior, and the inevitable pressure of time.

## Key Takeaways

- Infinite supply is a deliberate design choice for funding ongoing network security, not a sign of poor planning. Solana lowers its inflation rate each year, while Ethereum's issuance depends on how much ETH is staked.
- Burn mechanics permanently remove tokens from circulation, but deflation only works when paired with real utility and demand. Burns without usage lead to abandonment.
- Depreciation models like rebasing and time-based decay introduce continuous supply dynamics that shape holder behavior in ways discrete burns cannot.
- No single supply model is universally correct. The best designs balance user incentives, network security, governance alignment, and long-term utility.
- Evaluating a token's supply design is essential due diligence. Understanding whether a token inflates, deflates, decays, or remains static tells you more about its long-term viability than its current price.
