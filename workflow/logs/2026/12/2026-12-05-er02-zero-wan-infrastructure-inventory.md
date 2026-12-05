# 2026-12-05 · ER-02 zero-WAN infrastructure inventory
- Repository: KhaemenesAcademy/STOSnet.github.io
- Date/timezone: 2026-12-05 America/New_York
- Type: audit / decision / follow-up
- Branch and SHA: `audit/stosnet-er02-zero-wan-inventory-20261205`
- Status: static inventory complete / implementation HOLD

## Conversation and decisions

ER-01 established the non-disruptive emergency/off-grid architecture and was merged to `main`.

ER-02 performs a repository-only classification of what STOSnet already supplies and what remains absent for a true zero-WAN emergency node. No live host, router, service, listener, renewable hardware or authority state is changed.

## Observations and findings

| ID | Paths | Evidence | Priority | State |
| --- | --- | --- | --- | --- |
| ER02-01 | `src/stosnet_boundary.c` | Fail-closed route gate requires all listed evidence before ALLOW. | Critical | Present source boundary |
| ER02-02 | `src/stosnet_transport_v4.c`, `include/stosnet_transport_v4.h` | Channel binding, device possession, enrollment, expiry and revocation are modeled; trusted producer still required. | Critical | Present source contract |
| ER02-03 | `src/stosnet_tls_v5.c` | TLS evidence gate requires TLS 1.3+, peer/device evidence, non-revocation, origin and authority ALLOW. | Critical | Present source contract |
| ER02-04 | `src/stosnet_listener_v6.c` | Listener eligibility remains loopback-only, authority-online, peer-authenticated and production-route-disabled. | Critical | Present source gate |
| ER02-05 | `darwin/stosnet_v7_loopback_listener.m` | v0.7 candidate is isolated loopback TLS, no application bytes or routes. | High | Not emergency LAN transport |
| ER02-06 | inspected STOSnet source/include/darwin/docs/contracts/inventory | No commissioned DHCP, local DNS, AP/Wi-Fi control, VLAN segmentation, firewall orchestration, mDNS discovery, or zero-WAN route-advertisement implementation identified. | High | Gap |
| ER02-07 | SPNM README/config/compose/policy | Headscale scaffold preserves independent STOS authentication but assumes externally reachable coordination design for roaming use. | High | Separate option, not sovereign zero-WAN authority |

## Tests

| Command / scenario | Environment | PASS / FAIL / NOT RUN | Evidence |
| --- | --- | --- | --- |
| Repository directory/source inspection | GitHub default branch | PASS | Static paths and source blobs classified |
| STOSnet source execution | Production | NOT RUN | Outside ER-02 |
| Router/DHCP/DNS/firewall modification | Production | NOT RUN | Forbidden in ER-02 |
| Darwin v0.7 listener execution | Mac | NOT RUN | Existing commissioning HOLD preserved |
| Renewable hardware test | Physical hardware | NOT RUN | Stored equipment remains untouched |
| T03 authority change | STOS | NOT RUN | T03 remains HOLD |

## Repairs, upgrades and Codex updates

| Action | Paths | Commit / PR | Verification |
| --- | --- | --- | --- |
| Record human-readable zero-WAN inventory | `docs/ZERO_WAN_INFRASTRUCTURE_INVENTORY.md` | ER-02 branch / PR | Static review |
| Record machine-readable inventory | `inventory/ZERO_WAN_STATIC_2026-12-05.json` | ER-02 branch / PR | Static review |
| Register workflow evidence | this log + `workflow/INDEX.md` | ER-02 branch / PR | Static review |

## Next steps

- [ ] ER-03: define router-neutral offline naming and segmentation contract.
- [ ] Preserve Gateway loopback binding and current production behavior.
- [ ] Do not choose or activate a DHCP/DNS/firewall implementation until actual emergency router/AP capabilities are inventoried.
- [ ] Keep peer discovery and route publication nonauthoritative and separately gated.
- [ ] Keep renewable-power telemetry advisory until a separate power-control commissioning track exists.
- [ ] Keep STOSnet and T03 commissioning HOLD.

## Safeguards

No runtime mutation. No network configuration mutation. No keys, credentials, private endpoints, learner records or family data introduced. Network membership remains nonauthoritative.
