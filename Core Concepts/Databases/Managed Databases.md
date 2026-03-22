# Databases: SQL, NoSQL and Analytics

The cloud offers managed database services where the provider handles backups, patching, and scaling.

## 1. Relational Performance & Resiliency
For a .NET developer using SQL Server, these are the core architectural concepts for the cloud:

### High Availability (Multi-AZ)
- **What it is**: The provider maintains a "Standby" copy of your database in a DIFFERENT Availability Zone.
- **Failover**: If the primary data center loses power, the system automatically redirects your .NET app to the standby database. This happens in seconds.

### Read Replicas
- **Scale Reads**: If your app has thousands of users reading data, you can create a "Read Replica."
- **Logic**: Your .NET app sends `INSERT/UPDATE` to the Primary DB and `SELECT` queries to the Replica. This offloads the heavy lifting from the main database.

### Disaster Recovery (DR)
- **RPO (Recovery Point Objective)**: How much data can you afford to lose? (e.g., "We can lose up to 5 minutes of data").
- **RTO (Recovery Time Objective)**: How long can the system be down? (e.g., "We must be back online in 1 hour").
- **Backups**: Managed databases provide **Point-in-Time Recovery**, allowing you to restore your database to a specific second in the past.

---

## 2. Managed Service Mapping
- **Managed SQL**: Amazon RDS (Relational Database Service) vs Azure SQL Database.
- **NoSQL**: Amazon DynamoDB vs Azure Cosmos DB.
- **Data Warehouse**: Amazon Redshift vs Azure Synapse Analytics.

