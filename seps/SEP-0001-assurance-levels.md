# SEP-0001 — Assurance Levels and Externally Supplied Trust

| | |
| --- | --- |
| **SEP number** | 0001 |
| **Status** | Draft |
| **Type** | Standards |
| **Authors** | Karli Juhkam `<karli@createdat.ee>` |
| **Created** | 2026-12-16 |
| **Last updated** | 2026-12-16 |
| **Discussion** | n/a (pre-alpha) |
| **Targets specification version** | next |
| **Resolution** | |

## Abstract

This SEP removes the requirement that every DCP artifact be signed, and replaces it with **assurance levels**: every record in a DCP repository carries optional provenance that names the evidence behind it, and consumers compute an *effective* assurance level from the evidence they can verify. Four levels are defined — `self-declared`, `org-signed`, `qualified`, `attested`. Signatures (§05), sealed containers, registry records and business-wallet credentials become kinds of evidence rather than preconditions for conformance. The event log and its signed chain become an optional capability, `core/lifecycle`, for repositories that need verifiable history. The only mandatory capability left is `core/identity`.

## Motivation

The `2026-05-04` draft is built legal-first. Every event MUST carry a JAdES sidecar ([`02-repository-structure.md`](../specification/2026-05-04/02-repository-structure.md), [`05-signing.md`](../specification/2026-05-04/05-signing.md)); `entity.json` MUST be reproducible by replaying a hash-chained log ([`03-entity-model.md`](../specification/2026-05-04/03-entity-model.md) § Conformance check); both `core/identity` and `core/lifecycle` are mandatory ([`06-capability-negotiation.md`](../specification/2026-05-04/06-capability-negotiation.md)).

Three problems follow.

1. **The entry cost is the highest possible.** A company cannot produce a conformant repository without a qualified-signature tool chain that emits detached JAdES over JCS-canonicalized JSON. No such tool chain is in common use; Estonian users sign ASiC-E containers, not JWS. The smallest useful step — "here is what our company is and how it operates, as data" — is non-conformant.

2. **The specification would duplicate the state's trust layer.** European Business Wallets (COM(2025) 838; political agreement between Council and Parliament announced 11 December 2026) will give companies a common, eIDAS-based way to prove identity, share trusted information, sign documents and manage who can act on their behalf. National registries already publish authoritative records. A DCP-specific signing stack competes with that infrastructure instead of consuming it.

3. **Most of what agents need is not a legal act.** Spending rules, cost routing, commitments, and agent delegations change far more often than formation documents or board composition. Requiring a qualified signature per change makes the operational layer impractical, and a binary signed/unsigned model cannot express that a self-declared spending rule and a registry-attested registry code deserve different treatment.

If nothing changes, DCP stays a format for the few legal acts a company performs each year, and the operational description agents actually need continues to live in unstructured prose.

## Specification

### Assurance levels

This SEP defines four assurance levels, in ascending order:

| Level | Meaning | Typical evidence |
| --- | --- | --- |
| `self-declared` | The entity states it. Nothing beyond the repository backs it. | None. |
| `org-signed` | Signed with a key the entity controls but that is not a qualified certificate. | JWS with an organization key; Git commit signature. |
| `qualified` | Signed or sealed with a qualified certificate under eIDAS, or equivalent under the active profile. | JAdES per §05; ASiC-E container; qualified electronic seal. |
| `attested` | Confirmed by an authoritative source independent of the entity. | Registry record; European Business Wallet credential; X-Road service response; attestation by a qualified trust service provider. |

The order is used only for comparison (`attested` > `qualified` > `org-signed` > `self-declared`). Profiles MAY define which sources count as authoritative for `attested` and which certificates count as qualified.

### Provenance on records

A new optional `provenance` field is added to `Entity`, `Identifier`, `Capability`, and `Document`, and is made available to module specifications for their own record types. Its shape is the `Assurance` type below.

- A record without `provenance` inherits the provenance of its enclosing record.
- The root `Entity` without `provenance` is `self-declared`.
- A record's `provenance.level` is the producer's **declared** level.

### Effective level

Consumers MUST NOT rely on the declared level. The **effective** level of a record is the highest level for which the consumer has verified at least one piece of evidence in `provenance.evidence` that binds to the record's canonicalized bytes (§04) or, for `attested`, to the specific facts in the record. If no evidence verifies, the effective level is `self-declared`.

A verifier MUST NOT report an effective level higher than the declared level. A mismatch where verified evidence exceeds the declared level SHOULD be reported as a warning, not an error.

### Consumer policy

A consumer that acts on a record MUST decide the minimum effective level the action requires. This specification does not set those minimums. Module specifications MAY recommend minimums for their record types (for example, a delegation module may recommend `qualified` for delegations that authorize payments). Profiles MAY impose minimums for regulated interactions.

### Signatures become evidence

§05 is retained as the binding for JWS evidence at the `org-signed` and `qualified` levels. Its requirements apply when a JWS is used as evidence; they are no longer a conformance requirement for every artifact. The sentence "Each event file MUST be accompanied by a sidecar JWS signature" in §02 is removed.

Editorial fix while §05 is touched: the `x5t#S256` header is a JAdES protected header in its own right; it is not carried under `etsiU`, which is the unprotected-header namespace in ETSI TS 119 182-1. The B-B baseline requirement is restated as "`x5t#S256` in the protected header".

### Capabilities

- `core/identity` remains mandatory at major version 2.
- `core/lifecycle` becomes **optional** at major version 2. A repository that declares it MUST satisfy every event-log requirement of §02 and §03 (genesis, `parent` chain, append-only history, projection by replay). The requirement that each event carries a JWS sidecar is replaced by: each new event MUST carry `provenance`, and SHOULD carry evidence at `org-signed` or higher.
- A repository that does not declare `core/lifecycle` has no `events/` directory. Its `entity.json` is authoritative as written, and Git history is the only record of change.

## Schema impact

New file `schema/<next>/src/assurance.ts`:

```ts
import type { Iso8601DateTime, Uri } from "./primitives.js";
import type { Reference } from "./reference.js";

export type AssuranceLevel =
  | "self-declared"
  | "org-signed"
  | "qualified"
  | "attested";

/** A signature over the record's canonicalized bytes (JWS per §05). */
export interface SignatureEvidence {
  kind: "signature";
  /** The sidecar or embedded JWS. */
  ref: Reference;
}

/** A signed container that includes the record or the document it describes (e.g. ASiC-E). */
export interface ContainerEvidence {
  kind: "container";
  /** The container file. Its bytes are hashed as-is, not canonicalized. */
  ref: Reference;
  /** Media type, e.g. `application/vnd.etsi.asic-e+zip`. */
  mediaType: string;
}

/** A verifiable credential issued to the entity, e.g. from a European Business Wallet. */
export interface CredentialEvidence {
  kind: "credential";
  /** Profile-defined credential format identifier. */
  format: string;
  ref: Reference;
  issuer: string;
}

/** A record held by an authoritative source and retrievable from it. */
export interface RegistryEvidence {
  kind: "registry";
  /** Profile-defined source identifier, e.g. `ee.rik.ariregister`. */
  source: string;
  /** Where the record can be retrieved. */
  uri: Uri;
  retrievedAt: Iso8601DateTime;
  /** Optional snapshot of the retrieved response. */
  snapshot?: Reference;
}

export type Evidence =
  | SignatureEvidence
  | ContainerEvidence
  | CredentialEvidence
  | RegistryEvidence;

export interface Assurance {
  /** Declared level. Consumers compute the effective level from `evidence`. */
  level: AssuranceLevel;
  /** Who made the statement: a `kid`, or a profile-defined person reference. */
  assertedBy?: string;
  assertedAt?: Iso8601DateTime;
  evidence?: Evidence[];
}
```

Modified types:

- `Entity`: add `provenance?: Assurance`; `head` becomes optional and is REQUIRED only when `core/lifecycle` is declared.
- `Identifier`, `Capability`, `Document`: add `provenance?: Assurance`.
- `Document.provenance` (existing type `Provenance`) is renamed to `Document.origin` to free the name. Its fields are unchanged.
- `Event`: add `provenance?: Assurance`. REQUIRED on events produced under the next draft; events produced under `2026-05-04` follow the default rule in *Migration impact*.

### Repository structure impact

- `events/` is present only when `core/lifecycle` is declared.
- `.programmable-company/conformance.json` gains a `history` boolean mirroring whether `core/lifecycle` is declared.
- The minimal conformant repository is `entity.json` plus `.programmable-company/conformance.json`.

### Migration impact

A `2026-05-04` repository migrates by:

1. Renaming `Document.provenance` to `Document.origin`. Documents are not chained, so they can be re-signed or keep their old signature as `SignatureEvidence` over the previous version referenced via `origin.supersedes`.
2. Leaving existing event files untouched. An event without `provenance` that has a sidecar JWS is treated as if it carried `{ level: "qualified", evidence: [{ kind: "signature", ref: <sidecar> }] }`. Rewriting events would break the `parent` chain and their signatures, so this default rule exists specifically to avoid it.
3. Appending a `core.lifecycle.capability-added` event that declares `core/identity` and `core/lifecycle` at `2.0.0`, and regenerating `entity.json`.

## Rationale

**Why not keep signatures mandatory and add an "unsigned" escape hatch?** A two-tier model (conformant vs. not) cannot express the difference between a self-declared fact and a registry-attested one. Graded levels let one repository carry both, and let each consumer set its own threshold.

**Why compute the effective level instead of trusting the declared one?** A declared level is a claim made by the party with the most interest in it. Requiring consumers to verify evidence prevents downgrade and upgrade attacks at no cost to honest producers.

**Why rank `attested` above `qualified`?** A qualified signature proves *who* said something; an attestation from an authoritative source proves the *fact*. For identity facts such as registry code and board membership, the registry is the source of truth even over the entity's own qualified signature.

**Why accept ASiC-E as evidence?** It is the format in which Estonian companies already sign resolutions and contracts. Requiring conversion to JAdES would push users to re-sign documents that are already legally valid.

**Why make history optional instead of removing it?** Some consumers — courts, auditors, counterparties in disputes — need to know what was true at a given time. The hash-chained log is the right tool for them. Requiring it of every repository charges every adopter for a need few have on day one.

**Alternative considered: W3C Verifiable Credentials as the sole evidence format.** Rejected for now. European Business Wallet credential formats are not yet published, and committing to one format before they are would either duplicate or conflict with the wallet specification. `CredentialEvidence.format` leaves room to bind to it once published.

## Backwards compatibility

Breaking. Every `2026-05-04` repository is non-conformant under the next draft until migrated as described above. No such repositories are known to exist outside the maintainer's test material, so the practical impact is nil.

## Security considerations

- **Declared-level inflation.** A producer may declare `attested` without evidence. Mitigated by the effective-level rule: consumers never act on the declared level.
- **Stale registry evidence.** `RegistryEvidence` is a point-in-time lookup. Consumers SHOULD set a maximum age for registry evidence per action and re-query when it is exceeded.
- **Evidence binding.** Signature and container evidence MUST bind to the bytes of the record they back. A valid signature over a different version of the record is not evidence for this one.
- **Self-declared delegation.** The largest risk of this SEP is that agents act on self-declared authority. Module specifications that grant authority (delegation, payments) SHOULD recommend a minimum effective level, and agents SHOULD default to escalation when the minimum is not met.
- **Loss of tamper evidence without history.** A repository without `core/lifecycle` relies on Git and its hosting platform for tamper evidence. Consumers needing stronger guarantees SHOULD require `core/lifecycle`.

## Privacy considerations

Moving identity trust to `attested` reduces the need to embed personal codes in artifacts: a registry lookup can confirm board membership without the repository carrying `ee.isikukood` in a `kid`. Profiles SHOULD prefer registry or wallet evidence over `kid` forms that contain personal identification codes. `RegistryEvidence.snapshot` may capture personal data returned by the registry; producers SHOULD store such snapshots outside public repositories.

## Reference implementation

Planned: the Created At OÜ knowledge base, with `entity.json` at `self-declared` and registry evidence for its registry code, plus a small verifier that computes effective levels. To be linked once available.

## Discussion

Not open (pre-alpha). Open questions for the next revision:

- Whether board membership and ownership belong in `core/identity` or in a separate `relations/*` module.
- The exact binding of `CredentialEvidence` to European Business Wallet credential formats, once the regulation text is published.
- Whether `org-signed` should explicitly include Git commit signatures, given that they bind to a commit rather than to the canonicalized record.

## Resolution
