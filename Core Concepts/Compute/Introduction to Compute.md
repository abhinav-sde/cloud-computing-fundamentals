# Introduction to Compute

Compute is the processing power required to run code. It is the "Brain" of your cloud application.

## 1. What is Compute?
At its simplest level, compute is **CPU + RAM**. 
- The **CPU** (Processor) executes instructions.
- The **RAM** (Memory) stores the data the CPU needs right now.

## 2. The Past: Physical Rigs (On-Premise)
Twenty years ago, if you wanted to host a .NET application, here was the process:
- **Procurement**: You had to order a physical server (e.g., a Dell PowerEdge).
- **Wait Time**: It took weeks for the box to arrive at your office.
- **Racking**: A human had to physically bolt the server into a metal rack in a cooled room.
- **Maintenance**: If a fan died, someone had to drive to the office and swap it.
- **Scaling**: If your app grew, you had to buy a second server and repeat the process.

## 3. What Changed? (The Mechanism)
The "Cloud" didn't invent a new type of CPU. It invented a new way to **manage** them.
- **Abstraction**: Instead of owning the physical box, the cloud provider (AWS/Azure) owns millions of them.
- **Virtualization**: As we learned in the [Hypervisor section](../../Basic%20Concepts/Hypervisor.md), we use software to "slice" one giant physical server into 50 smaller Virtual Machines.
- **APIs**: Instead of a human bolting a server, a piece of code (an API) tells the Hypervisor: "Create a VM now."

## 4. The Cloud "Cattle vs. Pets" Model
This is the most important mental shift for a developer:
- **The Past (Pets)**: Servers were "Pets." You gave them names (e.g., `Prod-Web-01`), you nursed them back to health when they were sick, and you were sad if they died.
- **The Cloud (Cattle)**: Servers are "Cattle." They have ID numbers. If one gets sick, you terminate it and instantly create a new one. You don't care about the individual; you care about the **herd** (the cluster).

## 5. Summary
Cloud Compute is **API-driven Virtualization**. It turned a hardware problem (buying servers) into a software problem (calling a function to get a VM).

*Next Step: See how this is implemented in [EC2 and Azure VMs](./EC2%20vs%20Azure%20VM.md)*
