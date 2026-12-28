# GhostNet — Change management

Every change gets a change record **before** it is made: who asked, who approved, the risk, the exact before and after config, the steps, how it is verified and how it is rolled back. Work happens only inside the approved window. After the work, the record gets the real times, evidence and lessons.

Retroactive records (CHG-R…) document phases built before this process started. They are written from the journal's dated entries and are labelled retroactive: they were not pre-approved.

## Change log

| Change ID | Title | Devices | Status | Date |
|---|---|---|---|---|
| [CHG-R001](CHG-R001-phase1-hq-lan.md) | Phase 1: HQ LAN (VLANs, SVIs, inter-VLAN routing) | CORE-SW1, PC1, PC2, SRV1 | Completed (retroactive record) | 2026-12-06 to 2026-12-07 |
| [CHG-R002](CHG-R002-phase2-internet-edge.md) | Phase 2: internet edge (OPNsense, NAT, routes, rules) | OPNsense, CORE-SW1, NAT1, webterm | Completed (retroactive record) | 2026-12-11 to 2026-12-25 |
| [CHG-0001](CHG-0001-mgmt-vlan99.md) | Move admin access to MGMT VLAN 99 | CORE-SW1, webterm, OPNsense | Approved, not started | — |

## Template

Copy this for each new change as `CHG-NNNN-short-name.md`.

```
# CHG-NNNN · <title>

| Field | Value |
|---|---|
| Change ID | CHG-NNNN |
| Roadmap step | Step N |
| Requester | |
| Approver | (lab: self-approved by the owner; production: a second engineer or the CAB) |
| Approval date | |
| Devices | |
| Change type | Standard / Normal / Emergency |
| Risk | Low / Medium / High, and why |
| Approved window | <date, start–end, time zone> |
| Actual start / end | <filled in after> |
| Window compliance | Yes / No (explain any work outside the window) |
| Status | Draft / Approved / In progress / Completed / Rolled back |

## Reason
## Impact during the change
## Before config (exact, from the running config)
## After config (exact; + added, - removed)
## Pre-checks (command, expected, actual)
## Implementation steps (MOP)
## Verification (command, expected, actual evidence)
## Rollback plan (trigger, steps, how to confirm)
## Change history (date, time, action, by)
## Result and lessons
```

A good record names exact commands and outputs. "Applied approved configuration updates" or "verified connectivity" is not enough: the next engineer must be able to see what changed and how it was proven.
