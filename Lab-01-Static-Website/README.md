<p align="center">
  <img src="images/From%20Local%20to%20Cloud_%20Azure%20Architecture.png" alt="From Local to Cloud - Azure Architecture" width="100%">
</p>
<div align="center">

# ☁️ FROM LOCAL TO CLOUD

### PROJECT 01 | Azure Cloud Engineering Portfolio

**Serverless Static Website Deployment**

![Azure](https://img.shields.io/badge/Microsoft_Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![HTML](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white)

![Deployment](https://img.shields.io/badge/Deployment-Successful-2EA44F)
![Architecture](https://img.shields.io/badge/Architecture-Serverless-blue)

**Engineered by Justin Lanasa**

December 7, 2026

</div>

---

<div align="center">

| Virtual Machines | Challenges Resolved | Successful Deployment |
|:---:|:---:|:---:|
| **0** | **2** | **1** |

</div>

---

## 🧭 Project Navigation

- [The Mission](#-the-mission)
- [Video Walkthrough](#-video-walkthrough)
- [Behind the Architecture](#-behind-the-architecture)
- [Infrastructure Blueprint](#-infrastructure-blueprint)
- [From Build to Deployment](#-from-build-to-deployment)
- [Engineering Challenges](#-engineering-challenges)
- [Deployment Evidence](#-deployment-evidence)
- [Beyond the Lab](#-beyond-the-lab)

---

## 🎯 The Mission

How can a business host a website in the cloud
without managing a traditional web server?

For my first Azure Cloud Engineering project,
I deployed a static website using Azure Blob
Storage.

Instead of provisioning a virtual machine,
installing a web server, and maintaining an
operating system, I used Azure's native static
website hosting capabilities.

> The goal was to build a simple, functional,
> cost-conscious cloud hosting solution while
> developing real-world troubleshooting skills.

### Project at a Glance

| Category | Details |
|---|---|
| Cloud Platform | Microsoft Azure |
| Hosting Model | Serverless |
| Primary Service | Azure Blob Storage |
| Deployment Method | Manual upload |
| Region | East US |
| Project Status | Successfully deployed |

---

## 🎬 Video Walkthrough


<p align="center">
  <a href="https://www.loom.com/share/d858a084e6254397b37fb018a784d9c7">
    <img src="https://img.shields.io/badge/Watch%20Project%20Walkthrough-Loom-625DF5?style=for-the-badge&logo=loom&logoColor=white" alt="Watch Project Walkthrough">
  </a>
</p>

In this video, I demonstrate the complete Azure static website deployment process, including:

- Azure resource provisioning
- Storage account configuration
- Static website hosting
- HTML file deployment
- Engineering challenges and troubleshooting
- Successful deployment validation

The walkthrough demonstrates my hands-on experience with Microsoft Azure and my approach to cloud infrastructure deployment and problem-solving.

## 🏗️ Behind the Architecture

```mermaid
flowchart LR

    U["🌐 Website Visitor"]
    D["💻 Developer"]

    subgraph AZ["MICROSOFT AZURE"]
        subgraph RG["Resource Group"]
            subgraph SA["Azure Storage Account"]
                E["Static Website Endpoint"]
                B["$web Container"]
                F["index.html"]

                E --> B
                B --> F
            end
        end
    end

    U -->|HTTPS| E
    D -.->|Azure Portal Upload| B

    style AZ fill:#eaf5ff,stroke:#0078d4,color:#16324f
    style RG fill:#f8fafc,stroke:#64748b,color:#16324f
    style SA fill:#dbeafe,stroke:#0078d4,color:#16324f
    style E fill:#0078d4,stroke:#005a9e,color:#ffffff
    style B fill:#ffffff,stroke:#0078d4,color:#16324f
    style F fill:#ffffff,stroke:#0078d4,color:#16324f
```

### How It Works

| Step | Component | Responsibility |
|---|---|---|
| 01 | Website Visitor | Requests the website |
| 02 | Static Website Endpoint | Receives the HTTPS request |
| 03 | Azure Blob Storage | Hosts the website content |
| 04 | $web Container | Stores public website files |
| 05 | index.html | Provides the website content |

### Design Insight

The architecture does not require a dedicated
compute layer. Azure Storage serves the website
files directly to the browser.

This reduces infrastructure complexity and
eliminates the need to maintain a traditional
web server.

---

## ⚙️ Infrastructure Blueprint

### Azure Resource Inventory

| Resource | Configuration |
|---|---|
| Resource Group | `rg-lab01-justinlanasa` |
| Storage Account | `stlab01justinlanasa` |
| Region | East US |
| Performance Tier | Standard |
| Redundancy | LRS |
| Primary Service | Azure Blob Storage |
| Workload | General Purpose |
| Website Container | `$web` |
| Default Document | `index.html` |

### Engineering Decisions

| Decision | Why I Selected It |
|---|---|
| Standard Performance | Appropriate for a lightweight website |
| LRS | Cost-conscious redundancy for a lab |
| Static Website Hosting | No dedicated server management |
| Resource Group | Centralized resource organization |
| Manual Deployment | Develop foundational Azure skills |

### Technology Stack

- Microsoft Azure
- Azure Resource Groups
- Azure Blob Storage
- Azure Portal
- Visual Studio Code
- HTML and CSS
- GitHub

---

## 🚀 From Build to Deployment

### Phase 01 — Establish the Foundation

Created a Resource Group in Microsoft Azure
to organize the infrastructure and simplify
resource lifecycle management.

### Phase 02 — Provision Cloud Storage

Created a Storage Account using Standard
performance and Locally Redundant Storage
in the East US region.

### Phase 03 — Configure Website Hosting

Enabled static website hosting within the
Storage Account.

Configured `index.html` as the default
document and identified the primary website
endpoint.

### Phase 04 — Deploy the Website

Created the website using Visual Studio Code.

Uploaded the HTML file into the automatically
created `$web` container.

### Phase 05 — Validate the Solution

Accessed the static website endpoint through
a web browser and verified that the expected
website content was displayed.

---

## 🧩 Engineering Challenges

Cloud engineering is not just about deploying
resources. It is also about understanding why
something fails and how to resolve it.

### Incident 001 | Access Denied

![Status](https://img.shields.io/badge/Status-Resolved-brightgreen)

**Error:** `PublicAccessNotPermitted`

**What happened?**

I received a public access error when attempting
to access the website through the Blob Storage
endpoint.

**Root cause**

I was accessing the incorrect Azure endpoint.

**How I resolved it**

I located the correct static website primary
endpoint and accessed the website without
weakening the storage account security settings.

**Engineering takeaway**

Different Azure service endpoints have different
purposes and access behaviors. Understanding
these differences is essential when diagnosing
connectivity issues.

---

### Incident 002 | The Empty Website

![Status](https://img.shields.io/badge/Status-Resolved-brightgreen)

**Error:** Website loaded with a blank page.

**What happened?**

After accessing the correct website endpoint,
the browser displayed no content.

**Root cause**

The uploaded `index.html` file contained
zero bytes.

**How I resolved it**

1. Returned to Visual Studio Code.
2. Saved the HTML file correctly.
3. Uploaded the corrected file.
4. Overwrote the existing file.
5. Refreshed the browser.

**Engineering takeaway**

Always validate application files before
assuming an issue exists within the cloud
infrastructure.

---

## 📸 Deployment Evidence


### 01 | Initial Azure Deployment

![Initial Azure Deployment](images/01-initial-deployment.jpeg.jpeg)

### 02 | Storage Account Deployment

![Storage Account Deployment](images/02-storage-deployment.jpeg.jpeg)

### 03 | Storage Account Configuration

![Storage Account Overview](images/06-storage-account-overview.jpeg.png)

### 04 | Static Website Configuration

![Static Website Configuration](images/03-static-website-configuration.jpeg.jpeg)

### 05 | Azure Storage Containers

![$web Container](images/04-web-container.jpeg.jpeg)

### 06 | HTML File Verification

![HTML Blob Verification](images/07-html-blob-verification.jpeg.png)

### 07 | Successful Website Deployment

![Live Azure Website](images/05-successful-website.jpeg.jpeg)

**Deployment Result:** Successfully deployed and validated a static website using Azure Blob Storage without provisioning a virtual machine.

---


## 🟢 Final Deployment Results

The website successfully displayed:

> **Hello from the Cloud!**
>
> This site is hosted on Azure Blob Storage.
>
> Deployed by: Justin Lanasa

### Deployment Verification

- [x] Azure Resource Group created
- [x] Storage Account provisioned
- [x] Static website hosting enabled
- [x] HTML file uploaded
- [x] Public access issue resolved
- [x] Blank website issue resolved
- [x] Website functionality verified
- [ ] Deployment evidence uploaded
- [ ] Updated Loom video published
- [ ] Resource cleanup verified

---

## 🛡️ Security by Design

The `$web` container is intended to serve
public website content.

Sensitive files, credentials, and confidential
information should never be stored within
publicly accessible website content.

During troubleshooting, I resolved the
endpoint issue without unnecessarily
weakening storage security settings.

Additional security considerations include:

- HTTPS website access.
- Least-privilege resource management.
- Secure credential handling.
- Appropriate storage access configuration.

---

## 💰 Infrastructure Economics

Traditional website hosting may require
virtual machines, operating systems, web
server software, and ongoing maintenance.

Azure static website hosting removes much
of that management overhead.

| Traditional Hosting | My Azure Solution |
|---|---|
| Dedicated compute | No dedicated compute |
| Operating system maintenance | Azure-managed service |
| Web server configuration | Native static hosting |
| Server administration | Reduced management overhead |

Azure storage capacity, operations, and
data transfer can still generate charges.

---

## 🌎 Beyond the Lab

### Real-World Applications

This architecture could support:

- Small business websites
- Professional portfolios
- Marketing landing pages
- Product information websites
- Public documentation portals

### What I Would Build Next

| Enhancement | Business Value |
|---|---|
| GitHub Actions | Automated website deployments |
| Terraform or Bicep | Repeatable infrastructure |
| Custom Domain | Professional website address |
| Azure Monitoring | Operational visibility |
| Automated Testing | Improved deployment reliability |

These are proposed future enhancements,
not features implemented in this lab.

---

## 🧠 What This Project Taught Me

My first Azure deployment reinforced the
importance of understanding how cloud
services work together.

I developed practical experience in:

- Cloud resource provisioning
- Azure storage configuration
- Serverless architecture
- Technical troubleshooting
- Root cause analysis
- Security awareness
- Cost-conscious infrastructure design
- Deployment validation

The most valuable lesson was that successful
cloud engineering requires more than following
deployment instructions.

It requires understanding the infrastructure,
investigating problems, and validating results.

---

## 🧹 Resource Lifecycle Management

Cloud resources should be reviewed and removed
when they are no longer needed.

Deleting the associated Resource Group will
remove the resources contained within it.

**Cleanup Status:** Pending verification.

---

## 📚 Technical References

- [Azure Static Website Hosting](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-blob-static-website)
- [Azure Storage Redundancy](https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy)
- [Azure Resource Manager](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/overview)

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

**PROJECT 01 | FROM LOCAL TO CLOUD**

*Part of my Azure Cloud Engineering Portfolio.*

</div>
