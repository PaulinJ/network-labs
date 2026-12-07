# Secure office network with a DMZ

A network for a software company spread over three floors, a server room, a partner department and an ISP. Each department gets its own subnet or VLAN, a staging web server sits in a DMZ, and access rules follow least privilege.

![Topology](topology.png)

## Layout

- **Floor 1:** developers and business analysts, each on its own router and DHCP server
- **Floor 2:** test engineers, UI designers and shared printers and files, on VLANs behind a layer 3 switch
- **Floor 3:** staging web server for client demos (the DMZ)
- **Server room:** central DNS, Syslog and production web server
- **Partner department:** outside users who may reach the staging server only
- **ISP:** ISP router and a web server standing in for google.com

## Addressing

| Network | Subnet | DHCP |
| --- | --- | --- |
| Developers | 192.168.0.32/28 | Local server on floor 1 |
| Business analysts | 192.168.0.48/28 | Local server on floor 1 |
| VLAN 20 test engineers | 192.168.0.64/28 | Central server, relayed with `ip helper-address` |
| VLAN 30 UI designers | 192.168.0.80/28 | Central server, relayed with `ip helper-address` |
| VLAN 40 shared resources | 192.168.0.96/28 | Central server, relayed with `ip helper-address` |
| Partner department | 172.16.10.0/24 | Own server |
| Core and ISP links | /30 point-to-point | None |

The staging server is 192.168.0.114 inside and 203.0.113.1 from outside.

## Access control

| ACL | Where | What it does |
| --- | --- | --- |
| `FLOOR2_ISOLATION` | Layer 3 switch, VLAN 20 and 30 inbound | Blocks test engineers and UI designers from each other; both can reach VLAN 40 |
| `STAGING_INTERNAL` | Shared router, DMZ side | Only the developers' subnet can reach the staging server |
| `STAGING_EXT_IN` | Shared router, outside | Partner hosts reach 203.0.113.1 on ports 80 and 443 only |
| `WAN_PROTECT_IN` | Business analysts' router, WAN | Filters traffic arriving from the ISP side |

Static NAT maps 203.0.113.1 ports 80 and 443 to the staging server.

## Routing and monitoring

- Floor 1 routers run RIPv2; floor 2 VLANs and the core run OSPF area 0.
- The shared router redistributes RIP into OSPF and back.
- A backup link between the shared router and the business analysts' router keeps floor 1 connected if the main link fails.
- Core devices send logs with millisecond timestamps to the Syslog server, and NTP keeps the clocks in step.
- The central DNS server resolves internal names such as `staging.globetech.com` and `production.brightsoft.com`.

## Testing

- DHCP: every department received an address from the right pool.
- DNS: internal names resolved from every floor.
- ACLs: pings between VLAN 20 and 30 failed while both reached VLAN 40; `show access-lists` hit counts confirmed which rule matched.
- DMZ: partner hosts loaded the staging site over HTTP and HTTPS; `show ip nat translations` showed the mapping; other internal subnets were blocked.
- Routing: routes stayed reachable after taking the main floor 1 link down.

## Screenshots

| | |
| --- | --- |
| ![Floor 2 ACL](screenshots/floor2-acl.png) | ![DMZ ACLs](screenshots/staging-acls.png) |
| Floor 2 isolation ACL with hit counts | DMZ access lists |
| ![NAT](screenshots/nat-translations.png) | ![Redistribution](screenshots/ospf-rip-redistribution.png) |
| Static NAT translations | RIP into OSPF redistribution |
| ![Syslog](screenshots/syslog.png) | |
| Syslog server receiving logs | |
