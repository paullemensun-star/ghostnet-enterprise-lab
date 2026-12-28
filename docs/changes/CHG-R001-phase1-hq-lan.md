# CHG-R001 · Phase 1: HQ LAN (VLANs, SVIs, inter-VLAN routing)

**Retroactive record.** Phase 1 was built before change management started. This record is written on 2026-12-27 from the journal's dated entries; it was not pre-approved.

| Field | Value |
|---|---|
| Change ID | CHG-R001 (retroactive) |
| Roadmap phase | Phase 1 — HQ LAN |
| Requester / implementer | Paul Nsunzu (NetOps) |
| Approver | None at the time (retroactive record) |
| Devices | CORE-SW1 (Arista cEOS), PC1, PC2, SRV1 (VPCS) |
| Change type | Normal (new build) |
| Risk | Low: new network, no existing users |
| Work dates | 2026-12-06 to 2026-12-07; tested 2026-12-07 |
| Window compliance | Not applicable (no window was set; retroactive) |
| Status | Completed |

## Reason
Build the HQ LAN: separate users and servers into VLANs and route between them on the core switch (design decision DR-01).

## Before config
CORE-SW1: factory cEOS config, no VLANs beyond 1, no IP routing. VPCS hosts unconfigured.

## After config
CORE-SW1:
```
+hostname CORE-SW1
+ip routing
+vlan 10
+   name USERS
+vlan 20
+   name SERVERS
+vlan 99
+   name MGMT
+interface Ethernet2-3
+   switchport access vlan 10
+interface Ethernet4
+   switchport access vlan 20
+interface Vlan10
+   ip address 192.168.10.1/24
+interface Vlan20
+   ip address 192.168.20.1/24
```
VPCS:
```
+PC1   ip 192.168.10.11/24 192.168.10.1   save
+PC2   ip 192.168.10.12/24 192.168.10.1   save
+SRV1  ip 192.168.20.10/24 192.168.20.1   save
```

## Verification (actual results, 2026-12-07, from PC1)
| # | Test | Result | Proves |
|---|---|---|---|
| V1 | `ping 192.168.10.12` (PC2) | Replies after re-cabling | Same-VLAN switching |
| V2 | `ping 192.168.10.1` | Replies, TTL 64 | VLAN 10 SVI up |
| V3 | `ping 192.168.20.10` | Replies, TTL 63 | Inter-VLAN routing (one routed hop lowers TTL by 1) |
| V4 | `trace 192.168.20.10` | Hop 1 192.168.10.1, hop 2 SRV1 | Traffic routes through the core SVI |

## Issues during the change
| Issue | Root cause | Fix |
|---|---|---|
| PC1 → PC2 ping failed in the same VLAN; `sh mac address-table` showed 0 MACs | PC2 and SRV1 cabled to the wrong GNS3 ports (cEOS eth0 = Management0, ethN = EthernetN) | Re-cabled, turned on interface labels, re-ran all Phase 1 tests |

## Rollback plan (as it would have been)
`no interface Vlan10`, `no interface Vlan20`, `no ip routing`, VLANs removed, `wr`. Hosts lose connectivity; acceptable for a new build with no users.

## Result and lessons
Completed and tested 2026-12-07. Lesson: verify the physical port before Layer 3, and turn on GNS3 interface labels on every project. Later finding: because the core routes VLAN 10 ↔ VLAN 20, user-to-server traffic bypasses the firewall; fixed by DR-05 in Step 2.
