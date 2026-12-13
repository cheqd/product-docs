---
description: >-
  Give an agent tool scopes, spending mandates (AP2) and payment addresses in
  cheqd Studio.
---

# Set Limits and Permissions

In the portal, open the agent, go to the **Authority** tab and select **Set limits and authority**. With the API, use `POST /agents/{agentId}/authority` for tool scopes and mandates.

Each credential is signed by the organisation that the agent acts for, unless you send another `issuerDid` from your account. You can also send `expiresAt`, up to 365 days ahead. Without it, the credential does not expire.

## Tool scopes

A tool scope lists the tools that the agent may call, for example on an MCP server.

In the portal, open the **Data and tools** step and enter the names under **MCP tools**. With the API, send:

```json
{
  "grantType": "tool-scope",
  "tools": ["search_catalogue", "create_order"],
  "expiresAt": "2027-06-30T23:59:59.000Z"
}
```

You can list 1 to 50 tools. Use the exact names that the tool server uses, because cheqd Studio does not check them.

**What the tool server checks:** the checks in [Checks for every credential](README.md#checks-for-every-credential), and that the tool being called is in `tools`. cheqd Studio does not see the call, so a server that does not check the credential will not apply the limit.

## Spending mandates

A spending mandate says what the agent may buy within limits that you set. It is an open mandate from [AP2](https://github.com/google-agentic-commerce/AP2), which is a draft standard. cheqd Studio issues open mandates only. It does not take payments or move money.

The mandate is bound to the agent's P-256 key. The agent cannot pass it on to another agent. If the agent has [registered a P-256 key of its own](agent-held-keys.md#spending-mandates-bound-to-the-agents-key) (preview), the mandate is bound to that key. Otherwise it is bound to the P-256 key in the agent's DID.

In the portal, open the **Spending** step and choose:

* **Limit for one payment** and **Currency** (USD, GBP or EUR).
* **Repeats.** A **One-off** mandate is limited to one payment. A mandate that repeats also needs a **Total budget**.
* **Payees.** Choose any payee, or name them. Each named payee needs a name and an https website, and both must match what the payee uses in AP2.

### Limits and their units

With the API, you send the limits as `constraints`. Two of them use different units:

| Constraint | Unit | Example |
| --- | --- | --- |
| `payment.amount_range` | Cents. `max` is the most for one payment | `5000` is 50.00 USD |
| `payment.budget` | Whole currency units. `max` is the total for the mandate | `200` is 200.00 USD |

{% hint style="warning" %}
The API signs the limits that you send. It does not add any that are missing. Always send `payment.amount_range`, `payment.budget` and `payment.agent_recurrence` together, as the examples do. AP2 does not accept a recurrence without the other two, and a mandate without a recurrence does not limit how many payments are made.

Give every payee a `name` and an https `website`. AP2 matches both, so a payee with only a name matches nobody.
{% endhint %}

### Example: a one-off payment

This mandate allows one payment of up to 50.00 USD to one payee:

```json
{
  "grantType": "mandate",
  "expiresAt": "2027-06-30T23:59:59.000Z",
  "mandate": {
    "type": "payment",
    "constraints": [
      { "type": "payment.amount_range", "currency": "USD", "max": 5000 },
      { "type": "payment.budget", "currency": "USD", "max": 50 },
      { "type": "payment.agent_recurrence", "frequency": "ON_DEMAND", "max_occurrences": 1 },
      {
        "type": "payment.allowed_payees",
        "allowed": [{ "name": "Example Supplies", "website": "https://supplies.example" }]
      }
    ]
  }
}
```

### Example: a payment that repeats

This mandate allows weekly payments of up to 50.00 USD each, and 200.00 USD in total, to any payee:

```json
{
  "grantType": "mandate",
  "expiresAt": "2027-06-30T23:59:59.000Z",
  "mandate": {
    "type": "payment",
    "constraints": [
      { "type": "payment.amount_range", "currency": "USD", "max": 5000 },
      { "type": "payment.budget", "currency": "USD", "max": 200 },
      { "type": "payment.agent_recurrence", "frequency": "WEEKLY" }
    ]
  }
}
```

`frequency` can be `DAILY`, `WEEKLY`, `BIWEEKLY`, `MONTHLY`, `QUARTERLY`, `ANNUALLY` or `ON_DEMAND`.

### Example: a checkout at named merchants

A checkout mandate names the merchants where the agent may check out. It does not limit the amount:

```json
{
  "grantType": "mandate",
  "expiresAt": "2027-06-30T23:59:59.000Z",
  "mandate": {
    "type": "checkout",
    "constraints": [
      {
        "type": "checkout.allowed_merchants",
        "allowed": [{ "name": "Example Supplies", "website": "https://supplies.example" }]
      }
    ]
  }
}
```

Issuing a new mandate does not replace an old one. If the old one should stop, [revoke it](manage-agent.md#revoke-a-credential).

### Present the mandate

To use a mandate, the agent signs a presentation for one merchant and one transaction with the private key of the P-256 key that the mandate is bound to. cheqd Studio has no API that signs this for the agent.

If the agent has [registered a P-256 key of its own](agent-held-keys.md) (preview), it already holds that key, and no private key has to leave cheqd Studio. Otherwise the agent needs a copy of the key that cheqd Studio holds for its DID. You can export your keys in the portal, under **Account** > **Profile** > **Export my keys**. The export is one encrypted file with the keys of **all** your identifiers and payment accounts. Do not give the whole file to an agent. Take out only the key that the agent needs, and keep it in a secrets store.

[Issue a mandate presentation](../../sdk/agent-toolkit/ap2/issue-mandate-presentation.md) shows the format. You have the mandate already, so start at step 2 of that page, and sign with ES256 because the key is P-256.

### What the merchant or payment service checks

cheqd Studio puts the limits in the mandate, but it does not count what the agent spends. The merchant or payment service that accepts the mandate must:

1. Do the [checks for every credential](README.md#checks-for-every-credential), including the status list.
2. Check that the presentation was signed by the key in the mandate, for this merchant and this transaction, and that this key is in the agent's DID. A key that the agent holds itself is not in its DID: see [What the merchant checks](agent-held-keys.md#what-the-merchant-checks).
3. Check the amount, currency and payee against the limits.
4. Keep a record of each payment under the mandate, and refuse a payment that goes over the number of payments or the total budget.
5. Check how often payments are made, if the mandate repeats.

The [Agent Toolkit](../../sdk/agent-toolkit/ap2/verify-mandate-presentation.md) verifies the presentation and the key. It does not read the Token Status List or enforce the weekly, monthly or other period, so the service has to add those checks.

## Payment addresses

You can link a wallet address to the agent, so that a seller can check which agent a payment is from. This feature is a proposal. The format is cheqd's own, and it is not part of the x402 standard.

In the portal, open the **Identity** step and add an address on Base or Ethereum under **Payment addresses**. With the API, send this body to `POST /agents/{agentId}/payment-addresses`:

```json
{
  "account": "eip155:8453:0x5aAeb6053F3E94C9b9A09f33669435E7Ef1BeAed"
}
```

`account` is a [CAIP-10](https://chainagnostic.org/CAIPs/caip-10) address: the network, the chain and the wallet address. An agent can have up to 10 payment addresses.

The agent's own key signs the credential. It is a statement by the agent, and cheqd Studio does not check who controls the wallet.

**What the seller checks:** the [checks for every credential](README.md#checks-for-every-credential), that the payment came from the address in `account`, and that the payer controls that wallet. Revoking a payment address tells sellers to stop accepting it. It does not stop the wallet from making payments.

## Next step

[Change or stop an agent](manage-agent.md) when its keys, limits or role change.
