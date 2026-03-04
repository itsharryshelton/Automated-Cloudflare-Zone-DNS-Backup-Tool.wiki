# Azure Logic App Alerting Setup

## Overview
To handle alerting without requiring premium Power Automate licenses or dealing with Microsoft Graph API authentication in PowerShell, this solution uses an **Azure Logic App (Consumption)**. 

The Logic App acts as a secure Webhook receiver. It listens for a JSON payload from the primary PowerShell backup script, parses the data, and sends a beautifully formatted HTML email to your Service Desk or ticketing system.

---

## Step 1: Create the Logic App
1. Log into the **Azure Portal**.
2. Search for **Logic Apps** and click **Add**.
3. Select the **Consumption** plan
4. Place it in the same Resource Group as your backup infrastructure (e.g., `rg-cloudflare-backups`).
5. Name it (e.g., `la-cloudflare-alerts`) and click **Review + Create**.

---

## Step 2: Configure the HTTP Trigger
Once the Logic App is deployed, navigate to it and open the **Logic app designer**.

1. Under "Start with a common trigger," ignore the default options and search the connector bar for **Request**.
2. Select the trigger named: **When a HTTP request is received**
3. In the trigger box, paste the following code into the **Request Body JSON Schema** field:

```json
{
    "type": "object",
    "properties": {
        "CustomerName": { "type": "string" },
        "Subject": { "type": "string" },
        "HtmlBody": { "type": "string" }
    }
}
```
(Leave the HTTP POST URL box blank for now; Azure will generate this automatically when we save).

## Step 3: Configure the Email Action
* Click + New step below your HTTP trigger.
* Search for Office 365 Outlook and select the Send an email (V2) action.
* Click Sign in and authenticate with the account that will be sending the alerts (e.g., a shared alerts@yourmsp.com mailbox). Note: Your account must have 'Send As' permissions if sending from a shared mailbox.
* Fill out the email fields using the Dynamic content pop-up:
* To: Enter your Service Desk or ticketing system email.
* Subject: Click the box and select the Subject dynamic variable.
* Body: Click the box and select the HtmlBody dynamic variable.

## Step 4: Link to Key Vault

* Click Save at the top of the Logic App designer.
* Once saved, click back into the When a HTTP request is received trigger box to expand it.
* You will see that Azure has now generated an HTTP POST URL. Copy this entire URL.
* Navigate to your Azure Key Vault - use the same one as your Cloudflare API, as the powershell script needs to see it!
* Create a new Secret named exactly: EMAIL-WEBHOOK-URL.
* Paste the Logic App URL as the secret value and click Create.

Your webhook is now live! The next time the PowerShell script detects a DNS drift or encounters an error, it will POST to this URL and trigger the email automatically.
