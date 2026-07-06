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
