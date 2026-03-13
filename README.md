# LunaTheme — Documentation

A premium Shopify OS 2.0 theme designed for fashion and lifestyle stores. Clean, fast, and fully customizable via the Shopify theme editor — no code required.

**Demo Store:** [lunatic-theme.myshopify.com](https://lunatic-theme.myshopify.com/)

---

## Table of Contents

1. [Requirements](#requirements)
2. [Installation](#installation)
3. [Theme Settings](#theme-settings)
4. [Sections](#sections)
5. [Templates](#templates)
6. [Customization](#customization)
7. [Support](#support)

---

## Requirements

- Shopify store on any plan
- Shopify Online Store 2.0 (themes → LunaTheme)

---

## Installation

1. Go to your Shopify admin → **Online Store → Themes**
2. Click **Add theme → Upload zip file**
3. Upload `lunatheme.zip`
4. Click **Publish** when ready

---

## Theme Settings

Access all global settings via **Customize → Theme settings**:

### Colors
| Setting | Description |
|---------|-------------|
| Accent color | Primary brand color used for buttons and highlights |
| Accent color (dark) | Hover state for the accent color |
| Text color | Main body text color |
| Heading color | Color for all headings |
| Background color | Page background |
| Surface color | Card and alternate section backgrounds |
| Border color | Dividers and input borders |
| Header background | Background for the sticky header |
| Header text/icon color | Nav links and icons in the header |

### Typography
| Setting | Description |
|---------|-------------|
| Heading font | Font applied to all headings (H1–H6) |
| Body font | Font applied to body text and UI |

### Layout
| Setting | Description |
|---------|-------------|
| Container width | Max width of the content area (1080 / 1280 / 1440 px) |
| Grid gutter | Spacing between grid items |
| Section spacing | Vertical padding between page sections |
| Border radius | Rounded corners on cards and buttons |
| Text direction | LTR or RTL layout support |

### Animations & Effects
| Setting | Description |
|---------|-------------|
| Enable scroll animations | Fade-up entrance animations as sections scroll into view |
| Enable custom cursor | Custom cursor on desktop |
| Enable newsletter popup | Shows popup on first visit |

### Social Media
Add your full profile URLs for: Instagram, Facebook, Twitter/X, Pinterest, TikTok, LinkedIn.

### WhatsApp
Enter your WhatsApp number (with country code, e.g. `+12025551234`) to show a floating chat button on all pages.

### Product Page
| Setting | Description |
|---------|-------------|
| Show promo banner | Display a coupon code ticket on the product page |
| Promo text / Coupon code | Text and code for the promo banner |
| Show star rating | Display metafield-based star ratings (requires a reviews app) |
| Minimum / Maximum delivery days | Estimated delivery range shown on product page |
| Tax / pricing note | Small note shown below the price (leave blank to hide) |
| Trust badges (1–4) | Reassurance text lines below the add-to-cart button |
| Shipping & Returns text | Rich text shown in the accordion tab |
| Care Instructions text | Rich text shown in the accordion tab |
| Show share buttons | Facebook, Twitter/X, Pinterest share links |

### Favicon
Upload a 32×32px `.png` favicon image.

---

## Sections

All sections below are available to add, remove, and reorder on any page via the theme editor.

### Hero Banner / Slider
Full-width hero with support for images and auto-playing video (mp4). Supports multiple slides.

**Settings:** Subtitle, heading, description, CTA buttons (up to 2), slideshow speed, scroll indicator toggle.

**Blocks:** Each block is one slide. Add an image or video URL per slide.

---

### Announcement Bar
Slim top banner for promotions and messages.

**Settings:** Message text, link URL, background and text colors.

---

### USP Bar
Icon + text blocks highlighting your store's selling points.

**Block icons:** Shipping, Returns, Secure, Support, Quality.

**Settings per block:** Icon type, title, description, optional link.

---

### Featured Collection
Horizontal scrollable product carousel from a selected collection.

**Settings:** Collection, number of products to show, columns per row, auto-rotate toggle, "View All" button toggle.

---

### Tabbed Collections
Multiple collections in tabbed layout — each tab shows products from a different collection.

**Settings:** Title, columns, products per tab, "View All" toggle.

**Blocks:** Each block is one tab — set a label and pick a collection.

---

### Collection Grid
Visual grid of collection cards with image and title.

**Settings:** Subtitle, section title.

**Blocks (up to 6):** Each block is one collection — image, title, subtitle, link.

---

### Image with Text
Side-by-side image and text panel.

**Settings:** Image, heading, text (rich text), CTA button, reverse layout toggle.

---

### Image Banners
Up to 4 side-by-side image banners, each linking to a collection or page.

**Blocks:** Image, heading, button label, link URL.

---

### Scrolling Text
Looping marquee ticker with custom text blocks.

**Blocks (up to 6):** Each block is one text item in the scroll loop.

---

### Testimonials
Carousel of customer reviews with star ratings.

**Blocks:** Review text, name, role/location, avatar image, star rating (1–5).

---

### Newsletter
Email signup section powered by Shopify's built-in newsletter form.

**Settings:** Subtitle, title, description, input placeholder, button label.

---

### Footer
**Settings:** Logo, tagline, column headings, copyright text, social icons (linked from global social settings), payment icons (auto-detected from your store), country/language selector, Follow on Shop button.

---

### Custom Liquid
Paste any custom HTML/Liquid code into a section block on any page.

---

## Templates

LunaTheme includes fully customizable JSON templates for every page type:

| Template | Description |
|----------|-------------|
| Home (`index.json`) | Flexible homepage — add any sections |
| Product | Product detail page with gallery, options, add-to-cart |
| Collection | Collection page with product grid and filters |
| Cart | Full cart page with item list and checkout button |
| Search | Search results with pagination |
| Blog | Blog post listing with pagination |
| Article | Single blog post with comments |
| Page | Generic content page |
| Contact | Contact page with built-in form |
| List Collections | All collections browse page |
| 404 | Not found page with search |
| Password | Coming soon / password page |
| Gift Card | Gift card display with QR code and Apple Wallet button |
| Customer — Account | Order history and account details |
| Customer — Login / Register | Customer authentication pages |
| Customer — Addresses | Saved address management |
| Customer — Order | Single order detail view |

---

## Customization

### Adding a Section to a Page
1. Open the page in **Customize**
2. Click **Add section** in the left panel
3. Choose from the available section list
4. Configure settings in the right panel

### Editing the Header
The header is managed via the **Header group**. Go to **Customize → Header** to:
- Upload your logo
- Set logo width
- Toggle the sticky header
- Enable the mega menu
- Show/hide the cart drawer, search, wishlist icons

### Editing the Footer
Go to **Customize → Footer** to configure footer columns, social links, newsletter opt-in, payment icons, and localization selectors.

### CSS Variables
Global design tokens (colors, fonts, spacing) are injected via `snippets/css-variables.liquid` and update automatically when you change theme settings. No manual CSS editing needed.

---

## Support

For questions or issues, visit the store: [lunatic-theme.myshopify.com](https://lunatic-theme.myshopify.com/)

Please include:
- Your Shopify store URL
- A description of the issue
- Screenshots if applicable
