| | |
|---|---|
| **OSP** | 19 |
| **Title** | Claimed Business Profiles |
| **Status** | Draft |
| **Created** | 2026-12-29 |
| **Reference implementation** | Ortis app (claiming and editing), `Ortis-Protocol/protocol` `packages/publisher/src/listings.ts` (profile, deletion, kind 32140). No business has claimed an entry yet. Section 9 lists what is still open. |

# OSP-19: Claimed Business Profiles

## Summary

A node can fill its directory with shops and restaurants from an open source such as OpenStreetMap. Nobody at those businesses asked for the entry, so it is only a copy that the node keeps. This spec defines how a business takes over its entry and from then on publishes its own profile, signed by its own organisation, so that any client can show it without the node's database.

It defines four things:

- the line between a **listing** (the node's copy) and a **profile** (the business's own statement),
- how a business proves that a listing is its own,
- the fields of the profile, including one format for opening hours,
- how a client checks a profile.

The profile is the organisation's ordinary Nostr profile (kind 0) with more fields. One new event kind, 32140, lets the node confirm which organisation a listing belongs to.

The spec is written for businesses. It works the same way for any organisation with a listing, such as a club or a library.

The words MUST, SHOULD and MAY are used as in RFC 2119. Terms are those of OSP-4, OSP-14 and OSP-18.

## 1. Listings and profiles

| | Listing | Profile |
|---|---|---|
| What it is | The node's copy of an open source | The business's own statement |
| Where it lives | The node's database only | The relay, as kind 0 |
| Who changes it | The node's refresh job | The business |
| Signed by | Nobody | A key of the organisation |

For a listing:

- A node MUST NOT publish it to a relay, neither as a profile nor in any other event. A relay copy cannot be reliably called back, and the business never agreed to it.
- A client MUST label it as created automatically and MUST show a link to its source.
- A node MUST NOT keep a listing whose name is that of a private person and not of a business.
- A node MUST remove it when the business asks, without requiring a claim, and MUST NOT create it again from the same source.
- Every listing has a **listing URL**: the permanent address of the source object, for example `https://www.openstreetmap.org/node/123456`. It is the listing's id in this spec.

## 2. States

| State | Meaning | What a client shows |
|---|---|---|
| Unclaimed | Listing only | "Created automatically", with the source |
| Claimed | Someone proved control (section 3), and the node lets them edit the entry | The entry, without a verified mark |
| Verified | The organisation is registered and has authorised the key that signs its profile (section 4) | The profile, with a verified mark |

A business does not have to go beyond "claimed". While it stays there, a profile the node publishes for it carries the node's word only.

## 3. Proving that a listing is yours

The claim goes to the node in a request signed by the claimant's wallet. It names the listing URL and one method:

| Method | Proof |
|---|---|
| `email` | The claimant opens a one-time link sent to an address that the business publishes on its own website. |
| `website` | The claimant places a one-time code at `/.well-known/ortis-claim.txt` on the business's own website. |
| `in_person` | A person the community trusts with this, such as an attester, checks it on site and confirms it under their own name. |

Rules for the node:

- **The source is not proof.** Anyone can edit OpenStreetMap. An attacker could put their own website into a listing and then claim it. For `email` and `website` the node MUST use a website address that the listing has carried unchanged for at least 30 days, or have a person check the address first.
- A code or link MUST be random, MUST work once and MUST expire within 72 hours. The node MUST store only its hash.
- The node MUST show the claimant only a masked form of the email address.
- The node MUST limit how many claims one wallet can start.
- A mail provider's or directory's domain is not the business's own website. Neither is a page deep inside a larger site, such as a chain's branch page: only a front page counts.
- For OpenStreetMap, the age of a website address is read from the object's version history.
- The node MUST NOT publish who made the claim, how it was proven or what address was used.

**Competing claims.** A listing has at most one holder. When someone claims a listing that is already claimed, the node MUST NOT move it automatically. It tells the holder, and a person decides.

## 4. From claimed to verified

1. The claimant creates the organisation as a Safe and requests registration (OSP-14).
2. The attesters approve it. They SHOULD see the listing and the method of proof, because this is the second check that the claimant speaks for the business.
3. The organisation's Safe authorises a Nostr key with `setNostrKey`. This is either the key the node holds for the organisation or a key of its own (OSP-17, section 2).
4. That key signs the profile (section 5).
5. The node publishes the confirmation (section 6).

An organisation that already exists skips steps 1 and 2.

## 5. The profile

The profile is a kind 0 event. `content` is a JSON object with these fields. Only `name` is required.

| Field | Meaning |
|---|---|
| `name`, `about`, `picture`, `banner`, `website` | As in common Nostr use |
| `category` | Kind of organisation, such as `restaurant` or `unternehmen` (OSP-14) |
| `business_category` | Trade, such as `einzelhandel` or `handwerk` |
| `address` | One line: street and number, postcode and town |
| `phone` | The business's own number, in international format |
| `opening_hours` | See below |

| Tag | Meaning |
|---|---|
| `["netizen_org", <orgId>, <node id>]` | The organisation. `orgId` MUST be the OSP-14 id, not a slug or a UUID. |
| `["L", "de.ags"]`, `["l", <AGS>, "de.ags"]` | The place, as in OSP-18 |
| `["g", <geohash>]` | The position of the premises |
| `["r", <listing URL>, "listing"]` | The listing this profile replaces |

```json
{
  "kind": 0,
  "content": "{\"name\":\"Bäckerei Beispiel\",\"category\":\"unternehmen\",\"business_category\":\"einzelhandel\",\"address\":\"Hauptstraße 1, 17207 Röbel/Müritz\",\"opening_hours\":\"Mo-Fr 06:00-18:00; Sa 06:00-12:00\"}",
  "tags": [
    ["netizen_org", "0x…", "roebel"],
    ["L", "de.ags"],
    ["l", "13071124", "de.ags"],
    ["r", "https://www.openstreetmap.org/node/123456", "listing"]
  ]
}
```

- The node MUST show the claimant every field before the first publication and publish only what they confirm. A sole trader's address or phone number can be their private one.
- A client MUST ignore fields it does not know, and an app that edits a profile MUST keep them.
- `picture` and `banner` MUST be images the business supplied. A node MUST NOT fill them from a third party.
- The profile has no email field in this version. Clients offer their own way to write to the business.

### Opening hours

`opening_hours` is a string in a subset of the OpenStreetMap `opening_hours` syntax:

- Rules are separated by `; `. A rule is days, a space and times: `Mo-Fr 09:00-17:00`.
- Days are `Mo Tu We Th Fr Sa Su`, joined with `-` or `,`. `PH` stands for public holidays.
- Times are `HH:MM-HH:MM` in the local time of the place. Two spans on one day are joined with `,`: `Mo-Fr 09:00-12:00,14:00-18:00`. An end time earlier than the start means the next day.
- `off` means closed: `PH off`. A day that no rule names is closed.
- When two rules name the same day, the later one counts.

A client that cannot parse the string MUST show it as text and MUST NOT say whether the business is open.

## 6. The node's confirmation: kind 32140

Any registered organisation can write any listing URL into its profile. The registry says who the organisation is, not which shop it runs. The node that checked the claim therefore confirms the link with an addressable event signed by its town key:

| Tag | Meaning |
|---|---|
| `["d", <listing URL>]` | The listing. One address per listing, so a listing cannot be confirmed for two organisations at once. |
| `["status", "claimed" \| "withdrawn"]` | |
| `["netizen_org", <orgId>, <node id>]` | The organisation. Absent when withdrawn. |

`content` is empty. The event MUST NOT name the claimant or the method.

A node publishes it only in the verified state. It MUST publish `withdrawn` when the claim is reversed or the organisation is no longer registered.

## 7. Reading a profile

A client MAY show a profile as verified for a listing only if all of these hold at the time of reading:

1. The event's signature is valid.
2. `OrgRegistry.isNostrKeyAuthorized(orgId, pubkey)` is true (`verifyOrgEvent`).
3. The `listing` tag names the listing.
4. The node's kind 32140 event for that listing has the status `claimed` and names the same `orgId`.

When only 1 and 2 hold, the profile is the organisation's own, but its link to the listing is only claimed. A client that cannot reach the chain MUST NOT show the verified mark.

An organisation can have several authorised keys, and each can carry its own kind 0. The current profile is the one with the newest `created_at` among the keys authorised now.

When a verified profile exists, a client MUST show it instead of the listing, not next to it.

## 8. After the claim

- **Refresh.** The node's refresh job MUST NOT change or remove an entry that is claimed or verified, even when the source object disappears. It MAY tell the business that the source now says something different.
- **Leaving.** A business can give the entry back or delete it. The node then withdraws the confirmation and requests deletion of the profile (NIP-09). It MUST tell the business beforehand that copies on other relays may remain. Whether the listing comes back is the business's choice.
- **Closing or selling.** A new owner takes over the Safe (OSP-17, section 7). The claim stays with the organisation.
- **Revocation.** When the community revokes an organisation (OSP-14), its keys stop being authorised, so rule 2 of section 7 fails at once. The node MUST also withdraw the confirmation.
- **Moving to another node.** The profile and the organisation do not depend on the node. The confirmation does: a new node checks the claim itself and signs its own.

## 9. State of the reference implementation

| Part | State |
|---|---|
| Listings stay off the relay, and so do organisations nobody has claimed | Done |
| Claiming by email, website code or on site, with the 30-day rule | Done |
| Choosing the public fields one by one, taking the profile back, giving the entry back or deleting it | Done |
| One profile under the organisation's key, with `orgId`, place, listing and the opening hours string | Done for claimed entries |
| Confirmation with kind 32140, checked against the OrgRegistry on every pass | Done |
| Verified mark in the app after the four checks of section 7 | Done |
| Organisations and businesses without a listing | Unchanged: the tag still holds a slug or a UUID and the opening hours are still JSON, because existing web pages read the slug from the tag. `listOrgs` now prefers the `slug` field in the content, so the tag can change later. |
| Menus and offers of a claimed entry | Not covered |
| Telling the business that the source now says something different | Not built |

An organisation that was already public before it claimed a listing keeps its last profile until its owner decides what to publish. If it later gives the entry back, its profile is deleted and does not come back by itself.

## Limitations and open points

1. **One profile, one location.** A business with three branches needs three organisations or shows one address. A separate event per branch would solve this and is not specified.
2. **The confirmation is the node's word.** A client that does not trust the node can check who the organisation is, but not that it runs this shop.
3. **The Safe is a hurdle.** Many shop owners will stop at "claimed". Whether the attesters can keep up with one approval per business is untested.
4. **Licence of copied fields.** OpenStreetMap data is under the ODbL. Whether a field the business merely confirmed still needs attribution is not settled. Until it is, clients SHOULD keep the source link for fields the business left unchanged.
5. **Changed source ids.** An OpenStreetMap object can be deleted and drawn again under a new id. The claim keeps the old listing URL, and the node has to notice that the new object is the same shop, or it lists it twice.
6. **Offers and menus.** They should be signed by the same key as the profile. This spec does not define them.
