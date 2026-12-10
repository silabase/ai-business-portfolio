# Website AI Support Chatbot with Google Sheets FAQ

A website chat workflow built with n8n, OpenAI and Google Sheets. It keeps short conversation context, looks up FAQ information through a Sheets tool, and returns the assistant response to the website chat.

## Motion overview | نمای متحرک

![Bilingual animated overview: Website AI Support Chatbot with Google Sheets FAQ | نمای متحرک دو‌زبانه: Website AI Support Chatbot with Google Sheets FAQ](motion-overview.gif)

**English:** This animated diagram summarizes the main stages of the workflow.

**فارسی:** این نمای متحرک، مراحل اصلی گردش‌کار را به‌صورت خلاصه نشان می‌دهد.

## Flow

```mermaid
flowchart LR
    Chat[Website chat trigger] --> Agent[FAQ support agent]
    Model[OpenAI chat model] --> Agent
    Memory[Conversation memory] --> Agent
    FAQ[Google Sheets FAQ tool] --> Agent
    Agent --> Reply[Send chat response]
```

## Requirements and setup

- n8n chat trigger and response nodes.
- An OpenAI credential.
- A Google Sheet containing FAQ rows that the agent can search.
- A website chat widget connected to the n8n Chat Trigger URL.

1. Import `workflow.json` into n8n.
2. Assign OpenAI and Google Sheets credentials.
3. Replace `YOUR_GOOGLE_SHEET_ID` and `YOUR_SHEET_NAME`.
4. Replace `[BUSINESS_NAME]` in the assistant prompt and tune the FAQ lookup instructions.
5. Connect the n8n chat URL to the website widget and activate the workflow.

The export contains no spreadsheet ID, credential IDs or instance-specific workflow ID.

## توضیح فارسی

این ورک‌فلو چت سایت را به ایجنت OpenAI وصل می‌کند، برای پاسخ به پرسش‌های متداول از Google Sheets کمک می‌گیرد و با حافظهٔ کوتاه مکالمه پاسخ را در همان چت برمی‌گرداند.

### راه‌اندازی

1. `workflow.json` را در n8n وارد کنید.
2. اعتبارنامه‌های OpenAI و Google Sheets را وصل کنید.
3. شناسهٔ شیت و نام برگه را جایگزین کنید و داده‌های FAQ را آماده کنید.
4. `[BUSINESS_NAME]` را در پیام ایجنت تنظیم و URL چت n8n را به ابزارک سایت متصل کنید.
5. پس از بازبینی پاسخ‌ها، ورک‌فلو را فعال کنید.

## Resume bullet

**English:** Built a website support chatbot with n8n, OpenAI, short-term conversation memory and a Google Sheets FAQ tool.

**فارسی:** ساخت چت‌بات پشتیبانی سایت با n8n، OpenAI، حافظهٔ مکالمه و جست‌وجوی FAQ از Google Sheets.
