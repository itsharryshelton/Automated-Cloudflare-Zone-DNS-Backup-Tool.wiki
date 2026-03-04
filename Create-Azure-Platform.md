## Deployment Guide

### Terraform Deployment

Most of the below steps can be sped up by using the Terraform I've provided; recommend you read the readme on the terraform section, it does not deploy the logic app (as of v2.1.0) for the drift notifications, so make sure you follow the Wiki. I will look to improve this when I have the time.

### Step 1: Prepare the Cloudflare API Token
You need a single Cloudflare API Token scoped to the accounts you wish to back up.

**Required Permissions:**
* `Zone` -> `Zone` -> `Read` 
* `Zone` -> `DNS` -> `Read`

### Step 2: Deploy two Azure Storage Accounts & Key Vault
1. Create a **Storage Account** (Standard V2, Cool Tier) for the Backups. 
   * Go to **Data protection** and check **Enable versioning for blobs**.
   * Create a private container named `dns-backups`.
2. Create a **Storage Account** (Standard V2, Hot Tier) for the Customer List. 

3. Create a **Key Vault** in the *same region* as the Storage Account.
   * Add your Cloudflare API token as a Secret (e.g., `CLOUDFLARE-API-KEY`).

### Step 3: Configure the Client Table
In your Customer List Storage Account, go to **Storage Browser** -> **Tables** and create a table named `ProtectedCustomers`. Add a row for each client:
* **PartitionKey:** `Cloudflare` (Static grouping label)
* **RowKey:** `Customer Name` (e.g., `Contoso` - recommend you match to the Cloudflare Account Name)
* **AccountId:** `The Cloudflare Account ID String`

<img width="1165" height="445" alt="image" src="https://github.com/user-attachments/assets/f1b6b8e9-324f-4a8c-8e5f-d956aeddbf0e" />


### Step 4: Deploy the Automation Account (Different Region!)
1. Create an **Azure Automation Account** in a **DIFFERENT REGION** than your storage resources.
2. Under **Identity**, enable the **System assigned managed identity**.
3. Under **Shared Resources** -> **Modules**, ensure the `Az.Accounts`, `Az.KeyVault`, `AzTables` and `Az.Storage` modules are installed and updated (PowerShell 7.2) - AzTables most likely need to be manually imported from gallery.

### Step 5: Assign Permissions
Grant the Automation Account's Managed Identity the following roles:

#### Your Key Vault:
* **Key Vault Contributor** (For Updating the Networking)
* **Key Vault Secrets User** (For Reading the Secret)

#### Backup Storage Account
* **Storage Account Contributor** (For Updating the Networking)
* **Storage Blob Data Contributor** (For Updating the Backup Storage)

#### Customer List Storage Account
* **Storage Table Data Reader** (For Reading the Client List)

#### Step 6: Lock Down the Firewalls
1. Go to your **Key Vault** -> **Networking**. Set it to **Allow access from specific virtual networks and IP addresses**. Add your physical office IP (so you can still manage it) and hit Save.
2. Go to your **Backup Storage Account** -> **Networking**. Set it to **Enabled from selected virtual networks and IP addresses**. Add your physical office IP and hit Save.
3. Your Customer List Storage Account will be required to open from all IPs to ensure Cloudflare Onboarding Tool works correctly; this will be restricted to the Entra ID App Reg you will make later (View the Cloudflare Onboarding Tool Wiki Guide)

### Step 7: Create the Runbook
1. Create a PowerShell Runbook in your Automation Account.
2. Paste the provided `Backup-CloudflareDNS.ps1` script (see the script section or repository files).
3. Update the Environment Variables block at the top of the script to match your resource names.
4. Publish and attach a Schedule (e.g., 2:00 AM) - _Note: Massive amounts of zones will take time... make sure your schedule won't overlap if you've got thousands of domains..._
5. Once the script is run, you should see your Blob Storage update with the customer and zones
<img width="1144" height="526" alt="image" src="https://github.com/user-attachments/assets/af83d2ab-0373-4e38-981c-f64c6a569338" />

### Step 8: Logic App
Make sure to review the Logic App for Drift Notifications if you're using v2.1.0 onwards, as this will fail without! 