---
description: >-
  Update the indices of a Bitstring Status List as a DID-Linked Resource (DLR)
  on cheqd, using cheqd Studio.
---

# Update Bitstring Status List

The `/credential-status/update/unencrypted` API enables users to update the indices of a Status List. This may be useful for revoking Credentials in bulk, rather than submitting individual `/credential/revoke` requests.

Send two query parameters:

* `listType`: `BitstringStatusList` or `StatusList2021`.
* `statusAction`: `revoke`, `suspend` or `reinstate`.

Send the body as `application/json`, with the positions to update in `indices`. For example, send this body to `/credential-status/update/unencrypted?listType=BitstringStatusList&statusAction=revoke`:

```json
{
  "did": "did:cheqd:testnet:7c2b990c-3d05-4ebf-91af-f4f4d0091d2e",
  "statusListName": "cheqd-employee-credentials",
  "indices": [10, 3199, 12109]
}
```

{% openapi-operation spec="cheqd-studio-api" path="/credential-status/update/unencrypted" method="post" %}
[Broken link](broken-reference)
{% endopenapi-operation %}
