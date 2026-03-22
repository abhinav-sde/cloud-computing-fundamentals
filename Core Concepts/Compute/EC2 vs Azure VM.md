# Compute: EC2 vs Azure VM

Virtual Machines are the core compute block of the cloud. Here is how the two giants compare.

## 1. Service Mapping
- **AWS**: Amazon EC2 (Elastic Compute Cloud)
- **Azure**: Azure Virtual Machines

## 2. Shared Concepts
- **Instances**: A single virtual server.
- **AMIs / Images**: The template for the OS and pre-installed software (e.g., Windows Server 2022 + IIS).
- **Instance Types / Sizes**: Different combinations of CPU and RAM for varying workloads.

## 3. Instance Families (Deep Dive)
Cloud providers group VMs by their intended use:
- **General Purpose (M series / D series)**: Balanced CPU and RAM. Good for web servers.
- **Compute Optimized (C series / F series)**: High CPU for batch processing or heavy encoding.
- **Memory Optimized (R series / E series)**: High RAM for large SQL databases or Redis.
- **Storage Optimized (I series / L series)**: High speed local NVMe storage for data warehouses.

## 4. Auto Scaling Logic
Instead of a human adding servers, the system does it automatically.
- **Health Checks**: If a server stops responding to a ping, Auto Scaling kills it and starts a new one.
- **Dynamic Scaling**: "If CPU usage > 70% for 5 minutes, add 2 servers."
- **Predictive Scaling**: AWS/Azure use AI to predict traffic spikes (e.g., every Monday at 9 AM) and scale up in advance.

## 5. Load Balancing (Layer 4 vs Layer 7)
- **Application Load Balancer (ALB)**: Works at **Layer 7** (HTTP/HTTPS). It can look at the URL and send `/api` traffic to one server and `/images` to another.
- **Network Load Balancer (NLB)**: Works at **Layer 4** (TCP/UDP). Used for super high performance where you don't need to look at the URL, just move packets fast.

## 6. Key Differences
| Feature | Amazon EC2 | Azure VM |
| :--- | :--- | :--- |
| **Pricing Model** | On-Demand, Reserved, Spot Instances | Pay-as-you-go, Reserved VM Instances, Spot VMs |
| **Windows Integration** | Good, but needs license management. | Excellent (Native hybrid benefit with license savings). |
| **Scaling** | EC2 Auto Scaling | Azure Virtual Machine Scale Sets (VMSS) |
| **Deployment** | Managed via AWS Console/CLI/Terraform. | Managed via Azure Portal/Bicep/ARM Templates. |

## 7. Why it matters for You (.NET Developer)
Azure Virtual Machines offer **Azure Hybrid Benefit**, which allows you to use your existing Windows Server licenses in the cloud, significantly reducing costs for a .NET shop like yours.

