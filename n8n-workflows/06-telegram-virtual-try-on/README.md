# AI Virtual Try-On Assistant for Telegram

An n8n workflow that accepts a clothing photo in Telegram, sends it to an external image-generation API, polls the generation job, and returns the generated try-on image to the same Telegram chat.

## What it does

- Receives a Telegram message and checks whether it includes a photo.
- Downloads the highest-resolution photo from Telegram and prepares it as base64 input.
- Submits a virtual try-on prompt to the configured Metis image-generation API.
- Polls the job until it completes, then sends the result image to Telegram.
- Asks the user to send a clothing photo when a message has no photo.

The input image is sent to the external image-generation provider. Do not use photos without the subject's permission.

## Motion overview | نمای متحرک

![Bilingual animated overview: AI Virtual Try-On Assistant for Telegram | نمای متحرک دو‌زبانه: AI Virtual Try-On Assistant for Telegram](motion-overview.gif)

**English:** This animated diagram summarizes the main stages of the workflow.

**فارسی:** این نمای متحرک، مراحل اصلی گردش‌کار را به‌صورت خلاصه نشان می‌دهد.

## Flow

```mermaid
flowchart LR
    TG[Telegram Trigger] --> Photo{Photo received?}
    Photo -->|No| Help[Ask for a clothing photo]
    Photo -->|Yes| Download[Download Telegram photo]
    Download --> Encode[Encode image]
    Encode --> Submit[Submit try-on job]
    Submit --> Wait[Poll job status]
    Wait --> Result[Get result image URL]
    Result --> Send[Send result photo in Telegram]
```

## Requirements and setup

1. Import `workflow.json` into n8n.
2. Assign one Telegram bot credential to **Telegram Trigger**, **Download Clothing Photo**, **Ask for a Clothing Photo**, and **Send Try-On Result**.
3. Configure the Metis API token in the `Authorization` header on both HTTP Request nodes by replacing `REPLACE_ME`. For production, store the token in an n8n credential rather than committing it in a workflow export.
4. Verify the provider endpoint and model settings for your account.
5. Activate the workflow and send a clear clothing photo.

The export contains no Bale nodes, credential IDs, real API token, or instance-specific workflow ID. Telegram's Send Photo node retrieves the result from the provider's image URL.

## توضیح فارسی

این ورک‌فلو عکس لباس را از Telegram می‌گیرد، آن را برای سرویس تولید تصویر Metis می‌فرستد، وضعیت ساخت تصویر را پیگیری می‌کند و پیش‌نمایش پرو مجازی را به همان گفت‌وگوی Telegram برمی‌گرداند. اگر پیام بدون عکس باشد، از کاربر می‌خواهد عکس واضح یک لباس بفرستد. تصویر ورودی به سرویس خارجی ارسال می‌شود؛ برای عکس دیگران باید اجازه داشته باشید.

### راه‌اندازی

1. `workflow.json` را در n8n وارد کنید.
2. اعتبارنامهٔ یکسان Telegram را به Trigger، دانلود عکس، پیام راهنما و ارسال نتیجه وصل کنید.
3. `REPLACE_ME` را در هدر هر دو نود HTTP با توکن API خود جایگزین کنید؛ در انتشار عمومی توکن واقعی را وارد نکنید.
4. نشانی سرویس و مدل را با حساب Metis خود تطبیق دهید.
5. ورک‌فلو را فعال و یک عکس واضح لباس ارسال کنید.

## Resume bullet

**English:** Built a Telegram-based virtual try-on workflow with n8n, image upload handling, asynchronous AI image generation and result delivery.

**فارسی:** ساخت ورک‌فلو پرو مجازی در Telegram با n8n، دریافت و آماده‌سازی تصویر لباس، پیگیری تولید تصویر هوشمند و ارسال نتیجه.

