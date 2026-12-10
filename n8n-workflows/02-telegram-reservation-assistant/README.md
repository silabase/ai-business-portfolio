# Telegram Reservation Request Assistant

A Persian-language n8n assistant that guides a user through a reservation request, asks for consent before collecting contact details, replies in Telegram, and notifies an administrator through Telegram.

## What it does

- Receives Telegram text messages and maintains a per-user, ten-message conversation window.
- Uses an OpenAI-backed agent to understand reservation requests and answer other questions.
- Asks for consent before requesting a full name and mobile number.
- Sends a confirmation to the user and forwards a completed request to a configured Telegram admin chat.

This is a reservation request intake flow. It does not check availability, create a confirmed booking, validate a phone number, or store reservations in a database.

## Motion overview | نمای متحرک

![Bilingual animated overview: Telegram Reservation Request Assistant | نمای متحرک دو‌زبانه: Telegram Reservation Request Assistant](motion-overview.gif)

**English:** This animated diagram summarizes the main stages of the workflow.

**فارسی:** این نمای متحرک، مراحل اصلی گردش‌کار را به‌صورت خلاصه نشان می‌دهد.

## Flow

```mermaid
flowchart LR
    TG[Telegram Trigger] --> Agent[Reservation Assistant]
    Model[OpenAI Chat Model] --> Agent
    Memory[Conversation Memory] --> Agent
    Agent --> Format[Format Reservation Messages]
    Format --> Reply[Telegram Reply]
    Format --> If[Reservation Submitted?]
    If -->|true| Admin[Notify Reservation Admin]
```

## Requirements

- n8n with LangChain AI Agent, OpenAI Chat Model and Simple Memory nodes.
- A Telegram bot credential assigned to **Telegram Trigger**, **Telegram Reply** and **Notify Reservation Admin**.
- An OpenAI credential assigned to **OpenAI Chat Model**.
- A public HTTPS n8n URL for Telegram webhook delivery.

## Setup

1. Import `workflow.json` into n8n.
2. Assign the same Telegram bot credential to the trigger, user reply and admin notification nodes.
3. Assign an OpenAI credential to **OpenAI Chat Model**.
4. Replace `[نام کسب‌وکار]` in the agent prompt.
5. Replace `YOUR_TELEGRAM_ADMIN_CHAT_ID` with the Telegram chat ID that should receive reservation requests.
6. Configure n8n's public webhook URL, activate the workflow, and send a test message. The test is not included in this repository.

The workflow export contains no bot token, credential IDs, webhook path or instance-specific workflow ID.

## Persian overview

این ورک‌فلو درخواست رزرو را در تلگرام دریافت می‌کند، با کمک OpenAI گفت‌وگو را مدیریت می‌کند، پیش از دریافت اطلاعات تماس رضایت می‌گیرد، برای کاربر پیام تأیید می‌فرستد و درخواست تکمیل‌شده را به گفت‌وگوی مدیر در تلگرام اعلام می‌کند. این جریان فقط درخواست را دریافت و اعلام می‌کند؛ موجودی یا زمان‌های آزاد را بررسی نمی‌کند و رزرو قطعی انجام نمی‌دهد.

### راه‌اندازی

1. `workflow.json` را در n8n وارد کنید.
2. اعتبارنامهٔ یکسان تلگرام را به نودهای **Telegram Trigger**، **Telegram Reply** و **Notify Reservation Admin** وصل کنید.
3. اعتبارنامهٔ OpenAI را به **OpenAI Chat Model** وصل کنید.
4. `[نام کسب‌وکار]` و `YOUR_TELEGRAM_ADMIN_CHAT_ID` را با مقادیر مناسب جایگزین کنید.
5. نشانی HTTPS عمومی n8n را تنظیم، ورک‌فلو را فعال و با یک پیام آزمایشی بررسی کنید.

## Resume bullet

**English:** Built a Telegram reservation-request assistant with n8n and OpenAI, including consent-aware contact collection, conversation memory, user replies and admin notifications.

**فارسی:** ساخت دستیار دریافت درخواست رزرو در Telegram با n8n و OpenAI، شامل اخذ رضایت برای اطلاعات تماس، حافظهٔ مکالمه و اعلان به مدیر.

## نکات ارائه

- **نام رزومه‌ای:** Telegram Reservation Request Assistant
- **خلاصه:** A Persian-language n8n assistant that guides a user through a reservation request, asks for consent before collecting contact details, replies in Telegram, and notifies an administrator through Telegram.
- **فناوری‌ها:** n8n, Telegram Bot API, OpenAI, JavaScript

