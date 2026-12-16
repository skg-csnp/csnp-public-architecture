# CSNP — Core Services Network Platform

CSNP (Core Services Network Platform) is an evolving platform architecture and engineering project focused on domain-oriented distributed systems, platform governance, identity boundaries, and repeatable application delivery.

This repository provides a **sanitized, public-facing overview** of the CSNP architecture. It explains the major architecture layers, capability areas, security boundaries, selected design decisions, and the developer delivery journey.

The documentation describes architectural direction and selected design patterns. It does **not** certify that every capability is implemented, enabled in every environment, production-ready, or independently validated.

---

## Platform Scope

CSNP brings together several related areas:

- **Fintech:** Wallet, Payment, Ledger, Payout, and Trading capabilities.
- **Trade Finance:** Offer scheduling, invoice financing, factoring, letters of credit / trust receipts, fund requests, and customer limits.
- **Compliance:** KYC, AML, and risk-observation workflows.
- **Platform services:** Shared capabilities such as notification and platform integration services.
- **Presentation:** Web, administration, and mobile application experiences.
- **Platform engineering:** Identity, CI/CD, deployment governance, infrastructure automation, secrets management, and observability.

Social is treated as a future product scope. Its presence in the broader architecture does not imply product approval or production readiness.

---

## Core Design Principles

- Domain ownership and explicit service boundaries
- Single responsibility for each repository and service
- Clear separation between application source and deployment desired state
- Identity-based trust and least-privilege access
- Service-owned data and controlled cross-domain integration
- Immutable build artifacts and auditable environment promotion
- Runtime-specific deployment adapters rather than assuming one deployment mechanism fits every target

---

## Architecture Documentation

| Document | Purpose |
|---|---|
| [Architecture Overview](CSNP-Architecture-Overview.md) | Major architecture layers, domains, clients, and runtime models |
| [Architecture Decisions](CSNP-Architecture-Decisions.md) | Selected accepted design decisions and their boundaries |
| [Platform Capabilities](CSNP-Platform-Capabilities.md) | Platform capability areas and their intended responsibilities |
| [Security and Trust Model](CSNP-Security-Trust-Model.md) | Identity authority, trust boundaries, and security principles |
| [Developer Journey](CSNP-Developer-Journey.md) | From service ownership and CI through deployment and operations |

---

## Shared AI Engineering Framework

This repository also owns the reusable [Shared AI Engineering Framework](ai-engineering/README.md), which defines common AI agent roles, Work Item lifecycle, guardrails, and engineering documentation standards for project adapters.

---

## Technical Talks

| Talk | Description |
|---|---|
| [From Traditional Deployment to Kubernetes & GitOps](talks/kubernetes-and-gitops/README.md) | A practical talk on why Kubernetes exists, how it works, and how GitOps with Argo CD fits into a CSNP case study |

---

## How to Read This Repository

This is an executive- and developer-level architecture overview, not an operational manual or a complete internal specification.

Keep these distinctions in mind:

- **Architecture direction** describes the intended boundaries and patterns.
- **Implementation** means a capability exists in source code or a selected component.
- **Runtime validation** means a specific deployment has been exercised and verified.
- **Production readiness** requires separate evidence, operational controls, and approval.

A design description alone is not proof of implementation, deployment, or production readiness.

Operational runbooks, provisioning details, internal endpoints, credentials, private network topology, and environment-specific configuration are intentionally excluded.

---

CSNP is an evolving engineering effort. This public repository is maintained as a high-level architecture reference and may be refined as the platform architecture evolves.
