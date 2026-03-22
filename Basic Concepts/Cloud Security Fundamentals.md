# Cloud Security Fundamentals

In the cloud, security is not just a "box" (Firewall) you put around your server. It is a shared, continuous process.

## 1. The Shared Responsibility Model
This is the most critical concept in cloud security.
- **Provider (AWS/Azure)**: Responsible for the **Security OF the Cloud** (Physical hardware, cooling, networking, data center security).
- **Customer (YOU)**: Responsible for the **Security IN the Cloud** (Data encryption, user permissions, OS patching, application code).
- **The Shift**: As you move from IaaS to SaaS, the provider takes more responsibility, but you ALWAYS own your data and its access.

## 2. Identity is the New Perimeter
On-premise, if you were inside the office network, you were "trusted" (Corporate VPN / Firewalls).
In the cloud, the firewall is secondary. **Identity** is how you control access.
- **Microsoft Entra ID**: High-level identity management (Social logins, MFA, Conditional Access).
- **IAM (AWS)**: Deeply technical permission system for service-to-service communication.

## 3. Principle of Least Privilege (PoLP)
Never give more permission than is strictly necessary.
- **Bad Practice**: Giving a .NET API "Admin" access to a Database.
- **Good Practice**: Giving that API only `SELECT` and `INSERT` permissions on specific tables.

## 4. Encryption
- **At Rest**: Encrypting data while it sits on a disk (S3 buckets, SQL databases).
- **In Transit**: Encrypting data while it moves over the network (HTTPS / SSL / TLS).
