# ГОРЫ-КНИГ — база знаний проекта

Документ описывает всё, что касается проекта: устройство, сборку, тесты,
git, принятые решения, статус кодревью и планы по публикации.
Короткая инструкция для запуска — в `README.md`, список замечаний — в `review.md`.

## 1. Что это

Статическая витрина букинистического магазина «ГОРЫ-КНИГ» (Сочи, Дагомыс).
Серверной части нет: каталог, фильтры, избранное, корзина и оформление заказа
работают в браузере. Данные — статичный массив на 14 демонстрационных лотов.

Три страницы:
- `index.html` — выбор версии (подсвечивает нужную по ширине экрана);
- `desktop.html` — настольная версия (сайдбар фильтров, поиск в шапке);
- `mobile.html` — мобильная версия (поиск под логотипом, бургер-меню,
  фильтры в выезжающей панели).

## 2. Стек и требования

- HTML + CSS + vanilla JS (ES5-стиль, IIFE), без фреймворков и сборщиков.
- Node.js 18+ нужен только для сборки и тестов (встроенный `node:test`).
- npm-зависимостей и `package.json` нет.
- Шрифты локальные: Cormorant Garamond + Inter (SIL OFL 1.1).

## 3. Структура репозитория

```
src/pages/            index.html, desktop.html, mobile.html — шаблоны с include
src/partials/shared/  overlay, drawer-cart, drawer-favorites, modal, toasts
src/partials/desktop/ header, hero, catalog, about, subscribe, footer, noscript
src/partials/mobile/  header, hero, catalog, about, subscribe, footer,
                      drawer-menu, drawer-filter, noscript
assets/css/           fonts.css (50), base.css (468), desktop.css (195), mobile.css (244)
assets/js/            data.js (271) — каталог, shop.js (1037) — вся логика
assets/fonts/         4 woff2 + 2 лицензии
scripts/build-site.js CLI сборки (11 строк)
scripts/lib/build.js  логика сборки (112 строк)
tests/                40 автотестов + helpers/dom.js (DOM-стаб)
dist/                 результат сборки, в git не коммитится
README.md             краткая инструкция
review.md             кодревью: 16 замечаний и статус
knigi.md              этот документ
```

## 4. Сборка

Команда: `node scripts/build-site.js` (логика — `scripts/lib/build.js`).

1. `expandIncludes()` склеивает шаблон страницы с partials: директива
   `<!-- include: partials/... -->` занимает целую строку.
2. `inlineAssets()` заменяет `<link rel="stylesheet" href="assets/css/...">`
   на `<style data-inlined="...">` и `<script src="..."></script>` на
   `<script data-inlined="...">`.
3. `inlineCssFile()` переводит `url('../fonts/*.woff2')` в
   `data:font/woff2;base64,...`.
4. Результат — автономные `dist/index.html`, `dist/desktop.html`,
   `dist/mobile.html` (CSS, JS и шрифты внутри).
5. `dist/gory-knig-site.zip` содержит `gory-knig/desktop.html`,
   `gory-knig/mobile.html` и `gory-knig/licenses/` — архив для передачи.

Особенности и ограничения сборки:
- требуется системная утилита `zip` (в API есть флаг `makeArchive: false`);
- инлайн срабатывает только на точные шаблоны тегов (`defer`, `media`,
  `integrity` в атрибутах сломают замену);
- `build()` перед сборкой удаляет папку `dist` целиком;
- сборка воспроизводима: повторный прогон даёт идентичные HTML (проверено тестом).

## 5. Тесты

Команда: `node --test` (40 тестов, сторонних библиотек нет).

```
tests/build.test.js        6  сборка, автономность, детерминизм, zip, ошибки
tests/pages.test.js        9  partials, разметка, id, якоря, ссылки версий
tests/shop.catalog.test.js 9  рендер, поиск, жанры, цена, редкости, сортировки
tests/shop.cart.test.js    9  корзина, избранное, бейджи, заказ, подписка
tests/shop.menu.test.js    5  аккордеон «Категории», панель меню, Escape, a11y
tests/index.test.js        2  выбор версии по ширине экрана
tests/helpers/dom.js          DOM-стаб: элементы, localStorage, фейковые таймеры
```

Принципы:
- детерминизм: таймеры подменены и «прокручиваются» вручную, `Math.random`
  зафиксирован (`ГК-5500` в тесте заказа), сеть не используется;
- изоляция: сборка идёт во временные папки, которые удаляются в `t.after`;
- DOM-стаб реализует только то, что использует `shop.js` (`classList`,
  `dataset`, `closest`, `querySelector(All)`, `innerHTML`, `setAttribute`);
- CSS и визуальная вёрстка тестами не покрыты, кроме проверок наличия правил.

## 6. Git

- Remote: `git@github.com:fitnesssensei/knigi.git`, ветка `main`,
  последний известный коммит — `773afd8`
  («partials и сборка, 38 автотестов, фиксы навигации и бейджей»).
- `.gitignore`: `.DS_Store`, `.clinerules`, `dist/`.
- В репозитории только исходники: `src/`, `assets/`, `scripts/`, `tests/`,
  документация. Сборка не коммитится — её запускают перед выкладкой.
- Автодеплоя нет. Правило проекта: коммиты и push делает владелец.

## 7. Данные (assets/js/data.js)

Глобальные массивы: `window.GORY_KNIG_BOOKS` (14 книг),
`GORY_KNIG_CATEGORIES` (7 разделов), `GORY_KNIG_CONDITIONS`
(Идеальное / Отличное / Хорошее).

Поля книги:
`id, title, author, year, publisher, place, pages, binding, condition,
category, tag, price, oldPrice, popularity, desc, cover {bg, fg, accent,
pattern, mark}`.

Обложки нарисованы типографикой (CSS-переменные из `cover`), изображений нет.
Признак редкости — `tag` = «Редкость» или «Антиквариат».

## 8. Логика (assets/js/shop.js)

Один IIFE, состояние в объекте `state`:
`category, conditions[], rareOnly, maxPrice, sort, query, cart[], favs[],
checkout, order, lastFocus`.

Хранение: `localStorage` — `gory-knig:cart:v1` и `gory-knig:favs:v1`
(ошибки чтения/записи глушатся — приватный режим не ломает страницу).

Ключевые функции:
- `filteredBooks()` — категория + сохранность + редкости + цена + поиск,
  затем сортировка (по популярности, цене, году);
- `renderCatalog()` — карточки, счётчик, `aria-pressed` жанров, активность
  фильтров, синхронизация значений контролов;
- `renderCart()` / `renderFavorites()` / `renderCard`-разметка;
- `renderBadges()` — считает только существующие книги (защита от устаревших id);
- `toggleCart()` / `toggleFav()` / `addAllFavorites()` / `submitCheckout()`;
- `openPanel()` / `closePanels()` — общие боковые панели, оверлей,
  блокировка прокрутки, `aria-expanded` у бургера (`syncPanelOpeners`);
- `toggleMenuCategories()` — аккордеон «Категории» в мобильном меню;
- `applySearch()` — поиск с задержкой 140 мс; первый символ в поиске шапки
  прокручивает к каталогу (один раз за сессию ввода);
- `scrollToCatalog()` — плавный переход к `#catalog` (защищён от отсутствия
  `scrollIntoView`);
- `openBook()` / `closeBookModal()` — карточка книги в модальном окне;
- `toast()` — уведомления с автоскрытием через таймеры.

Безопасность: все текстовые поля разметки проходят через `esc()`
(экранирование `& < > "`), поэтому будущие данные из API не дадут XSS.


## 9. CSS

- `fonts.css` — `@font-face` с локальными woff2 (cyrillic + latin).
- `base.css` — переменные палитры (`:root`: `--paper, --ink, --violet,
  --lilac, --line, --radius, --ease`), типографика, кнопки, карточки книг,
  панели (`.drawer`), модальное окно, тосты. Плюс `scroll-margin-top: 16px`
  для секций с `id`.
- `desktop.css` — шапка 74 px, сайдбар каталога, сетка карточек;
  `scroll-margin-top: 90px`.
- `mobile.css` — шапка в две строки (логотип + иконки, затем поиск на всю
  ширину), нижние панели-«шторки», правая панель меню (`.drawer--menu`),
  карточки-строки, `scroll-margin-top: 132px`.
- Палитра меняется в одном месте — блок `:root` в `base.css`.
- Порядок подключения важен: `fonts → base → desktop|mobile`; версия
  переопределяет базовые правила (например, `scroll-margin-top`).

## 10. Мобильная версия: как устроена

- Шапка sticky: логотип + иконки (избранное, корзина, бургер), ниже —
  поле поиска на всю ширину, отделённое линией.
- Поиск живёт только в шапке; отдельной панели поиска больше нет.
- Бургер открывает правую панель меню (`#mobile-menu`): «Новые книги»,
  «Категории» (аккордеон с 7 жанрами), «Бэстселлеры», «Авторы», «Вход».
  Пункты, кроме жанров, пока без действий — по договорённости.
- Выбор жанра применяет фильтр и закрывает меню.
- Фильтры и сортировка — в нижней панели «Фильтры» (сохранность, цена,
  редкости, сортировка). Кнопка «Показать» закрывает панель.
- Корзина и избранное — нижние панели.

## 11. Настольная версия: как устроена

- Шапка: логотип, навигация, поиск, избранное, корзина.
- Каталог: слева сайдбар (разделы с числом книг, сохранность, цена,
  редкости, сброс), справа тулбар (счётчик + сортировка) и сетка карточек.
- Навигация в шапке и подвале ведёт на `#catalog`, `#about`, `#subscribe`,
  `#contacts`.

## 12. История и принятые решения

1. Мобильная версия: убраны кнопки «Каталог»/«О магазине» из первого экрана.
2. Создано бургер-меню; состав пунктов задан владельцем
   (Новые книги, Категории, Бэстселлеры, Авторы, Вход), панель выезжает справа.
3. Жанры перенесены из каталога в меню и раскрываются по кнопке «Категории».
4. Шапка мобильной версии стала двухстрочной, поиск — во всю ширину,
   панель поиска удалена.
5. Сортировка спрятана в панель «Фильтры».
6. Вёрстка разбита на `src/pages` + `src/partials`; сборка вынесена
   в `scripts/lib/build.js`, старые файлы из корня удалены.
7. Архив `gory-knig-site.zip` пересобирается той же командой.
8. Написаны автотесты (40), README переписан, добавлен `review.md`.
9. Инициализирован git, подключён GitHub, настроен `.gitignore`.
10. Исправлены критичные пункты кодревью (1–3) и пункты доступности (4–5).

## 13. Кодревью: статус

Подробности — в `review.md`. Текущий статус:

- ✅ 1. `scroll-margin-top` под sticky-шапку (90 px desktop / 132 px mobile).
- ✅ 2. Первый ввод в поиске шапки прокручивает к каталогу.
- ✅ 3. Бейджи считают только существующие книги.
- ✅ 4. `aria-label` кнопки корзины учитывает состояние (карточка, избранное,
  детальная карточка).
- ✅ 5. Бургер: `aria-expanded` + `aria-controls`, панель меню с `id`.
- ⬜ 6. iOS-зум: поля поиска и подписки `font-size: 14px` (нужно ≥16 px).
- ⬜ 7. Нет `prefers-reduced-motion`.
- ⬜ 8. Дубли `.book-detail__buy` в `mobile.css`.
- ⬜ 9. Нет favicon, OG/Twitter, canonical, robots.txt, sitemap.xml, 404.
- ⬜ 10. Мёртвый селектор `.drawer__close` в `openPanel()`.
- ⬜ 11. Inline-стиль в `src/partials/mobile/noscript.html`.
- ⬜ 12. `money()` зависит от ICU (`toLocaleString('ru-RU')`).
- ⬜ 13. Сборка требует системный `zip`, нет флага в CLI.
- ⬜ 14. Инлайн ассетов по строгим regex-шаблонам.
- ⬜ 15. `fs.rmSync(dist)` удаляет папку целиком.
- ⬜ 16. Пункты меню без действий — для прода скрыть или `disabled`.

## 14. Публикация (план)

Варианты размещения:
1. Один домен с Django: nginx отдаёт `dist/`, Django — `/api/` и `/admin/`
   (нет CORS, простые cookies, лучше для SEO).
2. Раздельно: статика на Netlify / Cloudflare Pages / Vercel, API на
   поддомене + `django-cors-headers`.
3. GitHub Pages: сборка в Actions (`node scripts/build-site.js` →
   `upload-pages-artifact`), в репозитории исходники.

Чек-лист перед публикацией:
- заменить демо-контакты (телефон, `hello@gory-knig.example`) и убрать
  пометки «демонстрационный проект»;
- favicon + `apple-touch-icon`, OG/Twitter-теги, `canonical`;
- `robots.txt`, `sitemap.xml`, `404.html`;
- решить судьбу двух версий (авторедирект по ширине/UA или адаптив);
- HTTPS, сжатие и кэширование статики (заголовки/`_headers`/`.htaccess`);
- подключить реальный приём заказов и подписки (сейчас только уведомление).

## 15. Интеграция с Django-админкой

Проект админки: `/Users/rustamismagilov/Desktop/ready` (отдельный репозиторий).

Что уже есть:
- Django 5.1.4, PostgreSQL, `python-decouple`, приложение `admin_panel`,
  проект `shop_admin`;
- модели: `Category`, `Book` (~60 полей: `title, author, genre, category,
  series, publisher, publication_year, condition, cover_type, book_type,
  language, pages, description, price, old_price, stock, isbn, photos
  (JSONField, до 10 путей в `media/book_photos`), created_at/updated_at,
  created_by`), `OzonTemplate`, прокси `ManualBook`/`EksmoBook`;
- админка `django.contrib.admin`, страницы `/shop/` (dashboard, products,
  orders, customers — пока шаблоны без данных);
- `/` редиректит на `/admin/`; `MEDIA_URL=/media/`; `DEBUG` и
  `ALLOWED_HOSTS` берутся из `.env`.

Чего нет: публичного API (DRF не подключён), моделей заказов, клиентов,
подписок.

План (не реализовано):
1. Эндпоинты: `GET /api/categories/`, `GET /api/books/` (фильтры, поиск,
   сортировка, пагинация — база большая), `GET /api/books/<id>/`,
   `POST /api/orders/`, `POST /api/subscribe/`.
2. Сопоставление полей: `title→title, author→author, category→category.name,
   year→publication_year, price→price, condition→condition,
   cover→photos[0]`; поля `popularity` в модели нет — сортировать по
   `created_at` или добавить поле.
3. Фронт: `assets/js/api.js` вместо статичного `data.js`, состояния
   «загрузка / пусто / ошибка», заказ и подписка через POST, картинки
   обложек с фолбэком на типографику.
4. Размещение по варианту 1 (один домен) или 2 (CORS) из раздела 14.
5. Прод-настройки Django: `ALLOWED_HOSTS` явным списком, `/media/` через
   nginx, `SECRET_KEY` в окружении, HTTPS-заголовки.

## 16. Команды-шпаргалка

```bash
node scripts/build-site.js     # собрать dist/ и архив
node --test                    # все автотесты (40)
node --test tests/shop.cart.test.js   # один файл тестов
node --check assets/js/shop.js  # синтаксис JS
git status --short             # что изменено
git add . && git commit -m "…"  # коммит (делает владелец)
git push origin main           # отправка на GitHub
```

Открыть результат: `dist/index.html` (выбор версии),
`dist/desktop.html`, `dist/mobile.html`.

## 17. Ограничения и известные проблемы

- Каталог статичный (14 лотов), заказ и подписка никуда не отправляются.
- Телефон и почта — демонстрационные, в подвале пометка «демонстрационный
  проект».
- Две отдельные версии сайта → дублирование контента для поисковиков
  (нужен `canonical` либо единая адаптивная вёрстка).
- Автотесты не проверяют CSS/визуал; DOM-стаб не полноценный браузер.
- В сборке жёсткая зависимость от системного `zip`.
- `dist/` не коммитится: без запуска сборки страницы не обновятся.

## 18. Соглашения проекта

- Комментарии и тексты — на русском; код в ES5-стиле, IIFE, без фреймворков.
- Минимальный diff: не переформатировать посторонние строки, не трогать
  несвязанные файлы.
- Любое изменение функционала сопровождается тестом (`node --test`).
- Правки только в `src/` и `assets/`; `dist/` — результат сборки.
- Коммиты и push делает владелец; сообщения на русском.
- Новые зависимости не добавляются без согласования.

