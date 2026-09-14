# Конфигурация

Конфигурация проекта сосредоточена в нескольких файлах:

- `vite.config.js` — параметры сборки Vite и SvelteKit;
- `package.json` — скрипты и зависимости;
- `jsconfig.json` — настройки проверки типов (JSDoc);
- `.github/workflows/deploy.yml` — автоматический деплой на GitHub Pages;
- `.npmrc`, `prettier.config.js`, `.prettierignore` — прочие настройки инструментов.

## Входная точка сборки: `vite.config.js`

```js
const basePath = ((globalThis).process?.env?.BASE_PATH ?? '').trim();

export default defineConfig({
	plugins: [
		tailwindcss(),
		sveltekit({
			compilerOptions: {
				runes: ({ filename }) =>
					filename.split(/[/\\]/).includes('node_modules') ? undefined : true
			},
			adapter: adapter({
				fallback: 'index.html'
			}),
			...(basePath && {
				paths: { base: basePath }
			})
		})
	]
});
```

Ключевые решения:

- **Runes-режим Svelte 5** включён принудительно для всего проекта (кроме `node_modules`). Ран-синтаксис (`$state`, `$props`, `$derived`, `$effect`) используется во всех компонентах приложения.
- **Статический адаптер** (`@sveltejs/adapter-static`) с `fallback: 'index.html'` — приложение работает как чистый SPA, рендерится только на клиенте.
- **`BASE_PATH`** из переменной окружения подставляется в `paths.base` SvelteKit — это необходимо для деплоя на GitHub Pages по пути `https://user.github.io/<repo>/`. При пустом значении база пуста (домен корня, например `user.github.io`).

### Таблица параметров

| Параметр | Тип | По умолчанию | Назначение |
|---|---|---|---|
| `BASE_PATH` | env | `''` | Базовый путь публикации (например `/lidar-preprocess`) |
| `adapter.fallback` | string | `'index.html'` | SPA-fallback для глубоких ссылок |
| `runes` | функции/boolean | `true` | Ран-режим Svelte 5 |
| `plugins[0]` | Tailwind | — | Tailwind CSS 4 через `@tailwindcss/vite` |

## Переменные окружения

Единственная переменная, влияющая на сборку, — **`BASE_PATH`**:

```sh
# деплой на корень домена (например user.github.io)
BASE_PATH= bun run build

# деплой в подкаталог проекта GitHub Pages
BASE_PATH=/lidar-preprocess bun run build
```

В CI GitHub Actions переменная вычисляется автоматически:

```yaml
if [[ "${{ github.repository }}" == *.github.io ]]; then
  echo "base=" >> "$GITHUB_OUTPUT"
else
  echo "base=/${{ github.event.repository.name }}" >> "$GITHUB_OUTPUT"
fi
```

## Формат данных/параметры приложения

Параметры работы самого приложения (зенитный угол, состояние молекулярной привязки, ширина левой панели, выбор каналов) не задаются конфигурационными файлами — они сохраняются в составе **рабочих сессий** в IndexedDB. Подробнее: [Сессии и хранение](Sessions-Persistence).

## Проверка типов: `jsconfig.json`

Проект написан на JavaScript с **JSDoc-аннотациями типов** (strict JSDoc проверка через `svelte-check`). Настройки `jsconfig.json` включают:

- `checkJs: true` — проверка типов в JS-файлах;
- `moduleResolution` и алиас `$lib` → `src/lib` — совпадает с алиасом SvelteKit.

## Форматирование: Prettier

Конфигурация `prettier.config.js` подключает плагины:

- `prettier-plugin-svelte` — форматирование `.svelte`;
- `prettier-plugin-tailwindcss` — упорядочивание Tailwind-классов.

Применяйте перед сохранением: `bun run format` (проверка — `bun run lint`).

## Внутренние константы (не конфигурация)

Часть «поведенческих» констант зашита в коде и может интересовать при тонкой настройке:

| Константа | Значение | Где |
|---|---|---|
| `MEDIAN_WINDOW_MAX` | `101` | Максимальный размер окна медианного фильтра, `store.js` |
| `UNFOLD_MAX_ROWS` / `UNFOLD_MAX_COLS` | `2500` / `2500` | Разрешение сетки развёртки, `store.js` |
| `UNFOLD_RANGE_SAMPLES` | `200000` | Оценка перцентильной цветовой шкалы, `store.js` |
| Зенитный угол | `0…80°` | Диапазон допустимых значений |
| `SCHEMA_VERSION` | `1` | Версия формата снапшотов сессий, `snapshot-core.js` |
| `APP_VERSION` | `'1'` | Версия приложения в снапшотах |

***

Далее: [Использование](Usage) · [Деплой](Deployment)