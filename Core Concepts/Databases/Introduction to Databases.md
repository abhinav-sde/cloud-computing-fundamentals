# Introduction to Databases

For a .NET developer, the database is the most precious resource. It is the "Memory" of your business.

## 1. The Past: The Burden of the DBA
In the traditional workplace:
- **The Box**: You installed Windows Server, then SQL Server, then configured the "Instance."
- **Maintenance**: You had to manually patch Windows, update SQL Server versions, and hope it didn't break.
- **The Nightmares**: You had to set up complex **SQL Clusters** for failover. If the primary disk died, you prayed your manual backup script from last night worked.
- **Scaling**: If the database got too big, you had to buy a more powerful physical server and migrate the data (huge downtime).

## 2. The Cloud: Database-as-a-Service (DBaaS)
The cloud providers took away the "Installing" part.
- **Managed Instance**: You don't see the OS. You don't see the Virtual Machine. You just get an **Endpoint** (a URL like `mydb.database.azure.com`).
- **Automation by Default**:
    - **Backup**: Every 5 minutes, automatically.
    - **Patching**: Done automatically at 2 AM on a Sunday.
    - **High Availability**: One click to have a mirror copy in another city.

## 3. The Scale Shift: Vertical to Horizontal
- **Old World (Vertical)**: Buying a bigger CPU for your one SQL server.
- **Cloud World (Horizontal)**: Spinning up 5 "Read Replicas" to handle traffic spikes, then turning them off when done.

## 4. The API Mindset
In the cloud, you treat the database like a service you consume. You focus on **Schema, Queries, and Performance**, while the cloud provider focus on **Uptime, Power, and Disks**.

*Next Step: See the [Managed Database services (RDS/Azure SQL)](./Managed%20Databases.md)*
