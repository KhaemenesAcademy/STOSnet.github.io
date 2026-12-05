# ER-03 router-neutral capability checklist

Status: **DESIGN CHECKLIST ONLY — NO HARDWARE SELECTED**

Use this checklist later against the actual emergency router/AP/switch hardware. Do not infer PASS from marketing language alone.

## Local-only operation

- [ ] Boots and provides LAN service with every WAN port disconnected.
- [ ] DHCP continues with WAN absent.
- [ ] Local protected DNS continues with WAN absent.
- [ ] Local configuration does not require a vendor cloud login after initial owner-approved setup.
- [ ] Local administrative access works without public DNS.
- [ ] Configuration can be backed up and restored locally.

## Segmentation

- [ ] Supports OWNER_ADMIN separation.
- [ ] Supports STOS_SERVICES separation.
- [ ] Supports EMERGENCY_GUEST separation.
- [ ] Supports INFRASTRUCTURE separation or equivalent firewall treatment.
- [ ] Guest-to-guest isolation can be enforced.
- [ ] Guest cannot reach router/switch/AP administration.
- [ ] Guest cannot reach unpublished STOS host ports.
- [ ] WAN cannot initiate access to local management by default.

## Naming and discovery

- [ ] Local DNS records can be defined without public DNS.
- [ ] Protected local records cannot be silently replaced by upstream DNS.
- [ ] Different zones can receive appropriate resolver/search-domain settings.
- [ ] Optional mDNS/Bonjour can be disabled or scoped.
- [ ] Captive portal can be disabled, or if enabled, does not become the sole service discovery path.
- [ ] No forced vendor hostname or SaaS dependency is required for local management.

## Firewall and routing

- [ ] Explicit inter-zone allow/deny rules are available.
- [ ] Explicit outbound policy is available.
- [ ] Explicit inbound WAN policy is available.
- [ ] No automatic port forwarding is required.
- [ ] UPnP/NAT-PMP or equivalent automatic publication can be disabled.
- [ ] Static routes can be reviewed before activation.
- [ ] Peer/mesh routes can be disabled unless explicitly commissioned.

## Recovery

- [ ] Device can restart without WAN and restore the same trust-zone policy.
- [ ] DHCP/DNS/firewall configuration survives power loss or restores from a verified local backup.
- [ ] Recovery does not fall back to an open/default SSID.
- [ ] Recovery does not expose management on the guest segment.
- [ ] Recovery does not auto-enable cloud remote management.

## Evidence required for future PASS

For each checked capability, preserve:
- hardware model and firmware version;
- exact local configuration export or redacted proof;
- test date;
- WAN physically disconnected test;
- guest/admin negative tests;
- restart recovery result;
- rollback instructions.

A marketing claim, UI screenshot, or successful Internet connection is not sufficient commissioning evidence.

**STOSnet commissioning remains HOLD. T03 remains HOLD.**
