# Lab 04 — Updating an Azure network with Terraform

**Justin Lanasa** · East US · Azure Cloud Shell (Bash) · AzureRM 3.117.1

[Watch the Loom walkthrough](https://www.loom.com/share/beb40730754f46eb899e97f385983c4f) · [View the Terraform configuration](main.tf)

I deployed a virtual network and a backend subnet, then added a network security group (NSG). The second apply created **one resource** and left the first three unchanged. After testing, I destroyed all four resources and checked the Azure portal.

| Operation | Added | Changed | Destroyed | Evidence |
| --- | ---: | ---: | ---: | --- |
| Initial deployment | 3 | 0 | 0 | [Plan](screenshots/03-network-plan.png) · [Apply](screenshots/04-network-apply.png) |
| Add nsg-web | 1 | 0 | 0 | [Plan](screenshots/08-nsg-plan.png) · [Apply](screenshots/09-nsg-apply.png) |
| Cleanup | 0 | 0 | 4 | [Plan](screenshots/10-destroy-plan.png) · [Result](screenshots/11-destroy-result.png) |

## Network design

![Terraform manages a VNet and its backend subnet alongside a standalone network security group.](architecture.png)

The virtual network references the resource group by name and location. The subnet references the VNet, so Terraform can determine the creation order. I created the NSG separately. This exercise did not associate it with a subnet or test traffic filtering.

## 1. Provision and check the network

I reviewed the [initial configuration](screenshots/01-configuration.png) and [initialized the AzureRM provider](screenshots/02-init.png). After the initial apply, I found [rg-lab04-tf-justin in East US](screenshots/05-resource-group.png). In the VNet’s Subnets view, I verified that snet-backend used 10.0.1.0/24 within the 10.0.0.0/16 network. Azure showed 251 available addresses.

![Azure subnet details for snet-backend](screenshots/06-subnet.png)

## 2. Review the incremental change

I added the [NSG resource block](screenshots/07-nsg-code.png) to main.tf. Before approving the change, I checked both the resource address and the totals. Terraform proposed creating only `azurerm_network_security_group.nsg`.

![The proposed change creates only nsg-web](screenshots/08-nsg-plan.png)

![The second apply added one resource and left the others unchanged](screenshots/09-nsg-apply.png)

## 3. Verify cleanup

I reviewed the four proposed deletions and confirmed the destroy operation. The [resource group list after cleanup](screenshots/12-cleanup.png) showed only NetworkWatcherRG. The lab group was gone.

![Terraform confirmed four resources destroyed](screenshots/11-destroy-result.png)

## Troubleshooting and reproducibility

During practice, my first plan went quiet for about two minutes. I interrupted it, validated the configuration and checked the active subscription. Both checks passed. The later run succeeded, but I could not establish the cause of the delay.

The included main.tf reconstructs the final configuration from the lab and screenshots. A fresh plan with this file includes all four resources. To reproduce the two stages, start without the final NSG block, then add it back in the same working directory with the same state. My Cloud Shell session was temporary, so future multi-session work needs persistent storage for state.
