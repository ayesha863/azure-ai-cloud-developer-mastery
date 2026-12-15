# 01 — Azure basics

**Section:** 01 of 23 · **Project:** shop_agent · **Date:** 2026-12-14

## In one sentence
In Azure, everything you create (a database, a queue, a function) is a **resource**. Each resource lives
in a **resource group**, the resource group lives in a **subscription**, and you control all of it from the
terminal with the **`az` CLI**.

## Why it matters
- Without a **resource group**, you would have to find and delete 10 resources one by one, and you would
  forget one. A forgotten database keeps costing money every hour.
- Without a **budget**, you only find out you overspent when the bill arrives.
- Without **`DefaultAzureCredential`**, your Python code would need a password or key pasted into it.
  Keys leak (for example, in a public GitHub repo like this one).

## How it works

### The four boxes

```text
Microsoft Entra tenant   (your organization's sign-in system: who you are)
└── Subscription         (the billing account: who pays)
    └── Resource group   (a folder: "pine-peak-rg")
        ├── PostgreSQL server   ← section 4
        ├── Cosmos DB account   ← section 7
        └── Service Bus         ← section 10
```

| Box | What it is | Pine & Peak example |
|---|---|---|
| **Subscription** | A billing account. Every resource costs money on one subscription. | Your free or pay-as-you-go subscription |
| **Resource group** | A folder for resources that live and die together. | `pine-peak-rg`: everything for the shop agent |
| **Region** | The data center city where a resource runs. | `swedencentral`, `eastus`, ... |
| **Resource** | One service you pay for. | A Cosmos DB account named `pinepeak-cosmos` |

Two facts that surprise beginners:
1. A resource group also has a region, but it only stores the group's **metadata** (the list of what is
   inside). The resources inside it can be in **other** regions.
2. Deleting a resource group **deletes everything inside it**. This can't be undone. That's the
   good part: one command cleans up a whole lesson.

### A day in this course

```text
az login                                   you sign in (a browser opens)
az group create -n pine-peak-rg -l <region>   make the folder           (you run it)
   ... create a database, try it, learn ...
az group delete -n pine-peak-rg            delete the folder + all inside (you run it)
```

### Signing in from Python: `DefaultAzureCredential`

Your Python code must prove to Azure *who* it is. It does this with a **token**, a short-lived pass from
Microsoft Entra ID. `DefaultAzureCredential` gets one for you by **trying several ways in order** and using
the first one that works:

```text
DefaultAzureCredential tries, in order:
 1. Environment variables (a service principal)
 2. Workload identity (on Kubernetes / AKS)
 3. Managed identity           ← works when the code runs IN Azure
 4. ... (Visual Studio, VS Code)
 6. Azure CLI (`az login`)     ← works on YOUR laptop
 7. Azure PowerShell
 8. Azure Developer CLI (azd)
```

This is the trick: **the same line of code** works on your Mac (it finds your `az login`) and in Azure
(it finds the managed identity). You don't change the code and you don't store any password.

### Managed identity (only the idea for now)

A **managed identity** is an identity that Azure creates *for a resource*. For example, the Container App
that runs the shop agent gets its own identity. Azure keeps its secret and rotates it, so no human ever
sees a password. You then give that identity a **role** (for example "can read Cosmos DB data").

| | System-assigned | User-assigned |
|---|---|---|
| Created | Together with one resource | As its own resource |
| Deleted | Automatically, with that resource | Only when you delete it |
| Shared? | No, one resource only | Yes, many resources can use it |

Getting a token is not enough on its own. The identity also needs a **role** on the resource
(this is called RBAC). We do this for real in section 18 (Key Vault).

## In code

You'll run this in a later step, after we plan it. Read it now so you know the shape:

```python
from azure.identity import DefaultAzureCredential    # the Azure sign-in library (package: azure-identity)

credential = DefaultAzureCredential()                # make the "try each way in order" object
token = credential.get_token("https://management.azure.com/.default")  # ask for a pass to Azure Resource Manager
print("Signed in. Token expires at:", token.expires_on)  # never print the token itself: it is a secret
```

- Line 1: import the class from the `azure-identity` package.
- Line 2: no password or key goes in. It looks for a way to sign in by itself.
- Line 3: the text is the **scope**, meaning which Azure service the pass is for. Every Azure SDK client
  (Cosmos DB, Service Bus, ...) does this step for you when you hand it `credential`.
- Line 4: if this prints, you are signed in. If you never ran `az login`, it fails with
  `CredentialUnavailableError`.

## On the exam
- **Deleting a resource group** deletes all its resources and can't be undone. A **resource lock**
  blocks the delete until you remove the lock.
- **`DefaultAzureCredential` order:** environment → workload identity → managed identity → ... →
  Azure CLI. Locally it usually ends at Azure CLI. In Azure it usually stops at managed identity.
  Microsoft suggests a specific credential (for example `ManagedIdentityCredential`) in production,
  because it is faster and easier to debug.
- **"Which identity would you pick?"** Several apps need the same permissions, or the permission must
  exist *before* the app is created → **user-assigned**. The identity should die with one resource →
  **system-assigned**.
- **Budgets only send alerts.** A budget emails you at a threshold (for example 80%). It does **not**
  stop or delete anything.

## Cost and local version
- Subscriptions, resource groups, budgets, managed identities and `az login` are all **free**.
  Only the resources inside the group cost money.
- This section has no local Docker version because nothing in it costs money. From section 4 on, every
  service runs in Docker first.
- Safety net: make a **budget** with a small amount (for example 10 in your currency) with alerts at 50% and
  80%. The portal is the easiest way: **Cost Management → Budgets → Add**. The CLI command
  `az consumption budget create` is still in preview.

## Connects to
- **Before:** nothing. This is the start.
- **Next:** section 2 builds the agent with fake tools (no Azure at all). Section 4 creates the first real
  resource in `pine-peak-rg`. Every later section uses `DefaultAzureCredential` to sign in, and section 18
  gives the app a managed identity.

## Try it yourself
1. Install the Azure CLI on your Mac: `brew install azure-cli`, then check it with `az version`.
2. Sign in: `az login`. Then look around (these only read, so they are free):
   - `az account show -o table`: which subscription you are using
   - `az account list-locations -o table`: all the regions
   - `az group list -o table`: your resource groups (probably none yet)
3. **You run these yourself** (they create and delete something, but both are free):
   ```bash
   az group create --name pine-peak-rg --location swedencentral
   az group list -o table          # you should see it now
   az group delete --name pine-peak-rg --yes
   ```
4. Make a budget in the portal (Cost Management → Budgets), with an email alert at 80%.

## Check yourself
1. You delete `pine-peak-rg`. What happens to the Cosmos DB account inside it?
2. Your code uses `DefaultAzureCredential`. It works on your Mac. Which credential in the chain made it work,
   and which one will make it work after you deploy it to Azure?
3. Your budget is 10 and you spend 15. Did Azure stop your database?

<details><summary>Answers</summary>

1. It is deleted too, and this can't be undone. A resource group delete removes everything inside it.
2. On your Mac: the **Azure CLI** credential (from `az login`). In Azure: the **managed identity** credential.
   The code is the same in both places.
3. No. Budgets only send alerts. To stop spending, you delete the resources yourself.

</details>
