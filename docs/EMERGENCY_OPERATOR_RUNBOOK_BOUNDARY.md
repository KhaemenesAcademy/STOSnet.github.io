# ER-07 — Emergency node operator runbook boundary

Status: **BOUNDARY / FUTURE RUNBOOK SKELETON — NOT AN ACTIVATION PROCEDURE**

This document defines what a future operator runbook may contain and, equally importantly, what it may not do without a separately approved implementation/test window.

It is not a command list for today’s production system.

## Operator principle

The operator may move the system between approved availability states. The operator may not manually manufacture authority when an automated or native authority check fails.

## Before any future emergency activation

A future runbook must require the operator to confirm:

- hardware identity/model matches the approved manifest;
- router/AP configuration revision matches the approved baseline;
- host/service revisions match the approved baseline;
- Gateway bind remains the approved loopback value;
- publication registry matches the approved revision;
- required durable authority state is readable and current;
- rollback instructions are available;
- the test/activation mode is explicitly identified;
- any production-data use has separate approval.

If these checks cannot be completed, protected activation remains HOLD.

## Runbook sections permitted

A future operational runbook may contain:

1. **Power-source connection**
   - owner-approved battery/solar/wind connection sequence;
   - manufacturer-safe operating limits;
   - no security/authority assumptions.

2. **Network foundation verification**
   - router/AP local power-on;
   - local DHCP availability;
   - protected local DNS;
   - guest/admin/service segmentation checks;
   - WAN may remain disconnected.

3. **Host startup verification**
   - host hardware up;
   - expected supervisors/processes only;
   - approved Gateway bind confirmed;
   - unexpected listeners cause STOP/HOLD.

4. **Durable-state verification**
   - readback/revision checks;
   - missing/conflicting state causes HOLD.

5. **Authority dependency verification**
   - identity/policy/revocation/currentness checks according to the separately commissioned authority chain;
   - no local manual override of failed authority.

6. **Transport/publication verification**
   - only separately commissioned STOSnet transport;
   - only approved publication registry;
   - no raw Gateway exposure.

7. **Application availability**
   - restore only preapproved services whose dependencies are READY;
   - preserve Tier 0/1 before optional Tier 3/4 work.

8. **Optional uplink**
   - WAN/cellular/satellite/peer assistance only after local mode is already viable;
   - no automatic authority/publication widening.

9. **Power conservation**
   - follow preapproved service-tier degradation order;
   - no weakened security mode.

10. **Shutdown/recovery**
    - stop unsafe mutations;
    - deterministic shutdown;
    - restart through R0-R9;
    - preserve receipts.

## Runbook actions forbidden without a separate approved gate

A future runbook may not instruct the operator to:

- change the Gateway from loopback to wildcard/LAN;
- add a generic reverse proxy to Gateway 9844;
- disable authentication, revocation, policy, origin/CSRF or storage checks;
- use browser localStorage as authority;
- create an emergency owner account;
- manually mark T03 commissioned;
- convert network/VPN membership into user authority;
- enable WAN port forwarding or public exposure by default;
- accept an unknown binary/service revision;
- continue protected operation after missing durable-state validation;
- bypass a failed recovery phase with a handwritten “PASS”;
- expose OWNER_ADMIN or NATIVE_PRIVATE routes to guests;
- start an uncommissioned service merely because it is designated critical.

## Operator-visible statuses

A future runbook/UI should use bounded status language:

- `READY`
- `HOLD`
- `FAILED_CLOSED`
- `NOT_COMMISSIONED`
- `REDUCED_MODE`
- `LOCAL_ONLY`
- `WAN_PRESENT`
- `PWR-CONSERVE`
- `PWR-CRITICAL`

Avoid ambiguous statuses such as “probably healthy,” “mostly ready,” or “connected therefore authorized.”

## Required operator receipts

A future operator action that changes availability should record:

- action correlation ID;
- operator-approved action category;
- component/service identity;
- expected and observed revision;
- before/after state;
- result;
- failure reason category if any;
- rollback reference.

Do not include secrets or private learner/family content in receipts.

## Emergency usability principle

The system should be easy to operate under stress, but simplification must occur in the **workflow**, not by weakening the authority model.

The desirable future experience is:

```text
connect approved power
  -> verify local network
  -> verify host/recovery state
  -> approved local services become READY
  -> optional WAN if available
```

The operator should not need to understand cryptographic internals to use the system, but the implementation must still enforce them.

## Current boundary

This file is a future-runbook contract only.

It does not:
- authorize commands;
- authorize a live drill;
- authorize solar/wind deployment;
- authorize a router change;
- authorize a listener;
- authorize STOSnet commissioning;
- authorize T03 commissioning.

**STOSnet commissioning remains HOLD. T03 remains HOLD.**
