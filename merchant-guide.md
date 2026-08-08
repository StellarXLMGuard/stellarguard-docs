# Merchant Guide

This guide walks through accepting payments with PayLink, from connecting a wallet to tracking invoice status and handling escrow.

## Prerequisites

- A Stellar wallet (Freighter, xBull, or Albedo).
- Testnet XLM for gas (use the [Stellar friendbot](https://laboratory.stellar.org/#create-account) if on testnet).
- A funded Stellar account for receiving payments.

## Step 1: Connect Your Wallet

1. Navigate to the [PayLink dashboard](https://paylink.stellar/dashboard).
2. Click **Connect Wallet** in the top-right corner.
3. Select your wallet from the list and approve the connection request.
4. The dashboard will prompt you to sign a challenge transaction to verify ownership. Sign and submit.

Once authenticated, your Stellar public key is registered as your merchant identity. All invoices you create are owned by this address.

## Step 2: Create an Invoice

1. Click **New Invoice** on the dashboard.
2. Fill in the invoice fields:

   - **Asset**: Choose the token you want to receive. The dropdown lists all assets enabled on the contract. XLM and USDC are pre-configured.
   - **Amount**: Enter the amount in human-readable units (e.g., `10.00` USDC).
   - **Description**: What the buyer is paying for. This appears on the checkout page.
   - **Memo** (optional): An internal reference for your records.
   - **Expiration**: How long the invoice remains payable. Defaults to 60 minutes; maximum 7 days.

3. Choose a payment mode:

### Direct Mode (default)

Buyer sends funds directly to your Stellar wallet. The contract verifies the on-chain payment and marks the invoice paid. Use this when:

- You want funds immediately in your wallet.
- You trust the buyer or are selling low-value items.
- You do not need a refund mechanism on-chain (you can handle refunds off-chain).

### Escrow Mode

Toggle **Escrow Mode**. Buyer sends funds to the contract. Funds are held until you explicitly fulfill or refund. Use this when:

- You need to verify product/service delivery before releasing funds.
- You sell high-value or digital goods that require confirmation.
- You want buyers to have on-chain refund guarantees.

4. Click **Create Invoice**. The dashboard will prompt you to sign and submit a Stellar transaction. This calls the contract's `create_invoice` method and on-chain records the invoice.

5. After confirmation, a checkout URL is generated: `https://paylink.stellar/pay/{invoice_id}`.

## Step 3: Share the Checkout Link

Send the checkout URL to your buyer via email, chat, or embed it on your site as a **Pay Now** button. The checkout page:

- Shows the invoice details (amount, asset, description).
- Prompts the buyer to connect their wallet.
- Handles payment with a single click — the contract route (direct transfer or escrow deposit) is selected automatically based on the invoice mode.

## Step 4: Track Invoice Status

The dashboard lists all your invoices with real-time status:

| Status | Meaning | Action Needed |
|---|---|---|
| **Created** | Awaiting payment. | None. |
| **Paid** (Direct) | Payment complete. | Deliver goods/services. |
| **Paid** (Escrow) | Funds held in contract. | Fulfill or refund (see below). |
| **Fulfilled** | Escrow released to you. | Deliver goods/services. |
| **Refunded** | Escrow returned to buyer. | None. |
| **Canceled** | Invoice canceled before payment. | None. |
| **Expired** | Invoice expired unpaid. | Create a new invoice if needed. |

You can filter by state and search by invoice ID or memo.

## Step 5: Fulfill an Escrow Invoice

When an escrow invoice is `Paid`, funds are held in the contract. To release them:

1. Find the invoice in your dashboard (state: **Paid**, escrow: yes).
2. Click **Fulfill**.
3. Sign the Stellar transaction with your wallet.
4. The contract transfers the held funds to your wallet and emits `InvoiceFulfilled`.

Only fulfill after you have delivered the product or service. Fulfillment is irreversible.

## Step 6: Refund an Escrow Invoice

To return funds to the buyer:

1. Find the escrow invoice in **Paid** state.
2. Click **Refund**.
3. Confirm and sign the transaction.
4. The contract returns funds to the buyer's wallet and emits `InvoiceRefunded`.

Refunds are also irreversible. Use this before fulfilling if the buyer requests a refund or if you cannot deliver.

## Canceling an Invoice

You can cancel an invoice that is in **Created** state (before the buyer pays):

1. Find the invoice in your dashboard.
2. Click **Cancel** and confirm.
3. The buyer will no longer be able to pay this invoice, and the checkout page will show the canceled state.

## Setting Up Webhooks

For automated order processing, configure a webhook endpoint:

1. Go to **Settings** > **Webhooks** in the dashboard.
2. Enter your endpoint URL (must be HTTPS).
3. Note the **Signing Secret** — you will use this to verify webhook payloads on your server.
4. Click **Save**.

PayLink sends `POST` requests to your endpoint for every invoice state change. See [api.md](api.md#webhook-payloads) for the payload format and signature verification steps.

### Testing Webhooks

Use the **Send Test** button in settings to trigger a sample webhook event. Verify your endpoint responds with HTTP 200. If your server returns a non-2xx status, PayLink retries with exponential backoff for up to 24 hours.

## Best Practices

- **Set reasonable expiration times.** Short windows (15–60 minutes) reduce the risk of stale invoices for time-sensitive purchases.
- **Verify webhook signatures.** Always validate the `X-PayLink-Signature` header on your server to prevent spoofed events.
- **Test on testnet first.** Create sample invoices, pay them with a testnet wallet, and confirm webhook delivery before moving to mainnet.
- **Monitor your dashboard.** Real-time status is available for all invoices. Webhooks are a convenience, not a replacement for dashboard visibility.
- **Keep your secret key secure.** The wallet you use for invoice creation is the authority for fulfill/refund/cancel operations. Protect it.
