# YouTube Video Summarizer Bot for Telegram

Send a YouTube URL to a Telegram bot to retrieve its transcript, generate a Persian summary and key takeaways, and receive the result in the same chat.

## Motion overview | نمای متحرک

![Bilingual animated overview: YouTube Video Summarizer Bot for Telegram | نمای متحرک دو‌زبانه: YouTube Video Summarizer Bot for Telegram](motion-overview.gif)

**English:** This animated diagram summarizes the main stages of the workflow.

**فارسی:** این نمای متحرک، مراحل اصلی گردش‌کار را به‌صورت خلاصه نشان می‌دهد.

## Workflow
Telegram Trigger → URL validation and video ID extraction → Supadata transcript API → transcript cleanup and length cap → OpenAI Persian summary → formatted Telegram reply.

## Setup
1. Import `workflow.json` into n8n.
2. Configure Telegram bot credentials and an OpenAI credential.
3. Add a Supadata API key to the transcript request header (`x-api-key`) using an n8n credential/secret instead of committing it.
4. Check the transcript API language and plan limits for your use case, then activate the workflow.

## Limitations
A summary requires an available transcript and is capped to approximately 12,000 transcript characters. The workflow currently requests an English transcript and asks the model to summarize in Persian. The export uses placeholder credentials and is inactive until configured.

## توضیح فارسی
کاربر لینک یوتیوب را به ربات تلگرام می‌فرستد. گردش‌کار شناسهٔ ویدیو را استخراج می‌کند، متن ویدیو را از سرویس Supadata می‌گیرد، متن را پاک‌سازی و کوتاه می‌کند، سپس خلاصه و نکات کلیدی فارسی را با OpenAI می‌سازد و در همان گفت‌وگوی تلگرام می‌فرستد.

### نکات ارائه
- **نام رزومه‌ای:** YouTube Video Summarizer Bot for Telegram
- **خلاصه:** ساخت ربات تلگرام برای دریافت لینک یوتیوب، استخراج زیرنویس، خلاصه‌سازی فارسی با هوش مصنوعی و ارسال نکات کلیدی.
- **فناوری‌ها:** n8n, Telegram Bot API, Supadata API, OpenAI, JavaScript
