# Lab 01 — Hosting a Static Website in Azure

**Author:** Justin Lanasa  
**Date:** December 7, 2026  
**Status:** Successfully deployed

## 1. Project Objective

Deploy a static website using Azure Blob Storage without provisioning or maintaining a virtual machine or traditional web server.

## 2. Technologies Used

- Microsoft Azure
- Azure Resource Groups
- Azure Blob Storage
- Visual Studio Code
- HTML and CSS
- GitHub

## 3. Architecture Diagram

```mermaid
flowchart LR
    A[Web Browser] --> B[Azure Website Endpoint]
    B --> C[Azure Blob Storage]
    C --> D[$web Container]
    D --> E[index.html]
```

## 4. Resource Configuration

| Configuration | Value |
|---|---|
| Resource Group | rg-lab01-justinlanasa |
| Storage Account | stlab01justinlanasa |
| Region | East US |
| Performance | Standard |
| Redundancy | LRS |
| Primary Service | Azure Blob Storage |
| Workload | General purpose |

## 5. Implementation

1. Created an Azure resource group.
2. Provisioned a storage account.
3. Configured Standard performance and LRS redundancy.
4. Enabled static website hosting.
5. Configured index.html as the index document.
6. Created the website using Visual Studio Code.
7. Uploaded index.html to the $web container.
8. Accessed the website through the primary endpoint.
9. Validated successful deployment in a web browser.

## 6. Challenges and Troubleshooting

### Issue 1: PublicAccessNotPermitted

I encountered a public access error when attempting to access my website through the Blob Storage endpoint.

**Resolution:** I located the correct static website primary endpoint and accessed the website without weakening the storage account's security settings.

### Issue 2: Blank Website

After accessing the correct endpoint, my website displayed a blank page.

**Root Cause:** The uploaded index.html file was 0 bytes.

**Resolution:** I saved the HTML file in Visual Studio Code, uploaded it again, overwrote the existing file, and refreshed the browser.

## 7. Deployment Results

Successfully deployed my first static website using Azure Blob Storage.

The website displayed:

- Hello from the Cloud!
- This site is hosted on Azure Blob Storage.
- Deployed by: Justin Lanasa

## 8. Screenshots

Deployment screenshots will be added here.

## 9. Loom Video Demonstration

Recording link pending.

## 10. Skills Developed

- Azure resource provisioning
- Cloud storage configuration
- Static website hosting
- Cloud troubleshooting
- Security awareness
- Cost optimization
- Technical documentation

## 11. Resource Cleanup

Resource cleanup is performed after validation and evidence collection to prevent unnecessary Azure charges.

Cleanup verification pending.

## 12. Key Takeaway

This lab taught me how to deploy a website using cloud storage, troubleshoot deployment issues, and validate a successful cloud solution without managing a dedicated server.
