# ER-08 — Candidate hardware/software interface requirements matrix

Date: 2026-12-07  
Mode: **STATIC REQUIREMENTS MATRIX / NO PRODUCT SELECTION / NO DEPLOYMENT**  
Status: **REQUIREMENTS CLASSIFIED · IMPLEMENTATION HOLD**

This matrix converts ER-01 through ER-07 into concrete interface requirements for future emergency-node components. It does not select hardware, recommend a vendor, activate equipment, install software, or change production STOS.

## Requirement levels

- **MUST** — required before the component can be considered suitable for the sovereign emergency profile.
- **SHOULD** — strongly preferred; absence requires documented compensating controls.
- **MAY** — optional capability that must not become an authority dependency.

A capability is not PASS until supported by implementation-specific evidence.

## Interface matrix

| Component | Requirement | Level | Evidence required | Current state |
| --- | --- | --- | --- | --- |
| Router/AP | Operates LAN with all WAN links disconnected | MUST | isolated zero-WAN test | UNTESTED |
| Router/AP | Local administration works without vendor cloud | MUST | local login/config proof with WAN absent | UNTESTED |
| Router/AP | Separate OWNER_ADMIN, STOS_SERVICES, EMERGENCY_GUEST, INFRASTRUCTURE or equivalent policy zones | MUST | config export + negative tests | UNTESTED |
| Router/AP | Guest-to-guest isolation or explicit equivalent deny policy | MUST | negative connectivity tests | UNTESTED |
| Router/AP | No automatic WAN exposure/port forwarding | MUST | configuration review + external scan during isolated test | UNTESTED |
| Router/AP | UPnP/NAT-PMP or equivalent can be disabled | MUST | config evidence | UNTESTED |
| Router/AP | Local config backup/restore available | MUST | export/restore test | UNTESTED |
| Router/AP | Static/inter-zone routes reviewable before activation | MUST | config evidence | UNTESTED |
| DHCP | Continues with WAN absent | MUST | isolated lease test | UNTESTED |
| DHCP | Zone-appropriate leases/resolver settings | MUST | lease/config proof | UNTESTED |
| DHCP | Lease never used as identity/authority evidence | MUST | architecture/code/config review | CONTRACTUALLY DEFINED |
| DNS | Protected local names resolve without public DNS | MUST | isolated resolution test | UNTESTED |
| DNS | Upstream resolver cannot override protected local records | MUST | negative resolution test | UNTESTED |
| DNS | Management names separable from guest-visible names | MUST | config review | UNTESTED |
| DNS | Deterministic restore after reboot/power loss | MUST | recovery test | UNTESTED |
| Discovery | mDNS/Bonjour can be disabled or scoped | SHOULD | config/test evidence | UNTESTED |
| Discovery | Discovery never grants STOS authority | MUST | architecture/test evidence | CONTRACTUALLY DEFINED |
| Captive portal | Can be disabled or used only as onboarding/navigation | MUST | config/UI test | UNTESTED |
| Captive portal | Does not mint STOS/STOSnet/T03 authority | MUST | negative auth test | CONTRACTUALLY DEFINED |
| STOS host | Boots without Internet dependency | MUST | isolated boot test | UNTESTED |
| STOS host | Supports deterministic local service supervision | MUST | service/restart evidence | UNTESTED |
| STOS host | Gateway remains `127.0.0.1:9844` unless separately approved | MUST | socket/bind evidence | CONTRACTUALLY DEFINED |
| STOS host | Unexpected listeners detectable during recovery | MUST | recovery inspection | UNTESTED |
| STOS host | Exact source/binary/runtime revision can be attested | MUST | provenance evidence | UNPROVEN |
| Storage | Required authority/state survives power loss and is read back before protected resume | MUST | durable-state recovery evidence | UNPROVEN |
| Storage | Local cache/browser localStorage cannot become authority | MUST | architecture/test evidence | CONTRACTUALLY DEFINED |
| Storage | Partial/corrupt/rollback state detected fail-closed | MUST | negative recovery tests | UNTESTED |
| STOSnet | Mutually authenticated transport | MUST | live cryptographic negative/positive tests | NOT COMMISSIONED |
| STOSnet | Enrollment and revocation independently authoritative | MUST | enrollment/revocation evidence | NOT COMMISSIONED |
| STOSnet | Route/audience/destination bound to authenticated channel | MUST | integration evidence | SOURCE CONTRACT ONLY |
| STOSnet | Network membership never authenticates application user | MUST | negative application test | CONTRACTUALLY DEFINED |
| STOSnet | LAN bind requires separate explicit approval | MUST | commissioning receipt | HOLD |
| Publication front | Only explicit registry routes published | MUST | registry/config evidence | CONTRACT DEFINED |
| Publication front | Unknown/unclassified route defaults DENY | MUST | negative route test | CONTRACT DEFINED |
| Publication front | No generic proxy to Gateway 9844 | MUST | config/code review + negative test | CONTRACT DEFINED |
| Publication front | CLASS C/D routes absent from guest view | MUST | route/discovery negative tests | UNTESTED |
| Publication front | CLASS B keeps independent STOS auth/origin/CSRF/revocation | MUST | application security tests | UNTESTED |
| Power storage | Battery chemistry/model/capacity documented | MUST | owner-provided label/manual | NOT INVENTORIED |
| Power storage | Manufacturer storage/maintenance requirements recorded | MUST | manufacturer documentation | NOT INVENTORIED |
| Power path | Safe shutdown reserve can be preserved | MUST | measured discharge/startup test | UNTESTED |
| Power path | Actual idle/active/peak draw measured | MUST | wattmeter evidence | NOT MEASURED |
| Power path | Conversion losses and usable capacity included in runtime model | MUST | measured/model evidence | NOT MEASURED |
| Solar controller | Model/input/output limits known before deployment | MUST | label/manual | NOT INVENTORIED |
| Wind controller/turbine | Model/input/output limits known before deployment | MUST | label/manual | NOT INVENTORIED |
| Power telemetry | Can report useful state locally without cloud | SHOULD | local interface evidence | UNTESTED |
| Power telemetry | Never grants identity/authorization | MUST | architecture/test evidence | CONTRACTUALLY DEFINED |
| Load shedding | Stop/start actions are bounded and idempotent | MUST before automation | isolated automation test | NOT IMPLEMENTED |
| Load shedding | Hysteresis/cooldown prevents flapping | MUST before automation | synthetic/isolated test | NOT IMPLEMENTED |
| Load shedding | Failure/stale telemetry cannot weaken security | MUST | negative test | NOT IMPLEMENTED |
| Recovery | R0-R9 phase order preserved | MUST | isolated recovery receipts | CONTRACT DEFINED |
| Recovery | Revoked sessions/peers remain revoked after restart | MUST | negative restart tests | UNTESTED |
| Recovery | Partial recovery can expose safe functions without weakening protected routes | MUST | isolated recovery test | UNTESTED |
| Recovery | Unknown revision/listener/route causes HOLD | MUST | negative recovery test | CONTRACT DEFINED |
| Optional WAN | Local services remain useful when uplink absent | MUST | zero-WAN test | UNTESTED |
| Optional WAN | WAN restoration does not widen publication or authority | MUST | reconnect negative test | UNTESTED |
| Cellular/satellite | Functions strictly as transport | MUST | policy/route test | UNTESTED |
| Peer transit | Peer identity distinct from route permission and STOS user authority | MUST | federation design/test | NOT IMPLEMENTED |
| Peer transit | Peer providing Internet never becomes owner/admin authority | MUST | negative federation test | NOT IMPLEMENTED |
| Operator workflow | Bounded statuses READY/HOLD/FAILED_CLOSED/NOT_COMMISSIONED | SHOULD | runbook/UI evidence | CONTRACT DEFINED |
| Operator workflow | Operator cannot manually mark failed authority check READY | MUST | workflow/control review | CONTRACT DEFINED |
| Rollback | Every implementation step has owner-visible rollback path | MUST | documented/tested rollback | UNPROVEN |

## Component responsibility boundaries

### Router/AP
Owns network mechanics only:
- switching/Wi-Fi;
- DHCP;
- local DNS if chosen;
- segmentation/firewall;
- optional WAN selection.

It does **not** own STOS identity or application authority.

### STOS host
Owns locally hosted STOS services and their supervisors. It must not depend on WAN merely to boot or preserve local authority.

### STOSnet
Owns future authenticated private transport only after commissioning. It does not replace application/session authentication.

### Publication front
Owns bounded guest-facing route exposure. It is not a generic Gateway proxy and does not expose native-private/admin functions.

### Power system
Owns energy supply and, eventually, advisory telemetry. It does not grant authority.

### Optional uplinks
Own connectivity only. Their presence or absence must not alter local trust.

## Candidate evaluation rule

No product/component is “approved” because its marketing materials claim these features.

A candidate can only move through:

```text
UNKNOWN
 -> DOCUMENTED_CAPABILITY
 -> SYNTHETICALLY_VALIDATED
 -> ISOLATED_TEST_PASS
 -> OWNER_APPROVED_FOR_COMMISSIONING_REVIEW
 -> COMMISSIONED
```

Failure at any stage returns the affected capability to HOLD.

## Immediate safe next evidence

ER-08 authorizes only static inventory preparation.

The next owner-safe evidence can be gathered without changing production:
- exact router/AP model and firmware;
- exact candidate STOS host model/power supply;
- battery/solar/wind controller model labels/manuals when the owner chooses to inspect them;
- whether local DHCP/DNS/segmentation/firewall functions exist on the actual router;
- whether those functions require any vendor cloud service.

No stored power hardware needs to be deployed merely to gather labels/manuals.

## Current status

**ER-08 INTERFACE MATRIX: DEFINED**  
**HARDWARE SELECTED: FALSE**  
**PRODUCT APPROVAL: FALSE**  
**LIVE TEST: FALSE**  
**POWER HARDWARE ACTIVATION: FALSE**  
**STOSnet COMMISSIONING: HOLD**  
**T03 COMMISSIONING: HOLD**
