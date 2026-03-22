# Introduction to Networking

Networking is the "Glue" that lets your Compute and Storage talk to each other and the outside world.

## 1. What is Networking?
It is the path data takes from Point A to Point B.
- **Internal**: API talking to a Database.
- **External**: User's phone talking to your API.

## 2. The Past: Cables and Console Ports
In the traditional world:
- **Hardware**: You bought Cisco/Juniper switches and routers.
- **Physicality**: You had to hire someone to run blue CAT6 cables between servers.
- **Static**: If you wanted to move a server to a different department, you had to physically unplug it and replug it into a different port.
- **Security**: "Air-gapping" meant physically not connecting two servers.

## 3. The Cloud Change: Software Defined Networking (SDN)
In the cloud, **The Cable is a Lie**.
- **Abstraction**: There are no cables to plug in. When you connect a VM to a Database, you are writing a line of code or clicking a button.
- **The Control Plane**: A massive software system at AWS/Azure manages the physical switches. When you say "Enable Port 80," the software updates the physical hardware's rules in milliseconds.

## 4. The Virtual Private Cloud (VPC / VNet)
This is the "Private Slice" of the cloud provider's network.
- **Old World**: You built a physical wall around your servers.
- **Cloud World**: You define a **VPC**. Even though your VM is sitting on the same physical wire as another company, the SDN ensures your packets can never "see" theirs. 

## 5. Isolation as Code
On-prem, if you wanted high security, it was expensive. In the cloud, a "Private Subnet" (no internet access) is free and takes 10 seconds to create. This allows you to hide your sensitive .NET Databases from the public internet entirely.

*Next Step: Dive into [VPC and VNet architecture](./VPC%20and%20VNet.md)*
