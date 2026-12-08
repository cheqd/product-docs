---
description: >-
  Follow these steps to create your account on cheqd Studio and begin using our
  APIs securely.
---

# 👉 Set Up Your Account

The user is required to **Log In** to our **cheqd Studio** portal and then access their API key to authenticate with our APIs. The API key guards the API from unauthorized access and is required for both testnet and mainnet.

## Step 1: Get started with cheqd Studio

Go to **cheqd Studio** and choose **Create account**. New accounts start with a free 30-day trial.

<table data-card-size="large" data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><mark style="color:blue;"><strong>cheqd Studio</strong></mark></td><td>Create your account. You can then create API keys and use the testnet faucet.</td><td><a href="https://studio.cheqd.net/?action=register">https://studio.cheqd.net/?action=register</a></td></tr></tbody></table>

## Step 2: Create your account

cheqd Studio uses a [third party service called LogTo](https://logto.io/) to handle user authentication and login. You can create an account or sign in using:

* Email and password (we email you a verification code)
* Google single sign-on
* GitHub

Click **Sign In** or **Create Account** to continue.

<div align="left"><figure><img src="../../.gitbook/assets/Credential Service Sign In.png" alt="" width="375"><figcaption><p>Sign into your account</p></figcaption></figure> <figure><img src="../../.gitbook/assets/Credential Service Sign up.png" alt="" width="375"><figcaption><p>Create a new account</p></figcaption></figure></div>

## Step 3: Create a new API key and authenticate with cheqd Studio APIs

Once signed in, open **Developers** in the left menu and create an API key.\
This key is required to authenticate with **cheqd Studio APIs** and protects your environment from unauthorized access.

<table data-card-size="large" data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><mark style="color:blue;"><strong>API keys</strong></mark></td><td>Create a new API key to authenticate with the cheqd Studio APIs.</td><td><a href="api-keys.md">api-keys.md</a></td></tr></tbody></table>

## Step 4: Get testnet CHEQ

New accounts start with no testnet CHEQ. Studio calls that write to testnet, such as creating a DID, return `402` until your account has some. If you use **Get started** to register an agent, or to issue credentials without an SDK, the portal requests 10,000 testnet CHEQ for you once. Otherwise, choose **Request testnet CHEQ** on the dashboard, or open **Account** > **Balances and faucet**. You can request tokens for your Studio account or for any other cheqd testnet address. See [Testnet Faucet](../../network/tools/testnet-faucet.md).

## Step 5: Start using cheqd

Get started with our tutorials for cheqd Studio functionality. If you are building with the [cheqd SDK](../../advanced/sdk/setup-the-cheqd-sdk.md) or another SDK instead, your Studio account also gives you free testnet CHEQ for any wallet: see [Testnet Faucet](../../network/tools/testnet-faucet.md).

<table data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><mark style="color:blue;"><strong>DIDs and Identity Keys</strong></mark></td><td>Create <code>did:cheqd</code> DIDs for credential issuers and for DID-Linked Resources</td><td><a href="../../studio/dids/create-did.md">create-did.md</a></td></tr><tr><td><mark style="color:blue;"><strong>Trust Registries</strong></mark></td><td>Create an end-to-end trusted ecosystem, using Trust Chains to build a full Trust Registry.</td><td><a href="../../studio/trust-registries/">trust-registries</a></td></tr><tr><td><mark style="color:blue;"><strong>Payments</strong></mark></td><td>Learn how verifier-pays-issuer payments work. Encrypted status lists are not supported in cheqd Studio for now.</td><td><a href="../../studio/payments/">payments</a></td></tr><tr><td><mark style="color:blue;"><strong>Status Lists</strong></mark></td><td>Create status lists, including Bitstring Status List and Token Status List</td><td><a href="../../studio/status-lists/">status-lists</a></td></tr><tr><td><mark style="color:blue;"><strong>Credentials</strong></mark></td><td>Issue and verify VC-JWT and JSON-LD credentials over REST API. For SD-JWT and AnonCreds, use an SDK such as Credo.</td><td><a href="../../studio/credentials/">credentials</a></td></tr><tr><td><mark style="color:blue;"><strong>Resources</strong></mark></td><td>Create custom resources for policies, presentation definitions, schemas and visual representations of credentials</td><td><a href="../../studio/did-linked-resources/">did-linked-resources</a></td></tr></tbody></table>

## Step 6: Choose a billing plan

New accounts start on a free 30-day trial of the Basic plan, which includes testnet access and the [testnet faucet](../../network/tools/testnet-faucet.md). The trial needs no card. To use mainnet, you need the Build plan ($99 a month). To change your plan, or to keep using cheqd Studio after the trial, open **Account** > **Plan and billing**. cheqd Studio billing uses [Stripe](https://stripe.com/au) as a payments processor, and you will be asked for card details when you choose a plan.
