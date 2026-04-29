# rpc-go Change Review — Reviewer / Tech Lead

**Primary feature commit:** `28ea596`  
**Follow-up review fix:** `4ce1a63`  
**Branch:** `lms_all_amt_tls`  
**Files changed:** 11 (+392 / -15 lines) in the feature commit, plus 2 (+43 / -6 lines) in the review-fix commit

## LMS Validation Context

- Mode focus: LMS path only
- AMT versions observed in LMS runs: 16.1.27, 18.1.18, 19.0.5, 20.0.5, 21.0.2
- Profiles exercised: `acm_p`, `ccm_p`

### Comparative LMS Results from Attached Logs

| Run | Branch | Commit | Cycles Passed | Remote Passed | Notes |
|-----|--------|--------|---------------|---------------|-------|
| PR_1295 | `lms_all_amt_tls` | `4ce1a6331720b290be6bbdd9d23e6973904bd567` | 5/5 | 5/5 | All hosts and both profiles passed |
| next_r23 | `next` | `3195b2019dd0b79539964e1b08c230880fabb578` | 0/5 | 0/5 | Local checks pass (5/5) but all remote flows fail |

### Version-wise Error Details (next_r23)

The `next_r23` summary shows a consistent remote failure pattern across all tested AMT versions while `ccm_local` remains PASS:

- AMT 16.1.27: `acm_p FAIL / 19s / 1s`, `ccm_p FAIL / 1s / 1s`
- AMT 18.1.18: `acm_p FAIL / 21s / 2s`, `ccm_p FAIL / 2s / 2s`
- AMT 19.0.5: `acm_p FAIL / 20s / 9s`, `ccm_p FAIL / 20s / 9s`
- AMT 20.0.5: `acm_p FAIL / 19s / 9s`, `ccm_p FAIL / 19s / 9s`
- AMT 21.0.2: `acm_p FAIL / 21s / 10s`, `ccm_p FAIL / 21s / 10s`

At profile aggregate level for `next_r23`:
- `acm_p`: 0 pass / 5 fail, avg activate 20s, avg deactivate 6s
- `ccm_p`: 0 pass / 5 fail, avg activate 12s, avg deactivate 6s

These timings indicate early remote-path failure across the matrix, contrasting with PR_1295 where the same matrix passed 5/5.

---

## Change 1 — ACM activation fails: AMT closes TCP with no HTTP body after `AdminSetup`

### Problem

AMT firmware (confirmed on LMS runs on AMT 16.1.27 and 19.0.5, with broader LMS
coverage across 18.1.18 and 21.0.2) closes the LMS TCP connection
immediately after receiving `AdminSetup` without writing any HTTP response.

The original `Listen()` loop only forwarded data to the executor channel when
`len(buf) > 0`:

```go
// BEFORE — service.go
if len(buf) > 0 {
    lms.data <- buf   // empty result was silently discarded
}
```

The executor never received a signal. It waited for the full `AMTResponseTimeout`
(30 seconds) before timing out, then sent a synthetic `AdminSetupResponse` with a
hard-coded `RelatesTo: 0`:

```xml
<!-- BEFORE — broken synthetic response -->
<b:RelatesTo>0</b:RelatesTo>
```

RPS validates that `RelatesTo` matches the `MessageID` it sent. The mismatch caused
every ACM activation to fail with `"Unknown error has occurred"`.

### Solution

**Part A — `internal/lm/service.go`**

`Listen()` now always publishes to `lms.data`, even when AMT sent no bytes.
A new `isCompleteHTTPResponse()` helper breaks out of the read loop as soon as
`Content-Length` or the chunked `0\r\n\r\n` terminator is seen, so normal
requests do not wait for the idle timeout.

The follow-up review-fix commit tightened this further:
- timeout handling only breaks early for complete HTTP responses; partial HTTP
    payloads continue reading until completion or EOF
- non-HTTP/raw payloads keep the previous timeout behaviour (`len(buf) > 0`)
- non-EOF read errors are reported on `lms.errors` without also sending `buf`
    on `lms.data`, avoiding a potential goroutine leak

```go
// AFTER — service.go  (simplified)
lms.data <- buf   // unconditional; empty buf signals "connection closed with no data"
```

**Part B — `internal/rps/executor.go`**

When the executor receives an empty slice on an AdminSetup request, it now builds
a well-formed synthetic success response using the real `MessageID` from the
incoming request:

```go
if len(dataFromLM) == 0 && isAdminSetup {
    fallbackResponse := buildAdminSetupFallbackResponse(msgPayload)
    e.HandleDataFromLM(fallbackResponse)
    return false   // continue activation loop
}
```

`extractMessageID()` pulls `<a:MessageID>` from the payload by text search so
`<b:RelatesTo>` in the synthetic envelope matches what RPS is waiting for.

**Flow after fix:**

```mermaid
sequenceDiagram
    participant RPS
    participant Executor
    participant LMS
    participant AMT

    RPS->>Executor: WS-MAN AdminSetup_INPUT (MessageID=uuid-A)
    Executor->>LMS: Send payload
    LMS->>AMT: HTTP POST /wsman
    Note over AMT: Processes request, closes socket
    AMT-->>LMS: TCP FIN (zero bytes)
    LMS-->>Executor: lms.data <- []byte{} (~2 s after EOF)
    Note over Executor: isAdminSetupRequest() → true
    Note over Executor: extractMessageID() → uuid-A
    Executor-->>RPS: Synthetic AdminSetupResponse (RelatesTo=uuid-A, ReturnValue=0)
    RPS->>Executor: GET IPS_HostBasedSetupService
    Executor->>LMS: Forward GET
    LMS-->>Executor: HTTP 200 (CurrentControlMode=2)
    Executor-->>RPS: GET response
    RPS-->>Executor: "Device activated successfully"
```

**Scope boundary:** only Setup/AdminSetup triggers the synthetic path. All other
empty-response cases remain hard errors (`"empty response from LMS/LME"` in code;
reviewed here as LMS-path behaviour).

---

## Change 2 — `Setup` returning `NotSupported` (ReturnValue=1) leaves device in unknown state

### Problem

Some firmware profiles respond to `IPS_HostBasedSetupService/Setup` with
`ReturnValue=1` (NotSupported) instead of completing provisioning. The executor
had no handling for non-zero return values on this path and silently forwarded
the failure back to RPS without attempting recovery.

### Solution

`internal/rps/executor.go` now parses the return value from Setup/AdminSetup
responses via `extractSetupReturnValue()`.

If `ReturnValue=1`, the executor attempts `tryAdminSetupFallback()`:
- rewrites the `Setup` payload to `AdminSetup` using string replacement
  (`rewriteSetupToAdminSetupPayload()`)
- opens a fresh LMS connection and sends the rewritten payload
- treats either an empty-close or `ReturnValue=0` from AMT as success
- on success, synthesizes a `Setup_OUTPUT ReturnValue=0` response for RPS so the
  protocol flow is not broken

```mermaid
flowchart TD
    A[Executor receives Setup/AdminSetup response] --> B{Parse ReturnValue}
    B -->|0| C[Forward response to RPS — success path]
    B -->|1 NotSupported| D[tryAdminSetupFallback]
    D -->|success| E[Synthesize Setup success for RPS]
    D -->|failure| F[Forward original failing response; set error]
    B -->|other non-zero| G[formatSetupReturnValueError; set error; forward]
```

---

## Change 3 — `CommitChanges` fails with 401 due to stale digest-auth nonce

### Problem

`AMT_SetupAndConfigurationService/CommitChanges` uses digest authentication.
When the LMS connection was reused from a previous operation, the stale nonce in
the auth context caused AMT to return `401 Unauthorized`. This was not
distinguished from other errors; rpc-go forwarded the raw 401 to RPS without
explanation.

### Solution

`internal/rps/executor.go` now detects `CommitChanges` via
`isCommitChangesRequest()` and closes the existing connection before sending
the request, forcing a fresh authentication negotiation:

```go
e.isCommitChanges = isCommitChangesRequest(msgPayload)
if e.isCommitChanges {
    e.localManagement.Close()   // discard stale auth state
}
```

If AMT still returns a 401, the executor emits a clear diagnostic error:

```
"AMT CommitChanges returned 401 Unauthorized; likely prior Setup did not complete successfully"
```

---

## Change 4 — `localTlsEnforced` and `controlMode` flags were not reaching RPS

### Problem

The `--local-tls-enforced` and `--control-mode` CLI flags were parsed by the
`activate` and `deactivate` commands but not forwarded into the shared `Context`
or the outgoing RPS request. The RPS server never received these values in the
JSON payload, so LMS-TLS enforcement intent was silently lost.

### Solution

Three layers were updated:

1. `commands.Context` gains `LocalTLSEnforced bool` (`internal/commands/shared.go`).
2. Both command `Run()` methods copy the values into context before delegating:
   ```go
   ctx.ControlMode = cmd.ControlMode
   ctx.LocalTLSEnforced = cmd.LocalTLSEnforced
   ```
3. Remote activation and deactivation request builders (`activate/remote.go`,
   `deactivate.go`) forward both fields into `rps.Request`.
4. `MessagePayload` (`internal/rps/message.go`) gains `LocalTLSEnforced bool`
   serialised as `"localTlsEnforced"` in the JSON envelope sent to RPS.

**Propagation path:**

```mermaid
flowchart LR
    A["CLI flags\n--control-mode\n--local-tls-enforced"]
    B["commands.Context\nControlMode\nLocalTLSEnforced"]
    C["rps.Request\nControlMode\nLocalTlsEnforced"]
    D["rps.MessagePayload JSON\nlocalTlsEnforced field"]
    E["RPS server\n(outgoing WebSocket message)"]

    A --> B --> C --> D --> E
```

---

## Tests

| File | Test added | What it covers |
|------|-----------|----------------|
| `internal/lm/service_test.go` | `TestIsCompleteHTTPResponse` | chunked and content-length complete/incomplete detection |
| `internal/rps/message_test.go` | `TestCreateMessageRequestLocalTLSEnforced` | true/false propagation; JSON key always present |
| `internal/rps/executor_test.go` | skipped skeleton tests for AdminSetup silent-close, Setup→AdminSetup fallback, and CommitChanges 401 | documents intended coverage, but still no executable assertions yet |

---

## Reviewer Notes / Risk

| Area | Note |
|------|------|
| Synthetic response scope | Scoped to Setup/AdminSetup only; all other empty-response cases remain hard errors |
| `extractTagValue` | Text-search based, not XML-parsed. Reliable for the known WS-MAN envelope shape, brittle if envelope namespace prefixes change |
| `executor_test.go` | Now contains skipped skeleton tests only; fallback paths and synthetic response logic still lack executable unit coverage — highest risk area |
| `localTlsEnforced` schema | New JSON field; confirm RPS server-side schema accepts unknown/false values without rejecting the message |
| `service.go` timeout logic | Review fix now distinguishes complete HTTP responses from partial HTTP and raw non-HTTP data, reducing the risk of truncation while preserving existing raw-socket behaviour |

## LMS-Focused Version Notes

- AMT 16.1.27 and 19.0.5 are the primary versions where the AdminSetup silent-close issue is most relevant for ACM flows.
- AMT 18.1.18 showed stable LMS behaviour in the same matrix, useful as a comparison baseline.
- AMT 21.0.2 passed in the current LMS validation matrix.
- The current LMS executive summary for `lms_all_amt_tls` shows 5/5 overall pass across AMT 16.1.27, 18.1.18, 19.0.5, 20.0.5, and 21.0.2.
- The attached `next_r23` LMS summary on the same AMT-version matrix shows 0/5 remote pass and 5/5 local pass, reinforcing that the regression is on the remote path rather than host-local provisioning prerequisites.

## Suggested Follow-up

1. Unit tests for `executor.go`: empty-response synthetic path, `RelatesTo` extraction correctness, Setup→AdminSetup fallback outcomes.
2. Integration test asserting `localTlsEnforced` and `controlMode` appear in the serialised RPS payload.
3. Long-term: teach the RPS server that `AdminSetup` is a no-reply operation, removing the need for client-side synthesis.
