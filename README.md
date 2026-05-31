# Goalpump ($GOALPUMP)

<div align="center">
  <h1>Goalpump</h1>
  <p><strong>Pull a legend. Seal the glory.</strong></p>
  <p><i>A fair-launch Solana utility token where every 100,000 $GOAL trade pulls a sealed pixel footballer capsule from the Vault. Sell, and it recirculates forever.</i></p>

  [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
  [![Platform: Solana](https://img.shields.io/badge/Platform-Solana-blue.svg)](https://solana.com)
  [![Status: Mainnet](https://img.shields.io/badge/Status-Mainnet-green.svg)]()
</div>

---

## 🎯 What is Goalpump?

Memecoins are flat; holding is passive. NFT collections die when their supply caps out. **Goalpump fixes both** by merging a Pump.fun fair-launch token with a dynamic cNFT Vault.

When your wallet balance crosses a **100,000 `$GOAL` threshold**, our Listener infrastructure instantly pulls a random, AI-generated World Cup 2026 pixel footballer capsule from the Vault and sends it to your wallet. If you sell below the threshold, the capsule is taken back to the Vault.

> **Zero burns. 100% recirculation.**

---

## ⚙️ Core Mechanics

| Mechanic | Description |
|----------|-------------|
| **Threshold Limit** | 100,000 $GOAL (exactly 0.01% of the 1B supply) |
| **Max Capsules** | Fixed at 10,000 forever (1B ÷ 100k = 10k) |
| **Recirculation** | Selling below threshold returns cNFT to the Vault pool |
| **Rarity Tiers** | Common (5k) → Uncommon (2.9k) → Rare (1.4k) → Epic (500) → Mythic (150) → Legendary (50) |
| **VRF Randomness** | Verifiable random functions select capsules based on remaining odds |

---

## 🏗️ Architecture

```text
┌─────────────────────────────────────────────────────────────────┐
│              SYSTEM OVERVIEW                                    │
│                                                                  │
│   ┌─────────────┐     trade events     ┌──────────────────┐     │
│   │  pump.fun   │ ───────────────────▶ │  Listener (Node) │     │
│   │  / Jupiter  │                      │  webhook ingest  │     │
│   └─────────────┘                      └────────┬─────────┘     │
│                                                 │               │
│                          balance threshold check│               │
│                                                 ▼               │
│   ┌─────────────┐   pull/return cNFT    ┌──────────────────┐     │
│   │   Vault     │ ◀──────────────────── │  Vault Service   │     │
│   │  program    │ ──────────────────▶   │  + VRF randomness│     │
│   └─────────────┘                      └────────┬─────────┘     │
│         │ holds 10,000 cNFTs                     │               │
│         ▼                                        ▼               │
│   ┌─────────────┐                       ┌──────────────────┐     │
│   │ Bubblegum   │                       │  Frontend (React)│     │
│   │ merkle tree │                       │  cabinet + odds  │     │
│   └─────────────┘                       └──────────────────┘     │
└─────────────────────────────────────────────────────────────────┘
```

---

## 🛠️ Tech Stack

| Component | Technology |
|-----------|------------|
| **Chain** | Solana Mainnet |
| **NFT Standard** | cNFT via Metaplex Bubblegum |
| **Token Launch** | Pump.fun Bonding Curve |
| **Listener** | Node.js Webhook Ingest (RPC Events) |
| **Storage** | IPFS Pinning (Images & Metadata) |
| **Randomness** | VRF (Verifiable Random Function) |

---

## 🗺️ Roadmap

- **Phase 1** — Genesis AI Art generation, Vault smart contract deployment, Pump.fun fair launch
- **Phase 2** — Telegram Mini App integration (Cabinet viewing inside TG)
- **Phase 3** — Nation Squad leaderboards and seasonal drops (Copa, Euro)

---

## 📁 Repositories

| Repo | Description |
|------|-------------|
| [`goalpump-core`](https://github.com/goalpump/goalpump-core) | Vault architecture & Listener service |
| [`goalpump-api`](https://github.com/goalpump/goalpump-api) | Backend API & Vault service logic |
| [`goalpump-docs`](https://github.com/goalpump/goalpump-docs) | Documentation & whitepaper |

---

<div align="center">
  <sub>⚠️ Disclaimer: Goalpump is a utility meme project. $GOAL has no intrinsic financial value. Do your own research.</sub>
</div>
