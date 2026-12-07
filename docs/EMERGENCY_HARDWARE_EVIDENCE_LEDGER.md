# ER-09 — Emergency hardware evidence ledger

Date: 2026-12-07  
Status: **EMPTY EVIDENCE LEDGER / OWNER-FILLABLE**

This ledger tracks evidence for candidate emergency-node components without treating documentation as commissioning.

| Evidence ID | Component alias | Category | Claim | Evidence state | Evidence reference | Review result | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ER09-E001 | — | router/AP | — | UNKNOWN | — | HOLD | Await owner-provided inventory |
| ER09-E002 | — | STOS host | — | UNKNOWN | — | HOLD | Await owner-provided inventory |
| ER09-E003 | — | battery | — | UNKNOWN | — | HOLD | Await owner-provided inventory |
| ER09-E004 | — | solar | — | UNKNOWN | — | HOLD | Await owner-provided inventory |
| ER09-E005 | — | wind | — | UNKNOWN | — | HOLD | Await owner-provided inventory |
| ER09-E006 | — | inverter/DC | — | UNKNOWN | — | HOLD | Await owner-provided inventory |
| ER09-E007 | — | switch/network | — | UNKNOWN | — | HOLD | Await owner-provided inventory |
| ER09-E008 | — | optional uplink | — | UNKNOWN | — | HOLD | Await owner-provided inventory |
| ER09-E009 | — | measurement instrument | — | UNKNOWN | — | HOLD | Await owner-provided inventory |

## Ledger rules

- One claim per row.
- Never infer PASS from another row.
- Use only the evidence states defined in the owner-fillable inventory template.
- A manual can establish documented capability, not isolated behavior.
- A local config export can establish configuration state, not necessarily runtime behavior.
- A measurement establishes only what was measured under the recorded conditions.
- An isolated test establishes only the exact tested scenario.
- No row may say `COMMISSIONED` unless the separate commissioning process has completed.
- Sensitive identifiers and secrets are prohibited.

## Review results

Use only:
- `HOLD`
- `SUPPORTED_FOR_NEXT_TEST`
- `ISOLATED_TEST_PASS`
- `REJECTED`
- `SUPERSEDED`

These are evidence-review results, not authority states.

## Current status

**LEDGER CREATED: TRUE**  
**OWNER EVIDENCE RECORDED: FALSE**  
**COMMISSIONING EVIDENCE RECORDED: FALSE**
