# CHG-0001 · Move admin access to MGMT VLAN 99

| Field | Value |
|---|---|
| Change ID | CHG-0001 |
| Roadmap step | Step 1 (design package, lab part) |
| Requester | Paul Nsunzu (NetOps) |
| Approver | Paul Nsunzu, lab owner (self-approved; in production a second engineer or the CAB) |
| Approval date | 2026-12-27 |
| Devices | CORE-SW1, webterm, OPNsense |
| Change type | Normal |
| Risk | Low: adds a new VLAN gateway and route; user VLAN 10 and the internet path are not touched |
| Approved window | To be scheduled (30 minutes, America/Chicago) |
| Actual start / end | — |
| Window compliance | — |
| Status | Approved, not started |

## Reason
The admin browser (webterm) sits in the user VLAN, so admin access to the firewall shares a network with user PCs. Design decision [DR-06](../design/decisions.md) moves admin access to the management VLAN 99.

## Impact during the change
Admin access to the OPNsense GUI is down for about 10 minutes while the webterm moves. No user impact: VLAN 10 and the internet path are unchanged.

## Before config (exact, from the running config)
CORE-SW1 (`sh run int e5`, no Vlan99 interface exists):
```
interface Ethernet5
   description WEBTERM-ADMIN
   switchport access vlan 10
```
webterm `/etc/network/interfaces` (static block):
```
address 192.168.10.50
netmask 255.255.255.0
gateway 192.168.10.1
```
OPNsense System → Routes: 192.168.10.0/24 and 192.168.20.0/24 via CORE_SW1. Aliases: GHOSTNET_INTERNAL only.

## After config (exact; + added, - removed)
CORE-SW1:
```
+interface Vlan99
+   description MGMT-GATEWAY
+   ip address 192.168.99.1/24
 interface Ethernet5
    description WEBTERM-ADMIN
-   switchport access vlan 10
+   switchport access vlan 99
```
webterm:
```
-address 192.168.10.50
+address 192.168.99.50
-gateway 192.168.10.1
+gateway 192.168.99.1
```
OPNsense:
```
+Route    192.168.99.0/24 via CORE_SW1 (10.0.0.2)   "VLAN99 MGMT"
+Alias    NET_MGMT = 192.168.99.0/24 (Network(s))    "Management VLAN"
```

## Pre-checks (record the actual output before changing anything)
| # | Device | Command | Expected now | Actual |
|---|---|---|---|---|
| P1 | CORE-SW1 | `sh ip int br` | Et1, Vlan10, Vlan20 up/up; no Vlan99 | |
| P2 | CORE-SW1 | `sh int status` | Et5 in VLAN 10 | |
| P3 | OPNsense | `netstat -rn \| grep 192.168` | 192.168.10.0/24 and 192.168.20.0/24 via 10.0.0.2 | |
| P4 | PC1 | `ping 8.8.8.8` | Replies (baseline for the user path) | |

## Implementation steps (MOP)
1. **CORE-SW1:** create the MGMT gateway and move Et5.
   ```
   conf t
   interface Vlan99
    description MGMT-GATEWAY
    ip address 192.168.99.1/24
    no shutdown
   interface Ethernet5
    description WEBTERM-ADMIN
    switchport access vlan 99
   end
   wr
   ```
2. **webterm:** Edit config → `address 192.168.99.50`, `gateway 192.168.99.1`; Save; Stop, then Start.
3. **OPNsense console** (option 8, Shell), temporary route so the GUI is reachable: `route add -net 192.168.99.0/24 10.0.0.2`
4. **OPNsense GUI:** System → Routes → Configuration → add `192.168.99.0/24` via CORE_SW1, "VLAN99 MGMT" → Save → Apply.
5. **OPNsense GUI:** Firewall → Aliases → add `NET_MGMT` = `192.168.99.0/24`, "Management VLAN" → Save → Apply. Not added to GHOSTNET_INTERNAL.

## Verification (expected result for each check, with evidence)
| # | Device | Command | Expected | Actual evidence |
|---|---|---|---|---|
| V1 | CORE-SW1 | `sh ip int br` | Vlan99 192.168.99.1/24 up/up | |
| V2 | CORE-SW1 | `sh int status` | Et5 in VLAN 99 | |
| V3 | webterm | `ip addr show eth0`, `ip route` | 192.168.99.50/24, default via 192.168.99.1 | |
| V4 | webterm | `ping -c 3 192.168.99.1`, `ping -c 3 10.0.0.1` | Both 3/3 | |
| V5 | webterm | Firefox `https://10.0.0.1` | OPNsense login page loads | |
| V6 | OPNsense | System → Routes → Status | 192.168.99.0/24 via 10.0.0.2 on em1 | |
| V7 | PC1 | `ping 8.8.8.8` | Still replies (no user impact) | |

## Rollback plan
**Trigger:** V4 or V5 fails and can't be fixed within the window, or V7 fails at any point.
1. CORE-SW1: `conf t` → `interface Ethernet5` → `switchport access vlan 10` → `exit` → `no interface Vlan99` → `end` → `wr`
2. webterm: Edit config back to `192.168.10.50` / gateway `192.168.10.1`; Stop, then Start.
3. OPNsense: delete the 192.168.99.0/24 route and the NET_MGMT alias → Apply.
4. **Confirm:** re-run P1–P4; results must match the pre-check results.

## Change history
| Date & time | Action | By |
|---|---|---|
| 2026-12-27 | Record written and approved | Paul Nsunzu |

## Result and lessons
To be filled in after the change.
