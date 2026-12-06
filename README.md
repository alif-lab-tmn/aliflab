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
- Шрифты — папка `fonts`: Medeo Sans (заголовки, лицензия OFL в `fonts/Medeo-OFL.txt`) и Kreadon (текст).
- Видео первого экрана — `hero.mp4`, картинка-заглушка до загрузки — `hero-poster.jpg`.
- Графика поверх видео (панели, размеры) — в `index.html`, блок `vhud`.
