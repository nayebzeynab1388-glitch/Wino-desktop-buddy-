# Wino · وینو

**English** · [فارسی](#فارسی)

A calm 3D desktop companion for Windows. Wino sits in the corner of your screen and gently reminds you to drink water, rest your eyes, stand up and stretch, and helps you study with a focus timer. Free, offline, and your data never leaves your computer.

## Features

- **Smart reminders**: water, eye breaks (20-20-20 rule), movement, sleep, and your own custom reminders.
- **Doesn't get in your way**: it goes quiet automatically when you watch a movie or play a game (fullscreen), and it stays silent while you're away from the computer.
- **Real break detection**: if you get up and step away for 5+ minutes, Wino notices, counts it as a break and restarts its timers.
- **Study timer** (Pomodoro) with a character that sits and studies with you, plus ambient sounds.
- **Daily summary**: time at the computer, number of breaks, water, stretches, focus minutes, and your streak of regular-break days.
- **Quick tools**: 30-second breathing, desk stretches, countdown timers, quick notes, deadlines.
- **Your own character**: drop in any `.glb` / `.gltf` 3D model.
- **Light and private**: frameless transparent window, always-on-top (optional), click-through mode, edge snapping, system-tray icon. No account, no internet needed.
- **Bilingual**: English and Persian (فارسی), switch any time in *Settings → General → Language*.

## Install (Windows 10 / 11, 64-bit)

1. Go to the [**Releases**](../../releases) page and download `Wino Setup.exe`.
2. Double-click it and follow the installer.
3. If Windows shows **"Windows protected your PC"**, click **More info → Run anyway**. This warning appears for any app without a paid code-signing certificate; it does not mean the app is unsafe. The full source code is in this repository.

## Using Wino

| Action | How |
| --- | --- |
| Open the panel | Click the character |
| Move the character | Drag it anywhere on the screen |
| Show / hide Wino | `Ctrl + Shift + N` (changeable in Settings) |
| Hide it to the tray | The *Hide* button, or close the window |
| Quit completely | Right-click the tray icon (next to the clock) → *Quit* |
| Interact in click-through mode | Hold `Alt` |

## Build from source

You need [Node.js](https://nodejs.org/) 18 or newer (LTS recommended).

```bash
npm install
npm run dev        # run in development
npm run build:win  # build the installer -> release/Wino Setup.exe
```

## Adding translations

All UI texts are written in the code as `tr('Persian text')`, and the English version lives in `src/services/en.ts`. To add a new text, write it with `tr()` and add its translation to that file. A missing translation simply falls back to the Persian text.

## Credits and license

Made by **[YOUR NAMES HERE]**.
License: **[CHOOSE A LICENSE, e.g. MIT]**. See the `LICENSE` file.
3D models, sounds and images may have their own licenses; check them before redistributing.

---

<a id="فارسی"></a>

<div dir="rtl" align="right">

# وینو (Wino)

[English](#wino--وینو) · **فارسی**

یه همراه سه‌بعدی آرام برای دسکتاپ ویندوز. وینو گوشه‌ی صفحه‌ت می‌شینه و به‌آرومی یادآوری می‌کنه آب بخوری، به چشم‌هات استراحت بدی، بلند بشی و بدنت رو کش بدی، و موقع درس‌خوندن با تایمر تمرکز کمکت می‌کنه. رایگانه، بدون اینترنت کار می‌کنه و اطلاعاتت از کامپیوترت بیرون نمی‌ره.

## امکانات

- **یادآورهای هوشمند:** آب، استراحت چشم (قانون ۲۰-۲۰-۲۰)، حرکت، خواب و یادآورهای شخصی خودت.
- **مزاحم نمی‌شه:** وقتی فیلم می‌بینی یا بازی می‌کنی (حالت تمام‌صفحه) خودش ساکت می‌شه و وقتی پای سیستم نیستی هم اعلان نمی‌ده.
- **تشخیص استراحت واقعی:** اگه بیشتر از ۵ دقیقه از سیستم دور بشی، وینو می‌فهمه، یه استراحت ثبت می‌کنه و تایمرها رو دوباره شروع می‌کنه.
- **تایمر مطالعه** (پومودورو) با کاراکتری که کنارت درس می‌خونه، به‌همراه صداهای محیطی.
- **گزارش روزانه:** زمان پشت سیستم، تعداد استراحت‌ها، آب، حرکت، دقیقه‌های تمرکز و تعداد روزهای پشت‌سرهمِ استراحت منظم.
- **ابزارهای سریع:** تنفس ۳۰ ثانیه‌ای، کشش پشت میز، تایمر معکوس، یادداشت سریع و ددلاین.
- **کاراکتر خودت:** هر مدل سه‌بعدی `.glb` یا `.gltf` رو می‌تونی جایگزین کنی.
- **سبک و خصوصی:** پنجره‌ی شفاف بدون قاب، همیشه بالا (اختیاری)، حالت عبور موس، چسبیدن به لبه‌ها و آیکون سینی ویندوز. نه حساب کاربری می‌خواد، نه اینترنت.
- **دوزبانه:** فارسی و English؛ هر وقت خواستی از *تنظیمات ← عمومی ← زبان* عوضش کن.

## نصب (ویندوز ۱۰ و ۱۱، ۶۴ بیتی)

1. به صفحه‌ی [**Releases**](../../releases) برو و فایل `Wino Setup.exe` رو دانلود کن.
2. دابل‌کلیک کن و مراحل نصب رو جلو ببر.
3. اگه ویندوز هشدار **«Windows protected your PC»** نشون داد، روی **More info** و بعد **Run anyway** بزن. این هشدار برای هر برنامه‌ای که گواهی امضای دیجیتال پولی نداره میاد و به معنی ناامن بودن برنامه نیست. کد کامل برنامه هم توی همین مخزن هست.

## طرز استفاده

| کار | چطوری |
| --- | --- |
| باز کردن پنل | روی کاراکتر کلیک کن |
| جابه‌جایی کاراکتر | بگیر و هرجای صفحه ببر |
| نمایش / مخفی کردن | `Ctrl + Shift + N` (از تنظیمات قابل تغییره) |
| مخفی کردن در سینی | دکمه‌ی «مخفی» یا بستن پنجره |
| خروج کامل | راست‌کلیک روی آیکون سینی (کنار ساعت) ← خروج |
| تعامل در حالت عبور موس | کلید `Alt` رو نگه دار |

## ساخت از روی سورس

به [Node.js](https://nodejs.org/) نسخه‌ی ۱۸ یا بالاتر نیاز داری (نسخه‌ی LTS پیشنهاد می‌شه).

```bash
npm install
npm run dev        # اجرا در حالت توسعه
npm run build:win  # ساخت فایل نصب -> release/Wino Setup.exe
```

## افزودن ترجمه

همه‌ی متن‌های برنامه توی کد به شکل `tr('متن فارسی')` نوشته شدن و نسخه‌ی انگلیسی‌شون توی `src/services/en.ts` هست. برای متن جدید، اون رو با `tr()` بنویس و ترجمه‌ش رو به همون فایل اضافه کن. اگه ترجمه‌ای نباشه، همون متن فارسی نشون داده می‌شه.

## سازندگان و مجوز

ساخته‌شده توسط **[اسم شما دو نفر]**.
مجوز: **[یه مجوز انتخاب کنید، مثلاً MIT]**؛ فایل `LICENSE` رو ببینید.
مدل‌های سه‌بعدی، صداها و تصویرها ممکنه مجوز جدا داشته باشن؛ قبل از بازپخش بررسی‌شون کن.

</div>
