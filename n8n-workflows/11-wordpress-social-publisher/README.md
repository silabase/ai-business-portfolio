# Scheduled WordPress & Social Media Publisher

A daily n8n content workflow that reads a topic queue from Google Sheets, drafts and enriches an article with OpenAI and Gemini, publishes it to WordPress, writes SEO metadata, and distributes a summary through LinkedIn and Telegram.

## What it does

- Runs on the configured daily schedule (the supplied workflow is set for 8:00).
- Reads the next content topic from Google Sheets.
- Uses OpenAI to draft article content and a short social summary.
- Uses Gemini to generate a featured image and uploads it to WordPress.
- Creates the WordPress article and writes its SEO metadata.
- Publishes the social summary to LinkedIn and a configurable Telegram channel/chat.
- Updates the content queue with the publishing outcome.

## Motion overview | نمای متحرک

![Bilingual animated overview: Scheduled WordPress & Social Media Publisher | نمای متحرک دو‌زبانه: Scheduled WordPress & Social Media Publisher](motion-overview.gif)

**English:** This animated diagram summarizes the main stages of the workflow.

**فارسی:** این نمای متحرک، مراحل اصلی گردش‌کار را به‌صورت خلاصه نشان می‌دهد.

## Flow

```mermaid
flowchart LR
    Schedule[Daily schedule] --> Sheet[Read content queue]
    Sheet --> OpenAI[Draft article and summary]
    OpenAI --> Gemini[Generate featured image]
    Gemini --> WP[Publish WordPress article and SEO]
    WP --> Social[Publish to LinkedIn and Telegram]
    Social --> Update[Update content queue]
```

## Requirements and setup

- n8n with OpenAI, Gemini, WordPress, Google Sheets, LinkedIn and Telegram credentials.
- A WordPress account with permission to create posts, upload media and edit SEO metadata.
- A Google Sheet containing the content queue.

1. Import `workflow.json` into n8n.
2. Assign credentials to the matching nodes.
3. Replace `YOUR_GOOGLE_SHEET_ID`, `YOUR_SHEET_NAME`, `YOUR_WORDPRESS_SITE.example` and `YOUR_TELEGRAM_CHANNEL_ID_OR_USERNAME`.
4. Review the generated article and channel settings before enabling the schedule.

The export contains no credential IDs, real channel username, private WordPress domain or instance-specific workflow ID.

## توضیح فارسی

این ورک‌فلو هر روز از صف Google Sheets موضوع محتوا را می‌خواند، با OpenAI مقاله و خلاصهٔ شبکه‌های اجتماعی می‌سازد، با Gemini تصویر شاخص تولید می‌کند، مقاله و اطلاعات SEO را در WordPress ثبت می‌کند و خلاصه را در LinkedIn و Telegram منتشر می‌کند. نتیجه در شیت ثبت می‌شود.

### راه‌اندازی

1. `workflow.json` را در n8n وارد کنید.
2. اعتبارنامه‌های Google Sheets، OpenAI، Gemini، WordPress، LinkedIn و Telegram را وصل کنید.
3. شناسهٔ شیت، نام برگه، دامنهٔ WordPress و مقصد Telegram را جایگزین کنید.
4. قبل از فعال‌کردن زمان‌بندی روزانه، تنظیمات انتشار و مقصدها را بازبینی کنید.

## Resume bullet

**English:** Built a scheduled n8n content pipeline that drafts SEO-oriented WordPress articles, generates images with Gemini, and distributes summaries to LinkedIn and Telegram.

**فارسی:** ساخت خط تولید محتوای زمان‌بندی‌شده با n8n برای نگارش مقالهٔ سئو‌محور، تولید تصویر با Gemini و انتشار خلاصه در LinkedIn و Telegram.
