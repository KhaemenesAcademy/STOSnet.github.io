# 2026-12-05 · STOSnet emergency/off-grid readiness
- Repository: KhaemenesAcademy/STOSnet.github.io
- Date/timezone: 2026-12-05 America/New_York
- Type: decision / audit / follow-up
- Branch and SHA: `audit/stosnet-emergency-offgrid-readiness-20261205` (documentation-only branch)
- Status: proposed / committed; runtime commissioning HOLD

## Conversation and decisions

Long-term target: a self-contained local STOS emergency network powered by stored expandable renewable hardware (solar + wind + battery system), capable of operating without utility power or Internet and optionally accepting external uplinks or future trusted peer assistance.

Immediate requirement: prepare for that target without jeopardizing current functionality.

Decision: the first increment is documentation-only. Do not change current STOS listeners, Gateway binding, router settings, DNS, DHCP, firewall, VPN state, STOS services, SPNM deployment, Account Cloud, or T03.

## Observations and findings

| ID | Paths | Evidence | Priority | State |
| --- | --- | --- | --- | --- |
| ER-01 | `docs/ARCHITECTURE.md` | Existing STOSnet architecture keeps Gateway loopback-only and forbids public exposure by default. | Critical | Preserved |
| ER-02 | `docs/SECURITY_CONTRACT.md` | Existing contract requires mutual authentication, explicit revocation, fail-closed network loss, and no WAN forwarding by default. | Critical | Preserved |
| ER-03 | `docs/COMMISSIONING_GATES.md` | Durable off-controller authority, recovery, unauthorized-peer denial, and rollback remain uncommissioned gates. | Critical | HOLD |
| ER-04 | KhaemenesAcademy/Stos-Private-Network-Manager.github.io `README.md` | Headscale scaffold expects an externally reachable coordination path for roaming clients and explicitly separates VPN membership from STOS authentication. | High | Not zero-WAN authority |
| ER-05 | KhaemenesAcademy/STOSnet.github.io `RELEASE_STATUS.md` | Current STOSnet release is source-only/uncommissioned and does not claim a live secure route. | Critical | HOLD |
| ER-06 | New emergency profile | WAN is optional transport; renewable power is infrastructure; neither may grant authority. | Critical | Added |

## Tests

| Command / scenario | Environment | PASS / FAIL / NOT RUN | Evidence |
| --- | --- | --- | --- |
| Live router/DHCP/DNS/firewall change | Production | NOT RUN | Explicitly outside this increment |
| Live STOSnet listener or TLS handshake | Production | NOT RUN | Existing commissioning HOLD preserved |
| Power hardware energization | Physical hardware | NOT RUN | Hardware remains stored |
| Account Cloud/T03 change | STOS | NOT RUN | T03 remains HOLD |

## Repairs, upgrades and Codex updates

| Action | Paths | Commit / PR | Verification |
| --- | --- | --- | --- |
| Define emergency/off-grid operating profile | `docs/EMERGENCY_OFFGRID_PROFILE.md` | This branch / PR | Documentation review |
| Define additive emergency readiness gates | `docs/EMERGENCY_POWER_NETWORK_GATES.md` | This branch / PR | Documentation review |
| Register workflow decision | this log + `workflow/INDEX.md` | This branch / PR | Documentation review |

## Next steps

- [ ] Inventory candidate emergency router/AP capabilities without changing configuration.
- [ ] Inventory renewable hardware only from owner-provided model labels/manuals; do not deploy it merely for this audit.
- [ ] Define a measured STOS emergency power budget using a future owner-approved test window.
- [ ] Audit current STOSnet v0.7 source against zero-WAN peer requirements before any network activation.
- [ ] Keep SPNM separate as a reviewable Headscale-based option rather than treating it as the sovereign offline authority layer.
- [ ] Keep all current STOSnet commissioning gates and T03 HOLD intact.

## Safeguards

No current network functionality is modified. No keys, tokens, learner records, family data, private exports, or live endpoints are added. Network connectivity never substitutes for STOS authority.
