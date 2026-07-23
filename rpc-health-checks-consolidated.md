# RPC Health / Readiness Command — Consolidated Check List

**Source ADR:** [ADR-rpc-health-readiness-status-command](https://github.com/device-management-toolkit/rpc-go/wiki/ADR-rpc-health-readiness-status-command) 

## 1. Column Definitions

| Column | Meaning |
|--------|---------|
| **Non-AMT** | Check applies to devices without AMT capability |
| **ISM** | Check applies to ISM devices |
| **vPro** | Check applies to vPro/AMT devices |
| **Pre** | Check runs in pre-provisioning state |
| **CCM** | Check runs when device is in Client Control Mode |
| **ACM** | Check runs when device is in Admin Control Mode |
| **WSMAN** | `Y` = requires AMT password and an open WSMAN session; `—` = no password needed (PTHI / local OS) |
| **✓** | Check applies to this device type / state |
| **✗** | Check explicitly does not apply — tool should report `not-applicable` with explanation (not `fail`) |
| **—** | Not relevant for this column |

---

## 2. Check Status Values

| Status | Meaning |
|--------|---------|
| `pass` | Check succeeded |
| `warn` | Check passed with a non-blocking concern (e.g. outdated driver version) |
| `fail` | Check failed — this is a blocker for the associated use case |
| `unavailable` | Check cannot run because a prerequisite failed (e.g. WSMAN checks when no password provided) |
| `skip` | Check is deliberately out of scope for local tool execution (e.g. OCR in BIOS) |
| `not-verified` | Check was gated on a prior check that failed — not attempted |
| `not-applicable` | Check does not apply to this device type (e.g. KVM on ISM) — expected, not a failure |

---

## 3. Questions This Health Check Must Answer

These are the questions the health check must answer. Every check in the table below maps to one or more of these questions.

| Question |
|----------|
| Can the device be activated to ACM? If not, why? |
| Can the device be activated to CCM? If not, why? |
| Why is the device not connecting to MPS? (most frequently asked question) |
| Is KVM supported on this device? If not — no monitor connected or capability/policy blocker? |
| Does this AMT support wired, wireless, or both? |
| Is this a vPro or ISM platform? If not, why? (based on processor + NIC + chipset) |
| Pre-provisioning: what can the operator do next? What is blocking activation? |
| Already in CCM: what is blocking the upgrade to ACM? |
| Already in ACM: can this device be managed end-to-end? |

---

## 4. Scenarios

Every meaningful combination of device type, activation state, connection path, and
condition is listed below as a single unified set. Each scenario names the dominant
outcome, the conditions that produce it, and the check IDs that are exercised.

### LMS Sub-States

The ADR has one `lms_local_manageability_service` check ID. Four distinct outcomes
must be handled inside that single check:

| LMS State | Status | Example Message |
|-----------|--------|----------------|
| Installed, running, version current | `pass` | `LMS installed, running — v2.19.0.0 (2025-02-04), current` |
| Installed, running, version outdated | `warn` | `LMS running — recommend update (v1.85.0, 2023-04-02)` |
| Installed but not running | `warn` | `LMS installed but not running — recommend starting LMS service` |
| Not installed | `fail` | `LMS not installed` |

---

### Non-AMT Path

| # | Device | State | Condition | Dominant outcome | Key check IDs |
|---|--------|-------|-----------|-----------------|---------------|
| S01 | Non-AMT | — | MEI/HECI driver not present | `mei_driver_present` `fail`; all downstream checks `unavailable`; tool reports "device does not have AMT" | `running_as_admin`, `mei_driver_present` |
| S02 | Non-AMT | — | MEI driver present but AMT interface not accessible (AMT not enabled in BIOS or not AMT-capable hardware) | `mei_driver_present` `pass`, `amt_mei_interface_responsive` `fail`; downstream checks `unavailable` | `running_as_admin`, `mei_driver_present`, `amt_mei_interface_responsive` |

---

### ISM — Pre-Provisioning

| # | Device | State | Condition | Dominant outcome | Key check IDs |
|---|--------|-------|-----------|-----------------|---------------|
| S03 | ISM | Pre-prov | All prerequisites met — network link up, LMS running, MEI current | All `pass`; outcome: "ISM device ready for CCM activation" | `running_as_admin`, `mei_driver_present`, `mei_driver_version`, `amt_mei_interface_responsive`, `amt_enabled_in_bios`, `amt_firmware_version`, `amt_platform_type`, `amt_activation_state`, `amt_managed_wired_adapter_present`, `wired_network_link`, `amt_managed_wireless_adapter_present`, `wireless_network_link`, `network_link_available`, `pre_prov_network_link_ready`, `lms_local_manageability_service` |
| S04 | ISM | Pre-prov | MEI driver outdated, LMS installed but not running | `mei_driver_version` `warn`, `lms_local_manageability_service` `warn`; CCM activation still possible; outcome: "ready with warnings" | `mei_driver_version`, `lms_local_manageability_service` |
| S05 | ISM | Pre-prov | No network link at all (wired not AMT-managed, no wireless adapter) | `amt_managed_wired_adapter_present` `fail` or `not-applicable`, `network_link_available` `fail`, `pre_prov_network_link_ready` `fail`; outcome: "cannot activate to CCM — no network link" | `amt_managed_wired_adapter_present`, `amt_managed_wireless_adapter_present`, `network_link_available`, `pre_prov_network_link_ready` |
| S06 | ISM | Pre-prov | Wireless link down, no wired adapter | `wireless_network_link` `fail`, `network_link_available` `fail`, `pre_prov_network_link_ready` `fail` | `amt_managed_wireless_adapter_present`, `wireless_network_link`, `network_link_available`, `pre_prov_network_link_ready` |
| S07 | ISM | Pre-prov | ACM readiness check — capability-based path | `pre_prov_acm_path_supported` evaluated; if supported, run full ACM readiness group; outcome explains capability or policy blockers | `pre_prov_acm_path_supported`, `pre_prov_acm_wired_adapter_present`, `pre_prov_acm_wired_link_up`, `amt_dns_suffix_configured`, `amt_dns_suffix_matches_os` |

---

### vPro — Pre-Provisioning

| # | Device | State | Condition | Dominant outcome | Key check IDs |
|---|--------|-------|-----------|-----------------|---------------|
| S08 | vPro | Pre-prov | Fully ready — wired up, DNS suffix correct, LMS running, MEI current | All `pass`; outcome: "AMT device ready to be provisioned to ACM and CCM" | `running_as_admin`, `mei_driver_present`, `mei_driver_version`, `amt_mei_interface_responsive`, `amt_enabled_in_bios`, `amt_firmware_version`, `amt_platform_type`, `amt_activation_state`, `amt_managed_wired_adapter_present`, `wired_network_link`, `amt_managed_wireless_adapter_present`, `wireless_network_link`, `network_link_available`, `pre_prov_network_link_ready`, `lms_local_manageability_service`, `pre_prov_acm_path_supported`, `pre_prov_acm_wired_adapter_present`, `pre_prov_acm_wired_link_up`, `amt_dns_suffix_configured`, `amt_dns_suffix_matches_os` |
| S09 | vPro | Pre-prov | All green except MEI driver outdated and LMS running but outdated | `mei_driver_version` `warn`, `lms_version` `warn`; outcome: "ready with warnings" | `mei_driver_version`, `lms_local_manageability_service`, `lms_version` |
| S10 | vPro | Pre-prov | DNS suffix not configured | `amt_dns_suffix_configured` `fail`; CCM still possible; outcome: "can activate to CCM; ACM blocked — DNS suffix not configured" | `amt_dns_suffix_configured` |
| S11 | vPro | Pre-prov | DNS suffix configured but does not match OS/domain suffix | `amt_dns_suffix_matches_os` `fail`; outcome: "ACM blocked — DNS suffix mismatch (AMT=vprodemo.com, OS=corp.example.com)" | `amt_dns_suffix_configured` `pass`, `amt_dns_suffix_matches_os` `fail` |
| S12 | vPro | Pre-prov | Wired link down, wireless link up, DNS suffix correct | `wired_network_link` `fail`, `pre_prov_acm_wired_link_up` `fail`; CCM possible over wireless; outcome: "can activate to CCM over wireless; ACM blocked — wired link down" | `wired_network_link`, `pre_prov_acm_wired_link_up` |
| S13 | vPro | Pre-prov | Wired link down AND DNS suffix not configured | `wired_network_link` `fail`, `pre_prov_acm_wired_link_up` `fail`, `amt_dns_suffix_configured` `fail`; outcome: "ACM blocked — wired link down and DNS suffix not configured" | `wired_network_link`, `pre_prov_acm_wired_link_up`, `amt_dns_suffix_configured` |
| S14 | vPro | Pre-prov | No AMT-managed wired NIC (only wireless or non-AMT wired) | `amt_managed_wired_adapter_present` `fail`, `pre_prov_acm_wired_adapter_present` `fail`; outcome: "ACM blocked — no AMT-managed wired adapter" | `amt_managed_wired_adapter_present`, `pre_prov_acm_wired_adapter_present` |
| S15 | vPro | Pre-prov | No network links at all | `network_link_available` `fail`, `pre_prov_network_link_ready` `fail`, `pre_prov_acm_wired_link_up` `fail`; outcome: "cannot activate to CCM or ACM — no network link available" | `network_link_available`, `pre_prov_network_link_ready`, `pre_prov_acm_wired_link_up` |
| S16 | vPro | Pre-prov | LMS not installed | `lms_local_manageability_service` `fail`; outcome: "CCM activation blocked — LMS not installed" | `lms_local_manageability_service` |

---

### ISM — CCM + CIRA

| # | Device | State | Condition | Dominant outcome | Key check IDs |
|---|--------|-------|-----------|-----------------|---------------|
| S17 | ISM | CCM + CIRA | Healthy — CIRA connected, password provided, all WSMAN checks pass | All `pass`; outcome: "ISM device is connected and manageable via CIRA" | `amt_activated_state`, `amt_device_type`, `amt_firmware_version`, `lms_local_manageability_service`, `lms_version`, `local_wsman_session`, `wired_network_link`, `wireless_network_link`, `user_consent_scope`, `redirection_consent_baseline`, `connection_mode`, `mps_hostname_dns_resolvable`, `management_endpoint_reachability`, `cira_connected`, `cira_configuration`, `cira_prerequisites`, `tls_configuration_trust_inventory` |
| S18 | ISM | CCM + CIRA | Healthy but no password provided | `local_wsman_session` `unavailable`; all WSMAN-dependent checks `unavailable`; outcome: "partial — re-run with --amt-password for full check set" | `local_wsman_session`, `user_consent_scope`, `redirection_consent_baseline`, `cira_configuration`, `cira_prerequisites`, `tls_configuration_trust_inventory` |
| S19 | ISM | CCM + CIRA | CIRA not connecting — MPS hostname not DNS-resolvable | `mps_hostname_dns_resolvable` `fail`; `cira_connected` `fail`; outcome: "CIRA not connected — DNS resolution failure for MPS hostname" | `connection_mode`, `mps_hostname_dns_resolvable`, `cira_connected` |
| S20 | ISM | CCM + CIRA | CIRA not connecting — MPS hostname resolves but TCP port 443 blocked | `mps_hostname_dns_resolvable` `pass`, `management_endpoint_reachability` `fail`; `cira_connected` `fail`; outcome: "CIRA not connected — MPS not reachable over TCP (check firewall port 443)" | `mps_hostname_dns_resolvable`, `management_endpoint_reachability`, `cira_connected` |
| S21 | ISM | CCM + CIRA | CIRA not connecting — DNS and TCP pass but TLS cert mismatch | `mps_hostname_dns_resolvable` + `management_endpoint_reachability` `pass`, `cira_connected` `fail`, `tls_configuration_trust_inventory` `fail`; outcome: "CIRA not connected — TLS trust inventory mismatch" | `cira_connected`, `tls_configuration_trust_inventory` |
| S22 | ISM | CCM + CIRA | CIRA not connecting — no environment detection profile configured | `cira_prerequisites` `fail`; outcome: "CIRA not triggered — no environment detection profile; device stays in direct connection mode" | `cira_prerequisites` |
| S23 | ISM | CCM + CIRA | LMS not running | `lms_local_manageability_service` `warn`/`fail`; outcome: "LMS not running — soft power actions and sync features unavailable" | `lms_local_manageability_service` |

---

### ISM — CCM + direct connection

| # | Device | State | Condition | Dominant outcome | Key check IDs |
|---|--------|-------|-----------|-----------------|---------------|
| S24 | ISM | CCM + direct connection | Healthy — management server reachable, password provided | All `pass`; outcome: "ISM device manageable via direct connection" | `amt_activated_state`, `amt_device_type`, `amt_firmware_version`, `lms_local_manageability_service`, `lms_version`, `local_wsman_session`, `wired_network_link`, `wireless_network_link`, `user_consent_scope`, `redirection_consent_baseline`, `connection_mode`, `management_endpoint_reachability`, `tls_configuration_trust_inventory` |
| S25 | ISM | CCM + direct connection | Management server not reachable | `management_endpoint_reachability` `fail`; outcome: "management server not reachable — check network path and firewall" | `connection_mode`, `management_endpoint_reachability` |
| S26 | ISM | CCM + direct connection | No password provided | `local_wsman_session` `unavailable`; WSMAN-dependent checks `unavailable` | `local_wsman_session`, `user_consent_scope`, `redirection_consent_baseline`, `tls_configuration_trust_inventory` |

---

### vPro — CCM + CIRA

| # | Device | State | Condition | Dominant outcome | Key check IDs |
|---|--------|-------|-----------|-----------------|---------------|
| S27 | vPro | CCM + CIRA | Healthy — CIRA connected, password provided, ACM upgrade also ready | All `pass` including upgrade checks; outcome: "device manageable; ready for ACM upgrade" | `amt_activated_state`, `amt_device_type`, `amt_firmware_version`, `lms_local_manageability_service`, `lms_version`, `local_wsman_session`, `wired_network_link`, `wireless_network_link`, `user_consent_scope`, `redirection_consent_baseline`, `connection_mode`, `mps_hostname_dns_resolvable`, `management_endpoint_reachability`, `cira_connected`, `cira_configuration`, `cira_prerequisites`, `tls_configuration_trust_inventory`, `ccm_upgrade_path_supported`, `ccm_upgrade_dns_suffix_configured`, `ccm_upgrade_dns_suffix_matches_os`, `ccm_upgrade_wired_adapter_present`, `ccm_upgrade_wired_link_up` |
| S28 | vPro | CCM + CIRA | CIRA healthy, ACM upgrade blocked — DNS suffix not configured | `ccm_upgrade_dns_suffix_configured` `fail`; outcome: "CIRA connected; ACM upgrade blocked — DNS suffix not configured" | `cira_connected` `pass`, `ccm_upgrade_dns_suffix_configured` |
| S29 | vPro | CCM + CIRA | CIRA healthy, ACM upgrade blocked — DNS suffix mismatch | `ccm_upgrade_dns_suffix_matches_os` `fail`; outcome: "CIRA connected; ACM upgrade blocked — DNS suffix mismatch" | `ccm_upgrade_dns_suffix_matches_os` |
| S30 | vPro | CCM + CIRA | CIRA healthy, ACM upgrade blocked — wired link down | `wired_network_link` `fail`, `ccm_upgrade_wired_link_up` `fail`; outcome: "CIRA connected; ACM upgrade blocked — wired link down" | `wired_network_link`, `ccm_upgrade_wired_link_up` |
| S31 | vPro | CCM + CIRA | No password provided | `local_wsman_session` `unavailable`; all WSMAN-dependent + CIRA config checks `unavailable`; upgrade checks still run (no WSMAN needed) | `local_wsman_session`, `cira_configuration`, `cira_prerequisites`, `tls_configuration_trust_inventory` |
| S32 | vPro | CCM + CIRA | CIRA not connecting — DNS failure | `mps_hostname_dns_resolvable` `fail`, `cira_connected` `fail` | `mps_hostname_dns_resolvable`, `management_endpoint_reachability`, `cira_connected` |
| S33 | vPro | CCM + CIRA | CIRA not connecting — TCP port 443 blocked | `management_endpoint_reachability` `fail`, `cira_connected` `fail` | `management_endpoint_reachability`, `cira_connected` |
| S34 | vPro | CCM + CIRA | CIRA not connecting — TLS/cert mismatch | `cira_connected` `fail`, `tls_configuration_trust_inventory` `fail` | `cira_connected`, `tls_configuration_trust_inventory` |
| S35 | vPro | CCM + CIRA | CIRA not connecting — no environment detection profile | `cira_prerequisites` `fail` | `cira_prerequisites` |

---

### vPro — CCM + direct connection

| # | Device | State | Condition | Dominant outcome | Key check IDs |
|---|--------|-------|-----------|-----------------|---------------|
| S36 | vPro | CCM + direct connection | Healthy — server reachable, password provided, ACM upgrade ready | All `pass`; outcome: "device manageable via direct connection; ready for ACM upgrade" | `amt_activated_state`, `amt_device_type`, `amt_firmware_version`, `lms_local_manageability_service`, `lms_version`, `local_wsman_session`, `wired_network_link`, `wireless_network_link`, `user_consent_scope`, `redirection_consent_baseline`, `connection_mode`, `management_endpoint_reachability`, `tls_configuration_trust_inventory`, `ccm_upgrade_path_supported`, `ccm_upgrade_dns_suffix_configured`, `ccm_upgrade_dns_suffix_matches_os`, `ccm_upgrade_wired_adapter_present`, `ccm_upgrade_wired_link_up` |
| S37 | vPro | CCM + direct connection | Management server not reachable | `management_endpoint_reachability` `fail`; outcome: "management server not reachable" | `management_endpoint_reachability` |
| S38 | vPro | CCM + direct connection | ACM upgrade blocked — DNS suffix not configured | `ccm_upgrade_dns_suffix_configured` `fail` | `ccm_upgrade_dns_suffix_configured` |
| S39 | vPro | CCM + direct connection | No password provided | `local_wsman_session` `unavailable`; WSMAN-dependent + direct connection TLS checks `unavailable` | `local_wsman_session`, `tls_configuration_trust_inventory` |

---

### vPro — ACM + CIRA

| # | Device | State | Condition | Dominant outcome | Key check IDs |
|---|--------|-------|-----------|-----------------|---------------|
| S40 | vPro | ACM + CIRA | Fully healthy — password provided, CIRA connected, KVM enabled, monitor connected | All `pass`; outcome: "device fully configured and ready for remote management" | `amt_activated_state`, `amt_device_type`, `amt_firmware_version`, `lms_local_manageability_service`, `lms_version`, `local_wsman_session`, `wired_network_link`, `wireless_network_link`, `redirection_consent_baseline`, `connection_mode`, `mps_hostname_dns_resolvable`, `management_endpoint_reachability`, `cira_connected`, `cira_configuration`, `cira_prerequisites`, `tls_configuration_trust_inventory`, `kvm_platform_support`, `kvm_enabled`, `monitor_connected_for_kvm`, `ocr_enabled_in_bios`, `sol_redirection_enabled`, `ider_redirection_enabled` |
| S41 | vPro | ACM + CIRA | Healthy but no password provided | `local_wsman_session` `unavailable`; all WSMAN-dependent checks `unavailable`; outcome: "partial — WSMAN-only checks skipped" | `local_wsman_session`, `cira_configuration`, `cira_prerequisites`, `tls_configuration_trust_inventory`, `redirection_consent_baseline`, `kvm_enabled`, `sol_redirection_enabled`, `ider_redirection_enabled` |
| S42 | vPro | ACM + CIRA | CIRA not connecting — MPS hostname not DNS-resolvable | `mps_hostname_dns_resolvable` `fail`, `cira_connected` `fail`; outcome: "CIRA not connected — DNS resolution failure" | `connection_mode`, `mps_hostname_dns_resolvable`, `cira_connected` |
| S43 | vPro | ACM + CIRA | CIRA not connecting — TCP port 443 blocked | `management_endpoint_reachability` `fail`, `cira_connected` `fail`; outcome: "CIRA not connected — MPS not reachable over TCP" | `management_endpoint_reachability`, `cira_connected` |
| S44 | vPro | ACM + CIRA | CIRA not connecting — TLS cert mismatch or missing trusted root | `cira_connected` `fail`, `tls_configuration_trust_inventory` `fail`; outcome: "CIRA not connected — TLS trust inventory issue" | `cira_connected`, `tls_configuration_trust_inventory` |
| S45 | vPro | ACM + CIRA | CIRA not connecting — no environment detection profile | `cira_prerequisites` `fail`; outcome: "CIRA not triggered — no environment detection profile" | `cira_prerequisites` |
| S46 | vPro | ACM + CIRA | KVM not working — no monitor connected | `kvm_enabled` `pass`, `monitor_connected_for_kvm` `fail`; outcome: "KVM enabled but no monitor detected — connect a display" | `kvm_enabled`, `monitor_connected_for_kvm` |
| S47 | vPro | ACM + CIRA | KVM not working — KVM not enabled in AMT | `kvm_enabled` `fail`; outcome: "KVM not enabled — enable via WSMAN AMT_RedirectionService" | `kvm_enabled` |
| S48 | AMT-capable | ACM + CIRA | Device is in ACM path but redirection capability is not exposed | `kvm_platform_support` `fail`; KVM/SOL/IDE-R checks report capability or policy blockers; outcome: "KVM/redirection capability not available on current firmware/policy" | `kvm_platform_support`, `amt_platform_type`, `amt_activated_state` |
| S49 | vPro | ACM + CIRA | LMS not installed | `lms_local_manageability_service` `fail`; outcome: "LMS not installed — soft power actions, WiFi sync, clock sync unavailable" | `lms_local_manageability_service` |
| S50 | vPro | ACM + CIRA | LMS installed but not running | `lms_local_manageability_service` `warn`; outcome: "LMS not running — start LMS service" | `lms_local_manageability_service` |
| S51 | vPro | ACM + CIRA | LMS running but outdated | `lms_version` `warn`; outcome: "LMS outdated — recommend update" | `lms_version` |
| S52 | vPro | ACM + CIRA | SOL or IDE-R not enabled | `sol_redirection_enabled` or `ider_redirection_enabled` `fail`; outcome: "SOL/IDE-R not enabled — enable via WSMAN" | `sol_redirection_enabled`, `ider_redirection_enabled` |
| S53 | vPro | ACM + CIRA | Wired link down | `wired_network_link` `fail`; outcome: "wired link down — out-of-band manageability over wired path unavailable" | `wired_network_link` |

---

### vPro — ACM + direct connection

| # | Device | State | Condition | Dominant outcome | Key check IDs |
|---|--------|-------|-----------|-----------------|---------------|
| S54 | vPro | ACM + direct connection | Fully healthy — server reachable, password provided | All `pass`; outcome: "device fully manageable via direct connection" | `amt_activated_state`, `amt_device_type`, `amt_firmware_version`, `lms_local_manageability_service`, `lms_version`, `local_wsman_session`, `wired_network_link`, `wireless_network_link`, `redirection_consent_baseline`, `connection_mode`, `management_endpoint_reachability`, `tls_configuration_trust_inventory`, `kvm_platform_support`, `kvm_enabled`, `monitor_connected_for_kvm`, `ocr_enabled_in_bios`, `sol_redirection_enabled`, `ider_redirection_enabled` |
| S55 | vPro | ACM + direct connection | Management server not reachable | `management_endpoint_reachability` `fail`; outcome: "management server not reachable — check network and firewall" | `management_endpoint_reachability` |
| S56 | vPro | ACM + direct connection | No password provided | `local_wsman_session` `unavailable`; WSMAN-dependent checks `unavailable` including `tls_configuration_trust_inventory`, `redirection_consent_baseline`, `kvm_enabled` | `local_wsman_session`, `tls_configuration_trust_inventory`, `redirection_consent_baseline`, `kvm_enabled` |
| S57 | vPro | ACM + direct connection | KVM not working — no monitor connected | `monitor_connected_for_kvm` `fail` | `monitor_connected_for_kvm` |
| S58 | vPro | ACM + direct connection | KVM not working — KVM not enabled | `kvm_enabled` `fail` | `kvm_enabled` |

---

## 5. Consolidated Check Table

### Group 0 — Universal Prerequisites

*Always runs first. Determines device type and activation state, which drives all downstream
path selection. A failure in `running_as_admin` blocks everything. A failure in `mei_driver_present` means the non-AMT path
is taken. `amt_activation_state` selects the check set (pre-provisioning, CCM, or ACM).*

| ID | Check Name | Non-AMT | ISM | vPro | Pre | CCM | ACM | WSMAN | Use Cases | On Failure → Action |
|----|-----------|:-------:|:---:|:----:|:---:|:---:|:---:|:-----:|-----------|---------------------|
| `running_as_admin` | Running as admin / root | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | — | all | Re-run with `sudo` / Administrator — all checks are blocked without elevation |
| `mei_driver_present` | MEI/HECI driver present (kernel module loaded, device node accessible) | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | — | ACM activation readiness CCM activation readiness Platform classification Pre-provisioning next-step guidance | Install / enable Intel MEI driver; verify AMT-capable hardware; if this fails the tool takes the non-AMT reporting path |
| `mei_driver_version` | MEI driver version / currency | — | ✓ | ✓ | ✓ | ✓ | ✓ | — | Platform classification Pre-provisioning next-step guidance | `warn` if outdated — update Intel MEI driver to current release; does not block activation |
| `amt_mei_interface_responsive` | AMT/MEI interface responsive (PTHI communication succeeds) | — | ✓ | ✓ | ✓ | ✓ | ✓ | — | ACM activation readiness CCM activation readiness Platform classification Pre-provisioning next-step guidance | MEI driver present but AMT interface not responding — check BIOS has AMT enabled, or reinstall MEI driver |
| `amt_enabled_in_bios` | AMT enabled in BIOS (provisioning state is readable) | — | ✓ | ✓ | ✓ | ✓ | ✓ | — | ACM activation readiness CCM activation readiness Pre-provisioning next-step guidance | Enable AMT in BIOS / Intel ME settings and reboot |
| `amt_firmware_version` | AMT firmware version (report version; flag EOL or unsupported) | — | ✓ | ✓ | ✓ | ✓ | ✓ | — | ACM activation readiness Platform classification Pre-provisioning next-step guidance | `warn` or `fail` depending on severity — update Intel ME firmware via OEM tool |
| `amt_platform_type` | Platform type determination: vPro / ISM / non-AMT (detected from processor model + chipset + NIC combination) | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | — | ACM activation readiness KVM support diagnosis Platform classification Pre-provisioning next-step guidance | Report the detected processor, chipset, and NIC; explain which element does not meet vPro or ISM requirements |
| `amt_activation_state` | AMT activation state detection: pre-provisioning / CCM / ACM (this selects the downstream check set) | — | ✓ | ✓ | ✓ | ✓ | ✓ | — | ACM activation readiness CCM activation readiness Pre-provisioning next-step guidance CCM-to-ACM upgrade blockers ACM manageability validation | Unexpected or unreadable state — report raw value and which check set was defaulted to |

---

### Group 1 — Network Capability Discovery

*Runs after Group 0 passes. Answers Wired/Wireless capability (wired / wireless / both) and feeds into activation
readiness checks. Results here determine whether ACM or CCM is physically possible.*

| ID | Check Name | Non-AMT | ISM | vPro | Pre | CCM | ACM | WSMAN | Use Cases | On Failure → Action |
|----|-----------|:-------:|:---:|:----:|:---:|:---:|:---:|:-----:|-----------|---------------------|
| `amt_managed_wired_adapter_present` | AMT-managed wired adapter present (NIC is an AMT-managed adapter, not USB or external) | — | ✓ | ✓ | ✓ | ✓ | ✓ | — | ACM activation readiness Wired/Wireless capability Pre-provisioning next-step guidance CCM-to-ACM upgrade blockers | The wired NIC on this device is not AMT-managed — ACM provisioning is not possible over this adapter; ISM/CCM over wired is also unavailable |
| `wired_network_link` | Wired network link status as seen by AMT (physical link state, not OS) | — | ✓ | ✓ | ✓ | ✓ | ✓ | — | ACM activation readiness CCM activation readiness Wired/Wireless capability Pre-provisioning next-step guidance CCM-to-ACM upgrade blockers | Wired link is down — check physical cable and switch port; ACM activation and ACM upgrade both require wired link |
| `amt_managed_wireless_adapter_present` | AMT-managed wireless adapter present | — | ✓ | ✓ | ✓ | ✓ | ✓ | — | CCM activation readiness Wired/Wireless capability Pre-provisioning next-step guidance | No AMT-managed wireless adapter detected — CCM over wireless is not available on this device |
| `wireless_network_link` | Wireless network link status as seen by AMT | — | ✓ | ✓ | ✓ | ✓ | ✓ | — | CCM activation readiness Wired/Wireless capability Pre-provisioning next-step guidance | Wireless link is down — check SSID association and wireless profile in AMT |
| `network_link_available` | At least one AMT-managed network link is up (wired OR wireless) | — | ✓ | ✓ | ✓ | ✓ | ✓ | — | ACM activation readiness CCM activation readiness MPS/CIRA connectivity diagnosis Pre-provisioning next-step guidance CCM-to-ACM upgrade blockers | No network link available at all — cannot activate to CCM or ACM, and CIRA cannot connect to MPS |

---

### Group 2 — Pre-Provisioning Readiness

*Runs when `amt_activation_state` detects pre-provisioning state. Answers Pre-provisioning next-step guidance (what can the operator do
next?) by separately evaluating CCM readiness and ACM readiness so the operator knows
which activation paths are open.*

#### 2a — CCM Activation Readiness (ISM and vPro)

*CCM activation is the minimum viable path. It requires a network link and LMS.*

| ID | Check Name | Non-AMT | ISM | vPro | Pre | CCM | ACM | WSMAN | Use Cases | On Failure → Action |
|----|-----------|:-------:|:---:|:----:|:---:|:---:|:---:|:-----:|-----------|---------------------|
| `pre_prov_network_link_ready` | At least one network link up (wired or wireless) — minimum requirement for CCM activation | — | ✓ | ✓ | ✓ | — | — | — | CCM activation readiness Pre-provisioning next-step guidance | Bring up a wired or wireless network link before attempting CCM activation |
| `lms_local_manageability_service` | LMS installed and running on localhost:16992 / 16993 — required for local provisioning | — | ✓ | ✓ | ✓ | — | — | — | CCM activation readiness Pre-provisioning next-step guidance | See LMS sub-states table in Section 4; install or start LMS before activation |

#### 2b — ACM Activation Readiness (AMT-capable devices)

*ACM has stricter requirements than CCM. Each check maps directly to a specific blocker
that operators ask about. Applicability is capability/policy-based, not device-family hardcoded.*

| ID | Check Name | Non-AMT | ISM | vPro | Pre | CCM | ACM | WSMAN | Use Cases | On Failure → Action |
|----|-----------|:-------:|:---:|:----:|:---:|:---:|:---:|:-----:|-----------|---------------------|
| `pre_prov_acm_path_supported` | ACM path supported on this device/firmware/policy configuration | — | ✓ | ✓ | ✓ | — | — | — | ACM activation readiness Platform classification Pre-provisioning next-step guidance | ACM path not currently supported — report specific capability or policy blocker and fallback guidance |
| `pre_prov_acm_wired_adapter_present` | AMT-managed wired adapter present — ACM requires an AMT-managed wired NIC | — | ✓ | ✓ | ✓ | — | — | — | ACM activation readiness Pre-provisioning next-step guidance | No AMT-managed wired NIC — ACM cannot proceed; check if a supported Intel NIC is installed |
| `pre_prov_acm_wired_link_up` | Wired link is up — ACM provisioning cannot occur over wireless | — | ✓ | ✓ | ✓ | — | — | — | ACM activation readiness Pre-provisioning next-step guidance | Wired link is down — connect a cable before attempting ACM activation |
| `amt_dns_suffix_configured` | AMT DNS suffix is configured (not empty) | — | ✓ | ✓ | ✓ | — | — | — | ACM activation readiness Pre-provisioning next-step guidance | AMT DNS suffix is not set — configure it via MEBx or DHCP option 15; this is the most common ACM blocker |
| `amt_dns_suffix_matches_os` | AMT DNS suffix matches the OS / domain DNS suffix | — | ✓ | ✓ | ✓ | — | — | — | ACM activation readiness Pre-provisioning next-step guidance | Mismatch detected (e.g. AMT=`vprodemo.com`, OS=`BA38RDL00632`) — align the AMT DNS suffix with the domain suffix; certificate-based provisioning will fail if they differ |

---

### Group 3 — CCM State Health

*Runs when `amt_activation_state` detects CCM. Three sub-sections: common checks, the CIRA management path,
and the direct connection management path. Also includes CCM → ACM upgrade readiness checks, which
directly answer CCM-to-ACM upgrade blockers.*

#### 3a — Common (ISM and vPro in CCM)

| ID | Check Name | Non-AMT | ISM | vPro | Pre | CCM | ACM | WSMAN | Use Cases | On Failure → Action |
|----|-----------|:-------:|:---:|:----:|:---:|:---:|:---:|:-----:|-----------|---------------------|
| `amt_activated_state` | AMT activation state: CCM confirmed | — | ✓ | ✓ | — | ✓ | — | — | CCM-to-ACM upgrade blockers | Unexpected state — re-detect and report raw value; check if device was unintentionally deactivated |
| `amt_device_type` | Platform type reported (vPro / ISM) | — | ✓ | ✓ | — | ✓ | — | — | KVM support diagnosis Platform classification CCM-to-ACM upgrade blockers | Report the platform type clearly — this determines which features and upgrade paths are available |
| `amt_firmware_version` | AMT firmware version | — | ✓ | ✓ | — | ✓ | — | — | ACM manageability validation | Update Intel ME firmware; report known issues for the detected version |
| `lms_local_manageability_service` | LMS installed and running | — | ✓ | ✓ | — | ✓ | — | — | ACM manageability validation | See LMS sub-states in Section 4; without LMS, remote power actions, WiFi sync, clock sync, and UEFI profile sharing are unavailable |
| `lms_version` | LMS version / currency (warn if outdated) | — | ✓ | ✓ | — | ✓ | — | — | ACM manageability validation | `warn` — update LMS to current release for full feature support |
| `local_wsman_session` | Local WSMAN session available (password provided and WSMAN session opens successfully) | — | ✓ | ✓ | — | ✓ | — | Y | CCM-to-ACM upgrade blockers ACM manageability validation | Password not provided — all WSMAN-dependent checks (marked Y) will be `unavailable`; re-run with `--amt-password` for full check set |
| `wired_network_link` | Wired network link status | — | ✓ | ✓ | — | ✓ | — | — | Wired/Wireless capability CCM-to-ACM upgrade blockers | Wired link down — this also blocks any CCM → ACM upgrade attempt |
| `wireless_network_link` | Wireless network link status | — | ✓ | ✓ | — | ✓ | — | — | Wired/Wireless capability CCM-to-ACM upgrade blockers | Wireless disconnected — check association and AMT wireless profile; CCM can continue if wired is up |
| `user_consent_scope` | User consent scope configured (CCM requires consent=kvm or consent=all) | — | ✓ | ✓ | — | ✓ | — | Y | ACM manageability validation | Consent not configured — set the redirection consent policy via WSMAN; without this, KVM and redirection sessions in CCM will not be grantable |
| `redirection_consent_baseline` | Redirection / consent baseline (listener enabled state + consent level) | — | ✓ | ✓ | — | ✓ | — | Y | ACM manageability validation | Redirection listener disabled or consent level misconfigured — reconfigure via WSMAN or management portal |

#### 3b — CIRA Path (ISM and vPro in CCM + CIRA configured)

*These checks diagnose MPS/CIRA connectivity diagnosis: "why is the device not connecting to MPS?" in order of
dependency — DNS must be checked before TCP reachability, TCP reachability before
CIRA connected state.*

| ID | Check Name | Non-AMT | ISM | vPro | Pre | CCM | ACM | WSMAN | Use Cases | On Failure → Action |
|----|-----------|:-------:|:---:|:----:|:---:|:---:|:---:|:-----:|-----------|---------------------|
| `connection_mode` | Connection mode: CIRA detected (environment detection has selected CIRA path) | — | ✓ | ✓ | — | ✓ | — | — | MPS/CIRA connectivity diagnosis ACM manageability validation | AMT is not in CIRA mode — environment detection may be returning direct connection; check CIRA policy and environment detection profile configuration |
| `mps_hostname_dns_resolvable` | MPS hostname is DNS-resolvable from the device | — | ✓ | ✓ | — | ✓ | — | — | MPS/CIRA connectivity diagnosis ACM manageability validation | DNS resolution failure — check the DNS configuration on the device and verify the MPS FQDN; this is the most common first root cause for CIRA failures |
| `management_endpoint_reachability` | Management endpoint is TCP-reachable from the device (probe to MPS host:443) | — | ✓ | ✓ | — | ✓ | — | — | MPS/CIRA connectivity diagnosis ACM manageability validation | MPS host not reachable over TCP — check firewall outbound rules for port 443, network routing, and that MPS is running |
| `cira_connected` | CIRA is connected (live connection state from AMT) | — | ✓ | ✓ | — | ✓ | — | — | MPS/CIRA connectivity diagnosis ACM manageability validation | CIRA not connected — verify `mps_hostname_dns_resolvable` and `management_endpoint_reachability` pass first; if they do, check MPS TLS certificate validity and CIRA policy at MPS |
| `cira_configuration` | CIRA configuration valid (number of policies and MPS entries present in AMT) | — | ✓ | ✓ | — | ✓ | — | Y | MPS/CIRA connectivity diagnosis ACM manageability validation | Missing policies or MPS entries — reconfigure CIRA via the management portal and re-sync to the device |
| `cira_prerequisites` | CIRA prerequisites: environment detection profile is configured in AMT | — | ✓ | ✓ | — | ✓ | — | Y | MPS/CIRA connectivity diagnosis ACM manageability validation | No environment detection profile — configure a profile that triggers CIRA when the device is detected as outside the enterprise network |
| `tls_configuration_trust_inventory` | TLS configuration / trust inventory (TLS mode, count of trusted root certificates) | — | ✓ | ✓ | — | ✓ | — | Y | MPS/CIRA connectivity diagnosis ACM manageability validation | TLS mode mismatch or no trusted root certificate — ensure the MPS server certificate (or its CA) is present in AMT's trusted root store |

#### 3c — Direct connection Path (ISM and vPro in CCM + managed directly on enterprise network)

| ID | Check Name | Non-AMT | ISM | vPro | Pre | CCM | ACM | WSMAN | Use Cases | On Failure → Action |
|----|-----------|:-------:|:---:|:----:|:---:|:---:|:---:|:-----:|-----------|---------------------|
| `connection_mode` | Connection mode: direct connection detected (device is inside enterprise, direct management path) | — | ✓ | ✓ | — | ✓ | — | — | MPS/CIRA connectivity diagnosis ACM manageability validation | Unexpected connection mode — verify environment detection configuration; if CIRA is intended check the CIRA group instead |
| `management_endpoint_reachability` | Management server directly reachable (TCP probe to management server host:port) | — | ✓ | ✓ | — | ✓ | — | — | MPS/CIRA connectivity diagnosis ACM manageability validation | Management server not reachable — check network path, firewall rules, and that the management server is running |
| `tls_configuration_trust_inventory` | TLS configuration on local WSMAN (if TLS is enabled) | — | ✓ | ✓ | — | ✓ | — | Y | ACM manageability validation | TLS misconfigured — check the TLS mode setting and verify trust anchors are correctly provisioned |

#### 3d — CCM → ACM Upgrade Readiness (AMT-capable devices)

*Directly answers CCM-to-ACM upgrade blockers: "what is blocking the upgrade to ACM?" These checks are
presented whenever the device is in CCM and ACM path is intended.*

| ID | Check Name | Non-AMT | ISM | vPro | Pre | CCM | ACM | WSMAN | Use Cases | On Failure → Action |
|----|-----------|:-------:|:---:|:----:|:---:|:---:|:---:|:-----:|-----------|---------------------|
| `ccm_upgrade_path_supported` | ACM upgrade path supported on current device/firmware/policy | — | ✓ | ✓ | — | ✓ | — | — | ACM activation readiness Platform classification CCM-to-ACM upgrade blockers | ACM upgrade path not currently supported — report capability or policy blocker |
| `ccm_upgrade_dns_suffix_configured` | AMT DNS suffix is configured | — | ✓ | ✓ | — | ✓ | — | — | ACM activation readiness CCM-to-ACM upgrade blockers | DNS suffix not set — configure via MEBx or DHCP option 15 before re-provisioning to ACM |
| `ccm_upgrade_dns_suffix_matches_os` | AMT DNS suffix matches the OS / domain suffix | — | ✓ | ✓ | — | ✓ | — | — | ACM activation readiness CCM-to-ACM upgrade blockers | Suffix mismatch — this is the most common re-provisioning blocker; align the AMT DNS suffix with the enterprise domain suffix |
| `ccm_upgrade_wired_adapter_present` | AMT-managed wired adapter present | — | ✓ | ✓ | — | ✓ | — | — | ACM activation readiness CCM-to-ACM upgrade blockers | No AMT-managed wired NIC — ACM upgrade cannot proceed without an AMT-managed wired adapter |
| `ccm_upgrade_wired_link_up` | Wired link is up | — | ✓ | ✓ | — | ✓ | — | — | ACM activation readiness CCM-to-ACM upgrade blockers | Wired link is down — bring the wired link up before re-provisioning to ACM |

---

### Group 4 — ACM State Health

*Runs when `amt_activation_state` detects ACM. Answers ACM manageability validation: "can this device be managed end-to-end?"
ACM applicability is capability/policy-based across AMT-capable platforms.*

#### 4a — Common (AMT-capable devices in ACM)

| ID | Check Name | Non-AMT | ISM | vPro | Pre | CCM | ACM | WSMAN | Use Cases | On Failure → Action |
|----|-----------|:-------:|:---:|:----:|:---:|:---:|:---:|:-----:|-----------|---------------------|
| `amt_activated_state` | AMT activation state: ACM confirmed | — | ✓ | ✓ | — | — | ✓ | — | ACM manageability validation | Unexpected state — re-detect and report raw value; check if device was unintentionally deactivated |
| `amt_device_type` | Platform type confirmed for ACM-capable device | — | ✓ | ✓ | — | — | ✓ | — | KVM support diagnosis Platform classification ACM manageability validation | If platform type is unexpected for current capability profile, report as anomaly |
| `amt_firmware_version` | AMT firmware version | — | ✓ | ✓ | — | — | ✓ | — | ACM manageability validation | Update Intel ME firmware via OEM tool |
| `lms_local_manageability_service` | LMS installed and running | — | ✓ | ✓ | — | — | ✓ | — | ACM manageability validation | See LMS sub-states in Section 4; without LMS the following features are unavailable: all soft power actions, UEFI Profile Sharing Sync, OS WiFi Network Sync, Clock/Time Sync |
| `lms_version` | LMS version / currency (warn if outdated) | — | ✓ | ✓ | — | — | ✓ | — | ACM manageability validation | `warn` — update LMS to current release |
| `local_wsman_session` | Local WSMAN session available (password provided and session opens) | — | ✓ | ✓ | — | — | ✓ | Y | ACM manageability validation | Re-run with `--amt-password` to enable WSMAN-dependent checks; without password, those checks are `unavailable` |
| `wired_network_link` | Wired network link status (AMT-managed adapter) | — | ✓ | ✓ | — | — | ✓ | — | Wired/Wireless capability ACM manageability validation | Wired link down — out-of-band manageability over the wired path is unavailable |
| `wireless_network_link` | Wireless network link status | — | ✓ | ✓ | — | — | ✓ | — | Wired/Wireless capability ACM manageability validation | Wireless disconnected — check wireless profile and SSID association; may affect CIRA connectivity |
| `redirection_consent_baseline` | Redirection / consent baseline (listener=true, consent=none expected in ACM) | — | ✓ | ✓ | — | — | ✓ | Y | ACM manageability validation | Redirection listener disabled or consent≠none — in ACM, consent should be none; reconfigure via WSMAN |

#### 4b — CIRA Path (AMT-capable devices in ACM + CIRA configured)

*Same diagnostic chain as CCM CIRA but for ACM context. Checks are ordered by
dependency: DNS → TCP → connection state → configuration → TLS.*

| ID | Check Name | Non-AMT | ISM | vPro | Pre | CCM | ACM | WSMAN | Use Cases | On Failure → Action |
|----|-----------|:-------:|:---:|:----:|:---:|:---:|:---:|:-----:|-----------|---------------------|
| `connection_mode` | Connection mode: CIRA detected (environment detection result) | — | ✓ | ✓ | — | — | ✓ | — | MPS/CIRA connectivity diagnosis ACM manageability validation | Not in CIRA mode — check environment detection policy; if direct connection management is intended, verify connection mode is expected |
| `mps_hostname_dns_resolvable` | MPS hostname is DNS-resolvable from the device | — | ✓ | ✓ | — | — | ✓ | — | MPS/CIRA connectivity diagnosis ACM manageability validation | DNS resolution failure — check device DNS config and MPS FQDN; this is the most common first cause of CIRA not connecting |
| `management_endpoint_reachability` | Management endpoint is TCP-reachable from the device (probe to MPS host:443) | — | ✓ | ✓ | — | — | ✓ | — | MPS/CIRA connectivity diagnosis ACM manageability validation | MPS not reachable over TCP — check firewall outbound rules (port 443), network routing, MPS availability |
| `cira_connected` | CIRA connected (live connection state from AMT) | — | ✓ | ✓ | — | — | ✓ | — | MPS/CIRA connectivity diagnosis ACM manageability validation | CIRA not connected — confirm `mps_hostname_dns_resolvable` and `management_endpoint_reachability` pass first; then check MPS TLS certificate and CIRA policy at MPS |
| `cira_configuration` | CIRA configuration valid (policy count, MPS entries in AMT) | — | ✓ | ✓ | — | — | ✓ | Y | MPS/CIRA connectivity diagnosis ACM manageability validation | Missing policies or MPS entries — reconfigure CIRA via management portal |
| `cira_prerequisites` | CIRA prerequisites: environment detection profile configured | — | ✓ | ✓ | — | — | ✓ | Y | MPS/CIRA connectivity diagnosis ACM manageability validation | No environment detection profile — add one to trigger CIRA when outside enterprise |
| `tls_configuration_trust_inventory` | TLS configuration / trust inventory (mode, trusted root cert count) | — | ✓ | ✓ | — | — | ✓ | Y | MPS/CIRA connectivity diagnosis ACM manageability validation | TLS mode mismatch or missing trusted root — ensure MPS certificate (or its issuing CA) is in AMT's trust store |

#### 4c — Direct connection Path (AMT-capable devices in ACM + managed directly on enterprise network)

| ID | Check Name | Non-AMT | ISM | vPro | Pre | CCM | ACM | WSMAN | Use Cases | On Failure → Action |
|----|-----------|:-------:|:---:|:----:|:---:|:---:|:---:|:-----:|-----------|---------------------|
| `connection_mode` | Connection mode: direct connection detected | — | ✓ | ✓ | — | — | ✓ | — | MPS/CIRA connectivity diagnosis ACM manageability validation | Unexpected connection mode — check environment detection config; if CIRA is intended, check CIRA group instead |
| `management_endpoint_reachability` | Management server reachable (direct TCP probe) | — | ✓ | ✓ | — | — | ✓ | — | MPS/CIRA connectivity diagnosis ACM manageability validation | Check network path and firewall rules to the management server |
| `tls_configuration_trust_inventory` | TLS configuration on local WSMAN | — | ✓ | ✓ | — | — | ✓ | Y | ACM manageability validation | Verify TLS mode and certificate trust chain on the WSMAN endpoint |
| `redirection_consent_baseline` | Redirection / consent baseline | — | ✓ | ✓ | — | — | ✓ | Y | ACM manageability validation | Reconfigure redirection and consent settings via WSMAN |

#### 4d — KVM / Redirection Health (AMT-capable platforms)

*Answers redirection-health diagnosis while preserving platform/state applicability.
KVM checks are ACM-only and not applicable on ISM. SOL applies in both CCM and ACM.
Checks are ordered: platform capability →
feature enabled → physical prerequisite → BIOS setting.*

| ID | Check Name | Non-AMT | ISM | vPro | Pre | CCM | ACM | WSMAN | Use Cases | On Failure → Action |
|----|-----------|:-------:|:---:|:----:|:---:|:---:|:---:|:-----:|-----------|---------------------|
| `kvm_platform_support` | Platform/capability supports KVM on current firmware/policy | — | ✗ | ✓ | — | — | ✓ | — | KVM support diagnosis Platform classification ACM manageability validation | KVM is not applicable on ISM; for other platforms report capability/policy blocker and remediation |
| `kvm_enabled` | KVM enabled in AMT (redirection listener enabledState=32771) | — | ✗ | ✓ | — | — | ✓ | Y | KVM support diagnosis ACM manageability validation | KVM is not applicable on ISM; for other platforms enable via WSMAN `AMT_RedirectionService` or management portal |
| `monitor_connected_for_kvm` | Monitor connected (local display adapter detected) | — | ✗ | ✓ | — | — | ✓ | — | KVM support diagnosis ACM manageability validation | KVM is not applicable on ISM; for other platforms no monitor means KVM session may show blank screen |
| `ocr_enabled_in_bios` | OCR (Open Circuit Remote) enabled in BIOS | — | ✗ | ✓ | — | — | ✓ | — | KVM support diagnosis ACM manageability validation | KVM is not applicable on ISM; for other platforms this is `skip` (manual BIOS verification) |
| `sol_redirection_enabled` | SOL (Serial Over LAN) redirection enabled | — | ✓ | ✓ | — | ✓ | ✓ | Y | CCM/ACM manageability validation | SOL is not enabled — enable via WSMAN `AMT_RedirectionService` or management portal |
| `ider_redirection_enabled` | IDE-R (IDE Redirection) enabled | — | ✗ | ✓ | — | — | ✓ | Y | ACM manageability validation | IDE-R is not applicable on ISM; for other platforms enable via WSMAN `AMT_RedirectionService` or management portal |

---

## 6. Summary Count

| Group | Checks | Description |
|-------|--------|-------------|
| G0 — Universal prerequisites | 8 | `running_as_admin`, `mei_driver_present`, `mei_driver_version`, `amt_mei_interface_responsive`, `amt_enabled_in_bios`, `amt_firmware_version`, `amt_platform_type`, `amt_activation_state` |
| G1 — Network capability | 5 | `amt_managed_wired_adapter_present`, `wired_network_link`, `amt_managed_wireless_adapter_present`, `wireless_network_link`, `network_link_available` |
| G2a — Pre-prov CCM readiness | 2 | `pre_prov_network_link_ready`, `lms_local_manageability_service` |
| G2b — Pre-prov ACM readiness | 5 | `pre_prov_acm_path_supported`, `pre_prov_acm_wired_adapter_present`, `pre_prov_acm_wired_link_up`, `amt_dns_suffix_configured`, `amt_dns_suffix_matches_os` |
| G3a — CCM common | 10 | `amt_activated_state`, `amt_device_type`, `amt_firmware_version`, `lms_local_manageability_service`, `lms_version`, `local_wsman_session`, `wired_network_link`, `wireless_network_link`, `user_consent_scope`, `redirection_consent_baseline` |
| G3b — CCM CIRA | 7 | `connection_mode`, `mps_hostname_dns_resolvable`, `management_endpoint_reachability`, `cira_connected`, `cira_configuration`, `cira_prerequisites`, `tls_configuration_trust_inventory` |
| G3c — CCM direct connection | 3 | `connection_mode`, `management_endpoint_reachability`, `tls_configuration_trust_inventory` |
| G3d — CCM → ACM upgrade | 5 | `ccm_upgrade_path_supported`, `ccm_upgrade_dns_suffix_configured`, `ccm_upgrade_dns_suffix_matches_os`, `ccm_upgrade_wired_adapter_present`, `ccm_upgrade_wired_link_up` |
| G4a — ACM common | 9 | `amt_activated_state`, `amt_device_type`, `amt_firmware_version`, `lms_local_manageability_service`, `lms_version`, `local_wsman_session`, `wired_network_link`, `wireless_network_link`, `redirection_consent_baseline` |
| G4b — ACM CIRA | 7 | `connection_mode`, `mps_hostname_dns_resolvable`, `management_endpoint_reachability`, `cira_connected`, `cira_configuration`, `cira_prerequisites`, `tls_configuration_trust_inventory` |
| G4c — ACM direct connection | 4 | `connection_mode`, `management_endpoint_reachability`, `tls_configuration_trust_inventory`, `redirection_consent_baseline` |
| G4d — KVM / Redirection | 6 | `kvm_platform_support`, `kvm_enabled`, `monitor_connected_for_kvm`, `ocr_enabled_in_bios`, `sol_redirection_enabled`, `ider_redirection_enabled` |
| **Total** | **71** | |

---

## 7. ISM Feature Applicability

| Feature | ISM | vPro (AMT) |
|---------|:---:|:----------:|
| CCM activation | ✓ | ✓ |
| ACM activation | ✓ | ✓ |
| CIRA (MPS tunnel) | Partial / platform-dependent | ✓ Full |
| KVM | ✗ Not applicable | ✓ |
| SOL (Serial Over LAN) | ✓ | ✓ |
| IDE-R | ✗ Not applicable | ✓ |
| Full WSMAN class set | Reduced subset | ✓ Full |
| TLS on local WSMAN | Limited | ✓ |
| DNS suffix / ACM provisioning | Applicable when ACM path is intended | ✓ |
| AMT DNS suffix checks (`amt_dns_suffix_configured`, `amt_dns_suffix_matches_os`, `ccm_upgrade_dns_suffix_configured`, `ccm_upgrade_dns_suffix_matches_os`) | Applicable when ACM path is intended | ✓ |

---

## 8. Use Case → Check ID Coverage Map

| Use Case | Check IDs |
|----------|-----------|
| **Can the device be activated to ACM? If not, why?** | `amt_platform_type`, `amt_managed_wired_adapter_present`, `wired_network_link`, `pre_prov_acm_path_supported`, `pre_prov_acm_wired_adapter_present`, `pre_prov_acm_wired_link_up`, `amt_dns_suffix_configured`, `amt_dns_suffix_matches_os`, `ccm_upgrade_path_supported`, `ccm_upgrade_dns_suffix_configured`, `ccm_upgrade_dns_suffix_matches_os`, `ccm_upgrade_wired_adapter_present`, `ccm_upgrade_wired_link_up` |
| **Can the device be activated to CCM? If not, why?** | `amt_managed_wired_adapter_present`, `wired_network_link`, `amt_managed_wireless_adapter_present`, `wireless_network_link`, `network_link_available`, `pre_prov_network_link_ready`, `lms_local_manageability_service` |
| **Why is the device not connecting to MPS?** | `connection_mode`, `mps_hostname_dns_resolvable`, `management_endpoint_reachability`, `cira_connected`, `cira_configuration`, `cira_prerequisites`, `tls_configuration_trust_inventory` |
| **Is KVM supported on this device? If not — no monitor or capability/policy blocker?** | `amt_platform_type`, `kvm_platform_support`, `kvm_enabled`, `monitor_connected_for_kvm`, `ocr_enabled_in_bios`, `sol_redirection_enabled`, `ider_redirection_enabled` |
| **Does this AMT support wired, wireless, or both?** | `amt_managed_wired_adapter_present`, `wired_network_link`, `amt_managed_wireless_adapter_present`, `wireless_network_link`, `network_link_available` |
| **Is this a vPro or ISM platform? If not, why?** | `amt_platform_type`, `amt_firmware_version`, `amt_device_type` |
| **Pre-provisioning: what can the operator do next? What is blocking activation?** | `running_as_admin`, `mei_driver_present`, `mei_driver_version`, `amt_mei_interface_responsive`, `amt_enabled_in_bios`, `amt_firmware_version`, `amt_platform_type`, `amt_activation_state`, `amt_managed_wired_adapter_present`, `wired_network_link`, `amt_managed_wireless_adapter_present`, `wireless_network_link`, `network_link_available`, `pre_prov_network_link_ready`, `lms_local_manageability_service`, `pre_prov_acm_path_supported`, `pre_prov_acm_wired_adapter_present`, `pre_prov_acm_wired_link_up`, `amt_dns_suffix_configured`, `amt_dns_suffix_matches_os` |
| **Already in CCM: what is blocking the upgrade to ACM?** | `wired_network_link`, `wireless_network_link`, `ccm_upgrade_path_supported`, `ccm_upgrade_dns_suffix_configured`, `ccm_upgrade_dns_suffix_matches_os`, `ccm_upgrade_wired_adapter_present`, `ccm_upgrade_wired_link_up` |
| **Already in ACM: can this device be managed end-to-end?** | `amt_activated_state`, `amt_device_type`, `amt_firmware_version`, `lms_local_manageability_service`, `lms_version`, `local_wsman_session`, `wired_network_link`, `wireless_network_link`, `redirection_consent_baseline`, `connection_mode`, `mps_hostname_dns_resolvable`, `management_endpoint_reachability`, `cira_connected`, `cira_configuration`, `cira_prerequisites`, `tls_configuration_trust_inventory`, `kvm_platform_support`, `kvm_enabled`, `monitor_connected_for_kvm`, `ocr_enabled_in_bios`, `sol_redirection_enabled`, `ider_redirection_enabled` |

---

## 9. ADR Check ID → Table ID Mapping

This maps the IDs used in the ADR's JSON output contract to the table IDs in this document,
for traceability.

| ADR `id` | Table check ID(s) | Notes |
|----------|------------------|-------|
| `amt_activated_state` | `amt_activation_state` (G0), `amt_activated_state` in G3a + G4a | G0 detects and selects check set; G3a/G4a confirm the specific mode |
| `amt_device_type` | `amt_platform_type` (G0), `amt_device_type` in G3a + G4a | G0 identifies hardware; G3a/G4a report it in state context |
| `lms_local_manageability_service` | `lms_local_manageability_service` in G2a, G3a, G4a | Single check ID with 4 sub-states; `lms_version` is a companion warning check |
| `local_wsman_session` | `local_wsman_session` in G3a + G4a | Same check run in CCM and ACM context |
| `connection_mode` | `connection_mode` in G3b, G3c, G4b, G4c | ADR has one check; table runs it in both CIRA and direct connection contexts — the result value distinguishes the path |
| `cira_configuration` | `cira_configuration` in G3b + G4b | |
| `cira_connected` | `cira_connected` in G3b + G4b | |
| `cira_prerequisites` | `cira_prerequisites` in G3b + G4b | |
| `tls_configuration_trust_inventory` | `tls_configuration_trust_inventory` in G3b, G3c, G4b, G4c | |
| `redirection_consent_baseline` | `user_consent_scope` + `redirection_consent_baseline` in G3a (CCM); `redirection_consent_baseline` in G4a + G4c (ACM) | ADR has one check; table separates consent scope (`user_consent_scope`) from listener baseline (`redirection_consent_baseline`) |
| `management_endpoint_reachability` | `management_endpoint_reachability` in G3b, G3c, G4b, G4c | |
| `ocr_enabled_in_bios` | `ocr_enabled_in_bios` in G4d | Both ADR and table: `skip` |
| `monitor_connected_for_kvm` | `monitor_connected_for_kvm` in G4d | |
| `kvm_enabled` | `kvm_enabled` in G4d | |

---

## 10. Gaps in the Current ADR (to be addressed in ADR revision)

| Gap | Impact | Table IDs |
|-----|--------|-----------|
| Capability gating not explicitly differentiated from device-family gating | Devices can be misclassified when capability/policy support differs from family label | `kvm_platform_support`, `pre_prov_acm_path_supported`, `ccm_upgrade_path_supported` |
| CCM → ACM upgrade readiness not present | Reviewer CCM-to-ACM upgrade blockers question is unanswerable | `ccm_upgrade_path_supported`, `ccm_upgrade_dns_suffix_configured`, `ccm_upgrade_dns_suffix_matches_os`, `ccm_upgrade_wired_adapter_present`, `ccm_upgrade_wired_link_up` |
| direct connection management path not present | Devices managed on enterprise network without CIRA are unhandled | `connection_mode` (direct connection), `management_endpoint_reachability` (direct connection), `tls_configuration_trust_inventory` (direct connection), `redirection_consent_baseline` (direct connection) |
| MPS hostname DNS resolution missing | Most common root cause for MPS/CIRA connectivity diagnosis is missed; only TCP reachability is checked | `mps_hostname_dns_resolvable` |
| Network capability discovery group not present | Wired/Wireless capability "wired / wireless / both" is unanswerable | `amt_managed_wired_adapter_present`, `wired_network_link`, `amt_managed_wireless_adapter_present`, `wireless_network_link`, `network_link_available` |
| Platform hardware detail for Platform classification not present | ADR has `amt_device_type` but no processor + chipset + NIC breakdown | `amt_platform_type` |
| MEI driver version / LMS version not present | Reviewer Scenarios 1 and 2 explicitly show version-based warnings | `mei_driver_version`, `lms_version` |
| `not-applicable` status not defined | ISM-specific non-applicable checks would show as `fail` without this status | all `✗` rows |
