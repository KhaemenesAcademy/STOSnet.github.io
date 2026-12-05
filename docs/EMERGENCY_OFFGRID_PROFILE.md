# STOSnet emergency / off-grid operating profile

Status: **DESIGN / READINESS ONLY — HOLD**

This profile prepares STOSnet for a future battery-backed, renewable-powered emergency network without changing today's working STOS services, listeners, router configuration, host bindings, or authority model.

## Non-disruption rule

Preparation work under this profile must not:
- change the current STOS Gateway binding on `127.0.0.1:9844`;
- add router port forwarding, wildcard listeners, captive-portal authority, or public exposure;
- install, activate, stop, restart, or replace a live network service;
- change DHCP, DNS, firewall, Wi-Fi, VPN, VLAN, or host routing on a production machine;
- migrate credentials, keys, Account Cloud state, learner data, or family data;
- treat network membership as STOS authentication or authority;
- change T03 commissioning state.

All implementation remains behind the existing STOSnet commissioning gates.

## Long-term emergency topology

The intended emergency node is layered:

1. **Power layer**
   - Stored renewable kit may provide solar and wind generation.
   - Battery storage and charge control are hardware dependencies, not STOS authority.
   - STOSnet must tolerate loss or restoration of external AC power.

2. **Local network layer**
   - A router/access point may provide Ethernet and Wi-Fi.
   - Local DHCP/DNS may continue without WAN.
   - Administrative, service, and guest segments should be separable by policy before commissioning.

3. **STOSnet layer**
   - Provides mutually authenticated private transport only after its own commissioning gates pass.
   - Does not replace STOS request/session authentication.
   - Must fail closed when policy, identity, or required durable state is unavailable.

4. **STOS service layer**
   - Existing STOS services remain locally authoritative according to their own contracts.
   - Gateway loopback binding remains unchanged unless separately reviewed and approved.
   - Account Cloud/T03 authority remains independent of network connectivity.

5. **Optional uplink layer**
   - WAN, cellular, satellite, Ethernet, or peer relay may be added when available.
   - Loss of every external uplink must not remove local STOS availability.
   - Availability of an uplink must not grant STOS authority.

6. **Future peer/federation layer**
   - Neighboring emergency nodes may eventually exchange only explicitly authorized traffic.
   - A peer providing upstream Internet must not become authority over another node.
   - Peer enrollment, route publication, revocation, replay resistance, and receipt lineage require separate gates.

## Required operating modes

STOSnet should eventually support these modes without changing the authority model:

| Mode | WAN | Local LAN | STOS local services | Expected state |
| --- | --- | --- | --- | --- |
| Normal | available | available | available | Existing operation preserved |
| Local-only | unavailable | available | available | Emergency intranet continues |
| Renewable reserve | optional | available | critical services only | Load shedding permitted, authority unchanged |
| Peer-assisted | optional through approved peer | available | available | Peer transport is nonauthoritative |
| Recovery | unavailable or unstable | recovering | fail closed until durable state validated | No silent privilege restoration |

## Relationship to existing network repositories

### STOS Private Network Manager (SPNM)
The current Headscale scaffold is useful as a separately reviewable private-network option, but its documented roaming-device design expects an externally reachable coordination path. It therefore must not be treated as the sole zero-WAN emergency control plane.

SPNM remains separate from this profile. No SPNM configuration is changed by this readiness work.

### STOSnet
STOSnet is the candidate sovereign/native emergency transport and policy layer because its existing architecture already requires:
- no public exposure by default;
- Gateway loopback preservation;
- mutually authenticated peers;
- explicit enrollment/revocation;
- fail-closed behavior;
- off-controller durable policy/identity authority;
- recovery evidence.

This profile extends those requirements to complete loss of utility power and WAN.

## Power-aware design requirement

Future power integration must be advisory until separately commissioned. A power monitor may report:
- external AC present/absent;
- battery state;
- generation source availability;
- current load;
- reserve threshold state.

Power telemetry must not authenticate a user, grant network membership, or change STOS authority.

A future load-shedding controller may disable optional services in a predetermined order, but critical identity, policy, storage-consistency, and recovery requirements must fail closed rather than degrade into weaker authorization.

## Discovery and local naming

Future local discovery should be able to function with no public DNS. Any local DNS/mDNS design must:
- remain nonauthoritative for STOS identity;
- avoid DNS-rebinding exposure;
- preserve explicit service allowlists;
- work without external resolvers;
- avoid forcing a Gateway wildcard bind.

## Current classification

**READINESS PROFILE ESTABLISHED — NO RUNTIME CHANGE**

This document does not commission STOSnet, SPNM, Account Cloud, T03, a router, a VPN, a power controller, or an emergency network.
