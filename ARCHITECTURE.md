# Architecture

PayLink is a non-custodial on-chain invoicing protocol for the Stellar network. Merchants create invoices backed by a Soroban smart contract, and buyers pay on-chain with Stellar assets. The protocol consists of seven repositories and a supporting indexer / webhook pipeline.

## Repository Map

| Repository | Purpose |
|---|---|
| `paylink-contracts` | Soroban smart contracts — invoice lifecycle, asset allowlist, escrow |
| `paylink-api` | REST API — invoice CRUD, merchant auth, webhook dispatch |
| `paylink-frontend` | React merchant dashboard — wallet connect, invoice creation, status tracking |
| `paylink-checkout` | Buyer-facing checkout page — wallet connect, pay invoice |
| `paylink-indexer` | Soroban event indexer — ingests contract events into PostgreSQL |
| `paylink-webhooks` | Webhook relay — reads indexed events, signs payloads, delivers to merchant endpoints |
| `paylink-docs` | Documentation (this repo) |

## Non-Custodial Design

PayLink never holds user funds. The smart contract is the sole authority over invoice state and payment routing:

- **Direct mode**: Buyer sends funds directly to the merchant's wallet. The contract records the invoice as paid once the payment ledger entry is confirmed.
- **Escrow mode**: Buyer sends funds to the contract. The contract holds them until the merchant calls `fulfill_invoice`, at which point funds are released to the merchant. If the merchant calls `refund_invoice`, funds are returned to the buyer.

In both modes the API server has no signing authority over funds. It can only create invoice records that the contract validates.

## Invoice Lifecycle

The Soroban contract manages a finite state machine:

```
Created -> Paid -> Fulfilled
                 -> Refunded
        -> Canceled
        -> Expired
```

Any state can transition to Expired if the invoice's `expires_at` ledger timestamp passes before payment.

```mermaid
stateDiagram-v2
    [*] --> Created: merchant initiates invoice
    Created --> Paid: buyer pays (direct or escrow)
    Created --> Canceled: merchant cancels
    Created --> Expired: expires_at reached
    Paid --> Fulfilled: merchant fulfills (escrow) / auto-ack (direct)
    Paid --> Refunded: merchant refunds (escrow)
    Fulfilled --> [*]
    Refunded --> [*]
    Canceled --> [*]
    Expired --> [*]
```

### State Descriptions

| State | Meaning |
|---|---|
| `Created` | Invoice recorded on-chain, awaiting payment. |
| `Paid` | Payment received. Escrow invoices wait for fulfill/refund. Direct invoices are considered complete. |
| `Fulfilled` | Escrow funds released to merchant. Terminal. |
| `Refunded` | Escrow funds returned to buyer. Terminal. |
| `Canceled` | Invoice voided before payment. Terminal. |
| `Expired` | `expires_at` timestamp elapsed before payment. Terminal. |

## Indexer + Webhook Flow

```
Buyer pays invoice
  -> Contract emits InvoicePaid event
    -> paylink-indexer picks up event via Soroban RPC
      -> Writes to PostgreSQL
        -> paylink-webhooks detects state change
          -> Signs HMAC-SHA256 payload
            -> POSTs to merchant's webhook URL
```

1. Contract emits structured events on every state transition.
2. The indexer subscribes to Soroban RPC `getEvents`, processes ledger-by-ledger, and persists invoices + events to PostgreSQL.
3. The webhook service polls for undelivered state-change events, constructs a signed payload per the schema in [api.md](api.md), and delivers it to the merchant's registered webhook URL with exponential-backoff retry.

## Authentication

Merchants authenticate with the API using a Stellar wallet challenge/verify flow (SEP-10 style). Detailed in [api.md](api.md).

## Asset Allowlist

The contract maintains a persistent set of allowed assets. Only invoices denominated in an enabled asset pass validation. The admin can enable/disable assets via `set_asset_enabled`.
