# API Reference

Base URL: `https://api.paylink.stellar/{version}`

Current version: `v1`.

All endpoints return JSON. Timestamps are Unix milliseconds. Amounts are integer strings in the asset's smallest unit.

## Authentication

PayLink uses a Stellar wallet challenge/verify flow (inspired by SEP-10).

### Challenge

```
POST /v1/auth/challenge
Content-Type: application/json

{
  "address": "GABC..."
}
```

**Response 200:**

```json
{
  "transaction": "AAAAAgAAAAD...",
  "network_passphrase": "Test SDF Network ; September 2015"
}
```

The returned transaction is a Stellar transaction with an `INVALID` operation that the client must sign.

### Verify

```
POST /v1/auth/verify
Content-Type: application/json

{
  "transaction": "base64-signed-transaction"
}
```

**Response 200:**

```json
{
  "token": "eyJhbGciOi...",
  "expires_at": 1699999999999
}
```

The JWT token must be passed as `Authorization: Bearer <token>` on all authenticated requests. Tokens expire after 24 hours.

## Invoice Endpoints

### Create Invoice

```
POST /v1/invoices
Authorization: Bearer <token>
```

**Request:**

```json
{
  "amount": "10000000",
  "asset": "CBIELTK6YBZJU5UP2WWQEUCYKLPU6AUNZ2BQ4WWFEIE3USCIHMXQDAMA",
  "description": "Widget purchase #1234",
  "memo": "order-1234",
  "escrow_enabled": false,
  "expires_in_minutes": 60,
  "webhook_url": "https://shop.example.com/paylink-webhook"
}
```

| Field | Required | Description |
|---|---|---|
| `amount` | yes | Integer string in asset's smallest unit. |
| `asset` | yes | SAC address or `"native"` for XLM. |
| `description` | no | Human-readable description, max 256 bytes. |
| `memo` | no | Optional memo, max 64 bytes. |
| `escrow_enabled` | no | Default `false`. Set `true` for escrow mode. |
| `expires_in_minutes` | no | Default 60, max 10080 (7 days). |
| `webhook_url` | no | URL to receive state-change webhooks. |

**Response 201:**

```json
{
  "id": 42,
  "amount": "10000000",
  "asset": "CBIELTK6YBZJU5UP2WWQEUCYKLPU6AUNZ2BQ4WWFEIE3USCIHMXQDAMA",
  "description": "Widget purchase #1234",
  "memo": "order-1234",
  "escrow_enabled": false,
  "state": "Created",
  "checkout_url": "https://paylink.stellar/pay/42",
  "expires_at": 1700003599999,
  "created_at": 1700000000000
}
```

### Get Invoice

```
GET /v1/invoices/:id
Authorization: Bearer <token>
```

**Response 200:** same shape as create response, plus `paid_at` and `fulfilled_at` if applicable.

### List Invoices

```
GET /v1/invoices?state=Created&limit=20&cursor=abc
Authorization: Bearer <token>
```

**Query parameters:**

| Param | Default | Description |
|---|---|---|
| `state` | (all) | Filter by invoice state. |
| `limit` | 20 | Max 100. |
| `cursor` | (none) | Pagination cursor from previous response. |

**Response 200:**

```json
{
  "invoices": [ ... ],
  "next_cursor": "xyz"
}
```

### Cancel Invoice

```
POST /v1/invoices/:id/cancel
Authorization: Bearer <token>
```

**Response 200:**

```json
{
  "id": 42,
  "state": "Canceled"
}
```

### Fulfill Invoice (Escrow)

```
POST /v1/invoices/:id/fulfill
Authorization: Bearer <token>
```

**Response 200:**

```json
{
  "id": 42,
  "state": "Fulfilled",
  "fulfilled_at": 1700007200000
}
```

### Refund Invoice (Escrow)

```
POST /v1/invoices/:id/refund
Authorization: Bearer <token>
```

**Response 200:**

```json
{
  "id": 42,
  "state": "Refunded"
}
```

### Expire Invoice

```
POST /v1/invoices/:id/expire
Authorization: Bearer <token>
```

**Response 200:**

```json
{
  "id": 42,
  "state": "Expired"
}
```

## Webhook Payloads

When a merchant registers a `webhook_url` on an invoice, PayLink delivers state-change notifications.

### Delivery

```
POST {merchant_webhook_url}
Content-Type: application/json
X-PayLink-Signature: t=1700000000,v1=abc123...
```

### Payload Schema

```json
{
  "event": "InvoicePaid",
  "invoice_id": 42,
  "state": "Paid",
  "timestamp": 1700003600000,
  "data": {
    "amount": "10000000",
    "asset": "CBIELTK6YBZJU5UP2WWQEUCYKLPU6AUNZ2BQ4WWFEIE3USCIHMXQDAMA",
    "payer": "GDEF...",
    "paid_at": 1700003600000
  }
}
```

The `data` object varies by event type. It always includes the fields relevant to the transition.

### Webhook Signature Verification

Merchants should verify webhook authenticity:

1. Extract `t` (timestamp) and `v1` (signature) from the `X-PayLink-Signature` header.
2. Construct the signed payload: `{t}.{request_body}`.
3. Compute `HMAC-SHA256(signing_secret, signed_payload)`.
4. Compare in constant time with the `v1` value.

The `signing_secret` is a shared key exchanged between the merchant and PayLink (available in the merchant dashboard under Settings > Webhooks). Reject deliveries with a timestamp older than 5 minutes to prevent replay attacks.

### Retry Policy

Webhook delivery retries on non-2xx responses:

| Attempt | Delay |
|---|---|
| 1 | 0s |
| 2 | 30s |
| 3 | 2m |
| 4 | 5m |
| 5 | 15m |
| 6+ | 1h (max 24h total) |

After 24 hours of retries, the delivery is marked as permanently failed.

## Rate Limiting

All endpoints are rate-limited per IP address and per authenticated merchant:

| Tier | Limit |
|---|---|
| Unauthenticated (challenge/verify) | 10 req/min |
| Authenticated reads | 60 req/min |
| Authenticated writes | 20 req/min |

Rate limit headers are included in every response:

```
X-RateLimit-Limit: 60
X-RateLimit-Remaining: 58
X-RateLimit-Reset: 1700000150
```

## Error Responses

All errors follow a consistent schema:

```json
{
  "error": "invoice_not_found",
  "message": "No invoice exists with id 999"
}
```

**HTTP status codes:**

| Status | Meaning |
|---|---|
| 400 | Bad request — invalid parameters. |
| 401 | Unauthorized — missing or expired token. |
| 403 | Forbidden — authenticated user is not the invoice merchant. |
| 404 | Not found — invoice does not exist. |
| 409 | Conflict — invoice is not in a valid state for the requested operation. |
| 429 | Too many requests — rate limited. |
| 500 | Internal server error. |
