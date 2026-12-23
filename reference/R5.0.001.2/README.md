# Intel UGW 8.1.1 – Smart 3 R5.0.001.2 reference

Source: [MagentaCLOUD archive and SHA-256](../../README.md#vendor-sources-and-preservation).
These files describe the published SDK, not necessarily a retail firmware
build. They are reference material, not configuration defaults for a modern port.

## Files and licensing

The following files are byte-for-byte copies. Paths are relative to `ugw_sw/`.

| Snapshot | Original path |
|---|---|
| `openwrt.config` | `openwrt/.config` |
| `active_config` | `openwrt/active_config` |
| `device-profile.config` | `config/opensource/GRX500_MR_CPE_OPENSRC/.config` |
| `kernel.config` | `source/linux_grx550_gw/.config` |
| `System.map` | `source/linux_grx550_gw/System.map` |
| `Module.symvers` | `source/linux_grx550_gw/Module.symvers` |
| [LICENSE.OpenWrt](LICENSE.OpenWrt) | `openwrt/LICENSE` |
| [COPYING.Linux](COPYING.Linux) | `source/linux_grx550_gw/COPYING` |

The original GPLv2 texts accompany their respective source trees. Linux
includes its own licensing notice. No separate license was identified for
the vendor profile or generated metadata. These copies retain their original
terms; the license texts do not relicense the entire SDK or this repository.

Run `sha256sum -c SHA256SUMS` in this directory to verify the copies and
the two generated status reports. `System.map` and `Module.symvers` are
specific to this build, not the current OpenWrt kernel.

## Kernel reconstruction (2026-12-23)

**No additional vendor edits were found in the tracked kernel sources.**
The [GitLab mirror at e4849803](https://gitlab.com/gplmirror/telekom-speedport-smart-3/-/tree/e48498032f252971f943bd752e461615ebaa0f15/ugw_sw)
contains the required base archive and complete patch series.

1. Extracted `dl/linux-4.9.109.tar.xz` from the mirror (Git blob
   `a4aaa4c64f791b4619a12b511b862cd1cd41b23f`). Indexing the extracted
   files with `git add -A` produced tree `9642f7bf3c3c133448bcb62c9c125124d1a40a8e`,
   identical to the SDK's initial Linux commit `7ef5ed8`.
2. Compared all 255 entries in `source/linux_patches/` against the mirror's
   Git blob IDs. All matched, including `series` and `linux_version`.
3. Applied all 253 patches in `series` order to a temporary Git index using
   `git apply --cached --whitespace=nowarn`. `git write-tree` returned
   `98ed5c899341141a696745da5cf1bfa6292be62b`, identical to both SDK Linux
   repositories at `HEAD`. No extra patch was needed.
4. Independently hashed all 56,735 tracked working-tree entries in
   `source/linux_grx550_gw/`, including symlink targets. Every blob matched.
   The untracked `arch/mips/boot/compressed/{ashldi3,bswapsi}.c` files are
   exact copies of `arch/mips/lib/` sources made by the compression Makefile.
   `user_headers/` contains exported headers and build metadata.
5. `CONFIG_IKCONFIG=m`: the compressed `kernel/config_data.gz` payload
   occurs in `kernel/configs.ko` and decompresses to `kernel.config` exactly.
   The configuration is not embedded directly in `vmlinux`.

This verifies the tracked sources and the configuration in the SDK module.
It does not establish a bit-for-bit binary rebuild or a match to the kernel
installed on a particular router.

## Embedded Git repositories

| Path | HEAD |
|---|---|
| `source/linux`, `source/linux_grx550_gw` | `8ae22150ff57672d21e01cea6f2d4cc7aa8c0ee0` |
| `openwrt` | `ded56f3d54a815f1fd2d5396e6949ac481f616ed` |
| `feeds/packages` | `a069e2f68787f43827ee241e493c7838c40968ee` |
| `feeds/luci` | `5758bd92a67e43a73894d185557d37e270087a04` |
| `openwrt/feeds/routing` | `2f5c10f9176be90d0ea3f3d1db47222ae19477fd` |
| `openwrt/feeds/telephony` | `4a189f3e21227bc7383cccda6b621ee3f2e61c98` |
| `openwrt/feeds/management` | `39ca24d5a4362890d927bf254302905924b2da8a` |

`openwrt.status` and `packages.status` record `git status --porcelain -uall`
for `openwrt/` and `feeds/packages/`. They list changes relative to the
embedded commits, not the GitLab mirror, and do not contain the diffs.
Keep the original archive to preserve those changes and ignored build files.

Compared to the mirror, the MagentaCLOUD archive adds prepared kernel
trees, build outputs, LuCI and the expanded OpenWrt configuration. Of 76
changed shared paths, 71 are under `openwrt/package/`. The device profile
adds USB networking options including CDC Ethernet, iPhone tethering and
RNDIS. The UGW feed and Linux patch series match the mirror.

## Useful paths relative to `ugw_sw/`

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

## Why does the extracted SDK occupy 3.8 GiB?

| Path | Disk usage | Contents |
|---|---:|---|
| `source/linux_grx550_gw/` | 1.3 GiB | Kernel tree including 2,393 object files (288 MiB), `vmlinux` and temporary linker output |
| `source/linux/` | 1.2 GiB | Second kernel tree including 369 MiB of Git data |
| `source/linux_patches/` | 18 MiB | Patches |
| `openwrt/` | 799 MiB | Includes 554 MiB of downloads and 152 MiB of Git data |
| `dl/` | 524 MiB | All files except `util-linux-2.32.tar.xz` have identical copies in `openwrt/dl/`, including GCC 6.3.0, Linux 4.9 and Boost |
| `feeds/`, `patches/` | 57 and 4.7 MiB | Packages and patches |
