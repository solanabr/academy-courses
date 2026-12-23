## Mint Your First Token

Today, the vast majority of tokens on Solana are launched without writing a single line of code. Platforms like pump.fun, Magic Eden Launchpad, Moonshot, boop.fun, dev.fun, Raydium LaunchLab, and others handle everything from mint creation to metadata to initial liquidity. You fill out a form, press a button, and your token is live.

So why learn to do it manually?

Two reasons stand out. First, understanding the CLI workflow teaches you how tokens actually work under the hood: what a mint account is, what authorities control, and how token accounts hold balances. Second, it makes you independent. If a tool breaks, hides an advanced option, or simply does not exist for what you need, you can execute everything directly on-chain from your terminal.

This lesson walks you through the complete process of creating an SPL token on Solana using the command line. By the end, you will understand every step that launchpads perform behind the scenes.

![CLI minting step-by-step](assets/v01-cli-minting-steps.webp)

## Prerequisites

Before starting, make sure you have the following:

- A computer that can run a terminal (macOS, Linux, or Windows with WSL)
- Basic familiarity with navigating directories using commands like `cd` and `ls`
- About 0.03 SOL. This covers transaction fees, rent for the new accounts, and the 0.01 SOL that Metaplex charges when you add metadata in Step 7 (figures from December 2026)
- A stable internet connection
- An understanding that every step below runs on mainnet: it spends real SOL, and the actions are final

If you are on Windows, using Windows Subsystem for Linux (WSL) is recommended. If you use VS Code, the integrated terminal works well for all of these steps.

## Step 1: Install the Solana CLI

The Solana CLI is your gateway to interacting with the Solana blockchain from the terminal. It provides the tools for managing wallets, sending transactions, and creating tokens. The installation process involves running an installer from the official Anza release page and then restarting your terminal so the new commands are available in your PATH.

After installation, you can verify everything is working by running `solana --version`, which prints the installed version number.

## Step 2: Create a Wallet Keypair

A keypair is a pair of cryptographic keys: a public key (your wallet address) and a private key (your signing authority). The command `solana-keygen new` generates a fresh keypair and saves it to a JSON file on your machine. You then configure the CLI to use this keypair as your default wallet.

This keypair is what identifies you on the network. Every transaction you send, including creating a token, is signed with this key. Guard the JSON file carefully; anyone with access to it controls the wallet.

## Step 3: Fund the Wallet

Your new wallet starts with zero SOL. To perform any on-chain action, you need SOL to pay transaction fees and rent for the accounts you will create. Send a small amount of SOL to the wallet address from an existing wallet or exchange.

You can confirm the transfer arrived by running `solana balance`, which displays your current SOL balance.

## Step 4: Create the Token Mint

This is the core step. Running `spl-token create-token` deploys a new mint account on the Solana blockchain. A mint account is the on-chain record that defines your token. It stores the total supply, the number of decimal places, and the addresses of the mint authority and freeze authority.

The command returns a mint address, a base-58 encoded public key that uniquely identifies your token on the network. Save this address; you will need it for every subsequent step.

At this point, your token exists on-chain but has zero supply. The mint account is like a printing press that has been built but has not yet produced anything.

## Step 5: Create an Associated Token Account

On Solana, wallets do not hold SPL tokens directly. Each token balance lives in a separate token account that is tied to a specific mint. The Associated Token Account (ATA) is the standard, deterministic address derived from your wallet and the mint. Running `spl-token create-account <MINT_ADDRESS>` creates this account.

Think of it this way: the mint account defines the token, and the ATA is the specific slot in your wallet where that token's balance is stored. Without an ATA, there is nowhere for newly minted tokens to go.

## Step 6: Mint Tokens

With the mint and ATA in place, you can now issue tokens. The command `spl-token mint <MINT_ADDRESS> <AMOUNT>` creates the specified number of tokens and credits them to your ATA. For example, minting 1,000 tokens adds 1,000 units to your token balance.

You can verify the result with `spl-token accounts`, which lists all token accounts in your wallet along with their balances.

## Step 7: Add Metadata

The on-chain mint account stores only the technical parameters: supply, decimals, and authorities. Human-readable information like the token's name, symbol, description, and logo image are stored as metadata.

Tools like BlastCtrl provide a web interface where you enter your mint address and fill in the metadata fields: name, symbol, description, external URL, and an image. Connect the wallet that holds the mint authority, which is the keypair from Step 2. If you need to import that keypair, do it only inside your wallet app. Never paste a private key or seed phrase into a website. The tool writes this metadata to the chain, and wallets and explorers can then display your token with its proper branding instead of a raw address.

Do this before you touch the authorities in Step 8. Creating metadata needs the mint authority, so a token whose mint authority is already revoked can no longer get a name or a logo.

After submitting, you can view your token on Solscan or any Solana explorer by pasting the mint address.

## Step 8: Manage Authorities (Optional)

Every SPL token has two important authority roles:

- **Mint Authority** controls who can create new tokens. If this authority is not revoked, the holder can mint additional tokens at any time, increasing the supply.
- **Freeze Authority** controls who can freeze token accounts, preventing transfers in or out of those accounts.

Revoking these authorities is a critical trust signal. Running `spl-token authorize <MINT_ADDRESS> mint --disable` permanently removes the ability to mint new tokens, locking the supply at its current amount. This action is irreversible, so finish Step 7 first. A token created with the command in Step 4 has no freeze authority, because the CLI adds one only when you pass `--enable-freeze`. If your token has one, you can revoke it too, to guarantee that no one can freeze any holder's account.

For tokens intended for public use or trading, revoking both authorities communicates that the creator cannot manipulate the supply or restrict transfers after launch.

![Token account architecture](assets/v02-token-account-architecture.webp)

## What You Built

By completing these eight steps, you have reproduced, manually, the exact workflow that every no-code launchpad executes behind the scenes:

- Installed the Solana CLI toolchain
- Created and funded a wallet keypair
- Generated a new mint account that defines your token
- Created an Associated Token Account to hold your balance
- Minted tokens into that account
- Added metadata so wallets and explorers display your token properly
- Managed mint and freeze authorities to control trust guarantees

This is the foundational skill set for anyone building on Solana. Whether you end up writing programs, contributing to protocols, or simply navigating the ecosystem with clarity, you now understand what happens when a token is created.

## Course Conclusion

This lesson concludes the Introduction to Tokens course. Across seven lessons, you have moved from understanding what a token is and how fungibility works, through the technical standards that govern token behavior on Ethereum and Solana, into the economic design principles of tokenomics, through the security landscape of mutable and immutable contracts, and finally into hands-on creation.

The foundations are set. The next steps are yours to take.

## Key Takeaways

- No-code launchpads execute the same underlying CLI instructions; learning the manual process gives you full understanding and independence.
- A mint account defines the token on-chain (supply, decimals, authorities), while Associated Token Accounts hold individual wallet balances.
- Revoking mint authority permanently fixes the supply, and revoking freeze authority prevents account freezing; both are irreversible trust signals.
- Metadata (name, symbol, image) is stored separately from the mint account and can be added using tools like BlastCtrl after the token is created, but before you revoke the mint authority.
- Every token you interact with in the Solana ecosystem was created through this same fundamental process, whether by CLI or by a launchpad wrapping these same instructions.
