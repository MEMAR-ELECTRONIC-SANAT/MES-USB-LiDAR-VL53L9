<p align="center"><img src="https://raw.githubusercontent.com/MEMAR-ELECTRONIC-SANAT/Altium-Library/main/Images/GitHub-Assets/MES-Divider.svg" alt="MES Divider"></p>


<div dir="rtl" align="right">

# مستندات و منابع فنی USB LiDAR & IMU

این پوشه شامل مستندات مرجع، تصاویر، دیاگرام‌ها و منابع فنی برد USB LiDAR & IMU است.

## محتوای پوشه

| فایل | کاربرد |
|---|---|
| DS_vl53l9cx.pdf | دیتاشیت مرجع حسگر VL53L9CX |
| block_diagram.png | دیاگرام بلوکی معماری سامانه |
| render.png | رندر سه‌بعدی برد |
| assembly.jpg | تصویر مونتاژ سخت‌افزار |
| application.gif | نمایش متحرک رابط برنامه |
| demo_laanlabs.png و demo_rau7han.png | تصاویر نمونه موجود در پروژه |

## تصاویر و دیاگرام‌های راهنما

![رندر سه‌بعدی برد](render.png)

![دیاگرام بلوکی سامانه](block_diagram.png)

![مونتاژ برد](assembly.jpg)

![رابط برنامه](application.gif)

## معماری کلی

1. حسگر LiDAR از خانواده ST VL53L9 برای تولید داده خام ناحیه‌ای.
2. حسگر حرکتی IMU از خانواده LSM6DSV برای اندازه‌گیری شتاب و نرخ چرخش.
3. میکروکنترلر STM32C552KEU6 برای راه‌اندازی حسگرها و ارسال داده.
4. رابط USB CDC برای انتقال بسته‌ها به رایانه.
5. برنامه میزبان مبتنی بر TypeScript و WebAssembly برای پردازش و نمایش.

## مسیر مطالعه و توسعه

- اجرای رابط گرافیکی: [application/README.md](../application/README.md)
- Build، پروگرام و بررسی جریان داده: [firmware/README.md](../firmware/README.md)
- شماتیک، PCB و فایل‌های ساخت: [pcb/README.md](../pcb/README.md)
- تعریف پروتکل USB: [firmware/app/protocol.h](../firmware/app/protocol.h)

## استفاده از مستندات و حقوق منابع

دیتاشیت‌ها و منابع سازندگان مرجع نهایی مشخصات الکتریکی، محدوده کاری و الزامات ایمنی هستند. تصاویر نمایشی جایگزین بررسی شماتیک، دیتاشیت یا آزمون سخت‌افزار نیستند. حقوق و شرایط استفاده از هر سند یا تصویر ثالث تابع مجوز منبع اصلی است؛ وجود فایل در مخزن به‌معنای انتقال مالکیت آن به MES نیست.

</div>
<div dir="ltr" align="left">

# USB LiDAR & IMU Documentation and Technical References

This directory contains reference documents, images, diagrams and technical resources for the USB LiDAR & IMU board.

## Directory contents

| File | Purpose |
|---|---|
| DS_vl53l9cx.pdf | VL53L9CX sensor datasheet reference |
| block_diagram.png | System architecture block diagram |
| render.png | 3D board render |
| assembly.jpg | Hardware assembly photograph |
| application.gif | Animated host application preview |
| demo_laanlabs.png and demo_rau7han.png | Demonstration images included in the project |

## Reference images and diagrams

![3D board render](render.png)

![System block diagram](block_diagram.png)

![Assembled board](assembly.jpg)

![Host application](application.gif)

## System architecture

The system consists of an ST VL53L9-family LiDAR sensor, an LSM6DSV-family IMU, an STM32C552KEU6 microcontroller, a USB CDC transport and a TypeScript/WebAssembly host application.

## Development references

- Host application: [application/README.md](../application/README.md)
- Firmware build, flashing and stream test: [firmware/README.md](../firmware/README.md)
- Schematics, PCB and manufacturing files: [pcb/README.md](../pcb/README.md)
- USB packet definition: [firmware/app/protocol.h](../firmware/app/protocol.h)

## Documentation and third-party rights

Use manufacturer datasheets as the authority for electrical limits, operating conditions and safety. Demonstration images do not replace schematic review or hardware validation. Each third-party document or image remains subject to its original copyright and license; inclusion here does not transfer its ownership to MES.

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
