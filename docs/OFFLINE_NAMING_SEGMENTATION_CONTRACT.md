# ER-03 — Offline naming and segmentation contract

Date: 2026-12-05  
Mode: **ROUTER-NEUTRAL DESIGN CONTRACT / NO LIVE CONFIGURATION**  
Status: **CONTRACT DEFINED · IMPLEMENTATION HOLD**

This contract defines how a future STOS emergency LAN should preserve local reachability, naming, and segmentation when every WAN path is absent. It does not choose a router, DNS server, DHCP server, firewall engine, Wi-Fi controller, VLAN implementation, captive portal, or discovery daemon.

It does not modify the current Gateway binding, STOSnet listener state, SPNM deployment, host networking, router configuration, Account Cloud, or T03 authority.

## Core invariants

1. **Local availability must not depend on WAN.**
   DHCP, local protected naming, and access to explicitly published local STOS services must continue when all WAN interfaces are absent.

2. **Network location is never authority.**
   SSID membership, VLAN membership, DHCP lease, source IP, MAC address, hostname, captive-portal acceptance, VPN membership, or peer-route presence must never authenticate a STOS user or grant STOS authority.

3. **Gateway loopback remains protected.**
   Existing STOS Gateway `127.0.0.1:9844` remains loopback-only unless a separate security review explicitly authorizes another boundary. ER-03 does not authorize a wildcard or LAN bind.

4. **Default deny between trust zones.**
   Cross-zone traffic is denied unless an explicit flow is defined and later proven by an implementation-specific gate.

5. **WAN restoration must not widen trust.**
   Reappearance of Ethernet, cellular, satellite, or peer-assisted WAN must not change identity, policy, STOS authorization, local DNS authority, or firewall posture.

6. **Discovery is advisory only.**
   DNS, mDNS/Bonjour, captive-portal hints, QR codes, or other discovery mechanisms may help a user locate a service but cannot attest identity or authority.

## Logical trust zones

These are logical roles, not a mandate for any specific VLAN ID or subnet.

### OWNER_ADMIN

Purpose:
- router/AP administration;
- STOS operator administration;
- future STOSnet enrollment/revocation operations after separate commissioning;
- infrastructure diagnostics.

Requirements:
- strongest network access controls available on the selected hardware;
- no guest membership;
- no assumption that network presence bypasses application authentication;
- management interfaces never published to WAN by default.

### STOS_SERVICES

Purpose:
- hosts running explicitly published local STOS services;
- storage and application endpoints that have their own authorization contracts.

Requirements:
- no unrestricted guest access to the host;
- only specific published service fronts may be reachable from less-trusted zones;
- administrative ports remain OWNER_ADMIN-only unless separately authorized;
- service-to-service access must be allowlisted.

### EMERGENCY_GUEST

Purpose:
- neighbors, learners, teammates, or emergency users who need local published services.

Requirements:
- cannot administer router/AP/STOSnet infrastructure;
- cannot directly reach unpublished STOS host services;
- cannot reach other guest devices unless a future application explicitly brokers communication;
- obtains local addressing and name resolution without gaining STOS authority;
- captive portal, if used, is onboarding only and not an authorization boundary.

### INFRASTRUCTURE

Purpose:
- router/AP, switch, DNS/DHCP service, monitoring hardware, future power telemetry, and other network infrastructure.

Requirements:
- administration only from OWNER_ADMIN;
- telemetry toward STOS must be narrowly scoped and nonauthoritative;
- infrastructure may not manufacture STOS identities, enrollment receipts, or policy ALLOW results.

### PEER_TRANSIT

Purpose:
- future STOS-to-STOS emergency peer transport or upstream relay.

Requirements:
- disabled until its own authenticated peer and route-advertisement gates pass;
- no implicit access to OWNER_ADMIN;
- no implicit access to STOS_SERVICES;
- route permission is distinct from peer identity and distinct from STOS user authority;
- stale or revoked peer routes fail closed.

### WAN_UNTRUSTED

Purpose:
- commercial ISP, Ethernet uplink, cellular, satellite, public Wi-Fi, or any other external network.

Requirements:
- no unsolicited inbound management or STOS service exposure by default;
- treated strictly as transport;
- loss or restoration must not change local authority.

## Minimum flow policy

The table below describes **logical policy intent only**. Exact ports, interfaces, addresses, and firewall syntax are future hardware-specific work.

| Source zone | Destination | Default | Future permitted purpose |
| --- | --- | --- | --- |
| EMERGENCY_GUEST | local DHCP | allow only required bootstrap | obtain local lease |
| EMERGENCY_GUEST | local protected DNS | allow | resolve approved local service names |
| EMERGENCY_GUEST | published STOS service front | allowlisted only | reach explicitly exposed emergency services |
| EMERGENCY_GUEST | OWNER_ADMIN | deny | none |
| EMERGENCY_GUEST | INFRASTRUCTURE management | deny | none |
| EMERGENCY_GUEST | other guest clients | deny by default | application-brokered communication only |
| OWNER_ADMIN | INFRASTRUCTURE management | allowlisted | operator administration |
| OWNER_ADMIN | STOS_SERVICES administration | allowlisted | operator administration, still application-authenticated |
| STOS_SERVICES | INFRASTRUCTURE | deny by default | only explicit DNS/time/health dependencies |
| STOS_SERVICES | WAN_UNTRUSTED | deny by default | explicit outbound use only when separately approved |
| WAN_UNTRUSTED | any local management zone | deny | none |
| WAN_UNTRUSTED | published local STOS service | deny by default | separate WAN publication review required |
| PEER_TRANSIT | local protected DNS | deny by default | separate federation contract required |
| PEER_TRANSIT | published STOS service front | deny by default | explicit peer route policy required |
| PEER_TRANSIT | OWNER_ADMIN | deny | none |

## Offline naming contract

A future local DNS implementation must satisfy all of the following:

- answer protected local service names without contacting public resolvers;
- retain those local records when WAN is absent;
- not use DNS success as authorization evidence;
- prevent an external resolver from overriding protected local service records;
- fail closed if a protected name becomes ambiguous;
- keep management names separate from guest-visible service names;
- avoid exposing sensitive hostnames or topology information to guest clients unnecessarily;
- preserve explicit service allowlists;
- provide deterministic behavior across reboot/recovery;
- record configuration revision/provenance before production use.

### Namespace rule

No production suffix is selected by ER-03.

The final namespace must be chosen only after the actual router/DNS implementation is known. The design must avoid conflating multicast discovery names with authoritative local DNS and must not depend on a public domain being reachable during an outage.

## Discovery contract

Optional discovery mechanisms may include:
- DHCP-provided local DNS;
- an onboarding/captive-portal landing page;
- mDNS/Bonjour for explicitly approved public service aliases;
- a printed/QR emergency entry point.

All discovery paths must converge on the same published service front and must not:
- bypass STOS authentication;
- reveal OWNER_ADMIN services;
- publish raw Gateway 9844;
- create credentials;
- grant peer enrollment;
- override revocation;
- turn browser localStorage into authority.

## DHCP contract

A future DHCP provider must:
- work with WAN physically absent;
- issue leases only for the intended local segments;
- provide local resolver information appropriate to each segment;
- avoid using leases as identity proof;
- not silently move a client into a more privileged zone after reboot;
- preserve or deterministically rebuild reservations/configuration after power loss;
- remain bounded so exhaustion or malformed clients cannot destabilize STOS authority.

## WAN-loss invariants

When all WAN paths disappear:

- local DHCP continues if the router/AP is powered;
- protected local DNS continues;
- OWNER_ADMIN, STOS_SERVICES, EMERGENCY_GUEST and INFRASTRUCTURE trust boundaries remain unchanged;
- STOS application authentication remains mandatory;
- no emergency bypass account is created automatically;
- no listener becomes broader;
- no local protected name is replaced by a public fallback;
- no peer is promoted because it is the only remaining route;
- unavailable external services must fail closed or degrade only in nonauthoritative functionality.

## WAN-restoration invariants

When a WAN path returns:

- no new inbound rule is automatically created;
- no local service is automatically published externally;
- local protected DNS retains precedence for its protected namespace;
- existing STOS sessions and authority are not upgraded by connectivity;
- external DNS cannot replace protected local records;
- peer-assisted routes are withdrawn or retained only according to explicit route policy;
- network state changes are observable but nonauthoritative.

## Captive portal rule

A captive portal may eventually provide:
- emergency instructions;
- service links;
- terms/notices;
- local status information.

It may not:
- authenticate STOS;
- enroll a STOSnet device;
- issue an Account Cloud grant;
- create T03 authority;
- expose router administration;
- act as the only way to discover the local portal.

## Router-neutral acceptance gates

Before any hardware-specific configuration is commissioned, the chosen device must demonstrate:

- offline DHCP;
- offline local DNS;
- at least three separable trust zones or an equivalent firewall model;
- guest-to-guest isolation or an equivalent deny policy;
- admin interface isolation;
- explicit outbound/inbound firewall controls;
- deterministic configuration backup/restore;
- no forced cloud dependency for local operation;
- no mandatory public DNS dependency for local protected names;
- no automatic WAN publication of local services.

If a candidate router cannot satisfy these properties, it remains unsuitable for the sovereign emergency profile.

## Current status

**ER-03 CONTRACT: DEFINED**  
**ROUTER/DNS/DHCP/FIREWALL IMPLEMENTATION: NOT SELECTED**  
**LIVE NETWORK CHANGE: FALSE**  
**STOSnet COMMISSIONING: HOLD**  
**T03 COMMISSIONING: HOLD**
