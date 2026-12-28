# GhostNet — Network quick reference

| Owner | Version | Last reviewed | Next review |
|---|---|---|---|
| Paul Nsunzu (NetOps) | 1.1 | 2026-12-27 | After every change record (CHG) is closed, and at least monthly |

One page for whoever is on shift: what is where, how to reach it and how to check it. If anything here differs from the running config, **the running config wins**: fix this page through a change record, and never "fix" a device back to an old value from this page. Full detail is in the [low-level design](../design/lld.md).

## Network overview

| Device | Role | Platform |
|---|---|---|
| **OPNsense** | Edge firewall, Source NAT, server-zone gateway (Step 2) | OPNsense 26.7, QEMU |
| **CORE-SW1** | Core L3 switch, gateways for VLAN 10 and VLAN 99 | Arista cEOS-lab 4.36.3.2M |
| **NAT1** | Simulated internet circuit | GNS3 NAT node |
| **webterm** | Admin browser in the management VLAN | GNS3 webterm (Firefox) |

## Management access

| Device | Management IP | Method | Console fallback | Notes |
|---|---|---|---|---|
| OPNsense | 10.0.0.1 | HTTPS GUI, from MGMT only (Step 2) | GNS3 VNC console, root | SSH added in Step 2 |
| CORE-SW1 | 192.168.99.1 (Vlan99, after CHG-0001) | SSH from MGMT (Step 2) | GNS3 Auxiliary console, then `Cli` | Management0 (GNS3 eth0) not used |
| webterm | 192.168.99.50 (after CHG-0001) | GNS3 VNC (Firefox) | Auxiliary console (shell) | Today 192.168.10.50 |

## IP addressing plan

| VLAN | Name | Network | Gateway | Hosts |
|---|---|---|---|---|
| 10 | USERS | 192.168.10.0/24 | 192.168.10.1 (CORE-SW1) | PC1 .11, PC2 .12 |
| 20 | SERVERS | 192.168.20.0/24 | 192.168.20.1 (CORE-SW1 today → OPNsense em2 in Step 2) | SRV1 .10, SRV-DNS1 .20 (Step 3) |
| 99 | MGMT | 192.168.99.0/24 | 192.168.99.1 (CORE-SW1, CHG-0001) | webterm .50, NMS1 .10 (Step 4) |
| — | Transit | 10.0.0.0/30 | — | OPNsense em1 .1 ↔ CORE-SW1 Et1 .2 |
| — | WAN | DHCP from NAT1 | 192.168.42.1 | OPNsense em0, currently 192.168.42.238 |

## Port map

| Device | Port | Mode / VLAN | Connects to | Status |
|---|---|---|---|---|
| CORE-SW1 | Et1 | Routed, 10.0.0.2/30 | OPNsense em1 (LAN) | Live |
| CORE-SW1 | Et2 | Access VLAN 10 | PC1 e0 | Live |
| CORE-SW1 | Et3 | Access VLAN 10 | PC2 e0 | Live |
| CORE-SW1 | Et4 | Access VLAN 20 | SRV1 e0 | Live |
| CORE-SW1 | Et5 | Access VLAN 10 → 99 (CHG-0001) | webterm eth0 | Live |
| CORE-SW1 | Et6 | Access VLAN 20 | OPNsense em2 (SERVERS) | Step 2 |
| CORE-SW1 | Et7 | — | Spare | — |
| OPNsense | em0 | WAN, DHCP | NAT1 nat0 | Live |
| OPNsense | em1 | LAN, 10.0.0.1/30 | CORE-SW1 Et1 | Live |
| OPNsense | em2 | SERVERS, 192.168.20.1/24 | CORE-SW1 Et6 | Step 2 |
| OPNsense | em3 | Reserved | CARP/pfsync link to the second firewall | Step 7 |

GNS3 tip: on cEOS, GNS3 `eth0` is Management0, so GNS3 `ethN` = EthernetN. Check interface labels before cabling.

## DHCP plan (Step 3)

| Scope | Range | Excluded | Lease | Options |
|---|---|---|---|---|
| USERS (VLAN 10) | 192.168.10.100–192.168.10.200 | .1–.99 (gateway, static devices) and .201–.254 (reserved) | 24 hours | Gateway 192.168.10.1, DNS 192.168.20.20 |
| SERVERS (VLAN 20) | No DHCP: static only | — | — | — |
| MGMT (VLAN 99) | No DHCP: static only | — | — | — |

Server: SRV-DNS1 (192.168.20.20), relayed by CORE-SW1 with `ip helper-address 192.168.20.20` on Vlan10.

## Key services

| Service | Provided by | Status |
|---|---|---|
| Internet access | OPNsense Source NAT (GHOSTNET_INTERNAL → WAN address) | Live |
| DNS | 8.8.8.8 on hosts today → SRV-DNS1 192.168.20.20 | Step 3 |
| DHCP | Static addresses today → SRV-DNS1 with relay | Step 3 |
| Monitoring | OPNsense gateway monitor (pings 10.0.0.2) → LibreNMS NMS1 | Step 4 |

## Internet circuit and escalation

| Item | Value |
|---|---|
| Circuit | Simulated lab circuit: GNS3 NAT node → GNS3 VM → home router 192.168.1.254 → ISP. No real circuit ID (lab). |
| Owner and on-call | Paul Nsunzu (NetOps) |
| Change approval | Change record in [docs/changes](../changes/) before any change |
| Vendor references | OPNsense documentation and forum; Arista EOS documentation |

## Start and stop the lab

1. Start one node at a time: CeOS-1 → OPNsense → webterm → PCs.
2. Stop OPNsense with console option **5) Power off system**, then stop the other nodes.
3. Quit GNS3 with **File → Quit** (the window X can leave gns3server running on port 3080).

## Quick checks

| Check | Command | Healthy result |
|---|---|---|
| Core interfaces | `sh ip int br` (CORE-SW1) | Et1, Vlan10, Vlan99 up/up |
| Core default route | `sh ip route` | `0.0.0.0/0 via 10.0.0.1` |
| Firewall routes | `netstat -rn \| grep 192.168` (OPNsense shell) | Each internal network via 10.0.0.2 on em1 |
| Firewall traffic | Firewall → Log Files → Live View | Pass lines with the rule name |
| NAT | `pfctl -ss \| grep 8.8.8.8` | Inside and translated states paired |
| Host internet | `ping 8.8.8.8`, `trace 8.8.8.8` (VPCS) | 192.168.10.1 → 10.0.0.1 → 192.168.42.1 |
| Webterm address | `ip addr show eth0` (Auxiliary console) | Static address present; if not, `ifup -a` |
