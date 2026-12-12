<div align="center">

[![English](https://img.shields.io/badge/Til-English-2563eb?style=for-the-badge)](README.md)
[![O'zbekcha](https://img.shields.io/badge/Til-O'zbekcha-10b981?style=for-the-badge)](README.uz.md)
[![Русский](https://img.shields.io/badge/Til-Русский-e31837?style=for-the-badge)](README.ru.md)

<br/>

<img src="assets/banner-uz.svg" alt="Ichimliklar Kolleksiyasi — Animatsiyali Banner" width="100%"/>

<br/><br/>

[![Repo](https://img.shields.io/badge/GitHub-abdullokh--web%2FDrinks-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/abdullokh-web/Drinks)
[![HTML5](https://img.shields.io/badge/HTML5-Sof%20Tuzilma-E34F26?style=for-the-badge&logo=html5&logoColor=white)](index.html)
[![CSS3](https://img.shields.io/badge/CSS3-Sof%20Animatsiyalar-1572B6?style=for-the-badge&logo=css3&logoColor=white)](style.css)
[![Zero JS](https://img.shields.io/badge/JavaScript-0%25%20Faqat%20CSS-111827?style=for-the-badge)](#animatsiya-arxitekturasi)
[![Ichimliklar](https://img.shields.io/badge/Kolleksiya-8%20ta%20Ichimlik-f97316?style=for-the-badge)](#ichimliklar-royxati)

<br/>

<img src="assets/palette-pulse.svg" alt="8 ta Ichimlik Rang Mavzulari" width="90%"/>

</div>

---

## ✨ Loyiha Haqida

**Ichimliklar Kolleksiyasi** — bu **JavaScript ishlatmasdan**, faqat sof **HTML va CSS** yordamida yaratilgan zamonaviy interaktiv mahsulot vitrinasi. Qorong‘i studiya muhiti, har bir ichimlik uchun alohida rang mavzusi, optik yorug‘lik uchqunlari va silliq bo‘limlararo almashish animatsiyalari bilan jihozlangan.

Har bir ichimlik alohida to‘liq ekran (`100dvh`) sahnada joylashgan bo‘lib, kartadan chiqib turuvchi qiyalatilgan shisha butilka, yuqoriga ko‘tariluvchi gaz pufakchalari, ichimlik rangidagi hover soyasi hamda kompyuter va mobil ekranlar uchun moslashuvchan dizaynga ega.

> [!TIP]
> Istalgan **butilka** rasmiga kursor olib borilganda salqin tebranish (`shake`) ishlaydi va darhol uzluksiz levitatsiya (`levitate`) davom etadi, **karta** ustiga hover qilinganda esa o‘sha ichimlik rangidagi yorqin `box-shadow` nurlanishi yonadi.

---

## 🚀 Asosiy Imkoniyatlar

- **100% Sof HTML va CSS** — Hech qanday JS kutubxona yoki build jarayoni yo‘q; [`index.html`](index.html) faylini to‘g‘ridan-to‘g‘ri brauzerda ochish kifoya.
- **8 ta Individual Dizayn Mavzusi** — Har bir ichimlik uchun maxsus gradient fon, studiya yorug‘lik halqasi, tugma rangi va raqamli suv belgisi (`01`–`08`).
- **Butilka Hover Fizikasi (`shake` → `levitate`)** — Butilka rasmiga hover qilinganda `0.6s` tebranish ishlaydi va so‘ng uzluksiz suzuvchi levitatsiya sikliga o‘tadi.
- **Ichimlik Rangidagi Karta Soyasi** — Kartaga kursor olib borilganda o‘sha ichimlik rangidagi yorqin `box-shadow` va chegara nurlanishi paydo bo‘ladi.
- **Uchqun va Gaz Animatsiyalari** — Optik yorug‘lik uchqunlari (`.sparkles`), ko‘tariluvchi mikropufakchalar (`.fizz`) va suzuvchi fon nuqtalari (`.bg-dots`).
- **Sof CSS Bo‘limlararo O‘tish** — Yuqori menyu, tooltip ko‘rsatkichli yon nuqtalar (`:target` / `:has()`), pastki navigatsiya va scroll-driven animatsiyalar (`animation-timeline: view()`).
- **Qulay va Moslashuvchan** — Tor mobil ekranlar (`<= 640px`) uchun tartibli joylashuv va `@media (prefers-reduced-motion: reduce)` qo‘llab-quvvatlovi mavjud.

---

## 🥤 Ichimliklar Ro‘yxati

| # | Ichimlik | Bo‘lim ID | Rang Mavzusi | Rasm |
| :-: | :--- | :--- | :--- | :--- |
| `01` | **PEPSI** | `#bolim-1` | Sapfir Ko‘k va Qizil | [`IMG/PEPSI.png`](IMG/PEPSI.png) |
| `02` | **RED BULL** | `#bolim-2` | Chuqur To‘q Ko‘k va Qizil | [`IMG/RED_BULL.png`](IMG/RED_BULL.png) |
| `03` | **FANTA** | `#bolim-3` | Issiq Qahrabo va Apelsin | [`IMG/FANTA.png`](IMG/FANTA.png) |
| `04` | **SPRITE** | `#bolim-4` | Zumrad Yashil va Yalpiz | [`IMG/SPRITE.png`](IMG/SPRITE.png) |
| `05` | **COCA-COLA** | `#bolim-5` | To‘q Olcha va Alvon | [`IMG/COLA.png`](IMG/COLA.png) |
| `06` | **MTN DEW** | `#bolim-6` | To‘q Yashil va Laym Neon | [`IMG/DEW.png`](IMG/DEW.png) |
| `07` | **GORILLA** | `#bolim-7` | Bronza Ko‘mir va Yashil | [`IMG/GORILLA.png`](IMG/GORILLA.png) |
| `08` | **PURE WATER** | `#bolim-8` | Muzli Ko‘k va Moviy | [`IMG/WATER.png`](IMG/WATER.png) |

---

## 🎨 Animatsiya Arxitekturasi

<details>
<summary><strong>Sof CSS keyframe va interaktiv mexanizmlarni ko‘rish</strong></summary>

| Qatlam | Trigger | CSS Mexanizmi |
| :--- | :--- | :--- |
| **Bo‘lim Almashishi** | Skroll / havola | `view-timeline-name: --sec` + `cardIn` va `bottleIn` (`@supports (animation-timeline: view())`) |
| **Faol Menyu va Nuqtalar** | `#bolim-1`–`#bolim-8` | `:target` + `:has()` orqali `--c` chiziq va yon indikatorni sinxronlash |
| **Tinch Holatda Suzish** | Doimiy | `@keyframes float` (`4.6s ease-in-out infinite`) |
| **Butilka Hoveri** | `.bottle img:hover` | `@keyframes shake` (`0.6s`, 1×) → `@keyframes levitate` (`0.6s` dan keyin `4.6s infinite`) |
| **Karta Nurlanishi** | `.card:hover` | `--glow` rangidagi ko‘p qatlamli `box-shadow` va chegara yorug‘ligi |
| **Uchqun va Gaz** | Doimiy | `@keyframes glint` (`.sparkles span`) + `@keyframes rise` (`.fizz span`) + `@keyframes drift` (`.bg-dots span`) |

</details>

---

## 📁 Loyiha Tuzilishi

```text
Drinks/
├── index.html            # Asosiy 8 ta ichimlik bo‘limidan iborat sahifa
├── style.css             # Sodda, toza CSS stillar va WOW animatsiyalar
├── IMG/                  # Shaffof fonli yuqori sifatli PNG butilkalar (8 ta)
│   ├── PEPSI.png
│   ├── RED_BULL.png
│   ├── FANTA.png
│   ├── SPRITE.png
│   ├── COLA.png
│   ├── DEW.png
│   ├── GORILLA.png
│   └── WATER.png
├── assets/               # README uchun animatsiyali SVG bannerlar
├── LICENSE               # GNU General Public License v3.0
├── README.md             # Inglizcha hujjatlar
├── README.uz.md          # O'zbekcha hujjatlar
└── README.ru.md          # Ruscha hujjatlar
```

---

## ⚡ Ishga Tushirish

1. Repozitoriyni yuklab oling:
   ```bash
   git clone https://github.com/abdullokh-web/Drinks.git
   cd Drinks
   ```
2. **`index.html`** faylini istalgan zamonaviy brauzerda oching (yoki `python -m http.server 8000` / VS Code Live Server orqali ishga tushiring).

> [!NOTE]
> Skrollga bog‘liq `animation-timeline: view()` animatsiyasi Chromium brauzerlarda (Chrome/Edge 115+) to‘liq ishlaydi; silliq skroll, hover effektlari, uchqunlar va `:target` navigatsiyasi barcha zamonaviy brauzerlarda ishlaydi.

---

## 🌐 Ijtimoiy Sahifalar va Bog‘lanish

Muallif: **Abdullokh Odilov**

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
  <img src="assets/footer-glow.svg" alt="Animatsiyali Footer To'lqini" width="100%"/>
</div>
