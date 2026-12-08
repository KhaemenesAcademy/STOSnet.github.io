# ER-10 — Evidence redaction pre-commit checklist

Status: **STATIC CHECKLIST — USE BEFORE ANY POPULATED EVIDENCE COMMIT**

For every future evidence item:

## Source and claim
- [ ] Owner alias assigned.
- [ ] Source type classified.
- [ ] One bounded engineering claim identified.
- [ ] Evidence state does not exceed source ceiling.
- [ ] Claim does not imply commissioning.

## Secret/identifier scan
- [ ] No password/passphrase.
- [ ] No private key/certificate secret.
- [ ] No API/bearer token.
- [ ] No recovery code.
- [ ] No account ID unless explicitly necessary and approved.
- [ ] No full serial number.
- [ ] No MAC address.
- [ ] No IMEI/IMSI/eSIM/SIM identifier.
- [ ] No Wi-Fi password.
- [ ] No private family/learner data.
- [ ] No precise address/GPS coordinate.
- [ ] No credential-bearing QR/barcode.

## Context minimization
- [ ] Unneeded IP addresses removed.
- [ ] Unneeded hostnames removed.
- [ ] Unneeded usernames/home paths removed.
- [ ] Unneeded SSIDs removed.
- [ ] Unrelated processes/files/settings removed.
- [ ] Only the minimum fact needed for the claim remains.

## File/metadata safety
- [ ] Redaction is irreversible.
- [ ] EXIF/location metadata removed or raw image not committed.
- [ ] Author/revision/comment metadata checked.
- [ ] Hidden layers/embedded thumbnails checked if applicable.
- [ ] Original filename does not reveal sensitive identity.
- [ ] If uncertain, source stays private and only a text fact is recorded.

## Ledger
- [ ] Unique evidence ID assigned.
- [ ] Component alias recorded.
- [ ] Category recorded.
- [ ] Safe evidence reference recorded.
- [ ] Review result uses approved vocabulary.
- [ ] One claim per row.
- [ ] No PASS inferred from unrelated evidence.

## Final boundary
- [ ] No runtime/network/power change was required merely to collect this evidence.
- [ ] No STOSnet/T03 commissioning claim is made.
- [ ] Sensitive source remains outside the public repository.

If any box cannot be checked, keep the evidence item **HOLD** and do not commit it.
