# Portfolio

Одна страница-витрина для профилей FL.ru и Kwork: что делаю, пять живых кейсов, как связаться.
HTML + CSS, без сборщиков и JS.

## Кейсы

1. [Лендинг для мастера](https://mirksun-lgtm.github.io/landing_portfolio/) — тексты, блоки, кнопка в Telegram с нуля.
2. [Вёрстка по Figma-макету](https://mirksun-lgtm.github.io/landing_figma/) — адаптив, макет → сайт.
3. [Лендинг услуг](https://mirksun-lgtm.github.io/landing_seo/) — SEO, форма заявки, инструкция по запуску.
4. [Игра «Крестики-нолики»](https://mirksun-lgtm.github.io/krestiki-noliki/) — TypeScript, 4 сложности ИИ, статистика, 265 тестов, CI.
5. [Расписание ребёнка](https://schedule-sofia.onrender.com/) — веб-приложение и Telegram-бот: расписание, импорт из Excel, база данных, тесты. Хостинг бесплатный, первый запуск до 30 секунд.

Скриншоты кейсов лежат в `screenshots/` и не зависят от чужих путей. Оригинальные PNG оставлены как источники; страница загружает лёгкие JPG-копии (~300 КБ вместо 7,9 МБ).

## Запуск локально

Открыть `index.html` в браузере. Вариант с локальным сервером:

```
python -m http.server 8000
```

Затем `http://localhost:8000`.

## Деплой на GitHub Pages

1. Создать репозиторий `portfolio` под аккаунтом `mirksun-lgtm`.
2. `git remote add origin https://github.com/mirksun-lgtm/portfolio.git` и `git push -u origin main`.
3. В репозитории: Settings → Pages → Deploy from a branch → `main` / `root`.
4. Открыть `https://mirksun-lgtm.github.io/portfolio/` и проверить пять ссылок на кейсы.
5. Если имя репозитория другое, поправить `og:url` и `og:image` в `index.html`.

## Чек-лист

- [x] Пять блоков: шапка, кейсы, услуги, как работаю, футер
- [x] Пять карточек, у каждой живая ссылка и скриншот
- [x] Реальные контакты: @wilsonsun87, mirksun@gmail.com (без заглушек)
- [x] `lang="ru"`, один `h1`, title, description, OpenGraph, alt у картинок
- [x] Адаптив 1024 / 768 / 480 и 360 px без горизонтальной прокрутки
- [x] Ссылка на витрину открывается после деплоя (https://mirksun-lgtm.github.io/portfolio/)
- [x] Lighthouse: SEO / Accessibility / Best Practices = 100 (локально и на живой странице, 08.12.2026)

## Лицензии

- Скриншоты сделаны с собственных проектов (лёндинги и игра — из репозиториев кейсов, приложение — с живого сайта).
- Шрифт Epilogue распространяется по SIL Open Font License 1.1 (Google Fonts).
- Сторонних фотографий и иконок на странице нет.
