# CarbonYield

> Forestry-backed carbon credits with paired yield tokens — funding Irish
> native woodland that's held in public trust, while letting funders earn
> the annual government forestry premium.

This repo contains everything needed to run the platform end-to-end:

```
carbonyield.io/
├── programs/                      # Solana / Anchor programs (Rust)
│   ├── carbonyield-core/          # Project registry, paired mint, retirement
│   ├── yield-distributor/         # Per-project annual grant distribution
│   └── dex/                       # P2P limit-order book for yield tokens
├── frontend/                      # Next.js 14 + Tailwind
│   ├── app/
│   │   ├── page.tsx               # Homepage + platform metrics
│   │   ├── projects/page.tsx      # Funding pools (filterable)
│   │   ├── projects/[id]/page.tsx # Project detail + purchase
│   │   ├── retire/page.tsx        # On-chain credit retirement
│   │   ├── exchange/page.tsx      # Orderbook DEX UI
│   │   └── map/page.tsx           # MRV map (Leaflet)
│   ├── components/
│   └── lib/
│       ├── idl/                   # Anchor IDLs
│       ├── pdas.ts                # PDA helpers
│       ├── anchor.ts              # Program hooks
│       └── projects.ts            # Seed data + helpers
├── tests/                         # Anchor mocha tests
├── migrations/deploy.ts           # Platform bootstrap
├── Anchor.toml                    # Program ids + cluster config
└── Cargo.toml                     # Rust workspace
```

---

## Architecture

### On-chain
1. **`carbonyield_core`** is the heart of the platform. It maintains a
   `Platform` PDA (admin, treasury, payment mint, fee), a `Project` PDA per
   forestry initiative, and **two SPL mints per project**: a *carbon credit*
   mint (1 token = 1 t CO₂e, decimals 0) and a *yield token* mint that
   entitles its holder to a pro-rata share of grant payouts. A funder pays
   USDC and atomically receives both tokens. Retirement burns the carbon
   token and writes an immutable `Retirement` PDA — yield tokens are
   untouched.

2. **`yield_distributor`** holds a `Pool` per project. Each year, the admin
   funds an `Epoch` (snapshotting the yield-mint supply at that moment),
   and any holder claims `balance × epoch_amount / snapshot_supply` USDC.
   Double-claims are prevented by a `ClaimRecord` PDA.

3. **`dex`** is a minimal limit-order book per `(yield_mint, USDC)` pair.
   Makers escrow into vaults; takers match against open orders; cancellers
   reclaim. PDA-owned vaults sign payouts.

### Off-chain (legal layer — described, not encoded)
At planting, each forest is conveyed via a deed of trust to a public
charitable trust whose beneficiaries are the people of Ireland. The deed is
hashed and stored at the project's `uri`. The on-chain layer is purely
financial — it cannot transfer the land back.

---

## Quick start

### 1. Install prerequisites

- Rust 1.79+ (`rustup default stable`)
- Solana CLI 1.18+ (`sh -c "$(curl -sSfL https://release.solana.com/stable/install)"`)
- Anchor 0.30.1 (`avm install 0.30.1 && avm use 0.30.1`)
- Node 20+ and Yarn (or pnpm/npm)

### 2. Build & deploy the programs (devnet)

```bash
solana config set --url devnet
solana airdrop 5

cd carbonyield.io
anchor build
anchor deploy
anchor migrate            # initialises the Platform PDA
```

Copy the program IDs that `anchor deploy` prints into:
- `Anchor.toml` (under `[programs.devnet]`)
- the `declare_id!(...)` calls inside each `programs/*/src/lib.rs`
- `frontend/lib/config.ts`

Then re-build:

```bash
anchor build
```

### 3. Run the frontend

```bash
cd frontend
yarn install
cp .env.example .env.local
# edit .env.local if you want a custom RPC (Helius/Triton recommended)
yarn dev
```

Open <http://localhost:3000>.

---

## Program IDs (placeholder — regenerate before deploy)

| Program            | ID                                              |
| ------------------ | ----------------------------------------------- |
| carbonyield_core   | `CYC1dRgRkF6kVRpHsB9aL3eYhGv6gJYZJrWqkxnvUNXa`  |
| yield_distributor  | `YDi5tGN9wG5W4zo4n5PVrJxLkZuZ5Ld6Q2TchGkXc4Yp`  |
| dex                | `DEX9k7gqVqLLrJ8RVj7nPqZuS1WjN2gK5pFrWcXh8YjB`  |

Run `solana-keygen new -o target/deploy/<program>-keypair.json` for each
program before the first `anchor deploy`, and `anchor keys sync`.

---

## Roadmap (out of scope for this MVP)

- Multi-sig admin → DAO governance handover
- Off-chain MRV oracle posting NDVI / canopy cover deltas
- Cross-chain bridge for the carbon credit (CCIP / Wormhole)
- Compliance integration (Verra / ICVCM) batched retirement export
- ZK-proof attestations for premium payments from DAFM systems

---

## License

Apache-2.0 (default — change before production).
