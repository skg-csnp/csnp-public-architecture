# 02 — How Kubernetes Works

**A declarative control system for containerized workloads**

Estimated time: 55 minutes

## 1. Start with the control-system idea

Think about a thermostat.

- Desired state: the temperature we want.
- Actual state: the temperature measured in the room.
- Controller: observes the difference and adjusts the heating or cooling.
- Feedback: the controller measures the result and continues adjusting.

Kubernetes applies a similar control-system model to a cluster.

A user declares the desired state in Kubernetes API objects. Controllers observe the current state and take actions intended to move the cluster closer to that desired state.

The system is not a one-time script that runs from beginning to end. Controllers continuously observe and reconcile.

## 2. Desired state and actual state

Consider a Deployment:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: sample-api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: sample-api
  template:
    metadata:
      labels:
        app: sample-api
    spec:
      containers:
        - name: sample-api
          image: registry.example.com/team/sample-api:1.0.0
          ports:
            - containerPort: 8080
```

The important declaration is:

```yaml
spec:
  replicas: 3
```

The user is not specifying which exact worker node should run each Pod. The user is declaring that three replicas should exist and providing the Pod template that describes them.

If only two managed Pods exist, the relevant controller observes that the actual count is below the desired count and creates another Pod object.

If there are four, the controller can remove an excess Pod to bring the count back toward three.

This is reconciliation.

## 3. Kubernetes cluster architecture

A Kubernetes cluster consists of a **control plane** and one or more **worker nodes**.

```mermaid
flowchart TB
    U["User / kubectl / API client"]
    API["kube-apiserver<br/>Kubernetes API"]
    ETCD[("etcd<br/>Cluster state")]
    CCM["Control-plane controllers<br/>Deployment / ReplicaSet / Node / etc."]
    SCH["kube-scheduler"]
    subgraph NODE["Worker Node"]
      KL["kubelet"]
      CRI["CRI runtime"]
      POD["Pods / Containers"]
      NET["CNI and Service dataplane<br/>(kube-proxy or alternative)"]
    end

    U -->|"API requests"| API
    API <-->|"Read / persist API objects"| ETCD
    API <-->|"Watch and update resources"| CCM
    API <-->|"Watch unscheduled Pods<br/>and bind a node"| SCH
    API <-->|"Pod specs / node and Pod status"| KL
    KL -->|"CRI calls"| CRI
    CRI --> POD
    NET --- POD
```

This is a conceptual view. Components do not execute as one synchronous chain. Controllers, the scheduler, and kubelets independently watch or interact with the Kubernetes API and perform their responsibilities.

### Control plane components

| Component | Responsibility |
|---|---|
| kube-apiserver | Exposes the Kubernetes API and is the front door for control-plane operations |
| etcd | Stores the persistent state of Kubernetes API objects |
| kube-scheduler | Selects a suitable node for each Pod that has not yet been assigned to a node |
| kube-controller-manager | Runs controllers that observe resources and reconcile desired state |
| cloud-controller-manager | Optional component for cloud-provider-specific control logic |

### Worker-node components

| Component | Responsibility |
|---|---|
| kubelet | Ensures that the Pods assigned to its node are running as described |
| Container runtime | Creates and manages containers; communicates with kubelet through CRI |
| Networking components | Provide Pod networking and Service traffic behavior; the exact implementation depends on the cluster network stack |

Kubernetes does not require Docker Engine as its node runtime. Compatible runtimes include containerd and CRI-O. A cluster's networking implementation may provide Service proxy behavior without running kube-proxy.

## 4. What happens when we create a Deployment?

Use the three-replica Deployment as an example.

```mermaid
sequenceDiagram
    participant User as Developer / kubectl
    participant API as API Server
    participant DB as etcd
    participant DC as Deployment Controller
    participant RC as ReplicaSet Controller
    participant S as Scheduler
    participant K as Kubelet
    participant R as Container Runtime

    User->>API: Submit Deployment manifest
    API->>API: Authenticate, authorize, admit, validate
    API->>DB: Persist accepted API object
    API-->>User: Return API response

    DC->>API: Watch / read Deployment
    DC->>API: Create or update ReplicaSet
    RC->>API: Watch ReplicaSet
    RC->>API: Create Pod objects

    S->>API: Watch Pods without assigned nodes
    S->>API: Bind each selected Pod to a node

    K->>API: Observe Pods assigned to this node
    K->>R: Request container lifecycle via CRI
    R-->>K: Container state
    K->>API: Report Pod and node status
```

The sequence is simplified to show responsibilities. In a running cluster, watches, events, retries, status updates, and reconciliation continue independently. Controllers normally communicate through the API server; they do not directly call one another to form a single deployment pipeline.

### Responsibilities in more detail

1. **API Server** receives the request, applies authentication, authorization, admission, and validation, then persists accepted API objects.
2. **Deployment Controller** observes the Deployment and creates or updates the ReplicaSet needed for the declared rollout.
3. **ReplicaSet Controller** observes the ReplicaSet and creates or deletes Pod objects to maintain the requested replica count.
4. **Scheduler** watches for Pods without a node assignment, evaluates eligible nodes, and records the selected binding through the API.
5. **Kubelet** on the selected node observes the Pod specification and works with the container runtime through CRI.
6. **Status reporting** flows back through the Kubernetes API. Controllers continue to observe and reconcile the system.

## 5. Core workload abstractions

| Object | What it gives you |
|---|---|
| Pod | The smallest deployable Kubernetes workload unit; one or more closely related containers share network and storage context |
| Deployment | Declarative management of stateless application replicas and rolling updates |
| ReplicaSet | Maintains the requested number of matching Pods; commonly managed by a Deployment |
| Service | A stable network abstraction for a changing set of backend Pods |
| ConfigMap | Non-confidential configuration data |
| Secret | An API object intended for sensitive configuration; safe use also requires appropriate access control and storage protections |
| PersistentVolume / PersistentVolumeClaim | Abstractions for storage resources and workload storage requests |
| Ingress | HTTP/HTTPS routing rules that require an Ingress controller to implement them |

A Service is more than a name. A Service selects matching Pods, and EndpointSlice objects represent the backend endpoints. The cluster's Service dataplane—often kube-proxy or an alternative implementation—provides the traffic behavior.

An Ingress resource is only a routing declaration. It does not provide an ingress controller by itself.

## 6. Scheduling and resource management

The scheduler cannot place every Pod on every node.

It considers constraints such as:

- CPU and memory requests.
- Available node capacity.
- Node selectors, affinity, and anti-affinity.
- Taints and tolerations.
- Topology and other scheduling policies.

**Requests** tell the scheduler how much resource a container needs for placement decisions. **Limits** constrain resource use at runtime. For example, CPU limits can throttle a container, while memory limits can lead to an out-of-memory termination when exceeded.

A Pod may remain Pending when no eligible node has sufficient requested capacity or when scheduling constraints cannot be satisfied.

Kubernetes does not create additional physical capacity simply because a workload asks for more replicas.

## 7. Health checks are not interchangeable

| Probe | Question | Typical effect |
|---|---|---|
| Startup | Has the application completed startup? | Delays liveness/readiness checks until startup succeeds |
| Liveness | Should this container be restarted? | Repeated failure can cause kubelet to restart the container |
| Readiness | Should this Pod receive Service traffic? | A non-ready Pod is removed from the matching Service EndpointSlices |

A readiness failure does not, by itself, restart the container. A liveness failure is the probe designed to trigger a restart after the configured failure threshold.

A health endpoint must reflect the condition that the probe is intended to measure. A probe that only checks whether an HTTP port responds may not prove that every downstream dependency is healthy.

## 8. Failure scenarios: what Kubernetes can and cannot do

### Scenario A — A container process exits

The kubelet observes container termination and applies the Pod's restart policy. For a workload managed by a Deployment, the Pod remains part of the desired workload unless it is otherwise removed or replaced.

A liveness probe can also trigger a container restart when configured and repeatedly failing.

### Scenario B — A Pod is deleted

If a Pod managed by a Deployment is deleted, the ReplicaSet controller observes that the number of matching Pods is below the desired count and creates a replacement Pod object.

The replacement is a new Pod with a new identity. It may be scheduled onto a different node and receive a different Pod IP. A Service provides a stable way to address the matching backend set.

### Scenario C — A worker node becomes unreachable

Node failure handling is not instantaneous.

The control plane must detect the node condition, apply the relevant taints and eviction behavior, and allow controllers to create replacement Pods where appropriate. Tolerations, timeouts, scheduling constraints, available capacity, and workload type affect the outcome.

Do not describe this as Kubernetes instantly moving the original Pod to another node. A replacement Pod is created and scheduled; the original Pod identity is not moved.

Stateful workloads require particular care. A new Pod does not imply that data on a failed node has been recovered. Storage attachment, application-level recovery, consistency, and backup/restore remain separate concerns.

### What self-healing does not mean

Kubernetes cannot automatically fix every application or business failure. It does not guarantee:

- Database consistency or recovery of lost data.
- Successful application startup when configuration is invalid.
- Capacity when all eligible nodes are full.
- Correctness of a faulty application release.
- Exactly-once processing of business events.
- Zero downtime for every rollout or failure.

Kubernetes provides mechanisms. Reliability still depends on application design, storage, networking, resource capacity, health checks, and operational practices.

## 9. Imperative/declarative and push/pull are different dimensions

These two distinctions are often confused.

- **Imperative vs. declarative** describes how the desired change is expressed.
- **Push vs. pull** describes which system initiates the delivery or synchronization.

| Example | Change description | Delivery direction |
|---|---|---|
| Jenkins runs SSH and Shell commands | Imperative | Push |
| Jenkins runs `kubectl set image` | Imperative | Push |
| Jenkins runs `kubectl apply -f` | Declarative manifest | Push |
| Argo CD watches a Git repository and syncs it | Declarative desired state | Pull |

A `kubectl apply` command is declarative in the sense that it applies an object configuration, but the CI pipeline still initiates the API request. Using declarative YAML does not automatically make a delivery process GitOps.

## 10. A small set of commands for observation

The talk is not a `kubectl` command course. These commands are enough to inspect the objects discussed:

```bash
kubectl get nodes
kubectl get deployments -n <namespace>
kubectl get replicasets -n <namespace>
kubectl get pods -n <namespace> -o wide
kubectl get services -n <namespace>
kubectl describe pod <pod-name> -n <namespace>
kubectl get events -n <namespace> --sort-by=.lastTimestamp
kubectl logs deployment/<deployment-name> -n <namespace> --tail=100
```

Use a namespace and workload that you are authorized to inspect.

## Knowledge check

After this part, you should be able to explain:

1. What is the difference between desired state and actual state?
2. Why does the API server sit at the center of Kubernetes control-plane interactions?
3. What is the relationship between Deployment, ReplicaSet, and Pod?
4. Who selects the node for a newly created Pod?
5. What is the difference between liveness and readiness?
6. What happens when a container exits, a Pod is deleted, or a node becomes unreachable?
7. Why does Kubernetes self-healing not guarantee database recovery?

## Transition to Part 3

We now understand Kubernetes as a declarative control system that reconciles workload resources.

But Kubernetes can already be deployed to by Jenkins using `kubectl`.

> If Jenkins can already deploy to Kubernetes, what additional problem does GitOps with Argo CD solve?

That is the question for the CSNP case study.
