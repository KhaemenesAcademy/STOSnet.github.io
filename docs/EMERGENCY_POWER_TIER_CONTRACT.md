# ER-05 — Emergency service criticality and power-tier contract

Date: 2026-12-07  
Mode: **DESIGN / STATIC CONTRACT ONLY**  
Status: **POWER-TIER POLICY DEFINED · IMPLEMENTATION HOLD**

This contract defines how a future off-grid STOS emergency node may reduce load as stored energy becomes constrained without weakening identity, authorization, revocation, storage consistency, or recovery guarantees.

ER-05 does not energize the stored wind/solar kit, measure hardware, stop/start any service, change power settings, alter router behavior, install telemetry, or commission STOSnet/T03.

## Core rule

**Power scarcity may reduce availability. It may never reduce security.**

A low battery condition may cause optional functions to disappear. It may not:
- bypass authentication;
- disable revocation;
- weaken policy checks;
- broaden listeners;
- expose OWNER_ADMIN/NATIVE_PRIVATE routes;
- substitute local cache/browser state for authoritative state;
- promote an uncommissioned component into production;
- cause T03 to become commissioned.

## Power-state model

The exact thresholds remain unassigned until the real battery, charge controller, inverter/DC path, router/AP, host and peripheral loads are measured.

### PWR-NORMAL
External power is available, or renewable/battery reserve is comfortably above future measured reserve thresholds.

Expected behavior:
- approved services may operate normally;
- optional uplinks may operate according to their own policies;
- no authority changes.

### PWR-CONSERVE
The node is off-grid or reserve is declining.

Expected behavior:
- optional workloads may be paused;
- high-cost background work may be deferred;
- external uplinks may be duty-cycled if separately approved;
- critical network and authority services remain unchanged if sufficient power exists.

### PWR-CRITICAL
Reserve is near the future protected minimum.

Expected behavior:
- only preapproved critical functions remain eligible;
- noncritical user workloads stop cleanly;
- writes that cannot be durably committed must fail closed;
- no security control is disabled to save energy.

### PWR-RECOVERY
Power has returned or generation has recovered after a critical shutdown.

Expected behavior:
- infrastructure restores in a deterministic sequence;
- protected services remain unavailable until their required durable state and dependencies are revalidated;
- no stale session, route, enrollment or policy state is silently promoted.

### PWR-SHUTDOWN
Safe continued operation cannot be guaranteed.

Expected behavior:
- stop accepting new protected mutations before unsafe write conditions;
- flush/commit only through already-approved durable mechanisms;
- stop services in a documented order;
- preserve a reserve for deterministic shutdown where hardware permits;
- never continue in a degraded authorization mode.

## Service criticality classes

These are **policy classes**, not proof that a named service is currently commissioned.

### TIER 0 — SAFETY / AUTHORITY INTEGRITY

Purpose:
- components required to preserve fail-closed identity, policy, revocation, storage consistency, or deterministic shutdown/recovery.

Examples of roles, not commissioned-service claims:
- authoritative identity/policy readback required by a protected service;
- revocation state required for an active protected channel;
- durable storage transaction/recovery mechanisms;
- minimum supervision needed for safe shutdown/restart.

Rules:
- must never be bypassed to preserve availability;
- if a required Tier 0 dependency is unavailable, dependent protected operations deny;
- an uncommissioned authority component remains unavailable even if classified Tier 0 in future planning.

### TIER 1 — CORE LOCAL NETWORK / ENTRY

Purpose:
- minimum powered infrastructure needed for a useful local emergency LAN.

Candidate roles:
- router/AP local switching and Wi-Fi;
- local DHCP;
- protected local DNS;
- explicitly approved local publication front;
- minimal health/status surface.

Rules:
- remains independent of WAN;
- network membership remains nonauthoritative;
- management remains isolated from guest access;
- raw Gateway 9844 remains loopback-only.

### TIER 2 — ESSENTIAL COMMUNITY SERVICES

Purpose:
- approved low/medium-cost services that provide emergency/community value after Tier 0/1 are healthy.

Candidate roles:
- public emergency instructions;
- selected offline educational resources;
- approved local messaging/bulletin functions;
- explicitly published authenticated applications whose own authority chains are commissioned.

Rules:
- each service requires its own publication and authorization approval;
- a service may be removed from the active set without changing user authority;
- unavailable service must not fall back to a weaker route.

### TIER 3 — STANDARD / PRODUCTIVITY SERVICES

Purpose:
- useful but noncritical workloads.

Candidate roles:
- broad educational catalog access;
- document editing;
- nonessential synchronization;
- larger local applications;
- routine analytics/indexing.

Rules:
- first candidates for suspension during PWR-CONSERVE;
- background work should be deferrable and restartable;
- suspension must not corrupt shared state.

### TIER 4 — HIGH-COST / OPTIONAL SERVICES

Purpose:
- workloads whose energy cost is not justified when reserve is constrained.

Candidate roles:
- heavy compute;
- media transcoding/rendering;
- large batch indexing;
- nonessential AI workloads;
- printers/displays/peripherals where independently switched;
- optional external connectivity equipment.

Rules:
- disabled early in reserve mode unless an operator explicitly chooses otherwise;
- no Tier 4 service may be required for local identity/authorization.

### TIER 5 — EXTERNAL UPLINKS / PEER ASSISTANCE

Purpose:
- satellite, cellular, secondary WAN, or future peer relay.

Rules:
- optional transport only;
- may be duty-cycled or unavailable without changing local authority;
- loss must return the system to local-only operation;
- providing an uplink never grants owner/admin authority.

## Initial degradation order

Until real power measurements exist, only the **relative policy order** is defined:

1. Pause Tier 4 high-cost/optional workloads.
2. Reduce/suspend Tier 3 standard workloads.
3. Reduce Tier 2 to the preapproved essential subset.
4. Duty-cycle or disable Tier 5 external uplinks as policy permits.
5. Preserve Tier 1 local network/entry while safe.
6. Preserve Tier 0 integrity functions while protected operations remain possible.
7. If Tier 0 integrity cannot be preserved, deny protected operations and enter safe shutdown.

This order is not a hardware automation instruction and does not authorize service-control commands.

## Admission control under reserve

A future power-aware controller may refuse to start a new workload when reserve is insufficient.

It may consider:
- measured current draw;
- measured battery state;
- known generation availability;
- service power class;
- protected reserve;
- restart cost.

It may not consider power state as proof of:
- user identity;
- device enrollment;
- STOS authorization;
- T03 authority;
- revocation status;
- policy ALLOW.

## Mutation safety

For any service that writes durable state:

- power-aware shutdown must not interrupt a transaction in a way that promotes partial state;
- if durable commit/readback cannot be guaranteed, new protected mutations must deny;
- a service restart must validate durable state before resuming writes;
- local caches do not become authoritative merely because the node is offline;
- no browser storage becomes authority during low-power operation.

## Telemetry boundary

Future power telemetry may include:
- AC/grid present or absent;
- battery voltage/state of charge where supported;
- input watts;
- output watts;
- solar/wind generation;
- inverter/controller state;
- estimated runtime;
- temperature/fault states where provided by hardware.

Telemetry is advisory until separately commissioned.

A telemetry source may not:
- issue authorization;
- modify identity;
- enroll peers;
- grant routes;
- publish services;
- directly change T03 state.

## Automation boundary

Future automated load shedding requires separate approval and must provide:

- explicit service-to-tier registry;
- bounded commands;
- idempotent stop/start behavior;
- dependency ordering;
- cooldown/hysteresis to prevent flapping;
- operator override;
- audit receipts;
- restart/readback validation;
- rollback path;
- fail-closed behavior if telemetry is stale or contradictory.

No such automation is implemented by ER-05.

## Measurement requirement

Before assigning thresholds, each candidate component must be measured on the actual intended hardware.

At minimum record:
- device model and firmware/OS;
- supply voltage/path;
- idle watts;
- typical active watts;
- observed peak watts;
- startup/inrush behavior where measurable;
- test duration;
- whether WAN was active;
- whether peripherals were attached;
- measurement instrument and uncertainty;
- ambient/storage conditions relevant to battery performance.

Do not substitute marketing maximums for measured operating load.

## Battery/runtime calculations

Future runtime estimates must distinguish:
- nominal battery capacity;
- usable capacity;
- conversion losses;
- reserve margin;
- temperature derating;
- battery aging;
- simultaneous generation;
- startup/peak loads.

No runtime-hours claim is made by ER-05.

## Renewable generation rule

Solar and wind inputs may extend endurance, but generation variability must not be treated as guaranteed capacity.

The system must remain able to:
- shed optional loads when generation drops;
- preserve safe shutdown reserve;
- recover deterministically after charging resumes;
- operate locally with no external Internet.

## Uncommissioned-service rule

A power tier expresses **importance if/when a service is commissioned**. It does not authorize deployment.

Specifically:
- STOSnet remains uncommissioned;
- Account Cloud/T03 remains uncommissioned;
- an uncommissioned service cannot be started merely because it appears in a critical tier;
- production authority still requires its own commissioning evidence.

## Current status

**ER-05 POWER-TIER CONTRACT: DEFINED**  
**POWER MEASUREMENTS: NOT PERFORMED**  
**AUTOMATED LOAD SHEDDING: NOT IMPLEMENTED**  
**RENEWABLE HARDWARE ACTIVATION: FALSE**  
**LIVE SERVICE CHANGES: FALSE**  
**STOSnet COMMISSIONING: HOLD**  
**T03 COMMISSIONING: HOLD**
