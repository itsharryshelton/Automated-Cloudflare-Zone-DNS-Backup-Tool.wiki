# Serverless Cloudflare DNS Backup Engine

Welcome to the official documentation wiki for the **Automated Cloudflare DNS Backup Engine**. 

This platform is a multi-tenant, 100% serverless solution designed for Managed Service Providers (MSPs). It automates the discovery, backup, and version-controlled storage of client Cloudflare DNS records into Azure Blob Storage, all while maintaining a strict Zero-Trust security posture.

---

## Table of Contents

Navigate through the documentation in this wiki below to understand, deploy, and support the platform:

### 1. Backend Engine (Azure)
How to deploy the cross-region Azure Automation account, configure the Just-In-Time (JIT) firewalls, and set up the core PowerShell backup script.

### 2. Frontend Portal (Cloudflare)
Guide to deploying the Cloudflare Worker frontend and Entra ID Service Principal, allowing engineers to add new tenants without needing Azure Portal access.

---

## Core Design Principles

This project was engineered with three primary directives:

1. **Zero-Trust Networking:** The Azure Key Vault and Backup Storage Account are strictly locked down (Deny All). The backend engine dynamically injects its worker IP to perform backups and securely closes the firewall upon completion.
2. **Zero Compute Overhead:** By utilizing a combination of Azure Automation, Azure Table Storage, and Cloudflare Workers, the platform eliminates the need for Virtual Machines, VPNs, or OS patching.
3. **"Split Storage" Security:** Configuration data (who to back up) is decoupled from the payload data (the actual DNS backups), ensuring that frontend portal interactions remain completely isolated from the sensitive backup vault.

---

## Code Maintenance & Licensing
The core serverless engine was originally architected and developed by **Harry Shelton** independently. The foundational code is maintained publicly under an Open-Source model, while the tailored production environment is secured, adapted, and governed internally for enterprise use. 

For feature requests or core engine bugs, please submit an issue or Pull Request to the upstream repository.