# 01 — Why Kubernetes?

**From host-based deployment to distributed workload orchestration**

Estimated time: 25 minutes

## 1. Start with a familiar situation

Assume an application runs on a Linux virtual machine. The application is a process, and a service manager such as systemd is responsible for starting it, stopping it, and restarting it when configured to do so. A Node.js application might use PM2 for similar process-lifecycle responsibilities.

This is a perfectly reasonable deployment model for many applications.

The problem changes when the application is no longer one process on one machine.

### A real deployment journey

The presenter's earlier deployment workflow looked like this:

```text
Developer pushes source
        |
        v
Jenkins job
        |
        +--> Build application
        +--> Package files into a versioned ZIP
        +--> Connect to the target host over SSH
        +--> Copy the package with SCP
        +--> Stop the existing service
        +--> Extract the new package
        +--> Start the service
        +--> Send a notification
```

The process was automated, but the deployment logic was imperative and host-aware. The pipeline had to know how to reach the environment and which commands to execute there.

At a later stage, release-management tooling such as Octopus Deploy helped organize releases and environment promotion. That improved release coordination, but it did not change the underlying distinction between building an artifact and managing the runtime that executes it.

The important lesson is not that the earlier approach was wrong. It solved the problem that existed at that time.

## 2. Pipeline as Code: automate the process as code

The next improvement was to move pipeline logic from manually configured jobs and external Shell/CMD files into a version-controlled pipeline definition.

Examples include:

- Jenkins Pipeline defined in a `Jenkinsfile`.
- GitHub Actions workflows defined in YAML.
- Azure DevOps pipelines defined in YAML.

This is commonly called **Pipeline as Code**. The pipeline definition becomes reviewable, versioned, and associated with the source repository.

A useful distinction:

| File or mechanism | What it describes |
|---|---|
| Shell / CMD script | Commands to execute |
| Jenkinsfile | A Jenkins pipeline and its stages |
| GitHub Actions workflow YAML | Events, jobs, and steps in a workflow |
| Azure DevOps pipeline YAML | Pipeline stages, jobs, and steps |
| Heroku Procfile | Process types and the commands used to start them |
| Kubernetes manifest | Desired state of Kubernetes resources |
| Argo CD Application | A source, revision, path, destination, and sync policy |

These ideas are related through configuration and automation as code, but they are not interchangeable. A Heroku Procfile is not a CI/CD pipeline. A Jenkinsfile is not a Kubernetes manifest.

Pipeline as Code makes the delivery process easier to maintain. It does not, by itself, solve multi-node workload scheduling or continuous reconciliation of a cluster.

## 3. Containers solve a different problem

Docker packages an application and its runtime dependencies into an image. A container runtime starts and manages the container process.

This improves portability and consistency: an application image can be built once and run in compatible environments.

But packaging an application as a container does not automatically answer questions such as:

- Which machine should run the container?
- What happens if that machine becomes unavailable?
- How do multiple services discover one another?
- How do we maintain the desired number of instances?
- How do we roll out a new version across several machines?
- How do we allocate finite CPU and memory across workloads?

Docker Compose is useful for defining and running a multi-container application, commonly on a single Docker host. It is not a general multi-node cluster scheduler.

A container runtime and an orchestrator have different responsibilities:

| Layer | Main responsibility | Examples |
|---|---|---|
| Process manager | Manage application process lifecycle on a host | systemd, PM2 |
| Container runtime / engine | Run containers from images | containerd, CRI-O, Docker Engine, Podman |
| Multi-container definition | Describe related containers and dependencies | Docker Compose |
| Cluster orchestrator | Schedule and manage workloads across nodes | Docker Swarm, Kubernetes |

Kubernetes itself is not a container runtime. Kubernetes communicates with compatible runtimes through the Container Runtime Interface (CRI). The Docker Engine integration known as dockershim was removed from Kubernetes in v1.24; Docker-built images remain usable because the image format is not the same thing as the runtime integration.

## 4. The next problem: multiple machines

Consider a service that needs to run across several worker machines.

Once workloads are distributed, the team needs a control plane for:

1. **Scheduling:** choose a suitable node for a new workload.
2. **Desired-state management:** declare how many instances should exist and how they should be configured.
3. **Recovery:** detect failed workloads and attempt to restore the desired state.
4. **Service discovery:** provide stable ways for workloads to find one another.
5. **Rollouts:** introduce a new version in a controlled way.
6. **Resource management:** place workloads according to CPU, memory, and other constraints.
7. **Extensibility:** integrate policies, storage, networking, controllers, and platform services.

This is the problem space of container orchestration.

## 5. Docker Swarm already provides orchestration

A fair comparison matters. Docker Swarm is not merely a container launcher. Swarm mode supports a cluster of managers and workers, service replicas, scheduling, service discovery, overlay networking, rolling updates, and replacement of failed tasks.

Therefore, this is not a correct argument:

- “Swarm cannot schedule workloads.”
- “Swarm does not maintain replicas.”
- “Swarm has no service discovery.”
- “Swarm cannot recover from a failed worker.”

Swarm does provide orchestration capabilities.

Kubernetes became especially important because it offers a broad, extensible API model and a large cloud-native ecosystem. Its built-in workload abstractions include Deployments, StatefulSets, DaemonSets, Jobs, and CronJobs. The API can also be extended with CustomResourceDefinitions (CRDs), while custom controllers and Operators can implement higher-level platform behavior.

The comparison is about ecosystem, extensibility, workload abstractions, and operational fit—not about claiming that other orchestrators have no orchestration features.

| Consideration | Docker Swarm | Kubernetes |
|---|---|---|
| Cluster orchestration | Built in | Built in |
| Desired service/workload state | Supported | Core API model |
| Scheduling and service discovery | Supported | Supported through Kubernetes components and networking |
| Workload abstractions | Primarily Swarm services and tasks | Pods, Deployments, StatefulSets, DaemonSets, Jobs, CronJobs, and more |
| API extensibility | More limited extension model | CRDs, API aggregation, controllers, and Operators |
| Cloud-native ecosystem | Smaller ecosystem | Broad ecosystem for networking, storage, policy, delivery, and platform engineering |
| Operational complexity | Often simpler to operate for a small scope | More components and concepts to operate and govern |

Neither choice is automatically correct for every system. The right decision depends on workload requirements, platform capabilities, operational skills, and the cost of complexity.

## 6. When Kubernetes is not necessary

Kubernetes is not a mandatory destination for every application.

| Situation | A reasonable starting point |
|---|---|
| A small application on one VM | systemd or a platform-specific process manager |
| A Node.js application on one VM | PM2 or systemd |
| A few containers on one host | Docker Compose or Podman |
| A modest multi-node container cluster with simple requirements | Docker Swarm may be sufficient |
| Many workloads, multiple teams, platform APIs, and broader automation needs | Kubernetes may be a strong fit |
| A team that does not want to operate a cluster | Consider a managed application/container platform |

Kubernetes adds costs:

- Cluster lifecycle and upgrades.
- Networking, storage, and ingress integration.
- Identity, RBAC, secrets, and policy management.
- Observability and incident response.
- Capacity planning and workload resource tuning.
- Skills and operational ownership.

A system with three services does not automatically need Kubernetes. Microservices are not, by themselves, a reason to adopt Kubernetes.

## 7. What Kubernetes solves—and what it does not

Kubernetes provides a control plane for scheduling and reconciling workloads. It can restart containers, replace managed Pods, and expose services through stable abstractions.

It does **not** automatically:

- Make application code reliable.
- Guarantee zero-downtime releases.
- Restore lost database data.
- Fix an application deadlock that is not detected by an appropriate health check.
- Create capacity when every eligible node is full.
- Replace backups, disaster recovery, security engineering, or good release practices.

Kubernetes can help manage the runtime. The application and platform still need sound design and operations.

## 8. Transition to Part 2

We now have the reason to use an orchestrator: managing distributed workloads requires more than starting containers.

The next question is:

> How does Kubernetes keep a cluster moving toward the state that we asked for?

That leads to the central Kubernetes idea: **desired state and reconciliation**.

## Key takeaways

- Process management, container runtime, and cluster orchestration solve different problems.
- Pipeline as Code improves how delivery workflows are defined and maintained.
- Docker packages and runs containers; it does not by itself provide a complete multi-node orchestration platform.
- Docker Swarm is a real orchestrator; Kubernetes is not justified by pretending Swarm lacks basic orchestration.
- Kubernetes is useful when its orchestration, API, and ecosystem benefits outweigh its operational cost.
