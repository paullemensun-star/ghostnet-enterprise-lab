# GhostNet — Change management

Every change to the lab gets a change record **before** it is made, the way production networks are run: what changes, why, the risk, the exact steps, how to verify it and how to roll it back. After the work, the record gets the real results and history.

## Change log

| Change ID | Title | Devices | Status | Date |
|---|---|---|---|---|
| [CHG-0001](CHG-0001-mgmt-vlan99.md) | Move admin access to MGMT VLAN 99 | CORE-SW1, webterm, OPNsense | Approved, not started | — |

## Template

Copy this for each new change as `CHG-NNNN-short-name.md`.

```
# CHG-NNNN · <title>

| Field | Value |
|---|---|
| Change ID | CHG-NNNN |
| Roadmap step | Step N |
| Devices | |
| Change type | Standard / Normal / Emergency |
| Risk | Low / Medium / High, and why |
| Window | <date, start–end> |
| Implementer | Paul Nsunzu (NetOps) |
| Status | Draft / Approved / In progress / Completed / Rolled back |

## Reason
## Impact during the change
## Pre-checks (record the output before changing anything)
## Implementation steps (MOP)
## Verification (expected result for each check)
## Rollback plan
## Change history (date, time, action)
## Result and lessons
```

A good record names the exact commands and expected outputs. "Applied approved configuration updates" is not enough: if something breaks later, the next engineer needs to know exactly what was changed.
