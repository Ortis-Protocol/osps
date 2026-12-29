| | |
|---|---|
| **OSP** | 18 |
| **Title** | Posts and Places |
| **Status** | Draft |
| **Created** | 2026-12-29 |
| **Reference implementation** | [`import-app-posts`](https://github.com/Ortis-Protocol/Roebel-App/tree/main/apps/expo/supabase/functions/import-app-posts) (posts from connected apps in the Ortis feed) |

# OSP-18: Posts and Places

## Summary

When any app can write a post for a member, every client needs the same answer to one question: where does this post belong? This spec defines which data on a post decides its community, its place and its topic, and which decisions stay with the client that shows it.

The words MUST, SHOULD and MAY are used as in RFC 2119. Terms are those of OSP-4 and OSP-16.

## 1. What decides where a post appears

| Question | Decided by | Set by |
|---|---|---|
| Which community? | The node whose relay accepted the post | The app, by choosing the relay |
| Which place in it? | The place label (section 2), else the node's home place | The app |
| Whose post is it? | The signer, or the member in the `onbehalf` tag (OSP-16) | The member's key or grant |
| Which app wrote it? | The `name` in the member's grant | The member, by approving it |
| Which topic? | `t` tags (section 3) | The app |
| A post or a reply? | An `e` tag makes it a reply | The app |
| Is it shown at all? | The client's own rules (section 4) | The client |

There is no tag that names a feed. A feed is how one client sorts posts, so an app cannot choose it.

There is no tag that names the community either. A tag could claim any community; a relay's acceptance is proof that the author belongs to this one.

## 2. The place label

A node can serve more than one town or village. A post says which one it is about with a NIP-32 label on itself:

```json
["L", "de.ags"],
["l", "13071124", "de.ags"]
```

- `de.ags` is the namespace for German municipalities. The value is the eight-digit Amtlicher Gemeindeschlüssel. `13071124` is Röbel/Müritz.
- Other countries use a namespace of their own of the form `<country code>.<official register>`.
- A post MUST NOT carry more than one place label. A client that finds more than one MUST treat the post as having none.
- A post without a place label belongs to the node's home place.
- An app SHOULD set the label only when the member chose a place or the app is about one place. It MUST NOT derive it from the member's device location without asking.

A member MAY label a post with any place the node serves, not only the one they live in.

The label is a claim by the author. A client MUST show a post under a place only if the node serves that place, and otherwise MUST NOT show it in any place feed.

A node names its places in the manifest (OSP-0). Proposed fields:

```json
"places": { "home": "de.ags:13071124", "also": ["de.ags:12068468"] }
```

## 3. Topics

A post MAY carry `t` tags in lowercase. These values have a shared meaning:

| `t` | Meaning |
|---|---|
| `lost-and-found` | Something lost or found |
| `help-wanted` | The author needs help |

Other values are ordinary hashtags.

## 4. What stays with the client

A valid post is not entitled to be shown. A client applies its own rules, and SHOULD apply the same ones to posts from other apps as to its own: who may post how often, moderation, and whom the reader has muted.

A client that shows a delegated post MUST name the member as the author and SHOULD show which app wrote it, using the name in the grant. It MUST NOT use a name carried by the post itself, because the member never approved that one.

A client that keeps its own copy of a delegated post MUST stop showing it when the post, the grant or the member's account is removed.

A client that publishes which account wrote a post MUST NOT publish the event id next to it if that would link the member's Nostr key to an identifier the member did not publish, such as a wallet address.

A client MUST NOT send a push notification to a whole community for a delegated post. Notifying one person who is addressed, such as the author of a post that got a reply, is fine.

## How the reference client applies this

- It checks the index every two minutes and takes top-level posts from the last 48 hours.
- Text is cut at 500 characters.
- Pictures are shown only when an `imeta` tag names a file in the node's own media store, whose address is the hash of the file. Other addresses stay in the text as links. This way a picture cannot change after moderation.
- A post refused by the posting limits stays refused. It does not appear later.

## Open points

1. **Older posts carry no place.** The reference client writes the label on posts outside the node's home place (built 2026-12-29, not yet released). Posts it published before that carry none and count as the home place under section 2, even if they were written for another town. The list of served places is a client setting until the manifest has the field.
2. **Posts for a group only.** The relay is public. A post meant for the members of one organisation is a sealed event for the group's key (OSP-20, section 4.4). The library can write and read one; no client does yet.
3. **Organisations as authors.** An organisation cannot give an app a key yet (OSP-16, open point 4).
4. **Events and listings.** They need a place too. The same label should work, but this spec covers kind 1 only.
