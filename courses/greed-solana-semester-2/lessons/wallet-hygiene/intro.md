## Introduction

Welcome to Semester 2 of GREED Academy. This first lesson focuses on wallet security at an intermediate level — building on the wallet fundamentals covered in Semester 1. You will learn how wallet technology evolved from random key pools to Hierarchical Deterministic wallets, the security differences between software and hardware wallets, how multi-signature setups protect high-value accounts, and why burner wallets should be standard operating procedure for every onchain interaction.

## From Random Keys to HD Wallets

Early Bitcoin wallets generated a pool of random, unrelated private keys — sometimes called JBOK ("Just a Bunch of Keys"). Each key had to be backed up individually, and losing one meant losing access to its funds forever.

![Wallet architecture evolution from non-deterministic to HD wallets](assets/v01-wallet-architecture.webp)

Deterministic wallets replaced that chaos by deriving all keys from a single seed. But the real breakthrough came with **Hierarchical Deterministic (HD) wallets**, defined in BIP-32. HD wallets generate key pairs in a tree structure from one master seed, allowing you to create multiple accounts and addresses — all recoverable from a single backup. BIP-39 added mnemonic phrases (12 or 24 English words), making seed backup far more practical than storing raw binary strings.

Today, HD wallets power virtually every wallet client — Phantom, Solflare, Backpack, MetaMask, and Ledger all rely on this architecture under the hood.

## Custodial vs Non-Custodial

Before diving into security practices, understand the fundamental split:

- **Custodial wallets** store your private keys with a third party (like a centralized exchange). Convenient, but you are trusting that entity with your funds — and facing risks from hacks, frozen assets, or insolvency.
- **Non-custodial wallets** give you full control over your keys. You own them, you back them up, and you bear full responsibility for their security.

## Software Wallets vs Hardware Wallets

**Software wallets** store keys locally on your device through a browser extension or mobile app. They are fast and convenient but vulnerable to device compromise, clipboard scraping, and malware.

**Hardware wallets** store keys inside a dedicated physical device. Transactions are signed internally, and the private key never leaves the hardware — even when connected to a computer. Devices like Ledger and Keystone support Solana and provide significantly stronger protection against most attack vectors.

Regardless of wallet type, **phishing remains a risk**. Even a hardware wallet cannot protect you if you approve a malicious transaction. Understanding what you are signing is as important as how you store your keys.

## Multi-Signature Wallets

A multi-sig wallet requires approval from more than one signer before a transaction can execute. For example, a **2-of-3** setup means three wallets hold signing authority and any two must approve for funds to move.

![Multi-signature wallet threshold diagram showing 2-of-3 approval flow](assets/v02-multisig-flow.webp)

Multi-sigs are essential for teams, DAOs, and high-value accounts. Even if one key is compromised, the attacker cannot act alone. On Solana, tools like **Squads** and **Realms** make setting up multi-sig wallets straightforward. For maximum security, you can use a hardware wallet as one of the signers — combining multi-sig logic with cold storage protection.

## Burner Wallets and Transaction Isolation

If you sign a malicious transaction, it does not matter what kind of wallet you are using — the damage is done. This is why **burner wallets** are one of the most important habits in web3.

A burner wallet is a temporary, single-purpose wallet funded with **only the assets needed for one interaction**. Swapping 100 USDC? The burner holds exactly 100 USDC plus gas. Minting an NFT for 2 SOL? The burner holds 2.01 SOL and nothing else.

Even if the contract is compromised, your maximum loss is the amount in the burner — not your entire portfolio. Wallet clients like Solflare even offer one-click burner wallet creation.

## Wallet Hygiene: Closing Empty Accounts

When you interact with dApps on Solana — swapping tokens, minting NFTs, providing liquidity — new token accounts are created for your wallet. Even after you move the tokens out, these accounts remain open, locking a small amount of SOL as rent.

Closing empty token accounts reclaims that rent and keeps your wallet clean. In Solflare, you can close them directly from the wallet interface. Other clients may require third-party tools like Sol Incinerator.

## Key Takeaways

- **HD wallets** derive all keys from a single seed, making backup and recovery simple.
- **Hardware wallets** sign transactions internally and never expose private keys to your device.
- **Multi-sig wallets** require multiple approvals, protecting against single points of failure.
- **Burner wallets** isolate each interaction so a compromised contract can only access a small, predetermined amount.
- **Closing empty token accounts** reclaims locked SOL and maintains good wallet hygiene.
