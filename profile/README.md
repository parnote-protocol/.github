# PARNOTE

**Non-custodial cross-chain atomic swaps across 9 native networks, with optional `0%`-fee shielded pools.**

> Execute or Refund. No token. No admin keys. No bridge. No custodian.

---

## Protocol Overview

Parnote settles directly between native assets with two minimal audited codebases (Solana and shared deterministic `CREATE2` EVM bytecode) and two universal key-handover adapters (`secp256k1` and `Ed25519` Witness-Comb):

- **9 native networks, 39 direct atomic swap pairs:** Ethereum L1 (`ETH`, `LUSD`), Solana (`SOL`), Base (`ETH`), Arbitrum One (`ETH`), BNB Smart Chain (`BNB`), Bitcoin (`BTC`), Litecoin (`LTC`), Monero (`XMR`), and Zephyr (`ZSD`).
- **Native shielded pools (`0%` fee):** Immutable BN254 Groth16 `2-in-2-out` pools on Solana and the Ethereum-style networks. Official client, SDK, and maker software enforce always-on local **Association Set Proofs (ASP)** on the user's machine with zero telemetry, server calls, or identity checks.
- **PEX (Parnote Exchange):** No central directory, no central price oracle, no website backend to seize. Independent makers publish signed quotes over Tor v3 `.onion` services, anchored by a small `0%`-fee, `100%` refundable on-chain anti-Sybil bond.
- **Flat protocol fees:** Shielded pools `0%`, maker bonds `0%`, refunds and cancellations `0%`, settled atomic swaps `0.05%` (`5 bps`) per escrow leg paid by the taker on top of the maker's quote. Makers keep `100%` of their spread.

---

## Documents and Verification

Published on **[parnote.org](https://parnote.org)** (signed PDFs + `.pdf.asc` detached signatures):

- **Manifesto:** *A Letter on Private Settlement Without Intermediaries*
- **In Plain English:** *A plain-language guide to swapping digital money privately without a middleman*
- **Technical Evidence:** Static and symbolic checks, fuzzing campaigns, and live public testnet transaction ledger

```text
PGP (Ed25519): 31DA 39AB 43E0 CA67 F1F3 A661 BA2A FF22 DF8A 4A13
```

---

## Repositories

| Repository | Purpose |
| :--- | :--- |
| **[`parnote`](https://github.com/parnote-protocol/parnote)** | Core on-chain settlement contracts (Solana & EVM), ZK circuits, verification harnesses, and protocol specs |
| **[`parnote-site`](https://github.com/parnote-protocol/parnote-site)** | Static website for [parnote.org](https://parnote.org) (zero backend, zero analytics, strict CSP) |
| **[`llamacage`](https://github.com/parnote-protocol/llamacage)** | Sandboxed embedded `llama.cpp` + `llguidance` Rust inference engine for the local assistant in Parnote Exchange |
| **[`skills`](https://github.com/parnote-protocol/skills)** | Official Agent Skills for Parnote Protocol (`agentskills.io`) |

---

## Where We Stand

- **Done:** Core on-chain contracts built, verified, audited, and end-to-end tested across all 9 networks.
- **Next:** **PEX** software -- the desktop client for takers and the Tor v3 maker daemon.
- **Then:** Public stagenet across all 39 pairs.
- **Target:** Mainnet in early 2027.
