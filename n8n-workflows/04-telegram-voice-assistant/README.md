# Persian Voice AI Assistant for Telegram

Two n8n variants for a Persian-language Telegram assistant: one answers with generated audio, and the other answers with text. Both accept Telegram text messages and voice notes, transcribe voice notes with OpenAI, and send the resulting user message to an OpenAI-backed agent.

## Variants

- `voice-reply-workflow.json`: generates a spoken answer with OpenAI text-to-speech and sends it as Telegram audio.
- `text-reply-workflow.json`: sends the agent's answer as a Telegram text message.

Activate only one variant per Telegram bot. Telegram uses a single webhook URL per bot, so activating both variants with the same bot can replace the webhook registration. Use separate bots if both variants must run at the same time.

## Motion overview | نمای متحرک

![Bilingual animated overview: Persian Voice AI Assistant for Telegram | نمای متحرک دو‌زبانه: Persian Voice AI Assistant for Telegram](motion-overview.gif)

**English:** This animated diagram summarizes the main stages of the workflow.

**فارسی:** این نمای متحرک، مراحل اصلی گردش‌کار را به‌صورت خلاصه نشان می‌دهد.

## Flow

```mermaid
flowchart LR
    TG[Telegram Trigger] --> IsVoice{Voice message?}
    IsVoice -->|Yes| File[Download voice file]
    File --> STT[OpenAI transcription]
    STT --> Agent[Persian AI Assistant]
    IsVoice -->|No, text| Agent
    Model[OpenAI Chat Model] --> Agent
    Agent --> Output{Reply variant}
    Output -->|Audio| TTS[OpenAI text-to-speech]
    TTS --> Audio[Telegram audio reply]
    Output -->|Text| Text[Telegram text reply]
```

## Requirements and setup

1. Import either workflow JSON into n8n.
2. Assign a Telegram credential to **Telegram Trigger**, **Download Voice Message**, and the reply node.
3. Assign an OpenAI credential to the transcription and chat model nodes. The audio variant also uses OpenAI text-to-speech.
4. Replace `[نام کسب‌وکار]` and `[نام دوره]` in the Persian assistant prompt.
5. Configure a public HTTPS URL for the n8n instance, then activate only the selected variant.
6. Send a text message or Telegram voice note to the bot.

The exports have no credential IDs, Bale endpoints, webhook paths or instance-specific workflow IDs. Course inquiries are answered, but this workflow does not store contact details or promise follow-up.

## توضیح فارسی

این مجموعه دو نسخه از دستیار فارسی‌زبان تلگرام دارد. هر دو پیام متنی و پیام صوتی تلگرام را می‌گیرند؛ پیام صوتی را با OpenAI به متن تبدیل می‌کنند و پاسخ ایجنت را تولید می‌کنند. نسخهٔ اول پاسخ را با تبدیل متن به گفتار به‌شکل فایل صوتی می‌فرستد و نسخهٔ دوم پاسخ متنی می‌دهد.

برای هر ربات Telegram فقط یکی از نسخه‌ها را فعال کنید؛ در صورت اجرای هم‌زمان دو نسخه، برای هرکدام ربات جداگانه بسازید. پس از ورود ورک‌فلو، اعتبارنامه‌های Telegram و OpenAI را وصل و `[نام کسب‌وکار]` و `[نام دوره]` را جایگزین کنید. نشانی HTTPS عمومی n8n را هم تنظیم کنید.

## Resume bullet

**English:** Built a Persian-language Telegram voice assistant with n8n and OpenAI, including voice-note transcription and audio or text responses.

**فارسی:** ساخت دستیار صوتی فارسی در Telegram با n8n و OpenAI، شامل تبدیل پیام صوتی به متن و پاسخ‌گویی متنی یا صوتی.
