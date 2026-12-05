# ER-04 — Zero-WAN service publication and local portal boundary

Date: 2026-12-05  
Mode: **DESIGN / STATIC CONTRACT ONLY**  
Status: **BOUNDARY DEFINED · IMPLEMENTATION HOLD**

This contract defines how future emergency users may discover and reach explicitly published local STOS services without exposing the production Gateway, converting a portal into an authority mechanism, or broadening network trust.

ER-04 does not create a listener, reverse proxy, portal, captive portal, route, certificate, DNS record, firewall rule, service process, user account, or STOS authority grant.

## Existing constraints preserved

ER-04 extends, and does not replace, these existing requirements:

- STOS Gateway `127.0.0.1:9844` remains loopback-only.
- No generic reverse proxy to Gateway 9844.
- Only explicitly mapped routes may ever be considered for publication.
- Origin and CSRF validation remain mandatory for browser mutations.
- Request, channel, verified device identity, destination, time, policy, revocation and storage authority must remain bound to the same request where required.
- Remote browser/network evidence must not impersonate Abby private IPC or Buddy OS/HYBRID proof.
- WAN exposure remains denied by default.
- Network membership, local DNS, captive portal acceptance and discovery remain nonauthoritative.

## Publication model

A future emergency-facing entry point must be treated as a **publication boundary**, not as the STOS Gateway itself.

Conceptually:

```text
EMERGENCY_GUEST
      |
local discovery / protected DNS
      |
LOCAL_PORTAL_FRONT
      |
explicit published-route map
      |
request validation + STOS application/session authority
      |
approved local service adapter
      |
local service

raw Gateway 127.0.0.1:9844
      X  not generically proxied
```

The publication front may eventually be implemented by a reviewed native adapter, router-neutral local service front, or another owner-approved mechanism. ER-04 does not select that implementation.

## Route classes

Every candidate route must be classified before publication.

### CLASS A — PUBLIC_INFORMATIONAL

Examples of permitted future purpose:
- emergency instructions;
- local service directory;
- network status that reveals no sensitive topology;
- offline public educational or preparedness material.

Requirements:
- read-only;
- no user identity required unless the underlying content separately requires it;
- no mutation of STOS, Account Cloud, router, STOSnet, or storage authority;
- no credentials, private records, bearer tokens, learner/family data, or administrative state in output;
- safe under repeated anonymous requests.

### CLASS B — AUTHENTICATED_APPLICATION

Examples of future purpose:
- a signed-in learner or family-facing application;
- local messaging or storage access where the underlying STOS service permits it;
- authenticated educational tools.

Requirements:
- independent STOS application/session authentication;
- explicit authorization for every protected operation;
- origin/CSRF/replay protections where applicable;
- no trust derived merely from being on EMERGENCY_GUEST;
- no browser localStorage as authority;
- no elevation into owner/admin/native-private routes.

### CLASS C — OWNER_ADMIN

Purpose:
- operator administration;
- network management;
- enrollment/revocation;
- protected service administration.

Requirements:
- never published to EMERGENCY_GUEST;
- never exposed to WAN by ER-04;
- remains inside OWNER_ADMIN or another separately commissioned private-native boundary;
- no captive-portal or local-directory link from guest-facing pages.

### CLASS D — NATIVE_PRIVATE

Purpose:
- Abby/Buddy/Brij/Klik/Daisy protected native operations;
- private IPC;
- internal authority, storage or commissioning functions.

Requirements:
- never published by the local portal;
- never translated into browser-accessible semantics solely for convenience;
- requires its own native authority chain;
- network reachability does not make the operation remotely eligible.

### CLASS E — FORBIDDEN_UNTIL_SEPARATE_REVIEW

Includes:
- generic proxying to `127.0.0.1:9844`;
- shell/PTY access;
- arbitrary filesystem access;
- router/AP administration;
- unrestricted host management;
- Account Cloud/T03 commissioning operations;
- credential/key issuance;
- dynamic caller-selected upstream destinations.

Default classification for an unreviewed route is **CLASS E / DENY**.

## Explicit publication registry

A future implementation must use a bounded, reviewable publication registry.

Each published entry must identify, at minimum:

- stable publication ID;
- human-readable purpose;
- route class;
- exact local path or service identifier;
- allowed methods;
- maximum request size;
- expected audience;
- authentication requirement;
- authorization policy identifier;
- origin policy;
- CSRF requirement;
- response data classification;
- service adapter identity/revision;
- expiry or review date;
- operator approval receipt/reference.

A wildcard such as “proxy all STOS routes” is invalid.

Dynamic browser-supplied upstream host/port/path selection is invalid.

## Local portal contract

The future local portal is an **information and navigation surface**.

It may:
- explain that the network is operating locally/off-grid;
- show a small set of approved service links;
- show safe network/service availability summaries;
- explain that some functions require STOS sign-in;
- provide emergency instructions and public local resources;
- disclose whether WAN is absent/present without implying authority.

It may not:
- authenticate the owner merely because the device joined the network;
- mint STOS sessions from captive-portal state;
- issue STOSnet enrollment;
- issue or revoke VPN credentials;
- grant Account Cloud/T03 authority;
- expose OWNER_ADMIN or NATIVE_PRIVATE routes;
- proxy arbitrary destinations;
- expose raw Gateway 9844;
- store bearer tokens or private keys in browser localStorage;
- bypass normal logout/revocation semantics;
- become the only way to reach a published service.

## Browser/session boundary

For CLASS B routes:

- STOS application authentication remains independent of the portal.
- Cookies/tokens must follow the owning application's existing security model.
- The portal must not copy, manufacture, widen or persist credentials outside that model.
- Origin checks must bind to the actual protected service origin.
- CSRF protections must remain enforced for state-changing requests.
- Session logout/revocation must remain authoritative even if the network remains connected.
- A browser reload, captive-portal reopen, DNS rediscovery or network reconnect must not restore revoked authority.

## Health/status publication

A local status page may expose only coarse, non-sensitive availability state, such as:

- local-only / WAN-present;
- service available / unavailable;
- critical-mode / normal-mode;
- maintenance notice.

It must not expose:
- private IP topology unless explicitly approved;
- device inventories;
- peer fingerprints;
- secrets;
- tokens;
- learner/family identifiers;
- administrative URLs;
- storage paths;
- internal authority receipts.

Health data is advisory and never an authorization input.

## Failure behavior

If the publication registry, required authority, route adapter, policy, origin/CSRF protection, revocation state, or durable authority state is unavailable:

- protected publication fails closed;
- the portal may continue to serve CLASS A public informational content if that content is independent and safe;
- no automatic fallback to raw Gateway access is allowed;
- no protected route is downgraded to anonymous access;
- no unavailable service is silently replaced by an external public service;
- no WAN restoration widens publication.

## Power-aware publication

Future emergency power modes may reduce the published service set.

Allowed behavior:
- optional CLASS A/B services may become unavailable;
- portal may indicate reduced service mode;
- publication registry may select a preapproved lower-power profile.

Forbidden behavior:
- weaker authentication because battery is low;
- exposing admin/native routes to compensate for unavailable services;
- turning off revocation/policy checks;
- treating power telemetry as authority.

## Peer-assisted publication

Future PEER_TRANSIT may carry requests only after separate federation gates pass.

A remote peer must not:
- inject publication-registry entries;
- choose local upstream destinations;
- become OWNER_ADMIN because it offers WAN;
- bypass local application/session authorization;
- publish local services to its WAN without explicit local policy.

## Minimum future acceptance tests

Before any local portal/publication service is commissioned:

1. Unknown route -> deny.
2. Wildcard route -> deny.
3. Guest -> owner/admin route -> deny.
4. Guest -> native-private route -> deny.
5. Guest -> explicitly published CLASS A route -> expected read-only response.
6. Guest without STOS session -> CLASS B protected operation -> deny/sign-in flow according to application contract.
7. Revoked/logged-out STOS session -> CLASS B -> deny.
8. Wrong origin / missing CSRF on mutation -> deny.
9. Oversized request -> deny.
10. WAN absent -> approved local publication still works.
11. WAN restored -> publication set unchanged unless separately approved.
12. Portal restart -> registry and policy revision are revalidated before protected routes resume.
13. Raw Gateway 9844 remains unreachable from EMERGENCY_GUEST.
14. OWNER_ADMIN and NATIVE_PRIVATE routes remain absent from guest-visible discovery.

## Current status

**ER-04 PUBLICATION BOUNDARY: DEFINED**  
**LOCAL PORTAL IMPLEMENTATION: NOT SELECTED**  
**LIVE LISTENER/PROXY: FALSE**  
**GATEWAY 9844 EXPOSURE: FALSE**  
**STOSnet COMMISSIONING: HOLD**  
**T03 COMMISSIONING: HOLD**
