<div align="center">

[![English](https://img.shields.io/badge/Язык-English-2563eb?style=for-the-badge)](README.md)
[![O'zbekcha](https://img.shields.io/badge/Язык-O'zbekcha-10b981?style=for-the-badge)](README.uz.md)
[![Русский](https://img.shields.io/badge/Язык-Русский-e31837?style=for-the-badge)](README.ru.md)

<br/>

<img src="assets/banner-ru.svg" alt="Коллекция Напитков — Анимированный баннер" width="100%"/>

<br/><br/>

[![Repo](https://img.shields.io/badge/GitHub-abdullokh--web%2FDrinks-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/abdullokh-web/Drinks)
[![HTML5](https://img.shields.io/badge/HTML5-Чистая%20вёрстка-E34F26?style=for-the-badge&logo=html5&logoColor=white)](index.html)
[![CSS3](https://img.shields.io/badge/CSS3-Чистые%20анимации-1572B6?style=for-the-badge&logo=css3&logoColor=white)](style.css)
[![Zero JS](https://img.shields.io/badge/JavaScript-0%25%20Только%20CSS-111827?style=for-the-badge)](#архитектура-анимаций)
[![Напитки](https://img.shields.io/badge/Коллекция-8%20напитков-f97316?style=for-the-badge)](#линейка-напитков)

<br/>

<img src="assets/palette-pulse.svg" alt="Цветовые темы 8 напитков" width="90%"/>

</div>

---

## ✨ О проекте

**Коллекция Напитков** — это интерактивная витрина на **чистом HTML и CSS** (полностью без JavaScript), выполненная в эстетике тёмной студийной съёмки с индивидуальной цветовой палитрой для каждого напитка, оптическими искристыми бликами и плавной анимацией переключения секций.

Каждый напиток представлен в отдельной полноэкранной секции (`100dvh`) с выступающей наклонённой стеклянной бутылкой, восходящими пузырьками газа, цветным свечением карточки при наведении и адаптивной вёрсткой для десктопа и мобильных устройств.

> [!TIP]
> Наведите курсор на любую **бутылку**, чтобы запустить плавную встряску (`shake`), переходящую в бесконечную левитацию (`levitate`), или наведите на **карточку**, чтобы зажечь объёмное свечение `box-shadow` в цвете напитка.

---

## 🚀 Основные возможности

- **100% Чистый HTML и CSS** — Без JavaScript, фреймворков и сборки; просто откройте [`index.html`](index.html) в любом современном браузере.
- **8 Уникальных Тем Оформления** — Индивидуальный градиент карточки, студийное свечение, цвет кнопки и фоновый индекс (`01`–`08`) для каждого бренда.
- **Физика Наведения на Бутылку (`shake` → `levitate`)** — При наведении на изображение бутылка встряхивается (`0.6s`), а затем продолжает бесконечно левитировать в цикле.
- **Свечение Карточки в Цвет Напитка** — При наведении на карточку усиливается объёмная цветная тень `box-shadow` и подсветка рамки в оттенке напитка.
- **Искристые Блики и Пузырьки** — Оптические точечные блики (`.sparkles`), поднимающиеся микропузырьки (`.fizz`) и мягкое боке на тёмном фоне (`.bg-dots`).
- **Переключение Секций на Чистом CSS** — Верхняя навигация, боковые точки с всплывающими подсказками (`:target` / `:has()`), нижний переключатель и scroll-driven анимации (`animation-timeline: view()`).
- **Адаптивность и Доступность** — Аккуратная перестройка карточек на узких экранах (`<= 640px`) и поддержка `@media (prefers-reduced-motion: reduce)`.

---

## 🥤 Линейка напитков

| # | Напиток | ID секции | Цветовая тема | Изображение |
| :-: | :--- | :--- | :--- | :--- |
| `01` | **PEPSI** | `#bolim-1` | Сапфирово-синий и алый | [`IMG/PEPSI.png`](IMG/PEPSI.png) |
| `02` | **RED BULL** | `#bolim-2` | Глубокий индиго и киноварь | [`IMG/RED_BULL.png`](IMG/RED_BULL.png) |
| `03` | **FANTA** | `#bolim-3` | Тёмный янтарь и апельсин | [`IMG/FANTA.png`](IMG/FANTA.png) |
| `04` | **SPRITE** | `#bolim-4` | Изумрудный и свежая мята | [`IMG/SPRITE.png`](IMG/SPRITE.png) |
| `05` | **COCA-COLA** | `#bolim-5` | Тёмно-вишнёвый и рубин | [`IMG/COLA.png`](IMG/COLA.png) |
| `06` | **MTN DEW** | `#bolim-6` | Глубокий зелёный и неон-лайм | [`IMG/DEW.png`](IMG/DEW.png) |
| `07` | **GORILLA** | `#bolim-7` | Бронзовый уголь и зелёный | [`IMG/GORILLA.png`](IMG/GORILLA.png) |
| `08` | **PURE WATER** | `#bolim-8` | Ледниковый синий и циан | [`IMG/WATER.png`](IMG/WATER.png) |

---

## 🎨 Архитектура анимаций

<details>
<summary><strong>Посмотреть ключевые CSS-кадры и триггеры анимаций</strong></summary>

| Слой | Триггер | CSS-механизм |
| :--- | :--- | :--- |
| **Смена секций** | Скролл / переход по якорю | `view-timeline-name: --sec` + `cardIn` и `bottleIn` (`@supports (animation-timeline: view())`) |
| **Активное меню и точки** | Якорь `#bolim-1`–`#bolim-8` | `:target` + `:has()` синхронизируют `--c` подчёркивание и боковой индикатор |
| **Левитация в покое** | Постоянно | `@keyframes float` (`4.6s ease-in-out infinite`) |
| **Наведение на бутылку** | `.bottle img:hover` | `@keyframes shake` (`0.6s`, 1×) → `@keyframes levitate` (`4.6s infinite` после `0.6s`) |
| **Свечение карточки** | `.card:hover` | Многослойный `box-shadow` и цветная рамка через `--glow` |
| **Блики и пузырьки** | Постоянно | `@keyframes glint` (`.sparkles span`) + `@keyframes rise` (`.fizz span`) + `@keyframes drift` (`.bg-dots span`) |

</details>

---

## 📁 Структура проекта

```text
Drinks/
├── index.html            # Основная страница витрины с 8 секциями напитков
├── style.css             # Простой, чистый CSS и WOW-анимации
├── IMG/                  # Прозрачные PNG-изображения бутылок (8 напитков)
│   ├── PEPSI.png
│   ├── RED_BULL.png
│   ├── FANTA.png
│   ├── SPRITE.png
│   ├── COLA.png
│   ├── DEW.png
│   ├── GORILLA.png
│   └── WATER.png
├── assets/               # Анимированные SVG-баннеры и разделители для README
├── LICENSE               # Лицензия GNU General Public License v3.0
├── README.md             # Документация на английском
├── README.uz.md          # Документация на узбекском
└── README.ru.md          # Документация на русском
```

---

## ⚡ Быстрый старт

1. Клонируйте репозиторий:
   ```bash
   git clone https://github.com/abdullokh-web/Drinks.git
   cd Drinks
   ```
2. Откройте **`index.html`** в браузере (или запустите локальный сервер командой `python -m http.server 8000` / через VS Code Live Server).

> [!NOTE]
> Анимации скролла `animation-timeline: view()` поддерживаются нативно в браузерах на базе Chromium (Chrome/Edge 115+), а плавная прокрутка, эффекты наведения, блики и навигация `:target` работают во всех современных браузерах.

---

## 🌐 Социальные сети и контакты

Автор: **Abdullokh Odilov**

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
  <img src="assets/footer-glow.svg" alt="Анимированная волна футера" width="100%"/>
</div>
