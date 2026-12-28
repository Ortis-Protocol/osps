| | |
|---|---|
| **OSP** | 16 |
| **Title** | Delegated App Keys |
| **Status** | Draft |
| **Created** | 2026-12-28 |
| **Reference implementation** | In [protocol](https://github.com/Ortis-Protocol/protocol): `packages/nostr` (`appkeys.ts`: grants, delegated events, the checks), `packages/relay-sync` (the relay's app key list, deletions), the relay policy in `packages/cli`, `packages/indexer`. No client implements section 7 yet, and no node runs this code yet. |

# OSP-16: Delegated App Keys

## Summary

Today an app that writes events for a member has to hold the member's Nostr key (OSP-4, section 5.1). That key signs everything the member says on every node, and it cannot be changed without the member losing their identity. Handing it to a third-party app is not acceptable.

This spec lets a member give an app a key of its own. The app key can sign only the kinds of event the member allowed, only until a date the member set, and the member can end it at any time. Events signed by the app key count as the member's.

The model follows Farcaster's app keys: the member's identity stays in one place, and each app gets a separate key that the identity vouches for.

The words MUST, SHOULD and MAY are used as in RFC 2119. Terms are those of OSP-4.

## Scope

This spec covers events only. It does not let an app act on-chain for a member; that is done with session keys on the member's smart account and is outside this spec.

It does not cover sign-in either. An app that needs to know who a member is uses the identity provider (OSP-4, section 3.3).

## 1. The app key

An app key is a Nostr key (secp256k1, BIP-340) that the app generates and keeps.

- An app MUST generate a separate key for each member. A key shared between members would let the app's operator, or anyone who steals the key, write as all of them at once.
- An app SHOULD generate a separate key for each installation, so that the member can end one device without ending the others.
- The app key has no profile and is never shown as an author.

## 2. The grant

A grant is an event of kind `32120`, signed by the member's Nostr key. It is replaceable per `d` tag, so the member holds at most one grant per app key, and publishing a new version replaces the earlier one.

| Tag | Required | Value |
|---|---|---|
| `d` | yes | The app key's public key, 64 lowercase hex characters |
| `p` | yes | The same public key, so that a relay filter on `#p` finds the grant |
| `k` | yes, one or more | One tag per allowed kind, as a decimal string |
| `from` | yes | Unix seconds. The grant applies to events with `created_at` at or after this time. |
| `until` | yes | Unix seconds. The grant applies to events with `created_at` before this time. |
| `ended` | no | Unix seconds. Set by the member to end the grant early. |
| `name` | no | The app's name, for display |
| `r` | no | The app's URL |

The `content` is empty.

Example:

```json
{
  "kind": 32120,
  "pubkey": "<member key>",
  "created_at": 1766900000,
  "tags": [
    ["d", "<app key>"],
    ["p", "<app key>"],
    ["k", "1"], ["k", "7"], ["k", "1111"],
    ["from", "1766900000"],
    ["until", "1774676000"],
    ["name", "Stadtgespräch"],
    ["r", "https://stadtgespraech.example"]
  ],
  "content": "",
  "id": "…", "sig": "…"
}
```

**Kinds that can be granted.** A grant MAY list any regular kind, that is a kind below 10000, except:

- `0` and `3`. They are replaceable per signing key, so a version signed by an app key would not replace the member's own.
- `5` and `62`. Section 5 says what an app key may delete. Only the member can ask to vanish.
- Kinds the node reserves for its own keys.

A grant MUST NOT list replaceable kinds (10000–19999, 30000–39999). Such an event belongs to the key that signed it, so the member could not edit it from another app. This includes kind `32120` itself: an app key cannot grant.

A grant that lists a kind it may not list is invalid as a whole.

**The grant is the proof.** A grant stays on the relay after `until` or `ended` has passed. It is what shows, later, that an old event was written with the member's permission. For this reason a grant MUST NOT carry a NIP-40 `expiration` tag.

**Grants are public.** Anyone can read which apps a member has given a key to.

## 3. Delegated events

A delegated event is an event signed by an app key that carries the tag

```
["onbehalf", "<member key, 64 lowercase hex characters>"]
```

exactly once, with exactly these two elements. Apart from that tag it is an ordinary event of its kind.

Naming the member in the event matters. A grant alone would let any member claim another member's app key, and with it that member's events. The event says whom it speaks for, and the grant says the member agrees; both are needed.

### 3.1 When a delegated event is valid

Let `E` be an event signed by key `K` with the tag `["onbehalf", M]`. `E` is a valid delegated event of `M` when all of the following hold:

1. `E` has a valid id and signature.
2. There is a grant `G`: an event of kind `32120` with a valid signature by `M` whose `d` tag is `K`. If several versions exist, `G` is the newest (NIP-01).
3. `G` is itself valid under section 2.
4. `G` has a `k` tag for the kind of `E`, or `E` is a deletion request (kind 5, section 5).
5. `from` ≤ `E.created_at` < `until`, and, if `G` has `ended`, `E.created_at` < `ended`.
6. `M` has not deleted `G` (section 4).

Anyone can check these rules with the two events alone. A reader that cannot find a grant MUST treat the event as invalid.

A newer version of a grant applies to every event of the app key, old and new. If the member removes a kind from the grant, the app key's earlier events of that kind stop being valid.

### 3.2 Authorship

A valid delegated event of `M` is a statement by `M`.

- A client MUST show `M` as the author, with `M`'s profile, and SHOULD show the app's `name` next to it.
- A client MUST NOT show an invalid delegated event as a statement by `M`. It SHOULD not show it at all.
- A reply, reaction or mention that refers to the author of a delegated event refers to `M` and uses `M` in its `p` tag.

A Nostr client that does not implement this spec shows the app key as the author, without a name. Members should know this before they give a key to an app whose events they want seen outside the community's own clients.

## 4. Ending a grant

A member can end a grant in two ways.

**Stop.** The member publishes a new version of the grant with an `ended` tag. The app key can write nothing with a later `created_at`. Everything it wrote before stays valid. This is the normal way to stop using an app.

**Remove.** The member deletes the grant with a deletion request (kind 5, NIP-09) whose `a` tag is `32120:<member key>:<app key>`. From then on no event of the app key is valid. The relay and the index MUST delete the app key's events that carry `["onbehalf", M]` and MUST refuse them if they are offered again. This is the way to react to a stolen app key.

A removal is final. A grant that the member publishes later for the same app key has no effect, on the relay or in the index. The app generates a new key.

## 5. Deleting delegated events

- An app key MAY delete events it signed itself. The deletion request is a delegated event of kind `5`: it carries the `onbehalf` tag and its `created_at` lies inside the grant's window. A grant does not need to list kind `5` for this.
- A member MAY delete any valid delegated event of theirs with a deletion request signed by the member's key. The relay and the index MUST honour it, although NIP-09 by itself covers only events of the signing key.
- A member's request to vanish (kind 62) covers the member's delegated events and grants.

## 6. What a node does

### 6.1 The relay

The relay accepts kind `32120` from members, subject to its usual size and rate limits. A grant that is invalid under section 2 has no effect: the node does not act on it, and readers ignore it.

The relay accepts an event signed by a key that is not on the member list only if all of the following hold at the time the event arrives:

1. The event carries exactly one `onbehalf` tag, and the member it names is on the member list.
2. The event is valid under section 3.1.
3. The grant has not ended: the current time is before `until` and, if present, before `ended`.
4. `created_at` is within 600 seconds of the current time.
5. The kind is one the node accepts from members. If the kind is reserved for citizens, the named member is a citizen.
6. The event is within the node's size limit.
7. The named member is within their rate limit. Delegated events count against the member's own limit; an app key has none of its own.

Rule 4 is what makes "stop" safe. Without it, someone holding a stopped app key could sign an event dated before `ended` and have it accepted. With it, an honest relay holds only delegated events that arrived while their grant was active.

A refusal uses the prefixes of OSP-4, section 5.1.

The node works out which grants are in force at intervals, as it does for the member list. A new grant, a stop or a removal can therefore take a few minutes to reach the relay. During that time the index still applies section 3.1 exactly, so an event the relay accepted after a stop is never served.

A node MAY limit how long a grant may run and how many grants a member may have.

### 6.2 The index

- The index MUST verify a delegated event under section 3.1 before storing it, and MUST stop serving it when it stops being valid.
- `/events` gains the parameter `member`, a list of public keys. It matches events signed by one of those keys and valid delegated events on their behalf. The parameter `authors` keeps its meaning and matches the signing key only.
- An index that lists kind `1` or any other kind that can be granted MUST also index kind `32120`.

### 6.3 Federation

A node that mirrors delegated events from a peer (OSP-9) MUST also mirror kind `32120`. Without the grant it cannot check the events and treats them as invalid.

A mirrored event did not pass this node's relay, so rule 4 of section 6.1 was applied by the peer, not here. Trusting a peer's record includes trusting that.

## 7. How an app gets a grant

The app key is useless until the member has signed a grant for it. Only software that holds the member's key can do that: the member's own client.

The request uses Nostr remote signing (NIP-46), with the app key as the client key:

1. The app generates the app key and shows the member a `nostrconnect://` URI, as a link or a QR code. The URI carries the app key, the app's `name` and `url`, a relay, and `perms=sign_event:32120`.
2. The member opens it in their client. The app sends a `sign_event` request with the unsigned grant.
3. The client shows the member the app's name and URL, the kinds in plain words, and the end date. It MUST NOT sign without the member's explicit approval, and it MUST refuse a request whose `d` tag is not the key that sent the request.
4. The client signs the grant, returns it, and publishes it to the node's relay.

The remote-signing messages (kind 24133) are signed by the app key, which is not a member key, so the node's relay refuses them. The relay in the URI therefore has to be one that both sides can write to.

The connection is needed once. After the grant is published the app works without the member's client.

A member's client SHOULD list the member's grants, with name, kinds and end date, and offer both ways to end each one.

A client MAY create a grant in other ways, for example for an app key the member pastes in. The rules for what it shows and asks still apply.

## 8. Security

- **A stolen app key** can write the granted kinds until the grant ends, at the member's rate limit. It cannot change the member's profile, delete the member's own events, grant other keys, act on-chain or be used on another member. The member removes the grant and everything the key wrote is deleted.
- **A dishonest app** can do the same with the key it was given. The approval screen is the member's only protection; the kinds and the end date have to be readable by someone who is not technical.
- **Long grants** make a forgotten app a standing risk. A client SHOULD propose an end date no more than 90 days ahead and SHOULD NOT propose more than one year.
- **A dishonest relay** can accept a back-dated event from a stopped key. A reader that does not trust a relay with this can treat every event of an ended grant as invalid, at the price of losing the member's old posts from that app.
- **The member's own key** is not protected by this spec. Whoever holds it can grant themselves anything.

## Open points

1. **No client implements this, and it is not deployed.** The library, the relay rules and the index exist and are tested. Missing are the approval screen and the list of grants in the reference client (section 7), and a node running the new code. Until an app has used it against a real relay, the kind number `32120` and the tag name `onbehalf` can still change.
2. **Citizenship is not visible to an app.** An app with a grant knows the member's public key but cannot learn from the record whether the member is a citizen, because the link between a key and an account is private. It finds out only when the relay refuses a citizen-only kind.
3. **Replaceable kinds are excluded.** Calendar entries, long-form articles and listings cannot be written by an app key. Allowing them needs a rule for who may edit an event that another key created.
4. **Organisations.** An organisation's key is set by its Safe (OSP-14). Whether an organisation grants app keys the same way, or through its Safe, is not decided.
5. **No standard for the first contact on the same device.** Section 7 works with a link or a QR code. A way for an app to find the member's client without one is not defined.
