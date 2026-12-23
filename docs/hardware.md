# Speedport Smart 3 hardware

[Project overview](../README.md) · [OpenWrt device page](https://openwrt.org/inbox/toh/t-com/telekom/speedport_smart_3) · [UART pinout](boot.md#1-connect-the-serial-console-and-network)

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
