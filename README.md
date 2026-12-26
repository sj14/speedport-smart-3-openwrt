# Telekom Speedport Smart 3 – OpenWrt port

This project documents the Arcadyan-built Speedport Smart 3 and tracks
work toward upstream OpenWrt support for its Intel GRX550 platform.

**Status (2026-12-23):** The [OpenWrt device page](https://openwrt.org/inbox/toh/t-com/telekom/speedport_smart_3)
lists the router as unsupported. We have analyzed the vendor SDK and
observed the stock firmware during warm and cold boots. There is no tested
OpenWrt image or installation procedure for this project yet.

## Hardware overview

| Component | Hardware reported on the OpenWrt wiki |
|---|---|
| SoC | Intel GRX550, MIPS interAptiv, 2 cores / 4 threads |
| Memory and storage | 512 MiB DDR3L, 1 GiB NAND with A/B firmware volumes |
| Ethernet | 4× Gigabit LAN, 1× Gigabit Link/WAN |
| DSL | Intel VRX518 |
| Wi-Fi | Intel WAV500, 2.4 and 5 GHz |
| Other interfaces | USB 2.0, DECT, analog telephony, Bluetooth 4.1 |
| Bootloader and console | U-Boot, 3.3 V UART on J15 |

Published RAM and NAND specifications differ. Check the board revision
before using the [hardware notes, LED wiring and flash layout](docs/hardware.md).

## Development roadmap

These are independent areas of work where possible. Progress on the Smart 3
is tracked separately from support on related xRX500 devices.

| Area | Progress and open work |
|---|---|
| Vendor sources | Reconstructed the SDK kernel source tree from the public patches. [Configurations and verification results](reference/R5.0.001.2/) |
| Board support | Confirm the board revision and memory map. Create a device tree and OpenWrt profile. |
| Boot and diagnostics | No automatic TFTP request observed on cold boot. Capture UART logs and test a temporary initramfs boot. [Measurements and test plan](docs/boot.md) |
| Ethernet | Verify PHYs, MAC addresses and DSA mapping for all five ports. |
| LEDs, buttons and USB | Check the shift register wiring, identify button inputs and test USB power control. |
| Flash and recovery | Verify NAND ECC and UBI read-only. Back up device-specific data and OEM volumes, then establish recovery before testing writes. |
| Installation and upgrades | Test installation, sysupgrade and return to stock firmware. |
| DSL | Test the VRX518 modem with the xRX500 driver changes. |
| Wi-Fi | Investigate WAV500 driver and firmware availability. The 7590's Qualcomm drivers do not apply. |
| Upstream | Coordinate with xRX500 developers and submit the basic board support for review. |

DECT, analog telephony and hardware offloading are outside the initial scope.

## Development base and upstream work

The FRITZ!Box 7590 port is the closest starting point. It shares the GRX550,
VRX518, five Gigabit Ethernet ports and reported RAM size with the Smart 3.
The bootloader (EVA instead of U-Boot), flash layout, Wi-Fi chips and board
wiring differ. Do not boot a FRITZ!Box image on the Smart 3.

- [grische's OpenWrt fork, `intel-mips-xrx500`](https://github.com/grische/openwrt/tree/intel-mips-xrx500)
  and [Linux 6.18 tree](https://github.com/grische/linux/tree/intel-mips-xrx500-v6.18).
  Record both commit IDs before the first build.
- [OpenWrt forum development thread](https://forum.openwrt.org/t/254592):
  SMP, DSA Ethernet, NAND, USB, LEDs and buttons work on the AVM boards.
  A contributor reported working VDSL2 35b on a 7590 with a VRX518 and
  additional patches. DSL remains untested on the Smart 3.
- [OpenWrt development mailing list, December 2026](https://lists.openwrt.org/pipermail/openwrt-devel/2026-December/045431.html):
  contributors are discussing `lantiq/xrx500` versus a separate `intel-mips`
  target. Check with the developers before preparing a pull request.
- ArrØw reports a Smart 3 profile in **IOPSYS IOWRT 6.1** under Intel MIPS →
  xRX500. Locate and review the profile and DTS. The talk describes LED
  issues and a boot into failsafe mode.

## Evidence and firmware versions

| Source | Findings |
|---|---|
| OEM boot log and environment on the OpenWrt wiki | Interruptible U-Boot, initialized switch, `net_ram` script, legacy uImage and two firmware banks on UBI |
| [ArrØw: Taking Apart A Telekom Router](https://media.ccc.de/v/dhcp26-126-taking-apart-a-telekom-router) ([video and transcript](https://www.youtube.com/watch?v=KcL5m-w5GmM)) | Interactive UART console and a custom kernel running on a Smart 3. The kernel had already been written to flash. |
| Local GPL archive | Intel UGW 8.1.1 with OpenWrt, Linux 4.9.109 and U-Boot patches. Generic GRX550 profile; no clearly identified Smart 3 DTS. |

The sources cover different versions. The archive is labeled `R5.0.001.2`.
The wiki boot log shows firmware `010137.5.1.001.0` (2023-05-15) and
bootloader `1.30.001.0000` (2018-10-26). According to the wiki, the OEM
firmware is based on OpenWrt 17.01.3. The SDK defaults do not always match
the shipping bootloader: the SDK sets a five-second boot delay, while the
device in the log allows two seconds.

## Vendor sources and preservation

The [R5.0.001.2 reference snapshot](reference/R5.0.001.2/) preserves
the SDK configurations, symbol tables, license texts and repository revisions.
Replaying the 2019 mirror's 253 patches on Linux 4.9.109 reproduced the
entire tracked kernel source tree in the MagentaCLOUD build directory.

- [Download the Smart 3 GPL archive from MagentaCLOUD](https://magentacloud.de/s/WmtW4nQLXT6FMA5)
- [Internet Archive mirror of the Smart 3 GPL archive](https://archive.org/details/smart-3-r-5.0.001.2-open-source-gpl.tar)
- [ArrØw's post about the release on chaos.social](https://chaos.social/@heyaitsarrow/117787390603032421)

SHA-256 of the original local download (approximately 1.9 GiB):

```text
476b4b028752495f0349da9da1265c066c4f2e5faadac2b6fc22abe7011c754c  Smart3_R5.0.001.2_Open_Source_GPL.tar.gz
```

This hash identifies the copy examined here. It is not a vendor-provided
checksum. Keep a separate, unmodified backup of the archive and record
the retrieval date. The
[older GitLab mirror](https://gitlab.com/gplmirror/telekom-speedport-smart-3)
from 2019 also contains `Arc_OpenSource_ReadMe.txt`. The archives differ
in package versions, configuration and build artifacts despite sharing the
same kernel sources.

The SDK is a reference for hardware and image formats. We have not verified
that it can reproduce the complete Telekom firmware. `openwrt/LICENSE`
contains GPLv2, but does not establish the license of every archive entry.
Before redistributing the sources, review component licenses, copyright
notices, binaries, nested archives and Git metadata.
