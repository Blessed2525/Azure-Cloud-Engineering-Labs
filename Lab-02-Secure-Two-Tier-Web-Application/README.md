
<div align="center">

# 🛡️ BUILDING BEYOND THE FIREWALL

### PROJECT 02 | Azure Cloud Engineering Portfolio

**Secure Two-Tier Cloud Infrastructure**

![Azure](https://img.shields.io/badge/Microsoft_Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white)

![Connectivity](https://img.shields.io/badge/Private_Connectivity-Verified-2EA44F)
![Architecture](https://img.shields.io/badge/Architecture-Two_Tier-blue)
![Security](https://img.shields.io/badge/Security-Network_Segmentation-blue)

**Engineered by Justin Lanasa**

December 2026

</div>

## 🧭 Project Navigation

- [The Mission](#-the-mission)
- [Video Walkthrough](#-video-walkthrough)
- [Behind the Architecture](#-behind-the-architecture)
- [Infrastructure Blueprint](#-infrastructure-blueprint)
- [From Build to Deployment](#-from-build-to-deployment)
- [Engineering Challenges](#-engineering-challenges)
- [Deployment Evidence](#-deployment-evidence)
- [Final Deployment Results](#-final-deployment-results)
- [Security by Design](#-security-by-design)
- [Beyond the Lab](#-beyond-the-lab)

---

## 🎯 The Mission

How can a business deploy cloud infrastructure
that separates public-facing services from
sensitive backend resources?

For my second Azure Cloud Engineering project,
I designed and deployed a two-tier infrastructure
using Microsoft Azure Virtual Machines.

The infrastructure consists of a public-facing
web tier and a private database tier, separated
into dedicated subnets within an Azure Virtual Network.

> The goal was to develop practical experience
> with cloud networking, network segmentation,
> secure access, infrastructure deployment,
> and technical troubleshooting.

This lab focuses on infrastructure connectivity
and security rather than installing a working
web application or database engine.

### Project at a Glance

| Category | Details |
|---|---|
| Cloud Platform | Microsoft Azure |
| Hosting Model | Infrastructure as a Service |
| Architecture | Two-Tier |
| Operating System | Ubuntu Server 24.04 LTS |
| Region | East US |
| Security | Network Security Groups |
| Authentication | SSH Public Key |
| Project Status | Successfully deployed and validated |

---

## 🎬 Video Walkthrough


<p align="center">
  <a href="https://www.loom.com/share/b8c73a6c012f47bfbfb2f7d4095a55ff">
    <img src="https://img.shields.io/badge/Watch%20Project%20Walkthrough-Loom-625DF5?style=for-the-badge&logo=loom&logoColor=white" alt="Watch Project Walkthrough">
  </a>
</p>


In this walkthrough, I will demonstrate:

- Azure Virtual Network creation
- IP addressing and subnet configuration
- Virtual Machine provisioning
- Public and private IP addressing
- SSH authentication
- Private network connectivity
- Network Security Group configuration
- Engineering challenges and troubleshooting
- Resource cleanup

---

## 🏗️ Behind the Architecture

```mermaid
flowchart TD

    U["🌐 Public Internet"]
    A["💻 Administrator"]

    subgraph AZ["MICROSOFT AZURE"]
        subgraph RG["Resource Group"]
            subgraph VN["Virtual Network - 10.0.0.0/16"]
                subgraph WEB["Web Subnet - 10.0.1.0/24"]
                    W["Web VM - 10.0.1.4"]
                end

                N["Database NSG"]

                subgraph DB["Private Subnet - 10.0.2.0/24"]
                    D["Database VM - 10.0.2.4"]
                end

                W -->|Private Traffic| N
                N --> D
            end
        end
    end

    U -.->|Public Web Access - HTTP| W
    A -->|SSH - Port 22| W

    style AZ fill:#eaf5ff,stroke:#0078d4,color:#16324f
    style RG fill:#f8fafc,stroke:#64748b,color:#16324f
    style VN fill:#dbeafe,stroke:#0078d4,color:#16324f
    style WEB fill:#e8f5e9,stroke:#2e7d32,color:#16324f
    style DB fill:#fff3e0,stroke:#ef6c00,color:#16324f
    style W fill:#0078d4,stroke:#005a9e,color:#ffffff
    style N fill:#ef6c00,stroke:#bf360c,color:#ffffff
    style D fill:#37474f,stroke:#263238,color:#ffffff
```

### How It Works

| Step | Component | Responsibility |
|---|---|---|
| 01 | Public Internet | Intended access to the web tier |
| 02 | Web Server | Represents the public-facing application tier |
| 03 | Virtual Network | Provides private network communication |
| 04 | Network Security Group | Controls permitted network traffic |
| 05 | Database Server | Represents the private backend tier |

### Design Insight

The database server does not have a public
IP address.

Instead, the web server communicates with
the database server using private IP addressing
within the Azure Virtual Network.

This reduces direct public exposure of
backend infrastructure.

---

## ⚙️ Infrastructure Blueprint

### Azure Resource Inventory

| Resource | Configuration |
|---|---|
| Resource Group | `rg-lab02-justinl` |
| Region | East US |
| Virtual Network | `vnet-lab02` |
| Address Space | `10.0.0.0/16` |
| Web Subnet | `snet-web` |
| Web Subnet Range | `10.0.1.0/24` |
| Database Subnet | `snet-db` |
| Database Subnet Range | `10.0.2.0/24` |
| Web Virtual Machine | `vm-web-01` |
| Web Private IP | `10.0.1.4` |
| Web Public IP | Enabled |
| Database Virtual Machine | `vm-db-01` |
| Database Private IP | `10.0.2.4` |
| Database Public IP | None |
| VM Size | Standard_D2s_v4 |
| Operating System | Ubuntu Server 24.04 LTS |
| Authentication | SSH Public Key |

### Engineering Decisions

| Decision | Why I Selected It |
|---|---|
| Separate Subnets | Network segmentation |
| Private Database Server | Reduce public exposure |
| SSH Key Authentication | Secure administrative access |
| Network Security Groups | Control network traffic |
| Ubuntu Linux | Develop Linux administration skills |
| Standard_D2s_v4 | Compatible VM size available during the lab |
| Resource Group | Simplify resource organization and cleanup |

### Technology Stack

- Microsoft Azure
- Azure Resource Groups
- Azure Virtual Networks
- Azure Virtual Machines
- Azure Network Security Groups
- Azure CLI
- Ubuntu Linux
- Windows PowerShell
- SSH
- GitHub

---

## 🚀 From Build to Deployment

### Phase 01 — Establish the Network Foundation

Created an Azure Resource Group and Virtual Network.

Configured the virtual network address space
as `10.0.0.0/16`.

Created two dedicated subnets:

- Web Subnet: `10.0.1.0/24`
- Database Subnet: `10.0.2.0/24`

This established the network foundation
for the two-tier infrastructure.

### Phase 02 — Deploy the Web Server

Provisioned an Ubuntu Virtual Machine named
`vm-web-01` within the web subnet.

Configured:

- Public IP address
- SSH public key authentication
- SSH port 22
- HTTP port 80

The web server serves as the public-facing
tier of the infrastructure.

### Phase 03 — Deploy the Database Server

Provisioned a second Ubuntu Virtual Machine
named `vm-db-01`.

Connected the database server to the same
Virtual Network using the dedicated database subnet.

No public IP address was assigned to the
database server.

### Phase 04 — Validate Private Connectivity

Established an SSH connection to the web server
from Windows PowerShell.

From inside the web server, executed:

```bash
ping -c 4 10.0.2.4
```

Successfully received responses from the
database server's private IP address.

This confirmed private network connectivity
between both virtual machines.

### Phase 05 — Configure Network Security

Accessed the Network Security Group associated
with the database server.

Created a custom inbound rule allowing
traffic from the web subnet.

| Setting | Configuration |
|---|---|
| Rule Name | Allow-Web-Subnet |
| Source | 10.0.1.0/24 |
| Source Ports | Any |
| Destination | Any |
| Destination Ports | Any |
| Protocol | Any |
| Priority | 100 |
| Action | Allow |

Additional deny rules are required to enforce
exclusive access from the web subnet because
Azure also provides default virtual network
allow rules.

---

## 🧩 Engineering Challenges

Cloud engineering requires more than
successfully deploying infrastructure.

It requires understanding problems,
identifying their causes, and implementing
appropriate solutions.

### Incident 001 | Virtual Machine Availability

![Status](https://img.shields.io/badge/Status-Resolved-brightgreen)

**Error:** Requested Virtual Machine size unavailable.

**What happened?**

The Virtual Machine size specified in the
original lab instructions was unavailable
under my Azure subscription configuration.

**Root cause**

Virtual Machine availability was affected by
subscription and regional SKU restrictions.

**How I resolved it**

1. Investigated available Virtual Machine sizes.
2. Reviewed subscription restrictions using Azure CLI.
3. Evaluated compatible alternatives.
4. Successfully deployed Standard_D2s_v4.

**Engineering takeaway**

Always verify regional availability,
subscription restrictions, compatibility,
and quota before provisioning infrastructure.

---

### Incident 002 | Connection Timed Out

![Status](https://img.shields.io/badge/Status-Resolved-brightgreen)

**Error:** `Connection timed out`

**What happened?**

I attempted to establish an SSH connection
to the database server from my local computer.

**Root cause**

The database server had a private IP address
that was not directly reachable from my
local network.

**How I resolved it**

Established an SSH connection to the public-facing
web server before testing connectivity to the
private database server.

**Engineering takeaway**

Understanding public and private IP addressing
is essential when troubleshooting cloud connectivity.

---

### Incident 003 | SSH Authentication Failure

![Status](https://img.shields.io/badge/Status-Resolved-brightgreen)

**Error:** `Permission denied (publickey)`

**What happened?**

The web server rejected my SSH authentication
attempt.

**Root cause**

I was using a private key file that did not
match the public key configured on the
Virtual Machine.

**How I resolved it**

1. Reviewed the downloaded PEM files.
2. Identified the correct SSH private key.
3. Updated the SSH connection command.
4. Successfully authenticated to the web server.

**Engineering takeaway**

SSH authentication requires the correct
matching key pair. Private keys must be
stored securely.

---

### Incident 004 | Private Network Connectivity Failure

![Status](https://img.shields.io/badge/Status-Resolved-brightgreen)

**Error:** Database server did not respond to ping.

**What happened?**

During the initial deployment, the web server
was assigned a private IP address outside
the intended web subnet.

**Root cause**

The initial network configuration did not
match the planned subnet addressing.

**How I resolved it**

Rebuilt the lab using the intended Virtual Network
and verified that both Virtual Machines were
connected to their correct subnets.

Executed another connectivity test and received
successful responses.

**Engineering takeaway**

Always validate actual network configurations
against the intended architecture.

---

### Incident 005 | Linux Command Syntax

![Status](https://img.shields.io/badge/Status-Resolved-brightgreen)

**Error:** `ping: invalid argument`

**What happened?**

I executed the ping command without specifying
the packet count after the `-c` option.

**How I resolved it**

Used the correct command:

```bash
ping -c 4 10.0.2.4
```

**Engineering takeaway**

Command syntax and parameters must be
validated when troubleshooting Linux systems.

---

## 📸 Deployment Evidence

### 01 | Virtual Network Deployment

![Virtual Network Deployment](images/01-virtual-network.jpeg)

### 02 | Web Server Deployment

![Web Server Deployment](images/web%20server.jpg)

### 03 | Private Database Server Deployment

![Database Server Deployment](images/03-database-server.jpeg)

### 04 | SSH Connectivity Troubleshooting

![SSH Connection Timeout](images/04-ssh-timeout.png)

Identified an incorrect public IP address
and corrected the SSH connection command.

### 05 | Successful SSH Authentication

![Successful SSH Connection](images/05-ssh-success.png)

### 06 | Private Network Connectivity

![Private Connectivity](images/06-private-connectivity.png)

Successfully transmitted and received four
packets with 0% packet loss.

### 07 | Network Security Group Configuration

![Database NSG Configuration](images/07-nsg-configuration.jpeg)

Configured AllowWebSubnet at priority 100
and DenyOtherInbound at priority 200.

### 08 | Final Connectivity Validation

![Final Connectivity Validation](images/08-final-validation.png)

**Deployment Result:** Successfully validated
private connectivity following the database
NSG configuration, with 0% packet loss.

---

### 01 | Virtual Network Configuration

<!-- Add images/01-virtual-network.png -->

### 02 | Web Server Deployment

<!-- Add images/02-web-server.png -->

### 03 | Private Database Server Deployment

<!-- Add images/03-database-server.png -->

### 04 | Successful SSH Authentication

<!-- Add images/04-ssh-connection.png -->

### 05 | Private Network Connectivity

<!-- Add images/05-private-connectivity.png -->

### 06 | Network Security Group Configuration

<!-- Add images/06-nsg-configuration.png -->

### 07 | Final Connectivity Validation

<!-- Add images/07-final-validation.png -->

### 08 | Azure Resource Cleanup

<!-- Add images/08-resource-cleanup.png -->

---

## 🟢 Final Deployment Results


## 🟢 Final Deployment Results

Successfully deployed and validated a two-tier
cloud infrastructure in Microsoft Azure.

### Connectivity Test Results

| Metric | Before NSG | After NSG |
|---|---|---|
| Packets Transmitted | 4 | 4 |
| Packets Received | 4 | 4 |
| Packet Loss | 0% | 0% |
| Average Latency | 1.374 ms | 1.301 ms |
| Connectivity | Successful | Successful |

### Deployment Verification

- [x] Azure Resource Group created
- [x] Virtual Network provisioned
- [x] Web and database subnets configured
- [x] Web Virtual Machine deployed
- [x] Private database Virtual Machine deployed
- [x] SSH authentication successful
- [x] Private connectivity verified
- [x] Custom NSG allow rule configured
- [x] Custom NSG deny rule configured
- [x] Connectivity verified after NSG configuration
- [x] Deployment evidence uploaded
- [x] Loom video walkthrough added
- [x] Unauthorized inbound connectivity independently tested
- [x] Resource cleanup completed

---


## 🛡️ Security by Design

Security was a central consideration
throughout this project.

Key security concepts included:

- Network segmentation
- Private IP addressing
- SSH public key authentication
- Reduced public exposure
- Network Security Groups
- Secure administrative access

The database server was deployed without
a public IP address to prevent direct
public-IP access.

### Additional Security Improvements

- Restrict web server SSH access to trusted IPs.
- Deny unauthorized inbound database traffic.
- Restrict database access to required service ports.
- Use Azure Bastion where appropriate.
- Implement monitoring and security alerts.

These are recommended improvements and
are not all implemented or independently
validated in this lab.

---

## 💰 Infrastructure Economics

Unlike my first project, which used
serverless static website hosting, this
project required dedicated compute resources.

| Project 01 | Project 02 |
|---|---|
| Serverless hosting | Virtual Machine infrastructure |
| Azure Blob Storage | Azure Virtual Machines |
| No dedicated compute | Two dedicated Virtual Machines |
| Reduced server management | Operating system administration |
| Static content hosting | Flexible application infrastructure |

Virtual Machines, managed disks, public IP
addresses, and network usage can generate costs.

Resource selection and lifecycle management
are essential to controlling cloud expenditure.

---

## 🌎 Beyond the Lab

### Real-World Applications

A developed version of this architecture
could support:

- E-commerce applications
- Business management systems
- Customer relationship management platforms
- Internal enterprise applications
- Database-driven websites

### What I Would Build Next

| Enhancement | Business Value |
|---|---|
| Azure Load Balancer | Traffic distribution |
| Azure Bastion | Secure administrative access |
| Azure Application Gateway | Application-layer traffic management |
| Azure SQL Database | Managed database services |
| Terraform or Bicep | Repeatable infrastructure deployment |
| Azure Monitor | Infrastructure visibility |
| Azure Key Vault | Secure secret management |

These are proposed future enhancements,
not features implemented in this lab.

---

## 🧠 What This Project Taught Me

My second Azure project reinforced the
importance of understanding how cloud
infrastructure components communicate.

I developed practical experience in:

- Azure infrastructure provisioning
- Virtual Network configuration
- IP addressing and subnetting
- Public and private networking
- Linux administration
- SSH authentication
- Network Security Groups
- Infrastructure troubleshooting
- Root cause analysis
- Cloud security fundamentals
- Cost-conscious infrastructure management

The most valuable lesson was that a successful
deployment does not automatically mean
the infrastructure is configured correctly.

Cloud engineers must verify connectivity,
security, and architecture before considering
a project complete.

---


## 🧹 Resource Lifecycle Management

Following successful deployment, connectivity
validation, and documentation, I deleted the
Azure Resource Group and its associated lab
resources to prevent unnecessary cloud costs.

### Cleanup Verification

- [x] Web Virtual Machine removed
- [x] Database Virtual Machine removed
- [x] Virtual Network and subnets removed
- [x] Network Security Groups removed
- [x] Associated lab resources removed
- [x] Resource cleanup completed

**Cleanup Status:** Completed.


---

## 📚 Technical References

- [Azure Virtual Networks](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-overview)
- [Azure Virtual Machines](https://learn.microsoft.com/en-us/azure/virtual-machines/overview)
- [Azure Network Security Groups](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)
- [SSH Access to Azure Linux VMs](https://learn.microsoft.com/en-us/azure/virtual-machines/linux-vm-connect)

---

<div align="center">

## 👨‍💻 Justin Lanasa

**Aspiring Cloud Engineer | Cybersecurity Student**

Building practical cloud solutions through
hands-on experience and continuous learning.

[![GitHub](https://img.shields.io/badge/GitHub-Blessed2525-181717?style=for-the-badge&logo=github)](https://github.com/Blessed2525)

---

### THE CLOUD ENGINEERING JOURNEY

*Learn. Build. Troubleshoot. Improve.*

**PROJECT 02 | BUILDING BEYOND THE FIREWALL**

</div>
