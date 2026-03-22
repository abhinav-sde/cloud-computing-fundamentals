# Security & Identity

Security in the cloud is a "Shared Responsibility". The provider secures the data center; you secure your data and access.

## 1. Identity & Access Management (IAM)
- **AWS**: AWS Identity and Access Management (IAM).
- **Azure**: Microsoft Entra ID (formerly Azure Active Directory).

## 2. Governance and Auditing
In a regulated environment, you must know EVERYTHING that happened in your cloud account.
- **AWS CloudTrail**: Records every API call made in the account (e.g., "Who deleted the S3 bucket?").
- **Azure Activity Log**: Provides insight into operations performed on resources in your subscription.

## 3. Roles and Service Identities (No Keys in Code)
**CRITICAL**: Never hardcode an "Access Key ID" or "Secret Key" in your C# code or `appsettings.json`.
- **The Modern Way**: Use **IAM Roles** (AWS) or **Managed Identities** (Azure).
- **How it works**: You assign a "Role" to your VM or App Service. The cloud provider automatically gives the app a temporary token to access the Database or S3 bucket. If the server is hacked, there are no permanent keys to steal.

## 4. Key Management and Secrets
- **AWS KMS / Secrets Manager**: Securely store DB connection strings.
- **Azure Key Vault**: The industry standard for .NET secrets management.

---

## 5. Summary Diagram
`USER -> MFA -> Identity (IAM/Entra) -> Role -> Permission -> RESOURCE`

