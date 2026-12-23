## Tokenomics: The Economic Design of Tokens

Every token tells a story.

Sometimes it is the story of a startup trying to bootstrap a network. Sometimes it is a DAO coordinating how to vote on proposals. Sometimes it is just a meme, but even that meme has a logic behind its supply, distribution, and incentives. Tokenomics is the term used to describe all of this: the economic design behind a token.

This lesson explores how protocols decide how many tokens to issue, who gets them, what they are used for, and how those choices shape what a token actually does in practice.

![Token distribution model](assets/v01-token-distribution.webp)

## The Purpose of a Token

Not every token is built to do the same thing. Some are designed to secure a network (like SOL or ETH). Others exist to represent voting power (like JTO or MPLX). Some pay for services, and others reward users for participating in a protocol.

The first question in any tokenomic model is: **what is the token for?**

**Governance tokens** give holders the ability to vote on decisions about a protocol. UNI for Uniswap and MONKE for MonkeDAO are examples. These tokens do not promise financial returns, but they offer influence. The more tokens you hold, the greater your say. This is one reason protocols often distribute tokens to early users: they want to build a community that helps guide the project.

**Incentive tokens** are used to bootstrap usage. A lending protocol might issue tokens to both borrowers and lenders to encourage early adoption. This is how protocols like Compound, Aave, and Jupiter built early momentum. But it is a risky path: if incentives are too generous, the token becomes inflationary and holders lose value.

**Network tokens** like SOL and ETH serve as the economic foundation of their blockchains. They pay for transaction fees, secure the network through staking, and serve as the base currency of the ecosystem.

## Supply Mechanics

Another pillar of tokenomics is supply: how many tokens exist, how many will ever exist, and how they are distributed over time.

![Supply mechanics comparison](assets/v02-supply-mechanics.webp)

### Fixed Supply

Some tokens have a hard cap on total issuance. Bitcoin's 21 million limit is the most famous example. A fixed supply creates scarcity by design and means that once all tokens are distributed, no more can ever be created. The trade-off is that once all coins are mined, there are no more block rewards to incentivize validators or miners, and the network must rely entirely on transaction fees.

### Infinite Supply and Emissions

Tokens like ETH, SOL, and DOGE have no capped supply. They emit new tokens on an ongoing basis to reward validators or miners and maintain network security. Each network sets its own rule. Solana's inflation rate, for example, falls year over year, while Ethereum's issuance depends on how much ETH is staked. The design assumes that long-term demand for SOL as a gas and staking asset will keep pace with new supply.

### Burn Mechanisms

Many protocols include burn mechanics that permanently remove tokens from circulation. Ethereum's EIP-1559 burns a portion of transaction fees, and Jupiter Exchange uses partial token burns as part of its fee system. Burns offset inflation by reducing circulating supply. When demand grows faster than supply shrinks, the token's value can increase. When it does not, the effect is negligible.

### Vesting and Unlock Schedules

On Solana, many SPL tokens launch with a fixed cap and include vesting periods for team and investor allocations. Tokens are locked for a set period and then released on a schedule. This prevents early holders from flooding the market immediately after launch. Transparency dashboards and whitepapers often document these schedules, but the enforceability depends on whether the vesting is on-chain or simply a promise.

## Who Gets What: Distribution

How tokens are initially distributed shapes the entire lifecycle of a project. The main distribution methods include:

- **Airdrops**: free distribution to early users or community members. Airdrops build goodwill and decentralization but can attract mercenary participants who sell immediately.
- **Liquidity mining**: users earn tokens by contributing liquidity or using the protocol. This can build total value locked (TVL) quickly, but the rewards can be unsustainable if they outpace real demand.
- **Sales**: private rounds, public offerings, and initial DEX offerings (IDOs) provide funding but concentrate tokens among early investors.
- **Team and investor allocations**: typically vested over time. These attract talent and fund development but must be transparent to maintain trust.

Each method has clear trade-offs. The strongest tokenomic designs combine multiple approaches to balance broad distribution, early funding, development incentives, and community engagement. The history of Uniswap's UNI airdrop is a well-known example, where early users each received tokens, helping ignite the DeFi movement.

## Token Utility: What Can It Actually Do?

Beyond governance, tokens serve many functions across blockchain ecosystems:

- **Pay for gas**: ETH and SOL are used to pay transaction fees on their respective networks.
- **Stake and earn yield**: tokens like SOL and ATOM can be staked to secure the network and earn rewards.
- **Unlock features**: RAY unlocks boosts and additional features on Raydium.
- **Collateralize loans**: tokens like wBTC and ETH serve as collateral in lending protocols.
- **Represent assets**: USDC represents US dollars, and wETH wraps ETH for use in DeFi protocols.

Many tokens serve multiple purposes simultaneously. RAY is both a governance token and a staking token with utility in liquidity pools. This multi-functionality is both the power and the complexity of tokenomics: a single token can play several roles, and understanding how those roles interact is essential for evaluating it.

Some tokens are intentionally limited to governance alone. Others, like BONK, are built around culture and meme velocity, but even those rely on tokenomic mechanics like mint caps, deflation, and liquidity depth to sustain interest.

## Code Behavior Equals Token Behavior

Whether a token can be burned, transferred, paused, or upgraded is entirely defined by its underlying code. Even something as basic as whether decimals are allowed is a code-level choice.

This matters because not all developers are honest, and not all code is safe. Some contracts include hidden functions: rug switches that drain liquidity, honeypots that prevent selling, or backdoors that allow unlimited minting. Others are simply poorly written and vulnerable to bugs.

A token's whitepaper describes intentions. The deployed code defines reality. That is why it is not enough to know what a token claims to do. You need to understand, or have audited, how it actually works.

## Key Takeaways

- **Purpose drives design.** The first question in tokenomics is always what the token is for: governance, incentives, network security, utility, or some combination.
- **Supply mechanics shape long-term dynamics.** Fixed supply creates scarcity, infinite supply sustains incentives, and burn mechanisms can offset inflation. No single model is universally correct.
- **Distribution matters as much as supply.** How tokens reach their holders, whether through airdrops, mining, sales, or allocations, affects decentralization, trust, and market dynamics.
- **Multi-utility tokens are common.** Many tokens serve governance, staking, fee payment, and collateral functions simultaneously.
- **Code is the final authority.** Tokenomics documents describe goals, but the deployed smart contract is what actually governs supply, transferability, and permissions. Always verify the code.
