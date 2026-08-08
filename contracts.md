# Contract Reference

The PayLink Soroban contract manages the full invoice lifecycle. It is deployed once per network (testnet, mainnet). The contract address serves as the canonical authority for all invoice state.

## Data Structures

### Invoice

```rust
struct Invoice {
    id: u64,
    merchant: Address,
    amount: i128,
    asset: Address,
    description: Bytes,
    memo: Bytes,
    checkout_url: Bytes,
    merchant_webhook: Bytes,
    created_at: u64,
    expires_at: u64,
    paid_at: u64,
    fulfilled_at: u64,
    state: InvoiceState,
    escrow_enabled: bool,
}
```

| Field | Type | Description |
|---|---|---|
| `id` | `u64` | Auto-incrementing invoice identifier. |
| `merchant` | `Address` | Stellar address of the merchant who owns the invoice. |
| `amount` | `i128` | Amount in the asset's smallest unit (stroops for XLM, token decimals for SAC). |
| `asset` | `Address` | Stellar Asset Contract address for the payment asset. |
| `description` | `Bytes` | Human-readable invoice description (max 256 bytes). |
| `memo` | `Bytes` | Optional memo (max 64 bytes). |
| `checkout_url` | `Bytes` | URL buyers visit to pay this invoice. |
| `merchant_webhook` | `Bytes` | Merchant's webhook endpoint for state-change notifications. |
| `created_at` | `u64` | Ledger timestamp when invoice was created. |
| `expires_at` | `u64` | Ledger timestamp after which the invoice can be expired. |
| `paid_at` | `u64` | Ledger timestamp when payment was confirmed (0 if not paid). |
| `fulfilled_at` | `u64` | Ledger timestamp when escrow was fulfilled (0 if not fulfilled). |
| `state` | `InvoiceState` | Current lifecycle state. |
| `escrow_enabled` | `bool` | `true` for escrow mode; `false` for direct payment mode. |

### InvoiceState

```rust
enum InvoiceState {
    Created = 0,
    Paid = 1,
    Fulfilled = 2,
    Refunded = 3,
    Canceled = 4,
    Expired = 5,
}
```

## Contract Methods

### `initialize(admin: Address, e: Env)`

Deploy-time initializer. Sets the contract admin. Must be called once immediately after deployment.

**Authorization:** none (invoked during contract construction).

### `create_invoice(env: Env, merchant: Address, amount: i128, asset: Address, description: Bytes, memo: Bytes, checkout_url: Bytes, webhook_url: Bytes, expires_in: u64, escrow_enabled: bool) -> u64`

Creates a new invoice. Increments internal `next_id`. Validates the asset is in the allowlist.

**Authorization:** must be signed by `merchant`.

**Returns:** the new invoice `id`.

**Emits:** `InvoiceCreated`.

**Errors:**
- `ERR_ASSET_NOT_ALLOWED` — asset is not in the allowlist.
- `ERR_INVALID_AMOUNT` — amount is zero or negative.

### `pay_invoice(env: Env, payer: Address, invoice_id: u64)`

Records payment for an invoice. In direct mode, the caller attests that the buyer has transferred funds to the merchant off-contract. In escrow mode, the caller must also transfer `amount` of `asset` to the contract in the same invocation.

**Authorization:** must be signed by `payer`; `payer` must match the asset transfer source.

**Emits:** `InvoicePaid`.

**Errors:**
- `ERR_INVOICE_NOT_FOUND` — `invoice_id` does not exist.
- `ERR_INVALID_STATE` — invoice is not in `Created` state.
- `ERR_INSUFFICIENT_FUNDS` — escrow transfer amount does not match invoice amount.

### `fulfill_invoice(env: Env, merchant: Address, invoice_id: u64)`

Releases escrowed funds to the merchant. Only valid for escrow invoices in `Paid` state.

**Authorization:** must be signed by `merchant`.

**Emits:** `InvoiceFulfilled`.

**Errors:**
- `ERR_INVOICE_NOT_FOUND`.
- `ERR_INVALID_STATE` — invoice is not in `Paid` state.
- `ERR_NOT_ESCROW` — invoice is not an escrow invoice.

### `refund_invoice(env: Env, merchant: Address, invoice_id: u64)`

Returns escrowed funds to the buyer. Only valid for escrow invoices in `Paid` state.

**Authorization:** must be signed by `merchant`.

**Emits:** `InvoiceRefunded`.

**Errors:**
- `ERR_INVOICE_NOT_FOUND`.
- `ERR_INVALID_STATE` — invoice is not in `Paid` state.
- `ERR_NOT_ESCROW`.

### `cancel_invoice(env: Env, merchant: Address, invoice_id: u64)`

Cancels an invoice before it is paid.

**Authorization:** must be signed by `merchant`.

**Emits:** `InvoiceCanceled`.

**Errors:**
- `ERR_INVOICE_NOT_FOUND`.
- `ERR_INVALID_STATE` — invoice is not in `Created` state.

### `expire_invoice(env: Env, invoice_id: u64)`

Marks an invoice as expired if the current ledger timestamp exceeds `expires_at`. Anyone can call this; the method validates the timestamp internally.

**Authorization:** public.

**Emits:** `InvoiceExpired`.

**Errors:**
- `ERR_INVOICE_NOT_FOUND`.
- `ERR_NOT_EXPIRED` — `expires_at` has not yet passed.

### `get_invoice(env: Env, invoice_id: u64) -> Invoice`

Read-only. Returns the full invoice struct.

**Authorization:** public, read-only. No signature required.

**Errors:**
- `ERR_INVOICE_NOT_FOUND`.

### `set_asset_enabled(env: Env, admin: Address, asset: Address, enabled: bool)`

Adds or removes an asset from the payment allowlist.

**Authorization:** must be signed by `admin`.

**Emits:** `AssetEnabled` or `AssetDisabled`.

### `get_asset_enabled(env: Env, asset: Address) -> bool`

Read-only. Returns whether the given asset is currently allowed for invoicing.

**Authorization:** public, read-only.

### `get_admin(env: Env) -> Address`

Read-only. Returns the current admin address.

**Authorization:** public, read-only.

## Events

| Event | Fields | Emitted When |
|---|---|---|
| `InvoiceCreated` | `id, merchant, amount, asset, escrow_enabled, expires_at` | `create_invoice` |
| `InvoicePaid` | `id, payer, amount, paid_at` | `pay_invoice` |
| `InvoiceFulfilled` | `id, fulfilled_at` | `fulfill_invoice` |
| `InvoiceRefunded` | `id` | `refund_invoice` |
| `InvoiceCanceled` | `id` | `cancel_invoice` |
| `InvoiceExpired` | `id` | `expire_invoice` |
| `AssetEnabled` | `asset` | `set_asset_enabled(true)` |
| `AssetDisabled` | `asset` | `set_asset_enabled(false)` |

## Authorization Matrix

| Method | Caller | Required Signature |
|---|---|---|
| `initialize` | deployer | none (constructor) |
| `create_invoice` | anyone (must sign as merchant) | `merchant` |
| `pay_invoice` | anyone (must sign as payer) | `payer` |
| `fulfill_invoice` | anyone (must sign as merchant) | `merchant` |
| `refund_invoice` | anyone (must sign as merchant) | `merchant` |
| `cancel_invoice` | anyone (must sign as merchant) | `merchant` |
| `expire_invoice` | anyone | none |
| `set_asset_enabled` | anyone (must sign as admin) | `admin` |
| `get_invoice` | anyone | none |
| `get_asset_enabled` | anyone | none |
| `get_admin` | anyone | none |

## Storage Layout

### Instance Storage

| Key | Type | Description |
|---|---|---|
| `Admin` | `Address` | Contract administrator. Set at deploy time. |
| `NextId` | `u64` | Monotonically incrementing invoice ID counter. |

### Persistent Storage

| Key | Type | Description |
|---|---|---|
| `Invoice_{id}` | `Invoice` | One entry per invoice, keyed by invoice ID. |
| `AllowedAsset_{address}` | `bool` | One entry per allowed asset, keyed by SAC address. |

### Temporary Storage

Not used.

## Deployment

1. **Build** the contract with `soroban contract optimize` to produce a minimal WASM blob.
2. **Install** the WASM on-chain: `soroban contract install --wasm paylink.wasm`.
3. **Deploy** with initialization:
   ```
   soroban contract deploy \
     --wasm-hash <hash> \
     --source <admin-key> \
     --network testnet \
     -- initialize --admin <admin-address>
   ```
4. **Enable assets** by calling `set_asset_enabled` for each allowed payment asset.
5. The deployed contract address is the canonical authority that the API and frontends reference.

## Error Codes

| Code | Name | Meaning |
|---|---|---|
| 1 | `ERR_INVOICE_NOT_FOUND` | `get_invoice` or mutation called on a nonexistent ID. |
| 2 | `ERR_INVALID_STATE` | Operation attempted on an invoice whose current state does not permit it. |
| 3 | `ERR_ASSET_NOT_ALLOWED` | `create_invoice` called with an asset not in the allowlist. |
| 4 | `ERR_INSUFFICIENT_FUNDS` | Escrow payment amount does not match invoice amount. |
| 5 | `ERR_INVALID_AMOUNT` | Amount is zero or negative. |
| 6 | `ERR_NOT_ESCROW` | `fulfill_invoice` or `refund_invoice` called on a direct-mode invoice. |
| 7 | `ERR_NOT_EXPIRED` | `expire_invoice` called before `expires_at` has elapsed. |
