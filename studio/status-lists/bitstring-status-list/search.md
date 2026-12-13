---
description: >-
  Search and filter for Bitstring Status List DID-Linked Resources (DLRs) using
  cheqd Studio.
---

# Search Bitstring Status List

The `/credential-status/search` API allows users to search for specific entries of a Status List on the cheqd network. For example, if there are multiple Status Lists associated with the same DID, the search functionality allows applications to make requests only to a specified Status List.&#x20;

## Step 1: Set Status List Search Filters

All four query parameters are required:

<details>

<summary>did (required)</summary>

This is the DID of the publisher of the Status List. The Status List entries will be DID-Linked Resources associated with this DID.

</details>

<details>

<summary>statusPurpose (required)</summary>

This is the type of Status List to be queried. The options are:

* revocation
* suspension

</details>

<details>

<summary>statusListName (required)</summary>

This is the name of the Status List. Alongside the statusPurpose, this will uniquely identify a version of the Status List.

</details>

<details>

<summary>listType (required)</summary>

This is the format of the Status List. The options are:

* BitstringStatusList
* StatusList2021

</details>

## Step 2: Hit the API

Execute the filters from Step 1 on the API below:

{% openapi-operation spec="cheqd-studio-api" path="/credential-status/search" method="get" %}
[Broken link](broken-reference)
{% endopenapi-operation %}
