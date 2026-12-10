---
description: >-
  Give AI agents their own identity and signed authority with cheqd Studio, and
  understand what the services they deal with need to check.
---

# 🤖 Manage AI Agents

cheqd Studio gives an AI agent its own `did:cheqd` identifier and keys. Your organisation can then sign credentials that say who the agent acts for, which tools it may call and how much it may spend. Other services can check those credentials without a cheqd Studio account.

You can do this in the portal, under **Agents** in the left menu, or with the `/agents` API.

## Get started

<table data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><mark style="color:blue;"><strong>Register an Agent</strong></mark></td><td>Create the agent's identifier, issue its acts-for credential and publish its agent card.</td><td><a href="register-agent.md">register-agent.md</a></td></tr><tr><td><mark style="color:blue;"><strong>Set Limits and Permissions</strong></mark></td><td>Issue tool scopes and spending mandates, and bind payment addresses.</td><td><a href="set-permissions.md">set-permissions.md</a></td></tr><tr><td><mark style="color:blue;"><strong>Change or Stop an Agent</strong></mark></td><td>Replace keys, change an expiry date, and suspend, revoke or delete.</td><td><a href="manage-agent.md">manage-agent.md</a></td></tr><tr><td><mark style="color:blue;"><strong>Keys the Agent Holds (Preview)</strong></mark></td><td>Let the agent register a key it keeps itself, and bind its mandates and delegations to it.</td><td><a href="agent-held-keys.md">agent-held-keys.md</a></td></tr><tr><td><mark style="color:blue;"><strong>KYA-OS Delegations (Preview)</strong></mark></td><td>Issue a delegation bound to the agent's key, and check it on an MCP server.</td><td><a href="kya-os-delegations.md">kya-os-delegations.md</a></td></tr></tbody></table>

## What an agent can have

| Item | What it says | Signed by |
| --- | --- | --- |
| Identifier | The agent's `did:cheqd` DID, with a P-256 key and an Ed25519 key | Published on the ledger |
| Agent card | The agent's name, address and skills, in the A2A format | The agent |
| Acts-for credential | The agent acts for your organisation | Your organisation |
| Tool scope | The tools the agent may call | Your organisation |
| Spending mandate | What the agent may spend, as an AP2 open mandate | Your organisation |
| Payment address | A wallet address that the agent says it pays from | The agent |
| KYA-OS delegation (preview) | The scopes the agent may use on KYA-OS servers | Your organisation |

The agent can also register [keys that it holds itself](agent-held-keys.md) (preview). Its spending mandates and KYA-OS delegations are then bound to those keys.

The last four are SD-JWT credentials. Each one has an entry in a [Token Status List](../status-lists/token-status-list/) on the ledger, so that it can be revoked.

## What cheqd Studio does, and what the receiving service checks

cheqd Studio signs credentials and publishes their status. It does not sit between your agent and the services it uses, so it cannot block a call or a payment. The service that receives a credential has to check it and enforce its limits.

| cheqd Studio | The service that receives the credential |
| --- | --- |
| Creates the agent's identifier and holds its keys | Gets the public keys from the DID, and not from the credential |
| Signs the credential with your organisation's key | Checks the signature, the expiry date and that it trusts the organisation's DID |
| Publishes the status when you revoke | Reads the status list each time, and refuses a credential that is not valid |
| Puts the tools and spending limits in the credential | Enforces the tools and limits |
| Does not count payments | Keeps a count of payments and the total spent under each mandate |

### Checks for every credential

1. Check the signature with the key of the DID in `iss`. Decide for yourself whether you trust that DID.
2. Check `vct`, so that you know which kind of credential it is, and `exp` if it is there.
3. Check that the caller is the agent named in `sub`. Having a copy of an acts-for credential or a tool scope does not prove this, because those credentials are not bound to a key. Ask the agent to sign something new with a key from its DID.
4. Read the list at `status.status_list.uri`, check its signature, and look up the entry at `status.status_list.idx`. `0` is valid, `1` is revoked and `2` is suspended.

A spending mandate needs more checks. See [What the merchant or payment service checks](set-permissions.md#what-the-merchant-or-payment-service-checks).

{% hint style="info" %}
An organisation DID is an address on the ledger. It does not prove a company name. Tell your partners your organisation's DID in a way that they already trust, or use a [trust registry](../trust-registries/).
{% endhint %}

## Before you start

* Set up your [cheqd Studio account](../../getting-started/studio/set-up-account.md) and, for the API, an [API key](../../getting-started/studio/api-keys.md).
* Have enough CHEQ in your account. Registering an agent, publishing its card, changing its keys and revoking credentials write to the ledger. So does issuing a credential when a new status list is needed. The portal shows an estimate before most of these steps.
* Use an organisation DID created in cheqd Studio since 7 December 2026. Earlier DIDs cannot sign agent credentials, and the API returns `409` with the code `issuer_engine_unsupported`.

{% hint style="info" %}
Send an `Idempotency-Key` header, such as a new UUID, with each `POST` and `DELETE` request. If the connection fails, send the same request with the same key. You then get the first result, and nothing is issued twice.
{% endhint %}

## Related

* [Agent Toolkit](../../sdk/agent-toolkit/): packages to sign and verify A2A requests, and to verify AP2 mandates.
* [Trust Registries for AI Agents](../../getting-started/ai-agents/): accredit organisations and agents in a chain of trust.
* [API reference](https://studio-api.cheqd.net/swagger/): every `/agents` endpoint and its fields.
