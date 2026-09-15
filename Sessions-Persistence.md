# Сессии и хранение

Все данные приложения хранятся **локально в браузере** в базе **IndexedDB**. Приложение не отправляет данные на сервер и не использует серверное хранилище.

## Что такое сессия

Сессия — это именованный снимок всего рабочего пространства:

- список открытых файлов (с именами, размерами, выделением и полными данными профилей);
- все открытые окна (геометрия, z-order, свёрнутость/развёрнутость, состояние вида графика: выбор каналов и шкала `linear`/`log` — поля `view.channelStates` и `view.yScale`);
- настройки: `zenithAngle`, `molecularState` (метеоданные + окно привязки), `savedChannelSelection`, `savedYScale`, ширина левой панели.

Сохранение — **только по команде пользователя** (кнопка «Сохранить» или **⌘S** / **Ctrl+S**).

Шкала оси Y графика сохраняется двумя путями: переключение **«Лог. по Y» / «Лин. по Y»** пишется в `view.yScale` конкретного окна, а кнопка **«Запомнить»** запоминает выбор каналов вместе с масштабом глобально (`savedChannelSelection`, `savedYScale`) — новые графики открываются с этим же выбором каналов и масштабом.

## Устройство IndexedDB

База `lidar-viewer`, версия `2` (`DB_VERSION`), содержит четыре хранилища (`storage.js`):

| Хранилище | Ключ | Содержимое |
|---|---|---|
| `kv` | строка | Глобальные ключи: `activeSessionId`, `autoOpenLast`, `legacyMigrated` |
| `sessions` | id сессии | Метаданные сессии (`SessionMeta`) |
| `sessionData` | `"<id>"`, `"backup:<id>"`, `"quarantine:<id>"` | Снапшот сессии + резервная копия + карантин |
| `session` | `"current"` | **Legacy** запись предыдущей версии (мигрируется при первом запуске) |

Механика транзакций вынесена в хелперы `withReadTx` / `withWriteTx`: чтения замыкаются на `onsuccess` запроса, записи — на `oncomplete` транзакции.

### Метаданные сессии (`SessionMeta`)

```js
{
  id, name,
  createdAt, updatedAt, lastOpenedAt,   // ISO-строки
  isDefault,                             // флаг «по умолчанию»
  revision,                              // номер ревизии (для конфликтов)
  filesCount, windowsCount, dataBytes,   // счётчики для списка сессий
  appVersion, schemaVersion
}
```

## Снапшот рабочего пространства

Формат снапшота (`SCHEMA_VERSION = 1`):

```js
{
  schemaVersion: 1,
  savedAt, appVersion,
  ui:      { leftPanelPercent },
  settings:{ zenithAngle, molecular, savedChannelSelection, savedYScale },
  files:   [ { id, name, size, selected, lf /* LicelFile */ } ],
  windows: [ { id, title, x, y, width, height, z, collapsed, maximized,
              view: { channelStates, yScale }, payload } ]
}
```

Модули:

- **`snapshot.js`** — `captureSnapshot()` (сериализация текущего состояния), `applySnapshot()` (замена рабочего пространства снимком), `emptySnapshot()`, оценка размера.
- **`snapshot-core.js`** — чистые функции без доступа к хранилищам/DOM: `sanitizeSnapshot`, `sanitizeWindow`, `migrateSnapshot`, `MIGRATIONS`, `clampWindowsToViewport`, `estimateSnapshotBytes`.

### Глубокое копирование (plainClone)

Перед сохранением снапшот «уплощается» функцией `plainClone`: Svelte 5 runes оборачивают `$state`-значения (например `channelStates` окна графика) в реактивные прокси, которые IndexedDB не принимает. `plainClone` обходит объекты и массивы, сохраняя нативные типы (`Date`, типизированные массивы как `Float64Array`) и корректно обрабатывая циклы.

## Надёжность хранения

Чтобы сбой записи не убивал сессию:

- **резервная копия** (`backup:<id>`) — предыдущая версия снапшота сохраняется перед новой записью (best effort, ошибка квоты не блокирует сохранение);
- **карантин** (`quarantine:<id>`) — «битый» снимок не уничтожается, а перемещается в карантин при открытии, если он оказался пустым после санитизации;
- **санитизация** — повреждённые файлы/окна отбрасываются с предупреждениями вместо отказа открыть сессию целиком;
- **миграции** — версии снапшота старше текущей поочерёдно прогоняются через `MIGRATIONS[version]`; версии **новее** текущей отклоняются («создана более новой версией приложения»);
- **конфликты ревизий** — если сессию изменили в другой вкладке (`activeRevision < meta.revision`), приложение запрашивает подтверждение перезаписи.

### Миграция из legacy-версии

Предыдущая сборка хранила единственную сессию под ключом `current` в хранилище `session`. При первом запуске `storageMigrateLegacy` (однократно, флаг `legacyMigrated`) переносит её в полноценную именованную сессию «Рабочая сессия» и удаляет старый ключ.

## Жизненный цикл

```
boot() → открытие БД, миграция legacy, восстановление activeSessionId,
         чтение metas, флаг autoOpenLast

Список сессий: listSessions() → метаданные, отсортированы:
               default вверх, затем по updatedAt (убыв.)

Открытие:    openSession(id) → загрузка data (fallback backup),
             migrateSnapshot → sanitizeSnapshot → applySnapshot,
             обновление lastOpenedAt

Сохранение:  saveActiveSession() → saveTo(id, meta):
             backup предыдущего → captureSnapshot → запись data и meta,
             revision+1 → активная ревизия

Новая сессия: createSession(name) — пустой снапшот,
              saveSessionAs(name) — снимок текущего состояния под новым id
```

Прочие операции над сессиями: `renameSession`, `deleteSession`, `copySession` (копия «Копия <имя>»), `setDefaultSession` (флаг «по умолчанию»), `beginEmptySession` (работа без активной сессии).

## Отслеживание «грязного» состояния

Модуль `sessions.js` (`initWorkspaceDirtyWatch`) подписывается на все рабочие хранилища (`files`, `openWindows`, `zenithAngle`, `savedChannelSelection`, `molecularState`, `leftPanelPercent`, `licelFiles`) и помечает рабочее пространство «грязным» при первом фактическом изменении значения (сравнение по ссылке). Флаг используется:

- диалогом сессий — предупреждение «Есть несохранённые изменения» при переходе/создании;
- приложением — окно «грязной» работы, подсказывающее сохранить.

## Сброс данных

Очистить все данные приложения можно средствами браузера: «Очистить данные сайтов» (Site data) для домена публикации, либо в DevTools → Application → IndexedDB → удалить базу `lidar-viewer`. Осторожно: это удалит **все** сессии без возможности восстановления.

## Перенос сессий

Сессии можно выгрузить в ZIP-архив (кнопка **⇓ «Экспорт в ZIP»**) и импортировать под новым именем (**«Импорт сессии из ZIP»**) — подробности в разделе [Экспорт/импорт сессий](Session-Export-Import).

***

Далее: [Экспорт/импорт сессий](Session-Export-Import) · [Архитектура](Architecture) · [Разработка](Development)