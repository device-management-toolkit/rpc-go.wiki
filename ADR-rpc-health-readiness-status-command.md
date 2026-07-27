# ADR: RPC Health / Readiness Command (Pre + Post Activation)

- Status: Proposed
- Issue: <https://github.com/device-management-toolkit/rpc-go/issues/1244>

## Context and Problem Statement

We need a way to check device health and readiness that reduces manual debugging effort during customer enablement and troubleshooting.

The main goal of this feature is to identify what is configured correctly on a device, what prerequisites are missing, and what might be preventing AMT workflows from working as expected.

The capability needs to run on the device leveraging existing infrastructure and return a report showing what is configured correctly, what prerequisites are missing, and what may be preventing AMT workflows from working as expected.

## Decision

Leverage the rpc-go framework to implement a single command that evaluates device state and provide the report for two operating stages: pre-activation and post-activation. Provide a explicit password for post-activation checks.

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
- Text-format behavior and wording should align with the examples in [Sample Output (Text Format)](#sample-output-text-format).
- In JSON output, use top-level sections: `metadata` (command and execution metadata), `evaluation` (run context and roll-up outcome), and `checks` (per-check results with `id`, `name`, `status`, and `message`). JSON structure and field usage should align with the examples in [Sample Output (JSON Format)](#sample-output-json-format).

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

1. Always run both check sets regardless of state.

- Rejected because it increases noise and creates false failures when prerequisites are intentionally unavailable.

1. Post-activation checks without password-sensitive context.

- Rejected because it obscures whether checks were skipped versus unavailable.

## Sample Output

### Sample Output (Text Format)

#### Command selects pre-activation checks

Command:

```shell
sudo ./rpc health
```

Output:

```shell
  AMT Provisioning Readiness
  ──────────────────────────
  Detected state: pre-provisioning
  Selected checks: pre-activation

  ✓  AMT enabled in BIOS                AMT/MEI interface accessible
  ✓  MEI driver present (AMT device)    MEI/HECI driver detected
  ○  DNS suffix (AMT vs OS)             AMT DNS suffix not configured
  ✓  AMT device type                    Intel vPro (AMT Pro Corporate)
  ✓  LMS (Local Manageability Service)  listening on localhost:16992
  ✓  Wired network link                 connected
  ○  Wireless network link              disconnected

  ╭────────────────────────────────────╮
  │ AMT device ready to be provisioned │
  ╰────────────────────────────────────╯
```

- Device detected as not activated
- Pre-activation checks are executed
- This is the expected behavior when password is not provided.

The same behavior applies to:

```shell
sudo ./rpc status
sudo ./rpc doctor
```

#### Command selects post-activation checks

Command:

```shell
sudo ./rpc status --amt-password <password>
```

Output:

```shell
  AMT Manageability Health
  ────────────────────────
  Detected state: admin control mode
  Selected checks: post-activation

  ✓  AMT activated state                  admin control mode active
  ✓  AMT device type                      Intel vPro (AMT Pro Corporate)
  ✗  LMS (Local Manageability Service)    not reachable on localhost:16992/16993 (TLS)
  ✓  Local WSMAN session                  post-activation WSMAN checks available
  ✓  Connection mode                      outside enterprise (CIRA) via 10.190.213.16 (connected)
  ✓  CIRA configuration                   2 policies, 1 MPS entries
  ✓  CIRA connected                       connected to MPS
  ✓  CIRA prerequisites                   environment detection configured
  ✓  TLS configuration / trust inventory  mode Server, 1 trusted root certificate(s) in inventory
  ✓  Redirection / consent baseline       redirection listener=true enabledState=32771, user consent=none
  ✓  Management endpoint reachability     MPS reachable from device at 10.190.213.16:443
  –  OCR enabled in BIOS                  out of scope for current local checks
  ✓  Monitor connected for KVM            monitor detected
  ✓  KVM enabled                          redirection listener enabled (enabledState=32771)

  ╭────────────────────────────────────────────────────────────╮
  │ Device is fully configured and ready for remote management │
  ╰────────────────────────────────────────────────────────────╯
```

- Device detected as activated
- Post-activation checks are executed
- Post-activation checks are performed when password is provided.

### Sample Output (JSON Format)

The output contract below is the proposed contract for this ADR.

#### Proposed output contract

Top-level structure:

- `metadata`: command and execution metadata
- `evaluation`: run context and roll-up outcome
- `checks`: per-check results (`id`, `name`, `status`, `message`)

##### Scenario 1: AMT unavailable (MEI/HECI missing)

```json
{
  "metadata": {
    "command": "health",
    "timestamp": "2026-06-30T13:27:13+05:30",
    "rpcVersion": "3.x",
    "elevated": true,
    "passwordProvided": false
  },
  "evaluation": {
    "detectedState": "amt_unavailable",
    "selectedCheckSet": "pre_activation",
    "overallStatus": "Device does not have AMT | Prerequisites: MEI/HECI driver missing (install/enable Intel MEI driver and verify AMT-capable hardware)",
    "totalChecks": 7,
    "passed": 0,
    "warned": 0,
    "failed": 3,
    "skipped": 0,
    "unavailable": 4,
    "lmsFeaturesNotAvailable": [
      "All soft power actions (e.g. power on, sleep, reset)",
      "UEFI Profile Sharing Sync",
      "OS WiFi Network Sync",
      "Clock/Time Sync"
    ]
  },
  "checks": [
    {"id": "mei_driver_present_amt_device", "name": "MEI driver present (AMT device)", "status": "fail", "message": "MEI/HECI driver not detected"},
    {"id": "amt_enabled_in_bios", "name": "AMT enabled in BIOS", "status": "fail", "message": "AMT/MEI interface not accessible"},
    {"id": "dns_suffix_amt_vs_os", "name": "DNS suffix (AMT vs OS)", "status": "unavailable", "message": "unavailable (MEI driver required)"},
    {"id": "amt_device_type", "name": "AMT device type", "status": "unavailable", "message": "unavailable (MEI driver required)"},
    {"id": "lms_local_manageability_service", "name": "LMS (Local Manageability Service)", "status": "fail", "message": "not reachable on localhost:16992/16993 (TLS)"},
    {"id": "wired_network_link", "name": "Wired network link", "status": "unavailable", "message": "unavailable (MEI driver required)"},
    {"id": "wireless_network_link", "name": "Wireless network link", "status": "unavailable", "message": "unavailable (MEI driver required)"}
  ]
}
```

##### Scenario 2: Post-activation partial (password not provided)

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
    "overallStatus": "partial  AMT password not provided; WSMAN-only checks skipped | Prerequisites: AMT password missing (run with --password <AMT_PASSWORD>)",
    "totalChecks": 14,
    "passed": 6,
    "warned": 0,
    "failed": 1,
    "skipped": 1,
    "unavailable": 6
  },
  "checks": [
    {"id": "amt_activated_state", "name": "AMT activated state", "status": "pass", "message": "admin control mode active"},
    {"id": "amt_device_type", "name": "AMT device type", "status": "pass", "message": "Intel vPro (AMT Pro Corporate)"},
    {"id": "lms_local_manageability_service", "name": "LMS (Local Manageability Service)", "status": "fail", "message": "not reachable on localhost:16992/16993 (TLS)"},
    {"id": "local_wsman_session", "name": "Local WSMAN session", "status": "unavailable", "message": "AMT password not provided; WSMAN-only checks skipped"},
    {"id": "connection_mode", "name": "Connection mode", "status": "pass", "message": "outside enterprise (CIRA) via 10.190.213.16 (connected)"},
    {"id": "cira_configuration", "name": "CIRA configuration", "status": "unavailable", "message": "unavailable (WSMAN client required)"},
    {"id": "cira_connected", "name": "CIRA connected", "status": "pass", "message": "connected to MPS"},
    {"id": "cira_prerequisites", "name": "CIRA prerequisites", "status": "unavailable", "message": "unavailable (WSMAN client required)"},
    {"id": "tls_configuration_trust_inventory", "name": "TLS configuration / trust inventory", "status": "unavailable", "message": "unavailable (WSMAN client required)"},
    {"id": "redirection_consent_baseline", "name": "Redirection / consent baseline", "status": "unavailable", "message": "unavailable (WSMAN client required)"},
    {"id": "management_endpoint_reachability", "name": "Management endpoint reachability", "status": "pass", "message": "MPS reachable from device at 10.190.213.16:443"},
    {"id": "ocr_enabled_in_bios", "name": "OCR enabled in BIOS", "status": "skip", "message": "out of scope for current local checks"},
    {"id": "monitor_connected_for_kvm", "name": "Monitor connected for KVM", "status": "pass", "message": "monitor detected"},
    {"id": "kvm_enabled", "name": "KVM enabled", "status": "unavailable", "message": "unavailable (WSMAN client required)"}
  ]
}
```

##### Scenario 3: Post-activation fully configured (password provided)

```json
{
  "metadata": {
    "command": "health",
    "timestamp": "2026-06-30T13:33:00+05:30",
    "rpcVersion": "3.x",
    "elevated": true,
    "passwordProvided": true
  },
  "evaluation": {
    "detectedState": "admin_control_mode",
    "selectedCheckSet": "post_activation",
    "overallStatus": "Device is fully configured and ready for remote management",
    "totalChecks": 14,
    "passed": 12,
    "warned": 0,
    "failed": 1,
    "skipped": 1,
    "unavailable": 0
  },
  "checks": [
    {"id": "amt_activated_state", "name": "AMT activated state", "status": "pass", "message": "admin control mode active"},
    {"id": "amt_device_type", "name": "AMT device type", "status": "pass", "message": "Intel vPro (AMT Pro Corporate)"},
    {"id": "lms_local_manageability_service", "name": "LMS (Local Manageability Service)", "status": "fail", "message": "not reachable on localhost:16992/16993 (TLS)"},
    {"id": "local_wsman_session", "name": "Local WSMAN session", "status": "pass", "message": "post-activation WSMAN checks available"},
    {"id": "connection_mode", "name": "Connection mode", "status": "pass", "message": "outside enterprise (CIRA) via 10.190.213.16 (connected)"},
    {"id": "cira_configuration", "name": "CIRA configuration", "status": "pass", "message": "2 policies, 1 MPS entries"},
    {"id": "cira_connected", "name": "CIRA connected", "status": "pass", "message": "connected to MPS"},
    {"id": "cira_prerequisites", "name": "CIRA prerequisites", "status": "pass", "message": "environment detection configured"},
    {"id": "tls_configuration_trust_inventory", "name": "TLS configuration / trust inventory", "status": "pass", "message": "mode Server, 1 trusted root certificate(s) in inventory"},
    {"id": "redirection_consent_baseline", "name": "Redirection / consent baseline", "status": "pass", "message": "redirection listener=true enabledState=32771, user consent=none"},
    {"id": "management_endpoint_reachability", "name": "Management endpoint reachability", "status": "pass", "message": "MPS reachable from device at 10.190.213.16:443"},
    {"id": "ocr_enabled_in_bios", "name": "OCR enabled in BIOS", "status": "skip", "message": "out of scope for current local checks"},
    {"id": "monitor_connected_for_kvm", "name": "Monitor connected for KVM", "status": "pass", "message": "monitor detected"},
    {"id": "kvm_enabled", "name": "KVM enabled", "status": "pass", "message": "redirection listener enabled (enabledState=32771)"}
  ]
}
```

##### Scenario 4: Pre-activation ready to provision

```json
{
  "metadata": {
    "command": "health",
    "timestamp": "2026-06-30T13:35:00+05:30",
    "rpcVersion": "3.x",
    "elevated": true,
    "passwordProvided": true
  },
  "evaluation": {
    "detectedState": "pre_provisioning",
    "selectedCheckSet": "pre_activation",
    "overallStatus": "AMT device ready to be provisioned",
    "totalChecks": 7,
    "passed": 4,
    "warned": 1,
    "failed": 2,
    "skipped": 0,
    "unavailable": 0
  },
  "checks": [
    {"id": "mei_driver_present_amt_device", "name": "MEI driver present (AMT device)", "status": "pass", "message": "MEI/HECI driver detected"},
    {"id": "amt_enabled_in_bios", "name": "AMT enabled in BIOS", "status": "pass", "message": "AMT/MEI interface accessible"},
    {"id": "dns_suffix_amt_vs_os", "name": "DNS suffix (AMT vs OS)", "status": "fail", "message": "AMT=vprodemo.com OS=BA38RDL00632"},
    {"id": "amt_device_type", "name": "AMT device type", "status": "pass", "message": "Intel vPro (AMT Pro Corporate)"},
    {"id": "lms_local_manageability_service", "name": "LMS (Local Manageability Service)", "status": "fail", "message": "not reachable on localhost:16992/16993 (TLS)"},
    {"id": "wired_network_link", "name": "Wired network link", "status": "pass", "message": "connected"},
    {"id": "wireless_network_link", "name": "Wireless network link", "status": "warn", "message": "disconnected"}
  ]
}
```

## References

- Issue #1244: <https://github.com/device-management-toolkit/rpc-go/issues/1244>
- Companion details document: [Design-rpc-health-readiness-status-command-details](Design-rpc-health-readiness-status-command-details)

---

## Notes from Review

### Direction

The current ADR focuses on reporting device status but does not go deep enough on diagnosing *why* a specific workflow would fail. The health check should not just report state — it should answer actionable questions based on that state:

- **Pre-provisioning:** Can this device be activated to ACM? To CCM? If not, what specific prerequisites are missing and what should the operator fix?
- **Already in CCM:** Is this device ready to be re-provisioned to ACM? What's blocking the upgrade (DNS suffix, wired link, etc.)?
- **Already in ACM:** Can this device be managed? Is CIRA connected, is the MPS reachable, is KVM functional?

The health check should follow the device through its current state and tell the operator what they can do next, not just what state it's in.

**You have many of the checks added already — it's a matter of tying them together to determine if a specific use case works end-to-end.**

### Use Cases the Health Check Should Answer

Here are a few use cases I'm thinking about — we can build more on top of these:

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
# AMT Health Check — Report Examples

Checks are grouped in this order: **Passed → Warnings → Failed → Not verified.**

Legend: `✓` passed · `!` warning · `✗` failed (blocker) · `·` not verified

---

## Scenario 1 — Ready for ACM activation (pre-provisioning, wired up)

```
AMT Health Check

Passed
  ✓ Running as admin/root
  ✓ Intel MEI driver installed and responding — v2416.5.3.0 (2025-03-11), current
  ✓ Platform type: Intel vPro
  ✓ AMT version 19.0.5 (supported) — pre-provisioning
  ✓ DNS suffix configured: corp.example.com
  ✓ AMT wired link up
  ✓ LMS installed, running — v2.19.0.0 (2025-02-04), current

```
---

## Scenario 2 — Ready, with warnings

```
AMT Health Check

Passed
  ✓ Running as admin/root
  ✓ Intel MEI driver installed and responding
  ✓ Platform type: Intel vPro
  ✓ AMT version 19.0.5 (supported) — pre-provisioning
  ✓ DNS suffix configured: corp.example.com
  ✓ AMT wired link up

Warnings
  ! MEI driver may be outdated — recommend update  (v1.85.0, 2023-04-02)
  ! LMS installed but not running — recommend starting LMS service
```

---

## Scenario 3 — Blocked: DNS suffix not configured

```
AMT Health Check

Passed
  ✓ Running as admin/root
  ✓ Intel MEI driver installed and responding — current
  ✓ Platform type: Intel vPro
  ✓ AMT version 19.0.5 (supported) — pre-provisioning
  ✓ AMT wired link up
  ✓ LMS installed, running — v2.19.0.0 (2025-02-04), current

Failed
  ✗ DNS suffix not configured — cannot activate to ACM
```

---

## Scenario 4 — Blocked: wired link down, wireless not supported 

```
AMT Health Check

Passed
  ✓ Running as admin/root
  ✓ Intel MEI driver installed and responding — current
  ✓ Platform type: Intel vPro
  ✓ AMT version 19.0.5 (supported) — CCM
  ✓ AMT DNS suffix present: corp.example.com

Failed
  ✗ Wired link down and wireless not supported — cannot activate to ACM
```
---

## Scenario 5 — Blocked: wired link down, no AMT DNS suffix

```
AMT Health Check

Passed
  ✓ Running as admin/root
  ✓ Intel MEI driver installed and responding — current
  ✓ Platform type: Intel vPro
  ✓ AMT version 19.0.5 (supported) — pre-provisioning
  ✓ DNS suffix configured (OS): corp.example.com

Failed
  ✗ Wired link down and no AMT DNS suffix
```

---
## Proposal: AMT Health Check decision matrix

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

  < ✓ | ! | ✗ > < .. Final state summary ..>
  → < .. Next action for operator ..>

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

✓ Device is fully configured and ready for remote management.
→ No action required.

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

✓ Device is ready for ACM activation.
→ Proceed with ACM activation.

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

! Device is conditionally ready; activation can proceed with operational risks.
→ Start LMS service and update MEI driver, then re-run health check.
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

✗ Device cannot be activated to ACM in current state.
→ Configure AMT/OS DNS suffix and re-run health check.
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

✗ Device cannot be activated to ACM in current state.
→ Restore wired link or move to a network path that supports activation.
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

✗ Device cannot be activated to ACM in current state.
→ Bring wired link up and configure AMT DNS suffix, then re-run health check.
```

## Scenario 6 — non-vPro device, cannot activate to ACM

```text
AMT Health Check

Passed
  ✓ Running as admin/root
  ✓ Intel MEI driver installed and responding — current
  ✓ Platform type: non-vPro, contact Intel for manual checks

✗ Device is not eligible for ACM activation.
→ Perform manual platform validation with Intel guidance.
```
