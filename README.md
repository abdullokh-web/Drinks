<div align="center">

[![English](https://img.shields.io/badge/Lang-English-2563eb?style=for-the-badge)](README.md)
[![O'zbekcha](https://img.shields.io/badge/Lang-O'zbekcha-10b981?style=for-the-badge)](README.uz.md)
[![Русский](https://img.shields.io/badge/Lang-Русский-e31837?style=for-the-badge)](README.ru.md)

<br/>

<img src="assets/banner-en.svg" alt="Drinks Collection — Sparkling Showcase Banner" width="100%"/>

<br/><br/>

[![Repo](https://img.shields.io/badge/GitHub-abdullokh--web%2FDrinks-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/abdullokh-web/Drinks)
[![HTML5](https://img.shields.io/badge/HTML5-Pure%20Markup-E34F26?style=for-the-badge&logo=html5&logoColor=white)](index.html)
[![CSS3](https://img.shields.io/badge/CSS3-Pure%20Animations-1572B6?style=for-the-badge&logo=css3&logoColor=white)](style.css)
[![Zero JS](https://img.shields.io/badge/JavaScript-0%25%20Pure%20CSS-111827?style=for-the-badge)](#animation-architecture)
[![Drinks](https://img.shields.io/badge/Collection-8%20Drinks-f97316?style=for-the-badge)](#drinks-lineup)

<br/>

<img src="assets/palette-pulse.svg" alt="8 Signature Drink Color Themes" width="90%"/>

</div>

---

## ✨ Overview

**Drinks Collection — Sparkling Showcase** is a pure **HTML & CSS** interactive beverage showcase built around dark studio lighting, custom per-drink color palettes, optical sparkling glints, and fluid section-switching animations — with **zero JavaScript**.

Each drink lives inside its own full-viewport (`100dvh`) stage featuring a protruding tilted glass bottle, rising micro-carbonation bubbles, drink-colored hover glow, and responsive layout across desktop and mobile screens.

> [!TIP]
> Hover over any **bottle** to trigger a chilled bottle shake that smoothly transitions into an endless levitation loop, or hover over a **card** to ignite its drink-colored ambient `box-shadow` glow.

---

## 🚀 Key Features

- **100% Pure HTML & CSS** — Zero scripts, zero frameworks, and zero build tooling; open [`index.html`](index.html) directly in any browser.
- **8 Bespoke Self-Designed Themes** — Dedicated gradient background, ambient studio halo, CTA accent, and ghosted watermark index (`01`–`08`) for every drink.
- **Bottle Hover Physics (`shake` → `levitate`)** — Hovering any bottle triggers a crisp `0.6s` chill shake and seamlessly hands off into an infinite floating loop.
- **Beverage-Colored Card Glow** — Hovering any card blooms an expansive `box-shadow` aura and border highlight matching that drink's signature palette.
- **Sparkling & Effervescence** — Pinpoint optical lens glints (`.sparkles`), rising micro-carbonation droplets (`.fizz`), and dark studio bokeh motes (`.bg-dots`).
- **Pure-CSS Section Switching** — Top editorial nav, side progress dots with hover tooltips (`:target` / `:has()`), bottom pager, and scroll-driven transitions (`animation-timeline: view()`).
- **Accessible & Responsive** — Clean mobile stacking on narrow viewports (`<= 640px`) plus `@media (prefers-reduced-motion: reduce)` support.

---

## 🥤 Drinks Lineup

| # | Drink | Section ID | Signature Palette | Asset |
| :-: | :--- | :--- | :--- | :--- |
| `01` | **PEPSI** | `#bolim-1` | Sapphire Blue & Crimson | [`IMG/PEPSI.png`](IMG/PEPSI.png) |
| `02` | **RED BULL** | `#bolim-2` | Obsidian Navy & Vermilion | [`IMG/RED_BULL.png`](IMG/RED_BULL.png) |
| `03` | **FANTA** | `#bolim-3` | Roasted Amber & Tangerine | [`IMG/FANTA.png`](IMG/FANTA.png) |
| `04` | **SPRITE** | `#bolim-4` | Forest Emerald & Mint | [`IMG/SPRITE.png`](IMG/SPRITE.png) |
| `05` | **COCA-COLA** | `#bolim-5` | Black-Cherry Velvet & Scarlet | [`IMG/COLA.png`](IMG/COLA.png) |
| `06` | **MTN DEW** | `#bolim-6` | Deep Moss & Electric Lime | [`IMG/DEW.png`](IMG/DEW.png) |
| `07` | **GORILLA** | `#bolim-7` | Bronze Charcoal & Jungle Green | [`IMG/GORILLA.png`](IMG/GORILLA.png) |
| `08` | **PURE WATER** | `#bolim-8` | Glacial Navy & Crystal Cyan | [`IMG/WATER.png`](IMG/WATER.png) |

---

## 🎨 Animation Architecture

<details>
<summary><strong>Inspect pure-CSS keyframes &amp; interaction triggers</strong></summary>

| Layer | Trigger | CSS Mechanism |
| :--- | :--- | :--- |
| **Section Switch** | Scroll / anchor jump | `view-timeline-name: --sec` + `cardIn` & `bottleIn` (`@supports (animation-timeline: view())`) |
| **Active Nav & Dots** | Anchor `#bolim-1`–`#bolim-8` | `:target` + `:has()` syncing `--c` accent underline and vertical dot pill |
| **Bottle Idle** | Always active | `@keyframes float` (`4.6s ease-in-out infinite`) |
| **Bottle Hover** | `.bottle img:hover` | `@keyframes shake` (`0.6s`, 1×) → `@keyframes levitate` (`4.6s infinite` after `0.6s`) |
| **Card Glow** | `.card:hover` | Multi-layer `box-shadow` & border accent using `--glow` |
| **Sparkling & Fizz** | Continuous | `@keyframes glint` (`.sparkles span`) + `@keyframes rise` (`.fizz span`) + `@keyframes drift` (`.bg-dots span`) |

</details>

---

## 📁 Project Structure

```text
Drinks/
├── index.html            # Main 8-section sparkling drinks showcase
├── style.css             # Clean pure CSS styling, themes & WOW animations
├── IMG/                  # Transparent studio bottle PNGs (8 drinks)
│   ├── PEPSI.png
│   ├── RED_BULL.png
│   ├── FANTA.png
│   ├── SPRITE.png
│   ├── COLA.png
│   ├── DEW.png
│   ├── GORILLA.png
│   └── WATER.png
├── assets/               # Animated SVG banners & dividers for READMEs
├── LICENSE               # GNU General Public License v3.0
├── README.md             # English documentation
├── README.uz.md          # O'zbekcha hujjatlar
└── README.ru.md          # Документация на русском
```

---

## ⚡ Quick Start

1. Clone the repository:
   ```bash
   git clone https://github.com/abdullokh-web/Drinks.git
   cd Drinks
   ```
2. Open **`index.html`** directly in your browser (or serve locally with `python -m http.server 8000` / VS Code Live Server).

> [!NOTE]
> Scroll-driven `animation-timeline: view()` runs natively in Chromium-based browsers (Chrome/Edge 115+), while smooth scrolling, hover physics, sparkling glints, and `:target` navigation work across all modern browsers.

---

## 🌐 Connect & Social Pages

Made by **Abdullokh Odilov**

<div align="center">

[![Portfolio](https://img.shields.io/badge/Portfolio-abdulloh--web.uz-0ea5e9?style=for-the-badge&logo=googlechrome&logoColor=white)](https://abdulloh-web.uz)
[![GitHub](https://img.shields.io/badge/GitHub-abdullokh--web-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/abdullokh-web)
[![Instagram](https://img.shields.io/badge/Instagram-@abdullokhweb-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/abdullokhweb)
[![Telegram](https://img.shields.io/badge/Telegram-@AbdullokhOdilov-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/AbdullokhOdilov)
[![Telegram Blog](https://img.shields.io/badge/Telegram%20Blog-@AbdullokhBlog-2AABEE?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/AbdullokhBlog)
[![Email](https://img.shields.io/badge/Email-abdullokhelps@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:abdullokhelps@gmail.com)

</div>

- **Portfolio** — [abdulloh-web.uz](https://abdulloh-web.uz)
- **GitHub** — [github.com/abdullokh-web](https://github.com/abdullokh-web)
- **Instagram** — [@abdullokhweb](https://instagram.com/abdullokhweb)
- **Telegram** — [@AbdullokhOdilov](https://t.me/AbdullokhOdilov)
- **Telegram Blog** — [@AbdullokhBlog](https://t.me/AbdullokhBlog)
- **Email** — [abdullokhelps@gmail.com](mailto:abdullokhelps@gmail.com)

<div align="center">
  <br/>
  <img src="assets/footer-glow.svg" alt="Animated Glowing Footer Wave" width="100%"/>
</div>
