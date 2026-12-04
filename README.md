# X — лендинг AI Shorts

Готовый адаптивный лендинг для сервиса автоматических faceless-видео. Структура и подача вдохновлены такими продуктами, как AutoShorts.ai, но тексты, графика и код — оригинальные.

**Живая версия:** https://zholomanovaza-boss.github.io/x-landing/

## Что внутри

- `upload/index.html` — собранная одностраничная версия (CSS и JS встроены). Именно этот файл опубликован на GitHub Pages.
- `standalone.html` — та же сборка, что и `upload/index.html`.
- `index.html`, `styles.css`, `script.js` — исходники для правок.
- `robots.txt` — базовый файл для поисковых роботов.

## Как открыть

`upload/index.html` или `standalone.html` можно открыть в браузере напрямую — страница работает без сборки и зависимостей.

Для работы с исходниками удобнее локальный сервер:

```bash
python -m http.server 4173
```

Затем откройте `http://localhost:4173`.

## Публикация на GitHub Pages

- Репозиторий: https://github.com/zholomanovaza-boss/x-landing
- Источник: **Settings → Pages → Deploy from a branch → `main` → `/ (root)`**.
- Чтобы обновить сайт, загрузите новый `index.html` в корень репозитория (файл из папки `upload`).

## Форма и заявки

Форма в модальном окне отправляет реальные заявки в Telegram через сервис CallMeBot:

```
https://api.callmebot.com/text.php?user=@Awqhdh&text=...
```

- Получатель — Telegram-аккаунт `@Awqhdh`, он авторизовал бота `@CallMeBot_txtbot`.
- Сообщение содержит email, тему серии, выбранный тариф и время отправки.
- В форме есть проверка email, скрытое honeypot-поле и состояния «Отправляем…» / ошибка.
- Сообщения приходят от бота CallMeBot (сторонний сервис), а не от собственного бота.
- Декоративные элементы макета (пункты сайдбара, play, платформы, «Сгенерировать план», чипы редактора, автопилот, голос) кликабельны и открывают ту же форму заявки — чтобы посетители не принимали макет за рабочий интерфейс. Работает мышью и клавиатурой (Enter/Space).

Если изменится Telegram-username получателя, обновите `LEAD_ENDPOINT` в `script.js`, пересоберите страницу (`build-standalone.js`) и загрузите новый `upload/index.html` в репозиторий. Новый получатель должен один раз отправить `/start` боту `@CallMeBot_txtbot`.

## Что заменить на своё

- **Название и логотип** — ищите `brand`, `brand-mark`, `brand-name` в `index.html` и стили `.brand-*` в `styles.css`.
- **Цвета** — CSS-переменные в начале `styles.css`: `--brand`, `--brand-2`, `--accent`, `--bg`.
- **Тарифы** — блок `.pricing-grid` в `index.html`; цены меняются через атрибуты `data-monthly` и `data-yearly`, подписи — через `data-price-note`.
- **FAQ** — блок `.faq-list`.
- **Ссылки в футере** — заменить `#top` и `mailto:hello@x.example` на реальные адреса.
- **Тексты** — все формулировки находятся прямо в `index.html`.

## Проверено

- Адаптивность: 1440, 1024, 800 и 390 px.
- Lighthouse: Accessibility 100, Best Practices 100, SEO 100.
- Нет горизонтального скролла и ошибок в консоли.
- Учитывается `prefers-reduced-motion`.
