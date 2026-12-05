# 2026-12-05 · ER-03 offline naming and segmentation contract
- Repository: KhaemenesAcademy/STOSnet.github.io
- Date/timezone: 2026-12-05 America/New_York
- Type: design / decision / follow-up
- Branch and SHA: `audit/stosnet-er03-offline-naming-segmentation-20261205`
- Status: contract defined / implementation HOLD

## Conversation and decisions

ER-02 was merged and established that the inspected STOSnet tree does not itself provide commissioned DHCP, local DNS, AP/Wi-Fi control, segmentation, firewall orchestration, discovery, or zero-WAN route publication.

ER-03 therefore defines those boundaries without selecting or configuring hardware.

## Observations and findings

| ID | Paths | Evidence | Priority | State |
| --- | --- | --- | --- | --- |
| ER03-01 | `docs/OFFLINE_NAMING_SEGMENTATION_CONTRACT.md` | Six logical trust zones defined with default-deny cross-zone policy. | Critical | Defined |
| ER03-02 | same | Local protected naming must operate without public DNS and is explicitly nonauthoritative for STOS identity. | Critical | Defined |
| ER03-03 | same | WAN loss/restoration must not change identity, authorization, protected naming precedence or listener scope. | Critical | Defined |
| ER03-04 | same | Captive portal and discovery are onboarding/discovery only, never STOS authority. | Critical | Defined |
| ER03-05 | `inventory/ER03_ZONE_POLICY_INTENT.json` | Machine-readable logical flow intent recorded with no live enforcement. | High | Defined |
| ER03-06 | `docs/ROUTER_NEUTRAL_CAPABILITY_CHECKLIST.md` | Future hardware acceptance checklist requires zero-WAN DHCP/DNS, segmentation, firewall and deterministic recovery. | High | Defined |

## Tests

| Command / scenario | Environment | PASS / FAIL / NOT RUN | Evidence |
| --- | --- | --- | --- |
| Live DNS/DHCP change | Production | NOT RUN | Forbidden in ER-03 |
| Router/AP configuration | Hardware | NOT RUN | No hardware selected |
| Firewall/VLAN rule activation | Production | NOT RUN | Contract only |
| Captive portal activation | Production | NOT RUN | Contract only |
| STOSnet listener activation | Production | NOT RUN | Commissioning HOLD |
| T03 change | STOS | NOT RUN | T03 HOLD |

## Repairs, upgrades and Codex updates

| Action | Paths | Commit / PR | Verification |
| --- | --- | --- | --- |
| Define naming/segmentation contract | `docs/OFFLINE_NAMING_SEGMENTATION_CONTRACT.md` | ER-03 branch / PR | Static review |
| Record logical zone/flow policy | `inventory/ER03_ZONE_POLICY_INTENT.json` | ER-03 branch / PR | Static review |
| Add future hardware checklist | `docs/ROUTER_NEUTRAL_CAPABILITY_CHECKLIST.md` | ER-03 branch / PR | Static review |
| Register workflow decision | this log + `workflow/INDEX.md` | ER-03 branch / PR | Static review |

## Next steps

- [ ] ER-04: define zero-WAN service publication and local portal boundary without activating a listener.
- [ ] Later inventory the actual emergency router/AP hardware before any implementation-specific configuration.
- [ ] Keep Gateway 9844 loopback-only.
- [ ] Keep discovery, network membership, peer transport and power telemetry nonauthoritative.
- [ ] Keep STOSnet and T03 commissioning HOLD.

## Safeguards

No runtime changes. No network changes. No credentials, keys, learner records, private endpoints or family data added.
