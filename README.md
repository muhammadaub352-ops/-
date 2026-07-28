# MOKKA — сайт кофейни

Одностраничный премиальный сайт кофейни. Чистый HTML/CSS/JS, все библиотеки и
шрифты лежат локально — работает без внешних CDN (важно для РФ-сетей) и офлайн.

## Что внутри

```
mokka-site/
├── index.html      ← главная страница (точка входа)
├── 404.html        ← страница «не найдено»
├── .nojekyll       ← отключает обработку Jekyll на GitHub Pages
├── fonts/          ← локальные шрифты Playfair Display + Manrope (кириллица)
├── js/             ← GSAP, ScrollTrigger, Lenis (локально)
└── img/            ← сюда кладите свои фото (см. файл внутри)
```

## Технологии

- Вёрстка: адаптив от 320px до десктопа, корректно на iPhone / iPad / Android.
- Анимации: GSAP + ScrollTrigger (ревилы, параллакс, счётчики), пар над чашкой на CSS.
- Плавный скролл: Lenis — включается только на десктопе; на тач-устройствах
  используется нативный инерционный скролл iOS (без лагов).
- Учтён iOS Safari: safe-area (чёлка), `svh` для высоты, инпуты 16px (нет авто-зума),
  `-webkit-backdrop-filter`, без синей вспышки при тапе.
- Уважается «Уменьшение движения» (prefers-reduced-motion) и клавиатурная навигация.

## Как выложить на GitHub Pages

### Способ 1 — через сайт GitHub (без командной строки)
1. Создай новый репозиторий на github.com (например, `mokka`).
2. Нажми **Add file → Upload files** и перетащи ВСЁ содержимое папки
   `mokka-site` (именно файлы внутри, а не саму папку), включая `.nojekyll`.
3. Commit changes.
4. Открой **Settings → Pages**. В разделе *Build and deployment*:
   Source = **Deploy from a branch**, Branch = **main**, папка = **/ (root)**. Save.
5. Через 1–2 минуты сайт будет по адресу:
   `https://<твой-логин>.github.io/mokka/`

### Способ 2 — через git
```bash
cd mokka-site
git init
git add -A
git commit -m "MOKKA site"
git branch -M main
git remote add origin https://github.com/<логин>/mokka.git
git push -u origin main
```
Затем включи Pages в Settings → Pages (Branch: main, /root).

## Что заменить под реальную кофейню

- Название, тексты, адрес, телефон, e-mail, часы работы — в `index.html`.
- Ссылки соцсетей — в футере (сейчас плейсхолдеры, помечены `TODO`).
- Меню и цены — объект `MENU` в `<script>` внизу `index.html`.
- Фото — см. `img/КАК_ДОБАВИТЬ_ФОТО.txt`.
- Форма брони пока только фронт (показывает «Спасибо»). Чтобы принимать заявки,
  подключи отправку в Telegram-бота / на почту / в CRM (BotHelp, SendPulse и т.п.).
