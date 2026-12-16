# Principles

*These principles are pre-alpha and subject to revision. They are intended to constrain specification decisions, not to pre-empt them. The protocol underlying this project was originally drafted as the Agentic Company Protocol and then renamed to the Declarative Company Protocol; Programmable Company is the umbrella name of the project and Declarative Company Protocol (DCP) the name of its first specification. References to the older names in external material refer to the same body of work.*

1. **Open specification.** Programmable Company is published under the MIT License. There are no licensees, no tiers of access, and no commercial gatekeeping. Anyone may implement, extend, or build products on it.

2. **Business needs first.** The specification models what a company needs in order to be operated — by people and by agents — not only what company law records. Legal acts are one kind of fact among many; they do not set the shape of the core.

3. **Graded trust, supplied by others.** Every statement carries its provenance and an assurance level, from self-declared to attested by an authoritative source. The core does not require signatures. Where stronger trust is needed, the specification binds to infrastructure that already carries legal weight — eIDAS signatures and seals, national registries, European Business Wallets — rather than defining its own.

4. **Effective trust is computed, not claimed.** A statement's declared assurance level is a claim. Consumers derive the effective level from the evidence they can verify, and decide per action what level they require.

5. **Delegation to agents is first-class.** Authority flows from legally recognized persons to humans and agents. A delegation states what may be done, within which limits, and when the delegate must escalate. It is scoped, revocable, and checkable by machine.

6. **Pointers, not copies.** Systems of record — books, bank, registry, tax authority, document stores — stay authoritative for their own data. The company description references them by location and, where possible, by content hash; it does not duplicate them.

7. **Current state first, history when needed.** The description of what is true now is the primary artifact. An append-only, verifiable history is available as a capability for consumers who need to establish what was true at a given moment; it is not a precondition for conformance.

8. **Useful at the smallest step.** A single file of self-declared facts is a conformant description. Every further step — more modules, stronger evidence, recorded history — adds value on its own, so adoption can be incremental.

9. **Legal persons as the identity foundation.** The specification addresses companies and the natural or legal persons authorized to act on their behalf. Agents act under delegation from those persons; they are not identities in their own right.

10. **Conventions over runtimes.** The specification defines data models, schemas, bindings and semantics. It does not mandate a runtime, storage system, programming language, or deployment model.

11. **European digital sovereignty as a design constraint.** The specification is designed to work end-to-end on European digital infrastructure, with no required dependencies on systems operating outside EU jurisdictional control. This is a design constraint, not a marketing position.

12. **Grounded in working infrastructure.** The specification binds to primitives that are already operational or legislated, rather than primitives that would need to be invented first.

13. **Foundation-stewarded future.** Long-term stewardship of Programmable Company will be vested in an independent Estonian Sihtasutus (foundation), to be formed at a later date. The current maintainer has committed not to serve as that foundation's executive director. Foundation governance will be independent from day one.

14. **Commercial implementations welcome and unprivileged.** Products and services built on Programmable Company are expected and encouraged. No commercial implementation — including any operated by the current maintainer or affiliated entities — has or will have a privileged relationship with the specification or its future foundation.

15. **Legible to humans, executable by machines.** Specification documents and company descriptions are written to be readable by owners, lawyers, engineers and regulators, and structured to be processed by agentic systems. Neither audience takes precedence over the other.
