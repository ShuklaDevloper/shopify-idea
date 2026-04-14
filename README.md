# Shopify Idea Snippets

Standalone, plug-and-play features for any Shopify Online Store 2.0 theme.
All snippets are **vanilla JS only** — no jQuery, no external dependencies.

---

## 1. Shop by Video — Homepage Section (`shop-by-video.liquid`)

A horizontal scrollable **"Shop by Video"** reel section for the homepage — Instagram Reels / TikTok style.

**File:** `snippets/shop-by-video.liquid` → copy to your theme's `sections/` folder (rename to `shop-by-video.liquid`)

### Features
- Up to 8 video cards, each with a YouTube / Google Drive embed URL
- Link a product to each video — thumbnail, title, price, "View Product" and "Buy Now" buttons appear as an overlay
- Videos **autoplay muted** when in viewport (IntersectionObserver), pause when scrolled away
- **Mute/Unmute** toggle button per card
- Horizontal scrollable row on desktop, single column on mobile
- Fully configurable from Theme Editor (heading, colors, per-block settings)

### Setup
1. Copy `shop-by-video.liquid` to your theme's `sections/` folder
2. Add `{% section 'shop-by-video' %}` to `templates/index.liquid` (for `.liquid` homepage templates)
   — OR use Theme Editor → Add Section if using a `.json` template
3. Open Theme Editor → click the section → add video blocks, paste YouTube URLs, pick products

---

## 2. Product Gallery Video Player (`wc-gallery-video.liquid`)

Adds **Shopify-hosted MP4 video** support to the product image gallery thumbnail strip.

**File:** `snippets/wc-gallery-video.liquid`

### Features
- Upload an MP4 to the product's Media section in Shopify Admin — it automatically appears as thumbnail #2
- Play icon watermark overlay on the video thumbnail
- Video plays inline in the main gallery frame (no popup)
- Auto-pauses when the gallery section scrolls out of view
- Uses Shopify's native `video_tag` filter for full CDN compatibility

### Setup
1. Copy `wc-gallery-video.liquid` to your theme's `snippets/` folder
2. In your `sections/main-product.liquid` (or product template), render it inside your thumbnail loop:
   ```liquid
   {% render 'wc-gallery-video' %}
   ```
3. Add the CSS from the snippet's comment block to `assets/theme.css`
4. Add the JS from the snippet's comment block to your product template's `<script>` section

---

## 3. Product Video Player — YouTube / Google Drive (`wc-product-video-player.liquid`)

Renders a **responsive iframe video player** below the product gallery using a metafield URL.

**File:** `snippets/wc-product-video-player.liquid`

### Metafield Setup (one-time)
Go to: **Admin → Settings → Custom data → Products → Add definition**
- Namespace: `custom`
- Key: `product_video_url`
- Type: Single line text

### Per-Product Usage
Admin → Products → [product] → scroll to Metafields → paste YouTube or Google Drive URL

### Supported URL Formats
- `https://www.youtube.com/watch?v=VIDEO_ID`
- `https://youtu.be/VIDEO_ID`
- `https://www.youtube.com/embed/VIDEO_ID`
- `https://drive.google.com/file/d/FILE_ID/preview`

### Features
- Autoplay muted on scroll into view (IntersectionObserver)
- Mute/unmute toggle button
- Responsive 16:9 aspect ratio
- Auto-pauses on scroll out

### Setup
1. Copy `wc-product-video-player.liquid` to `snippets/`
2. In your product template, render it below the gallery section:
   ```liquid
   {% render 'wc-product-video-player' %}
   ```
3. Add CSS + JS from the snippet's comment block to `theme.css` and your product `<script>` section

---

## 4. A+ Content Banner Cards (`wc-aplus-content.liquid`)

Amazon A+ style **product highlight banners** — per-product, no extra metafields needed.

**File:** `snippets/wc-aplus-content.liquid`

### Features
- Each product has its own A+ images (no shared metafields)
- Optional title and subtitle per image
- Lazy loaded, responsive
- Separate card layout with gap between images (not one continuous strip)
- Section hidden automatically if no A+ images exist on the product

### Setup
1. Copy `wc-aplus-content.liquid` to `snippets/`
2. In your product template, render it below the product info section:
   ```liquid
   {% render 'wc-aplus-content' %}
   ```
3. Add CSS from the snippet's comment block to `assets/theme.css`

### Per-Product Image Upload
Go to: **Admin → Products → [product] → Media**
Upload your banner images and set the Alt text using this format:

| Alt Text | Result |
|---|---|
| `aplus` | Image only, no text |
| `aplus\|Your Title` | Image + title below |
| `aplus\|Your Title\|Your subtitle` | Image + title + subtitle |

**Example:**
```
aplus|Train Without Holding Back|Advanced support built to protect
aplus|Premium Memory Foam|Supports up to 120kg
```

---

## 5. Verified Customer Reviews System (Firebase-Backed)

A custom, serverless product review system using Firebase Firestore.

### Why is this special?
- **Read-Only For Public**: Anyone can see the reviews on a product page.
- **Verified Purchase Gating**: A customer can **only** submit a review if they are logged into their customer account AND have a fulfilled order containing that specific product.
- **Serverless**: Zero monthly costs for small-to-medium stores.

### Files
- `snippets/firebase-init.liquid` — initializes Firebase
- `snippets/jam-reviews-widget.liquid` — the review UI widget

### Setup
1. Copy both files to your theme's `snippets/` folder
2. In `layout/theme.liquid`, add before `</head>`: `{% render 'firebase-init' %}`
3. In your `sections/main-product.liquid`, add: `{% render 'jam-reviews-widget' %}`
4. Create a free Firebase project, enable Firestore, and update `firebase-init.liquid` with your Firebase keys

---

## 6. Floating WhatsApp Chat Widget

A pulsing WhatsApp chat bubble at the bottom-right of every page.

### File
- `snippets/whatsapp-floating.liquid`

### Setup
1. Copy to `snippets/`
2. Open the file and set your WhatsApp number: `{% assign custom_whatsapp_url = "https://wa.me/919876543210" %}`
3. In `layout/theme.liquid`, add before `</body>`: `{% render 'whatsapp-floating' %}`

---

*Created by ShuklaDevloper*
