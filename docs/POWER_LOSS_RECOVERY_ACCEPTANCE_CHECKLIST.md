# ER-06 power-loss recovery acceptance checklist

Status: **FUTURE TEST CHECKLIST — NO REBOOT OR SERVICE CONTROL AUTHORIZED**

Use this in a later isolated owner-approved recovery test.

## Pre-test evidence

- [ ] Exact host/router hardware and firmware recorded.
- [ ] Exact service revisions recorded.
- [ ] Gateway bind recorded before test.
- [ ] Current publication registry revision recorded.
- [ ] Current identity/policy/revocation state revisions recorded.
- [ ] Rollback/recovery path documented.
- [ ] Test contains no production learner/family data unless separately approved.

## Controlled shutdown / outage

- [ ] New protected mutations are stopped before unsafe power conditions.
- [ ] Required durable writes complete/read back through approved mechanisms.
- [ ] Optional workloads stop before critical integrity dependencies.
- [ ] No authorization control is disabled to extend runtime.
- [ ] Shutdown result/receipt is recorded.

## Startup phase verification

- [ ] R0 confirms stable power before protected startup.
- [ ] R1 restores local network foundation with WAN absent.
- [ ] Guest/admin/service segmentation is preserved.
- [ ] Gateway remains loopback-only.
- [ ] R2 validates durable state before protected services consume it.
- [ ] R3 validates identity/policy/revocation freshness.
- [ ] R4 validates commissioned native/private dependencies only.
- [ ] R5 validates STOSnet transport only if separately commissioned.
- [ ] R6 validates publication registry/adapters before protected routes appear.
- [ ] R7 restores essential apps only after authority/storage dependencies pass.
- [ ] R8 restores optional workloads only if power mode allows.
- [ ] R9 restores optional WAN/peer connectivity without widening trust.

## Negative cases

- [ ] Missing durable authority -> dependent protected route remains denied.
- [ ] Stale revocation -> deny.
- [ ] Unknown service revision -> HOLD.
- [ ] Unexpected listener -> HOLD/FAILED_CLOSED.
- [ ] Gateway bind different from approved baseline -> HOLD.
- [ ] Unapproved published route -> deny.
- [ ] WAN returns early -> no automatic external publication.
- [ ] Browser reconnect -> no revoked-session restoration.
- [ ] Peer returns -> no automatic route/authority grant.
- [ ] Power telemetry unavailable -> no authority bypass.

## Idempotence

- [ ] Repeating startup does not duplicate enrollment.
- [ ] Repeating startup does not duplicate route publication.
- [ ] Repeating startup does not duplicate grants.
- [ ] Repeating startup does not duplicate durable mutations.
- [ ] Failed phase cleanup is bounded.
- [ ] Restart converges on the same intended configuration.

## Partial recovery

- [ ] Local DHCP/DNS may recover while protected services stay HOLD.
- [ ] Safe CLASS A informational content may recover independently.
- [ ] Tier 2 services remain unavailable until their own dependencies pass.
- [ ] Tier 3/4 may remain off in CONSERVE mode.
- [ ] WAN may remain absent with local services still useful.

## Recovery receipts

- [ ] One correlation ID spans the recovery attempt.
- [ ] Each phase records expected/observed revision.
- [ ] READY/HOLD/FAIL result is explicit.
- [ ] Failure category is bounded and nonsecret.
- [ ] No private key/token/password/private learner data is logged.
- [ ] Operator override, if used, is recorded and cannot override authority failure.

No recovery test is PASS until actual hardware/service execution evidence exists.

**STOSnet commissioning remains HOLD. T03 remains HOLD.**
