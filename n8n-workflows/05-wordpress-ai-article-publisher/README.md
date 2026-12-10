# AI-Assisted WordPress Article Drafting & Publishing

A form-driven n8n workflow that turns a structured article brief into an SEO-ready WordPress draft, generates a featured image, uploads the media, and returns a completion or validation message through the form.

## What it does

- Collects an article brief through an n8n form.
- Uses OpenAI to organize the article title, structure and section content.
- Checks the generated structure for consistency before continuing.
- Uses Gemini to generate an article image, uploads it to WordPress and attaches it to the draft.
- Creates a WordPress draft with SEO fields and returns a form completion message.

The workflow creates a draft for editorial review; it does not automatically publish a live article.

## Motion overview | نمای متحرک

![Bilingual animated overview: AI-Assisted WordPress Article Drafting & Publishing | نمای متحرک دو‌زبانه: AI-Assisted WordPress Article Drafting & Publishing](motion-overview.gif)

**English:** This animated diagram summarizes the main stages of the workflow.

**فارسی:** این نمای متحرک، مراحل اصلی گردش‌کار را به‌صورت خلاصه نشان می‌دهد.

## Flow

```mermaid
flowchart LR
    Form[Article brief form] --> Prepare[Prepare and validate brief]
    Prepare --> Sections[Generate article sections with OpenAI]
    Sections --> Image[Generate featured image with Gemini]
    Image --> WordPress[Upload media and create WordPress draft]
    WordPress --> Done[Return completion message]
```

## Requirements and setup

1. Import `workflow.json` into n8n.
2. Assign OpenAI, Gemini and WordPress credentials to the corresponding nodes.
3. Replace `YOUR_WORDPRESS_SITE.example` in the WordPress media and post endpoints with the target site domain.
4. Review the form fields and prompt settings for the desired language, editorial style and SEO requirements.
5. Activate the workflow only after validating the WordPress account can create drafts and upload media.

The public export omits credential IDs, pinned sample media and instance-specific workflow IDs. The original embedded image sample is excluded to keep the workflow portable.

## توضیح فارسی

این ورک‌فلو از طریق فرم، بریف مقاله را می‌گیرد؛ با OpenAI ساختار و متن مقاله را آماده و بررسی می‌کند؛ با Gemini تصویر شاخص می‌سازد؛ تصویر را در WordPress بارگذاری می‌کند و مقاله را به‌صورت پیش‌نویس برای بازبینی ذخیره می‌کند. انتشار زنده انجام نمی‌شود.

### راه‌اندازی

1. `workflow.json` را در n8n وارد کنید.
2. اعتبارنامه‌های OpenAI، Gemini و WordPress را به نودهای مربوط وصل کنید.
3. `YOUR_WORDPRESS_SITE.example` را در نشانی‌های WordPress جایگزین کنید.
4. فیلدهای فرم، زبان و سبک نگارش را متناسب با کاربردتان تنظیم کنید.
5. پس از اطمینان از دسترسی WordPress برای بارگذاری رسانه و ساخت پیش‌نویس، ورک‌فلو را فعال کنید.

## Resume bullet

**English:** Built an AI-assisted n8n publishing workflow that drafts SEO-structured WordPress articles, generates featured images and saves them for editorial review.

**فارسی:** ساخت ورک‌فلو تولید محتوای هوشمند با n8n برای تدوین مقالهٔ سئو‌محور، تولید تصویر شاخص و ذخیرهٔ پیش‌نویس در WordPress.
