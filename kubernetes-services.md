# KUBERNETES SERVICES

## 1. Introduction to Kubernetes Services

A Kubernetes Service is an abstraction that provides a stable network endpoint to access a logical group of Pods.

Services enable communication between various components within and outside an application.

### 1.1 Why Do We Need Services?

Consider an application consisting of multiple components:

- Frontend applications
- Backend applications
- Database servers
- Cache servers
- External users

These components need to communicate with one another.

Kubernetes Services help establish this connectivity.

**Major use cases:**

1. **External communication:** Expose frontend applications to end users outside the Kubernetes cluster.
2. **Internal communication:** Enable communication between different application components, such as frontend and backend Pods.
3. **External dependencies:** Enable applications running inside the cluster to communicate with external services and data sources.
4. **Loose coupling:** Allow microservices to communicate using stable Service endpoints instead of depending on individual Pod IP addresses.

### 1.2 How Does a Service Help?

Consider a frontend application communicating with a backend application.

Without a Service:

- The frontend needs to know the backend Pod's IP address.
- Pod IP addresses are not guaranteed to remain the same.
- If the backend Pod is replaced, its IP address may change.
- The frontend would need to discover the new IP address.

With a Service:

- Kubernetes provides a stable virtual IP and DNS name.
- The frontend communicates with the Service.
- The Service forwards requests to an appropriate backend Pod.
- Pods can be replaced without requiring the frontend to know their new IP addresses.

```mermaid
flowchart LR
    F[Frontend Pod] --> S[Backend Service]
    S --> B1[Backend Pod 1]
    S --> B2[Backend Pod 2]
    S --> B3[Backend Pod 3]
```

The frontend depends on the Service rather than individual backend Pods.

---

## 2. Understanding the Need for Services: External Communication

Consider the following network setup:

- Kubernetes Node IP: `192.168.1.2`
- Laptop IP: `192.168.1.10`
- Pod IP: `10.244.0.2`
- Pod network: `10.244.0.0/16` (example CIDR)

The Pod has an IP address belonging to the cluster's internal Pod network.

### 2.1 Internal Access

An application running inside a Pod can be accessed from another environment that has network connectivity to the Pod IP.

For example, SSH into the Kubernetes Node and execute:

```bash
curl http://10.244.0.2:80
```

This works if the node has network connectivity to the Pod network and the application is listening on port `80`.

### 2.2 External Access

Suppose we want to access the application from a laptop outside the Kubernetes Node.

```mermaid
flowchart LR
    L["Laptop<br/>192.168.1.10"]
    N["Kubernetes Node<br/>192.168.1.2"]
    P["Pod<br/>10.244.0.2"]

    L -. "Cannot necessarily reach Pod IP directly" .-> P
    L --> N
    N --> P
```

The Pod IP may not be directly routable from the laptop because the Pod network is generally internal to the cluster.

A Kubernetes Service can expose the application through a stable network endpoint.

For example, a NodePort Service allows access through:

```bash
curl http://192.168.1.2:30008
```

The Service forwards the request to the application running inside the Pod.

**Important:** Direct Pod IP accessibility depends on the network configuration. Kubernetes does not inherently guarantee that external machines can access Pod IPs.

---

## 3. Types of Kubernetes Services

Kubernetes provides three commonly used Service types:

1. **ClusterIP**
2. **NodePort**
3. **LoadBalancer**

| Service Type | Purpose | Accessibility |
|---|---|---|
| ClusterIP | Internal communication between application components | Inside the cluster |
| NodePort | Expose an application through a port on each Node | Outside the cluster, subject to network access |
| LoadBalancer | Expose an application through an external load balancer | Outside the cluster |

### 3.1 ClusterIP

- Creates a stable virtual IP address inside the cluster.
- Enables communication between different application components.
- This is the default Service type.
- Other Pods can access it using its DNS name.

### 3.2 NodePort

- Exposes a Service on a specific port on every Node.
- Requests arriving at the NodePort are forwarded to the Service's backend Pods.
- Useful for basic external access and development environments.

### 3.3 LoadBalancer

- Exposes a Service externally using a load balancer.
- Commonly integrates with cloud-provider load balancers.
- Provides a single external IP address or hostname through which users can access the application.
- Usually used in conjunction with the cloud provider's load-balancing infrastructure.

---

## 4. NodePort Service

A NodePort Service exposes an application running inside a Pod through a port on the Kubernetes Nodes.

It allows external clients to access the application using:

`http://<Node-IP>:<NodePort>`

### 4.1 Understanding the Three Ports

A NodePort Service involves three important ports:

1. **TargetPort**
   - The port on which the application inside the Pod is listening.
   - The Service forwards traffic to this port.

2. **Port**
   - The port exposed by the Kubernetes Service.
   - Other Services and Pods use this port to communicate with the Service.

3. **NodePort**
   - The port exposed on each Node.
   - External clients use this port to access the application.

#### Example

```mermaid
flowchart LR
    C["External Client"]
    N["Node IP<br/>192.168.1.2"]
    S["Service<br/>Port: 80"]
    P["Pod<br/>TargetPort: 80"]
    A["Web Application<br/>Listening on 80"]

    C -->|"NodePort: 30008"| N
    N --> S
    S --> P
    P --> A
```

| Port | Example | Description |
|---|---:|---|
| TargetPort | 80 | Application port inside the Pod |
| Port | 80 | Service port |
| NodePort | 30008 | Port exposed on the Node |

**Default NodePort range:** `30000-32767` (inclusive).

### 4.2 Creating a NodePort Service

Create a YAML file named `service-definition.yaml`.

#### service-definition.yaml

```yaml
apiVersion: v1
kind: Service

metadata:
  name: myapp-service

spec:
  type: NodePort

  ports:
    - targetPort: 80
      port: 80
      nodePort: 30008

  selector:
    app: myapp
    type: frontend
```

#### Explanation

| Field | Description |
|---|---|
| `apiVersion: v1` | Services belong to the Kubernetes core API group |
| `kind: Service` | Defines the resource as a Service |
| `metadata.name` | Name of the Service |
| `spec.type` | Specifies the Service type |
| `targetPort` | Port on the selected Pod |
| `port` | Port exposed by the Service |
| `nodePort` | Port exposed on the Nodes |
| `selector` | Selects Pods based on their labels |

**Important observations:**

- If `targetPort` is omitted, it defaults to the value of `port`.
- If `nodePort` is omitted, Kubernetes automatically allocates an available port from the configured NodePort range.
- If `type` is omitted, the Service defaults to `ClusterIP`.
- `nodePort` is optional even when the Service type is `NodePort`.

### 4.3 Pod Labels and Service Selectors

The Service uses selectors to identify the Pods to which it should forward traffic.

For the above Service, the target Pods must have both matching labels:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: myapp-pod

  labels:
    app: myapp
    type: frontend

spec:
  containers:
    - name: myapp-container
      image: nginx
      ports:
        - containerPort: 80
```

The selector:

```yaml
selector:
  app: myapp
  type: frontend
```

matches Pods that have:

```yaml
labels:
  app: myapp
  type: frontend
```

Both labels must match.

### 4.4 Creating and Accessing the Service

Create the Service:

```bash
kubectl create -f service-definition.yaml
```

Alternatively, use:

```bash
kubectl apply -f service-definition.yaml
```

View the Services:

```bash
kubectl get services
```

Or:

```bash
kubectl get svc
```

Describe the Service:

```bash
kubectl describe service myapp-service
```

Access the application using the Node's IP address and the NodePort:

```bash
curl http://192.168.1.2:30008
```

The request follows this path:

```text
Laptop
  |
  | http://192.168.1.2:30008
  v
Kubernetes Node
  |
  | NodePort: 30008
  v
myapp-service
  |
  | Service Port: 80
  v
Pod
  |
  | TargetPort: 80
  v
Web Application
```

---

## 5. NodePort with Multiple Pods (Replication)

Consider an application with three running replicas.

All three Pods have the same labels:

```yaml
labels:
  app: myapp
  type: frontend
```

The NodePort Service selector matches all three Pods.

Kubernetes automatically discovers the matching Pods and maintains the Service's backend endpoints.

**No additional Service configuration is required to include additional matching Pods.**

### 5.1 Request Distribution

```mermaid
flowchart TB
    C["External Client"]
    N["Kubernetes Node<br/>NodePort: 30008"]
    S["myapp-service<br/>Port: 80"]

    P1["Pod 1<br/>10.244.0.2"]
    P2["Pod 2<br/>10.244.0.3"]
    P3["Pod 3<br/>10.244.0.4"]

    C --> N
    N --> S
    S --> P1
    S --> P2
    S --> P3
```

The Service can forward incoming connections to any of its eligible backend Pods.

**Important:**

- Kubernetes automatically maintains the backend endpoint list as matching Pods are added, removed, or become ineligible.
- The Service does not require manual updates whenever a replica is added or removed.
- Traditional Kubernetes Service traffic forwarding does not guarantee equal distribution of requests.
- The common default kube-proxy iptables implementation uses probabilistic selection among eligible endpoints. It is not a strict round-robin algorithm.
- Connection tracking means multiple requests on an existing connection may continue reaching the same Pod.

---

## 6. NodePort in a Multi-Node Cluster

Consider a Kubernetes cluster containing three Nodes.

The application has multiple replicas distributed across these Nodes.

```mermaid
flowchart TB
    C["External Client"]

    subgraph Cluster["Kubernetes Cluster"]
        subgraph N1["Node 1"]
            P1["Pod 1"]
        end

        subgraph N2["Node 2"]
            P2["Pod 2"]
        end

        subgraph N3["Node 3"]
            P3["Pod 3"]
        end

        S["myapp-service<br/>NodePort: 30008"]
    end

    C -->|"Node 1 IP:30008"| N1
    C -->|"Node 2 IP:30008"| N2
    C -->|"Node 3 IP:30008"| N3

    N1 --> S
    N2 --> S
    N3 --> S

    S --> P1
    S --> P2
    S --> P3
```

### 6.1 How Does It Work?

- The Service selects all eligible Pods across the cluster.
- The same NodePort is exposed on every Node.
- A request can enter through any Node's IP address using that NodePort.
- The Service can forward the request to an eligible backend Pod, potentially on another Node.

For example:

```text
Node 1: 192.168.1.2
Node 2: 192.168.1.3
Node 3: 192.168.1.4

Common NodePort: 30008
```

All three addresses can be used:

```bash
curl http://192.168.1.2:30008
curl http://192.168.1.3:30008
curl http://192.168.1.4:30008
```

Even if the application Pods are running on only two of the three Nodes, the NodePort can still be available on all three Nodes.

**Note:** This assumes the NodePort is reachable through the Node's network interface and firewall rules permit the traffic. With `externalTrafficPolicy: Local`, traffic arriving at a Node is restricted to local endpoints, so the behavior differs.

### 6.2 Automatic Endpoint Updates

Suppose a Pod goes down and Kubernetes creates a replacement Pod.

The replacement Pod may receive a different IP address.

The Service automatically updates its backend endpoint information based on the matching Pods.

```mermaid
flowchart LR
    S["Service"]
    P1["Pod 1"]
    P2["Pod 2 (Removed)"]
    P3["Pod 3"]
    P4["Replacement Pod"]

    S --> P1
    S -. "Endpoint removed" .-> P2
    S --> P3
    S --> P4
```

This is one of the major advantages of using Services instead of directly communicating with Pod IPs.

### 6.3 Accessing NodePort Services in Minikube

Minikube provides commands to access NodePort Services conveniently.

Get the externally accessible URL:

```bash
minikube service myapp-service --url
```

Launch the Service URL in a browser:

```bash
minikube service myapp-service
```

Depending on the Minikube driver and network setup, Minikube may use a tunnel or another mechanism to make the Service accessible.

---

## 7. ClusterIP Service

ClusterIP is the default Kubernetes Service type.

It exposes a Service through a virtual IP address that is accessible from within the cluster.

It is primarily used for internal communication between different application components.

### 7.1 Why Do We Need ClusterIP?

Consider a microservices application with the following components:

1. Frontend servers
2. Backend servers
3. Database servers (MySQL/PostgreSQL)
4. Cache servers (Redis)

The communication requirements are:

- Frontend needs to communicate with Backend.
- Backend needs to communicate with Database.
- Backend needs to communicate with Cache.

```mermaid
flowchart TB
    U["Users"]
    F["Frontend Pods"]
    B["Backend Pods"]
    DB["Database Pods"]
    R["Redis Pods"]

    U --> F
    F --> B
    B --> DB
    B --> R
```

### 7.2 Why Not Use Pod IP Addresses?

Suppose the Backend has three replicas:

```text
Backend Pod 1: 10.244.0.2
Backend Pod 2: 10.244.0.3
Backend Pod 3: 10.244.0.4
```

The frontend could communicate directly with these IP addresses.

However, this introduces problems:

- Pod IP addresses are ephemeral.
- A Pod may be replaced with another Pod having a different IP.
- The frontend would need to track changes in backend Pod IPs.
- Scaling the number of backend replicas would require updating the frontend's configuration.

Therefore, directly depending on Pod IP addresses is not a good approach.

### 7.3 How ClusterIP Solves the Problem

A ClusterIP Service groups Pods using labels and provides a stable virtual IP address.

The frontend communicates with the Backend Service instead of individual backend Pods.

```mermaid
flowchart TB
    F["Frontend Pods"]

    BS["Backend Service<br/>ClusterIP: 10.96.0.10"]

    B1["Backend Pod 1"]
    B2["Backend Pod 2"]
    B3["Backend Pod 3"]

    F --> BS
    BS --> B1
    BS --> B2
    BS --> B3
```

The frontend does not need to know:

- How many backend Pods are running.
- Their individual IP addresses.
- Whether a backend Pod has been replaced.

It only needs to know the Backend Service's DNS name or ClusterIP.

### 7.4 Creating a ClusterIP Service

Example: Backend Service.

```yaml
apiVersion: v1
kind: Service

metadata:
  name: backend-service

spec:
  type: ClusterIP

  ports:
    - targetPort: 8080
      port: 80

  selector:
    app: backend
```

Explanation:

- `type: ClusterIP` creates an internal Service.
- `port: 80` is the Service port.
- `targetPort: 8080` is the port on which the backend application listens.
- `selector: app: backend` selects Pods with the matching label.

The frontend can access the backend using:

```bash
curl http://backend-service:80
```

Or simply:

```bash
curl http://backend-service
```

The default Service port is used when no port is specified in the URL.

### 7.5 ClusterIP and Kubernetes DNS

Kubernetes provides DNS-based Service discovery.

A Service can generally be accessed using:

```text
<service-name>
```

For example:

```text
backend-service
```

Within the same namespace, the short Service name is sufficient.

The fully qualified Service DNS name follows this format:

```text
<service-name>.<namespace>.svc.cluster.local
```

Example:

```text
backend-service.default.svc.cluster.local
```

Here:

- `backend-service` is the Service name.
- `default` is the namespace.
- `svc` identifies the Service DNS hierarchy.
- `cluster.local` is the default cluster domain (it can be customized).

### 7.6 Multiple ClusterIP Services in a Microservices Application

We can create separate Services for each application layer.

```mermaid
flowchart TB
    F["Frontend Pods"]
    FS["Frontend Service"]

    B["Backend Pods"]
    BS["Backend Service"]

    DB["MySQL Pods"]
    DBS["Database Service"]

    R["Redis Pods"]
    RS["Redis Service"]

    FS --> F
    F --> BS
    BS --> B
    B --> DBS
    B --> RS
    DBS --> DB
    RS --> R
```

Each Service provides a stable endpoint for its corresponding application component.

**Important:** A Service does not necessarily create a new set of Pods. It selects existing Pods using labels and exposes them through a stable network endpoint.

Also, databases and caches are not required to run inside Kubernetes. If they are external, applications can connect to their externally reachable addresses instead.

---

## 8. LoadBalancer Service

A LoadBalancer Service exposes an application externally through a load balancer.

It is commonly used when we want to provide users with a single external IP address or hostname instead of requiring them to access individual Kubernetes Nodes.

### 8.1 The Problem with NodePort

Consider an application containing two independent applications:

1. Voting Application
2. Result Application

Each application has three replicas distributed across two Nodes.

```mermaid
flowchart TB
    subgraph Cluster["Kubernetes Cluster"]
        subgraph N1["Node 1"]
            V1["Voting Pod 1"]
            V2["Voting Pod 2"]
            R1["Result Pod 1"]
        end

        subgraph N2["Node 2"]
            V3["Voting Pod 3"]
            R2["Result Pod 2"]
            R3["Result Pod 3"]
        end
    end
```

Suppose we expose both applications using NodePort Services.

Voting application:

```text
http://node1-ip:30008
http://node2-ip:30008
```

Result application:

```text
http://node1-ip:30009
http://node2-ip:30009
```

We now have multiple possible URLs for accessing the applications.

This is inconvenient for end users.

Ideally, we want:

```text
http://example-vote.com
http://example-result.com
```

We need a mechanism that provides a single external endpoint and distributes incoming traffic to the underlying application.

### 8.2 Traditional Approach: Manually Configured Load Balancer

One solution is to:

1. Provision a separate VM.
2. Install a load-balancing solution such as NGINX or HAProxy.
3. Configure the load balancer to forward traffic to the Kubernetes Nodes.
4. Configure routing rules for the different applications.
5. Maintain the load balancer and its configuration.

```mermaid
flowchart TB
    U["External Users"]

    LB["Load Balancer VM<br/>NGINX / HAProxy"]

    subgraph K8s["Kubernetes Cluster"]
        N1["Node 1<br/>NodePort"]
        N2["Node 2<br/>NodePort"]

        V1["Voting Pods"]
        R1["Result Pods"]

        N1 --> V1
        N1 --> R1
        N2 --> V1
        N2 --> R1
    end

    U --> LB
    LB --> N1
    LB --> N2
```

This approach works, but requires additional infrastructure and manual configuration.

### 8.3 Cloud Provider Load Balancers

Cloud platforms such as:

- AWS
- Google Cloud Platform (GCP)
- Microsoft Azure

provide load-balancing infrastructure that Kubernetes can integrate with.

Instead of manually provisioning and configuring a separate load-balancer VM, we can request a load balancer through a Kubernetes Service.

We do this by specifying:

```yaml
type: LoadBalancer
```

The cloud integration provisions or configures the external load-balancing infrastructure and connects it to the Kubernetes Service.

### 8.4 Creating a LoadBalancer Service

Example: Voting Application.

```yaml
apiVersion: v1
kind: Service

metadata:
  name: voting-service

spec:
  type: LoadBalancer

  ports:
    - targetPort: 80
      port: 80
      nodePort: 30008

  selector:
    app: voting
```

Explanation:

- `type: LoadBalancer` requests an external load balancer.
- `port: 80` is the Service port.
- `targetPort: 80` is the application port inside the Pod.
- `nodePort: 30008` is explicitly specified here; it is optional and can be automatically allocated.
- `selector: app: voting` selects the voting application Pods.

Create the Service:

```bash
kubectl apply -f voting-service.yaml
```

Check its status:

```bash
kubectl get services
```

Example output:

```text
NAME             TYPE           CLUSTER-IP      EXTERNAL-IP
voting-service   LoadBalancer   10.96.0.10      34.120.10.20
```

The external IP address is assigned by the cloud load-balancer integration.

Users can now access the application using:

```text
http://34.120.10.20
```

A DNS record can then map a domain name to the external IP:

```text
example-vote.com -> 34.120.10.20
```

### 8.5 LoadBalancer Architecture

```mermaid
flowchart TB
    U["External Users"]
    LB["Cloud Load Balancer<br/>External IP: 34.120.10.20"]
    S["Kubernetes Service<br/>voting-service"]

    P1["Voting Pod 1"]
    P2["Voting Pod 2"]
    P3["Voting Pod 3"]

    U --> LB
    LB --> S

    S --> P1
    S --> P2
    S --> P3
```

The external load balancer provides an externally accessible endpoint, while the Kubernetes Service provides connectivity to the selected Pods.

### 8.6 What Happens in Environments Without Cloud Load Balancer Integration?

Consider running Kubernetes in:

- A local VM-based environment.
- A bare-metal server.
- A local development environment such as Minikube.

If the environment does not have a load-balancer implementation or integration, specifying:

```yaml
type: LoadBalancer
```

does not automatically provision an external load balancer.

In the absence of such an implementation, the Service may remain in a pending state for its external IP.

The Service still has NodePort-like connectivity because a LoadBalancer Service builds upon NodePort and ClusterIP behavior by default.

However, an actual external load balancer must be provided separately.

For bare-metal and local environments, solutions such as MetalLB can provide LoadBalancer functionality.

---

## 9. Comparison: ClusterIP vs NodePort vs LoadBalancer

| Feature | ClusterIP | NodePort | LoadBalancer |
|---|---|---|---|
| Internal communication | Yes | Yes | Yes |
| External accessibility | No, not directly | Yes | Yes |
| Virtual Cluster IP | Yes | Yes | Yes |
| Exposes Node port | No | Yes | Yes, by default |
| External load balancer | No | No | Yes, when supported |
| Default Service type | Yes | No | No |
| Typical use case | Internal microservices communication | Basic external access | Production external access |

### 9.1 When Should We Use Each Type?

**ClusterIP:**
- Frontend-to-backend communication.
- Backend-to-database communication.
- Backend-to-cache communication.
- Internal microservices communication.

**NodePort:**
- Exposing an application through Kubernetes Node IPs.
- Local development and testing.
- Environments where a simple external access mechanism is sufficient.

**LoadBalancer:**
- Exposing applications to external users.
- Applications hosted on supported cloud platforms.
- Providing a stable external IP or hostname.
- Avoiding the need for users to access individual Node IPs.

---

## 10. Important Concepts and Additional Notes

### 10.1 Service vs Pod IP

| Pod IP | Service IP |
|---|---|
| Assigned to an individual Pod | Assigned to a Service |
| Can change when a Pod is replaced | Stable for the lifetime of the Service |
| Identifies an individual Pod | Represents a logical group of backend Pods |
| Not ideal for service discovery | Provides stable service discovery |

### 10.2 Service and EndpointSlices

Kubernetes uses EndpointSlices to track the network endpoints associated with a Service.

When Pods matching a Service selector are created, deleted, or become ineligible, Kubernetes updates the corresponding endpoint information.

EndpointSlices help Kubernetes manage large numbers of Service endpoints efficiently.

Useful commands:

```bash
kubectl get endpoints
kubectl get endpointslices
kubectl describe service myapp-service
```

### 10.3 Service Without a Selector

A Service does not always need a selector.

A selector-less Service can be used with manually managed EndpointSlices to represent external or otherwise independently managed endpoints.

For example, a Service can provide a stable internal name for an external database.

### 10.4 Important Service Networking Components

- **Service:** Provides a stable network endpoint for accessing a group of Pods.
- **kube-proxy:** Traditionally implements Service networking rules on Nodes. Depending on the cluster configuration, another networking implementat