---
description: >-
  Preview: let an agent register a key that it makes and keeps itself, so that
  its KYA-OS delegations and AP2 mandates are bound to that key.
---

# Keys the Agent Holds (Preview)

{% hint style="warning" %}
**Preview, coming soon.** Keys that an agent holds itself, and the [KYA-OS delegations](kya-os-delegations.md) that use them, are not released in cheqd Studio yet. The details on this page may change before they are.
{% endhint %}

## What an agent-held key is

When you [register an agent](register-agent.md), cheqd Studio creates its DID and holds the private keys for it. Studio signs with those keys when it acts for the agent.

An agent-held key is different. The agent makes the key pair and keeps the private key, for example in a secrets store where it runs. It proves to cheqd Studio that it holds the key, and Studio records the **public** key. Studio never receives or stores the private key, and it never signs with it.

An agent can register two keys of its own:

| Key | Used for |
| --- | --- |
| One Ed25519 key | [KYA-OS delegations](kya-os-delegations.md). A delegation names this key as its subject. |
| One P-256 key | [AP2 spending mandates](set-permissions.md#spending-mandates). A mandate is bound to this key in its `cnf` claim. |

## Why use one

A credential that is bound to a key can only be used by whoever holds that key. When the key is one that only the agent holds:

* A copy of a delegation or mandate is not enough to use it. A service that checks the binding refuses whoever presents it without the key.
* The agent can present its mandates and delegations itself. You do not need to export a key from cheqd Studio and give it to the agent.
* cheqd Studio cannot sign as the agent with this key, because it does not have it.

## Before you start

* An agent registered in cheqd Studio. You need its `agentId`.
* An API key, or a session in the portal, with the `update:agent` permission to register a key, and `read:agent` to list keys.
* Code that runs where the agent keeps its private key. The examples below use [jose](https://github.com/panva/jose) for TypeScript and [PyJWT](https://pyjwt.readthedocs.io/) for Python.

There is no ledger write, so registering a key costs no CHEQ.

## Register a key

### In the portal

Open the agent. Under **Keys this agent holds**, select **Add a key the agent holds**, or **Add or replace a key** if it already has one. Choose the key type and select **Get a challenge**.

The page shows the challenge and code in TypeScript and Python that signs it. Run the code where the agent keeps its key. Then either paste the signed proof into the page and select **Send the proof**, or have the agent send the proof to cheqd Studio itself and select **The agent has sent it: check**.

### With the API

#### 1. Get a challenge

Send this body to `POST /agents/{agentId}/own-keys/challenge`:

```json
{
  "type": "Ed25519",
  "purpose": "register"
}
```

`type` is `Ed25519` or `P-256`. `purpose` is `register` for the agent's first key of that type, or `replace` to replace the key it has.

The response is `201`:

```json
{
  "type": "Ed25519",
  "typ": "studio-agent-key-proof+jwt",
  "alg": "EdDSA",
  "claims": {
    "aud": "<the cheqd Studio API address>",
    "acct": "<your account id>",
    "sub": "<agentId>",
    "purpose": "register",
    "nonce": "<challenge id>",
    "iat": 1796800000
  },
  "expiresAt": "2026-12-09T12:05:00.000Z"
}
```

The challenge can be used once, and it expires after 5 minutes. `claims` names cheqd Studio, your account, the agent and the purpose, so a proof made for one of them cannot be used for another.

#### 2. Sign the challenge with the agent's key

The proof is a compact JWS:

* The header has exactly three members: `alg` from the challenge (`EdDSA` for Ed25519, `ES256` for P-256), `typ` set to `studio-agent-key-proof+jwt`, and `jwk` with the **public** key only.
* The payload is `claims`, exactly as cheqd Studio sent it.
* It is signed with the agent's private key.

{% tabs %}
{% tab title="TypeScript (jose)" %}
```typescript
// npm install jose
import { SignJWT, exportJWK, generateKeyPair } from 'jose';

// Once: make the key where the agent runs, and store the private key safely.
// For a P-256 key, use generateKeyPair('ES256') instead.
const { publicKey, privateKey } = await generateKeyPair('Ed25519', { extractable: true });
const jwk = await exportJWK(publicKey); // public members only

// challenge: the JSON body of the response to step 1
const proof = await new SignJWT(challenge.claims)
  .setProtectedHeader({ alg: challenge.alg, typ: challenge.typ, jwk })
  .sign(privateKey);
```
{% endtab %}

{% tab title="Python (PyJWT)" %}
```python
# pip install "pyjwt[crypto]"
import json
import jwt
from cryptography.hazmat.primitives.asymmetric import ed25519
from jwt.algorithms import OKPAlgorithm

# Once: make the key where the agent runs, and store the private key safely.
# For a P-256 key, use ec.generate_private_key(ec.SECP256R1()) and ECAlgorithm.
private_key = ed25519.Ed25519PrivateKey.generate()
public_jwk = json.loads(OKPAlgorithm.to_jwk(private_key.public_key()))

# challenge: the JSON body of the response to step 1
proof = jwt.encode(
    challenge["claims"],
    private_key,
    algorithm=challenge["alg"],
    headers={"typ": challenge["typ"], "jwk": public_jwk},
)
```
{% endtab %}
{% endtabs %}

Never put the private key, or a JWK with its `d` member, in the header or anywhere in the request.

#### 3. Send the proof

Send this body to `POST /agents/{agentId}/own-keys`:

```json
{
  "proof": "eyJhbGciOiJFZERTQSIsInR5cCI6InN0dWRpby1hZ2VudC1rZXktcHJvb2Yrand0IiwiandrIjp7Li4ufX0.eyJhdWQiOi4uLn0.c2lnbmF0dXJl"
}
```

The response is `201` with the key:

```json
{
  "type": "Ed25519",
  "didKey": "did:key:z6MkhaXgBZDvotDkL5257faiztiGiC2QtKLGpbnnEGta2doK",
  "publicKeyJwk": { "kty": "OKP", "crv": "Ed25519", "x": "..." },
  "thumbprint": "...",
  "provedAt": "2026-12-09T12:01:00.000Z"
}
```

`didKey` is the key as a `did:key`. A KYA-OS delegation names the Ed25519 one as its subject.

The agent can send the proof itself, with an API key of your account. The API key acts for the whole account, so keep it where the agent's private key is kept, and out of prompts and logs. If you would rather not give the agent an API key, use the portal: the agent only needs to sign the challenge.

This request does not take an `Idempotency-Key`. If the connection fails, do not send the same proof again, because its challenge has been used. Check `GET /agents/{agentId}/own-keys` first, and ask for a new challenge if the key is not listed.

### Errors

| Status | `code` | Meaning |
| --- | --- | --- |
| `400` | `key_proof_invalid` | The proof was refused. It is not a compact JWS, its `typ` or `alg` is wrong, its header has members other than `alg`, `typ` and `jwk`, its signature does not verify with the key in its header, or its claims are missing or do not match the challenge (another service, account, agent, purpose or key type). Also when the challenge is unknown, used or expired, and when the public key is not a valid point or is a weak Ed25519 key. Nothing was registered. |
| `400` | `invalid_request` | The header holds a private key, the key is not Ed25519 or P-256, or `x` and `y` are not 32 bytes of unpadded base64url. |
| `404` | `not_found` | No such agent in your account. |
| `409` | `key_in_use` | This key has been registered before, for this agent or any other, including a key that was replaced. Make a new key for each agent, and a new one to replace a key. |
| `409` | `conflict` | `register` when the agent already has a key of that type, or `replace` when it has none. |

## List the keys

`GET /agents/{agentId}/own-keys` returns the keys in use, at most one of each type:

```json
{
  "keys": [
    {
      "type": "Ed25519",
      "didKey": "did:key:z6Mk...",
      "publicKeyJwk": { "kty": "OKP", "crv": "Ed25519", "x": "..." },
      "thumbprint": "...",
      "provedAt": "2026-12-09T12:01:00.000Z"
    }
  ]
}
```

A key that was replaced is not listed. The agent's **Activity** tab, and `GET /agents/{agentId}/activity`, show each key that was added.

These keys are separate from the keys in the agent's DID, which `GET /agents/{agentId}/keys` lists. See [the limits](#limits).

## Replace a key

Replace the agent's key if it may have been copied, if it is lost, or as part of your normal security routine. Make a new key, ask for a challenge with `"purpose": "replace"`, and register it as above. There is no way to remove the agent's key without replacing it.

Replacing a key moves nothing that names the old key, and revokes nothing for you. The response lists what still names the old key:

```json
{
  "type": "Ed25519",
  "didKey": "did:key:z6MkNEW...",
  "replaced": {
    "didKey": "did:key:z6MkOLD...",
    "liveGrants": [
      { "grantId": "2f6e0b4c-0000-4000-8000-000000000001", "grantType": "delegation" }
    ]
  }
}
```

`liveGrants` are the delegations and mandates, not revoked and not expired, whose subject or `cnf` is the old key. For each of them:

* **A KYA-OS delegation:** [revoke it](manage-agent.md#revoke-a-credential) and grant it again. Its expiry cannot be changed: that returns `409` with the code `agent_key_replaced`.
* **A spending mandate:** revoke it and issue it again, or [change its expiry](manage-agent.md#change-when-a-credential-expires). The replacement is bound to the agent's current P-256 key.

If the old key may be in someone else's hands, revoke these grants straight away. Until you do, they still work for whoever holds the old key.

## Spending mandates bound to the agent's key

Once the agent has a P-256 key of its own, every new [spending mandate](set-permissions.md#spending-mandates) is bound to it: the mandate's `cnf` claim holds that public key.

```json
{
  "cnf": {
    "jwk": { "kty": "EC", "crv": "P-256", "x": "...", "y": "..." }
  }
}
```

Until the agent has a P-256 key of its own, mandates are bound to the P-256 key in its DID, which cheqd Studio holds. Mandates that were issued before the agent registered its key stay bound to the key they name. To bind one to the agent's key, revoke it and issue it again, or change its expiry.

In the portal, the mandate form shows which key a new mandate will be bound to.

### The Key Binding JWT

To use a mandate, the agent presents it to a merchant with a Key Binding JWT signed by its own P-256 key, with `ES256`. The Key Binding JWT covers one merchant and one transaction:

| Claim | Value |
| --- | --- |
| `aud` | The merchant that the agent is paying |
| `nonce` | A value the merchant gave for this payment |
| `iat` | When the agent signed it |
| `transaction_data` | The hash of the closed mandate: the payment being made |
| `sd_hash` | The hash of the mandate as presented. SD-JWT libraries add it. |

[Issue a mandate presentation](../../sdk/agent-toolkit/ap2/issue-mandate-presentation.md) shows the format. You have the mandate already, so start at step 2 of that page, and sign with the agent's own P-256 private key.

### What the merchant checks

The merchant does the [checks in Set Limits and Permissions](set-permissions.md#what-the-merchant-or-payment-service-checks), with one difference: the agent's own key is **not** in its DID. The merchant takes the key from the mandate's `cnf`, which the organisation signed, and checks the Key Binding JWT with that key. It cannot find this key in the agent's DID Document, so it must not require the key to be there, and it must not accept a key from anywhere other than `cnf`.

A merchant that saves the agent's key between payments should expect it to change. After the agent replaces its key, new mandates carry the new key in `cnf`.

## Limits

* **Holder binding is only as good as the service that checks it.** A KYA-OS server with holder binding `off`, which is the default in `@kya-os/mcp`, or `warn`, accepts a copy of a delegation from anyone who has it. Keep delegations short.
* **Replacing a key does not move existing delegations or mandates.** They name the old key until you revoke them and grant them again, or change a mandate's expiry. cheqd Studio lists them and revokes nothing for you.
* **Merchants pin the key from `cnf`.** A mandate is bound to the key in its `cnf` when it is issued. Mandates issued earlier keep the key they name.
* **Agent-held keys are not in the agent's DID Document.** Rotating the DID's keys does not change them, and nobody can find them by resolving the DID. A service learns the key from the credential: the delegation's subject, or the mandate's `cnf`.
* **cheqd Studio cannot recover a lost key.** It never had the private key. Register a new one and grant again.
