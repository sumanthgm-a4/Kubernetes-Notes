# KUBERNETES BASICS

## 1. Kubernetes (K8s)

### 1.1 What is Kubernetes?

- Kubernetes (K8s) is an open-source container orchestration technology.
- Originally built by Google and open-sourced.
- Used to deploy and manage containers across a cluster of machines.
- Helps automate container deployment, scaling, and management.

### 1.2 What is a Container?

A container is an isolated environment in which an application runs.

Containers can have their own:
- Processes
- Volumes
- Networks

However, containers running on the same host share the host operating system's kernel.

**Docker** is a popular containerization platform used to build and run containers. It uses technologies such as containerd and runc.

### 1.3 Containers vs Virtual Machines

| Containers | Virtual Machines |
|---|---|
| Share the host OS kernel | Have separate guest OS kernels |
| Lightweight | Comparatively resource-intensive |
| Faster startup | Comparatively slower startup |
| OS-level isolation | Hardware-level virtualization |

### 1.4 What is Container Orchestration?

Consider an application that depends on multiple containers.

We may encounter the following requirements:

- What if a container depends on other containers?
- What if a container crashes?
- What if we want to increase or decrease the number of containers based on application load?
- What if an entire machine fails?
- How do we distribute traffic across multiple application instances?

Managing these operations manually becomes difficult as the application grows.

We need an underlying platform that provides the required resources and capabilities to automate container-related operations.

**Container Orchestration** is the process of automatically deploying, managing, scaling, and coordinating containers.

Kubernetes is one such container orchestration technology.

### 1.5 Other Container Orchestration Technologies

- **Docker Swarm:** Docker's container orchestration technology. Relatively easy to set up and get started with.
- **Apache Mesos:** A cluster resource management platform that supports containerized workloads through frameworks. Its setup and architecture are comparatively complex.
- **Kubernetes:** Provides extensive orchestration capabilities and supports complex application architectures.

### 1.6 What Does Kubernetes Provide?

**1. High Availability**
- Runs multiple instances of an application across different nodes.
- If one node fails, other healthy nodes can continue serving the application, provided sufficient resources are available.

**2. Load Distribution**
- Distributes incoming traffic across multiple application instances.

**3. Scaling**
- Allows applications to scale up or down based on load.
- Supports increasing or decreasing application instances.
- Node scaling can also be automated.

**4. Declarative Configuration**
- Allows us to define the desired state of applications using configuration files.
- Kubernetes works towards maintaining the defined state.

**5. Container Management**
- Automates the deployment and management of containers across a cluster.

---

## 2. Kubernetes Architecture

### 2.1 Node

- A Node is a physical or virtual machine on which Kubernetes runs.
- It provides the resources required to run application workloads.
- Containers are launched on nodes through Pods managed by Kubernetes.

Having multiple nodes helps prevent application downtime and allows workloads to be distributed across machines.

### 2.2 Cluster

- A Cluster is a group of nodes managed together by Kubernetes.
- A cluster consists of a Control Plane and Worker Nodes.
- If one node fails, workloads can be moved or recreated on other healthy nodes, provided sufficient resources are available.
- Application load can be distributed across multiple nodes.

### 2.3 Master Node / Control Plane

- Traditionally called the Master Node.
- Modern Kubernetes terminology uses Control Plane.
- Responsible for managing the Kubernetes cluster.
- Monitors worker nodes.
- Manages cluster configuration.
- Coordinates container orchestration.
- Handles scheduling and workload management.

### 2.4 Worker Node

- A machine on which application workloads run.
- Hosts Pods containing application containers.
- Contains the kubelet agent and container runtime.
- Communicates with the Control Plane through the kubelet.

### 2.5 Cluster Architecture Illustration

```mermaid
flowchart TB
    subgraph Cluster["Kubernetes Cluster"]
        subgraph CP["Control Plane / Master Node"]
            API["kube-apiserver"]
            ETCD["etcd"]
            CM["Controller Manager"]
            SCH["Scheduler"]
        end

        subgraph W1["Worker Node 1"]
            K1["kubelet"]
            CR1["Container Runtime"]
            P1["Application Containers"]
        end

        subgraph W2["Worker Node 2"]
            K2["kubelet"]
            CR2["Container Runtime"]
            P2["Application Containers"]
        end

        API <--> ETCD
        API <--> CM
        API <--> SCH
        API <--> K1
        API <--> K2
        K1 --> CR1
        K2 --> CR2
        CR1 --> P1
        CR2 --> P2
    end
```

---

## 3. Components of Kubernetes

When Kubernetes is installed, the following components work together to manage the cluster.

### 3.1 API Server (kube-apiserver)

- Acts as the frontend of the Kubernetes cluster.
- Users and command-line tools interact with the cluster through the API Server.
- All Kubernetes cluster operations are exposed through its API.

### 3.2 etcd

- A distributed and reliable key-value store.
- Stores the data required to manage the Kubernetes cluster.
- Maintains cluster configuration and state information.

### 3.3 Kubelet

- An agent that runs on every worker node.
- Responsible for ensuring that the containers specified in assigned Pods are running as expected.
- Communicates with the Control Plane.
- Reports node and workload status.

### 3.4 Container Runtime

- The technology responsible for running containers.
- Responsible for pulling images and managing container execution.
- Examples include containerd and CRI-O.

### 3.5 Controller Manager

- Runs controllers responsible for maintaining the desired state of the cluster.
- Responds to changes in node and workload status.
- Controllers take corrective actions when the actual state differs from the desired state.
- For example, maintaining the required number of application instances.

### 3.6 Scheduler

- Responsible for distributing workloads across worker nodes.
- Watches for newly created, unscheduled Pods.
- Selects suitable nodes and assigns Pods to them.

### 3.7 Master vs Worker Node Components

| Master / Control Plane | Worker Node |
|---|---|
| kube-apiserver | kubelet |
| etcd | Container Runtime |
| Controller Manager | |
| Scheduler | |

**Note:** kube-proxy is also commonly present on worker nodes to implement Kubernetes Service networking.

---

## 4. kubectl

### 4.1 What is kubectl?

`kubectl` is the command-line tool used to interact with and manage Kubernetes clusters.

It is used to:

- Deploy applications.
- Get information about the cluster.
- Manage Kubernetes resources.
- Inspect nodes and application workloads.

### 4.2 Basic Commands

```bash
# Deploy an application Pod
kubectl run <app-name> --image=<image-name>

# View information about the cluster
kubectl cluster-info

# List all nodes in the cluster
kubectl get nodes
```

---

## 5. Docker vs containerd

### 5.1 Background

- Docker is one of the most popular containerization platforms.
- Kubernetes initially had tight integration with Docker Engine.
- Kubernetes needed to support other container runtimes as well.
- This led to the introduction of the Container Runtime Interface (CRI).

### 5.2 Container Runtime Interface (CRI)

**CRI = Container Runtime Interface**

- A standard interface through which Kubernetes communicates with container runtimes.
- Allows different runtime implementations to work with Kubernetes.
- The runtime must implement the CRI interface to integrate directly with kubelet.

Examples:
- containerd
- CRI-O

### 5.3 Open Container Initiative (OCI)

**OCI = Open Container Initiative**

- Defines open standards for container images and container runtime execution.
- Allows compatible container images to be used across different container runtimes.

**Difference between CRI and OCI:**

| CRI | OCI |
|---|---|
| Interface between Kubernetes and container runtimes | Standards for container images and runtime execution |
| Used by kubelet to communicate with runtimes | Defines container image and runtime specifications |

### 5.4 Why Was Dockershim Introduced?

- Docker Engine did not natively implement CRI.
- Kubernetes introduced a component called dockershim.
- Dockershim acted as an adapter between kubelet and Docker Engine.
- This allowed Kubernetes to use Docker Engine despite it not directly implementing CRI.

### 5.5 Dockershim Architecture

```mermaid
flowchart TB
    K["Kubernetes"]
    KL["kubelet"]
    DS["dockershim"]
    DE["Docker Engine"]
    CD["containerd"]
    R["runc"]
    C["Container"]

    K --> KL
    KL --> DS
    DS --> DE
    DE --> CD
    CD --> R
    R --> C
```

### 5.6 Why Was Dockershim Removed?

- Maintaining a separate Docker-specific integration introduced unnecessary complexity.
- Other container runtimes could implement CRI directly.
- Kubernetes no longer needed a dedicated adapter for Docker Engine.

**Important:**
- Dockershim was deprecated in Kubernetes v1.20.
- It was removed in Kubernetes v1.24.

### 5.7 Does Docker Still Work with Kubernetes?

Yes. Docker-built images can still be used by Kubernetes.

The important distinction is between Docker Engine and Docker images.

- Kubernetes does not require Docker Engine to run Docker-built images.
- Docker images follow OCI-compatible image standards.
- containerd can directly pull and run these images.
- Docker Engine can still be used as a Kubernetes runtime through an external CRI adapter called `cri-dockerd`.

### 5.8 Docker Architecture

Docker provides multiple capabilities:

- Docker CLI
- Docker API
- Image building
- Image management
- Volumes
- Networking
- Authentication
- Security-related functionality
- containerd

**containerd** is the daemon responsible for managing container lifecycles underneath Docker Engine.

### 5.9 Docker vs containerd Architecture

```mermaid
flowchart TB
    subgraph Docker["Docker Engine"]
        CLI["Docker CLI"]
        API["Docker API"]
        BUILD["Image Build"]
        FEATURES["Volumes, Networking, Authentication"]
        D1["containerd"]
        R1["runc"]

        CLI --> API
        API --> BUILD
        API --> FEATURES
        API --> D1
        D1 --> R1
    end

    subgraph Kubernetes["Kubernetes"]
        KL["kubelet"]
        CRI["CRI"]
        D2["containerd"]
        R2["runc"]

        KL --> CRI
        CRI --> D2
        D2 --> R2
    end

    R1 --> C1["Containers"]
    R2 --> C2["Containers"]
```

### 5.10 Important Points About containerd

- containerd is a part of Docker Engine but is also a separate open-source project.
- It can be installed and used independently of Docker.
- Kubernetes can communicate directly with containerd through CRI.
- Docker Engine is not required when Kubernetes uses containerd directly.

---

## 6. containerd CLI Tools

### 6.1 ctr

- `ctr` is the command-line tool provided by containerd.
- Primarily intended for debugging and low-level interaction.
- Not particularly user-friendly.
- Provides direct access to containerd functionality.

**Basic commands:**

```bash
# Pull an image
ctr images pull <image>

# List images
ctr images list

# Run a container
ctr run <image> <container-id>
```

### 6.2 nerdctl

- `nerdctl` is a Docker-compatible CLI for containerd.
- Provides a Docker-like command-line experience.
- More user-friendly than ctr.
- Supports Docker Compose.
- Supports newer containerd features.

**Basic commands:**

```bash
# Run a container
nerdctl run --name <name> <image>

# Run a container with port mapping
nerdctl run --name <name> -p <host-port>:<container-port> <image>
```

### 6.3 ctr vs nerdctl

| ctr | nerdctl |
|---|---|
| Low-level containerd CLI | Docker-compatible CLI |
| Primarily used for debugging | Used for general container management |
| Less user-friendly | More user-friendly |
| Does not provide Docker-compatible syntax | Supports Docker-like syntax |
| No Docker Compose equivalent | Supports Docker Compose |

---

## 7. crictl

### 7.1 What is crictl?

- `crictl` is a command-line tool used to inspect and debug CRI-compatible container runtimes.
- Works across different CRI-compatible runtimes.
- Installed separately.
- Useful for debugging containers running on Kubernetes nodes.
- Communicates with the runtime through CRI.

### 7.2 Architecture

```mermaid
flowchart TB
    K["Kubernetes"]
    KL["kubelet"]
    CRI["Container Runtime Interface"]
    CLI["crictl"]

    subgraph Runtimes["CRI-Compatible Runtimes"]
        CD["containerd"]
        CRIO["CRI-O"]
    end

    K --> KL
    KL --> CRI
    CLI --> CRI
    CRI --> CD
    CRI --> CRIO
```

### 7.3 crictl Commands

```bash
# Pull an image
crictl pull <image>

# List images
crictl images

# List running containers
crictl ps

# List all containers
crictl ps -a

# View container logs
crictl logs <container-id>

# List Pod sandboxes
crictl pods

# Inspect a container
crictl inspect <container-id>

# Inspect a Pod sandbox
crictl inspectp <pod-id>
```

### 7.4 What are Pod Sandboxes?

- A Pod sandbox represents the environment in which the containers belonging to a Pod run.
- It establishes the Pod's shared network context.
- The container runtime creates the sandbox before starting the Pod's application containers.
- `crictl pods` lists the Pod sandboxes known to the runtime.

---

## 8. Docker CLI vs crictl

### 8.1 Command Comparison

| Operation | Docker CLI | crictl |
|---|---|---|
| Pull image | `docker pull nginx` | `crictl pull nginx` |
| List images | `docker images` | `crictl images` |
| List running containers | `docker ps` | `crictl ps` |
| List all containers | `docker ps -a` | `crictl ps -a` |
| Inspect container | `docker inspect <id>` | `crictl inspect <id>` |
| View logs | `docker logs <id>` | `crictl logs <id>` |
| Stop container | `docker stop <id>` | `crictl stop <id>` |
| Remove container | `docker rm <id>` | `crictl rm <id>` |
| Remove image | `docker rmi nginx` | `crictl rmi nginx` |
| Runtime information | `docker info` | `crictl info` |
| List Pod sandboxes | No direct equivalent | `crictl pods` |
| Inspect Pod sandbox | No direct equivalent | `crictl inspectp <id>` |

### 8.2 Important Differences

- `crictl` is not a complete replacement for Docker CLI.
- Docker CLI interacts with Docker Engine.
- `crictl` interacts with CRI-compatible container runtimes.
- `crictl` can inspect Pod sandboxes, which is particularly useful when debugging Kubernetes Pods.
- `crictl` does not provide image-building functionality like Docker.
- For containerd-specific debugging, `ctr` can be used.
- For a Docker-like containerd experience, `nerdctl` can be used.

---

## 9. Understanding the Relationship Between All the Tools

```mermaid
flowchart TB
    subgraph Kubernetes["Kubernetes Management"]
        K["kubectl"]
        API["kube-apiserver"]
        KL["kubelet"]
        CRI["CRI"]
        K --> API
        API --> KL
        KL --> CRI
    end

    subgraph Runtime["Container Runtime"]
        CD["containerd"]
        R["runc"]
        C["Containers"]
        CRI --> CD
        CD --> R
        R --> C
    end

    subgraph Tools["containerd CLI Tools"]
        CTR["ctr"]
        NERD["nerdctl"]
        CRICTL["crictl"]
    end

    CTR --> CD
    NERD --> CD
    CRICTL --> CRI
```

### 9.1 Tool Responsibilities

| Tool | Purpose |
|---|---|
| kubectl | Deploy and manage applications on Kubernetes clusters |
| Docker CLI | Build and manage containers through Docker Engine |
| ctr | Low-level containerd debugging and interaction |
| nerdctl | Docker-like container management using containerd |
| crictl | Inspect and debug CRI-compatible container runtimes |

### 9.2 Quick Revision

- **kubectl:** Communicates with the Kubernetes API Server.
- **Docker:** Containerization platform.
- **containerd:** Manages container lifecycles.
- **runc:** Low-level OCI container runtime.
- **CRI:** Interface between kubelet and container runtimes.
- **OCI:** Standards for container images and runtime execution.
- **ctr:** Low-level containerd CLI.
- **nerdctl:** Docker-compatible CLI for containerd.
- **crictl:** CLI for debugging CRI-compatible runtimes.
- **dockershim:** Kubernetes' former Docker-specific CRI adapter.

