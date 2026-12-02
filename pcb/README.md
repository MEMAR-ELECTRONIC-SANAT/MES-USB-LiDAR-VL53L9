<p align="center"><img src="https://raw.githubusercontent.com/MEMAR-ELECTRONIC-SANAT/Altium-Library/main/Images/GitHub-Assets/MES-Divider.svg" alt="MES Divider"></p>


<div dir="rtl" align="right">

# طراحی سخت‌افزار و PCB — USB LiDAR & IMU

این پوشه شامل پروژه KiCad، شماتیک‌های تفکیک‌شده، برد PCB، کتابخانه‌های اختصاصی و فایل‌های ساخت و مونتاژ دستگاه است.

## ساختار فایل‌ها

| مسیر / فایل | توضیح |
|---|---|
| USB-LiDAR-VL53L9.kicad_pro | فایل اصلی پروژه KiCad |
| USB-LiDAR-VL53L9.kicad_pcb | طراحی برد PCB |
| USB-LiDAR-VL53L9.kicad_sch | شماتیک اصلی |
| lidar.kicad_sch | شماتیک LiDAR |
| IMU.kicad_sch | شماتیک IMU |
| MCU.kicad_sch | شماتیک میکروکنترلر |
| power.kicad_sch | شماتیک تغذیه |
| USB-LiDAR-VL53L9.kicad_sym | کتابخانه Symbol اختصاصی |
| USB-LiDAR-VL53L9.pretty/ | کتابخانه Footprint |
| 3d/ | مدل‌های سه‌بعدی STEP |
| production/ | خروجی‌های ساخت، BOM و مونتاژ |
| fp-lib-table و sym-lib-table | تنظیم مسیر کتابخانه‌های محلی KiCad |

## بلوک‌های سخت‌افزاری

طراحی شامل حسگر LiDAR خانواده VL53L9CX، حسگر IMU خانواده LSM6DSV، میکروکنترلر STM32C552KEU6، رابط USB-C و مدارهای تغذیه، کلاک و ارتباط حسگرها است. برای مقادیر قطعات، شماره پایه‌ها و محدودیت‌های الکتریکی، شماتیک و دیتاشیت قطعات مرجع نهایی هستند.

## بازکردن پروژه

1. KiCad را نصب کنید.
2. فایل USB-LiDAR-VL53L9.kicad_pro را باز کنید.
3. پوشه USB-LiDAR-VL53L9.pretty/ و فایل‌های جدول کتابخانه را در ساختار نسبی حفظ کنید.
4. برای نمایش سه‌بعدی، وجود مدل‌های STEP در 3d/ را بررسی کنید.

مسیر کتابخانه‌های محلی با متغیر ${KIPRJMOD} تعریف شده است؛ جابه‌جایی جداگانه فایل‌های کتابخانه می‌تواند باعث مفقودشدن Symbol یا Footprint شود.

## بررسی پیش از ساخت

- ERC شماتیک و DRC برد را اجرا کنید.
- فاصله‌ها، Mask، Drill و Edge.Cuts را بررسی کنید.
- جهت قطعات قطب‌دار، Pin 1، پد حرارتی و Footprintها را با دیتاشیت تطبیق دهید.
- مدل سه‌بعدی و فضای مکانیکی کانکتورها و قطعات را کنترل کنید.
- Gerber و Drill نهایی را در یک Gerber Viewer مستقل بازبینی کنید.

## فایل‌های تولید

پوشه production شامل موارد زیر است:

- USB-LiDAR-VL53L9_gerber.zip: آرشیو Gerber.
- USB-LiDAR-VL53L9_BOM.csv و bom.csv: فهرست قطعات.
- positions.csv: مختصات و چرخش قطعات برای مونتاژ.
- designators.csv: شناسه قطعات.
- netlist.ipc: خروجی Netlist با قالب IPC.
- assembly.html: گزارش/نمای مونتاژ.

پیش از ارسال به کارخانه، Revision خروجی‌ها را با فایل طراحی KiCad تطبیق دهید؛ پس از تغییر PCB ممکن است فایل‌های تولید نیازمند بازسازی باشند.

## مدل سه‌بعدی و برنامه میزبان

مدل public/models/board.glb در برنامه میزبان از فایل PCB و مدل‌های STEP تولید می‌شود. دستور بازسازی در [application/README.md](../application/README.md) شرح داده شده است.

## نکات ساخت و ایمنی

مقادیر و جایگزین قطعات را بدون بررسی دیتاشیت تغییر ندهید. Gerber را پیش از ساخت مستقل بازبینی کنید. جهت نصب LiDAR و IMU بر جهت‌گیری داده‌ها اثر دارد. نخستین راه‌اندازی را با منبع تغذیه محدودشده و پایش جریان انجام دهید. عملکرد برد ساخته‌شده باید با اندازه‌گیری و آزمون تأیید شود.

## مجوزها

حقوق کتابخانه‌ها، Symbolها، Footprintها و مدل‌های سه‌بعدی ثالث ممکن است با مجوز پروژه متفاوت باشد. اعلان سازندگان و مجوز هر منبع را حفظ کنید.

</div>
<div dir="ltr" align="left">

# USB LiDAR & IMU Hardware and PCB Design

This directory contains the KiCad project, hierarchical schematics, PCB layout, custom libraries and manufacturing/assembly outputs.

## File structure

| Path / file | Description |
|---|---|
| USB-LiDAR-VL53L9.kicad_pro | Main KiCad project |
| USB-LiDAR-VL53L9.kicad_pcb | PCB layout |
| USB-LiDAR-VL53L9.kicad_sch | Top-level schematic |
| lidar.kicad_sch | LiDAR schematic sheet |
| IMU.kicad_sch | IMU schematic sheet |
| MCU.kicad_sch | MCU schematic sheet |
| power.kicad_sch | Power schematic sheet |
| USB-LiDAR-VL53L9.kicad_sym | Custom symbol library |
| USB-LiDAR-VL53L9.pretty/ | Custom footprint library |
| 3d/ | Component STEP models |
| production/ | Manufacturing, BOM and assembly outputs |
| fp-lib-table and sym-lib-table | Local KiCad library configuration |

## Hardware blocks

The design includes a VL53L9CX-family LiDAR sensor, an LSM6DSV-family IMU, an STM32C552KEU6 MCU, a USB-C interface and associated power, clock and sensor-interface circuitry. Use the schematics and component datasheets as the authority for values, pin assignments and electrical limits.

## Open the project

1. Install KiCad.
2. Open USB-LiDAR-VL53L9.kicad_pro.
3. Keep USB-LiDAR-VL53L9.pretty/ and the library table files in their relative locations.
4. Check that STEP models in 3d/ are available for 3D inspection.

Local library paths use ${KIPRJMOD}; moving library files independently can break symbol or footprint resolution.

## Pre-fabrication checks

Run schematic ERC and board DRC. Review clearances, solder mask, drill and Edge.Cuts. Verify polarized component orientation, pin 1, thermal pads and footprints against datasheets. Inspect mechanical clearances and review final Gerber/drill files in an independent viewer.

## Manufacturing outputs

The production directory includes:

- USB-LiDAR-VL53L9_gerber.zip: Gerber archive.
- USB-LiDAR-VL53L9_BOM.csv and bom.csv: bills of materials.
- positions.csv: component placement coordinates and rotations.
- designators.csv: component designator list.
- netlist.ipc: IPC-format netlist.
- assembly.html: assembly report/view.

Confirm that manufacturing outputs match the current KiCad revision; regenerate them after design changes when necessary.

## 3D model and host application

The host application generates public/models/board.glb from the PCB and STEP models. See [application/README.md](../application/README.md) for the documented export command.

## Fabrication and safety

Do not substitute components without checking datasheets. Independently inspect Gerbers before fabrication. LiDAR/IMU mounting orientation affects sensor-frame interpretation. For first power-up, use a current-limited supply and monitor current consumption. Validate the assembled board by measurement and testing.

## Licensing

Third-party libraries, symbols, footprints and 3D models may have licenses different from the project license. Preserve manufacturer notices and review each source's terms before redistribution.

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
