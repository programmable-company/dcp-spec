# Changelog

## Unreleased

Direction change: business needs first, legal trust supplied from outside the specification. `VISION.md` and `PRINCIPLES.md` rewritten accordingly — the core models how a company operates (relationships, delegation to agents, money rules, commitments, decisions), trust is graded and computed from evidence, and the signed event log becomes optional. Motivated in part by the political agreement on European Business Wallets (COM(2025) 838, 11 December 2026), which covers the legal trust layer.

[SEP-0001](seps/SEP-0001-assurance-levels.md) drafted: assurance levels (`self-declared`, `org-signed`, `qualified`, `attested`), evidence types, `core/lifecycle` made optional.

## 2026-05-04

Project umbrella named **Programmable Company**, hosted at <https://programmable.company>. The protocol underlying this work was originally drafted as the Agentic Company Protocol and then renamed to the Declarative Company Protocol (commit `bd56929`). With this draft, the project / specification split is settled: *Programmable Company* is the name of the project, and *Declarative Company Protocol* (DCP) is the name of its first specification — the data layer. Repository moved from `the-agentic-company/acp-spec` to `programmable-company/dcp-spec`.

First DCP draft, `2026-05-04`, published. Sources: [`specification/2026-05-04/`](specification/2026-05-04/) (prose) and [`schema/2026-05-04/`](schema/2026-05-04/) (TypeScript and generated JSON Schema). Scopes the data shape of a conforming repository, JCS canonicalization, JWS/JAdES signing, capability declaration, and date-based versioning. The interaction/runtime layer is deferred to the future programmable-layer specification, which will join DCP under the same Programmable Company project.

Estonia profile skeleton added under [`profiles/estonia/`](profiles/estonia/). Specification Enhancement Proposal (SEP) template added under [`seps/`](seps/).

## 2026-04-22

Initial public repository. Vision and principles published; specification work to follow.
