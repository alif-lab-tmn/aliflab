# Сайт ALIF LAB

Одностраничный сайт зуботехнической лаборатории ALIF LAB. Обычный статичный HTML — работает на GitHub Pages бесплатно.

## Как выложить на GitHub Pages
1. На github.com создайте репозиторий, например `aliflab`.
2. Add file → Upload files → перетащите все файлы и папку `fonts` → Commit.
3. Settings → Pages → Source: Deploy from a branch → Branch: `main`, папка `/ (root)` → Save.
4. Через 1–2 минуты сайт будет по адресу `https://<ваш-логин>.github.io/aliflab/`.

Свой домен (например aliflab.ru): Settings → Pages → Custom domain.

## Что где менять
- Цены — в конце `index.html`, массив `PRICE`.
- Услуги — массив `SVC`.
- Телефон — ищите `79292638808`.
- Шрифты — папка `fonts` (ZT Neue Ralewe и Kreadon в формате woff2).
