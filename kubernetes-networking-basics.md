
# KUBERNETES NETWORKING BASICS

# 1. Kubernetes Networking Overview

Networking in Kubernetes allows communication between:

- Pods within the same node.
- Pods across different nodes.
- Nodes and Pods.
- Applications running inside the cluster.

To understand Kubernetes networking, we first need to understand how IP addresses are assigned to Nodes and Pods.

## 1.1 Node IP Address

Every Node in a Kubernetes cluster has an IP address.

A Node IP is used for communication with and between the cluster's nodes.

In a Minikube setup:

- Minikube creates a local Kubernetes Node.
- The Node runs inside a VM, container, or another supported driver environment.
- The Node gets an IP address within that environment.

Example:

```text
Minikube Node
    |
    +-- Node IP: 192.168.49.2
```

The actual IP depends on the Minikube driver and network configuration.

## 1.2 Pod IP Address

Unlike the traditional Docker networking mental model, Kubernetes networking assigns an IP address to each Pod rather than assigning each container an independent Pod-network IP.

- Every Pod gets its own IP address.
- Containers inside the same Pod share the Pod's network namespace.
- Containers inside the same Pod can communicate using `localhost`.
- Different Pods have different IP addresses.

Example:

```mermaid
flowchart TD
    A[Kubernetes Node] --> B[Pod 1: 10.244.0.2]
    A --> C[Pod 2: 10.244.0.3]
    B --> D[Container]
    C --> E[Container]
```

**Important:** Containers in the same Pod share the same IP address and network namespace. They are not assigned separate Pod-network IPs.

# 2. Pod-to-Pod Communication Within a Node

When a Kubernetes cluster is configured with a Pod network, Pods receive IP addresses from the configured Pod CIDR.

For example, a cluster might use:

```text
Pod Network: 10.244.0.0/16
```

Individual Pods receive unique IP addresses from the available address range.

Example:

```text
Pod Network: 10.244.0.0/16

Pod 1: 10.244.0.2
Pod 2: 10.244.0.3
Pod 3: 10.244.0.4
```

The Pods can communicate with one another using their Pod IP addresses.

```mermaid
flowchart TD
    A[Kubernetes Node] --> B[Pod 1<br/>10.244.0.2]
    A --> C[Pod 2<br/>10.244.0.3]
    A --> D[Pod 3<br/>10.244.0.4]
    B <-->|Pod Network| C
    C <-->|Pod Network| D
    B <-->|Pod Network| D
```

**Important:**

- `10.244.0.0/16` is an example Pod CIDR, not a mandatory Kubernetes network.
- The actual Pod network range depends on the cluster configuration and networking plugin.
- A Pod IP is generally ephemeral.
- When a Pod is deleted and recreated, its replacement may receive a different IP address.

## 2.1 Problem with Direct Pod IP Communication

Consider two Pods communicating directly:

```text
Pod A: 10.244.0.2
Pod B: 10.244.0.3
```

Pod A accesses Pod B using:

```text
10.244.0.3
```

Now suppose Pod B crashes and Kubernetes creates a replacement Pod.

The replacement might receive:

```text
New Pod B: 10.244.0.5
```

Pod A is still attempting to communicate with:

```text
10.244.0.3
```

This creates a problem because the original Pod IP is no longer associated with the replacement Pod.

**Solution:** Kubernetes Services provide stable network endpoints for accessing Pods.

# 3. Cluster Networking

## 3.1 The Multi-Node Networking Problem

Consider a Kubernetes cluster containing two Nodes.

```text
Node 1: 192.168.1.2
Node 2: 192.168.1.3
```

Each Node has a Pod.

Suppose both Nodes independently use the same Pod subnet:

```text
Node 1:
    Pod 1: 10.244.0.2

Node 2:
    Pod 2: 10.244.0.2
```

This creates an overlapping IP address problem.

Both Pods have the same IP address, making routing between them ambiguous.

```mermaid
flowchart TD
    A[Kubernetes Cluster] --> B[Node 1<br/>192.168.1.2]
    A --> C[Node 2<br/>192.168.1.3]
    B --> D[Pod 1<br/>10.244.0.2]
    C --> E[Pod 2<br/>10.244.0.2]
```

**Important:** The same Pod IP must not be assigned to two different Pods within the same cluster network.

## 3.2 Kubernetes Networking Requirements

Kubernetes expects the cluster networking implementation to provide the following connectivity:

1. All Pods should be able to communicate with all other Pods without requiring NAT.
2. All Nodes should be able to communicate with all Pods without requiring NAT.
3. A Pod should be able to communicate with its Node and vice versa.

These requirements establish a consistent networking model across the cluster.

## 3.3 How Cluster Networking Is Established

Kubernetes does not automatically configure the complete Pod network merely by installing the control plane.

A Container Network Interface (CNI) plugin is commonly used to configure networking.

The CNI plugin is responsible for providing the required Pod connectivity.

Examples include:

- Flannel
- Cilium
- Calico

Other networking solutions include:

- Cisco ACI
- VMware NSX

These solutions differ in their architecture, capabilities, and integration methods.

## 3.4 How a CNI Plugin Works

A CNI-based networking solution configures the networking infrastructure required for Pods.

Depending on the plugin, it can:

- Allocate IP addresses to Pods.
- Configure network interfaces.
- Configure routes between Pods and Nodes.
- Establish connectivity between different Nodes.
- Implement network policies.
- Provide additional networking capabilities.

The result is a virtual Pod network spanning the Kubernetes cluster.

Each Pod receives an IP address that is unique within the cluster's Pod network.

Example:

```text
Node 1: 192.168.1.2
    Pod 1: 10.244.1.2
    Pod 2: 10.244.1.3

Node 2: 192.168.1.3
    Pod 3: 10.244.2.2
    Pod 4: 10.244.2.3
```

Notice that the Pods on different Nodes have different IP addresses.

```mermaid
flowchart TD
    A[Kubernetes Cluster] --> B[Node 1<br/>192.168.1.2]
    A --> C[Node 2<br/>192.168.1.3]

    B --> D[Pod 1<br/>10.244.1.2]
    B --> E[Pod 2<br/>10.244.1.3]

    C --> F[Pod 3<br/>10.244.2.2]
    C --> G[Pod 4<br/>10.244.2.3]

    D <-->|Pod Network| F
    E <-->|Pod Network| G
```

The CNI plugin configures the necessary networking and routing so that Pods can communicate across Nodes.

**Note:** The IP allocation and routing architecture differs between CNI implementations. Some use overlay networks, while others use native routing or other approaches.

# 4. Important Networking Components

## 4.1 Node Network

The network through which Kubernetes Nodes communicate.

Each Node has its own Node IP address.

Example:

```text
Node 1: 192.168.1.2
Node 2: 192.168.1.3
```

## 4.2 Pod Network

The network used for communication between Pods.

Each Pod receives its own IP address from the configured Pod network.

Example:

```text
Pod 1: 10.244.1.2
Pod 2: 10.244.1.3
Pod 3: 10.244.2.2
```

## 4.3 Container Network Interface (CNI)

CNI is a specification and ecosystem of plugins used to configure container networking.

In Kubernetes, CNI plugins commonly handle:

- Pod network interface creation.
- Pod IP address allocation.
- Network configuration.
- Routing and connectivity.

Examples:

| Plugin | Description |
|---|---|
| Flannel | Provides Pod networking, commonly using an overlay network. |
| Cilium | Provides eBPF-based networking, security, and observability. |
| Calico | Provides networking and network policy capabilities. |

# 5. Summary

## 5.1 IP Addressing Hierarchy

```mermaid
flowchart TD
    A[Kubernetes Cluster] --> B[Node 1]
    A --> C[Node 2]

    B --> D[Node IP: 192.168.1.2]
    C --> E[Node IP: 192.168.1.3]

    B --> F[Pod 1: 10.244.1.2]
    B --> G[Pod 2: 10.244.1.3]

    C --> H[Pod 3: 10.244.2.2]
    C --> I[Pod 4: 10.244.2.3]
```

## 5.2 Key Takeaways

- Every Kubernetes Node has a Node IP.
- Every Pod gets its own Pod IP.
- Containers within the same Pod share the Pod's network namespace and IP.
- Pods can communicate using their Pod IPs.
- Pod IPs are ephemeral and may change when Pods are recreated.
- Services provide stable endpoints for accessing Pods.
- Kubernetes requires a cluster networking implementation to provide Pod-to-Pod connectivity.
- CNI plugins configure Pod networking and IP allocation.
- All Pods should be able to communicate across Nodes without requiring NAT.
- Pod IP addresses must be unique within the cluster's Pod network.
- Different CNI plugins implement networking differently.

**End of Notes**
