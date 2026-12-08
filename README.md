# U-Boot для SNR-CPE-ME2-SFP (MT7621)

Форк [ec-/u-boot-mt7621](https://github.com/ec-/u-boot-mt7621) с поддержкой роутера
**SNR-CPE-ME2-SFP** (MT7621, 256 МБ RAM, штатная флеш 16 МБ / апгрейд 32 МБ SPI NOR)
под KeeneticOS и расширенным HTTP recovery.

## Поддержка платы

- Разметка флеша под разделы Keenetic (вариант 32 МБ):
  - `U-Boot`    0x000000–0x030000
  - `U-Config`  0x030000–0x040000 (окружение U-Boot)
  - `RF-EEPROM` 0x040000–0x050000 (заводская калибровка — осторожно!)
  - `Firmware`  0x050000–0x1E70000 (Kernel + RootFS)
  - `Config_1`  0x1E70000–0x1FF0000
  - `Dump`      0x1FF0000–0x2000000
- VLAN-матрица MT7530 принудительно `WLLLL` (WAN на P0), как у стока — без неё
  свитч не пропускает кадры CPU↔порты и сеть в U-Boot мертва.
- XHCI PLL инициализируется всегда (`config_usb_mtk_xhci`): вендорское ядро
  KeeneticOS иначе падает с «clocks are not stable». USB-стек самого U-Boot
  при этом не собирается.
- Поддержка флеш 32 МБ на MT7621 (в апстриме было только для RT3052 MP2).

## Два варианта сборки

| Профиль | Флеш | Разметка |
|---|---|---|
| `profiles/snr_cpe_me2_sfp_config` | 32 МБ | Keenetic: U-Boot / U-Config / RF-EEPROM / Firmware / Config_1 / Dump |
| `profiles/snr_cpe_me2_sfp_16m_config` | 16 МБ | Стоковая SNR: u-boot / config / factory / firmware |

В сборке 16 МБ формы и ссылки Config_1/Dump отсутствуют, размер полного дампа —
16777216 байт. Веб-морда 16 МБ лежит в `httpd/vendors/snr16/` и выбирается
параметром `make HTTPD_VENDOR=snr16`.

## Расширенное HTTP recovery

Веб-интерфейс recovery (http://192.168.1.1, статический IP, DHCP нет) дополнительно даёт:

- **Резервное копирование / скачивание** каждого раздела и полного дампа флеша:
  `/dump/uboot`, `/dump/uconfig`, `/dump/eeprom`, `/dump/firmware`,
  `/dump/config1`, `/dump/dump`, `/dump/fullflash`
- **Запись** U-Config и **полного дампа флеша** (ровно 33554432 байта для 32 МБ)
  через веб, в дополнение к штатным загрузкам U-Boot / Firmware / Config /
  Dump / RF-EEPROM / InitRAMFS.
- Русский интерфейс.

**ВНИМАНИЕ**: запись U-Boot или полного дампа через веб может «окирпичить»
устройство. Держите UART-адаптер под рукой.

## Сборка

```
export PATH=/path/to/mips-2021.02/bin:$PATH   # тулчейн Bootlin musl
cp profiles/snr_cpe_me2_sfp_config uboot-5.x.x.x/.config   # или snr_cpe_me2_sfp_16m_config
cd uboot-5.x.x.x
make oldconfig
make            # для версии 16 МБ добавьте HTTPD_VENDOR=snr16
```

Результат: `uboot-5.x.x.x/uboot.bin` (должен помещаться в 0x30000 = 192 КБ).

Важно: сборка ломается, если путь к исходникам содержит пробелы, — собирайте
из пути без пробелов.

## Использование recovery

1. Задайте на ПК статический IP, например 192.168.1.2/24 (в загрузчике нет DHCP).
2. Войдите в recovery, откройте http://192.168.1.1.
3. Секция BACKUP: скачивание любого раздела или полного дампа в виде `.bin`.

## Лицензия

Как у апстрима (GPL-2.0, см. COPYING).

---

# U-Boot for SNR-CPE-ME2-SFP (MT7621)

Fork of [ec-/u-boot-mt7621](https://github.com/ec-/u-boot-mt7621) with board support
for the **SNR-CPE-ME2-SFP** router (MT7621, 256 MB RAM, 16 MB stock /
32 MB upgraded SPI NOR) running KeeneticOS, plus an extended HTTP recovery.

## Board support

- Flash layout matched to Keenetic partitions (32 MB variant):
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

## Flash layout variants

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

Result: `uboot-5.x.x.x/uboot.bin` (must fit into 0x30000 = 192 KB).

Note: the build breaks if the source path contains spaces — build from a
space-free path.

## Recovery usage

1. Set a static IP on your PC, e.g. 192.168.1.2/24 (the bootloader has no DHCP).
2. Enter recovery, open http://192.168.1.1.
3. BACKUP section: download any partition or the full flash dump as `.bin`.

## License

Same as upstream (GPL-2.0, see COPYING).
