# Чипс I — Великий король огромной страны

Официальный сайт кота Чипса I: королевский портрет, «Хроники королевства», указы и блок поддержки.

**Сайт:** https://kingchips.ru/  
**Репозиторий:** https://github.com/sScotch/chips-king

## Структура

- `index.html` — главная страница (статика, без сборки).
- `images/` — оптимизированные изображения сайта:
  - `chips-king-poster.jpg` — королевский портрет (1344×756);
  - `chips-king-throne.jpg` — иллюстрация для главной новости;
  - `chips-cat-pc.jpg` — настоящее фото Чипса на системном блоке;
  - `chips-kingdom.jpg` — вид на страну Чипса;
  - `chips-king-shrimp.jpg` — фото для новости «Король креветится».
- `og-image.jpg` — обложка 1200×630 для соцсетей и мессенджеров.
- `favicon.ico`, `favicon.svg`, `favicon-32x32.png`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png` — иконки сайта.
- `site.webmanifest` — манифест сайта.
- `robots.txt`, `sitemap.xml` — файлы для поисковых систем.
- `CNAME` — привязка к домену `kingchips.ru`.
- `.nojekyll` — отключает обработку Jekyll на GitHub Pages.
- `c3226479159926dd2f53f622ea9cdfca.txt` — ключ IndexNow для быстрого оповещения поисковиков об обновлениях.

## SEO

- Уникальные `title` и `description`, канонический адрес `https://kingchips.ru/`.
- Open Graph и Twitter Card для красивого превью в соцсетях и мессенджерах.
- Микроразметка Schema.org (`WebSite`, `Organization`, `WebPage`, `ImageObject`).
- Семантический `h1` («Чипс I — великий король огромной страны…»), иерархия заголовков `h2` → `h3`.
- Отдельные оптимизированные файлы изображений с описательными `alt` и `loading="lazy"` для изображений ниже первого экрана.
- `robots.txt` и `sitemap.xml` с изображениями.

## Поддержка

Блок «Поддержать короля Чипса» ведёт на DonationAlerts: https://www.donationalerts.com/r/kingchips

В подвале сайта показан счётчик просмотров страницы через бесплатный сервис [Abacus](https://jasoncameron.dev/abacus/) (без регистрации и cookie). Если сервис недоступен, счётчик скрывается.

## Локальный запуск

Откройте `index.html` в браузере или запустите локальный сервер из папки репозитория:

```bash
python3 -m http.server 8000
```
