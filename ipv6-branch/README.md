# IPv6 branch LAN

A branch office LAN moved from IPv4 to IPv6: one router, two switches and four PCs.

## Addressing

| Device | Address | Gateway |
| --- | --- | --- |
| Router, left LAN interface | 2001:DB8:A::1/64 | |
| Router, right LAN interface | 2001:DB8:B::1/64 | |
| PC1 | 2001:DB8:A::10/64 | 2001:DB8:A::1 |
| PC2 | 2001:DB8:A::11/64 | 2001:DB8:A::1 |
| PC3 | 2001:DB8:B::10/64 | 2001:DB8:B::1 |
| PC4 | 2001:DB8:B::11/64 | 2001:DB8:B::1 |

`ipv6 unicast-routing` is enabled on the router so traffic passes between the two networks.

## Testing

Pings from each PC to the other LAN succeeded, and `show ipv6 interface brief` on the router showed both interfaces up with the right addresses.
