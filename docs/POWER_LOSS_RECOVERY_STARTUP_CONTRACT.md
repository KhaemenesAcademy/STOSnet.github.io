# ER-06 — Deterministic power-loss recovery and startup dependency contract

Date: 2026-12-07  
Mode: **DESIGN / STATIC CONTRACT ONLY**  
Status: **RECOVERY ORDER DEFINED · IMPLEMENTATION HOLD**

This contract defines the future startup and recovery order for an off-grid STOS emergency node after utility loss, battery exhaustion, controlled shutdown, crash, or restored renewable generation.

ER-06 does not reboot hardware, install a supervisor, change boot settings, start/stop services, modify router state, alter Gateway binding, activate renewable equipment, or commission STOSnet/T03.

## Core recovery rule

**Power restoration is not authority restoration.**

A component may be powered and healthy at the process/network level while its protected functions remain unavailable until all required durable state, identity, policy, revocation, route, and publication dependencies have been revalidated.

No stage may infer success merely because a later layer appears reachable.

## Recovery phases

### R0 — ELECTRICAL / HARDWARE STABILITY

Purpose:
- establish that the host/router power path is stable enough to continue startup.

Future evidence may include:
- AC/grid present or renewable/battery supply stable;
- no controller/inverter fault requiring shutdown;
- sufficient reserve to complete startup safely.

Rules:
- no STOS authority decision occurs here;
- power telemetry remains nonauthoritative;
- unstable supply may keep the system in HOLD or SHUTDOWN.

### R1 — LOCAL NETWORK FOUNDATION

Purpose:
- restore only the minimum network substrate required for local operation.

Candidate dependencies:
- router/AP;
- local switching;
- local DHCP;
- protected local DNS;
- trust-zone/firewall policy.

Requirements:
- operate with WAN physically absent;
- preserve OWNER_ADMIN / STOS_SERVICES / EMERGENCY_GUEST / INFRASTRUCTURE isolation;
- no WAN publication;
- no wildcard exposure;
- Gateway `127.0.0.1:9844` remains loopback-only;
- network reachability does not authenticate any user/device.

Failure:
- remain local-network HOLD;
- do not start protected publication merely because a guest obtains a lease.

### R2 — DURABLE STATE INTEGRITY

Purpose:
- validate the durable state required by later protected services.

Required behavior:
- identify exact durable state revision/generation expected by each protected component;
- verify readback before use;
- detect missing, partial, stale, rollback, corrupt, or conflicting state;
- preserve off-controller authority requirements where applicable;
- never promote repository files, browser localStorage, temporary cache, or intake staging to authority.

Failure:
- dependent protected services remain DENY/HOLD;
- public informational content may remain eligible only if independent and safe.

### R3 — IDENTITY / POLICY / REVOCATION DEPENDENCIES

Purpose:
- restore authority prerequisites before protected transport/application publication.

Required checks may include, where already commissioned:
- identity provider available and revision validated;
- policy authority available;
- enrollment state available;
- revocation state fresh;
- current time/expiry semantics trustworthy enough for protected decisions;
- required authority generation/currentness validated.

Rules:
- stale credentials/sessions/peer state are not automatically restored;
- network membership is not identity;
- power state is not authorization;
- unavailable authority means dependent operations deny.

### R4 — STOS NATIVE / PRIVATE DEPENDENCIES

Purpose:
- validate any commissioned private-native components required by an approved service.

Rules:
- Abby/Buddy/Brij/Klik/Daisy or equivalent protected-native chains remain subject to their own commissioning contracts;
- remote/browser evidence cannot substitute for local native proof;
- an uncommissioned native component is not started or promoted by ER-06;
- T03 remains HOLD unless independently commissioned through its own evidence chain.

Failure:
- only dependent protected functions remain unavailable;
- no browser/network fallback is permitted.

### R5 — STOSNET TRANSPORT ELIGIBILITY

Purpose:
- validate the future STOSnet transport only after earlier dependencies pass.

Requirements:
- independently authenticated transport;
- enrollment/revocation checks;
- expected audience/destination binding;
- required durable authority readback;
- explicit operator-approved configuration;
- loopback/LAN scope exactly as separately commissioned.

Rules:
- ER-06 does not authorize LAN binding;
- current source-only v0.7 candidate remains uncommissioned;
- transport success alone never authenticates the STOS application user.

### R6 — LOCAL PUBLICATION FRONT

Purpose:
- restore the explicitly approved local service publication set.

Requirements:
- publication registry revision validated;
- route adapter revision validated;
- route class rechecked;
- exact methods/size/audience/origin/CSRF requirements reloaded;
- segmentation/firewall boundary verified;
- raw Gateway 9844 remains non-published.

Failure:
- protected routes deny;
- no wildcard or generic fallback proxy;
- safe CLASS A informational content may remain available only if independent.

### R7 — ESSENTIAL APPLICATION SERVICES

Purpose:
- restore only commissioned Tier 2 services whose authority and storage dependencies are healthy.

Requirements:
- application/session authentication works independently of portal/network membership;
- logout/revocation remains effective;
- durable state readback completed;
- writes remain disabled if commit/readback safety is uncertain.

Rules:
- no stale session resurrection;
- no automatic owner/admin login;
- no emergency bypass account.

### R8 — STANDARD / OPTIONAL SERVICES

Purpose:
- restore Tier 3/4 workloads after critical dependencies are stable and power policy permits.

Rules:
- background indexing/synchronization/heavy compute starts after protected core;
- startup must be idempotent/restartable;
- failure must not destabilize Tier 0/1/2 services;
- optional services may remain off in CONSERVE/CRITICAL modes.

### R9 — OPTIONAL UPLINK / PEER ASSISTANCE

Purpose:
- restore WAN/cellular/satellite/peer transport only as optional connectivity.

Rules:
- local operation must already be viable without it;
- WAN restoration never widens publication automatically;
- external DNS never replaces protected local records;
- peer/WAN availability does not change STOS authority;
- future peer routes require their own authenticated route policy.

## Dependency rule

A later phase may not become authoritative merely because it starts successfully.

Conceptual dependency order:

```text
R0 power stability
  -> R1 local network foundation
  -> R2 durable-state integrity
  -> R3 identity/policy/revocation
  -> R4 native/private dependencies
  -> R5 STOSnet transport eligibility
  -> R6 publication front
  -> R7 essential applications
  -> R8 standard/optional applications
  -> R9 optional WAN/peer assistance
```

Implementation may parallelize independent nonauthoritative checks later, but authority-dependent transitions must preserve the same dependency semantics.

## Fail-closed startup states

Every phase must resolve to one of:

- `NOT_STARTED`
- `CHECKING`
- `READY`
- `HOLD`
- `FAILED_CLOSED`

Only `READY` dependencies may be consumed by a later protected phase.

A timeout, ambiguous result, missing receipt, stale state, unexpected listener, unexpected route, or revision mismatch resolves to HOLD/FAILED_CLOSED, not READY.

## Recovery receipts

A future implementation must record bounded recovery evidence without secrets.

At minimum:
- boot/recovery correlation ID;
- phase;
- component/service identity;
- expected revision/generation;
- observed revision/generation;
- result;
- monotonic/order marker where available;
- timestamp source classification;
- reason category on HOLD/FAIL;
- operator override reference if one exists.

Never log:
- private keys;
- bearer tokens;
- passwords;
- learner/family private content;
- raw authority secrets.

## Restart idempotence

Each future startup action must be safe to repeat.

Requirements:
- no duplicate enrollment creation;
- no duplicate route publication;
- no duplicate authority grant;
- no duplicate durable mutation solely from restart;
- repeated start requests converge on the same intended state;
- cleanup from a prior failed start is bounded and explicit.

## Revocation and session replay

After restart:
- revoked devices remain revoked;
- logged-out application sessions remain invalid;
- stale peer state does not regain access;
- previous browser cookies are accepted only according to the owning application's current authoritative session rules;
- no recovery process manufactures a replacement session to improve availability.

## Partial recovery

The node may recover partially.

Examples:
- local DHCP/DNS may be READY while protected applications remain HOLD;
- safe public informational pages may be READY while authenticated services remain HOLD;
- local services may be READY while WAN remains unavailable;
- Tier 3/4 services may remain OFF during PWR-CONSERVE.

Partial recovery must be visible as reduced availability, never hidden by weaker authorization.

## Unexpected-state rule

Recovery must fail closed if it detects:
- an unexpected network listener;
- a changed Gateway bind;
- an unapproved published route;
- unknown service revision;
- unexpected admin exposure;
- missing required durable authority;
- conflicting generation/revision;
- stale revocation state;
- unauthorized peer route;
- recovery that would require browser/local cache authority.

## Manual operator override

A future override may choose availability actions such as keeping an optional service off or delaying an uplink.

An override may not:
- mark a failed authority check READY;
- bypass revocation;
- broaden a listener;
- expose an admin/native route;
- promote uncommissioned STOSnet/T03 functionality.

## Current status

**ER-06 RECOVERY CONTRACT: DEFINED**  
**BOOT/SERVICE AUTOMATION: NOT IMPLEMENTED**  
**POWER-LOSS TEST: NOT PERFORMED**  
**LIVE REBOOT/SERVICE CHANGE: FALSE**  
**GATEWAY BIND CHANGE: FALSE**  
**STOSnet COMMISSIONING: HOLD**  
**T03 COMMISSIONING: HOLD**
