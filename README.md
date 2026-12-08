# Lab 01: Hosting a Static Website on Azure Blob Storage

## Overview

In this lab, I deployed a public website using the static website feature of Azure Blob Storage. There were no servers or virtual machines to manage: I provided the content and Azure ran the infrastructure.

**Skills demonstrated**

- Organizing Azure resources with a resource group
- Creating and configuring a storage account
- Hosting a website with a managed (PaaS), serverless approach
- Validating and troubleshooting a deployment

## Architecture

```mermaid
flowchart LR
    user(["User's browser"])
    author(["Azure Portal"])

    subgraph sub["Azure subscription"]
        subgraph rg["Resource group: rg-lab01-auvy (East US)"]
            subgraph st["Storage account: stlab01auvy (Standard, LRS)"]
                endpoint["Static website endpoint<br/>*.web.core.windows.net"]
                web[("$web container<br/>index.html, 404.html")]
            end
        end
    end

    user -- "1. HTTPS request" --> endpoint
    endpoint -- "2. Reads file" --> web
    endpoint -- "3. Returns page" --> user
    author -. "Uploads files" .-> web
```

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

I signed in to the [Azure Portal](https://portal.azure.com) and created a resource group named `rg-lab01-auvy` in the **(US) East US** region.

### 2. Created the storage account

I created a storage account with these settings:

- **Resource group:** `rg-lab01-auvy`
- **Storage account name:** `stlab01auvy`
- **Region:** (US) East US
- **Performance:** Standard
- **Redundancy:** Locally-redundant storage (LRS), a low-cost choice for labs

### 3. Enabled static website hosting

Under **Data management > Static website**, I enabled static website hosting, set the index document name to `index.html`, and set the error document path to `404.html`. After saving, Azure provided the **Primary endpoint** URL for the website.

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
    <p>Deployed by: Your Name</p>
</body>
</html>
```

### 5. Uploaded the content

Under **Data storage > Containers**, I opened the `$web` container, which Azure created when I enabled the website, and uploaded `index.html`.

## Validation

I opened the primary endpoint URL in a browser, and the "Hello from the Cloud!" page appeared.

## Common Issues

| Issue | Resolution |
|---|---|
| "The requested content does not exist" | The file must be named exactly `index.html` (names are case-sensitive) and be in the `$web` container |
| Storage account name is already taken | Adding numbers to the end makes it unique, for example `stlab01yourname98` |
| Browser downloads the page instead of showing it | The file's content type must be `text/html` |
