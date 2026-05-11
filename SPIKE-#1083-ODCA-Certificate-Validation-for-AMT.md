## 1. Issue Explanation

Issue Link: https://github.com/device-management-toolkit/rpc-go/issues/1083

For AMT 19+ activation, users often rely on `--skip-amt-cert-check` to get through TLS setup. This bypasses ODCA certificate verification logic that should be enforced in normal secure flows.

The feature request is to ensure ODCA certificate chains presented by AMT are validated. This is needed beacause the Intel AMT ODCA certificate is used as an Intel AMT TLS Server certificate for mutual TLS provisioning, assuring that the configuration software is communicating with authentic Intel AMT firmware.

Goal: make activation succeed securely by default without requiring `-n` or `--skip-amt-cert-check` in standard environments.

## 2. Current Behavior (Current Implementation)
- CLI has `--skip-amt-cert-check` and propagates it into activation context.
- TLS config is built in `internal/certs/lmsTls.go` via `GetTLSConfig`.
- In pre-provisioning mode (`mode == 0`), during TLS handshake to AMT/LMS, the callback invokes:
  - `VerifyCertificates`
  - `VerifyLeafCertificate`
  - `VerifyROMODCACertificate`
  - `VerifyFullChain`
- So the certificate checks are performed client-side by rpc-go (edge node process), as part of the TLS connection setup to AMT/LMS.
- Root pool for chain validation is loaded from embedded cert store (`internal/certs/trustedstore/*.cer`) using `LoadRootCAPool`.

### Key Implementation Points
| Concern | File |
|---|---|
| TLS config and peer certificate checks | `internal/certs/lmsTls.go` |
| Embedded trusted root loading | `internal/certs/embed.go` |
| Insecure bypass flag definition | `internal/cli/cli.go` |
| Activation path (consumes TLS config) | `internal/commands/activate/local.go` |
### Observed Problem
- Customers pass `--skip-amt-cert-check` during activation on AMT 19+ platforms.
- This sets `InsecureSkipVerify = true` on the TLS config, disabling all
  certificate chain validation against trusted roots.
- The transport (mTLS) remains secure, but the ODCA chain is never verified.
---

## 3. DMT Architecture — Console vs Cloud Paths
**Is this feature for local (console) activation only, or also for cloud (RPS/MPS) flows?**
**Answer: both paths are affected** whenever `LocalTlsEnforced` is active or LMS is
present on the device. The diagrams below show exactly where each TLS hop occurs and
where ODCA verification is triggered.
### 3.1 Path A — Console / Local Activation
The operator runs `rpc activate --local` directly on the managed device.
No RPS or MPS is involved.
```
+------------------------------------------------------------------+
|                        Managed Device                            |
|                                                                  |
|  +-----------+   (1) WSMAN over TLS    +--------------------+    |
|  |           | ----------------------> |                    |    |
|  |  rpc-go   |   localhost:16993       |  LMS (Local Mgmt   |    |
|  | (console) | <---------------------- |     Service)       |    |
|  |           |   ODCA cert presented   |                    |    |
|  +-----------+   <-- VERIFY HERE ---   +--------+-----------+    |
|                                                 |                |
|                                           (2) MEI/HECI           |
|                                           (in-kernel, no TLS)    |
|                                                 |                |
|                                        +--------v-----------+    |
|                                        |   AMT firmware     |    |
|                                        |     (CSME)         |    |
|                                        +--------------------+    |
+------------------------------------------------------------------+
```
| Hop | Protocol | Port | TLS? | Certificate Presented |
|---|---|---|---|---|
| rpc-go → LMS | WSMAN/TLS | 16993 | Yes | **ODCA chain** — verify here |
| LMS → AMT | MEI/HECI | kernel | No | — |
**Code path:** `internal/commands/activate/local.go` → `SetupWsmanClient(tlsConfig)`
---
### 3.2 Path B — Cloud Activation via RPS (with LMS relay)
The operator runs `rpc activate -u wss://rps.example.com --profile myprofile`.
RPS orchestrates activation; rpc-go relays commands between RPS and LMS/LME.
```
+-----------------------------------------------+    
|              Managed Device                   |    +--------------------------------------+
|                                               |    |              Cloud                   |                                    
|  +-----------+  (1) WSS (WebSocket + TLS)     |    |  +-------------------------------+   |
|  |           | ----------------------------->-|--->|  |  RPS                          |   |
|  |  rpc-go   |  wss://rps.example.com         |    |  | (Remote Provisioning Server)  |   |  
|  |           | <----------------------------- |    |  |                               |   |
|  |           |  provisioning commands         |    |  +-------------------------------+   |
|  |           |  [guarded by --skip-cert-check]|    +--------------------------------------+
|  |           |                                |    
|  |           |  (2a) if LocalTlsEnforced:     |
|  |           |  WSMAN over TLS                |
|  |           | ----------------> +----------+ |
|  |           |  localhost:16993  |  LMS     | |
|  |           | <---------------- |          | |
|  |           |  ODCA cert        +----+-----+ |
|  |           |  <-- VERIFY HERE       |       |
|  |           |                   MEI/HECI     |
|  |           |  (2b) if no TLS / LMS absent:  |
|  |           |  Direct MEI/HECI (LME)         |
|  |           | ----------------> +----------+ |
|  +-----------+  (no TLS, no      |  AMT fw  | |
|                  ODCA check)     |  (CSME)  | |
|                                  +----------+ |
+-----------------------------------------------+
```
| Hop | Protocol | Port | TLS? | Certificate Presented | Flag |
|---|---|---|---|---|---|
| rpc-go → RPS | WSS | 8080 | Yes | RPS server cert (standard CA) | `--skip-cert-check` / `-n` |
| rpc-go → LMS | WSMAN/TLS | 16993 | Only if `LocalTlsEnforced` | **ODCA chain** — verify here | `--skip-amt-cert-check` |
| rpc-go → LME | MEI/HECI | kernel | No | — | — |
**Code paths:**
- `internal/rps/executor.go` → `lm.NewLMSConnection(... skipAmtCertCheck)` for LMS relay
- `internal/lm/service.go` → `LMSConnection.Connect()` dials `localhost:16993` with `GetTLSConfig()`
- Falls back to `lm.NewLMEConnection()` (direct MEI, no TLS) when LMS is absent
---
### 3.3 Path C — Post-Activation: CIRA to MPS (ongoing management)
After activation, AMT establishes a persistent outbound connection to MPS.
This is fully independent of rpc-go and has **no ODCA certificate involvement**.
```
+----------------------------------+     +-------------------------------+
|         Managed Device           |     |            Cloud              |
|                                  |     |                               |
|  +--------------------------+    | CIRA|  +------------------------+   |
|  |   AMT firmware (CSME)   | ---+---->|  |  MPS                   |   |
|  |                          |    | mTLS|  |  (Management Presence  |   |
|  |                          | <--+-----|  |  Server)  port 4433    |   |
|  +--------------------------+    |     |  +----------+-------------+   |
|                                  |     |             |                 |
|  rpc-go NOT involved here        |     |  +----------v-------------+   |
|                                  |     |  |  Management Console    |   |
+----------------------------------+     |  |  (web UI / API)        |   |
                                         |  +------------------------+   |
                                         +-------------------------------+
```
| Hop | Protocol | Port | TLS? | Notes |
|---|---|---|---|---|
| AMT → MPS | CIRA / mTLS | 4433 | Yes | Standard server certs, not ODCA. rpc-go uninvolved. |
---
### 3.4 Where ODCA Verification Is Needed — Summary
| Activation Path | TLS to LMS? | ODCA Check Needed? | Skipped By |
|---|---|---|---|
| Console local (`--local`) | Always, port 16993 | **YES** | `--skip-amt-cert-check` |
| Cloud via RPS + `LocalTlsEnforced=true` | Yes, port 16993 | **YES** | `--skip-amt-cert-check` |
| Cloud via RPS, plain LMS (no TLS enforced) | Plain TCP, port 16992 | No | — |
| Cloud via RPS, LMS absent (LME fallback) | MEI/HECI kernel | No | — |
| Post-activation CIRA to MPS | mTLS, port 4433 | Not applicable (not rpc-go) | — |
The ODCA feature targets the first two rows. On AMT 19+, the ODCA root CA in those
chains changed, causing `VerifyFullChain()` to fail unless the correct root is in the
trust pool — hence customers resort to `--skip-amt-cert-check`.
---
### 3.5 TLS Handshake Detail — rpc-go to LMS
```
rpc-go                                    LMS (localhost:16993)
   |                                            |
   |---- TLS ClientHello ---------------------->|
   |                                            |
   |<--- TLS ServerHello + Certificate chain ---|
   |     [0] leaf:  iAMT CSME IDevID RCFG       |
   |     [1] intermediate 1                     |
   |     [2] intermediate 2                     |
   |     [3] ODCA ROM CA        <- level 3      |
   |     [4] ODCA intermediate                  |
   |     [5] Intel root CA   <- CHANGED on 19+  |
   |                                            |
   |  VerifyPeerCertificate() fires             |
   |  in GetTLSConfig() (lmsTls.go)             |
   |    VerifyCertificates()                    |
   |      VerifyLeafCertificate()   [index 0]   |
   |      VerifyROMODCACertificate() [index 3]  |
   |      VerifyFullChain()                     |
   |        LoadRootCAPool()                    |
   |          needs AMT 19+ root in             |
   |          trustedstore/ to succeed          |
   |                                            |
   |---- TLS Finished ------------------------->|
   |---- WSMAN activation commands ------------>|
```
**Root cause on AMT 19+:** The Intel root CA at index 5 changed. If that root is absent
from `trustedstore/`, `VerifyFullChain()` fails and customers fall back to
`--skip-amt-cert-check`. This is what the feature must fix.
---

## 4. Sequence Diagram: Current Flow vs Target

```mermaid
sequenceDiagram
    autonumber
    participant U as User/CLI
    participant C as internal/cli
    participant A as activate/local
    participant T as GetTLSConfig
    participant H as TLS Handshake
    participant V as VerifyPeerCertificate
    participant VC as VerifyCertificates
    participant L as VerifyLeafCertificate
    participant R as VerifyROMODCACertificate
    participant F as VerifyFullChain
    participant E as Embedded Roots (existing)
    participant B as BuildTrustPool (new)
    participant O as OS Trust Store (new)
    participant CF as Optional CA File (new optional)

    U->>C: rpc activate
    C->>A: SkipAMTCertCheck=false
    A->>T: GetTLSConfig(mode=0, amtCertInfo, false)
    T-->>A: tls.Config(callback enabled)
    A->>H: Open TLS to LMS/AMT
    H->>V: Peer cert chain
    V->>VC: VerifyCertificates(rawCerts,...)
    VC->>L: Leaf CN/hash checks (existing)
    L-->>VC: pass/fail
    VC->>R: ROM ODCA CN/OU checks (existing)
    R-->>VC: pass/fail

    Note over VC,F: Existing chain verification call remains
    VC->>F: VerifyFullChain(parsedCerts)

    Note over F,E: Current: embedded roots only
    F->>E: LoadRootCAPool()
    E-->>F: Root pool

    Note over F,B: Implement: replace/extend root loading with combined pool
    F->>B: BuildTrustPool() (new)
    B->>E: Load embedded roots
    B->>O: Merge OS roots
    opt enterprise override
      B->>CF: Add CA file roots
    end
    B-->>F: Combined trust pool

    F-->>VC: Valid chain or actionable trust error
    VC-->>V: success/failure
    V-->>H: handshake continue/fail
```

## 5. Implementation Tasks for #1083

### 5.1 Design and Contracts
- [ ] Define trust-source policy for AMT 19+ default activation.
- [ ] Decide precedence: embedded + OS + optional file.
- [ ] Define error taxonomy/messages for trust failures.

### 5.2 Code Changes
- [ ] Add `BuildTrustPool` abstraction in `internal/certs`.
- [ ] Load and merge embedded root certs (existing source).
- [ ] Load and merge OS trusted roots (new source).
- [ ] Optionally support user-provided CA file roots.
- [ ] Update `VerifyFullChain` to use combined trust pool.
- [ ] Keep `VerifyLeafCertificate` and `VerifyROMODCACertificate` as supplemental checks.
- [ ] Add CLI/config/env input for enterprise CA bundle (--amt-ca-file, AMT_CA_FILE) and thread into TLS validation path
- [ ] Keep skip flags functional as explicit insecure override.

### 5.3 Tests
- [ ] Unit test: valid chain with embedded roots passes.
- [ ] Unit test: valid chain with OS roots passes.
- [ ] Unit test: untrusted chain fails closed.
- [ ] Unit test: malformed/expired cert fails with clear error.
- [ ] Command/integration test: activation works without skip flags in trusted setup.
- [ ] Command/integration test: `--skip-amt-cert-check` still bypasses verification when explicitly used.

