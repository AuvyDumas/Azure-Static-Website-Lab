# Hosting a Static Website on Azure Blob Storage

## Overview

In this lab, I deployed a public website using the static website feature of Azure Blob Storage. There were no servers or virtual machines to manage: I provided the content and Azure ran the infrastructure.

**Skills demonstrated**

- Organizing Azure resources with a resource group
- Creating and configuring a storage account
- Hosting a website with a managed (PaaS), serverless approach
- Validating and troubleshooting a deployment

## Architecture

![Architecture diagram of the static website on Azure Blob Storage](architecture.svg)

| Component | Purpose |
|---|---|
| Resource group | Holds the lab resources so they can be managed together |
| Storage account | Provides storage and the website feature |
| `$web` container | Stores the website files |
| Static website endpoint | Public, read-only URL for the site |

## Resource Names

| Setting | Value |
|---|---|
| Resource group | `rg-lab01-auvy` |
| Region | East US |
| Storage account | `stlab01auvy` |

## Deployment Process

### 1. Created the resource group

I signed in to the Azure Portal and created a resource group named `rg-lab01-auvy` in the **(US) East US** region.

### 2. Created the storage account

I created a storage account with these settings:

- **Resource group:** `rg-lab01-auvy`
- **Storage account name:** `stlab01auvy`
- **Region:** (US) East US
- **Performance:** Standard
- **Redundancy:** Locally-redundant storage (LRS), a low-cost choice for labs

### 3. Enabled static website hosting

Under **Data management > Static website**, I enabled static website hosting, set the index document name to `index.html`, and set the error document path to `404.html`. After saving, Azure provided the **Primary endpoint** URL for the website.

![Static website setting enabled on stlab01auvy](screenshots/01-static-website-enabled.png)

### 4. Created the website file

I saved the following code as `index.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <title>My First Cloud Site</title>
    <style>
        body { font-family: sans-serif; text-align: center; margin-top: 50px; background-color: #f0f0f0; }
        h1 { color: #0078d4; }
    </style>
</head>
<body>
    <h1>Hello from the Cloud!</h1>
    <p>This site is hosted on Azure Blob Storage.</p>
    <p>Deployed by: Auvy</p>
</body>
</html>
```

### 5. Uploaded the content

Under **Data storage > Containers**, I opened the `$web` container, which Azure created when I enabled the website, and uploaded `index.html`.

![The $web container holding index.html](screenshots/02-web-container.png)

## Validation

I opened the primary endpoint URL in a browser, and the "Hello from the Cloud!" page appeared.

![Live website showing Hello from the Cloud](screenshots/03-live-website.png)

## Common Issues

| Issue | Resolution |
|---|---|
| "The requested content does not exist" | The file must be named exactly `index.html` (names are case-sensitive) and be in the `$web` container |
| Storage account name is already taken | Adding numbers to the end makes it unique, for example `stlab01yourname98` |
| Browser downloads the page instead of showing it | The file's content type must be `text/html` |

## Clean Up
 
Delete the lab resources when you're finished so they don't keep generating charges. Everything is in one resource group, so you only need to delete that group.
 
1. In the Azure Portal, search for **Resource groups**.
2. Select `rg-lab01-auvy` and confirm it holds only lab resources.
3. Select **Delete resource group**.
4. Type `rg-lab01-auvy` to confirm, then select **Delete**.
5. When the deletion notification appears, refresh the list and confirm the group is gone.
 
Or use the Azure CLI:
 
```bash
az group delete --name rg-lab01-auvy
az group exists --name rg-lab01-auvy   # returns false once deleted
```
 
## Lessons Learned
 
- **A simple website doesn't need a server.** Azure Storage served the page without a virtual machine to patch or maintain.
- **Static hosting has limits.** It suits HTML, CSS, JavaScript and images, but it can't run server-side code.
- **Names and locations matter.** The index file must match the configured name, including case, and be in the `$web` container.
- **Anything in `$web` is public.** The website endpoint allows anonymous read access, so no sensitive files belong there.
- **Setting an error page path doesn't create the page.** I configured `404.html` but uploaded only `index.html`.
 
## Possible Improvements
 
These are next steps I'm aware of but didn't complete in this lab.
 
### 1. Add a custom error page
 
Create a `404.html` file and upload it to `$web`, so visitors who follow a broken link see a friendly message.
 
### 2. Add a custom domain with Azure Front Door
 
Put Azure Front Door in front of the site to serve it from your own domain over HTTPS, with caching closer to visitors. It adds cost.
 
### 3. Define the infrastructure as code
 
Use Terraform to create the resource group, storage account and website settings, so the lab can be rebuilt consistently.
 
