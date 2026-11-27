# Portfolio

Одна страница-витрина для профилей FL.ru и Kwork: что делаю, три живых кейса, как связаться.
HTML + CSS, без сборщиков и JS.

## Кейсы

1. [Лендинг для мастера](https://mirksun-lgtm.github.io/landing_portfolio/) — тексты, блоки, кнопка в Telegram с нуля.
2. [Вёрстка по Figma-макету](https://mirksun-lgtm.github.io/landing_figma/) — адаптив, макет → сайт.
3. [Лендинг услуг](https://mirksun-lgtm.github.io/landing_seo/) — SEO, форма заявки, инструкция по запуску.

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
4. Открыть `https://mirksun-lgtm.github.io/portfolio/` и проверить три ссылки на кейсы.
5. Если имя репозитория другое, поправить `og:url` и `og:image` в `index.html`.

## Чек-лист

- [x] Пять блоков: шапка, кейсы, услуги, как работаю, футер
- [x] Три карточки, у каждой живая ссылка и скриншот
- [x] Реальные контакты: @wilsonsun87, mirksun@gmail.com (без заглушек)
- [x] `lang="ru"`, один `h1`, title, description, OpenGraph, alt у картинок
- [x] Адаптив 1024 / 768 / 480 и 360 px без горизонтальной прокрутки
- [ ] Ссылка на витрину открывается после деплоя
- [x] Lighthouse: SEO / Accessibility / Best Practices = 100 (проверено на локальном сервере 27.11.2026)

## Лицензии

- Скриншоты взяты из трёх собственных репозиториев кейсов, указанных выше.
- Шрифт Epilogue распространяется по SIL Open Font License 1.1 (Google Fonts).
- Сторонних фотографий и иконок на странице нет.
