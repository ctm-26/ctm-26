# Chris · ctm-26

I build **local-first systems** that turn intent into inspectable, permissioned, reversible action — small kernels that each own one domain of real-life data, and agent infrastructure that is governed rather than trusted.

This repository contains exactly one file: the map. Every system below lives in its own repository.

## Kernels — one domain each

| System | Repo | What it does | Status |
|---|---|---|---|
| **Treasury Kernel** | [ctm-App26](https://github.com/ctm-26/ctm-App26) | Local-first personal finance ledger with a paper-trading sandbox. One SQLite schema, two clients — a C CLI (the canonical kernel) and a SwiftUI iPad app — with CI checking both, including schema parity between them. | In development |
| **Inbox Kernel** | [EmailInjestEngine](https://github.com/ctm-26/EmailInjestEngine) | Email intelligence layer: turns inbox messages into structured local records — contact and company timelines, receipts, active deals, account notices. | MVP framework — mock provider, no live mail connection yet |
| **Road Kernel** | [Road-Kernal](https://github.com/ctm-26/Road-Kernal) | Private iPadOS map cockpit: a personal knowledge graph over Apple Maps — observed traffic signals, light timings, private pins — stored locally, exported as signed content-addressed bundles. | Design phase — fresh start after a documented postmortem of the first build |

## Layers — shared across kernels

| System | Repo | What it does | Status |
|---|---|---|---|
| **Governed Agent Runtime** | [governed-agent-runtime](https://github.com/ctm-26/governed-agent-runtime) | Spec-first runtime for AI agents that learn from verified outcomes **without silently expanding their authority**. Definitions, invariants, schemas, threat models, and executable tests before implementation. Apache-2.0. | Research scaffold, v0.1.0-draft |
| **Social Memory Vault** | [Social-Memory-Vault](https://github.com/ctm-26/Social-Memory-Vault) | Explainable sparse graph-vector memory layer for LLM systems — retrieval that can show *which graph path* contributed to a result, not just which text matched. | Research prototype, v0.1.0 — core implementation with validation tests |

## Standalone

| System | Repo | What it does | Status |
|---|---|---|---|
| **CyberSim** | [simComp](https://github.com/ctm-26/simComp) | Sandboxed, block-based cyber-defense simulator: watch an infection propagate, quarantine nodes, learn defense concepts — every object is fake, zero real I/O. | Browser prototype |

## The through-line

Data stays local and owned. State is inspectable. Actions are permissioned and reversible. Status lines are honest — "design phase" means design phase.

> Housekeeping note: some repo names and default branches are mid-cleanup; the product names above are canonical.

---

Christopher T. Moore · [christophertmoore.com](https://christophertmoore.com)
