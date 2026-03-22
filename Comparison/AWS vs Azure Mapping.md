# AWS vs Azure Mapping

This table provides a 1:1 service mapping between AWS and Azure for major cloud categories.

| Category | AWS | Azure | Concept |
| :--- | :--- | :--- | :--- |
| **Compute** | Amazon EC2 | Azure VM | Virtual Machines |
| **Containers** | Amazon EKS | Azure AKS | Managed Kubernetes |
| **Compute (PaaS)** | Elastic Beanstalk | App Service | Managed App Platform |
| **Storage (Object)** | Amazon S3 | Azure Blob Storage | Files/Images/Media |
| **Storage (Disk)** | Amazon EBS | Managed Disks | Attached HDD/SSD |
| **Databases (SQL)** | Amazon RDS | Azure SQL DB | Managed SQL Server |
| **Databases (NoSQL)** | DynamoDB | Cosmos DB | Key-Value/Document |
| **Serverless** | AWS Lambda | Azure Functions | Event-driven code |
| **Networking** | Amazon VPC | Azure VNet | Private Virtual Network |
| **Identity** | AWS IAM | Microsoft Entra ID | Access Management |
| **Secrets** | AWS KMS / Secrets Mgr | Azure Key Vault | Key Management |
| **CDN** | CloudFront | Azure CDN | Content Delivery |

## Mental Model for .NET Developers
- **RDS** → **Azure SQL**
- **S3** → **Blob Storage**
- **Lambda** → **Azure Functions**
- **VPC** → **VNet**
- **EC2** → **Azure VM**
