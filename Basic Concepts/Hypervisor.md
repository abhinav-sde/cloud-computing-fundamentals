# Hypervisor

A hypervisor is the "Building Manager" of virtualization. It is software that allows multiple virtual machines (VMs) to run on a single physical server.

## 1. How It Works (The Technical Layer)
The hypervisor sits between the hardware and the Virtual Machines. It provides a **Hardware Abstraction Layer (HAL)**.

### CPU Virtualization: Intercept & Schedule
Modern CPUs have "rings" of protection. Ring 0 is for the OS Kernel.
- In hardware virtualization, the Hypervisor sits at **Ring -1** (a layer below the host kernel).
- When a VM tries to run a "privileged" command (like direct hardware access), the CPU triggers a "trap."
- The Hypervisor intercepts this trap, validates it, and executes it on the physical hardware on behalf of the VM.

### Memory Virtualization: Nested Page Tables
Each VM thinks it has its own physical memory.
- The OS inside the VM uses **Virtual Memory** (VM Address -> Guest Physical Address).
- The Hypervisor uses **Nested Page Tables (NPT)** or **Second Level Address Translation (SLAT)** to map the Guest Physical Address to the *Actual* Physical RAM.

### Network Virtualization: Virtual Switch
The Hypervisor creates a software-based Virtual Switch.
- Each VM gets a **Virtual NIC**.
- The Virtual Switch routes packets between VMs on the same host WITHOUT them ever leaving the physical server.

---

## 2. Two Types of Hypervisors

### Type 1: Bare Metal (Enterprise Level)
- **Architecture**: `Hardware -> Hypervisor -> VMs`.
- **Microsoft Hyper-V**: When you enable Hyper-V on Windows, your original Windows OS actually becomes a "Special VM" (Root Partition) on top of the hypervisor.
- **Usage**: AWS (Nitro/Xen), Azure (Custom Hyper-V).

### Type 3: Hosted (Developer Level)
- **Architecture**: `Hardware -> Host OS -> Hypervisor -> VM`.
- **Latency**: Slower because it must go through the Host OS kernel for hardware access.

