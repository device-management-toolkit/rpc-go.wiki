# RPC Health / Status Command — Implementation Guide

> **Aliases:** `rpc health`, `rpc status`, `rpc doctor` — all map to the same backend (`StatusCmd`).

---

## Overview

This command answers one of two questions based on **live device state**:

- **Pre-activation** — Is this device ready to provision?
- **Post-activation** — Is this activated device manageable in production?

---

## Files Changed

| File | What Changed |
|------|-------------|
| `internal/cli/cli.go` | Registers `StatusCmd` with aliases `status`, `health`, `doctor` |
| `internal/commands/base.go` | `AMTBaseCmd` — MEI probe, WSMAN lazy setup, control mode |
| `internal/commands/status.go` | All health checks, output rendering, JSON contract |
| `internal/commands/status_test.go` | Unit tests for every check function and verdict path |

---

## Full Flow Diagram

```mermaid
flowchart TD
    A[rpc health / rpc status / rpc doctor] --> B[CLI alias maps to StatusCmd]
    B --> C[AMTBaseCmd.AfterApply]
    C --> D{Elevated and HECI available?}

    D -- No --> E[Fail or degrade gracefully]
    D -- Yes --> F[Read ControlMode]

    F --> G{ControlMode == 0?}

    G -- Yes --> H[Pre-activation path]
    H --> H1[adminCheck]
    H1 --> H2[meiCheck]
    H2 --> H3[deviceTypeCheck]
    H3 --> H4[AMT BIOS + version + DNS + link + LMS]
    H4 --> H5{Any blocking failure?}
    H5 -- Yes --> H6[ReadyToProvision = false]
    H5 -- No --> H7[ReadyToProvision = true]

    G -- No --> I[Post-activation path]
    I --> I1[adminCheck]
    I1 --> I2[meiCheck]
    I2 --> I3[WSMAN setup if password supplied]
    I3 --> I4[AMT + DNS + link + LMS + mode checks]
    I4 --> I5{WSMAN available and checks pass?}
    I5 -- No --> I6[PartialEvaluation / degraded result]
    I5 -- Yes --> I7[ManageableInProduction verdict]
```

---

## Execution Flow

### Stage 1 — CLI Entry

```
rpc health  /  rpc status  /  rpc doctor
        │
        │  cli.go maps all aliases → StatusCmd
        ▼
```

### Stage 2 — Base Initialization (`base.go`)

```
AMTBaseCmd.AfterApply()
        │
        ├─ amtCapableArch()?  No (ARM etc.) ──► return HECIDriverNotDetected
        │
        ├─ not elevated + SkipWSMANSetup?
        │       └─ best-effort GetControlMode() probe
        │           ├─ permanent error → degrade gracefully (non-vPro device)
        │           └─ other error    → return IncorrectPermissions
        │
        ├─ elevated: GetControlMode() with up to 4 retries
        │       ├─ success → HECIAvailable = true
        │       │            ControlMode   = 0 (pre) / 1 (CCM) / 2 (ACM)
        │       └─ fail    → HECIAvailable = false
        │                    (SkipWSMANSetup? degrade gracefully : return error)
        │
        └─ GetChangeEnabled() → LocalTLSEnforced
```

> **Permanent error** = `/dev/mei0` missing, ioctl mismatch (non-vPro Intel ME). These degrade gracefully instead of prompting for elevation.

### Stage 3 — Command Lifecycle

```
StatusCmd.BeforeApply()
  └─ SkipWSMANSetup = true
     (health runs without password; missing WSMAN = partial, not abort)

StatusCmd.Validate()
  └─ rejects --acm + --ccm together

StatusCmd.Run()
  ├─ gather(ctx)  →  result, []healthCheck
  ├─ JsonOutput?  →  outputStatusJSON()  or  renderStatus()
  └─ !HECIAvailable && !elevated && amtCapableArch && !permanentError
         └─ return IncorrectPermissions  (elevation would help)
```

### Stage 4 — State Selection (`gather`)

```
gather(ctx)
  │
  ├─ controlModeCheck()
  │       ├─ HECIAvailable = false  →  checkUnavailable (all checks degraded)
  │       ├─ ControlMode = 1 or 2   →  AlreadyActivated = true
  │       └─ ControlMode = 0        →  AlreadyActivated = false
  │
  ├─ AlreadyActivated?
  │       ├─ Yes → preparePostActivationWSMAN()
  │       │        SelectedCheckSet = post_activation[_acm|_ccm]
  │       │        → gatherPostActivation()
  │       │
  │       └─ No  → SelectedCheckSet = pre_activation[_acm|_ccm]
  │                → gatherPreActivation()
  │
  └─ returns (StatusResult, []healthCheck)
```

> `--acm` / `--ccm` flags narrow the selected check set but do not add new checks — they change how existing check failures are classified.

---

## WSMAN / Password Behavior

```
Password provided?
  ├─ No  → wsmanStatusDetail = "not provided; WSMAN-only checks skipped"
  │        WSMAN checks → unavailable (not fail)
  │        PartialEvaluation = true
  │        Non-WSMAN checks still run: MEI, platform, DNS, link, LMS, connection mode
  │
  └─ Yes → EnsureWSMAN() sets up client via local LMS (port 16992/16993)
             ├─ success → all checks run
             └─ fail    → PartialEvaluation = true, WSMAN checks = unavailable
```

---

## End-to-End Example

**Command:** `sudo ./rpc health` on a pre-provisioning ACM-ready vPro device (no `--host`, no password)

### Execution Steps

| Step | Action | Result |
|------|--------|--------|
| 1 | kong parses `health` and maps to `StatusCmd` | Command parsed |
| 2 | `AfterApply`: `GetControlMode()` returns `0` | `HECIAvailable=true`, `ControlMode=0` |
| 3 | `BeforeApply` executes | `SkipWSMANSetup=true` |
| 4 | `Run` calls `gather(ctx)` | Process initiates |
| 5 | `controlModeCheck` evaluates `ControlMode=0` | `AlreadyActivated=false` → routes to `gatherPreActivation` |
| 6–14 | Core prerequisite and platform checks run | ✓ Admin, MEI, vPro, MEBx, AMT, DNS, Link, LMS, controlMode all pass |
| 15 | Check for blocking failures | `hasProvisioningBlockingFailure = false` → `ReadyToProvision=true` |
| 16 | `finalSummary` evaluates check results | 0 failed, 0 warned → Device ready for ACM |
| 17 | `renderStatus` formats final output | Prints grouped output + SKU info |
| 18 | `Run` completes execution | Returns `nil` |

### Terminal Output

```
 AMT Health Check
  Detected state:  Pre-provisioning
  Selected checks: pre-activation

Passed
  ✓ Running as admin/root
  ✓ Intel MEI driver installed and responding — 2406.0.0.0, current
  ✓ Platform type: vPro
  ✓ MEBx enabled in BIOS
  ✓ AMT version 19.0.5 (supported)
  ✓ DNS suffix configured: corp.local
  ✓ AMT network link available for ACM checks
  ✓ LMS installed, running — 2406.0.0.0, current
  ✓ AMT activated state: Pre-provisioning

✓ Device is ready for ACM activation.
→ Proceed with ACM activation.

SKU Information
  Processor:        Intel(R) Core(TM) Ultra 9 185H
  Wired Adapter:    Intel Ethernet Connection (12) I219-V
  Wireless Adapter: Intel Wi-Fi 6E AX211 160MHz
  OS:               Ubuntu 24.04.2 LTS 6.8.0-51-generic
```

---

## Key Design Decisions

| Decision | Why |
|----------|-----|
| Three aliases, one backend | Single code path; no operator confusion |
| State-driven check selection | Avoids false failures from checks irrelevant to current state |
| MEBx inferred from `HECIAvailable` | No direct BIOS query API; HECI responding implies MEBx is enabled |
| DNS/link failures downgraded in auto/CCM | These are ACM-only requirements; CCM can proceed without them |
| Partial evaluation instead of hard fail | Reports all non-WSMAN data even without credentials |
| Injectable status hooks | Allows deterministic unit tests without real network or OS |
| `lspci` PATH hardened | Command runs as root; constrained PATH prevents unexpected binary execution |

---

## Code Implementation

### Core Data Types

```go
// One check result — every check function returns exactly this.
type healthCheck struct {
    label  string     // display name, also used to derive the JSON "id"
    state  checkState // pass | warn | fail | skip | unavailable
    detail string     // human-readable explanation shown in output
}

// Machine-readable snapshot of the full run — populated incrementally by check functions.
// Exported fields become the JSON "evaluation" and "checks" sections.
type StatusResult struct {
    MEIDriverPresent       bool   // set by meiCheck
    AlreadyActivated       bool   // set by controlModeCheck
    ControlMode            string // "Admin Control Mode" / "Client Control Mode" / "pre-provisioning"
    SelectedCheckSet       string // which pipeline ran: pre_activation / post_activation / ...
    ReadyToProvision       bool   // pre-activation verdict
    ManageableInProduction bool   // post-activation verdict
    PartialEvaluation      bool   // true when WSMAN checks couldn't run (no password)
    // ... plus individual fields for DNS, link, CIRA, TLS, KVM, OCR etc.
}
```

### How `gather` Works

```
gather(ctx):
  1. Create empty StatusResult and detect profile (auto / acm / ccm)
  2. Run controlModeCheck()
       → reads ControlMode set by base.go during startup
       → sets result.AlreadyActivated and result.ControlMode
  3. Branch:
       activated  → preparePostActivationWSMAN() + gatherPostActivation()
       not        → gatherPreActivation()
  4. Return (result, []healthCheck)
```

### How Each Check Function Works

Every check follows the same three-step pattern:

```go
func (cmd *StatusCmd) someCheck(result *StatusResult) healthCheck {
    // 1. Guard: if prerequisite missing, return unavailable immediately
    if !cmd.HECIAvailable {
        return healthCheck{label, checkUnavailable, "unavailable (MEI driver required)"}
    }

    // 2. Probe: call the real data source (AMT, WSMAN, OS, network)
    value, err := ctx.AMTCommand.GetSomeData()

    // 3. Decide: set the relevant result field and return pass/warn/fail
    result.SomeField = value
    if value == expectedGoodValue {
        return healthCheck{label, checkPass, "all good — " + value}
    }
    return healthCheck{label, checkFail, "something wrong: " + value}
}
```

### How `gatherPreActivation` and `gatherPostActivation` Work

```
1. Create empty []healthCheck slice
2. Run hard-prerequisite checks first (admin, MEI, platform)
   → if any fail, set verdict false and return early
3. Append remaining checks in order
   → each check updates result fields AND appends one healthCheck row
4. Compute final verdict from the collected checks
5. Return (result, checks)
```

### How `finalSummary` Works

```
finalSummary(result, checks):
  1. Count checks by state using summarizeChecks()
  2. Post-activation?
       → use ManageableInProduction + failed count to pick symbol + message
  3. Pre-activation?
       → check DeviceType first (non-vPro = ineligible)
       → check failed count + which labels failed (ACM-only vs general)
       → check warned count + whether DNS warn is the only warn
  4. Return (symbol "✓/!/✗", summary sentence, next action sentence)
```

### How Output Is Produced

```
renderStatus(w, result, checks):
  1. groupChecksByState(checks) → map of pass/warn/fail/skip/unavailable lists
  2. Write header: detected state + selected checks + password context
  3. Write each group: "Passed", "Warnings", "Failed", "Not verified"
  4. Write final summary line + next action line
  5. Write SKU info (CPU model, adapter names, OS)

outputStatusJSON(w, result, checks):
  1. Build statusJSONOutput struct with three top-level keys:
       metadata   → command, timestamp, rpcVersion, elevated, passwordProvided
       evaluation → all StatusResult scalar fields + check counts + overallResult
       checks     → []statusJSONCheck built from []healthCheck
                    (each label normalized to snake_case id)
  2. json.MarshalIndent + fmt.Fprintln
```
