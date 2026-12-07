# ER-05 power measurement and load-shedding acceptance checklist

Status: **FUTURE TEST CHECKLIST — NO POWER HARDWARE ACTIVATION**

This checklist is for a later owner-approved test window using the actual emergency hardware.

## Hardware inventory

- [ ] Record battery chemistry, model, nominal Wh/Ah and manufacturer storage guidance.
- [ ] Record solar controller model and supported input/output limits.
- [ ] Record wind controller/turbine model and supported limits.
- [ ] Record inverter/DC output model and efficiency information.
- [ ] Record router/AP model and firmware.
- [ ] Record STOS host model and power supply.
- [ ] Record optional switches, radios, storage devices and peripherals.
- [ ] Photograph/model-label evidence only when owner chooses to inspect stored equipment.

## Measurement method

- [ ] Use an appropriate wattmeter/power monitor for the supply path.
- [ ] Record instrument model and uncertainty where available.
- [ ] Measure host/router separately when practical.
- [ ] Measure combined baseline.
- [ ] Record idle, normal active and observed peak draw.
- [ ] Record startup/reboot peak behavior.
- [ ] Repeat long enough to capture periodic/background load.
- [ ] Record whether WAN/uplink was enabled.
- [ ] Record attached peripherals.
- [ ] Do not infer actual load solely from PSU nameplate ratings.

## Service classification

- [ ] Every service has a documented power tier.
- [ ] Every protected service lists Tier 0 dependencies.
- [ ] Tier 4 workloads can stop without corrupting authoritative state.
- [ ] Tier 3 workloads can defer/restart background jobs safely.
- [ ] Tier 2 essential subset is explicitly approved.
- [ ] Tier 5 uplink loss does not change local authority.
- [ ] Uncommissioned services remain unavailable regardless of tier.

## Low-power behavior

- [ ] PWR-CONSERVE reduces optional workloads without weakening security.
- [ ] PWR-CRITICAL denies new unsafe writes.
- [ ] Revocation/policy checks remain active or dependent operations deny.
- [ ] No listener broadens.
- [ ] No guest/admin boundary changes.
- [ ] No browser/local cache is promoted to authority.
- [ ] T03 state remains unchanged.

## Shutdown and recovery

- [ ] Safe shutdown order is documented.
- [ ] Protected mutations stop before durable writes become unsafe.
- [ ] Required state is committed/read back through approved mechanisms.
- [ ] Restart sequence is deterministic.
- [ ] Policy/identity/revocation/durable state is revalidated before protected services resume.
- [ ] Optional services do not start before their dependencies.
- [ ] Recovery does not automatically enable WAN publication.
- [ ] Recovery does not restore revoked sessions/peers.

## Renewable operation

- [ ] Test solar input separately when owner approves deployment.
- [ ] Test wind input separately when owner approves deployment.
- [ ] Test combined generation only within manufacturer limits.
- [ ] Record generation variability.
- [ ] Preserve a shutdown reserve.
- [ ] Verify local-only network operation with WAN disconnected.
- [ ] Verify load shedding does not depend on Internet/cloud telemetry.

## Evidence required for future PASS

Preserve:
- hardware/firmware versions;
- measurement date/time;
- power state;
- measurement table;
- test duration;
- service set;
- observed faults;
- restart/recovery receipts;
- rollback instructions.

No power-tier or runtime-duration claim is PASS until actual measurements exist.

**STOSnet commissioning remains HOLD. T03 remains HOLD.**
