# U-Boot for SNR-CPE-ME2-SFP (MT7621)

[Русский README](README.ru.md)

Fork of [ec-/u-boot-mt7621](https://github.com/ec-/u-boot-mt7621) with board support
for the **SNR-CPE-ME2-SFP** router (MT7621, 256 MB RAM, 16 MB stock /
32 MB upgraded SPI NOR) running KeeneticOS, plus an extended HTTP recovery.

## Board support

- Flash layout matched to Keenetic partitions:
  - `U-Boot`    0x000000–0x030000
  - `U-Config`  0x030000–0x040000 (U-Boot environment)
  - `RF-EEPROM` 0x040000–0x050000 (factory calibration — handle with care!)
  - `Firmware`  0x050000–0x1E70000 (Kernel + RootFS)
  - `Config_1`  0x1E70000–0x1FF0000
  - `Dump`      0x1FF0000–0x2000000
- MT7530 VLAN matrix forced to `WLLLL` (WAN on P0), as stock — without it the
  switch does not pass CPU<->port frames and the network in U-Boot is dead.
- XHCI PLL is always initialized (`config_usb_mtk_xhci`): the vendor KeeneticOS
  kernel panics with "clocks are not stable" otherwise. The U-Boot USB stack
  itself stays disabled.
- 32 MB flash support enabled for MT7621 (upstream limited it to RT3052 MP2).
- Board profile: `profiles/snr_cpe_me2_sfp_config`.

## Flash layout variants

Two layouts are supported, selected by the board profile:

| Profile | Flash | Layout |
|---|---|---|
| `profiles/snr_cpe_me2_sfp_config` | 32 MB | Keenetic: U-Boot / U-Config / RF-EEPROM / Firmware / Config_1 / Dump |
| `profiles/snr_cpe_me2_sfp_16m_config` | 16 MB | Stock SNR: u-boot / config / factory / firmware |

On the 16 MB build the Config_1/Dump upload forms and download links are absent
and the full-flash size is 16777216 bytes. The 16 MB web UI lives in
`httpd/vendors/snr16/` and is selected with `make HTTPD_VENDOR=snr16`.

## Extended HTTP recovery

The web recovery (http://192.168.1.1, static IP, no DHCP) additionally provides:

- **Backup / download** of every partition and the full 32 MB flash dump:
  `/dump/uboot`, `/dump/uconfig`, `/dump/eeprom`, `/dump/firmware`,
  `/dump/config1`, `/dump/dump`, `/dump/fullflash`
- **Writing** U-Config and a **full flash dump** (exactly 33554432 bytes) via web,
  in addition to the stock U-Boot / Firmware / Config / Dump / RF-EEPROM /
  InitRAMFS uploads.
- Russian UI.

**WARNING**: writing U-Boot or a full flash dump over the web can brick the
device. Keep a UART adapter ready.

## Build

```
export PATH=/path/to/mips-2021.02/bin:$PATH   # Bootlin musl toolchain
cp profiles/snr_cpe_me2_sfp_config uboot-5.x.x.x/.config   # or snr_cpe_me2_sfp_16m_config
cd uboot-5.x.x.x
make oldconfig
make            # add HTTPD_VENDOR=snr16 for the 16MB build
```

Note: the build breaks if the source path contains spaces — build from a
space-free path.

Result: `uboot-5.x.x.x/uboot.bin` (must fit into 0x30000 = 192 KB).

## Recovery usage

1. Set a static IP on your PC, e.g. 192.168.1.2/24 (the bootloader has no DHCP).
2. Enter recovery, open http://192.168.1.1.
3. BACKUP section: download any partition or the full flash dump as `.bin`.

## License

Same as upstream (GPL-2.0, see COPYING).
