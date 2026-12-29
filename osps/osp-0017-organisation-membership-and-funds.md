| | |
|---|---|
| **OSP** | 17 |
| **Title** | Organisation Membership, Campaigns and Sponsors |
| **Status** | Draft |
| **Created** | 2026-12-28 |
| **Reference implementation** | In [protocol](https://github.com/Ortis-Protocol/protocol): `packages/publisher` (`orgtools.ts`: sections 3 to 5). In [Roebel-App](https://github.com/Ortis-Protocol/Roebel-App): `apps/web/src/app/api/org-members` (sections 6 and 8), `apps/web/src/lib/org-member-credential.ts` (section 8), `apps/expo/lib/org-safe/ops.ts` (`handoverCall`, section 7; `planSync`, section 2). Sections 9 and 10 are specified and not built. |

# OSP-17: Organisation Membership, Campaigns and Sponsors

## Summary

An organisation (OSP-14) does more than post. It takes members, collects money for a goal, names its sponsors, hands itself to a new owner and issues credentials. Until now all of that lived in one node's database, so a second client could not show it, check it or take part.

This spec says which part of each feature is public and where it lives:

- **On Nostr**, signed by a key the organisation's Safe authorised: the membership offer, each campaign with its running total, and the sponsor list.
- **On Gnosis**: who owns the organisation (its Safe), who holds a role (OrgRegistry), and who holds a credential (CredentialRegistry).
- **On the node only**: who the members are, what they answered, who gave how much, and the organisation's books.

The words MUST, SHOULD and MAY are used as in RFC 2119. Terms are those of OSP-4 and OSP-14.

## 1. What stays private

These rules come first because the rest of the spec is built around them.

- A node MUST NOT publish who is a member of an organisation. It MAY publish how many members there are.
- A node MUST NOT publish who supported a campaign or how much one person gave. It MAY publish the total and the number of supporters.
- A node MUST NOT publish the answers to an organisation's join questions, nor its welcome message.
- A node MUST NOT issue a membership credential (section 8) unless the member asked for it, and MUST NOT make one public: only the holder can do that. A credential the holder once made public stays visible in the chain's history for ever.

Membership of a self-help group, a party or a religious community is sensitive. A record that cannot be erased must not name a member unless the member chose that.

## 2. Who speaks for an organisation

Every event in this spec is signed by a Nostr key and carries the tag

```
["netizen_org", <orgId>, <node id>]
```

where `orgId` is the OSP-14 id, `keccak256("netizen:org:v1:" + lowercase uuid)`.

A reader MUST treat such an event as the organisation's only if `OrgRegistry.isNostrKeyAuthorized(orgId, pubkey)` is true at the time of reading (`verifyOrgEvent` in `@ortis-protocol/protocol`). A reader that cannot reach the chain MAY show the event and MUST mark it as unverified.

A node that signs with a key it holds for the organisation MUST give the organisation's owners a way to authorise that key from the Safe (`setNostrKey`). The key to authorise MUST come from the node itself, not from the relay: anyone with write access can post a profile that claims to be the organisation.

An organisation that is not registered in the OrgRegistry can still publish these events. They then carry the node's word only.

## 3. Membership offer: kind 32130

One addressable event per organisation, `d` = `membership:<org uuid>`.

| Tag | Meaning |
|---|---|
| `["status", "open" \| "closed"]` | Whether the organisation takes members. |
| `["approval", "required" \| "none"]` | Whether each request is checked by the organisation. |
| `["question", <text>]` | Up to three, in order. Asked when someone asks to join. |
| `["members", <count>]` | Active members. |
| `["dues", <cents>, "EUR", "month" \| "year"]` | Present when the organisation charges dues. |
| `["join", <url>]` | The node route that takes join requests (section 6). |

`content` is empty. When the organisation stops taking members, the node MUST publish the event again with `status` `closed` and none of the other tags, so that the open offer does not stay on the relay.

`created_at` is the later of the last settings change and the last change to the roster.

## 4. Campaign: kind 32131

One addressable event per campaign, `d` = `campaign:<campaign id>`. `content` is the campaign's story.

| Tag | Meaning |
|---|---|
| `["title", <text>]` | |
| `["status", "open" \| "closed"]` | |
| `["goal", <cents>, "EUR"]` | |
| `["raised", <cents>, "EUR"]` | Sum of all paid supports. Test payments MUST NOT count. |
| `["supporters", <count>]` | |
| `["ends", <YYYY-MM-DD>]` | Optional last day. |
| `["image", <https url>]`, `["video", <https url>]` | Optional, in the organisation's order. |
| `["r", <url>]` | A page where anyone can support the campaign. |

`created_at` is the later of the last edit, the close and the newest paid support, so a new support replaces the event.

The total is the node's statement about payments it processed. A reader cannot check card payments. Section 9 describes a rail whose total anyone can check.

## 5. Sponsors: kind 32132

One addressable event per organisation, `d` = `sponsors:<org uuid>`. `content` is empty. The entries are in the organisation's own order:

```
["sponsor", <name>, <website or "">, <what the sponsor gives or "">, <sponsor's org pubkey or "">]
```

A sponsor that is itself an organisation on the node also gets `["p", <pubkey>]`, so that "who names me as a sponsor" is one relay query.

- A node MUST NOT list a person as a sponsor from an account link. Only organisations are linked; anything else is a name the organisation typed.
- When the last sponsor is removed the node MUST publish an empty list.

A sponsor list is the organisation's claim. A sponsor confirms it by publishing its own kind 32132 event with `d` = `sponsoring:<own org uuid>` and a `["p", <pubkey of the sponsored organisation>]` tag per organisation. A reader MAY show a sponsorship as confirmed when both events name each other. This second event is specified and not built.

## 6. Joining

Requests to join, leave, approve and remove go to the node, because the roster is private (section 1). The route is the one in the offer's `join` tag. Every request is signed by the wallet:

```
POST <join url>
{ scope: "roebel-orgmembers-v1", action, wallet, timestampSec, payload, signature }

signature = personal_sign over
  "roebel-orgmembers-v1:<action>:<wallet lowercase>:<timestampSec>:<sha256 of the key-sorted payload JSON>"
```

A smart account signs through ERC-1271.

| Action | Who | Payload (all carry `org_account_id`) |
|---|---|---|
| `member_status` | anyone | |
| `member_join` | anyone with a profile | `answers: string[]`, one per question |
| `member_leave` | the member | |
| `admin_list` | owner or admin | |
| `admin_decide` | owner or admin | `wallet`, `decision: "approve" \| "decline" \| "remove"` |

A membership is keyed by the member's wallet address and the organisation's id. No app-specific user id is involved, so any client that holds the wallet can act.

A later version SHOULD also accept a join request as a sealed event for the organisation's key (OSP-20, section 4), so that a client without access to the node's route can ask to join.

## 7. Handing an organisation to a new owner

Ownership of an organisation is ownership of its Safe (OSP-14). A handover is complete only when the Safe has changed hands.

1. The owner names a successor. Nothing changes yet.
2. The successor accepts.
3. The previous owner executes one Safe transaction that
   - adds the successor as a Safe owner (skipped when they already are one),
   - removes the previous owner from the Safe, keeping the threshold,
   - sets the previous owner's registry role to `admin` if they stay as admin, otherwise clears it,
   - clears any registry role the successor held (an owner carries no role).

Adding MUST come before removing, so the Safe is never without an owner.

Between steps 2 and 3 a node's database and the chain disagree. A client MUST show that state to both people and MUST NOT present the handover as complete. If the previous owner never executes step 3, the successor does not control the organisation, whatever the node says.

A Safe with a threshold above one cannot be handed over by one person; its owners sign together.

**Open point.** Step 3 depends on the previous owner. The better order lets the successor complete it: the previous owner approves the transaction hash when naming the successor (`approveHash`), and the successor executes it when accepting. That needs the gas sponsor to accept a transaction signed by an approved hash of another owner, and a way to cancel (any Safe transaction that uses up the nonce). It is not built.

## 8. Membership credential

An organisation MAY give its members a credential in the CredentialRegistry. It needs a type of kind `membership` with the policy `issuer_batch` that is on chain and not retired. The steps are:

1. **The member asks.** An active member sends a signed request to the node. The default is not to have a credential. The organisation MUST NOT make the request for them. The member can take it back until the credential is issued.
2. **The organisation issues.** An owner or admin confirms one batch for everyone who asked. The chain holds the batch's Merkle root and the number of leaves. It does not hold names or addresses.
3. **The member accepts and chooses.** A member who keeps the credential private holds the proof and shows it when they want to: a verifier checks it against the root on Gnosis, without the node. A member who makes it public claims the leaf (`claim`). From then on any client can check it from the member's address alone, and the claim stays in the chain's history even after `renounce`.

A request is used up by the first invitation sent after it. A credential that was declined, revoked or has expired is therefore not issued again unless the member asks again.

Ending a membership does not end the credential. When an organisation removes a member who holds one, the node MUST tell the organisation that it still has to be revoked. Until it is revoked, a verifier sees it as valid.

Not built: the badge definition on Nostr (NIP-58, kind 30009, signed by an authorised organisation key). An award event (kind 8) MUST be published only when the holder asked for it.

## 9. Open money (not built)

The organisation's Safe can hold tokens. Anyone can read its balance and its transfers, so for money that arrives there the books are public by construction.

- A campaign MAY name a second rail: a transfer to the organisation's Safe that carries the campaign id. The total of that rail is the sum of the transfer logs, which a reader can compute without trusting the node.
- An organisation MAY publish a yearly report as an event signed by an authorised key: totals per source and the hash of the full ledger file. The ledger itself stays with the organisation.

Money that arrives by card or bank transfer is not on a chain and cannot be made checkable this way.

## 10. Members' chat (not built)

A members' chat SHOULD be an end-to-end encrypted group whose member set follows the roster of section 6, so that the node can add and remove people and cannot read the messages. OSP-20, section 4.4 defines the simple form: one group key, handed to each member in a sealed event and replaced when someone leaves. It has no forward secrecy; a chat that needs it uses a messaging protocol such as MLS.

## Limitations

1. **No organisation has an authorised key yet.** On the reference node six organisations are registered Safes and none has called `setNostrKey`. Until an owner does, every event in sections 3 to 5 carries the node's word only.
2. **The node holds the signing keys.** It derives one key per organisation from a node secret. An organisation that wants to sign for itself adds its own key in the registry and revokes the node's.
3. **Totals and counts are the node's statements.** Section 9 is the only part a reader can check without the node.
4. **No reader exists.** No client or index reads kinds 32130 to 32132 yet.
