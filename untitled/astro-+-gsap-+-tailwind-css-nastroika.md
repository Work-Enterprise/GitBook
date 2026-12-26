---
description: >-
  Как настроить связку Astro + GSAP + Tailwind CSS для GitHub Pages на примере
  сайта организации Work-Enterprise
---

# Astro + GSAP + Tailwind CSS — настройка

Сайт организации: https://work-enterprise.github.io/work20mb.github.io/\
Репозиторий: https://github.com/Work-Enterprise/work20mb.github.io\
Стек: Astro 5, GSAP 3, Tailwind CSS 4, GitHub Pages, GitHub Actions.\
\
\## 1. Установка\
\
Требуется Node.js 20 и npm.\
\
npm install astro gsap tailwindcss @tailwindcss/vite\
\
В package.json нужны скрипты dev, build и preview, запускающие astro dev, astro build и astro preview.\
\
\## 2. Структура проекта\
\
\- package.json — зависимости и скрипты\
\- astro.config.mjs — конфигурация Astro, Tailwind и GitHub Pages\
\- src/pages/index.astro — главная страница «Инструкции — система Mykhailo» с 8 карточками разделов\
\- src/styles/global.css — подключение Tailwind и тема\
\- .github/workflows/deploy.yml — сборка и деплой на GitHub Pages\
\
\## 3. Конфиг под GitHub Pages\
\
В astro.config.mjs укажите site и base. Для организации Work-Enterprise и репозитория work20mb.github.io адрес сайта — https://work-enterprise.github.io/work20mb.github.io/, поэтому site равен https://work-enterprise.github.io, а base равен /work20mb.github.io. Tailwind подключается плагином @tailwindcss/vite в секции vite.plugins.\
\
\## 4. Tailwind CSS\
\
В src/styles/global.css первая строка импортирует Tailwind: @import "tailwindcss";. Свои цвета и шрифт задаются в блоке @theme, после чего доступны классы вида bg-bg, text-ink, text-accent и from-accent. Файл стилей импортируется в начале src/pages/index.astro.\
\
\## 5. GSAP-анимации\
\
GSAP импортируется в клиентском script внутри index.astro вместе с плагином ScrollTrigger. Hero-блок анимируется при загрузке: gsap.from по селектору .hero-anim с прозрачностью, сдвигом по Y и stagger. Карточки разделов анимируются при прокрутке: gsap.from по селектору .card с scrollTrigger на секции #sections и стартом top 80%.\
\
\## 6. GitHub Actions деплой\
\
Workflow .github/workflows/deploy.yml запускается при push в main и вручную. Job build: checkout, setup-node 20, npm install, npm run build, upload-pages-artifact с папкой dist. Job deploy публикует артефакт через actions/deploy-pages. Нужны permissions: contents read, pages write, id-token write. В настройках репозитория Settings — Pages источником должен быть GitHub Actions.\
\
\## 7. Проверка\
\
После push откройте вкладку Actions и дождитесь успешного завершения workflow «Deploy Astro site to GitHub Pages». Затем проверьте сайт организации: https://work-enterprise.github.io/work20mb.github.io/ — должна открыться страница «Инструкции — система Mykhailo» с анимациями hero и карточек.\
\
\
Сайт-хаб: выбор платформы\
\
Платформа — роль\
• Astro/Next.js + Vercel — основной сайт-хаб, полный контроль, домен и поддомены.\
• Framer — быстрый дизайн и лендинги.\
• Webflow — визуальная CMS и маркетинг.\
• Carrd / Notion Super.so — простые страницы поверх Notion.\
• Tilda — быстрые лендинги и формы.\
\
Архитектура: основной домен — хаб, поддомены — сервисы и разделы. Формы — HubSpot. Консолидация Wix: перенести содержимое и редиректы на выбранную платформу, не держать параллельные версии.\
\
Ссылки: https://astro.build, https://framer.com, https://webflow.com, https://super.so, https://vercel.com, https://docs.astro.build/en/guides/deploy/vercel\
Хостинг-альтернативы: Netlify, Cloudflare Pages/Workers, Render, Railway, Fly.io.\
\
PARA: Resource, область «Работа и инженерия».\
\
Конструкторы и портфолио\
\
Конструкторы: Ghost, GitHub Pages, WordPress, Wix, Webflow, Framer, Readymag.\
Портфолио: Behance, Dribbble, Adobe Portfolio, Notion+Super, Bento.me, Carbonmade, Pinterest.\
Также: WebsitePlanet project management, NetCom Learning certifications, YouTube playlist.\
\
Bash vs PowerShell — экосистемы\
Bash: Linux/macOS, текстовые потоки, POSIX-утилиты, скрипты и CI. PowerShell: Windows и кроссплатформенно, объектный конвейер, администрирование Microsoft/Windows. Выбор по платформе и экосистеме: серверы и контейнеры — Bash; Windows/M365 администрирование — PowerShell.\
\
Markdown — LinkedIn pulse\
Markdown для LinkedIn pulse: заголовки, списки, ссылки и выделение; перед публикацией проверить рендер, так как LinkedIn ограниченно поддерживает Markdown.\
\
JavaScript\
Заметка Google Keep «JavaScript» без содержания: тема dev-раздела для дальнейшей проработки. JavaScript — язык веб-разработки: браузерный интерфейс, серверная логика и автоматизация. PARA: Resource, область «Работа и инженерия».\
\
SendPulse, портфолио и Bento.me\
SendPulse — вариант для сайта-портфолио и коммуникации с аудиторией; Bento.me — страница-хаб ссылок портфолио. Связка для сайт-хаба: основная страница, портфолио и ссылки на профили. PARA: Resource, область «Работа и инженерия».\
\
Kit — маркетинг и рассылка\
Kit: тарифы и условия — https://kit.com/pricing . Сервис email-маркетинга и рассылки для аудитории сайта; перед выбором проверить лимиты подписчиков и функции автоматизации. PARA: Resource, область «Цифровые аккаунты и сервисы».\
\
Developer-сайт — домен, хостинг и блог\
Developer-сайт: домен, GitHub Pages, Vercel, Netlify и WordPress-блог как варианты сайт-хаба. PARA: Resource, область «Работа и инженерия».\
\
Headless CMS — Strapi, Ghost, Sanity, Directus\
Headless CMS: Strapi, Ghost, Sanity, Directus; связка WordPress + Netlify, WP2Static и Jamstack (https://jamstack.org), хостинг Netlify (https://netlify.com). PARA: Resource, область «Работа и инженерия».\
\
Site.pro — конструктор сайтов\
Site.pro — конструктор для сайт-хаба и быстрых страниц. PARA: Resource, область «Работа и инженерия».\
\
PythonAnywhere — dev и хостинг, virtualenv\
PythonAnywhere: хостинг Python-приложений и virtualenv; личный поддомен хранится только в Notion. PARA: Resource, область «Работа и инженерия».\
\
IDE Visual Studio — dev\
Visual Studio — IDE для разработки. PARA: Resource, область «Работа и инженерия».\
\
Citizen Development — SeaTable и RPA PIX\
Citizen Development: SeaTable и RPA PIX для гражданской разработки и автоматизации без глубокой разработки. PARA: Resource, область «Работа и инженерия».
