---
description: Query Bitstring Status List entries or indices using cheqd Studio.
---

# Check Bitstring Status List

Using the `/credential-status/check` API, users are able to query specific Credential indices within a Status List to ascertain whether the Credential is revoked, suspended or currently valid.

## Step 1: Set parameters for check

Send the request body as `application/json`. Form requests are refused, because `index` must be a number.

### Query parameters

<details>

<summary>listType (required)</summary>

The type of the Status List:

* BitstringStatusList
* StatusList2021

</details>

<details>

<summary>statusPurpose (required)</summary>

The purpose of the status list that has already been created on-ledger. Can be:

* revocation
* suspension
* message (`BitstringStatusList` only)

</details>

### Request body

<details>

<summary>did (required)</summary>

DID of the Status List publisher, or the DID linked to the Status List resources. For example:

```json
did:cheqd:testnet:7bf81a20-633c-4cc7-bc4a-5a45801005e0
```

</details>

<details>

<summary>statusListName (required)</summary>

The name of the existing Status List resource to be checked. For example:

<pre><code> employmentCredentialRevocationList
 </code></pre>

</details>

<details>

<summary>index (required)</summary>

The index within the bitstring that the user wants to query. For example:

<pre><code> 10
 </code></pre>

For a `BitstringStatusList`, you can send a list of `indices`, or `indexRangeStart` and `indexRangeEnd`, instead.

</details>

<details>

<summary>statusListCredential (required for BitstringStatusList)</summary>

The DID URL of the Status List. This is the `statusListCredential` value in the `credentialStatus` section of the Credential.

</details>

### Example: Bitstring Status List

Send this body to `/credential-status/check?listType=BitstringStatusList&statusPurpose=revocation`:

```json
{
  "did": "did:cheqd:testnet:7bf81a20-633c-4cc7-bc4a-5a45801005e0",
  "statusListName": "employmentCredentialRevocationList",
  "statusListCredential": "did:cheqd:testnet:7bf81a20-633c-4cc7-bc4a-5a45801005e0?resourceName=employmentCredentialRevocationList&resourceType=BitstringStatusListCredential",
  "index": 10
}
```

In the response, `valid` is `true` when the Credential is neither revoked nor suspended. `status` is the value held in the list: `0` is valid, `1` is revoked and `2` is suspended, unless you set your own messages for the list.

### Example: StatusList2021

Send this body to `/credential-status/check?listType=StatusList2021&statusPurpose=revocation`:

```json
{
  "did": "did:cheqd:testnet:7bf81a20-633c-4cc7-bc4a-5a45801005e0",
  "statusListName": "employmentCredentialRevocationList",
  "index": 10
}
```

In the response, `revoked` (or `suspended`, for a suspension list) says whether the Credential has that status.

## Step 2: Execute the API request

Execute the API request using the API below:

{% openapi-operation spec="cheqd-studio-api" path="/credential-status/check" method="post" %}
[Broken link](broken-reference)
{% endopenapi-operation %}
