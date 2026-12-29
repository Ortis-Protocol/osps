# Ortis Specification Proposals (OSPs)

The Ortis Protocol is an open protocol for sovereign local communities: verified membership, private voting, a shared treasury and a public record that every member signs themselves. Anyone can build a client on it. This repository holds the specs. It contains no code.

An OSP describes one part of the protocol. Each has a number that never changes. New to this? [What is an OSP?](https://github.com/Ortis-Protocol/protocol/blob/main/docs/what-is-an-osp.md) explains it in plain words, with one sentence on each.

## Index

| OSP | Title | Status |
|---|---|---|
| [0](osps/osp-0000-node-manifest.md) | Node Manifest | Implemented |
| [1](osps/osp-0001-identity-and-membership.md) | Identity and Membership | Sketch |
| [2](osps/osp-0002-governance.md) | Governance | Sketch |
| [3](osps/osp-0003-fiscal-constitution.md) | Fiscal Constitution | Sketch |
| [4](osps/osp-0004-node-api.md) | Node API | Implemented |
| [5](osps/osp-0005-mini-app-contract.md) | Mini-App Contract | Sketch |
| [6](osps/osp-0006-agent-charter.md) | Agent Charter | Sketch |
| [7](osps/osp-0007-node-services.md) | Node Services | Sketch |
| [8](osps/osp-0008-sovereign-ai.md) | Sovereign AI | Sketch |
| [9](osps/osp-0009-federation.md) | Federation | Implemented |
| [10](osps/osp-0010-cross-node-index.md) | Cross-Node Index | Sketch |
| [11](osps/osp-0011-operations.md) | Operations | Reserved |
| [12](osps/osp-0012-public-decision-record.md) | Public Decision Record | Implemented |
| [13](osps/osp-0013-vorhaben-record.md) | Vorhaben Record | Implemented |
| [14](osps/osp-0014-organisation-identity.md) | Organisation Identity | Implemented |
| [15](osps/osp-0015-follow-graph.md) | Follow Graph | Implemented |
| [16](osps/osp-0016-delegated-app-keys.md) | Delegated App Keys | Implemented |
| [17](osps/osp-0017-organisation-membership-and-funds.md) | Organisation Membership, Campaigns and Sponsors | Draft |
| [18](osps/osp-0018-posts-and-places.md) | Posts and Places | Draft |
| [19](osps/osp-0019-claimed-business-profiles.md) | Claimed Business Profiles | Draft |
| [20](osps/osp-0020-privacy.md) | Privacy | Draft |

## Status values

- **Implemented**: the spec text exists and the reference implementation follows it.
- **Draft**: the spec text exists and can still change. Parts of it may already be built; the spec says which.
- **Sketch**: the number is assigned and working code exists, but the spec text is not written.
- **Reserved**: the number is assigned and nothing else.

Twelve of the twenty-one have full text today. A client author should start with OSP-0, then OSP-4 and OSP-1. OSP-1 is still a sketch, which is the main gap.

## Reference implementation

The specs were written alongside the first deployment, the town of Röbel/Müritz in Germany. The code is in [Ortis-Protocol/Roebel-App](https://github.com/Ortis-Protocol/Roebel-App): contracts under `contracts/`, protocol packages under `packages/`, and the reference client under `apps/expo`.

The full-text specs here began as design documents in that repository and still read that way in places: they name Röbel, and they link back to code and to other design documents there.

## Names you will still see

The protocol was called the Netizen protocol until December 2026 and its specs were numbered NSP-n. Some identifiers keep the old name because they are stored or signed and cannot change: the manifest key `nsp`, the file name `*.netizen.json`, the `netizen` command, and the message a member signs to derive their Nostr key.

## Proposing a change

Open an issue that describes the problem before writing spec text. A new OSP takes the next free number. A change to an existing OSP is a pull request against its file.

## Licence

The specs are released under [CC0 1.0](LICENSE): public domain, free to implement, copy and adapt without asking.
