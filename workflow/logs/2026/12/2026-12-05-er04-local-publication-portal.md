# 2026-12-05 · ER-04 zero-WAN service publication and local portal boundary
- Repository: KhaemenesAcademy/STOSnet.github.io
- Date/timezone: 2026-12-05 America/New_York
- Type: design / security boundary / follow-up
- Branch and SHA: `audit/stosnet-er04-local-publication-portal-20261205`
- Status: boundary defined / implementation HOLD

## Conversation and decisions

ER-03 was merged and defined offline naming, logical trust zones, default-deny segmentation and WAN-loss/restoration invariants.

ER-04 defines how EMERGENCY_GUEST may eventually reach explicitly published local services without exposing the production Gateway or turning discovery/captive-portal state into authority.

## Observations and findings

| ID | Paths | Evidence | Priority | State |
| --- | --- | --- | --- | --- |
| ER04-01 | existing `docs/SECURITY_CONTRACT.md` | No unauthenticated listeners, Gateway loopback-only, reject origin confusion/DNS rebinding/CSRF. | Critical | Preserved |
| ER04-02 | existing `docs/INTEGRATION_CONTRACT.md` | Explicit destination/request/channel binding; origin/CSRF mandatory for mutations; no remote promotion into Abby/Buddy private proof. | Critical | Preserved |
| ER04-03 | existing `docs/DARWIN_TLS_CONTRACT.md` | Nexus may receive only explicitly mapped routes; no proxy to 9844. | Critical | Preserved |
| ER04-04 | `docs/LOCAL_SERVICE_PUBLICATION_CONTRACT.md` | Route classes A-E and explicit publication registry contract defined. | Critical | Defined |
| ER04-05 | same | Local portal is navigation/information only and cannot mint STOS/STOSnet/T03 authority. | Critical | Defined |
| ER04-06 | `inventory/ER04_PUBLICATION_INTENT.json` | Machine-readable deny-by-default publication intent recorded. | High | Defined |
| ER04-07 | `docs/LOCAL_PORTAL_ACCEPTANCE_CHECKLIST.md` | Future zero-WAN, browser-security, recovery and Gateway-isolation tests enumerated. | High | Defined |

## Tests

| Command / scenario | Environment | PASS / FAIL / NOT RUN | Evidence |
| --- | --- | --- | --- |
| Live listener/proxy | Production | NOT RUN | Forbidden in ER-04 |
| Gateway LAN bind | Production | NOT RUN | Gateway loopback preserved |
| Captive portal deployment | Network | NOT RUN | Contract only |
| DNS/firewall modification | Network | NOT RUN | ER-03/04 remain design-only |
| STOS application route publication | Production | NOT RUN | Publication implementation HOLD |
| T03 authority change | STOS | NOT RUN | T03 HOLD |

## Repairs, upgrades and Codex updates

| Action | Paths | Commit / PR | Verification |
| --- | --- | --- | --- |
| Define service publication contract | `docs/LOCAL_SERVICE_PUBLICATION_CONTRACT.md` | ER-04 branch / PR | Static review |
| Record publication intent | `inventory/ER04_PUBLICATION_INTENT.json` | ER-04 branch / PR | Static review |
| Add future portal acceptance checklist | `docs/LOCAL_PORTAL_ACCEPTANCE_CHECKLIST.md` | ER-04 branch / PR | Static review |
| Register workflow evidence | this log + `workflow/INDEX.md` | ER-04 branch / PR | Static review |

## Next steps

- [ ] ER-05: define emergency service criticality/power-tier contract without touching power hardware.
- [ ] Later classify specific STOS applications/routes before any publication implementation.
- [ ] Keep raw Gateway 9844 loopback-only and non-published.
- [ ] Keep portal/discovery/captive portal nonauthoritative.
- [ ] Keep STOSnet and T03 commissioning HOLD.

## Safeguards

No source/runtime/network mutation. No listener, proxy, DNS record, firewall rule, captive portal, account, credential, key, learner/family record or power hardware change.
