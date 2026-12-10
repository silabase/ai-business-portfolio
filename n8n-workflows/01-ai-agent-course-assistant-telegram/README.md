# AI Assistant for Agent-Building Support & Course Inquiries (Telegram)

A Persian-language n8n chatbot template that answers questions about building AI agents and responds to course inquiries. Telegram is used for both incoming messages and replies; OpenAI powers the agent.

## Motion overview | نمای متحرک

![Bilingual animated overview of the Telegram AI assistant | نمای متحرک دو‌زبانهٔ دستیار هوشمند تلگرام](telegram-ai-assistant-flow.gif)

**English:** A user sends a message to the Telegram bot. The OpenAI-powered assistant prepares a response, and the bot replies in the same chat. Course inquiries receive a clear note that details are pending. Contact information is not stored or followed up in this version.

**فارسی:** کاربر به ربات تلگرام پیام می‌دهد. دستیار مبتنی بر OpenAI پاسخ را آماده می‌کند و ربات در همان گفت‌وگو جواب می‌دهد. در پرسش‌های مربوط به دوره، اعلام‌نشدن جزئیات توضیح داده می‌شود. در این نسخه اطلاعات تماس ذخیره یا پیگیری نمی‌شود.

## What it does

- Receives Telegram text messages through an n8n Telegram Trigger.
- Uses an OpenAI-backed AI Agent to answer general questions about building AI agents.
- For questions about a configurable course, explains that launch details are pending and asks for contact details only when the user wants an announcement.
- Replies to the originating Telegram chat.

This template does not save contact details or provide a CRM/follow-up path. Add an explicit consent and storage step before promising follow-up.

## Flow

```mermaid
flowchart LR
    TG[Telegram Trigger] --> Agent[AI Agent]
    Model[OpenAI Chat Model] --> Agent
    Agent --> Reply[Telegram Reply]
```

## Requirements

- A self-hosted or hosted n8n instance with a public HTTPS URL for Telegram webhook delivery.
- An OpenAI API credential configured in n8n.
- A Telegram bot and Telegram API credential configured in n8n.
- The n8n LangChain nodes used by the workflow.

## Setup

1. Import `workflow.json` into n8n.
2. Create or select an OpenAI credential and assign it to **OpenAI Chat Model**.
3. Create or select a Telegram credential and assign the same bot to **Telegram Trigger** and **Telegram Reply**.
4. Replace `[نام کسب‌وکار]` and `[نام دوره]` in the agent's system message with your approved public names.
5. Configure the public webhook URL for your n8n instance, then activate the workflow. n8n registers the Telegram webhook through the trigger.
6. Send a text message to the bot and confirm it replies in the same chat.

The exported workflow intentionally contains no credential IDs, bot tokens, or instance-specific workflow ID. Credentials must be assigned after import.

## Persian overview

این قالب n8n پیام متنی را از ربات تلگرام می‌گیرد، با کمک ایجنت مبتنی بر OpenAI به پرسش‌های ساخت ایجنت پاسخ می‌دهد و پاسخ را در همان گفت‌وگو می‌فرستد. برای پرسش‌های دوره، زمان اعلام‌نشده را توضیح می‌دهد و فقط با رضایت کاربر، اطلاعات تماس را برای دریافت اطلاعیه درخواست می‌کند. در نسخهٔ فعلی اطلاعات تماس ذخیره یا پیگیری نمی‌شوند.

### راه‌اندازی

1. فایل `workflow.json` را در n8n وارد کنید.
2. اعتبارنامهٔ OpenAI را به نود **OpenAI Chat Model** وصل کنید.
3. اعتبارنامهٔ ربات تلگرام را به نودهای **Telegram Trigger** و **Telegram Reply** اختصاص دهید.
4. عبارت‌های `[نام کسب‌وکار]` و `[نام دوره]` را در پیام سیستمی ایجنت جایگزین کنید.
5. نشانی HTTPS عمومی n8n را تنظیم و ورک‌فلو را فعال کنید.
6. با ربات یک پیام متنی آزمایشی بفرستید و پاسخ در همان گفت‌وگو را بررسی کنید.

## Resume bullet

**English:** Built a Persian-language Telegram AI assistant with n8n and OpenAI to answer AI-agent development questions and handle course inquiries.

**فارسی:** طراحی ورک‌فلو n8n برای دستیار تلگرامی فارسی با OpenAI، جهت پاسخ‌گویی به پرسش‌های ساخت ایجنت و مدیریت پرس‌وجوهای دوره.

## نکات ارائه

- **نام رزومه‌ای:** AI Assistant for Agent-Building Support & Course Inquiries (Telegram)
- **خلاصه:** A Persian-language n8n chatbot template that answers questions about building AI agents and responds to course inquiries. Telegram is used for both incoming messages and replies; OpenAI powers the agent.
- **فناوری‌ها:** n8n, Telegram Bot API, OpenAI, JavaScript

