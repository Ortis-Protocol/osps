| | |
|---|---|
| **OSP** | 4 |
| **Title** | Node API |
| **Status** | Implemented |
| **Created** | 2026-12-28 |
| **Reference implementation** | `packages/indexer` (index), `packages/gateway` (metered access), `packages/signer` (account service), `packages/relay-sync` and the relay policy in `packages/cli` (write rules), `packages/nostr` (keys, binding), `packages/record-client` (a client for the index), all in [protocol](https://github.com/Ortis-Protocol/protocol); the identity provider in [auth](https://github.com/Ortis-Protocol/auth). |

# OSP-4: Node API

## Summary

A node is one community's set of servers. This spec describes what a client can ask a node and how: how to find the node's endpoints, how a member signs in, how to read the community's record, how to write to it, and how to receive updates as they happen.

A node does not have one API host. It has five surfaces, each built on an existing standard, and the node manifest (OSP-0) says where each one lives. A client that follows this spec works against any node without code written for that node.

The words MUST, SHOULD and MAY are used as in RFC 2119.

## Terms

- **Node**: the servers of one community, described by one manifest.
- **Member**: a person or organisation with an account the node has accepted. A **citizen** is a member who also holds the community's membership NFT (OSP-1).
- **Account**: the member's smart account on the node's chain, an EVM address. Signatures by an account are checked with ERC-1271, because a smart account has no private key of its own.
- **Nostr key**: the member's secp256k1 key for signing events (BIP-340). Its public half is written as 64 lowercase hex characters, or as an `npub`.
- **Event**: a signed Nostr event as defined in NIP-01.
- **Record**: all events the node's relay holds, plus the state of the node's contracts.

## 1. The surfaces

| Surface | Standard | Manifest field | Who may use it |
|---|---|---|---|
| Chain | EVM JSON-RPC | `chain`, `contracts` | Anyone reads. Writes need a transaction from an account. |
| Identity provider | OpenID Connect | `identity.idp` | Clients the node operator has registered |
| Relay | Nostr, NIP-01 over WebSocket | `services.chat.nostr.relay` | Anyone reads. Members write. |
| Index | HTTP, JSON | `services.indexer.publicRead` | Anyone, read only |
| Account service | HTTP, JSON | `identity.authBridge.signer.url` | Signed-in members. Optional. |

A sixth, optional surface sells large reads of the index for payment (section 7). It is declared in `services.metering` and served by the index host.

The chain and the relay hold the record. The index is a copy of the relay's events, built for searching. A node MUST NOT serve anything from the index that a reader could not also get from a relay.

## 2. Discovery

A client starts with one URL, the node's index.

`GET <index>/manifest` returns the node's manifest as JSON. The manifest names every other endpoint in the table above, the chain id, and the addresses of the node's contracts. Secrets appear in it only as references such as `$NAME` or `vault:path`, never as values, so the document is safe to publish.

A client MUST read endpoints from the manifest and MUST NOT derive them from the index host name. A surface whose manifest field is absent does not exist on that node.

A node without a public index has no discovery endpoint defined by this spec; its manifest has to reach the client some other way.

## 3. Identity and sign-in

A member has two keys: the account and the Nostr key. The account acts on-chain and proves who the member is. The Nostr key signs events. Sections 3.1 and 3.2 connect the two. Section 3.3 is how a client learns who a member is.

### 3.1 Deriving the Nostr key

The Nostr key is derived from a signature by the member's wallet, so the same wallet produces the same key on every device and in every client.

1. The wallet signs the message `Netizen Nostr-Identität v1` (EIP-191, UTF-8, no trailing newline).
2. The secret key is `(keccak256(signature) mod (n − 1)) + 1`, where `signature` is the raw signature bytes and `n` is the order of the secp256k1 group. The result is written as 32 big-endian bytes.
3. The public key is the BIP-340 x-only key of that secret.

The message is the same on every node. One wallet therefore has one Nostr identity across all nodes. The message MUST be reproduced byte for byte; any change gives every member a different key.

The wallet MUST sign deterministically (RFC 6979). A wallet that returns a different signature each time cannot be used for this derivation.

A client that derives the key holds the secret. It MUST NOT send the secret to the node or to any other server.

### 3.2 Binding the Nostr key to the account

Nobody can check from outside that a key was derived from a given wallet. So both keys sign the same statement, which proves one party controls both.

The statement is three lines joined by `\n`, with no trailing newline:

```
Netizen Nostr-Binding v1
account=<account address, lowercase>
npub=<npub of the Nostr key>
```

- The **Nostr half** is an event of kind `30078` (NIP-78) signed by the Nostr key. Its `content` is the statement. Its tags are `["d", "netizen:binding:v1"]` and `["netizen_account", "<account address, lowercase>"]`.
- The **account half** is the account's signature over the statement, valid under ERC-1271. A signature wrapped as in ERC-6492, for an account not yet deployed, is accepted.

The client sends both halves to the node's binding endpoint as one `POST` with a JSON body. A node that takes sign-ups from any client names the endpoint in the manifest, in `services.signup.url`. Without that field, the node takes no sign-ups from clients it does not know.

| Field | Value |
|---|---|
| `wallet` | The account address |
| `pubkey_hex` | The Nostr public key, 64 lowercase hex characters |
| `eth_signature` | The account half |
| `binding_event` | The Nostr half, as a complete event |
| `existing_only` | Optional. `true` asks only whether this account is already bound and never adds it, so signing in with a mistyped recovery phrase does not create an account |

The node checks the event's id and signature, checks that the statement in the event names the key that signed it, and checks the account signature on-chain. On success it answers `200` with `{"status":"registered","npub":"…","pubkey_hex":"…"}`. The status is `exists` when the same binding was already there.

| Status | Meaning |
|---|---|
| `400` | A field is missing or malformed, or one half does not verify. The body is `{"error":"<reason>"}`. The reason `stale` means the event's `created_at` is too far from the node's clock. |
| `403` | The binding was revoked. |
| `404` | `existing_only` was set and the account is not bound. |
| `409` | The Nostr key is already bound to another account, or the account to another key. |
| `429` | A limit was reached. |
| `503` | The chain could not be reached. The client SHOULD retry. |

The endpoint at `services.signup.url` MUST NOT replace an existing binding: an old signature that is still valid could otherwise take over a member's write access. It MUST refuse a binding event that is too old; the reference node allows 600 seconds. Membership is not checked at registration; the relay checks it on every write (section 5.1).

Accounts cost nothing to make, so an open endpoint SHOULD limit new accounts per connection and per day. The manifest MAY state the limits as `services.signup.perConnection` and `services.signup.perDay`. The node SHOULD also give members who are not citizens a lower rate limit (section 5.1).

**Leaving.** The holder of the key can have the binding removed. The client publishes a request to vanish (NIP-62, kind `62`) that names the node's relay, then sends the same event as `{"vanish_event": …}` to `<services.signup.url>/forget`. The node answers `200` with `{"status":"forgotten"}`. A revoked binding is kept and the answer is `403`; otherwise the same account could register again.

### 3.3 Signing in

A client learns who a member is through the node's identity provider, a standard OpenID Connect provider. Its discovery document is at `identity.idp.discovery`.

| Setting | Value |
|---|---|
| Flow | Authorization code |
| PKCE | Required |
| Client authentication | `client_secret_basic` |
| Scopes | `openid`, `email`, `profile`, `netizen` |

On the provider's own page the member signs a Sign-In with Ethereum message (EIP-4361). The provider accepts it only if the message's domain is the issuer's host, its chain id is the node's chain, its nonce was issued by the provider and has not been used, and the signature is valid for the address: a plain signature for a key-held address, ERC-1271 for a smart account.

The `sub` claim is the member's account address in lowercase. The `netizen` scope adds:

| Claim | Meaning |
|---|---|
| `netizen:citizen` | The account holds the membership NFT |
| `netizen:attester` | The account holds the attester NFT |
| `netizen:tier` | The member's tier, if any |
| `netizen:actor_type` | `human` or `agent` |
| `groups` | Group names derived from the claims above |

The provider reads `netizen:citizen` and `netizen:attester` from the chain when it issues the token. A client that needs the current value MUST read the contract itself; the claim is as old as the token.

A client that only reads, or that only writes events with the member's own Nostr key, does not need to sign in.

**Access tokens for the account service.** A client that will call the account service adds `resource=<identity.authBridge.signer.url>` to the authorization request (RFC 8707). The provider then issues the access token as a JWT whose `aud` is that URL without a trailing slash, whose `scope` is `netizen`, and which carries `netizen_class` (`citizen`, `agent` or `org`) and `netizen_step_up` (a boolean). The provider issues tokens for this one resource only and rejects any other `resource` value.

## 4. Reading

### 4.1 The index

All index endpoints answer `GET`, need no key or account, and send `Access-Control-Allow-Origin: *`.

| Path | Returns |
|---|---|
| `/events` | Events that match a query |
| `/stats` | Event counts and the newest timestamp, by source node and kind |
| `/manifest` | The node's manifest |
| `/media/<sha256>` | A media file by the SHA-256 of its bytes, as 64 lowercase hex characters. A file extension after the hash is allowed and ignored. |
| `/health` | `{"ok":true,"node":"<node id>"}` |

**Query parameters of `/events`.** Parameters marked *list* take values separated by commas.

| Parameter | Type | Matches |
|---|---|---|
| `ids` | list | Event ids |
| `kinds` | list of integers | Event kinds |
| `authors` | list | Author public keys, hex |
| `e` | list | Events with an `e` tag of that value |
| `p` | list | Events with a `p` tag of that value |
| `a` | list | Events with an `a` tag of that value. Case is preserved. |
| `d` | list | Replaceable events with that `d` tag |
| `since` | Unix seconds | `created_at` at or after |
| `until` | Unix seconds | `created_at` at or before |
| `node` | string | Events this node learned from the node with that id |
| `q` | string | Full-text search of `content`. Every word must occur; words are not stemmed. |
| `limit` | integer | Default 50, maximum 200 |

Values within one parameter are alternatives. Different parameters must all match. The index ignores a value it cannot parse; it does not answer `400`.

Results are ordered by `created_at`, newest first. There is no cursor. To page, a client repeats the query with `until` set to the `created_at` of the last event it received and drops the ids it has already seen.

**Response.**

```json
{
  "node": "<node id>",
  "count": 1,
  "maxLimit": 200,
  "source": "index",
  "events": [
    {
      "id": "…", "pubkey": "…", "kind": 1, "created_at": 1766900000,
      "content": "…", "tags": [["t", "…"]], "sig": "…",
      "node_id": "<node id>", "source": "<relay url>"
    }
  ]
}
```

Each event carries the seven NIP-01 fields unchanged, plus two fields the index adds: `node_id`, the node whose record the event belongs to, and `source`, the relay it was read from. `created_at` and `kind` are JSON numbers.

**What the index guarantees.**

- It verifies each event's id and signature before storing it.
- For replaceable kinds (0, 3, 10000–19999, and 30000–39999 per `d` tag) it serves only the newest version, with ties decided as in NIP-01.
- It honours deletion requests (kind 5, NIP-09) made by the event's own author, and does not serve a deleted event again if a relay offers it later.
- It indexes only the kinds listed in `services.indexer.kinds`.

**Freshness.** The index reads the relays on a timer (`services.indexer.ingestIntervalSeconds`), so a new event can be missing for that long. One case is exempt: a query by `ids` that finds nothing in the index is passed to the relays, and a result from there is marked `"source": "relay (not yet indexed)"`. Responses from `/events` may be cached for 15 seconds.

**Errors.** An unknown path answers `404` with `{"error":"not found","endpoints":[…]}`. A failed query answers `500` with `{"error":"query failed"}` and no further detail.

### 4.2 The relay

The relay accepts `REQ` subscriptions from anyone, without authentication, as in NIP-01. It is the source for everything the index serves, and the only source for kinds the index does not list.

### 4.3 The chain

Membership, votes, the treasury and the organisation register are contract state. A client reads them through any RPC endpoint for the chain in `chain.chainId`, at the addresses in `contracts`. What the contracts mean is defined by OSP-1, OSP-2, OSP-3 and OSP-14, not here.

### 4.4 Checking what was read

An event's id is the hash of its content and its signature covers that id. A client SHOULD verify both for any event it shows as a member's statement or acts on. With that check a client does not have to trust the index, or the node, about what a member said.

Media needs no signature: a client can hash the bytes it received and compare the result with the hash in the path.

## 5. Writing

There are two kinds of write. A statement is an event sent to the relay. An action with on-chain effect, such as a vote or a payment, is a transaction from the member's account. A node offers no third way to change the record.

### 5.1 Events

A client signs an event with the member's Nostr key and sends it to the relay as an `EVENT` message. The relay answers with `OK`, as in NIP-01.

The relay accepts an event only if all of the following hold:

1. The author is on the node's member list. A key is on the list when it has a valid binding (section 3.2) that has not been revoked.
2. The kind is one the node accepts from members.
3. If the kind is reserved for citizens, the author's account holds the membership NFT.
4. The event is no larger than the node's size limit.
5. The author is within the node's rate limit. Deletions (kind 5) and requests to vanish (kind 62) are never rate-limited.

Some kinds are reserved for the node's own keys, which sign the community's public datasets (OSP-12, OSP-13). A member's event of such a kind is refused.

Two kinds of event are accepted from a key that is not on the member list: an event an app key signs for a member (OSP-16), and a sealed event addressed to a member (kind 1059; OSP-20, section 4.3).

A refusal is an `OK` message with `false` and a reason. The reason begins with `blocked:` when the event will never be accepted as it is, and with `rate-limited:` when the client may send it again later. A client MUST decide by this prefix and MUST NOT parse the rest of the text.

The node rebuilds its member list from the bindings and the chain at intervals. A new member's first write can therefore be refused for a short time after registration, and a revoked member's writes can be accepted for a short time after revocation.

The reference policy uses these values. A node may choose others, and a client MUST NOT depend on them:

| Rule | Value |
|---|---|
| Kinds accepted from members | 0, 1, 5, 6, 7, 11, 16, 62, 1059, 1111, 2101, 24133, 30023, 30078, 30402, 31922, 31923 |
| Kinds reserved for citizens | 11 |
| Kinds reserved for the node's own keys | 2100, 32100–32108, 32110, 32111 |
| Largest event | 65 536 bytes |
| Rate limit per author | 20 at once, refilled at 120 per hour |
| Rate limit per author who is not a citizen, on a node with open sign-up | 10 at once, refilled at 30 per hour |

### 5.2 Transactions

Members hold smart accounts, so a transaction is an ERC-4337 user operation for EntryPoint v0.7, sent to a bundler for the node's chain. A client whose member holds their own key builds, signs and submits the operation itself and needs nothing from the node.

A node MAY run an **account service** that holds a key for the member and pays for gas. It is the surface at `identity.authBridge.signer.url`. Every request carries `Authorization: Bearer <access token>`, with a token issued as in section 3.3.

| Request | Does |
|---|---|
| `POST /v1/accounts` | Creates the member's account if there is none. Returns its addresses, the member's Nostr public key and `npub`, and the data needed to deploy the account with its first operation. Repeating the call returns the same account. |
| `GET /v1/accounts/me` | Returns the same addresses and deployment data. `404` if the member has no account. |
| `POST /v1/sign/message` | Body `{"message":"…"}`. Returns `{"signature":"…"}`. |
| `POST /v1/sign/userop` | Body `{"chainId":<number>,"userOperation":{…}}`. Returns `{"signature":"…","userOpHash":"…"}`. |
| `POST /v1/sponsor` | Body `{"chainId":<number>,"userOperation":{…}}`. Returns `paymasterAndData` and the gas limits to put into the operation, so that the node pays for it. |
| `POST /v1/export` | Returns the member's private key. Needs a token with `netizen_step_up` set to `true`. |

The service signs an operation only if its `sender` is the caller's own account. It computes the operation's hash itself and never signs a hash supplied by the client. A sponsorship is valid for ten minutes and counts against a daily budget the node sets per chain.

Errors have the body `{"error":"<text>","code":"<CODE>"}`:

| Status | Code | Meaning |
|---|---|---|
| `401` | `UNAUTHORIZED` | No token, or the token did not verify |
| `403` | `FORBIDDEN_POLICY` | The node's policy does not allow this request |
| `403` | `RATE_LIMITED` | Too many requests; try again later |
| `403` | `STEP_UP_REQUIRED` | The request needs a step-up token |
| `403` | `BUDGET_EXHAUSTED` | The node will not pay for this operation now |
| `404` | `NOT_FOUND` | No such path, no account, or the node does not sponsor on this chain |
| `413` | `PAYLOAD_TOO_LARGE` | The body is too large |
| `500` | `INTERNAL` | The request failed |

A request with a missing or malformed body field answers `400` with `{"error":"<text>"}` and no code.

## 6. Live updates

The relay is the node's live channel. A client keeps a `REQ` subscription open and receives each matching event as the relay accepts it. This spec defines no other push channel.

The index is not live; a client that only uses the index polls it. Section 7 describes a paid stream of everything new to the index.

## 7. Metered access

Reading at human scale is free. A node MAY charge for reading at machine scale. It does so with x402: a request without payment answers `402` with the price, and the same request with a signed payment in the `X-PAYMENT` header is served. The paid endpoints are on the index host, and `services.metering` declares the token, the prices and the address that is paid.

| Path | Returns |
|---|---|
| `/bulk/events` | Up to 10 000 events per request (default 1 000). Takes `kinds`, `authors`, `since`, `until`, `node`, `q`, `limit` and `cursor`; a request with `ids`, `e`, `p` or `d` answers `400` before any payment. The response carries `nextCursor`, or `null` at the end. |
| `/export` | Every event, optionally filtered by `kinds`, as one JSON object per line |
| `/firehose` | A payment returns `{"pass":"…","connect":"…"}`. The pass is valid for 24 hours. `GET /firehose?pass=…` is a `text/event-stream` in which each `data:` line is one event newly added to the index. |
| `/metering/stats` | Free. Totals, revenue by endpoint and the share owed to authors. |
| `/pay` | Free. A page for a person who wants to pay by hand. |

The `402` body is `{"x402Version":1,"error":"…","accepts":[…],"payLink":"…"}`, where `accepts` holds one payment requirement with the scheme `exact`. A served request carries the settlement result in the `X-PAYMENT-RESPONSE` header. A payment authorization is accepted once.

A member can ask the node to leave their events out of paid responses. Those events remain in the free index and on the relay.

## 8. Versions

- The manifest field `nsp` is the version of the protocol the node follows. It is `"0"` today. A client MUST refuse a manifest whose `nsp` it does not know.
- The account service carries its version in the path (`/v1`). A change that breaks clients gets a new path.
- The index and the metered endpoints have no version in the path. Within one `nsp` version they change only by addition: new paths, new query parameters, new response fields.
- A client MUST ignore response fields and manifest fields it does not know.
- Event kinds and tags are versioned by the specs that define them.

## 9. What is not part of the Node API

A node may run more services than this spec names, and its apps may use them. They are outside the protocol, and a client written against this spec cannot rely on them:

- The node's application database (`services.backend`) and anything served from it: ranked feeds, notifications, push, drafts, private profile fields.
- Direct messages between members. A sealed event to one member or one group is part of the protocol and is defined in OSP-20.
- The workspace services under `services.workspace`.
- The bridge between a mini-app and the app that hosts it (OSP-5).

Anything a community wants other clients to see has to be on the relay or on the chain.

## Open points

1. **Two ways to register.** Open sign-up runs on the Röbel node since 2026-12-30. The reference deployment's own app still registers through a function of the application database, which is not in the manifest and does replace an earlier binding.
2. **Clients are registered by the operator.** The identity provider has no registration for third-party clients and no consent screen; every registered client is treated as the node's own. A third-party client can read everything and can write events with a key the member gives it, but it cannot offer sign-in until the operator adds it.
3. **Delegated keys are described elsewhere.** Section 5.1 covers events signed by the member's own key. A member can also give an app a limited key of its own; the extra rules for the relay and the index are in OSP-16.
4. **The free index has no cursor** and no version in its path.
5. **Media can be read but not uploaded** through any endpoint in this spec.
6. **Agents cannot sign in.** The claims `netizen:actor_type` and `netizen_class` reserve the value `agent`; the provider issues only `human` and `citizen`.
7. **The reference client covers part of this spec.** It derives the key, binds it and writes events as described here. It does not use the account service, and it reads most of what it shows from the application database, not from the index.
