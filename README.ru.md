# U-Boot для SNR-CPE-ME2-SFP (MT7621)

[English README](README.md)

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
