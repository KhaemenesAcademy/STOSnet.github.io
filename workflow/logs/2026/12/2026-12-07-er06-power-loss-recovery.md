# 2026-12-07 · ER-06 deterministic power-loss recovery and startup dependencies
- Repository: KhaemenesAcademy/STOSnet.github.io
- Date/timezone: 2026-12-07 America/New_York
- Type: design / recovery policy / follow-up
- Branch and SHA: `audit/stosnet-er06-power-loss-recovery-20261207`
- Status: recovery order defined / implementation HOLD

## Conversation and decisions

ER-05 was merged and defined power states, service criticality tiers, degradation order and the rule that low-power operation may reduce availability but never weaken security.

Existing `docs/RECOVERY_AND_FAILOVER.md` records historical Gateway recovery only and explicitly does not establish STOSnet recovery. ER-06 therefore defines a deterministic future recovery dependency order without starting/stopping any service.

## Observations and findings

| ID | Paths | Evidence | Priority | State |
| --- | --- | --- | --- | --- |
| ER06-01 | existing `docs/RECOVERY_AND_FAILOVER.md` | Historical Gateway recovery is not STOSnet recovery; future deterministic startup/revocation/policy readback remains required. | Critical | Preserved |
| ER06-02 | `docs/POWER_LOSS_RECOVERY_STARTUP_CONTRACT.md` | Defines R0-R9 dependency order from stable power through optional uplink. | Critical | Defined |
| ER06-03 | same | Power/network/process readiness cannot restore authority; protected services require durable/authority revalidation. | Critical | Defined |
| ER06-04 | same | Unexpected listener, Gateway bind change, stale revocation, unknown revision or unapproved route fail closed. | Critical | Defined |
| ER06-05 | `inventory/ER06_RECOVERY_ORDER_INTENT.json` | Machine-readable recovery state/dependency intent recorded. | High | Defined |
| ER06-06 | `docs/POWER_LOSS_RECOVERY_ACCEPTANCE_CHECKLIST.md` | Future isolated outage/restart negative tests and receipts enumerated. | High | Defined |

## Tests

| Command / scenario | Environment | PASS / FAIL / NOT RUN | Evidence |
| --- | --- | --- | --- |
| Reboot host/router | Production | NOT RUN | Outside ER-06 |
| Stop/start STOS services | Production | NOT RUN | No service-control authorization |
| Remove utility power | Physical hardware | NOT RUN | Future isolated test |
| Activate solar/wind equipment | Physical hardware | NOT RUN | Stored equipment untouched |
| Start STOSnet listener | Production | NOT RUN | Commissioning HOLD |
| Change T03 authority | STOS | NOT RUN | T03 HOLD |

## Repairs, upgrades and Codex updates

| Action | Paths | Commit / PR | Verification |
| --- | --- | --- | --- |
| Define deterministic recovery/startup contract | `docs/POWER_LOSS_RECOVERY_STARTUP_CONTRACT.md` | ER-06 branch / PR | Static review |
| Record machine-readable recovery intent | `inventory/ER06_RECOVERY_ORDER_INTENT.json` | ER-06 branch / PR | Static review |
| Add future outage/restart acceptance checklist | `docs/POWER_LOSS_RECOVERY_ACCEPTANCE_CHECKLIST.md` | ER-06 branch / PR | Static review |
| Register workflow evidence | this log + `workflow/INDEX.md` | ER-06 branch / PR | Static review |

## Next steps

- [ ] ER-07: define emergency node readiness manifest and operator runbook boundary.
- [ ] Later inventory actual router/power hardware and approved startup capabilities.
- [ ] Later perform an isolated recovery test only after implementation-specific controls exist.
- [ ] Preserve current Gaffer/Gateway operation and loopback binding.
- [ ] Keep STOSnet and T03 commissioning HOLD.

## Safeguards

No runtime, reboot, service, network, power-controller or authority mutation. No credentials, keys, learner/family records or private endpoints introduced.
