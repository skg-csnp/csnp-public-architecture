# 04 — Live Demo Walkthrough

**A sanitized, presentation-level guide for observing Kubernetes and GitOps**

This document is for a public learning session. It is not an operational runbook for the private CSNP environment. It intentionally omits cluster addresses, credentials, private endpoints, and environment-specific configuration.

## 1. Demo goals

The demonstration should make four ideas visible:

1. An Argo CD Application points to a Git source, revision, and path.
2. Argo CD compares the rendered desired resources with live Kubernetes resources.
3. Kubernetes controllers maintain workloads such as Deployments, ReplicaSets, and Pods.
4. GitOps sync behavior depends on the Application's configured policy.

Do not attempt to install a cluster during this session. Use a prepared, authorized DEV environment.

## 2. Pre-demo checks

Perform these checks before sharing the screen:

- Confirm the selected Application is a DEV workload and that the owner has approved it for demonstration.
- Confirm the actual Argo CD Application name, Git source, revision, manifest path, and destination.
- Inspect the configured sync policy: manual or automated sync, self-heal, and prune.
- Confirm the current Sync and Health status in the live Argo CD UI.
- Confirm the selected workload is safe to change or restart.
- Check replica count, HPA behavior, resource requests, available capacity, and any disruption constraints.
- Prepare a reviewed, reversible Git change for the demo, or use the read-only fallback below.
- Hide credentials, private URLs, unrelated Applications, and sensitive environment details from the screen.

A source manifest is not proof of live status. Read the live Application status from the target Argo CD instance immediately before the session.

Record the evidence level accurately:

- **Declared:** source manifests show the configured repository, revision, path, destination, and sync policy.
- **Implemented:** the relevant Argo CD and Kubernetes components are present and configured.
- **Runtime verified:** the live Application and workload status were directly observed in the selected environment, with the observation time recorded.

Do not describe an Application as Synced, Healthy, or self-healing based only on a Git manifest.

## 3. Recommended walkthrough

### Step A — Show the application source

In the Argo CD UI, show only the selected DEV Application:

- Application name.
- Source repository (redact the URL if private).
- Target revision (branch, tag, or commit).
- Path within the repository.
- Destination cluster/namespace (redact environment-specific details when needed).
- Sync status and Health status.
- Last synchronized revision and time.

Explain that an Argo CD Application connects a Git source to a destination. The Application Controller compares the manifests rendered from that source with live resources.

### Step B — Show the GitOps structure

Explain the logical layout without exposing private repository URLs:

```text
Root composition
  -> Environment root Application
      -> Workload repository / environment root
          -> Service Application
              -> Kustomize overlay
                  -> Shared base resources
```

The root composition registers workload Applications. The workload repository owns service-level desired state. The environment overlay selects the configuration for a particular environment.

### Step C — Show a reviewed Git change (only if pre-approved)

Preferred demonstration:

1. Start from a known-good DEV Application.
2. Use a reviewed change in the DEV overlay that has been checked for impact.
3. Commit and push the change to the configured Git source.
4. Observe the Application become OutOfSync or show a new revision.
5. If automated sync is enabled, observe Argo CD perform the sync.
6. If automated sync is disabled, explain the manual approval/sync step instead.
7. Confirm the new live resource state in the Argo CD resource tree and with read-only Kubernetes commands.

Do not change a shared base that also affects UAT or PRO. Do not change an image tag unless the image is known to exist and is compatible with the target workload. Do not change replicas if an HPA, policy, or capacity constraint makes the result unpredictable.

### Step D — Observe Kubernetes resources

Use read-only commands with placeholders for the chosen DEV namespace and workload:

```bash
kubectl get deployment <deployment-name> -n <namespace>
kubectl get replicasets -n <namespace>
kubectl get pods -n <namespace> -o wide
kubectl get services -n <namespace>
kubectl describe deployment <deployment-name> -n <namespace>
kubectl get events -n <namespace> --sort-by=.lastTimestamp
```

Explain the relationship:

- Deployment expresses the desired rollout and replica configuration.
- ReplicaSet maintains the requested number of matching Pods.
- Pods are the workload instances.
- Service provides a stable endpoint for selected Pods.

### Step E — Explain Kubernetes self-healing separately

If a dedicated, non-user-facing demo workload has been approved and has enough replicas, deleting one Pod can demonstrate that its ReplicaSet creates a replacement.

Only perform this action if the workload owner has confirmed it is safe. Do not delete a Pod from a single-replica or user-facing workload merely to demonstrate the concept.

This demonstrates Kubernetes workload reconciliation—not Argo CD self-healing.

### Step F — Explain Argo CD self-heal

If the selected Application has `selfHeal: true`, explain that Argo CD can correct certain live changes that drift from the Git-declared state.

Do not assume this policy is enabled. Verify it in the live Application configuration and UI before describing it as active.

## 4. Read-only fallback

If no safe Git change or workload mutation has been prepared, the demo can still be useful:

1. Show the current Application's configured source and destination.
2. Show its current Sync and Health status.
3. Open the resource tree and trace Application → Deployment → ReplicaSet → Pod.
4. Use read-only `kubectl get` and `kubectl describe` commands.
5. Use the diagrams in the main chapters to explain what would happen after a Git change.

A read-only demonstration is preferable to making an unreviewed change in a shared environment.

## 5. Rollback discussion

For GitOps, explain rollback as a Git operation:

1. Identify the commit that introduced the undesired deployment configuration.
2. Revert that commit through the repository's normal review process.
3. Let Argo CD observe and reconcile the reverted desired state.
4. Verify the resulting workload state.

A Git revert changes deployment configuration. It does not reverse database writes, external messages, or other application side effects. Database migration rollback requires a separate application and data-recovery strategy.

## 6. Demo commands: quick reference

```bash
# Cluster and workload observation
kubectl get nodes
kubectl get deployments -n <namespace>
kubectl get replicasets -n <namespace>
kubectl get pods -n <namespace> -o wide
kubectl get services -n <namespace>

# Inspect a selected workload
kubectl describe deployment <deployment-name> -n <namespace>
kubectl describe pod <pod-name> -n <namespace>
kubectl logs deployment/<deployment-name> -n <namespace> --tail=100

# Observe rollout progress
kubectl rollout status deployment/<deployment-name> -n <namespace>
kubectl rollout history deployment/<deployment-name> -n <namespace>
```

Use read-only commands by default. Any command that changes a resource must be reviewed for the selected environment and workload before execution.

## 7. Fallback plan

If the cluster, network, registry, or Argo CD UI is unavailable:

- Use screenshots captured from a non-sensitive environment.
- Walk through the GitOps repository structure and a sanitized Application manifest.
- Use a static diagram to explain both reconciliation loops.
- Avoid pretending that a screenshot or manifest proves current runtime health.

The learning objective is to explain the control flow and responsibilities, not to depend on a perfect live demo.
