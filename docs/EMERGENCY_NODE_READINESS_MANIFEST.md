# ER-07 — Emergency node readiness manifest

Date: 2026-12-07  
Mode: **CONSOLIDATED READINESS MANIFEST / NO COMMISSIONING**  
Status: **PLANNING BASELINE CONSOLIDATED · IMPLEMENTATION HOLD**

This manifest consolidates the non-disruptive emergency/off-grid preparation completed in ER-01 through ER-06. It does not commission STOSnet, Account Cloud/T03, a router, a portal, a power controller, renewable hardware, peer federation, or any new listener.

## Current baseline

The current emergency-readiness track has established six bounded contracts:

| Bubble | Contract | Current result |
| --- | --- | --- |
| ER-01 | Emergency/off-grid operating profile | Long-term zero-WAN architecture defined; no runtime change |
| ER-02 | Zero-WAN infrastructure inventory | Present source boundaries and implementation gaps classified |
| ER-03 | Offline naming and segmentation | Trust zones, local naming and WAN-loss/restoration invariants defined |
| ER-04 | Local service publication and portal | Explicit publication boundary; raw Gateway remains non-published |
| ER-05 | Power tiers | Power states, service criticality and degradation order defined |
| ER-06 | Power-loss recovery | Deterministic R0-R9 startup/recovery dependency order defined |

These are readiness/design artifacts only. They do not replace commissioning evidence.

## Non-negotiable invariants

The following remain in force across the entire emergency profile:

- production Gateway `127.0.0.1:9844` remains loopback-only;
- no generic reverse proxy to Gateway 9844;
- no WAN exposure, wildcard listener, port forward, or guest/admin collapse by default;
- network membership is not STOS identity or authorization;
- DHCP lease, source IP, SSID/VLAN membership, captive-portal state, VPN membership, peer route, power state, DNS success, or local discovery never grant STOS authority;
- browser localStorage is never authoritative;
- remote/browser evidence does not become Abby private IPC or Buddy OS/HYBRID proof;
- protected publication remains explicit, bounded and default-deny;
- revocation, policy, storage integrity and durable-state validation remain required when applicable;
- power scarcity may reduce availability but may not weaken security;
- recovery must revalidate durable state and authority before protected services resume;
- an uncommissioned service remains unavailable regardless of power tier or recovery phase;
- T03 commissioning state is unaffected by emergency-network readiness work.

## Logical emergency architecture

```text
renewable generation / battery
        |
reviewed router / AP / switching
        |
local DHCP + protected local DNS
        |
segmented trust zones
        |
future commissioned STOSnet transport
        |
explicit local publication front
        |
independent STOS application/session authority
        |
approved local services
        |
optional WAN / cellular / satellite / peer relay
```

Outside connectivity remains optional transport. Local authority remains local.

## Trust zones

The current logical zone model is:

- `OWNER_ADMIN`
- `STOS_SERVICES`
- `EMERGENCY_GUEST`
- `INFRASTRUCTURE`
- `PEER_TRANSIT`
- `WAN_UNTRUSTED`

Cross-zone policy is default deny unless explicitly allowlisted.

## Publication classes

The current service-publication model is:

- **CLASS A — PUBLIC_INFORMATIONAL**
- **CLASS B — AUTHENTICATED_APPLICATION**
- **CLASS C — OWNER_ADMIN**
- **CLASS D — NATIVE_PRIVATE**
- **CLASS E — FORBIDDEN_UNTIL_SEPARATE_REVIEW**

Unclassified routes default to CLASS E / DENY.

## Power states

The current power-state model is:

- `PWR-NORMAL`
- `PWR-CONSERVE`
- `PWR-CRITICAL`
- `PWR-RECOVERY`
- `PWR-SHUTDOWN`

Thresholds are intentionally unassigned until actual hardware is measured.

## Service criticality tiers

The current criticality model is:

- Tier 0 — safety / authority integrity
- Tier 1 — core local network / entry
- Tier 2 — essential community services
- Tier 3 — standard / productivity services
- Tier 4 — high-cost / optional services
- Tier 5 — external uplinks / peer assistance

Tier assignment expresses planning importance only. It is not deployment authorization.

## Recovery phases

The current deterministic recovery dependency order is:

1. R0 — electrical / hardware stability
2. R1 — local network foundation
3. R2 — durable-state integrity
4. R3 — identity / policy / revocation dependencies
5. R4 — native / private dependencies
6. R5 — STOSnet transport eligibility
7. R6 — local publication front
8. R7 — essential application services
9. R8 — standard / optional services
10. R9 — optional uplink / peer assistance

Only READY dependencies may be consumed by later protected phases.

## Planning readiness

The following work is now sufficiently defined to support future implementation planning:

- router-neutral offline DHCP/DNS requirements;
- trust-zone and default-deny segmentation intent;
- guest/publication boundary;
- service publication classes and registry requirements;
- power service tiers and degradation order;
- deterministic restart/recovery ordering;
- hardware measurement evidence requirements;
- future negative-test expectations.

This means architecture planning can proceed without touching today’s working system.

## Still HOLD

The following are not proven/commissioned by ER-01 through ER-07:

- a production LAN-bound STOSnet transport;
- authenticated device enrollment/revocation on a live emergency LAN;
- off-controller durable STOSnet authority readback;
- local DHCP implementation selection;
- protected local DNS implementation selection;
- router/AP/segmentation/firewall implementation selection;
- local portal implementation;
- service publication adapter implementation;
- measured router/host/power draw;
- renewable hardware model inventory;
- automated load shedding;
- real power-loss/recovery execution;
- satellite/cellular failover;
- peer-assisted federation;
- production source/binary/runtime lineage for an emergency node;
- STOSnet commissioning;
- Account Cloud/T03 commissioning.

## Future evidence ladder

Future work should continue in bounded increments:

### Stage A — static hardware/software inventory
- record actual router/AP model and firmware;
- record actual power hardware model/chemistry/controller information;
- record candidate STOS host hardware and supply path;
- identify locally controllable DHCP/DNS/firewall/segmentation capabilities;
- no deployment changes required.

### Stage B — isolated synthetic configuration proof
- build disposable/synthetic router-neutral policy examples;
- validate expected DHCP/DNS/segmentation/publication rules without production cutover;
- no live STOS authority.

### Stage C — owner-approved isolated network test
- physically separate or tightly bounded test network;
- no production family/student data;
- validate WAN-disconnected local networking and negative access cases;
- preserve current production STOS operation.

### Stage D — power measurement
- measure actual host/router loads;
- inventory renewable hardware;
- assign reserve thresholds only after measurement;
- no production load shedding until separately reviewed.

### Stage E — recovery exercise
- perform isolated shutdown/restart;
- validate R0-R9 dependencies and receipts;
- test partial recovery and fail-closed behavior.

### Stage F — commissioning review
- reconcile all existing STOSnet commissioning gates;
- prove source/runtime lineage;
- prove rollback;
- obtain explicit owner approval.

No stage may silently skip required evidence because a later test happens to work.

## Operator stop conditions

Stop the emergency-readiness procedure and keep protected services HOLD if any of the following occurs:

- unexpected listener;
- unexpected Gateway bind;
- unexpected route publication;
- missing durable authority;
- stale/unknown revocation state;
- identity/policy revision mismatch;
- unknown service binary/revision;
- guest access to owner/admin/native-private surface;
- WAN publication not explicitly approved;
- power telemetry contradictory/stale when automation depends on it;
- recovery would require local browser/cache authority;
- rollback path is unknown.

## Current status

**ER-07 READINESS MANIFEST: CONSOLIDATED**  
**IMPLEMENTATION CUTOVER: FALSE**  
**LIVE NETWORK CHANGE: FALSE**  
**POWER HARDWARE ACTIVATION: FALSE**  
**STOSnet COMMISSIONING: HOLD**  
**T03 COMMISSIONING: HOLD**
