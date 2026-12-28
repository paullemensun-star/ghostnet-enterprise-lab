# GhostNet — Network quick reference

One page for whoever is on shift: what is where, how to reach it and how to check it. Details live in the [low-level design](../design/lld.md). Last updated 2026-12-27.

## Network overview

| Device | Role | Management access |
|---|---|---|
| **OPNsense** (26.7) | Edge firewall, Source NAT, server-zone gateway (Step 2) | GUI `https://10.0.0.1` from MGMT · console: GNS3 VNC |
| **CORE-SW1** (Arista cEOS) | Core L3 switch, gateways for VLAN 10 and 99 | GNS3 Auxiliary console, then `Cli` |
| **NAT1** | Internet uplink (GNS3 NAT node) | — |
| **webterm** | Admin browser | GNS3 VNC (Firefox) · shell: Auxiliary console |

## IP addressing plan

| VLAN | Name | Network | Gateway | Notes |
|---|---|---|---|---|
| 10 | USERS | 192.168.10.0/24 | 192.168.10.1 (CORE-SW1) | PC1 .11, PC2 .12 |
| 20 | SERVERS | 192.168.20.0/24 | 192.168.20.1 (CORE-SW1 → OPNsense em2 in Step 2) | SRV1 .10, SRV-DNS1 .20 (Step 3) |
| 99 | MGMT | 192.168.99.0/24 | 192.168.99.1 (CORE-SW1) | webterm .50, NMS1 .10 (Step 4) |
| — | Transit | 10.0.0.0/30 | — | OPNsense em1 .1 ↔ CORE-SW1 Et1 .2 |
| — | WAN | DHCP from NAT1 | 192.168.42.1 | OPNsense em0, currently 192.168.42.238 |

## Key services

| Service | Provided by | Status |
|---|---|---|
| Internet access | OPNsense Source NAT (GHOSTNET_INTERNAL → WAN address) | Live |
| DNS | 8.8.8.8 set on hosts → SRV-DNS1 192.168.20.20 | Step 3 |
| DHCP | Static addresses today → SRV-DNS1 with relay on CORE-SW1 | Step 3 |
| Monitoring | OPNsense gateway monitor (pings 10.0.0.2) → LibreNMS NMS1 | Step 4 |

## Start and stop the lab

1. Start one node at a time: CeOS-1 → OPNsense → webterm → PCs.
2. Stop OPNsense with console option **5) Power off system**, then stop the other nodes.
3. Quit GNS3 with **File → Quit** (the window X can leave gns3server running on port 3080).

## Quick checks

| Check | Command | Healthy result |
|---|---|---|
| Core interfaces | `sh ip int br` (CORE-SW1) | Et1, Vlan10, Vlan99 up/up |
| Core default route | `sh ip route` | `0.0.0.0/0 via 10.0.0.1` |
| Firewall routes | `netstat -rn \| grep 192.168` (OPNsense shell) | Each VLAN via 10.0.0.2 on em1 |
| Firewall traffic | Firewall → Log Files → Live View | Pass lines with the rule name |
| NAT | `pfctl -ss \| grep 8.8.8.8` | Inside and translated states paired |
| Host internet | `ping 8.8.8.8`, `trace 8.8.8.8` (VPCS) | 192.168.10.1 → 10.0.0.1 → 192.168.42.1 |
| Webterm address | `ip addr show eth0` (Auxiliary console) | Static address present; if not, `ifup -a` |
