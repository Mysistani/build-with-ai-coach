# Build with AI Coach

Build a coding project with AI guidance while making key design decisions and implementing part of the work yourself. Build with AI Coach is an Agent Skill that gives you one task at a time, records who did the accepted work, and checks whether you can explain and apply a project design decision.

[فارسی](#فارسی) · [Skill instructions](SKILL.md)

## Get started

Import the `build-with-ai-coach` folder into a tool that supports Agent Skills, using that tool's installation instructions. The entry point is [`SKILL.md`](SKILL.md). In a regular chat, you can share the file and ask the assistant to follow it for your project. The coach responds in your requested language.

> Help me build a Python tool that finds data leakage in a tile-image dataset. Photos derived from the same tile share a `tile_id`. Ask me a design question first, let me write the core logic and tests, and track my contribution. I want to complete at least 40% of the accepted tasks independently.

## How coaching works

1. **Plan the phase.** Agree on tasks, owners, acceptance criteria, and a design decision to assess.
2. **Make a decision and try the task.** The coach asks a focused question and waits for your answer. For tasks you own, it starts with hints and offers more help as needed.
3. **Review the result.** The coach checks your change, a test, or its output. For the tile example, it might ask you to predict what happens when two files have different names but share a `tile_id` across training and test sets.
4. **Record progress and resume.** Review the contribution breakdown and the evidence of understanding. Ask for a copyable checkpoint to continue in another chat or tool.

## How contribution is measured

Each accepted task counts once and has equal weight. The four categories are **User**, **AI**, **Joint**, and **Unknown**. For five accepted tasks with two user tasks and one in each other category, the recorded shares are 40%, 20%, 20%, and 20%. Work in progress is excluded. By default, only tasks marked **User** count toward an independent contribution target.

The report states what was tracked and what evidence was available. A passing test verifies behavior. Attribution requires evidence of who did the work, and a user's declaration is recorded as self-reported. The architecture assessment is recorded separately as **Not assessed**, **Demonstrated with help**, or **Demonstrated independently**.

---

## فارسی

**Build with AI Coach** اسکیلی است برای ساخت پروژهٔ برنامه‌نویسی با راهنمایی هوش مصنوعی. تصمیم‌های مهم طراحی را می‌گیری و بخشی از پروژه را خودت پیاده‌سازی می‌کنی. مربی هر بار یک کار می‌دهد، سهم افراد در کارهای تأییدشده را ثبت می‌کند و می‌سنجد آیا می‌توانی یک تصمیم طراحی را توضیح بدهی و در موقعیتی تازه به کار ببری.

### شروع

پوشهٔ `build-with-ai-coach` را طبق راهنمای نصب ابزار دلخواهت به محیطی اضافه کن که از Agent Skills پشتیبانی می‌کند. فایل اصلی [`SKILL.md`](SKILL.md) است. در یک گفت‌وگوی معمولی هم می‌توانی فایل را بدهی و از دستیار بخواهی برای پروژه‌ات از دستورهای آن پیروی کند. مربی به زبان درخواستی تو پاسخ می‌دهد.

> کمکم کن یک ابزار پایتون برای تشخیص نشت داده در مجموعهٔ تصاویر کاشی بسازم. تصاویر مشتق‌شده از هر کاشی `tile_id` یکسان دارند. اول یک سؤال طراحی بپرس، بگذار منطق اصلی و تست‌ها را خودم بنویسم و سهمم را ثبت کن. می‌خواهم دست‌کم ۴۰٪ کارهای تأییدشده را مستقل انجام بدهم.

### روند کار مربی

1. **مرحله را برنامه‌ریزی کن.** روی کارها، مسئول هر کار، معیار پذیرش و یک تصمیم طراحی برای ارزیابی توافق می‌کنید.
2. **تصمیم بگیر و خودت دست به کار شو.** مربی یک سؤال مشخص می‌پرسد و منتظر پاسخ می‌ماند. برای کارهایی که مسئولشان هستی، با سرنخ شروع می‌کند و در صورت نیاز کمک بیشتری می‌دهد.
3. **نتیجه را بررسی کن.** مربی تغییر، تست یا خروجی آن را بررسی می‌کند. در مثال کاشی، ممکن است از تو بخواهد پیش‌بینی کنی اگر دو فایل با نام‌های متفاوت و `tile_id` یکسان بین مجموعه‌های آموزش و آزمون پخش شوند، چه اتفاقی می‌افتد.
4. **پیشرفت را ثبت کن و بعداً ادامه بده.** سهم‌ها و شواهد فهم معماری را مرور کن. برای ادامه در چت یا ابزار دیگر، یک خلاصهٔ قابل‌کپی درخواست کن.

### سهم هر طرف چطور محاسبه می‌شود؟

هر کار تأییدشده یک‌بار شمرده می‌شود و وزن یکسان دارد. چهار دسته داریم: **کاربر**، **هوش مصنوعی**، **مشترک** و **نامشخص**. اگر از پنج کار تأییدشده، دو کار را کاربر انجام داده باشد و در هر دستهٔ دیگر یک کار باشد، سهم‌ها به‌ترتیب ۴۰٪، ۲۰٪، ۲۰٪ و ۲۰٪ خواهند بود. کارهای در جریان در محاسبه نمی‌آیند. برای رسیدن به حداقل سهم مستقل، به‌طور پیش‌فرض فقط کارهای دستهٔ **کاربر** شمرده می‌شوند.

گزارش مشخص می‌کند چه بخش‌هایی پیگیری شده‌اند و چه شواهدی وجود دارد. تست موفق رفتار کد را تأیید می‌کند. برای تعیین سهم باید شواهدی دربارهٔ انجام‌دهندهٔ کار وجود داشته باشد و ادعای خود کاربر به‌عنوان خوداظهاری ثبت می‌شود. فهم معماری جداگانه با یکی از سه وضعیت ثبت می‌شود: **ارزیابی‌نشده**، **با کمک نشان داده شده** یا **مستقل نشان داده شده**.
