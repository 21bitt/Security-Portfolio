# One copy locked, the other left open

The ticket was a data trace. The answer is a contrast: one copy of the customer data is locked down, and a second copy beside it is not.

![Resource group Overview.](images/06-resource-group.png)

*Resource group Overview.*

## The ticket

"Our service reads a database connection string from Key Vault at startup, and we have never traced what is on the other end. We need to know what the app touches, how it is reachable, and whether any of it is on the public internet."

This is a lab path in a live Azure training tenant, not a production incident. I had Reader on the resource group `rg-madhat-lab-chap6`. Reader can look at the resources and cannot change them. I also had Key Vault Secrets User on `kv-madhat-lab-chap6` only. That role can read a secret's value in that one vault. I made no writes.

## The trace

The first four stops are the account the app uses. This is what right looks like.

### The data

I opened the place the customer data is stored. The account is `stmadhatlabchap6`, in `rg-madhat-lab-chap6`, and it is the one the connection string names. Every blob on that account answers on one address. Azure calls that address the blob endpoint, and the blob endpoint is where a caller reads and writes this account's blobs. This is the copy the app is built to use.

![Resource JSON.](images/06-blob-endpoint.png)

*Resource JSON.*

### The key posture

I checked how a caller is allowed in. The setting "Allow storage account key access" is off. An account key is a password for the storage account, and with that setting off the key cannot be used to skip Entra sign-in. Entra sign-in is Azure's identity login. Access control shows a managed identity, the identity the app runs as, with a role that can write blobs. A role that can write blobs lets that identity change the customer data. The key is off, so the identity is the only way in.

![Access Control (IAM).](images/06-identity-role.png)

*Access Control (IAM).*

### The network

I opened the network settings on that account. Public network access is disabled, so the account does not answer on the internet. An approved private endpoint in the same resource group is the path in. A private endpoint is a network card in the virtual network that stands in for the storage account, and it lets a caller inside that network reach the blobs. Inside the virtual network the blob endpoint resolves to that endpoint's private address. Outside the virtual network, the connection string is not enough.

![DNS configuration.](images/06-private-endpoint.png)

*DNS configuration.*

### The secret

I opened the value the app reads when it starts. The vault is `kv-madhat-lab-chap6`, the secret is `app-db-connection`, and I read the current version. A secret is a named value the app can fetch. The connection string lives in the vault, and the app reads it at startup rather than carrying a hardcoded copy. The value names this storage account. Key Vault Secrets User on this one vault is what made the value readable. That role lets me read the secret's value. Reader alone would have stopped at the secret's name.

![Secret version.](images/06-secret.png)

*Secret version.*

### The second account

I had Reader on the whole resource group, which is why a second account was in scope. The ticket never named it. `stmadhatlabbackup` sits in the same group. Someone needed a quick copy of the data, the locked path was inconvenient, and the throwaway outlived the task. Public network access is enabled, so the account answers on the internet, and blob public access is allowed, so a container can be opened with no Azure sign-in. A container of database exports can be listed and opened in a private browser window with no sign-in. That lets a stranger list the backups and read the export, and the export is still there. Hardening belongs to every place the data lives. A control switched on for one account does not follow the data to the next. An attacker does not have to fight the locked path. They find the copy.

![Networking.](images/06-backup-network.png)

*Networking.*

![Container listing.](images/06-public-listing.png)

*Container listing.*

![Export file.](images/06-public-export.png)

*Export file.*

## The answer

The copy on the internet is `stmadhatlabbackup`, the second account in the same resource group. A stranger can list the backups and read the export with no sign-in. The account the connection string names, `stmadhatlabchap6`, is the locked path: the app reads the string from the vault at startup, the account key is off so the identity is the only way in, and public access is off so the name resolves to a private endpoint inside the virtual network.

## What I would flag

The public backup account. The exposure is already in progress. The quick copy outlived the task, and `stmadhatlabbackup` stayed open. I would ask for that account to be locked or removed.

## The two copies

```mermaid
flowchart TB
    outsider["Anonymous outsider"] --> second["Second account<br/>public, no sign-in"]
    primary["Primary account<br/>identity-only access<br/>private network path<br/>secret in a vault"] ~~~ second
```

## What I learned

The controls on the account the string names were real. They did not travel with the copy.

<!--
**Suggested resume line:** Traced a connection string in a live Azure training tenant from a Key Vault secret to the storage account it names, with read-only access on the resource group plus Key Vault Secrets User on that one vault. Documented the private path through a private endpoint and the public backup account found beside it, and delivered a written explanation to the requesting application team.

**Interview line:** the question was the connection string, and the finding was the other place the data lived.
-->
