# Enterprise multisite network

A highly available network for a company with a head office in Johannesburg, a regional office in Cape Town and a branch in Potchefstroom. The aim was a network that stays up when one device fails, keeps departments apart and gives staff and guests separate Wi-Fi.

![Topology](topology.png)

## Design

- Hierarchical addressing with VLSM, using 172.16.0.0/16 for the access layer
- VLANs per site and department, with 802.1Q trunks between switches
- OSPF between the three sites
- HSRP on redundant routers, so a failed router does not take the default gateway down
- Redundant routers and layer 3 switches at each site
- NAT/PAT for internet access
- ACLs controlling which departments can reach each other
- Central DHCP for all VLANs
- Wireless LAN controllers managing several access points per site, with separate corporate and guest SSIDs

![Site detail](site-detail.png)

## Testing

- Pings between VLANs and between sites to confirm OSPF routes
- Shutting down the active HSRP router and confirming the standby took over the gateway
- Checking that ACLs blocked the departments they should and allowed the rest
- Connecting wireless clients to both SSIDs and confirming each landed in its own VLAN
