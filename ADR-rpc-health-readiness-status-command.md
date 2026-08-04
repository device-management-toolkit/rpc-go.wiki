# ADR: RPC Health / Readiness Command (Pre + Post Activation)

- Status: Proposed
- Issue: <https://github.com/device-management-toolkit/rpc-go/issues/1244>

## Context and Problem Statement

We need a way to check device health and readiness that reduces manual debugging effort during customer enablement and troubleshooting.

The main goal of this feature is to identify what is configured correctly on a device, what prerequisites are missing, and what might be preventing AMT workflows from working as expected.

The capability needs to run on the device leveraging existing infrastructure and return a report showing what is configured correctly, what prerequisites are missing, and what may be preventing AMT workflows from working as expected.

## Decision

Leverage the rpc-go framework to implement a single command that evaluates device state and provides a report for two operating stages: pre-activation and post-activation. Provide an explicit password for post-activation checks.

### Pre-activation checks

In pre-activation, the focus is **readiness to provision** that includes the following checks for devices that are not activated

1. Is AMT enabled in BIOS
2. Is MEI driver present (AMT device)
3. Is LMS (Local Manageability Service) running
4. Does the device support vPro or ISM
5. Is DNS suffix correct (AMT vs OS)
6. Is wired network supported and is the link status up
7. Is wireless network supported and is the link status up

### Post-activation checks

In post-activation, the focus is **manageability health** that includes the following checks for devices that are already activated

1. Device activated state (Admin Control Mode, Client Control Mode)
2. AMT device type (vPro, ISM, etc.)
3. Is CIRA configuration correct
4. Is CIRA connected
5. Are CIRA prerequisites met
6. Is connection mode (CIRA/LAN) correct
7. Is KVM enabled
8. Is LMS (Local Manageability Service) running
9. Is Local WSMAN session available
10. Is Management endpoint reachable
11. Is Monitor connected for KVM
12. Is OCR enabled in BIOS
13. Is TLS configuration / trust inventory valid
14. Is redirection / consent baseline configured

### Password Scope Behavior

- Without AMT password input: select checks from detected state; for activated devices, run post-activation checks and mark WSMAN-dependent checks as unavailable/skipped.
- With AMT password input: select checks from detected state and execute the full post-activation check set when the device is activated.

### Command Interface

Aliases:

- `./rpc status`
- `./rpc health`
- `./rpc doctor`


### Output Requirements

- Always show detected device state.
- Always show selected check set.
- Use pre-activation headings and final outcome for non-activated devices
- Use post-activation headings and final outcome for activated devices
- Include password context so operators can distinguish skipped vs unavailable post-activation checks when password is not provided.
- Text-format behavior and wording should align with [AMT Health Check - Report Examples](#amt-health-check---report-examples).
- In JSON output, use top-level sections: `metadata` (command and execution metadata), `evaluation` (run context and roll-up outcome), and `checks` (per-check results with `id`, `name`, `status`, and `message`). JSON structure and field usage should align with [JSON Output Contract](#json-output-contract).

## Consequences

Positive:

- Operators and automation use one entry point for readiness and health.
- Check-set selection is explicit and predictable.
- JSON output becomes consistent and automation-friendly.

Trade-offs / costs:

- More command logic is centralized in one flow.
- Post-activation depth depends on AMT password availability.
- Ambiguous-state fallback may bias toward pre-activation checks and requires clear warning messaging.

## Alternatives Considered

1. Separate commands for pre-activation and post-activation.

      - Rejected because it increases operator choice burden and script branching.

2. Always run both check sets regardless of state.

      - Rejected because it increases noise and creates false failures when prerequisites are intentionally unavailable.

3. Post-activation checks without password-sensitive context.

      - Rejected because it obscures whether checks were skipped versus unavailable.

## AMT Health Check decision matrix

This matrix defines the health-check output model in a checks-as-rows format.
Each row represents one possible outcome line (`✓`, `!`, or `✗`) and captures the condition, report group, and run behavior. Use this as the canonical mapping between runtime checks, emitted messages, and test coverage.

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

## Sample Output

### Text Output

#### AMT Health Check Report Format

The report is generated in a simple text format, with checks grouped by their outcome: Passed, Warnings, Failed, and Not verified. Each check is represented by a symbol indicating its status.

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

  < ✓ | ! | ✗ > < .. Final state summary ..>
  → < .. Next action for operator ..>

SKU Information
  Processor: < .. Processor Info ..>
  Wired Adapter: < .. Wired Adapter Info ..>
  Wireless Adapter: < .. Wireless Adapter Info ..>
  OS: < .. OS Info ..>
```

#### AMT Health Check — Report Examples

Checks are grouped in this order: **Passed → Warnings → Failed → Not verified.**

Legend: `✓` passed · `\!` warning · `✗` failed (blocker) · `·` not verified

##### Scenario 1 — ACM activated and all checks passed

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

✓ Device is fully configured and ready for remote management.
→ No action required.

SKU Information
  Processor: Intel Core i7-12700H
  Wired Adapter: Intel Ethernet Connection (12) I219-V
  Wireless Adapter: Intel Wi-Fi 6E AX211 160MHz
  OS: Microsoft Windows 11 Pro, Version 22H2 (Build 22621.1702)
```

##### Scenario 1 — Ready for ACM activation (pre-provisioning, wired up)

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

✓ Device is ready for ACM activation.
→ Proceed with ACM activation.

SKU Information
  Processor: < .. Processor Info ..>
  Wired Adapter: < .. Wired Adapter Info ..>
  Wireless Adapter: < .. Wireless Adapter Info ..>
  OS: < .. OS Info ..>
```

##### Scenario 2 — Ready, with warnings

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

! Device is conditionally ready; activation can proceed with operational risks.
→ Start LMS service and update MEI driver, then re-run health check.
```

##### Scenario 3 — Blocked: DNS suffix not configured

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

✗ Device cannot be activated to ACM in current state.
→ Configure AMT/OS DNS suffix and re-run health check.
```

##### Scenario 4 — Blocked: wired link down, wireless not supported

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

✗ Device cannot be activated to ACM in current state.
→ Restore wired link or move to a network path that supports activation.
```

##### Scenario 5 — Blocked: wired link down, no AMT DNS suffix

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

✗ Device cannot be activated to ACM in current state.
→ Bring wired link up and configure AMT DNS suffix, then re-run health check.
```

##### Scenario 6 — non-vPro device, cannot activate to ACM

```text
AMT Health Check

Passed
  ✓ Running as admin/root
  ✓ Intel MEI driver installed and responding — current
  ✓ Platform type: non-vPro, contact Intel for manual checks

✗ Device is not eligible for ACM activation.
→ Perform manual platform validation with Intel guidance.
```

### JSON Output Contract

Use this JSON envelope for output structure:

- `metadata`: command and execution metadata
- `evaluation`: run context and roll-up outcome
- `checks`: per-check results with `id`, `name`, `status`, and `message`

Status values used in `checks[*].status`:

- `pass`
- `warn`
- `fail`
- `skip`
- `unavailable`

Representative JSON shape:

```json
{
  "metadata": {
    "command": "health",
    "timestamp": "2026-06-30T13:30:00+05:30",
    "rpcVersion": "3.x",
    "elevated": true,
    "passwordProvided": false
  },
  "evaluation": {
    "detectedState": "admin_control_mode",
    "selectedCheckSet": "post_activation",
    "overallStatus": "AMT password not provided; password-dependent checks unavailable",
    "totalChecks": 14,
    "passed": 6,
    "warned": 0,
    "failed": 1,
    "skipped": 1,
    "unavailable": 6
  },
  "checks": [
    {
      "id": "local_wsman_session",
      "name": "Local WSMAN session",
      "status": "unavailable",
      "message": "AMT password not provided; WSMAN-dependent checks unavailable"
    }
  ]
}
```

## References

- Issue #1244: <https://github.com/device-management-toolkit/rpc-go/issues/1244>
- Companion details document: [Design-rpc-health-readiness-status-command-details](Design-rpc-health-readiness-status-command-details)

---

### Future Items

- Add targeted ACM readiness mode: `./rpc health --acm`
  - Purpose: show exact blockers and next actions specific to ACM activation readiness.
- Add targeted CCM readiness mode: `./rpc health --ccm`
  - Purpose: show exact blockers and next actions specific to CCM activation readiness.
- Keep `./rpc health` as the default auto-detect mode, while `--acm` and `--ccm` provide explicit operator intent.

## Detailed Design Notes

Detailed design notes and reviewer comments are maintained in [rpc-health-checks-reviewer-summary.md](rpc-health-checks-reviewer-summary.md).

