# ADR Companion: RPC Health / Readiness Command Details

This companion document holds detailed supporting material that is intentionally separated from the main ADR to keep the ADR focused on high-level decisions and system-level interactions.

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
