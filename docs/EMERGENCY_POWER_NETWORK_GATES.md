# Emergency power and zero-WAN readiness gates

Status: **ALL HOLD**

These gates are additive to `docs/COMMISSIONING_GATES.md`. Passing them cannot bypass any existing STOSnet, STOS, Account Cloud, or T03 authority gate.

## Phase E0 — documentation-only preparation

- [x] E0.1 Preserve current Gateway loopback binding requirement.
- [x] E0.2 Preserve network-membership-is-not-STOS-authentication rule.
- [x] E0.3 Separate optional WAN from local service availability in architecture.
- [x] E0.4 Record renewable power as infrastructure, never authority.
- [x] E0.5 Require non-disruptive preparation before any live network experiment.

Result: **DESIGN READY FOR READ-ONLY INVENTORY ONLY.**

## Phase E1 — power inventory

- [ ] E1.1 Record solar, wind, battery, controller, inverter/DC-output model information from owner-provided hardware labels or manuals.
- [ ] E1.2 Record manufacturer storage/maintenance requirements without energizing production STOS equipment.
- [ ] E1.3 Measure actual idle and active draw of candidate STOS host/router hardware during an owner-approved test window.
- [ ] E1.4 Define critical, standard, and optional service power tiers.
- [ ] E1.5 Define reserve thresholds and shutdown/restart ordering.
- [ ] E1.6 Prove power telemetry cannot grant identity, network membership, or STOS authority.

## Phase E2 — zero-WAN local network

- [ ] E2.1 Inventory the candidate router/AP offline DHCP and local DNS capabilities.
- [ ] E2.2 Prove local clients can obtain addresses with every WAN interface disconnected.
- [ ] E2.3 Prove local naming works without public DNS.
- [ ] E2.4 Prove router administration is unreachable from the guest segment.
- [ ] E2.5 Prove client isolation or equivalent segmentation between untrusted guests.
- [ ] E2.6 Prove the STOS service allowlist is narrower than general host/LAN access.
- [ ] E2.7 Prove loss/restoration of WAN does not alter local authorization state.

## Phase E3 — STOSnet private transport

- [ ] E3.1 Complete all existing STOSnet commissioning gates that precede live transport.
- [ ] E3.2 Prove mutually authenticated peer identity without public coordination services.
- [ ] E3.3 Prove enrollment and revocation with synthetic identities.
- [ ] E3.4 Prove replay, stale credential, and revoked-peer denial.
- [ ] E3.5 Prove required policy/identity state remains durable and off-controller.
- [ ] E3.6 Prove STOS request/session authentication remains mandatory after transport succeeds.
- [ ] E3.7 Prove a connected peer has no implicit Account Cloud/T03 authority.

## Phase E4 — emergency service profile

- [ ] E4.1 Define the minimum critical service set.
- [ ] E4.2 Prove optional services can stop without corrupting critical state.
- [ ] E4.3 Prove deterministic restart after power loss.
- [ ] E4.4 Prove durable-state readback before protected services resume.
- [ ] E4.5 Prove local operation with WAN, public DNS, and external SaaS unavailable.
- [ ] E4.6 Record signed/immutable recovery evidence using an already-approved STOS mechanism.

## Phase E5 — optional external uplinks

- [ ] E5.1 Treat Ethernet, cellular, satellite, and other WAN inputs as untrusted transport.
- [ ] E5.2 Prove uplink failover does not change identity or policy.
- [ ] E5.3 Prove loss of uplink returns to local-only mode without weakening controls.
- [ ] E5.4 Prove no management API or STOS service is accidentally published to WAN.
- [ ] E5.5 Prove DNS changes cannot redirect protected local service authorization.

## Phase E6 — future peer-assisted emergency federation

- [ ] E6.1 Define an explicit peer enrollment ceremony.
- [ ] E6.2 Separate peer identity, route permission, and STOS user authority.
- [ ] E6.3 Bind route advertisements to authenticated peer identity and policy.
- [ ] E6.4 Prove revocation removes peer routes and access.
- [ ] E6.5 Prove one node can offer upstream connectivity without becoming authority over another node.
- [ ] E6.6 Prove split-brain/fencing behavior before any replicated authoritative state is introduced.
- [ ] E6.7 Prove peer-assisted mode fails closed when authority or durable-state validation is unavailable.

## Forbidden shortcuts

The following never count as commissioning evidence:
- successful Wi-Fi association;
- captive-portal acceptance;
- DHCP lease possession;
- local IP address possession;
- VPN/tunnel membership alone;
- matching UID alone;
- knowledge of a hostname, IP, route, correlation ID, or shared passphrase;
- browser localStorage;
- a synthetic test that did not execute the real authority boundary;
- an available satellite/cellular/peer uplink.

## Current status

**EMERGENCY READINESS: HOLD**

No live network, routing, firewall, service, power, STOS authority, or T03 setting is changed by this gate file.
