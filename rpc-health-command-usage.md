# `rpc health` — Usage Guide

Command name: `status`, with aliases `health` and `doctor` — all three are equivalent.

---

## Basic usage

**Linux**

```bash
sudo ./rpc health
```

**Windows** (PowerShell or Command Prompt)

```powershell
.\rpc.exe health
```

---

## Flags

| Flag | Description |
|---|---|
| `--acm` | Run ACM-specific checks; ACM prerequisites become hard failures |
| `--ccm` (`--cm`) | Run CCM-specific checks; ACM-only prerequisites are downgraded to warnings |
| `--host <host[:port]>` | Probe TCP reachability of a console/MPS endpoint (port defaults to `443`) |
| `--password <pw>` | AMT admin password; required to run the WSMAN-based post-activation checks |
| `-j`, `--json` | Machine-readable JSON output |
| `-v`, `--verbose` | Trace-level logging |

`--acm` and `--ccm` are mutually exclusive. Without either, the command runs in auto mode.

---

## Supplying the AMT password

Post-activation checks that talk to AMT over WSMAN need the AMT admin password:

```bash
# Linux
sudo ./rpc health --password 'YourP@ssw0rd'
```

```powershell
# Windows (elevated)
.\rpc.exe health --password 'YourP@ssw0rd'
```

Always single-quote the password so the shell does not interpret `!`, `$`, `@`, or other
special characters. It can also be supplied via the `AMT_PASSWORD` environment variable,
which keeps it out of shell history and out of `ps`.

---

## Common scenarios

**Before activation — can this device be provisioned?**

```bash
sudo ./rpc health            # auto: reports ACM and CCM readiness
sudo ./rpc health --acm      # strict: ACM prerequisites must all pass
sudo ./rpc health --ccm      # CCM only
```

**After activation — is the device manageable?**

```bash
sudo ./rpc health --password '<amt-password>'
```

Without `--password` the WSMAN-dependent checks (TLS/trust, CIRA config, redirection,
OCR, KVM) cannot run and are listed under **Not verified**. This is expected, not a failure.

**Check reachability of a console or MPS endpoint**

```bash
sudo ./rpc health --host console.example.com
sudo ./rpc health --host 10.0.0.5:8443
```

**JSON output for scripting or ticket attachment**

```bash
sudo ./rpc health --password '<amt-password>' --json > health.json
```

---

## Reading the output

Checks are grouped by outcome:

| Group | Symbol | Meaning |
|---|---|---|
| Passed | `✓` | Requirement satisfied |
| Warnings | `!` | Works, but not fully configured or not recommended |
| Failed | `✗` | Blocker — must be resolved |
| Not verified | `·` | Could not be evaluated (missing password, missing MEI, or not applicable) |

Example (post-activation, no password supplied):

```text
  AMT Health Check
  ────────────────
  Detected state: Admin Control Mode
  Selected checks: post-activation

  Password context: AMT password not provided; password-dependent checks are marked as Not verified

Passed
  ✓ Running as admin/root
  ✓ Intel MEI driver installed and responding — current
  ✓ Platform type: vPro
  ✓ MEBx enabled in BIOS
  ✓ AMT version 16.1.25 (supported)
  ✓ DNS suffix configured: corp.example.com
  ✓ AMT network link available for ACM checks
  ✓ AMT activated state: Admin Control Mode
  ✓ AMT Connection Mode: Direct

Warnings
  ! LMS installed but not running — recommend starting LMS service

Not verified
  · Requested mode alignment: auto mode (no --acm/--ccm constraint requested)
  · Management endpoint reachability: direct mode: use --host <console-address> to probe console reachability
  · Local WSMAN session: AMT password not provided; WSMAN-only checks skipped
  · TLS configuration / trust inventory: unavailable (WSMAN client required)
  · Redirection / consent baseline: unavailable (WSMAN client required)
  · OCR enabled in BIOS: unavailable (WSMAN client required)
  · KVM enabled: unavailable (WSMAN client required)

! Some prerequisites missing or not fully configured.
→ Review warnings and re-run health check after remediation.

SKU Information
  Processor: Intel(R) Core(TM) Ultra 9 386H
  Wired Adapter: Intel Corporation Device 57b3
  Wireless Adapter: Not detected
  OS: Ubuntu 24.04.4 LTS 6.17.0-14-generic
```

Re-running with `--password` moves the WSMAN-dependent rows into Passed, Warnings, or
Failed. `Requested mode alignment` stays under Not verified until `--acm` or `--ccm` is
given.

---

## Example outputs by device type

The command adapts both the checks it runs and the verdict it prints to the platform SKU
and the current control mode. The `SKU Information` block is omitted from the examples
below for brevity.

### 1. Non-vPro device

An Intel ME device without AMT support. The MEI driver is present and responds, but the
AMT-specific ioctl is rejected, so the platform is identified as ineligible and the run
stops right after the platform check — there is no point evaluating AMT prerequisites on
a device that cannot be provisioned.

```bash
sudo ./rpc health
```

```text
  AMT Health Check
  ────────────────
  Detected state: Pre-provisioning
  Selected checks: pre-activation

Passed
  ✓ Running as admin/root
  ✓ Intel MEI driver installed, non-AMT Intel ME device
  ✓ Platform type: non-vPro, contact Intel for manual checks

✗ Device is not eligible for ACM activation.
→ Perform manual platform validation with Intel guidance.
```

Only three rows appear because the platform check is a stop condition. This is a correct
result, not a truncated run. No password is needed — the run never reaches a WSMAN check.

### 2. ISM device (Intel Standard Manageability)

ISM is a reduced SKU: it can be provisioned like vPro, but it does not implement KVM or
One-Click Recovery. It runs through both the pre-activation and post-activation check sets
— the phase is chosen from the control mode, exactly as for vPro.

Before activation the output is identical to a vPro device (example 3 below) apart from the
`Platform type: ISM` row: KVM and OCR are post-activation checks that need a WSMAN session,
so the ISM-specific messaging only appears once the device is activated.

```bash
sudo ./rpc health --password 'YourP@ssw0rd'
```

```text
  AMT Health Check
  ────────────────
  Detected state: Admin Control Mode
  Selected checks: post-activation

  Password context: AMT password provided; full post-activation checks executed

Passed
  ✓ Running as admin/root
  ✓ Intel MEI driver installed and responding — current
  ✓ Platform type: ISM
  ✓ MEBx enabled in BIOS
  ✓ AMT version 16.1.25 (supported)
  ✓ DNS suffix configured: corp.example.com
  ✓ AMT network link available for ACM checks
  ✓ LMS installed, running — current
  ✓ AMT activated state: Admin Control Mode
  ✓ Local WSMAN session available
  ✓ AMT Connection Mode: Direct
  ✓ mode Server, 2 trusted root certificate(s) in inventory
  ✓ redirection listener=true enabledState=32771, user consent=all
  ✓ OCR not supported, ISM Device
  ✓ KVM not supported, ISM Device

Not verified
  · Requested mode alignment: auto mode (no --acm/--ccm constraint requested)
  · Management endpoint reachability: direct mode: use --host <console-address> to probe console reachability

✓ Device is fully configured and ready for remote management.
→ No action required.
```

Note the last two Passed rows — on a vPro device these would report the actual OCR and
KVM state.

### 3. vPro device, not provisioned

The pre-activation check set. This device is ACM-ready: wired link up and an AMT DNS
suffix configured.

```bash
sudo ./rpc health           # auto mode
sudo ./rpc health --acm     # strict: ACM prerequisites must all pass
```

```text
  AMT Health Check
  ────────────────
  Detected state: Pre-provisioning
  Selected checks: pre-activation

Passed
  ✓ Running as admin/root
  ✓ Intel MEI driver installed and responding — current
  ✓ Platform type: vPro
  ✓ MEBx enabled in BIOS
  ✓ AMT version 16.1.25 (supported)
  ✓ DNS suffix configured: corp.example.com
  ✓ AMT network link available for ACM checks
  ✓ LMS installed, running — current
  ✓ AMT activated state: Pre-provisioning

✓ Device is ready for ACM activation.
→ Proceed with ACM activation.
```

If the wired link is down or no AMT DNS suffix is set, those become failures under
`--acm` but only warnings in auto/CCM mode, and the verdict changes to:

```text
! ACM prerequisites are not met, but CCM activation can still proceed.
→ Proceed with CCM, or resolve DNS/wired prerequisites and re-run health check for ACM.
```

### 4. vPro device in CCM

A device activated in Client Control Mode. The full post-activation check set runs and
every capability is evaluated against its real state.

```bash
sudo ./rpc health --password 'YourP@ssw0rd'

# assert the device really is in CCM
sudo ./rpc health --ccm --password 'YourP@ssw0rd'
```

```text
  AMT Health Check
  ────────────────
  Detected state: Client Control Mode
  Selected checks: post-activation

  Password context: AMT password provided; full post-activation checks executed

Passed
  ✓ Running as admin/root
  ✓ Intel MEI driver installed and responding — current
  ✓ Platform type: vPro
  ✓ MEBx enabled in BIOS
  ✓ AMT version 16.1.25 (supported)
  ✓ AMT network link available for ACM checks
  ✓ LMS installed, running — current
  ✓ AMT activated state: Client Control Mode
  ✓ Local WSMAN session available
  ✓ AMT Connection Mode: Direct
  ✓ redirection listener=true enabledState=32771, user consent=all (CCM default)
  ✓ OCR supported and enabled
  ✓ KVM enabled, monitor connected

Warnings
  ! AMT=corp.example.com OS=lab.example.com (verify provisioning cert/profile domain alignment)
  ! TLS disabled on management interface

Not verified
  · Requested mode alignment: auto mode (no --acm/--ccm constraint requested)
  · Management endpoint reachability: direct mode: use --host <console-address> to probe console reachability

✓ Device is fully configured and ready for remote management.
→ No action required.
```

> **Verdict vs warnings.** In Direct mode the verdict is driven by failed checks only, so
> warnings like the two above do not downgrade it. The device is reachable and manageable;
> the warnings are advisory. A failed check would flip the verdict to
> `✗ Device requires attention before management workflows can proceed.`

Adding `--ccm` inserts a `Requested mode alignment` check that fails if the device turns
out to be in any other mode:

```text
Failed
  ✗ --ccm/--cm requested but device is not in Client Control Mode
```

### 5. vPro device in ACM

The fully-provisioned target state, shown here with a CIRA connection to an MPS server.

```bash
sudo ./rpc health --password 'YourP@ssw0rd'

# assert the device really is in ACM
sudo ./rpc health --acm --password 'YourP@ssw0rd'
```

```text
  AMT Health Check
  ────────────────
  Detected state: Admin Control Mode
  Selected checks: post-activation (ACM profile)

  Password context: AMT password provided; full post-activation checks executed

Passed
  ✓ Running as admin/root
  ✓ Intel MEI driver installed and responding — current
  ✓ Platform type: vPro
  ✓ MEBx enabled in BIOS
  ✓ AMT version 16.1.25 (supported)
  ✓ DNS suffix configured: corp.example.com
  ✓ AMT network link available for ACM checks
  ✓ LMS installed, running — current
  ✓ device is in Admin Control Mode (ACM)
  ✓ AMT activated state: Admin Control Mode
  ✓ Local WSMAN session available
  ✓ AMT Connection Mode: CIRA and Connected to MPS
  ✓ CIRA configured: 1 remote access policy, 1 MPS server
  ✓ CIRA tunnel active
  ✓ environment detection configured
  ✓ mode Server, 2 trusted root certificate(s) in inventory
  ✓ redirection listener=true enabledState=32771, user consent=none
  ✓ MPS reachable via active CIRA tunnel (OS probe blocked at mps.example.com:4433)
  ✓ OCR supported and enabled
  ✓ KVM enabled, monitor connected

✓ Device is fully configured and ready for remote management.
→ No action required.
```

The three CIRA rows only appear when the device is in CIRA mode; in Direct mode they are
omitted entirely rather than reported as skipped.

---
