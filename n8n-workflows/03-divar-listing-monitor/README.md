# Divar Listing Monitor & Telegram Alerts

An n8n workflow that checks a Divar listing page on a schedule, extracts listing details, applies configurable price and result limits, and sends matching listings to Telegram.

## What it does

- Runs every 30 minutes.
- Fetches a configured Divar page and extracts listing title, price, seller/agency text and link.
- Applies the minimum/maximum price and result-count settings in the filtering code.
- Sends matching listings to a configured Telegram chat.

The extraction depends on Divar's page structure and may need maintenance if the site changes. This workflow does not use an official Divar API.

## Motion overview | نمای متحرک

![Bilingual animated overview: Divar Listing Monitor & Telegram Alerts | نمای متحرک دو‌زبانه: Divar Listing Monitor & Telegram Alerts](motion-overview.gif)

**English:** This animated diagram summarizes the main stages of the workflow.

**فارسی:** این نمای متحرک، مراحل اصلی گردش‌کار را به‌صورت خلاصه نشان می‌دهد.

## Flow

```mermaid
flowchart LR
    Schedule[Every 30 minutes] --> Fetch[Fetch Divar page]
    Fetch --> Extract[Extract listing data]
    Extract --> Filter[Filter and format]
    Filter --> TG[Send Telegram alerts]
```

## Setup

1. Import `workflow.json` into n8n.
2. Assign a Telegram bot credential to **Send Listing Alerts**.
3. Replace `YOUR_TELEGRAM_CHAT_ID` with the target chat ID.
4. Set the Divar search URL in **HTTP Request**.
5. Review the price and result limits in **Filter and Format Listings**.
6. Activate the workflow after configuring the schedule and credentials.

The public export has no credential IDs, chat ID or instance-specific workflow ID.

## توضیح فارسی

این ورک‌فلو هر ۳۰ دقیقه صفحهٔ جست‌وجوی Divar را دریافت می‌کند، عنوان و قیمت آگهی‌ها را استخراج می‌کند، بازهٔ قیمت و تعداد نتایج را اعمال می‌کند و آگهی‌های منتخب را در گفت‌وگوی Telegram می‌فرستد. استخراج به ساختار صفحهٔ Divar وابسته است و در صورت تغییر سایت باید به‌روزرسانی شود.

### راه‌اندازی

1. `workflow.json` را در n8n وارد کنید.
2. اعتبارنامهٔ ربات تلگرام را به **Send Listing Alerts** وصل کنید.
3. `YOUR_TELEGRAM_CHAT_ID` و نشانی جست‌وجوی Divar را تنظیم کنید.
4. حدود قیمت و تعداد آگهی‌ها را در **Filter and Format Listings** بازبینی کنید.
5. پس از تنظیم زمان‌بندی و اعتبارنامه، ورک‌فلو را فعال کنید.

## Resume bullet

**English:** Built a scheduled n8n workflow that extracts and filters Divar listings and delivers price-qualified alerts to Telegram.

**فارسی:** ساخت ورک‌فلو زمان‌بندی‌شده با n8n برای استخراج و فیلتر آگهی‌های Divar و ارسال هشدارهای متناسب با بازهٔ قیمت در Telegram.
