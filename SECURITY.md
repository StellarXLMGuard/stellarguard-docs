# Security

## Non-Custodial Architecture

PayLink never holds private keys or user funds. The API server cannot initiate transfers, withdraw contract balances, or alter invoice state without a valid signed Stellar transaction from the authorized party (merchant or buyer). The Soroban smart contract is the sole authority over invoice state transitions and escrow fund movement.

**Key principle:** The API is a coordinator, not a custodian. Even if the API server is compromised, an attacker cannot drain escrowed funds without the merchant's or buyer's Stellar secret key.

## Contract Authorization

Every state-mutating contract method enforces caller authorization at the Soroban host level:

| Operation | Who Must Sign |
|---|---|
| Create invoice | The merchant |
| Pay invoice | The buyer (payer) |
| Fulfill escrow | The merchant |
| Refund escrow | The merchant |
| Cancel invoice | The merchant |
| Expire invoice | Anyone (time-gated by `expires_at`) |
| Modify asset allowlist | The admin |

The contract uses `env.current_call_address()` to identify the invoker and `env.authorize_as_current_contract()` when moving escrowed funds. No method accepts a raw `Address` parameter without verifying it matches the signer.

## Asset Allowlist

Invoices can only be denominated in assets explicitly enabled by the contract admin. This prevents:

- Invoices in unrecognized or malicious tokens.
- Social-engineering attacks where a buyer is tricked into approving a token spend on a counterfeit asset.

The admin (`set_asset_enabled`) is the only role that can modify the allowlist. This key should be held in a multi-sig or hardware wallet on mainnet.

## Webhook Signing

All webhook payloads are signed with HMAC-SHA256 using a per-merchant signing secret:

```
X-PayLink-Signature: t={unix_timestamp},v1={hex_hmac}
```

The signed payload is `{timestamp}.{request_body}`. Merchants must:

1. Reject payloads with a timestamp older than 5 minutes (replay protection).
2. Compute the expected HMAC with their shared secret.
3. Compare in constant time — do not use naive string equality.

The webhook service never exposes the signing secret in logs or error messages. Secrets are stored encrypted at rest.

## TTL Management

Soroban persistent storage entries have a TTL (time to live). If an entry expires, the data is lost and the contract cannot access it. PayLink addresses this with:

- **State archival:** The indexer stores a full off-chain copy of every invoice in PostgreSQL. Even if a contract entry's TTL lapses, the invoice history is preserved off-chain.
- **TTL extension:** The contract extends the TTL of an invoice entry on every state transition (`pay`, `fulfill`, `refund`, `cancel`, `expire`). For long-lived invoices that never transition, the API periodically calls a `bump_invoice` helper.
- **Monitoring:** The indexer emits a log warning when any invoice entry's remaining TTL drops below 30 days (~500,000 ledgers).

## Wallet Security for Merchants

- **Use a dedicated merchant wallet** separate from personal holdings. This limits exposure if the signing device is compromised.
- **Hardware wallets and multi-sig** are recommended for mainnet. The merchant address that signs `create_invoice`, `fulfill_invoice`, and `refund_invoice` controls revenue.
- **Freighter and xBull** are supported for development and testing. For production, consider a hardware wallet integrated via the Stellar Wallet Standard.
- **Never share your secret key** with the API or any third party. The API only requests transaction signatures; the secret key stays in your wallet extension or hardware device.

## API Server Hardening

- **JWT secrets** must be at least 256 bits of entropy, generated with a CSPRNG, and rotated on a schedule.
- **Rate limiting** prevents brute-force attacks on challenge/verify endpoints.
- **HTTPS only** in production. The API terminates TLS and rejects plain HTTP connections.
- **Environment variables** for secrets — never hard-code keys, secrets, or RPC URLs in source code.
- **CORS** is restricted to `https://paylink.stellar` and localhost origins in development.

## Dependency and Supply Chain

- All Rust contract dependencies are pinned to exact versions in `Cargo.lock`.
- Node.js dependencies are pinned via `pnpm-lock.yaml`.
- Contracts are built deterministically — the same source and toolchain produce the same WASM hash.
- Dependency updates are audited through Dependabot and reviewed before merging.

## Reporting Vulnerabilities

If you discover a security vulnerability, please do not open a public issue. Email `security@paylink.stellar` with a detailed description. We aim to acknowledge reports within 48 hours and provide a patch timeline within 5 business days.

PayLink follows a coordinated disclosure process. We will credit researchers who report valid vulnerabilities (with permission).
