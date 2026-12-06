# CSNP — Architecture Decisions Summary

## Overview

This document summarizes selected platform-level architecture decisions that shape CSNP. It is a public overview, not a complete Architecture Decision Record (ADR) catalog.

A decision describes an approved design boundary. It does not, by itself, prove that every related implementation has been completed or validated in every runtime.

---

## 1. Repository and Ownership Boundaries

CSNP separates repositories by responsibility:

- Domain application repositories own application source code and CI logic.
- UI repositories own their presentation applications.
- BFF repositories own client-specific backend orchestration.
- GitOps repositories own deployment desired state.
- Infrastructure repositories own infrastructure-as-code.
- Documentation repositories own architecture and governance material.

A repository's existence does not automatically make it an active runtime or production target. Planned and legacy repositories must remain distinguishable from active implementation scope.

---

## 2. Identity Authority Boundaries

CSNP distinguishes platform identity from customer-facing application identity:

- **Keycloak** is the Identity Provider for platform control-plane tools and the legacy Keycloak-only compatibility boundary.
- **csnp-identity** is the canonical application identity-management service. It maps configured external identity providers to a canonical CSNP user identity.
- External provider subjects and provider-specific role claims are not canonical CSNP user identities or authoritative business permissions.
- Human-user identity and machine-to-machine service identity are distinct trust contexts.

The canonical application identity model is designed to avoid coupling business services to one external identity provider.

---

## 3. BFF and Public API Gateway Separation

CSNP separates UI-specific backend traffic from public, versioned API traffic:

- Web and Admin applications use dedicated BFF services for client-specific aggregation and orchestration.
- Browser access to BFF services uses same-origin UI routes; BFF services do not need public subdomains.
- The public API Gateway provides versioned contracts for mobile, partner, QA, automation, and other non-browser API consumers.
- BFF services do not own business data or replace domain-service authorization and invariants.

This boundary reduces coupling between browser-specific needs and externally consumed API contracts.

---

## 4. Canonical Application Identity References

The canonical CSNP user identity is owned by the application identity service and represented independently of external provider subjects.

Cross-service user references use a canonical UUID identity reference. Domain aggregate identifiers remain owned by their respective domains and may use different identifier strategies.

This separates a person's identity across the platform from the identifiers of wallets, payments, orders, trades, or other domain aggregates.

---

## 5. Event-Driven Integration and Messaging

CSNP uses asynchronous messaging for selected cross-service workflows where decoupling and reliable processing are required.

The platform defines cross-language messaging interoperability over RabbitMQ for applicable integration contracts. Event contracts are explicit and version-conscious; services remain responsible for their own business state and consumer-side invariants.

Messaging is not a blanket replacement for synchronous APIs, and an event does not transfer ownership of another service's data.

---

## 6. Deployment Control Models

CSNP shares declarative desired-state and promotion principles across runtime targets, but the reconciliation mechanisms differ:

- **Kubernetes:** Git-backed desired state is continuously pulled and reconciled by ArgoCD.
- **Docker Compose:** Git-backed declarative configuration is applied by deployment scripts or operator action until a pull-based reconciler is introduced.

Application CI produces deployable artifacts. Deployment repositories define how selected artifacts should run; the CI system is separated from runtime deployment authority.

---

## 7. Observability and Frontend Modularity

The platform defines common observability expectations for services across supported languages and runtimes, including consistent telemetry, correlation, readiness, and sensitive-data handling.

Frontend applications also follow a modular architecture with explicit module boundaries and public APIs. These standards provide common design constraints while leaving implementation details appropriate to each technology stack.

---

## Decision Governance

Platform-level decisions establish cross-repository boundaries. Repository-local decisions may add domain or implementation detail, but must not redefine platform-wide contracts.

This public summary should be read as an explanation of selected decisions, not as a substitute for the authoritative decision records or implementation evidence.
