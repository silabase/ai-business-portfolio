# Telegram AI Script-to-Speech Assistant

An n8n Telegram bot that turns a user's message into a short AI-generated script, converts the script into speech with ElevenLabs, and sends the audio file back to the same chat.

## Motion overview | نمای متحرک

![Bilingual animated overview: Telegram AI Script-to-Speech Assistant | نمای متحرک دو‌زبانه: Telegram AI Script-to-Speech Assistant](motion-overview.gif)

**English:** This animated diagram summarizes the main stages of the workflow.

**فارسی:** این نمای متحرک، مراحل اصلی گردش‌کار را به‌صورت خلاصه نشان می‌دهد.

## Flow

```mermaid
flowchart LR
    TG[Telegram Message Trigger] --> OpenAI[Generate Script with OpenAI]
    OpenAI --> ElevenLabs[Convert Script to Speech]
    ElevenLabs --> Name[Set Audio File Name]
    Name --> Reply[Send Audio Reply]
```

## Requirements and setup

- n8n with Telegram and OpenAI credentials.
- The ElevenLabs community node package used by this workflow installed in n8n.
- An ElevenLabs API credential and a configured voice.
- A public HTTPS n8n URL for Telegram webhook delivery.

1. Import `workflow.json` into n8n.
2. Assign a Telegram credential to **Telegram Message Trigger** and **Send Audio Reply**.
3. Assign OpenAI and ElevenLabs credentials to their nodes.
4. Activate the workflow and send a text prompt to the bot. The audio reply goes to the same chat.

The export has no channel username, brand caption, credential IDs or instance-specific workflow ID.

## توضیح فارسی

این ربات پیام متنی را از Telegram می‌گیرد، با OpenAI متن گویندگی می‌سازد، با ElevenLabs آن را به فایل صوتی تبدیل می‌کند و فایل را در همان گفت‌وگوی کاربر می‌فرستد. نسخهٔ عمومی برای پاسخ به فرستنده تنظیم شده و به کانال ثابت ارسال نمی‌کند.

### راه‌اندازی

1. `workflow.json` را در n8n وارد کنید.
2. اعتبارنامهٔ Telegram را به Trigger و Send Audio Reply وصل کنید.
3. اعتبارنامه‌های OpenAI و ElevenLabs را تنظیم کنید و صدای موردنظر را انتخاب کنید.
4. نشانی HTTPS عمومی n8n را تنظیم و ورک‌فلو را فعال کنید.

## Resume bullet

**English:** Built a Telegram voice-generation assistant with n8n, OpenAI and ElevenLabs that creates and delivers spoken responses from text prompts.

**فارسی:** ساخت دستیار تولید گفتار در Telegram با n8n، OpenAI و ElevenLabs برای تبدیل درخواست متنی به پاسخ صوتی.
