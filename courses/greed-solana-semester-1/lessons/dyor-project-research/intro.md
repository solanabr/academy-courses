## Introduction

In the previous lesson, you learned the DYOR framework: how to evaluate teams, tokenomics, documentation, and security. This lesson -- the second part of the DYOR series originally brought to the GREED Academy by Seb Monty -- takes those principles and applies them to practical research scenarios: how to investigate specific Solana projects, verify NFT collection legitimacy, and spot the signals that separate real builders from empty promises.

## Researching Token Projects

When you encounter a new token on Solana, your research should follow a structured path from on-chain data to off-chain signals.

### Holder Distribution Analysis

Use on-chain explorers like Solscan or SolanaFM to examine how a token's supply is distributed:

![Token holder distribution analysis on a Solana explorer](assets/v01-holder-distribution.webp)

- **Concentrated wallets** -- If a small number of wallets hold the majority of supply, they can sell at any time and crash the price. Check whether large holders have vesting or lock-up periods.
- **Team and insider allocations** -- Identify which wallets belong to the team, advisors, or early investors. Healthy projects disclose these allocations and enforce vesting.
- **Exchange wallets** -- Large exchange wallets are normal for listed tokens. What matters is how much supply sits in non-exchange wallets with no vesting.

### Volume and Liquidity Verification

High trading volume does not automatically mean a healthy market. Verify volume authenticity by checking:

- **Unique trader count** -- Are many different wallets trading, or is volume concentrated between a few addresses (wash trading)?
- **Transaction patterns** -- Genuine trading shows varied sizes and organic timing. Repetitive same-size transactions at regular intervals suggest manipulation.
- **Liquidity depth** -- Check the liquidity pools on DEXs. A token with $50M daily volume but only $100K in liquidity pools is a red flag.

### Smart Contract and Program Verification

For any DeFi protocol you plan to use:

- **Verify the program address** on Solscan. Check when it was deployed, whether it has been upgraded recently, and who holds the upgrade authority.
- **Look for audits** -- Search the project's documentation or GitHub for published audit reports.
- **Check the upgrade authority** -- If a single wallet controls the upgrade authority with no timelock, the team can modify the program at any time.

## Researching NFT Collections

NFT research requires some different tools but follows the same principles: verify on-chain data, evaluate the team, and assess community health.

### Collection Metrics

- **Floor price history** -- Use Magic Eden or Tensor analytics to track floor price over time. Steady organic growth is healthier than sharp spikes followed by crashes.
- **Unique holder count** -- A collection with 10,000 NFTs but only 500 unique holders is heavily concentrated. Broad distribution is a healthier sign.
- **Listed ratio** -- What percentage of the collection is currently listed for sale? A very high listed ratio often signals holders trying to exit.

### Roadmap Realism

Apply the same roadmap evaluation from the previous lesson, but with NFT-specific considerations:

- **Has the team delivered on past promises?** Check their announcement history. A pattern of missed deadlines, constant rebranding, or pivoting is a warning.
- **Is the roadmap technically feasible?** Promising a fully immersive metaverse within three months is not realistic. Shipping incremental tools and features is.
- **Is there recurring value creation?** The best NFT projects create ongoing value: tools, airdrops, partnerships, and community events. A collection with nothing planned after mint is likely a one-time extraction.

### Community Signals

The community around an NFT collection reveals more than any marketing material:

- **Discord engagement** -- Are members having real conversations? Or is the chat dead outside of "wen floor" and price speculation?
- **Developer transparency** -- Does the team post regular updates, host AMAs, and respond to criticism? Or do they communicate only through hype-building announcements?
- **Organic growth** -- Sudden membership spikes around marketing campaigns are normal. But sustained growth with consistent engagement is the strongest signal.

## Putting It All Together: A Research Checklist

When you encounter a new project or collection, run through this checklist:

1. **Team** -- Doxxed? Verifiable experience? Active communication?
2. **Tokenomics / Distribution** -- Balanced allocation? Vesting schedules? No dangerous concentration?
3. **On-chain data** -- Genuine volume? Broad holder distribution? Healthy liquidity?
4. **Documentation** -- Specific whitepaper? Realistic roadmap? Technical depth?
5. **Security** -- Audited? Open-source? Bug bounty?
6. **Community** -- Quality engagement? Organic growth? Developer activity?

No single factor tells the whole story. Strong teams can build bad products, and great products can have poor tokenomics. The power of DYOR comes from evaluating all dimensions together and making a holistic judgment.

## Key Takeaways

- **Holder distribution** is one of the most important on-chain signals. Concentrated, unvested supply is a sell-pressure risk.
- **Volume authenticity** can be verified by checking unique trader counts and transaction patterns. Wash trading inflates numbers artificially.
- **NFT research** requires evaluating floor price history, unique holder count, listed ratio, and roadmap delivery track record.
- **Community health** is measured by engagement quality, not follower counts. Look for genuine discussions and ongoing developer transparency.
- **No single metric is conclusive.** DYOR means evaluating team, tokenomics, on-chain data, documentation, security, and community together.
