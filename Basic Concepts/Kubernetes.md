# Kubernetes (K8s)

Kubernetes is an open-source platform for automating the deployment, scaling, and management of containerized applications.

## 1. Why do we need Orchestration?
Running one Docker container is easy. Running 500 containers across 20 different servers involves:
- Which server has enough RAM?
- What happens if a server crashes?
- How do I update my app without downtime?
**Kubernetes solves these problems.**

## 2. Key Components

### Pods
The smallest deployable unit in K8s. A Pod usually contains one container (e.g., your .NET API).

### Nodes
A physical or virtual machine that runs your containers. 
- **Worker Nodes**: These run the actual application pods.
- **Control Plane**: The "Brain" that decides where to run pods and monitors their health.

### Deployment
A configuration that tells K8s: "I want 3 copies of my API running at all times." If one pod crashes, K8s automatically starts a new one (Self-healing).

## 3. Services and Load Balancing
K8s provides a single stable IP address (Service) for a group of pods. Even if pods are destroyed and recreated with different internal IPs, the Service IP remains the same.

## 4. K8s in the Cloud
- **Managed K8s**: You don't have to manage the "Control Plane" infrastructure. The cloud provider does it for you.
    - **AWS**: EKS (Elastic Kubernetes Service)
    - **Azure**: AKS (Azure Kubernetes Service)
