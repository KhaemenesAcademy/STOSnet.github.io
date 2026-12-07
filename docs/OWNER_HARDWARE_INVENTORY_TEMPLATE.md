# ER-09 — Owner-fillable emergency hardware inventory template

Date: 2026-12-07  
Mode: **STATIC INVENTORY TEMPLATE / NO HARDWARE ACTIVATION**  
Status: **TEMPLATE DEFINED · EVIDENCE EMPTY UNTIL OWNER POPULATES**

Use this template only from verified owner-provided labels, manuals, local system information, or later measured evidence.

Do not guess missing values.

## Privacy rule

Record only the minimum information needed for engineering and recovery.

Do **not** place any of the following in the repository:
- passwords;
- private keys;
- bearer/API tokens;
- recovery codes;
- account IDs;
- full device serial numbers;
- MAC addresses;
- IMSI/IMEI/eSIM identifiers;
- Wi-Fi passwords;
- private family/learner information;
- precise home address;
- other device-unique secrets.

Use an owner-assigned alias such as `router-primary`, `battery-bank-a`, or `stos-host-primary`.

## Evidence quality states

Each field should use one of:

- `UNKNOWN`
- `OWNER_REPORTED`
- `LABEL_VERIFIED`
- `MANUAL_VERIFIED`
- `LOCAL_SYSTEM_VERIFIED`
- `CONFIG_EXPORT_VERIFIED`
- `MEASURED`
- `ISOLATED_TEST_PASS`

A higher evidence state does not imply commissioning.

## Router / access point

- Owner alias:
- Manufacturer:
- Model:
- Hardware revision:
- Firmware version:
- Evidence state:
- Evidence reference:
- Local-only administration available:
- Vendor cloud required for local operation:
- DHCP available offline:
- Local DNS available offline:
- VLAN/zone segmentation available:
- Guest isolation available:
- Firewall rule controls available:
- UPnP/NAT-PMP disable control available:
- Local config backup/restore available:
- Notes:

## STOS host

- Owner alias:
- Manufacturer:
- Model/family:
- OS:
- OS version:
- CPU architecture:
- Power supply type/rating:
- Network interfaces used:
- Evidence state:
- Evidence reference:
- Boots without WAN:
- Local service supervision available:
- Gateway loopback evidence:
- Runtime/source attestation capability:
- Notes:

## Battery / power storage

- Owner alias:
- Manufacturer:
- Model:
- Chemistry:
- Nominal voltage:
- Nominal Ah:
- Nominal Wh:
- Recommended storage state:
- Recommended maintenance interval:
- Operating temperature range:
- Storage temperature range:
- Evidence state:
- Evidence reference:
- Notes:

## Solar controller / solar array

- Owner alias:
- Manufacturer:
- Controller model:
- Panel model/family:
- Rated panel watts:
- Maximum input voltage/current:
- Controller output voltage/current:
- Battery chemistry compatibility:
- Local telemetry available:
- Cloud dependency:
- Evidence state:
- Evidence reference:
- Notes:

## Wind controller / turbine

- Owner alias:
- Manufacturer:
- Turbine model:
- Controller model:
- Rated watts:
- Nominal voltage:
- Cut-in wind speed:
- Maximum safe wind specification:
- Controller output limits:
- Battery chemistry compatibility:
- Local telemetry available:
- Cloud dependency:
- Evidence state:
- Evidence reference:
- Notes:

## Inverter / DC distribution

- Owner alias:
- Manufacturer:
- Model:
- Continuous output watts:
- Surge output watts:
- Input voltage:
- Output type/voltage:
- Efficiency specification:
- Low-voltage cutoff behavior:
- Evidence state:
- Evidence reference:
- Notes:

## Switch / wired network

- Owner alias:
- Manufacturer:
- Model:
- Managed/unmanaged:
- VLAN support:
- PoE support:
- Local administration:
- Cloud dependency:
- Config backup/restore:
- Evidence state:
- Evidence reference:
- Notes:

## Optional uplink equipment

Use one section per cellular/satellite/secondary-WAN device.

- Owner alias:
- Uplink type:
- Manufacturer:
- Model:
- Local management:
- Standby/active power specification:
- External account/service required:
- Can remain powered off without affecting local LAN:
- Evidence state:
- Evidence reference:
- Notes:

## Measurement instrument

- Owner alias:
- Manufacturer:
- Model:
- Measurement type:
- Rated range:
- Stated accuracy/uncertainty:
- Evidence state:
- Evidence reference:
- Notes:

## Evidence reference rule

An evidence reference should point to one of:
- owner-provided label photo kept outside the public repository;
- manufacturer manual name/version;
- local command/output receipt with secrets redacted;
- redacted configuration export;
- later measurement receipt;
- isolated-test receipt.

Do not upload sensitive raw evidence merely to fill this template.

## Current status

**ER-09 TEMPLATE: READY FOR OWNER POPULATION**  
**ACTUAL HARDWARE INVENTORY: NOT YET POPULATED**  
**POWER HARDWARE ACTIVATION: FALSE**  
**LIVE NETWORK CHANGE: FALSE**  
**STOSnet COMMISSIONING: HOLD**  
**T03 COMMISSIONING: HOLD**
