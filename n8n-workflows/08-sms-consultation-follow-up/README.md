# Consultation Request SMS & Voice Follow-Up

A form-driven n8n workflow that collects a person's name and mobile number, sends a confirmation SMS through SMS.ir, then places a follow-up automated voice call through Avanak.

## Motion overview | نمای متحرک

![Bilingual animated overview: Consultation Request SMS & Voice Follow-Up | نمای متحرک دو‌زبانه: Consultation Request SMS & Voice Follow-Up](motion-overview.gif)

**English:** This animated diagram summarizes the main stages of the workflow.

**فارسی:** این نمای متحرک، مراحل اصلی گردش‌کار را به‌صورت خلاصه نشان می‌دهد.

## Flow

```mermaid
flowchart LR
    Form[Consultation request form] --> Wait1[Wait]
    Wait1 --> SMS[SMS.ir confirmation]
    SMS --> Wait2[Wait]
    Wait2 --> Voice[Avanak automated call]
```

## Requirements and setup

- n8n with access to the form and HTTP Request nodes.
- An SMS.ir API key and sender configuration.
- Avanak authorization plus the message and server IDs for the prerecorded call.
- A public HTTPS URL for the n8n form.

1. Import `workflow.json` into n8n.
2. Replace `REPLACE_WITH_SMS_API_KEY` and `REPLACE_WITH_AVANAK_AUTH_TOKEN` with valid credentials. Prefer n8n credentials for production secrets.
3. Replace `YOUR_AVANAK_MESSAGE_ID` and `YOUR_AVANAK_SERVER_ID` with the provider's configured values.
4. Review the consent text, form fields and contact cadence before activating the form.

The workflow collects personal contact details and sends them to SMS and voice service providers. Obtain consent and apply your privacy and retention policy before using it with real users. The export contains no real API keys or instance-specific workflow ID.

## توضیح فارسی

این ورک‌فلو فرم درخواست مشاوره را دریافت می‌کند، پیامک تأیید را از SMS.ir می‌فرستد و سپس از طریق Avanak تماس صوتی خودکار برقرار می‌کند. فرم نام و شمارهٔ موبایل می‌گیرد؛ متن رضایت، زمان‌بندی و پیام تماس باید پیش از استفادهٔ واقعی بازبینی شوند.

### راه‌اندازی

1. `workflow.json` را در n8n وارد کنید.
2. کلید SMS.ir و توکن Avanak را در جای‌نگهدارها تنظیم کنید؛ کلید واقعی را در مخزن GitHub قرار ندهید.
3. شناسه‌های پیام و سرور Avanak را وارد کنید.
4. رضایت کاربر، زمان تماس و متن فرم را بازبینی و سپس فرم را فعال کنید.

## Resume bullet

**English:** Built a consent-aware n8n lead follow-up workflow that sends SMS confirmations and automated voice calls through external providers.

**فارسی:** ساخت ورک‌فلو پیگیری درخواست مشاوره با n8n، شامل پیامک تأیید و تماس صوتی خودکار با رعایت رضایت کاربر.
