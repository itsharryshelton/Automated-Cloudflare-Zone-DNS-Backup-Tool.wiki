# Cloudflare Onboarding Tool Guide (Frontend)

_(Complete the Azure Platform Creation first)_

## Step 1: Microsoft Entra ID Setup
The Cloudflare Worker needs a Service Principal to securely talk to Azure.

1. Go to **Azure Portal** -> **Microsoft Entra ID** -> **App registrations**.
2. Click **New registration** and name it e.g. `Cloudflare-Onboarding-Worker`.
3. Once created, copy the **Application (client) ID** and your **Directory (tenant) ID**.
4. Go to **Certificates & secrets** -> **New client secret**. Copy the secret `Value` immediately (it will be hidden later).

## Step 2: Azure Storage RBAC
We must grant the new App Registration permission to write to the configuration table.

1. Go to your **Customer List Storage Account** (e.g., `cloudflaretable`).
2. Navigate to **Access Control (IAM)** -> **Add role assignment**.
3. Select the **Storage Table Data Contributor** role.
4. Assign access to **User, group, or service principal**.
5. Search for and select the `Cloudflare-Onboarding-Worker` app you just created. Click **Review + assign**.

> [!IMPORTANT]
> **Worker Code** The Worker code on this Repo is an older basic version, we recommend you migrate to the full Partner Portal; the Backup links with it fully: https://github.com/itsharryshelton/A.R.G.U.S-Cloudflare-Partner-Portal-for-MSPs/tree/main
> Only use this Worker code if you only ever plan to use Backups and need a quick way to add them.

## Step 3: Cloudflare Worker Setup
## Prerequisites

* **Node.js** and **npm** installed.
* **Cloudflare Account** (with permissions to create Workers).
* **Wrangler CLI** installed globally or locally.

---

## Installation & Setup

### 1. Create a Cloudflare Worker

You need to create a new Worker project.

Install Wrangler (CLI): 
```bash
npm install -g wrangler
```
Login: 
```bash
wrangler login
```
Create Project: 
```bash
wrangler init cloudflare-backup-onboard-tool
```
1. Worker Type: Worker Only
2. Do you want to use TypeScript? No - select JavaScript
3. Do you want to deploy your application - No, we need to config it first!

**Replace the content of src/index.js with the "index.js" in this Repo. This combines the Frontend (HTML) and Backend (API Logic).**

## 2. Install Dependencies

This project uses wrangler to build and deploy.

```bash
npm install
```

## 3. Project Configuration (wrangler.jsonc)

Ensure your wrangler.jsonc file is configured with your worker name and routes.

```bash
{
  "$schema": "node_modules/wrangler/config-schema.json",
  "name": "cloudflare-backup-onboard-tool",
  "main": "src/index.js",
  "compatibility_date": "2025-11-27",
  "observability": {
    "enabled": true
  },
  "routes": [
    {
      "pattern": "tool.your-domain.com",
      "custom_domain": true
    }
  ]
}
```



6. Add the following Secrets to the Cloudflare Worker:
   * `TENANT_ID`: Your Azure Tenant ID
   * `CLIENT_ID`: The App Registration Client ID
   * `CLIENT_SECRET`: The App Registration Secret
   * `STORAGE_ACCOUNT`: The name of your Config Storage Account (e.g., `cloudflaretable`)
   * `TABLE_NAME`: `ProtectedCustomers`


# Step 4: Security of the Frontend

To ensure the public cannot access this onboarding form, it must be secured behind Cloudflare Zero Trust.

In the Cloudflare Dashboard, map a custom domain to your Worker (e.g., onboard.yourmsp.com) via Triggers -> Custom Domains; then disable the preview domains.

Go to Zero Trust -> Access -> Applications.

Click Add an Application -> Self-Hosted.

Set the application name and enter the URL (onboard.yourmsp.com).

Create a Policy (e.g., "Allow Engineers"). Set the action to Allow and configure the rules to only allow users ending in @yourmsp.com or members of a specific Entra ID Security Group.

