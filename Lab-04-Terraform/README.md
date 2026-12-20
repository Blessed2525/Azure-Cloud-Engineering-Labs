# ☁️ FROM MANUAL DEPLOYMENT TO INFRASTRUCTURE AS CODE

### LAB 04 | Infrastructure as Code with Terraform

**Author:** Justin Lanasa  
**Program:** Azure Cloud Engineering Mentorship  
**Cloud Platform:** Microsoft Azure  
**Deployment Method:** Terraform  
**Environment:** Azure Cloud Shell (Bash)  
**Status:** ✅ Completed

---

## 📑 Project Navigation

- [The Mission](#-the-mission)
- [Video Walkthrough](#-video-walkthrough)
- [Architecture](#-architecture)
- [Infrastructure Blueprint](#-infrastructure-blueprint)
- [Terraform Configuration](#-terraform-configuration)
- [How I Built the Deployment](#-how-i-built-the-deployment)
- [Engineering Challenges](#-engineering-challenges)
- [Deployment Evidence](#-deployment-evidence)
- [Security by Design](#-security-by-design)
- [Final Results](#-final-results)
- [Lessons Learned](#-lessons-learned)

---

## 🎯 The Mission

In my previous projects, I provisioned and managed Azure infrastructure primarily through the Azure Portal.

The objective of this project was to transition into Infrastructure as Code (IaC) by using Terraform to define, deploy, modify, and remove Azure infrastructure through configuration files.

I deployed an Azure Resource Group, Virtual Network, and Subnet using Terraform. After successfully provisioning the initial environment, I introduced a Network Security Group to demonstrate how Terraform handles incremental infrastructure changes.

The project concluded with the controlled destruction of all four Terraform-managed resources and independent verification through the Azure Portal.

### Project Objectives

- Understand the fundamentals of Infrastructure as Code.
- Configure Terraform to communicate with Microsoft Azure.
- Write declarative infrastructure using HashiCorp Configuration Language (HCL).
- Initialize the Terraform working directory.
- Review execution plans before deployment.
- Provision Azure networking infrastructure.
- Understand Terraform state and resource dependencies.
- Modify an existing environment without rebuilding unchanged resources.
- Remove infrastructure through Terraform and verify cleanup.

### Project at a Glance

| Category | Details |
|---|---|
| Cloud Provider | Microsoft Azure |
| Infrastructure Tool | HashiCorp Terraform |
| Configuration Language | HCL |
| Execution Environment | Azure Cloud Shell |
| Command-Line Interface | Bash |
| Azure Provider | AzureRM v3.117.1 |
| Deployment Region | East US |
| Initial Resources Created | 3 |
| Additional Resources Created | 1 |
| Total Managed Resources | 4 |
| Resources Destroyed | 4 |
| Final Status | ✅ Successfully Completed |

---

## 🎥 Video Walkthrough

### Watch the Complete Terraform Deployment

[▶️ Watch Lab 04 – Infrastructure as Code with Terraform](https://www.loom.com/share/beb40730754f46eb899e97f385983c4f)

The recorded walkthrough documents my hands-on experience using Terraform to manage Azure infrastructure.

### Project Resources

- [Terraform Source Code](./main.tf)
- [Architecture Diagram](./architecture.png)
- [Deployment Screenshots](./screenshots/)
- [Terraform Git Ignore Configuration](./.gitignore)

---

## 🏗️ Architecture

### Azure Infrastructure Managed by Terraform

![Azure Terraform Architecture](./architecture.png)

### Architecture Overview

The environment was deployed in the East US region using Terraform and the AzureRM provider.

Terraform communicated with Azure to provision the infrastructure defined in the `main.tf` configuration file.

The architecture consisted of four managed resources.

- **Resource Group** — Provided a logical container for the deployed infrastructure.
- **Virtual Network** — Established the private network address space.
- **Subnet** — Created a smaller network segment within the Virtual Network.
- **Network Security Group** — Demonstrated incremental infrastructure deployment.

The Network Security Group was created as a separate resource during the second deployment. It was not associated with the subnet, and no custom security rules were configured during this lab.

### Resource Dependencies

Terraform determined the required deployment order through resource references within the configuration.

1. The Resource Group was created first.
2. The Virtual Network referenced the Resource Group.
3. The Subnet referenced the Virtual Network and Resource Group.
4. The Network Security Group was introduced during a separate deployment.

This demonstrated how Terraform manages infrastructure dependencies automatically.

---

## ⚙️ Infrastructure Blueprint

### Resource Configuration

| Resource | Configuration |
|---|---|
| Resource Group | `rg-lab04-tf-justin` |
| Location | East US |
| Virtual Network | `vnet-terraform` |
| VNet Address Space | `10.0.0.0/16` |
| Subnet | `snet-backend` |
| Subnet Address Prefix | `10.0.1.0/24` |
| Available Subnet IPs at Verification | 251 |
| Network Security Group | `nsg-web` |
| NSG Association | None |
| Custom NSG Rules | None |
| Terraform Configuration | `main.tf` |
| Terraform Provider | `hashicorp/azurerm` |
| Provider Version | `3.117.1` |
| State Backend | Local |
| Working Directory | `~/terraform-lab` |

### Network Addressing

| Network | CIDR | Total Addresses |
|---|---|---:|
| Virtual Network | `10.0.0.0/16` | 65,536 |
| Backend Subnet | `10.0.1.0/24` | 256 |

Azure reserves five addresses within an IPv4 subnet. The Azure Portal displayed 251 available IP addresses during verification.

### Technologies Utilized

| Technology | Purpose |
|---|---|
| Microsoft Azure | Cloud infrastructure platform |
| Terraform | Infrastructure provisioning and lifecycle management |
| HCL | Declarative infrastructure configuration |
| AzureRM | Terraform provider for Azure resources |
| Azure Cloud Shell | Browser-based execution environment |
| Bash | Command execution |
| Azure Portal | Independent deployment verification |
| GitHub | Source control and technical documentation |
| Loom | Technical demonstration and communication |

---

## 💻 Terraform Configuration

The infrastructure was defined using HashiCorp Configuration Language (HCL).

Terraform uses declarative configuration to describe the desired infrastructure and determine the actions required to reach that state.

### Provider Configuration

```hcl
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 3.0"
    }
  }
}

provider "azurerm" {
  features {}
}
```

The AzureRM provider enables Terraform to communicate with Microsoft Azure.

The version constraint allows compatible 3.x provider releases. Terraform installed version 3.117.1 during initialization.

### Resource Group

```hcl
resource "azurerm_resource_group" "rg" {
  name     = "rg-lab04-tf-justin"
  location = "East US"
}
```

### Virtual Network

```hcl
resource "azurerm_virtual_network" "vnet" {
  name                = "vnet-terraform"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
  address_space       = ["10.0.0.0/16"]
}
```

### Backend Subnet

```hcl
resource "azurerm_subnet" "subnet" {
  name                 = "snet-backend"
  resource_group_name  = azurerm_resource_group.rg.name
  virtual_network_name = azurerm_virtual_network.vnet.name
  address_prefixes     = ["10.0.1.0/24"]
}
```

### Network Security Group

```hcl
resource "azurerm_network_security_group" "nsg" {
  name                = "nsg-web"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
}
```

[View the complete Terraform configuration](./main.tf)

The published configuration reconstructs the final four-resource environment from the lab instructions and deployment screenshots.

To reproduce the original two-stage deployment, begin without the NSG resource block and add it after the initial deployment while retaining the same Terraform state.

---

## 🚀 How I Built the Deployment

### Phase 1 — Prepare the Environment

I opened Azure Cloud Shell using Bash and created a dedicated Terraform working directory.

```bash
mkdir terraform-lab
cd terraform-lab
```

I created the configuration file using the built-in code editor.

```bash
code main.tf
```

After saving the configuration, I verified the file contents.

```bash
cat main.tf
```

### Phase 2 — Initialize Terraform

```bash
terraform init
```

Terraform initialized the working directory and installed the AzureRM provider.

The initialization process also generated a dependency lock file to record the selected provider version.

**Result**

```text
Terraform has been successfully initialized!
```

### Phase 3 — Review the Execution Plan

```bash
terraform plan
```

I reviewed the proposed deployment before making changes to Azure.

The execution plan identified three resources for creation.

- Resource Group
- Virtual Network
- Subnet

**Result**

```text
Plan: 3 to add, 0 to change, 0 to destroy.
```

### Phase 4 — Deploy the Infrastructure

```bash
terraform apply
```

After reviewing the execution plan, I approved the deployment.

Terraform created the resources in dependency order.

**Result**

```text
Apply complete! Resources: 3 added, 0 changed, 0 destroyed.
```

I then verified the deployed Resource Group, Virtual Network, and Subnet through the Azure Portal.

### Phase 5 — Modify the Existing Environment

I updated the `main.tf` configuration to include a Network Security Group named `nsg-web`.

I reviewed the updated execution plan.

```bash
terraform plan
```

**Result**

```text
Plan: 1 to add, 0 to change, 0 to destroy.
```

Terraform recognized that the original three resources already existed and required no modifications.

I approved the incremental deployment.

```bash
terraform apply
```

**Result**

```text
Apply complete! Resources: 1 added, 0 changed, 0 destroyed.
```

This demonstrated Terraform's ability to introduce a new resource while preserving the existing infrastructure.

### Phase 6 — Resource Cleanup

After completing the deployment and verification, I initiated infrastructure removal.

```bash
terraform destroy
```

I reviewed the destruction plan before approving the operation.

```text
Plan: 0 to add, 0 to change, 4 to destroy.
```

Terraform removed all four managed resources.

**Final Result**

```text
Destroy complete! Resources: 4 destroyed.
```

I returned to the Azure Portal and confirmed that the lab Resource Group was no longer present.

---

## 🔧 Engineering Challenges

### Challenge 01 — Delayed Terraform Execution Plan

**Problem**

During an initial practice deployment, the `terraform plan` command appeared unresponsive for approximately two minutes.

The terminal displayed no immediate execution plan or error message.

**Investigation**

I interrupted the operation and performed additional checks to verify the configuration and Azure subscription context.

```bash
terraform validate
```

```bash
az account show
```

**Resolution**

The configuration validation and Azure account checks passed. A subsequent execution plan completed successfully.

The exact cause of the original delay was not established.

**Engineering Lesson**

I learned to investigate the configuration, authentication context, and command output before assuming a deployment has failed.

---

### Challenge 02 — Understanding Incremental Infrastructure Changes

**Problem**

After adding a fourth resource to the configuration, Terraform reported only one resource to create.

**Investigation**

I reviewed the execution plan and identified the proposed resource.

```text
azurerm_network_security_group.nsg
```

The original Resource Group, Virtual Network, and Subnet were already managed through Terraform and required no changes.

**Resolution**

I confirmed that the proposed change matched my intended deployment and approved the operation.

**Engineering Lesson**

Terraform determines the required changes by comparing the desired configuration with its state and refreshed information from the provider.

Reviewing the resource addresses and proposed actions is essential before approving an infrastructure change.

---

### Challenge 03 — Understanding Terraform State Persistence

**Problem**

Azure Cloud Shell indicated that my session was ephemeral, meaning local files would not persist beyond the session.

The Terraform configuration used the default local backend.

**Engineering Consideration**

Losing the local state file while resources remain deployed could prevent Terraform from correctly tracking those existing resources.

I completed the infrastructure cleanup and verified the results through Azure.

**Future Improvement**

For infrastructure that must persist across sessions or support multiple engineers, I would configure an Azure Storage remote backend with appropriate access controls and state locking.

---

## 📸 Deployment Evidence

The following screenshots document the infrastructure configuration, deployment, verification, modification, and cleanup process.

### 01 — Terraform Configuration

Defined the Azure provider, Resource Group, Virtual Network, and Subnet.

![Terraform Configuration](./screenshots/01-configuration.png)

---

### 02 — Terraform Initialization

Successfully initialized Terraform and installed the AzureRM provider.

![Terraform Initialization](./screenshots/02-init.png)

---

### 03 — Initial Terraform Execution Plan

Reviewed the three proposed Azure resources before deployment.

![Terraform Network Plan](./screenshots/03-network-plan.png)

---

### 04 — Successful Infrastructure Deployment

Terraform successfully provisioned the initial three resources.

![Terraform Network Apply](./screenshots/04-network-apply.png)

---

### 05 — Azure Resource Group Verification

Confirmed the Terraform-managed Resource Group in the Azure Portal.

![Azure Resource Group](./screenshots/05-resource-group.png)

---

### 06 — Virtual Network and Subnet Verification

Verified the backend subnet address prefix of `10.0.1.0/24`.

![Virtual Network and Subnet](./screenshots/06-subnet.png)

---

### 07 — Network Security Group Configuration

Extended the existing Terraform configuration by adding the Network Security Group resource block.

![NSG Configuration](./screenshots/07-nsg-code.png)

---

### 08 — Incremental Terraform Execution Plan

Confirmed that Terraform proposed adding only the new Network Security Group.

![NSG Terraform Plan](./screenshots/08-nsg-plan.png)

---

### 09 — Network Security Group Deployment

Successfully created the Network Security Group while leaving the existing three resources unchanged.

![NSG Terraform Apply](./screenshots/09-nsg-apply.png)

---

### 10 — Terraform Destruction Plan

Reviewed the four managed resources scheduled for removal.

![Terraform Destroy Plan](./screenshots/10-destroy-plan.png)

---

### 11 — Successful Infrastructure Destruction

Confirmed that Terraform destroyed all four managed resources.

![Terraform Destroy Result](./screenshots/11-destroy-result.png)

---

### 12 — Azure Cleanup Verification

Verified through the Azure Portal that the lab Resource Group had been removed.

![Azure Cleanup Verification](./screenshots/12-cleanup.png)

---

## 🔐 Security by Design

Infrastructure as Code introduces additional responsibilities involving configuration management, state protection, access control, and deployment review.

### Security Practices Demonstrated

- Reviewed Terraform execution plans before approving changes.
- Verified the proposed resources before deployment and destruction.
- Used a dedicated Resource Group for the lab environment.
- Kept Terraform state files outside the public repository.
- Added a `.gitignore` file to exclude local Terraform dependencies and sensitive file types.
- Removed the temporary infrastructure after completing the project.

### Terraform State Protection

Terraform state files can contain infrastructure identifiers, resource attributes, and sensitive information.

The following files should be protected and excluded from public source control.

| File or Directory | Purpose |
|---|---|
| `terraform.tfstate` | Current Terraform-managed resource information |
| `terraform.tfstate.backup` | Previous Terraform state |
| `.terraform/` | Local Terraform working directory |
| `terraform.tfvars` | Environment-specific variable values |
| `*.tfplan` | Saved execution plans that may contain sensitive data |

The Terraform dependency lock file, `.terraform.lock.hcl`, should generally be retained in version control to support consistent provider selection.

[View the project's .gitignore file](./.gitignore)

### Future Production Considerations

- Configure an Azure Storage remote backend.
- Implement least-privilege access to Terraform state.
- Use state locking to prevent conflicting operations.
- Associate Network Security Groups with the appropriate network resources.
- Define and test inbound and outbound security rules.
- Introduce automated Terraform validation through a CI/CD pipeline.
- Separate development, testing, and production environments.

These improvements were identified for future implementation and were outside the scope of this lab.

---

## ✅ Final Results

### Infrastructure Deployment Summary

| Operation | Added | Changed | Destroyed | Status |
|---|---:|---:|---:|---|
| Initial Deployment | 3 | 0 | 0 | ✅ Successful |
| Network Security Group Deployment | 1 | 0 | 0 | ✅ Successful |
| Infrastructure Cleanup | 0 | 0 | 4 | ✅ Successful |

### Project Validation

| Validation Check | Result |
|---|---|
| Terraform Initialization | ✅ Passed |
| AzureRM Provider Installation | ✅ Passed |
| Terraform Configuration Validation | ✅ Passed |
| Resource Group Deployment | ✅ Passed |
| Virtual Network Deployment | ✅ Passed |
| Subnet Deployment | ✅ Passed |
| Network Address Verification | ✅ Passed |
| Network Security Group Creation | ✅ Passed |
| Incremental Deployment | ✅ Passed |
| Existing Resources Preserved During Update | ✅ Passed |
| Terraform Destruction | ✅ Passed |
| Azure Portal Cleanup Verification | ✅ Passed |

All four Terraform-managed resources were successfully removed at the conclusion of the project.

---

## 💡 Lessons Learned

This project changed the way I approach cloud infrastructure deployment.

During my earlier projects, I manually configured resources through the Azure Portal. Terraform introduced a repeatable approach that allows infrastructure to be defined, reviewed, modified, and removed through code.

### Key Technical Takeaways

- Infrastructure as Code improves deployment consistency and repeatability.
- Terraform providers enable communication with cloud platforms.
- Resource references establish infrastructure dependencies.
- Terraform state maintains the relationship between configuration and deployed resources.
- Execution plans provide an opportunity to identify unintended changes before deployment.
- Incremental deployments allow existing infrastructure to remain unchanged when introducing new resources.
- Infrastructure cleanup is an important part of resource lifecycle management.
- Terraform state requires secure and persistent storage for long-term environments.

### Terraform Commands Reinforced

| Command | Purpose |
|---|---|
| `terraform init` | Initialize the working directory and install required providers |
| `terraform validate` | Check configuration syntax and internal consistency |
| `terraform plan` | Preview proposed infrastructure changes |
| `terraform apply` | Execute approved infrastructure changes |
| `terraform destroy` | Remove Terraform-managed infrastructure |

### Professional Development

The most valuable lesson from this project was understanding why an infrastructure change should be reviewed before it is approved.

Adding a Network Security Group demonstrated that Terraform could introduce a single resource while preserving the existing environment.

This experience strengthened my understanding of infrastructure automation, change management, troubleshooting, and responsible cloud resource management.

### Next Steps

- Practice Terraform input variables and outputs.
- Learn how to organize reusable Terraform modules.
- Configure remote state storage using Azure Storage.
- Explore automated infrastructure deployment using GitHub Actions.
- Continue developing Azure infrastructure automation skills.

---

## 📁 Project Files

| File | Description |
|---|---|
| [README.md](./README.md) | Complete project documentation |
| [main.tf](./main.tf) | Terraform infrastructure configuration |
| [architecture.png](./architecture.png) | Azure infrastructure architecture |
| [screenshots](./screenshots/) | Deployment and verification evidence |
| [.gitignore](./.gitignore) | Source control exclusion rules |

---

**Built and documented by Justin Lanasa**  
*Aspiring Azure Cloud Engineer*

[⬅️ Return to Azure Cloud Engineering Portfolio](../README.md)
