# GhostNet Enterprise Lab

A full company network for a fictional business, **GhostNet Corp**, built and run entirely in **GNS3** by Paul Nsunzu as hands-on CCNA preparation. Built in phases like a real rollout, with every config and every problem documented.

- 📓 Full build journal: [docs/journal.md](docs/journal.md)
- 🛠️ Troubleshooting log: [docs/troubleshooting.md](docs/troubleshooting.md)
- 🔥 Phase 2 internet edge build: [docs/phase-2-internet-edge.md](docs/phase-2-internet-edge.md)
- 📐 Design package (HLD, LLD, decision records): [docs/design/](docs/design/)
- 🧭 Network quick reference: [docs/ops/quick-reference.md](docs/ops/quick-reference.md)
- 📝 Change records (CHG): [docs/changes/](docs/changes/)
- ⚙️ Device configs: [configs/](configs/)

## Overview

GhostNet Enterprise Lab is a full company network for a fictional business, GhostNet Corp, built and run entirely inside GNS3. It covers an HQ office, a branch, a firewall edge, servers, and monitoring, and is used for hands-on CCNA preparation.

This journal records the design, every working config, and each problem solved, as evidence of growing network engineering skills.

## Build phases

Phases 0, 1 and 2 are complete; Phase 3 (servers) is next. Tick each phase when its tests pass.

- [x] Phase 0 — Lab platform: GNS3 VM sized, VyOS golden image, cEOS template, icon set
- [x] Phase 1 — HQ LAN: core switch, VLANs 10/20/99, SVIs, inter-VLAN routing
- [x] Phase 2 — Internet edge: OPNsense firewall, NAT, internet via GNS3 NAT node (done, tested 2026-12-25)
- [ ] Phase 3 — Servers: Ubuntu DNS and DHCP, DHCP relay on the core
- [ ] Phase 4 — Branch office: WAN link and OSPF between HQ and branch
- [ ] Phase 5 — Monitoring: LibreNMS (SNMP), syslog, NetFlow
- [ ] Phase 6 — Secure access: SSH, central logins (RADIUS/TACACS+), ACLs
- [ ] Phase 7 — Break and fix: link loss, misconfigurations, outages traced from alerts

## Interview-ready roadmap

GhostNet is being built into a Network Engineer case study. Each step proves one interview area.

| Step | Interview area | Build | Status |
|---|---|---|---|
| 1 Design package | Architecture and design | [HLD, LLD, decision records](docs/design/); admin moved to VLAN 99 | In progress |
| 2 Security hardening | Network security | Server zone behind the firewall (OPNsense em2), zone rules, core ACL on Vlan99, SSH, AAA | Planned |
| 3 Servers | Network services | Ubuntu DNS, DHCP, syslog; DHCP relay on CORE-SW1 | Planned |
| 4 Monitoring | Infrastructure monitoring | LibreNMS (SNMP), central syslog, alert rules | Planned |
| 5 Routing and switching | Routing and switching | Access switch, trunks, STP root, OSPF to the branch | Planned |
| 6 Automation | Automation | Python (Arista eAPI/Netmiko) backups, VLAN script, compliance check | Planned |
| 7 High availability | High availability | VRRP core pair, CARP OPNsense pair | Planned |
| 8 Break/fix incidents | Troubleshooting and RCA | Written incident reports | Planned |

## IP and VLAN plan

HQ uses one /24 per VLAN, with the core switch SVI as each VLAN's gateway at .1.

| VLAN | Name | Network | Gateway (SVI) | Devices |
|---|---|---|---|---|
| 10 | USERS | 192.168.10.0/24 | 192.168.10.1 | PC1 .11, PC2 .12 |
| 20 | SERVERS | 192.168.20.0/24 | 192.168.20.1 | SRV1 .10 |
| 99 | MGMT | 192.168.99.0/24 | 192.168.99.1 | Switch management, LibreNMS (planned) |
| — | Point-to-point links | 10.0.12.0/30 | — | SW1 .1, SW2 .2 (routed-port test) |

## Lab platform

The lab runs as Zorin OS → VMware Workstation → GNS3 VM → devices, with every node inside GNS3.

| Layer | Details |
| --- | --- |
| Host PC | Dell Inspiron 3670, Intel Core i7-9700, Zorin OS |
| GNS3 | 2.2.63 (app and GNS3 VM matched) |
| GNS3 VM | VMware Workstation, 6 vCPUs, about 17.5 GB RAM, nested VT-x on |

| Role | Image | Notes |
| --- | --- | --- |
| L3 switches | Arista cEOS-lab 4.36.3.2M (Docker) | Cisco-like CLI; CLI via Auxiliary console + `Cli` |
| Routers | VyOS rolling (QEMU) | Installed golden image; Juniper-style `set` / `commit` |
| Firewall / edge | OPNsense 26.7 (QEMU) | In service: NAT, firewall rules, return routes (Phase 2) |
| Servers | Ubuntu Cloud Guest | Planned: DNS, DHCP, LibreNMS, syslog |
| PCs | VPCS | Built into GNS3 |
| CCNA drills | Cisco IOS images | Exact Cisco syntax practice |

Tools: Wireshark (link captures), Ghostty terminal, custom neon GNS3 icon set.

## Skills demonstrated

Each row ties lab work to a CCNA topic or job skill; add rows as phases complete.

| Skill | Evidence in this lab |
| --- | --- |
| Layer 3 switching | Routed ports (`no switchport`), `ip routing`, SVIs routing VLAN 10 to VLAN 20 (tested) |
| VLANs and IP addressing | VLAN 10/20/99 plan, /24 per VLAN, /30 point-to-point links |
| Multi-vendor CLI | Arista EOS (Cisco-style), VyOS (`set`/`commit`, Juniper-style), Cisco IOS |
| Neighbor discovery | LLDP to verify cabling; CDP vs LLDP difference |
| Spanning Tree | Read MST port states on boot: discarding → learning → forwarding |
| Interface troubleshooting | `sh mac address-table`, `sh int counters`, port mapping, TTL and traceroute to prove routing |
| Virtualization | KVM, nested VT-x, QEMU, Docker containers, golden images, linked clones |
| Linux | SSH/SCP, `docker import`, GNS3 VM upgrade (GRUB and config prompts) |
| Firewall and NAT | OPNsense edge: WAN/LAN design, aliases, hybrid Source NAT, stateful LAN pass rule; verified in Live View, States and Sessions (tested 2026-12-25) |
| Static routing | Default route on CORE-SW1 to 10.0.0.1; return routes and gateway monitoring on OPNsense; traceroute proving the path to the internet |
| Linux and FreeBSD CLI | /etc/network/interfaces, ifup, ip addr/route on the webterm; route, netstat, pfctl on OPNsense |
| Troubleshooting method | Layer-by-layer isolation and root cause, logged above |

---
*This repo mirrors the live project journal and is updated after every lab session.*
