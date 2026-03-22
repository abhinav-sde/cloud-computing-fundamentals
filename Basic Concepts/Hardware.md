# Hardware & Bare Metal

In the world of Cloud Computing, everything eventually runs on physical hardware. Understanding this layer is crucial for a deep technical perspective.

## 1. Physical Hardware (The Foundation)
Every cloud service (VMs, S3, RDS) sits on top of physical machines located in massive data centers.

### Components
- **CPU**: The brain. Modern CPUs (Intel VT-x, AMD-V) have built-in virtualization support.
- **RAM (Memory)**: High-speed volatile memory. The hypervisor partitions this for VMs.
- **Disk (Storage)**: NVMe or SSDs for local storage; physical disks for object storage (S3).
- **NIC (Network Interface Card)**: 10Gbps or 100Gbps physical cards connecting servers to the cloud backbone.

## 2. What is Bare Metal?
"Bare Metal" refers to a physical server dedicated to a single tenant. There is no hypervisor layer between the hardware and the Operating System.

### Why use Bare Metal?
- **Zero Overhead**: No hypervisor means 100% hardware performance.
- **Isolation**: Physical separation, not just virtual.
- **Specialized Workloads**: High-performance computing (HPC) or complex compliance.

## 3. The Cloud Scale Perspective
AWS and Azure do not manage servers like a traditional company.

### Automation at Extreme Level
- **Provisioning**: When a customer clicks "Create VM," the system finds a physical server with enough capacity and reserves space instantly.
- **Self-Healing**: If a CPU sensor detects overheating, the system automatically migrates VMs away from that host and flags it for repair.
- **Robotic Swaps**: In some AWS data centers, robots physically move racks or swap disks to minimize human error.

### Multi-Tenancy Logic
Cloud providers maximize profits by ensuring servers aren't idle.
- **Scheduling**: The system places VMs on hardware to balance power consumption and heat.
- **Over-subscription**: Sometimes providers slightly over-allocate CPU, knowing not all customers use 100% simultaneously (like an airline overbooking seats).

