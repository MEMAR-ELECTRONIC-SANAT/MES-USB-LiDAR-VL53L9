<p align="center"><img src="https://raw.githubusercontent.com/MEMAR-ELECTRONIC-SANAT/Altium-Library/main/Images/GitHub-Assets/MES-Divider.svg" alt="MES Divider"></p>


<div dir="rtl" align="right">

# Firmware — STM32C552KEU6

این شاخه Firmware برد USB LiDAR & IMU را برای **STM32C552KEU6** در بر دارد. Firmware داده‌های حسگر LiDAR خانواده VL53L9 و حسگرهای حرکتی خانواده LSM6DSV را از طریق USB CDC به برنامه میزبان ارسال می‌کند.

## قابلیت‌ها

- راه‌اندازی LiDAR و دریافت فریم خام 54×42.
- شناسایی IMU و ارسال داده شتاب‌سنج و ژیروسکوپ.
- ارتباط USB CDC با TinyUSB.
- بسته‌های دودویی دارای شماره توالی، Timestamp میکروثانیه‌ای و CRC-32.
- استفاده از I3C و مسیر جایگزین I²C نرم‌افزاری.
- گزارش وضعیت حسگرها، نرخ گذرگاه، فریم‌های ازدست‌رفته و خطاها.

## پیش‌نیازها

- Git برای Submoduleهای درایور IMU.
- محیط STM32Cube و افزونه STM32Cube برای VS Code یا ابزارهای خط فرمان متناظر.
- CMake، Ninja و ARM GNU Toolchain مطابق cmake/GCC.14.3.1.cmake.
- ST-Link برای پروگرام و Debug از طریق SWD.
- STM32CubeProgrammer برای STM32_Programmer_CLI.

## دریافت Submoduleها

از ریشه مخزن اجرا کنید:

~~~bash
git submodule update --init --recursive
~~~

درایورهای lsm6dsv، lsm6dsv16x و lsm6dsv16bx در firmware/vendor به‌صورت Git Submodule تعریف شده‌اند. CMake در صورت خالی‌بودن هر یک، پیکربندی را با خطا متوقف می‌کند.

## Build با Preset رسمی

فایل CMakePresets.json، preset با نام debug_GCC_STM32C552KEU6 را تعریف کرده است. با ابزار cube:

~~~bash
cd firmware
cube cmake --preset debug_GCC_STM32C552KEU6
cube cmake --build --preset debug_GCC_STM32C552KEU6
~~~

خروجی ELF:

~~~text
build/debug_GCC_STM32C552KEU6/USB-LiDAR-VL53L9-STM32C552KEU6.elf
~~~

در VS Code پوشه firmware را باز کرده، همین preset را انتخاب و Build/Debug را از افزونه STM32Cube اجرا کنید.

## پروگرام با ST-Link

~~~bash
STM32_Programmer_CLI -c port=SWD freq=4000 \
  -w build/debug_GCC_STM32C552KEU6/USB-LiDAR-VL53L9-STM32C552KEU6.elf -v -rst
~~~

برد باید تغذیه داشته باشد و ST-Link به خطوط SWD متصل شود. اتصالات را با شماتیک تطبیق دهید.

## بررسی جریان داده

ابزار firmware/tools/stream_check.py به Python و pyserial نیاز دارد:

~~~bash
python3 -m pip install pyserial
python3 tools/stream_check.py --seconds 10
~~~

برای ذخیره کالیبراسیون و یک فریم خام:

~~~bash
python3 tools/stream_check.py --seconds 10 --save capture
~~~

ابزار، اطلاعات دستگاه، نرخ IMU و LiDAR، خطاهای CRC و بسته‌های ازدست‌رفته را گزارش می‌کند. نرخ واقعی به شرایط حسگر و ارتباط وابسته است.

## فرمان‌های میزبان

| کلید | عملکرد |
|---|---|
| V | ارسال اطلاعات دستگاه |
| C | ارسال کالیبراسیون LiDAR |
| I / i | روشن/خاموش‌کردن جریان IMU |
| L / l | روشن/خاموش‌کردن جریان LiDAR |
| X | توقف همه جریان‌ها |
| R | راه‌اندازی مجدد LiDAR |
| U | شناسایی مجدد IMU |
| T / B | تغییر دستی LED / حالت خودکار |

## قالب بسته USB

تعریف قطعی در [app/protocol.h](app/protocol.h) است. سرآیند 20 بایتی به‌همراه Payload متغیر و CRC چهار بایتی ارسال می‌شود:

| Offset | اندازه | فیلد |
|---:|---:|---|
| 0 | 2 | Sync: 0xA5 0x5A |
| 2 | 1 | Packet type |
| 3 | 1 | Protocol version |
| 4 | 4 | Sequence number |
| 8 | 8 | MCU timestamp بر حسب µs |
| 16 | 4 | Payload length |
| 20 | متغیر | Payload |
| پس از Payload | 4 | CRC-32 روی سرآیند و Payload |

فیلدهای چندبایتی Little-endian هستند. ساختار Payloadها و فرمان‌ها نیز در همان Header تعریف شده‌اند.

## ساختار کد

| مسیر | شرح |
|---|---|
| main.c | مقداردهی اولیه و حلقه برنامه |
| app/app.c | حلقه اصلی، فرمان‌ها، IMU، وضعیت و LED |
| app/protocol.h | تعریف پروتکل USB |
| app/proto_tx.c | ارسال غیرمسدودکننده بسته‌ها |
| app/lidar.c و app/lidar_bus.c | کنترل LiDAR و I3C/I²C |
| app/imu*.c | شناسایی و Backendهای IMU |
| app/usb_*.c | راه‌اندازی USB و Descriptorها |
| vendor/ | TinyUSB، درایورهای ST و Patchهای HAL |
| generated/ و cmake/ | فایل‌های تولیدشده و تنظیمات Build |
| tools/stream_check.py | ابزار آزمون جریان USB |

## نکات نگهداری

- پیکربندی سخت‌افزار در USB-LiDAR-VL53L9-STM32C552KEU6.ioc2 است.
- منطق اختصاصی عمدتاً در app/ و بخش‌های مشخص CMakeLists.txt قرار دارد؛ فایل‌های generated/ را بدون شناخت فرایند CubeMX2 ویرایش نکنید.
- Patchهای HAL مربوط به I3C در زمان پیکربندی CMake اعمال می‌شوند؛ به vendor/patches/apply_hal_patches.cmake مراجعه کنید.
- LSM6DSV و LSM6DSV16X هر دو WHO_AM_I برابر 0x70 دارند؛ انتخاب درایور با IMU_ID70_IS_LSM6DSV16X انجام می‌شود.

## مجوزها

مجوز پروژه و اجزای ثالث ممکن است متفاوت باشد. مجوز TinyUSB، درایورهای ST، Submoduleها و اعلان‌های داخل vendor را مستقل از مجوز ریشه مخزن رعایت کنید.

</div>
<div dir="ltr" align="left">

# Firmware — STM32C552KEU6

This directory contains the firmware for the **STM32C552KEU6** USB LiDAR & IMU board. It streams data from the VL53L9-family LiDAR and supported LSM6DSV-family IMUs to the host application over USB CDC.

## Features

- LiDAR initialization and acquisition of raw 54×42 frames.
- IMU detection and accelerometer/gyroscope streaming.
- USB CDC transport using TinyUSB.
- Binary packets with sequence numbers, MCU microsecond timestamps and CRC-32.
- I3C communication with a software I²C fallback.
- Sensor status, bus rate, dropped-frame and error reporting.

## Requirements

Git, STM32Cube (or equivalent CLI tools), CMake, Ninja, the ARM GNU toolchain configured by cmake/GCC.14.3.1.cmake, ST-Link and STM32CubeProgrammer are required.

## Initialize submodules

Run from the repository root:

~~~bash
git submodule update --init --recursive
~~~

The lsm6dsv, lsm6dsv16x and lsm6dsv16bx drivers are Git submodules under firmware/vendor. CMake stops with an explicit error if a required driver source is missing.

## Build with the project preset

CMakePresets.json defines debug_GCC_STM32C552KEU6. With the STM32Cube cube command available:

~~~bash
cd firmware
cube cmake --preset debug_GCC_STM32C552KEU6
cube cmake --build --preset debug_GCC_STM32C552KEU6
~~~

The ELF output is:

~~~text
build/debug_GCC_STM32C552KEU6/USB-LiDAR-VL53L9-STM32C552KEU6.elf
~~~

In VS Code, open firmware/, select the same preset and use the STM32Cube extension to build or debug.

## Flash using ST-Link

~~~bash
STM32_Programmer_CLI -c port=SWD freq=4000 \
  -w build/debug_GCC_STM32C552KEU6/USB-LiDAR-VL53L9-STM32C552KEU6.elf -v -rst
~~~

Power the board and connect ST-Link to SWD. Verify the connector pinout against the schematic.

## Verify the data stream

The firmware/tools/stream_check.py utility requires Python and pyserial:

~~~bash
python3 -m pip install pyserial
python3 tools/stream_check.py --seconds 10
python3 tools/stream_check.py --seconds 10 --save capture
~~~

It reports device information, IMU/LiDAR rates, CRC errors and lost packets. Actual rates depend on sensor and transport conditions.

## Host commands

| Key | Action |
|---|---|
| V | Send device information |
| C | Send LiDAR calibration |
| I / i | Enable/disable IMU stream |
| L / l | Enable/disable LiDAR stream |
| X | Stop all streams |
| R | Reinitialize LiDAR |
| U | Redetect the IMU |
| T / B | Toggle LED / restore automatic mode |

## USB packet format

The authoritative definition is [app/protocol.h](app/protocol.h). A 20-byte header is followed by a variable payload and a 4-byte CRC:

| Offset | Size | Field |
|---:|---:|---|
| 0 | 2 | Sync: 0xA5 0x5A |
| 2 | 1 | Packet type |
| 3 | 1 | Protocol version |
| 4 | 4 | Sequence number |
| 8 | 8 | MCU timestamp in µs |
| 16 | 4 | Payload length |
| 20 | variable | Payload |
| After payload | 4 | CRC-32 over header and payload |

Multi-byte fields are little-endian. Payload structures and commands are defined in the same header.

## Source layout

| Path | Description |
|---|---|
| main.c | Initialization and application loop |
| app/app.c | Main loop, commands, IMU, status and LED |
| app/protocol.h | USB protocol |
| app/proto_tx.c | Non-blocking packet transmitter |
| app/lidar.c, app/lidar_bus.c | LiDAR control and I3C/I²C |
| app/imu*.c | IMU detection and backends |
| app/usb_*.c | USB setup and descriptors |
| vendor/ | TinyUSB, ST drivers and HAL patches |
| generated/, cmake/ | Generated files and build configuration |
| tools/stream_check.py | USB stream test utility |

## Maintenance notes

Hardware configuration is in USB-LiDAR-VL53L9-STM32C552KEU6.ioc2. Project logic is primarily in app/ and designated CMakeLists.txt sections. Avoid editing generated/ files without understanding CubeMX2 regeneration. I3C HAL patches are applied during CMake configuration; see vendor/patches/apply_hal_patches.cmake. LSM6DSV and LSM6DSV16X both report WHO_AM_I 0x70; select the backend with IMU_ID70_IS_LSM6DSV16X.

## Licensing

The main project and third-party components may have different licenses. Preserve the licenses for TinyUSB, ST drivers, submodules and vendor notices independently of the repository's root license.

</div>

---
<div dir="rtl" align="right">

## تهیه و تدوین

**معمار الکترونیک صنعت | MEMAR ELECTRONIC SANAT (MES)**  
همراه شما در مسیر طراحی و ساخت مدارهای مطمئن

- [GitHub](https://github.com/MEMAR-ELECTRONIC-SANAT)
- [تلگرام](https://t.me/Memar_Electronic)
- [اینستاگرام](https://www.instagram.com/Memar.Electronic)

</div>
<div dir="ltr" align="left">

## Prepared by

**MEMAR ELECTRONIC SANAT (MES)**  
*Your partner in designing and building reliable circuits.*

- [GitHub](https://github.com/MEMAR-ELECTRONIC-SANAT)
- [Telegram](https://t.me/Memar_Electronic)
- [Instagram](https://www.instagram.com/Memar.Electronic)

</div>
<p align="center"><img src="https://raw.githubusercontent.com/MEMAR-ELECTRONIC-SANAT/Altium-Library/main/Images/GitHub-Assets/MES_Animated_Logo_640x480.svg" alt="MES Animated Logo" width="320"></p>
