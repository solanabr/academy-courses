## Introduction

In the last lesson, you left a toggle switched on when you minted: "Is Mutable," set to true. That means the asset you created can still be edited — the name, the image, the traits, all of it. That single setting, combined with one other choice, splits every NFT ever made into four distinct categories. Which category yours falls into determines what it is good for and how buyers perceive it.

This lesson maps the grid.

## The Two Axes: Supply and Mutability

Every NFT sits on a grid defined by two independent choices the creator makes at mint time.

**Supply** answers the question: how many identical copies exist?

- A **one-of-one** is a single asset with no duplicates, no edition number, and nothing else like it on-chain. This is what most people picture when they hear "NFT."
- An **edition** is the same artwork or asset minted multiple times, each copy carrying its own mint address and owner. A thousand identical game swords. Five hundred numbered prints of one photograph. Each is individually owned, but they are interchangeable with each other in a way a one-of-one never is.

**Mutability** answers the question: can the metadata change after minting?

- **Mutable** means the update authority can rewrite the name, description, image, or traits at any time. The asset can evolve.
- **Immutable** means the on-chain record is frozen at mint. Nobody can edit it — including the creator — forever. The record holds a link to the image, so the file is only as permanent as the place that stores it.

![The four NFT types defined by supply and mutability](assets/v01-nft-type-grid.webp)

## The Four Types

### One-of-One, Immutable

This is the category for permanence. Fine art, certificates, credentials, historical records — anything where the value depends on the asset being exactly what it is, forever. A collector buys knowing that nobody can edit the on-chain record after the sale. Check where the link points too: a file on Arweave or IPFS cannot be swapped behind the same link, but a file on a normal web server can. Immutability removes the creator from the equation, and that removal is the feature.

### One-of-One, Mutable

This is the category for evolving assets. A character that levels up, a badge that reflects current status, an artwork whose final form gets revealed after a drop closes. It is also the practical choice while learning, because it lets you fix mistakes. The trade-off is trust: buyers must believe the creator will use their editing power responsibly.

### Edition, Immutable

This is the category for receipts and passes. Event tickets, proof-of-attendance tokens, membership passes issued in a fixed run. Everyone holds the same thing, and the terms cannot be rewritten after issuance. The appeal is that an immutable edition functions like a tamper-proof receipt — the holder knows exactly what they received and that it will never change.

### Edition, Mutable

This is the category for living systems. Game items that get rebalanced in patches, loyalty tier badges that update when a user crosses a threshold, season passes whose rewards change over time. The creator retains the ability to modify every copy, which is essential for products with an active lifecycle.

## Which Type to Choose

Start from what the holder is trusting.

If the value sits in the asset being **exactly what it is forever**, mint immutable. Art, credentials, receipts, anything historical. Immutability removes you from the equation, and that is the feature. Sophisticated buyers check the mutability flag and discount anything the creator can still rewrite.

If the value sits in the asset **doing something over time**, mint mutable and accept that you are asking for trust. Games, memberships, reveals, anything with a lifecycle. You can always lock a mutable asset later by revoking update authority — but you can never unlock an immutable one.

Most collections get this wrong in one direction: they mint mutable because it feels safer, then discover that knowledgeable collectors treat mutability as a risk factor.

![Decision guide for choosing the right NFT type for your project](assets/v02-nft-decision-guide.webp)

## Reading Any NFT Through This Lens

Every NFT you encounter from here on fits into one of these four boxes, and the box explains most of what the project is trying to do. A frozen one-of-one fine art piece and a mutable edition game sword are barely the same kind of object, even though they both carry the label "NFT."

To check any NFT's type yourself:

- **Mutability** — paste the mint address into Solscan and look for the "mutable" field. If it says true, the metadata can still change.
- **Supply** — check whether the token belongs to an edition collection or stands alone. Solscan and Magic Eden both display this information.

## Key Takeaways

- Every NFT falls into one of **four types** based on two independent choices: supply (one-of-one vs. edition) and mutability (mutable vs. immutable).
- **One-of-one immutable** NFTs are for permanence: art, credentials, and historical records.
- **One-of-one mutable** NFTs are for evolving assets: leveling characters, status badges, and post-drop reveals.
- **Edition immutable** NFTs are for receipts and passes: tickets, attendance proofs, and fixed membership runs.
- **Edition mutable** NFTs are for living systems: game items, loyalty tiers, and season passes.
- You can lock a mutable NFT later, but you can **never unlock** an immutable one — choose deliberately.
