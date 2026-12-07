# 2026-12-07 · ER-07 emergency node readiness manifest and operator runbook boundary
- Repository: KhaemenesAcademy/STOSnet.github.io
- Date/timezone: 2026-12-07 America/New_York
- Type: consolidation / operator boundary / follow-up
- Branch and SHA: `audit/stosnet-er07-readiness-manifest-runbook-20261207`
- Status: planning baseline consolidated / implementation HOLD

## Conversation and decisions

ER-06 was merged and established the deterministic R0-R9 recovery dependency order.

ER-07 consolidates ER-01 through ER-06 into one readiness manifest and defines the boundary for a future operator runbook. It does not create an activation procedure for today’s production system.

## Observations and findings

| ID | Paths | Evidence | Priority | State |
| --- | --- | --- | --- | --- |
| ER07-01 | `docs/EMERGENCY_NODE_READINESS_MANIFEST.md` | ER-01 through ER-06 contracts consolidated into one planning baseline. | Critical | Defined |
| ER07-02 | same | Non-negotiable invariants and still-HOLD implementation gaps listed explicitly. | Critical | Defined |
| ER07-03 | same | Future evidence ladder A-F established without skipping commissioning evidence. | High | Defined |
| ER07-04 | `docs/EMERGENCY_OPERATOR_RUNBOOK_BOUNDARY.md` | Future runbook may simplify workflow but may not weaken or manually replace authority. | Critical | Defined |
| ER07-05 | same | Forbidden operator actions and bounded status vocabulary defined. | High | Defined |
| ER07-06 | `inventory/ER07_READINESS_MANIFEST.json` | Machine-readable consolidated readiness/stop-condition state recorded. | High | Defined |

## Tests

| Command / scenario | Environment | PASS / FAIL / NOT RUN | Evidence |
| --- | --- | --- | --- |
| Live emergency activation | Production | NOT RUN | ER-07 is not an activation runbook |
| Router/AP change | Production | NOT RUN | Future Stage C or later |
| Power hardware activation | Physical hardware | NOT RUN | Future Stage D |
| Reboot/recovery exercise | Production/isolated | NOT RUN | Future Stage E |
| STOSnet commissioning | Production | NOT RUN | HOLD |
| T03 commissioning | STOS | NOT RUN | HOLD |

## Repairs, upgrades and Codex updates

| Action | Paths | Commit / PR | Verification |
| --- | --- | --- | --- |
| Consolidate readiness manifest | `docs/EMERGENCY_NODE_READINESS_MANIFEST.md` | ER-07 branch / PR | Static review |
| Define future operator runbook boundary | `docs/EMERGENCY_OPERATOR_RUNBOOK_BOUNDARY.md` | ER-07 branch / PR | Static review |
| Record machine-readable readiness manifest | `inventory/ER07_READINESS_MANIFEST.json` | ER-07 branch / PR | Static review |
| Register workflow evidence | this log + `workflow/INDEX.md` | ER-07 branch / PR | Static review |

## Next steps

- [ ] ER-08: perform a repository-only candidate hardware/software interface requirements matrix before selecting any implementation.
- [ ] Later inventory actual router/AP and renewable hardware from owner-provided model labels/manuals.
- [ ] Keep current production STOS behavior unchanged until isolated tests exist.
- [ ] Preserve Gateway loopback and all fail-closed authority boundaries.
- [ ] Keep STOSnet and T03 commissioning HOLD.

## Safeguards

No live activation, runtime mutation, network change, reboot, service control, power hardware use, credential/key change, data migration or authority change.
