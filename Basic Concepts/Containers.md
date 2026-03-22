# Containers & Isolation

Containers provide process-level isolation by sharing the host Operating System's kernel.

## 1. How Isolation Works (The "Secret Sauce")
Unlike VMs that use a hypervisor, containers use features built directly into the Linux Kernel.

### Namespaces (The "What you can see")
Namespaces provide isolation for different parts of the system:
- **PID Namespace**: A container thinks its main process is "Process ID 1," even if it's Process ID 543 on the host.
- **Network Namespace**: Each container gets its own IP address and virtual network stack.
- **Mount Namespace**: Each container has its own view of the file system.

### cgroups (The "How much you can use")
Control Groups (cgroups) limit and monitor the resources used by a group of processes.
- **CPU**: Limit a container to use only 0.5 cores.
- **Memory**: Prevent a container from using more than 512MB of RAM (prevents "Memory Leaks" from crashing the whole server).

## 2. The Layered Filesystem
Containers use a "Copy-on-Write" filesystem. 
- You have a **Base Layer** (e.g., Ubuntu).
- You add a **Library Layer** (e.g., .NET Runtime).
- You add your **App Layer**.
- If you run 10 containers from the same image, they all share the base layers on disk, saving massive amounts of space.

## 3. VMs vs Containers Summary
| Feature | Virtual Machine | Container |
| :--- | :--- | :--- |
| **Isolation** | Hardware-level (Stricter) | OS-level (Efficient) |
| **Startup** | Boots OS (Minutes) | Starts Process (Seconds) |
| **Storage** | Gigabytes | Megabytes |
| **Kernel** | Own Kernel | Shares Host Kernel |

