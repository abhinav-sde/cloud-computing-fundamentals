# Storage: S3 vs Blob Storage

Object Storage is used for storing unstructured data like images, backups, and media files.

## 1. Service Mapping
- **AWS**: Amazon S3 (Simple Storage Service)
- **Azure**: Azure Blob Storage

## 2. Block Storage (The VM Hard Drive)
To run an OS or a Database, you need Block Storage.
- **AWS**: EBS (Elastic Block Store).
- **Azure**: Managed Disks.
- **Performance (IOPS)**: Input/Output Operations Per Second. 
    - **General Purpose SSD**: Good for most workloads.
    - **Provisioned IOPS**: You pay for a guaranteed speed (e.g., 50,000 IOPS) for high-traffic SQL databases.

## 3. Lifecycle Policies (Cost Optimization)
Data gets "colder" over time (older files are rarely accessed).
- **Frequent Access**: High performance, high cost.
- **Cool Storage**: Lower cost, slightly slower access.
- **Archive / Glacier**: Extremely cheap, but takes minutes/hours to retrieve a file.
- **Automation**: You can set a rule: "After 30 days, move files from S3 Standard to S3 Glacier."

## 4. Shared File Systems (EFS vs Azure Files)
If you have a 10-server IIS cluster and they all need to read the same shared folder:
- **AWS**: Amazon EFS (Elastic File System) - Linux/NFS. Amazon FSx for Windows - Windows/SMB.
- **Azure**: Azure Files (Native SMB support for Windows clusters).

## 5. Security and Durability
Object storage uses a flat structure. Every file is an "Object" with a unique URL.
- **99.999999999% Durability**: Your file is automatically replicated across multiple physical disks and data centers.
- **Access Control**: You can make a bucket private and only allow specific .NET API roles to read from it.

