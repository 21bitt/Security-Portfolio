# The backup left open beside the secret

## The ticket

"Our service reads a database connection string from Key Vault at startup, and we have never traced what is on the other end. We need to know what the app touches, how it is reachable, and whether any of it is on the public internet."

This is a lab path in a live Azure training tenant, not a production incident. I had Reader on the resource group `rg-madhat-lab-chap6`. Reader can look at the resources and cannot change them. I also had Key Vault Secrets User on `kv-madhat-lab-chap6` only. That role can read a secret's value in that one vault. I made no writes.

## The trace

### The data

I opened the place the customer data is stored. The account is `stmadhatlabchap6`, in `rg-madhat-lab-chap6`, and it is the one the connection string names. Every blob on that account answers on one hostname. Azure calls that hostname the blob endpoint, and the blob endpoint is the address. That address is where a caller reads and writes this account's blobs.

### The key posture

I checked how a caller is allowed in. The setting "Allow storage account key access" is off. An account key is a password for the storage account, and with that setting off the key cannot be used to skip Entra sign-in. Entra sign-in is Azure's identity login. Access control shows a managed identity, the identity the app runs as, with a data-plane role that can write blobs. A data-plane role is permission on the data itself, and this one lets that identity change the customer data.

### The network

I opened the storage account's network settings. Public network access is disabled, so the account does not answer on the internet. An approved private endpoint in the same resource group is the path in. A private endpoint is a network card in the virtual network that stands in for the storage account, and it lets a caller inside that network reach the blobs. Inside the virtual network the blob hostname resolves to that endpoint's private address. Outside the virtual network, the connection string is not enough.

### The secret

I opened the value the app reads at startup. The vault is `kv-madhat-lab-chap6`, the secret is `app-db-connection`, and I read the current version. A secret is a named value the app can fetch. The value is a connection string, and it names this storage account. Key Vault Secrets User on this one vault is what made the value readable. That role lets me read the secret's value. Reader alone would have stopped at the secret's name.

### The second account

I checked the rest of the resource group. A second storage account, `stmadhatlabbackup`, sits in the same group. Public network access is enabled, so the account answers on the internet, and blob public access is allowed, so a container can be opened with no Azure sign-in. A container of database exports can be listed and opened in a private browser window with no sign-in. That lets a stranger list the backups and read the export. The migration test that was the reason for the account is finished, and the export is still there.

## The answer

Your app reads a connection string from the vault at startup. The string names the customer storage account, `stmadhatlabchap6`. The account key is off, so the managed identity is the only way in, and public access on that account is off, so the name resolves to a private endpoint inside the virtual network. The second account in the same resource group, `stmadhatlabbackup`, is the part that is on the internet.

## What I would flag

The public backup account. The exposure is already in progress. The hardened account is not the ticket. The migration test finished and `stmadhatlabbackup` stayed. I would ask for that account to be locked or removed.

## The path

```mermaid
flowchart LR
    app["App: reads the connection string at startup"]
    secret["Key Vault secret"]
    identity["Managed identity: the only way in"]
    pe["Private endpoint"]
    store["Customer storage"]
    backup["Backup account: public, no sign-in"]
    app --> secret
    app --> identity
    identity --> pe
    pe --> store
    secret -.->|names| store
    store ~~~ backup
```

## What I learned

The vault role opens the value, the private endpoint is the path in, and the backup beside that path is already on the internet.

<!--
**Suggested resume line:** Traced a connection string in a live Azure training tenant from a Key Vault secret to the storage account it names, with read-only access on the resource group plus Key Vault Secrets User on that one vault. Documented the private path through a private endpoint and the public backup account found beside it, and delivered a written explanation to the requesting application team.

**Interview line:** the question was the connection string; the finding was the account nobody asked about.
-->
