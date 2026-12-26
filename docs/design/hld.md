# GhostNet — High-level design

**GhostNet Corp** is a fictional company with one HQ office (users, servers, IT management) and, later, one branch office. The network must give users reliable internet and server access, keep servers and management traffic protected, and be monitored, automated and resilient.

## Business requirements

| # | Requirement | How the design meets it |
|---|---|---|
| R1 | Users reach the internet and company servers | Core switch routes the user VLAN; OPNsense NATs internet traffic |
| R2 | Servers are protected from user devices | Server zone sits behind the firewall (OPNsense em2), not on the core switch |
| R3 | Device management is isolated | Management VLAN 99; users blocked by an ACL on the core SVI; admin access only from VLAN 99 |
| R4 | Problems are found before users report them | LibreNMS (SNMP), central syslog, firewall logs, gateway monitoring |
| R5 | No single failure takes HQ offline | VRRP core pair and CARP firewall pair (Step 7) |
| R6 | Branch office connects to HQ | WAN link with OSPF area 0 (Step 5) |
| R7 | Changes are repeatable and backed up | Python config backups and scripts to GitHub (Step 6) |

## Security zones

| Zone | Network | Gateway | Members | Trust |
|---|---|---|---|---|
| INTERNET | — | — | Everything outside GhostNet | Untrusted |
| TRANSIT | 10.0.0.0/30 | — | OPNsense em1 ↔ CORE-SW1 Et1 | Infrastructure |
| USERS | 192.168.10.0/24 (VLAN 10) | CORE-SW1 SVI .1 | PC1, PC2 | Low |
| SERVERS | 192.168.20.0/24 (VLAN 20) | **OPNsense em2 .1** (Step 2) | SRV1, Ubuntu DNS/DHCP/syslog | High |
| MGMT | 192.168.99.0/24 (VLAN 99) | CORE-SW1 SVI .1 | Admin webterm, LibreNMS, device management | Highest |

## Traffic policy (zone matrix)

Rows are the source zone, columns the destination. Everything not listed is denied and logged.

| From \ To | INTERNET | USERS | SERVERS | MGMT | Firewall itself |
|---|---|---|---|---|---|
| **USERS** | HTTP/HTTPS, DNS, NTP | — (same VLAN) | DNS, DHCP relay, HTTP/HTTPS | Denied (core ACL) | Denied |
| **SERVERS** | Updates: HTTP/HTTPS, DNS, NTP | Replies only (stateful) | — | Syslog/SNMP replies only | Denied |
| **MGMT** | Denied | Denied | SSH, SNMP, HTTPS | — | HTTPS, SSH |
| **INTERNET** | Denied (no inbound) | Denied | Denied | Denied | Denied |

## Target topology (end of Step 2)

```mermaid
flowchart TB
  NET((Internet<br/>GNS3 NAT node))
  FW[OPNsense 26.7<br/>em0 WAN DHCP<br/>em1 10.0.0.1/30<br/>em2 192.168.20.1/24<br/>em3 reserved: HA sync]
  CORE[CORE-SW1 · Arista cEOS<br/>Et1 10.0.0.2/30<br/>SVI Vlan10 .1 · SVI Vlan99 .1<br/>VLAN 20 L2 only]
  U[USERS · VLAN 10<br/>PC1 .11 · PC2 .12]
  S[SERVERS · VLAN 20<br/>SRV1 .10 · Ubuntu DNS/DHCP]
  M[MGMT · VLAN 99<br/>webterm .50 · LibreNMS]
  NET -- em0 --- FW
  FW -- "em1 ↔ Et1 /30 transit" --- CORE
  FW -- "em2 ↔ Et6 access VLAN 20" --- CORE
  CORE --- U
  CORE --- S
  CORE --- M
```

## Key traffic flows

| Flow | Path | Policy point |
|---|---|---|
| PC1 → internet | PC1 → Vlan10 SVI → Et1 → OPNsense em1 → NAT → em0 | OPNsense LAN rule + Source NAT |
| PC1 → SRV1 | PC1 → Vlan10 SVI → Et1 → OPNsense em1 → em2 → SRV1 | OPNsense LAN rule (stateful, logged) |
| Admin → OPNsense GUI | webterm → Vlan99 SVI → Et1 → OPNsense em1:443 | OPNsense rule: MGMT → firewall HTTPS |
| PC1 → MGMT | Blocked at CORE-SW1 Vlan99 ACL | Core ACL (inbound on SVI) |

## Roadmap

| Step | Adds | Status |
|---|---|---|
| 1 Design package | These documents; admin moved to VLAN 99 | In progress |
| 2 Security hardening | Server zone on em2, zone matrix rules, core ACL on Vlan99, SSH, AAA | Planned |
| 3 Servers | Ubuntu DNS, DHCP, syslog; DHCP relay on CORE-SW1 | Planned |
| 4 Monitoring | LibreNMS, syslog, alert rules | Planned |
| 5 Routing & switching | Access switch, trunks, STP root, OSPF to branch | Planned |
| 6 Automation | Python backups, VLAN script, compliance check | Planned |
| 7 High availability | VRRP core pair, CARP OPNsense pair | Planned |
| 8 Break/fix incidents | RCA incident reports | Planned |
