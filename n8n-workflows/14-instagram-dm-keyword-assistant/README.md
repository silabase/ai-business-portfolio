# Instagram DM Keyword Response Assistant

An n8n workflow that receives Instagram messaging events through a webhook, checks incoming messages for configured keywords, and sends a matching reply through a messaging API.

## What it does
- Accepts inbound webhook events and filters messaging events.
- Extracts sender, account, and message text.
- Matches configurable Persian keywords and sends a response for a match.
- Stores a minimal workflow static-data record for the response path.

## Motion overview | نمای متحرک

![Bilingual animated overview: Instagram DM Keyword Response Assistant | نمای متحرک دو‌زبانه: Instagram DM Keyword Response Assistant](motion-overview.gif)

**English:** This animated diagram summarizes the main stages of the workflow.

**فارسی:** این نمای متحرک، مراحل اصلی گردش‌کار را به‌صورت خلاصه نشان می‌دهد.

## Setup
1. Import `workflow.json` into n8n.
2. Configure the Instagram messaging provider to call the n8n webhook and map its event payload to the fields used in the workflow.
3. Add the provider API key as a credential or secret; replace the placeholder before activation.
4. Replace sample response links and keywords with content you own. Verify consent, provider policies, and webhook verification requirements before production use.

## Limitations
This is a keyword reply prototype, not an official Meta integration. The supplied export depends on the incoming provider payload and Sendbox-style send-message API. The conversation record is workflow static data and is not a durable CRM or database.

## توضیح فارسی
این گردش‌کار پیام ورودی دایرکت اینستاگرام را از طریق وب‌هوک می‌گیرد، نوع رویداد را بررسی می‌کند، متن را با کلیدواژه‌های تعریف‌شده تطبیق می‌دهد و پاسخ مناسب را از API سرویس پیام‌رسان می‌فرستد. برای ارائه، کلیدواژه‌ها و متن پاسخ را با نمونه‌های واقعی و مجاز خودتان جایگزین کنید. اتصال پیام‌رسان و قالب دقیق payload باید با سرویس واقعی شما هماهنگ شود.

### نکات ارائه
- **نام رزومه‌ای:** Instagram DM Keyword Response Assistant
- **خلاصه:** طراحی اتوماسیون پاسخ‌گویی مبتنی بر کلیدواژه برای پیام‌های دایرکت، با دریافت رویداد وب‌هوک، فیلتر پیام و ارسال پاسخ خودکار.
- **فناوری‌ها:** n8n, Webhooks, JavaScript, Messaging API
