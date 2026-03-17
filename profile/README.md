# Nectar Network

**Multi-operator keeper infrastructure for Blend Protocol on Stellar Soroban.**

Nectar Network coordinates independent liquidation keepers to protect Blend lending pools from bad debt — replacing fragile single-bot setups with resilient, multi-operator infrastructure.

[![Live Demo](https://img.shields.io/badge/Live-nectarnetwork.fun-00c853?style=flat-square)](https://nectarnetwork.fun)
[![Stellar](https://img.shields.io/badge/Built_on-Soroban-7B61FF?style=flat-square)](https://soroban.stellar.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)](LICENSE)

---

## The Problem

On February 22, 2026, an oracle manipulation attack on the USTRY/XLM pair drained **$10.8M** from Blend Protocol. Only **2 pre-positioned bots** captured the majority of 60 liquidation fills — exposing a critical weakness: Blend's liquidation infrastructure relies on single-operator bots with no redundancy or coordination.

## The Solution

Nectar Network introduces **multi-operator keeper coordination** for Blend:

- **KeeperRegistry** — on-chain registry where operators self-register and are discoverable
- **Independent Keepers** — multiple keeper instances race to detect and fill liquidations
- **NectarVault** — shared USDC vault where depositors earn yield from liquidation profits
- **Graceful Contention** — when two keepers race for the same fill, the loser handles "already filled" cleanly

---

## Architecture

```
┌─────────────────────────────────────────────────────┐
│                    Stellar Testnet                   │
│                                                     │
│  ┌──────────────┐  ┌────────────┐  ┌─────────────┐ │
│  │ KeeperRegistry│  │ Blend Pool │  │ Mock Oracle │ │
│  └──────┬───────┘  └─────┬──────┘  └──────┬──────┘ │
│         │                │                 │        │
│  ┌──────┴────────────────┴─────────────────┘        │
│  │                                                  │
│  │  ┌─────────────┐                                 │
│  │  │ NectarVault │  ← depositors earn yield        │
│  │  └──────┬──────┘                                 │
│  │         │                                        │
└──┼─────────┼────────────────────────────────────────┘
   │         │
   │    draw / return
   │         │
┌──┴─────────┴────────────────────────────────────────┐
│              Off-Chain Keepers                       │
│                                                     │
│  ┌──────────────┐        ┌──────────────┐           │
│  │ keeper-alpha │ ◄─race─► keeper-beta  │           │
│  │  (Render)    │        │  (Render)    │           │
│  └──────────────┘        └──────────────┘           │
│         ↓                        ↓                  │
│    Poll positions → Detect HF < 1.0 → Fill auction  │
└─────────────────────────────────────────────────────┘
```

---

## Repository

| Component | Language | Description |
|-----------|----------|-------------|
| [`contracts/keeper-registry`](https://github.com/Nectar-Network/nectar-poc/tree/main/contracts/keeper-registry) | Rust / Soroban | On-chain operator registry with admin pause controls |
| [`contracts/nectar-vault`](https://github.com/Nectar-Network/nectar-poc/tree/main/contracts/nectar-vault) | Rust / Soroban | USDC deposit vault — share-based accounting, profit distribution |
| [`keeper/`](https://github.com/Nectar-Network/nectar-poc/tree/main/keeper) | Go | Off-chain keeper binary — Blend monitoring, auction filling, HTTP API |
| [`frontend/`](https://github.com/Nectar-Network/nectar-poc/tree/main/frontend) | Next.js / TypeScript | Live dashboard with SSE log streaming, vault deposit UI |
| [`scripts/`](https://github.com/Nectar-Network/nectar-poc/tree/main/scripts) | Bash / TypeScript | Deploy, register, seed, and test end-to-end |

---

## Live Services

| Service | URL |
|---------|-----|
| **Website & Dashboard** | [nectarnetwork.fun](https://nectarnetwork.fun) |
| **Keeper Alpha API** | [nectar-keeper-i7x3.onrender.com](https://nectar-keeper-i7x3.onrender.com/healthz) |
| **Keeper Beta API** | [nectar-keeper-beta.onrender.com](https://nectar-keeper-beta.onrender.com/healthz) |

---

## Deployed Contracts (Testnet)

| Contract | Address | Explorer |
|----------|---------|----------|
| **KeeperRegistry** | `CAWT5HBM...YUKOUB` | [View on Stellar Expert](https://stellar.expert/explorer/testnet/contract/CAWT5HBM25OKGOMJHPFCXWXDWZ7FF436WXRKROTY2VW642FSKLYUKOUB) |
| **NectarVault** | `CCXDLRE3...MHJ4U4` | [View on Stellar Expert](https://stellar.expert/explorer/testnet/contract/CCXDLRE3IV5225LE3Z776KFB2VWD2MTXOJHAUKFA5RPYDJVOWCMHJ4U4) |
| **Blend Pool** | `CCEBVDYM...Q44HGF` | [View on Stellar Expert](https://stellar.expert/explorer/testnet/contract/CCEBVDYM32YNYCVNRXQKDFFPISJJCV557CDZEIRBEE4NCV4KHPQ44HGF) |

---

## How It Works

### Keeper Loop (every 10s)

1. **Load** Blend pool state and reserve configurations
2. **Poll** borrower positions from on-chain events
3. **Calculate** health factors for each position
4. **Detect** underwater positions (health factor < 1.0)
5. **Create** liquidation auction if none exists
6. **Fill** auction when profitable (configurable min profit ratio)
7. **Return** proceeds to vault — depositors earn yield

### Vault Flow

1. Depositors deposit USDC → receive proportional shares
2. Keepers `draw()` USDC from vault for auction execution
3. Keepers `return_proceeds()` with USDC + profit after fill
4. Depositors `withdraw()` shares for USDC + accumulated profit

---

## Quick Start

### Prerequisites

- Rust + `wasm32-unknown-unknown` target
- Go 1.24+
- Node.js 20+
- Stellar CLI (`stellar`)

### Run Locally

```bash
# Clone
git clone https://github.com/Nectar-Network/nectar-poc.git
cd nectar-poc

# Build contracts
cargo build --release --target wasm32-unknown-unknown

# Run tests
cargo test -p keeper-registry   # 9 tests
cargo test -p nectar-vault      # 7 tests

# Start with Docker Compose
cp .env.example .env
# Fill in KEEPER_SECRET values
docker compose up
```

Services start at:
- **Frontend**: http://localhost:3000
- **Keeper Alpha**: http://localhost:8080
- **Keeper Beta**: http://localhost:8081

### Deploy to Testnet

```bash
npm run deploy        # Deploy contracts
npm run register      # Register both keepers
npm run trigger       # Trigger a test liquidation
```

---

## API Endpoints

Each keeper exposes:

| Endpoint | Description |
|----------|-------------|
| `GET /healthz` | Health check |
| `GET /api/state` | Keeper status, positions, vault state |
| `GET /api/performance` | Depositor data, keeper stats, liquidation history |
| `GET /api/events` | SSE stream — real-time log events |

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| Smart Contracts | Rust, Soroban SDK 22.0.0 |
| Keeper | Go 1.24, Stellar Go SDK |
| Frontend | Next.js 14, React 18, Tailwind CSS, Freighter Wallet |
| Deployment | Docker, Render (keepers), Vercel (frontend) |
| Network | Stellar Testnet / Soroban |

---

## License

MIT

---

<p align="center">
  Built by <strong>29projects Lab</strong><br/>
  <a href="https://nectarnetwork.fun">nectarnetwork.fun</a>
</p>
