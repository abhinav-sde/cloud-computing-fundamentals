# Cloud Computing Fundamentals

Welcome to the Cloud Computing Fundamentals repository. This guide covers service models, compute, storage, networking, identity, containers, and AWS-to-Azure mapping used in SDE interviews.

## Table of Contents

### 1. Cloud Basics
- 1.1 [What is cloud computing?](#11-what-is-cloud-computing)
- 1.2 [IaaS vs PaaS vs SaaS](#12-iaas-vs-paas-vs-saas)
- 1.3 [Public, private, hybrid, and multi-cloud](#13-public-private-hybrid-and-multi-cloud)
- 1.4 [Regions, availability zones, and edge locations](#14-regions-availability-zones-and-edge-locations)

### 2. Compute
- 2.1 [Bare metal vs virtual machines](#21-bare-metal-vs-virtual-machines)
- 2.2 [What is a hypervisor?](#22-what-is-a-hypervisor)
- 2.3 [VMs vs containers](#23-vms-vs-containers)
- 2.4 [What is serverless?](#24-what-is-serverless)

### 3. Storage, Data & Messaging
- 3.1 [Object vs block vs file storage](#31-object-vs-block-vs-file-storage)
- 3.2 [Managed databases](#32-managed-databases)
- 3.3 [Queues vs pub/sub](#33-queues-vs-pubsub)

### 4. Networking & Security
- 4.1 [What is a VPC / VNet?](#41-what-is-a-vpc--vnet)
- 4.2 [What is IAM?](#42-what-is-iam)
- 4.3 [Shared responsibility model](#43-shared-responsibility-model)

### 5. Operations
- 5.1 [What is Infrastructure as Code?](#51-what-is-infrastructure-as-code)
- 5.2 [What is observability?](#52-what-is-observability)
- 5.3 [On-prem vs cloud](#53-on-prem-vs-cloud)
- 5.4 [AWS vs Azure mapping](#54-aws-vs-azure-mapping)

### 6. Study Tracks in This Repo
- 6.1 [Topic index](#61-topic-index)

---

## 1. Cloud Basics

### 1.1 What is cloud computing?
- On-demand delivery of compute, storage, networking, and managed services over the network.
- You rent capacity, pay for usage, and scale without buying hardware.

### 1.2 IaaS vs PaaS vs SaaS
- **IaaS**: you manage OS and apps. Provider manages hardware and virtualization. Example: EC2, Azure VM.
- **PaaS**: you manage code and data. Provider manages OS and runtime. Example: App Service, Elastic Beanstalk.
- **SaaS**: you use a finished application. Example: Microsoft 365, Gmail.

### 1.3 Public, private, hybrid, and multi-cloud
- **Public**: shared provider infrastructure.
- **Private**: dedicated environment.
- **Hybrid**: private plus public, often during migration.
- **Multi-cloud**: more than one public provider.

### 1.4 Regions, availability zones, and edge locations
- **Region**: geographic area with multiple isolated data centers.
- **Availability Zone**: independent facility inside a region for high availability.
- **Edge location**: nearby cache/PoP for low-latency content delivery.

[Back to Top](#table-of-contents)

---

## 2. Compute

### 2.1 Bare metal vs virtual machines
- Bare metal is a dedicated physical server.
- A VM is a virtualized slice of a host, faster to provision and easier to snapshot or migrate.

### 2.2 What is a hypervisor?
- Software that creates and runs virtual machines.
- Type 1 runs on hardware (Hyper-V, ESXi). Type 2 runs on a host OS (VirtualBox).

### 2.3 VMs vs containers
- VMs virtualize hardware and include a guest OS.
- Containers share the host kernel and package the app with its libraries.
- Containers start faster and pack denser. VMs isolate more strongly.

### 2.4 What is serverless?
- You deploy functions or managed services. The provider handles servers, scaling, and idle capacity.
- Strong fit for event-driven work. Watch cold starts, timeouts, and vendor-specific bindings.

[Back to Top](#table-of-contents)

---

## 3. Storage, Data & Messaging

### 3.1 Object vs block vs file storage
- **Object**: S3 / Blob Storage for unstructured files, accessed by key.
- **Block**: attached disks for VMs and databases.
- **File**: shared file systems such as EFS or Azure Files.

### 3.2 Managed databases
- Provider handles patching, backups, failover, and often scaling.
- Choose relational, document, key-value, or warehouse based on query pattern and consistency needs.

### 3.3 Queues vs pub/sub
- **Queue** (SQS, Azure Queue): one consumer processes each message.
- **Pub/Sub** (SNS, Event Grid, Service Bus topics): many subscribers receive the event.
- Messaging decouples producers from consumers and absorbs traffic spikes.

[Back to Top](#table-of-contents)

---

## 4. Networking & Security

### 4.1 What is a VPC / VNet?
- A private virtual network in the cloud.
- You define subnets, route tables, gateways, and security groups / NSGs.

### 4.2 What is IAM?
- Identity and Access Management controls who can do what on which resource.
- Prefer roles and least privilege over long-lived user keys.

### 4.3 Shared responsibility model
- Provider secures the cloud: hardware, facilities, hypervisor.
- Customer secures what they put in the cloud: identities, data, app config, and OS on IaaS.

[Back to Top](#table-of-contents)

---

## 5. Operations

### 5.1 What is Infrastructure as Code?
- Declare infrastructure in versioned files (Terraform, Bicep, CloudFormation).
- Repeatable environments, code review, and automated provisioning.

### 5.2 What is observability?
- **Logs**: discrete events.
- **Metrics**: numeric time series.
- **Traces**: request path across services.
- Together they support alerting, SLOs, and incident response.

### 5.3 On-prem vs cloud
- On-prem gives hardware control and can fit stable, regulated, or latency-local loads.
- Cloud gives elasticity, global reach, and managed operations. Hybrid is common during transition.

### 5.4 AWS vs Azure mapping
- EC2 → Azure VM
- S3 → Blob Storage
- RDS → Azure SQL
- DynamoDB → Cosmos DB
- Lambda → Azure Functions
- VPC → VNet
- IAM → Microsoft Entra ID
- EKS → AKS

[Back to Top](#table-of-contents)

---

## 6. Study Tracks in This Repo

### 6.1 Topic index
- [Basic Concepts](./Basic%20Concepts/)
- [Core Concepts](./Core%20Concepts/)
- [Comparison](./Comparison/)
- [Advanced Theory](./Advanced%20Theory/)

[Back to Top](#table-of-contents)

---

Personal Project by Abhinav Jha
