# SIDERETH

## Legal & Regulatory Infrastructure

SIDERETH is infrastructure for understanding, organizing, navigating, and acting within legal and regulatory systems.

It is designed as an ecosystem rather than a single application.

---

## Core Principle

> SIDERETH provides infrastructure for lawful, evidence-aware, human-controlled legal and regulatory workflows.

The system is designed around deterministic foundations, explicit contracts, provenance, authorization, human approval, and replaceable implementations.

---

## Architectural Spine

```text
Universal Domain Core
        ↓
Shared Capabilities
        ↓
Policy / Authorization / Approval
        ↓
Bounded Intelligence
        ↓
Workflow
        ↓
Independent Interfaces
        ↓
Domain Packs
```

---

## Trust Boundary

Consequential execution follows:

```text
Policy
   ↓
Authorization
   ↓
Human Approval
   ↓
Action Approved
   ↓
Execution Permitted
```

AI cannot manufacture human approval authority.

AI may propose, analyse, retrieve, classify, extract, or assist.

AI is not the legal authority.

---

## Universal Core

The universal core includes:

* Case
* Incident
* Party
* Document
* Evidence
* Event / Timeline
* Authority
* Jurisdiction
* Procedure
* Deadline
* Action
* Response
* Appeal
* Escalation
* Remedy
* Resolution
* Legal Source
* Provenance
* Audit

---

## Evidence Principle

Evidence is preserved before analysis.

Original evidence, derived artifacts, transformations, provenance, integrity information, and trust metadata must remain distinguishable.

AI analysis never replaces canonical evidence.

---

## Intelligence Principle

SIDERETH uses a provider-neutral intelligence contract.

Models and providers are replaceable.

The architecture does not depend on:

* a particular LLM
* Ollama
* a vector database
* a particular OCR engine
* an agent framework
* a cloud provider

Providers must conform to the SIDERETH intelligence boundary.

---

## Human Control

High-impact legal actions require human approval.

The system distinguishes:

* authorization
* human approval
* execution permission
* execution
* outcome

These are not interchangeable concepts.

---

## Engineering Principles

1. Universal core before domain proliferation.
2. Shared infrastructure instead of duplicated capability.
3. Independent interfaces and adapters.
4. Provider neutrality.
5. Evidence before interpretation.
6. Provenance before assertion.
7. AI assistance without autonomous legal authority.
8. Human approval for consequential actions.
9. Local-first and privacy-first design.
10. Archive before deletion.
11. Never force-merge.
12. Merge only after verification gates.

---

## Current Engineering State

Completed foundations include:

* Evidence Trust
* Evidence Persistence
* PostgreSQL atomicity proof
* Evidence repository hardening
* Party persistence
* Intelligence Contract
* Intelligence provider conformance testing
* Action / Authorization / Human Approval boundary

Current work:

* Canonical execution-gate verification

Parked for later:

* Ollama provider
* advanced agent runtime
* advanced retrieval infrastructure
* OCR expansion
* vector infrastructure
* advanced evidence intelligence
* edge acceleration

These capabilities must not dictate the universal architecture prematurely.

---

## Source of Truth

The repository is authoritative for:

* contracts
* architecture
* implementation
* tests
* decisions
* migration records
* security boundaries

The Wiki provides human-readable orientation and navigation.

When the Wiki conflicts with repository contracts or decision records, the repository is authoritative.

---

## Governance

Material architectural decisions are recorded in:

`docs/DECISION-REGISTER.md`

Architectural contracts are maintained under:

`docs/contracts/`

Audits are maintained under:

`docs/audits/`

Historical material is archived rather than silently deleted.

---

## SIDERETH Direction

SIDERETH is being developed as infrastructure that can support multiple legal and regulatory applications without forcing every application to rebuild the same foundations.

The objective is not to build one large application.

The objective is to build a reusable legal and regulatory infrastructure layer.
