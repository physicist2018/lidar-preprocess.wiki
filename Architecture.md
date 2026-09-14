# Архитектура

Приложение — клиентское SPA на **SvelteKit** (adapter-static, режим runes Svelte 5), стили — **Tailwind CSS 4**, графики — **Plotly.js** (загружается динамически). Вся логика обработки лидарных данных выполняется в браузере.

## Обзор структуры

```
lidar-preprocess/
├── .github/workflows/deploy.yml     # CI/CD: сборка + деплой на GitHub Pages
├── scripts/copy-404.mjs             # копирование index.html → 404.html для Pages
├── src/
│   ├── app.html                     # HTML-оболочка
│   ├── app.d.ts / bun-test.d.ts     # объявления типов
│   ├── routes/
│   │   ├── +layout.js               # загрузчик (пусто, SPA)
│   │   ├── +layout.svelte           # корневой layout: favicon, children
│   │   ├── +page.svelte             # главный экран рабочего пространства
│   │   └── layout.css               # глобальные стили Tailwind
│   └── lib/
│       ├── index.js                 # точка входа $lib (служебная)
│       ├── molecular.js             # физика молекулярной привязки (чистые функции)
│       ├── assets/favicon.svg
│       ├── state/
│       │   ├── store.js             # глобальные хранилища + все операции обработки
│       │   ├── sessions.js          # CRUD сессий, boot, dirty-слежение
│       │   ├── snapshot.js          # capture/apply снапшотов
│       │   ├── snapshot-core.js     # чистые validate/migrate/clamp
│       │   ├── snapshot.test.js     # bun-тесты snapshot-core
│       │   └── storage.js           # низкоуровневый слой IndexedDB
│       └── components/
│           ├── FileList.svelte      # список файлов (чекбоксы, двойной клик)
│           ├── FileActions.svelte   # панель кнопок операций + диалоги
│           ├── NonModalWindow.svelte# плавающее окно: график или развёртка
│           ├── SessionPicker.svelte # диалог рабочих сессий
│           ├── ErrorDialog.svelte   # глобальный диалог ошибок
│           └── …Dialog.svelte       # диалоги операций (см. ниже)
├── static/robots.txt
├── vite.config.js                   # конфигурация Vite/SvelteKit/Tailwind
├── jsconfig.json                    # путь $lib + проверка типов
├── bun.lock / package.json
└── prettier.config.js
```

## Слой состояния (`src/lib/state`)

Ядро приложения — модуль **`store.js`**: он содержит хранилища (`writable` Svelte) и практически всю бизнес-логику.

### Хранилища (`store.js`)

| Хранилище | Тип | Назначение |
|---|---|---|
| `files` | `Array<{id,name,size,selected}>` | Список открытых файлов |
| `licelFiles` | `Map<id, LicelFile>` | Данные файлов рабочего набора |
| `licelDataTouched` | `number[] \| null` | Какие файлы изменились в последней публикации (для точечной перерисовки окон) |
| `openWindows` | `Array<window>` | Открытые немодальные окна |
| `leftPanelPercent` | number | Ширина левой панели, % |
| `sessionEpoch` | number | Счётчик перемонтирования окон при восстановлении сессии |
| `zenithAngle` | number | Зенитный угол, градусы |
| `molecularState` | object | Состояние последней молекулярной привязки |
| `savedChannelSelection` | `Record<string,boolean> \| null` | Глобально запомненный выбор каналов |
| `backgroundRemoval`, `medianFilter`, `cropByHeightConfig` | object | Значения форм диалогов |
| `errorMessage` | string | Текст глобального диалога ошибок (`''` — скрыт) |

### Публикация данных

Единая точка оповещения окон об изменении данных — `publishLicelData(map, touchedIds)`:

- `files.set(map)` обновляет карту данных;
- `licelDataTouched` — список id изменённых файлов, по которому окна решают, перерисовываться ли (`null` = могли измениться все).

Графики подписываются на `licelFiles` и перечитывают свой файл; развёртки подписываются на `licelDataTouched` и пересобирают матрицу только при реальном изменении своих файлов.

### Операции-функции (`store.js`)

| Функция | Операция |
|---|---|
| `openFiles(buffer, zipName)` | Загрузка ZIP в рабочий набор |
| `savePackToZip()` | Экспорт выделенных файлов в ZIP |
| `deleteSelected()` | Удаление выделенных файлов из набора |
| `removeBackground()` | Удаление фона (среднее/медиана/референс) |
| `medianFiltering(windowSize)` | Медианная фильтрация |
| `mergeChannels()` | Склейка BT + BC |
| `cropByHeight(maxHeight)` | Обрезка по высоте |
| `setZenithAngle(alphaDeg)` | Установка зенитного угла |
| `averageSelectedFiles()` | Усреднение файлов → `average_N` |
| `applyMolecularAnchoring()` | Молекулярная привязка |
| `buildUnfoldData(config)` | Сборка матрицы развёртки |
| `addUnfoldWindow(config)` | Открытие окна развёртки |
| `listMergeChannels` / `listUnfoldChannels` | Списки каналов для диалогов |

Вспомогательные утилиты: `profileKey` (сигнатура канала), `profileLabel` (человекочитаемое имя), `collectDistinctChannels`, `forEachProfile`, `sameChannelAxis`, `formatSize`, `nextWindowZ`.

### Молекулярная физика — `molecular.js`

Чистый модуль без зависимостей от Svelte: константы физики, `parseMeteoFile`, `rayleighCrossSection`, `interpolateOnGrid`, `computeMolecularRaw`, `anchorMolecular`, `resampleMolecular`. Подробная математика — на странице [Молекулярная привязка](Molecular-Anchoring).

### Сессии — `sessions.js`, `snapshot.js`, `snapshot-core.js`, `storage.js`

- `storage.js` — асинхронный слой IndexedDB (хранилища, транзакции, миграция legacy);
- `snapshot-core.js` — чистые функции санитизации/миграции/клампинга;
- `snapshot.js` — захват и применение снапшотов с глубоким копированием (`plainClone`);
- `sessions.js` — boot, CRUD сессий, слежение за изменениями, конфликты ревизий.

Подробнее — [Сессии и хранение](Sessions-Persistence).

## Компоненты

### `+page.svelte` — рабочее пространство

- собирает левую панель (`FileList`, `FileActions`), немодальные окна (`NonModalWindow` по списку `openWindows`), диалог сессий (`SessionPicker`) и `ErrorDialog`;
- перетаскиваемый разделитель панелей (хранит процент в `leftPanelPercent`);
- горячая клавиша **⌘S/Ctrl+S** → `handleSave()`;
- при старте — `boot()` сессий, опциональное автооткрытие последней;
- контейнер окон перемонтируется по `sessionEpoch` (`{#key}`), что гарантирует сброс Plotly-инстансов при восстановлении сессии.

### `NonModalWindow.svelte` — окна

Один компонент обслуживает все типы окон:

- **график** (`title` `"График: <файл>"`): загружает `LicelFile` по `payload.fileId`, строит трассы по каналам через Plotly; панель каналов (чекбоксы, «Вкл/Выкл все», «Запомнить», шкала Y); наложение молекулярного профиля пунктиром; синхронизация легенды Plotly с чекбоксами;
- **развёртка** (`"Развертка: <канал> · <преобразование>"`): тепловая карта Plotly из `buildUnfoldData`, автоматическое обновление при изменении данных/зенитного угла;
- **информационное окно** — заглушка.

Геометрия, z-order, свёртывание/развёртывание пишутся обратно в запись окна (`updateWindowState`), чтобы попасть в снапшот. Взаимодействие с данными — реактивное: подписки на `zenithAngle`, `licelFiles`, `licelDataTouched`.

### Диалоги

| Компонент | Диалог |
|---|---|
| `SessionPicker.svelte` | Список сессий (открыть/создать/копировать/переименовать/удалить/по умолчанию/автооткрытие) |
| `UnfoldDialog.svelte` | Выбор канала и преобразования для развёртки |
| `MergeChannelsDialog.svelte` | Склейка каналов: BT/BC, диапазон, целевой уровень |
| `MolecularAnchoringDialog.svelte` | Метеофайл + окно привязки, предзаполнение из `molecularState` |
| `RemoveBackgroundDialog.svelte` | Метод удаления фона + параметры |
| `MedianFilterDialog.svelte` | Размер окна медианного фильтра |
| `CropByHeightDialog.svelte` | Максимальная высота |
| `ZenithAngleDialog.svelte` | Зенитный угол |
| `ErrorDialog.svelte` | Глобальное сообщение об ошибке |

## Поток данных (график)

```
load zip → newLicelPackFromZipBuffer → файлы в files + licelFiles
двойной клик → addWindow('График: f') → NonModalWindow
NonModalWindow.resolve → profilesToChannels(lf):
    для каждого активного канала: точки {x: j·binWidth·cosα, y}
    + молекулярный оверлей (K·raw, при необходимости resample)
настройки → pushView() → updateWindowState → window.view
рендер → Plotly.newPlot / Plotly.react (трассы из channelStates)
```

## Поток данных (развёртка)

```
UnfoldDialog → addUnfoldWindow({fileIds, channelKey, transform})
окно подписывается на licelDataTouched и zenithAngle
buildUnfoldData:
    собрать измерения канала по времени → проверить binWidth
    децимация до 2500×2500 → матрица z[rows][cols]
    преобразования: P, P·r², symlog(P), symlog(P·r²)
    5–95 % перцентильная шкала цветов
Plotly.react → heatmap (x = время, y = высота, z = значение)
```

## Замечания по производительности

- графики используют `Plotly.react` (дельта-обновление) и `ResizeObserver` для перерисовки при изменении размера;
- развёртки кэшируют матрицу и пересобирают её по `requestAnimationFrame` (не чаще кадра);
- большие матрицы децимируются равномерно, цветовая шкала оценивается по выборке ≤ 200 000 значений;
- интерполяция метеопрофилей — монотонным курсором O(n + m) без повторных проходов.

***

Далее: [Разработка](Development) · [Деплой](Deployment) · [Устранение проблем](Troubleshooting)