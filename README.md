🎭 VibeZone — Truth or Dare

VibeZone یک بازی آنلاین چندنفره‌ی حقیقت یا جرأت است که برای بازی با دوستان از راه دور طراحی شده.
بازیکنان می‌توانند یک اتاق بسازند، دوستان خود را با کد اتاق دعوت کنند و به‌صورت آنلاین با یکدیگر بازی کنند.

---

✨ Features

- 🏠 ساخت اتاق بازی
  
  - ایجاد یک Room جدید توسط Host
  - تولید کد اختصاصی برای اتاق
  - امکان دعوت دوستان با استفاده از کد اتاق

- 🚪 ورود به اتاق
  
  - ورود بازیکنان با Room Code
  - نمایش لیست بازیکنان حاضر در اتاق

- 🎮 سیستم بازی حقیقت یا جرأت
  
  - انتخاب بین Truth و Dare
  - نمایش کارت سؤال یا چالش
  - مشخص شدن بازیکن نوبتی
  - سیستم Round برای مدیریت مراحل بازی

- ⏱️ تایمر بازی
  
  - نمایش زمان باقی‌مانده برای انجام هر چالش
  - نمایش Progress Bar مربوط به زمان

- 🏆 سیستم امتیازدهی
  
  - دریافت امتیاز برای انجام موفق چالش
  - امکان Skip کردن چالش با کسر امتیاز
  - رأی Host برای تأیید انجام شدن جرأت
  - نمایش جدول امتیازات بازیکنان

- 💬 چت گروهی
  
  - امکان ارسال پیام بین بازیکنان داخل اتاق
  - محدودیت طول پیام برای جلوگیری از پیام‌های بیش از حد طولانی

- 🌐 پشتیبانی چندزبانه
  
  - امکان تغییر زبان رابط کاربری
  - استفاده از "data-i18n" برای مدیریت متن‌های قابل ترجمه

- 🌙 Dark Mode
  
  - امکان تغییر Theme از طریق رابط کاربری

- 📱 Responsive Design
  
  - طراحی مناسب برای استفاده در دسکتاپ و موبایل
  - منوی Hamburger برای نمایش بهتر در صفحات کوچک

- 🏁 صفحه پایان بازی
  
  - نمایش برنده
  - نمایش امتیاز نهایی بازیکنان
  - امکان شروع یک بازی جدید

---

website:
https://javani86.github.io/VibeZone/

---
🖥️ Game Flow

روند کلی بازی به این شکل است:

Lobby
  │
  ├── Create Room
  │       │
  │       ▼
  │   Waiting Room
  │       │
  │       ▼
  │    Start Game
  │       │
  │       ▼
  │   Choose Truth / Dare
  │       │
  │       ▼
  │     Card
  │       │
  │       ├── Done
  │       ├── Skip
  │       └── Host Vote
  │
  ▼
Next Player
  │
  ▼
Game End
  │
  ▼
Final Scores

---

🧩 Screens

🏠 Lobby

صفحه اصلی بازی که بازیکن می‌تواند:

- نام خود را وارد کند
- اتاق جدید بسازد
- یا با Room Code وارد یک اتاق موجود شود

---

⏳ Waiting Room

بعد از ساخت اتاق، Host وارد Lobby انتظار می‌شود.

در این صفحه:

- کد اتاق نمایش داده می‌شود
- بازیکنان حاضر نمایش داده می‌شوند
- امکان Copy کردن Room Code وجود دارد
- Host بعد از آماده شدن بازیکنان می‌تواند بازی را شروع کند

---

🎭 Game Screen

صفحه اصلی بازی شامل:

- بازیکن فعلی
- شماره Round
- Timer
- انتخاب Truth یا Dare
- کارت سؤال یا چالش
- سیستم امتیازدهی
- چت گروهی

---

🏆 End Screen

در پایان بازی:

- نام برنده نمایش داده می‌شود
- امتیاز برنده نمایش داده می‌شود
- امتیاز تمام بازیکنان نمایش داده می‌شود
- امکان شروع بازی جدید وجود دارد

---

🛠️ Technologies

این پروژه با تکنولوژی‌های زیر ساخته شده است:

Technology| Usage
HTML5| ساختار صفحات
CSS3| طراحی و Responsive UI
JavaScript| منطق بازی و تعاملات
Supabase| Backend / Online Game Data
Supabase JS| ارتباط JavaScript با Supabase

---

📁 Project Structure

VibeZone/
│
├── index.html
├── game.html
│
├── style.css
├── game.css
│
├── script.js
├── game.js
├── i18n.js
│
└── README.md

توضیح فایل‌ها

"index.html"
صفحه اصلی پروژه.

"game.html"
رابط اصلی بازی Truth or Dare و شامل Lobby، Waiting Room، Game و End Screen.

"style.css"
استایل‌های عمومی پروژه.

"game.css"
استایل‌های مربوط به بخش بازی.

"script.js"
منطق عمومی سایت و قابلیت‌هایی مثل Theme و Navigation.

"game.js"
منطق اصلی بازی، Room، بازیکنان، نوبت‌ها، امتیازات، کارت‌ها و چت.

"i18n.js"
مدیریت متن‌ها و سیستم چندزبانه.

---

🔐 Room System

هر بازی در یک Room جداگانه انجام می‌شود.

Host ابتدا یک Room ایجاد می‌کند و یک کد اختصاصی دریافت می‌کند.

سپس سایر بازیکنان می‌توانند با استفاده از همان کد وارد اتاق شوند.

Host
 │
 └── Create Room
        │
        ▼
    Room Code
        │
   ┌────┴────┐
   ▼         ▼
Player 1   Player 2
   │         │
   └────┬────┘
        ▼
     Game Room

---

🎯 Scoring System

سیستم امتیازدهی بازی به بازیکنان انگیزه می‌دهد که چالش‌ها را انجام دهند.

- انجام موفق Challenge → +3 امتیاز
- رد کردن Challenge → -1 امتیاز
- تأیید انجام جرأت توسط Host → ثبت نتیجه
- در پایان، بازیکنی که بیشترین امتیاز را داشته باشد برنده است.

---

💬 Chat

هر Room دارای یک Group Chat اختصاصی است.

بازیکنان می‌توانند در هنگام بازی با یکدیگر پیام ارسال کنند.

حداکثر طول هر پیام:

200 characters

---

🌐 Internationalization

متن‌های رابط کاربری با استفاده از "data-i18n" مدیریت می‌شوند.

برای مثال:

<h1 data-i18n="game_title">
  حقیقت یا جرأت
</h1>

این ساختار امکان اضافه کردن زبان‌های بیشتر را در آینده ساده‌تر می‌کند.

---

🌙 Theme

VibeZone دارای قابلیت تغییر Theme است.

کاربر می‌تواند از طریق دکمه Theme بین حالت‌های مختلف رابط کاربری جابه‌جا شود.

---

🚀 Getting Started

1. Clone the repository

git clone YOUR_REPOSITORY_URL

2. وارد پوشه پروژه شوید

cd VibeZone

3. اجرای پروژه

از آنجا که پروژه با HTML/CSS/JavaScript ساخته شده، می‌توانید آن را با یک Local Server اجرا کنید.

برای مثال با VS Code و افزونه Live Server:

Right Click → Open with Live Server

---

⚙️ Supabase Configuration

پروژه برای قابلیت‌های آنلاین از Supabase استفاده می‌کند.

قبل از اجرای کامل بخش Multiplayer باید پروژه Supabase را ایجاد و تنظیمات موردنیاز را در کد پروژه قرار دهید.

همچنین باید ساختار Database و دسترسی‌های لازم برای Room، Players، Messages و Game State تنظیم شوند.

«اطلاعات حساس مانند API Secret یا Service Role Key نباید داخل Repository عمومی GitHub قرار بگیرند.»

---

🔮 Future Improvements

برخی قابلیت‌هایی که می‌توانند در نسخه‌های آینده اضافه شوند:

- [ ] سیستم Login / Register
- [ ] پروفایل بازیکنان
- [ ] Avatar برای بازیکنان
- [ ] سیستم Friend
- [ ] تاریخچه بازی‌ها
- [ ] Leaderboard
- [ ] دسته‌بندی‌های مختلف Truth & Dare
- [ ] اضافه کردن سؤال‌ها و چالش‌های بیشتر
- [ ] Room Settings
- [ ] قابلیت Private Room
- [ ] Voice Chat
- [ ] انیمیشن‌های بیشتر
- [ ] بهبود UI/UX موبایل
- [ ] PWA / نصب به‌عنوان اپلیکیشن

---

📌 Project Status

«🚧 In Development»

پروژه در حال توسعه است و ممکن است برخی قابلیت‌ها هنوز کامل نشده باشند یا در نسخه‌های آینده تغییر کنند.

---

👨‍💻 Developer

Developed with ❤️ as part of the VibeZone project.

---

📄 License

This project is currently for educational and development purposes.


