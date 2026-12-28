# CHG-R002 · Phase 2: internet edge (OPNsense, NAT, routes, rules)

**Retroactive record.** Phase 2 was built before change management started. This record is written on 2026-12-27 from the journal's dated entries (Steps 1–14); it was not pre-approved.

| Field | Value |
|---|---|
| Change ID | CHG-R002 (retroactive) |
| Roadmap phase | Phase 2 — Internet edge |
| Requester / implementer | Paul Nsunzu (NetOps) |
| Approver | None at the time (retroactive record) |
| Devices | OPNsense (new), CORE-SW1, NAT1 (new), webterm (new) |
| Change type | Normal (new build) |
| Risk | Medium: changes CORE-SW1 Et1 and adds the default route all VLANs use |
| Work dates | 2026-12-11 to 2026-12-25; verified 2026-12-25 |
| Window compliance | Not applicable (no window was set; retroactive) |
| Status | Completed |

## Reason
Give GhostNet internet access through a stateful firewall with NAT (design decisions DR-02, DR-03, DR-04).

## Before config
CORE-SW1 Et1: unused Layer 2 port, no default route. No firewall, no internet path.

## After config
CORE-SW1:
```
 interface Ethernet1
+   description TO-OPNSENSE-LAN
+   no switchport
+   ip address 10.0.0.2/30
+interface Ethernet5
+   description WEBTERM-ADMIN
+   switchport access vlan 10
+ip route 0.0.0.0/0 10.0.0.1
```
OPNsense 26.7 (new install, UFS):
```
+em0 WAN   DHCP from NAT1 (192.168.42.238/24, gw 192.168.42.1); block bogons on, block RFC1918 off
+em1 LAN   10.0.0.1/30, no DHCP server
+System    hostname OPNsense, domain internal, timezone America/Chicago, DNS 8.8.8.8 and 1.1.1.1
+Gateway   CORE_SW1 10.0.0.2 on LAN, not upstream, monitored
+Routes    192.168.10.0/24 and 192.168.20.0/24 via CORE_SW1
+Alias     GHOSTNET_INTERNAL = 192.168.10.0/24, 192.168.20.0/24
+NAT       Hybrid Source NAT: WAN, source GHOSTNET_INTERNAL -> WAN address
+Rule      LAN pass in, IPv4, any, source GHOSTNET_INTERNAL, destination any, logged ("Allow HQ VLANs out")
```
webterm: static 192.168.10.50/24, gateway 192.168.10.1 (admin browser for the GUI).

## Verification (actual results)
| # | Date | Test | Result |
|---|---|---|---|
| V1 | 2026-12-11 | OPNsense console: ping 8.8.8.8 | 3/3, about 6 ms |
| V2 | 2026-12-11 | CORE-SW1: `ping 10.0.0.1`, `ping 8.8.8.8` | 5/5 each |
| V3 | 2026-12-15 | System → Routes → Status | 192.168.10.0/24 and 192.168.20.0/24 via 10.0.0.2 on em1 |
| V4 | 2026-12-25 | PC1: `ping 8.8.8.8`, `ping google.com` | 5/5 each, google.com resolved |
| V5 | 2026-12-25 | PC1: `trace 8.8.8.8` | 192.168.10.1 → 10.0.0.1 → 192.168.42.1 → 192.168.1.254 → ISP |
| V6 | 2026-12-25 | PC3/SRV1 (VLAN 20): `ping 8.8.8.8`, `ping google.com` | 5/5 each |
| V7 | 2026-12-25 | Live View, States, Sessions | LAN pass "Allow HQ VLANs out", WAN nat, 192.168.10.11 translated to 192.168.42.238 |

## Issues during the change
| Date | Issue | Root cause | Fix |
|---|---|---|---|
| 2026-12-11 | ISO entered as the hda disk | hda is the install disk; ISO belongs on CD/DVD | New 16 GB qcow2, decompressed ISO on CD/DVD |
| 2026-12-11 | GNS3 VM paused, nodes unreachable | Host disk full | Freed space to 32 GB, resumed |
| 2026-12-11 | GNS3 stuck on port 3080 | Old gns3server process | Killed PID, quit with File → Quit |
| 2026-12-11 | Installer RAM warning | Live install copies through RAM | 3072 MB for install |
| 2026-12-11 | installer login failed after install | Account exists only on the DVD | Logged in as root |
| 2026-12-11 | Route typos (10.0.02, nestat) | Typing errors | Verified with netstat |
| 2026-12-12/15 | Webterm had no IP | auto/iface keywords removed with the # marks | Fixed the file, ifup -a |
| 2026-12-25 | Webterm Firefox crashes (open) | Not confirmed (memory suspected) | Under investigation |

## Rollback plan (as it would have been)
CORE-SW1: `no ip route 0.0.0.0/0 10.0.0.1`, `interface Ethernet1` → `no ip address` → `switchport`, `wr`. Shut down OPNsense. Internal routing (Phase 1) keeps working; only internet access is lost.

## Result and lessons
Completed and verified 2026-12-25. Lessons: OPNsense automatic NAT only covers directly connected networks; static routes added in a shell are lost at reboot, so make them permanent in the GUI; check disk space before large installs; check Layer 2 (MAC learned?) before Layer 3. Follow-up: the LAN rule allows any traffic out; Step 2 restricts it.
