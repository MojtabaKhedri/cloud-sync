<div dir="rtl">

# Cloud Sync

این مخزن برای جابه‌جایی فایل‌ها بین ویندوز و محیط ابری Codex است. هر تغییری که از یک سمت به GitHub بفرستی، از سمت دیگر قابل دریافت است.

## در ویندوز

1. در **GitHub Desktop**، از **File → Clone repository** مخزن **MojtabaKhedri/cloud-sync** را انتخاب کن.
2. برای دریافت آخرین فایل‌ها، **Fetch origin** و سپس در صورت نمایش **Pull origin** را بزن.
3. فایل‌ها را در پوشهٔ محلی مخزن بگذار. در GitHub Desktop تغییرات را مرور کن، **Commit to main** را بزن و با **Push origin** آن‌ها را بفرست.

## در محیط ابری

ترمینال را در پوشهٔ مخزن باز کن و پیش از شروع کار آخرین تغییرات را بگیر:

</div>

```bash
git pull --ff-only origin main
```

<div dir="rtl">

بعد از ذخیره و مرور تغییرات، فایل‌های موردنظر را کامیت کن و به شاخهٔ `main` بفرست:

</div>

```bash
git push origin HEAD:main
```

<div dir="rtl">

مخزن عمومی است. رمزها، توکن‌ها و فایل‌های شخصی را اینجا قرار نده.

</div>
