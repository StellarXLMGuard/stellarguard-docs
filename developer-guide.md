# Developer Guide

This guide covers setting up each PayLink repository for local development, running tests, and deploying to testnet.

## Prerequisites

Install these tools globally:

- **Rust** 1.74+ with `wasm32-unknown-unknown` target (`rustup target add wasm32-unknown-unknown`)
- **Stellar CLI** (`soroban`) — `cargo install --locked soroban-cli`
- **Node.js** 20 LTS
- **pnpm** (`npm install -g pnpm`)
- **Docker** and Docker Compose (for PostgreSQL and indexer)

## Repository Overview

```
paylink-docs/          # This repo — documentation
paylink-contracts/     # Soroban smart contracts (Rust)
paylink-api/           # NestJS REST API (TypeScript)
paylink-frontend/      # Merchant dashboard (Next.js)
paylink-checkout/      # Buyer checkout page (Next.js)
paylink-indexer/       # Soroban event indexer (Rust)
paylink-webhooks/      # Webhook delivery service (TypeScript)
```

## paylink-contracts

```bash
git clone git@github.com:PayLinkStellar/paylink-contracts.git
cd paylink-contracts
```

**Project structure:**

```
contracts/
  paylink/
    src/
      contract.rs    # Core contract logic
      invoice.rs     # Invoice struct and methods
      storage.rs     # Storage helpers
      event.rs       # Event emission helpers
      error.rs       # Error codes
      test.rs        # Unit tests
    Cargo.toml
```

**Local development:**

```bash
# Build
soroban contract build

# Run unit tests
cargo test

# Run integration tests against local ledger
soroban test
```

**Environment:**

Creates a `.env` file is not required; use `soroban` CLI arguments instead. For CI repeatability, configure:

```bash
export SOROBAN_RPC_URL=https://soroban-testnet.stellar.org
export SOROBAN_NETWORK_PASSPHRASE="Test SDF Network ; September 2015"
```

**Testnet deployment:**

```bash
soroban contract optimize --wasm target/wasm32-unknown-unknown/release/paylink.wasm
soroban contract install \
  --wasm target/wasm32-unknown-unknown/release/paylink.optimized.wasm \
  --source <admin-key> \
  --network testnet
soroban contract deploy \
  --wasm-hash <hash> \
  --source <admin-key> \
  --network testnet \
  -- initialize --admin <admin-address>
```

## paylink-api

```bash
git clone git@github.com:PayLinkStellar/paylink-api.git
cd paylink-api
pnpm install
```

**Project structure:**

```
src/
  auth/              # Challenge/verify auth flow
  invoices/          # Invoice CRUD, contract invocation
  webhooks/          # Webhook registration
  contract/          # Soroban RPC client wrapper
  config/            # Environment configuration
  middleware/         # Rate limiting, error handling
test/
  e2e/               # End-to-end API tests
```

**Environment variables (`.env`):**

```
SOROBAN_RPC_URL=https://soroban-testnet.stellar.org
SOROBAN_NETWORK_PASSPHRASE=Test SDF Network ; September 2015
CONTRACT_ID=C...
JWT_SECRET=<random-256-bit-key>
DATABASE_URL=postgresql://paylink:paylink@localhost:5432/paylink
WEBHOOK_SIGNING_SECRET=<random-256-bit-key>
PORT=3000
```

**Local development:**

```bash
# Start PostgreSQL
docker compose up -d postgres

# Run migrations
pnpm prisma migrate dev

# Start dev server
pnpm dev

# Run tests
pnpm test
pnpm test:e2e
```

## paylink-frontend (Merchant Dashboard)

```bash
git clone git@github.com:PayLinkStellar/paylink-frontend.git
cd paylink-frontend
pnpm install
```

**Project structure:**

```
src/
  app/               # Next.js App Router pages
  components/        # React components
  hooks/             # Wallet connection, API queries
  lib/               # Stellar SDK helpers, API client
  store/             # State management (Zustand)
```

**Environment variables (`.env.local`):**

```
NEXT_PUBLIC_API_URL=http://localhost:3000
NEXT_PUBLIC_STELLAR_NETWORK=testnet
NEXT_PUBLIC_CONTRACT_ID=C...
```

**Local development:**

```bash
pnpm dev            # Starts on http://localhost:3001
pnpm test           # Vitest unit tests
pnpm build          # Production build
```

## paylink-checkout (Buyer Checkout)

```bash
git clone git@github.com:PayLinkStellar/paylink-checkout.git
cd paylink-checkout
pnpm install
```

**Environment variables (`.env.local`):**

```
NEXT_PUBLIC_API_URL=http://localhost:3000
NEXT_PUBLIC_STELLAR_NETWORK=testnet
NEXT_PUBLIC_CONTRACT_ID=C...
NEXT_PUBLIC_CHECKOUT_URL=http://localhost:3002
```

**Local development:**

```bash
pnpm dev            # Starts on http://localhost:3002
pnpm test
```

## paylink-indexer

```bash
git clone git@github.com:PayLinkStellar/paylink-indexer.git
cd paylink-indexer
```

**Project structure:**

```
src/
  main.rs           # Entry point
  indexer.rs        # Ledger polling, event parsing
  db.rs             # PostgreSQL client
  events.rs         # Event type definitions
  config.rs         # Environment configuration
```

**Environment variables (`.env`):**

```
SOROBAN_RPC_URL=https://soroban-testnet.stellar.org
CONTRACT_ID=C...
DATABASE_URL=postgresql://paylink:paylink@localhost:5432/paylink
START_LEDGER=0
```

**Local development:**

```bash
cargo build
cargo run

# Tests
cargo test
```

The indexer polls Soroban RPC for contract events, starting from `START_LEDGER` (or the last processed ledger in the database). On first run it processes all historical events.

## paylink-webhooks

```bash
git clone git@github.com:PayLinkStellar/paylink-webhooks.git
cd paylink-webhooks
pnpm install
```

**Environment variables (`.env`):**

```
DATABASE_URL=postgresql://paylink:paylink@localhost:5432/paylink
WEBHOOK_SIGNING_SECRET=<shared-secret-with-api>
PORT=3003
```

**Local development:**

```bash
pnpm dev
pnpm test
```

The webhook service reads newly indexed invoice events, constructs signed payloads, and delivers them to merchant webhook URLs with retry logic.

## Running the Full Stack Locally

1. Start PostgreSQL:
   ```bash
   docker compose up -d postgres
   ```

2. Build the contract and deploy to your local Stellar network:
   ```bash
   soroban contract build --manifest-path ../paylink-contracts/contracts/paylink/Cargo.toml
   # Follow the deploy workflow above, targeting a local RPC
   ```

3. Start services in separate terminals:
   ```bash
   # Terminal 1 — API
   cd paylink-api && pnpm dev

   # Terminal 2 — Dashboard
   cd paylink-frontend && pnpm dev

   # Terminal 3 — Checkout
   cd paylink-checkout && pnpm dev

   # Terminal 4 — Indexer
   cd paylink-indexer && cargo run

   # Terminal 5 — Webhooks
   cd paylink-webhooks && pnpm dev
   ```

4. Open the dashboard at `http://localhost:3001` and the checkout at `http://localhost:3002`.

## Testnet Configuration

For testnet, update all `.env` files with:

```
SOROBAN_RPC_URL=https://soroban-testnet.stellar.org
SOROBAN_NETWORK_PASSPHRASE=Test SDF Network ; September 2015
```

And update `NEXT_PUBLIC_STELLAR_NETWORK=testnet` in the frontend and checkout projects.

Use a testnet-funded Stellar account (from [Laboratory friendbot](https://laboratory.stellar.org/#create-account)) as the admin and merchant accounts.
