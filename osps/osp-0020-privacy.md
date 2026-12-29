| | |
|---|---|
| **OSP** | 20 |
| **Title** | Privacy |
| **Status** | Draft |
| **Created** | 2026-12-29 |
| **Reference implementation** | In [protocol](https://github.com/Ortis-Protocol/protocol): `packages/nostr` (`sealed.ts`: sealed events and group keys; `privacy.ts`: restricted kinds and the check before publishing), the relay policy in `packages/cli` (section 4.3), `packages/protocol` (`manifest.ts`: the index and federation rule of section 4.3). Section 11 says what is built and what is running. |

# OSP-20: Privacy

## Summary

The Ortis Protocol is built around a public record. Everything on a relay can be read by anyone, and everything on the chain stays there for good. That is what lets a second app show the same town, and it is also the risk: a copy of a public entry cannot be called back.

So privacy in this protocol is decided before something is written, not afterwards. This spec says:

- which three classes of data exist and where each one lives,
- which class every kind of data in the other OSPs belongs to,
- which identifiers must never be linked in public,
- how to put something on a relay that only named readers can open (sealed events), for one person or for a group,
- what a member can take back, and what nobody can,
- what a node sees, and what it owes its members for that.

The other OSPs already contain privacy rules for their own subject. This spec does not replace them. It names the principle behind them and fills the gaps between them.

The words MUST, SHOULD and MAY are used as in RFC 2119. Terms are those of OSP-4.

## 1. Three classes

| Class | Who can read it | Where it lives | Can it be taken back? |
|---|---|---|---|
| **Public** | Anyone | Relay, index, chain | On the node's own servers yes (section 5). Copies elsewhere and anything on the chain: no. |
| **Sealed** | The readers it was encrypted for | Relay, as ciphertext | The ciphertext like any event. The readers keep what they have read. |
| **Off the record** | The node, or only the member's device | The node's own database, or the device | Yes, by deleting it there. |

Two rules decide the class:

1. **A person is private until they speak.** What a person publishes under their own key is public because they chose that. What others hold about a person (that they are a member of a club, what they paid, what they answered, which account is theirs) is never public unless that person makes it so.
2. **An organisation is public.** A club, a business or a town office acts in public: its profile, its offers and its statements belong in the record. The people behind it stay under rule 1.

A spec that defines a new kind of data MUST say which class it is. Where a spec does not say, the data is off the record.

A third rule is about how all of this reaches a member:

3. **Privacy costs the member nothing.** A protection in this spec MUST work without the member doing anything for it: no key to write down, no setting to find, no extra step. A protection that is in the way gets switched off, or the app does not get used, and then it protects nobody. Section 8 says what this means for a client.

## 2. What belongs where

| Data | Class | Defined in |
|---|---|---|
| Posts, replies, reactions, reposts | Public | OSP-4, OSP-18 |
| A member's profile: the fields the member filled in | Public | OSP-4 |
| Calendar entries, news, listings, menus | Public | OSP-4 |
| Proposals, their stages and results | Public | OSP-12, OSP-13 |
| An organisation's profile, membership offer, campaigns, sponsor list | Public | OSP-14, OSP-17, OSP-19 |
| Which organisations a member follows | Public | OSP-15 |
| Which apps a member has given a key to | Public | OSP-16 |
| That an account holds the membership NFT, and which accounts confirmed it | Public (chain) | OSP-1 |
| Who owns an organisation's Safe and who holds a role in it | Public (chain) | OSP-14 |
| Payments between accounts on the chain | Public (chain) | OSP-3 |
| Whom a member muted or stopped following | Sealed to the member's own key | OSP-15 |
| A message to one member or one organisation | Sealed | this spec, section 4 |
| A post for the members of one group | Sealed | this spec, section 4.4 |
| A single ballot | Sealed to the vote's coordinator key | OSP-2 |
| Which account belongs to which Nostr key | Off the record | OSP-4, section 3.2 |
| A member's email address, phone number and legal name | Off the record | OSP-4, section 9 |
| Who is a member of which organisation | Off the record | OSP-17, section 1 |
| Who gave how much to a campaign | Off the record | OSP-17, section 1 |
| Answers to join questions, an organisation's books | Off the record | OSP-17, section 1 |
| A membership credential, until its holder makes it public | Off the record | OSP-17, section 8 |
| Who claimed a business listing, and how it was proven | Off the record | OSP-19, section 3 |
| A listing nobody has claimed | Off the record | OSP-19, section 1 |
| Direct messages | Off the record: outside the protocol | OSP-4, section 9 |

"Public (chain)" means public and permanent. Section 6 says what follows from that.

## 3. Keeping identifiers apart

A member has several identifiers: an account address on the chain, a Nostr key, and whatever the node's own database uses (a user id, an email address). Each one is harmless alone. Linked, they turn a public key into a person with a payment history.

- A node MUST NOT publish which account belongs to which Nostr key. The binding of OSP-4, section 3.2 goes to the node's binding endpoint and stays there. A client MUST NOT send the binding event to a relay.
- A public event MUST NOT carry a member's account address, the node's internal user id, or an email address, in a tag or in the content, unless the member put it there. The tag `netizen_account` MUST NOT appear on a public event. It is used inside encrypted lists only (OSP-15).
- A node MUST NOT publish two facts that together give the link. Naming the event id of a post next to the account that wrote it is one example (OSP-18, section 4).
- A client MUST NOT show a member's account address as their name or next to it.
- An app that learns the link, for example through sign-in (OSP-4, section 3.3), MUST treat it as off the record.

A member MAY publish the link themselves, for example to show that a verified citizen is writing. Nothing in the protocol does it for them. Until section 9 is built there is no way to prove "this key belongs to a citizen" without revealing which account.

**The Nostr key is one name everywhere.** OSP-4 derives one key per wallet, on every node. Everything a member publishes under it, in any community and any app, can be put side by side by anyone. This is intended: it is the member's public name. A member who wants to say something that is not tied to that name has no protocol way to do it yet (section 9).

**A check before publishing.** A library SHOULD offer a check that finds a secret key, a binding, a `netizen_account` tag, a chain address or an email address in an event that is about to be published. The first three MUST stop publication. For the last two the client MUST ask the member, showing the value. The reference library's check is `findLeaks`.

## 4. Sealed events

A sealed event is on the relay like any other and can be read only by the readers it was encrypted for. It is the way to send something to one member, to one organisation, or to a group.

### 4.1 Format

The format is NIP-59, with NIP-44 version 2 encryption. There are three layers:

| Layer | Kind | Signed by | What it holds |
|---|---|---|---|
| Rumor | any | nobody | The real event: author, time, kind, tags, content, and its id. No signature. |
| Seal | `13` | The author | The rumor, encrypted from the author to the reader. No tags. |
| Gift wrap | `1059` | A key made for this one event | The seal, encrypted from that key to the reader. One tag: `["p", <reader>]`. |

Only the gift wrap is published. It shows the reader's key and roughly how large the content is. It does not show the author, the kind, or the time of writing.

Rules for the writer:

- The key that signs the gift wrap MUST be generated for that one event and discarded.
- `created_at` of the seal and of the gift wrap MUST be set to a random time between now and two days earlier. The real time is in the rumor.
- The gift wrap MUST carry exactly one `p` tag and no other tag.
- The rumor MUST NOT be signed. A reader who passes it on can then not prove to a third party who wrote it.
- To keep a copy the writer can read later, the writer seals the same rumor a second time for their own key.

Rules for the reader:

1. Check the gift wrap's id and signature, and decrypt it with the reader's key and the wrap's public key.
2. The result MUST be an event of kind `13` with a valid id and signature. Decrypt its content with the reader's key and the seal's public key.
3. The rumor's `pubkey` MUST equal the seal's `pubkey`. Otherwise the event MUST be dropped. Without this rule any member could seal a rumor that names somebody else as its author.
4. The reader computes the rumor's id from its fields and ignores the id it carries.
5. The author is the seal's public key. Rules that depend on the author, such as OSP-16 for delegated events, do not apply inside a seal: a rumor is the statement of the key that sealed it.

### 4.2 What a sealed event may be used for

Any kind can be the rumor. A reader treats it as it would treat a public event of that kind from that author, with one difference: it MUST NOT be published, forwarded to a relay, or shown to anyone but the reader.

Uses the other specs name:

- a request to join an organisation, sent to the organisation's key (OSP-17, section 6),
- an application to carry out a decided project, sent to the proposer (OSP-13),
- a post or reply for the members of a group (section 4.4).

Sealed events are not a chat protocol. They hide content and author; they give no forward secrecy (section 4.5). A node's direct messages MAY use something stronger and stay outside this spec.

### 4.3 What a node does

**The relay.** A gift wrap is signed by a key nobody has seen before, so the member list cannot decide whether to accept it. The reader decides. The relay accepts an event of kind `1059` from a key that is not on the member list only if all of the following hold:

1. It carries exactly one `p` tag.
2. The key in that tag is on the member list, or is a group inbox the node has listed (section 4.4).
3. The event is no larger than the node's limit for sealed events.
4. The reader is within the node's limit for sealed events received, and the node is within its limit for sealed events overall.

A refusal uses the prefixes of OSP-4, section 5.1. The relay MUST NOT apply a rule that depends on `created_at`, because that time is random by design.

The limits in rule 4 are counted per reader, not per sender: the sender cannot be known. A sender who fills a reader's limit keeps others from reaching that reader for a while. That is the price of not knowing the sender.

The reference policy uses these values. A node may choose others:

| Rule | Value |
|---|---|
| Largest sealed event | 32 768 bytes |
| Per reader | 30 at once, refilled at 60 per hour |
| All sealed events | 300 at once, refilled at 600 per hour |

A member MAY sign a gift wrap with their own key. The relay then accepts it under the ordinary rules of OSP-4, and everyone can see who wrote to whom. A client MUST NOT do this.

**The index, paid access and federation.** Kinds `4`, `13`, `14`, `1059` and `24133` are restricted: their content is encrypted for named readers.

- An index MUST NOT store or serve a restricted kind. A manifest that lists one in `services.indexer.kinds` is invalid.
- A node MUST NOT include a restricted kind in a paid response (OSP-4, section 7).
- A federation link MUST NOT carry a restricted kind (OSP-9). A manifest that lists one for a peer is invalid.

A reader gets sealed events from the relay, with a filter on kind `1059` and their own key in `#p`. Copying ciphertext to more places helps no reader and gives everyone else more to study.

**Reading is open.** The relay has no sign-in for readers. Anyone can ask for the gift wraps addressed to a key and learn how many there are and when they arrived. A node MAY require authentication (NIP-42) for reading kind `1059`, so that only the reader gets their own. The reference relay does not.

### 4.4 Groups

A group is a key that several people hold. Sealing an event for the group's public key seals it for all of them. There is no separate group format.

- The **group key** is a secp256k1 key generated at random by whoever runs the group. Its public half is the group's address: the `p` tag of every gift wrap for the group.
- A member posts by sealing a rumor for the group's public key (section 4.1). The seal is signed by the member's own key, so readers see who wrote it. Outsiders do not.
- A member reads by asking the relay for kind `1059` with the group's public key in `#p` and opening each wrap with the group's secret key.

**Handing out the key.** The group key reaches each member as a sealed event for that member. The rumor has kind `2150`:

| Field | Value |
|---|---|
| `content` | The group's secret key, 64 lowercase hex characters |
| `["group", <public key>]` | Required. MUST be the public key of the secret in `content`. |
| `["name", <text>]` | Optional, for display |
| `["previous", <public key>]` | Optional. The group key this one replaces. |

A reader MUST drop a kind `2150` rumor whose `group` tag does not match its content. A reader MUST accept a group key only from a key that may speak for the group. For an organisation that is a key its Safe has authorised (`OrgRegistry.isNostrKeyAuthorized`, OSP-14). Kind `2150` MUST NOT be published outside a seal.

**Removing a member.** A key cannot be taken back. The group makes a new key and hands it to everyone who stays, with `previous` naming the old one. From then on members post to the new key. The member who left can still read everything written before, and nothing after. A member who joins later reads what was written since they joined, unless the group also hands them older keys.

**Announcing the inbox.** A group's key is not on the member list, so the relay has to be told that it may receive sealed events (section 4.3, rule 2). Whoever runs the group publishes an addressable event of kind `32150`, signed by their own key or the organisation's:

| Tag | Value |
|---|---|
| `["d", <group public key>]` | Required. One announcement per group key. |
| `["status", "open" \| "closed"]` | Required. |

`content` is empty. The node lists a group inbox while the newest announcement for it is valid and `open` and the key that signed it is on the member list. When a group changes its key, the old inbox is announced again as `closed`. A node MAY limit how many open inboxes one key may hold; the reference node allows 20 and, above that, counts the newest.

The node works out the list at intervals, as it does for the member list, so a new inbox can take a few minutes to work. A client does all of this for the member: opening a members' area is one action, and the announcement, the key and its hand-out follow from it.

An organisation's roster is off the record (OSP-17), so only the node and the organisation know whom to hand the key to; the member list of a group never appears on the relay.

**What outsiders learn.** That a key runs a group, how many sealed events the group receives and when they arrive. Not who posts, not who reads, not how many members there are. That an organisation has a members' area is public by this design; who is in it is not.

### 4.5 Limits of sealed events

- **No forward secrecy.** Whoever gets a reader's secret key, now or in ten years, can open every sealed event ever sent to it, if they kept the ciphertext. For a group this is the group key.
- **A reader can pass it on.** A rumor is unsigned, so a leaked one proves nothing about its author. It is still leaked.
- **Size and timing are visible.** NIP-44 pads content to steps, which hides the exact length and nothing more.
- **The node sees the connection.** The server that takes the gift wrap sees the network address it came from (section 7).
- **Large groups.** Every member of a group holds the same secret. The more people hold it, the more likely one copy leaks. This format is meant for a club's members, not for a town.

## 5. Taking things back

| The member | The node does | Reaches |
|---|---|---|
| Deletes one event (kind 5, NIP-09) | Relay and index delete it and refuse it if it is offered again (OSP-4, section 4.1) | The node's own servers |
| Asks to vanish (kind 62, NIP-62) | Relay and index delete everything the key published up to that time, including delegated events and grants (OSP-16, section 5) | The node's own servers |
| Closes their account | Deletes what it holds off the record about them, including the binding | The node's database |

- A node MUST honour all three on its own servers. A node that mirrors a peer's events (OSP-9) MUST also honour a deletion or a request to vanish that reaches it through that link.
- A node MUST NOT promise more. Copies that other relays, other apps or other people made are beyond its reach, and a client MUST say so where a member deletes something.
- A node MUST also delete the gift wraps addressed to a key that asked to vanish, up to the time of the request. They are signed by one-time keys, so deleting by author does not reach them.
- A reader of a sealed event keeps the plaintext it decrypted. Deleting the gift wrap removes the ciphertext from the relay and nothing from the readers.
- Nothing on the chain can be deleted (section 6).

Because the first row only reaches the node's own servers, the classes of section 1 matter more than deletion does. Deletion is a courtesy that usually works. Not publishing is the only guarantee.

## 6. The chain

The chain is public and permanent. A node, a contract or a client MUST NOT write any of the following to it: a name, an address, an email address, a date of birth, a document number, the content of a message, or a hash of any of these that could be found by trying likely values.

What the chain does hold, and what that reveals:

| On the chain | Visible to anyone | Not visible |
|---|---|---|
| The membership NFT of an account | That this account is a citizen, since when, and which attester accounts confirmed it | Who the person is; which Nostr key is theirs |
| A vote (OSP-2) | That an account took part | What it voted |
| A payment | Sender account, receiver account, amount, time | Who the people are |
| An organisation's Safe and roles (OSP-14) | Which accounts own it or hold a role | Who the people are; who the ordinary members are |
| A membership credential batch (OSP-17) | A Merkle root and the number of entries | Who is in it, until a holder claims their entry |

Every row depends on one thing: that the link between an account and a person stays off the record (section 3). An account address is a pseudonym. Anyone who learns the link for one member, for example because that member told them, can read that member's whole on-chain history: when they joined, every payment, every organisation they own.

- A client MUST tell a member that payments on the chain are visible to anyone who knows their account, before the first payment.
- An owner of an organisation is visible as an account. Someone who must not be linked to an organisation SHOULD NOT be an owner of its Safe or hold a role in the registry. Ordinary membership (OSP-17) is off the record and does not have this problem.
- A credential a holder made public stays in the chain's history after it is renounced (OSP-17, section 8). A client MUST say so before the holder claims it.

**Votes.** A ballot is encrypted to the coordinator key of the vote and counted with a zero-knowledge proof, so the result can be checked without any ballot being opened in public. Whoever holds the coordinator key could decrypt single ballots. A node MUST NOT keep that key in one place. The reference node splits it among five attesters so that three have to act together, and the assembled key exists only for the minutes of a count. Three attesters who agree to it could still read how accounts voted. Details are in OSP-2.

## 7. What the node sees

A node is run by people. This section lists what they can see and what they owe the members for it.

| The node holds or sees | Because |
|---|---|
| The link between account and Nostr key, for every member | It has to check membership on every write (OSP-4, section 5.1) |
| Email address or phone number, if the member signed up with one | Sign-in |
| Everything off the record in section 2 | Those features run on its database |
| The network address and time of every request | It is a server |
| Which gift wraps a connection asks for | Reading is open (section 4.3) |

A node cannot see the content of a sealed event, a single ballot, or a member's secret key. A node that offers an account service (OSP-4, section 5.2) holds an account key for the member; that is a different key from the Nostr key, and a member can take it out.

Rules for a node:

- It MUST NOT sell or hand to a peer anything off the record (OSP-9).
- It MUST let a member keep their events out of paid responses (OSP-4, section 7).
- It MUST NOT load advertising or cross-site tracking into anything members use.
- Usage statistics and crash reports that go to a third party MUST be named in the notice below, with what is sent. A node SHOULD run such tools itself or let the member switch them off, and MUST NOT send them a member's key, account or the content of anything off the record.
- It SHOULD NOT keep network addresses in logs for longer than seven days, and MUST NOT join them with member accounts except to stop abuse.
- It MUST publish, in plain words, who operates it and what it stores. For a node in the European Union this is the privacy notice the GDPR requires anyway.
- It MUST give a member a copy of what it holds about them, and delete it, on request (section 5).

A member who does not want the node to see their network address can reach the relay and the index through Tor or a VPN. Reading needs no account, so an anonymous reader is the normal case, not a special one.

## 8. What a client owes its user

**No extra work (rule 3 of section 1).**

- A client MUST NOT make a member handle a key, a recovery phrase or an address in order to be protected. Keys are derived, stored and handed over by the software.
- Where a private way and a public way give the member the same result, the client MUST use the private one and MUST NOT ask.
- A client asks only for a real decision: making something public that was not, or giving an app permission. Everything else in this spec happens without a prompt.
- Sealing, opening, receiving a group's key and moving to a group's new key MUST happen in the background. A member sees "only members can read this", not how.
- A client MUST NOT make a member wait for a protection: a sealed event is sent as fast as a public one.

**Honesty.**

- **Say what is public before it is.** The first time a member publishes, and whenever a field becomes public that was not before, the client MUST show what will be visible to anyone. OSP-19, section 5 applies this to business profiles: every field is confirmed one by one.
- **Private by default.** A choice that makes something public MUST be made by the member and MUST NOT be pre-selected. This covers a public credential, a public profile field, and a public sponsor entry.
- **Never the secret key.** A client MUST NOT ask a member for their secret key, and MUST NOT send it to any server (OSP-4, section 3.1). An app that writes for a member asks for an app key (OSP-16).
- **Location.** A client MUST NOT publish a member's position, and MUST NOT derive a place label from the device's location without asking (OSP-18, section 2).
- **Other people.** A client SHOULD NOT build lists of what one member did across the record beyond what the member's own profile shows. The record is public; a profile compiled from it is a new thing, and in a small town it is a harmful one.
- **Agents.** An AI agent that reads the record MUST treat it as data about real people. It MUST NOT compile profiles of members and MUST NOT publish anything it learned from a sealed event or from off the record.

## 9. Speaking as a member without saying which one (not built)

Some things are worth saying only if nobody knows who said them: a tip about a danger, criticism of somebody powerful in a small town, a question that is embarrassing. They are worth reading only if the reader knows a member wrote them. The protocol cannot do this yet. The relay accepts events from keys on the member list, and every such key is somebody's lasting public name.

The direction this spec proposes, without fixing the details:

1. A member proves to the relay, with a zero-knowledge proof over the set of membership NFTs, that they hold one, without showing which. The technique is the one the vote already uses for sign-up.
2. The proof carries a value that is the same for one member within one scope and time span, and unlinkable across them. This lets the relay apply a rate limit per member without knowing the member.
3. The event is signed by a key the member made for that scope. Readers see "a citizen of this community" as the author.

Open questions before this can be specified: who may open a scope, whether the community can remove such a post and under what rule, and how abuse is handled when the author cannot be found. An anonymous channel in a town of a few thousand people is a social decision before it is a technical one, and it belongs to the community.

## 10. Who can see what

| | Anyone | Another member | An app with a key | The node's operator | An attester |
|---|---|---|---|---|---|
| A post and its author's public key | yes | yes | yes | yes | yes |
| A sealed event's content | no | only its readers | no | no | no |
| That a key received sealed events | yes | yes | yes | yes | yes |
| Whom a member muted | no | no | no | no | no |
| Which account belongs to which key | no | no | no | yes | no |
| A member's email address | no | no | only through sign-in, if the operator registered the app | yes | no |
| Who is a member of a club | no | no | no | yes, and the club's owners and admins | no |
| Who gave to a campaign | no | no | no | yes, and the club's owners and admins | no |
| That an account is a citizen | yes | yes | yes | yes | yes |
| Who the person behind a citizen account is | no | no | no | the email address, if any | the attesters who confirmed that person |
| How an account voted | no | no | no | no | only three of five acting together |
| A payment between two accounts | yes | yes | yes | yes | yes |

## 11. State of the reference implementation

| Part | State |
|---|---|
| Classes and rules of sections 1 to 3 and 6 | Followed by the reference node and client, as far as the specs they come from are built |
| Section 7: third parties | The reference client sends usage statistics to PostHog and crash reports to Sentry. Both are named in the node's notice, are off by default and start only after the member agrees. The statistics service gets a hash of the account address mixed with a random value that stays on the device, not the address (built 2026-12-29, not yet released; released versions still send the address). One point does not meet section 7: the crash report service receives the account address as the user's identifier. The reference website loads Vercel Analytics, and the notice describes it only conditionally. |
| Section 7: how long logs are kept | Not checked |
| Section 8: telling a member that payments and public credentials are visible | Not checked in the reference client |
| Closing an account deletes the node's data about the member, including the binding | Done |
| Binding kept off the relay; persons referenced without a key in lists | Done (OSP-4, OSP-15) |
| Deletion and request to vanish on relay and index | Done. Deleting gift wraps addressed to a vanished key: written and tested, not yet running on the reference node. |
| Check before publishing | Done in the library (`findLeaks`). The reference client does not call it yet. |
| Sealed events and group keys | Done in the library (`sealFor`, `openSealed`, `createGroupKey`, `shareGroupKey`, `readGroupKey`, `buildGroupInboxEvent`), with tests. No client uses them yet. |
| Relay rule for sealed events | Written and tested in the policy. Not yet running on the reference node. |
| Index and federation refuse restricted kinds | Done in the manifest schema |
| Group inboxes | Announced with kind 32150 and listed by the node automatically. Written and tested, not yet running on the reference node. No organisation has a members' area. |
| Section 8, "no extra work" | Holds for what is built: keys are derived, votes are encrypted and lists are sealed without a prompt. Untested for sealed events and groups, which no client uses yet. |
| Authentication for reading sealed events | Not built |
| Section 9 | Not built |

## Limitations and open points

1. **One name everywhere.** A member's Nostr key links everything they publish, across apps and communities. Section 9 is the only way around it and is not built.
2. **That a group exists is public.** The announcement of a group inbox names the key that runs it. A group whose existence must stay hidden cannot use this format.
3. **Groups have no forward secrecy and no automatic key change.** A group that needs either should use a messaging protocol built for it, such as MLS.
4. **The roster and the group can drift apart.** Removing someone from an organisation (OSP-17) does not change the group key by itself. Whoever runs the group has to do it.
5. **Reading sealed events is open.** How many a key receives, and when, is visible until the relay asks readers to sign in.
6. **The node knows the link.** A member has to trust the operator with the connection between their account and their key. A relay that checks membership without learning it needs the proof of section 9.
7. **Attesters know the people they confirmed.** That is their job, and it means the claim "nobody knows who is behind an account" is not true for them.
8. **Payments are public for anyone who knows the account.** Nothing in this spec changes that.
