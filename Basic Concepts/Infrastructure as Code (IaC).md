# Infrastructure as Code (IaC)

IaC is the practice of managing and provisioning infrastructure through machine-readable definition files, rather than physical hardware configuration or interactive configuration tools.

## 1. Why treat Infra as Code?
- **Speed**: You can replicate an entire data center environment in minutes.
- **Consistency**: No more "It works on Test but not on Prod" because someone forgot to check a checkbox in IIS.
- **Version Control**: You can track every change to your network/servers in **Git**. If a change breaks things, you can `git revert`.

## 2. Declarative vs Imperative
- **Imperative**: "Step 1: Create VM. Step 2: Install IIS. Step 3: Open Port 80." (Like a Bash script).
- **Declarative**: "I want a Windows VM with IIS and Port 80 open." The tool figures out how to make it happen. (This is the industry standard).

## 3. Major Tools
- **Terraform**: Cloud-agnostic (Works with AWS, Azure, GCP). Uses a language called HCL.
- **Azure Bicep / ARM**: Specific to Azure. Much more native and easier for Azure-only shops.
- **AWS CloudFormation**: Specific to AWS.

## 4. Immutable Infrastructure
In the old world, you updated servers (Long-lived servers).
In the modern IaC world, if you want a change, you **destroy the old server and create a new one** with the new configuration. This prevents "Configuration Drift."
