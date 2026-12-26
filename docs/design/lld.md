# GhostNet — Low-level design

Every device, link, address and policy object. **Built** = configured and tested; **Step N** = planned in that roadmap step.

## Devices

| Hostname | Role | Platform | Status |
|---|---|---|---|
| OPNsense | Edge firewall, NAT, server-zone gateway | OPNsense 26.7, QEMU, 2 GB RAM, 4× e1000 | Built (Phase 2) |
| CORE-SW1 | Core L3 switch, user and management gateways | Arista cEOS-lab 4.36.3.2M (Docker) | Built (Phase 1) |
| NAT1 | Internet uplink | GNS3 NAT node | Built |
| PC1, PC2 | User endpoints | VPCS | Built |
| SRV1 | Server endpoint (placeholder) | VPCS | Built |
| webterm | Admin browser | GNS3 webterm (Firefox, Docker) | Built; moves to VLAN 99 in Step 1 |
| SRV-DNS1 | DNS, DHCP, syslog | Ubuntu | Step 3 |
| NMS1 | Monitoring | LibreNMS | Step 4 |

## VLANs

| VLAN | Name | Subnet | Gateway | Where routed |
|---|---|---|---|---|
| 10 | USERS | 192.168.10.0/24 | 192.168.10.1 | CORE-SW1 SVI |
| 20 | SERVERS | 192.168.20.0/24 | 192.168.20.1 | CORE-SW1 SVI today → **OPNsense em2** in Step 2 (core keeps VLAN 20 at Layer 2 only) |
| 99 | MGMT | 192.168.99.0/24 | 192.168.99.1 | CORE-SW1 SVI (Step 1) |

## Interfaces and addressing

| Device | Interface | Mode / VLAN | IP | Connects to | Status |
|---|---|---|---|---|---|
| OPNsense | em0 (WAN) | routed | DHCP (192.168.42.238/24, gw 192.168.42.1) | NAT1 nat0 | Built |
| OPNsense | em1 (LAN) | routed | 10.0.0.1/30 | CORE-SW1 Et1 | Built |
| OPNsense | em2 (SERVERS) | routed | 192.168.20.1/24 | CORE-SW1 Et6 | Step 2 |
| OPNsense | em3 | — | — | Reserved: CARP/pfsync link | Step 7 |
| CORE-SW1 | Et1 | routed (`no switchport`) | 10.0.0.2/30 | OPNsense em1 | Built |
| CORE-SW1 | Et2 | access VLAN 10 | — | PC1 | Built |
| CORE-SW1 | Et3 | access VLAN 10 | — | PC2 | Built |
| CORE-SW1 | Et4 | access VLAN 20 | — | SRV1 | Built |
| CORE-SW1 | Et5 | access VLAN 10 → **99** | — | webterm | Built; VLAN 99 in Step 1 |
| CORE-SW1 | Et6 | access VLAN 20 | — | OPNsense em2 | Step 2 |
| CORE-SW1 | Et7 | — | — | Spare | — |
| CORE-SW1 | Vlan10 | SVI | 192.168.10.1/24 | USERS gateway | Built |
| CORE-SW1 | Vlan20 | SVI | 192.168.20.1/24 → **removed** | — | Built; removed in Step 2 |
| CORE-SW1 | Vlan99 | SVI | 192.168.99.1/24 | MGMT gateway | Step 1 |

## Host addressing

| Host | IP | Gateway | DNS |
|---|---|---|---|
| PC1 | 192.168.10.11/24 | 192.168.10.1 | 8.8.8.8 → SRV-DNS1 (Step 3) |
| PC2 | 192.168.10.12/24 | 192.168.10.1 | 8.8.8.8 → SRV-DNS1 (Step 3) |
| SRV1 | 192.168.20.10/24 | 192.168.20.1 | 8.8.8.8 |
| SRV-DNS1 | 192.168.20.20/24 | 192.168.20.1 | itself |
| webterm | 192.168.99.50/24 | 192.168.99.1 | 8.8.8.8 |
| NMS1 | 192.168.99.10/24 | 192.168.99.1 | SRV-DNS1 |

## Routing

| Device | Destination | Next hop | Why | Status |
|---|---|---|---|---|
| CORE-SW1 | 0.0.0.0/0 | 10.0.0.1 | Everything not local goes to the firewall (internet and, from Step 2, servers) | Built |
| OPNsense | 0.0.0.0/0 | 192.168.42.1 (WAN DHCP) | Internet | Built |
| OPNsense | 192.168.10.0/24 | CORE_SW1 (10.0.0.2) | Return path to users | Built |
| OPNsense | 192.168.20.0/24 | CORE_SW1 (10.0.0.2) → **removed** | Becomes directly connected on em2 | Built; removed in Step 2 |
| OPNsense | 192.168.99.0/24 | CORE_SW1 (10.0.0.2) | Return path to management | Step 1 |

## Firewall objects (OPNsense)

| Object | Type | Value | Status |
|---|---|---|---|
| CORE_SW1 | Gateway (LAN, not upstream, monitored) | 10.0.0.2 | Built |
| GHOSTNET_INTERNAL | Alias, Network(s) | 192.168.10.0/24, 192.168.20.0/24 | Built (used by Source NAT) |
| NET_USERS | Alias | 192.168.10.0/24 | Step 2 |
| NET_SERVERS | Alias | 192.168.20.0/24 | Step 2 |
| NET_MGMT | Alias | 192.168.99.0/24 | Step 1 |
| PORTS_WEB | Port alias | 80, 443 | Step 2 |
| PORTS_ADMIN | Port alias | 22, 443 | Step 2 |

## NAT

| Rule | Interface | Source | Translation | Status |
|---|---|---|---|---|
| VLAN10/20 to internet | WAN | GHOSTNET_INTERNAL | WAN address | Built |
| Automatic rules | WAN | LAN network, loopback | WAN address | Built |

## Naming conventions

- Devices: `ROLE-SITE#` (CORE-SW1, SRV-DNS1, NMS1; branch devices get `-BR`).
- Interface descriptions say where they go: `TO-OPNSENSE-LAN`, `WEBTERM-ADMIN`.
- Firewall aliases: `NET_` for networks, `PORTS_` for ports, uppercase.
