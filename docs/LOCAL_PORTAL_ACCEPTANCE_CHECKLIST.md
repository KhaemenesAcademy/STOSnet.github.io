# ER-04 local portal / publication acceptance checklist

Status: **FUTURE ACCEPTANCE CHECKLIST — NO PORTAL IMPLEMENTATION SELECTED**

Use this only after a candidate local publication implementation exists.

## Publication registry

- [ ] Every published route has a stable publication ID.
- [ ] Every route is explicitly classified A/B/C/D/E.
- [ ] Unclassified routes default to deny.
- [ ] No wildcard or catch-all proxy exists.
- [ ] Browser input cannot select arbitrary upstream host, port, socket or filesystem path.
- [ ] Allowed methods are explicit.
- [ ] Request-size bounds are explicit.
- [ ] Audience and policy identifiers are explicit.
- [ ] Adapter identity/revision is recorded.
- [ ] Operator approval/review evidence is recorded.

## Gateway isolation

- [ ] Production Gateway remains `127.0.0.1:9844`.
- [ ] Guest cannot connect directly to Gateway 9844.
- [ ] Publication front is not a generic proxy to Gateway.
- [ ] No wildcard bind is introduced without separate review.
- [ ] No automatic router port forwarding exists.

## Portal authority

- [ ] Portal does not authenticate STOS merely from network presence.
- [ ] Captive-portal state is not accepted as STOS authority.
- [ ] Portal does not issue STOSnet enrollment.
- [ ] Portal does not grant Account Cloud/T03 authority.
- [ ] Portal does not expose owner/admin/native-private links.
- [ ] Portal does not store bearer tokens/private keys in localStorage.
- [ ] Portal remains optional as a discovery path.

## Browser security

- [ ] CLASS B routes require the owning STOS application's authentication.
- [ ] State-changing requests enforce origin policy.
- [ ] State-changing requests enforce CSRF protection where required.
- [ ] Logout/revocation denies subsequent requests without network disconnect.
- [ ] Reconnect/reload does not restore revoked authority.
- [ ] Oversized and malformed requests fail closed.
- [ ] Protected responses do not leak credentials or private authority evidence.

## Zero-WAN behavior

- [ ] Published local routes resolve and operate with WAN physically disconnected.
- [ ] Public DNS is not required for protected local service discovery.
- [ ] WAN restoration does not add published routes.
- [ ] WAN restoration does not expose local routes externally.
- [ ] Portal status accurately distinguishes local-only versus WAN-present without changing authority.

## Failure behavior

- [ ] Missing publication registry -> protected routes deny.
- [ ] Missing policy/authority -> protected routes deny.
- [ ] Stale revocation -> deny.
- [ ] Adapter mismatch/revision mismatch -> deny.
- [ ] Protected route failure does not fall back to raw Gateway access.
- [ ] Optional public informational page may remain available only if independently safe.

## Recovery

- [ ] On restart, registry revision is verified before protected publication resumes.
- [ ] Firewall/segmentation boundary is revalidated.
- [ ] Guest-visible route set is deterministic after restart.
- [ ] No recovery path exposes OWNER_ADMIN or NATIVE_PRIVATE.
- [ ] Rollback can remove publication front without modifying Gateway.

**STOSnet commissioning remains HOLD. T03 remains HOLD.**
