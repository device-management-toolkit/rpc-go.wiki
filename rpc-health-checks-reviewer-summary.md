# RPC Health Checks - Single Master Checklist Matrix

Detailed source: [RPC Health / Readiness Command — Consolidated Check List](rpc-health-checks-consolidated)

Keyword used in this table:

- R = Required
- C = Conditional (depends on path, policy, or AMT password/session)
- N/A = Not applicable

Brief column meanings:

- BIOS+MEI: AMT enabled in BIOS + MEI driver present
- Mode+Type: device type and control mode detection
- Net Links: wired/wireless support and link status
- LMS: LMS running status
- WSMAN: local WSMAN session availability
- CIRA: CIRA config, connected state, prerequisites
- Conn+Endpoint: connection mode + endpoint reachability
- DNS (ACM): DNS suffix correctness for ACM provisioning/upgrade
- KVM: KVM enabled + monitor + OCR check
- TLS+Consent: TLS trust inventory + redirection/consent baseline

| Device Type | State | Path | BIOS+MEI | Mode+Type | Net Links | LMS | WSMAN | CIRA | Conn+Endpoint | DNS (ACM) | KVM | TLS+Consent | SOL | IDE-R |
|-------------|-------|------|----------|-----------|-----------|-----|-------|------|---------------|-----------|-----|-------------|-----|-------|
| non-AMT/non-vPro | not activated | N/A | R | R | C | C | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A |
| ISM | pre-provisioned | N/A | R | R | R | R | N/A | N/A | N/A | C | N/A | N/A | N/A | N/A |
| vPro/AMT | pre-provisioned | N/A | R | R | R | R | N/A | N/A | N/A | R | N/A | N/A | N/A | N/A |
| ISM | CCM | CIRA | R | R | R | R | C | R | C | C | N/A | C | C | N/A |
| ISM | CCM | direct connection | R | R | R | R | C | N/A | R | C | N/A | C | C | N/A |
| ISM | ACM | CIRA | R | R | R | R | C | R | C | N/A | N/A | C | C | N/A |
| ISM | ACM | direct connection | R | R | R | R | C | N/A | R | N/A | N/A | C | C | N/A |
| vPro/AMT | CCM | CIRA | R | R | R | R | C | R | C | R | C | C | C | C |
| vPro/AMT | CCM | direct connection | R | R | R | R | C | N/A | R | R | C | C | C | C |
| vPro/AMT | ACM | CIRA | R | R | R | R | C | R | C | N/A | R | R | R | R |
| vPro/AMT | ACM | direct connection | R | R | R | R | C | N/A | R | N/A | R | R | R | R |

Note:

- For ISM in this matrix, KVM is not applicable while SOL is applicable.
- Password-dependent checks are Conditional because they become unavailable when AMT password is not provided.
- In CCM on vPro/AMT, KVM behavior is consent-policy driven; therefore KVM checks are Conditional in vPro/AMT CCM rows.

---

## Proposal: transpose to checks-as-rows

**Why.** The check list is the dimension that keeps growing (adding elevation, MEI responsiveness, AMT version, and splitting `Net Links`/`DNS` already pushes it past 15). Markdown tables scale gracefully downward but not sideways — long check names ("TLS configuration / trust inventory") work as row labels but truncate as column headers. Transposing also frees a column *next to the check name* — `Continue?` — which is the piece the original matrix is missing: it lets a reader derive the report grouping (Passed / Warnings / Failed / Not verified) from the table, not just "which checks apply."

Proposal: one row per **outcome line** — every `✓` or `/!` or `✗` message the command can print maps to exactly one row in the tables below. This is the single source of truth for *what message prints, in which report group, and whether the run continues*. Each row maps 1:1 to a code branch and a test case.

**Continue?:** whether the run proceeds to the next check (`no` = 🛑 Stop).

`{ver}` / `{date}` / `{suffix}` are runtime placeholders.

### Pre-activation states

| Check | Condition | Group | Continue? | Message |
| --- | --- | --- | --- | --- |
| Running as admin/root | elevated | Passed | yes | ✓ Running as admin/root |
| | not elevated | Failed | 🔴 no | ✗ Running as admin/root — cannot access MEI |
| MEI driver | installed, responding, current | Passed | yes | ✓ Intel MEI driver installed and responding — {ver} ({date}), current |
| | installed, responding, outdated | Warnings | yes | ! Intel MEI driver may be outdated — recommend update ({ver}, {date}) |
| | not responding | Failed | 🔴 no | ✗ Intel MEI driver installed and not responding — {ver} ({date}) |
| | not installed  | Failed | 🔴 no | ✗ Intel MEI driver not installed |
| Platform type | vPro | Passed | yes | ✓ Platform type: vPro |
| | ISM | Passed | yes | ✓ Platform type: ISM |
| | non-vPro | Failed | 🔴 no | ✗ Platform type: non-vPro, contact Intel for manual checks |
| MEBx enabled in BIOS | enabled | Passed | yes | ✓ MEBx enabled in BIOS |
| | disabled | Failed | yes | ✗ MEBx disabled in BIOS |
| AMT version | 11 ≤ version ≤ 21 | Passed | yes | ✓ AMT version {ver} (supported) |
| | version < 11 or > 21  | Warnings | yes | ! AMT version {ver} (not supported) |
| DNS suffix | configured | Passed | yes | ✓ DNS suffix configured: \{suffix\} |
| | OS suffix present, AMT suffix absent | Warnings | yes | ! OS DNS suffix configured: {suffix}, AMT DNS suffix not configured |
| | absent | Failed | yes | ✗ DNS suffix not configured -cannot activate to ACM |
| AMT wired/wireless link | wired up | Passed | yes | ✓ AMT wired link up |
| | wired down, wireless up | Failed | yes | ✗ Wired link is down. ACM activation cannot be done |
| | wired down, wireless unsupported | Failed | yes | ✗ Wired link down and wireless not supported - cannot activate to ACM |
| | wired down, AMT DNS suffix absent | Failed | yes | ✗ Wired link down and no AMT DNS suffix |
| LMS | installed, running, current | Passed | yes | ✓ LMS installed, running — {ver} ({date}), current |
| | installed, not running | Warnings | yes | ! LMS installed but not running — recommend starting LMS service |
| | installed, running, outdated | Warnings | yes | ! LMS installed, running — {ver} ({date}), outdated. Update LMS |
| | not installed | Warnings | yes | ! LMS not installed. Install LMS |

### Post-activation states (vPro/AMT, activated only)

| Check | Condition | Group | Continue? | Message |
| --- | --- | --- | --- | --- |
| AMT activated state | pre-provisioning | Passed | 🔴 no | ✓ AMT activated state: pre-provisioning |
| | Admin Control Mode | Passed | yes | ✓ AMT activated state: Admin Control Mode |
| | Client Control Mode | Passed | yes | ✓ AMT activated state: Client Control Mode |
| Connection mode | direct | Passed | yes | ✓ AMT Connection Mode: Direct |
| | CIRA, connected to MPS | Passed | yes | ✓ AMT Connection Mode: CIRA and Connected to MPS |
| | CIRA, connecting to MPS | Warnings | yes | ! AMT Connection Mode: CIRA and Connecting to MPS |
| | CIRA, disconnected from MPS | Failed | yes | ✗ AMT Connection Mode: CIRA and Disconnected to MPS |
| KVM | enabled, monitor connected | Passed | yes | ✓ KVM enabled, monitor connected |
| | not supported (ISM device) | Passed | yes | ✓ KVM not supported, ISM Device |
| | enabled, monitor not connected | Warnings | yes | ! KVM enabled, monitor not connected |
| | not enabled, monitor not connected | Warnings | yes | ! KVM not enabled, monitor not connected |
| OCR | supported and enabled | Passed | yes | ✓ OCR supported |
| | not supported (ISM device) | Passed | yes | ✓ OCR not supported, ISM Device |
| | supported, not enabled | Warnings | yes | ! OCR supported, not enabled |

> The post-activation states above apply only to vPro/AMT devices that are provisioned and activated. If the device is not activated, the post-activation checks do not apply and the report stops at the pre-activation set.

## AMT Health Check Report Format

The report is generated in a simple text format, with checks grouped by their outcome: Passed, Warnings, Failed, and Not verified. Each check is represented by a symbol indicating its status. The format looks as follows

```text
AMT Health Check
Passed
  ✓ < .. Passed Messages ..>
Warnings
  ! < .. Warning Messages ..>
Failed
  ✗ < .. Failed Messages ..>
Not verified
  · < .. Not verified Messages ..>

SKU Information
  Processor: < .. Processor Info ..>
  Wired Adapter: < .. Wired Adapter Info ..>
  Wireless Adapter: < .. Wireless Adapter Info ..>
  OS: < .. OS Info ..>
```

Here's some examples based on the above checks:

## AMT Health Check — Report Examples

Checks are grouped in this order: **Passed → Warnings → Failed → Not verified.**

Legend: `✓` passed · `\!` warning · `✗` failed (blocker) · `·` not verified

---

## Scenario 1 — ACM activated and all checks passed

```text
AMT Health Check

Passed
  ✓ Running as admin/root
  ✓ Intel MEI driver installed and responding — current
  ✓ Platform type: Intel vPro
  ✓ AMT version 19.0.5 (supported)
  ✓ DNS suffix configured (OS): corp.example.com
  ✓ AMT wired link up
  ✓ LMS installed, running — v2.19.0.0 (2025-02-04), current
  ✓ AMT activated state: Admin Control Mode
  ✓ AMT Connection Mode: CIRA and Connected to MPS
  ✓ KVM enabled, monitor connected
  ✓ OCR supported and enabled

SKU Information
  Processor: Intel Core i7-12700H
  Wired Adapter: Intel Ethernet Connection (12) I219-V
  Wireless Adapter: Intel Wi-Fi 6E AX211 160MHz
  OS: Microsoft Windows 11 Pro, Version 22H2 (Build 22621.1702)
```


## Scenario 1 — Ready for ACM activation (pre-provisioning, wired up)

```text
AMT Health Check

Passed
  ✓ Running as admin/root
  ✓ Intel MEI driver installed and responding — v2416.5.3.0 (2025-03-11), current
  ✓ Platform type: Intel vPro
  ✓ AMT version 19.0.5 (supported)
  ✓ DNS suffix configured: corp.example.com
  ✓ AMT wired link up
  ✓ LMS installed, running — v2.19.0.0 (2025-02-04), current
  ✓ AMT activated state: Pre-provisioning

SKU Information
  Processor: < .. Processor Info ..>
  Wired Adapter: < .. Wired Adapter Info ..>
  Wireless Adapter: < .. Wireless Adapter Info ..>
  OS: < .. OS Info ..>
```

## Scenario 2 — Ready, with warnings

```text
AMT Health Check

Passed
  ✓ Running as admin/root
  ✓ Intel MEI driver installed and responding
  ✓ Platform type: Intel vPro
  ✓ AMT version 19.0.5 (supported)
  ✓ DNS suffix configured: corp.example.com
  ✓ AMT wired link up
  ✓ AMT activated state: Pre-provisioning

Warnings
  ! MEI driver may be outdated — recommend update  (v1.85.0, 2023-04-02)
  ! LMS installed but not running — recommend starting LMS service
```

---

## Scenario 3 — Blocked: DNS suffix not configured

```text
AMT Health Check

Passed
  ✓ Running as admin/root
  ✓ Intel MEI driver installed and responding — current
  ✓ Platform type: Intel vPro
  ✓ AMT version 19.0.5 (supported)
  ✓ AMT wired link up
  ✓ LMS installed, running — v2.19.0.0 (2025-02-04), current
  ✓ AMT activated state: Pre-provisioning
Failed
  ✗ DNS suffix not configured — cannot activate to ACM
```

---

## Scenario 4 — Blocked: wired link down, wireless not supported

```text
AMT Health Check

Passed
  ✓ Running as admin/root
  ✓ Intel MEI driver installed and responding — current
  ✓ Platform type: Intel vPro
  ✓ AMT version 19.0.5 (supported)
  ✓ AMT DNS suffix present: corp.example.com
  ✓ AMT activated state: Pre-provisioning

Failed
  ✗ Wired link down and wireless not supported — cannot activate to ACM
```
---

## Scenario 5 — Blocked: wired link down, no AMT DNS suffix

```text
AMT Health Check

Passed
  ✓ Running as admin/root
  ✓ Intel MEI driver installed and responding — current
  ✓ Platform type: Intel vPro
  ✓ AMT version 19.0.5 (supported)
  ✓ DNS suffix configured (OS): corp.example.com
  ✓ AMT activated state: Pre-provisioning

Failed
  ✗ Wired link down and no AMT DNS suffix
```

## Scenario 6 — non-vPro device, cannot activate to ACM

```text
AMT Health Check

Passed
  ✓ Running as admin/root
  ✓ Intel MEI driver installed and responding — current
  ✓ Platform type: non-vPro, contact Intel for manual checks
```

