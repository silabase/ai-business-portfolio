# Google Sheets to Telegram Broadcast Automation

An n8n workflow that reads a prepared broadcast queue from Google Sheets, sends each message to an opted-in Telegram chat, and marks successful rows as sent so a later manual run skips them.

## Sheet format

| telegram_chat_id | text | delivery_status |
| --- | --- | --- |
| Chat ID from Telegram | Message to send | blank or `sent` |

Telegram bots cannot start a conversation using a phone number. Each recipient must first start the bot or otherwise have an available Telegram chat ID, and should have opted in to receive messages.

## Motion overview | نمای متحرک

![Bilingual animated overview: Google Sheets to Telegram Broadcast Automation | نمای متحرک دو‌زبانه: Google Sheets to Telegram Broadcast Automation](motion-overview.gif)

**English:** This animated diagram summarizes the main stages of the workflow.

**فارسی:** این نمای متحرک، مراحل اصلی گردش‌کار را به‌صورت خلاصه نشان می‌دهد.

## Flow

```mermaid
flowchart LR
    Manual[Manual trigger] --> Read[Read broadcast queue]
    Read --> Sent{Already sent?}
    Sent -->|Yes| Skip[Skip row]
    Sent -->|No| TG[Send Telegram message]
    TG --> Mark[Mark row as sent]
```

## Setup

1. Import `workflow.json` into n8n.
2. Assign Google Sheets credentials to **Read Broadcast Queue** and **Mark Message as Sent**.
3. Assign a Telegram credential to **Send Telegram Message**.
4. Replace `YOUR_GOOGLE_SHEET_ID` and `YOUR_SHEET_NAME` with the target sheet and tab.
5. Use the required sheet columns above and enter only chats that are eligible to receive the message.
6. Run manually. Rows marked `sent` are skipped on later runs; failed sends are not marked sent.

For large queues, add pacing to stay within Telegram delivery limits. The workflow contains no Bale API, bot IDs, API keys, credential IDs or private sheet identifiers.

## توضیح فارسی

این ورک‌فلو صف پیام‌ها را از Google Sheets می‌خواند، برای شناسهٔ چت تلگرام هر ردیف پیام می‌فرستد و پس از ارسال موفق وضعیت را `sent` می‌کند. در اجرای بعدی ردیف‌های ارسال‌شده را رد می‌کند.

ربات تلگرام نمی‌تواند فقط با شمارهٔ موبایل به مخاطب پیام آغاز کند؛ گیرنده باید ابتدا ربات را شروع کرده باشد و شناسهٔ چت او در شیت ثبت شده باشد. فقط برای افرادی پیام بفرستید که دریافت پیام را پذیرفته‌اند.

### راه‌اندازی

1. `workflow.json` را در n8n وارد کنید.
2. اعتبارنامهٔ Google Sheets و Telegram را به نودهای مربوط متصل کنید.
3. `YOUR_GOOGLE_SHEET_ID` و `YOUR_SHEET_NAME` را تنظیم کنید.
4. ستون‌های `telegram_chat_id`، `text` و `delivery_status` را در شیت بسازید.
5. ورک‌فلو را دستی اجرا کنید. ردیف‌های `sent` دوباره ارسال نمی‌شوند.

## Resume bullet

**English:** Built an opt-in Telegram broadcast workflow with n8n and Google Sheets, including per-recipient delivery status and duplicate-send prevention.

**فارسی:** ساخت سامانهٔ ارسال پیام Telegram با n8n و Google Sheets، همراه با ثبت وضعیت ارسال و جلوگیری از ارسال تکراری.
