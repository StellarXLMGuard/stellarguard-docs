# ADR-001: Choose Stellar Soroban as the Smart Contract Platform

**Status:** Accepted
**Date:** 2024-11-15
**Authors:** paylink-core

## Context

PayLink requires an on-chain invoicing protocol where merchants create invoices, buyers pay with Stellar assets, and state transitions are trustlessly enforced. The smart contract platform must:

1. Support native Stellar asset transfers (XLM and SEP-41 tokens) within contract logic.
2. Provide native account-based authorization so invoices are signed by the merchant's Stellar key.
3. Emit structured events that an off-chain indexer can reliably ingest.
4. Have predictable, low fees suitable for micro-invoices.
5. Be production-ready on Stellar mainnet.

We evaluated three options:

- **Stellar Soroban** — Rust-based smart contract VM on Stellar, natively integrated with Stellar Core.
- **EVM-compatible sidechain** (e.g., a Stellar-anchored L2) — would require a token bridge and add complexity.
- **Purely off-chain** — no on-chain contract, relying on the API server to adjudicate payment. Rejected immediately for lack of trustlessness.

## Decision

We selected **Stellar Soroban** as the sole smart contract platform for PayLink. The contract is written in Rust using `soroban-sdk` and deployed directly to Stellar (testnet and pubnet).

## Consequences

### Positive

- **Native asset support.** Soroban contracts interact with Stellar Asset Contracts (SEP-41) and XLM directly. No token wrapping or bridge is required for USDC, XLM, or any other Stellar-native asset.
- **Account-based authorization.** `require_auth` integrates with Stellar's Ed25519 keypairs. Merchants sign invoice creation, fulfillment, and refund transactions with their existing Stellar wallets (Freighter, xBull, hardware wallets).
- **Low, predictable fees.** Soroban fees are metered per instruction and storage write. Invoicing operations are lightweight (single-entry persistent writes), keeping costs in the sub-cent range.
- **Mature event system.** Soroban emits structured contract events accessible via `getEvents` RPC, enabling reliable indexer ingestion without log parsing.
- **Ecosystem alignment.** PayLink's target users are Stellar-native merchants and wallets. Deploying on Soroban means zero onboarding friction — users and merchants use their existing Stellar accounts and assets.

### Negative

- **TTL management overhead.** Soroban persistent entries expire unless TTL is extended. We mitigate this by bumping TTL on every state transition and running periodic archival bumps for long-lived invoices.
- **Young ecosystem.** Soroban mainnet launched in 2024. Some tooling (debuggers, block explorers) is less mature than EVM equivalents, though improving rapidly.
- **Single-chain.** PayLink is Stellar-only. Cross-chain invoices (e.g., accepting ETH or SOL) are not possible without external bridges, which are out of scope for v1.

### Neutral

- **Rust requirement.** Contract developers must know Rust. This is a neutral trade-off: Rust provides memory safety and a strong type system but has a steeper learning curve than Solidity.
- **No upgrade proxy.** Soroban contracts are immutable once deployed. We accept this: version upgrades require deploying a new contract instance and migrating state. This is manageable with the indexer maintaining off-chain state.

## Alternatives Considered

### EVM-Compatible Sidechain

**Rejected** because it requires a two-way token bridge between Stellar and the sidechain, introducing trust assumptions, latency, and additional fee layers. It also fragments the user experience — merchants would need both a Stellar account and an EVM wallet.

### Purely Off-Chain

**Rejected** because it places the API server as the sole authority over payment verification and escrow. This contradicts PayLink's non-custodial design goal. A compromised API could mark unpaid invoices as paid or redirect escrowed funds.

### Other L1s (Solana, NEAR)

**Rejected** because PayLink's core use case is Stellar-native payments. Cross-chain deployments would dilute focus and require maintaining separate contract codebases. Stellar Soroban keeps the entire stack within one ecosystem.
