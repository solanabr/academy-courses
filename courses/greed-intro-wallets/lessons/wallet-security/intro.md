## The Threats Nobody Warns You About

Most wallet hacks do not happen because someone cracked your password. They happen because you clicked on something.

In the previous lessons, you learned what wallets are, where they came from, and how they have evolved into the control center for everything you do on-chain. Now it is time to talk about the part most courses skip: how people actually lose their money.

This lesson is not about theory. It is about the real tactics attackers use, the mistakes that show up again and again, and the habits and tools that actually keep you safe. The difference between someone who thrives in crypto and someone who gets drained is almost never intelligence or experience. It is whether they built the right habits before they needed them.

![Common attack vectors targeting wallet users including phishing, approval drains, and clipboard hijacking](assets/v01-attack-vectors.webp)

## Hot Wallets vs Cold Wallets: The Attack Surface

You already know the basic difference. Hot wallets stay connected to the internet. Cold wallets stay offline. What matters here is understanding the actual attack surface each one creates.

Hot wallets like MetaMask, Phantom, and Solflare are fast and convenient, which is exactly why most users live in them. Every time you visit a dApp and click "connect wallet," your hot wallet is exposing itself to whatever that site decides to ask for. Most of the time it is fine. But malicious sites can inject transaction prompts that look harmless (voting on a proposal, claiming a free NFT) while actually requesting permission to drain your tokens.

The problem is that the prompt on your screen rarely explains what the transaction actually does in plain language. It shows you raw data, a contract address, and a request to sign. Unless you know how to read it, you are trusting that the website is honest about what it is asking for.

Cold wallets solve this by keeping the signing process physically separate from the internet. Devices like the Ledger Nano X and Trezor Model T store your private key on dedicated hardware. When a transaction needs to be signed, the device does it internally and sends only the signed result back to your computer. An attacker who controls your computer cannot copy the key, but can still show you a false transaction and wait for you to approve it. The 2025 Bybit theft worked this way: the website showed a normal transaction, but the hardware wallets were asked to sign a different one. Read the details on the device screen every time, and reject the request if the device cannot show them clearly.

For most people, the right setup is a hybrid one. Keep small amounts in a hot wallet for daily use. Keep larger holdings on a hardware wallet. Connect the hardware wallet to dApps only when you actually need to sign something important.

## Risks in the Wild

Let us get specific about how people actually lose their wallets.

**Phishing** is the single most common attack vector. It shows up as fake Discord servers impersonating real projects, scam airdrop websites that look exactly like the real ones, fake support accounts on social media offering to help, and search engine ads that buy the top spot above legitimate wallet sites. The goal is always the same: get you to connect your wallet to a malicious site or sign a transaction you do not understand.

One of the most infamous wallet breaches was the 2022 Slope Wallet incident. Slope's mobile app was logging users' seed phrases to a centralized server in plaintext due to a misconfigured logging system. In August 2022, more than 9,000 wallets were drained of about four million dollars. Solana's official notice said that how the attacker obtained the keys was still under investigation. The users did nothing wrong. They trusted a wallet that was not built to protect them. The lesson from Slope is that not all non-custodial wallets are equal. Use wallets with strong track records, active development, and public security reviews.

**Approval drains** are the sneakier threat. When you interact with a DeFi protocol, you often need to give it permission to move specific tokens on your behalf. That permission is called an approval, and by default it stays active until you manually revoke it. If the protocol you approved gets compromised later, or if you approved a malicious contract without realizing it, the attacker can drain every token you ever approved, even months after the original interaction.

On Ethereum and other EVM networks, Revoke.cash lets you see every active approval on your wallet and cancel the ones you no longer need. It does not cover Solana. On Solana, an approval gives one delegate access to one token account, and the `spl-token revoke` command removes it. Running a revoke check every few months is one of the simplest things you can do to stay safe. Most users never do it.

**Clipboard hijacking** is another attack that catches people off guard. Malware on your device watches your clipboard for anything that looks like a wallet address, then silently replaces it with the attacker's address when you paste. You think you are sending funds to yourself or a friend. You check the first and last few characters and they look right. But the middle was swapped. The transaction goes through, the funds are gone, and there is nothing to recover. Always verify the full address, not just the start and end.

## Building a More Secure Setup

Security is not just about which wallet you use. It is about how you use it.

**Transaction simulators** are one of the most underrated tools in crypto. They preview what a transaction will do before you sign it, and wallets like Phantom have one built in. If a "free mint" is secretly trying to drain your tokens, the preview can show it in plain language. Read it every time you sign, and reject anything you do not understand.

**Burner wallets** are another habit worth building. Instead of connecting your main wallet to every dApp that catches your interest, create a separate wallet with minimal funds just for experimenting. If something goes wrong, the damage is limited to the burner. Your main holdings stay untouched. Most experienced users rotate through several burner wallets depending on what they are doing.

**Multi-sig for larger balances** is how teams and serious individuals protect significant funds. Platforms like Squads on Solana and Safe on Ethereum let you require multiple approvals before any transaction executes. Even for individuals, setting up a 2-of-3 multi-sig where one key lives on your phone, one on a hardware wallet, and one in a secure backup location means no single compromise can drain the wallet.

**Scam NFT management** is a smaller but real problem, especially on Solana where airdropped scam NFTs show up in wallets uninvited. Interacting with them can trigger malicious approvals. Dedicated token manager tools let you clean up and burn scam tokens safely without exposing your wallet to risk.

## Best Practices That Actually Matter

A short list of habits that separate safe users from vulnerable ones:

- **Use cold wallets for long-term storage.** Anything you are not actively trading belongs on a hardware wallet, not in a browser extension.
- **Revoke unused token approvals regularly.** Every few months, cancel any approvals you no longer need. Revoke.cash covers EVM networks only, not Solana.
- **Never store your seed phrase digitally.** No screenshots, no cloud notes, no password managers for the seed phrase itself. Write it on paper and store it somewhere physically secure.
- **Bookmark official wallet and dApp URLs.** Never reach a wallet or protocol through a search engine link or a random message.
- **Assume every unsolicited DM is a scam.** Legitimate support never contacts you first. If someone messages you offering help, it is a scam.
- **Use separate wallets for different purposes.** One for DeFi, one for NFTs, one for experimentation. If one gets compromised, the others stay safe.
- **Simulate every signature you do not fully understand.** Read your wallet's transaction preview every time.

Good wallet hygiene is not about paranoia. It is about consistency. The people who lose funds are rarely careless by nature. They just did not build the habits before the test came.

## Key Takeaways

- Most wallet losses come from social engineering (phishing, fake support) and standing token approvals, not from brute-force attacks on cryptography.
- The Slope Wallet incident proved that even non-custodial wallets can have fatal implementation flaws. Choose wallets with strong security track records.
- Token approvals do not expire. Regularly audit and revoke old approvals. Revoke.cash does this for EVM networks, not for Solana.
- Clipboard hijacking can silently swap wallet addresses. Always verify the full address before confirming a transaction.
- A layered security setup (transaction simulator, burner wallets, hardware wallet for holdings) is dramatically more effective than any single tool.
