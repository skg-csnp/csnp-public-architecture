# CSNP — Security and Trust Model

## Overview

CSNP uses identity-based security principles to define trust boundaries between users, platform tools, presentation applications, backend services, and asynchronous workloads.

The architecture follows least privilege, explicit authentication, resource-level authorization, and auditable changes. A trusted network location or successful authentication alone is not sufficient to authorize a business operation.

---

## 1. Identity Authority

CSNP separates two identity responsibilities:

### Platform control-plane identity

Keycloak provides identity-provider and single-sign-on capabilities for platform control-plane tools, such as engineering and deployment systems, and remains the provider for the legacy Keycloak-only compatibility boundary.

### Customer-facing application identity

csnp-identity owns canonical application identity management. It maps identities from configured external providers to a canonical CSNP user identity.

External provider subjects, groups, roles, scopes, and application claims are not the canonical CSNP user reference and are not authoritative CSNP business permissions.

The architecture also distinguishes human-user identity from machine-to-machine service identity. A service credential identifies the calling service; it does not establish the human subject of a user-initiated business operation.

---

## 2. Presentation and API Access Boundaries

CSNP defines different access paths for browser applications and external API consumers:

- Web and Admin browser traffic reaches backend-for-frontend (BFF) services through same-origin routes on the relevant user interface.
- BFF services are private backend components and do not require dedicated public hostnames.
- The public API Gateway provides versioned API access for non-browser consumers such as mobile applications, partners, QA, and automation.

The BFF validates the approved browser authentication context and participates in the application identity flow. For human-user business requests, the architecture uses an identity-owned internal trust context rather than treating an external provider token or provider-specific claim as the downstream business identity.

Downstream domain services remain responsible for validating the authentication material appropriate to the request and enforcing resource ownership, row-level restrictions, endpoint access rules, and business invariants.

---

## 3. Service-to-Service and Event Trust

CSNP distinguishes synchronous request authentication from asynchronous event trust.

- A receiving service validates the authentication material appropriate to its API and request type.
- Machine-to-machine calls use an approved service-identity model.
- Asynchronous events identify their source and carry the metadata required by the event contract.
- User access tokens and refresh tokens must not be copied into event payloads.
- Event-source trust does not remove consumer-side validation or business invariants.
- Domain services remain owners of their own data and processing rules.

These controls prevent network or publisher trust from being treated as universal authorization.

---

## 4. Secrets and Credential Governance

Secrets, signing material, and sensitive configuration require controlled storage and access.

The platform capability model includes:

- Centralized secret and key-management services
- Scoped access policies
- Separation of environment credentials
- Controlled delivery of secrets to approved workloads
- Auditable access and credential lifecycle processes

The exact injection, issuance, and rotation mechanisms depend on the deployment target and component. This public overview does not claim that static credentials have been eliminated or that every credential is automatically rotated.

---

## 5. Network and Runtime Boundaries

Network segmentation and controlled ingress reduce exposure between platform services and application workloads.

They complement identity validation and authorization; they do not replace them.

Deployment environments maintain logical separation of configuration, credentials, policies, and destinations. Whether that separation uses shared or physically isolated infrastructure depends on the selected deployment profile.

---

## 6. Secure Delivery

Secure delivery practices are intended to make application changes traceable and controlled:

- Source changes are reviewed through repository governance.
- CI validates source and creates versioned artifacts.
- Runtime desired state is managed separately from application source.
- Environment promotion is explicit and auditable.
- Access to infrastructure and deployment controls is restricted.

The existence of a policy or pipeline pattern is not proof that every repository or runtime has completed every security control.

---

## Security Design Principles

- Verify identity rather than trusting network location.
- Apply least privilege to users, services, and deployment systems.
- Keep human-user and machine-to-machine identity distinct.
- Enforce authorization at the appropriate service and resource boundary.
- Do not propagate user access tokens through asynchronous messages.
- Protect secrets and sensitive telemetry.
- Keep deployment changes traceable and environment-scoped.

---

## Scope

This document is a public, high-level description of trust boundaries. It intentionally excludes internal endpoints, network addresses, credential material, private topology, operational procedures, and environment-specific security configuration.
