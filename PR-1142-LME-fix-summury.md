# Pull Request Summary: LME Timeout Fix and Resource Management

## Overview

This PR contains two critical commits that significantly improve the reliability and robustness of RPC-Go, particularly for RPS (Remote Provisioning Service) activation and LME (Local Management Engine) operations.

**Branch:** `lme_timeout_fix`  
**Commits:** f8e7c16, ebc2825  
**Total Changes:** 13 files modified, 374 insertions, 78 deletions

---

## Commit 1: Fix LME Error Handling and Timeouts (f8e7c16)

**Hash:** `f8e7c163f9406ab7919564be701c6d96622d318d`  
**Date:** February 4, 2026  
**Files:** 6 changed, 304 insertions(+), 70 deletions(-)

### Summary

Comprehensive fix for timeout and error handling issues that could cause indefinite hangs, deadlocks, and race conditions during RPS activation and LME operations.

### Problems Solved

1. **WebSocket Timeout Issue (RPS)**
   - **Problem**: WebSocket connections to RPS server could hang indefinitely during handshake
   - **Impact**: Activations would appear frozen with no error feedback
   - **Scenarios**: Slow networks, busy RPS servers, firewall delays, DNS issues

2. **Device Busy Errors (HECI Driver)**
   - **Problem**: Insufficient retry attempts when MEI device temporarily busy
   - **Impact**: Transient EBUSY errors causing unnecessary activation failures

3. **Timer Goroutine Leaks (LME)**
   - **Problem**: New timer created on each connection attempt
   - **Impact**: Memory leaks and resource exhaustion over multiple activations

4. **Race Conditions (HECI Driver)**
   - **Problem**: Concurrent goroutines accessing MEI device without synchronization
   - **Impact**: Crashes, data corruption, undefined behavior

5. **Deadlock on Error Channel (LME)**
   - **Problem**: Blocking send to possibly-closed error channel
   - **Impact**: Application hangs when Listen goroutine exits

6. **Device Stabilization (HECI Driver)**
   - **Problem**: Operations retry immediately after device reinitialization
   - **Impact**: Unnecessary failures as device needs time to stabilize

### Changes by File

#### `internal/rps/rps.go` (WebSocket Timeout)
```diff
  websocketDialer := websocket.Dialer{
+     HandshakeTimeout: utils.WebSocketTimeout * time.Second,
      TLSClientConfig: &tls.Config{
          InsecureSkipVerify: skipCertCheck,
      },
  }
```
**Impact**: Explicit 60-second timeout prevents indefinite hangs

#### `pkg/utils/constants.go` (Centralized Timeouts)
```diff
+ const (
+     LMSConnectionTimeout    = 30
+     LMSDialerTimeout        = 15
+     HeciReadTimeout         = 30
+     HeciRetryDelay          = 3000
+     HeciReinitDelay         = 500
+     HeciConnectRetryBackoff = 500
+     LMETimerTimeout         = 10
+     WebSocketTimeout        = 60
+     AMTResponseTimeout      = 30
+ )
```
**Impact**: Single source of truth for all timeout values, increased values for better reliability

#### `pkg/heci/linux.go` (Thread Safety & Retries)
```diff
  type Driver struct {
      meiDevice       *os.File
      bufferSize      uint32
      protocolVersion uint8
      useLME          bool
      useWD           bool
+     mu sync.RWMutex
  }
```
**Changes:**
- Added `sync.RWMutex` for thread-safe device access
- Increased EBUSY retry from 1 to 3 attempts with exponential backoff
- Enhanced ENODEV handling with device reinitialization
- Poll-based reads with configurable timeout
- POLLERR/POLLHUP/POLLNVAL automatic recovery

#### `internal/lm/engine.go` (Timer Management & Connection Lifecycle)
```diff
+ // Issue #7 fix: Reset session state before new connection
+ if lme.Session.Timer != nil {
+     lme.Session.Timer.Stop()
+     lme.Session.Timer.Reset(utils.LMETimerTimeout * time.Second)
+ } else {
+     lme.Session.Timer = time.NewTimer(utils.LMETimerTimeout * time.Second)
+ }
```
**Changes:**
- Timer reuse instead of creation on each connection
- Device stabilization delay (3s) after reinitialization
- Non-blocking error channel sends
- Retry logic restructured with proper loop (instead of recursion)

#### `internal/rps/executor.go` (Persistent Connection & Error Filtering)
```diff
+ // AMT closes APF channels after each response, so we must open a new channel
+ // for each request. However, the Listen goroutine stays running.
+ if e.isLME && !e.lmeConnected {
+     log.Debug("LME: First message - starting persistent Listen goroutine")
+     go e.localManagement.Listen()
+     e.lmeConnected = true
+ }
```
**Changes:**
- Persistent Listen goroutine (single instance per session)
- Fresh APF channel per request (AMT requirement)
- Error filtering: "heci read timeout" no longer fatal
- Added 30-second AMT response timeout
- Better error propagation with `lastError` field

#### `internal/lm/service.go` (LMS Timeout)
```diff
  dialer := &tls.Dialer{
+     NetDialer: &net.Dialer{Timeout: utils.LMSDialerTimeout * time.Second},
      Config:    certs.GetTLSConfig(&lms.controlMode, nil, lms.skipCertCheck),
  }
```
**Impact**: Explicit timeout for LMS TCP connections

### Issues Fixed

| Issue # | Description | Fix Location |
|---------|-------------|--------------|
| #1 | Device stabilization after reinitialization | `internal/lm/engine.go:109` |
| #3 | Deadlock on error channel close | `internal/lm/engine.go:210-216` |
| #5 | Insufficient EBUSY retry attempts | `pkg/heci/linux.go:152-167` |
| #6 | Race conditions in device access | `pkg/heci/linux.go:31` |
| #7 | Timer goroutine leaks on reconnection | `internal/lm/engine.go:72-82` |

---

## Commit 2: Add Proper MEI Device Resource Management (ebc2825)

**Hash:** `ebc2825f038e6e5deb7ce5fb50fc3d3f4f2bd9fb`  
**Date:** February 8, 2026  
**Files:** 7 changed, 70 insertions(+), 8 deletions(-)

### Summary

Implement comprehensive resource management to prevent MEI device conflicts and race conditions during local AMT activation.

### Problem Solved

**Core Issue:** Multiple components (PTHI, WSMAN, LME) attempting to access `/dev/mei0` simultaneously, causing "device or resource busy" errors.

**Root Cause:** No explicit Close() methods → resources not released → concurrent access attempts → EBUSY errors

### Changes by File

#### `pkg/amt/commands.go` (AMTCommand Interface)
```diff
+ func (c AMTCommand) Close() {
+     c.PTHI.Close()
+ }
```

#### `internal/local/amt/wsman.go` (GoWSMANMessages)
```diff
+ func (w GoWSMANMessages) Close() {
+     if w.client != nil {
+         w.client.Close()
+     }
+ }
```

#### `internal/local/amt/localTransport.go` (LocalTransport)
```diff
+ func (t LocalTransport) Close() error {
+     if t.lme != nil {
+         return t.lme.Close()
+     }
+     return nil
+ }
```
**Also Fixed:** Nil pointer panic when LME connection fails
```diff
+ if responseData == nil {
+     return nil, errors.New("LME connection failed without response data")
+ }
```

#### `internal/interfaces/wsman.go` (WSMANer Interface)
```diff
  type WSMANer interface {
      SetupWsmanClient(username, password string, ...args) error
+     Close()
  }
```

#### `internal/commands/activate/local.go` (Activation Flow)
```diff
+ // Close the AMT command to release the MEI device before creating WSMAN client
+ service.amtCommand.Close()
  
  service.wsman = localamt.NewGoWSMANMessages(utils.LMSAddress)
+ // Ensure we close the WSMAN client to release the MEI device
+ defer service.wsman.Close()
```
**Applied to both:** `activateCCM()` and `activateACM()`

#### `internal/commands/base.go` (Base Command)
```diff
  func (cmd *AMTBaseCmd) AfterApply(ctx *commands.Context) error {
      // ... get control mode ...
+     defer amtCommand.Close()
      return nil
  }
```

### Resource Cleanup Pattern

**Before:**
```
PTHI open → Query → [NEVER CLOSED]
WSMAN client → Operations → [NEVER CLOSED]
→ Result: /dev/mei0 held indefinitely
```

**After:**
```
PTHI open → Query → Close()
WSMAN client → Operations → defer Close()
→ Result: /dev/mei0 released immediately
```

---

## Combined Impact

### User-Visible Improvements

✅ **No More Indefinite Hangs**
- WebSocket connections timeout after 60 seconds with clear error
- HECI operations have explicit timeouts
- AMT responses have 30-second timeout

✅ **Higher Activation Success Rates**
- Proper resource cleanup prevents EBUSY conflicts
- Thread-safe device access eliminates race conditions
- Enhanced retry logic handles transient failures

✅ **Better Error Messages**
- Timeout errors are explicit and actionable
- Resource busy errors include context
- Nil pointer panics prevented with proper checks

✅ **Improved Reliability**
- Memory leaks fixed (timer goroutines)
- Deadlocks prevented (non-blocking channel sends)
- Device stabilization time added after resets

✅ **Cleaner Shutdowns**
- All resources properly released
- No zombie goroutines
- No leaked file descriptors

### Technical Improvements

| Area | Before | After |
|------|--------|-------|
| **WebSocket Timeout** | Implicit (~30s) | Explicit 60s |
| **HECI EBUSY Retries** | 1 attempt | 3 attempts with backoff |
| **Timer Management** | New per connection | Reused via Reset() |
| **Device Access** | No synchronization | RWMutex protected |
| **Error Handling** | Blocking sends | Non-blocking with default |
| **Resource Cleanup** | Manual/missing | Explicit Close() + defer |
| **Connection Lifecycle** | Ad-hoc | Persistent Listen pattern |

### Performance Characteristics

**Timeout Tuning:**
- WebSocketTimeout: 30s → 60s (better for slow networks)
- HeciReadTimeout: 10s → 30s (reduces spurious timeouts)
- LMETimerTimeout: 2s → 10s (accommodates slower operations)

**Retry Behavior:**
- EBUSY backoff: Exponential (attempt × 3000ms)
- Connect retries: Up to 4 attempts with 3s delay
- Device stabilization: 3s after reinitialization

---

## Testing Recommendations

### Regression Testing
```bash
# Test multiple activation cycles
for i in {1..10}; do
  sudo ./rpc activate -profile profile1 -u wss://rps:8080
  sudo ./rpc deactivate -password admin
done

# Test with slow network
tc qdisc add dev eth0 root netem delay 100ms
sudo ./rpc activate -profile profile1 -u wss://rps:8080

# Test concurrent operations
for i in {1..5}; do
  sudo ./rpc amtinfo &
done
wait
```

### Validation Checks
- [ ] No "device or resource busy" errors
- [ ] No indefinite hangs (timeouts work)
- [ ] No timer goroutine leaks
- [ ] No nil pointer panics
- [ ] WebSocket timeout after 60s
- [ ] Proper error messages on failure
- [ ] Multiple activations succeed sequentially

---

## Migration Notes

### For Developers
- All timeout values now in `pkg/utils/constants.go`
- Must call Close() on AMTCommand, WSMAN clients
- Use defer for cleanup in activation flows
- "heci read timeout" errors are now informational (filtered in executor)

### For Operators
- Increased timeouts may affect overall operation duration
- Better error reporting helps troubleshooting
- More reliable activations reduce support burden
- No configuration changes required

---

## Commit Details

### Commit f8e7c16
```
Author: Nabendu Maiti <nabendu.bikash.maiti@intel.com>
Date:   Wed Feb 4 18:24:41 2026 +0000

Fix: lme error handling and timeouts

- Fixes error handling in LME execution and adds timeouts to various
  operations to prevent indefinite hangs
- Retry operation restructured based on device status
- Added centralized timeout constants
- Enhanced HECI driver with thread-safe device access (Issue #6)
- Improved retry logic with exponential backoff (Issue #5)
- Fixed timer goroutine leaks on reconnection (Issue #7)
- Added device stabilization delays after reinitialization (Issue #1)
- Prevented deadlock with non-blocking error channel sends (Issue #3)
- Added AMT response timeout to prevent indefinite hangs
- Persistent LME connection with proper lifecycle management

Signed-off-by: Nabendu Maiti <nabendu.bikash.maiti@intel.com>
```

### Commit ebc2825
```
Author: Nabendu Maiti <nabendu.bikash.maiti@intel.com>
Date:   Sun Feb 8 16:55:24 2026 +0000

fix: Add proper MEI device resource management and cleanup

Implement comprehensive resource management to prevent MEI device
conflicts and race conditions during local AMT activation.

Changes:
- Add Close() method to AMTCommand, GoWSMANMessages, and LocalTransport
  interfaces to properly release MEI device resources
- Close AMT command before creating WSMAN clients in activateCCM/ACM
  to avoid EBUSY errors from concurrent MEI access
- Add defer statements to ensure WSMAN clients are properly closed
  after activation completes
- Add Close() to WSMANer interface for consistent cleanup
- Fix LocalTransport error handling to prevent nil pointer panics
  when LME connection fails without response data
- Add defer amtCommand.Close() in base.go AfterApply to release
  resources after getting control mode

This fixes the race condition where multiple components tried to
access /dev/mei0 simultaneously, causing "device or resource busy"
errors during local activation.

Signed-off-by: Nabendu Maiti <nabendu.bikash.maiti@intel.com>
```

---

**Summary:** These commits fundamentally improve the reliability and robustness of RPC-Go by addressing critical timeout, error handling, and resource management issues. Users will experience fewer hangs, clearer error messages, and significantly higher activation success rates.
