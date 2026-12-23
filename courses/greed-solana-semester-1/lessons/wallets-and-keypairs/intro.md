## Introduction

Your wallet is the gateway to everything you do on Solana. It holds your keys, signs your transactions, and represents your identity on-chain. Understanding how wallets work -- and how to protect them -- is one of the most important skills you can develop in web3.

This lesson, originally introduced in the GREED Academy's first semester by SolAndy, covers the essentials of Solana wallets: what keypairs are, how seed phrases work, the different wallet types available, and the daily security practices that keep your assets safe.

## Keypairs: The Foundation of Your Wallet

At the heart of every Solana wallet is a **keypair** -- a mathematically linked pair of cryptographic keys:

- **Private key** -- A long string of random bytes that only you possess. It signs every transaction you send, proving that you authorized it. Anyone who has your private key has full control of your wallet.
- **Public key** -- Derived from the private key through one-way cryptography. It serves as your wallet address -- the identifier others use to send you tokens. It is safe to share publicly.

![Keypair architecture showing private key, public key, and transaction signing](assets/v01-keypair-architecture.webp)

The critical property is that the private key can generate the public key, but the public key cannot reverse-engineer the private key. This one-way relationship is what makes the entire system secure.

## Seed Phrases: Your Master Backup

When you create a wallet, the application generates a **seed phrase** (also called a recovery phrase or mnemonic) -- a sequence of 12 or 24 English words. This phrase deterministically derives all the private keys in your wallet.

The seed phrase is the single most important piece of information you will ever hold in web3:

- **If you lose it**, and your device fails, your wallet and all its assets are gone forever. There is no "forgot password" option.
- **If someone else obtains it**, they can reconstruct your entire wallet on any device and drain every asset.

### How to Store Your Seed Phrase

- **Write it on paper** and store it in a secure physical location: a safe, a locked drawer, or a safety deposit box.
- **Engrave it on metal** for fire and water resistance if you hold significant value.
- **Never store it digitally** on a connected device: no screenshots, no notes apps, no cloud storage, no emails to yourself.
- **Never share it** with anyone. No legitimate service, support team, or dApp will ever ask for it.

## Wallet Types on Solana

Several wallet options are available for Solana users, each with different trade-offs:

- **Browser extension wallets** (Phantom, Solflare, Backpack) -- The most common choice. They run as browser extensions and handle transaction signing, token management, and dApp connections. Convenient for daily use.
- **Mobile wallets** -- Phantom and Solflare both offer mobile apps. Useful for on-the-go transactions but limited by phone security.
- **Hardware wallets** (Ledger) -- Physical devices that store your private key offline. Transactions must be physically confirmed on the device. The gold standard for security, especially for large holdings.
- **CLI wallets** (Solana CLI) -- Command-line tools used primarily by developers. Not recommended for everyday users.

For most users, a browser extension wallet (Phantom or Solflare) for daily activity combined with a hardware wallet (Ledger) for long-term storage provides the best balance of convenience and security.

## Daily Security Practices

Protecting your wallet is an ongoing practice, not a one-time setup:

![Daily wallet security checklist](assets/v02-security-checklist.webp)

- **Never enter your seed phrase anywhere online.** Wallet connections use signature requests, not seed phrases. Any site that asks for your seed phrase is a phishing attack.
- **Review every transaction before signing.** Read what permissions you are granting. If a transaction looks unfamiliar or asks for unusual access, reject it.
- **Revoke unused token approvals.** When you interact with a dApp, you often grant it permission to spend tokens on your behalf. Periodically review and revoke approvals you no longer need.
- **Use separate wallets for different purposes.** Keep a "hot" wallet with small amounts for daily DeFi activity and a "cold" wallet (hardware or rarely-connected) for long-term holdings.
- **Be skeptical of airdrops.** Unsolicited NFTs or tokens in your wallet are often bait to lure you to malicious websites. Never interact with assets you did not expect.
- **Bookmark legitimate sites.** Phishing sites use nearly identical URLs. Always access dApps through bookmarks or verified links rather than search results or social media links.

## Key Takeaways

- A **keypair** (private key + public key) is the cryptographic foundation of your wallet. Guard the private key absolutely.
- Your **seed phrase** is the master backup that can regenerate all your keys. Store it offline, in a secure physical location.
- **Browser extension wallets** are convenient for daily use; **hardware wallets** are essential for securing large holdings.
- **Never enter your seed phrase online**, review every transaction before signing, and use **separate wallets** for different activities.
- Wallet security is a **daily practice**, not a one-time setup. Stay vigilant against phishing, suspicious airdrops, and unnecessary token approvals.
