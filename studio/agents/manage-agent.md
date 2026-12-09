---
description: >-
  Replace an agent's keys, change when a credential expires, and suspend, revoke
  or delete in cheqd Studio.
---

# Change or Stop an Agent

## Choose how to stop an agent

| To do this | Use | What others see |
| --- | --- | --- |
| Stop one permission | [Revoke a credential](#revoke-a-credential) | That credential is revoked on its status list |
| Pause changes in cheqd Studio and the agent's payment addresses | [Suspend the agent](#suspend-an-agent) | Payment addresses are suspended. Other credentials stay valid |
| Stop everything for good | [Delete the agent](#delete-an-agent) | All its credentials are revoked |

{% hint style="warning" %}
Suspending an agent does not stop its acts-for credential, tool scopes or spending mandates. To stop those, revoke them.
{% endhint %}

Revoking only works with services that read the status list. A service that keeps a copy of the list may accept the credential until it reads the list again. Payments already made are not affected.

## Revoke a credential

In the portal, open the agent, go to the **Authority** tab and select **Set limits and authority**. Then select **Revoke** next to the credential.

With the API:

1. Find the `id` of the credential with `GET /agents/{agentId}/authority`.
2. Send `DELETE /agents/{agentId}/authority/{grantId}`.

For a payment address, use `GET /agents/{agentId}/payment-addresses` and `DELETE /agents/{agentId}/payment-addresses/{bindingId}`.

Revoking cannot be undone, but you can issue a new credential. If the credential is already revoked, the API returns `409` with the code `already_revoked`.

## Change when a credential expires

In the portal, select **Change expiry** next to the credential. With the API, send this body to `PATCH /agents/{agentId}/authority/{grantId}`:

```json
{
  "expiresAt": "2027-06-30T23:59:59.000Z"
}
```

The date can be up to 365 days ahead. cheqd Studio issues a replacement credential and revokes the old one. Give the replacement to the agent, because the old one stops working. You cannot change the expiry of a credential that has expired or been revoked, or of a payment address.

## Replace a key

Replace a key if someone else may have a copy of it, or as part of your normal security routine. You can do this while the agent is suspended.

In the portal, open the agent and select **Rotate key** next to the key. With the API, get the `keyId` from `GET /agents/{agentId}/keys`, then send this body to `POST /agents/{agentId}/keys/rotate`:

```json
{
  "keyId": "did:cheqd:testnet:a1b2c3d4-0000-4000-8000-000000000001#key-1",
  "confirm": true
}
```

cheqd Studio makes a new key of the same type and updates the agent's DID on the ledger. It no longer signs with the old key. The old key stays in the DID Document, so that earlier signatures can still be checked.

After you replace a key:

* **Spending mandates** stay bound to the P-256 key they were issued for. If you replaced that key, revoke each mandate and issue it again.
* **Keys the agent holds itself** are not in the DID, so this does not change them. To replace one, see [Keys the Agent Holds](agent-held-keys.md#replace-a-key).
* **Agent card:** publish a new version, so that it is signed with the new key.
* **Your agent:** if it has its own copy of the old key, give it the new one.
* **Partners:** tell anyone who saved the old public key.

### If someone else may have the old key

Replacing the key is not enough, because any key listed in a DID Document can sign changes to it. Do these as well:

1. **Remove the old key from the DID.** Send `POST /did/update` with the agent's `did` and a `verificationMethod` list that leaves the old key out. See [Update a DID](../dids/update-did.md). Signatures made with the old key can then no longer be checked.
2. **Payment addresses:** revoke them and bind them again, because the old key signed them.

## Suspend an agent

In the portal, open the agent and select **Suspend**. With the API, send this body to `PATCH /agents/{agentId}`:

```json
{
  "status": "suspended"
}
```

While an agent is suspended:

* You cannot issue credentials to it, change when they expire, publish its card or add payment addresses.
* Its payment addresses are marked as suspended on the ledger.
* Its other credentials show as suspended in cheqd Studio, but **stay valid for anyone who checks them**.
* Its published card stays on the ledger.

To end the suspension, select **Reactivate**, or send `"status": "active"`. The payment addresses become valid again.

## Delete an agent

In the portal, open the agent and select **Delete**. With the API, send `DELETE /agents/{agentId}`.

cheqd Studio revokes all the agent's credentials and payment addresses, then removes the agent from your account. This cannot be undone. The agent's DID and its published cards stay on the ledger.

| Response | Meaning |
| --- | --- |
| `200` | The agent is deleted. |
| `202` | cheqd Studio is still revoking the credentials. When it has finished, `GET /agents/{agentId}` returns `404`. |

If a credential cannot be revoked, the agent is not deleted. Credentials that were already revoked stay revoked. Delete the agent again to finish.

## See what has changed

The **Activity** tab in the portal, and `GET /agents/{agentId}/activity`, list changes that were made in cheqd Studio, such as new credentials, revocations, key changes and card versions. They do not show what the agent did with other services.
