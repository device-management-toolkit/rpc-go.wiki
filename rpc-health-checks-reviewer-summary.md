# RPC Health Checks - Single Master Checklist Matrix

## Detailed Design Notes (Moved from ADR)

### Direction

The current ADR focuses on reporting device status but does not go deep enough on diagnosing *why* a specific workflow would fail. The health check should not just report state — it should answer actionable questions based on that state:

- **Pre-provisioning:** Can this device be activated to ACM? To CCM? If not, what specific prerequisites are missing and what should the operator fix?
- **Already in CCM:** Is this device ready to be re-provisioned to ACM? What's blocking the upgrade (DNS suffix, wired link, etc.)?
- **Already in ACM:** Can this device be managed? Is CIRA connected, is the MPS reachable, is KVM functional?

The health check should follow the device through its current state and tell the operator what they can do next, not just what state it's in.

**You have many of the checks added already — it's a matter of tying them together to determine if a specific use case works end-to-end.**

### Use Cases the Health Check Should Answer

The health check should answer at least the following use cases:

1. Can the device be activated to ACM? If not, why?
2. Can the device be activated to CCM? If not, why?
3. Why is the device not connecting to MPS? **(most frequently asked question)**
4. Is KVM supported on this device? If not, is it because no monitor is connected or is it an ISM platform?
5. Does this AMT support wired, wireless, or both?
6. Is this a vPro or ISM platform? If not, why? (answered based on the combination of processor + ethernet adapter + chipset)

### ACM Pre-Activation Readiness Flow

```mermaid
flowchart TD
  A[Start ACM health check] --> B{Running as admin/root?}

  B -- No --> FALLBACK[Collect OS fallback info]
  B -- Yes --> C{Is Intel MEI driver installed?}

  C -- No --> FALLBACK
  C -- Yes --> D{MEI driver call succeeds?}

  D -- No / Error --> FALLBACK
  D -- Yes --> E[Collect MEI driver version and date]
  E --> F{Is the driver current? — older than ~1 year}

  F -- No --> F1[Warning: MEI driver may be outdated — recommend update]
  F -- Yes --> G[Detect platform manageability type]
  F1 --> G

  G --> H{Platform type}

  H -- Non-vPro --> FALLBACK
  H -- ISM / vPro --> V{AMT version?}

  V -- Below 11 --> V1[Warning: AMT version may not be supported — contact Intel team]
  V -- 11 --> V2[Warning: AMT v11 support may be limited]
  V -- 12+ --> V3[AMT version supported]

  V1 & V2 & V3 --> X{AMT provisioning state?}

  X -- ACM --> X1[Result: Device is already activated in ACM]
  X -- CCM --> I[Read DNS suffixes in parallel]
  X -- Pre-provisioning --> I

  I --> I1[Read AMT DNS suffix via MEI]
  I --> I2[Read OS DNS suffix]

  I1 & I2 --> J{At least one DNS suffix configured?}
  J -- No --> J1[Blocker: DNS suffix not configured — cannot activate to ACM]
  J -- Yes --> J2[Report configured DNS suffixes]

  J1 & J2 --> K[Check AMT wired link via MEI]
  K --> K1{Is AMT wired link up?}

  K1 -- Yes --> L{Is LMS installed?}

  K1 -- No --> W[Read AMT DNS suffix via MEI]
  W --> W1{AMT DNS suffix present?}
  W1 -- No --> W2[Blocker: Wired link down and no AMT DNS suffix]
  W1 -- Yes --> W3{Is AMT wireless supported? — via HECI}
  W3 -- No --> W4[Blocker: Wired link down and wireless not supported — cannot activate to ACM]
  W3 -- Yes --> L

  L -- No --> L1[Warning: LMS not installed — recommend installing LMS]
  L -- Yes --> L2{Is LMS running?}
  L2 -- No --> L3[Warning: LMS installed but not running — recommend starting LMS service]
  L2 -- Yes --> L4{Is LMS current? — older than ~1 year}
  L4 -- No --> L5[Warning: LMS may be outdated — recommend update]
  L4 -- Yes --> L6[LMS OK]

  L1 & L3 & L5 & L6 --> O[Result: Machine is ready for ACM activation]

  FALLBACK --> FA[Collect vPro SKU indicators]
  FA --> FA1[Processor model]
  FA --> FA2[Wired adapter name]
  FA --> FA3[Wireless adapter name]
  FA --> FA4[Chipset]
  FA1 & FA2 & FA3 & FA4 --> FB[Report collected SKU indicators]
  FB --> FC[Result: Manual validation required — verify vPro/ISM eligibility with Intel]
  FC --> FD[Note: Future goal — automate SKU detection without MEI]
```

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

