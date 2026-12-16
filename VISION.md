# Vision

*This document is pre-alpha and subject to revision. It states intent, not commitment to specific technical choices.*

## The Agentic State needs a Programmable Company counterpart

A generation of digital-state infrastructure is being reframed, under the banner of the Agentic State, as a machine-actionable substrate: identity, registries, tax, and interoperability layers that agentic systems can interact with as natural counterparties, rather than as digitized versions of paper-era forms. This reframing only closes the loop if the *other* side of the interaction — the company — is also addressable in the same terms.

Today it is not. A company, as seen by any given system, is a fragmented bundle: a registry entry in one place, bylaws in a PDF somewhere, a list of signatories in a bank's CRM, spending rules in an accountant's head, contracts and deadlines in a spreadsheet, the reasons behind past decisions in someone's email. No two systems agree on what a company is or what it does. Every integration re-models the same entity from scratch.

The cost of that fragmentation has changed. Companies are starting to delegate day-to-day work to software agents: booking invoices, routing expenses, preparing payments, answering counterparties, filing reports. An agent can only do that work safely if it knows how the company actually operates — who it is related to, which rules apply to money, what it has promised to whom, what it may do on its own and what it must escalate. Today that knowledge is written as prose for humans, re-explained to every agent, and interpreted differently by each one.

Programmable Company exists to give the company itself a machine-readable representation of how it operates — portable across systems, legible to humans and agents alike, and anchored in the trust infrastructure the state already provides.

## Business first, legal trust supplied by those who already supply it

The first draft of this project started from the legal side: cryptographic identity, qualified signatures on every event, a hash-chained log as the only source of truth. That is the right foundation for a court, and the wrong starting point for a company. Legal acts — formation, resolutions, changes of directors — happen a handful of times a year. Operational decisions happen every day, and those are what agents need to understand.

At the same time, the legal trust layer is being built by the parties best placed to build it. The European Union's proposal for **European Business Wallets** (COM(2025) 838; political agreement between Council and Parliament announced on 11 December 2026) gives companies a common way to prove who they are, share trusted information, sign documents, communicate securely, and manage who can act on their behalf, on top of eIDAS. National registries already publish authoritative records. Qualified trust service providers already issue signatures and seals.

Programmable Company therefore does not build its own trust stack. It defines how a company describes itself and its operating rules, and how each statement in that description points to whatever evidence backs it — from "the company says so" up to "the registry attests to it". Trust is graded, not binary, and supplied from outside the specification.

## What a programmable company is

A programmable company, in the sense this project uses the term, is a company whose operating model exists as structured, machine-readable data rather than as the backend of a particular product or the memory of a particular person.

Concretely, this means:

- **Identity and relationships.** The company is canonically referenced, and its relations — owners, subsidiaries, brands, clients, partners — are declared as data.
- **Authority and delegation.** Who may act on the company's behalf is declared, including what a human has delegated to an agent: which actions, within which limits, and when the agent must ask.
- **Money rules.** How costs are routed between entities, who invoices whom, what intercompany arrangements exist.
- **Commitments.** Contracts, rates, recurring obligations and statutory deadlines.
- **Decisions.** What was decided, by whom, and why — so that future humans and agents can apply the reasoning, not just the outcome.
- **Pointers to the systems of record.** Books, bank, registry and tax authority remain authoritative for their own data; the company's description refers to them instead of copying them.
- **Graded trust.** Every statement carries its provenance and the level of assurance behind it. Consumers decide what level an action requires.

A programmable company is not a company run by AI. It is a company whose structure and rules are *available* to agentic systems: one whose authority can be checked mechanically, whose rules can be applied consistently, and whose history can be audited when it matters.

## Why Estonia first

Estonia is the jurisdiction where the preconditions for this project are already operational rather than aspirational.

Legal-person identity exists at the state level as the registrikood, and e-Residency extends company formation to non-residents. Personal identity is cryptographic and universally deployed: Smart-ID, Mobile-ID, and the eID card provide qualified electronic signatures. ASiC-E is the default format for legally binding digital documents. X-Road has been production interoperability infrastructure for over two decades. The commercial registry is API-accessible, and tax, employment and invoicing already flow through services that assume machine-to-machine interaction.

This is why the project is drafted Estonia-first. It is explicitly not Estonia-exclusive. The core is jurisdiction-neutral; jurisdiction-specific bindings live in profiles, and the European Business Wallet is the natural portability target across the EU.

## What the project aims to standardize

- **Company description** — the shape of a company's identity, relationships, and operating rules as data.
- **Delegation** — how authority flows from legally recognized persons to humans and agents, scoped and revocable.
- **Operational modules** — money rules, commitments, decisions, and further modules added through the SEP process.
- **Provenance and assurance** — how each statement references its evidence, and how consumers determine the effective level of trust.
- **History** — how changes are recorded when a consumer needs an auditable record of what was true when.
- **Bindings** — how the description connects to registries, trust services and business wallets in each jurisdiction.

None of these will mandate a particular runtime, storage system, or programming language.

## Non-goals

Programmable Company is not a product. It will not be sold, licensed, or gated. There is no hosted offering that "is" Programmable Company.

Programmable Company is not a runtime, a UI framework, or an agent framework. Conforming implementations may be libraries, services, SaaS products, or a Git repository maintained by hand.

Programmable Company is not a trust service or a wallet. It consumes signatures, seals, attestations and wallet credentials; it does not issue them.

Programmable Company is not a replacement for legal systems or systems of record. Where the specification and applicable law differ, applicable law governs; where the description and a system of record differ, the system of record governs.

Programmable Company is not an attempt to define what a company should be. It is a convention for describing companies as they already operate, in a form that agentic systems can work with.

## What comes next

The next dated draft of the Declarative Company Protocol will reorganize around this vision: a small business-first core, assurance levels on every statement, delegation to agents as a first-class module, and the event log as an optional capability for those who need it. Each change arrives as a SEP under [`seps/`](seps/).

The first reference implementation is a working holding company — Created At OÜ — whose existing knowledge base and agent guardrails are the test case the draft is measured against.

Substantive community contributions are not yet invited. That will change once the reorganized draft has a coherent shape.
