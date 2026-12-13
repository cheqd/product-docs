---
description: >-
  Preview: issue a KYA-OS delegation bound to a key the agent holds, and check
  it on an MCP server with @kya-os/mcp and holder binding enforced.
---

# KYA-OS Delegations (Preview)

{% hint style="warning" %}
**Preview, coming soon.** KYA-OS delegations are switched off in cheqd Studio until they are released. Until then, `POST /agents/{agentId}/authority` with `"grantType": "delegation"` returns `403` with the code `feature_disabled`, and the portal does not offer them. Revoking a delegation always works. The details on this page may change before release.
{% endhint %}

A KYA-OS delegation says that your organisation lets an agent use named scopes, for example `read:invoices`, on servers that follow [KYA-OS](https://github.com/decentralized-identity/kya-os-mcp). An MCP server that receives the delegation checks it with the [`@kya-os/mcp`](https://www.npmjs.com/package/@kya-os/mcp) library before it runs a tool.

cheqd Studio binds each delegation to an Ed25519 key that the agent holds itself. A server that enforces holder binding runs the tool only when the caller proves, on that call, that it holds the key. A copy of the delegation on its own is refused.

## Before you start

* The agent has registered an Ed25519 key of its own. See [Keys the Agent Holds](agent-held-keys.md).
* The organisation DID that issues the delegation has an Ed25519 key under `assertionMethod`.
* An API key, or a session in the portal, with the `issue:agent-authority` permission. Revoking needs `revoke:agent-authority`.
* Enough CHEQ in your account. The first delegation from an organisation DID publishes a status list on the ledger, and each revocation updates it.

## Issue a delegation

In the portal, open the agent, go to the **Authority** tab, select **Set limits and authority** and open the **Data and tools** step. The form shows which of the agent's keys the delegation will name, and asks you to add one if the agent has none.

With the API, send this body to `POST /agents/{agentId}/authority`:

```json
{
  "grantType": "delegation",
  "scopes": ["read:invoices"],
  "expiresAt": "2026-12-10T12:00:00.000Z"
}
```

* `scopes`: 1 to 50 names, each 1 to 128 characters. A server matches them exactly, so use the names that the server uses.
* `expiresAt`: required, and no more than 365 days ahead. Give a delegation the shortest life that works. See [Limits](#limits).
* `issuerDid`: optional. Without it, the organisation that the agent acts for signs the delegation.

The response is `201`:

```json
{
  "grant": {
    "id": "2f6e0b4c-0000-4000-8000-000000000001",
    "grantType": "delegation",
    "status": "active",
    "summary": "Delegation (KYA-OS), depth 1",
    "expiresAt": "2026-12-10T12:00:00.000Z"
  },
  "credential": {
    "format": "jwt",
    "value": "eyJhbGciOiJFZERTQSIsInR5cCI6IkpXVCIsImtpZCI6Ii4uLiJ9..."
  },
  "label": "untested"
}
```

`credential.value` is the delegation. Give it to the agent. You can download it again later with `GET /agents/{agentId}/authority/{grantId}/credential`.

| Status | `code` | Meaning |
| --- | --- | --- |
| `403` | `feature_disabled` | Delegations are switched off in this cheqd Studio. |
| `409` | `agent_key_required` | The agent has no Ed25519 key of its own. [Register one](agent-held-keys.md#register-a-key), then try again. |
| `409` | `agent_key_replaced` | The agent replaced its key while the delegation was being issued. Try again. |
| `409` | `issuer_key_unsupported` | The issuer DID has no Ed25519 key under `assertionMethod`. |

### What is in a delegation

The delegation is a KYA-OS `DelegationCredential` as a compact VC-JWT, signed with `EdDSA` by the organisation's Ed25519 key.

| Field | Value |
| --- | --- |
| `iss`, `vc.issuer` | The organisation DID |
| `sub`, `vc.credentialSubject.id`, `delegation.subjectDid` | The agent's own Ed25519 key, as a `did:key` |
| `delegation.constraints.scopes` | The scopes you granted |
| `delegation.constraints.notAfter`, `exp` | When it expires |
| `delegation.metadata.agentDid` | The agent's `did:cheqd`, so that a server can find its agent card. KYA-OS does not check it. |
| `vc.credentialStatus` | A `BitstringStatusListEntry` on a revocation list that cheqd Studio publishes under the organisation DID |

cheqd Studio only issues delegations from your organisation to the agent. It never issues a delegation from one agent to another.

## Check a delegation on an MCP server

A server that accepts delegations from cheqd Studio needs four things:

1. **The organisations it trusts**, in `trustedRootIssuers`. Without this, `@kya-os/mcp` would accept a delegation that anyone signed.
2. **A `did:cheqd` resolver**, to get the organisation's keys.
3. **A status list check** that reads the Bitstring status lists cheqd Studio publishes, and checks their `eddsa-jcs-2022` proof. Build it from `createRevocationChecker` and `createStatusListProofVerifier`. The library's `CheqdStatusListResolver` reads StatusList2021 lists only, and cannot read these.
4. **`holderBinding: 'enforce'`.** The default, `off`, accepts the delegation from anyone who has a copy.

This was checked with `@kya-os/mcp` 1.23.0 and `@modelcontextprotocol/sdk` 1.32.2:

```typescript
import { McpServer } from '@modelcontextprotocol/sdk/server/mcp.js';
import { NodeCryptoProvider, RuntimeFetchProvider, toMcpToolCallback, withKyaOs } from '@kya-os/mcp';
import { createRevocationChecker, createSafeFetch, createStatusListProofVerifier } from '@kya-os/mcp/card';
import { cheqdResolver, createDidCheqdResolver } from '@kya-os/mcp/cheqd';
import { z } from 'zod';

const resolverUrl = 'https://resolver.cheqd.net/1.0/identifiers/';
const organisationDid = 'did:cheqd:testnet:...'; // the DID that issues your delegations

// Reads the organisation's Bitstring status list and checks its proof
const check = createRevocationChecker({
  fetch: createSafeFetch(),
  verifyStatusList: createStatusListProofVerifier({
    didResolver: createDidCheqdResolver(new RuntimeFetchProvider(), { resolverUrl }),
  }),
});
const statusListResolver = {
  checkStatus: async (status: never, context?: never) => {
    const answer = await check(status, context);
    if (!answer.revoked) return false;
    if (answer.code === 'delegation_revoked') return true;
    // A list that could not be read or trusted is not a revocation: fail closed
    throw new Error(`status list not usable: ${answer.reason}`);
  },
};

const server = new McpServer({ name: 'invoices', version: '1.0.0' });
const kyaos = await withKyaOs(server, {
  crypto: new NodeCryptoProvider(),
  delegation: {
    didResolvers: { cheqd: cheqdResolver({ resolverUrl }) },
    statusListResolver: statusListResolver as never,
    trustedRootIssuers: [organisationDid],
    holderBinding: 'enforce',
    maxChainLength: 1, // cheqd Studio issues no re-delegations
  },
});

const listInvoices = kyaos.wrapWithDelegation(
  'list_invoices',
  { scopeId: 'read:invoices', consentUrl: 'https://example.com/ask-for-access' },
  async (args: Record<string, unknown>) => ({
    content: [{ type: 'text' as const, text: `Invoices for ${args.customer}` }],
  })
);

server.registerTool(
  'list_invoices',
  {
    description: 'Lists invoices',
    // Declare the KYA-OS arguments, or the MCP SDK drops them before the gate sees them
    inputSchema: {
      customer: z.string(),
      _kyaos_delegation: z.unknown().optional(),
      _kyaos_proof: z.unknown().optional(),
    },
  },
  toMcpToolCallback(listInvoices as never) as never
);
// Call withKyaOs before server.connect(transport)
```

With this, the server refuses a call when:

* the delegation was not signed by a trusted organisation, or has been changed since it was signed;
* it has expired, or its entry on the status list is set (`delegation_revoked`);
* the status list cannot be read or its proof does not verify;
* the scope is not in the delegation;
* there is no request proof, or the proof was not made by the delegation's key, for this tool, these arguments and this server, or it was sent before (`holder_binding_failed`);
* the organisation's key that signed it is no longer under `assertionMethod` in its DID (`key_not_authorized`).

The library's default stores for nonces and grants work in one process only. A server with more than one instance needs shared stores: see the `@kya-os/mcp` README.

### What the agent sends

On each call, the agent sends the delegation in `_kyaos_delegation`, and a request proof in `_kyaos_proof`. It makes the proof with `generateRequestProof`, signed by its own Ed25519 key, for the tool name, the call's arguments and the server's DID:

```typescript
import { NodeCryptoProvider, generateRequestProof } from '@kya-os/mcp';

// The agent's own key, as a JWK. didKey is the did:key that cheqd Studio returned when it was registered.
const b64 = (value: string) => Buffer.from(value, 'base64url').toString('base64');
const identity = {
  did: didKey,
  kid: `${didKey}#${didKey.slice('did:key:'.length)}`,
  privateKey: b64(privateJwk.d),
  publicKey: b64(privateJwk.x),
};

const args = { customer: 'c-1' };
const proof = await generateRequestProof({
  identity,
  crypto: new NodeCryptoProvider(),
  audience: serverDid, // the server's DID: call its _kyaos tool with { action: 'identity' }
  toolName: 'list_invoices',
  args,
});

await client.callTool({
  name: 'list_invoices',
  arguments: { ...args, _kyaos_delegation: delegationJwt, _kyaos_proof: proof },
});
```

Each proof has a new nonce and can be used once. Make a new one for every call.

### A runnable example

The `agents/agent-held-key` folder of [cheqd Studio examples](https://github.com/cheqd/studio-examples) has all of this in one project: the agent makes and registers its key, and an MCP server in `enforce` mode runs the tool for the agent and refuses a copy of its delegation. Its tests run offline.

## Revoke a delegation

[Revoke it](manage-agent.md#revoke-a-credential) like any other credential: `DELETE /agents/{agentId}/authority/{grantId}`. cheqd Studio sets its entry on the status list and signs the list again. A server that reads the list refuses the delegation from then on. Deleting the agent revokes all its delegations.

## Change when a delegation expires

Send `PATCH /agents/{agentId}/authority/{grantId}` with a new `expiresAt`, as for [other credentials](manage-agent.md#change-when-a-credential-expires). cheqd Studio issues a replacement that names the same key and revokes the old one. Give the replacement to the agent.

If the agent has replaced its key since the delegation was issued, the change is refused with `409` and the code `agent_key_replaced`. Revoke the delegation and grant it again.

## When keys change

* **The agent replaces its key.** Its delegations still name the old key, and cheqd Studio does not revoke them. The response to the replacement lists them: [revoke each one and grant it again](agent-held-keys.md#replace-a-key). Until you do, they work for whoever holds the old key, and not for the agent's new key.
* **The organisation replaces its key.** KYA-OS refuses a delegation whose signing key is no longer under the organisation's `assertionMethod`. Grant the delegations again after the change, or keep the old key listed until they expire. cheqd Studio signs the organisation's status lists again with its new key.

## Limits

* **Holder binding is up to the server.** With `holderBinding` set to `off`, the default, or `warn`, a server accepts a copy of a delegation from anyone who has it. Keep expiries short, and ask the servers your agent uses whether they enforce holder binding.
* **Replacing the agent's key does not move its delegations.** Revoke them and grant them again.
* **The agent's key is not in its DID Document.** A server learns it from the delegation's subject, a `did:key`. `delegation.metadata.agentDid` links to the agent's DID, but KYA-OS does not check that link.
* **A server must read the status list to see a revocation.** A server that caches the list may accept a revoked delegation until it reads the list again.
* **No re-delegation.** cheqd Studio issues root delegations only. Whether a server accepts a longer chain is the server's choice (`maxChainLength`).
* **`label: "untested"`.** cheqd Studio marks delegations as untested while KYA-OS support is in preview.
