## Introduction

In the previous lesson, you learned that an NFT is a certificate of ownership recorded on a blockchain. But that description raises an immediate follow-up: if the NFT is just a receipt, where does the actual image live? And if anyone can right-click and save a copy, what does "ownership" really mean?

This lesson answers those questions by looking at the machinery underneath. Once you understand how NFT data is stored and how token standards make everything interoperable, the rest of the ecosystem becomes much easier to navigate.

## The Image Does Not Live on the Blockchain

Here is the part most introductions skip. When you buy an NFT of a picture, the picture itself is almost never stored on the blockchain.

Blockchains are expensive storage. Every byte written on-chain must be replicated across every node in the network, permanently. Storing a full-resolution image that way would cost thousands of dollars and slow the network down. So NFT projects store images elsewhere, and the NFT holds a **pointer** to the file.

That pointer leads to one of three places:

- **IPFS (InterPlanetary File System)** — a decentralized network where files are addressed by their content hash rather than a server location. If the file exists anywhere on the network, IPFS can find it. The file does not stay there by itself: at least one node must keep a copy, which is called pinning.
- **Arweave** — a storage layer designed for permanent data, paid once upfront. Solana projects use it heavily because it is fast, affordable, and philosophically aligned with on-chain ownership. Most Solana NFT metadata lives on Arweave.
- **Centralized servers** — a traditional hosting provider like AWS or a project's own website. This is the cheapest option but the riskiest. If the project shuts down or misses a hosting payment, the image vanishes. Several well-known NFT collections have already lost their art this way.

The storage choice matters. An NFT pointing to Arweave will likely still resolve in twenty years. An NFT pointing to a startup's server might not survive next quarter.

![Where NFT data actually lives: on-chain vs off-chain storage](assets/v01-nft-data-layers.webp)

## What Actually Lives On-Chain

If the image is stored elsewhere, what does the blockchain hold? Four things:

- **Mint address** — the unique identifier for that specific NFT, like a serial number on a banknote. On Solana, it is a base-58 string that no other token shares.
- **Ownership record** — the wallet address that currently holds the NFT. This is the field that changes when the NFT is sold or transferred.
- **Metadata pointer** — a URL leading to a small JSON file that describes the NFT: its name, description, attributes, and the link to the image itself. On Solana, this JSON file typically lives on Arweave.
- **Transaction history** — the complete public record of every mint, transfer, sale, and price change. Anyone can verify the full chain of custody.

When your wallet displays an NFT image, it reads the mint address, fetches the metadata pointer, follows it to the JSON file, extracts the image URL, and loads the picture. Four steps, all happening in under a second, entirely invisible to you.

## The Right-Click Question

You can copy the image, but you cannot copy the receipt. That is the complete answer.

The skeptics are right that saving a JPEG gets you the same visual file. Your screen cannot tell the difference. But the believers are right that the receipt is what carries value: the ownership record, the provenance chain, resale royalties, community access, and the ability to sell what you hold. None of that transfers when you right-click.

NFTs solve the **ownership problem**, not the value problem. They give the internet a verifiable way to say "this wallet owns this specific digital thing." What that thing is worth is a separate question shaped by the art, the community, the utility, or the speculation around it.

## Token Standards: The Shared Rulebook

How do wallets, marketplaces, and apps all agree on how to read an NFT? They agree because NFTs follow **token standards** — shared specifications that define how a token is structured, displayed, and transferred. Think of them like USB connectors: if everyone builds to the same shape, everything plugs in.

![NFT token standards compared across Ethereum and Solana](assets/v02-nft-standards-compared.webp)

On **Ethereum**, the two main standards are:

- **ERC-721** — the classic one-of-a-kind NFT standard. Each token has its own ID and one owner.
- **ERC-1155** — a multi-token standard that can hold both fungible and non-fungible tokens in a single contract, useful for games with currency and unique items in one collection.

On **Solana**, NFTs run through the SPL Token program with metadata handled by **Metaplex**:

- **Token Metadata** — the original Metaplex standard behind most Solana NFTs since 2021. Every wallet and marketplace reads it.
- **Metaplex Core** — the newer standard that stores each asset in a single account, cutting mint costs by roughly 80% and enforcing royalties at the program level.
- **Compressed NFTs (cNFTs)** — a format using Merkle trees that lets projects mint millions of NFTs at minimal cost. This powers airdrops, event badges, and mass-scale collections on Solana today.

You do not need to memorize these names. What matters is understanding that when a wallet displays your NFT correctly and a marketplace lets you list it, it is because the NFT was built to a shared standard both parties recognize.

## Key Takeaways

- NFT images are stored **off-chain** (IPFS, Arweave, or centralized servers); the blockchain holds a pointer, not the file.
- Four things live on-chain: the **mint address**, the **ownership record**, the **metadata pointer**, and the **transaction history**.
- Copying an image does not copy ownership — the on-chain receipt is what carries provenance and resale rights.
- **Token standards** (ERC-721, ERC-1155 on Ethereum; Metaplex Token Metadata, Core, and cNFTs on Solana) ensure wallets and marketplaces can read and display any compliant NFT.
- The storage layer you choose determines whether your NFT survives long-term: decentralized options like Arweave outlast centralized servers.
