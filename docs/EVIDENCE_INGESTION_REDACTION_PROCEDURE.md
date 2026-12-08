# ER-10 — Evidence ingestion and redaction procedure

Date: 2026-12-07  
Mode: **STATIC EVIDENCE-HYGIENE PROCEDURE / NO LIVE INGESTION**  
Status: **PROCEDURE DEFINED · EVIDENCE POPULATION HOLD**

This procedure defines how future owner-provided hardware evidence may be converted into safe engineering facts for the ER-09 inventory and evidence ledger.

ER-10 does not ingest any actual owner evidence, activate hardware, inspect stored equipment, modify a router, collect credentials, or change STOS/STOSnet/T03 runtime state.

## Core rule

**Raw evidence stays outside the public repository unless it has been explicitly reduced to safe engineering facts.**

The repository should contain:
- bounded engineering claims;
- owner-assigned aliases;
- redacted references;
- evidence-state labels;
- nonsecret measurements;
- test results.

The repository should not contain raw secrets, private identifiers, or source material merely because it is convenient.

## Evidence sources

Future evidence may come from:

- owner-provided hardware label photos;
- manufacturer manuals/datasheets;
- local system information;
- redacted router/AP configuration exports;
- local command output;
- measurement receipts;
- isolated-test receipts.

Each source type has a different evidence ceiling.

## Evidence ceilings

| Source type | Highest evidence state it can establish by itself |
| --- | --- |
| Owner statement without corroboration | OWNER_REPORTED |
| Hardware label/photo | LABEL_VERIFIED |
| Manufacturer manual/datasheet | MANUAL_VERIFIED |
| Local system command/output | LOCAL_SYSTEM_VERIFIED |
| Redacted configuration export | CONFIG_EXPORT_VERIFIED |
| Instrumented measurement | MEASURED |
| Owner-approved isolated behavioral test | ISOLATED_TEST_PASS |

A source cannot establish a stronger state merely because it looks authoritative.

## Intake workflow

### Step 1 — assign an owner alias

Before recording evidence, assign a nonunique engineering alias such as:
- `router-primary`
- `stos-host-primary`
- `battery-bank-a`
- `solar-controller-a`
- `wind-controller-a`

Do not use serial numbers, MAC addresses, account names, SIM identifiers, or other device-unique identifiers as aliases.

### Step 2 — classify the source

Record only:
- source type;
- source date if known;
- manufacturer/document name if public;
- component alias;
- evidence state ceiling.

Do not copy the entire source into the repository by default.

### Step 3 — identify prohibited data

Before extracting engineering facts, check for:
- passwords;
- passphrases;
- private keys;
- API/bearer tokens;
- recovery codes;
- usernames/account IDs where not needed;
- full serial numbers;
- MAC addresses;
- IMEI/IMSI/eSIM/SIM identifiers;
- public IP addresses when not needed for the claim;
- private LAN addressing/topology when not needed;
- Wi-Fi SSIDs if identifying/sensitive;
- Wi-Fi passwords;
- physical address/location;
- GPS coordinates;
- QR codes that encode credentials or identifiers;
- barcodes that encode serial/account data;
- family/learner names or records;
- cloud tenant/account identifiers;
- internal paths that expose private user names when not needed;
- certificate/private-key material;
- cookies/session identifiers;
- device enrollment secrets.

If prohibited data is present, do not commit the raw source.

### Step 4 — extract the minimum engineering fact

Examples:
- good: “Model supports 802.1Q VLANs.”
- good: “Firmware version locally reported as X.Y.Z.”
- good: “Measured idle draw: 8.4 W under test receipt ER10-M003.”
- bad: full router configuration export with credentials and addresses.
- bad: label photo containing full serial/QR code.
- bad: terminal output containing username, home path, tokens, or device IDs.

Record only what is necessary to support one claim.

### Step 5 — redact before repository use

If a textual excerpt or image-derived fact must be preserved, remove or mask prohibited fields before any repository commit.

Redaction must be irreversible in the committed artifact. Do not rely on:
- visual overlays that leave underlying text intact;
- CSS hiding;
- cropped screenshots whose metadata/embedded source still contains private data;
- document comments/track-changes containing removed data.

Prefer derived text facts over committing screenshots.

### Step 6 — metadata review

Before committing any derived file, inspect whether it may contain metadata such as:
- EXIF GPS/location;
- original filename containing a person/device identifier;
- author/creator name;
- document revision history;
- embedded thumbnails;
- comments/annotations;
- hidden layers;
- application paths;
- cloud document IDs.

If metadata cannot be confidently sanitized, do not commit the file. Record a textual fact instead.

### Step 7 — create one claim per ledger row

Each row should contain:
- evidence ID;
- component alias;
- category;
- one bounded claim;
- evidence state;
- safe evidence reference;
- review result;
- concise notes.

Do not bundle unrelated claims into one row.

### Step 8 — preserve source distinction

The ledger must distinguish:
- what the owner reported;
- what a label states;
- what a manual claims;
- what the local system reported;
- what a config export showed;
- what was actually measured;
- what an isolated test proved.

Do not silently upgrade documentation into behavioral proof.

### Step 9 — independent review before merge

Before committing a populated evidence row:
- confirm no prohibited data is present;
- confirm the claim matches the source;
- confirm the evidence state does not exceed the source type;
- confirm the row does not imply commissioning;
- confirm the evidence reference is safe.

If any check is uncertain, keep the row HOLD and leave sensitive material outside the repository.

## Evidence reference format

Use references such as:
- `owner-label-photo-held-private: router-primary / 2026-12-xx`
- `manufacturer-manual: Model ABC User Guide rev 2.1`
- `local-system-receipt: ER10-LS-001`
- `redacted-config-receipt: ER10-CFG-002`
- `measurement-receipt: ER10-M-003`
- `isolated-test-receipt: ER10-T-004`

A reference should be useful for traceability without exposing sensitive source content.

## Public manuals

Public manufacturer manuals may be cited by document title/version and, where appropriate, a public URL in discussion/review.

Do not mirror an entire copyrighted manual into the repository merely to prove a specification.

## Configuration exports

Configuration exports are high-risk evidence.

Before any derived evidence is recorded:
- remove secrets;
- remove unique identifiers not needed for the claim;
- remove public/private addresses not needed for the claim;
- remove SSIDs if identifying;
- remove usernames/account identifiers;
- remove certificates/keys/tokens;
- reduce the export to the exact relevant setting where practical.

Prefer a redacted receipt stating the observed setting rather than committing the entire export.

## Local command output

Local command output must be treated as potentially sensitive.

Before repository use:
- remove usernames and home-directory paths where irrelevant;
- remove hostnames if identifying;
- remove MAC/IP/device identifiers unless strictly required;
- remove tokens/cookies/environment secrets;
- remove unrelated process/file information;
- preserve the exact command and only the safe output needed to support the claim.

## Photos and labels

Hardware photos may contain:
- serials;
- QR codes;
- barcodes;
- account/service activation codes;
- GPS/EXIF data;
- nearby private surroundings.

Preferred practice:
1. inspect privately;
2. extract manufacturer/model/electrical facts;
3. record safe text facts in the ledger;
4. keep the raw photo outside the public repository.

## Measurement receipts

A measurement receipt should contain:
- component alias;
- date/time window;
- measurement instrument alias/model;
- supply path;
- test condition;
- observed value;
- uncertainty where known;
- attached peripherals/uplink state;
- evidence state `MEASURED`.

It should not contain private identifiers or unrelated system data.

## Isolated-test receipts

An isolated-test receipt should identify:
- exact test scenario;
- expected result;
- observed result;
- component/config revision;
- whether WAN was physically absent;
- negative cases tested;
- rollback result;
- evidence state `ISOLATED_TEST_PASS` only for the exact tested behavior.

A passing isolated test does not commission the component.

## Reject conditions

Evidence must not be committed if:
- a secret cannot be safely removed;
- a full serial/MAC/cellular identifier remains;
- location metadata remains and is unnecessary;
- the source/claim relationship is unclear;
- redaction is reversible;
- the claim would exceed the source’s evidence ceiling;
- the evidence implies commissioning without commissioning proof;
- the evidence contains private learner/family data.

## Current status

**ER-10 PROCEDURE: DEFINED**  
**OWNER EVIDENCE INGESTED: FALSE**  
**RAW PRIVATE EVIDENCE COMMITTED: FALSE**  
**HARDWARE ACTIVATION: FALSE**  
**LIVE NETWORK CHANGE: FALSE**  
**STOSnet COMMISSIONING: HOLD**  
**T03 COMMISSIONING: HOLD**
