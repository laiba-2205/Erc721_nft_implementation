# Uniqueness, Modeled in Code

Most token systems are built to prove *how much* something is worth. This one is built to prove *which one* something is.

That's the entire premise of ERC-721: instead of a balance, every asset gets its own identity — a `token_id` that can never be split, duplicated, or exchanged 1-for-1 with another. This project is a from-scratch simulation of that standard: minting unique assets, proving ownership, and linking each one to descriptive data that lives outside the chain itself.

No Solidity, no live deployment, the same logic ERC-721 enforces on Ethereum, written as plain Python you can read top to bottom in a few minutes.

## The Problem This Solves

Ownership of a *unique* thing is a different problem than ownership of *money*. If I have 50 dollars and you have 50 dollars, it doesn't matter whose 50 is whose, they're interchangeable. But if I own the *original* copy of something and you own a different one, those are not interchangeable, no matter how similar they look.

This project answers three questions a system like that has to solve:

1. How do you create a new unique asset without colliding with an existing one?
2. How do you prove, unambiguously, who owns a specific asset right now?
3. How do you attach real descriptive content (an image, a name, a set of traits) to that asset, without bloating the ledger that tracks ownership?

## Design Decisions

**Ownership and description are kept separate on purpose.**
`owners` tracks *who has what*. `token_metadata` tracks *what that thing actually is*. They're two dictionaries, not one, because a real blockchain never stores the descriptive content itself — only a pointer to it. Keeping them apart here mirrors that constraint honestly, instead of faking it with a single combined structure.

**Every mutation is guarded before it happens, not after.**
`transfer()` checks that the token exists and that the sender is the real current owner *before* anything in the ledger changes. If either check fails, the ledger is left exactly as it was — there's no rollback logic because there's nothing to roll back.

**IDs are assigned by the system, never by the caller.**
A minted token gets the next sequential ID automatically. This closes off an entire category of bugs where two callers could otherwise try to mint the same ID.

## What's Inside

| File | Purpose |
|---|---|
| `Erc721_nft.py` | The `ERC721Token` class, plus a runnable demo at the bottom |

**Core methods:**

- `mint(to_address, metadata_uri)` — creates a new unique token and assigns its first owner
- `ownerOf(token_id)` — returns the current owner of a specific token
- `tokenURI(token_id)` — returns the off-chain metadata pointer for a token
- `transfer(sender, receiver, token_id)` — moves ownership, only if the sender actually owns it
- `display_token(token_id)` — prints a clean, human-readable ownership summary

## Running It

Requires nothing but Python 3.10+.

```bash
python3 Erc721_nft.py
```

The demo mints two tokens, transfers one, then deliberately tries two things that should fail — a non-owner attempting a transfer, and a lookup on a token that was never minted — so you can see the guards actually hold.

```
Minted ClarityBetween (CBLF) collection

Ownership after minting:
Token #1 , Owner: 0xBob , Metadata: metadata/CB001.json
Token #2 , Owner: 0xBob , Metadata: metadata/CB002.json

Bob transfers Token #1 to Alice
Ownership after transfer:
Token #1 , Owner: 0xAlice , Metadata: metadata/CB001.json
Token #2 , Owner: 0xBob , Metadata: metadata/CB002.json

Alice tries to transfer Token #2 (owned by Bob, should fail)
Transfer rejected: 0xAlice does not own Token #2 (owned by 0xBob).

Checking owner of Token #999 (never minted, should fail)
Lookup rejected: Token #999 does not exist.
```

## Where This Could Go Next

- A `transaction history` per token, so its full ownership chain is traceable, not just its current state
- `approve()` / `transferFrom()`, to support delegated transfers (e.g. a marketplace moving a token on the owner's behalf)
- Metadata validation, so a `tokenURI` is checked against an expected schema before being accepted at mint time

---

*Built for Project 4 of the DecodeLabs Industrial Training Kit (Batch 2026) the NFT Mastery Phase*
