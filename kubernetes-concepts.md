
# KUBERNETES CONCEPTS

# 1. Setting Up Kubernetes

Kubernetes (K8s) can be set up in three major ways.

## 1.1 Locally

- **Docker Desktop:** Provides a built-in Kubernetes cluster.
- **Minikube:** Runs a local Kubernetes cluster, commonly a single-node cluster.
- **kubeadm:** A tool used to bootstrap and configure Kubernetes clusters, including multi-node clusters.

## 1.2 On Cloud Providers

Managed Kubernetes services:

- **GKE:** Google Kubernetes Engine.
- **EKS:** Amazon Elastic Kubernetes Service.
- **AKS:** Azure Kubernetes Service.

## 1.3 Publicly Accessible Playgrounds

Online environments where Kubernetes can be practised without installing it locally.

Examples:
- Killercoda
- Play with Kubernetes

---

# 2. Minikube

Minikube is a tool used to run a local Kubernetes cluster.

- Supports single-node and multi-node clusters.
- Runs Kubernetes using supported drivers such as Docker or virtual machines.
- Automates much of the cluster setup.
- Downloads and configures the required Kubernetes components.

**Note:** Minikube does not necessarily bundle all Kubernetes components into one ISO image. Its implementation depends on the selected driver.

## 2.1 kubectl

`kubectl` is the command-line utility used to interact with Kubernetes clusters.

It communicates with the Kubernetes API Server to:

- Create resources.
- Delete resources.
- Update resources.
- Fetch resource information.
- Inspect configurations.

## 2.2 Basic Minikube Commands

| Command | Description |
|---|---|
| `minikube start` | Starts the cluster. |
| `minikube status` | Checks cluster status. |
| `minikube stop` | Stops the cluster. |
| `minikube delete` | Deletes the cluster. |
| `kubectl get nodes` | Lists cluster nodes. |

## 2.3 Running Kubernetes with Minikube

### Step 1: Create a Deployment

```bash
kubectl create deployment hello-minikube --image=kicbase/echo-server:1.0
```

### Step 2: Get Deployments

```bash
kubectl get deployments
```

### Step 3: Expose Deployment as a Service

```bash
kubectl expose deployment hello-minikube --type=NodePort --port=8080
```

### Step 4: Get the Service URL

```bash
minikube service hello-minikube --url
```

### Step 5: Delete Services

```bash
kubectl delete services <service-1> <service-2>
```

---

# 3. Pods

## 3.1 Prerequisites

Before deploying an application:

1. Application should be successfully built and packaged into a container image.
2. Image should be accessible to the cluster, usually through a container registry.
3. Kubernetes cluster should be configured and running.

## 3.2 What Is a Pod?

Kubernetes does not normally manage application containers as standalone workload objects.

Instead, containers are encapsulated inside a Kubernetes object called a **Pod**.

A Pod is the smallest deployable unit in Kubernetes.

```mermaid
flowchart TD
    A[Kubernetes Cluster] --> B[Worker Node]
    B --> C[Pod]
    C --> D[Container]
    D --> E[Application]
```

## 3.3 Scaling Applications Using Pods

Initially, an application might have:

- One node.
- One Pod.
- One container.
- One application instance.

When application load increases, additional Pods can be created.

```mermaid
flowchart TD
    A[Kubernetes Cluster] --> B[Node 1]
    B --> C[Pod 1]
    B --> D[Pod 2]
    B --> E[Pod 3]
    C --> F[Application 1]
    D --> G[Application 2]
    E --> H[Application 3]
```

If load increases further, Kubernetes can schedule Pods on other nodes.

```mermaid
flowchart TD
    A[Kubernetes Cluster] --> B[Node 1]
    A --> C[Node 2]
    B --> D[Pod 1]
    B --> E[Pod 2]
    C --> F[Pod 3]
    C --> G[Pod 4]
```

**Important:**

- Scaling up means increasing the number of Pods.
- Scaling down means reducing the number of Pods.
- Pods are not permanently tied to a particular node.
- Kubernetes schedules Pods based on available resources and scheduling constraints.

## 3.4 Multi-Container Pods

A Pod is not restricted to one container.

Multiple closely related containers can run inside a single Pod.

Example: An application container alongside a helper container.

Containers in the same Pod:

- Share the same network namespace and IP address.
- Can communicate using `localhost`.
- Can share storage through Pod volumes.
- Are scheduled together on the same node.
- Have a closely coupled lifecycle, although individual containers can restart independently.

```mermaid
flowchart TD
    A[Pod] --> B[Shared Network]
    A --> C[Shared Volumes]
    A --> D[Application Container]
    A --> E[Helper Container]
    D <-->|localhost| E
    D --> C
    E --> C
```

**Note:** A common pattern is one application container with supporting sidecar containers. Unrelated applications should generally be deployed in separate Pods.

## 3.5 Deploying Pods

### Create a Pod

```bash
kubectl run <pod-name> --image=<container-image>
```

Example:

```bash
kubectl run nginx --image=nginx
```

Kubernetes pulls the image from its configured registry when required.

### Get Pods

```bash
kubectl get pods
```

Displays Pods, their readiness/status, restart count and age.

### Get Additional Information

```bash
kubectl get pods -o wide
```

Displays additional details such as Pod IP and assigned node.

### Describe a Pod

```bash
kubectl describe pod <pod-name>
```

Displays detailed information, configuration and events.

### Create a Deployment

```bash
kubectl create deployment <deployment-name> --image=<image>
```

### Delete a Pod

```bash
kubectl delete pod <pod-name>
```

If the Pod is managed by a controller, it may be recreated to maintain the desired replica count.

---

# 4. Creating Kubernetes Objects with YAML

Kubernetes supports declarative configuration through YAML manifests.

## 4.1 Four Main Fields

A typical Kubernetes manifest contains four main fields:

| Field | Purpose |
|---|---|
| `apiVersion` | Kubernetes API group and version. |
| `kind` | Type of object being created. |
| `metadata` | Object information such as name and labels. |
| `spec` | Desired configuration of the object. |

### Common API Versions

| Object | apiVersion |
|---|---|
| Pod | `v1` |
| Service | `v1` |
| ReplicationController | `v1` |
| ReplicaSet | `apps/v1` |
| Deployment | `apps/v1` |

## 4.2 Example: NGINX Pod

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: myapp-prod
  labels:
    app: myapp
    type: backend
spec:
  containers:
    - name: nginx-container
      image: nginx
      env:
        - name: USER_PASSWORD
          value: "password123"
```

### Explanation

- `apiVersion`: Specifies the Kubernetes API version.
- `kind`: Specifies the object type.
- `metadata.name`: Name of the Pod.
- `metadata.labels`: Key-value labels assigned to the Pod.
- `spec.containers`: Defines containers inside the Pod.
- `containers[].name`: Container name.
- `containers[].image`: Container image.
- `containers[].env`: Environment variables.

**Important:**

- Labels are not just for readability. They are used by selectors to identify Kubernetes objects.
- Avoid storing actual passwords in plain-text manifests. Use Secrets or an external secret-management solution.

## 4.3 Creating Objects from YAML

```bash
kubectl create -f <file-name>.yaml
```

Creates the object. Generally fails if it already exists.

```bash
kubectl apply -f <file-name>.yaml
```

Creates or updates the object according to the manifest.

```bash
kubectl delete -f <file-name>.yaml
```

Deletes the object described in the manifest.

---

# 5. Replication and Controllers

## 5.1 Controllers

Controllers are Kubernetes control-plane processes that continuously monitor objects and reconcile the actual state with the desired state.

Example:

- Desired state: Three Pods.
- Actual state: Two Pods.
- Controller: Creates another Pod.

This process is called **reconciliation**.

## 5.2 Why Replicas Are Required

Multiple application instances provide:

- **High availability:** Other replicas can continue serving requests when one Pod fails.
- **Scalability:** Additional replicas can handle increased load.
- **Resilience:** Controllers can replace failed or deleted Pods.

Even when only one replica is required, a controller can recreate the Pod if it fails.

## 5.3 ReplicationController

ReplicationController is an older Kubernetes controller.

Responsibilities:

- Maintains the desired number of Pod replicas.
- Creates replacement Pods when existing Pods are lost.
- Removes excess Pods when the number exceeds the desired count.

It can manage Pods across multiple nodes.

ReplicationController has largely been superseded by ReplicaSet.

## 5.4 Creating a ReplicationController

Example: `rc-definition.yaml`

```yaml
apiVersion: v1
kind: ReplicationController
metadata:
  name: myapp-rc
  labels:
    app: myapp
    type: frontend
spec:
  replicas: 3
  selector:
    app: myapp
  template:
    metadata:
      labels:
        app: myapp
        type: frontend
    spec:
      containers:
        - name: nginx-container
          image: nginx
```

### Explanation

- `apiVersion`: ReplicationController uses `v1`.
- `kind`: Specifies ReplicationController.
- `metadata`: Defines controller name and labels.
- `spec.replicas`: Desired number of Pods.
- `spec.selector`: Identifies Pods managed by the controller.
- `spec.template`: Pod template used to create replicas.
- `template.metadata.labels`: Labels assigned to created Pods.
- `template.spec.containers`: Container configuration.

The selector must match the labels in the Pod template.

### Commands

```bash
kubectl create -f rc-definition.yaml
```

```bash
kubectl get replicationcontroller
```

```bash
kubectl get pods
```

---

# 6. ReplicaSet

ReplicaSet is the newer controller that maintains a stable number of matching Pod replicas.

It performs a similar role to ReplicationController but supports more expressive label selectors.

## 6.1 Creating a ReplicaSet

Example: `replicaset-definition.yaml`

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: myapp-replicaset
  labels:
    app: myapp
    type: frontend
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
        type: frontend
    spec:
      containers:
        - name: nginx-container
          image: nginx
```

### Explanation

- `apiVersion: apps/v1`: ReplicaSet belongs to the apps API group.
- `kind`: Specifies ReplicaSet.
- `metadata`: Defines the ReplicaSet's name and labels.
- `spec.replicas`: Desired number of Pods.
- `spec.selector.matchLabels`: Selects Pods using their labels.
- `spec.template`: Pod template used to create new replicas.

The selector must match the labels in the Pod template.

**Important:** A ReplicaSet can adopt existing matching Pods that are not already controlled by another controller. Avoid overlapping selectors between controllers.

## 6.2 ReplicaSet Commands

```bash
kubectl create -f replicaset-definition.yaml
```

```bash
kubectl get replicaset
```

Short form:

```bash
kubectl get rs
```

Delete:

```bash
kubectl delete replicaset <replicaset-name>
```

Edit:

```bash
kubectl edit replicaset <replicaset-name>
```

Replace:

```bash
kubectl replace -f replicaset-definition.yaml
```

## 6.3 Scaling Replicas

Suppose the desired number of replicas needs to change from 3 to 6.

### Method 1: Update YAML

```yaml
spec:
  replicas: 6
```

Apply:

```bash
kubectl apply -f replicaset-definition.yaml
```

### Method 2: Scale Command

```bash
kubectl scale --replicas=6 -f replicaset-definition.yaml
```

Or:

```bash
kubectl scale --replicas=6 replicaset <replicaset-name>
```

**Important:** The scale command changes the live resource. It does not automatically update your local YAML file.

A later `kubectl apply` using an unchanged manifest may restore the original replica count.

## 6.4 What Happens When an Extra Matching Pod Is Created?

Suppose a ReplicaSet requires three replicas and a fourth matching Pod is created manually.

The ReplicaSet detects four matching Pods and reconciles the count back to three.

It may terminate one of the matching Pods.

The ReplicaSet does not necessarily reject the Pod creation request itself.

---

# 7. Deployments

## 7.1 Why Are Deployments Required?

Consider a production application with multiple running instances.

When a new application version is released, we need to:

- Update application instances without unnecessarily taking down the entire application.
- Roll out the new version gradually.
- Roll back if the new version causes problems.
- Pause and resume a rollout when required.

Kubernetes Deployments provide these capabilities.

## 7.2 What Is a Deployment?

A Deployment is a higher-level Kubernetes workload object that manages ReplicaSets and provides declarative application updates.

### Kubernetes Workload Hierarchy

```mermaid
flowchart TD
    A[Deployment] --> B[ReplicaSet]
    B --> C[Pod 1]
    B --> D[Pod 2]
    B --> E[Pod 3]
    C --> F[Application Container]
    D --> G[Application Container]
    E --> H[Application Container]
```

Responsibilities:

- **Pod:** Runs one or more containers.
- **ReplicaSet:** Maintains the desired number of matching Pods.
- **Deployment:** Manages ReplicaSets and provides rollout, update, pause, resume and rollback functionality.

## 7.3 Creating a Deployment

Example: `deployment.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp-deployment
  labels:
    app: myapp
    type: frontend
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
        type: frontend
    spec:
      containers:
        - name: nginx-container
          image: nginx:1.27
          ports:
            - containerPort: 80
```

### Explanation

- `apiVersion`: Uses the stable Deployment API.
- `kind`: Creates a Deployment.
- `metadata.name`: Deployment name.
- `metadata.labels`: Labels attached to the Deployment object.
- `spec.replicas`: Desired number of Pods.
- `spec.selector.matchLabels`: Selects Pods managed by the Deployment.
- `spec.template`: Defines the Pod template.
- `template.metadata.labels`: Labels assigned to Pods.
- `template.spec.containers`: Defines containers.
- `containers[].name`: Container name.
- `containers[].image`: Container image and tag.
- `containers[].ports`: Documents container ports.

**Note:** `containerPort` does not itself expose the application outside the Pod. A Service is generally used for stable network access.

## 7.4 Deployment Commands

Create:

```bash
kubectl create -f deployment.yaml
```

List:

```bash
kubectl get deployments
```

Create imperatively:

```bash
kubectl create deployment <deployment-name> \
  --image=<image-name> \
  --replicas=3
```

List common resources:

```bash
kubectl get all
```

`kubectl get all` does not literally list every Kubernetes object type.

---

# 8. Deployment Updates and Rollbacks

## 8.1 Rollouts and Revisions

Whenever a Deployment is created, Kubernetes creates a ReplicaSet to manage its Pods.

When the Pod template is updated, such as when the container image changes:

1. Deployment detects the change.
2. A new ReplicaSet is created.
3. New Pods are gradually created.
4. Old Pods are gradually terminated.
5. Deployment records rollout history.

Each recorded Deployment revision represents a change to the Pod template.

```mermaid
flowchart TD
    A[Deployment Revision 1] --> B[ReplicaSet 1]
    B --> C[Pods running Image v1]
    D[Update Image to v2] --> E[Deployment Revision 2]
    E --> F[ReplicaSet 2]
    F --> G[Pods running Image v2]
    E --> H[Previous ReplicaSet retained for rollback]
```

### Commands

```bash
kubectl rollout status deployment/<deployment-name>
```

Displays rollout status.

```bash
kubectl rollout history deployment/<deployment-name>
```

Displays rollout history.

```bash
kubectl rollout history deployment/<deployment-name> --revision=2
```

Displays details of a particular revision.

## 8.2 Deployment Strategies

Kubernetes Deployments support two main strategies.

### 1. Recreate

The Recreate strategy terminates existing Pods before creating Pods with the updated configuration.

There can be downtime between the old instances terminating and new instances becoming available.

It is not the default Deployment strategy.

```mermaid
flowchart TD
    A[Old Pods Running] --> B[Scale Old Pods to Zero]
    B --> C[Create New Pods]
    C --> D[New Pods Running]
```

### 2. RollingUpdate

RollingUpdate gradually replaces old Pods with new Pods.

It is the default Deployment strategy.

```mermaid
flowchart TD
    A[Old Pods Running] --> B[Create New Pod]
    B --> C[Wait for New Pod Readiness]
    C --> D[Terminate an Old Pod]
    D --> E[Repeat Until All Pods Are Updated]
```

**Note:** RollingUpdate can maintain availability during updates, but zero downtime is not guaranteed in every situation.

## 8.3 Recreate Deployment YAML

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp-recreate
spec:
  replicas: 3
  strategy:
    type: Recreate
  selector:
    matchLabels:
      app: myapp-recreate
  template:
    metadata:
      labels:
        app: myapp-recreate
    spec:
      containers:
        - name: nginx-container
          image: nginx:1.27
          ports:
            - containerPort: 80
```

### Explanation

- `strategy`: Defines the Deployment update strategy.
- `type: Recreate`: Terminates old Pods before creating new ones.
- `replicas`: Desired number of Pods.
- `selector`: Identifies Pods managed by the Deployment.
- `template`: Defines the Pod configuration.
- `image`: Specifies the container image.

## 8.4 RollingUpdate Deployment YAML

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp-rolling
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 1
  selector:
    matchLabels:
      app: myapp-rolling
  template:
    metadata:
      labels:
        app: myapp-rolling
    spec:
      containers:
        - name: nginx-container
          image: nginx:1.27
          ports:
            - containerPort: 80
```

### Explanation of RollingUpdate Fields

| Field | Meaning |
|---|---|
| `type: RollingUpdate` | Selects the rolling update strategy. |
| `rollingUpdate` | Contains rolling update configuration. |
| `maxSurge: 1` | Allows one extra Pod above the desired replica count during rollout. |
| `maxUnavailable: 1` | Allows one Pod below the desired available replica count during rollout. |
| `replicas: 3` | Desired number of replicas. |

For three replicas, these settings allow up to four Pods temporarily and tolerate one unavailable Pod, subject to readiness and other Deployment constraints.

Both `maxSurge` and `maxUnavailable` can also be expressed as percentages, such as `"25%"`.

## 8.5 Updating an Application

### Method 1: Update YAML

Change the image version:

```yaml
containers:
  - name: nginx-container
    image: nginx:1.28
```

Apply the updated manifest:

```bash
kubectl apply -f deployment.yaml
```

The Deployment performs the rollout according to its configured strategy.

### Method 2: Update Image Directly

```bash
kubectl set image deployment/<deployment-name> \
  <container-name>=<new-image>
```

Example:

```bash
kubectl set image deployment/myapp-deployment \
  nginx-container=nginx:1.28
```

This updates the live Deployment.

**Note:** The command does not automatically update your local YAML file. Keep the manifest synchronized with the live configuration.

## 8.6 How Kubernetes Performs an Upgrade

Suppose a Deployment has five replicas running image `v1`.

Initially:

```mermaid
flowchart TD
    A[Deployment] --> B[ReplicaSet v1]
    B --> C[Pod 1]
    B --> D[Pod 2]
    B --> E[Pod 3]
    B --> F[Pod 4]
    B --> G[Pod 5]
```

When the image is updated to `v2`:

1. Kubernetes creates a new ReplicaSet for the updated Pod template.
2. The new ReplicaSet gradually creates Pods.
3. The old ReplicaSet gradually removes old Pods.
4. Once the rollout completes, the new ReplicaSet manages the desired replicas.

```mermaid
flowchart TD
    A[Deployment] --> B[Old ReplicaSet v1]
    A --> C[New ReplicaSet v2]
    B --> D[Old Pods]
    C --> E[New Pods]
    E --> F[Desired Replica Count]
    B --> G[Scaled Down to Zero]
```

The old ReplicaSet is generally retained for rollout history and rollback.

## 8.7 Rolling Back a Deployment

If a new application version causes problems, the Deployment can be rolled back.

```bash
kubectl rollout undo deployment/<deployment-name>
```

Example:

```bash
kubectl rollout undo deployment/myapp-deployment
```

Roll back to a specific revision:

```bash
kubectl rollout undo deployment/myapp-deployment --to-revision=2
```

Kubernetes restores the selected Deployment Pod template.

**Important:** A Deployment rollback does not automatically roll back database migrations, external configuration changes or other changes outside the Deployment.

## 8.8 Pausing and Resuming a Deployment

Pause:

```bash
kubectl rollout pause deployment/<deployment-name>
```

Resume:

```bash
kubectl rollout resume deployment/<deployment-name>
```

Pausing a Deployment stops the controller from progressing the rollout. It does not stop the application Pods already running.

## 8.9 Troubleshooting Rollouts

```bash
kubectl rollout status deployment/<deployment-name>
```

Checks rollout progress.

```bash
kubectl describe deployment <deployment-name>
```

Displays detailed Deployment information and events.

```bash
kubectl get pods
```

Checks Pod status.

```bash
kubectl get events --sort-by=.metadata.creationTimestamp
```

Lists events in chronological order.

If a new Pod fails to become ready, the Deployment may stop progressing the rollout. Old Pods are generally retained rather than terminated prematurely.

## 8.10 The `--record` Flag

Older command pattern:

```bash
kubectl create -f deployment.yaml --record
```

The `--record` flag was used to record the command in the resource's change-cause annotation.

It is deprecated and should not be relied upon in modern Kubernetes workflows.

An annotation can be set explicitly:

```bash
kubectl annotate deployment/myapp-deployment \
  kubernetes.io/change-cause="Update NGINX image to 1.28" \
  --overwrite
```

---

# 9. Quick Command Reference

| Task | Command |
|---|---|
| Start Minikube | `minikube start` |
| Check Minikube | `minikube status` |
| List nodes | `kubectl get nodes` |
| Create Pod | `kubectl run nginx --image=nginx` |
| List Pods | `kubectl get pods` |
| Extra Pod information | `kubectl get pods -o wide` |
| Describe Pod | `kubectl describe pod <name>` |
| Delete Pod | `kubectl delete pod <name>` |
| Create Deployment | `kubectl create deployment <name> --image=<image>` |
| List Deployments | `kubectl get deployments` |
| List ReplicaSets | `kubectl get replicaset` |
| Create from YAML | `kubectl create -f <file>.yaml` |
| Apply YAML | `kubectl apply -f <file>.yaml` |
| Delete from YAML | `kubectl delete -f <file>.yaml` |
| Scale ReplicaSet | `kubectl scale --replicas=6 replicaset <name>` |
| Edit ReplicaSet | `kubectl edit replicaset <name>` |
| Expose Deployment | `kubectl expose deployment <name> --type=NodePort --port=8080` |
| List common resources | `kubectl get all` |
| Check rollout | `kubectl rollout status deployment/<name>` |
| View history | `kubectl rollout history deployment/<name>` |
| Undo rollout | `kubectl rollout undo deployment/<name>` |
| Pause rollout | `kubectl rollout pause deployment/<name>` |
| Resume rollout | `kubectl rollout resume deployment/<name>` |
| Update image | `kubectl set image deployment/<name> <container>=<image>` |

---

# 10. Important Relationships to Remember

## 10.1 Kubernetes Workload Hierarchy

```mermaid
flowchart TD
    A[Deployment] -->|Manages| B[ReplicaSet]
    B -->|Maintains| C[Pods]
    C -->|Contain| D[Containers]
    D -->|Run| E[Application]
```

## 10.2 Pod vs ReplicaSet vs Deployment

| Object | Main Responsibility |
|---|---|
| Pod | Runs one or more containers. |
| ReplicaSet | Maintains the desired number of matching Pod replicas. |
| Deployment | Manages ReplicaSets and provides rollout, update, pause, resume and rollback capabilities. |

## 10.3 ReplicationController vs ReplicaSet

| ReplicationController | ReplicaSet |
|---|---|
| Older Kubernetes controller. | Newer controller. |
| Supports equality-based selectors. | Supports more expressive label selectors. |
| Maintains desired Pod replicas. | Maintains desired Pod replicas. |
| Generally not used for new application deployments. | Usually managed through Deployments. |

## 10.4 Recreate vs RollingUpdate

| Recreate | RollingUpdate |
|---|---|
| Terminates old Pods before creating new ones. | Gradually replaces old Pods with new ones. |
| Can cause downtime. | Can maintain availability during updates. |
| Not the default strategy. | Default Deployment strategy. |
| Useful when old and new versions must not overlap. | Common choice for application updates. |

---
