# Google Sheets to WooCommerce Product Queue

An n8n workflow that checks a Google Sheets product queue every minute, creates products in WooCommerce, and marks successfully created rows so they are not processed again.

## Sheet format

| Name | Description | Price | product_status |
| --- | --- | --- | --- |
| Product name | Product description | Numeric price | `pending` |

The workflow reads rows where `product_status` is `pending`. After WooCommerce creates a product, the row is updated to `created`.

## Motion overview | نمای متحرک

![Bilingual animated overview: Google Sheets to WooCommerce Product Queue | نمای متحرک دو‌زبانه: Google Sheets to WooCommerce Product Queue](motion-overview.gif)

**English:** This animated diagram summarizes the main stages of the workflow.

**فارسی:** این نمای متحرک، مراحل اصلی گردش‌کار را به‌صورت خلاصه نشان می‌دهد.

## Flow

```mermaid
flowchart LR
    Schedule[Every minute] --> Read[Read pending product rows]
    Read --> Woo[Create WooCommerce product]
    Woo --> Mark[Mark row as created]
```

## Setup

1. Import `workflow.json` into n8n.
2. Assign Google Sheets credentials to **Read Pending Products** and **Mark Product as Created**.
3. Assign a WooCommerce credential to **Create WooCommerce Product**.
4. Replace `YOUR_GOOGLE_SHEET_ID` and `YOUR_SHEET_NAME` with the target spreadsheet and tab.
5. Add product rows with `product_status` set to `pending`, then activate the workflow.

Failed product creation leaves the row pending for another scheduled attempt. Review the WooCommerce product mapping and price format before processing a live catalog.

## توضیح فارسی

این ورک‌فلو هر دقیقه ردیف‌های `pending` را از Google Sheets می‌خواند، با فیلدهای نام، توضیح و قیمت در WooCommerce محصول می‌سازد و پس از موفقیت وضعیت ردیف را `created` می‌کند تا دوباره پردازش نشود.

### راه‌اندازی

1. `workflow.json` را در n8n وارد کنید.
2. اعتبارنامه‌های Google Sheets و WooCommerce را وصل کنید.
3. `YOUR_GOOGLE_SHEET_ID` و `YOUR_SHEET_NAME` را تنظیم کنید.
4. ستون‌های `Name`، `Description`، `Price` و `product_status` را آماده کنید و ردیف‌های جدید را با وضعیت `pending` ثبت کنید.
5. نگاشت فیلدهای محصول و قیمت را بررسی و ورک‌فلو را فعال کنید.

## Resume bullet

**English:** Built a scheduled n8n product-ingestion workflow that converts Google Sheets rows into WooCommerce products and tracks processing status to prevent duplicates.

**فارسی:** ساخت ورک‌فلو زمان‌بندی‌شده با n8n برای تبدیل ردیف‌های Google Sheets به محصولات WooCommerce و ثبت وضعیت پردازش برای جلوگیری از تکرار.
