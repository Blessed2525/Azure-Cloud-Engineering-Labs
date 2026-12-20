# ☁️ Azure Cloud Engineering Portfolio

### Justin Lanasa | Aspiring Azure Cloud Engineer

Hands-on Microsoft Azure cloud engineering projects focused on infrastructure, networking, security, modernization, automation, identity management, cloud governance, cost management, monitoring, and technical troubleshooting.

---

## About This Portfolio

This repository documents my practical experience through a structured Azure Cloud Engineering mentorship program.

Each project demonstrates hands-on implementation, architectural decisions, technical challenges, troubleshooting, and lessons learned.

Throughout this program, I have progressed from manually deploying Azure resources to automating infrastructure with Terraform and implementing cloud governance controls through Microsoft Entra ID, Azure RBAC, Azure Policy, and Azure Cost Management.

My focus is on understanding how cloud infrastructure is designed, deployed, secured, governed, monitored, and maintained in professional environments.

---

## 🚀 Cloud Engineering Projects

| Project | Technologies | Status |
|---|---|---|
| [Lab 01 – Static Website Deployment](./Lab-01-Static-Website/) | Azure Blob Storage, Static Website Hosting | ✅ Completed |
| [Lab 02 – Secure Two-Tier Web Application](./Lab-02-Secure-Two-Tier-Web-Application/) | Virtual Machines, VNets, Subnets, NSGs, SSH | ✅ Completed |
| [Lab 03 – PaaS Modernization & Secure Secrets](./Lab-03-PaaS-and-Secure-Secrets/) | Azure SQL, Key Vault, Managed Identity, RBAC, Azure Monitor | ✅ Completed |
| [Lab 04 – Infrastructure as Code with Terraform](./Lab-04-Terraform/) | Terraform, HCL, AzureRM, VNets, Subnets, NSGs | ✅ Completed |
| [Lab 05 – Azure Governance and Security](./Lab-05-Governance-and-Security/) | Microsoft Entra ID, Azure RBAC, Azure Policy, Cost Management | ✅ Documented |
| Lab 06 | Upcoming | ⏳ Pending |

---

## 🛠️ Technical Skills Developed

### Cloud Infrastructure

- Azure Resource Groups
- Azure Virtual Machines
- Azure Blob Storage
- Infrastructure as a Service (IaaS)
- Platform as a Service (PaaS)
- Cloud resource provisioning and lifecycle management
- Azure subscription and resource group scope

### Networking

- Azure Virtual Networks
- Subnets and network segmentation
- Network Security Groups
- Public and private IP addressing
- CIDR notation and address space configuration
- SSH connectivity
- Private network connectivity testing

### Identity and Access Management (IAM)

- Microsoft Entra ID (formerly Azure Active Directory)
- Cloud user creation and management
- Azure Role-Based Access Control (RBAC)
- Resource group-level role assignments
- Role definitions and permission scopes
- Reader, Contributor, and Owner role distinctions
- Authentication and authorization concepts
- Least-privilege access implementation
- User authentication troubleshooting
- Group-based access management principles

### Cloud Security

- Azure Key Vault
- System-assigned managed identities
- Secure credential management
- Least-privilege access principles
- Network security rule configuration
- Resource access restrictions
- Identity-based security controls

### Cloud Governance and Cost Management

- Azure Policy
- Policy definitions and assignments
- Resource group-level policy enforcement
- Virtual machine SKU restrictions
- Noncompliant deployment prevention
- Policy denial troubleshooting
- Azure Cost Management
- Monthly budget configuration
- Budget thresholds and notification concepts
- Cloud cost optimization principles
- Operating expenditure (OpEx) fundamentals

### Infrastructure as Code & Automation

- HashiCorp Terraform
- HashiCorp Configuration Language (HCL)
- Azure Resource Manager (AzureRM) provider
- Declarative infrastructure configuration
- Terraform initialization and provider installation
- Infrastructure execution plan review
- Terraform state management fundamentals
- Resource dependencies
- Incremental infrastructure deployment
- Automated resource provisioning and cleanup

### Database and Monitoring

- Azure SQL Database
- Azure Monitor
- DTU and CPU utilization metrics
- Database performance monitoring
- Modernization from self-managed infrastructure to managed services

### Troubleshooting and Validation

- SSH authentication troubleshooting
- Microsoft Entra ID sign-in troubleshooting
- Virtual machine size availability
- Network connectivity testing
- Network Security Group rule evaluation
- Azure deployment verification
- Terraform execution plan analysis
- Azure Policy enforcement validation
- Resource deployment error analysis
- Role assignment verification
- Resource cleanup verification

### Tools

- Azure Portal
- Azure CLI
- Azure Cloud Shell
- Microsoft Entra ID
- Azure Policy
- Azure Cost Management
- Terraform
- PowerShell
- Bash
- Linux
- Visual Studio Code
- GitHub
- Markdown
- Loom

---

## 📚 Project Documentation

My project documentation includes the following materials.

- Architecture diagrams
- Deployment procedures
- Infrastructure configuration files
- Terraform source code
- Identity and access configurations
- Cloud governance controls
- Deployment screenshots
- Engineering challenges and solutions
- Resource validation and verification
- Security considerations
- Cost management configurations
- Resource cleanup procedures
- Video walkthroughs
- Technical lessons learned

---

## 🎥 Featured Project Walkthroughs

### Lab 05 – Azure Governance and Security

Implemented identity management, resource access controls, deployment restrictions, and cost monitoring within a dedicated Azure resource group.

Created a junior developer identity through Microsoft Entra ID and assigned the Reader role at the resource group level to demonstrate the principle of least privilege.

Configured Azure Policy to restrict virtual machine sizes to approved B-series options and successfully demonstrated policy enforcement by attempting to deploy an unauthorized Standard_D2s_v4 virtual machine.

Azure returned the `RequestDisallowedByPolicy` error, confirming that the assigned governance policy prevented the noncompliant deployment.

Configured monthly $50 budgets through Azure Cost Management to practice cloud spending oversight.

**Key engineering concepts**

- Identity and access management
- Authentication and authorization
- Role-Based Access Control
- Principle of least privilege
- Azure Policy enforcement
- Preventive governance controls
- Cloud cost management

**Project resources**

- [View Project Documentation](./Lab-05-Governance-and-Security/)
- [View Deployment Screenshots](./Lab-05-Governance-and-Security/screenshots/)
- [View Policy Enforcement Evidence](./Lab-05-Governance-and-Security/screenshots/08-denial.png)
- [Watch Loom Video Walkthrough](https://www.loom.com/share/60ed620379b14b139905d480c78ee803)

---

### Lab 04 – Infrastructure as Code with Terraform

Deployed and managed Azure networking infrastructure using Terraform through Azure Cloud Shell.

The project demonstrates how to provision a resource group, virtual network, and subnet through code, introduce a Network Security Group without rebuilding existing resources, and remove all four managed resources using Terraform.

**Key engineering concepts**

- Infrastructure as Code
- Declarative infrastructure management
- Terraform state management
- Resource dependencies
- Incremental deployments
- Infrastructure lifecycle management

**Project resources**

- [View Project Documentation](./Lab-04-Terraform/)
- [View Terraform Configuration](./Lab-04-Terraform/main.tf)
- [View Architecture Diagram](./Lab-04-Terraform/architecture.png)
- [Watch Loom Video Walkthrough](https://www.loom.com/share/beb40730754f46eb899e97f385983c4f)

---

## 📈 Mentorship Progress

**5 of 6 hands-on projects documented (83%)**

- [x] Lab 01 – Static Website Deployment
- [x] Lab 02 – Secure Two-Tier Web Application
- [x] Lab 03 – PaaS Modernization & Secure Secrets
- [x] Lab 04 – Infrastructure as Code with Terraform
- [x] Lab 05 – Azure Governance and Security
- [ ] Lab 06

---

## 🧠 Cloud Engineering Learning Progression

| Project | Engineering Focus | Practical Application |
|---|---|---|
| Lab 01 | Cloud Fundamentals | Deploying and hosting a static website |
| Lab 02 | Networking and Compute | Building and securing a two-tier network |
| Lab 03 | Modernization and Security | Implementing managed services and secure access |
| Lab 04 | Infrastructure Automation | Provisioning and managing infrastructure through code |
| Lab 05 | Identity and Governance | Managing permissions, enforcing policies, and monitoring costs |
| Lab 06 | Upcoming | Pending |

---

## 🎯 Career Objective

My goal is to become an Azure Cloud Engineer capable of designing, deploying, securing, automating, governing, monitoring, and troubleshooting cloud infrastructure in enterprise environments.

I am particularly interested in developing expertise in the following areas.

- Azure cloud infrastructure
- Infrastructure as Code
- Cloud networking and security
- Identity and access management
- Cloud governance and compliance
- Infrastructure automation
- Cloud operations and troubleshooting
- Cost optimization

I am committed to continuous learning, practical implementation, and developing real-world cloud engineering skills through hands-on projects and technical problem-solving.

---

**Built and documented by Justin Lanasa**
