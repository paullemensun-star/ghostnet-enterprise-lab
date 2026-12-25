# Phase 2 — Internet edge (OPNsense) — done and verified 2026-12-25

OPNsense 26.7 is installed on disk (UFS) and boots to the console menu; WAN em0 took 192.168.42.238/24 by DHCP from the NAT node; LAN em1 changed from the default 192.168.1.1/24 (same subnet as the home network) to 10.0.0.1/30, no LAN DHCP server; ping 8.8.8.8 from the console: 3/3 replies, ~6 ms (2026-12-11). OPNsense replaces pfSense as the edge firewall. WAN takes DHCP from the GNS3 NAT node; LAN is 10.0.0.1/30 to CORE-SW1 Et1 (10.0.0.2/30).

| Item | Setting |
| --- | --- |
| Image | OPNsense dvd ISO (amd64) |
| QEMU template | 2 GB RAM, 16 GB disk, 4x e1000 NICs, VNC console (tigervnc-viewer on Zorin) |
| WAN (em0) | DHCP from GNS3 NAT node |
| LAN (em1) | 10.0.0.1/30 |
| CORE-SW1 Et1 | 10.0.0.2/30, `ip route 0.0.0.0/0 10.0.0.1` |
| NAT | Outbound NAT for 192.168.10.0/24 and 192.168.20.0/24 |
| Return routes on OPNsense | 192.168.10.0/24 and 192.168.20.0/24 via 10.0.0.2 |

## Step 1 — Prepare Zorin

1. Download the OPNsense dvd image, amd64, then decompress it: `bunzip2 OPNsense-26.7-dvd-amd64.iso.bz2`.
2. Install the VNC viewer: `sudo apt install tigervnc-viewer`.
3. GNS3 → Edit → Preferences → General → Console applications → VNC: Custom, `vncviewer %h::%p` (two colons = real port).

## Step 2 — QEMU template (Preferences → QEMU VMs → New)

| Screen / tab | Setting |
| --- | --- |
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

## Step 3 — Cabling

1. Drag OPNsense and a NAT node (End devices) onto the canvas; View → Show interface labels.
2. Add a link: OPNsense Ethernet0 (em0, WAN) → NAT nat0.
3. Add a link: OPNsense Ethernet1 (em1, LAN) → CORE-SW1 eth1.

## Step 4 — Install from the DVD

| Prompt | Answer |
| --- | --- |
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

## Step 5 — Console setup (log in as root)

Interfaces were already correct (LAN = em1, WAN = em0), so option 1 was skipped. Option 2 set the LAN address:

| Prompt | Answer |
| --- | --- |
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

## Step 6 — CORE-SW1 link to the firewall (tested 2026-12-11)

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
| --- | --- |
| `sh ip int br` | Ethernet1 10.0.0.2/30 up/up; Vlan10 192.168.10.1/24 and Vlan20 192.168.20.1/24 up/up |
| `sh ip route` | Gateway of last resort S 0.0.0.0/0 via 10.0.0.1, Ethernet1 |
| `ping 10.0.0.1` | 5/5, ~0.7 ms |
| `ping 8.8.8.8` | 5/5, ~3.9 ms (sourced from 10.0.0.2, OPNsense LAN net) |

## Step 7 — Temporary return routes on OPNsense (2026-12-11)

Console option 8 (Shell). These routes are lost on reboot; they are made permanent in the web GUI later.

```
route add -net 192.168.10.0/24 10.0.0.2
route add -net 192.168.20.0/24 10.0.0.2
netstat -rn | grep 192.168
```

| Test | Result |
| --- | --- |
| `netstat -rn \| grep 192.168` | 192.168.10.0/24 and 192.168.20.0/24 via 10.0.0.2, UGS, em1; default via 192.168.42.1 on em0 |

## Step 8 — Admin webterm in VLAN 10 (2026-12-12)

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
| --- | --- |
| Cable | webterm eth0 → CORE-SW1 eth5 (Ethernet5) |
| Edit config | Static block uncommented (no `#`, no leading space): 192.168.10.50/24, gateway 192.168.10.1, nameserver 8.8.8.8 |
| Manual fallback (Auxiliary console) | `ip addr add 192.168.10.50/24 dev eth0`, `ip link set eth0 up`, `ip route add default via 192.168.10.1` |
| Test | `ping -c 3 192.168.10.1` 3/3; Firefox reached https://10.0.0.1 (self-signed cert, SHA-256 starts DF 83 25 E7) |

## Step 9 — OPNsense setup wizard (2026-12-12)

| Wizard page | Setting |
| --- | --- |
| General Information | Hostname OPNsense, domain internal, timezone America/Chicago, DNS 8.8.8.8 and 1.1.1.1, Override DNS off, Unbound resolver on, DNSSEC off |
| Network \[WAN\] | DHCP; MAC/MTU/MSS/hostname blank; Block RFC1918 off (upstream 192.168.42.x is private); Block bogons on |
| Network \[LAN\] | 10.0.0.1/30; Configure DHCP server off (a /30 has no spare addresses) |
| Deployment type | Optimize for Multiwan off (one WAN); Automatic DHCP/DNS registration off (no DHCP server); Optimize for IPsec off |
| Set initial password | Left blank (kept root password) |
| Finish | Apply → "Finished initial configuration" |

## Step 10 — Permanent return routes in the GUI (2026-12-15)

Replaces the shell routes from Step 7, which were lost at every OPNsense reboot.

| Page | Setting |
| --- | --- |
| System → Gateways → Configuration | Name CORE\_SW1, interface LAN, IPv4, priority 255, IP 10.0.0.2, Upstream gateway off, Far gateway off |
| System → Routes → Configuration | 192.168.10.0/24 via CORE\_SW1 (VLAN10 USERS); 192.168.20.0/24 via CORE\_SW1 (VLAN20 SERVERS); Apply |
| Test: System → Routes → Status | 192.168.10.0/24 and 192.168.20.0/24 via 10.0.0.2, UGS, em1 |

## Step 11 — Alias for the internal networks (2026-12-15)

| Page | Setting |
| --- | --- |
| Firewall → Aliases → + | Name GHOSTNET\_INTERNAL, type Network(s), content 192.168.10.0/24 and 192.168.20.0/24, description "HQ user and server VLANs"; Save, Apply |
| Result | GHOSTNET\_INTERNAL listed, enabled, type Network(s); reused in the NAT and LAN rules |

## Step 12 — Source NAT for VLAN 10 and VLAN 20 (2026-12-25)

OPNsense 26.7 names outbound NAT “Source NAT”. The automatic rules only cover LAN network (10.0.0.0/30) and loopback, so the VLANs behind the core need a manual rule.

| Page / field | Setting |
| --- | --- |
| Firewall → NAT → Source NAT → Mode | Hybrid Source NAT rule generation; Apply (the + button appears only after applying) |
| Description | VLAN10/20 to internet |
| Interface / Version / Protocol | WAN / IPv4 / any |
| Source address | GHOSTNET\_INTERNAL (Invert off) |
| Destination address / port | any / any |
| Translate source IP / port | WAN address / any; Static-port off |
| Result | Listed under Interface rules: WAN, IPv4, GHOSTNET\_INTERNAL → WAN address |

## Step 13 — LAN firewall rule for the VLANs (2026-12-25)

The default “allow LAN to any” rules only match LAN network (10.0.0.0/30), so traffic from 192.168.10.0/24 and 192.168.20.0/24 was blocked.

| Page / field | Setting |
| --- | --- |
| Firewall → Rules → + | Enabled, description “Allow HQ VLANs out” |
| Interface | LAN (Invert interface off) |
| Filter | Quick on (first match wins), action Pass, direction In, IPv4, protocol any |
| Source / port | GHOSTNET\_INTERNAL / any (Invert source off) |
| Destination / port | any / any |
| Log | On (bell icon in the rules list) |
| Result | Listed under Interface rules after the two default LAN rules; Apply |

## Step 14 — End-to-end test from VLAN 10 (2026-12-25)

PC1 (192.168.10.11/24, gateway 192.168.10.1) reached the internet through the core, OPNsense NAT and the GNS3 NAT node.

| Test on PC1 | Result |
| --- | --- |
| `ip dns 8.8.8.8` | DNS set (was blank) |
| `ping 8.8.8.8` | 5/5, 6–20 ms |
| `ping google.com` | Resolved to 172.253.135.100, 5/5 |
| `trace 8.8.8.8` | 192.168.10.1 (CORE-SW1) → 10.0.0.1 (OPNsense) → 192.168.42.1 (GNS3 NAT) → 192.168.1.254 (home router) → ISP hops |

VLAN 20 test on PC3 (192.168.20.10/24, gateway 192.168.20.1): `ip dns 8.8.8.8`; `ping 8.8.8.8` 5/5, 7–17 ms; `ping google.com` resolved to 142.250.115.101, 5/5. Firewall verification with `ping 8.8.8.8 -t` on PC1:

| Page | What it showed |
| --- | --- |
| Firewall → Log Files → Live View | LAN in pass 192.168.10.11 → 8.8.8.8 “Allow HQ VLANs out”; WAN out nat 192.168.10.11 “nat rule”; WAN out pass 192.168.42.238 → 8.8.8.8 “let out anything from firewall host itself” |
| Firewall → Diagnostics → States | Webterm 192.168.10.50 HTTPS to the internet, Nat column 192.168.10.50 behind 192.168.42.238; 192.168.10.50 → 10.0.0.1:443 by “anti-lockout rule”; gateway monitor ICMP 10.0.0.1 → 10.0.0.2 |
| Firewall → Diagnostics → Sessions | 192.168.10.11 → 8.8.8.8 “Allow HQ VLANs out” paired with 192.168.42.238 → 8.8.8.8 (gateway column 192.168.10.11) |
| System → Configuration → Backups | Download configuration (XML) for an offline copy; not committed to the public repo as-is |

## Next steps

- [x] CORE-SW1 Et1: `no switchport`, `ip address 10.0.0.2/30`, `ip route 0.0.0.0/0 10.0.0.1`, `wr`; ping 10.0.0.1
- [x] OPNsense web GUI access from inside the lab (webterm in VLAN 10)
- [x] Gateway CORE\_SW1 10.0.0.2 and static routes 192.168.10.0/24 and 192.168.20.0/24 on OPNsense
- [x] Source NAT (hybrid) for VLAN 10 and VLAN 20
- [x] LAN firewall rule allowing VLAN 10 and VLAN 20 out
- [x] Test PC1 and PC3 ping 8.8.8.8 and google.com; verify Live View, States and Sessions
- [ ] Download config.xml backup and keep it offline (sanitized summary only in the repo)
- [ ] Find the cause of the webterm crashes (docker stats, free -m, dmesg on the GNS3 VM)
- [ ] Phase 3: Ubuntu DNS/DHCP server in VLAN 20, DHCP relay on CORE-SW1
