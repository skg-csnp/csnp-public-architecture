# From Traditional Deployment to Kubernetes & GitOps

**A practical technical talk through a real-world CSNP architecture**

- **Session:** Friday, 11 December 2026
- **Time:** 19:00–22:00 (UTC+7, Ho Chi Minh City)
- **Format:** Technical discussion, architecture walkthrough, and demonstration
- **Audience:** Developers and engineers who know Docker; the session assumes mixed experience with Kubernetes.

This material explains why Kubernetes exists, how its control system works, and how GitOps with Argo CD changes the way teams manage application delivery. It combines general engineering concepts with a sanitized CSNP case study and the presenter's experience moving from host-based deployment to declarative delivery.

## What you should take away

By the end of the session, you should be able to:

1. Distinguish process management, container runtime, multi-container composition, and cluster orchestration.
2. Explain why Kubernetes is useful—and identify cases where it is unnecessary.
3. Describe the Kubernetes control plane, worker-node components, controllers, scheduling, and workload recovery.
4. Explain the difference between Jenkins pushing a deployment with `kubectl` and Argo CD reconciling a Git-managed desired state.
5. Understand the two reconciliation layers: Git-to-cluster reconciliation and Kubernetes workload reconciliation.

## Agenda

| Time (UTC+7) | Topic | Duration |
|---|---|---:|
| 19:00–19:10 | Opening: the deployment problem | 10 min |
| 19:10–19:35 | Part 1 — WHY Kubernetes? | 25 min |
| 19:35–20:30 | Part 2 — HOW Kubernetes works | 55 min |
| 20:30–20:40 | Break | 10 min |
| 20:40–21:35 | Part 3 — Kubernetes and GitOps in CSNP | 55 min |
| 21:35–21:45 | Break | 10 min |
| 21:45–22:00 | Discussion and Q&A | 15 min |
| **Total** |  | **180 min** |

## Learning path

1. [01 — Why Kubernetes?](01-why-kubernetes.md)  
   Follow the evolution from VM-based deployment and scripted releases to containers and orchestration.

2. [02 — How Kubernetes Works](02-how-kubernetes-works.md)  
   Understand desired state, the API server, controllers, scheduling, Pods, Services, and failure handling.

3. [03 — Kubernetes with CSNP](03-kubernetes-with-csnp.md)  
   See how workload repositories, Kustomize overlays, Argo CD Applications, and Kubernetes fit together.

4. [04 — Demo Walkthrough](04-live-demo-guide.md)  
   Follow a safe, sanitized walkthrough for observing a GitOps-managed workload.

5. [References](references.md)  
   Official documentation used to prepare the material.

## How to use this material

The three main chapters are designed to be read before or after the talk. The demo walkthrough is a presentation aid, not an operational runbook for the private CSNP environment.

The CSNP examples describe repository configuration inspected on **8 December 2026**. Use the following evidence terms consistently:

| Evidence level | Meaning |
|---|---|
| **Declared** | A desired configuration or resource is present in a Git manifest or other source-controlled definition. |
| **Implemented** | The corresponding code, workflow, controller configuration, or platform component exists. This alone does not prove that a particular release or workload is running successfully. |
| **Runtime verified** | The behavior or status was directly observed in a named target environment at a stated time. |

The CSNP case study in this material is based primarily on **Declared** evidence from repository manifests. It does not claim that the selected live Argo CD Application is currently Synced or Healthy, nor that the complete CI-to-runtime release path has been validated end to end. Those claims require a separate live check.

No credentials, private endpoints, cluster access instructions, or environment-specific secrets are included. Examples that contain placeholder names are illustrative and must be adapted before use.

## The central question

> We already have Docker. Jenkins can build an image. Kubernetes can run it. Jenkins can even deploy to Kubernetes with `kubectl`. So what problem does GitOps with Argo CD solve?

The talk answers this question by separating the responsibilities of CI, orchestration, and continuous reconciliation.
