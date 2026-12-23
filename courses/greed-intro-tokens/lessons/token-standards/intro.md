## Token Standards: The Blueprints Behind Every Token

Not all tokens are created equal, especially under the hood.

Two tokens might look the same to users. They might both represent a meme, a governance vote, or a slice of a protocol. But their behavior, risks, and capabilities often come down to the smart contract code and the standard they are built on. From ERC-20 to SPL to Token-2022, different chains use different token frameworks, and even within the same chain, two tokens following the same spec can behave in completely different ways.

This lesson explores the major token standards across Ethereum and Solana, how minting logic works, the role of metadata and mutability, and why the code behind a token ultimately defines what that token can do.

![Token standards comparison](assets/v01-token-standards-comparison.webp)

## Ethereum Token Standards

### ERC-20: The Fungible Foundation

The ERC-20 standard defines the interface for fungible tokens on Ethereum. It includes core functions like `transfer`, `approve`, and `balanceOf`. Since its emergence in 2015, ERC-20 has become the backbone of the token economy, powering everything from stablecoins like USDC and USDT to governance tokens like UNI.

However, ERC-20 leaves a great deal of freedom in implementation. Some tokens return a boolean value on a successful transfer, while others simply revert on error without returning anything. This lack of strict enforcement has caused widespread compatibility issues over the years, especially when integrating tokens into decentralized exchanges or wallets.

### ERC-721: Non-Fungible Tokens

The ERC-721 standard followed to support non-fungible tokens (NFTs). These tokens introduced new functions like `ownerOf`, `tokenURI`, and `safeTransferFrom`, enabling unique digital items to be represented on-chain. ERC-721 launched the NFT movement, with projects like CryptoKitties and Bored Ape Yacht Club demonstrating what unique digital ownership could look like.

### ERC-1155: The Hybrid Approach

ERC-1155 introduced a multi-token standard. Instead of deploying a new contract for every token type, ERC-1155 allows multiple token IDs under one contract, making it gas-efficient and ideal for gaming applications. Each ID can represent either a fungible or non-fungible asset, giving developers the flexibility to manage entire ecosystems of items within a single deployment.

## Solana Token Standards

### SPL Token Program

Solana takes a fundamentally different architectural approach. Its native token standard is SPL (Solana Program Library). Rather than deploying a new contract for each token, all SPL tokens are accounts derived from a single shared Token Program. For fungible tokens, SPL tokens have built-in roles: the **Mint Authority** controls who can issue new tokens, and the **Freeze Authority** can prevent specific accounts from transferring or receiving tokens. If these authorities are not disabled after deployment, the creator retains powerful control over the token.

### Metaplex Token Metadata

NFTs on Solana originally followed the Metaplex Token Metadata standard, a separate program that works alongside SPL. It adds metadata accounts that include creator information, royalties, and collection verification. This layered architecture allows rich NFT ecosystems while keeping the base token logic simple and shared.

### Compressed NFTs

Compressed NFTs (cNFTs) represent one of Solana's most significant innovations. Rather than storing all metadata on-chain, cNFTs store metadata in an off-chain Merkle tree and only commit a compressed hash onto the blockchain. This drastically reduces cost and allows millions of NFTs to be minted for fractions of a cent. Because their data exists off-chain, every change needs a proof and writes a new hash on-chain. The authority over the tree or the collection, usually the creator, can still update a cNFT, unless it is marked immutable.

### Token-2022: The Next Generation

Token-2022 is Solana's upgraded token standard that enables advanced features far beyond what the original SPL Token Program offers. These features include transfer hooks (custom logic executed on every transfer), built-in transfer fees, default account states (new accounts can start frozen until the issuer approves them), confidential transfers, and more. Token-2022 gives builders the tools to create tokens with complex behaviors natively, without needing to build everything from scratch.

## Minting Logic: Who Gets to Create What

Token creation, or "minting," might seem simple: just press a button. But that button is governed by contract code, and the rules differ across chains.

On Ethereum, many contracts include a `mint` function that is permissioned. Only addresses with an admin or "minter" role can call it. Some contracts lock this function permanently after deployment by renouncing ownership. Others leave it open for utility or staking purposes.

Solana uses a different architecture. Token creation involves specifying a Mint Authority who can issue new tokens. This role can be transferred or revoked. If it is never revoked, the issuer retains the ability to create more tokens at will. The Token Program also includes a Freeze Authority that can lock accounts from transferring or receiving tokens, a feature that is not always visible to end users.

The minting flow also varies by token type:

- **ERC-721 tokens** often include a `safeMint()` function that sets metadata at creation time.
- **SPL NFTs** built with Metaplex use a `createMetadataAccount` and `mintNFT` flow.
- **Compressed NFTs** are minted via the Bubblegum program, with metadata uploaded to a compression tree using Merkle proofs.

Every architectural choice in this process affects how the token behaves and how users interact with it.

## Mutability and Metadata

Another key design difference across standards is metadata mutability.

On Ethereum, NFTs typically use a `tokenURI` that points to off-chain storage such as IPFS or Arweave. This URI can often be changed if the contract is not locked. Some projects have exploited this by swapping artwork or redirecting metadata after a mint, sometimes maliciously.

On Solana, Metaplex offers more granular metadata controls. Tokens can be explicitly marked as "immutable" or "frozen" through program-level constraints. Creators can specify whether an NFT belongs to a verified collection. However, many tokens are still deployed with mutable metadata due to creator oversight or poor default settings, which remains a trust concern.

Compressed NFTs push the conversation further. Their data exists off-chain, but the tree or collection authority can still update it through the Bubblegum program unless the NFT is marked immutable. Low cost does not mean permanent, so check the flag here too.

## Code Behavior Equals Token Behavior

Everything a token can or cannot do is defined in its code. Transferability, burnability, supply limits, access control, metadata updates: these are all determined line by line in the deployed program or contract.

Standards provide a template, but the actual behavior is defined by each specific implementation. Want your token to be tradable on a decentralized exchange? It must follow the standard precisely. Want to implement rebasing logic or automatic burns? Custom functions are required. Want to limit trades to certain wallets or freeze accounts? That is code too.

The security dimension matters equally. Backdoors, rug switches, and hidden minting permissions have plagued tokens across every chain. Even basic features like pausing a token can be abused if not properly governed. Reading and verifying the underlying code is essential for anyone evaluating a token.

## Key Takeaways

- **Token standards are blueprints**, not guarantees. ERC-20, ERC-721, ERC-1155, SPL, and Token-2022 each define interfaces and rules, but the actual behavior depends on each specific implementation.
- **Solana's shared-program model** differs fundamentally from Ethereum's per-token contract deployments. All SPL tokens are accounts under a single Token Program.
- **Mint Authority and Freeze Authority** on Solana are powerful controls. Whether they are revoked or retained has direct implications for trust and security.
- **Compressed NFTs** achieve massive cost savings by storing data off-chain in Merkle trees, enabling minting at scale. They can still be updated unless marked immutable.
- **Token-2022** extends the SPL standard with advanced features like transfer hooks, fees, and confidential transfers.
- **Always verify the code**. The standard a token claims to follow is only part of the story. The deployed logic is what actually governs behavior.
