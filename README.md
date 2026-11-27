# LEVIATHAN Wiki — GitHub Pages

Готовый статический сайт. Никаких сборок, Node.js или платного хостинга не требуется.

## Публикация через GitHub Pages (с телефона)
1. Создай репозиторий на GitHub: `leviathan-wiki`.
2. При создании выбери **Public**. README можно оставить включённым.
3. Открой репозиторий → **Add file** → **Upload files**.
4. Загрузи все файлы и папки из этой ZIP-архивной папки (не сам ZIP): `index.html`, `style.css`, `app.js`, `content.json`, `logo.png`, `.nojekyll`, `README.md`.
5. Нажми **Commit changes**.
6. Перейди в **Settings → Pages**.
7. В **Build and deployment** выбери **Deploy from a branch**.
8. Branch: `main`, folder: `/ (root)` → **Save**.
9. Подожди минуту-две. GitHub покажет адрес сайта в разделе Pages, обычно `https://USERNAME.github.io/leviathan-wiki/`.

## Изменение контента

- В `content.json` можно менять заголовок, описание, роли, отделы и события истории.
- Для простого редактирования на сайте есть кнопка «Редактировать сайт», но изменения там хранятся только в текущем браузере.
- Чтобы опубликовать изменения, редактируй `content.json` в репозитории: открой файл → карандаш/Edit → внеси изменения → Commit changes.

## Формат `content.json`
- `roles`: массив строк — по одной роли на элемент.
- `departments`: массив строк — по одному отделу на элемент.
- `history`: список объектов, у каждого `year`, `title`, `description`.

Ссылки Discord/Telegram/YouTube находятся в `index.html`.
