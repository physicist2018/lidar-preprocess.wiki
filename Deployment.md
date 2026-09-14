# Деплой

Проект собирается в **чистую статику** (адаптер `adapter-static`, SPA, `fallback: index.html`) и может быть размещён на любом статическом хостинге. Автоматический деплой настроен на **GitHub Pages** через GitHub Actions.

## GitHub Pages (автоматически)

Workflow — `.github/workflows/deploy.yml`. Запускается:

- при push в ветку `main`;
- вручную через **Actions → Deploy to GitHub Pages → Run workflow**.

Процесс (шаги job-а `build`):

1. `actions/checkout@v4` — получение кода;
2. `oven-sh/setup-bun@v2` — установка Bun;
3. `bun install --frozen-lockfile` — установка зависимостей по `bun.lock`;
4. вычисление `BASE_PATH`:
   - домен вида `user.github.io` → база пустая (`''`);
   - проект-страница (`user.github.io/<repo>`) → база `/<repo-name>`;
5. `bun run build:gh-pages` с `BASE_PATH` из окружения — сборка + копирование `404.html`;
6. `actions/upload-pages-artifact@v3` — публикация каталога `build` как артефакта;
7. job `deploy` (environment `github-pages`) — `actions/deploy-pages@v4` публикует на Pages.

## Ручная сборка и локальный предпросмотр

```sh
bun run build          # сборка в build/
bun run preview        # локальный предпросмотр
```

При предпросмотре/деплое в подкаталог (`/<repo>`) обязательно задайте `BASE_PATH`:

```sh
BASE_PATH=/lidar-preprocess bun run build
bun run preview
```

Иначе Vite сгенерирует абсолютные пути от корня домена и ассеты не найдутся.

## Деплой на другой хостинг

Поскольку артефакт — статика, достаточно скопировать каталог `build/` на любой хостинг, поддерживающий отдачу статических файлов с SPA-fallback:

- **GitHub Pages / GitLab Pages** — отдать `build/` как публичный каталог (SPA: настроить `404.html` или эквивалент);
- **Nginx**:

```nginx
location / {
    try_files $uri /index.html;
}
```

- **Netlify / Vercel** — указать «publish directory = build», «SPA fallback = index.html».

## Ключевые моменты

- `scripts/copy-404.mjs` копирует `build/index.html` → `build/404.html`: GitHub Pages для неизвестных путей (глубокие ссылки SPA) отдаёт `404.html`, что воспроизводит интерфейс приложения вместо пустой страницы.
- SPA работает полностью на клиенте, серверные эндпоинты не нужны.
- Данные пользователей живут в IndexedDB браузера по домену публикации: при смене домена сессии «переезжают» вместе с профилем браузера, а не с артефактом.

***

Начало: [Домой](Home) · [Устранение проблем](Troubleshooting)