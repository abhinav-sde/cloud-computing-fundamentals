# Networking: VPC vs VNet

Cloud networking is "Software Defined". You can create an entire data center network by clicking buttons or writing code.

## 1. Service Mapping
- **AWS**: Amazon VPC (Virtual Private Cloud)
- **Azure**: Azure Virtual Network (VNet)

## 2. Routing and Subnets
- **Public Subnet**: Has a route to an **Internet Gateway (IGW)**.
- **Private Subnet**: No direct internet access.
- **NAT Gateway**: Allows servers in a private subnet (like your Database) to download security updates from the internet WITHOUT letting the internet initiate a connection to the database.

## 3. Inter-Connectivity
- **VPC / VNet Peering**: Connecting two different virtual networks so they behave like one. Traffic stays on the provider's private backbone (never touches the public internet).
- **Private Link / Private Endpoints**: Accessing a cloud service (like a Database or S3) privately within your network, rather than over a public URL.

## 4. Hybrid Connectivity
- **VPN**: Encrypted tunnel over the public internet.
- **Direct Connect / ExpressRoute**: A dedicated physical fiber connection between your server room and the cloud provider for high speed and low latency.

## 5. Security Groups vs ACLs
- **Security Groups**: Stateful firewalls at the Instance level (Allow Port 80 for the Web Server).
- **Network ACLs**: Stateless firewalls at the Subnet level (The "Bouncer" at the door of the whole department).

