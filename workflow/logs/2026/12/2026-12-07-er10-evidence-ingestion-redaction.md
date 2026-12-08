# 2026-12-07 · ER-10 evidence ingestion and redaction procedure
- Repository: KhaemenesAcademy/STOSnet.github.io
- Date/timezone: 2026-12-07 America/New_York
- Type: evidence hygiene / privacy / follow-up
- Branch: `audit/stosnet-er10-evidence-ingestion-redaction-20261207`
- Status: procedure defined / live ingestion HOLD

## Conversation and decisions

ER-09 was merged and created the owner-fillable hardware inventory and one-claim-per-row evidence ledger.

ER-10 defines how future owner evidence is reduced to safe engineering facts before anything is committed to this public repository.

## Findings

| ID | Area | Result |
| --- | --- | --- |
| ER10-01 | Evidence ceilings | Each source type has a maximum evidence state; documentation cannot become behavioral proof. |
| ER10-02 | Privacy | Secrets, unique device identifiers, location data and private family/learner data are prohibited. |
| ER10-03 | Minimization | Prefer derived text claims over raw screenshots/photos/config exports. |
| ER10-04 | Metadata | EXIF, author/revision history, hidden content and filenames must be reviewed before any derived file commit. |
| ER10-05 | Ledger | One safe claim per row with traceable but nonsecret evidence reference. |
| ER10-06 | Commissioning | Ingested evidence remains separate from STOSnet/T03 commissioning. |

## Tests

Actual evidence ingestion/redaction: **NOT RUN**.  
Hardware/network/power tests: **NOT RUN**.

## Next steps

- [ ] After merge, populate only easy local facts first (router/AP and STOS host model/firmware/OS) when owner evidence is available.
- [ ] Keep raw label photos/config exports outside the public repository.
- [ ] ER-11: define a bounded local-system inventory receipt format for host/router facts that does not collect secrets.
- [ ] Keep production STOS unchanged.
- [ ] Keep STOSnet and T03 commissioning HOLD.

## Safeguards

No raw owner evidence, secret, identifier, credential, hardware activation, network mutation, service control or authority change is included.
