# Task 2: VPC Network and Subnet Plan

Jharokha Tickets — proposed cloud address and routing design.

See [address plan](ADDRESS-PLAN.md), [diagram](network-diagram.svg) and [original project instructions](TASK-KIT-README.md).

## Review questions

1. 10.0.0.0/14 overlaps EX01 Indore head office LAN, EX10 Indore office guest Wi-Fi and EX12 Indore office LAN (old spreadsheet copy).
2. EX07: clear host bits of 10.64.17.9/12 to obtain 10.64.0.0/12. EX11: split the inclusive range into aligned 10.50.0.0/22 and 10.50.4.0/23. EX15: invert wildcard 0.0.3.255 to mask 255.255.252.0, giving 10.20.0.0/22.
3. DR app requires ceil(194 × 1.3) = 253 usable addresses. /24 offers 256 − 5 = 251; /23 offers 507.
4. If zone a fails, prod-app-b loses outbound connectivity despite zone b remaining healthy. Same-zone NAT removes this cross-zone dependency.
5. Routing only the DR data block restricts peering to replication destinations rather than exposing DR app subnets.

## Validation

```sh
python tools/check_plan.py network-plan.json existing-networks-normalised.csv
```

```text
PASS  N1   existing networks normalised: 16/16 rows match
PASS  A1   cloud_aggregate 10.120.0.0/14 is a free private /14
PASS  A2   VPC names, regions and sizes are as required
PASS  A3   VPCs sit inside the aggregate without overlaps
PASS  S1   all 27 required subnets present
PASS  S2   subnets sit inside their VPC and tier block
PASS  S3   no two subnets overlap
PASS  S4   every subnet is big enough and not oversized
PASS  R1   every subnet has exactly one route table
PASS  R2   route targets exist in their VPC
PASS  R3   route destinations are valid
PASS  F01  prod-public-* -> internet : igw
PASS  F02  prod-app-* -> internet : nat-same-zone
PASS  F03  prod-data-* -> internet : no-route
PASS  F04  prod-app-* -> EX01 : tgw
PASS  F05  prod-app-* -> EX04 : tgw
PASS  F06  prod-app-* -> EX05 : pcx-payments
PASS  F07  staging-app-* -> EX05 : no-private-path
PASS  F08  prod-data-* -> tier:dr/data : peer-prod-dr
PASS  F09  dr-data-* -> tier:prod/data : peer-prod-dr
PASS  F10  prod-app-* -> tier:dr/data : no-private-path
PASS  F11  prod-data-* -> tier:dr/app : no-private-path
PASS  F12  staging-app-* -> vpc:prod : no-private-path
PASS  F13  staging-app-* -> vpc:dr : no-private-path
PASS  F14  shared-tools-* -> vpc:prod : tgw
PASS  F15  shared-tools-* -> vpc:dr : tgw
PASS  F16  shared-tools-* -> vpc:staging : tgw
PASS  F17  prod-app-* -> tier:shared/tools : tgw
PASS  F18  staging-app-* -> tier:shared/tools : tgw
PASS  F19  dr-public-* -> internet : igw
PASS  F20  dr-app-* -> internet : nat-same-zone
PASS  F21  dr-app-* -> EX01 : tgw
PASS  F22  staging-app-* -> internet : nat-any
PASS  F23  staging-data-* -> internet : no-route
PASS  F24  prod-data-* -> EX02 : tgw
PASS  F25  shared-vpn-* -> EX03 : tgw
PASS  F26  shared-tools-* -> internet : nat-any
PASS  F27  shared-public-* -> internet : igw
RESULT: 38 checks, 38 PASS, 0 FAIL
```

This is a logical plan, not a deployed cloud environment.
