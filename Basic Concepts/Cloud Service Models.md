# Cloud Service Models (IaaS, PaaS, SaaS)

Cloud computing is categorized by how much of the "Stack" you manage vs. how much the provider manages.

## 1. IaaS (Infrastructure as a Service)
You rent the raw ingredients: Virtual Machines, Storage, and Networking.
- **You Manage**: OS, Runtime, Data, and Applications.
- **Provider Manages**: Physical Hardware, Virtualization, and Data Center.
- **Analogy**: Renting an empty kitchen. You bring the ingredients and the chef.
- **Examples**: Amazon EC2, Azure Virtual Machines.

## 2. PaaS (Platform as a Service)
You provide only the code and data. The provider manages the server, OS, and scaling.
- **You Manage**: Application code and configuration.
- **Provider Manages**: OS, Middleware, Runtime, and everything below.
- **Analogy**: Ordering at a restaurant. You choose the dish, they cook and serve it.
- **Examples**: **Azure App Service**, AWS Elastic Beanstalk, Azure Functions.
- **Why it matters for .NET**: This is where most modern .NET development happens.

## 3. SaaS (Software as a Service)
A complete product delivered over the internet. You just use it.
- **You Manage**: Nothing but your own data/settings.
- **Provider Manages**: The entire stack.
- **Analogy**: Going to a buffet. Everything is ready, you just eat.
- **Examples**: Microsoft 365, Salesforce, Gmail.

---

## 4. The "Shared Responsibility" Matrix

| Layer | On-Prem | IaaS | PaaS | SaaS |
| :--- | :---: | :---: | :---: | :---: |
| **Data & Access** | USER | USER | USER | USER |
| **Applications** | USER | USER | USER | PROVIDER |
| **Runtime / OS** | USER | USER | PROVIDER | PROVIDER |
| **Virtualization** | USER | PROVIDER | PROVIDER | PROVIDER |
| **Compute / Storage** | USER | PROVIDER | PROVIDER | PROVIDER |
| **Networking** | USER | PROVIDER | PROVIDER | PROVIDER |

As you move from IaaS to SaaS, you trade **Control** for **Convenience**.
