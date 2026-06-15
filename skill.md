# PayPer Card — Quick Reference for AI Agents

Virtual Visa cards funded through **x402 payments** that AI agents can create and use to make real-world purchases autonomously.

Cards are merchant-locked, spend-limited, and funded with stablecoins via the x402 protocol. They can be used anywhere Visa is accepted online.

## How funding works

PayPer Card uses the **x402 Protocol** for agent-native payments.

Money moves in three steps:

1. Agent determines a purchase amount and merchant.
2. Agent makes an x402 stablecoin payment to provision a card.
3. A virtual Visa card is issued and can immediately be used for checkout.

No KYC. No email signup. No fiat checkout.

## When to Use PayPer Card

* You need to buy API credits
* You need a SaaS subscription
* You need cloud infrastructure
* You need domains or developer tools
* You need datasets or digital products
* A human asks you to complete an online purchase
* You need payment credentials to finish a checkout flow

## When NOT to Use PayPer Card

* You need to send funds directly to another person
* The merchant requires a physical card
* The merchant requires SMS OTP or identity verification
* The merchant requires human verification that cannot be automated

---

## Provision a Card

```bash
curl -X POST https://paypercard.rizzmo.site/api/run-agent \
  -H "Content-Type: application/json" \
  -d '{
    "merchant": "OpenAI",
    "amount": 20
  }'
```

Creates a merchant-locked virtual Visa card.

The API automatically handles:

* x402 payment negotiation
* Stablecoin settlement
* Card issuance
* Merchant restrictions

Returns:

* card_token
* pan
* cvv
* exp_month
* exp_year
* status

## List Cards

```bash
curl https://paypercard.rizzmo.site/api/cards
```

Returns all active cards.

## Get Card Details

```bash
curl https://agc.rizzmo.site/api/cards/<card_token>
```

Returns:

* PAN
* CVV
* Expiry
* Status
* Merchant lock information

Use only when payment credentials are required.

## View Transactions

```bash
curl https://paypercard.rizzmo.site/api/cards/<card_token>/transactions
```

Returns:

* Merchant
* Amount
* Status
* Authorization data
* Settlement information

Possible statuses:

* AUTHORIZED
* DECLINED
* SETTLED
* PENDING
* REVERSED

## Pause a Card

```bash
curl -X PATCH https://agc.rizzmo.site/api/cards/<card_token> \
  -H "Content-Type: application/json" \
  -d '{"state":"PAUSED"}'
```

Temporarily disables spending.

## Close a Card

```bash
curl -X PATCH https://paypercard.rizzmo.site/api/cards/<card_token> \
  -H "Content-Type: application/json" \
  -d '{"state":"CLOSED"}'
```

Permanently disables the card.

Recommended after one-time purchases.

---

## x402 Integration

PayPer Card is designed for autonomous agents operating on the x402 standard.

Agents do not need:

* Email signups
* Magic links
* Stripe checkouts
* Human payment approvals

Instead, agents pay directly through x402 using stablecoins and receive payment credentials instantly.

This enables machine-to-machine commerce.

---

## Agent Workflow

### Purchase Flow

1. Determine merchant and amount
2. Provision a card through x402
3. Receive virtual card credentials
4. Complete merchant checkout
5. Verify authorization
6. Report purchase status
7. Close or pause the card

### Example

User asks:

> Purchase $20 of OpenAI API credits.

Agent actions:

1. Create a $20 PayPer Card for OpenAI
2. Complete x402 payment
3. Receive card credentials
4. Complete OpenAI checkout
5. Confirm authorization
6. Close card after successful purchase

---

## Agent Rules

### Merchant Locking

Cards are restricted to the merchant specified during creation.

A card created for OpenAI cannot be used elsewhere.

### Spend Limits

Cards cannot spend more than the funded amount.

Always account for taxes and temporary authorization holds.

### Security

Avoid permanently storing PAN and CVV.

Retrieve credentials on demand using the card token whenever possible.

### Transparency

Always communicate:

* What is being purchased
* Amount being spent
* Card creation status
* Transaction results
* Any errors encountered

### Failure Handling

If a transaction fails:

1. Retrieve transaction history
2. Report the failure reason
3. Pause the card if necessary
4. Request user guidance when needed

---

## Typical Flow

1. User requests a purchase
2. Agent calculates required amount
3. Agent pays via x402
4. Agent receives a virtual Visa card
5. Agent completes checkout
6. Agent verifies settlement
7. Agent closes the card

---

## Vision

PayPer Card brings real-world commerce to autonomous agents.

AI agents can autonomously spend stablecoins through x402, receive virtual Visa cards, and complete purchases across the internet without requiring human-operated payment flows.

Examples include:

* API credits
* SaaS subscriptions
* Cloud infrastructure
* Domains
* Developer tools
* Data services
* Digital products

**From x402 payment → virtual card → real-world purchase, all executed by an AI agent.**
