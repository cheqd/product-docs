---
description: >-
  Register an AI agent in cheqd Studio, show who it acts for and publish its
  signed agent card.
---

# Register an Agent

Registering gives the agent an identifier. Partners can check it once you have also issued its acts-for credential and published its agent card.

## Step 1: Register the agent

In the portal:

1. Open **Agents** > **Register** in the left menu.
2. Enter a name. This is public once you publish the agent card.
3. Under **Acts for**, choose your organisation's identifier. If you do not have one, the portal can create it for you.
4. Select **Register agent**.

With the API, send this body to `POST /agents`:

```json
{
  "name": "Procurement Agent",
  "description": "Buys office supplies within a weekly limit",
  "network": "testnet",
  "actsForDid": "did:cheqd:testnet:7bf81a20-633c-4cc7-bc4a-5a45801005e0",
  "capabilities": {
    "a2a": true,
    "ap2": true,
    "mcp": true
  }
}
```

| Field | Required | Description |
| --- | --- | --- |
| `name` | Yes | Up to 200 characters. |
| `description` | No | Up to 2,000 characters. |
| `network` | No | `testnet` (default) or `mainnet`. Mainnet needs the Build plan. |
| `actsForDid` | No | A DID in your account that the agent acts for. It cannot be the DID of another agent. |
| `capabilities` | No | Labels for your own use. They do not give the agent any permission. |

The response has the `agentId`, which you use in every other call, and the agent's `did`. The agent gets two keys: P-256, which signs its card and is used for mandates, and Ed25519. cheqd Studio holds both private keys.

## Step 2: Issue the acts-for credential

`actsForDid` is only a setting in your account. The acts-for credential is the proof that you can show to others. Your organisation's DID signs it, and it names the agent.

In the portal, open the agent, go to the **Authority** tab and select **Set limits and authority**. In the **Acts for** step, issue the credential.

With the API, send this body to `POST /agents/{agentId}/authority`:

```json
{
  "grantType": "acts-for",
  "issuerDid": "did:cheqd:testnet:7bf81a20-633c-4cc7-bc4a-5a45801005e0"
}
```

| Field | Required | Description |
| --- | --- | --- |
| `grantType` | Yes | `acts-for` |
| `issuerDid` | Only if the agent has no `actsForDid` | The DID in your account that signs the credential. |
| `expiresAt` | No | An ISO 8601 date, up to 365 days ahead. Without it, the credential does not expire. |

The response has the new `grant`, with its `id`, and the credential in `credential.value`. Give the credential to your agent, and store it as you would a secret. cheqd Studio keeps an encrypted copy that only your account can download, with **Download** in the portal or `GET /agents/{agentId}/authority/{grantId}/credential`.

An agent can have one acts-for credential at a time. To issue another, revoke the first. Otherwise the API returns `409` with the code `acts_for_exists`.

## Step 3: Publish the agent card

An agent card tells other agents what your agent is and where to reach it. cheqd Studio builds an A2A version 1.0 card, signs it with the agent's key and can publish it on the ledger as a [DID-Linked Resource](../did-linked-resources/).

In the portal, open the agent. Under **A2A card**, enter the agent's https address and select **Sign and publish**.

With the API, send this body to `POST /agents/{agentId}/card`:

```json
{
  "card": {
    "endpoint": "https://agent.example.com/a2a",
    "description": "Buys office supplies within a weekly limit",
    "version": "1.0.0",
    "skills": [
      {
        "id": "order-supplies",
        "name": "Order office supplies",
        "description": "Finds and orders office supplies",
        "tags": ["procurement"]
      }
    ]
  },
  "publish": true,
  "showActsFor": false
}
```

| Field | Required | Description |
| --- | --- | --- |
| `card.endpoint` | Yes | The https address where your agent receives A2A requests. |
| `card.protocolBinding` | No | `JSONRPC` (default), `GRPC` or `HTTP+JSON`. |
| `card.skills` | No | Up to 50 skills. Each needs an `id` and a `name`. |
| `publish` | No | `true` writes the card to the ledger. The default, `false`, only signs it and keeps it in your account. |
| `alg` | No | `ES256` (default) signs with the P-256 key. `EdDSA` signs with the Ed25519 key. |
| `showActsFor` | No | `true` adds your organisation's DID and the acts-for credential to the card. The agent needs an acts-for credential first. |

{% hint style="warning" %}
A published card is public, and every version stays on the ledger. Do not put private information in it. If you set `showActsFor` to `true`, the link between the agent and your organisation is public for good.
{% endhint %}

Publishing again adds a new version. To share the latest card, use the `cardUrl` from `GET /agents/{agentId}`, or the link on the agent's page in the portal.

### What cheqd Studio does not do

* It does not run your agent, or check that the address in the card works.
* It does not put the card on your own domain. If a partner's software looks for the card there, serve the signed card from your domain yourself.

### What a partner checks

A partner that receives the card should:

1. Get the agent's DID from a source it trusts, and check that the card's signature was made by a key of that DID. The [Agent Toolkit setup page](../../sdk/agent-toolkit/setup.md) shows how to do this.
2. Check the acts-for credential, as described in [Checks for every credential](README.md#checks-for-every-credential). The card alone does not prove who the agent acts for.

## Next step

[Set limits and permissions](set-permissions.md) for the agent.
