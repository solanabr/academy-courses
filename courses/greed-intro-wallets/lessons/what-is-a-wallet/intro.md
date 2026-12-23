## Your Keys, Your Crypto

"Not your keys, not your coins."

This phrase is the single most important idea in crypto. A wallet is the tool that makes it real. It is your identity, your access point, and the only thing standing between your holdings and the void. Every swap, every mint, every governance vote starts with a wallet. Without one, you are locked out. With the wrong habits, you are exposed.

This lesson breaks down what a wallet actually is, how different types compare, and how to set one up securely. If you have already created a wallet, this is your chance to make sure you did it right.

## Understanding Wallets

At its core, a crypto wallet is a tool that manages the cryptographic keys controlling your assets on the blockchain. It does not technically "store" your tokens — those live on-chain. What it stores is the key that proves they are yours.

There are two keys to understand:

- **Public key** — Works like an account number. It is the address others use to send you funds. You can share it freely.
- **Private key** — This is your proof of ownership. Most wallets create it from a seed phrase (12 or 24 words), and one seed phrase can create many private keys. Whoever holds the private key or the seed phrase controls the funds. Full stop.

This is the fundamental shift from traditional finance. No bank holds your funds. No institution can lock your wallet, although the issuers of some tokens, such as USDC, can freeze those tokens. But self-custody also means no one can bail you out if you lose access. True ownership means true responsibility.

## Types of Wallets

The first decision you will face is whether to use a **hot wallet** or a **cold wallet**.

![Wallet type comparison matrix showing hot and cold wallets crossed with custodial and non-custodial](assets/v01-wallet-types.webp)

### Hot Wallets

Hot wallets are software-based and connected to the internet. Think Phantom, Solflare, or MetaMask. They live in your browser or on your phone, making them fast and convenient for daily use — swapping tokens, minting NFTs, interacting with dApps. The tradeoff is exposure. Being online means they are a bigger target for attackers.

### Cold Wallets

Cold wallets are hardware devices that store your keys offline. Ledger and Trezor are the two most well-known. Because they never touch the internet directly, they are significantly harder to compromise. The tradeoff is convenience — every transaction requires physical confirmation on the device. Cold wallets are best suited for long-term storage and larger balances.

Most experienced users end up using both: a hot wallet for day-to-day activity and a cold wallet as a vault for assets they do not need to touch regularly.

### Custodial vs Non-Custodial

The second distinction is **custodial** versus **non-custodial**.

**Custodial wallets** are managed by a third party, usually an exchange like Coinbase or Binance. They hold your private keys for you. This makes things simpler, especially for newcomers: password recovery, familiar interfaces, integrated fiat on-ramps. But it also means you are trusting someone else with your assets. If that entity gets hacked, goes bankrupt, or decides to freeze your account, your funds are at risk. The collapse of FTX in 2022 made this painfully clear.

**Non-custodial wallets** put you in full control. The keys are generated on your device and never leave it. No intermediary can touch your funds. But if you lose your seed phrase, there is no reset button. No customer support. No recovery.

The choice comes down to what you value more: convenience or sovereignty. For anyone serious about DeFi, governance, or building on-chain, non-custodial is the standard.

## Essential Security Concepts

Your wallet is only as safe as your habits.

When you create a new wallet, you receive a **seed phrase** — a series of 12 or 24 randomly generated words. This phrase is the master key to your wallet. If your device breaks, gets stolen, or stops working, the seed phrase is how you recover everything. And if someone else gets it, they can drain your wallet from anywhere in the world.

Here are the rules that do not have exceptions:

- **Write your seed phrase on paper.** Store it offline. Not in a screenshot. Not in your notes app. Not in an email draft. Not in a cloud folder. Paper, stored somewhere physically secure — a safe, a lockbox, a place only you can access.
- **Never share your seed phrase with anyone.** No legitimate service, support agent, or protocol will ever ask for it. If someone does, it is a scam. Every time.
- **Verify every URL before connecting your wallet.** Scammers create pixel-perfect copies of popular wallet sites and dApps. One wrong click, one spoofed domain, and you are signing a transaction that empties your wallet. Bookmark the official sites you use and navigate from those bookmarks.

## Setting Up Your First Wallet

Let us walk through creating a wallet using Solflare, a Solana-native wallet. The same general flow applies to Phantom, MetaMask, or any other software wallet.

1. **Download from the official source.** Visit solflare.com directly — type it yourself or use a saved bookmark. Install the browser extension or the mobile app from the official app store. Never install wallet software from third-party links.
2. **Create a new wallet.** Open Solflare and select "Create a Wallet." You will be prompted to set a strong password. This password encrypts your wallet locally on your device — it is not the same as your seed phrase.
3. **Write down your seed phrase.** Solflare will generate a unique seed phrase. Write it down on paper immediately. Do not skip this step.
4. **Confirm your seed phrase.** You will be asked to re-enter several words to verify you recorded them correctly. Once confirmed, your wallet is live and ready to use.

That is it. You now have a functioning non-custodial wallet. You can receive tokens, connect to dApps, and interact with the Solana blockchain.

## Hardware Wallet Setup

If you are holding significant value or want maximum security, a hardware wallet is worth the investment.

Setting up a Ledger device follows a similar pattern. Install the Ledger Wallet app (formerly Ledger Live) on your computer or phone, connect your device, follow the on-screen initialization prompts, and write down the recovery seed phrase — same rules as above, offline and secure.

The key difference with hardware wallets is that every transaction requires physical confirmation. You press a button or enter a passcode on the device itself before anything gets signed. This means malware on your computer cannot take your key or sign on its own. It can still trick you into approving a bad transaction, which is how the 2025 Bybit theft worked. Always check the details on the device screen before you confirm, and reject the request if the device cannot show them clearly.

## Common Pitfalls

Most wallet hacks do not happen through brute force. They happen because someone clicked the wrong thing. Here are the mistakes that catch people most often:

- **Storing seed phrases digitally.** Screenshots, notes apps, email drafts, Google Docs — all of these are attack surfaces. If your device or cloud account gets compromised, your seed phrase goes with it.
- **Falling for "wallet recovery" scams.** No protocol, no service, no support team will ever need your seed phrase to help you. Anyone asking for it is trying to steal from you.
- **Ignoring URL verification.** Scammers register domains that are one character off from legitimate sites. Always double-check the address bar.
- **Approving transactions without reading them.** When a dApp asks you to sign a transaction, read what it is requesting. Wallets like Phantom simulate the transaction and show you a preview of what will change before you sign.

Good wallet hygiene is not about paranoia — it is about consistency.

## Key Takeaways

- A crypto wallet manages cryptographic keys, not the assets themselves. Your tokens live on-chain; the wallet proves they are yours.
- **Hot wallets** are convenient and always online; **cold wallets** store keys offline for stronger security. Most users benefit from both.
- **Custodial wallets** let a third party hold your keys (convenient but risky); **non-custodial wallets** give you full control (sovereign but unforgiving).
- Your **seed phrase** is the master key to everything. Write it on paper, store it offline, and never share it with anyone.
- Good security is a set of habits: verify URLs, read transaction prompts, and check your wallet's transaction preview before you approve anything.
