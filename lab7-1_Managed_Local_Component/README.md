# Lab 7-1: Local Component Demo

## คำอธิบาย
การทดลองนี้แสดงการใช้งาน component ที่มีอยู่ในโฟลเดอร์ `components/Sensors/` ของ project


## สรุปคำสั่งที่ใช้ และผลลัพธ์ที่ได้

< ใช้คำสั่ง idf.py qemu morniter เพื่อดูผลลัพธ์
rst:0x1 (POWERON_RESET),boot:0x12 (SPI_FAST_FLASH_BOOT)
configsip: 0, SPIWP:0xee
clk_drv:0x00,q_drv:0x00,d_drv:0x00,cs0_drv:0x00,hd_drv:0x00,wp_drv:0x00
mode:DIO, clock div:2
load:0x3fff0030,len:6372
load:0x40078000,len:15928
load:0x40080400,len:3880
entry 0x40080638
I (1576) boot: ESP-IDF v6.0-dev-1002-gbfe5caf58f 2nd stage bootloader
I (1579) boot: compile time Aug 13 2025 03:09:06
I (1580) boot: Multicore bootloader
I (2420) boot: chip revision: v3.0
I (2429) boot.esp32: SPI Speed      : 40MHz
I (2432) boot.esp32: SPI Mode       : DIO
I (2433) boot.esp32: SPI Flash Size : 2MB
I (2524) boot: Enabling RNG early entropy source...
I (2623) boot: Partition Table:
I (2624) boot: ## Label            Usage          Type ST Offset   Length
I (2625) boot:  0 nvs              WiFi data        01 02 00009000 00006000
I (2627) boot:  1 phy_init         RF data          01 01 0000f000 00001000
I (2628) boot:  2 factory          factory app      00 00 00010000 00100000
I (2722) boot: End of partition table
I (3451) esp_image: segment 0: paddr=00010020 vaddr=3f400020 size=095c4h ( 38340) map
I (3763) esp_image: segment 1: paddr=000195ec vaddr=3ff80000 size=00024h (    36) load
I (4077) esp_image: segment 2: paddr=00019618 vaddr=3ffb0000 size=025e0h (  9696) load
I (4507) esp_image: segment 3: paddr=0001bc00 vaddr=40080000 size=04418h ( 17432) load
I (4868) esp_image: segment 4: paddr=00020020 vaddr=400d0020 size=0f044h ( 61508) map
I (5440) esp_image: segment 5: paddr=0002f06c vaddr=40084418 size=08be8h ( 35816) load
I (6979) boot: Loaded app from partition at offset 0x10000
I (6980) boot: Disabling RNG early entropy source...
I (7138) cpu_start: Multicore app
I (13567) cpu_start: Pro cpu start user code
I (13578) cpu_start: cpu freq: 160000000 Hz
I (13579) app_init: Application information:
I (13580) app_init: Project name:     lab7-1
I (13582) app_init: App version:      1
I (13586) app_init: Compile time:     Aug 13 2025 03:06:47
I (13591) app_init: ELF file SHA256:  77cc2bf48...
I (13592) app_init: ESP-IDF:          v6.0-dev-1002-gbfe5caf58f
I (13592) efuse_init: Min chip rev:     v0.0
I (13593) efuse_init: Max chip rev:     v3.99
I (13594) efuse_init: Chip rev:         v3.0
I (13602) heap_init: Initializing. RAM available for dynamic allocation:
I (13604) heap_init: At 3FFAE6E0 len 00001920 (6 KiB): DRAM
I (13610) heap_init: At 3FFB2EA8 len 0002D158 (180 KiB): DRAM
I (13611) heap_init: At 3FFE0440 len 00003AE0 (14 KiB): D/IRAM
I (13611) heap_init: At 3FFE4350 len 0001BCB0 (111 KiB): D/IRAM
I (13613) heap_init: At 4008D000 len 00013000 (76 KiB): IRAM
I (13744) spi_flash: detected chip: winbond
I (13764) spi_flash: flash io: dio
I (13811) main_task: Started on CPU0
I (13841) main_task: Calling app_main()
I (13841) LAB7-1: 🚀 Lab 7-1: Local Component Demo Started
I (13841) SENSOR: 🔧 Sensor initialized from file: /project/components/Sensors/sensor.c, line: 12
I (13841) SENSOR: 📡 Sensor module ready for operation
I (13851) SENSOR: 📊 Reading sensor data from file: /project/components/Sensors/sensor.c, line: 18
I (13851) SENSOR: 🌡️  Temperature: 30.6°C
I (13881) SENSOR: 💧 Humidity: 77.9%
I (13891) SENSOR: ✅ Sensor status check from file: /project/components/Sensors/sensor.c, line: 30
I (13891) SENSOR: 📈 All sensors operating normally
I (13891) LAB7-1: ----------------------------
I (16891) SENSOR: 📊 Reading sensor data from file: /project/components/Sensors/sensor.c, line: 18
I (16891) SENSOR: 🌡️  Temperature: 30.7°C
I (16891) SENSOR: 💧 Humidity: 69.7%
I (16891) SENSOR: ✅ Sensor status check from file: /project/components/Sensors/sensor.c, line: 30
I (16891) SENSOR: 📈 All sensors operating normally
I (16891) LAB7-1: ---------------------------->

