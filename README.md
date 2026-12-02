<p align="center">
  <img src="https://raw.githubusercontent.com/MEMAR-ELECTRONIC-SANAT/Altium-Library/main/Images/GitHub-Assets/MES-Divider.svg" alt="MES Divider" width="100%">
</p>

<div dir="rtl" align="right">

# گره USB-C لیدار VL53L9 | پروژه MES

**گره فشرده USB-C شامل حسگر ماتریسی LiDAR و واحد اندازه‌گیری اینرسی (IMU)**

این مخزن، نسخه Fork‌شده پروژه متن‌باز **USB-C LiDAR Node (VL53L9)** است. هدف پروژه، فراهم‌کردن یک گره سخت‌افزاری کوچک برای دریافت داده‌های فاصله‌سنجی سه‌بعدی و داده‌های حرکتی از طریق USB است. این مجموعه، حسگر ماتریسی **ST VL53L9CX dToF** و یک IMU شش‌محوره را در کنار میکروکنترلر **STM32C552** قرار می‌دهد و داده‌ها را از طریق USB Full-Speed به رایانه میزبان منتقل می‌کند.

نسخه اصلی سخت‌افزار با **KiCad 10** طراحی شده و در کنار Firmware، یک نرم‌افزار تحت وب برای مشاهده زنده داده‌های LiDAR و IMU ارائه می‌کند.

> **وضعیت مخزن:** این پروژه در حال حاضر Fork پروژه اصلی است. هرگونه تغییر، توسعه، ترجمه یا اعتبارسنجی اختصاصی MES باید در Commitها و مستندات مربوطه مشخص شود. مشخصات فنی این صفحه بر اساس مستندات پروژه اصلی هستند و به‌معنای تأیید یا آزمون مستقل آن‌ها توسط MES نیستند.

</div>

<p align="center">
  <img src="doc/render.png" alt="نمای سه‌بعدی برد PCB" width="40%">
  <img src="doc/assembly.jpg" alt="برد مونتاژشده USB-LiDAR-VL53L9" width="48%">
</p>

<div dir="rtl" align="right">

## معرفی و قابلیت‌ها

این گره USB برای کاربردهایی مانند رباتیک متحرک، پهپادهای کوچک (Micro-UAV)، نقشه‌برداری سه‌بعدی و پژوهش‌های SLAM طراحی شده است.

- دریافت داده از حسگر ماتریسی LiDAR با فناوری Direct Time-of-Flight (dToF).
- دریافت داده‌های شتاب و سرعت زاویه‌ای از IMU شش‌محوره.
- انتقال داده‌ها از طریق USB-C و رابط USB CDC (درگاه سریال مجازی).
- نمایش زنده ابرنقاط سه‌بعدی، نقشه عمق و نمای بالای حسگر در مرورگر.
- نمایش نمودارهای IMU و جهت‌گیری سه‌بعدی برد.
- ثبت، ذخیره و بازپخش نشست‌های اندازه‌گیری در نرم‌افزار تحت وب.
- بررسی جریان داده USB با ابزار خط فرمان پایتون.

## مشخصات سامانه

| بخش | قطعه / مشخصات | توضیحات |
|---|---|---|
| LiDAR | **ST VL53L9CX** | حسگر ماتریسی dToF با حداکثر 54×42 ناحیه اندازه‌گیری |
| IMU | **ST LSM6DSV16BX** | واحد اندازه‌گیری اینرسی شش‌محوره؛ قطعات LSM6DSV و LSM6DSV16X نیز طبق مستندات پروژه از نظر Footprint سازگار و در Firmware پشتیبانی شده‌اند |
| MCU | **ST STM32C552KEU6** | هسته Arm Cortex-M33 با فرکانس 144 MHz و رابط USB Full-Speed |
| رابط میزبان | **USB-C / USB CDC** | ارتباط سریال مجازی؛ شناسه USB اعلام‌شده در مستندات پروژه: cafe:4010 |
| نرم‌افزار میزبان | **TypeScript, Vite, Three.js, WebAssembly** | نمایش داده‌های LiDAR و IMU در مرورگر |

### مشخصات اعلام‌شده حسگر LiDAR

- آرایش ناحیه‌های اندازه‌گیری: حداکثر **54×42** (حدود 2.3 هزار ناحیه).
- بازه اندازه‌گیری اعلام‌شده: حدود **5 سانتی‌متر تا 8.8 متر**.
- میدان دید اعلام‌شده: **55°×42°**.

برای اطلاعات دقیق و شرایط اندازه‌گیری، دیتاشیت سازنده را بررسی کنید:

- [دیتاشیت VL53L9CX](https://www.st.com/resource/en/datasheet/vl53l9cx.pdf)
- [دیتاشیت LSM6DSV16BX](https://www.st.com/resource/en/datasheet/lsm6dsv16bx.pdf)
- [خانواده میکروکنترلرهای STM32C5](https://www.st.com/en/microcontrollers-microprocessors/stm32c5-series.html)

## نمایش و نرم‌افزار تحت وب

<p align="center">
  <img src="doc/application.gif" alt="نمایش زنده ابرنقاط، نقشه عمق و جهت‌گیری IMU در نرم‌افزار وب" width="90%">
</p>

نرم‌افزار همراه پروژه در مرورگرهای **Google Chrome** و **Microsoft Edge** اجرا می‌شود و قابلیت‌هایی از جمله نمایش زنده ابرنقاط سه‌بعدی، نقشه عمق، نمودارهای IMU، آمار جریان داده و ضبط و بازپخش نشست‌ها را ارائه می‌دهد.

راهنمای اجرای نرم‌افزار: [application/README.md](application/README.md)

## ساختار مخزن

| مسیر | محتوا |
|---|---|
| [pcb/](pcb) | پروژه KiCad 10 شامل شماتیک، طراحی PCB، کتابخانه نمادها و فوت‌پرینت‌ها و مدل‌های سه‌بعدی |
| [pcb/production/](pcb/production) | فایل‌های ساخت شامل Gerber، فهرست قطعات (BOM)، مختصات Pick-and-Place، Netlist و راهنمای مونتاژ |
| [firmware/](firmware) | Firmware میکروکنترلر STM32C552 بر پایه STM32CubeMX2 و CMake |
| [firmware/app/](firmware/app) | کد کاربردی، پروتکل USB، جریان داده LiDAR، شناسایی IMU و پیکربندی TinyUSB |
| [firmware/vendor/](firmware/vendor) | وابستگی‌های ثالث از جمله TinyUSB و درایورهای ST |
| [firmware/tools/](firmware/tools) | ابزارهای کمکی؛ از جمله stream_check.py برای بررسی جریان USB |
| [application/](application) | نرم‌افزار تحت وب مبتنی بر TypeScript، Vite و Three.js |
| [application/wasm/](application/wasm) | کتابخانه پردازش LiDAR شرکت ST و اسکریپت ساخت WebAssembly |
| [doc/](doc) | تصاویر، نمودارها و مستندات تصویری پروژه |

راهنماهای مستقل Firmware و نرم‌افزار وب در فایل‌های README داخل پوشه‌های مربوطه قرار دارند.

## راه‌اندازی سریع

### ۱. دریافت مخزن همراه با Submoduleها

برای دریافت وابستگی‌های Git به‌صورت کامل:

</div>

<pre><code>git clone --recursive https://github.com/MEMAR-ELECTRONIC-SANAT/MES-USB-LiDAR-VL53L9.git
cd MES-USB-LiDAR-VL53L9</code></pre>

<div dir="rtl" align="right">

اگر مخزن را قبلاً بدون Submodule دریافت کرده‌اید:

</div>

<pre><code>git submodule update --init --recursive</code></pre>

<div dir="rtl" align="right">

### ۲. ساخت و بارگذاری Firmware

مراحل ساخت Firmware و بارگذاری آن روی STM32C552 در [firmware/README.md](firmware/README.md) توضیح داده شده است. طبق راهنمای پروژه اصلی، برای پروگرام‌کردن برد از ابزار **ST-Link** استفاده می‌شود.

### ۳. اتصال برد و اجرای نرم‌افزار وب

پس از اتصال برد از طریق USB-C، دستگاه به‌صورت USB Serial با عنوان **USB LiDAR & IMU** شناسایی می‌شود. برای اجرای نرم‌افزار وب:

</div>

<pre><code>cd application
npm install
npm run dev</code></pre>

<div dir="rtl" align="right">

نشانی محلی توسعه: http://localhost:5173

نشانی را در Chrome یا Edge باز کنید و گزینه **Connect** را انتخاب کنید. جزئیات بیشتر در [application/README.md](application/README.md) قرار دارد.

> پیش از استفاده عملی، سازگاری سخت‌افزار، نسخه ابزارهای ساخت، Firmware و وابستگی‌ها را با مستندات و وضعیت واقعی برد خود بررسی کنید.

## قالب داده و پروتکل USB

ارتباط میزبان و برد از طریق USB CDC انجام می‌شود. داده‌ها در قالب بسته‌های باینری ارسال می‌شوند. تعریف مرجع پروتکل در فایل [firmware/app/protocol.h](firmware/app/protocol.h) قرار دارد.

| آفست | اندازه | فیلد |
|---:|---:|---|
| 0 | 2 بایت | بایت‌های همگام‌سازی 0xA5 0x5A |
| 2 | 1 بایت | نوع بسته |
| 3 | 1 بایت | نسخه پروتکل (1) |
| 4 | 4 بایت | شماره توالی بسته |
| 8 | 8 بایت | زمان‌مهر میکروکنترلر برحسب میکروثانیه از زمان راه‌اندازی |
| 16 | 4 بایت | طول Payload |
| 20 | n بایت | داده Payload |
| 20+n | 4 بایت | مقدار CRC-32 (با روش zlib) روی Header و Payload |

تمام فیلدها با ترتیب بایت **Little-endian** ارسال می‌شوند.

### انواع بسته‌ها

| نوع بسته | نرخ تقریبی / زمان ارسال | محتوا |
|---|---|---|
| LiDAR Frame | حدود 35 فریم بر ثانیه | شمارنده فریم و داده خام حسگر 54×42 |
| LiDAR Calibration | در زمان درخواست | داده کالیبراسیون کارخانه‌ای حسگر |
| IMU Sample | 120 هرتز | شتاب، سرعت زاویه‌ای و دما |
| Status | حدود 1 هرتز | وضعیت حسگرها، شمارنده‌ها و خطاها |
| Info / Log | هنگام اتصال یا رخداد | نسخه Firmware، اطلاعات حسگر و پیام‌های گزارش |

تبدیل داده خام LiDAR به عمق در سمت میزبان و با استفاده از کتابخانه پردازش ST و اطلاعات کالیبراسیون حسگر انجام می‌شود. در نرم‌افزار وب، این پردازش با WebAssembly در مرورگر اجرا می‌شود.

### فرمان‌های کنترلی میزبان

طبق پروتکل مستندشده، کنترل جریان‌ها با ارسال نویسه‌های ASCII انجام می‌شود:

| فرمان | عملکرد |
|---|---|
| L / l | روشن / خاموش‌کردن جریان LiDAR |
| I / i | روشن / خاموش‌کردن جریان IMU |
| C | درخواست داده کالیبراسیون |
| V | درخواست اطلاعات دستگاه |

### عملکرد اندازه‌گیری اعلام‌شده

| پارامتر | مقدار تقریبی |
|---|---:|
| نرخ فریم LiDAR | حدود 35 fps |
| نرخ خروجی IMU | 120 Hz |
| نرخ انتقال USB | حدود 520 kB/s |

این اعداد از مستندات پروژه اصلی نقل شده‌اند و ممکن است با توجه به پیکربندی حسگر، Firmware، میزبان و شرایط اندازه‌گیری تغییر کنند.

## ابعاد مکانیکی

ابعاد اعلام‌شده PCB برابر **34×30 میلی‌متر** است. برد دارای چهار سوراخ نصب M3 با فاصله مرکز تا مرکز 20 میلی‌متر (آرایش مربعی) است و برای نصب در مجموعه‌های فشرده، از جمله فریم پهپادهای کوچک، در نظر گرفته شده است.

## پروژه‌های نمونه و کاربردها

در مخزن اصلی، نمونه‌هایی از استفاده این برد معرفی شده‌اند:

- **Laan Labs:** استفاده از برد همراه با iPhone و ARKit برای اسکن سه‌بعدی زنده و تولید مش و ابرنقاط رنگی. [مشاهده ویدئو](https://www.youtube.com/watch?v=47Pw5VhnqPw)
- **Rau7han:** توسعه Firmware و داشبورد بومی برای حسگر و آزمایش آن با Arduino UNO Q. [مشاهده پروژه](https://github.com/Rau7han/VL53L9-UNO-Q-LiDAR/tree/main)

## Original Project | پروژه اصلی

این مخزن از پروژه زیر Fork شده است:

- **Original repository:** [RemiFM/USB-LiDAR-VL53L9](https://github.com/RemiFM/USB-LiDAR-VL53L9)
- **Original author:** [Remi De Coster (@RemiFM)](https://github.com/RemiFM)
- **Original project:** USB-C LiDAR Node (VL53L9)
- **Original license:** MIT License

طراحی اولیه سخت‌افزار، Firmware، نرم‌افزار وب و مستندات پایه این پروژه متعلق به نویسنده و مخزن اصلی است. این مخزن با حفظ انتساب به پروژه اصلی، در فضای سازمانی **MEMAR ELECTRONIC SANAT (MES)** نگهداری می‌شود.

برای مشاهده نسخه اصلی، تاریخچه توسعه و تغییرات بالادستی، به مخزن [RemiFM/USB-LiDAR-VL53L9](https://github.com/RemiFM/USB-LiDAR-VL53L9) مراجعه کنید.

## مجوزها و وابستگی‌های ثالث

طراحی سخت‌افزار و کدهای اختصاصی پروژه اصلی تحت **MIT License** منتشر شده‌اند. با این حال، تمام اجزای مخزن الزاماً تحت MIT نیستند و برخی وابستگی‌ها مجوز مستقل دارند:

| مؤلفه | مجوز اعلام‌شده در پروژه اصلی |
|---|---|
| طراحی سخت‌افزار و کدهای اختصاصی پروژه | MIT |
| درایور ST VL53L9 | BSD-3-Clause |
| درایورهای ST IMU | BSD-3-Clause |
| TinyUSB | MIT |
| کتابخانه پردازش VL53L9 شرکت ST در application/wasm/vendor/ | ST SLA0111؛ محدود به استفاده با حسگرهای ST |

**اطلاعیه Copyright و متن مجوز اصلی باید حفظ شوند.** پیش از بازتوزیع Firmware، فایل‌های باینری، کتابخانه WebAssembly یا محصول تجاری، شرایط مجوز هر وابستگی را جداگانه بررسی کنید. به‌ویژه مجوز ST SLA0111 را نباید معادل MIT در نظر گرفت.

فایل مجوز اصلی: [LICENSE](LICENSE)

## مشارکت و گزارش مشکلات

برای گزارش اشکال، پیشنهاد قابلیت یا ارائه تغییرات مربوط به نسخه MES، از بخش Issues و Pull Requests همین مخزن استفاده کنید. هنگام ثبت گزارش، نسخه سخت‌افزار، نسخه Firmware، سیستم‌عامل میزبان و مراحل بازتولید مشکل را درج کنید.

</div>

<p align="center">
  <img src="https://raw.githubusercontent.com/MEMAR-ELECTRONIC-SANAT/Altium-Library/main/Images/GitHub-Assets/MES_Animated_Logo_640x480.svg" alt="MEMAR ELECTRONIC SANAT - MES" width="260">
</p>

<div dir="rtl" align="right">

## تصاویر و دیاگرام‌های راهنما

تصاویر PCB، برد مونتاژشده، دیاگرام معماری و نمای نرم‌افزار در پوشه [doc/](doc) قرار دارند. تصاویر و نمودارهای این README از فایل‌های همین پوشه استفاده می‌کنند.

## تهیه و تدوین

**معمار الکترونیک صنعت | MEMAR ELECTRONIC SANAT (MES)**

همراه شما در مسیر طراحی و ساخت مدارهای مطمئن

- GitHub: [MEMAR-ELECTRONIC-SANAT](https://github.com/MEMAR-ELECTRONIC-SANAT)
- Telegram: [@Memar_Electronic](https://t.me/Memar_Electronic)
- Instagram: [@Memar.Electronic](https://www.instagram.com/Memar.Electronic)

</div>
