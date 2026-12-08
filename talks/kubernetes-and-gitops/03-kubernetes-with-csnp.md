# 03 — Kubernetes and GitOps in CSNP

**From CI pipelines to Git-managed desired state**

Estimated time: 55 minutes

## 1. Keep the responsibilities separate

A delivery platform has several distinct responsibilities:

| Concern | Responsibility |
|---|---|
| Application source | Owns application code and tests |
| Continuous Integration (CI) | Validates code and builds an application artifact |
| Container registry | Stores versioned container images |
| Workload GitOps repository | Owns deployment desired state for a workload and environment |
| Argo CD | Observes Git and reconciles the selected application resources into Kubernetes |
| Kubernetes | Schedules and maintains the running workloads |

These responsibilities can be implemented by different products. Jenkins, GitHub Actions, and Azure DevOps can all participate in CI. Argo CD is not a replacement for those CI systems.

## 2. Direct deployment: Jenkins pushes to Kubernetes

A common deployment design is:

```mermaid
flowchart TD
    SRC["Application repository"] --> CI["Jenkins pipeline"]
    CI --> BUILD["Build / test / build image"]
    BUILD --> REG["Container registry"]
    REG --> DEP["Jenkins deployment stage"]
    DEP -->|"kubectl / Helm over Kubernetes API"| API["Kubernetes API Server"]
    API --> CTRL["Kubernetes controllers"]
    CTRL --> RUN["Running workloads"]
```

The Jenkins agent does not need to SSH into a worker node. It can use a suitable kubeconfig or another supported credential mechanism to authenticate to the Kubernetes API over HTTPS.

This is a valid Kubernetes deployment pattern. Kubernetes controllers still perform their normal reconciliation after the API objects are updated.

However, the CI pipeline is responsible for initiating deployment. If the team wants continuous comparison between a Git repository's desired state and the cluster's live state, it must provide that capability separately.

## 3. GitOps: commit the desired state and let a controller sync it

In a GitOps delivery model, the deployment configuration is stored in Git. A controller observes the configured source and compares it with the live cluster state.

```mermaid
flowchart TD
    SRC["Application repository"] --> CI["CI: build / test / image"]
    CI --> REG["Container registry"]
    CI -->|"Commit image reference / manifest change"| GIT["Workload GitOps repository"]
    GIT --> ARGO["Argo CD Application Controller"]
    ARGO -->|"Compare and sync"| API["Kubernetes API Server"]
    API --> KCTRL["Kubernetes controllers"]
    KCTRL --> PODS["Running workloads"]
    PODS -. "Live state observed by Argo CD" .-> ARGO
```

A typical flow is:

1. A developer changes application source.
2. CI validates the change and produces a versioned container image.
3. The image is published to a registry.
4. An approved automation or release process updates the image reference in the workload GitOps repository.
5. Argo CD observes the configured Git revision and renders the manifests.
6. The Argo CD Application Controller compares desired resources with live resources.
7. Depending on the sync policy, Argo CD reports OutOfSync, waits for manual approval, or applies the changes.
8. Kubernetes controllers then reconcile the workload objects into running Pods.

Git remains the reviewable source for deployment intent. The CI system does not need direct Kubernetes access when it only updates Git and Argo CD performs automated synchronization. The CI system still needs permission to write to the GitOps repository.

## 4. What problem does Argo CD solve?

The important question is not whether Jenkins can deploy to Kubernetes. It can.

The question is whether the team wants a dedicated controller to continuously compare Git-managed desired state with cluster live state and provide a consistent view of application synchronization.

| Concern | Jenkins + kubectl (basic push model) | GitOps + Argo CD |
|---|---|---|
| Build and test | Jenkins | Jenkins or another CI tool |
| Image publishing | CI pipeline | CI pipeline |
| Deployment trigger | Pipeline execution | Git revision/change and configured sync policy |
| Apply deployment resources | Jenkins invokes kubectl/Helm | Argo CD performs sync |
| Source of deployment intent | Manifests selected by the pipeline | Configured Git repository, revision, and path |
| Git-to-cluster drift visibility | Requires additional tooling or workflow | Built into Argo CD comparison |
| Automatic sync | Implemented by the pipeline or another mechanism | Can be configured in the Application |
| Self-heal of live drift | Requires a separate mechanism | Can be enabled with `selfHeal` |
| Pruning removed resources | Pipeline/tooling must handle it | Can be enabled with `prune` |

This comparison describes a basic Jenkins push model, not every possible Jenkins architecture. Jenkins can use plugins, diff tools, policy checks, or other controllers. The difference is that Argo CD provides a dedicated GitOps reconciliation controller.

## 5. Two reconciliation layers

This is the most important architecture concept in this part.

### Layer 1 — Argo CD reconciliation

Argo CD compares the desired resources rendered from the configured Git repository and revision with the live Kubernetes resources.

It answers:

- Does the live cluster match the selected Git revision?
- Which resources are OutOfSync?
- Should this Application wait for a manual Sync or apply changes automatically?
- If configured for self-heal, should live-state drift be corrected?
- If configured for pruning, should resources removed from Git be deleted?

### Layer 2 — Kubernetes workload reconciliation

Kubernetes controllers compare Kubernetes API resource specifications with the resources and workloads they manage.

For example:

- Deployment Controller manages ReplicaSets for a Deployment.
- ReplicaSet Controller maintains the requested number of matching Pods.
- Other controllers manage Services, EndpointSlices, Jobs, node conditions, and other resource types.

```mermaid
flowchart TB
    subgraph GITOPS["Layer 1 — GitOps reconciliation"]
      GIT["Git desired resources"] <--> ARGO["Argo CD Application Controller"]
    end
    ARGO <--> API["Kubernetes API / live resources"]
    subgraph K8S["Layer 2 — Kubernetes reconciliation"]
      API <--> DC["Deployment Controller"]
      DC <--> RS["ReplicaSet Controller"]
      RS <--> POD["Pods / running workload"]
    end
    POD -. "Observed live state" .-> ARGO
```

The two loops have different responsibilities:

| | Argo CD | Kubernetes controllers |
|---|---|---|
| Desired state comes from | Configured Git source, revision, and path | Kubernetes API object specifications |
| Main comparison | Git-rendered resources vs. live cluster resources | Desired resource fields vs. managed resources |
| Main outcome | Sync Kubernetes resources from Git | Maintain workloads and related resources |
| Example | Git declares three replicas but the live Deployment was changed to two | Deployment requests three Pods but only two exist |

Kubernetes does not need Argo CD to restart containers or maintain Deployment replicas. Argo CD does not replace the Deployment or ReplicaSet controllers.

## 6. Automated Sync, Self-Heal, and Prune are separate decisions

These terms should not be treated as synonyms.

- **Automated Sync:** Argo CD can apply changes when the application is OutOfSync because the desired Git revision differs from the live state.
- **Self-heal:** When enabled, Argo CD can also correct live-cluster changes that diverge from Git, even if Git itself has not changed.
- **Prune:** When enabled, resources that were previously managed but are no longer present in the desired manifests can be deleted.

The exact behavior depends on the Application configuration, sync options, resource-specific settings, and Argo CD version. A visible OutOfSync status does not mean automated correction is necessarily enabled.

For GitOps rollback, a practical and auditable approach is to revert the Git commit that introduced the undesired configuration and let Argo CD reconcile the reverted state. Reverting a manifest does not roll back database data or external side effects. Database migrations need their own compatibility and recovery strategy.

## 7. How CSNP organizes GitOps

CSNP separates application source from deployment desired state.

At a high level, the Kubernetes GitOps configuration follows a root-composition and workload-ownership pattern:

```text
Root GitOps repository
  |
  +--> Environment composition (DEV / UAT / PRO)
         |
         +--> Root Application for a workload domain
                |
                +--> Workload GitOps repository
                       |
                       +--> Environment root Application
                              |
                              +--> Service-specific Application
                                     |
                                     +--> Kustomize environment overlay
                                            |
                                            +--> Shared base resources
```

The inspected CSNP source manifests show these responsibilities:

- The root GitOps repository contains Kubernetes environment compositions.
- Environment compositions register workload-domain Applications.
- A workload GitOps repository owns its service workload definitions.
- Workload repositories use a shared base and environment-specific overlays.
- A child Argo CD Application points to the appropriate environment overlay and destination namespace.

This separation keeps application source, workload desired state, and cluster-level composition in different ownership areas.

### A concrete configuration example

The Fintech API Wallet DEV Application manifest inspected for this material declares:

- A workload-specific Argo CD Application.
- The DEV revision of its workload GitOps repository.
- A service-specific DEV Kustomize overlay.
- A DEV destination namespace.
- Automated sync with `prune` and `selfHeal` set to true.
- Namespace creation as a sync option.

This is **Declared** evidence: it establishes what the Git manifest asks Argo CD to manage. It does **not** prove that the live Application is currently Synced or Healthy, that the configured policy is active in the running Argo CD instance, or that the end-to-end image publication and deployment path has been validated. Those are separate implementation and runtime questions.

Use these evidence labels when presenting the case study:

- **Declared:** the root and workload Application manifests and Kustomize overlays are present in Git.
- **Implemented:** the relevant controllers, CI workflow, and cluster components exist and are configured. Source files alone do not prove a successful release.
- **Runtime verified:** the selected live Application and workload were directly inspected in the target cluster at a stated time.

For this public material, the concrete Wallet DEV sync-policy example is presented at the **Declared** level only. Confirm live Sync, Health, and behavior immediately before the demonstration; do not infer them from the manifest.

The public CSNP [Developer Journey](../../CSNP-Developer-Journey.md) describes the broader separation between application repositories, workload GitOps repositories, root composition, and Kubernetes reconciliation.

## 8. Keep the CI provider separate from GitOps

The presenter's earlier experience used Jenkins. The same conceptual flow can be implemented with other CI tools.

A Jenkins pipeline can:

- Build and test source code.
- Build and publish an image.
- Update a GitOps repository through a reviewed commit.

A GitHub Actions or Azure DevOps workflow can perform the same broad responsibilities.

The CI product is not what makes a system GitOps. The important part is that deployment intent is stored in Git and a controller such as Argo CD reconciles that intent with the target cluster.

CSNP repository workflows and deployment configurations can evolve independently of the provider used in the presenter's earlier deployment journey. This talk therefore distinguishes the historical Jenkins push example from the GitOps architecture shown in the CSNP case study.

## 9. Why this combination is useful

Kubernetes and GitOps solve related but different problems:

- Kubernetes provides the declarative API and controllers for managing cluster resources and workloads.
- Git provides a reviewable, versioned record of deployment intent.
- Argo CD continuously compares the configured Git source with the live cluster and applies changes according to policy.
- CI continues to build, test, and publish application artifacts.

The result is a clearer separation between building software and reconciling the state in which that software should run.

## Knowledge check

1. Why is Jenkins + `kubectl` a valid Kubernetes deployment model?
2. What additional responsibility does Argo CD provide?
3. What is the difference between automated sync, self-heal, and prune?
4. Why are Argo CD reconciliation and Kubernetes controller reconciliation separate loops?
5. Does Argo CD replace Jenkins? Does it replace Kubernetes controllers?
6. Why does a Git revert not necessarily undo a database migration?

## Closing question

> We already have Kubernetes. Jenkins can deploy to it using kubectl. So what problem does Argo CD solve that Kubernetes and Jenkins alone do not?

The answer is not that Jenkins cannot deploy. It is that Argo CD provides a dedicated controller for Git-to-cluster reconciliation, with application-level visibility and configurable sync behavior.
