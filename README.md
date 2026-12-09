<div align="center">

# Keting Store

A mobile-first link-in-bio page with a Shopee-style product showcase, built with plain HTML, CSS and JavaScript.

<img src="https://skillicons.dev/icons?i=html,css,js" alt="HTML, CSS, JavaScript" />

[Live site](https://siddiqrossli.github.io/ketingstore/)

</div>

## Overview

Keting Store gathers the store's shop and social links in one place, styled like a phone screen. A second page lists recommended Shopee products in a layout that feels like the Shopee app, and a small admin page makes it easy to update that product list without touching code. The site is static and hosted on GitHub Pages.

## Features

- **Link-in-bio home page** with links to the Shopee cart, TikTok, Threads and Carousell, plus a featured preloved item.
- **Shopee product page:**
  - Product cards with image, price, promo text, star rating and units sold.
  - Search by product name.
  - Sort by Relevance, Latest, Top Sales or Price (low to high and high to low).
- **Admin page:** add, edit and delete products in the browser, see quick stats, then export the list as `items.json`.
- **Data in one file:** all products live in `items.json`, which both pages load with `fetch`.

## Tech stack

| Area | Tools |
| :--- | :--- |
| Front end | HTML, CSS, JavaScript (no framework) |
| Data | JSON |
| Icons and fonts | Font Awesome, Google Fonts (Poppins) |
| Hosting | GitHub Pages |

## Getting started

The pages load `items.json` with `fetch`, so open them through a local web server rather than by double-clicking the file:

```bash
git clone https://github.com/siddiqrossli/ketingstore.git
cd ketingstore
python -m http.server 8000
```

Then open `http://localhost:8000`.

### Update the products

1. Open `http://localhost:8000/admin.html`.
2. Add, edit or remove products.
3. Click **Export JSON** and replace `items.json` in the repository with the downloaded file.
4. Commit and push. GitHub Pages updates the live site.

## Project structure

```text
.
├── index.html       # Link-in-bio home page
├── shopee.html      # Product showcase
├── shopee.js        # Rendering, search and sorting
├── admin.html       # Product editor with JSON export
├── items.json       # Product data
└── images/          # Background, profile and product images
```

## Author

**Muhamad Siddiq Rossli** · [Portfolio](https://siddiqrossli.vercel.app/) · [GitHub](https://github.com/siddiqrossli)
