---
description: Manually Top Up Your Account with CHEQ.
---

# 🪙 Token Top Up

Network fees for ledger writes are paid in CHEQ from your cheqd Studio account. Your account needs enough CHEQ on the network you use before you call any API that writes to the ledger, e.g:

1. Creating, Updating or Deactivating DIDs
2. Creating or updating Status Lists
3. Creating Trust Registries
4. Creating other DID-Linked Resources

## Step 1: Locate your cheqd address (for CHEQ)

Your addresses are shown in the portal under **Account** > **Balances and faucet**. The following API also returns them:

* `customer.customerId` identifies your cheqd Studio account.
* `paymentAccount.testnet` and `paymentAccount.mainnet` are the cheqd addresses that pay for your transactions on each network.

{% openapi src="https://raw.githubusercontent.com/cheqd/studio/main/src/static/swagger-api.json" path="/account" method="get" expanded="true" %}
[https://raw.githubusercontent.com/cheqd/studio/main/src/static/swagger-api.json](https://raw.githubusercontent.com/cheqd/studio/main/src/static/swagger-api.json)
{% endopenapi %}

## Step 2: Adding CHEQ tokens to your account

If an account has too little CHEQ to pay the fee, API calls such as creating a DID return `402`. To add CHEQ tokens, follow the steps for your network:

<details>

<summary>Mainnet</summary>

* Mainnet needs the Build plan. Choose it under **Account** > **Plan and billing**.
* You then need to [setup your wallet](../../network/wallets/) which is able to hold CHEQ tokens. Follow the [tutorial here to set up your Keplr wallet](../../network/wallets/keplr-setup.md).
* You will then need to [get CHEQ tokens from any of the listed providers here](https://cheqd.io/get-involved/).
* You will need to send CHEQ tokens from your new cheqd Wallet account to your `paymentAccount.mainnet` address.

</details>

<details>

<summary>Testnet</summary>

* A new cheqd Studio account starts with no testnet CHEQ. If you use **Get started** to register an agent, or to issue credentials without an SDK, the portal requests 10,000 testnet CHEQ for you once. Otherwise, follow the step below to fund your account.
* Add free CHEQ tokens to your account [via our Testnet Faucet](../../network/tools/testnet-faucet.md). Log in to [cheqd Studio](https://studio.cheqd.net/), open **Account** in the left menu, select **Balances and faucet** and request testnet tokens. Choose **My account** to fund your cheqd Studio testnet account, or **A different address** to fund another cheqd testnet address. The faucet needs an active Basic or Build plan, or the trial.

</details>

Once you have successfully created an account and have topped up your CHEQ tokens, you are ready to get started!

## Step 3: Continue using cheqd

Get started with our tutorials for cheqd Studio functionality.

<table data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><mark style="color:blue;"><strong>DIDs and Identity Keys</strong></mark></td><td>Create <code>did:cheqd</code> DIDs for credential issuers and for DID-Linked Resources</td><td><a href="../../studio/dids/create-did.md">create-did.md</a></td></tr><tr><td><mark style="color:blue;"><strong>Trust Registries</strong></mark></td><td>Create an end-to-end trusted ecosystem, using Trust Chains to build a full Trust Registry.</td><td><a href="../../studio/trust-registries/">trust-registries</a></td></tr><tr><td><mark style="color:blue;"><strong>Payments</strong></mark></td><td>Learn how verifier-pays-issuer payments work. Encrypted status lists are not supported in cheqd Studio for now.</td><td><a href="../../studio/payments/">payments</a></td></tr><tr><td><mark style="color:blue;"><strong>Status Lists</strong></mark></td><td>Create status lists, including Bitstring Status List and Token Status List</td><td><a href="../../studio/status-lists/">status-lists</a></td></tr><tr><td><mark style="color:blue;"><strong>Credentials</strong></mark></td><td>Issue and verify VC-JWT and JSON-LD credentials over REST API. For SD-JWT and AnonCreds, use an SDK such as Credo.</td><td><a href="../../studio/credentials/">credentials</a></td></tr><tr><td><mark style="color:blue;"><strong>Resources</strong></mark></td><td>Create custom resources for policies, presentation definitions, schemas and visual representations of credentials</td><td><a href="../../studio/did-linked-resources/">did-linked-resources</a></td></tr></tbody></table>
