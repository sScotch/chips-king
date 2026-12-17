# Чипс I — Великий король огромной страны / Chips I — Great King of a Vast Country

Официальный двуязычный сайт кота Чипса I: королевский портрет, «Хроники королевства», указы и блок поддержки.

**Сайт (RU):** https://kingchips.ru/  
**Сайт (EN):** https://kingchips.ru/en/  
**Репозиторий:** https://github.com/sScotch/chips-king

## Структура

- `index.html` — главная страница на русском.
- `en/index.html` — английская версия страницы (переключатель RU / EN в шапке).
- `images/` — оптимизированные изображения сайта:
  - `chips-king-poster.jpg` — королевский портрет (1344×756);
  - `chips-king-throne.jpg` — иллюстрация для новости о присяге;
  - `chips-cat-pc.jpg` — настоящее фото Чипса на системном блоке;
  - `chips-kingdom.jpg` — вид на страну Чипса;
  - `chips-king-shrimp.jpg` — фото для новости «Король креветится»;
  - `chips-king-judges.jpg` — фото для новости «Подходить по одному: король оценивает подданных».
- `og-image.jpg` — обложка 1200×630 для соцсетей и мессенджеров.
- `favicon.ico`, `favicon.svg`, `favicon-32x32.png`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png` — иконки сайта.
- `site.webmanifest` — манифест сайта.
- `robots.txt`, `sitemap.xml` — файлы для поисковых систем (обе языковые версии + hreflang).
- `CNAME` — привязка к домену `kingchips.ru`.
- `.nojekyll` — отключает обработку Jekyll на GitHub Pages.
- `c3226479159926dd2f53f622ea9cdfca.txt` — ключ IndexNow.
- `google64f254fd10c568f4.html`, `yandex_99bdba1ca34e72b2.html` — файлы подтверждения прав в Google Search Console и Яндекс Вебмастере.

## Языки и SEO

- Переключатель **RU / EN** в шапке; выбранный якорь страницы сохраняется при переключении.
- Отдельные URL для языков: `/` (ru) и `/en/` (en), взаимные `hreflang` и `x-default`.
- У каждой версии свои `title`, `description`, Open Graph / Twitter Card и микроразметка Schema.org.
- Семантический `h1`, иерархия заголовков `h2` → `h3`, `alt` у всех изображений, `loading="lazy"` для изображений ниже первого экрана.
- `robots.txt` и `sitemap.xml` с изображениями и языковыми alt-ссылками.

## Поддержка

Блок «Поддержать короля Чипса» / «Support King Chips» ведёт на DonationAlerts: https://www.donationalerts.com/r/kingchips

В подвале сайта показан счётчик просмотров страницы через бесплатный сервис [Abacus](https://jasoncameron.dev/abacus/) (без регистрации и cookie). Если сервис недоступен, счётчик скрывается.

## Локальный запуск

Откройте `index.html` в браузере или запустите локальный сервер из папки репозитория:

```bash
python3 -m http.server 8000
```

Английская версия будет доступна по адресу `http://localhost:8000/en/`.
