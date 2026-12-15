# ☁️ FROM VIRTUAL MACHINES TO MANAGED SERVICES

### PROJECT 03 | Azure Cloud Engineering Portfolio

**Infrastructure Modernization & Secure Secret Management**

**Microsoft Azure | SQL Database | Key Vault**

**Deployment Status:** Completed  
**Architecture:** IaaS + PaaS  

**Engineered by Justin Lanasa**

---

## 🧭 Project Navigation

- [The Mission](#-the-mission)
- [Video Walkthrough](#-video-walkthrough)
- [Architecture](#-architecture)
- [Infrastructure Blueprint](#-infrastructure-blueprint)
- [From Build to Deployment](#-from-build-to-deployment)
- [Engineering Challenges](#-engineering-challenges)
- [Deployment Evidence](#-deployment-evidence)
- [Security by Design](#-security-by-design)
- [Final Results](#-final-results)
- [Lessons Learned](#-lessons-learned)

---

## 🎯 The Mission

How can a cloud engineer replace a self-managed database server with a managed service while improving the way application credentials are protected?

Building on my Lab 02 two-tier Azure infrastructure, I modernized the database layer by decommissioning the database virtual machine and deploying Azure SQL Database.

I retained the Linux web-tier VM and configured its system-assigned managed identity. Azure Key Vault was introduced as a centralized location for the SQL credential, with role-based access control (RBAC) defining the permissions of the web VM. Azure Monitor was used to observe database utilization.

This project demonstrates the transition from infrastructure management to managed cloud services without assuming that a complete application or data migration was performed.

### Project at a Glance

| Category | Details |
| --- | --- |
| Cloud platform | Microsoft Azure |
| Architecture | Combined IaaS and PaaS |
| Compute | Existing Linux web VM |
| Database | Azure SQL Database |
| Secrets management | Azure Key Vault |
| Identity | System-assigned managed identity |
| Authorization | Azure RBAC |
| Observability | Azure Monitor |

---

## 🎬 Video Walkthrough

**[Watch the Lab 03 Loom Walkthrough](https://www.loom.com/share/31d2acb1c43a41d181cae044b7d785c7)**

In this recording, I walk through the Lab 03 infrastructure modernization and security configuration using the Azure Portal.

---

## 🏗️ Architecture

### Before modernization — Lab 02

```mermaid
flowchart LR
    subgraph RG["Lab 02 Azure resource group"]
      subgraph VNET["Virtual network: vnet-lab02"]
        WEB["Web subnet<br/>vm-web-01"]
        DB["Database subnet<br/>vm-db-01"]
        WEB -->|"Private connectivity"| DB
      end
    end
    style WEB fill:#e7f1ff,stroke:#0078d4,color:#16324f
    style DB fill:#e7f1ff,stroke:#0078d4,color:#16324f
```

### After modernization — Lab 03 (practice architecture)

```mermaid
flowchart LR
    subgraph OLD["Lab 02 resource group · East US"]
      subgraph VNET["Existing virtual network"]
        WEB["vm-web-01<br/>System-assigned identity"]
      end
    end

    subgraph NEW["Lab 03 resource group · Central US"]
        KV["Azure Key Vault<br/>SqlAdminPassword"]
        SQL["Azure SQL Database<br/>sqldb-app"]
    end

    WEB -.->|"Intended secret retrieval<br/>Key Vault Secrets User"| KV
    WEB -.->|"Intended SQL connection<br/>SQL authentication"| SQL
    SQL -->|"Platform metrics"| MON["Azure Monitor"]
    ADMIN["Engineer"] -->|"Vault administration"| KV

    style WEB fill:#e7f1ff,stroke:#0078d4,color:#16324f
    style KV fill:#f2e8fb,stroke:#6b46a1,color:#2f1747
    style SQL fill:#e7f1ff,stroke:#0078d4,color:#16324f
    style MON fill:#e6f4ea,stroke:#24864b,color:#14532d
```

**Diagram note:** Dashed connections represent the intended application access paths that were configured for the lab, not independently verified application traffic. Azure SQL and Key Vault are separate managed resources, not VMs inside the database subnet. The original web VM remains in its Lab 02 resource group.

### Engineering insight

- **IaaS:** The web VM remains a customer-managed compute resource.
- **PaaS:** Azure SQL Database replaces the self-managed database infrastructure.
- **Authentication:** Managed identity establishes the web VM's identity to Key Vault.
- **Authorization:** The Key Vault Secrets User role limits the VM's access to secret retrieval.
- **Monitoring:** Azure Monitor provides visibility into database resource utilization.

---

## ⚙️ Infrastructure Blueprint

### Resource configuration observed in my practice deployment

| Component | Configuration |
| --- | --- |
| Existing resource group | `rg-lab02-justinl` |
| Web VM | `vm-web-01` |
| Existing VNet | `vnet-lab02` |
| Web VM region | East US |
| New resource group | `rg-lab03-justinl` |
| SQL logical server | `sql-server-justinl` |
| SQL database | `sqldb-app` |
| SQL region | Central US |
| Practice database tier | Basic, 5 DTUs, 2 GB maximum data size |
| Practice estimated database cost | $4.90/month shown during setup |
| SQL authentication | SQL authentication |
| Key Vault | `kv-lab03-justinl` |
| Key Vault tier | Standard |
| Key Vault permission model | Azure RBAC |
| Secret name | `SqlAdminPassword` |
| VM access role | Key Vault Secrets User |
| Practice monitor metric | DTU percentage, Max aggregation |
| Recorded monitor metric | CPU percentage |

The practice deployment settings are documented separately from the recorded deployment. The recording used CPU percentage because DTU percentage was not available. The final recording resource names and exact database tier have not yet been confirmed from screenshots.

### Engineering decisions

| Decision | Purpose |
| --- | --- |
| Retain the web VM | Preserve the existing web-tier infrastructure |
| Replace database VM | Reduce database platform maintenance |
| Use a managed identity | Avoid managing a separate application credential for vault authentication |
| Use Azure RBAC | Scope and audit permissions |
| Assign a secret-reader role | Follow the principle of least privilege |
| Monitor database capacity | Introduce operational visibility |
| Select an appropriate lab tier | Balance workload requirements and cost |

---

## 🚀 From Build to Deployment

### Phase 01 — Decommission the old database infrastructure

Removed the previous database VM, its operating system disk, and its network interface during the practice lab. Retained the existing web VM and virtual network. At the start of the recording, I accounted for the database VM already being absent.

### Phase 02 — Deploy Azure SQL Database

Created a SQL logical server and database in a separate Lab 03 resource group. Used SQL authentication for the exercise and chose an available deployment region.

During practice, I selected the Basic DTU-based tier and locally redundant backup storage for a small learning environment. The lab uses public endpoint connectivity for the exercise; this is not a private-network production deployment.

### Phase 03 — Deploy Azure Key Vault

Created a Standard-tier Key Vault using the Azure RBAC permission model. Assigned the Key Vault Administrator role to my own account at the vault scope to manage secrets for this exercise.

### Phase 04 — Store the SQL credential

Created an enabled secret named `SqlAdminPassword`. The secret value is never shown in the documentation or repository.

### Phase 05 — Configure managed identity and access

Enabled the system-assigned managed identity on the retained web VM and assigned it the Key Vault Secrets User role at the vault scope. This separates authentication from authorization and avoids granting the VM full administrative control over the vault.

### Phase 06 — Observe the database with Azure Monitor

Opened the database's Metrics page and configured a utilization chart. During practice, the DTU percentage chart showed 0% utilization, which was consistent with an idle database.

During my recorded redeployment, DTU percentage was unavailable in the Metrics picker, so I selected CPU percentage instead. Both charts demonstrate resource monitoring, although they measure different aspects of utilization. The exact recorded pricing tier still needs to be verified.

---

## 🧩 Engineering Challenges

### Incident 001 | Region unavailable

**Problem:** My subscription did not allow SQL server creation in East US.

**Investigation:** Reviewed the deployment-region validation error in the Azure Portal.

**Resolution:** Selected Central US for the SQL server and database.

**Result:** Azure SQL Database deployed successfully during practice.

**Engineering takeaway:** Resource availability can vary by subscription and region. Review deployment errors and supported alternatives rather than assuming the service is unavailable everywhere.

### Incident 002 | Monitoring metric selection

**Problem:** DTU percentage was not visible when I reached the Metrics page during the recorded deployment.

**Resolution:** Selected CPU percentage for the recorded Azure Monitor demonstration, following the alternative metric in the lab guide.

**Result:** Completed the recording using CPU percentage rather than DTU percentage. The recorded purchasing model has not yet been confirmed.

**Lesson:** DTU and vCore databases use different capacity models. Verify the selected tier and choose an appropriate utilization metric before interpreting the chart.

---

## 📸 Deployment Evidence

The following evidence is intended for the `images/` directory. Screenshots from the final recording will be added after they are reviewed and redacted.

| Order | Evidence | Suggested file name |
| --- | --- | --- |
| 01 | Remaining Lab 02 infrastructure | `01-lab02-infrastructure.png` |
| 02 | SQL Database deployment or Online overview | `02-sql-database.png` |
| 03 | Key Vault overview | `03-key-vault.png` |
| 04 | Key Vault Administrator assignment | `04-key-vault-admin-rbac.png` |
| 05 | Enabled secret (name and status only) | `05-sql-secret.png` |
| 06 | VM system-assigned managed identity | `06-managed-identity.png` |
| 07 | Key Vault Secrets User assignment | `07-vm-rbac.png` |
| 08 | Azure Monitor utilization chart | `08-azure-monitor-metrics.png` |

Do not publish passwords, secret values, private SSH keys, personal public IPs, or unnecessary identity and subscription identifiers.

<!--
After uploading and verifying the actual screenshots and extensions, replace the evidence table or add:

### 01 | Remaining Lab 02 Infrastructure
![Lab 02 infrastructure](images/01-lab02-infrastructure.png)

### 02 | SQL Database Deployment
![SQL database](images/02-sql-database.png)

### 03 | Key Vault Deployment
![Key Vault](images/03-key-vault.png)

### 04 | Administrator Role Assignment
![Administrator role](images/04-key-vault-admin-rbac.png)

### 05 | SQL Password Secret
![Enabled SQL secret](images/05-sql-secret.png)

### 06 | Managed Identity
![Managed identity](images/06-managed-identity.png)

### 07 | VM Key Vault Access
![VM role assignment](images/07-vm-rbac.png)

### 08 | Azure Monitor
![Database metrics](images/08-azure-monitor-metrics.png)
-->

---

## 🛡️ Security by Design

- Keep real credential values out of application files, recordings and public repositories.
- Use managed identities to authenticate Azure resources to compatible services.
- Assign the web VM the Key Vault Secrets User role, rather than administrative permissions.
- Scope role assignments to the resource that requires access.
- Evaluate private endpoints and more restrictive network access for a production deployment.
- Consider identity-based database authentication, a dedicated least-privileged application account, secret rotation and monitoring in a production implementation.

The public connectivity and administrator credential choices are meant to satisfy this training lab. They should not be interpreted as a complete production security architecture.

---

## ✅ Final Results

| Validation | Result |
| --- | --- |
| Original database VM | Decommissioned during practice |
| Azure SQL Database | Deployed; Online verified during practice |
| Key Vault | Created |
| SQL password secret | Created |
| Web VM managed identity | Enabled |
| Key Vault Secrets User role | Assigned |
| Azure Monitor | DTU percentage during practice; CPU percentage during recording |
| Live video | Recorded and shared |
| Screenshot evidence | Pending upload |

**Validation scope:** The lab demonstrates resource deployment, identity and permission configuration, and monitoring. Actual retrieval of the secret by the VM, database-engine connectivity and application functionality were not independently tested.

---

## 🧠 Lessons Learned

This project helped me understand why cloud modernization is more than simply replacing a virtual machine. Managed services reduce infrastructure management responsibilities, but engineers still need to configure identities, permissions, networking, monitoring and costs carefully.

### Skills practiced

- Azure PaaS database deployment
- Azure Key Vault and secrets management
- System-assigned managed identities
- Azure role-based access control
- Least-privilege design
- Cloud monitoring and observability
- Region and resource-availability troubleshooting
- Cost-conscious infrastructure decisions
- Technical communication and documentation

### Next steps

- Validate managed identity secret retrieval without printing the secret.
- Test authorized SQL connectivity end to end.
- Explore private endpoints, database-native identity authentication and automated deployment.
- Review Lab 04 prerequisites before cleaning up resources, retaining only what is necessary.

---

**Justin Lanasa | Azure Cloud Engineering Portfolio**

[Lab 01 — Static Website](../Lab-01-Static-Website/) · [Lab 02 — Two-Tier Infrastructure](../Lab-02-Secure-Two-Tier-Web-Application/)

