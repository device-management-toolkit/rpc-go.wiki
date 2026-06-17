# ADR: RPC Health / Readiness Command (Pre + Post Activation)

## Context

Issue: <https://github.com/device-management-toolkit/rpc-go/issues/1244>

A single command is required to address two distinct questions:

- Pre-activation: can provisioning start safely now?
- Post-activation: is the activated device fully manageable in production?

Today these answers are assembled manually from multiple places (`rpc amtinfo`, local service checks, network checks, remote checks), which leads to inconsistent triage and repeated deployment failures.

The command should provide one consistent entry point for operators and automation:

- `./rpc health`, `./rpc status`, and `./rpc doctor` expose the same behavior.
- The command evaluates the current device state.
- The output shows the applicable pre-activation or post-activation checks.
- The output includes enough state context to explain why that check set was used.

## Solution

Adopt one command with one output contract and three command aliases:

Note: One of the three commands below needs to be finalized

- `rpc status`
- `rpc health`
- `rpc doctor`

All aliases map to the same command behavior.

The command evaluates device state and selects the applicable check set:

- Pre-activation: readiness-to-provision checks for devices that are not activated.
- Post-activation: manageability-health checks for devices that are already activated.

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

## End-to-End Flow

### Device-state selection flow

```mermaid
sequenceDiagram
  autonumber
  participant U as User
  participant C as CLI
  participant I as Command Init
  participant S as Check Set Selector
  participant P as PreCheckEngine
  participant Q as PostCheckEngine

  U->>C: rpc health/status/doctor
  C->>I: initialize context
  I-->>C: runtime + detected device state
  C->>S: select check set

  alt device is not activated
    S->>P: execute pre-activation checks
    P-->>U: text/json + detected state + pre outcome
  else device is activated
    S->>Q: execute post-activation checks
    Q-->>U: text/json + detected state + post outcome
  else state is ambiguous
    S->>P: execute pre-activation checks with warning
    P-->>U: text/json + warning + pre outcome
  end
```

### Pre-activation flow

```mermaid
sequenceDiagram
  autonumber
  participant U as User
  participant C as CLI
  participant I as Command Init
  participant P as PreCheckEngine
  participant A as AMT Local Interfaces
  participant O as OS
  participant L as LMS

  U->>C: rpc health/status/doctor
  C->>I: initialize context
  I-->>C: runtime + control state
  C->>C: detect not activated
  C->>P: execute pre checks

  P->>A: platform/profile checks
  P->>O: OS context checks
  P->>L: local manageability checks
  P->>P: compute pre result
  P-->>U: text/json + pre outcome
```

### Post-activation flow

```mermaid
sequenceDiagram
  autonumber
  participant U as User
  participant C as CLI
  participant I as Command Init
  participant Q as PostCheckEngine
  participant A as AMT Activated State
  participant R as Remote Infrastructure

  U->>C: rpc health/status/doctor
  C->>I: initialize context
  I-->>C: runtime + activation state
  C->>C: detect activated
  C->>Q: execute post checks

  Q->>A: state/session/security/feature checks
  Q->>R: remote reachability checks
  Q->>Q: compute post result
  Q-->>U: text/json + post outcome
```

## Existing Foundation and Evolution

Mike's baseline POC:

- Commit: `6a798fd feat: provide readiness status`
- Link: <https://github.com/device-management-toolkit/rpc-go/compare/main...doctor>

This ADR keeps that foundation and extends the command concept to a device-state driven health model.

## Implementation Alignment

- Current code already provides limited pre-activation baseline behavior.
- This ADR defines the target extension for device-state driven selection and post-activation behavior with the same command.

## Device-State Selection

The command determines whether to run pre-activation or post-activation checks based on device state.

1. Primary signal

     - If AMT is not activated → run pre-activation checks
     - If AMT is activated → run post-activation checks

2. Fallback (ambiguous state)

     - Default to pre-activation (safe fallback)
     - Emit warning in output

3. Output requirements

     - Always show the detected device state.
     - Always show which check set was selected.
     - Use pre-activation headings and final outcome for non-activated devices.
     - Use post-activation headings and final outcome for activated devices.
     - In JSON output, include `command`, `detected_state`, `selected_check_set`, `checks`, and `overall_result`.

## Sample Output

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

The same behavior applies to:

```
sudo ./rpc status
sudo ./rpc doctor
```

### Command selects post-activation checks

Command:
```
sudo ./rpc status
```

Output:

```
 AMT Manageability Health
  ────────────────────────
  Detected state: activated (ACM)
  Selected checks: post-activation

  ✓  AMT activated state                ACM active
  ✓  CIRA tunnel/session                connected to MPS
  ✓  TLS trust state                    AMT certificate trusted
  ✓  Feature policy                     KVM/SOL/IDER policy readable
  ✓  Remote manageability               reachable from management plane

  ╭────────────────────────────────────╮
  │ AMT device manageable in production │
  ╰────────────────────────────────────╯
```

- Device detected as activated
- Post-activation checks are executed

### JSON shape

```json
{
  "command": "status",
  "detected_state": "activated_acm",
  "selected_check_set": "post_activation",
  "overall_result": "healthy",
  "checks": [
    {
      "id": "amt_activated_state",
      "name": "AMT activated state",
      "status": "pass",
      "message": "ACM active"
    }
  ]
}
```

## References

- Issue #1244: <https://github.com/device-management-toolkit/rpc-go/issues/1244>
- Mike POC commit: <https://github.com/device-management-toolkit/rpc-go/compare/main...doctor>
