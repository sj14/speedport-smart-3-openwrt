# Telekom Speedport Smart 3 – OpenWrt port

The goal is to upstream support for the Arcadyan-built Speedport Smart 3
in OpenWrt. The first milestone is **a reproducible TFTP boot of a custom
OpenWrt initramfs without replacing the Telekom firmware**.

Status as of 2026-12-22: research and vendor SDK analysis only. No hardware
tests in this project yet, no tested image and no installation instructions.
The [OpenWrt device page](https://openwrt.org/inbox/toh/t-com/telekom/speedport_smart_3)
lists the router as unsupported.

## What we know

| Source | Findings |
|---|---|
| OEM boot log and environment on the OpenWrt wiki | Interruptible U-Boot, initialized switch, `net_ram` script, legacy uImage and two firmware banks on UBI |
| [ArrØw: Taking Apart A Telekom Router](https://media.ccc.de/v/dhcp26-126-taking-apart-a-telekom-router) ([video and transcript](https://www.youtube.com/watch?v=KcL5m-w5GmM)) | Interactive UART console and a custom kernel running on a Smart 3. The kernel had already been written to flash. |
| Local GPL archive | Intel UGW 8.1.1 with OpenWrt, Linux 4.9.109 and U-Boot patches. Generic GRX550 profile; no clearly identified Smart 3 DTS. |
| Still unverified | TFTP transfer and custom initramfs boot on our unit, memory layout and behavior after a cold restart |

The sources cover different versions. The archive is labeled `R5.0.001.2`.
The wiki boot log shows firmware `010137.5.1.001.0` (2023-05-15) and
bootloader `1.30.001.0000` (2018-10-26). According to the wiki, the OEM
firmware is based on OpenWrt 17.01.3. The SDK defaults do not always match
the shipping bootloader: the SDK sets a five-second boot delay, while the
device in the log allows two seconds.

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

## First RAM boot: test plan

### 1. Connect the serial console and network

J15 is above the blue Link port. An arrow marks pin 1. With the router
powered off, connect a **3.3 V TTL** adapter as shown below. Use the
router's own power supply. Pins 2 and 4 suffice for passive logging;
pin 3 is needed to interrupt autoboot.

| J15 | Router | USB-to-UART adapter |
|---|---|---|
| 1 | VCC | Leave disconnected |
| 2 | TX | RX |
| 3 | RX | TX |
| 4 | GND | GND |

Connect the host directly to a LAN port. The OEM environment assigns
`192.168.2.1` to the router and expects the TFTP server at `192.168.2.2`.
Configure the host as `192.168.2.2/24`. Which ports work in U-Boot is
still unknown.

Open the serial terminal at **115200 baud, 8N1**, without flow control:

```sh
picocom -b 115200 /dev/ttyUSB0
```

Power on the router, capture the boot log and press a key within two
seconds of `Hit any key to stop autoboot`. Start with read-only queries:

```text
version
help
bdinfo
printenv
help tftp
help bootm
```

Compare the bootloader version, RAM ranges, active bank and network
commands with the wiki. Redact MAC addresses, serial numbers and any
credentials before publishing logs.

### 2. Understand the OEM boot sequence

Relevant excerpt from the **shipping device** documented on the wiki:

```text
bootcmd=run flash_flash
bootdelay=2
bootfile="uImage"
loadaddr=0x80800000
tftppath=
ipaddr=192.168.2.1
serverip=192.168.2.2
console=ttyLTQ0
ramargs=setenv bootargs root=/dev/ram rw
run_bootcore=ubi read 0xA0400000 ${bootcore_vol} ; secboot load_os 0x8E000000 0xA0400000 0x200000
net_ram=run run_bootcore;tftp ${loadaddr} ${tftppath}${bootfile}; run ramargs addip addmisc; bootm
```

`run net_ram` is the intended entry point, **not a tested recipe**.
It still loads the bootcore firmware from OEM flash. `secboot load_os`
applies to the bootcore here. The Linux boot log shows a checksum check;
it does not establish whether the bootloader enforces kernel signatures.

U-Boot attaches `system_sw` and reads the OEM kernel into `0x80800000`
**before** the countdown. The semicolon-separated commands in `net_ram`
do not explicitly check whether TFTP succeeded. A failed transfer could
leave `bootm` looking at a different image than intended. Verify each step
individually on the first attempt.

### 3. Check memory layout and image format

| Parameter | Observation |
|---|---|
| OEM image | Legacy uImage, MIPS Linux, LZMA, 2,625,472 bytes of compressed payload |
| Compressed image address | `0x80800000` |
| OEM kernel load address and entry point | Both `0xa0020000` |
| Bootcore | Read buffer `0xA0400000`, destination `0x8E000000` according to the environment |
| RAM | Wiki: 512 MiB; U-Boot: 224 MiB; OEM `addmisc`: `mem=1024M@512M`; SDK: `mem=480M@512M` |

Under conventional MIPS KSEG mapping, the physical start addresses of
the compressed image and decompressed kernel are only `0x7e0000`
(7.875 MiB) apart. This is **not a verified image size limit**. Before
booting, check the actual GRX550 address mapping, reserved regions,
U-Boot relocation, bootcore and decompressor memory use, and the size of
the decompressed kernel including the initramfs. Do not assume the OEM
addresses are suitable for Linux 6.18.

`addmisc` also passes `console=ttyLTQ0,115200`, `init=/etc/preinit`,
`panic=1`, `mtdparts` and other vendor parameters. Check the new kernel's
console driver, device tree memory description and initramfs startup
before choosing boot arguments.

### 4. Test and verify

1. Build a minimal initramfs with a board-specific DTS, serial console,
   early kernel messages and BusyBox. Disable the NAND controller in the
   first test kernel so Linux cannot write to the internal NAND.
2. Verify the image header, addresses and size on the host. Test TFTP
   with a small known file in a confirmed free RAM region. Record which
   LAN port works.
3. Account for the OEM bootcore startup. Transfer the custom image,
   verify its size and checksum, then boot with temporary arguments.
   Do not save environment changes.
4. Record the kernel version, `/proc/cmdline`, `/proc/iomem`, detected
   CPUs and initramfs shell output. Cold-start the router without
   interrupting autoboot and confirm the original OEM bank boots normally.

`net_ram` contains no explicit flash writes, but that does not guarantee
a write-free boot. `ubi_init` can persist bank selection via `save` in
`check_image1` or `check_image3`. Avoid rerunning `ubi_init` unnecessarily.
The `update_*` and `reset_*` scripts are unrelated to RAM boot. Some
updates write **both** banks.

## Hardware

The table describes the board documented on the OpenWrt wiki.
[WikiDevi](https://wikidevi.wi-cat.ru/T-Com_Speedport_Smart_3) lists
256 MiB RAM and Micron NAND instead. It is unclear whether this reflects
different hardware revisions or inaccurate data. See also the
[board photos on Wikimedia Commons](https://commons.wikimedia.org/wiki/Category:Disassembled_Speedport_Smart_3).

| Component | Details |
|---|---|
| SoC | Intel AnyWAN GRX550 PXB4583EL2000, MIPS interAptiv, 2 cores / 4 hardware threads |
| Clock | Wiki: 2000 MHz; boot log: CPU/DDR 800/666 MHz. Verify runtime frequency. |
| RAM | HXB13H4G160AF-13KT, DDR3L, 512 MiB according to the wiki |
| NAND | Toshiba TH58NVG3S0HTA00, 1 GiB |
| Ethernet | GRX500 switch, 4× LAN + 1× Link/WAN, Gigabit |
| DSL | Intel XWAY VRX518 PSB80518VV12 |
| 2.4 GHz Wi-Fi | WAV500 PSB83514MV12, 802.11b/g/n |
| 5 GHz Wi-Fi | WAV500 PSB83524M, 802.11a/n/ac |
| DECT / telephony | COSIC PMB9643VV20 / SmartSLIC PEF42068VV12 |
| Bluetooth | CSR8811 A12, Bluetooth 4.1 |
| USB / power supply | 1× USB 2.0 / 12 V, 3 A |
| Buttons / JTAG | Pin assignments unknown |

### Shift registers and LEDs

Two daisy-chained HC594 shift registers provide 16 SSO outputs.
**Outputs 6 and 9 are not LEDs.** Verify output order and safe initial
levels before initializing the registers.

| SSO (decimal) | Chip | Function | Active level |
|---:|---|---|---|
| 0, 2, 3, 7 | U36 | Unused | – |
| 1 | U36 | Power, green | High |
| 4 | U36 | Service, white | Low |
| 5 | U36 | DECT paging, white | Low |
| 6 | U36 | USB0 VBUS enable | Low |
| 8 | U33 | DSL, white | Low |
| 9 | U33 | COSIC DECT reset | High |
| 10 | U33 | Wi-Fi, white | Low |
| 11 | U33 | Online, white | Low |
| 12 | U33 | Phone, white | Low |
| 13 | U33 | DECT/WPS, white | Low |
| 14 | U33 | Power, red | High |
| 15 | U33 | Power, white | Low |

## OEM flash layout

Based on `mtdparts` and the wiki boot log. Not verified on our unit.
Some legacy `f_*` variables contradict `mtdparts`, for example
`flash_end=0x007FFFFF`. Do not derive write addresses from them.

| MTD name | Start (bytes) | MiB |
|---|---:|---:|
| `uboot` | `0x00000000` | 2 |
| `ubootconfigA` | `0x00200000` | 1 |
| `ubootconfigB` | `0x00300000` | 1 |
| `gphyfirmware` | `0x00400000` | 1 |
| `calibration` | `0x00500000` | 2 |
| `bootcore` | `0x00700000` | 16 |
| `glbcfg` | `0x01700000` | 2 |
| `board_data` | `0x01900000` | 1 |
| `system_sw` | `0x01A00000` | 486 |
| `smarthome` | `0x20000000` | 372 |
| `smarthome_cfg` | `0x37400000` | 60 |
| `repeater_img` | `0x3B000000` | 25 |
| `bridge_img` | `0x3C900000` | 15 |
| `arc_res` | `0x3D800000` | 38 |
| `res` | `0x3FE00000` | 2 |

NAND: 4096-byte pages, 256-byte OOB, BCH-8 ECC. UBI: 256 KiB physical
eraseblocks, 253952-byte logical eraseblocks, VID header at offset 4096,
data at offset 8192. Bad blocks vary by device.

The log reports 12 UBI user volumes in `system_sw`. The environment
names eight of them. The other four still need to be identified.

| Contents | Bank A (ID) | Bank B (ID) |
|---|---|---|
| Kernel | `kernelA` (0) | `kernelB` (3) |
| Root filesystem | `rootfsA` (1) | `rootfsB` (4) |
| Firmware | `firmwareA` (2) | `firmwareB` (5) |
| Bootcore | `bootcoreA` (6) | `bootcoreB` (7) |

The example boots bank B. The UBI bootcore volumes are distinct from
the separate `bootcore` MTD partition.

## Vendor sources and preservation

The [R5.0.001.2 reference snapshot](reference/R5.0.001.2/) preserves
the SDK configurations, symbol tables, license texts and repository revisions.
Replaying the 2019 mirror's 253 patches on Linux 4.9.109 reproduced the
entire tracked kernel source tree in the MagentaCLOUD build directory.

- [Download the Smart 3 GPL archive from MagentaCLOUD](https://magentacloud.de/s/WmtW4nQLXT6FMA5)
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

### Useful paths relative to `ugw_sw/`

| Path | Contents |
|---|---|
| `README.txt`, `ugw_version` | SDK 8.1.1. Vendor instructions: run `ugw-prepare-all.sh`, enter `openwrt/`, select a profile with `./scripts/ltq_change_environment.sh switch`, then run `make` (untested). |
| `openwrt/.config` | `intel_mips/xrx500`, `GRX550_2000_OPENSRC`, SquashFS, external kernel tree. U-Boot settings around line 2556, `NET_RAM` on line 2727. |
| `openwrt/.git` | Last included commit `ded56f3d54`, dated 2018-12-18 |
| `feeds/ugw/targets/intel_mips/image/xrx500.mk` | NAND image, kernel addresses, generic open-source profile at line 29 |
| `feeds/ugw/targets/intel_mips/dts/easy550_anywan.dts` | Reference board; includes `easy550_V1_anywan.dts` |
| `feeds/ugw/bootloader/open_uboot/patches/` | Includes `101-common-platform-scripts.patch` and `503-board-grx500.patch` |
| `source/linux_grx550_gw/` | Linux 4.9.109, `.config`, `arch/mips/lantiq/grx500/`, `drivers/` |
| `source/linux_patches/`, `patches/` | Kernel and build system patches |

### Why does the extracted SDK occupy 3.8 GiB?

| Path | Disk usage | Contents |
|---|---:|---|
| `source/linux_grx550_gw/` | 1.3 GiB | Kernel tree including 2,393 object files (288 MiB), `vmlinux` and temporary linker output |
| `source/linux/` | 1.2 GiB | Second kernel tree including 369 MiB of Git data |
| `source/linux_patches/` | 18 MiB | Patches |
| `openwrt/` | 799 MiB | Includes 554 MiB of downloads and 152 MiB of Git data |
| `dl/` | 524 MiB | All files except `util-linux-2.32.tar.xz` have identical copies in `openwrt/dl/`, including GCC 6.3.0, Linux 4.9 and Boost |
| `feeds/`, `patches/` | 57 and 4.7 MiB | Packages and patches |

## Milestones

- [ ] Record the hardware revision and serial logs. Reproduce the RAM boot.
- [ ] Create a board DTS and OpenWrt device profile on the current xRX500 tree.
- [ ] Verify DSA port mapping, PHYs, MAC addresses and all five Ethernet ports.
- [ ] Bring up the shift registers, buttons and USB VBUS.
- [ ] Start with read-only NAND access. Verify ECC and UBI, back up device-specific
      data and OEM volumes, and establish recovery before the first write test.
- [ ] Test and document installation, sysupgrade and return to OEM firmware.
- [ ] Coordinate with xRX500 developers and submit the basic port upstream.
- [ ] Test VRX518 separately. Investigate WAV500 driver and firmware availability;
      the 7590's Qualcomm drivers do not apply. DECT, telephony and hardware
      offloading are outside the initial port's scope.
