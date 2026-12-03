This tree has been rewritten,i do not recommend using the builds on these pages as they are unsupported and buggy,switch over to the new builds here https://github.com/AradhayPlayChannel/twrp_tenma_v2_6761

|Basic               |Spec Sheet|
|--                  |--                                                            |
|CPU                 |Quad-core (4x1.8 GHz Cortex-A53)      |
|Chipset             |Mediatek Helio A20 MT6761 (12 nm)                                     |
|GPU                 |PowerVR GE8300                                              |
|Memory              |2GB RAM                                                     |
|Android Version     |11 (HiOS 7.6)                                               |
|Storage             |32GB                                                      |

## Legend

- ✔ Working
- ✖ Not Working
- ○ Untested

---

## Blocking checks

- ✔ Correct screen/recovery size
- ✔ Working Touch 
- ✔ Backup to internal/microSD
- ✔ Restore from internal/microSD
- ✔ Reboot to system
- ✔ ADB

## Medium checks

- ✔ update.zip sideload
- ✔ UI colors (red/blue inversions)
- ✔ Screen goes off and on
- ✔ F2FS/EXT4 Support, exFAT/NTFS where supported
- ✔ All important partitions listed in mount/backup lists
- ✔ Backup/restore to/from external (USB-OTG) storage (mouse and keyboard)
- ✔ Backup/restore to/from ADB
- ✔ Decrypt /data
- ✔ Correct date

## Minor checks

- ✔ MTP export
- ✔ Reboot to bootloader
- ✔ Reboot to recovery
- ✖ Reboot to system
- ✔ Poweroff
- ✔ Battery level
- ✔ Temperature
- ✔ Encrypted backups
- ✔ Input devices via USB (USB-OTG) - keyboard, mouse and disks
- ✔ USB mass storage export
- ✔ Set brightness
- ✔ Vibrate
- ✔ Screenshot
- ✔ Partition SD card
# Flashing Instructions
- BOOTLOADER MUST BE UNLOCKED AND YOU MUST HAVE A FUNCTIONAL BRAIN
- Setup Mtkclient
- Open cmd in mtkclient folder/cd into mtkclient
- Run python mtk.py w boot_b boot.img (check your slot before flash)
- Reboot
# Twrp Recovery Tree for Tecno Spark Go 2022(Tenma)
![Tecno Go 2022(Tenma)](https://fdn2.gsmarena.com/vv/pics/tecno/tecno-spark-go-2022-2.jpg)
