# Pactum

**Programmable USDC escrow, marketplace, and dispute-resolution protocol on Solana.**

Pactum enables marketplaces, service providers, clients, and autonomous agents to execute trust-minimized agreements using USDC in PDA-controlled escrow vaults. It combines Solana Attestation Service (SAS) identity, on-chain reputation, milestone and date-range agreements, and a three-tier dispute engine (P2P negotiation, VRF-selected decentralized jury with commit-reveal voting, and integrator fallback).

---

## Why Pactum Exists & What It Solves

Digital and physical service agreements between strangers—freight logistics, short-term rentals, freelance deliverables, or autonomous agent commerce—still force participants into a broken trade-off: **pay high fees to opaque centralized intermediaries** that hold custody of funds, or **absorb counterparty risk** (non-payment, ghosting, or arbitrary chargebacks).

Pactum replaces discretionary middlemen with verifiable on-chain rules:

| Problem | How Pactum Solves It |
| :--- | :--- |
| **Custodial & counterparty risk** | Funds and bilateral performance bonds are locked in program-controlled Solana PDA vaults in USDC—no platform or operator can freeze or divert funds arbitrarily. |
| **Biased or slow dispute handling** | Three-tier resolution: P2P negotiation with on-chain evidence first, VRF-selected 5-juror commit-reveal voting (with slashing for outliers), and optional integrator fallback. |
| **Siloed & unverified reputation** | Roles (`Client`, `Provider`, `Judge`, `Integrator`) build portable on-chain track records backed by privacy-preserving **Solana Attestation Service (SAS)** identity. |
| **Rigid escrow models** | Supports both milestone-based deliverables (`Fixed`) and calendar-based bookings (`DateRange` with on-chain occupancy bitmasks) from the same protocol. |

---

## Project Index

| Repository / Path | Stack | Responsibility | Docs |
| :--- | :--- | :--- | :--- |
| [`pactum-contracts/`](./pactum-contracts) | Rust, Anchor `1.0.2`, LiteSVM, Codama | Five cooperative Solana programs and generated TypeScript SDKs (`@GestLabs2-0/pactum-*`) | [Contracts README](./pactum-contracts/README.md) · [Architecture](./pactum-contracts/docs/README.md) |
| [`pactum-backend/`](./pactum-backend) | NestJS, Fastify, TypeORM, PostgreSQL, Privy | On-chain event indexer, REST API (`/api/v1.0`), dispute chat, and user/marketplace/agreement services | [Backend Architecture](./pactum-backend/docs/ARCHITECTURE-PLAN.md) · [API Endpoints](./pactum-backend/docs/API-ENDPOINTS.md) |
| [`pactum-web/`](./pactum-web) | Next.js `16`, React `19`, Privy, `@solana/kit` | Web application, marketplace explorer, agreement/dispute workspace, and protocol console | [Web API Docs](./pactum-web/docs/api.md) |

---

## What Pactum Does

1. **Configurable Marketplaces & Roles**
   Operators (`Integrator`) launch marketplaces with custom fees, integrator policies (`Permissionless` or `KycedAllowlist`), and dispute modes (`DecentralizedJury`, `IntegratorOnly`, or `Hybrid`). Participants register `Client`, `Provider`, `Judge`, or `Integrator` profiles with optional **Solana Attestation Service (SAS)** identity verification and on-chain reputation tracking.

2. **Two Agreement Models in USDC Escrow**
   - **Milestone Agreements (`Fixed`):** Funds, provider/client bonds, and jury fees are locked in PDA vaults and released per approved milestone with verifiable deliverable hashes.
   - **Date-Range Reservations (`DateRange`):** Built for rentals, logistics, and time-bound bookings using per-month occupancy bitmasks (`BookingDays`), check-in/completion lifecycle, and automated settlement.

3. **Three-Tier Dispute Resolution**
   - **P2P Negotiation:** Parties open a dispute, link evidence, and can settle directly without external arbitration.
   - **VRF Decentralized Jury:** On escalation, VRF selects 5 staked `Judge` jurors into a `JuryBoard`. Jurors vote via **commit-reveal**; consensus jurors are rewarded and outliers are slashed via `pactum-treasury`.
   - **Integrator Fallback (`IntegratorOnly` / `Hybrid`):** If a marketplace uses `IntegratorOnly` or a `Hybrid` jury cannot form, the marketplace integrator resolves the dispute and any unused `jury_fee` is refunded.

---

## Contract Addresses (Solana Devnet)

All five programs coordinate via Cross-Program Invocation (CPI) and are deployed on **Solana Devnet**:

| Program | Address (Devnet) | Role | Explorer |
| :--- | :--- | :--- | :--- |
| `pactum_config` | `GWvCWTytpdnL9TsjXwZkcamFyBQPYVWkduCAC4N11PrV` | Global configuration, platform fee vault, CPI allowlist | [View on Explorer](https://explorer.solana.com/address/9ESE5Ztpr8zWbLyXCyiB5QqcjxHghotT8zqJxD2S3zaT?cluster=devnet) |
| `pactum_core` | `9g8fxn9YCSq4C4czHpCwn5PNpYmwEXCDN9h8qBehpQrW` | Marketplaces, offers, profiles, SAS identity, reputation | [View on Explorer](https://explorer.solana.com/address/2u1JrVasLvuGR5s3n84p5yaitHU2PGa8VjWZ7P2Eescm?cluster=devnet) |
| `pactum_escrow` | `D3iJUBsdPpBAfVcXEXyZVXuGaCsdsAQ3rLUMhMQfGrPw` | Milestone & date-range agreements, USDC vaults, bonds | [View on Explorer](https://explorer.solana.com/address/68ipZiXiUhsaSYSqEM3619vXgKy5CqFmNE6rYzxrXu6a?cluster=devnet) |
| `pactum_disputes` | `4W4YXjnDxL3XThzPSimX629hrp2BLDpGH2DcFqRhrfne` | P2P settlement, VRF jury commit-reveal, integrator fallback | [View on Explorer](https://explorer.solana.com/address/8vgDvWkdqhpGBPAczpmZ3DJahVgNN36soRnyw6MbfMCJ?cluster=devnet) |
| `pactum_treasury` | `GCwpuc9nmJBCFPcVadRwcUMYSnBVZkbBfz1jhSAn1nov` | Continuous `Judge` USDC staking vaults and CPI slashing | [View on Explorer](https://explorer.solana.com/address/HV16vUTaZ78bJP1CyH5KDWyx8NqS1MYSGdPkRsMcnSuY?cluster=devnet) |

- **Devnet USDC Mint:** `4zMMC9srt5Ri5X14GAgXhaHii3GnPAEERYPJgZJDncDU`

---

## Quick Start

1. **Clone with submodules:**
   ```bash
   git clone --recurse-submodules https://github.com/GestLabs2-0/pactum.git
   cd pactum
   ```

2. **Contracts & SDKs:** See [`pactum-contracts/README.md`](./pactum-contracts/README.md) to build the Anchor programs, run LiteSVM tests, and regenerate the `@GestLabs2-0/pactum-*` Codama TypeScript packages.

3. **Backend:** Configure `pactum-backend/.env`, start PostgreSQL via Docker Compose (`pnpm run docker:up`), run migrations, and start the NestJS API (`pnpm run start:dev`).

4. **Web App:** Configure `pactum-web/.env` (Privy App ID, API URL, Solana Devnet RPC, and USDC Mint) and run `pnpm dev` inside `pactum-web/`.
