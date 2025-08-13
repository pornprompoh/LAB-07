# Lab 7-3: Custom ESP32 Components (Sensor + Display)

## คำอธิบาย
การทดลองนี้แสดงการสร้าง component ใหม่ด้วยคำสั่ง `idf.py create-component`
สร้าง 2 components:
1. **Sensor Component** - อ่านค่า temperature, humidity และคำนวณ heat index
2. **Display Component** - แสดงผลข้อมูลในรูปแบบตาราง

## โครงสร้างโฟลเดอร์หลังใช้ create-component
lab7-3_esp32_Component/
├── CMakeLists.txt
├── components/
│   ├── sensor/
│   │   ├── CMakeLists.txt
│   │   ├── include/
│   │   │   └── sensor.h
│   │   └── sensor.c
│   └── display/
│       ├── CMakeLists.txt
│       ├── include/
│       │   └── display.h
│       └── display.c
├── main/
│   ├── CMakeLists.txt
│   └── lab7-3.c
├── build/
└── README.md

<
Executing action: monitor
Running idf_monitor in directory /project/lab7-3_esp32_Component
Executing "/opt/esp/python_env/idf6.0_py3.12_env/bin/python /opt/esp/idf/tools/idf_monitor.py -p socket://localhost:5555 -b 115200 --toolchain-prefix xtensa-esp32-elf- --target esp32 --revision 0 /project/lab7-3_esp32_Component/build/lab7-3.elf /project/lab7-3_esp32_Component/build/bootloader/bootloader.elf -m '/opt/esp/python_env/idf6.0_py3.12_env/bin/python' '/opt/esp/idf/tools/idf.py'"...
--- esp-idf-monitor 1.6.2 on socket://localhost:5555 115200
--- Quit: Ctrl+] | Menu: Ctrl+T | Help: Ctrl+T followed by Ctrl+H
I (27802) LAB7-3: 📋 Reading #2
I (27802) DISPLAY: 🧹 Display cleared
I (27802) DISPLAY: 
I (27802) ENHANCED_SENSOR: 🌡️  Temperature: 36.40°C
I (27802) ENHANCED_SENSOR: 💧 Humidity: 51.80%
I (27802) LAB7-3: 🔥 Heat Index: 62.30
I (27802) DISPLAY: ┌─────────────────────────────────┐
I (27802) DISPLAY: │        SENSOR DATA DISPLAY      │
I (27802) DISPLAY: ├─────────────────────────────────┤
I (27802) DISPLAY: │ 🌡️  Temperature:  36.40°C      │
I (27802) DISPLAY: │ 💧 Humidity:     51.80%       │
I (27802) DISPLAY: │ 🔥 Heat Index:   62.30        │
I (27802) DISPLAY: └─────────────────────────────────┘
I (27812) DISPLAY: ┌─────────────────────────────────┐
I (27812) DISPLAY: │         SYSTEM STATUS           │
I (27812) DISPLAY: ├─────────────────────────────────┤
I (27812) DISPLAY: │ Status: ✅ Comfortable         │
I (27812) DISPLAY: └─────────────────────────────────┘
I (27812) LAB7-3: ==========================================
I (33812) LAB7-3: 📋 Reading #3
I (33812) DISPLAY: 🧹 Display cleared
I (33812) DISPLAY: 
I (33812) ENHANCED_SENSOR: 🌡️  Temperature: 31.70°C
I (33812) ENHANCED_SENSOR: 💧 Humidity: 68.20%
I (33812) LAB7-3: 🔥 Heat Index: 65.80
I (33812) DISPLAY: ┌─────────────────────────────────┐
I (33812) DISPLAY: │        SENSOR DATA DISPLAY      │
I (33812) DISPLAY: ├─────────────────────────────────┤
I (33812) DISPLAY: │ 🌡️  Temperature:  31.70°C      │
I (33812) DISPLAY: │ 💧 Humidity:     68.20%       │
I (33812) DISPLAY: │ 🔥 Heat Index:   65.80        │
I (33812) DISPLAY: └─────────────────────────────────┘
I (33822) DISPLAY: ┌─────────────────────────────────┐
I (33822) DISPLAY: │         SYSTEM STATUS           │
I (33822) DISPLAY: ├─────────────────────────────────┤
I (33822) DISPLAY: │ Status: ✅ Comfortable         │
I (33822) DISPLAY: └─────────────────────────────────┘
I (33822) LAB7-3: ==========================================
>