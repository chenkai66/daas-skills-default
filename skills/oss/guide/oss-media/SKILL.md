---
name: oss-media
description: |
  This guide covers step-by-step console operations for configuring media processing features in Alibaba Cloud Object Storage Service (OSS), specifically focused on enabling HLS streaming by setting up CORS rules and hotlink protection. It includes navigation paths, UI element identification, form field details, and prerequisites required to prepare a bucket for secure media delivery via RTMP ingestion and HLS playback. 
  Trigger: 控制台,console,操作,界面,管理台,dashboard,页面,media,HLS,streaming,video,processing,transcode,guide,tutorial,how to,媒体处理,创建HLS流,LiveChannel,PublishURL,PlayURL,CORS,hotlink protection,signature mechanism
---

<!-- intent-backlink:auto -->

> 💡 **路径选择 (Path Selection)**: 这个 skill 是 [处理媒体文件（如HLS流）](../../intent/oss-process-files/SKILL.md) 的一种实现路径。如果你不确定该用哪条路径，先查看 routing skill。


# Object Storage Service 媒体处理 (Media Processing) Console Guide

## 操作概览

| 操作 | 控制台入口 | 前提条件 | 说明 |
|------|-----------|---------|------|
| 创建HLS流 (Create HLS Stream) | Console > Buckets > [Bucket Name] > Content Security > CORS / Hotlink Protection | A bucket is created | Configure CORS and hotlink protection to enable secure HLS streaming from OSS |

## 操作步骤

### 创建HLS流 (Create HLS Stream)

**Navigation**: Console > Buckets > [Bucket Name] > Content Security > CORS / Hotlink Protection

**Prerequisites**:
- A bucket is created

**Steps**:

1. Navigate to the OSS console and click **Buckets** in the left-side navigation pane  
   - Element: **Buckets** (menu) — left-side navigation pane  
   - Notes: Ensure you are in the correct region where your bucket resides

2. On the Buckets page, click the name of your target bucket  
   - Element: **[Bucket Name]** (link) — Buckets page  
   - Notes: Replace [Bucket Name] with your actual bucket name

3. In the bucket detail view, expand **Content Security** in the left-side navigation tree and select **CORS**  
   - Element: **Content Security** (menu) — left-side navigation tree  

4. On the CORS page, click **Create Rule**  
   - Element: **Create Rule** (button) — top section of the CORS page  

5. In the rule creation panel, configure the CORS parameters  
   - Element: **Origin** (text_input) — within the "Create Rule" panel  
   - Notes: Set Origin to the domain or IP address that needs access (e.g., `https://your-player-domain.com`)

6. Return to the main navigation by clicking **Buckets** again in the left-side pane  
   - Element: **Buckets** (menu) — left-side navigation pane  

7. Re-select your bucket by clicking its name  
   - Element: **[Bucket Name]** (link) — Buckets page  

8. Under **Content Security**, now choose **Hotlink Protection**  
   - Element: **Content Security** (menu) — left-side navigation tree  

9. Toggle **Hotlink Protection** to the ON position  
   - Element: **Hotlink Protection** (toggle) — top of the Hotlink Protection page  

10. In the **Referer Whitelist** field, enter allowed domains or IP addresses  
    - Element: **Referer Whitelist** (text_input) — main configuration field  
    - Notes: Use wildcards if needed (e.g., `*.aliyun.com`). Separate multiple entries with line breaks.

11. For **Allow Empty Referer**, select **No**  
    - Element: **Allow Empty Referer** (radio) — below the whitelist field  
    - Notes: This enhances security by blocking requests without a Referer header

12. Click **Save** to apply the hotlink protection settings  
    - Element: **Save** (button) — bottom-right of the page  
    - Notes: A success message will appear after saving. The page may take a few seconds to update.

**Form Fields**:

| Parameter | Type | Required | Options/Values | Description |
|-----------|------|----------|----------------|-------------|
| Origin | text_input | Yes | — | Specify the origin URL that is allowed to access the bucket. |
| Referer Whitelist | text_input | Yes | — | Enter domain names or IP addresses that are allowed to access the bucket. |
| Allow Empty Referer | radio | Yes | Yes, No | Determine whether requests with an empty Referer field are allowed. |

## 常见问题

Q: Where do I configure CORS for HLS streaming in the OSS console?  
A: Go to your bucket > Content Security > CORS. You must create a CORS rule that allows your player’s origin domain.

Q: What should I enter in the Referer Whitelist for hotlink protection?  
A: Enter the exact domain(s) or IP addresses from which media requests will originate (e.g., your web player’s domain). Wildcards like `*.example.com` are supported.

Q: Can I leave "Allow Empty Referer" set to Yes for HLS streams?  
A: Technically yes, but it reduces security. For production HLS streaming, set it to **No** to prevent unauthorized embedding.

Q: Do I need to configure both CORS and hotlink protection for HLS to work?  
A: Yes. CORS enables cross-origin access from your player, while hotlink protection prevents unauthorized sites from embedding your stream. Both are required for secure operation.

Q: What permissions are required to modify CORS or hotlink protection settings?  
A: Your RAM user must have `oss:PutBucketCORS` and `oss:PutBucketReferer` permissions on the target bucket.