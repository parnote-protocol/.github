# PARNOTE

**Non-custodial atomic swaps across 9 native networks, with optional shielded pools.**

> Execute or Refund. No token. No admin keys. No bridge.

---

## Protocol

Native assets settle against native assets. Two minimal, verified codebases (Solana, and shared `CREATE2` EVM bytecode) and two key-handover adapters (`secp256k1` and `Ed25519`) cover every network.

- **9 networks, 39 pairs:** Ethereum L1 (`ETH`, `LUSD`), Solana (`SOL`), Base (`ETH`), Arbitrum One (`ETH`), BNB Smart Chain (`BNB`), Bitcoin (`BTC`), Litecoin (`LTC`), Monero (`XMR`), Zephyr (`ZSD`).
- **Shielded pools:** Immutable Groth16 `2-in-2-out` pools on Solana and EVM. Association Set Proofs (ASP) always run locally: no telemetry, no server calls, no identity checks.
- **Parnote Exchange (PEX):** No central directory, no price oracle, no backend to seize. Makers publish signed quotes over Tor v3 `.onion` services, backed by a small, fully refundable anti-Sybil bond.
- **Fees:** `0.05%` per escrow leg on settled swaps, paid by the taker on top of the maker's quote. Pools, bonds, refunds, and cancellations cost `0%`. Makers keep their entire spread.

---

## Documents

Signed PDFs with detached `.pdf.asc` signatures on **[parnote.org](https://parnote.org)**:

- **Manifesto:** why and how
- **In Plain English:** the non-technical guide
- **Technical Evidence:** static and symbolic checks, fuzzing, and the public testnet transaction ledger

```text
PGP: 4EEE FC62 1BFC 8E5E A6A7 B8A8 B13E 9086 F3E3 7DA3
```

---

## Repositories

| Repository | Purpose |
| :--- | :--- |
| **[`parnote`](https://github.com/parnote-protocol/parnote)** | Settlement contracts (Solana and EVM), ZK circuits, verification harnesses, and specs |
| **[`parnote-site`](https://github.com/parnote-protocol/parnote-site)** | Static [parnote.org](https://parnote.org): no backend, no analytics, strict CSP |
| **[`llamacage`](https://github.com/parnote-protocol/llamacage)** | Sandboxed `llama.cpp` + `llguidance` engine in Rust; the embedded local assistant engine for PEX |
| **[`skills`](https://github.com/parnote-protocol/skills)** | Official Agent Skills (`agentskills.io`) |

---

## Status

- **Done:** Contracts built, verified, and end-to-end tested on all 9 networks.
- **Next:** PEX software: the desktop app for takers and makers, and the standalone Tor v3 maker daemon.
- **Then:** Public stagenet across all 39 pairs.
- **Target:** Mainnet in early 2027.
