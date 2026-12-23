# Speedport Smart 3 boot notes

[Project overview](../README.md) · [OEM boot log and environment](https://openwrt.org/inbox/toh/t-com/telekom/speedport_smart_3)

The stock boot observations below are from our own network captures. The
UART settings and U-Boot commands come from the wiki. The initramfs test
plan has not yet been verified on our unit.

## Does a normal cold boot trigger TFTP?

On 2026-12-23 we captured Ethernet traffic for four minutes through a
FRITZ!Box running OpenWrt as a bridged access point. The laptop was
connected to the FRITZ!Box by Ethernet. During one power cycle, we saw no TFTP
requests, no ARP requests for the SDK's TFTP server (`192.168.2.2`) and
no DHCP requests from the Speedport's known LAN MAC.

The gap between frames from that MAC was 92.7 seconds, including time
without power. The first frame back was an ARP reply from the configured
OEM address (`192.168.0.1`). During a separate warm reboot, the laptop used Wi-Fi via the same
access point. Ping replies stopped for about 79 seconds. Neither measurement isolates U-Boot time.

This is consistent with `bootcmd=run flash_flash`. A passive capture behind
a bridge cannot rule out a bootloader that waits for incoming requests.
Checking `net_ram` over UART would help distinguish the configured boot
path from the commands actually available on this unit.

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
