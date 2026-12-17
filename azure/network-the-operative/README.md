# Network Like an Op

## Scenario

I picked up a ticket from the app team that read:

> "Our new service can reach the customer-data storage account, but I don't understand why or how. Can someone walk me through the network path?"

My job was to trace what actually happens on the network—layer by layer—and reply to the app team with a clear explanation.

## Environment

Live multi-user Azure training tenant, **Operative (Reader)** access only. No writes, no configuration changes, and no need to ask the network team how it was built.

## Investigation

### Stage 1: The VNet

Every network trace starts with figuring out where the traffic comes from. I located the workload subnet inside a larger virtual network, where each subnet owns its own slice of the address space. This workload subnet uses a `/24` CIDR range, with 250 IP addresses remaining available. Because the private endpoint sits inside this same subnet range, storage traffic never has to leave local VNet space.

### Stage 2: The NSG

Next, I inspected the Network Security Group attached to the subnet edge and confirmed an allow-by-exception setup on the inbound side: one custom allow rule at the top, a custom catch-all deny below it, and Azure's non-removable default rules underneath. That single highest-priority allow rule permits inbound TCP traffic on port `443` from one specific IP address. On the outbound side, there are no custom rules at all, so traffic heading toward the storage account simply rides Azure's default outbound rule for intra-VNet communication.

### Stage 3: The Route

From there, I followed outbound packets through the attached route table, which holds a single User-Defined Route (UDR) pointing `0.0.0.0/0` to a virtual appliance. It is a classic forced tunnel: every packet leaving the subnet is supposed to pass through that security appliance for inspection. On paper, it looks like nothing can skip the firewall.

### Stage 4: The Private Endpoint

The storage account has public network access disabled, so it is completely closed off from the internet. The only way in is through a private endpoint placed directly in the workload subnet, with its own NIC and a private IP pulled from that same `/24` range. Deploying that private endpoint also quietly injects its own system route—a `/32`, pointing to that one exact address. Because `/32` is longer than `0.0.0.0/0`, storage-bound packets slip straight past the forced tunnel and head to the endpoint over Microsoft's private backbone instead.

### Stage 5: The Name

Last, I checked the linked private DNS zone in the same resource group and reviewed its record sets under DNS Management. The app never hardcodes an IP address; it simply asks for the storage account by its regular hostname, and Azure DNS follows the public `CNAME` over to the `privatelink` name. Because that private zone is linked to the VNet, it responds with the `A` record pointing at the private endpoint's internal address rather than a public IP—completing the lookup before any data packet leaves the subnet.

## Packet Path

Even though DNS is checked last in the portal, it runs first as a lookup rather than a stop for the data itself:

```mermaid
flowchart LR
    A["App Subnet<br/>Packet starts here"]
    B["DNS Lookup<br/>Azure DNS follows the public CNAME<br/>to the privatelink name, and the<br/>linked private zone answers with<br/>the endpoint's private IP"]
    C["NSG<br/>Filters outbound edge;<br/>default VNet rule allows traffic"]
    D["Route Table<br/>Selects next hop via<br/>longest prefix match"]
    N["Side note:<br/>PE /32 system route outranks<br/>the 0.0.0.0/0 UDR"]
    E["Private Endpoint<br/>VNet NIC bridges packet onto<br/>Microsoft's private backbone"]
    F["Storage<br/>Accepts private connection with<br/>public access disabled"]

    A -. "1. Lookup first" .-> B
    B -. "Returns private IP" .-> A
    A -- "2." --> C
    C -- "3." --> D
    N -.- D
    D -- "4. Bypasses appliance" --> E
    E -- "5. Private backbone" --> F
```

## What Surprised Me

What really caught me off guard is how misleading a route table looks on its own. With a single user-defined route sending `0.0.0.0/0` to a virtual appliance, my first instinct was that nothing leaves the subnet without hitting the firewall—and that a custom route automatically overrides Azure's system routes.

Instead, the private endpoint quietly injects its own `/32` system route for that one exact address. Because Azure checks longest prefix match before caring who created the route, the `/32` beats `0.0.0.0/0`. Storage traffic slips right past the forced tunnel, and the firewall never sees it. It catches real hub-and-spoke teams off guard often enough that Microsoft has a dedicated troubleshooting page for it.

## Ticket Reply

Hi team, 
I traced the path from the workload subnet to the storage account using read-only config in the portal, and your service is reaching it over the intended private setup. When the app asks for storage by name, Azure DNS follows the public `CNAME` to the `privatelink` name, and the linked private DNS zone answers with the private IP of the endpoint sitting inside your own subnet. The packet never leaves the VNet, which is why the NSG's outbound defaults allow it and why public access can stay disabled on the storage account. The firewall doesn't see any of this traffic because the endpoint's injected `/32` system route outranks the `0.0.0.0/0` forced tunnel on longest prefix match, so packets go straight to the endpoint instead of the virtual appliance. That is why it works—no changes needed on your side. 

Cheers, 
Pawel

## What I Would Flag

I would double-check with the network and security teams whether having storage traffic bypass the virtual appliance is intentional. The forced tunnel is there for egress inspection, and a `/32` system route skipping it leaves a blind spot worth verifying.
