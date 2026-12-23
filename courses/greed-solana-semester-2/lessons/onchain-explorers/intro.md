## Introduction

This lesson on on-chain explorers is brought to you by SolAndy, returning for his second GREED Academy lesson after guiding students through Semester 1. SolAndy is a well-known educator and builder in the Solana ecosystem who specializes in making on-chain tools accessible. In this lesson, we walk through how to use Solana explorers to navigate the blockchain, decode transactions, trace program interactions, and audit wallet activity.

## What Is a Blockchain Explorer?

A blockchain explorer is a web-based tool that provides a human-readable interface for inspecting on-chain data. Think of it as a search engine for the blockchain — you can look up any transaction, wallet address, token, or program and see exactly what happened.

![Overview of Solana explorer ecosystem showing Solscan, Orb, and Solana Explorer](assets/v01-explorer-overview.webp)

On Solana, three explorers cover most needs:

- **Solscan** (solscan.io) — The most popular Solana explorer, featuring detailed transaction breakdowns, token analytics, account histories, and DeFi activity tracking.
- **Orb** (orbmarkets.io) — Built by Helius. It labels programs and accounts, and uses AI to explain transactions in plain language. Treat the AI summary as a starting point, and check it against the transaction details.
- **Solana Explorer** (explorer.solana.com) — The official explorer, maintained by the Solana Foundation. Useful for epoch information, blocks, and network data. It also has an Inspector, where developers can paste a transaction message and read its details.

## Decoding Transactions

Every action on Solana — a token transfer, a swap, an NFT mint — creates a transaction. Explorers let you dissect these transactions in detail.

When you look up a transaction on Solscan, you will see:

- **Status** — Whether the transaction succeeded or failed
- **Block and timestamp** — When it was confirmed and in which slot
- **Fee** — The SOL paid for transaction processing
- **Signers** — Which wallets authorized the transaction
- **Program Interactions** — Which on-chain programs were called and what instructions they executed
- **Token Transfers** — The movement of SPL tokens between accounts

The Program Interactions section is especially valuable. It reveals the full chain of program calls — for example, a Jupiter swap might show calls to the Jupiter Aggregator program, which routes through Raydium's CLMM program, which calls the SPL Token program for the final transfer. Understanding this chain helps you verify what a transaction actually did.

## Inspecting Accounts and Wallets

Explorers also let you inspect any wallet address. By entering an address, you can see:

- **SOL balance** and all SPL token holdings
- **Transaction history** — every interaction the wallet has made
- **Token accounts** — including empty accounts that could be closed for rent reclamation
- **NFTs and collectibles** held by the wallet
- **Program authority** — whether the wallet is an authority on any programs or tokens

This is essential for due diligence. Before interacting with an unfamiliar project, you can inspect the team's wallets, check token distribution, and trace where funds have moved.

## Tracing Program Interactions

Solana programs are on-chain code that processes instructions. Explorers let you inspect program accounts to see:

- **Total transactions** processed by the program
- **Recent activity** and instruction frequency
- **Accounts owned** by the program
- **Upgrade authority** — whether the program can be modified and by whom

![Anatomy of a Solana transaction as displayed in a block explorer](assets/v02-transaction-anatomy.webp)

A published **IDL** makes this much easier to read. Anchor is the most popular framework for building Solana programs, and its IDL (Interface Definition Language) describes instruction names and parameter types. When a program publishes its IDL on-chain, an explorer can show human-readable names like `swap`, `deposit`, or `initializePool` instead of raw byte data. On Solscan, look for the IDL tab on the program's page. If a program has no published IDL, you may see only raw data.

## Auditing Token Legitimacy

Explorers are your first line of defense for verifying tokens:

- **Mint address** — Confirm it matches the address listed on official project sources. Scammers create tokens with identical names but different mint addresses.
- **Mint authority** — Check whether it has been revoked. If mint authority is still active, the token creator can mint unlimited new tokens at any time.
- **Holder distribution** — A token where one wallet holds 90% of supply carries significant concentration risk.
- **Transaction volume** — Genuine tokens typically show organic trading activity. Wash trading often appears as repetitive same-sized transactions between a small set of addresses.

## Practical Tips

- **Bookmark your explorers** — Use Solscan for general browsing, Orb for plain-language summaries, and Solana Explorer for network-level data.
- **Verify before you sign** — When a dApp asks you to sign a transaction, read your wallet's preview first, and reject anything you do not understand. A confirmed transaction cannot be undone.
- **Check after you sign** — Copy the transaction signature and inspect it on an explorer to confirm it did what you expected.
- **Track suspicious activity** — If you suspect a token or project is a scam, trace the deployer's wallet on an explorer to see where funds came from and where they are going.
- **Monitor your own wallets** — Periodically review your transaction history to catch unauthorized activity early.

## Key Takeaways

- **Blockchain explorers** are search engines for on-chain data — they let you inspect transactions, accounts, tokens, and programs.
- **Solscan**, **Orb**, and **Solana Explorer** are three useful explorers for the Solana ecosystem.
- **Transaction decoding** reveals program interactions, token transfers, and account changes.
- **A published IDL** lets explorers show program instructions in human-readable form.
- **Token verification** using explorers — checking mint authority, holder distribution, and volume — is a critical DYOR step.
