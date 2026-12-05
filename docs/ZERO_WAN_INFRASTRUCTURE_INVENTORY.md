# ER-02 — Zero-WAN infrastructure inventory and gap classification

Date: 2026-12-05  
Mode: **READ-ONLY REPOSITORY INVENTORY / NO RUNTIME CHANGE**  
Status: **STATIC INVENTORY COMPLETE · IMPLEMENTATION HOLD**

This inventory classifies the emergency/off-grid capabilities already represented in STOSnet and separates them from capabilities that are not yet implemented or commissioned.

It does not activate a listener, compile code, alter router configuration, change DNS/DHCP/firewall state, modify Wi-Fi, install a service, touch stored renewable hardware, or change STOS/T03 authority.

## Repositories inspected

- `KhaemenesAcademy/STOSnet.github.io` — sovereign/native candidate.
- `KhaemenesAcademy/Stos-Private-Network-Manager.github.io` — Headscale-based private-network scaffold, inspected only for architectural comparison.

## STOSnet capability classification

| Capability | Evidence inspected | Classification | Emergency implication |
| --- | --- | --- | --- |
| Fail-closed route decision | `src/stosnet_boundary.c` blob `30ef714a...` | PRESENT AS C17 POLICY BOUNDARY | Requires transport, enrollment, revocation, request, policy, origin/CSRF/replay and storage-authority evidence before ALLOW. Evidence provenance remains external. |
| Channel/device evidence contract | `src/stosnet_transport_v4.c` `10899ace...`; `include/stosnet_transport_v4.h` `de955299...` | PRESENT AS SOURCE CONTRACT | Models binding, device proof, enrollment, expiry and revocation epoch. Does not itself authenticate a channel. |
| TLS evidence gate | `src/stosnet_tls_v5.c` `b30ae597...`; `include/stosnet_tls_v5.h` `d1262d40...` | PRESENT AS SOURCE CONTRACT | Requires TLS 1.3+, peer/device evidence, revocation, origin and authority ALLOW; producer provenance remains required. |
| Listener eligibility boundary | `src/stosnet_listener_v6.c` `a725634b...`; `include/stosnet_listener_v6.h` `055e7747...` | PRESENT AS FAIL-CLOSED CONFIG GATE | Requires loopback-only, independent authority, peer authentication, TLS 1.3 and production route disabled. |
| Isolated Darwin TLS candidate | `darwin/stosnet_v7_loopback_listener.m` `14a8ebed...`; `src/stosnet_test_v7.c` `b0818b0e...` | SOURCE-ONLY / LOOPBACK TEST CANDIDATE | Requests `127.0.0.1:18443`; closes TLS-ready connections without application traffic. Not a LAN service or remote-access path. |
| Gateway protection | `docs/ARCHITECTURE.md`, `docs/SECURITY_CONTRACT.md`, `docs/DARWIN_TLS_CONTRACT.md` | CONTRACTUALLY PRESERVED | Existing Gateway `127.0.0.1:9844` remains loopback-only; no generic forwarding is authorized. |
| Local DHCP service | inspected `src/`, `include/`, `darwin/`, `docs/`, `contracts/`, `inventory/` | NOT IMPLEMENTED IN INSPECTED STOSNET TREE | Candidate router/AP must provide it initially, or a future STOSnet component needs a separate design/review gate. |
| Local authoritative DNS | same inspected tree | NOT IMPLEMENTED IN INSPECTED STOSNET TREE | Zero-WAN friendly naming remains a gap. Public DNS must not become a local availability dependency. |
| mDNS/Bonjour discovery | same inspected tree | NOT IMPLEMENTED IN INSPECTED STOSNET TREE | Friendly local discovery remains a separate optional future layer. |
| Wi-Fi/AP control | same inspected tree | NOT IMPLEMENTED IN INSPECTED STOSNET TREE | Physical AP/router remains external infrastructure for the first emergency-node design. |
| VLAN/guest segmentation controller | same inspected tree | NOT IMPLEMENTED IN INSPECTED STOSNET TREE | Segmentation must initially be provided by reviewed router/switch capabilities. |
| Firewall controller | same inspected tree | NOT IMPLEMENTED IN INSPECTED STOSNET TREE | Host/router firewall policy remains external until separately designed and tested. |
| Route advertisement / zero-WAN peer routing | same inspected tree | NOT IMPLEMENTED IN INSPECTED STOSNET TREE | Future peer-assisted federation requires its own authenticated route-policy contract. |
| Power telemetry / load shedding | same inspected tree | NOT IMPLEMENTED IN INSPECTED STOSNET TREE | Renewable power remains completely outside STOS authority. Future telemetry must be advisory until separately commissioned. |

## SPNM comparison

The separate STOS Private Network Manager remains useful as an independently reviewable private-network scaffold, but it is not classified as the sovereign zero-WAN control plane.

Inspected facts:

- `README.md` explicitly states that VPN membership does not authenticate a user to STOS.
- The deployment model expects a reachable control-plane DNS name and HTTPS path for roaming devices.
- `config/headscale.yaml` uses Headscale with SQLite state and a configured external DERP map URL.
- `compose.yaml` uses Headscale, Caddy and a FastAPI dashboard.
- The dashboard is informational and does not issue/revoke VPN credentials.
- TCP 9844 is deliberately not published by Compose.
- The ACL example narrows a tagged client to a specific STOS destination/port.

Classification: **SEPARATE OPTIONAL PRIVATE-NETWORK SCAFFOLD; NOT ZERO-WAN STOS AUTHORITY.**

No SPNM files are changed by ER-02.

## Existing strengths relevant to emergency mode

STOSnet already encodes several principles that should be retained:

1. network transport is necessary but insufficient for authorization;
2. device enrollment and revocation are independent checks;
3. exact audience/destination binding is required;
4. stale or unavailable authority must deny;
5. remote device evidence must not impersonate Abby local IPC or Buddy OS/HYBRID proof;
6. Gateway loopback protection is preserved;
7. source-only or synthetic tests are not commissioning evidence;
8. production route activation requires separate owner approval.

These are compatible with a future local-only emergency network.

## Gaps before a zero-WAN emergency node can be claimed

The current repository evidence does **not** establish:

- an offline DHCP authority;
- an offline local DNS authority;
- AP/SSID lifecycle control;
- admin/service/guest segmentation;
- router or host firewall orchestration;
- authenticated LAN peer discovery;
- authenticated route publication;
- LAN-bound STOSnet transport;
- peer enrollment/revocation tied to a live transport;
- off-controller durable STOSnet authority readback;
- deterministic STOSnet recovery after power loss;
- power-aware service tiering or load shedding;
- a measured host/router power budget;
- production source/binary/runtime lineage for an emergency-network service.

## Recommended architecture boundary

For the first emergency deployment, keep the responsibilities separate:

```text
renewable power / battery
        |
reviewed router or AP
  |-- DHCP
  |-- local DNS
  |-- segmentation/firewall
        |
STOSnet private transport
        |
independent STOS request/session authority
        |
explicitly published local services
```

The router/AP may provide network mechanics without becoming STOS authority. STOSnet may provide authenticated transport without becoming user authority. STOS application/session authority remains separate.

## Next bounded increment

**ER-03 — Offline naming and segmentation contract**

ER-03 should remain source/documentation-only and define:

- local DNS requirements with zero public-DNS dependency;
- admin/service/guest trust zones;
- minimum firewall flows between zones;
- discovery behavior that cannot grant authority;
- WAN-loss and WAN-restoration invariants;
- a router-neutral capability checklist.

No router-specific configuration should be installed or activated until a future hardware inventory identifies the actual device and an owner-approved isolated test window exists.

## Current status

**ER-02 STATIC INVENTORY: COMPLETE**  
**ZERO-WAN IMPLEMENTATION: HOLD**  
**STOSnet COMMISSIONING: HOLD**  
**T03 COMMISSIONING: HOLD**
