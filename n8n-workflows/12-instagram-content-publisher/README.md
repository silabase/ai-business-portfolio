# AI-Assisted Instagram Content Publisher

A manually triggered n8n workflow that reads an Instagram content brief from Google Sheets, drafts a caption with OpenAI, generates an image through Avalai, uploads the image to Dropbox, and creates the Instagram post through Late.

## Motion overview | نمای متحرک

![Bilingual animated overview: AI-Assisted Instagram Content Publisher | نمای متحرک دو‌زبانه: AI-Assisted Instagram Content Publisher](motion-overview.gif)

**English:** This animated diagram summarizes the main stages of the workflow.

**فارسی:** این نمای متحرک، مراحل اصلی گردش‌کار را به‌صورت خلاصه نشان می‌دهد.

## Flow

```mermaid
flowchart LR
    Manual[Manual trigger] --> Sheet[Read content queue]
    Sheet --> AI[Draft Instagram caption]
    AI --> Image[Generate image with Avalai]
    Image --> Dropbox[Upload image and create share link]
    Dropbox --> Late[Create Instagram post through Late]
```

## Requirements and setup

- n8n with the Late community node installed.
- OpenAI, Google Sheets, Dropbox and Late credentials.
- An Avalai API key for image generation.
- A Google Sheet with the content prompt and fields expected by the workflow.

1. Import `workflow.json` into n8n.
2. Assign credentials to the OpenAI, Google Sheets, Dropbox and Late nodes.
3. Replace `YOUR_GOOGLE_SHEET_ID` and `YOUR_SHEET_NAME`.
4. Replace `REPLACE_ME` in the Avalai Authorization header with an API key; use an n8n credential for production.
5. Review the Late post settings and manually execute the workflow when the brief and image are ready.

The export contains no API key, credential IDs, spreadsheet identifier or instance-specific workflow ID.

## توضیح فارسی

این ورک‌فلو با اجرای دستی، توضیح محتوا را از Google Sheets می‌خواند، با OpenAI کپشن Instagram می‌سازد، با Avalai تصویر تولید می‌کند، تصویر را در Dropbox ذخیره و لینک اشتراک را ایجاد می‌کند و سپس پست را از طریق Late آمادهٔ انتشار می‌کند.

### راه‌اندازی

1. `workflow.json` را در n8n وارد کنید.
2. نود Late و اعتبارنامه‌های OpenAI، Google Sheets و Dropbox را تنظیم کنید.
3. شناسهٔ شیت و نام برگه را جایگزین کنید.
4. کلید Avalai را در تنظیم امن n8n قرار دهید و `REPLACE_ME` را با کلید فعال جایگزین کنید.
5. تنظیمات مقصد و زمان انتشار در Late را بازبینی و ورک‌فلو را دستی اجرا کنید.

## Resume bullet

**English:** Built a manual AI-assisted Instagram publishing pipeline with n8n, OpenAI, image generation, Dropbox asset hosting and Late.

**فارسی:** ساخت خط تولید انتشار Instagram با n8n، شامل تولید کپشن با OpenAI، ساخت تصویر، بارگذاری در Dropbox و ارسال به Late.
