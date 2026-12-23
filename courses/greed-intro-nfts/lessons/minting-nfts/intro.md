## Introduction

The previous lesson showed how NFTs work under the hood — a metadata pointer on-chain, an image stored off-chain, and token standards that make everything interoperable. This lesson puts that knowledge into practice. Minting an NFT on Solana takes about ten minutes and requires no code.

Most people read about crypto without ever touching it. Creating something on-chain, even something simple, changes how everything else reads afterward.

## What Minting Means

Minting is the moment a token is created and assigned to a wallet. The image does not change — it sat on your computer before and it sits in storage after. What minting does is write a record to the network that says: this token exists, here is its mint address, here is the metadata, and here is who owns it.

The three pieces from the previous lesson come together in one transaction:

1. The image is uploaded to permanent storage (typically Arweave)
2. A metadata JSON file is created pointing to the image
3. A token is minted on-chain pointing to the metadata

Whether you write a smart contract by hand or use a no-code platform, the on-chain result is identical. No wallet or marketplace can tell which route you took.

![The three-step NFT minting process from image upload to on-chain token](assets/v01-minting-flow.webp)

## What You Need

Before you mint, you need four things:

- **A Solana wallet** — Phantom or Solflare, for example. Not an exchange account, since the NFT is sent to a wallet address and most exchanges do not support receiving NFTs.
- **A small amount of SOL** — network fees on Solana are a fraction of a cent. Platform fees range from zero to about 0.1 SOL depending on the tool.
- **An image** — PNG, JPG, or GIF if you want animation. This becomes the visual asset tied to your token.
- **A name and description** — both are written into the metadata and displayed by every wallet and marketplace that reads the token.

## The Minting Process

The simplest way to create an NFT is through a no-code minting tool. Platforms like BlastCtrl and LaunchMyNFT provide browser-based interfaces that handle the technical work for you.

Here is what a typical minting flow looks like:

1. **Connect your wallet** — the site requests your address and the ability to request transaction signatures. It will never ask for your seed phrase. If a minting site ever does, close the tab immediately.
2. **Fill in the details** — enter a name, a symbol (a short ticker, usually three to five characters), and a description. An external URL is optional.
3. **Upload your image** — the platform uploads it to Arweave or IPFS. Arweave is built for permanent storage, paid once upfront. A file on IPFS stays available only while at least one node keeps a copy, which is called pinning.
4. **Set attributes and royalties** — attributes are traits written into the metadata (skip them for a first mint or add a couple to see how they display). Royalties set a percentage that goes back to the creator wallet on each secondary sale. Creator splits can divide royalties across up to five wallets.
5. **Choose mutability** — the "Is Mutable" toggle decides whether the metadata can ever change after minting. Leave it on and you can fix a typo or update the image later. Turn it off and the on-chain record is locked forever. The image stays the same only if its file is on permanent storage.
6. **Mint** — confirm the transaction in your wallet. Read the transaction screen before approving. The asset appears in your collectibles tab within seconds.

## After the Mint

Open the collectibles tab in your wallet. The image displays because the wallet read the asset account, followed the metadata pointer, found the Arweave link inside, and loaded the picture — the same four-step fetch described in the previous lesson.

Paste the mint address into Solscan or Solana Explorer to see the full picture: the creation transaction, the current owner, the metadata URI, royalty settings, and the mutability flag.

From there you can:

- **Transfer** the NFT to another wallet
- **List** it for sale on a marketplace like Magic Eden or Tensor
- **Burn** it, which destroys the asset and returns the SOL that was locked to store it on-chain

## A Note on Royalties

The royalty percentage you set is a number stored in the metadata. Whether marketplaces actually honor it is a separate matter. During the fee wars of 2022–2023, several major marketplaces made royalties optional to attract traders. That shift never fully reversed. Set a percentage, expect some of it to arrive, and build nothing on the assumption that every sale pays the full amount. The newer Metaplex Core standard enforces royalties at the program level, which is one reason new projects are increasingly adopting it.

## Key Takeaways

- **Minting** creates a token on-chain and links it to metadata and an image stored on decentralized storage.
- You need a **Solana wallet**, a small amount of **SOL**, an **image**, and a **name/description** to mint.
- No-code tools like BlastCtrl and LaunchMyNFT handle the technical process through a browser interface.
- The **mutability toggle** determines whether metadata can be changed after minting — a critical choice with real consequences for buyer trust.
- **Royalties** are encoded in the metadata but enforcement depends on the marketplace and the token standard used.
