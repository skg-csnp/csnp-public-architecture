# CSNP — Platform Capability Model

## Overview

CSNP defines platform capabilities that help application teams build, integrate, deploy, and operate domain services under consistent engineering and governance boundaries.

The capability areas below describe architectural responsibilities and intended outcomes. They are not a claim that every feature is fully automated, available in every environment, or production-ready.

---

## 1. Identity and Access Governance

CSNP separates platform-tool authentication from customer-facing application identity.

Capability responsibilities include:

- Single sign-on for platform control-plane tools
- Application identity mapping across configured external identity providers
- Canonical CSNP user identity references
- Separation of human-user and machine-to-machine identity
- Permission evaluation alongside service-local resource ownership and business rules

Platform-tool SSO and application identity are related but distinct responsibilities.

---

## 2. Continuous Integration and Artifact Management

The CI capability provides repeatable validation and artifact creation.

Typical responsibilities include:

- Source validation, compilation, and automated testing
- Container image creation
- Artifact versioning and traceability
- Publishing immutable build outputs to an artifact registry
- Quality and security checks appropriate to the repository and pipeline

CI produces artifacts; it does not become the deployment authority for runtime environments.

---

## 3. Deployment and Environment Governance

CSNP separates application source from deployment desired state.

Deployment responsibilities include:

- Workload-specific desired-state ownership in GitOps repositories
- Kubernetes reconciliation through ArgoCD
- Git-managed declarative Docker Compose deployment
- Explicit promotion between lifecycle environments
- Traceability of the desired artifact and configuration selected for each environment

Kubernetes uses pull-based GitOps. Docker Compose uses Git-managed configuration applied by a script or operator. These are related delivery models, not identical mechanisms.

---

## 4. Infrastructure and Configuration Management

Infrastructure automation provides repeatable provisioning and configuration of the resources that host platform and application services.

Secrets and sensitive configuration are managed through controlled platform services and deployment-specific access policies.

The architecture supports scoped access, lifecycle management, and auditability. Exact credential issuance, rotation, and injection mechanisms depend on the selected component and deployment profile; this overview does not claim that every credential is dynamically issued or automatically rotated.

---

## 5. Observability and Reliability

CSNP defines common observability expectations so that services can be operated and investigated consistently across technology stacks.

Capability areas include:

- Structured application logging
- Distributed tracing and request/business correlation
- Metrics collection and service-level visibility
- Readiness and liveness behavior
- Alerting and operational investigation
- Sensitive-data redaction in telemetry

The platform standard describes the intended cross-service contract. The actual telemetry sources and runtime coverage can differ by service and deployment.

---

## 6. Developer Experience and Service Onboarding

Developer experience capabilities aim to make compliant service delivery repeatable without hiding ownership or runtime boundaries.

Capability areas include:

- Repository and service conventions
- Reusable CI/CD patterns
- Architecture and integration contracts
- Deployment templates and workload-specific desired state
- Developer portal and self-service workflow direction
- Guardrails for identity, secrets, observability, and release governance

The level of automation may vary by service and maturity. A documented standard or template does not by itself establish that onboarding is fully self-service.

---

## Capability and Maturity Distinction

CSNP distinguishes among:

- **Defined:** An architecture or governance contract exists.
- **Implemented:** A corresponding capability exists in source code or a platform component.
- **Validated:** The capability has been exercised against a defined target and evidence is available.
- **Production-ready:** Operational, security, reliability, and ownership requirements have been assessed and accepted.

This document describes capability areas. It does not assign a universal maturity level to every capability or service.
