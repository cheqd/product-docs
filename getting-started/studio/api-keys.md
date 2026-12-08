---
description: Generate API Keys to securely authenticate with cheqd Studio APIs.
---

# 🗝️ API Keys

API keys are unique data strings used to authenticate a user and enable access to privileged operations on cheqd Studio APIs. cheqd Studio APIs use API keys as the mechanism to **authenticate client requests**. A few account actions, such as deleting your account, need you to sign in to the portal instead. Your API key should be kept confidential and secure at all times.

* Authentication is required for all API requests; without it, the requests will fail.
* All API requests must be made over HTTPS.

{% hint style="info" %}
### 🚧Keep Your API Keys Safe

Because our API keys allow access to cheqd Studio APIs, you must keep them secure at all times.

* Ensure your API key is always stored securely as soon as it is initially generated.
* Make sure to copy your API key into a secure place, such as a Password Manager.
* Never share it or record it in a publicly accessible medium (client-side code, public repositories, etc.).

**Caution:** If you lose secure control of your API keys, your entity may not be able to access your created DIDs, DID-Linked Resources or Credential Payments.
{% endhint %}

## Step 1: Sign into cheqd Studio

Follow the tutorial here to get started with your cheqd Studio account.

<table data-card-size="large" data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><mark style="color:blue;"><strong>Set up your account</strong></mark></td><td>Get started with cheqd Studio, setting up your account and selecting a Billing Plan.</td><td><a href="set-up-account.md">set-up-account.md</a></td></tr></tbody></table>

## Step 2: Generate API key

Open **Developers** in the left menu of cheqd Studio. Under **Create a key**:

1. Enter a name, so you can recognise the key later.
2. Choose when it expires: 30 days, 90 days, 6 months or 1 year (the default), or a date up to 2 years away.
3. Select **Create key** and copy the key straight away. The portal shows it in full only once.

A key stops working on its expiry date, and requests that use it then return `401`. You can have up to 10 active keys. Every key has full access to your account's API, so revoke keys you no longer use on the same page.

{% hint style="info" %}
Create, list and update API keys in the portal, not with another API key. From cheqd Studio 3.21.1, an API key can only read and revoke itself, and other API key calls return `403`.
{% endhint %}

### Get a key from the command line

If you use the [cheqd SDK quickstart](https://github.com/cheqd/cheqd-sdk-quickstart), run `npm run 00:login`. It opens your browser so that you can sign up, then saves a new key to `.env` as `STUDIO_API_KEY`. To sign in to an existing account, run `npm run 00:login -- --signin`. A key created this way expires after 30 days.

## Step 3: Use your API key to authenticate with cheqd Studio APIs

Send your API key in the `x-api-key` header of every request. For example, this request returns your account details:

```bash
curl https://studio-api.cheqd.net/account \
  -H "x-api-key: $STUDIO_API_KEY"
```

To try the API in your browser, open the [API reference](https://studio-api.cheqd.net/swagger/), select **Authorize** and paste your API key. What you can do depends on your plan: the Basic plan covers testnet, and mainnet needs the Build plan.

## Step 4: Start using cheqd

Get started with our tutorials for cheqd Studio functionality.

<table data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><mark style="color:blue;"><strong>DIDs and Identity Keys</strong></mark></td><td>Create <code>did:cheqd</code> DIDs for credential issuers and for DID-Linked Resources</td><td><a href="../../studio/dids/create-did.md">create-did.md</a></td></tr><tr><td><mark style="color:blue;"><strong>Trust Registries</strong></mark></td><td>Create an end-to-end trusted ecosystem, using Trust Chains to build a full Trust Registry.</td><td><a href="../../studio/trust-registries/">trust-registries</a></td></tr><tr><td><mark style="color:blue;"><strong>Payments</strong></mark></td><td>Learn how verifier-pays-issuer payments work. Encrypted status lists are not supported in cheqd Studio for now.</td><td><a href="../../studio/payments/">payments</a></td></tr><tr><td><mark style="color:blue;"><strong>Status Lists</strong></mark></td><td>Create status lists, including Bitstring Status List and Token Status List</td><td><a href="../../studio/status-lists/">status-lists</a></td></tr><tr><td><mark style="color:blue;"><strong>Credentials</strong></mark></td><td>Issue and verify VC-JWT and JSON-LD credentials over REST API. For SD-JWT and AnonCreds, use an SDK such as Credo.</td><td><a href="../../studio/credentials/">credentials</a></td></tr><tr><td><mark style="color:blue;"><strong>Resources</strong></mark></td><td>Create custom resources for policies, presentation definitions, schemas and visual representations of credentials</td><td><a href="../../studio/did-linked-resources/">did-linked-resources</a></td></tr></tbody></table>
