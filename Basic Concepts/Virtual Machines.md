# Virtual Machines (VMs)

A Virtual Machine is an emulated computer system that provides the functionality of a physical computer.

## 1. The Virtualized Environment
When a VM boots, the Hypervisor presents it with a set of "Virtual Hardware."
- **BIOS/UEFI**: The VM thinks it is starting a real motherboard.
- **Virtual CPU (vCPU)**: The VM sees 2 or 4 cores, but these are actually time slices of the physical cores.
- **Virtual Drivers**: Instead of complex drivers for 1,000 different network cards, the VM uses a "Standard Virtual Driver" provided by the hypervisor (e.g., VMXNET3 or VirtIO).

## 2. Isolation and Security
The biggest advantage of VMs is **isolation**.
- If VM A crashes because of a kernel bug, VM B on the same physical host remains completely unaffected.
- **Snapshots**: Because a VM is just a set of files (VHD/VMDK), we can "freeze" its state, take a snapshot, and revert back if a software update fails.

## 3. VM Lifecycle in the Cloud
1.  **Selection**: Choose a "Base Image" (e.g., Windows Server + IIS).
2.  **Provisioning**: Cloud provider finds a host and reserves RAM/CPU.
3.  **Booting**: The virtual BIOS triggers, and the OS loads from the network storage (EBS/Managed Disk).
4.  **Running**: The Hypervisor manages all hardware interrupts.

## 4. Why use VMs today?
Despite the rise of containers, VMs are still essential for:
- **Strong Security**: Best for multi-tenant environments.
- **Legacy Apps**: Apps that depend on a specific OS kernel or configuration.
- **Monoliths**: Large applications that aren't yet broken down into microservices.

