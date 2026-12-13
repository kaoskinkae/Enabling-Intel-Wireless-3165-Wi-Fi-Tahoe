# Intel Wireless 3165 on macOS Tahoe 26.4 and 26.5 beta 2

> **Original work and credits**
>
> **Dortania** developed [OpenCore Legacy Patcher](https://github.com/dortania/OpenCore-Legacy-Patcher). **lzhoang2801** created the experimental Tahoe fork. **[kgp](https://github.com/kgp-macPro/OCLP-lzhoang2801-amfipassbeta)** preserved and maintained the fork, integrated AMFIPass and documented the tests. **laobamac_yyds** contributed the amfipassbeta PatcherSupportPkg. **OpenIntelWireless** develops [itlwm](https://github.com/OpenIntelWireless/itlwm). See [full acknowledgments](#credits) below.

[![guide · Tahoe](https://img.shields.io/badge/guide-Tahoe-166b72?style=flat)](https://github.com/kaoskinkae/Enabling-Intel-Wireless-3165-Wi-Fi-Tahoe/releases) [![GitHub release downloads](https://img.shields.io/github/downloads/kaoskinkae/Enabling-Intel-Wireless-3165-Wi-Fi-Tahoe/total?label=downloads&color=385878)](https://github.com/kaoskinkae/Enabling-Intel-Wireless-3165-Wi-Fi-Tahoe/releases)

This guide records my results with an experimental OCLP fork. Hardware paths and security settings vary by system. Keep a working EFI backup and an alternate network connection before testing.

## Upstream releases · 2026-12-13

The archived EFI is unchanged. Review these component versions individually before testing on a separate bootable copy.

| Kext | KGP EFI 1.1.5 | Newer stable release | Published |
| --- | --- | --- | --- |
| AppleALC | 1.9.7 | [1.9.8 · acidanthera](https://github.com/acidanthera/AppleALC/releases/tag/1.9.8) | 2026-09-27 |
| WhateverGreen | 1.7.0 | [1.7.1 · acidanthera](https://github.com/acidanthera/WhateverGreen/releases/tag/1.7.1) | 2026-09-27 |
| VirtualSMC | 1.3.7 | [1.3.8 · acidanthera](https://github.com/acidanthera/VirtualSMC/releases/tag/1.3.8) | 2026-09-27 |
| IntelLucy | 1.1.5 | [v.1.1.6 · Mieze](https://github.com/Mieze/IntelLucy/releases/tag/v.1.1.6) | 2026-05-02 |

VirtualSMC includes SMCProcessor and SMCSuperIO. Compare those plugins together. The archive reports higher versions than the stable release pages for **CryptexFixup** (1.0.6 vs 1.0.5), **RTCMemoryFixup** (1.0.8 vs 1.0.7) and **IntelBluetoothFirmware / IntelBTPatcher** (2.5.0 vs 2.4.0). Check the build origin before changing them.

[Verified package names, authors and checksums](https://github.com/kaoskinkae/kaoskinkae/blob/main/KEXTS.md)

## Test system

| Component | Configuration |
| --- | --- |
| Platform | HP Pavilion 2B47, Intel Core i5-6400 (Skylake), Intel HD Graphics 530 |
| Boot | OpenCore 1.0.7, iMac17,1 |
| Wireless | Intel Wireless 3165 / BCM_4350C2 |
| Storage | Tahoe SSD, 250 GB SomnAmbulist NVMe for Tahoe beta, 480 GB Netac NVMe for Windows 11 25H2, 1 TB SATA HDD |

<img width="881" height="629" alt="Screenshot" src="https://github.com/user-attachments/assets/ac58604a-8d15-4fbd-9705-4cd6f9abac03" />
<img width="844" height="677" alt="Screenshot" src="https://github.com/user-attachments/assets/84369d92-6731-4286-a504-bf9e3b70c420" />
<img width="514" height="298" alt="Screenshot" src="https://github.com/user-attachments/assets/b73ce781-9715-4633-a0b7-c6c1920fbbb0" />

- https://github.com/kgp-macPro/OCLP-lzhoang2801-amfipassbeta

## Reported results

The original tests used lzhoang2801's experimental OCLP 3.0.0 Nightly fork. It is independent of Dortania's official releases.

| Feature | Result on this system |
| --- | --- |
| AppleHDA audio and Wi-Fi | Working |
| AirDrop | Sending and receiving |
| AirPlay and Screen Mirroring | Working |
| Handoff | Working with Mail, Notes and Safari |
| Sidecar | Unavailable |

## Credits

- Dortania OCLP Team (development)

- lzhoang2801 (original Tahoe fork)

- kgp (preservation, maintenance, AMFIPass integration, AppleHDA restoration, testing and documentation)

- laobamac_yyds (amfipassbeta PatcherSupportPkg)

- InsanelyMac community

- tonymacx86 community (mirror thread)

------------------------------------
 
## Experimental configuration

> These settings reduce macOS protections. They document the original test environment. Check the exact fork and build before changing any security setting.

1. For OCLP 3.0.0 Nightly (amfipassbeta variant) enable AMFIPass.kext and use boot argument **"-amfipassbeta"**
    For OCLP 3.0.0 Nightly enable or disable AMFIPass.kext but always use boot argument "amfi=0x80".

2. Securebootmodel = disabled

<img width="449" height="74" alt="Screenshot" src="https://github.com/user-attachments/assets/aa83d592-f3a6-4d8f-a286-66ea6ad24ef1" />

3. csr-active-config = 03080000

<img width="855" height="142" alt="Screenshot" src="https://github.com/user-attachments/assets/0b708590-798d-4204-b8d7-520688493d1d" />

4. AppleVTD disabled, i.e. DisableIOMapper=true

<img width="190" height="30" alt="Screenshot" src="https://github.com/user-attachments/assets/0e647006-c04d-4ab2-b89a-c13090527c77" />

5. Same com.apple.iokit.IOSkywalkFamily replacement like under Sequoia

 <img width="1118" height="98" alt="Screenshot" src="https://github.com/user-attachments/assets/0e69d9f6-4d14-4dd8-9d9f-ce7ea2a6367d" />

 <img width="1184" height="133" alt="Screenshot" src="https://github.com/user-attachments/assets/034a9b6a-81ca-49a6-b92f-570e186487a4" />

 <img width="1185" height="197" alt="Screenshot" src="https://github.com/user-attachments/assets/05607768-c9b4-48fa-880e-f69a0085c1dd" />
 

## Kernel version ranges

| macOS | MinKernel | MaxKernel |
| --- | --- | --- |
| 11 Big Sur | 20.0.0 | 20.99.99 |
| 12 Monterey | 21.0.0 | 21.99.99 |
| 13 Ventura | 22.0.0 | 22.99.99 |
| 14 Sonoma | 23.0.0 | 23.99.99 |
| 15 Sequoia | 24.0.0 | 24.99.99 |
| 26 Tahoe | 25.0.0 | 25.99.99 |

## Resources

- https://github.com/openintelwireless/itlwm/releases

- https://github.com/dortania/OpenCore-Legacy-Patcher/tree/main/payloads/Kexts/Wifi

- https://github.com/kaoskinkae/AMFIPass

## Choose the matching EFI example

The [EFI-KGP-public-v1.1.5.zip (v1.1.5)](https://github.com/kaoskinkae/Enabling-Intel-Wireless-3165-Wi-Fi-Tahoe/releases/tag/v1.1.5) archive lists three examples. Compare the Intel folder with your own EFI before adapting individual entries.

- `EFI-KGP-public-v.1.1.5-OCLP-Intel` for this Intel example
- `EFI-KGP-public-v.1.1.5-OCLP-Broadcom` for Broadcom
- `EFI-KGP-public-v.1.1.5-BCMC` for the separate BCMC configuration

## Match the ACPI and PCI paths

> **Check the standalone SSDT before loading it.** It expects `\_SB.PCI0.RP05.PXSX`, sets its status to zero and creates `ARPT` at address zero. Its property method calls an external five-argument `DTGP` method. Verify that method exists and check for duplicate status definitions. This table has no Darwin guard, so consider other operating systems loaded by the same bootloader. The full EFI archive also contains X299-specific tables. Do not copy the full folder onto the Pavilion.
In this setup, it is important to clearly distinguish between the roles of DeviceProperties and the SSDT.
The actual “conversion” to a Broadcom-compatible device is performed via DeviceProperties (Broadcom spoofing). This is the key mechanism that allows macOS to properly attach and initialize the Wi-Fi stack.
The SSDT serves a different purpose. It injects an **ARPT** device at the correct ACPI path of the Wi-Fi controller and provides macOS-specific properties via **_DSM** (such as built-in, AAPL,slot-name, device_type, model, and name). This ensures that the device is properly represented within ACPI and IORegistry.
In summary:

- DeviceProperties → performs the Broadcom spoofing (functional requirement)

- SSDT → injects *ARPT* and ensures proper integration and representation (structural requirement)
Both components are required for a clean and working setup.

Example ACPI table — [SSDT-PCI0-RP05-ARPT.aml.zip (v.1.0)](https://github.com/kaoskinkae/Enabling-Intel-Wireless-3165-Wi-Fi-Tahoe/releases/tag/v.1.0)

It is also important to note:

- The ACPI path is not universal and must be adapted to the individual system (IOREGExplorer)

<img width="724" height="375" alt="Screenshot" src="https://github.com/user-attachments/assets/9d49e422-8c8b-40dd-9532-8302e1f9e846" />

- The PCI DeviceProperties path is also not universal and must match the actual hardware layout (Hackintool/PCI)
If either path is incorrect, the setup will not work as expected.

<img width="225" height="80" alt="Screenshot" src="https://github.com/user-attachments/assets/cfc9344f-50ee-4c6d-a8b6-0daa92371f0f" />

Special thanks to **Kgo** and **InsanelyMac**.

[Verify the ZIP checksum](https://github.com/kaoskinkae/kaoskinkae/blob/main/CHECKSUMS.md#enabling-intel-wireless-3165-wi-fi-tahoe) · [Creator directory](https://github.com/kaoskinkae/kaoskinkae/blob/main/CREDITS.md)

[![GitHub · kaoskinkae | YouTube · Hackintosh España — More than a club...](https://raw.githubusercontent.com/kaoskinkae/kaoskinkae/main/assets/signature.svg)](https://www.youtube.com/channel/UC9ZWGmlQehkUruNIhNRYwBw)
