# BREW CO. — QR Digital Menu

A fully responsive, mobile-first digital coffee shop menu built with pure **HTML5 & CSS3** for the **VioletPro Virtual Work Experience (December 2026 — Week 1)**.

---

## Live Demo & Scannable QR Code

- **Live Menu:** https://mohammad-ali-hoteit.github.io/brew-co-qr-menu/

<img src="assets/qrcode_mohammad-ali-hoteit.github.io.png" alt="Scan to open the BREW CO. Digital Menu" width="220">

---

## Features

- **Full Responsive Design (Mobile, Tablet & Desktop):** Fluid single-column mobile layout (`< 768px`) matching the **BREW CO. — COFFEE & MORE** mockup, stepping up to a 2-column CSS Grid of cards on tablets (`>= 768px`) and an auto-scaling multi-column CSS Grid on desktops (`>= 1024px`).
- **Categorized Menu:** Cleanly organized into **Coffee**, **Non-Coffee**, and **Pastries** with item thumbnails (`< 100 KB` each for fast mobile loading), descriptions, and prices.
- **Pure HTML5 & CSS3:** Zero external CSS frameworks—powered by `:root` design tokens, Flexbox & CSS Grid layouts, and CSS pseudo-elements.
- **Semantic & Accessible Markup:** Logical heading hierarchy (`h1`–`h4`), descriptive image `alt` text, `aria-hidden="true"` on decorative inline SVGs, and strictly non-clickable decorative header icons per specification.

---

## Tech Stack

- **Markup:** Semantic HTML5
- **Styling:** CSS3 (Custom Properties, Flexbox, CSS Grid, Media Queries)
- **Typography:** [Plus Jakarta Sans](https://fonts.google.com/specimen/Plus+Jakarta+Sans) via Google Fonts
- **Icons:** Inline SVGs
- **Hosting:** GitHub Pages

---

## Project Structure

```text
qr-menu/
├── index.html
├── README.md
├── css/
│   └── styles.css
└── assets/
    ├── qrcode_mohammad-ali-hoteit.github.io.png
    └── images/
        ├── americano.jpg
        ├── chocolate-cookie.jpg
        ├── header-banner.jpeg
        ├── iced-coffee.jpg
        ├── latte.jpg
        └── matcha-latte.jpg
```

---

## Running Locally

Open `index.html` directly in any modern browser, or serve the `qr-menu/` folder with a local server (such as VS Code / Antigravity Live Server).
