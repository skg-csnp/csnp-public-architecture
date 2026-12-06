# CSNP — Developer Platform Journey

## Overview

The CSNP developer journey describes how an application change moves from domain-owned source code through validation, artifact creation, deployment configuration, environment promotion, and runtime operation.

The workflow preserves clear ownership between application repositories, platform tooling, and deployment repositories.

---

## 1. Start with Domain and Repository Ownership

A new service or change begins in the repository that owns its domain or client responsibility.

Typical repository boundaries include:

- Domain repositories for business services
- UI repositories for Web, Admin, and Mobile applications
- BFF repositories for client-specific backend orchestration
- Platform repositories for shared runtime capabilities

Application repositories own application source code, tests, and CI logic. Deployment manifests and runtime desired state are maintained separately.

Technology choices follow domain and service requirements rather than forcing every domain into one programming language.

---

## 2. Build to Shared Engineering Contracts

Services integrate with the platform contracts appropriate to their responsibility, including:

- Canonical identity and approved authentication flows
- Explicit service and data ownership boundaries
- API and asynchronous integration contracts
- Structured logging, tracing, metrics, and health behavior
- Configuration and secret-management expectations

These contracts promote interoperability without requiring all services to use the same implementation language or framework.

---

## 3. Validate and Publish an Immutable Artifact

The CI workflow typically performs:

- Source validation and compilation
- Automated tests
- Code and dependency checks appropriate to the repository
- Container image creation
- Artifact publication and version tracking

The resulting artifact is identified by a version and, where supported, an immutable digest.

CI is responsible for validating and producing the artifact. It does not directly deploy workloads to Kubernetes.

---

## 4. Define Runtime Desired State Separately

The owning workload GitOps repository declares how the artifact should run.

The repository responsibilities are separated:

- Application repositories own source code and CI.
- Workload-scoped GitOps repositories own their workload's deployment desired state.
- The root GitOps repository composes Kubernetes bootstrap and application references; its Docker responsibility covers root ingress and deployment orchestration.
- The GitOps workspace/support repository provides coordination and tooling context; it is not the canonical owner of workload-specific manifests.
- Infrastructure repositories own infrastructure provisioning definitions.

This separation prevents application source repositories and shared workspace repositories from becoming deployment-manifest catch-alls.

---

## 5. Deploy According to the Selected Runtime

CSNP defines two distinct deployment-control paths.

### Kubernetes

1. The desired state is committed to the owning GitOps repository.
2. The relevant root composition references the workload configuration.
3. ArgoCD pulls and reconciles the declared state.
4. Runtime state is assessed separately from the presence of Git configuration.

This is the pull-based GitOps path.

### Docker Compose

1. The desired Compose configuration is committed to the owning workload GitOps repository.
2. Root deployment configuration and ingress are maintained separately.
3. A deployment script or operator action applies the declared state through Docker Compose.

This is Git-managed declarative deployment. It is not described as strict GitOps because it does not use a continuously pull-reconciling agent.

---

## 6. Promote Across Lifecycle Environments

CSNP uses Development (DEV), User Acceptance Testing (UAT), and Production (PRO) as logical lifecycle environments.

Environment isolation is required, but it does not automatically require three physically separate infrastructure stacks.

A deployment profile determines whether infrastructure and control-plane resources are shared or isolated. The same application architecture can be adapted to the selected profile while preserving environment-scoped configuration, credentials, policies, and deployment destinations.

Promotion between environments is explicit and traceable. The same approved artifact should be promoted rather than rebuilt independently for each environment.

---

## 7. Operate and Improve

After deployment, the service is operated using the capabilities available in its target environment:

- Health and readiness signals
- Structured logs and distributed traces
- Metrics and alerting
- Controlled configuration and secret access
- Incident investigation and release history

Operational maturity and runtime health must be evaluated using evidence from the actual target. A successful build or a GitOps configuration commit alone does not establish that a workload is healthy or production-ready.

---

## Presentation Access

For browser-based experiences:

- Web uses its same-origin BFF route for Web-specific backend needs.
- Admin uses its same-origin BFF route for Admin-specific backend needs.
- The public API Gateway remains the versioned API contract for non-browser consumers.

This keeps UI-specific composition behind the appropriate BFF while preserving a separate public API boundary.

---

## Continuous Improvement

Architecture standards, reusable delivery patterns, and developer workflows evolve as services and deployment targets mature. Improvements should preserve repository ownership, security boundaries, and evidence-based claims about implementation and runtime state.
