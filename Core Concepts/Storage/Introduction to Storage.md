# Introduction to Storage

In the old world, storage was about "The Disk." In the cloud world, storage is about "The Data."

## 1. What is Storage?
Storage is the persistent layer where your data lives (DB files, user uploads, logs).
- **Volatile (RAM)**: Gone when power is lost.
- **Non-Volatile (Disk)**: Stays forever.

## 2. The Past: Hard Drives and Cables
In your current server room, storage works like this:
- **DAS (Direct Attached Storage)**: A hard drive plugged directly into the server's motherboard. If the server dies, the disk is stuck inside it.
- **SAN (Storage Area Network)**: A massive, expensive "Wall of Disks" connected to servers via fiber cables.
- **Limitations**: You had to guess how much space you would need for the next 3 years. If you guessed wrong, you were in trouble.

## 3. What Changed? (Elasticity)
The cloud disconnected the **Capacity** from the **Hardware**.
- **Virtual Disks**: When you rent a VM, the "C: Drive" isn't a physical disk; it's a file sitting on the provider's massive storage farm.
- **Horizontal Scaling**: If you need 10TB more, you don't buy a disk. You just slide a bar in the console, and the cloud provider's software allocates more space from their pool.

## 4. The Invention of Object Storage
The biggest invention in cloud history was **Object Storage** (AWS S3).
- **Physical Folders (Block)**: Computers understand "C:/Windows/System32". This is great for an OS, but doesn't scale for billions of files.
- **Objects**: Imagine a giant bucket. You throw a file in, and you get a URL back. You don't care "where" the file is on a disk. You just care that it's available via the internet.

## 5. Reliability via Software
In a server room, you used **RAID** (combining disks to prevent loss).
In the Cloud, they use **Erasure Coding**. They break your file into pieces and scatter them across 3 different physical buildings. Even if an entire building burns down, they can reconstruct your file from the other pieces.

*Next Step: Learn about [Object Storage (S3/Blob)](./Object%20Storage.md)*
