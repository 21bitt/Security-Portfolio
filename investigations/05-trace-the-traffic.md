# The storage call the firewall never sees

## The ticket

"The new service can reach the customer-data storage account. We do not understand why."

This is a lab path in a live Azure training tenant, not a production incident. I had Reader on the resource group `rg-madhat-lab-chap5`. Reader can look at the resources and cannot change them. I made no writes.

## The trace

### The VNet

I opened the private network the service runs in. Azure calls that a virtual network, and this one is `vnet-lab-chap5`. The service sits in subnet `snet-workload`, one slice of that network. The route table `rt-lab-workload` and the network security group `nsg-lab-workload` are attached to that slice. A second subnet is present for a different tier, and it is not on this path. The packet starts in `snet-workload` and stays inside `vnet-lab-chap5`.

![Subnets on the virtual network. The workload subnet has the security group and the route table attached.](images/05-subnets.png)

*Subnets on the virtual network. The workload subnet has the security group and the route table attached.*

### The NSG

I read the allow and deny list on that subnet. That list is a network security group, `nsg-lab-workload`, and it is what the packet has to pass. Inbound, one custom rule allows TCP 443 from a single source, a custom rule under it denies the internet, and Azure's default rules sit below those. Outbound has no custom rules. The storage traffic stays inside the virtual network, so the default virtual-network outbound allow is the rule that applies. The packet is permitted on the way out. The security group is not why the firewall is skipped.

![The workload security group. Custom rules are on inbound, and outbound is the Azure defaults.](images/05-nsg.png)

*The workload security group. Custom rules are on inbound, and outbound is the Azure defaults.*

### The route

I opened the list that picks the packet's next stop. That list is a route table, `rt-lab-workload`. It has one user-defined route, a path added on purpose, named force-egress. The route sends every address to a firewall, which Azure lists as a virtual appliance. That is a forced tunnel: a packet leaving the network would be handed to that firewall first. It does not win for the storage address. The private endpoint adds a system route for that one address only, a /32, and longest prefix wins. A /32 beats the default route, the route that matches every address, every time. That surprises real network teams often enough that Microsoft documents it. This packet is not sent to the firewall.

![The workload route table. One user-defined route sends traffic to a virtual appliance.](images/05-route-table.png)

*The workload route table. One user-defined route sends traffic to a virtual appliance.*

### The private endpoint

I opened the storage account. Public network access is disabled, so the account does not answer on the internet. A private endpoint, `pe-lab-storage`, sits in the workload subnet. A private endpoint is a network card placed in your subnet to stand in for the service, and this one has its own interface and a private address from that subnet. That address is the /32. The account is reachable from inside the virtual network only. The packet's destination is that card, still in `snet-workload`.

![DNS configuration on the private endpoint. The private zone is linked for this endpoint.](images/05-private-endpoint.png)

*DNS configuration on the private endpoint. The private zone is linked for this endpoint.*

### The name

I checked the name last, and the app uses it first. The app asks for the storage account by name. Azure DNS, the name lookup, follows the public name to the privatelink name. The private zone `privatelink.blob.core.windows.net` is linked to the virtual network, and its address record returns the endpoint's private address. A private zone is a name list only this network receives. DNS is a lookup, not a hop the data packet stops at. The lookup writes the private address onto the request, and that is why the route above keeps the packet inside the network.

![Address records in the private zone. One record answers for the storage name.](images/05-dns-records.png)

*Address records in the private zone. One record answers for the storage name.*

## The answer

Your service asks for the storage account by name. The private DNS zone answers with a private address, and that address belongs to an endpoint in the workload subnet. The packet never leaves the virtual network. The security group's outbound default allows traffic that stays in the network, and the endpoint's single-address route outranks the forced tunnel. The firewall never sees the packet. That is why the call works.

## What I would flag

The path is working as configured, and the storage traffic bypasses inspection. I would ask the network team whether they know, and whether that is intended.

## The path

```mermaid
flowchart TD
    app["App subnet: the workload subnet sends the storage request"]
    dns["DNS lookup: Azure DNS follows the public name to the privatelink name, and the linked private zone answers with the endpoint private IP"]
    nsg["NSG: the outbound default allows the packet, because the packet stays inside the virtual network"]
    route["Route table: PE /32 system route outranks the 0.0.0.0/0 UDR"]
    pe["Private endpoint: the packet arrives on the endpoint network interface in the workload subnet"]
    store["Storage: the account accepts the call on that private path, and public access is off"]
    app --> dns --> nsg --> route --> pe --> store
```

## What I learned

The name is resolved first, and the longest prefix is what keeps the firewall off this packet.

<!--
**Suggested resume line:** Traced an end-to-end network path in a live Azure environment from workload subnet to a private-endpoint-protected storage account, reading NSG rules, user defined routes, private endpoint configuration and private DNS records with read-only access. Documented why private endpoint system routes bypass a forced-tunnel UDR under longest-prefix matching, and delivered a written explanation to the requesting application team.

**Interview line:** this is the ninety-second story, longest prefix, say it out loud.
-->
