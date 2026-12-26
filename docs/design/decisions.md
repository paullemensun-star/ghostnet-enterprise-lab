# GhostNet — Design decision records

Each record states the context, the decision, the alternatives considered and the consequences. These are the "why" answers for an interview.

## DR-01 · Collapsed core with SVIs for inter-VLAN routing
- **Context:** HQ needs routing between VLANs and to the firewall.
- **Decision:** CORE-SW1 runs `ip routing` with an SVI per VLAN (Phase 1).
- **Alternatives:** Router-on-a-stick (one trunk to a router); a separate distribution layer.
- **Why:** SVIs route in switch hardware with no trunk bottleneck; a collapsed core fits a single-building office. A separate distribution layer adds cost and devices with no benefit at this size.
- **Consequences:** The core is a single point of failure until the VRRP pair (Step 7).

## DR-02 · /30 routed transit between core and firewall
- **Context:** The core and firewall need a Layer 3 link.
- **Decision:** 10.0.0.0/30, CORE-SW1 Et1 `no switchport` .2, OPNsense em1 .1.
- **Alternatives:** A /31 (no broadcast, saves addresses); a transit VLAN with SVIs.
- **Why:** A routed port keeps spanning tree off the link and makes the boundary clear. A /30 is supported everywhere and easy to read; a /31 would also work and is common in data centers.
- **Consequences:** OPNsense needs static return routes (or OSPF later) for networks behind the core.

## DR-03 · OPNsense instead of pfSense
- **Context:** The edge firewall must do NAT, stateful rules, logging and later HA and OSPF.
- **Decision:** OPNsense 26.7.
- **Alternatives:** pfSense CE; a commercial firewall trial (FortiGate VM, Palo Alto VM).
- **Why:** Open source with frequent releases, a modern GUI with an API, CARP HA and an FRR plugin for OSPF. Commercial VMs need licences and more RAM.
- **Consequences:** Concepts map to enterprise firewalls (zones, NAT, aliases, HA); menus differ.

## DR-04 · Hybrid Source NAT with an alias
- **Context:** Automatic outbound NAT only covered networks directly connected to OPNsense (10.0.0.0/30), not the VLANs behind the core.
- **Decision:** Hybrid mode with one manual rule: source GHOSTNET_INTERNAL → WAN address.
- **Alternatives:** Manual mode (write every rule); one rule per VLAN.
- **Why:** Hybrid keeps the automatic rules and adds only what is missing. The alias means a new network is one edit, not a new rule.
- **Consequences:** The alias must be updated when networks are added (branch in Step 5).

## DR-05 · Server zone behind the firewall (Option B)
- **Context:** In Phase 1 the core routed USERS ↔ SERVERS itself, so that traffic never crossed the firewall and could not be inspected or logged.
- **Decision:** Move the SERVERS gateway to OPNsense em2 (192.168.20.1). CORE-SW1 keeps VLAN 20 at Layer 2 only.
- **Alternatives:** ACLs on the core SVIs (Option A).
- **Why:** Stateful rules (return traffic handled), full logging in Live View and States, one place for security policy, room for IDS/IPS. At GhostNet's size throughput is not a constraint; security and troubleshooting are.
- **Tradeoffs:** The firewall becomes a throughput limit and a single point of failure (fixed by the CARP pair in Step 7). In a large data center, keep the firewall between trust zones and use switch ACLs or microsegmentation for heavy traffic inside a zone.

## DR-06 · Management VLAN 99 on the core, protected by an ACL
- **Context:** Device management and admin access were in the user VLAN.
- **Decision:** VLAN 99 with a core SVI; an inbound ACL on Vlan99 drops traffic from USERS; firewall rules allow admin access only from NET_MGMT. em3 stays free for HA sync.
- **Alternatives:** Put MGMT behind its own firewall interface (em3); a fully out-of-band management network.
- **Why:** The management VLAN must reach the core's management plane directly, and an ACL is enough to keep users out. This uses both tools where each fits: the firewall between trust zones, an ACL for a simple deny on the switch.
- **Consequences:** ACL changes must be tested from both sides (user blocked, admin allowed).

## DR-07 · Static routing now, OSPF at the branch
- **Context:** HQ has one path to the internet and one firewall.
- **Decision:** Static default on the core, static return routes on OPNsense.
- **Alternatives:** OSPF between core and firewall from day one.
- **Why:** With one path, static routing is simpler and predictable. OSPF is added when there is a second site and a second path (Step 5), where it is needed.
- **Consequences:** Return routes on OPNsense must be kept in step with new VLANs until OSPF.

## DR-08 · Arista cEOS and VyOS as lab platforms
- **Context:** The lab runs nested (Zorin → VMware → GNS3 VM) with about 17.5 GB RAM.
- **Decision:** Arista cEOS (Docker) for switches, VyOS for routers, VPCS for endpoints.
- **Alternatives:** vEOS (crash loops when nested), Cisco IOSv/CSR (heavier).
- **Why:** Containers boot in about a minute and use little RAM; the Arista CLI is Cisco-like; VyOS adds a Juniper-style CLI. Cisco IOS images stay for CCNA syntax drills.
- **Consequences:** Some cEOS quirks (eth0 = Management0 port offset, Auxiliary console for the CLI).
