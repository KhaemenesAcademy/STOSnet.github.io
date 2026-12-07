# 2026-12-07 · ER-09 owner-fillable hardware inventory and evidence ledger
- Repository: KhaemenesAcademy/STOSnet.github.io
- Date/timezone: 2026-12-07 America/New_York
- Type: inventory framework / evidence hygiene / follow-up
- Branch: `audit/stosnet-er09-hardware-inventory-ledger-20261207`
- Status: template/ledger defined / evidence population HOLD

## Conversation and decisions

ER-08 was merged and established the candidate interface requirements matrix.

ER-09 creates a privacy-bounded owner-fillable inventory and evidence ledger. It deliberately records no guessed hardware values and no device-unique secrets.

## Findings

| ID | Area | Result |
| --- | --- | --- |
| ER09-01 | Inventory template | Router/AP, host, battery, solar, wind, inverter/DC, switch, uplink and measurement fields defined. |
| ER09-02 | Evidence hygiene | Evidence-state vocabulary defined from UNKNOWN through ISOLATED_TEST_PASS. |
| ER09-03 | Privacy | Passwords, keys, tokens, account IDs, full serials, MACs, cellular identifiers, Wi-Fi passwords and precise address prohibited. |
| ER09-04 | Evidence ledger | One-claim-per-row ledger created with all initial entries HOLD/UNKNOWN. |
| ER09-05 | Commissioning | Documentation/evidence population explicitly does not commission STOSnet/T03. |

## Tests

All live hardware/network tests: **NOT RUN**.

## Next steps

- [ ] Populate router/AP and STOS-host records from locally verified information when available.
- [ ] Populate battery/solar/wind/inverter records only when the owner chooses to inspect labels/manuals.
- [ ] ER-10: define a static evidence-ingestion and redaction procedure before any owner evidence is committed.
- [ ] Keep current production STOS unchanged.
- [ ] Keep STOSnet and T03 commissioning HOLD.

## Safeguards

No hardware activation, network mutation, credential capture, sensitive identifier storage, power use, listener change, service control or authority change.
