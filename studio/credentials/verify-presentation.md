---
description: Verify W3C Verifiable Presentations using cheqd Studio.
---

# Verify Presentation

A Verifiable Presentation is a collection of multiple Verifiable Credentials that are being presented by a `holder` to a `verifier`. In addition to checking whether the Credentials are untampered, Verifiable Presentation verification also checks that the `holder` subject DID is valid.&#x20;

## Step 1: Obtain Presentation to Verify

To verify a Presentation, you can either pass the full VP-JWT string or a JSON object, as presented by the holder.

## Step 2: Configure Verification Parameters

The user is able to set verification parameters to filter whether they want to verify certain aspects of a Presentation, including:

<details>

<summary>verifyStatus</summary>

* true (indicates that the user wants to verify the Credential Statuses within the Presentation, requiring a credentialStatus property to be present in at least one Credential within the Presentation)
* false (Default. Indicates that the user does not want to verify the Credential Status.)&#x20;

</details>

<details>

<summary>fetchRemoteContexts</summary>

When dealing with JSON-LD type Verifiable Credentials you also MUST provide the proper contexts within a Credential body. Set this to `true` ONLY if you want the `@context` URLs to be fetched in case they are a custom context.

* true
* false (default)

</details>

Pass these as query parameters, for example `/presentation/verify?verifyStatus=true`.

We recommend that you also send these fields in the request body:

<details>

<summary>challenge (recommended)</summary>

A new, random value that you give to the holder for each request. The holder includes it when creating the Presentation, for example with the `challenge` field of the `/presentation/create` API. When you send the same value here, a Presentation made for another challenge fails. This stops an old Presentation from being used again.

</details>

<details>

<summary>verifierDid (optional)</summary>

The DID of the verifier that the Presentation was made for. When you send it, a Presentation made for another verifier fails.

</details>

For example:

```json
{
  "presentation": "eyJhbGciOiJFZERTQSIsInR5cCI6IkpXVCJ9...",
  "challenge": "3f9c1b7e-6a52-4c0e-9d1f-8b2a7c5e4d10"
}
```

## Step 3: Execute the API

Use the API below to verify a Presentation. If you set `verifyStatus` to `true`, check `revoked`, `suspended` and `valid` in the response as well as `verified`. See [Verify Credential](verify-credential.md#read-the-status-as-well-as-verified).

{% openapi-operation spec="cheqd-studio-api" path="/presentation/verify" method="post" %}
[Broken link](broken-reference)
{% endopenapi-operation %}
