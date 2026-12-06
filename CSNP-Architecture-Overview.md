# CSNP — Architecture Overview

## Overview

CSNP (Core Services Network Platform) is an evolving platform architecture and engineering project for building and governing domain-oriented distributed applications. It combines business-domain services with shared platform capabilities, user-facing applications, and deployment automation.

The architecture is designed to support more than one infrastructure and runtime profile. It separates application design from infrastructure-specific deployment details so that the same domain boundaries can be preserved while deployment mechanisms are adapted to the selected target.

This overview describes the architecture model. It is not a statement that every described capability is deployed or production-ready in every environment.

---

## Architecture Layers

### 1. Infrastructure Foundation

Provides the compute, storage, networking, virtualization, and cloud resources on which platform services and application workloads run.

The infrastructure implementation may differ by deployment profile. Infrastructure-specific provisioning and operational details are outside the scope of this public overview.

### 2. Platform Control Plane

Provides the shared controls used to build, secure, deploy, and observe application workloads.

Capability areas include:

- Platform access and identity for engineering tools
- Secrets and key management
- CI pipelines and artifact publishing
- Deployment desired-state management
- Observability and operational insight
- Developer standards and service onboarding

The control plane governs workloads; it is separate from the business logic executed by those workloads.

### 3. Runtime and Delivery Plane

Hosts application services and supporting runtime components.

CSNP defines distinct deployment-control models:

- **Kubernetes:** Desired state is stored in Git and continuously reconciled by ArgoCD. This is the pull-based GitOps model.
- **Docker Compose:** Desired state is stored declaratively in Git and applied through deployment scripts or operator action. This is Git-managed declarative deployment, not strict continuously reconciled GitOps.

Both models use versioned application artifacts and controlled environment promotion. The deployment mechanism is selected and adapted for the target runtime; application source repositories do not own deployment manifests.

### 4. Application and Experience Layer

Contains domain services and client-facing applications.

#### Business domains

- **Fintech:** Wallet, Payment, Ledger, Payout, and Trading.
- **Compliance:** KYC, AML, and risk-observation capabilities.
- **Trade Finance:** Offer scheduling, invoice financing, factoring, letters of credit / trust receipts, fund requests, and customer limits.

These domains have separate application ownership and data boundaries.

Social is a future product scope. Its inclusion as a possible domain does not imply product approval, complete implementation, or production readiness.

#### Shared platform applications

Shared platform runtime responsibilities include capabilities such as notification and existing platform compatibility components. A shared platform repository is not a catch-all owner for new business domains.

#### Presentation applications

- Customer-facing web experience
- Administrative web experience
- Mobile application experience

The Web and Admin applications use dedicated Backend-for-Frontend (BFF) services for client-specific aggregation and orchestration.

---

## Client Access Boundaries

CSNP separates browser-specific backend access from public API access:

- Web and Admin browser traffic reaches BFF services through same-origin routes owned by the corresponding UI.
- BFF services are private application components and do not require dedicated public hostnames.
- The public API Gateway provides versioned API contracts for non-browser clients such as mobile applications, partners, QA, automation, and API tooling.
- BFF services do not own domain data or replace domain-service business rules.

This separation keeps presentation-specific concerns out of public API contracts and business-domain services.

---

## Architectural Principles

### Domain ownership

Each business domain owns its application behavior and data. Cross-domain collaboration uses explicit APIs or asynchronous integration contracts rather than direct access to another service's database.

### Separation of concerns

Application source, user interfaces, BFF services, infrastructure provisioning, and deployment desired state have distinct repository responsibilities.

### Identity and trust boundaries

Authentication establishes an identity context; authorization also requires the relevant permission, resource-ownership checks, and domain invariants. Network location alone does not establish trust.

### Asynchronous integration

Asynchronous messaging and domain events are used where they improve decoupling and workflow resilience. They complement synchronous APIs rather than replacing every service interaction.

### Repeatable delivery

Build artifacts are versioned and treated as immutable. Environment promotion is explicit and auditable, while deployment configuration is adapted to the selected runtime.

---

## Architecture Scope and Status

CSNP evolves through design, implementation, and validation. The presence of a domain, service, platform component, or deployment repository in the architecture does not by itself prove that it is complete, enabled, operational, or production-ready.

This document intentionally omits private infrastructure topology, internal endpoints, operational procedures, and environment-specific configuration.
