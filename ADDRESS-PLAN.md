# Task 2: VPC Network and Subnet Plan

Cloud aggregate: `10.120.0.0/14`.

| VPC / tier / subnet | CIDR | Usable | Needed |
|---|---|---:|---:|
| **prod** | 10.120.0.0/16 | — | — |
| Tier: app | 10.120.0.0/20 | — | — |
| prod-app-a | 10.120.0.0/22 | 1019 | 533 |
| prod-app-b | 10.120.4.0/22 | 1019 | 533 |
| prod-app-c | 10.120.8.0/22 | 1019 | 533 |
| Tier: public | 10.120.16.0/24 | — | — |
| prod-public-a | 10.120.16.0/26 | 59 | 52 |
| prod-public-b | 10.120.16.64/26 | 59 | 52 |
| prod-public-c | 10.120.16.128/26 | 59 | 52 |
| Tier: data | 10.120.17.0/25 | — | — |
| prod-data-a | 10.120.17.0/27 | 27 | 24 |
| prod-data-b | 10.120.17.32/27 | 27 | 24 |
| prod-data-c | 10.120.17.64/27 | 27 | 24 |
| **dr** | 10.121.0.0/16 | — | — |
| Tier: app | 10.121.0.0/22 | — | — |
| dr-app-a | 10.121.0.0/23 | 507 | 253 |
| dr-app-b | 10.121.2.0/23 | 507 | 253 |
| Tier: public | 10.121.4.0/26 | — | — |
| dr-public-a | 10.121.4.0/27 | 27 | 26 |
| dr-public-b | 10.121.4.32/27 | 27 | 26 |
| Tier: data | 10.121.4.64/26 | — | — |
| dr-data-a | 10.121.4.64/27 | 27 | 24 |
| dr-data-b | 10.121.4.96/27 | 27 | 24 |
| **staging** | 10.122.0.0/18 | — | — |
| Tier: app | 10.122.0.0/24 | — | — |
| staging-app-a | 10.122.0.0/25 | 123 | 78 |
| staging-app-b | 10.122.0.128/25 | 123 | 78 |
| Tier: public | 10.122.1.0/27 | — | — |
| staging-public-a | 10.122.1.0/28 | 11 | 11 |
| staging-public-b | 10.122.1.16/28 | 11 | 11 |
| Tier: data | 10.122.1.32/27 | — | — |
| staging-data-a | 10.122.1.32/28 | 11 | 8 |
| staging-data-b | 10.122.1.48/28 | 11 | 8 |
| **shared** | 10.122.64.0/22 | — | — |
| Tier: tools | 10.122.64.0/23 | — | — |
| shared-tools-a | 10.122.64.0/24 | 251 | 156 |
| shared-tools-b | 10.122.65.0/24 | 251 | 156 |
| Tier: vpn | 10.122.66.0/26 | — | — |
| shared-vpn-a | 10.122.66.0/27 | 27 | 12 |
| shared-vpn-b | 10.122.66.32/27 | 27 | 12 |
| Tier: public | 10.122.66.64/27 | — | — |
| shared-public-a | 10.122.66.64/28 | 11 | 6 |
| shared-public-b | 10.122.66.80/28 | 11 | 6 |

Sizing: ceil(peak × 1.3); usable = 2^(32 − prefix) − 5. /26 has 59 usable; /22 has 1019 usable.
Production fourth zone: reserved one slot in each tier (1024 + 64 + 32 = 1120 raw addresses); 61056 additional addresses outside tier blocks.

## Growth
Starting with current peak demand, compare each year against usable capacity.
| Subnet | Usable capacity | Peak | Year 1 | Year 2 | Year 3 |
|---|---:|---:|---:|---:|---:|
| prod-app-a | 1019 | 410 | 574 | 804 | 1126 |
| prod-app-b | 1019 | 410 | 574 | 804 | 1126 |
| prod-app-c | 1019 | 410 | 574 | 804 | 1126 |
| prod-public-a | 59 | 40 | 56 | 79 | 110 |
| prod-public-b | 59 | 40 | 56 | 79 | 110 |
| prod-public-c | 59 | 40 | 56 | 79 | 110 |
| prod-data-a | 27 | 18 | 26 | 36 | 50 |
| prod-data-b | 27 | 18 | 26 | 36 | 50 |
| prod-data-c | 27 | 18 | 26 | 36 | 50 |
| dr-app-a | 507 | 194 | 272 | 381 | 533 |
| dr-app-b | 507 | 194 | 272 | 381 | 533 |
| dr-public-a | 27 | 20 | 28 | 40 | 55 |
| dr-public-b | 27 | 20 | 28 | 40 | 55 |
| dr-data-a | 27 | 18 | 26 | 36 | 50 |
| dr-data-b | 27 | 18 | 26 | 36 | 50 |
| staging-app-a | 123 | 60 | 84 | 118 | 165 |
| staging-app-b | 123 | 60 | 84 | 118 | 165 |
| staging-public-a | 11 | 8 | 12 | 16 | 22 |
| staging-public-b | 11 | 8 | 12 | 16 | 22 |
| staging-data-a | 11 | 6 | 9 | 12 | 17 |
| staging-data-b | 11 | 6 | 9 | 12 | 17 |
| shared-tools-a | 251 | 120 | 168 | 236 | 330 |
| shared-tools-b | 251 | 120 | 168 | 236 | 330 |
| shared-vpn-a | 27 | 9 | 13 | 18 | 25 |
| shared-vpn-b | 27 | 9 | 13 | 18 | 25 |
| shared-public-a | 11 | 4 | 6 | 8 | 11 |
| shared-public-b | 11 | 4 | 6 | 8 | 11 |

First capacity breaches: dr-public-a, dr-public-b, staging-public-a, staging-public-b in year 1.
Third region: 10.123.0.0/16; inside aggregate and disjoint from all VPCs and existing networks.

## Explanation
Public subnets host internet-facing load balancers and NAT gateways. Application subnets are private and use NAT for outbound internet access. Each production zone uses its own NAT gateway for resilience. Data subnets have no default internet route. Database replication uses only the remote data tier through peering. Staging has no private route to production, DR or payments. Transit gateway routes provide selected office and shared-service connectivity. Actual deployment also requires security groups, return routes and transit gateway segmentation.