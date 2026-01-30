# Design & Usage Proposal Document: RPC Debug Command

## Overview

This document outlines the design and usage proposal plan for a new `debug` command in RPC-Go that consolidates diagnostic and troubleshooting capabilities for Intel AMT. The command will provide access to:

1. **CIRA Logs** - Client Initiated Remote Access connection logs and statistics ([Issue #1003](https://github.com/device-management-toolkit/rpc-go/issues/1003))
2. **CSME Flash Logs (FLOG)** - CSME flash partition error logs for firmware debugging ([Issue #1004](https://github.com/device-management-toolkit/rpc-go/issues/1004))
3. **WSMAN Classes** - Selected AMT WSMAN class data retrieval ([Issue #1005](https://github.com/device-management-toolkit/rpc-go/issues/1005))

## Feature Requirements

### Issue #1003 - CIRA Log Retrieval

- **Use Case**: Troubleshooting AMT CIRA connectivity issues
- **Background**: When AMT is connected in CIRA mode, AMT maintains data about session open/close times, closure reasons, and connectivity statistics which can be retrieved through PTHI command `CFG_Getcira`.
- **Requirement**: Add ability to retrieve CIRA log via rpc-go.

### Issue #1004 - CSME Flash Log (FLOG) Retrieval

- **Use Case**: Diagnosing CSME/ME firmware fatal errors and crash dumps
- **Background**: CSME has a small partition in the SPI flash where it can save critical errors that occur during its life cycle. Once this information is retrieved as a binary file (FLOG data), the Intel support team can analyze it to identify fatal errors. FLOG data can be retrieved using HECI command `HothamCtlGetFlog` via HOTHAM protocol.
- **Requirement**: Add ability to retrieve CSME flash logs as a binary file via rpc-go for Intel support team analysis

### Issue #1005 - WSMAN Classes Retrieval

- **Use Case**: OS administrators can access certain AMT WSMAN classes without AMT password
- **Requirement**: Retrieve the following WSMAN classes through rpc-go:
  - `AMT_8021XProfile`
  - `AMT_AssetTable`
  - `AMT_AssetTableService`
  - `AMT_MessageLog`
  - `AMT_Hdr8021Filter`
  - `AMT_AuditLog`
  - `AMT_BootCapabilities`
  - `AMT_BootSettingData`
  - `AMT_CryptographicCapabilities`
  - `AMT_EventLogEntry`
  - `AMT_EnvironmentDetectionSettingData`
  - `AMT_EthernetPortSettings`
  - `AMT_GeneralSettings`
  - `AMT_ManagementPresenceRemoteSAP`
  - `AMT_RedirectionService`
  - `AMT_RemoteAccessCapabilities`
  - `AMT_RemoteAccessPolicyRule`
  - `AMT_SetupAndConfigurationService`
  - `AMT_SystemPowerScheme`
  - `AMT_WiFiPortConfigurationService`
  - `AMT_UserInitiatedConnectionService`
  - `AMT_RemoteAccessPolicyAppliesToMPS`
  - `CIM_BIOSFeature`
  - `CIM_EthernetPort`
  - `CIM_KVMRedirectionSAP`
  - `CIM_PowerManagementCapabilities`
  - `CIM_RedirectionService`
  - `CIM_SoftwareIdentity`
  - `CIM_WiFiEndpoint`
  - `CIM_WiFiEndpointSettings`
  - `IPS_OptInService`

---

## Overview of Proposed Command

Considering all above features are in the context of debug usage, the proposal is to introduce a new command to rpc-go. The proposal is based on the following command tree and is designed to support future extensibility through additional debug features and expandable subcommand hierarchies

```bash

rpc
└── debug
    ├── cira
    │   └── log
    │
    ├── csme
    │   └── flog
    │
    └── wsman
        ├── get
        └── list
```

## Command Design

### CLI Structure

```bash
rpc debug <subcommand> [options]
```

### Subcommands and Options

#### 1. List Available Sub-commands

```bash
rpc debug --help

List of available debug sub-commands:
  cira       - CIRA debug information ex: logs
  csme       - CSME debug information ex: Flash Log (firmware error records)
  wsman      - AMT WSMAN debug class data retrieval
```

#### 2. CIRA

**Commands**

CIRA connection logs retrieval

```bash
rpc debug cira log [options]
```

**Options:**

| Flag | Description | Default |
|------|-------------|---------|
| `--output, -o` | Output file path | `stdout` |
| `--format, -f` | Output format (`json`, `text`) | `text` |

**Examples:**

```bash
# Retrieve CIRA connection logs and output as text to console
rpc debug cira log

# Retrieve CIRA connection logs and save as text to a specified file
rpc debug cira log --output /tmp/cira.txt

# Retrieve CIRA connection logs and save as JSON to a specified file
rpc debug cira logs --format json --output /tmp/cira.json
```

#### 3. CSME

**Commands**

CSME Flash Log (FLOG) retrieval

```bash
rpc debug csme flog [options]
```

**Options:**

| Flag | Description | Default |
|------|-------------|---------|
| `--output, -o` | Output file path for binary data | `csme_flog.bin` |

**Examples:**

```bash

# Retrieve CSME Flash Log and save to specified binary file
rpc debug csme flog --output /tmp/csme_crashdump.bin
```

#### 4. WSMAN

**Commands**

**List Supported Classes**

```bash
rpc debug wsman list
```

**Retrieve WSMAN Class Data**

```bash
rpc debug wsman get [options]
```

**Options (get):**

| Flag | Description | Default |
|------|-------------|---------|
| `--class, -c` | Specific WSMAN class to retrieve | |
| `--output, -o` | Output file path | `stdout` |
| `--format, -f` | Output format (`json`, `xml`) | `json` |
| `--all, -a`   | Retrieve data for all the available WSMAN class | |


**Examples:**

```bash
# List all supported WSMAN classes (does not fetch data)
rpc debug wsman list

# Fetch data for a all the WSMAN classes and output as JSON to console
rpc debug wsman get --all

# Fetch data for a single WSMAN class and output as JSON to console
rpc debug wsman get --class AMT_GeneralSettings

# Fetch data for a single WSMAN class and save to a specified file
rpc debug wsman get --class AMT_AuditLog --output audit.json

# Fetch data for all supported WSMAN classes and save as XML to a file
rpc debug wsman get --format xml --output all_classes.xml

# Fetch data for multiple WSMAN classes and output to console
rpc debug wsman get -c AMT_GeneralSettings -c AMT_EthernetPortSettings
```

---

> **Note:** The design and implementation flow sections below are work in progress (WIP). These will be finalized once the above command usage proposal is agreed.

## Architecture Design (WIP)

### Directory Structure

```
internal/
├── commands/
│   └── debug/
│       ├── debug.go          # Main debug command entry point
│       ├── cira.go        # CIRA log subcommand
│       ├── cira_test.go
│       ├── flog.go           # CSME Flash Log subcommand
│       ├── flog_test.go
│       ├── wsman.go          # WSMAN class retrieval subcommand
│       ├── wsman_test.go
│       └── types.go          # Shared types and constants
pkg/
├── pthi/C
│   ├── commands.go           # Add CFG_Getcira command
│   └── types.go              # Add CIRA log types
├── hotham/                   # New package for HOTHAM HECI interface
│   ├── commands.go           # GetFlogSize, GetFlog commands
│   ├── commands_test.go
│   └── types.go              # HOTHAM protocol types
```
---

## Implementation Details

### 1. Debug Command Flow Overview

The debug command acts as a container for diagnostic subcommands. When invoked, it routes to the appropriate subcommand handler.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        rpc debug [subcommand]                               │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
                    ┌───────────────────────────────┐
                    │   --list-components flag?     │
                    └───────────────────────────────┘
                           │              │
                          Yes             No
                           │              │
                           ▼              ▼
              ┌─────────────────┐   ┌─────────────────────────────┐
              │ Display list of │   │ Route to subcommand         │
              │ available debug │   │  (cira / flog / wsman)   │
              │   components    │   └─────────────────────────────┘
              └─────────────────┘
```

**Key Components:**
- `DebugCmd` - Main command container in `internal/commands/debug/debug.go`
- Subcommands: `ciraCmd`, `FlogCmd`, `WsmanCmd`
- Flags: `--list-components` to display available debug components

---

### 2. CIRA Log Retrieval Flow

The `cira` subcommand retrieves CIRA connection logs from AMT via PTHI interface.

```
┌──────────────────────  rpc debug cira [options] ───────────────────────────────┐
│                      rpc debug cira [options]                            │
│                                                                             │
│  Options:  --output, -o  (default: cira_log.txt)                           │
│            --format, -f  (json | text, default: txt)                       │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
                    ┌───────────────────────────────┐
                    │   Initialize PTHI Interface   │
                    │      (pkg/pthi/commands)      │
                    └───────────────────────────────┘
                                    │
                                    ▼
                    ┌──────────────Cira Request   ─────┐
                    │  Send CFG_Getcira Request  │
                    │     via HECI/MEI Driver       │
                    └───────────────────────────────┘
                                    │
                                    ▼
                    ┌───────────────────────────────┐
                    │    CiraResponse struct)   a      │
                    │   (ciraResponse struct)    │
                    └───────────────────────────────┘
                                    │
                                    ▼
                    ┌───────────────────────────────┐
                    │   Parse Log Entries:          │
                    │   • Timestamp                 │
                    │   • Session ID                │
                    │   • Event Type                │
                    │   • Remote Address/Port       │
                    │   • Connection/Disconnect     │
                    │     Reasons                   │
                    └───────────────────────────────┘
                                    │
                                    ▼
                    ┌───────────────────────────────┐
                    │   Format Output (JSON/Text)   │
                    └───────────────────────────────┘
                                    │
                    ┌───────┴───────┐
                    │               │
                    ▼               ▼
          ┌─────────────┐   ┌─────────────┐
          │ Write to    │   │ Print to    │
          │ output file │   │   stdout    │
          └─────────────┘   └─────────────┘
```

**Data Structures (pkg/pthi/types.go):**

| Field | Type | Description |
|-------|------|-------------|
| Timestamp | uint64 | Event timestamp |
| SessionID | uint32 | CIRA session identifier |
| EventType | uint8 | SessionOpened, SessionClosed, ConnectionAttempt, ConnectionFailed |
| Status | uint32 | Operation status code |
| RemoteAddress | [16]byte | MPS server address |
| RemotePort | uint16 | MPS server port |
| LocalPort | uint16 | Local connection port |
| ConnectionReason | uint32 | Reason for connection |
| DisconnectReason | uint32 | Reason for disconnection |

---

### 3. CSME Flash Log (FLOG) Retrieval Flow

The `flog` subcommand retrieves CSME Flash Log data via the HOTHAM HECI interface. FLOG contains firmware crash dumps and error records for debugging purposes.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                       rpc debug flog [options]                              │
│                                                                             │
│  Options:  --output, -o  (default: csme_flog.bin)                           │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
                    ┌───────────────────────────────┐
                    │  Initialize HOTHAM Interface  │
                    │     (pkg/hotham/commands)     │
                    └───────────────────────────────┘
                                    │
                                    ▼
                    ┌───────────────────────────────┐
                    │   Connect to HOTHAM HECI      │
                    │   GUID: 082EE5A7-7C25-470A-   │
                    │   9643-0C06F0466EA1           │
                    └───────────────────────────────┘
                                    │
                                    ▼
                    ┌───────────────────────────────┐
                    │    Send GetFlogSize Request   │
                    │   (HOTHAM_CMD_GET_FLOG_SIZE)  │
                    └───────────────────────────────┘
                                    │
                                    ▼
                    ┌───────────────────────────────┐
                    │      Receive FLOG Size        │
                    └───────────────────────────────┘
                                    │
                                    ▼
                    ┌───────────────────────────────┐
                    │        Size == 0 ?            │
                    └───────────────────────────────┘
                           │              │
                          Yes             No
                           │              │
                           ▼              ▼
              ┌─────────────────┐   ┌─────────────────────┐
              │ Log: "No FLOG   │   │ Send GetFlog Request│
              │ data available" │   │ (HOTHAM_CMD_GET_FLOG)│
              │ Exit (success)  │   └─────────────────────┘
              └─────────────────┘              │
                                              ▼
                              ┌───────────────────────────────┐
                              │   Receive Binary FLOG Data    │
                              │   (with retry logic for MEI)  │
                              └───────────────────────────────┘
                                              │
                                              ▼
                              ┌───────────────────────────────┐
                              │   Write Binary Data to File   │
                              │   (default: csme_flog.bin)    │
                              └───────────────────────────────┘
                                              │
                                              ▼
                              ┌───────────────────────────────┐
                              │   Log: "FLOG data saved to    │
                              │   <filename> (<size> bytes)"  │
                              └───────────────────────────────┘
```

**HOTHAM Protocol Details (pkg/hotham/):**

| Component | Description |
|-----------|-------------|
| HOTHAM GUID | `082EE5A7-7C25-470A-9643-0C06F0466EA1` |
| Header Format | 4-byte bit-packed HOTHAM_HECI_HEADER |
| Commands | `HOTHAM_CMD_GET_FLOG_SIZE` (0x01), `HOTHAM_CMD_GET_FLOG` (0x02) |

**Data Structures (pkg/hotham/types.go):**

| Structure | Fields | Description |
|-----------|--------|-------------|
| HothamHeader | Command (uint8), Reserved (uint8), Length (uint16) | 4-byte request/response header |
| GetFlogSizeResponse | Header, Status (uint32), Size (uint32) | Response with FLOG size |
| GetFlogResponse | Header, Status (uint32), Data ([]byte) | Response with binary FLOG data |

---

### 3. WSMAN Class Retrieval Flow

The `wsman` subcommand retrieves AMT WSMAN class data for debugging purposes.

```
┌──────────────────────  rpc debug wsman [options]────────────────────────────┐
│                      rpc debug wsman [options]                              │
│                                                                             │
│  Options:  --class, -c   (specific class(es) or all)                        │
│            --output, -o  (default: stdout)                                  │
│            --format, -f  (json | xml, default: json)                        │
│            --list        (list available classes)                           │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
                    ┌───────────────────────────────┐
                    │      --list flag set?         │
                    └───────────────────────────────┘
                           │              │
                          Yes             No
                           │              │
                           ▼              ▼
              ┌─────────────────┐   ┌─────────────────────┐
              │ Display list of │   │ Continue with       │
              │ supported WSMAN │   │ class retrieval     │
              │    classes      │   └─────────────────────┘
              └─────────────────┘              │
                                              ▼
                              ┌────────────────────────────────┐
                              │  Determine classes to retrieve │
                              │  (specified or all supported)  │
                              └────────────────────────────────┘
                                              │
                                              ▼
                              ┌───────────────────────────────┐
                              │   Validate requested classes  │
                              │   against supported list      │
                              └───────────────────────────────┘
                                              │
                              ┌───────┬───────┴───────┬───────┐
                              │       │               │       │
                              ▼       ▼               ▼       ▼
                          ┌───────────────────────────────────────┐
                          │    For each class:                    │
                          │    ┌─────────────────────────────┐    │
                          │    │ Initialize WSMAN Connection │    │
                          │    │  (internal/local/amt)       │    │
                          │    └─────────────────────────────┘    │
                          │                  │                    │
                          │                  ▼                    │
                          │    ┌─────────────────────────────┐    │
                          │    │ Send Enumerate/Get Request  │    │
                          │    │  via go-wsman-messages lib  │    │
                          │    └─────────────────────────────┘    │
                          │                  │                    │
                          │                  ▼                    │
                          │    ┌─────────────────────────────┐    │
                          │    │ Parse Response & Store      │    │
                          │    │  (handle errors gracefully) │    │
                          │    └─────────────────────────────┘    │
                          └───────────────────────────────────────┘
                                              │
                                              ▼
                              ┌───────────────────────────────┐
                              │  Aggregate results into map   │
                              │  { className: classData }     │
                              └───────────────────────────────┘
                                              │
                                              ▼
                              ┌───────────────────────────────┐
                              │  Format Output (JSON / XML)   │
                              └───────────────────────────────┘
                                              │
                              ┌───────┴───────┐
                              │               │
                              ▼               ▼
                    ┌─────────────┐   ┌─────────────┐
                    │ Write to    │   │ Print to    │
                    │ output file │   │   stdout    │
                    └─────────────┘   └─────────────┘
```

### 4. CLI Integration

The debug command integrates with the existing RPC CLI structure.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           RPC CLI Structure                                  │
│                         (internal/cli/cli.go)                               │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
        ┌───────────┬───────────┬───┴───────┬───────────┬───────────┐
        │           │           │           │           │           │
        ▼           ▼           ▼           ▼           ▼           ▼
   ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌──────────┐ ┌─────────┐ ┌─────────┐
   │ amtinfo │ │ version │ │activate │ │deactivate│ │configure│ │  debug  │
   └─────────┘ └─────────┘ └─────────┘ └──────────┘ └─────────┘ └────┬────┘
                                                                     │
                                                        ┌────────────┴──────┬─────────────┐
                                                        │                   │             │
                                                        ▼                   ▼             ▼
                                                   ┌─────────┐         ┌─────────┐  ┌─────────┐
                                                   │  cira   │         │  flog   │  │  wsman  │
                                                   └─────────┘         └─────────┘  └─────────┘
```

**Integration Points:**
- Add `Debug debug.DebugCmd` to CLI struct in `internal/cli/cli.go`
- Import `internal/commands/debug` package
- Help text: "Diagnostic tools for troubleshooting AMT (CIRA logs, WSMAN data)"

---

## Output Formats

### CIRA Log JSON Output Example
```json
{
  "timestamp": "2026-01-28T10:30:00Z",
  "sessionCount": 5,
  "entries": [
    {
      "timestamp": "2026-01-28T10:00:00Z",
      "sessionId": 12345,
      "eventType": "SessionOpened",
      "status": "Success",
      "remoteAddress": "192.168.1.100",
      "remotePort": 4433,
      "connectionReason": "UserInitiated"
    },
    {
      "timestamp": "2026-01-28T10:15:00Z",
      "sessionId": 12345,
      "eventType": "SessionClosed",
      "disconnectReason": "RemoteDisconnect"
    }
  ]
}
```

### WSMAN Class JSON Output Example
```json
{
  "AMT_GeneralSettings": {
    "InstanceID": "Intel(r) AMT:GeneralSettings 0",
    "DigestRealm": "Digest:A1B2C3D4E5F6",
    "NetworkInterfaceEnabled": true,
    "DDNSPeriodicUpdateInterval": 1440,
    "DDNSTTLName": 900,
    "HostName": "AMT-PC01",
    "DomainName": "corp.example.com"
  },
  "AMT_AuditLog": {
    "entries": [
      {
        "timestamp": "2026-01-28T09:00:00Z",
        "eventId": 100,
        "initiator": "admin",
        "eventDescription": "Configuration Changed"
      }
    ]
  }
}
```

---

## Error Handling

| Error Scenario | Error Message | Exit Code |
|----------------|---------------|-----------|
| HECI driver not available | `Failed to initialize HECI driver: <details>` | 1 |
| AMT not provisioned | `AMT is not provisioned. Some debug features may not be available.` | 0 (warning) |
| CIRA not configured | `CIRA is not configured on this device` | 0 (info) |
| WSMAN class not supported | `Unsupported WSMAN class: <class_name>` | 1 |
| Permission denied | `Insufficient permissions. Administrator access required.` | 1 |
| File write error | `Failed to write output file: <details>` | 1 |

---

## References

- [Issue #1003 - CIRA Log](https://github.com/device-management-toolkit/rpc-go/issues/1003)
- [Issue #1005 - WSMAN Classes](https://github.com/device-management-toolkit/rpc-go/issues/1005)
- [Intel AMT SDK Documentation](https://software.intel.com/content/www/us/en/develop/topics/software-guard-extensions/attestation-services.html)
- [WSMAN/CIM Standards](https://www.dmtf.org/standards/wsman)

---

## Complete WSMAN Class List

| Class Name | Description | Auth Required |
|------------|-------------|---------------|
| AMT_8021XProfile | 802.1X authentication profiles | No |
| AMT_AssetTable | Hardware asset inventory | No |
| AMT_AssetTableService | Asset table service | No |
| AMT_MessageLog | System message log | No |
| AMT_Hdr8021Filter | 802.1X header filters | No |
| AMT_AuditLog | Security audit log | TBD |
| AMT_BootCapabilities | Boot capability information | No |
| AMT_BootSettingData | Boot configuration settings | No |
| AMT_CryptographicCapabilities | Crypto capabilities | No |
| AMT_EventLogEntry | Event log entries | No |
| AMT_EnvironmentDetectionSettingData | Environment detection config | No |
| AMT_EthernetPortSettings | Ethernet port configuration | No |
| AMT_GeneralSettings | General AMT settings | No |
| AMT_ManagementPresenceRemoteSAP | MPS remote SAP | No |
| AMT_RedirectionService | Redirection service status | No |
| AMT_RemoteAccessCapabilities | Remote access capabilities | No |
| AMT_RemoteAccessPolicyRule | Remote access policy rules | No |
| AMT_SetupAndConfigurationService | Setup and config service | No |
| AMT_SystemPowerScheme | Power scheme configuration | No |
| AMT_WiFiPortConfigurationService | WiFi port config service | No |
| AMT_UserInitiatedConnectionService | User-initiated connection | No |
| AMT_RemoteAccessPolicyAppliesToMPS | MPS policy mappings | No |
| CIM_BIOSFeature | BIOS feature information | No |
| CIM_EthernetPort | Ethernet port information | No |
| CIM_KVMRedirectionSAP | KVM redirection SAP | No |
| CIM_PowerManagementCapabilities | Power management caps | No |
| CIM_RedirectionService | Redirection service | No |
| CIM_SoftwareIdentity | Software version info | No |
| CIM_WiFiEndpoint | WiFi endpoint info | No |
| CIM_WiFiEndpointSettings | WiFi endpoint settings | No |
| IPS_OptInService | Opt-in service status | No |

---
