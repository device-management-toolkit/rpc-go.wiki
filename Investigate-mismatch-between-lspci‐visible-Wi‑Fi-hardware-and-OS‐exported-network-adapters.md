Summary:

rpc-go sync exports OS-enumerated network interfaces; it does not independently inventory PCI/PnP hardware. On the affected Meteor Lake NUC, Wi-Fi is visible in lspci, but Linux exposes no wireless interface because the iwlwifi probe timed out (-110 / ETIMEDOUT). Therefore Wi-Fi is absent from osNetwork and platformAdapters. AMT-reported wireless data, when available, is collected separately in meNetwork.

How adapter collection works:

* osNetwork is built from OS interfaces, filtering loopback, virtual, and unclassified interfaces.
* platformAdapters uses those same interfaces; on Linux, lspci only enriches the display name of an already-discovered interface.
* ethernetAdapterCount counts qualifying OS interfaces, including wired and wireless.
* A PCI-visible controller without an OS interface is not included in these fields.

Validation:

* Alder Lake / AX201: iwlwifi is bound, wlo1 exists, and Wi-Fi appears in sync.
* Meteor Lake / affected NUC: iwlwifi probe timed out; no wireless OS interface exists, and sync reports wired only.
* Two additional NUCs: Tiger Lake / AX201 and another Meteor Lake system expose wlo1, and both sync Wi-Fi successfully. The latter uses the same reported kernel version as the affected NUC, so the issue is not universal to that platform or kernel.

Conclusion:

No code change is needed for OS-interface sync: the affected system has no OS Wi-Fi interface to export. Current platformAdapters is not a complete hardware inventory; reporting PCI-only controllers would be a separate enhancement. linkStatus reflects the interface’s administrative UP flag, not confirmed Wi-Fi connection.