# Чипс I — Великий король огромной страны / Chips I — Great King of a Vast Country

Официальный двуязычный сайт кота Чипса I: королевский портрет, «Хроники королевства», архив хроник, указы и блок поддержки.

**Сайт (RU):** https://kingchips.ru/  
**Сайт (EN):** https://kingchips.ru/en/  
**Архив хроник (RU):** https://kingchips.ru/archive/  
**Архив хроник (EN):** https://kingchips.ru/en/archive/  
**Репозиторий:** https://github.com/sScotch/chips-king

## Структура

- `index.html` — главная страница на русском (3 свежие новости + кнопка «Все хроники королевства»).
- `en/index.html` — английская версия главной.
- `archive/index.html` — архив всех хроник на русском.
- `en/archive/index.html` — архив всех хроник на английском.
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
- `robots.txt`, `sitemap.xml` — файлы для поисковых систем (4 страницы + hreflang + изображения).
- `CNAME` — привязка к домену `kingchips.ru`.
- `.nojekyll` — отключает обработку Jekyll на GitHub Pages.
- `c3226479159926dd2f53f622ea9cdfca.txt` — ключ IndexNow.
- `google64f254fd10c568f4.html`, `yandex_99bdba1ca34e72b2.html` — файлы подтверждения прав в Google Search Console и Яндекс Вебмастере.

## Хроники и поп-ап

- На главной показываются 3 последние новости; старые выпуски не переполняют страницу и доступны в архиве.
- Клик по карточке новости (или кнопке «Читать полностью» / «Read more») открывает поп-ап (`<dialog>`) с крупным фото, полным текстом, рубрикой, датой и номером выпуска.
- Поп-ап закрывается крестиком, кнопкой «Закрыть», кликом по фону или клавишей Esc; фокус возвращается на карточку.
- В архиве — все выпуски хроник (сейчас 5), оформленные теми же карточками с поп-апом.

## Языки и SEO

- Переключатель **RU / EN** в шапке; на главной и в архиве он ведёт на соответствующую языковую версию, якорь сохраняется.
- Отдельные URL для языков и архива, взаимные `hreflang` и `x-default`.
- У каждой страницы свои `title`, `description`, canonical, Open Graph / Twitter Card и микроразметка Schema.org (`WebSite`, `Organization`, `WebPage` / `CollectionPage`, `BreadcrumbList`).
- `robots.txt` и `sitemap.xml` с изображениями и языковыми alt-ссылками.

## Поддержка

Блок «Поддержать короля Чипса» / «Support King Chips» ведёт на DonationAlerts: https://www.donationalerts.com/r/kingchips

В подвале сайта показан счётчик просмотров страницы через бесплатный сервис [Abacus](https://jasoncameron.dev/abacus/) (без регистрации и cookie). Если сервис недоступен, счётчик скрывается.

## Локальный запуск

Запустите локальный сервер из папки репозитория:

```bash
python3 -m http.server 8000
```

Страницы: `http://localhost:8000/`, `/en/`, `/archive/`, `/en/archive/`.
