# ADR: RPC Health / Readiness Command (Pre + Post Activation)

## Context

Issue: <https://github.com/device-management-toolkit/rpc-go/issues/1244>

A single command is required to address two distinct questions:

- Pre-activation: can provisioning start safely now?
- Post-activation: is the activated device fully manageable in production?

Today these answers are assembled manually from multiple places (`rpc amtinfo`, local service checks, network checks, remote checks), which leads to inconsistent triage and repeated deployment failures.

The command should provide one consistent entry point for operators and automation.

## Solution

The command evaluates device state and selects the applicable check set:

- Pre-activation: readiness-to-provision checks for devices that are not activated.
- Post-activation: manageability-health checks for devices that are already activated.

### Device-State Selection

The command determines whether to run pre-activation or post-activation checks based on device state.

1. Primary signal

   - If AMT is not activated -> run pre-activation checks
   - If AMT is activated -> run post-activation checks

2. Fallback (ambiguous state)

   - Default to pre-activation (safe fallback)
   - Emit warning in output

3. Output requirements

   - Always show the detected device state.
   - Always show which check set was selected.
   - Use pre-activation headings and final outcome for   non-activated devices.
   - Use post-activation headings and final outcome for activated devices.
   - In JSON output, use three top-level sections: `metadata`, `evaluation`, and `checks`.
   - Include password context so operators can distinguish skipped vs unavailable post-activation checks when password is not provided.

The command outputs:

- human-readable text (operator focused)
- JSON (automation focused)
- detected device state
- selected check set
- A clear check-set-specific final outcome

## Command Interface

### Command names

- `./rpc status`
- `./rpc health`
- `./rpc doctor`

### Device state handling

- The command detects device state during initialization.
- The command runs pre-activation checks when the device is not activated.
- The command runs post-activation checks when the device is activated.
- The selected check set is shown in the output for clarity.

## High-Level Architecture

```text
User / Automation
    |
    | rpc health/status/doctor [--json]
    v
StatusCmd
    |
    +--> command initialization context
    |      - platform/runtime setup
    |      - device state detection
    |
    +--> check set selector
    |      - detect device state
    |      - select pre path for non-activated device
    |      - select post path for activated device
    |
    +--> check engine
    |
    +--> text/json renderer
```

### Pre-activation architecture

```text
PreCheckEngine
  ├─ Platform readiness checks
  │   ├─ AMT interface availability
  │   └─ activation state compatibility
  ├─ Identity/profile checks
  │   ├─ DNS consistency
  │   └─ device class compatibility (vPro vs ISM)
  ├─ Local prerequisites
  │   └─ LMS reachability
  └─ Network prerequisites
      ├─ wired/wireless link health
      └─ optional target reachability
```

### Post-activation architecture

```text
PostCheckEngine
  ├─ Activated state validity checks
  ├─ Tunnel/session checks (e.g., CIRA health)
  ├─ Security posture checks (certificate/trust state)
  ├─ Feature policy checks (KVM/SOL/IDER/consent profile)
  └─ Remote manageability reachability checks
```

## Implementation Alignment

- Current code already provides limited pre-activation baseline behavior.
- This ADR defines the target extension for device-state driven selection and post-activation behavior with the same command.

## Sample Output

Password behavior for scope of checks:

- Without AMT password input: run pre-activation checks only.
- With AMT password input: run pre-activation checks and, when the device is activated, include post-activation checks.

### Command selects pre-activation checks

Command:

```
sudo ./rpc health
```

Output:

```
 AMT Provisioning Readiness
  ──────────────────────────
  Detected state: pre-provisioning
  Selected checks: pre-activation

  ✓  MEI driver present (AMT device)    MEI/HECI driver detected
  ✓  Control mode                       pre-provisioning (ready to activate)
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

```
sudo ./rpc status
sudo ./rpc doctor
```

### Command selects post-activation checks

Command:

```
sudo ./rpc status --amt-password <password>
```

Output:

```
  AMT Manageability Health
  ────────────────────────
  Detected state: admin control mode
  Selected checks: post-activation

  ✓  MEI driver present (AMT device)      MEI/HECI driver detected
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

### JSON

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
    "totalChecks": 8,
    "passed": 0,
    "warned": 0,
    "failed": 3,
    "skipped": 0,
    "unavailable": 5,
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
    {"id": "control_mode", "name": "Control mode", "status": "unavailable", "message": "unavailable (MEI driver required)"},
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
    "totalChecks": 15,
    "passed": 7,
    "warned": 0,
    "failed": 1,
    "skipped": 1,
    "unavailable": 6
  },
  "checks": [
    {"id": "mei_driver_present_amt_device", "name": "MEI driver present (AMT device)", "status": "pass", "message": "MEI/HECI driver detected"},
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
    "totalChecks": 15,
    "passed": 13,
    "warned": 0,
    "failed": 1,
    "skipped": 1,
    "unavailable": 0
  },
  "checks": [
    {"id": "mei_driver_present_amt_device", "name": "MEI driver present (AMT device)", "status": "pass", "message": "MEI/HECI driver detected"},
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
    "totalChecks": 8,
    "passed": 5,
    "warned": 1,
    "failed": 2,
    "skipped": 0,
    "unavailable": 0
  },
  "checks": [
    {"id": "mei_driver_present_amt_device", "name": "MEI driver present (AMT device)", "status": "pass", "message": "MEI/HECI driver detected"},
    {"id": "amt_enabled_in_bios", "name": "AMT enabled in BIOS", "status": "pass", "message": "AMT/MEI interface accessible"},
    {"id": "control_mode", "name": "Control mode", "status": "pass", "message": "pre-provisioning (ready to activate)"},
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
- Mike POC commit: <https://github.com/device-management-toolkit/rpc-go/compare/main...doctor>
- Companion details document: [ADR-rpc-health-readiness-status-command-details.md](ADR-rpc-health-readiness-status-command-details.md)
