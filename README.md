<div align="center">

# SHAHA

### Arabic (RTL) storefront home page for SHAHA, a Saudi brand of thermos flasks, bottles and coffee cups

A right-to-left e-commerce home page on the Salla platform: hero banner, category cards, product sliders with add-to-cart, promo banners, trust badges and a full store footer.

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-RTL-1572B6?logo=css3&logoColor=white)](https://developer.mozilla.org/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/docs/Web/JavaScript)
[![Salla](https://img.shields.io/badge/Salla-Twilight_2.14-004D5A)](https://salla.dev/)
[![Arabic RTL](https://img.shields.io/badge/Language-Arabic_(RTL)-2E7D32)](#overview)
<br>
[![Live on Netlify](https://img.shields.io/badge/Live_on-Netlify-00C7B7?logo=netlify&logoColor=white)](https://celebrated-taffy-ec3a37.netlify.app/)

**[Live demo](https://celebrated-taffy-ec3a37.netlify.app/)** ·
**[Production store](https://shaha.com.sa/en/)** ·
**[Portfolio](https://new-portfolio-ashy-xi.vercel.app/)** ·
**[LinkedIn](https://www.linkedin.com/in/eslamraafat-dev/)** ·
**[Email](mailto:eslamraafat736@gmail.com)**

<br>

<img src="docs/screenshots/desktop.jpg" alt="SHAHA store home page on desktop: Arabic RTL header with search, currency, account and cart, and a hero banner reading SHAHA, with you everywhere" width="100%">

</div>

<table>
  <tr>
    <td width="33%"><img src="docs/screenshots/mobile.jpg" alt="SHAHA home page on an iPhone 13 viewport with category cards"></td>
    <td width="67%" valign="top"><img src="docs/screenshots/desktop-products.jpg" alt="Product slider with SHAHA stainless steel thermos flasks, prices in SAR, ratings and add-to-cart buttons"></td>
  </tr>
  <tr>
    <td align="center"><sub>Mobile (iPhone 13)</sub></td>
    <td align="center"><sub>Product slider with add-to-cart</sub></td>
  </tr>
</table>

---

## Overview

**Client project.** SHAHA (شاها, "Premium Flask") is a Saudi brand that sells thermos flasks, bottles and coffee cups online at [shaha.com.sa](https://shaha.com.sa/en/). This repository holds the front end of the store's **Arabic home page** as a single static file, `index.html` (`<html lang="ar" dir="rtl">`).

The store runs on [Salla](https://salla.sa/), a Saudi e-commerce platform. The page is built from Salla's Twilight web components (`<salla-slider>`, `<salla-products-slider>`, `<salla-product-card>`, `<salla-cart-summary>` and others), and the theme CSS and JavaScript load from Salla's CDN. So this repo is the rendered page, not the source of a theme: it needs an internet connection to look and work right.

## Features

- **Fully right-to-left layout** in Arabic, with prices in Saudi riyals (ر.س).
- **Loading screen** that hides once the page has loaded, written as inline critical CSS and JS so the user sees a spinner instead of an unstyled page.
- **Header:** top links (team, about the store, contact), a currency / language switcher, search, account and a cart summary with item count and total; a sticky main menu (blog, discounts, flasks, bottles, coffee cups) that collapses behind a menu button on mobile.
- **Hero banner** slider and a **categories** carousel (coffee cups, bottles, flasks).
- **Product sliders** with product cards: image, name, price, star rating, wishlist heart and an "add to cart" button.
- **Promo banners** ("pressure flask", "coffee bottles") and a call-to-action block.
- **Trust badges:** secure payments, 24-hour support, multiple delivery options.
- **Footer:** brand tagline, contacts, social links, important links, VAT number, accepted payment methods and app download icons.
- **Store modals** from Salla: login, localization (language / currency) and offers.
- **SEO basics** in the `<head>`: canonical URL and `hreflang` alternates for Arabic and English.

## Tech stack

| Layer | Tools |
| --- | --- |
| Platform | Salla e-commerce, Twilight 2.14.35 web components |
| Markup | HTML5, `lang="ar" dir="rtl"` |
| Styling | Salla theme CSS (CDN), inline critical CSS for the loader, Salla icon and Arabic font packs |
| Scripting | Twilight JS SDK, theme scripts (`app.js`, `home.js`, `main-menu.js`, `product-card.js`) |
| Hosting | Netlify (demo); the production store runs on Salla at `shaha.com.sa` |

## Project structure

```text
.
├── index.html          # Arabic RTL home page of the SHAHA store
├── cdn-cgi/            # helper files saved together with the page (Cloudflare)
└── docs/screenshots/   # images used in this README
```

## Getting started

There is nothing to build:

```bash
git clone https://github.com/Eslamraafat1/Shaha.git
cd Shaha
npx serve .        # or just open index.html
```

An internet connection is needed, because styles, scripts, images and product data come from Salla's CDN.

## Deployment

A demo copy is hosted on **Netlify**: [celebrated-taffy-ec3a37.netlify.app](https://celebrated-taffy-ec3a37.netlify.app/). The production store is [shaha.com.sa](https://shaha.com.sa/en/).

## Author

**Eslam Raafat**, Front-End Developer (React · Next.js · TypeScript)

- **Portfolio:** [new-portfolio-ashy-xi.vercel.app](https://new-portfolio-ashy-xi.vercel.app/)
- **LinkedIn:** [linkedin.com/in/eslamraafat-dev](https://www.linkedin.com/in/eslamraafat-dev/)
- **GitHub:** [@Eslamraafat1](https://github.com/Eslamraafat1)
- **Email:** [eslamraafat736@gmail.com](mailto:eslamraafat736@gmail.com)

---

© SHAHA. Code shared for portfolio purposes.
