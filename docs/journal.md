# GhostNet Enterprise Lab — Project Journal

2026-12-06 · Paul Nsunzu

## Overview

GhostNet Enterprise Lab is a full company network for a fictional business, GhostNet Corp, built and run entirely inside GNS3. It covers an HQ office, a branch, a firewall edge, servers, and monitoring, and is used for hands-on CCNA preparation.

This journal records the design, every working config, and each problem solved, as evidence of growing network engineering skills.

## Lab platform

The lab runs as Zorin OS → VMware Workstation → GNS3 VM → devices, with every node inside GNS3.

| Layer | Details |
|---|---|
| Host PC | Dell Inspiron 3670, Intel Core i7-9700, Zorin OS |
| GNS3 | 2.2.63 (app and GNS3 VM matched) |
| GNS3 VM | VMware Workstation, 6 vCPUs, about 17.5 GB RAM, nested VT-x on |

| Role | Image | Notes |
|---|---|---|
| L3 switches | Arista cEOS-lab 4.36.3.2M (Docker) | Cisco-like CLI; CLI via Auxiliary console + `Cli` |
| Routers | VyOS rolling (QEMU) | Installed golden image; Juniper-style `set` / `commit` |
| Firewall / edge | pfSense | Planned |
| Servers | Ubuntu Cloud Guest | Planned: DNS, DHCP, LibreNMS, syslog |
| PCs | VPCS | Built into GNS3 |
| CCNA drills | Cisco IOS images | Exact Cisco syntax practice |

Tools: Wireshark (link captures), Ghostty terminal, custom neon GNS3 icon set.

## Target topology

*(Topology diagram: see the project journal.)*

The firewall guards the internet edge, the core switch routes VLANs 10, 20 and 99 through their SVIs, and the WAN router carries OSPF to the branch.

## IP and VLAN plan

HQ uses one /24 per VLAN, with the core switch SVI as each VLAN's gateway at .1.

| VLAN | Name | Network | Gateway (SVI) | Devices |
|---|---|---|---|---|
| 10 | USERS | 192.168.10.0/24 | 192.168.10.1 | PC1 .11, PC2 .12 |
| 20 | SERVERS | 192.168.20.0/24 | 192.168.20.1 | SRV1 .10 |
| 99 | MGMT | 192.168.99.0/24 | 192.168.99.1 | Switch management, LibreNMS (planned) |
| — | Point-to-point links | 10.0.12.0/30 | — | SW1 .1, SW2 .2 (routed-port test) |

## Build phases

Phases 0 and 1 are complete; Phase 2 (internet edge) is next. Tick each phase when its tests pass.

- [x] Phase 0 — Lab platform: GNS3 VM sized, VyOS golden image, cEOS template, icon set
- [x] Phase 1 — HQ LAN: core switch, VLANs 10/20/99, SVIs, inter-VLAN routing
- [ ] Phase 2 — Internet edge: OPNsense firewall, NAT, internet via GNS3 NAT node (in progress)
- [ ] Phase 3 — Servers: Ubuntu DNS and DHCP, DHCP relay on the core
- [ ] Phase 4 — Branch office: WAN link and OSPF between HQ and branch
- [ ] Phase 5 — Monitoring: LibreNMS (SNMP), syslog, NetFlow
- [ ] Phase 6 — Secure access: SSH, central logins (RADIUS/TACACS+), ACLs
- [ ] Phase 7 — Break and fix: link loss, misconfigurations, outages traced from alerts

## Configurations

Configs, saved with `wr`. Add each device's final config here as phases complete.

### cEOS routed-port link (in progress)

SW1 and SW2 joined on Ethernet1 with routed ports; `ip routing` on, `no switchport` before the IP.

```
conf t
hostname SW1
ip routing
int e1
 no switchport
 ip add 10.0.12.1/30
end
wr
```

First ping from SW1 returned 100% loss; see the troubleshooting log. SW2 is identical with `hostname SW2` and `ip add 10.0.12.2/30`. Verify with `sh ip int br`, `sh lldp neighbors`, `ping 10.0.12.2`.

### VyOS routed link (tested)

R1 and R2 joined on eth0; ping 10.0.12.2 succeeded with 0% loss.

```
configure
set system host-name R1
set interfaces ethernet eth0 address 10.0.12.1/30
commit
save
exit
```

### CORE-SW1, Phase 1 (tested 2026-12-07)

```
conf t
hostname CORE-SW1
ip routing
vlan 10
 name USERS
vlan 20
 name SERVERS
vlan 99
 name MGMT
int e2-3
 switchport access vlan 10
int e4
 switchport access vlan 20
int vlan 10
 ip add 192.168.10.1/24
int vlan 20
 ip add 192.168.20.1/24
end
wr
```

VPCS: `ip 192.168.10.11/24 192.168.10.1` (PC1), `ip 192.168.10.12/24 192.168.10.1` (PC2), `ip 192.168.20.10/24 192.168.20.1` (SRV1), then `save`.

Phase 1 test results from PC1, all 0% loss:

| Test | Command | Result | Proves |
|---|---|---|---|
| Same VLAN | `ping 192.168.10.12` | Replies, TTL 64 | Layer 2 switching in VLAN 10 |
| Gateway | `ping 192.168.10.1` | Replies, TTL 64 | VLAN 10 SVI up |
| Other VLAN | `ping 192.168.20.10` | Replies, TTL 63 | Inter-VLAN routing (one routed hop lowers TTL by 1) |
| Path | `trace 192.168.20.10` | Hop 1: 192.168.10.1, hop 2: SRV1 | Traffic routes through the core SVI |

### Internet edge — OPNsense (Phase 2, in progress)

OPNsense 26.7 is installed on disk (UFS) and boots to the console menu; WAN em0 took 192.168.42.238/24 by DHCP from the NAT node; LAN em1 changed from the default 192.168.1.1/24 (same subnet as the home network) to 10.0.0.1/30, no LAN DHCP server; ping 8.8.8.8 from the console: 3/3 replies, ~6 ms (2026-12-11). OPNsense replaces pfSense as the edge firewall. WAN takes DHCP from the GNS3 NAT node; LAN is 10.0.0.1/30 to CORE-SW1 Et1 (10.0.0.2/30).

| Item | Setting |
|---|---|
| Image | OPNsense dvd ISO (amd64) |
| QEMU template | 2 GB RAM, 16 GB disk, 4x e1000 NICs, VNC console (tigervnc-viewer on Zorin) |
| WAN (em0) | DHCP from GNS3 NAT node |
| LAN (em1) | 10.0.0.1/30 |
| CORE-SW1 Et1 | 10.0.0.2/30, `ip route 0.0.0.0/0 10.0.0.1` |
| NAT | Outbound NAT for 192.168.10.0/24 and 192.168.20.0/24 |
| Return routes on OPNsense | 192.168.10.0/24 and 192.168.20.0/24 via 10.0.0.2 |

#### Step 1 — Prepare Zorin

1. Download the OPNsense dvd image, amd64, then decompress it: `bunzip2 OPNsense-26.7-dvd-amd64.iso.bz2`.
2. Install the VNC viewer: `sudo apt install tigervnc-viewer`.
3. GNS3 → Edit → Preferences → General → Console applications → VNC: Custom, `vncviewer %h::%p` (two colons = real port).

#### Step 2 — QEMU template (Preferences → QEMU VMs → New)

| Screen / tab | Setting |
|---|---|
| Server | Run on the GNS3 VM |
| Name | OPNsense |
| QEMU binary | `/usr/bin/qemu-system-x86_64 (v10.2.1)` |
| RAM | 2048 MB (3072 MB during install) |
| Console type | vnc |
| Disk image (hda) | New Image → Create: `OPNsense-hda.qcow2`, qcow2, 16384 MB, preallocation off, other options default |
| CD/DVD | The decompressed `.iso` |
| Boot priority | CD/DVD-ROM then HDD for install; HDD after |
| Network | 4 adapters, e1000 |
| Advanced → Options | `-cpu host`; TPM off, UEFI off, linked base on |
| Category / symbol | Security devices, neon firewall icon |

#### Step 3 — Cabling

1. Drag OPNsense and a NAT node (End devices) onto the canvas; View → Show interface labels.
2. Add a link: OPNsense Ethernet0 (em0, WAN) → NAT nat0.
3. Add a link: OPNsense Ethernet1 (em1, LAN) → CORE-SW1 eth1.

#### Step 4 — Install from the DVD

| Prompt | Answer |
|---|---|
| login / Password | `installer` / `opnsense` |
| Keymap | Continue with default keymap |
| Install type | Install (UFS) |
| RAM warning (2048 MB < 3000 MB) | Cancel and raise RAM to 3072 MB (or Proceed anyway) |
| Disk | ada0 QEMU HARDDISK (16 GB), not cd0 |
| Wipe disk | Yes |
| Final Configuration → Root Password | Set and record it |
| Final Configuration | Complete Install |
| Installation Complete | Halt now |
| Node settings after halt | Boot priority HDD, RAM 2048 MB, ISO removed |

#### Step 5 — Console setup (log in as root)

Interfaces were already correct (LAN = em1, WAN = em0), so option 1 was skipped. Option 2 set the LAN address:

| Prompt | Answer |
|---|---|
| Interface to configure | 1 (LAN) |
| Configure IPv4 via DHCP? | n |
| New LAN IPv4 address | 10.0.0.1 |
| Subnet bit count | 30 |
| Upstream gateway | Enter (none) |
| Configure IPv6 via WAN tracking? | n |
| Configure IPv6 via DHCP6? | n |
| New LAN IPv6 address | Enter (none) |
| Enable DHCP server on LAN? | n |
| Change web GUI to HTTP? | n |
| Generate new self-signed cert? | n |
| Restore web GUI access defaults? | n |

Test: option 7, Ping host `8.8.8.8` → 3/3 replies, ~6 ms.

#### Step 6 — CORE-SW1 link to the firewall (tested 2026-12-11)

```
conf t
interface Ethernet1
 description TO-OPNSENSE-LAN
 no switchport
 ip address 10.0.0.2/30
 no shutdown
exit
ip route 0.0.0.0/0 10.0.0.1
end
wr
```

| Test | Result |
|---|---|
| `sh ip int br` | Ethernet1 10.0.0.2/30 up/up; Vlan10 192.168.10.1/24 and Vlan20 192.168.20.1/24 up/up |
| `sh ip route` | Gateway of last resort S 0.0.0.0/0 via 10.0.0.1, Ethernet1 |
| `ping 10.0.0.1` | 5/5, ~0.7 ms |
| `ping 8.8.8.8` | 5/5, ~3.9 ms (sourced from 10.0.0.2, OPNsense LAN net) |

#### Step 7 — Temporary return routes on OPNsense (2026-12-11)

Console option 8 (Shell). These routes are lost on reboot; they are made permanent in the web GUI later.

```
route add -net 192.168.10.0/24 10.0.0.2
route add -net 192.168.20.0/24 10.0.0.2
netstat -rn | grep 192.168
```

| Test | Result |
|---|---|
| `netstat -rn \| grep 192.168` | 192.168.10.0/24 and 192.168.20.0/24 via 10.0.0.2, UGS, em1; default via 192.168.42.1 on em0 |

#### Step 8 — Admin webterm in VLAN 10 (2026-12-12)

A webterm (Firefox container) inside the lab reaches the OPNsense web GUI at https://10.0.0.1.

```
conf t
interface Ethernet5
 description WEBTERM-ADMIN
 switchport mode access
 switchport access vlan 10
 no shutdown
end
wr
```

| Item | Setting |
|---|---|
| Cable | webterm eth0 → CORE-SW1 eth5 (Ethernet5) |
| Edit config | Static block uncommented (no `#`, no leading space): 192.168.10.50/24, gateway 192.168.10.1, nameserver 8.8.8.8 |
| Manual fallback (Auxiliary console) | `ip addr add 192.168.10.50/24 dev eth0`, `ip link set eth0 up`, `ip route add default via 192.168.10.1` |
| Test | `ping -c 3 192.168.10.1` 3/3; Firefox reached https://10.0.0.1 (self-signed cert, SHA-256 starts DF 83 25 E7) |

#### Step 9 — OPNsense setup wizard (2026-12-12)

| Wizard page | Setting |
|---|---|
| General Information | Hostname OPNsense, domain internal, timezone America/Chicago, DNS 8.8.8.8 and 1.1.1.1, Override DNS off, Unbound resolver on, DNSSEC off |
| Network [WAN] | DHCP; MAC/MTU/MSS/hostname blank; Block RFC1918 off (upstream 192.168.42.x is private); Block bogons on |
| Network [LAN] | 10.0.0.1/30; Configure DHCP server off (a /30 has no spare addresses) |
| Deployment type | Optimize for Multiwan off (one WAN); Automatic DHCP/DNS registration off (no DHCP server); Optimize for IPsec off |
| Set initial password | Left blank (kept root password) |
| Finish | Apply → "Finished initial configuration" |

#### Next steps

- [x] CORE-SW1 Et1: `no switchport`, `ip address 10.0.0.2/30`, `ip route 0.0.0.0/0 10.0.0.1`, `wr`; ping 10.0.0.1
- [ ] OPNsense web GUI access from inside the lab (webterm in VLAN 10, temporary route on OPNsense)
- [ ] Gateway 10.0.0.2 and static routes 192.168.10.0/24 and 192.168.20.0/24 on OPNsense
- [ ] Outbound NAT (hybrid) for VLAN 10 and VLAN 20
- [ ] LAN firewall rule allowing VLAN 10 and VLAN 20 out
- [ ] Test PC1 and SRV1 ping 8.8.8.8; back up config.xml (sanitized for the repo)

## Troubleshooting log

Sixteen issues solved so far; one link issue is still open. Newest first.

| Date | Issue | How it was found | Root cause | Fix |
|---|---|---|---|---|
| 2026-12-12 | Webterm Firefox: Unable to connect to 10.0.0.1 | OPNsense ping 192.168.10.50 got Host Unreachable from 10.0.0.2; CORE-SW1 Et5 in VLAN 10 but no MAC learned and no ARP; GNS3 tooltip showed eth5 cabled to webterm eth0 (MAC there is the switch port's own) | Webterm static IP lines in Edit config were still commented out (#), so the container had no IP and sent nothing; OPNsense return routes also lost on reboot | Re-added OPNsense routes; uncommented the static block; set IP by hand from the Auxiliary console (ip addr add / ip route add); ping 192.168.10.1 OK |
| 2026-12-11 | Static routes entered with gateway 10.0.02; route check failed with "nestat: Command not found" | Read back the shell output; re-adding with 10.0.0.2 returned "route already in table" | Typos: missing dot in the gateway (FreeBSD expanded 10.0.02 to 10.0.0.2), nestat instead of netstat, capital I instead of the \| pipe | Ran netstat -rn \| grep 192.168: both routes via 10.0.0.2 on em1, no change needed |
| 2026-12-11 | Login incorrect for installer/opnsense after first boot from disk | Console banner showed OPNsense.internal booted from disk; four failed logins | The installer account exists only on the live DVD, not the installed system | Logged in as root with the password set at Final Configuration |
| 2026-12-11 | OPNsense installer warned 2048 MB RAM is below the 3000 MB it wants | UFS Configuration warning before disk selection | Live-image install copies the whole file system through RAM | Install completed; use 3072 MB for installs, 2048 MB is enough to run |
| 2026-12-11 | GNS3 app stuck on "Connecting to server 0.0.0.0 on port 3080" | Alerts: "Local server process has stopped" and "GNS3 is already running pid: 88284" | Old gns3server process left running after the app was closed, holding port 3080 | Killed PID 88284, checked port 3080 free, relaunched GNS3; quit with File → Quit from now on |
| 2026-12-11 | GNS3 VM paused; GNS3 could not reach compute (GET /qemu/binaries failed, template lost its QEMU binary) | VMware prompt: disk almost full, free 960 MB; ping to 192.168.1.79 Destination Host Unreachable, curl /v2/version failed | Zorin host disk (/dev/nvme0n1p2) full, so VMware paused the VM holding the GNS3 VM disk | Freed space on Zorin to 32 GB available (86% used), resumed the VM, re-selected qemu-system-x86_64 in the template |
| 2026-12-11 | OPNsense ISO (.iso.bz2) entered as the hda disk image | Reviewed the New QEMU VM template disk screen before finishing | hda is the blank install disk; the ISO belongs on CD/DVD and must be decompressed first | Created new 16 GB qcow2 OPNsense-hda.qcow2; ran bunzip2 on the ISO for the CD/DVD tab |
| 2026-12-07 | PC1 → PC2 ping failed in the same VLAN | `sh mac address-table` showed 0 MACs, so no frames reached the expected ports; compared cables with the cEOS port map | PC2 and SRV1 on the wrong GNS3 ports (cEOS eth0 = Management0, ethN = EthernetN) | Re-cabled, turned on View → Show interface labels, re-ran all Phase 1 pings |
| 2026-12-06 | SW1 → SW2 ping 100% loss (open) | `sh int status` showed every port "connected", even unused ones | Not confirmed; likely the same port offset | Re-check the cable is on eth1 (Ethernet1); verify with `sh lldp neighbors` and `sh ip int br` |
| 2026-12-06 | No CLI in cEOS main console | Typing `Cli` in the main console did nothing | Main console only shows boot output | Auxiliary console, then `Cli` (capital C) |
| 2026-12-06 | Nodes refused: GNS3 2.2.63 vs GNS3 VM 2.2.61 | Read the node-creation error; compared app and VM versions | App upgraded, VM not | Upgraded GNS3 VM from its menu; kept local GRUB config, GRUB on /dev/sda |
| 2026-12-06 | "Linked base" error: image used only once | Error named the project still holding the disk | Node created while linked base was off still owned the base disk | Deleted old nodes in every project, linked base back on |
| 2026-12-06 | vEOS crash and reboot loop | Console showed "kernel crash handler" and watchdog lines; checked RAM, CPU and KVM status | Full VM nested 3 levels deep (Zorin → VMware → GNS3 VM) | 4 GB RAM and `-cpu host`, then replaced vEOS with cEOS (container, ~1 min boot) |
| 2026-12-06 | vEOS would not save config | `wr` returned "Cannot copy to startup-config when ZeroTouch is enabled" | Zero Touch Provisioning blocks saving while enabled | `DISABLE=True` in `/mnt/flash/zerotouch-config`, then `zerotouch disable` |
| 2026-12-06 | GNS3 VM slow for Arista | Reviewed GNS3 VM settings: 2 vCPUs | Too few vCPUs; nested VT-x not confirmed | 6 vCPUs, VT-x/EPT enabled in VMware |
| 2026-12-06 | VyOS appliance import failed (`appliance_id` required) | Confirmed `gns3server --version` matched 2.2.61, ruling out a version mismatch | Registry file in a newer format than GNS3 2.2 | Manual QEMU template from the rolling ISO, installed as a golden image |
| 2026-12-06 | VyOS ping "Network is unreachable" | `show interfaces` showed no IP on eth0; found the `adress` typo error | IP never committed | Correct syntax, `commit`, `save` |

## Skills demonstrated

Each row ties lab work to a CCNA topic or job skill; add rows as phases complete.

| Skill | Evidence in this lab |
|---|---|
| Layer 3 switching | Routed ports (`no switchport`), `ip routing`, SVIs routing VLAN 10 to VLAN 20 (tested) |
| VLANs and IP addressing | VLAN 10/20/99 plan, /24 per VLAN, /30 point-to-point links |
| Multi-vendor CLI | Arista EOS (Cisco-style), VyOS (`set`/`commit`, Juniper-style), Cisco IOS |
| Neighbor discovery | LLDP to verify cabling; CDP vs LLDP difference |
| Spanning Tree | Read MST port states on boot: discarding → learning → forwarding |
| Interface troubleshooting | `sh mac address-table`, `sh int counters`, port mapping, TTL and traceroute to prove routing |
| Virtualization | KVM, nested VT-x, QEMU, Docker containers, golden images, linked clones |
| Linux | SSH/SCP, `docker import`, GNS3 VM upgrade (GRUB and config prompts) |
| Troubleshooting method | Layer-by-layer isolation and root cause, logged above |
