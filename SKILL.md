---
name: cashu-wallet
description: "Manage Bitcoin and Cashu ecash. Send/receive via Lightning, manage multiple mints, and transact privately with ecash tokens. Use when the user asks about Bitcoin payments, Lightning invoices, Cashu ecash tokens, managing mints, checking wallet balance, or restoring a wallet."
read_when:
  - User wants to pay for a service using Bitcoin or Lightning
  - User wants to receive Bitcoin or Lightning payments
  - User wants to check their wallet balance or transaction history
  - User wants to send or receive Cashu ecash tokens
  - User wants to add or manage Cashu mints
  - User wants to restore their wallet from a seed
metadata: {"clawdbot":{"emoji":"🥥","requires":{"bins":["node","npm"]}}}
---

# Cashu Wallet

Node.js CLI for Bitcoin/Lightning payments and Cashu ecash token management.

## Installation & Setup

1.  **Install Dependencies:**
    ```bash
    cd cli
    npm install
    ```

2.  **Create Alias (Optional):**
    ```bash
    alias cashu='node cli/wallet.mjs'
    ```

---

## Usage

All commands: `node cli/wallet.mjs <command>` (or `cashu <command>` if aliased).

### 1. Managing Mints

```bash
node cli/wallet.mjs mints
node cli/wallet.mjs add-mint https://mint.coinos.io
```

### 2. Receiving

*   **Via Lightning:** Create an invoice, wait for payment, tokens mint automatically.
    ```bash
    node cli/wallet.mjs invoice <amount> [mint_url]
    node cli/wallet.mjs invoice 1000
    ```
*   **Via Ecash Token:**
    ```bash
    node cli/wallet.mjs receive "cashuA..."
    ```

After receiving, verify with: `node cli/wallet.mjs balance`

### 3. Sending

*   **Via Lightning:** Pay a BOLT11 invoice from ecash balance.
    ```bash
    node cli/wallet.mjs pay-invoice <bolt11_invoice> [mint_url]
    ```
*   **Via Ecash Token:** Generate a shareable `cashuA...` token string.
    ```bash
    node cli/wallet.mjs send <amount> [mint_url]
    ```

After sending, verify with: `node cli/wallet.mjs balance`

### 4. Wallet Management

```bash
node cli/wallet.mjs balance                          # total balance across mints
node cli/wallet.mjs history                          # transaction history
node cli/wallet.mjs check-invoice <quote_id> [mint]  # check pending invoice
node cli/wallet.mjs restore <mint_url>               # recover funds from seed
```

Seed is stored at `~/.cashu-wallet/seed.txt`. Wallet data at `~/.cashu-wallet/wallet.db`.

---

## Troubleshooting

*   **Recommended Mint:** `https://mint.coinos.io`
