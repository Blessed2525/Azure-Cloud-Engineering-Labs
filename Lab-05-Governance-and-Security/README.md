# 🛡️ FROM INFRASTRUCTURE TO AZURE GOVERNANCE

**Lab 05 · Identity, access control and cost management**  
Justin Lanasa · December 20, 2026 · East US

I tested whether Azure would block a virtual machine outside my approved size list. Azure rejected `Standard_D2s_v4` during validation and identified `restrict-vm-sizes` as the reason.

[View the policy denial](screenshots/08-denial.png) · [Watch the Loom walkthrough](https://www.loom.com/share/60ed620379b14b139905d480c78ee803) · [Back to the portfolio](../README.md)

---

## 🧭 Project Navigation

- [The Mission](#mission)
- [Video Walkthrough](#video)
- [Architecture](#architecture)
- [Infrastructure Blueprint](#blueprint)
- [How I Built the Deployment](#build)
- [Engineering Challenges](#challenges)
- [Deployment Evidence](#evidence)
- [Security by Design](#security)
- [Final Results](#results)
- [Lessons Learned](#lessons)

---

<a id="mission"></a>
## 🎯 The Mission

In Lab 04, I used Terraform to build an Azure network. This time I focused on three decisions a team needs to make before letting developers use a shared environment.

| Question | My approach |
|---|---|
| Who can inspect the environment? | Give a junior developer Reader access to one resource group. |
| Which VM sizes can a developer deploy? | Allow two small B-series sizes and test a size outside that list. |
| How can I track spending? | Set a monthly budget for the same resource group. |

<a id="video"></a>
## 🎥 Video Walkthrough

[Watch my Lab 05 recording on Loom](https://www.loom.com/share/60ed620379b14b139905d480c78ee803)

The key moment is the VM validation failure. Opening **View error details** revealed the exact policy assignment behind it.

<a id="architecture"></a>
## 🏗️ Architecture

```mermaid
flowchart TD
    User["Microsoft Entra ID • junior developer"] -->|Reader| RG["rg-lab05-gov-justin • East US"]
    Policy["Azure Policy • restrict-vm-sizes"] -->|Applies to| RG
    RG -->|Costs tracked by| Budget["Cost Management • $50 monthly target"]
    Policy -->|Selected sizes| Allowed["Standard_B1s and Standard_B1ms"]
    Policy -->|Denied during validation| Test["Standard_D2s_v4"]
```

The Reader assignment and the VM policy are separate controls. I used the junior developer account for the storage test and my primary account for the VM test.

<a id="blueprint"></a>
## ⚙️ Infrastructure Blueprint

| Component | Configuration |
|---|---|
| Resource group | `rg-lab05-gov-justin` |
| Test user | `junior developer` in Microsoft Entra ID |
| Azure RBAC | Reader assigned directly at resource group scope |
| Policy assignment | `restrict-vm-sizes` |
| VM request | `vmnamelab05` using `Standard_D2s_v4` |
| Budget entries | `monthly-lab-budget` and `monthly-lab-budget2`, each $50 monthly |

<a id="build"></a>
## 🚀 How I Built the Deployment

### 1. Set the access boundary

I created the lab resource group and a separate test identity. In **Access control (IAM)**, I assigned Reader to the junior developer at the resource group level. This let me give the user visibility without granting subscription-wide access through that assignment.

### 2. Test the developer experience

I opened the storage account wizard as the junior developer. At **Review + create**, Azure flagged the Region field. I recorded that result separately because it did not establish whether Azure would reject a valid write request.

### 3. Test a VM outside the allowed list

I chose two small VM sizes to keep the lab focused on lightweight workloads. I then requested a D-series VM in the same group. The summary showed a validation failure. The details identified `RequestDisallowedByPolicy` and named my assignment.

### 4. Review spending controls

I opened **Cost Management → Budgets** for the group and found two monthly entries with the same $50 target. They track the same scope. The list alone does not show whether their notification settings differ.

<a id="challenges"></a>
## 🔧 Engineering Challenges

| Symptom | What I checked | What I learned |
|---|---|---|
| The test account initially failed to sign in | I checked that the account was enabled and copied its sign-in name from Entra ID. I later reached the portal as the test user. | The original cause remains unconfirmed. |
| Storage validation failed | I read the field named in the banner. | A Region error cannot establish an RBAC denial. |
| VM validation failed | I opened the detailed error and matched its policy name to the assignment. | This was the expected outcome of the VM test. |

<a id="evidence"></a>
## 📸 Deployment Evidence

### 1. Resource group

I verified the lab group and its East US location.

![Resource group](screenshots/01-group.png)

### 2. Test identity

The directory lists junior developer as a member.

![Test identity](screenshots/02-user.png)

### 3. Reader assignment

The confirmation names the user, role and resource group.

![Reader assignment](screenshots/03-reader.png)

### 4. Storage account test

The portal flags Region on the Basics tab. This leaves the authorization test open.

![Storage account test](screenshots/04-region.png)

### 5. VM size selection during practice

I selected Standard_B1s and Standard_B1ms in the policy parameters.

![VM size selection during practice](screenshots/05-sizes.png)

### 6. Policy scope

The assignment applies to the lab resource group.

![Policy scope](screenshots/06-scope.png)

### 7. Unapproved VM size

The review screen shows Standard_D2s_v4 and failed validation.

![Unapproved VM size](screenshots/07-vm.png)

### 8. Policy enforcement

The error names both the VM and the policy that blocked it.

![Policy enforcement](screenshots/08-denial.png)

### 9. Monthly cost monitoring

Both budget entries show $50 for the same scope.

![Monthly cost monitoring](screenshots/09-budgets.png)

<a id="security"></a>
## 🔐 Security by Design

I used a direct role assignment for a single lab identity. For a team, I would assign Reader to an Entra security group and manage membership as developers join or leave. I would also review inherited permissions before concluding that a user has read-only access.

<a id="results"></a>
## ✅ Final Results

| Check | Result |
|---|---|
| Reader assignment | Confirmed at resource group scope |
| Storage write denial | Inconclusive because Region validation failed |
| Unapproved VM size | Blocked by the named policy |
| Approved VM size | Validation still to be documented |
| Monthly budgets | Two $50 entries visible. Alert delivery unverified. |

<a id="lessons"></a>
## 💡 Lessons Learned

Two red validation banners gave me very different answers. The storage message told me which input to revisit. The VM error told me exactly which rule Azure enforced. In future tests, I’ll capture the detailed error and compare it with a valid request that changes only the setting under test.

[Return to my Azure portfolio](../README.md)
