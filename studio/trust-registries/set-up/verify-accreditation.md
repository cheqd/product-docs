---
description: Verify Verifiable Accreditations back to a Root of Trust using cheqd Studio.
---

# Verify Verifiable Accreditation

Users are able to **verify Verifiable Accreditations** to determine the validity of the accreditation, as well to traverse the trust chain to a root of trust.&#x20;

## Step 1: Issue Accreditation

Make sure you have already created at least one Verifiable Accreditation that you are able to query in the verify API.

<table data-card-size="large" data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><mark style="color:blue;"><strong>Issue Verifiable Accreditation</strong></mark></td><td>Issue a Verifiable Accreditation as a DID-Linked Resource from an "issuer" DID to a recipient "subject" DID.</td><td><a href="issue-accreditation.md">issue-accreditation.md</a></td></tr><tr><td></td><td></td><td></td></tr></tbody></table>

## Step 2: Use the Verify Accreditation API

Send the DID URL of the Accreditation in `didUrl`, and the DID that was accredited in `subjectDid`. For example:

```json
{
  "subjectDid": "did:cheqd:testnet:6af412d7-2f04-4e12-a424-e6719db487ad",
  "didUrl": "did:cheqd:testnet:b003df6f-ec8e-48dd-9a2b-7011c5cf0a5e?resourceName=accreditationToAttestTest&resourceType=VerifiableAccreditationToAttest"
}
```

Instead of `didUrl`, you can send `did` with either `resourceId`, or both `resourceName` and `resourceType`. To check whether the Accreditation has been revoked or suspended, add the query parameter `verifyStatus=true`.

{% openapi-operation spec="cheqd-studio-api" path="/trust-registry/accreditation/verify" method="post" %}
[Broken link](broken-reference)
{% endopenapi-operation %}

