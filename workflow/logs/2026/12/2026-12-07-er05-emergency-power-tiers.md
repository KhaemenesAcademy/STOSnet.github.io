# 2026-12-07 · ER-05 emergency service criticality and power tiers
- Repository: KhaemenesAcademy/STOSnet.github.io
- Date/timezone: 2026-12-07 America/New_York
- Type: design / power policy / follow-up
- Branch and SHA: `audit/stosnet-er05-emergency-power-tiers-20261207`
- Status: power-tier policy defined / implementation HOLD

## Conversation and decisions

ER-04 was merged and established the local service publication boundary without exposing the production Gateway.

ER-05 defines how a future battery-backed solar/wind emergency node may reduce service availability as reserve declines, while keeping authority, revocation, storage integrity and recovery fail-closed.

No hardware is energized and no service-control action is authorized by this increment.

## Observations and findings

| ID | Paths | Evidence | Priority | State |
| --- | --- | --- | --- | --- |
| ER05-01 | `docs/EMERGENCY_POWER_TIER_CONTRACT.md` | Defines NORMAL, CONSERVE, CRITICAL, RECOVERY and SHUTDOWN states without assigning unmeasured thresholds. | Critical | Defined |
| ER05-02 | same | Defines service tiers 0–5 and explicit degradation order. | Critical | Defined |
| ER05-03 | same | Power scarcity may reduce availability but may never weaken authorization/revocation or promote uncommissioned services. | Critical | Defined |
| ER05-04 | same | Durable writes must deny if safe commit/readback cannot be guaranteed. | Critical | Defined |
| ER05-05 | `inventory/ER05_POWER_TIER_INTENT.json` | Machine-readable nonauthoritative power intent recorded. | High | Defined |
| ER05-06 | `docs/POWER_MEASUREMENT_ACCEPTANCE_CHECKLIST.md` | Future hardware measurement, shutdown/recovery and renewable-operation evidence requirements enumerated. | High | Defined |

## Tests

| Command / scenario | Environment | PASS / FAIL / NOT RUN | Evidence |
| --- | --- | --- | --- |
| Activate solar/wind equipment | Physical hardware | NOT RUN | Explicitly outside ER-05 |
| Measure battery/host/router draw | Physical hardware | NOT RUN | Future owner-approved window |
| Stop/start STOS services | Production | NOT RUN | No service-control authorization |
| Configure automated load shedding | Production | NOT RUN | Not implemented |
| Change network/uplink | Production | NOT RUN | Outside ER-05 |
| Change T03 authority | STOS | NOT RUN | T03 HOLD |

## Repairs, upgrades and Codex updates

| Action | Paths | Commit / PR | Verification |
| --- | --- | --- | --- |
| Define emergency power-tier contract | `docs/EMERGENCY_POWER_TIER_CONTRACT.md` | ER-05 branch / PR | Static review |
| Record machine-readable power intent | `inventory/ER05_POWER_TIER_INTENT.json` | ER-05 branch / PR | Static review |
| Add future measurement/acceptance checklist | `docs/POWER_MEASUREMENT_ACCEPTANCE_CHECKLIST.md` | ER-05 branch / PR | Static review |
| Register workflow evidence | this log + `workflow/INDEX.md` | ER-05 branch / PR | Static review |

## Next steps

- [ ] ER-06: define deterministic power-loss recovery/startup dependency contract without touching production services.
- [ ] Later inventory actual renewable hardware models from owner-provided labels/manuals.
- [ ] Later measure real router/host/service power draw in an isolated owner-approved window.
- [ ] Do not assign battery runtime or reserve thresholds until measured.
- [ ] Keep STOSnet and T03 commissioning HOLD.

## Safeguards

No runtime, service, network, power-controller or hardware mutation. No authority state change. No credentials, keys, learner/family records or private endpoints introduced.
