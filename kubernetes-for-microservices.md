# KUBERNETES FOR MICROSERVICES

## 1. Understanding the Microservices Architecture

Consider a sample microservices-based voting application consisting of five independent components. Each component is a standalone application and may use a different programming language, framework, or technology.

| Component | Technology | Responsibility |
|---|---|---|
| `voting-app` | Python | UI through which users cast votes |
| `in-memory-db` | Redis | Temporarily stores votes |
| `worker` | .NET | Processes votes and transfers them to the database |
| `db` | PostgreSQL | Persistently stores processed votes |
| `result-app` | Node.js | Displays voting results |

### 1.1 Application Architecture

```mermaid
flowchart LR
    A["Voting App<br/>(Python)"]
    B[("Redis<br/>(In-memory DB)")]
    C["Worker<br/>(.NET)"]
    D[("PostgreSQL<br/>(Database)")]
    E["Result App<br/>(Node.js)"]

    A -->|"Stores votes"| B
    B -->|"Fetches votes"| C
    C -->|"Persists votes"| D
    E -->|"Reads results"| D
```

Each component can be built, deployed, scaled, and maintained independently. This is one of the characteristics of a microservices architecture.

---

## 2. Running Microservices Using Docker

Assume Docker images for all five components have already been built.

### 2.1 Running Individual Containers

Traditionally, each component runs in a separate Docker container:

```bash
# Redis
docker run -d --name=in-memory-db redis

# PostgreSQL
docker run -d --name=db postgres:9.4

# Voting application
docker run -d --name=vote -p 5000:80 voting-app

# Result application
docker run -d --name=result -p 5001:80 result-app

# Worker
docker run -d --name=worker worker
```

- `docker run` creates and starts a container.
- `-d` runs it in detached mode.
- `--name` assigns a container name.
- `-p` publishes a container port on the Docker host.
- The final argument identifies the image.

For example, `-p 5000:80` maps port `5000` on the Docker host to port `80` inside the container.

```text
Docker host                 Container
-----------                 ---------
localhost:5000  --------->  port 80
```

### 2.2 The Communication Problem

Running containers separately does not, by itself, configure the application with the hostnames or connection details it needs.

For example:

- `voting-app` must communicate with Redis.
- `worker` must communicate with Redis and PostgreSQL.
- `result-app` must communicate with PostgreSQL.

Publishing a port with `-p` is not the same as configuring container-to-container service discovery. A suitable Docker network and application connection configuration are needed.

### 2.3 Docker Links — Legacy Approach

Docker historically provided **Docker Links** to make one container discoverable to another.

```bash
docker run -d --name=in-memory-db redis

docker run -d \
  --name=vote \
  -p 5000:80 \
  --link in-memory-db:redis \
  voting-app
```

In `--link in-memory-db:redis`:

- `in-memory-db` is the target container name.
- `redis` is the alias made available to the linked container.

Historically, Docker Links made linked-container information available to the consuming container, including hostname resolution through `/etc/hosts` in applicable configurations.

The voting application could use `redis` as its hostname rather than hardcoding a container IP address.

A complete illustrative example:

```bash
# Start Redis
docker run -d --name=in-memory-db redis

# Start PostgreSQL
docker run -d --name=db postgres:9.4

# Start voting application
docker run -d \
  --name=vote \
  -p 5000:80 \
  --link in-memory-db:redis \
  voting-app

# Start result application
docker run -d \
  --name=result \
  -p 5001:80 \
  --link db:db \
  result-app

# Start worker
docker run -d \
  --name=worker \
  --link in-memory-db:redis \
  --link db:db \
  worker
```

The aliases must match the hostnames expected by the applications.

> **Note:** Docker Links are deprecated and should not be used for new applications.

### 2.4 Modern Alternative: User-Defined Docker Networks

Containers attached to the same user-defined bridge network can communicate using container names or network aliases.

```bash
# Create a network
docker network create voting-network

# Start Redis
docker run -d \
  --name=in-memory-db \
  --network=voting-network \
  redis

# Start PostgreSQL
docker run -d \
  --name=db \
  --network=voting-network \
  postgres:9.4

# Start voting application
docker run -d \
  --name=vote \
  --network=voting-network \
  -p 5000:80 \
  voting-app

# Start result application
docker run -d \
  --name=result \
  --network=voting-network \
  -p 5001:80 \
  result-app

# Start worker
docker run -d \
  --name=worker \
  --network=voting-network \
  worker
```

The applications can use container names as hostnames:

```text
vote   --> in-memory-db:6379
worker --> in-memory-db:6379
worker --> db:5432
result --> db:5432
```

The applications must still be configured to use the appropriate hostnames and ports.

### 2.5 Docker Compose and Docker Swarm

**Docker Compose**

- Defines and runs multi-container applications.
- Uses a YAML file to describe services, networks, volumes, environment variables, and other configuration.
- Provides a convenient way to manage an application's containers together.

```bash
docker compose up -d
```

**Docker Swarm**

- Docker's native container orchestration solution.
- Manages services across a cluster of Docker nodes.
- Supports service discovery, scaling, load balancing, and desired-state management.

Kubernetes is another container orchestration platform, with a broader ecosystem and extensive workload, networking, and operations APIs.

---

## 3. Deploying the Microservices Architecture on Kubernetes

The same voting application can be deployed on Kubernetes.

### 3.1 Deployment Goals

1. **Deploy containers:** Run all five application components in Kubernetes.
2. **Enable connectivity:** Allow components to communicate with one another.
3. **External access:** Allow users outside the cluster to access the voting and result applications.

### 3.2 High-Level Steps

1. Create Pods for the five components.
2. Create Services to provide stable network endpoints.
3. Use internal Services for communication between workloads.
4. Expose the user-facing applications outside the cluster.

```mermaid
flowchart TD
    A["Deploy microservices"]
    A --> B["Create Pods"]
    B --> C["Create Services"]
    C --> D["Internal communication"]
    C --> E["External access"]
```

---

## 4. Deploying the Application Using Pods

### 4.1 What Is a Pod?

A **Pod** is the smallest deployable unit in Kubernetes. It represents one or more containers that are deployed together and share certain resources, such as networking and optionally storage.

A Pod commonly contains one application container. Multiple containers in a Pod are generally used when they are tightly coupled and need to share a lifecycle or resources.

For this example, create five Pods:

| Pod | Container | Application listening port |
|---|---|---:|
| `voting-app-pod` | `voting-app` | 80 |
| `redis-pod` | Redis | 6379 |
| `worker-pod` | `worker` | Not exposed as a Service |
| `postgres-pod` | PostgreSQL | 5432 |
| `result-app-pod` | `result-app` | 80 |

The worker still communicates over the network with Redis and PostgreSQL. It simply does not need a Service of its own because no other component in this example needs to initiate connections to it.

### 4.2 Pod Architecture

```mermaid
flowchart TB
    subgraph K["Kubernetes cluster"]
        A["Voting App Pod<br/>Port 80"]
        B["Redis Pod<br/>Port 6379"]
        C["Worker Pod"]
        D["PostgreSQL Pod<br/>Port 5432"]
        E["Result App Pod<br/>Port 80"]
    end

    A -.-> B
    B -.-> C
    C -.-> D
    E -.-> D
```

### 4.3 Creating a Pod Using YAML

Example: `redis-pod.yaml`

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: redis-pod
  labels:
    app: redis

spec:
  containers:
    - name: redis
      image: redis
      ports:
        - containerPort: 6379
```

| Field | Description |
|---|---|
| `apiVersion` | Kubernetes API version used for the resource |
| `kind` | Type of Kubernetes resource |
| `metadata` | Resource information such as name and labels |
| `spec` | Desired configuration of the resource |
| `containers` | Containers to run inside the Pod |
| `name` | Container name |
| `image` | Container image |
| `containerPort` | Documents a port the container is expected to listen on; it does not publish the port or create a Service |

Create equivalent manifests for the other four components, using the correct image names, labels, and ports.

### 4.4 Applying the Pod Manifests

If the YAML files are in the current directory:

```bash
kubectl apply -f .
```

This applies supported manifest files in the directory.

To apply one file:

```bash
kubectl apply -f redis-pod.yaml
```

Useful commands:

```bash
# List Pods
kubectl get pods

# Get detailed information about a Pod
kubectl describe pod redis-pod

# View Pod logs
kubectl logs redis-pod

# Delete a Pod
kubectl delete pod redis-pod
```

---

## 5. Enabling Connectivity Using Kubernetes Services

### 5.1 Why Are Services Needed?

Every Pod receives an IP address. However, a Pod's IP address is not a stable application endpoint:

- A Pod can be deleted and recreated.
- A replacement Pod can receive a different IP address.
- Workloads can be rescheduled onto different nodes.
- The number of Pods can change.

Applications should therefore avoid depending on hardcoded Pod IP addresses.

A **Service** provides a stable network endpoint for accessing a logical group of Pods. A Service can also distribute traffic across the matching Pods.

```text
Without a Service:

Voting App ------> 10.244.0.5 (Redis Pod)

Redis Pod is recreated and gets a new IP:

Voting App ------> 10.244.0.9 (New Redis Pod)

The old IP is no longer valid.


With a Service:

Voting App ------> redis-service ------> Redis Pod

Redis Pod is recreated:

Voting App ------> redis-service ------> Replacement Redis Pod
```

The client continues using the Service endpoint rather than tracking individual Pod IP addresses.

### 5.2 How Does a Service Identify Pods?

Services commonly use **labels and selectors**.

The Redis Pod has this label:

```yaml
metadata:
  labels:
    app: redis
```

The Redis Service selects Pods with that label:

```yaml
spec:
  selector:
    app: redis
```

Kubernetes tracks the selected backends using EndpointSlices.

```mermaid
flowchart TB
    A["Voting App Pod"]
    B["Worker Pod"]
    S["Redis Service<br/>redis-service"]
    R1["Redis Pod 1<br/>app: redis"]
    R2["Redis Pod 2<br/>app: redis"]

    A --> S
    B --> S
    S --> R1
    S --> R2
```

A Service selector can match multiple Pods. Traffic is distributed among eligible endpoints according to the Service dataplane implementation and endpoint conditions.

### 5.3 Service Ports

Understand these three Service port fields:

| Field | Meaning |
|---|---|
| `port` | Port exposed by the Service |
| `targetPort` | Port on the selected Pod to which traffic is forwarded |
| `nodePort` | Port exposed on Kubernetes nodes for a NodePort Service |

Example:

```yaml
ports:
  - port: 6379
    targetPort: 6379
```

Traffic received on Service port `6379` is forwarded to target port `6379` on the selected Pod.

`containerPort` is not required for a Service to forward traffic, provided the target port is configured correctly.

---

## 6. Types of Kubernetes Services

### 6.1 ClusterIP

**Purpose: Internal cluster communication**

- Default Service type.
- Exposes a Service on an internal cluster IP.
- Normally reachable by clients inside the cluster.
- Not directly exposed as an externally reachable Service endpoint.

**Use case:** Communication between microservices.

For this voting application:

- Redis must be accessible by `voting-app` and `worker`.
- PostgreSQL must be accessible by `worker` and `result-app`.

Neither database needs to be directly exposed to external users. Therefore, both use ClusterIP Services.

### 6.2 NodePort

**Purpose: External access through a node IP and port**

- Exposes a Service on a port on each eligible Kubernetes node.
- External clients can access it using a node address and the assigned NodePort, subject to network reachability and firewall rules.
- The default NodePort allocation range is `30000–32767`.

Example:

```text
http://<NODE-IP>:30001
```

Traffic flow:

```mermaid
flowchart LR
    U["External user"]
    N["Kubernetes node<br/>NodePort 30001"]
    S["Voting Service<br/>NodePort"]
    P["Voting App Pod<br/>Port 80"]

    U --> N --> S --> P
```

For this example, NodePort Services can expose `voting-app` and `result-app`.

### 6.3 LoadBalancer

**Purpose: External access through a load balancer**

- Exposes a Service through an external load balancer.
- Commonly used in cloud environments.
- Requires an implementation or cloud-provider integration capable of provisioning the load balancer.

Example:

```yaml
apiVersion: v1
kind: Service

metadata:
  name: voting-service

spec:
  type: LoadBalancer

  selector:
    app: voting-app

  ports:
    - port: 80
      targetPort: 80
```

### 6.4 ExternalName

**Purpose: DNS alias for an external service**

- Maps a Kubernetes Service name to an external DNS name.
- Uses a DNS CNAME record.
- Does not create a proxy or forward traffic itself.

Example use case: Letting applications inside the cluster resolve an externally hosted service through a Kubernetes Service name.

### 6.5 Service Type Comparison

| Service type | Accessibility | Typical use case |
|---|---|---|
| `ClusterIP` | Internal cluster endpoint | Internal microservices |
| `NodePort` | Through node IP and port | Basic external access, development/testing |
| `LoadBalancer` | Through an external load balancer | External access in supported environments |
| `ExternalName` | DNS alias | Referencing an external DNS name |

---

## 7. Services Required for the Voting Application

There are five Pods but only four Services in the initial design.

Why? A Service is needed when a workload must be exposed through a stable endpoint to other workloads or clients. The worker does not need its own Service in this architecture because no other component initiates a connection to it.

### 7.1 Service Mapping

| Component | Service name | Service type | Service port | Target port | Consumers |
|---|---|---|---:|---:|---|
| Redis | `redis-service` | ClusterIP | 6379 | 6379 | Voting app, worker |
| PostgreSQL | `db-service` | ClusterIP | 5432 | 5432 | Worker, result app |
| Voting app | `voting-service` | NodePort | 80 | 80 | External users |
| Result app | `result-service` | NodePort | 80 | 80 | External users |
| Worker | None | — | — | — | No inbound Service required |

The Service names become stable hostnames for clients in the cluster, subject to Kubernetes DNS configuration.

For example:

```text
voting-app  --> redis-service:6379
worker     --> redis-service:6379
worker     --> db-service:5432
result-app --> db-service:5432
```

Within the same namespace, clients can generally use the short Service name. Across namespaces, use the namespace-qualified DNS name, such as:

```text
redis-service.<namespace>.svc.cluster.local
```

### 7.2 Overall Kubernetes Architecture

```mermaid
flowchart TB
    U1["External user"]
    U2["External user"]

    subgraph K["Kubernetes cluster"]
        VS["Voting Service<br/>NodePort"]
        RS["Result Service<br/>NodePort"]
        RDS["Redis Service<br/>ClusterIP"]
        DBS["DB Service<br/>ClusterIP"]

        V["Voting App Pod<br/>Python :80"]
        R[("Redis Pod<br/>:6379")]
        W["Worker Pod<br/>.NET"]
        DB[("PostgreSQL Pod<br/>:5432")]
        RES["Result App Pod<br/>Node.js :80"]

        VS --> V
        RS --> RES

        V --> RDS
        W --> RDS
        RDS --> R

        W --> DBS
        RES --> DBS
        DBS --> DB
    end

    U1 --> VS
    U2 --> RS
```

### 7.3 Applying the Repository Manifests

The example repository contains manifests in:

```text
./k8s/microservices-pods-services
```

Change to that directory:

```bash
cd ./k8s/microservices-pods-services
```

Apply all manifests:

```bash
kubectl apply -f .
```

Inspect the created resources:

```bash
kubectl get pods
kubectl get services
kubectl get endpointslices
```

> **Repository reference:** See `./k8s/microservices-pods-services` for the corresponding Pod and Service YAML manifests. The commands above assume you are running them from the repository root before changing directories.

---

## 8. Limitations of Deploying Pods Directly

Creating Pods directly is useful for learning and experimentation, but it is not the recommended way to manage long-running application workloads.

### 8.1 No Automatic Self-Healing Through a Controller

A Pod created directly through a Pod manifest is not managed by a Deployment or ReplicaSet.

If that Pod is deleted or fails, Kubernetes does not automatically create a replacement just because the original standalone Pod manifest still exists.

### 8.2 No Declarative Replica Management

A standalone Pod does not provide a built-in mechanism to declare and maintain a desired replica count.

For example, if we want three instances of the voting application, we need a controller that continuously maintains that desired state.

### 8.3 No Deployment-Based Rolling Updates

A standalone Pod does not provide the Deployment rollout mechanism for safely replacing application versions.

We need a higher-level workload controller.

**Solution: Deployments.**

---

## 9. Deploying Microservices Using Kubernetes Deployments

### 9.1 What Is a Deployment?

A **Deployment** is a Kubernetes workload resource used to manage stateless applications.

It provides declarative management of application Pods and supports:

- Replica management.
- Rolling updates.
- Rollbacks.
- Self-healing through its managed ReplicaSets.
- Scaling.

Instead of manually creating and managing individual Pods, we define the desired state in a Deployment manifest.

### 9.2 Deployment, ReplicaSet, and Pod Relationship

A Deployment manages ReplicaSets, and a ReplicaSet manages Pods.

```mermaid
flowchart TD
    D["Deployment<br/>voting-app"]
    R1["ReplicaSet<br/>Version 1"]
    R2["ReplicaSet<br/>Version 2"]
    P1["Pod 1"]
    P2["Pod 2"]
    P3["Pod 3"]

    D --> R1
    D --> R2
    R2 --> P1
    R2 --> P2
    R2 --> P3
```

The diagram illustrates a rollout where the new ReplicaSet is responsible for the current three Pods. During an actual rolling update, old and new ReplicaSets can temporarily have active Pods at the same time.

**Deployment:** Manages application rollout and desired state.

**ReplicaSet:** Ensures that the required number of matching Pods are running.

**Pod:** Runs the application's container or containers.

### 9.3 Creating a Deployment Using YAML

Example: `redis-deployment.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: redis-deployment

spec:
  replicas: 1

  selector:
    matchLabels:
      app: redis

  template:
    metadata:
      labels:
        app: redis

    spec:
      containers:
        - name: redis
          image: redis
          ports:
            - containerPort: 6379
```

Important fields:

| Field | Description |
|---|---|
| `apiVersion` | Deployment API version (`apps/v1`) |
| `kind` | Kubernetes resource type |
| `metadata.name` | Deployment name |
| `spec.replicas` | Desired number of Pods |
| `spec.selector.matchLabels` | Labels identifying Pods managed by the Deployment |
| `spec.template` | Pod template used to create Pods |
| `template.metadata.labels` | Labels assigned to the created Pods |
| `template.spec.containers` | Container definitions for those Pods |

**Important:** The Deployment selector must match the labels in its Pod template. The selector is generally immutable after the Deployment is created.

### 9.4 Creating Deployments for All Components

Create five Deployment manifests:

1. `voting-app-deployment.yaml`
2. `redis-deployment.yaml`
3. `worker-deployment.yaml`
4. `postgres-deployment.yaml`
5. `result-app-deployment.yaml`

Each Deployment should use the correct image, container configuration, labels, and replica count.

The Deployment selector and Pod template labels must match.

For this example, a typical initial replica count is one for each component. The actual number should be chosen based on the application's requirements.

### 9.5 Applying Deployment Manifests

The example repository contains Deployment manifests in:

```text
./k8s/microservices-deployments
```

Change to the directory:

```bash
cd ./k8s/microservices-deployments
```

Apply all Deployment manifests:

```bash
kubectl apply -f .
```

Inspect the resources:

```bash
# Deployments
kubectl get deployments

# ReplicaSets
kubectl get replicasets

# Pods
kubectl get pods
```

### 9.6 Scaling a Deployment

Suppose we want three voting application replicas:

```bash
kubectl scale deployment voting-app-deployment --replicas=3
```

Kubernetes updates the Deployment's desired replica count. Its ReplicaSet then creates or removes Pods to match that count.

Alternatively, update the manifest:

```yaml
spec:
  replicas: 3
```

Then apply it:

```bash
kubectl apply -f voting-app-deployment.yaml
```

### 9.7 Rolling Updates

A Deployment supports rolling updates when the Pod template changes, such as when updating the container image.

For example:

```bash
kubectl set image deployment/voting-app-deployment \
  voting-app=voting-app:v2
```

Kubernetes gradually replaces old Pods with new Pods according to the Deployment's rolling update strategy.

This helps avoid taking the entire application offline during an update, provided the rollout configuration and application readiness allow it.

Check rollout status:

```bash
kubectl rollout status deployment/voting-app-deployment
```

View rollout history:

```bash
kubectl rollout history deployment/voting-app-deployment
```

Rollback to the previous revision:

```bash
kubectl rollout undo deployment/voting-app-deployment
```

---

## 10. Important Concepts to Remember

| Concept | Key point |
|---|---|
| Container | Running instance of a container image |
| Pod | Smallest deployable Kubernetes unit |
| Service | Stable network endpoint for accessing a logical set of Pods or another target |
| ClusterIP | Default Service type; internal cluster endpoint |
| NodePort | Exposes a Service through a port on cluster nodes |
| LoadBalancer | Exposes a Service through an external load balancer when supported |
| ExternalName | Maps a Service name to an external DNS name |
| Label | Key-value metadata attached to Kubernetes objects |
| Selector | Matches objects based on labels |
| EndpointSlice | Tracks network endpoints associated with a Service |
| Deployment | Manages stateless application Pods and rollouts |
| ReplicaSet | Maintains the desired number of matching Pods |
| Rolling update | Gradually replaces old Pods with new ones |
| Scaling | Changes the desired number of application replicas |

## 11. End-to-End Architecture Summary

The final architecture uses five Deployments, which manage the five application workloads, and four Services, which expose the components that need stable endpoints.

```mermaid
flowchart TB
    subgraph EXT["External users"]
        U1["User voting"]
        U2["User viewing results"]
    end

    subgraph K["Kubernetes cluster"]
        subgraph SVC["Services"]
            VS["voting-service<br/>NodePort"]
            RES_S["result-service<br/>NodePort"]
            RED_S["redis-service<br/>ClusterIP"]
            DB_S["db-service<br/>ClusterIP"]
        end

        subgraph DEP["Deployments"]
            V["Voting App Deployment"]
            RED["Redis Deployment"]
            W["Worker Deployment"]
            DB["PostgreSQL Deployment"]
            RES["Result App Deployment"]
        end

        VS --> V
        RES_S --> RES
        V --> RED_S
        W --> RED_S
        RED_S --> RED
        W --> DB_S
        RES --> DB_S
        DB_S --> DB
    end

    U1 --> VS
    U2 --> RES_S
```

### Key Takeaways

1. Docker containers need a network and service-discovery mechanism to communicate.
2. Docker Links are deprecated; user-defined Docker networks are the modern Docker approach.
3. Kubernetes Pods run the application containers.
4. Pod IP addresses can change, so applications should use stable Service endpoints.
5. ClusterIP Services provide internal connectivity.
6. NodePort Services expose applications through Kubernetes node ports.
7. A Service is needed when clients require a stable endpoint for accessing a workload; not every Pod needs its own Service.
8. Deployments manage Pods through ReplicaSets.
9. Deployments provide replica management, rolling updates, and rollbacks.
10. In this example, the architecture has five application Deployments and four Services.

---

## 12. Useful Kubernetes Commands

```bash
# Apply all YAML manifests in a directory
kubectl apply -f .

# List Pods
kubectl get pods

# List Services
kubectl get services

# List Deployments
kubectl get deployments

# List ReplicaSets
kubectl get replicasets

# List EndpointSlices
kubectl get endpointslices

# Inspect a Pod
kubectl describe pod <pod-name>

# View Pod logs
kubectl logs <pod-name>

# Scale a Deployment
kubectl scale deployment <deployment-name> --replicas=3

# Check Deployment rollout
kubectl rollout status deployment/<deployment-name>

# View rollout history
kubectl rollout history deployment/<deployment-name>

# Undo the latest Deployment rollout
kubectl rollout undo deployment/<deployment-name>
```

## 13. Further Practical Considerations

The example is intentionally focused on Pods, Services, and Deployments. A production-ready microservices deployment would also need to consider:

- **ConfigMaps:** Store non-sensitive configuration separately from container images.
- **Secrets:** Store sensitive configuration such as credentials; configure encryption at rest and suitable access controls.
- **PersistentVolumes and PersistentVolumeClaims:** Provide persistent storage for stateful workloads such as PostgreSQL when required.
- **StatefulSets:** Manage stateful applications that need stable identities and storage associations.
- **Readiness probes:** Determine when a container is ready to receive traffic.
- **Liveness probes:** Detect containers that need to be restarted.
- **Startup probes:** Allow applications additional time to start before liveness or readiness checks take effect.
- **Resource requests and limits:** Specify CPU and memory requirements and constraints.
- **Ingress or Gateway API:** Provide HTTP/HTTPS routing into the cluster. These require a suitable controller or implementation.
- **NetworkPolicies:** Restrict network traffic between workloads when a compatible network plugin enforces them.
- **HorizontalPodAutoscaler:** Automatically adjust replica counts based on configured metrics.

**Important:** Redis and PostgreSQL are stateful systems. Simply increasing their Pod replica counts does not automatically create a correct highly available database. Replication, persistence, failover, consistency, and application connection behavior need separate design.
