# Lab 7-2: Managed Component from GitHub URL Demo

## คำอธิบาย
การทดลองนี้แสดงการใช้งาน managed component จาก GitHub Repository
ใช้ `Sensors` component จาก https://github.com/APPLICATIONS-OF-MICROCONTROLLERS/Lab7_Components

## ผลลัพธ์ที่คาดหวัง
- แสดงข้อความการเริ่มต้น sensor จาก GitHub component
- แสดงข้อมูล temperature และ humidity ทุก 4 วินาที
- แสดงสถานะการทำงานของ sensor
- แสดงแหล่งที่มาของ component (GitHub Repository)

## ความแตกต่างจาก Lab 7-1
- Lab 7-1: ใช้ local component (ในเครื่อง)
- Lab 7-2: ใช้ managed component จาก GitHub URL

## การใช้งาน
1. เข้าไปในโฟลเดอร์ lab7-2_Managed_url_Component
2. รันคำสั่ง `idf.py build` (จะดาวน์โหลด component จาก GitHub อัตโนมัติ)
3. ทดสอบด้วย QEMU
<
[4/1018] Generating ../../partition_table/partition-table.bin
Partition table binary generated. Contents:
*******************************************************************************
# ESP-IDF Partition Table
# Name, Type, SubType, Offset, Size, Flags
nvs,data,nvs,0x9000,24K,
phy_init,data,phy,0xf000,4K,
factory,app,factory,0x10000,1M,
*******************************************************************************
[314/1018] Performing configure step for 'bootloader'
-- Found Git: /usr/bin/git (found version "2.43.0")
-- Minimal build - OFF
-- The C compiler identification is GNU 15.1.0
-- The CXX compiler identification is GNU 15.1.0
-- The ASM compiler identification is GNU
-- Found assembler: /opt/esp/tools/xtensa-esp-elf/esp-15.1.0_20250607/xtensa-esp-elf/bin/xtensa-esp32-elf-gcc
-- Detecting C compiler ABI info
-- Detecting C compiler ABI info - done
-- Check for working C compiler: /opt/esp/tools/xtensa-esp-elf/esp-15.1.0_20250607/xtensa-esp-elf/bin/xtensa-esp32-elf-gcc - skipped
-- Detecting C compile features
-- Detecting C compile features - done
-- Detecting CXX compiler ABI info
-- Detecting CXX compiler ABI info - done
-- Check for working CXX compiler: /opt/esp/tools/xtensa-esp-elf/esp-15.1.0_20250607/xtensa-esp-elf/bin/xtensa-esp32-elf-g++ - skipped
-- Detecting CXX compile features
-- Detecting CXX compile features - done
-- Building ESP-IDF components for target esp32
-- Project sdkconfig file /project/lab7-2_Managed_url_Component/sdkconfig
-- Compiler supported targets: xtensa-esp-elf
-- Adding linker script /opt/esp/idf/components/soc/esp32/ld/esp32.peripherals.ld
-- Bootloader project name: "bootloader" version: 1
-- Adding linker script /opt/esp/idf/components/esp_rom/esp32/ld/esp32.rom.ld
-- Adding linker script /opt/esp/idf/components/esp_rom/esp32/ld/esp32.rom.api.ld
-- Adding linker script /opt/esp/idf/components/esp_rom/esp32/ld/esp32.rom.libgcc.ld
-- Adding linker script /opt/esp/idf/components/esp_rom/esp32/ld/esp32.rom.libc-funcs.ld
-- Adding linker script /opt/esp/idf/components/bootloader/subproject/main/ld/esp32/bootloader.ld
-- Adding linker script /opt/esp/idf/components/bootloader/subproject/main/ld/esp32/bootloader.rom.ld
-- Components: bootloader bootloader_support efuse esp_app_format esp_bootloader_format esp_common esp_hw_support esp_rom esp_security esp_system 
esptool_py freertos hal log main micro-ecc newlib partition_table soc spi_flash xtensa
-- Component paths: /opt/esp/idf/components/bootloader /opt/esp/idf/components/bootloader_support /opt/esp/idf/components/efuse /opt/esp/idf/components/esp_app_format /opt/esp/idf/components/esp_bootloader_format /opt/esp/idf/components/esp_common /opt/esp/idf/components/esp_hw_support /opt/esp/idf/components/esp_rom /opt/esp/idf/components/esp_security /opt/esp/idf/components/esp_system /opt/esp/idf/components/esptool_py /opt/esp/idf/components/freertos /opt/esp/idf/components/hal /opt/esp/idf/components/log /opt/esp/idf/components/bootloader/subproject/main /opt/esp/idf/components/bootloader/subproject/components/micro-ecc /opt/esp/idf/components/newlib /opt/esp/idf/components/partition_table /opt/esp/idf/components/soc /opt/esp/idf/components/spi_flash /opt/esp/idf/components/xtensa
-- Configuring done (42.7s)
-- Generating done (23.9s)
-- Build files have been written to: /project/lab7-2_Managed_url_Component/build/bootloader
[117/118] Generating binary image from built executable
esptool.py v4.9.0
Creating esp32 image...
Merged 2 ELF sections
Successfully created esp32 image.
Generated /project/lab7-2_Managed_url_Component/build/bootloader/bootloader.bin
[118/118] cd /project/lab7-2_Managed_url_Component/build/bootloader/esp...0 /project/lab7-2_Managed_url_Component/build/bootloader/bootloader.bin 
Bootloader binary size 0x66a0 bytes. 0x960 bytes (8%) free.
[1017/1018] Generating binary image from built executable
esptool.py v4.9.0
Creating esp32 image...
Merged 2 ELF sections
Successfully created esp32 image.
Generated /project/lab7-2_Managed_url_Component/build/lab7-2.bin
[1018/1018] cd /project/lab7-2_Managed_url_Component/build/esp-idf/espt...tition-table.bin /project/lab7-2_Managed_url_Component/build/lab7-2.bin 
lab7-2.bin binary size 0x27dd0 bytes. Smallest app partition is 0x100000 bytes. 0xd8230 bytes (84%) free.

Project build complete. To flash, run:
 idf.py flash
or
 idf.py -p PORT flash
or
 python -m esptool --chip esp32 -b 460800 --before default_reset --after hard_reset write_flash --flash_mode dio --flash_size 2MB --flash_freq 40m 0x1000 build/bootloader/bootloader.bin 0x8000 build/partition_table/partition-table.bin 0x10000 build/lab7-2.bin
or from the "/project/lab7-2_Managed_url_Component/build" directory
 python -m esptool --chip esp32 -b 460800 --before default_reset --after hard_reset write_flash "@flash_args"
root@5f1fd968dd29:/project/lab7-2_Managed_url_Component# idf.py qemu monitor
Running qemu on socket://localhost:5555
Adding "qemu"'s dependency "all" to list of commands with default set of options.
Executing action: all (aliases: build)
Running ninja in directory /project/lab7-2_Managed_url_Component/build
Executing "ninja all"...
[1/4] cd /project/lab7-2_Managed_url_Component/build/esp-idf/esptool_py...tition-table.bin /project/lab7-2_Managed_url_Component/build/lab7-2.bin 
lab7-2.bin binary size 0x27dd0 bytes. Smallest app partition is 0x100000 bytes. 0xd8230 bytes (84%) free.
[1/1] cd /project/lab7-2_Managed_url_Component/build/bootloader/esp-idf...0 /project/lab7-2_Managed_url_Component/build/bootloader/bootloader.bin 
Bootloader binary size 0x66a0 bytes. 0x960 bytes (8%) free.
[4/4] Completed 'bootloader'Executing action: qemu
Generating flash image: /project/lab7-2_Managed_url_Component/build/qemu_flash.bin
esptool.py --chip=esp32 merge_bin --output=/project/lab7-2_Managed_url_Component/build/qemu_flash.bin --fill-flash-size=2MB --flash_mode dio --flash_freq 40m --flash_size 2MB 0x1000 bootloader/bootloader.bin 0x10000 lab7-2.bin 0x8000 partition_table/partition-table.bin
esptool.py v4.9.0
SHA digest in image updated
Wrote 0x200000 bytes to file /project/lab7-2_Managed_url_Component/build/qemu_flash.bin, ready to flash to offset 0x0
Generating efuse image: /project/lab7-2_Managed_url_Component/build/qemu_efuse.bin
Running qemu (bg): qemu-system-xtensa -M esp32 -m 4M -drive file=/project/lab7-2_Managed_url_Component/build/qemu_flash.bin,if=mtd,format=raw -drive file=/project/lab7-2_Managed_url_Component/build/qemu_efuse.bin,if=none,format=raw,id=efuse -global driver=nvram.esp32.efuse,property=drive,value=efuse -global driver=timer.esp32.timg,property=wdt_disable,value=true -nic user,model=open_eth -nographic -serial tcp::5555,server
Executing action: monitor
Running idf_monitor in directory /project/lab7-2_Managed_url_Component
Executing "/opt/esp/python_env/idf6.0_py3.12_env/bin/python /opt/esp/idf/tools/idf_monitor.py -p socket://localhost:5555 -b 115200 --toolchain-prefix xtensa-esp32-elf- --target esp32 --revision 0 /project/lab7-2_Managed_url_Component/build/lab7-2.elf /project/lab7-2_Managed_url_Component/build/bootloader/bootloader.elf -m '/opt/esp/python_env/idf6.0_py3.12_env/bin/python' '/opt/esp/idf/tools/idf.py'"...
--- esp-idf-monitor 1.6.2 on socket://localhost:5555 115200
--- Quit: Ctrl+] | Menu: Ctrl+T | Help: Ctrl+T followed by Ctrl+H
I (20132) LAB7-2: 📋 Reading #2 from GitHub Component
I (20132) SENSOR: 📊 Reading sensor data from file: ./managed_components/lab7_components/Sensors/sensor.c, line: 18
I (20132) SENSOR: 🌡️  Temperature: 35.0°C
I (20132) SENSOR: 💧 Humidity: 91.8%
I (20132) SENSOR: ✅ Sensor status check from file: ./managed_components/lab7_components/Sensors/sensor.c, line: 30
I (20132) SENSOR: 📈 All sensors operating normally
I (20132) LAB7-2: � Component Source: GitHub Repository
I (20132) LAB7-2: ==========================================
I (24132) LAB7-2: 📋 Reading #3 from GitHub Component
I (24132) SENSOR: 📊 Reading sensor data from file: ./managed_components/lab7_components/Sensors/sensor.c, line: 18
I (24132) SENSOR: 🌡️  Temperature: 30.6°C
I (24132) SENSOR: 💧 Humidity: 95.2%
I (24132) SENSOR: ✅ Sensor status check from file: ./managed_components/lab7_components/Sensors/sensor.c, line: 30
I (24132) SENSOR: 📈 All sensors operating normally
I (24132) LAB7-2: � Component Source: GitHub Repository
I (24132) LAB7-2: ==========================================
I (28132) LAB7-2: 📋 Reading #4 from GitHub Component
I (28132) SENSOR: 📊 Reading sensor data from file: ./managed_components/lab7_components/Sensors/sensor.c, line: 18
I (28132) SENSOR: 🌡️   Temperature: 33.9°C
I (28132) SENSOR: 💧 Humidity: 63.8%
I (28132) SENSOR: ✅ Sensor status check from file: ./managed_components/lab7_components/Sensors/sensor.c, line: 30
I (28132) SENSOR: 📈 All sensors operating normally
I (28132) LAB7-2: � Component Source: GitHub Repository
I (28132) LAB7-2: ==========================================
>