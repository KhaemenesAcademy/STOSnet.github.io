# 2026-12-07 · ER-08 candidate hardware/software interface requirements matrix
- Repository: KhaemenesAcademy/STOSnet.github.io
- Date/timezone: 2026-12-07 America/New_York
- Type: interface requirements / planning / follow-up
- Branch: `audit/stosnet-er08-interface-requirements-matrix-20261207`
- Status: matrix defined / implementation HOLD

## Conversation and decisions

ER-07 was merged and consolidated the emergency readiness baseline.

ER-08 translates that baseline into concrete MUST/SHOULD/MAY requirements for future router/AP, DHCP/DNS, discovery, STOS host, storage, STOSnet, publication front, power hardware, telemetry/load shedding, recovery, uplinks, peer transit, operator workflow and rollback.

No product is selected and no marketing claim is treated as evidence.

## Findings

| ID | Area | Result |
| --- | --- | --- |
| ER08-01 | Router/AP | Must support local-only operation, segmentation, local administration and rollback without cloud dependency. |
| ER08-02 | DNS/DHCP | Must remain available without WAN and remain nonauthoritative for STOS identity. |
| ER08-03 | Host/storage | Must boot locally, preserve Gateway loopback, attest revisions and validate durable state before protected resume. |
| ER08-04 | STOSnet/publication | Transport and publication remain separately gated and uncommissioned. |
| ER08-05 | Power | Hardware models and real loads remain unmeasured; no runtime claim is made. |
| ER08-06 | Recovery/uplinks | R0-R9 recovery and zero-WAN invariants become concrete candidate acceptance requirements. |

## Tests

All live tests: **NOT RUN**. ER-08 is static planning only.

## Next steps

- [ ] ER-09: create a static owner-fillable hardware inventory template and evidence ledger.
- [ ] Populate actual router/AP/host fields only from owner-provided hardware labels or locally verified device information.
- [ ] Populate renewable hardware fields only when the owner chooses to inspect stored equipment.
- [ ] Keep production STOS unchanged.
- [ ] Keep STOSnet and T03 commissioning HOLD.

## Safeguards

No product selection, purchase, deployment, runtime change, listener, router reconfiguration, power activation, credential change or authority change.
