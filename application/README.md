<p align="center"><img src="https://raw.githubusercontent.com/MEMAR-ELECTRONIC-SANAT/Altium-Library/main/Images/GitHub-Assets/MES-Divider.svg" alt="MES Divider"></p>


<div dir="rtl" align="right">

# برنامه کاربردی USB LiDAR و IMU

این شاخه شامل برنامه تحت وب برای مشاهده و تحلیل داده‌های برد USB LiDAR & IMU است. برنامه از طریق USB CDC و **Web Serial API** به برد متصل می‌شود و داده‌های حسگر را به‌صورت زنده نمایش می‌دهد.

## قابلیت‌ها

- نمایش ابرنقاط سه‌بعدی (3D Point Cloud)، نقشه عمق (Depth Map) و نمای بالا (Top View).
- نمایش نمودارهای IMU و جهت‌گیری سه‌بعدی برد.
- نمایش آمار ارتباط USB، تعداد بسته‌ها، خطاهای CRC و گسست توالی بسته‌ها.
- ضبط و بازپخش نشست‌ها با فایل‌های session و ثبت داده‌های IMU در CSV.
- پردازش فریم خام LiDAR با کتابخانه ST کامپایل‌شده به WebAssembly.
- نمایش مدل سه‌بعدی برد استخراج‌شده از طراحی PCB در KiCad.

![نمای برنامه](../doc/application.gif)

## پیش‌نیازها و نصب

- Node.js نسخه 20.19 یا بالاتر.
- مرورگر مبتنی بر Chromium مانند Chrome یا Edge؛ Web Serial در همه مرورگرها پشتیبانی نمی‌شود.
- اتصال USB برد و آزاد بودن پورت سریال.

~~~bash
cd application
npm install
npm run dev
~~~

نشانی محلی اعلام‌شده توسط Vite (معمولاً http://localhost:5173) را باز کنید و روی **Connect** کلیک کنید. localhost بستر امن موردنیاز Web Serial را فراهم می‌کند.

برای بررسی TypeScript و ساخت نسخه تولیدی:

~~~bash
npm run typecheck
npm run build
npm run preview
~~~

## ساخت WebAssembly

اسکریپت wasm/build.mjs کد واسط C و سورس کتابخانه ST را با بسته @yowasp/clang کامپایل می‌کند:

~~~bash
npm run build-wasm
~~~

خروجی در src/processing/wasm/vl53l9.wasm قرار می‌گیرد. کامپایلر از طریق Node اجرا می‌شود و به Toolchain سیستمی جداگانه نیاز ندارد.

## مدل سه‌بعدی برد

مدل public/models/board.glb از PCB و مدل‌های STEP قطعات ساخته می‌شود:

~~~bash
npm run export-board
~~~

این دستور به kicad-cli از KiCad 8 یا بالاتر نیاز دارد. مبدأ خروجی با گزینه --user-origin در package.json تعیین شده است؛ در صورت تغییر موقعیت برد، آن را بازبینی کنید.

## ساختار کد

| مسیر | مسئولیت |
|---|---|
| src/transport/ | ارتباط USB Serial |
| src/protocol/ | تجزیه بسته دودویی، CRC-32 و فرمان‌ها |
| src/processing/ | پردازش LiDAR/WASM، جهت‌گیری و آمار IMU |
| src/logging/ | ضبط و بازپخش نشست |
| src/ui/ | نمودارها و نمایش سه‌بعدی |
| wasm/ | کد واسط C و اسکریپت ساخت WASM |
| public/models/ | مدل سه‌بعدی برد |

## پروتکل ارتباطی

مرجع اصلی پروتکل در [firmware/app/protocol.h](../firmware/app/protocol.h) و پیاده‌سازی سمت میزبان در src/protocol/binary.ts است. فریم‌ها شامل Sync، نوع بسته، نسخه پروتکل، شماره توالی، زمان MCU، طول Payload و CRC-32 هستند. فیلدهای چندبایتی Little-endian هستند.

## نکات استفاده

- از Chrome یا Edge به‌روز استفاده کنید.
- ترمینال سریال یا برنامه دیگری نباید پورت دستگاه را اشغال کرده باشد.
- در Linux ممکن است دسترسی کاربر به پورت سریال (مانند گروه dialout) لازم باشد.
- برای بازپخش نشست بدون سخت‌افزار، پارامتر replay در URL پشتیبانی می‌شود.

## مجوزها و وابستگی‌های ثالث

کتابخانه پردازش VL53L9 در wasm/vendor متعلق به STMicroelectronics و تابع شرایط **SLA0111** است؛ از جمله محدودیت استفاده همراه حسگرهای ST و الزام حفظ اعلان‌های حقوقی در بازتوزیع. این مجوز مستقل از مجوز پروژه اصلی است.

</div>

<div dir="ltr" align="left">

# USB LiDAR & IMU Web Application

This directory contains the browser-based viewer for the USB LiDAR & IMU board. It connects over USB CDC using the **Web Serial API** and visualizes sensor data in real time.

## Features

- 3D point cloud, depth map and top view.
- IMU plots and 3D board orientation.
- USB statistics, packet counters, CRC errors and sequence gaps.
- Session recording/playback and IMU CSV logs.
- Host-side LiDAR processing using ST's WebAssembly library.
- A 3D board model exported from the KiCad PCB design.

## Requirements and setup

- Node.js 20.19 or newer.
- Chromium-based browser such as Chrome or Edge; Web Serial is not universally supported.
- Connect the board over USB and ensure no other application owns its serial port.

~~~bash
cd application
npm install
npm run dev
~~~

Open the local URL printed by Vite (normally http://localhost:5173) and click **Connect**. Localhost provides the secure context required by Web Serial.

Check types and create a production build:

~~~bash
npm run typecheck
npm run build
npm run preview
~~~

## Build WebAssembly

wasm/build.mjs compiles the C bridge and vendored ST sources using @yowasp/clang:

~~~bash
npm run build-wasm
~~~

The output is src/processing/wasm/vl53l9.wasm. The compiler runs through Node; no separate system compiler toolchain is required.

## Export the 3D board model

public/models/board.glb is generated from the PCB and component STEP models:

~~~bash
npm run export-board
~~~

This requires kicad-cli from KiCad 8 or newer. The export origin is configured with --user-origin in package.json; review it if the board position changes.

## Source layout

| Path | Responsibility |
|---|---|
| src/transport/ | USB Serial transport |
| src/protocol/ | Binary packet parsing, CRC-32 and commands |
| src/processing/ | LiDAR/WASM processing, orientation and IMU statistics |
| src/logging/ | Session recording and playback |
| src/ui/ | Plots and 3D views |
| wasm/ | C bridge and WebAssembly build script |
| public/models/ | 3D model assets |

## USB protocol

The authoritative definition is [firmware/app/protocol.h](../firmware/app/protocol.h); the host-side mirror is src/protocol/binary.ts. Frames contain Sync, packet type, protocol version, sequence number, MCU timestamp, payload length and CRC-32. Multi-byte fields are little-endian.

## Troubleshooting

Use a current Chrome/Edge release, close serial terminals using the device port, and grant serial-device permissions on Linux (for example through the dialout group). Session replay is available through the replay URL parameter.

## Third-party licenses

The VL53L9 processing library in wasm/vendor is provided by STMicroelectronics under **SLA0111**. Its terms include use restrictions with ST sensors and notice requirements for redistribution. It is separate from the main project's license.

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
