---
description: >-
  Publish multiple revocation or suspension updates, or rotate encryption keys
  using cheqd Studio.
hidden: true
---

# Bulk Update or Rotate Encryption Keys

{% hint style="warning" %}
**Encrypted status lists are not supported in cheqd Studio for now.** Creating one returns `410`. Create an [unencrypted status list](../status-lists/bitstring-status-list/create-status-list.md) instead. This page is kept for reference.
{% endhint %}

The `/credential-status/update/encrypted` API enables users to update the indices of a Status List or rotate the encryption keys. This may be useful for revoking Credentials in bulk, rather than submitting individual `/credential/revoke` requests.

When a new encrypted Status List resource is published, this will also encrypt the latest version with a new set of encryption keys. This may therefore be used to rotate encryption keys, even if the listed indices are kept the same.

{% openapi-operation spec="cheqd-studio-api" path="/credential-status/update/encrypted" method="post" %}
[Broken link](broken-reference)
{% endopenapi-operation %}
