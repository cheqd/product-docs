---
description: Update a did:cheqd Decentralized Identifier (DID) using cheqd Studio.
---

# Update a DID

Users are able to update DID Documents for various reasons, such as to include a new section (such as `service`) or to rotate the `verificationMethod` or `authentication` keys within the DID Document.&#x20;

With the `/did/update` API, users are able to input either:

1. &#x20;The specific section(s) of the DID Document to be updated (`service`, `verificationMethod` or `authentication`); or
2. The full updated DID Document body.

{% hint style="info" %}
For the `/did/update` function, users are recommended to use the `application/json` request format for the API.
{% endhint %}

## Example Request formats

#### Update Service Section

To update individual sections of the DID Document, users are able to pass only the section they would like to update. For example, users may often want to update the `service` section to add or change a `serviceEndpoint`:

```json
{
  "did": "did:cheqd:mainnet:71e24492-e62c-4e55-a581-007a6e36e881",
  "service": [
      {
        "id": "did:cheqd:mainnet:71e24492-e62c-4e55-a581-007a6e36e881#website",
        "type": "LinkedDomains",
        "serviceEndpoint": [
          "https://example.com"
        ]
      }
    ]
}
```

The above request format will replace the `service` section of the existing DID Document with the new section. No extra information, such as the verificationMethod or `authentication` keys need to be passed with the request, because cheqd Studio custodies the keys on behalf of the user.&#x20;

#### Rotate Keys

Users may regularly want to rotate the keys used to control the DID. First, [create the new key](create-identity-keys.md) in the same cheqd Studio account. Studio can only sign with keys that your account holds.

Then pass the full DID Document with the new key in `verificationMethod`, `authentication` and `assertionMethod`. DIDs created by cheqd Studio list their key under `assertionMethod` too, and credentials are signed with that key.

```json
{
  "didDocument": {
    "@context": [
      "https://www.w3.org/ns/did/v1",
      "https://w3id.org/security/suites/ed25519-2018/v1"
    ],
    "id": "did:cheqd:mainnet:71e24492-e62c-4e55-a581-007a6e36e881",
    "controller": [
      "did:cheqd:mainnet:71e24492-e62c-4e55-a581-007a6e36e881"
    ],
    "verificationMethod": [
      {
        "id": "did:cheqd:mainnet:71e24492-e62c-4e55-a581-007a6e36e881#key-2",
        "type": "Ed25519VerificationKey2018",
        "controller": "did:cheqd:mainnet:71e24492-e62c-4e55-a581-007a6e36e881",
        "publicKeyBase58": "4sjwZ3VGWupJ26ytxjhU6LhjKiPrHV5reZbaNseyHtf8"
      }
    ],
    "authentication": [
      "did:cheqd:mainnet:71e24492-e62c-4e55-a581-007a6e36e881#key-2"
    ],
    "assertionMethod": [
      "did:cheqd:mainnet:71e24492-e62c-4e55-a581-007a6e36e881#key-2"
    ]
  }
}
```

{% hint style="info" %}
To update any other section, such as `alsoKnownAs`, `assertionMethod`, `keyAgreement` or `capabilityDelegation`, pass the full DID Document. They cannot be updated on their own.&#x20;
{% endhint %}

### Pass full updated DID Document body

Users may alternatively want to update the DID Document body in full, and pass the updated DID Document to the API. For example:

```json
{
  "didDocument": {
    "@context": [
      "https://www.w3.org/ns/did/v1",
      "https://w3id.org/security/suites/ed25519-2018/v1"
    ],
    "id": "did:cheqd:mainnet:71e24492-e62c-4e55-a581-007a6e36e881",
    "controller": [
      "did:cheqd:mainnet:71e24492-e62c-4e55-a581-007a6e36e881"
    ],
    "verificationMethod": [
      {
        "id": "did:cheqd:mainnet:71e24492-e62c-4e55-a581-007a6e36e881#key-1",
        "type": "Ed25519VerificationKey2018",
        "controller": "did:cheqd:mainnet:71e24492-e62c-4e55-a581-007a6e36e881",
        "publicKeyBase58": "4sjwZ3VGWupJ26ytxjhU6LhjKiPrHV5reZbaNseyHtf8"
      }
    ],
    "authentication": [
      "did:cheqd:mainnet:71e24492-e62c-4e55-a581-007a6e36e881#key-1"
    ],
    "assertionMethod": [
      "did:cheqd:mainnet:71e24492-e62c-4e55-a581-007a6e36e881#key-1"
    ],
    "service": [
      {
        "id": "did:cheqd:mainnet:71e24492-e62c-4e55-a581-007a6e36e881#website",
        "type": "LinkedDomains",
        "serviceEndpoint": [
          "https://example.com"
        ]
      }
    ]
  }
}
```

The document you pass replaces the existing one, so include every section you want to keep. This method may be better for users wanting to update larger portions of the DID Document, or for having full visibility over the updated body.

## Get started with the API below

Use the `/did/update` API below to pass your DID Document update as a request, using either the full body or a specific section.

{% openapi-operation spec="cheqd-studio-api" path="/did/update" method="post" %}
[Broken link](broken-reference)
{% endopenapi-operation %}
