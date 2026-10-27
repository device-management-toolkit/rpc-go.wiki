Summary
Investigated the network-adapter collection used by rpc-go device sync and compared it with PCI discovery, OS interface enumeration, and kernel logs from two NUCs.

Finding: The missing wireless adapter on the Meteor Lake NUC is explained by an iwlwifi driver initialization failure. The controller is visible on the PCI bus, but Linux does not create a corresponding wireless network interface.

rpc-go currently collects OS-enumerated network interfaces, not a complete PCI/PnP hardware inventory. Consequently, the wireless controller is absent from osNetwork and platformAdapters, while independently reported AMT wireless information remains present in meNetwork.

This behavior is consistent with the current implementation; no adapter-discovery defect was identified for this case.

1. What device sync currently collects
The sync flow calls populateDiscoveryFields before serializing and sending the device update.

Network information comes from separate sources:

| Sync field | Source and behavior |
|------------|---------------------|
| osNetwork | OS-enumerated interfaces, filtered and classified as wired or wireless. |
| platformAdapters | Display names for interfaces passing the OS-interface filtering/classification rules. Despite its name, this is not an independent hardware inventory. |
| ethernetAdapterCount | Number of qualifying OS interfaces, including both wired and wireless adapters. The existing field name is retained. |
| meNetwork | AMT network information retrieved through HECI/PTHI, independently of OS interface discovery. |

OS interface enumeration

GetOSNetworkAdapters uses gopsutil/net.Interfaces(), which wraps Go’s OS interface enumeration.

The collector excludes:
* Loopback interfaces.
* Interfaces without a reported hardware/MAC address.
* Recognized virtual/software interfaces, including names associated with Docker, Hyper-V, VMware, VirtualBox, veth, and libvirt.
* Interfaces not recognized as wired or wireless.
* These rules use naming heuristics and platform-specific checks; they are not a definitive physical-hardware classification.

Wired and wireless classification

* Wired: interface-name matching, including Linux names beginning with eth or en, and Windows names such as Ethernet.
* Linux wireless: wireless-name matching, or the presence of the interface’s /sys/class/net/<interface>/wireless marker.
* Windows wireless: name matching for patterns such as wifi, wi-fi, or wireless.

The implementation therefore shares an OS-interface-based policy across Linux and Windows, but the classification mechanisms are not identical.

Details collected for each OS adapter

| Field | What is actually collected |
|-------|----------------------------|
| name | OS interface name. |
| ipAddress | First IPv4 address accepted by the collector, excluding IPv6 and 169.254.* link-local addresses. |
| macAddress | Hardware address reported for the OS interface. |
| dhcpEnabled | Best-effort platform lookup. Linux uses NetworkManager through nmcli; Windows queries CIM through PowerShell. |
| linkStatus | Derived from whether the interface has the up flag. |

An adapter does not need an IP address or an up flag to be included. A disconnected/down interface can still be exported if the OS enumerates it and it passes filtering.

Unknown DHCP state and absent IP addresses can be omitted from JSON. Missing dhcpEnabled does not mean DHCP is disabled.

The current schema collects all qualifying wired interfaces, but only the first qualifying wireless interface in osNetwork.wireless. Platform adapter names and the count can include multiple wireless interfaces.

2. How lspci is used
GetPlatformAdapters starts from OS interfaces, not PCI devices.

On Linux, getAdapterDisplayName:

* Takes an already-discovered OS interface.
* Reads its /sys/class/net/<interface>/device symlink.
* Extracts the corresponding device address.
* Runs a targeted lspci lookup.
* Uses the result as its display name.

If display-name enrichment is unavailable, the interface name is used.

There is no full PCI scan that adds wireless controllers lacking OS interfaces.

On Windows, the collector similarly enriches existing interface names using Win32_NetworkAdapter, matched by NetConnectionID or Name. It does not independently inventory every PnP network controller.

3. Why lspci and sync can differ

The two mechanisms answer different questions:

| Mechanism | Question answered |
|-----------|-------------------|
| lspci | Is a controller/function visible on the PCI bus? |
| OS interface enumeration | Has the OS exposed a network interface? |
| rpc-go osNetwork | Which OS interfaces passed collection and classification? |
| rpc-go platformAdapters | What display names correspond to those qualifying OS interfaces? |
| rpc-go meNetwork | What network information does AMT independently report? |

PCI enumeration does not require the Wi-Fi driver to complete initialization successfully. A controller can remain visible in lspci while no OS interface exists.

Also, these lspci fields have different meanings:

* Kernel modules: iwlwifi identifies a potentially applicable module.
* Kernel driver in use: iwlwifi indicates the reported bound driver.

The presence of the module line alone is not evidence of successful device initialization.

4. Validation: Alder Lake NUC
Device: 154 nuc, Ubuntu 22.04.5 LTS, kernel 6.8.0-94-generic.

Observed:

* PCI controller: Alder Lake-P PCH CNVi WiFi at 00:14.3.
* Kernel driver in use: iwlwifi.
* OS interface: wlo1.
* The interface’s parent PCI device is 0000:00:14.3.
* OS MAC address matches the synced wireless MAC.
* WLAN is not soft- or hard-blocked.

Sync reports:

* osNetwork.wireless.name: wlo1.
* platformAdapters.wireless: Alder Lake-P CNVi WiFi display name.
* ethernetAdapterCount: 2, representing one Ethernet and one wireless interface.

Conclusion: Hardware-to-interface matching and wireless sync collection work on this system.

5. Validation: Meteor Lake NUC
Device: 217 nuc, Ubuntu 24.04.2 LTS, kernel 6.11.0-17-generic.

Observed:

* PCI controller: Meteor Lake PCH CNVi WiFi [8086:7e40] at 00:14.3.
* lspci lists Kernel modules: iwlwifi, but no Kernel driver in use.
* OS interfaces are only lo, enp86s0, and docker0.
* No wireless interface exists in /sys/class/net.
* rfkill lists Bluetooth only; it does not show a WLAN entry.

The kernel log explicitly reports:
iwlwifi 0000:00:14.3: probe with driver iwlwifi failed with error -110
Error -110 is ETIMEDOUT. The driver attempted initialization, emitted reset/register diagnostics, and failed its probe.

The evidence supports this sequence:

PCI controller visible → driver initialization timeout → no OS wireless interface → no wireless entry in OS-derived sync fields.

Sync therefore reports:

* Only enp86s0 in osNetwork.wired.
* Only the I226-LM Ethernet display name in platformAdapters.wired.
* No OS/platform wireless entry.
* ethernetAdapterCount: 1.
This matches the current collection policy.

What remains unknown
The timeout identifies the immediate failure, but not its underlying cause. The logs do not establish whether the cause is device power/reset state, kernel/driver compatibility, BIOS configuration, firmware compatibility, or hardware.

There is no explicit missing Wi-Fi firmware-file error in the supplied logs. An available firmware-package update is a troubleshooting opportunity, not proof of causation.

The Bluetooth firmware messages and subsequent LMS/AppArmor denials do not explain the earlier Wi-Fi driver-probe failure.

6. Why ME wireless information is still present
The Meteor Lake payload includes meNetwork.wireless, including a MAC address and a down link state.

This information is collected independently through AMT/HECI and mapped by buildSyncMENetwork.

Therefore, these observations are compatible:

* PCI reports a wireless controller.
* AMT reports wireless information.
* Linux fails to initialize the controller.
* Linux exposes no wireless network interface.

AMT wireless information must not be interpreted as proof that the OS has a usable or configurable wireless interface.

7. Separate observation: meaning of linkStatus
On the Alder Lake NUC, wlo1 had the administrative UP flag but also reported NO-CARRIER and operational state DOWN.

rpc-go exported linkStatus: "up" because linkStatusFromFlags checks the up flag only.

Thus, the current field indicates administrative interface state, not confirmed carrier, Wi-Fi association, or Internet connectivity.

This is separate from the Meteor Lake missing-interface case and should be documented or evaluated independently if consumers expect operational link status.

8. Conclusion and recommended policy
No production code change is required to address OS wireless omission on the affected Meteor Lake NUC. The missing entry reflects the absence of an OS wireless interface following a driver-probe timeout.

Recommended policy:

* Keep osNetwork limited to OS-reported interfaces.
* Keep AMT-reported state separate in meNetwork.
* Explicitly document that current platformAdapters and adapter counts are OS-interface-derived, not complete physical inventory.
* If hardware presence must be reported regardless of driver state, treat PCI/PnP inventory as a separate enhancement with distinct semantics. Do not fabricate OS interface names, addresses, DHCP state, or connectivity.
* Add regression coverage for “PCI-visible wireless controller with no OS interface” if formalizing this policy.
* Track administrative-versus-operational linkStatus semantics separately.